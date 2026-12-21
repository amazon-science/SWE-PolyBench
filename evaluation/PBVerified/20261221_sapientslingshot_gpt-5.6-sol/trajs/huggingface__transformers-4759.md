# SWE-transformers-4759 Trajectory

---

**Exported:** 2026-12-10T06:18:54.534Z

---

## SWE Benchmark Metadata

- **instanceId:** huggingface__transformers-4759
- **repo:** huggingface/transformers
- **baseCommit:** 5bf9afbf351f9419505eb1c9e0c5ab78883c3caf
- **taskIndex:** 19
- **status:** completed

---

## Execution Metrics
| Metric | Value |
|---|---:|
| Prompt tokens | 0 |
| Completion tokens | 0 |
| Total tokens | 1117147 |
| Credits consumed | 0.522858 |
| Total execution time | 3m 7s |

---

## Complete Raw Conversation

# Chat Session Export

**Exported:** 2026-12-10T06:18:54.531Z

## 👤 **User**

The current working directory is already provisioned by the benchmark host at exactly the task base commit, with one reachable commit and no Git remotes. Work only in this isolated local source tree.

Do not add Git remotes, clone, fetch, or pull. Do not access GitHub, GitHub APIs, upstream pull requests, commits, patches, or issue solutions. Do not use curl/wget or web-search tools. The benchmark runtime blocks outbound tools and commands.

Do not read or update agent memory or consult Git commit history. Use git status and git diff only for the current working tree.

Fix the issue using only the problem statement and the isolated local source tree. Generate huggingface__transformers-4759.patch from the git diff,verify that git diff huggingface__transformers-4759.patch contains only implementation or production files and no test files or test artifacts and then place it at this exact path: /Users/mandixit5/Documents/running-swe-polybench5/swe-results/huggingface__transformers-4759.patch.

Repository: huggingface/transformers
Base Commit: 5bf9afbf351f9419505eb1c9e0c5ab78883c3caf
Problem: resize_token_embeddings error for Transformer-XL
# 🐛 Bug

## Information

Model I am using : Transformer-XL

Language I am using the model on : English

The problem arises when using:
* [ ] my own modified scripts: a fine-tuning script for TransfoXLLMHeadModel

## To reproduce

The following code aims to add two new tokens to the vocabulary, 'wug' and 'wugs'. After doing so to the tokenizer, we call `resize_token_embeddings` with the model in order to update its input embeddings to have correct dimension to account for the new tokens.

``` python
import torch
from transformers import TransfoXLTokenizer, TransfoXLLMHeadModel

model = TransfoXLLMHeadModel.from_pretrained('transfo-xl-wt103')
tokenizer = TransfoXLTokenizer.from_pretrained('transfo-xl-wt103')

tokenizer.add_tokens(['wug', 'wugs'])
model.resize_token_embeddings(len(tokenizer))
```

Running the above gives the following error 
```
Traceback (most recent call last):
  File "bug.py", line 9, in 
    model.resize_token_embeddings(len(tokenizer))
  File "/home/AD/rdsie/anaconda3/envs/lign251/lib/python3.7/site-packages/transformers/modeling_utils.py", line 198, in resize_token_embeddings
    model_embeds = base_model._resize_token_embeddings(new_num_tokens)
  File "/home/AD/rdsie/anaconda3/envs/lign251/lib/python3.7/site-packages/transformers/modeling_utils.py", line 213, in _resize_token_embeddings
    new_embeddings = self._get_resized_embeddings(old_embeddings, new_num_tokens)
  File "/home/AD/rdsie/anaconda3/envs/lign251/lib/python3.7/site-packages/transformers/modeling_utils.py", line 234, in _get_resized_embeddings
    old_num_tokens, old_embedding_dim = old_embeddings.weight.size()
  File "/home/AD/rdsie/anaconda3/envs/lign251/lib/python3.7/site-packages/torch/nn/modules/module.py", line 576, in __getattr__
    type(self).__name__, name))
AttributeError: 'AdaptiveEmbedding' object has no attribute 'weight'
```
It seems that the function `resize_token_embeddings()` does not currently account for the particulars of the input embeddings used for the TransformerXLLMHeadModel.

## Expected behavior

We expect that `resize_token_embeddings` should handle the appropriate updating of the embedding layers for the new vocabulary size, so that the model can be correctly used with the new tokens.

Thank you in advance

---

## 🤖 **Slingshot**

*10/12/2026, 11:45:49*

## Agent Execution Steps

1. **Tool call: register_tools**
Input:
```json
{
  "tool_names": [
    "get_workspace_files_list",
    "grep",
    "read_file",
    "run_terminal_command",
    "edit_file",
    "write_file"
  ],
  "toolPurpose": "- I want to inspect the isolated task checkout, identify Transformer-XL embedding and resize implementations, make the production-code fix, run focused verification, and generate the required patch artifact."
}
```
Output:
```
Tools [get_workspace_files_list, grep, read_file, run_terminal_command, edit_file, write_file] are now registered and immediately available for usage.
```

2. **Tool call: get_workspace_files_list**
Input:
```json
{
  "folderPaths": [
    "/"
  ],
  "maxTokens": 12000,
  "toolPurpose": "- I want to inspect the directory structure explicitly at the isolated task checkout `/` to locate Transformer-XL production code and project metadata."
}
```
Output:
```
The workspace folder structure was very large so it has been truncated to reduce the context length. If you need further information about any missing files/folders use the get_filenames_using_content_search tool to perform a semantic search that searches workspace based on a search query.
Here is the complete workspace folder structure for your reference:
- running-swe-polybench5
  - .agent
  - huggingface__transformers-4759
    - .circleci
      - config.yml
      - deploy.sh
    - .coveragerc
    - .github
      - ISSUE_TEMPLATE
        - ---new-benchmark.md
        - --new-model-addition.md
        - bug-report.md
        - feature-request.md
        - migration.md
        - question-help.md
      - stale.yml
      - workflows
        - github-push.yml
        - github-torch-hub.yml
        - self-push.yml
        - self-scheduled.yml
    - CONTRIBUTING.md
    - LICENSE
    - MANIFEST.in
    - Makefile
    - README.md
    - deploy_multi_version_doc.sh
    - docker
      - transformers-cpu
        - Dockerfile
      - transformers-gpu
        - Dockerfile
      - transformers-pytorch-cpu
        - Dockerfile
      - transformers-pytorch-gpu
        - Dockerfile
      - transformers-tensorflow-cpu
        - Dockerfile
      - transformers-tensorflow-gpu
        - Dockerfile
    - docs
      - Makefile
      - README.md
      - source
        - _static
          - css
            - Calibre-Light.ttf
            - Calibre-Medium.otf
            - Calibre-Regular.otf
            - Calibre-Thin.otf
            - code-snippets.css
            - huggingface.css
          - js
            - custom.js
            - huggingface_logo.svg
        - benchmarks.md
        - bertology.rst
        - conf.py
        - converting_tensorflow_models.rst
        - examples.md
        - favicon.ico
        - glossary.rst
        - imgs
          - transformers_logo_name.png
          - warmup_constant_schedule.png
          - warmup_cosine_hard_restarts_schedule.png
          - warmup_cosine_schedule.png
          - warmup_cosine_warm_restarts_schedule.png
          - warmup_linear_schedule.png
        - index.rst
        - installation.md
        - main_classes
          - configuration.rst
          - model.rst
          - optimizer_schedules.rst
          - pipelines.rst
          - processors.rst
          - tokenizer.rst
        - migration.md
        - model_doc
          - albert.rst
          - auto.rst
          - bart.rst
          - bert.rst
          - camembert.rst
          - ctrl.rst
          - dialogpt.rst
          - distilbert.rst
          - electra.rst
          - encoderdecoder.rst
          - flaubert.rst
          - gpt.rst
          - gpt2.rst
          - longformer.rst
          - marian.rst
          - reformer.rst
          - roberta.rst
          - t5.rst
          - transformerxl.rst
          - xlm.rst
          - xlmroberta.rst
          - xlnet.rst
        - model_sharing.md
        - multilingual.rst
        - notebooks.md
        - pretrained_models.rst
        - quickstart.md
        - serialization.rst
        - torchscript.rst
        - usage.rst
    - examples
      - README.md
      - adversarial
        - README.md
        - hans_processors.py
        - test_hans.py
        - utils_hans.py
      - benchmarking
        - plot_csv_file.py
        - run_benchmark.py
      - bertology
        - run_bertology.py
      - contrib
        - README.md
        - mm-imdb
          - README.md
          - run_mmimdb.py
          - utils_mmimdb.py
        - run_camembert.py
        - run_openai_gpt.py
        - run_swag.py
        - run_transfo_xl.py
      - distillation
        - README.md
        - distiller.py
        - grouped_batch_sampler.py
        - lm_seqs_dataset.py
        - requirements.txt
        - run_squad_w_distillation.py
        - scripts
          - binarized_data.py
          - extract.py
          - extract_distilbert.py
          - token_counts.py
        - train.py
        - training_configs
          - distilbert-base-cased.json
          - distilbert-base-multilingual-cased.json
          - distilbert-base-uncased.json
          - distilgpt2.json
          - distilroberta-base.json
        - utils.py
      - language-modeling
        - README.md
        - run_language_modeling.py
      - lightning_base.py
      - movement-pruning
        - README.md
        - Saving_PruneBERT.ipynb
        - bertarize.py
        - counts_parameters.py
        - emmental
          - __init__.py
          - configuration_bert_masked.py
          - modeling_bert_masked.py
          - modules
            - __init__.py
            - binarizer.py
            - masked_nn.py
        - masked_run_glue.py
        - masked_run_squad.py
        - requirements.txt
      - multiple-choice
        - README.md
        - run_multiple_choice.py
        - run_tf_multiple_choice.py
        - utils_multiple_choice.py
      - question-answering
        - README.md
        - run_squad.py
        - run_tf_squad.py
      - requirements.txt
      - summarization
        - __init__.py
        - bart
          - README.md
          - __init__.py
          - evaluate_cnn.py
          - finetune.py
          - run_train.sh
          - run_train_tiny.sh
          - test_bart_examples.py
          - utils.py
        - bertabs
          - README.md
          - __init__.py
          - configuration_bertabs.py
          - convert_bertabs_original_pytorch_checkpoint.py
          - modeling_bertabs.py
          - requirements.txt
          - run_summarization.py
          - test_utils_summarization.py
          - utils_summarization.py
        - t5
          - README.md
          - __init__.py
          - download_cnn_daily_mail.py
          - evaluate_cnn.py
          - test_t5_examples.py
      - test_examples.py
      - text-classification
        - README.md
        - run_glue.py
        - run_pl.sh
        - run_pl_glue.py
        - run_tf_glue.py
        - run_xnli.py
      - text-generation
        - README.md
        - pplm
          - README.md
          - imgs
            - headfigure.png
            - wooly.png
          - pplm_classification_head.py
          - run_pplm.py
          - run_pplm_discrim_train.py
        - run_generation.py
      - token-classification
        - README.md
        - run.sh
        - run_ner.py
        - run_pl.sh
        - run_pl_ner.py
        - run_tf_ner.py
        - test_ner_examples.py
        - utils_ner.py
      - translation
        - t5
          - README.md
          - __init__.py
          - evaluate_wmt.py
          - test_t5_examples.py
      - xla_spawn.py
    - hubconf.py
    - model_cards
      - DeepPavlov
        - bert-base-bg-cs-pl-ru-cased
          - README.md
        - bert-base-cased-conversational
          - README.md
        - bert-base-multilingual-cased-sentence
          - README.md
        - rubert-base-cased
          - README.md
        - rubert-base-cased-conversational
          - README.md
        - rubert-base-cased-sentence
          - README.md
      - Hate-speech-CNERG
        - dehatebert-mono-arabic
          - README.md
        - dehatebert-mono-english
          - README.md
      - HooshvareLab
        - bert-base-parsbert-armanner-uncased
          - README.md
        - bert-base-parsbert-ner-uncased
          - README.md
        - bert-base-parsbert-peymaner-uncased
          - README.md
        - bert-base-parsbert-uncased
          - README.md
      - KB
        - albert-base-swedish-cased-alpha
          - README.md
        - bert-base-swedish-cased
          - README.md
        - bert-base-swedish-cased-ner
          - README.md
      - LorenzoDeMattei
        - GePpeTto
          - README.md
      - Musixmatch
        - umberto-commoncrawl-cased-v1
          - README.md
        - umberto-wikipedia-uncased-v1
          - README.md
      - NLP4H
        - ms_bert
          - README.md
      - NeuML
        - bert-small-cord19
          - README.md
        - bert-small-cord19-squad2
          - README.md
        - bert-small-cord19qa
          - README.md
      - SparkBeyond
        - roberta-large-sts-b
          - README.md
      - Tereveni-AI
        - gpt2-124M-uk-fiction
          - README.md
      - TurkuNLP
        - bert-base-finnish-cased-v1
          - README.md
        - bert-base-finnish-uncased-v1
          - README.md
      - ViktorAlm
        - electra-base-norwegian-uncased-discriminator
          - README.md
      - activebus
        - BERT-DK_laptop
          - README.md
        - BERT-DK_rest
          - README.md
        - BERT-PT_laptop
          - README.md
        - BERT-PT_rest
          - README.md
        - BERT-XD_Review
          - README.md
        - BERT_Review
          - README.md
      - ahotrod
        - albert_xxlargev1_squad2_512
          - README.md
        - roberta_large_squad2
          - README.md
        - xlnet_large_squad2_512
          - README.md
      - albert-base-v1-README.md
      - albert-xxlarge-v2-README.md
      - allegro
        - herbert-klej-cased-tokenizer-v1
          - README.md
        - herbert-klej-cased-v1
          - README.md
      - allenai
        - biomed_roberta_base
          - README.md
        - longformer-base-4096
          - README.md
        - longformer-base-4096-extra.pos.embd.only
          - README.md
        - scibert_scivocab_cased
          - README.md
        - scibert_scivocab_uncased
          - README.md
      - asafaya
        - bert-base-arabic
          - README.md
      - aubmindlab
        - bert-base-arabert
          - README.md
        - bert-base-arabertv01
          - README.md
      - bart-large-cnn
        - README.md
      - bart-large-xsum
        - README.md
      - bayartsogt
        - albert-mongolian
          - README.md
      - bert-base-cased-README.md
      - bert-base-chinese-README.md
      - bert-base-german-cased-README.md
      - bert-base-german-dbmdz-cased-README.md
      - bert-base-german-dbmdz-uncased-README.md
      - bert-base-multilingual-cased-README.md
      - bert-base-multilingual-uncased-README.md
      - bert-base-uncased-README.md
      - bert-large-cased-README.md
      - binwang
        - xlnet-base-cased
          - README.md
      - camembert
        - camembert-base-ccnet
          - README.md
        - camembert-base-ccnet-4gb
          - README.md
        - camembert-base-oscar-4gb
          - README.md
        - camembert-base-wikipedia-4gb
          - README.md
        - camembert-large
          - README.md
      - camembert-base-README.md
      - canwenxu
        - BERT-of-Theseus-MNLI
          - README.md
      - clue
        - albert_chinese_small
          - README.md
        - albert_chinese_tiny
          - README.md
        - roberta_chinese_3L312_clue_tiny
          - README.md
        - roberta_chinese_base
          - README.md
        - roberta_chinese_large
          - README.md
        - xlnet_chinese_large
          - README.md
      - codegram
        - calbert-base-uncased
          - README.md
      - daigo
        - bert-base-japanese-sentiment
          - README.md
      - dbmdz
        - bert-base-german-cased
          - README.md
        - bert-base-german-europeana-cased
          - README.md
        - bert-base-german-europeana-uncased
          - README.md
        - bert-base-german-uncased
          - README.md
        - bert-base-italian-cased
          - README.md
        - bert-base-italian-uncased
          - README.md
        - bert-base-italian-xxl-cased
          - README.md
        - bert-base-italian-xxl-uncased
          - README.md
        - bert-base-turkish-128k-cased
          - README.md
        - bert-base-turkish-128k-uncased
          - README.md
        - bert-base-turkish-cased
          - README.md
        - bert-base-turkish-uncased
          - README.md
        - distilbert-base-turkish-cased
          - README.md
        - electra-base-turkish-cased-discriminator
          - README.md
        - electra-small-turkish-cased-discriminator
          - README.md
      - deepset
        - bert-base-german-cased-oldvocab
          - README.md
        - quora_dedup_bert_base
          - README.md
        - roberta-base-squad2
          - README.md
        - roberta-base-squad2-covid
          - README.md
        - sentence_bert
          - README.md
      - digitalepidemiologylab
        - covid-twitter-bert
          - README.md
      - distilbert-base-multilingual-cased-README.md
      - distilbert-base-uncased-README.md
      - distilgpt2-README.md
      - distilroberta-base-README.md
      - djstrong
        - bg_cs_pl_ru_cased_L-12_H-768_A-12
          - README.md
      - dkleczek
        - bert-base-polish-cased-v1
          - README.md
        - bert-base-polish-uncased-v1
          - README.md
      - dumitrescustefan
        - bert-base-romanian-cased-v1
          - README.md
        - bert-base-romanian-uncased-v1
          - README.md
      - elgeish
        - cs224n-squad2.0-albert-base-v2
          - README.md
        - cs224n-squad2.0-albert-large-v2
          - README.md
        - cs224n-squad2.0-albert-xxlarge-v1
          - README.md
        - cs224n-squad2.0-distilbert-base-uncased
          - README.md
        - cs224n-squad2.0-roberta-base
          - README.md
      - emilyalsentzer
        - Bio_ClinicalBERT
          - README.md
        - Bio_Discharge_Summary_BERT
          - README.md
      - facebook
        - bart-large-cnn
          - README.md
      - fmikaelian
        - camembert-base-fquad
          - README.md
        - camembert-base-squad
          - README.md
        - flaubert-base-uncased-squad
          - README.md
      - gaochangkuan
        - model_dir
          - README.md
      - google
        - bert_uncased_L-10_H-128_A-2
          - README.md
        - bert_uncased_L-10_H-256_A-4
          - README.md
        - bert_uncased_L-10_H-512_A-8
          - README.md
        - bert_uncased_L-10_H-768_A-12
          - README.md
        - bert_uncased_L-12_H-128_A-2
          - README.md
        - bert_uncased_L-12_H-256_A-4
          - README.md
        - bert_uncased_L-12_H-512_A-8
          - README.md
        - bert_uncased_L-12_H-768_A-12
          - README.md
        - bert_uncased_L-2_H-128_A-2
          - README.md
        - bert_uncased_L-2_H-256_A-4
          - README.md
        - bert_uncased_L-2_H-512_A-8
          - README.md
        - bert_uncased_L-2_H-768_A-12
          - README.md
        - bert_uncased_L-4_H-128_A-2
          - README.md
        - bert_uncased_L-4_H-256_A-4
          - README.md
        - bert_uncased_L-4_H-512_A-8
          - README.md
        - bert_uncased_L-4_H-768_A-12
          - README.md
        - bert_uncased_L-6_H-128_A-2
          - README.md
        - bert_uncased_L-6_H-256_A-4
          - README.md
        - bert_uncased_L-6_H-512_A-8
          - README.md
        - bert_uncased_L-6_H-768_A-12
          - README.md
        - bert_uncased_L-8_H-128_A-2
          - README.md
        - bert_uncased_L-8_H-256_A-4
          - README.md
        - bert_uncased_L-8_H-512_A-8
          - README.md
        - bert_uncased_L-8_H-768_A-12
          - README.md
        - electra-base-discriminator
          - README.md
        - electra-base-generator
          - README.md
        - electra-large-discriminator
          - README.md
        - electra-large-generator
          - README.md
        - electra-small-discriminator
          - README.md
        - electra-small-generator
          - README.md
        - reformer-crime-and-punishment
          - README.md
        - reformer-enwik8
          - README.md
      - gpt2-README.md
      - gsarti
        - biobert-nli
          - README.md
        - covidbert-nli
          - README.md
        - scibert-nli
          - README.md
      - henryk
        - bert-base-multilingual-cased-finetuned-dutch-squad2
          - README.md
        - bert-base-multilingual-cased-finetuned-polish-squad1
          - README.md
        - bert-base-multilingual-cased-finetuned-polish-squad2
          - README.md
      - huggingface
        - CodeBERTa-language-id
          - README.md
        - CodeBERTa-small-v1
          - README.md
      - huseinzol05
        - albert-base-bahasa-cased
          - README.md
        - albert-tiny-bahasa-cased
          - README.md
        - bert-base-bahasa-cased
          - README.md
        - electra-base-discriminator-bahasa-cased
          - README.md
        - electra-base-generator-bahasa-cased
          - README.md
        - electra-small-discriminator-bahasa-cased
          - README.md
        - electra-small-generator-bahasa-cased
          - README.md
        - gpt2-117M-bahasa-cased
          - README.md
        - gpt2-345M-bahasa-cased
          - README.md
        - t5-base-bahasa-cased
          - README.md
        - t5-small-bahasa-cased
          - README.md
        - tiny-bert-bahasa-cased
          - README.md
        - xlnet-base-bahasa-cased
          - README.md
      - illuin
        - camembert-base-fquad
          - README.md
        - camembert-large-fquad
          - README.md
      - iuliaturc
        - bert_uncased_L-2_H-128_A-2
          - README.md
      - ixa-ehu
        - berteus-base-cased
          - README.md
      - jannesg
        - bertsson
          - README.md
      - jplu
        - tf-camembert-base
          - README.md
        - tf-xlm-r-ner-40-lang
          - README.md
        - tf-xlm-roberta-base
          - README.md
        - tf-xlm-roberta-large
          - README.md
      - julien-c
        - EsperBERTo-small
          - README.md
        - EsperBERTo-small-pos
          - README.md
        - bert-xsmall-dummy
          - README.md
        - dummy-unknown
          - README.md
      - ktrapeznikov
        - albert-xlarge-v2-squad-v2
          - README.md
        - biobert_v1.1_pubmed_squad_v2
          - README.md
        - scibert_scivocab_uncased_squad_v2
          - README.md
      - lserinol
        - bert-turkish-question-answering
          - README.md
      - lvwerra
        - bert-imdb
          - README.md
        - gpt2-imdb
          - README.md
        - gpt2-imdb-ctrl
          - README.md
        - gpt2-imdb-pos
          - README.md
        - gpt2-medium-taboo
          - README.md
      - lysandre
        - arxiv
          - README.md
        - arxiv-nlp
          - README.md
      - microsoft
        - DialoGPT-large
          - README.md
        - DialoGPT-medium
          - README.md
        - DialoGPT-small
          - README.md
      - monologg
        - koelectra-base-discriminator
          - README.md
        - koelectra-base-generator
          - README.md
        - koelectra-small-discriminator
          - README.md
        - koelectra-small-generator
          - README.md
      - monsoon-nlp
        - hindi-bert
          - README.md
      - mrm8488
        - CodeBERTaPy
          - README.md
        - GPT-2-finetuned-CORD19
          - README.md
        - GPT-2-finetuned-covid-bio-medrxiv
          - README.md
        - RuPERTa-base-finetuned-ner
          - README.md
        - RuPERTa-base-finetuned-pos
          - README.md
        - TinyBERT-spanish-uncased-finetuned-ner
          - README.md
        - bert-base-spanish-wwm-cased-finetuned-spa-squad2-es
          - README.md
        - bert-italian-finedtuned-squadv1-it-alfa
          - README.md
        - bert-medium-finetuned-squadv2
          - README.md
        - bert-mini-finetuned-squadv2
          - README.md
        - bert-multi-cased-finedtuned-xquad-tydiqa-goldp
          - README.md
        - bert-multi-cased-finetuned-xquadv1
          - README.md
        - bert-multi-uncased-finetuned-xquadv1
          - README.md
        - bert-small-finetuned-squadv2
          - README.md
        - bert-small-finetuned-typo-detection
          - README.md
        - bert-spanish-cased-finetuned-ner
          - README.md
        - bert-spanish-cased-finetuned-pos
          - README.md
        - bert-spanish-cased-finetuned-pos-syntax
          - README.md
        - bert-tiny-finetuned-squadv2
          - README.md
        - bert-uncased-finetuned-qnli
          - README.md
        - chEMBL_smiles_v1
          - README.md
        - codeBERTaJS
          - README.md
        - distilbert-base-multi-cased-finetuned-typo-detection
          - README.md
        - distilbert-multi-finetuned-for-xqua-on-tydiqa
          - README.md
        - distill-bert-base-spanish-wwm-cased-finetuned-spa-squad2-es
          - README.md
        - distilroberta-base-finetuned-sentiment
          - README.md
        - electricidad-small-discriminator
          - README.md
        - gpt2-imdb-neg
          - README.md
        - gpt2-imdb-neutral
          - README.md
        - longformer-base-4096-finetuned-squadv2
          - README.md
        - roberta-large-finetuned-wsc
          - README.md
        - spanbert-base-finetuned-squadv1
          - README.md
        - spanbert-base-finetuned-squadv2
          - README.md
        - spanbert-base-finetuned-tacred
          - README.md
        - spanbert-finetuned-squadv1
          - README.md
        - spanbert-finetuned-squadv2
          - README.md
        - spanbert-large-finetuned-squadv1
          - README.md
        - spanbert-large-finetuned-squadv2
          - README.md
        - spanbert-large-finetuned-tacred
          - README.md
        - t5-base-finetuned-squadv2
          - README.md
        - xlm-multi-finetuned-xquadv1
          - README.md
      - nlpaueb
        - bert-base-greek-uncased-v1
          - README.md
      - nlptown
        - bert-base-multilingual-uncased-sentiment
          - README.md
      - oliverguhr
        - german-sentiment-bert
          - README.md
      - redewiedergabe
        - bert-base-historical-german-rw-cased
          - README.md
      - roberta-base-README.md
      - savasy
        - bert-base-turkish-ner-cased
          - README.md
        - bert-base-turkish-sentiment-cased
          - README.md
        - bert-base-turkish-squad
          - README.md
      - seiya
        - oubiobert-base-uncased
          - README.md
      - severinsimmler
        - literary-german-bert
          - README.md
          - kfold.png
          - prosa-jahre.png
      - seyonec
        - ChemBERTa-zinc-base-v1
          - README.md
      - shoarora
        - alectra-small-owt
          - README.md
        - electra-small-owt
          - README.md
      - spentaur
        - yelp
          - README.md
      - surajp
        - albert-base-sanskrit
          - README.md
      - t5-11b-README.md
      - t5-3b-README.md
      - t5-base-README.md
      - t5-large-README.md
      - t5-small-README.md
      - twmkn9
        - albert-base-v2-squad2
          - README.md
        - bert-base-uncased-squad2
          - README.md
        - distilbert-base-uncased-squad2
          - README.md
        - distilroberta-base-squad2
          - README.md
      - valhalla
        - longformer-base-4096-finetuned-squadv1
          - README.md
        - t5-base-squad
          - README.md
      - voidful
        - albert_chinese_base
          - README.md
        - albert_chinese_large
          - README.md
        - albert_chinese_small
          - README.md
        - albert_chinese_tiny
          - README.md
        - albert_chinese_xlarge
          - README.md
        - albert_chinese_xxlarge
          - README.md
      - wptoux
        - albert-chinese-large-qa
          - README.md
      - xlm-mlm-en-2048-README.md
      - xlm-roberta-base-README.md
    - notebooks
      - 01-training-tokenizers.ipynb
      - 02-transformers.ipynb
      - 03-pipelines.ipynb
      - 04-onnx-export.ipynb
      - README.md
    - setup.cfg
    - setup.py
    - src
      - transformers
        - __init__.py
        - activations.py
        - benchmark
          - __init__.py
          - benchmark.py
          - benchmark_args.py
          - benchmark_args_utils.py
          - benchmark_utils.py
        - commands
          - __init__.py
          - convert.py
          - download.py
          - env.py
          - run.py
          - serving.py
          - train.py
          - transformers_cli.py
          - user.py
        - configuration_albert.py
        - configuration_auto.py
        - configuration_bart.py
        - configuration_bert.py
        - configuration_camembert.py
        - configuration_ctrl.py
        - configuration_distilbert.py
        - configuration_electra.py
        - configuration_encoder_decoder.py
        - configuration_flaubert.py
        - configuration_gpt2.py
        - configuration_longformer.py
        - configuration_marian.py
        - configuration_mmbt.py
        - configuration_openai.py
        - configuration_reformer.py
        - configuration_roberta.py
        - configuration_t5.py
        - configuration_transfo_xl.py
        - configuration_utils.py
        - configuration_xlm.py
        - configuration_xlm_roberta.py
        - configuration_xlnet.py
        - convert_albert_original_tf_checkpoint_to_pytorch.py
        - convert_bart_original_pytorch_checkpoint_to_pytorch.py
        - convert_bert_original_tf_checkpoint_to_pytorch.py
        - convert_bert_pytorch_checkpoint_to_original_tf.py
        - convert_dialogpt_original_pytorch_checkpoint_to_pytorch.py
        - convert_electra_original_tf_checkpoint_to_pytorch.py
        - convert_gpt2_original_tf_checkpoint_to_pytorch.py
        - convert_graph_to_onnx.py
        - convert_longformer_original_pytorch_lightning_to_pytorch.py
        - convert_marian_to_pytorch.py
        - convert_openai_original_tf_checkpoint_to_pytorch.py
        - convert_pytorch_checkpoint_to_tf2.py
        - convert_reformer_trax_checkpoint_to_pytorch.py
        - convert_roberta_original_pytorch_checkpoint_to_pytorch.py
        - convert_t5_original_tf_checkpoint_to_pytorch.py
        - convert_transfo_xl_original_tf_checkpoint_to_pytorch.py
        - convert_xlm_original_pytorch_checkpoint_to_pytorch.py
        - convert_xlnet_original_tf_checkpoint_to_pytorch.py
        - data
          - __init__.py
          - data_collator.py
          - datasets
            - __init__.py
            - glue.py
            - language_modeling.py
          - metrics
            - __init__.py
            - squad_metrics.py
          - processors
            - __init__.py
            - glue.py
            - squad.py
            - utils.py
            - xnli.py
        - file_utils.py
        - hf_api.py
        - hf_argparser.py
        - modelcard.py
        - modeling_albert.py
        - modeling_auto.py
        - modeling_bart.py
        - modeling_bert.py
        - modeling_camembert.py
        - modeling_ctrl.py
        - modeling_distilbert.py
        - modeling_electra.py
        - modeling_encoder_decoder.py
        - modeling_flaubert.py
        - modeling_gpt2.py
        - modeling_longformer.py
        - modeling_marian.py
        - modeling_mmbt.py
        - modeling_openai.py
        - modeling_reformer.py
        - modeling_roberta.py
        - modeling_t5.py
        - modeling_tf_albert.py
        - modeling_tf_auto.py
        - modeling_tf_bert.py
        - modeling_tf_camembert.py
        - modeling_tf_ctrl.py
        - modeling_tf_distilbert.py
        - modeling_tf_electra.py
        - modeling_tf_flaubert.py
        - modeling_tf_gpt2.py
        - modeling_tf_openai.py
        - modeling_tf_pytorch_utils.py
        - modeling_tf_roberta.py
        - modeling_tf_t5.py
        - modeling_tf_transfo_xl.py
        - modeling_tf_transfo_xl_utilities.py
        - modeling_tf_utils.py
        - modeling_tf_xlm.py
        - modeling_tf_xlm_roberta.py
        - modeling_tf_xlnet.py
        - modeling_transfo_xl.py
        - modeling_transfo_xl_utilities.py
        - modeling_utils.py
        - modeling_xlm.py
        - modeling_xlm_roberta.py
        - modeling_xlnet.py
        - optimization.py
        - optimization_tf.py
        - pipelines.py
        - tokenization_albert.py
        - tokenization_auto.py
        - tokenization_bart.py
        - tokenization_bert.py
        - tokenization_bert_japanese.py
        - tokenization_camembert.py
        - tokenization_ctrl.py
        - tokenization_distilbert.py
        - tokenization_electra.py
        - tokenization_flaubert.py
        - tokenization_gpt2.py
        - tokenization_longformer.py
        - tokenization_marian.py
        - tokenization_openai.py
        - tokenization_reformer.py
        - tokenization_roberta.py
        - tokenization_t5.py
        - tokenization_transfo_xl.py
        - tokenization_utils.py
        - tokenization_xlm.py
        - tokenization_xlm_roberta.py
        - tokenization_xlnet.py
        - trainer.py
        - trainer_tf.py
        - trainer_utils.py
        - training_args.py
        - training_args_tf.py
    - templates
      - adding_a_new_example_script
        - README.md
        - run_xxx.py
        - utils_xxx.py
      - adding_a_new_model
        - README.md
        - configuration_xxx.py
        - convert_xxx_original_tf_checkpoint_to_pytorch.py
        - modeling_tf_xxx.py
        - modeling_xxx.py
        - tests
          - test_modeling_tf_xxx.py
          - test_modeling_xxx.py
          - test_tokenization_xxx.py
        - tokenization_xxx.py
    - tests
      - __init__.py
      - fixtures
        - dummy-config.json
        - empty.txt
        - input.txt
        - sample_text.txt
        - spiece.model
        - test_sentencepiece.model
        - tests_samples
          - GermEval
            - dev.txt
            - labels.txt
            - train.txt
          - MRPC
            - dev.tsv
            - train.tsv
          - SQUAD
            - dev-v2.0.json
            - train-v2.0.json
          - STS-B
            - dev.tsv
            - train.tsv
      - test_activations.py
      - test_benchmark.py
      - test_configuration_auto.py
      - test_configuration_common.py
      - test_doc_samples.py
      - test_hf_api.py
      - test_hf_argparser.py
      - test_model_card.py
      - test_modeling_albert.py
      - test_modeling_auto.py
      - test_modeling_bart.py
      - test_modeling_bert.py
      - test_modeling_camembert.py
      - test_modeling_common.py
      - test_modeling_ctrl.py
      - test_modeling_distilbert.py
      - test_modeling_electra.py
      - test_modeling_encoder_decoder.py
      - test_modeling_flaubert.py
      - test_modeling_gpt2.py
      - test_modeling_longformer.py
      - test_modeling_marian.py
      - test_modeling_openai.py
      - test_modeling_reformer.py
      - test_modeling_roberta.py
      - test_modeling_t5.py
      - test_modeling_tf_albert.py
      - test_modeling_tf_auto.py
      - test_modeling_tf_bert.py
      - test_modeling_tf_camembert.py
      - test_modeling_tf_common.py
      - test_modeling_tf_ctrl.py
      - test_modeling_tf_distilbert.py
      - test_modeling_tf_electra.py
      - test_modeling_tf_gpt2.py
      - test_modeling_tf_openai_gpt.py
      - test_modeling_tf_roberta.py
      - test_modeling_tf_t5.py
      - test_modeling_tf_transfo_xl.py
      - test_modeling_tf_xlm.py
      - test_modeling_tf_xlnet.py
      - test_modeling_transfo_xl.py
      - test_modeling_xlm.py
      - test_modeling_xlm_roberta.py
      - test_modeling_xlnet.py
      - test_onnx.py
      - test_optimization.py
      - test_optimization_tf.py
      - test_pipelines.py
      - test_tokenization_albert.py
      - test_tokenization_auto.py
      - test_tokenization_bert.py
      - test_tokenization_bert_japanese.py
      - test_tokenization_common.py
      - test_tokenization_ctrl.py
      - test_tokenization_distilbert.py
      - test_tokenization_fast.py
      - test_tokenization_gpt2.py
      - test_tokenization_marian.py
      - test_tokenization_openai.py
      - test_tokenization_roberta.py
      - test_tokenization_t5.py
      - test_tokenization_transfo_xl.py
      - test_tokenization_utils.py
      - test_tokenization_xlm.py
      - test_tokenization_xlm_roberta.py
      - test_tokenization_xlnet.py
      - test_trainer.py
      - test_trainer_distributed.py
      - utils.py
    - utils
      - download_glue_data.py
      - link_tester.py
    - valohai.yaml
  - huggingface__transformers-5122
    - .circleci
      - config.yml
      - deploy.sh
    - .coveragerc
    - .github
      - ISSUE_TEMPLATE
        - ---new-benchmark.md
        - --new-model-addition.md
        - bug-report.md
        - feature-request.md
        - migration.md
        - question-help.md
      - stale.yml
      - workflows
        - github-push.yml
        - github-torch-hub.yml
        - self-push.yml
        - self-scheduled.yml
    - CONTRIBUTING.md
    - LICENSE
    - MANIFEST.in
    - Makefile
    - README.md
    - codecov.yml
    - deploy_multi_version_doc.sh
    - docker
      - transformers-cpu
        - Dockerfile
      - transformers-gpu
        - Dockerfile
      - transformers-pytorch-cpu
        - Dockerfile
      - transformers-pytorch-gpu
        - Dockerfile
      - transformers-tensorflow-cpu
        - Dockerfile
      - transformers-tensorflow-gpu
        - Dockerfile
    - docs
      - Makefile
      - README.md
      - source
        - _static
          - css
            - Calibre-Light.ttf
            - Calibre-Medium.otf
            - Calibre-Regular.otf
            - Calibre-Thin.otf
            - code-snippets.css
            - huggingface.css
          - js
            - custom.js
            - huggingface_logo.svg
        - benchmarks.md
        - bertology.rst
        - conf.py
        - contributing.md
        - converting_tensorflow_models.rst
        - examples.md
        - favicon.ico
        - glossary.rst
        - imgs
          - local_attention_mask.png
          - transformers_logo_name.png
          - warmup_constant_schedule.png
          - warmup_cosine_hard_restarts_schedule.png
          - warmup_cosine_schedule.png
          - warmup_cosine_warm_restarts_schedule.png
          - warmup_linear_schedule.png
        - index.rst
        - installation.md
        - main_classes
          - configuration.rst
          - model.rst
          - optimizer_schedules.rst
          - pipelines.rst
          - processors.rst
          - tokenizer.rst
        - migration.md
        - model_doc
          - albert.rst
          - auto.rst
          - bart.rst
          - bert.rst
          - camembert.rst
          - ctrl.rst
          - dialogpt.rst
          - distilbert.rst
          - electra.rst
          - encoderdecoder.rst
          - flaubert.rst
          - gpt.rst
          - gpt2.rst
          - longformer.rst
          - marian.rst
          - reformer.rst
          - retribert.rst
          - roberta.rst
          - t5.rst
          - transformerxl.rst
          - xlm.rst
          - xlmroberta.rst
          - xlnet.rst
        - model_sharing.md
        - multilingual.rst
        - notebooks.md
        - pretrained_models.rst
        - quickstart.md
        - serialization.rst
        - summary.rst
        - torchscript.rst
        - usage.rst
    - examples
      - README.md
      - adversarial
        - README.md
        - run_hans.py
        - utils_hans.py
      - benchmarking
        - plot_csv_file.py
        - run_benchmark.py
      - bertology
        - run_bertology.py
      - contrib
        - README.md
        - mm-imdb
          - README.md
          - run_mmimdb.py
          - utils_mmimdb.py
        - run_camembert.py
        - run_openai_gpt.py
        - run_swag.py
        - run_transfo_xl.py
      - distillation
        - README.md
        - distiller.py
        - grouped_batch_sampler.py
        - lm_seqs_dataset.py
        - requirements.txt
        - run_squad_w_distillation.py
        - scripts
          - binarized_data.py
          - extract.py
          - extract_distilbert.py
          - token_counts.py
        - train.py
        - training_configs
          - distilbert-base-cased.json
          - distilbert-base-multilingual-cased.json
          - distilbert-base-uncased.json
          - distilgpt2.json
          - distilroberta-base.json
        - utils.py
      - language-modeling
        - README.md
        - run_language_modeling.py
      - lightning_base.py
      - longform-qa
        - README.md
        - eli5_app.py
        - eli5_utils.py
      - movement-pruning
        - README.md
        - Saving_PruneBERT.ipynb
        - bertarize.py
        - counts_parameters.py
        - emmental
          - __init__.py
          - configuration_bert_masked.py
          - modeling_bert_masked.py
          - modules
            - __init__.py
            - binarizer.py
            - masked_nn.py
        - masked_run_glue.py
        - masked_run_squad.py
        - requirements.txt
      - multiple-choice
        - README.md
        - run_multiple_choice.py
        - run_tf_multiple_choice.py
        - utils_multiple_choice.py
      - question-answering
        - README.md
        - run_squad.py
        - run_tf_squad.py
      - requirements.txt
      - summarization
        - README.md
        - __init__.py
        - bertabs
          - README.md
          - __init__.py
          - configuration_bertabs.py
          - convert_bertabs_original_pytorch_checkpoint.py
          - modeling_bertabs.py
          - requirements.txt
          - run_summarization.py
          - test_utils_summarization.py
          - utils_summarization.py
        - callbacks.py
        - distillation.py
        - finetune.py
        - finetune.sh
        - finetune_bart_tiny.sh
        - finetune_t5.sh
        - initialization_utils.py
        - run_distiller.sh
        - run_eval.py
        - test_summarization_examples.py
        - utils.py
      - test_examples.py
      - text-classification
        - README.md
        - run_glue.py
        - run_pl.sh
        - run_pl_glue.py
        - run_tf_glue.py
        - run_xnli.py
      - text-generation
        - README.md
        - pplm
          - README.md
          - imgs
            - headfigure.png
            - wooly.png
          - pplm_classification_head.py
          - run_pplm.py
          - run_pplm_discrim_train.py
        - run_generation.py
      - token-classification
        - README.md
        - run.sh
        - run_ner.py
        - run_pl.sh
        - run_pl_ner.py
        - run_tf_ner.py
        - scripts
          - preprocess.py
        - test_ner_examples.py
        - utils_ner.py
      - translation
        - t5
          - README.md
          - __init__.py
          - evaluate_wmt.py
          - test_t5_examples.py
      - xla_spawn.py
    - hubconf.py
    - model_cards
      - DeepPavlov
        - bert-base-bg-cs-pl-ru-cased
          - README.md
        - bert-base-cased-conversational
          - README.md
        - bert-base-multilingual-cased-sentence
          - README.md
        - rubert-base-cased
          - README.md
        - rubert-base-cased-conversational
          - README.md
        - rubert-base-cased-sentence
          - README.md
      - Hate-speech-CNERG
        - dehatebert-mono-arabic
          - README.md
        - dehatebert-mono-english
          - README.md
      - HooshvareLab
        - bert-base-parsbert-armanner-uncased
          - README.md
        - bert-base-parsbert-ner-uncased
          - README.md
        - bert-base-parsbert-peymaner-uncased
          - README.md
        - bert-base-parsbert-uncased
          - README.md
      - KB
        - albert-base-swedish-cased-alpha
          - README.md
        - bert-base-swedish-cased
          - README.md
        - bert-base-swedish-cased-ner
          - README.md
      - LorenzoDeMattei
        - GePpeTto
          - README.md
      - Musixmatch
        - umberto-commoncrawl-cased-v1
          - README.md
        - umberto-wikipedia-uncased-v1
          - README.md
      - NLP4H
        - ms_bert
          - README.md
      - NeuML
        - bert-small-cord19
          - README.md
        - bert-small-cord19-squad2
          - README.md
        - bert-small-cord19qa
          - README.md
      - SparkBeyond
        - roberta-large-sts-b
          - README.md
      - Tereveni-AI
        - gpt2-124M-uk-fiction
          - README.md
      - TurkuNLP
        - bert-base-finnish-cased-v1
          - README.md
        - bert-base-finnish-uncased-v1
          - README.md
      - ViktorAlm
        - electra-base-norwegian-uncased-discriminator
          - README.md
      - activebus
        - BERT-DK_laptop
          - README.md
        - BERT-DK_rest
          - README.md
        - BERT-PT_laptop
          - README.md
        - BERT-PT_rest
          - README.md
        - BERT-XD_Review
          - README.md
        - BERT_Review
          - README.md
      - ahotrod
        - albert_xxlargev1_squad2_512
          - README.md
        - roberta_large_squad2
          - README.md
        - xlnet_large_squad2_512
          - README.md
      - albert-base-v1-README.md
      - albert-xxlarge-v2-README.md
      - allegro
        - herbert-klej-cased-tokenizer-v1
          - README.md
        - herbert-klej-cased-v1
          - README.md
      - allenai
        - biomed_roberta_base
          - README.md
        - longformer-base-4096
          - README.md
        - longformer-base-4096-extra.pos.embd.only
          - README.md
        - scibert_scivocab_cased
          - README.md
        - scibert_scivocab_uncased
          - README.md
      - asafaya
        - bert-base-arabic
          - README.md
      - aubmindlab
        - bert-base-arabert
          - README.md
        - bert-base-arabertv01
          - README.md
      - bart-large-cnn
        - README.md
      - bart-large-xsum
        - README.md
      - bayartsogt
        - albert-mongolian
          - README.md
      - bert-base-cased-README.md
      - bert-base-chinese-README.md
      - bert-base-german-cased-README.md
      - bert-base-german-dbmdz-cased-README.md
      - bert-base-german-dbmdz-uncased-README.md
      - bert-base-multilingual-cased-README.md
      - bert-base-multilingual-uncased-README.md
      - bert-base-uncased-README.md
      - bert-large-cased-README.md
      - binwang
        - xlnet-base-cased
          - README.md
      - camembert
        - camembert-base-ccnet
          - README.md
        - camembert-base-ccnet-4gb
          - README.md
        - camembert-base-oscar-4gb
          - README.md
        - camembert-base-wikipedia-4gb
          - README.md
        - camembert-large
          - README.md
      - camembert-base-README.md
      - canwenxu
        - BERT-of-Theseus-MNLI
          - README.md
      - clue
        - albert_chinese_small
          - README.md
        - albert_chinese_tiny
          - README.md
        - roberta_chinese_3L312_clue_tiny
          - README.md
        - roberta_chinese_base
          - README.md
        - roberta_chinese_large
          - README.md
        - xlnet_chinese_large
          - README.md
      - codegram
        - calbert-base-uncased
          - README.md
      - daigo
        - bert-base-japanese-sentiment
          - README.md
      - dbmdz
        - bert-base-german-cased
          - README.md
        - bert-base-german-europeana-cased
          - README.md
        - bert-base-german-europeana-uncased
          - README.md
        - bert-base-german-uncased
          - README.md
        - bert-base-italian-cased
          - README.md
        - bert-base-italian-uncased
          - README.md
        - bert-base-italian-xxl-cased
          - README.md
        - bert-base-italian-xxl-uncased
          - README.md
        - bert-base-turkish-128k-cased
          - README.md
        - bert-base-turkish-128k-uncased
          - README.md
        - bert-base-turkish-cased
          - README.md
        - bert-base-turkish-uncased
          - README.md
        - distilbert-base-turkish-cased
          - README.md
        - electra-base-turkish-cased-discriminator
          - README.md
        - electra-small-turkish-cased-discriminator
          - README.md
      - deepset
        - bert-base-german-cased-oldvocab
          - README.md
        - quora_dedup_bert_base
          - README.md
        - roberta-base-squad2
          - README.md
        - roberta-base-squad2-covid
          - README.md
        - sentence_bert
          - README.md
      - digitalepidemiologylab
        - covid-twitter-bert
          - README.md
      - distilbert-base-multilingual-cased-README.md
      - distilbert-base-uncased-README.md
      - distilbert-base-uncased-distilled-squad-README.md
      - distilgpt2-README.md
      - distilroberta-base-README.md
      - djstrong
        - bg_cs_pl_ru_cased_L-12_H-768_A-12
          - README.md
      - dkleczek
        - bert-base-polish-cased-v1
          - README.md
        - bert-base-polish-uncased-v1
          - README.md
      - dumitrescustefan
        - bert-base-romanian-cased-v1
          - README.md
        - bert-base-romanian-uncased-v1
          - README.md
      - elgeish
        - cs224n-squad2.0-albert-base-v2
          - README.md
        - cs224n-squad2.0-albert-large-v2
          - README.md
        - cs224n-squad2.0-albert-xxlarge-v1
          - README.md
        - cs224n-squad2.0-distilbert-base-uncased
          - README.md
        - cs224n-squad2.0-roberta-base
          - README.md
      - emilyalsentzer
        - Bio_ClinicalBERT
          - README.md
        - Bio_Discharge_Summary_BERT
          - README.md
      - facebook
        - bart-large
          - README.md
        - bart-large-cnn
          - README.md
      - fmikaelian
        - camembert-base-fquad
          - README.md
        - camembert-base-squad
          - README.md
        - flaubert-base-uncased-squad
          - README.md
      - gaochangkuan
        - model_dir
          - README.md
      - google
        - bert_uncased_L-10_H-128_A-2
          - README.md
        - bert_uncased_L-10_H-256_A-4
          - README.md
        - bert_uncased_L-10_H-512_A-8
          - README.md
        - bert_uncased_L-10_H-768_A-12
          - README.md
        - bert_uncased_L-12_H-128_A-2
          - README.md
        - bert_uncased_L-12_H-256_A-4
          - README.md
        - bert_uncased_L-12_H-512_A-8
          - README.md
        - bert_uncased_L-12_H-768_A-12
          - README.md
        - bert_uncased_L-2_H-128_A-2
          - README.md
        - bert_uncased_L-2_H-256_A-4
          - README.md
        - bert_uncased_L-2_H-512_A-8
          - README.md
        - bert_uncased_L-2_H-768_A-12
          - README.md
        - bert_uncased_L-4_H-128_A-2
          - README.md
        - bert_uncased_L-4_H-256_A-4
          - README.md
        - bert_uncased_L-4_H-512_A-8
          - README.md
        - bert_uncased_L-4_H-768_A-12
          - README.md
        - bert_uncased_L-6_H-128_A-2
          - README.md
        - bert_uncased_L-6_H-256_A-4
          - README.md
        - bert_uncased_L-6_H-512_A-8
          - README.md
        - bert_uncased_L-6_H-768_A-12
          - README.md
        - bert_uncased_L-8_H-128_A-2
          - README.md
        - bert_uncased_L-8_H-256_A-4
          - README.md
        - bert_uncased_L-8_H-512_A-8
          - README.md
        - bert_uncased_L-8_H-768_A-12
          - README.md
        - electra-base-discriminator
          - README.md
        - electra-base-generator
          - README.md
        - electra-large-discriminator
          - README.md
        - electra-large-generator
          - README.md
        - electra-small-discriminator
          - README.md
        - electra-small-generator
          - README.md
        - reformer-crime-and-punishment
          - README.md
        - reformer-enwik8
          - README.md
      - gpt2-README.md
      - gsarti
        - biobert-nli
          - README.md
        - covidbert-nli
          - README.md
        - scibert-nli
          - README.md
      - healx
        - gpt-2-pubmed-large
          - README.md
        - gpt-2-pubmed-medium
          - README.md
      - henryk
        - bert-base-multilingual-cased-finetuned-dutch-squad2
          - README.md
        - bert-base-multilingual-cased-finetuned-polish-squad1
          - README.md
        - bert-base-multilingual-cased-finetuned-polish-squad2
          - README.md
      - huggingface
        - CodeBERTa-language-id
          - READM
```

3. **Tool call: grep**
Input:
```json
{
  "pattern": "class AdaptiveEmbedding|def resize_token_embeddings|_resize_token_embeddings|set_input_embeddings",
  "searchPath": "/",
  "glob": [
    "*.py",
    "!tests/**"
  ],
  "outputMode": "grouped",
  "headLimit": 300,
  "toolPurpose": "- I want to search production Python files explicitly under the isolated task checkout `/` for Transformer-XL adaptive embeddings and token-resizing hooks."
}
```
Output:
```
{"success":true,"mode":"content","numFiles":64,"numLines":96,"pagination":{"offset":0,"limit":300,"returned":96,"total":96,"hasMore":false},"matchesByFile":{"huggingface__transformers-4759/src/transformers/modeling_tf_utils.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_tf_utils.py","line":206,"content":"def resize_token_embeddings(self, new_num_tokens=None):","matches":["def resize_token_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_tf_utils.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_tf_utils.py","line":246,"content":"def resize_token_embeddings(self, new_num_tokens=None):","matches":["def resize_token_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_tf_gpt2.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_tf_gpt2.py","line":238,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_tf_gpt2.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_tf_gpt2.py","line":244,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_bart.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_bart.py","line":864,"content":"def set_input_embeddings(self, value):","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-5122/src/transformers/modeling_bart.py","line":886,"content":"def resize_token_embeddings(self, new_num_tokens: int) -> nn.Embedding:","matches":["def resize_token_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_tf_t5.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_tf_t5.py","line":533,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_tf_t5.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_tf_t5.py","line":544,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_bart.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_bart.py","line":858,"content":"def set_input_embeddings(self, value):","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-4759/src/transformers/modeling_bart.py","line":880,"content":"def resize_token_embeddings(self, new_num_tokens: int) -> nn.Embedding:","matches":["def resize_token_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_tf_openai.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_tf_openai.py","line":230,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_xlnet.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_xlnet.py","line":654,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_tf_openai.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_tf_openai.py","line":226,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_xlnet.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_xlnet.py","line":593,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_tf_transfo_xl.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_tf_transfo_xl.py","line":471,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_transfo_xl.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_transfo_xl.py","line":392,"content":"class AdaptiveEmbedding(nn.Module):","matches":["class AdaptiveEmbedding"]},{"file":"huggingface__transformers-5122/src/transformers/modeling_transfo_xl.py","line":511,"content":"def resize_token_embeddings(self, new_num_tokens: Optional[int] = None, layer: Optional[int] = -1):","matches":["def resize_token_embeddings"]},{"file":"huggingface__transformers-5122/src/transformers/modeling_transfo_xl.py","line":534,"content":"model_embeds = base_model._resize_token_embeddings(new_num_tokens_layer, layer)","matches":["_resize_token_embeddings"]},{"file":"huggingface__transformers-5122/src/transformers/modeling_transfo_xl.py","line":566,"content":"def _resize_token_embeddings(self, new_num_tokens, layer=-1):","matches":["_resize_token_embeddings"]},{"file":"huggingface__transformers-5122/src/transformers/modeling_transfo_xl.py","line":573,"content":"self.set_input_embeddings(embeddings)","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-5122/src/transformers/modeling_transfo_xl.py","line":701,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_tf_transfo_xl.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_tf_transfo_xl.py","line":468,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-5122/examples/movement-pruning/emmental/modeling_bert_masked.py":[{"file":"huggingface__transformers-5122/examples/movement-pruning/emmental/modeling_bert_masked.py","line":491,"content":"def set_input_embeddings(self, value):","matches":["set_input_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_transfo_xl.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_transfo_xl.py","line":391,"content":"class AdaptiveEmbedding(nn.Module):","matches":["class AdaptiveEmbedding"]},{"file":"huggingface__transformers-4759/src/transformers/modeling_transfo_xl.py","line":621,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_tf_bert.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_tf_bert.py","line":509,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_tf_bert.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_tf_bert.py","line":491,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_tf_ctrl.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_tf_ctrl.py","line":221,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_tf_ctrl.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_tf_ctrl.py","line":216,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_reformer.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_reformer.py","line":1529,"content":"def set_input_embeddings(self, value):","matches":["set_input_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_reformer.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_reformer.py","line":1531,"content":"def set_input_embeddings(self, value):","matches":["set_input_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_tf_albert.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_tf_albert.py","line":501,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_tf_albert.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_tf_albert.py","line":518,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_roberta.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_roberta.py","line":158,"content":"def set_input_embeddings(self, value):","matches":["set_input_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_tf_electra.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_tf_electra.py","line":220,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-5122/templates/adding_a_new_model/modeling_tf_xxx.py":[{"file":"huggingface__transformers-5122/templates/adding_a_new_model/modeling_tf_xxx.py","line":96,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_roberta.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_roberta.py","line":160,"content":"def set_input_embeddings(self, value):","matches":["set_input_embeddings"]}],"huggingface__transformers-4759/templates/adding_a_new_model/modeling_tf_xxx.py":[{"file":"huggingface__transformers-4759/templates/adding_a_new_model/modeling_tf_xxx.py","line":96,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_mmbt.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_mmbt.py","line":273,"content":"def set_input_embeddings(self, value):","matches":["set_input_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_distilbert.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_distilbert.py","line":401,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_t5.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_t5.py","line":651,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-5122/src/transformers/modeling_t5.py","line":865,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-5122/src/transformers/modeling_t5.py","line":867,"content":"self.encoder.set_input_embeddings(new_embeddings)","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-5122/src/transformers/modeling_t5.py","line":868,"content":"self.decoder.set_input_embeddings(new_embeddings)","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-5122/src/transformers/modeling_t5.py","line":995,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-5122/src/transformers/modeling_t5.py","line":997,"content":"self.encoder.set_input_embeddings(new_embeddings)","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-5122/src/transformers/modeling_t5.py","line":998,"content":"self.decoder.set_input_embeddings(new_embeddings)","matches":["set_input_embeddings"]}],"huggingface__transformers-5122/templates/adding_a_new_model/modeling_xxx.py":[{"file":"huggingface__transformers-5122/templates/adding_a_new_model/modeling_xxx.py","line":314,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_gpt2.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_gpt2.py","line":363,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_electra.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_electra.py","line":255,"content":"def set_input_embeddings(self, value):","matches":["set_input_embeddings"]}],"huggingface__transformers-4759/templates/adding_a_new_model/modeling_xxx.py":[{"file":"huggingface__transformers-4759/templates/adding_a_new_model/modeling_xxx.py","line":314,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_tf_distilbert.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_tf_distilbert.py","line":425,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_xlm.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_xlm.py","line":387,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_tf_xlm.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_tf_xlm.py","line":309,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_albert.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_albert.py","line":455,"content":"def set_input_embeddings(self, value):","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-5122/src/transformers/modeling_albert.py","line":458,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_tf_xlnet.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_tf_xlnet.py","line":397,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_ctrl.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_ctrl.py","line":319,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_openai.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_openai.py","line":349,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_bert.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_bert.py","line":636,"content":"def set_input_embeddings(self, value):","matches":["set_input_embeddings"]}],"huggingface__transformers-5122/src/transformers/modeling_utils.py":[{"file":"huggingface__transformers-5122/src/transformers/modeling_utils.py","line":323,"content":"def set_input_embeddings(self, value: nn.Module):","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-5122/src/transformers/modeling_utils.py","line":333,"content":"base_model.set_input_embeddings(value)","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-5122/src/transformers/modeling_utils.py","line":375,"content":"def resize_token_embeddings(self, new_num_tokens: Optional[int] = None):","matches":["def resize_token_embeddings"]},{"file":"huggingface__transformers-5122/src/transformers/modeling_utils.py","line":389,"content":"model_embeds = base_model._resize_token_embeddings(new_num_tokens)","matches":["_resize_token_embeddings"]},{"file":"huggingface__transformers-5122/src/transformers/modeling_utils.py","line":402,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]},{"file":"huggingface__transformers-5122/src/transformers/modeling_utils.py","line":405,"content":"self.set_input_embeddings(new_embeddings)","matches":["set_input_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_bert.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_bert.py","line":625,"content":"def set_input_embeddings(self, value):","matches":["set_input_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_utils.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_utils.py","line":309,"content":"def set_input_embeddings(self, value: nn.Module):","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-4759/src/transformers/modeling_utils.py","line":319,"content":"base_model.set_input_embeddings(value)","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-4759/src/transformers/modeling_utils.py","line":361,"content":"def resize_token_embeddings(self, new_num_tokens: Optional[int] = None):","matches":["def resize_token_embeddings"]},{"file":"huggingface__transformers-4759/src/transformers/modeling_utils.py","line":375,"content":"model_embeds = base_model._resize_token_embeddings(new_num_tokens)","matches":["_resize_token_embeddings"]},{"file":"huggingface__transformers-4759/src/transformers/modeling_utils.py","line":388,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]},{"file":"huggingface__transformers-4759/src/transformers/modeling_utils.py","line":391,"content":"self.set_input_embeddings(new_embeddings)","matches":["set_input_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_openai.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_openai.py","line":346,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]}],"huggingface__transformers-4759/examples/movement-pruning/emmental/modeling_bert_masked.py":[{"file":"huggingface__transformers-4759/examples/movement-pruning/emmental/modeling_bert_masked.py","line":491,"content":"def set_input_embeddings(self, value):","matches":["set_input_embeddings"]}],"huggingface__transformers-5122/tests/test_modeling_common.py":[{"file":"huggingface__transformers-5122/tests/test_modeling_common.py","line":571,"content":"model.set_input_embeddings(torch.nn.Embedding(10, 10))","matches":["set_input_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_mmbt.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_mmbt.py","line":271,"content":"def set_input_embeddings(self, value):","matches":["set_input_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_t5.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_t5.py","line":651,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-4759/src/transformers/modeling_t5.py","line":864,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-4759/src/transformers/modeling_t5.py","line":866,"content":"self.encoder.set_input_embeddings(new_embeddings)","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-4759/src/transformers/modeling_t5.py","line":867,"content":"self.decoder.set_input_embeddings(new_embeddings)","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-4759/src/transformers/modeling_t5.py","line":988,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-4759/src/transformers/modeling_t5.py","line":990,"content":"self.encoder.set_input_embeddings(new_embeddings)","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-4759/src/transformers/modeling_t5.py","line":991,"content":"self.decoder.set_input_embeddings(new_embeddings)","matches":["set_input_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_electra.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_electra.py","line":252,"content":"def set_input_embeddings(self, value):","matches":["set_input_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_xlm.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_xlm.py","line":387,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_ctrl.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_ctrl.py","line":290,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_albert.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_albert.py","line":460,"content":"def set_input_embeddings(self, value):","matches":["set_input_embeddings"]},{"file":"huggingface__transformers-4759/src/transformers/modeling_albert.py","line":463,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_tf_xlnet.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_tf_xlnet.py","line":389,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_tf_electra.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_tf_electra.py","line":213,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_gpt2.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_gpt2.py","line":357,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_tf_xlm.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_tf_xlm.py","line":295,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_distilbert.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_distilbert.py","line":405,"content":"def set_input_embeddings(self, new_embeddings):","matches":["set_input_embeddings"]}],"huggingface__transformers-4759/src/transformers/modeling_tf_distilbert.py":[{"file":"huggingface__transformers-4759/src/transformers/modeling_tf_distilbert.py","line":413,"content":"def _resize_token_embeddings(self, new_num_tokens):","matches":["_resize_token_embeddings"]}],"huggingface__transformers-4759/tests/test_modeling_common.py":[{"file":"huggingface__transformers-4759/tests/test_modeling_common.py","line":547,"content":"model.set_input_embeddings(torch.nn.Embedding(10, 10))","matches":["set_input_embeddings"]}]}}
```

4. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git status --short",
      "cwd": "/",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to inspect the current working-tree status in the isolated task checkout `/` before making changes."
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
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git status --short'
Status: ERROR
─────────────────────────────────────────────────────────────────────────
Output:
Command failed with exit code 128.

--- Full Output ---
fatal: not a git repository (or any of the parent directories): .git
__CMD_FINISHED__ 128
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

5. **Tool call: read_file**
Input:
```json
{
  "fileNames": [
    {
      "fileName": "/running-swe-polybench5/huggingface__transformers-4759/src/transformers/modeling_transfo_xl.py",
      "startLine": 1
    },
    {
      "fileName": "/running-swe-polybench5/huggingface__transformers-4759/src/transformers/modeling_utils.py",
      "startLine": 340
    },
    {
      "fileName": "/running-swe-polybench5/huggingface__transformers-4759/src/transformers/configuration_transfo_xl.py",
      "startLine": 1
    }
  ],
  "toolPurpose": "- I want to read the relevant Transformer-XL model, generic resize utility, and configuration production files strictly within the isolated task checkout `/running-swe-polybench5/huggingface__transformers-4759`."
}
```
Output:
```
{"results":[{"status":"success","message":"\nFile successfully read, file name modeling_transfo_xl.py with file path: enc_file_88jgkl/Documents/running-swe-polybench5/huggingface__transformers-4759/src/transformers/modeling_transfo_xl.py\n\n**File Read Information:**\n- Lines read: 1 to 933 (933 lines)\n- Total lines in file: 933\n- Remaining lines: 0\n\nContent:\n# coding=utf-8\n# Copyright 2018 Google AI, Google Brain and Carnegie Mellon University Authors and the HuggingFace Inc. team.\n# Copyright (c) 2018, NVIDIA CORPORATION.  All rights reserved.\n#\n# Licensed under the Apache License, Version 2.0 (the \"License\");\n# you may not use this file except in compliance with the License.\n# You may obtain a copy of the License at\n#\n#     http://www.apache.org/licenses/LICENSE-2.0\n#\n# Unless required by applicable law or agreed to in writing, software\n# distributed under the License is distributed on an \"AS IS\" BASIS,\n# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n# See the License for the specific language governing permissions and\n# limitations under the License.\n\"\"\" PyTorch Transformer XL model.\n    Adapted from https://github.com/kimiyoung/transformer-xl.\n    In particular https://github.com/kimiyoung/transformer-xl/blob/master/pytorch/mem_transformer.py\n\"\"\"\n\n\nimport logging\n\nimport torch\nimport torch.nn as nn\nimport torch.nn.functional as F\n\nfrom .configuration_transfo_xl import TransfoXLConfig\nfrom .file_utils import add_start_docstrings, add_start_docstrings_to_callable\nfrom .modeling_transfo_xl_utilities import ProjectedAdaptiveLogSoftmax\nfrom .modeling_utils import PreTrainedModel\n\n\nlogger = logging.getLogger(__name__)\n\nTRANSFO_XL_PRETRAINED_MODEL_ARCHIVE_LIST = [\n    \"transfo-xl-wt103\",\n    # See all Transformer XL models at https://huggingface.co/models?filter=transfo-xl\n]\n\n\ndef build_tf_to_pytorch_map(model, config):\n    \"\"\" A map of modules from TF to PyTorch.\n        This time I use a map to keep the PyTorch model as identical to the original PyTorch model as possible.\n    \"\"\"\n    tf_to_pt_map = {}\n\n    if hasattr(model, \"transformer\"):\n        # We are loading in a TransfoXLLMHeadModel => we will load also the Adaptive Softmax\n        tf_to_pt_map.update(\n            {\n                \"transformer/adaptive_softmax/cutoff_0/cluster_W\": model.crit.cluster_weight,\n                \"transformer/adaptive_softmax/cutoff_0/cluster_b\": model.crit.cluster_bias,\n            }\n        )\n        for i, (out_l, proj_l, tie_proj) in enumerate(\n            zip(model.crit.out_layers, model.crit.out_projs, config.tie_projs)\n        ):\n            layer_str = \"transformer/adaptive_softmax/cutoff_%d/\" % i\n            if config.tie_weight:\n                tf_to_pt_map.update({layer_str + \"b\": out_l.bias})\n            else:\n                raise NotImplementedError\n                # I don't think this is implemented in the TF code\n                tf_to_pt_map.update({layer_str + \"lookup_table\": out_l.weight, layer_str + \"b\": out_l.bias})\n            if not tie_proj:\n                tf_to_pt_map.update({layer_str + \"proj\": proj_l})\n        # Now load the rest of the transformer\n        model = model.transformer\n\n    # Embeddings\n    for i, (embed_l, proj_l) in enumerate(zip(model.word_emb.emb_layers, model.word_emb.emb_projs)):\n        layer_str = \"transformer/adaptive_embed/cutoff_%d/\" % i\n        tf_to_pt_map.update({layer_str + \"lookup_table\": embed_l.weight, layer_str + \"proj_W\": proj_l})\n\n    # Transformer blocks\n    for i, b in enumerate(model.layers):\n        layer_str = \"transformer/layer_%d/\" % i\n        tf_to_pt_map.update(\n            {\n                layer_str + \"rel_attn/LayerNorm/gamma\": b.dec_attn.layer_norm.weight,\n                layer_str + \"rel_attn/LayerNorm/beta\": b.dec_attn.layer_norm.bias,\n                layer_str + \"rel_attn/o/kernel\": b.dec_attn.o_net.weight,\n                layer_str + \"rel_attn/qkv/kernel\": b.dec_attn.qkv_net.weight,\n                layer_str + \"rel_attn/r/kernel\": b.dec_attn.r_net.weight,\n                layer_str + \"ff/LayerNorm/gamma\": b.pos_ff.layer_norm.weight,\n                layer_str + \"ff/LayerNorm/beta\": b.pos_ff.layer_norm.bias,\n                layer_str + \"ff/layer_1/kernel\": b.pos_ff.CoreNet[0].weight,\n                layer_str + \"ff/layer_1/bias\": b.pos_ff.CoreNet[0].bias,\n                layer_str + \"ff/layer_2/kernel\": b.pos_ff.CoreNet[3].weight,\n                layer_str + \"ff/layer_2/bias\": b.pos_ff.CoreNet[3].bias,\n            }\n        )\n\n    # Relative positioning biases\n    if config.untie_r:\n        r_r_list = []\n        r_w_list = []\n        for b in model.layers:\n            r_r_list.append(b.dec_attn.r_r_bias)\n            r_w_list.append(b.dec_attn.r_w_bias)\n    else:\n        r_r_list = [model.r_r_bias]\n        r_w_list = [model.r_w_bias]\n    tf_to_pt_map.update({\"transformer/r_r_bias\": r_r_list, \"transformer/r_w_bias\": r_w_list})\n    return tf_to_pt_map\n\n\ndef load_tf_weights_in_transfo_xl(model, config, tf_path):\n    \"\"\" Load tf checkpoints in a pytorch model\n    \"\"\"\n    try:\n        import numpy as np\n        import tensorflow as tf\n    except ImportError:\n        logger.error(\n            \"Loading a TensorFlow models in PyTorch, requires TensorFlow to be installed. Please see \"\n            \"https://www.tensorflow.org/install/ for installation instructions.\"\n        )\n        raise\n    # Build TF to PyTorch weights loading map\n    tf_to_pt_map = build_tf_to_pytorch_map(model, config)\n\n    # Load weights from TF model\n    init_vars = tf.train.list_variables(tf_path)\n    tf_weights = {}\n    for name, shape in init_vars:\n        logger.info(\"Loading TF weight {} with shape {}\".format(name, shape))\n        array = tf.train.load_variable(tf_path, name)\n        tf_weights[name] = array\n\n    for name, pointer in tf_to_pt_map.items():\n        assert name in tf_weights\n        array = tf_weights[name]\n        # adam_v and adam_m are variables used in AdamWeightDecayOptimizer to calculated m and v\n        # which are not required for using pretrained model\n        if \"kernel\" in name or \"proj\" in name:\n            array = np.transpose(array)\n        if (\"r_r_bias\" in name or \"r_w_bias\" in name) and len(pointer) > 1:\n            # Here we will split the TF weights\n            assert len(pointer) == array.shape[0]\n            for i, p_i in enumerate(pointer):\n                arr_i = array[i, ...]\n                try:\n                    assert p_i.shape == arr_i.shape\n                except AssertionError as e:\n                    e.args += (p_i.shape, arr_i.shape)\n                    raise\n                logger.info(\"Initialize PyTorch weight {} for layer {}\".format(name, i))\n                p_i.data = torch.from_numpy(arr_i)\n        else:\n            try:\n                assert pointer.shape == array.shape\n            except AssertionError as e:\n                e.args += (pointer.shape, array.shape)\n                raise\n            logger.info(\"Initialize PyTorch weight {}\".format(name))\n            pointer.data = torch.from_numpy(array)\n        tf_weights.pop(name, None)\n        tf_weights.pop(name + \"/Adam\", None)\n        tf_weights.pop(name + \"/Adam_1\", None)\n\n    logger.info(\"Weights not copied to PyTorch model: {}\".format(\", \".join(tf_weights.keys())))\n    return model\n\n\nclass PositionalEmbedding(nn.Module):\n    def __init__(self, demb):\n        super().__init__()\n\n        self.demb = demb\n\n        inv_freq = 1 / (10000 ** (torch.arange(0.0, demb, 2.0) / demb))\n        self.register_buffer(\"inv_freq\", inv_freq)\n\n    def forward(self, pos_seq, bsz=None):\n        sinusoid_inp = torch.ger(pos_seq, self.inv_freq)\n        pos_emb = torch.cat([sinusoid_inp.sin(), sinusoid_inp.cos()], dim=-1)\n\n        if bsz is not None:\n            return pos_emb[:, None, :].expand(-1, bsz, -1)\n        else:\n            return pos_emb[:, None, :]\n\n\nclass PositionwiseFF(nn.Module):\n    def __init__(self, d_model, d_inner, dropout, pre_lnorm=False, layer_norm_epsilon=1e-5):\n        super().__init__()\n\n        self.d_model = d_model\n        self.d_inner = d_inner\n        self.dropout = dropout\n\n        self.CoreNet = nn.Sequential(\n            nn.Linear(d_model, d_inner),\n            nn.ReLU(inplace=True),\n            nn.Dropout(dropout),\n            nn.Linear(d_inner, d_model),\n            nn.Dropout(dropout),\n        )\n\n        self.layer_norm = nn.LayerNorm(d_model, eps=layer_norm_epsilon)\n\n        self.pre_lnorm = pre_lnorm\n\n    def forward(self, inp):\n        if self.pre_lnorm:\n            # layer normalization + positionwise feed-forward\n            core_out = self.CoreNet(self.layer_norm(inp))\n\n            # residual connection\n            output = core_out + inp\n        else:\n            # positionwise feed-forward\n            core_out = self.CoreNet(inp)\n\n            # residual connection + layer normalization\n            output = self.layer_norm(inp + core_out)\n\n        return output\n\n\nclass RelPartialLearnableMultiHeadAttn(nn.Module):\n    def __init__(\n        self,\n        n_head,\n        d_model,\n        d_head,\n        dropout,\n        dropatt=0,\n        tgt_len=None,\n        ext_len=None,\n        mem_len=None,\n        pre_lnorm=False,\n        r_r_bias=None,\n        r_w_bias=None,\n        output_attentions=False,\n        layer_norm_epsilon=1e-5,\n    ):\n        super().__init__()\n\n        self.output_attentions = output_attentions\n        self.n_head = n_head\n        self.d_model = d_model\n        self.d_head = d_head\n        self.dropout = dropout\n\n        self.qkv_net = nn.Linear(d_model, 3 * n_head * d_head, bias=False)\n\n        self.drop = nn.Dropout(dropout)\n        self.dropatt = nn.Dropout(dropatt)\n        self.o_net = nn.Linear(n_head * d_head, d_model, bias=False)\n\n        self.layer_norm = nn.LayerNorm(d_model, eps=layer_norm_epsilon)\n\n        self.scale = 1 / (d_head ** 0.5)\n\n        self.pre_lnorm = pre_lnorm\n\n        if r_r_bias is None or r_w_bias is None:  # Biases are not shared\n            self.r_r_bias = nn.Parameter(torch.FloatTensor(self.n_head, self.d_head))\n            self.r_w_bias = nn.Parameter(torch.FloatTensor(self.n_head, self.d_head))\n        else:\n            self.r_r_bias = r_r_bias\n            self.r_w_bias = r_w_bias\n\n        self.r_net = nn.Linear(self.d_model, self.n_head * self.d_head, bias=False)\n\n    def _rel_shift(self, x):\n        zero_pad_shape = (x.size(0), 1) + x.size()[2:]\n        zero_pad = torch.zeros(zero_pad_shape, device=x.device, dtype=x.dtype)\n        x_padded = torch.cat([zero_pad, x], dim=1)\n\n        x_padded_shape = (x.size(1) + 1, x.size(0)) + x.size()[2:]\n        x_padded = x_padded.view(*x_padded_shape)\n\n        x = x_padded[1:].view_as(x)\n\n        return x\n\n    def forward(self, w, r, attn_mask=None, mems=None, head_mask=None):\n        qlen, rlen, bsz = w.size(0), r.size(0), w.size(1)\n\n        if mems is not None:\n            cat = torch.cat([mems, w], 0)\n            if self.pre_lnorm:\n                w_heads = self.qkv_net(self.layer_norm(cat))\n            else:\n                w_heads = self.qkv_net(cat)\n            r_head_k = self.r_net(r)\n\n            w_head_q, w_head_k, w_head_v = torch.chunk(w_heads, 3, dim=-1)\n            w_head_q = w_head_q[-qlen:]\n        else:\n            if self.pre_lnorm:\n                w_heads = self.qkv_net(self.layer_norm(w))\n            else:\n                w_heads = self.qkv_net(w)\n            r_head_k = self.r_net(r)\n\n            w_head_q, w_head_k, w_head_v = torch.chunk(w_heads, 3, dim=-1)\n\n        klen = w_head_k.size(0)\n\n        w_head_q = w_head_q.view(qlen, bsz, self.n_head, self.d_head)  # qlen x bsz x n_head x d_head\n        w_head_k = w_head_k.view(klen, bsz, self.n_head, self.d_head)  # qlen x bsz x n_head x d_head\n        w_head_v = w_head_v.view(klen, bsz, self.n_head, self.d_head)  # qlen x bsz x n_head x d_head\n\n        r_head_k = r_head_k.view(rlen, self.n_head, self.d_head)  # qlen x n_head x d_head\n\n        # compute attention score\n        rw_head_q = w_head_q + self.r_w_bias  # qlen x bsz x n_head x d_head\n        AC = torch.einsum(\"ibnd,jbnd->ijbn\", (rw_head_q, w_head_k))  # qlen x klen x bsz x n_head\n\n        rr_head_q = w_head_q + self.r_r_bias\n        BD = torch.einsum(\"ibnd,jnd->ijbn\", (rr_head_q, r_head_k))  # qlen x klen x bsz x n_head\n        BD = self._rel_shift(BD)\n\n        # [qlen x klen x bsz x n_head]\n        attn_score = AC + BD\n        attn_score.mul_(self.scale)\n\n        # compute attention probability\n        if attn_mask is not None and torch.sum(attn_mask).item():\n            attn_mask = attn_mask == 1  # Switch to bool\n            if attn_mask.dim() == 2:\n                if next(self.parameters()).dtype == torch.float16:\n                    attn_score = (\n                        attn_score.float().masked_fill(attn_mask[None, :, :, None], -65000).type_as(attn_score)\n                    )\n                else:\n                    attn_score = attn_score.float().masked_fill(attn_mask[None, :, :, None], -1e30).type_as(attn_score)\n            elif attn_mask.dim() == 3:\n                if next(self.parameters()).dtype == torch.float16:\n                    attn_score = attn_score.float().masked_fill(attn_mask[:, :, :, None], -65000).type_as(attn_score)\n                else:\n                    attn_score = attn_score.float().masked_fill(attn_mask[:, :, :, None], -1e30).type_as(attn_score)\n\n        # [qlen x klen x bsz x n_head]\n        attn_prob = F.softmax(attn_score, dim=1)\n        attn_prob = self.dropatt(attn_prob)\n\n        # Mask heads if we want to\n        if head_mask is not None:\n            attn_prob = attn_prob * head_mask\n\n        # compute attention vector\n        attn_vec = torch.einsum(\"ijbn,jbnd->ibnd\", (attn_prob, w_head_v))\n\n        # [qlen x bsz x n_head x d_head]\n        attn_vec = attn_vec.contiguous().view(attn_vec.size(0), attn_vec.size(1), self.n_head * self.d_head)\n\n        # linear projection\n        attn_out = self.o_net(attn_vec)\n        attn_out = self.drop(attn_out)\n\n        if self.pre_lnorm:\n            # residual connection\n            outputs = [w + attn_out]\n        else:\n            # residual connection + layer normalization\n            outputs = [self.layer_norm(w + attn_out)]\n\n        if self.output_attentions:\n            outputs.append(attn_prob)\n\n        return outputs\n\n\nclass RelPartialLearnableDecoderLayer(nn.Module):\n    def __init__(self, n_head, d_model, d_head, d_inner, dropout, layer_norm_epsilon=1e-5, **kwargs):\n        super().__init__()\n\n        self.dec_attn = RelPartialLearnableMultiHeadAttn(\n            n_head, d_model, d_head, dropout, layer_norm_epsilon=layer_norm_epsilon, **kwargs\n        )\n        self.pos_ff = PositionwiseFF(\n            d_model, d_inner, dropout, pre_lnorm=kwargs.get(\"pre_lnorm\"), layer_norm_epsilon=layer_norm_epsilon\n        )\n\n    def forward(self, dec_inp, r, dec_attn_mask=None, mems=None, head_mask=None):\n\n        attn_outputs = self.dec_attn(dec_inp, r, attn_mask=dec_attn_mask, mems=mems, head_mask=head_mask)\n        ff_output = self.pos_ff(attn_outputs[0])\n\n        outputs = [ff_output] + attn_outputs[1:]\n\n        return outputs\n\n\nclass AdaptiveEmbedding(nn.Module):\n    def __init__(self, n_token, d_embed, d_proj, cutoffs, div_val=1, sample_softmax=False):\n        super().__init__()\n\n        self.n_token = n_token\n        self.d_embed = d_embed\n\n        self.cutoffs = cutoffs + [n_token]\n        self.div_val = div_val\n        self.d_proj = d_proj\n\n        self.emb_scale = d_proj ** 0.5\n\n        self.cutoff_ends = [0] + self.cutoffs\n\n        self.emb_layers = nn.ModuleList()\n        self.emb_projs = nn.ParameterList()\n        if div_val == 1:\n            self.emb_layers.append(nn.Embedding(n_token, d_embed, sparse=sample_softmax > 0))\n            if d_proj != d_embed:\n                self.emb_projs.append(nn.Parameter(torch.FloatTensor(d_proj, d_embed)))\n        else:\n            for i in range(len(self.cutoffs)):\n                l_idx, r_idx = self.cutoff_ends[i], self.cutoff_ends[i + 1]\n                d_emb_i = d_embed // (div_val ** i)\n                self.emb_layers.append(nn.Embedding(r_idx - l_idx, d_emb_i))\n                self.emb_projs.append(nn.Parameter(torch.FloatTensor(d_proj, d_emb_i)))\n\n    def forward(self, inp):\n        if self.div_val == 1:\n            embed = self.emb_layers[0](inp)\n            if self.d_proj != self.d_embed:\n                embed = F.linear(embed, self.emb_projs[0])\n        else:\n            param = next(self.parameters())\n            inp_flat = inp.view(-1)\n            emb_flat = torch.zeros([inp_flat.size(0), self.d_proj], dtype=param.dtype, device=param.device)\n            for i in range(len(self.cutoffs)):\n                l_idx, r_idx = self.cutoff_ends[i], self.cutoff_ends[i + 1]\n\n                mask_i = (inp_flat >= l_idx) & (inp_flat `_ sub-class.\n    Use it as a regular PyTorch Module and refer to the PyTorch documentation for all matter related to general\n    usage and behavior.\n\n    Parameters:\n        config (:class:`~transformers.TransfoXLConfig`): Model configuration class with all the parameters of the model.\n            Initializing with a config file does not load the weights associated with the model, only the configuration.\n            Check out the :meth:`~transformers.PreTrainedModel.from_pretrained` method to load the model weights.\n\"\"\"\n\nTRANSFO_XL_INPUTS_DOCSTRING = r\"\"\"\n    Args:\n        input_ids (:obj:`torch.LongTensor` of shape :obj:`(batch_size, sequence_length)`):\n            Indices of input sequence tokens in the vocabulary.\n\n            Indices can be obtained using :class:`transformers.TransfoXLTokenizer`.\n            See :func:`transformers.PreTrainedTokenizer.encode` and\n            :func:`transformers.PreTrainedTokenizer.encode_plus` for details.\n\n            `What are input IDs? `__\n        mems (:obj:`List[torch.FloatTensor]` of length :obj:`config.n_layers`):\n            Contains pre-computed hidden-states (key and values in the attention blocks) as computed by the model\n            (see `mems` output below). Can be used to speed up sequential decoding. The token ids which have their mems\n            given to this model should not be passed as input ids as they have already been computed.\n        head_mask (:obj:`torch.FloatTensor` of shape :obj:`(num_heads,)` or :obj:`(num_layers, num_heads)`, `optional`, defaults to :obj:`None`):\n            Mask to nullify selected heads of the self-attention modules.\n            Mask values selected in ``[0, 1]``:\n            :obj:`1` indicates the head is **not masked**, :obj:`0` indicates the head is **masked**.\n        inputs_embeds (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length, hidden_size)`, `optional`, defaults to :obj:`None`):\n            Optionally, instead of passing :obj:`input_ids` you can choose to directly pass an embedded representation.\n            This is useful if you want more control over how to convert `input_ids` indices into associated vectors\n            than the model's internal embedding lookup matrix.\n\"\"\"\n\n\n@add_start_docstrings(\n    \"The bare Bert Model transformer outputting raw hidden-states without any specific head on top.\",\n    TRANSFO_XL_START_DOCSTRING,\n)\nclass TransfoXLModel(TransfoXLPreTrainedModel):\n    def __init__(self, config):\n        super().__init__(config)\n        self.output_attentions = config.output_attentions\n        self.output_hidden_states = config.output_hidden_states\n\n        self.n_token = config.vocab_size\n\n        self.d_embed = config.d_embed\n        self.d_model = config.d_model\n        self.n_head = config.n_head\n        self.d_head = config.d_head\n\n        self.word_emb = AdaptiveEmbedding(\n            config.vocab_size, config.d_embed, config.d_model, config.cutoffs, div_val=config.div_val\n        )\n\n        self.drop = nn.Dropout(config.dropout)\n\n        self.n_layer = config.n_layer\n\n        self.tgt_len = config.tgt_len\n        self.mem_len = config.mem_len\n        self.ext_len = config.ext_len\n        self.max_klen = config.tgt_len + config.ext_len + config.mem_len\n\n        self.attn_type = config.attn_type\n\n        if not config.untie_r:\n            self.r_w_bias = nn.Parameter(torch.FloatTensor(self.n_head, self.d_head))\n            self.r_r_bias = nn.Parameter(torch.FloatTensor(self.n_head, self.d_head))\n\n        self.layers = nn.ModuleList()\n        if config.attn_type == 0:  # the default attention\n            for i in range(config.n_layer):\n                self.layers.append(\n                    RelPartialLearnableDecoderLayer(\n                        config.n_head,\n                        config.d_model,\n                        config.d_head,\n                        config.d_inner,\n                        config.dropout,\n                        tgt_len=config.tgt_len,\n                        ext_len=config.ext_len,\n                        mem_len=config.mem_len,\n                        dropatt=config.dropatt,\n                        pre_lnorm=config.pre_lnorm,\n                        r_w_bias=None if config.untie_r else self.r_w_bias,\n                        r_r_bias=None if config.untie_r else self.r_r_bias,\n                        output_attentions=self.output_attentions,\n                        layer_norm_epsilon=config.layer_norm_epsilon,\n                    )\n                )\n        else:  # learnable embeddings and absolute embeddings are not used in our pretrained checkpoints\n            raise NotImplementedError  # Removed them to avoid maintaining dead code\n\n        self.same_length = config.same_length\n        self.clamp_len = config.clamp_len\n\n        if self.attn_type == 0:  # default attention\n            self.pos_emb = PositionalEmbedding(self.d_model)\n        else:  # learnable embeddings and absolute embeddings\n            raise NotImplementedError  # Removed these to avoid maintaining dead code - They are not used in our pretrained checkpoint\n\n        self.init_weights()\n\n    def get_input_embeddings(self):\n        return self.word_emb\n\n    def set_input_embeddings(self, new_embeddings):\n        self.word_emb = new_embeddings\n\n    def backward_compatible(self):\n        self.sample_softmax = -1\n\n    def reset_length(self, tgt_len, ext_len, mem_len):\n        self.tgt_len = tgt_len\n        self.mem_len = mem_len\n        self.ext_len = ext_len\n\n    def _prune_heads(self, heads):\n        logger.info(\"Head pruning is not implemented for Transformer-XL model\")\n        pass\n\n    def init_mems(self, bsz):\n        if self.mem_len > 0:\n            mems = []\n            param = next(self.parameters())\n            for i in range(self.n_layer):\n                empty = torch.zeros(self.mem_len, bsz, self.config.d_model, dtype=param.dtype, device=param.device)\n                mems.append(empty)\n\n            return mems\n        else:\n            return None\n\n    def _update_mems(self, hids, mems, mlen, qlen):\n        # does not deal with None\n        if mems is None:\n            return None\n\n        # mems is not None\n        assert len(hids) == len(mems), \"len(hids) != len(mems)\"\n\n        # There are `mlen + qlen` steps that can be cached into mems\n        # For the next step, the last `ext_len` of the `qlen` tokens\n        # will be used as the extended context. Hence, we only cache\n        # the tokens from `mlen + qlen - self.ext_len - self.mem_len`\n        # to `mlen + qlen - self.ext_len`.\n        with torch.no_grad():\n            new_mems = []\n            end_idx = mlen + max(0, qlen - 0 - self.ext_len)\n            beg_idx = max(0, end_idx - self.mem_len)\n            for i in range(len(hids)):\n\n                cat = torch.cat([mems[i], hids[i]], dim=0)\n                new_mems.append(cat[beg_idx:end_idx].detach())\n\n        return new_mems\n\n    @add_start_docstrings_to_callable(TRANSFO_XL_INPUTS_DOCSTRING)\n    def forward(self, input_ids=None, mems=None, head_mask=None, inputs_embeds=None):\n        r\"\"\"\n    Return:\n        :obj:`tuple(torch.FloatTensor)` comprising various elements depending on the configuration (:class:`~transformers.TransfoXLConfig`) and inputs:\n        last_hidden_state (:obj:`torch.FloatTensor` of shape :obj:`(batch_size, sequence_length, hidden_size)`):\n            Sequence of hidden-states at the last layer of the model.\n        mems (:obj:`List[torch.FloatTensor]` of length :obj:`config.n_layers`):\n            Contains pre-computed hidden-states (key and values in the attention blocks).\n            Can be used (see `mems` input) to speed up sequential decoding. The token ids which have their past given to this model\n            should not be passed as input ids as they have already been computed.\n        hidden_states (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``config.output_hidden_states=True``):\n            Tuple of :obj:`torch.FloatTensor` (one for the output of the embeddings + one for the output of each layer)\n            of shape :obj:`(batch_size, sequence_length, hidden_size)`.\n\n            Hidden-states of the model at the output of each layer plus the initial embedding outputs.\n        attentions (:obj:`tuple(torch.FloatTensor)`, `optional`, returned when ``config.output_attentions=True``):\n            Tuple of :obj:`torch.FloatTensor` (one for each layer) of shape\n            :obj:`(batch_size, num_heads, sequence_length, sequence_length)`.\n\n            Attentions weights after the attention softmax, used to compute the weighted average in the self-attention\n            heads.\n\n    Examples::\n\n        from transformers import TransfoXLTokenizer, TransfoXLModel\n        import torch\n\n        tokenizer = TransfoXLTokenizer.from_pretrained('transfo-xl-wt103')\n        model = TransfoXLModel.from_pretrained('transfo-xl-wt103')\n        input_ids = torch.tensor(tokenizer.encode(\"Hello, my dog is cute\", add_special_tokens=True)).unsqueeze(0)  # Batch size 1\n        outputs = model(input_ids)\n        last_hidden_states, mems = outputs[:2]\n\n        \"\"\"\n        # the original code for Transformer-XL used shapes [len, bsz] but we want a unified interface in the library\n        # so we transpose here from shape [bsz, len] to shape [len, bsz]\n        if input_ids is not None and inputs_embeds is not None:\n            raise ValueError(\"You cannot specify both input_ids and inputs_embeds at the same time\")\n        elif input_ids is not None:\n            input_ids = input_ids.transpose(0, 1).contiguous()\n            qlen, bsz = input_ids.size()\n        elif inputs_embeds is not None:\n            inputs_embeds = inputs_embeds.transpose(0, 1).contiguous()\n            qlen, bsz = inputs_embeds.shape[0], inputs_embeds.shape[1]\n        else:\n            raise ValueError(\"You have to specify either input_ids or inputs_embeds\")\n\n        if mems is None:\n            mems = self.init_mems(bsz)\n\n        # Prepare head mask if needed\n        # 1.0 in head_mask indicate we keep the head\n        # attention_probs has shape bsz x n_heads x N x N\n        # input head_mask has shape [num_heads] or [num_hidden_layers x num_heads] (a head_mask for each layer)\n        # and head_mask is converted to shape [num_hidden_layers x qlen x klen x bsz x n_head]\n        if head_mask is not None:\n            if head_mask.dim() == 1:\n                head_mask = head_mask.unsqueeze(0).unsqueeze(0).unsqueeze(0).unsqueeze(0)\n                head_mask = head_mask.expand(self.n_layer, -1, -1, -1, -1)\n            elif head_mask.dim() == 2:\n                head_mask = head_mask.unsqueeze(1).unsqueeze(1).unsqueeze(1)\n            head_mask = head_mask.to(\n                dtype=next(self.parameters()).dtype\n            )  # switch to fload if need + fp16 compatibility\n        else:\n            head_mask = [None] * self.n_layer\n\n        if inputs_embeds is not None:\n            word_emb = inputs_embeds\n        else:\n            word_emb = self.word_emb(input_ids)\n\n        mlen = mems[0].size(0) if mems is not None else 0\n        klen = mlen + qlen\n        if self.same_length:\n            all_ones = word_emb.new_ones((qlen, klen), dtype=torch.uint8)\n            mask_len = klen - self.mem_len\n            if mask_len > 0:\n                mask_shift_len = qlen - mask_len\n            else:\n                mask_shift_len = qlen\n            dec_attn_mask = (torch.triu(all_ones, 1 + mlen) + torch.tril(all_ones, -mask_shift_len))[:, :, None]  # -1\n        else:\n            dec_attn_mask = torch.triu(word_emb.new_ones((qlen, klen), dtype=torch.uint8), diagonal=1 + mlen)[\n                :, :, None\n            ]\n\n        hids = []\n        attentions = []\n        if self.attn_type == 0:  # default\n            pos_seq = torch.arange(klen - 1, -1, -1.0, device=word_emb.device, dtype=word_emb.dtype)\n            if self.clamp_len > 0:\n                pos_seq.clamp_(max=self.clamp_len)\n            pos_emb = self.pos_emb(pos_seq)\n\n            core_out = self.drop(word_emb)\n            pos_emb = self.drop(pos_emb)\n\n            for i, layer in enumerate(self.layers):\n                hids.append(core_out)\n                mems_i = None if mems is None else mems[i]\n                layer_outputs = layer(\n                    core_out, pos_emb, dec_attn_mask=dec_attn_mask, mems=mems_i, head_mask=head_mask[i]\n                )\n                core_out = layer_outputs[0]\n                if self.output_attentions:\n                    attentions.append(layer_outputs[1])\n        else:  # learnable embeddings and absolute embeddings\n            raise NotImplementedError  # Removed these to avoid maintaining dead code - They are not used in our pretrained checkpoint\n\n        core_out = self.drop(core_out)\n\n        new_mems = self._update_mems(hids, mems, mlen, qlen)\n\n        # We transpose back here to shape [bsz, len, hidden_dim]\n        outputs = [core_out.transpose(0, 1).contiguous(), new_mems]\n        if self.output_hidden_states:\n            # Add last layer and transpose to library standard shape [bsz, len, hidden_dim]\n            hids.append(core_out)\n            hids = list(t.transpose(0, 1).contiguous() for t in hids)\n            outputs.append(hids)\n        if self.output_attentions:\n            # Transpose to library standard shape [bsz, n_heads, query_seq_len, key_seq_len]\n            attentions = list(t.permute(2, 3, 0, 1).contiguous() for t in attentions)\n            outputs.append(attentions)\n\n        return outputs  # last hidden state, new_mems, (all hidden states), (all attentions)\n\n\n@add_start_docstrings(\n    \"\"\"The Transformer-XL Model with a language modeling head on top\n    (adaptive softmax with weights tied to the adaptive input embeddings)\"\"\",\n    TRANSFO_XL_START_DOCSTRING,\n)\nclass TransfoXLLMHeadModel(TransfoXLPreTrainedModel):\n    def __init__(self, config):\n        super().__init__(config)\n        self.transformer = TransfoXLModel(config)\n        self.sample_softmax = config.sample_softmax\n\n        assert (\n            self.sample_softmax  0:\n            return self.out_layer\n        else:\n            return self.crit.out_layers[-1]\n\n    def prepare_inputs_for_generation(self, input_ids, past, **model_kwargs):\n        inputs = {\"input_ids\": input_ids}\n\n        # if past is defined in model kwargs then use it for faster decoding\n        if past:\n            inputs[\"mems\"] = past\n\n        return inputs\n\n","fileReadMetaData":{"startLine":1,"endLine":933,"totalLines":933,"remainingLines":0},"updatedFilePath":"/Users/mandixit5/Documents/running-swe-polybench5/huggingface__transformers-4759/src/transformers/modeling_transfo_xl.py"},{"status":"success","message":"\nFile successfully read, file name modeling_utils.py with file path: enc_file_88jgkl/Documents/running-swe-polybench5/huggingface__transformers-4759/src/transformers/modeling_utils.py\n\n**File Read Information:**\n- Lines read: 340 to 2204 (1865 lines)\n- Total lines in file: 2204\n- Remaining lines: 0\n\nContent:\n        if output_embeddings is not None:\n            self._tie_or_clone_weights(output_embeddings, self.get_input_embeddings())\n\n    def _tie_or_clone_weights(self, output_embeddings, input_embeddings):\n        \"\"\" Tie or clone module weights depending of whether we are using TorchScript or not\n        \"\"\"\n        if self.config.torchscript:\n            output_embeddings.weight = nn.Parameter(input_embeddings.weight.clone())\n        else:\n            output_embeddings.weight = input_embeddings.weight\n\n        if getattr(output_embeddings, \"bias\", None) is not None:\n            output_embeddings.bias.data = torch.nn.functional.pad(\n                output_embeddings.bias.data,\n                (0, output_embeddings.weight.shape[0] - output_embeddings.bias.shape[0],),\n                \"constant\",\n                0,\n            )\n        if hasattr(output_embeddings, \"out_features\") and hasattr(input_embeddings, \"num_embeddings\"):\n            output_embeddings.out_features = input_embeddings.num_embeddings\n\n    def resize_token_embeddings(self, new_num_tokens: Optional[int] = None):\n        \"\"\" Resize input token embeddings matrix of the model if new_num_tokens != config.vocab_size.\n        Take care of tying weights embeddings afterwards if the model class has a `tie_weights()` method.\n\n        Arguments:\n\n            new_num_tokens: (`optional`) int:\n                New number of tokens in the embedding matrix. Increasing the size will add newly initialized vectors at the end. Reducing the size will remove vectors from the end.\n                If not provided or None: does nothing and just returns a pointer to the input tokens ``torch.nn.Embeddings`` Module of the model.\n\n        Return: ``torch.nn.Embeddings``\n            Pointer to the input tokens Embeddings Module of the model\n        \"\"\"\n        base_model = getattr(self, self.base_model_prefix, self)  # get the base model if needed\n        model_embeds = base_model._resize_token_embeddings(new_num_tokens)\n        if new_num_tokens is None:\n            return model_embeds\n\n        # Update base model and current model config\n        self.config.vocab_size = new_num_tokens\n        base_model.vocab_size = new_num_tokens\n\n        # Tie weights again if needed\n        self.tie_weights()\n\n        return model_embeds\n\n    def _resize_token_embeddings(self, new_num_tokens):\n        old_embeddings = self.get_input_embeddings()\n        new_embeddings = self._get_resized_embeddings(old_embeddings, new_num_tokens)\n        self.set_input_embeddings(new_embeddings)\n        return self.get_input_embeddings()\n\n    def _get_resized_embeddings(\n        self, old_embeddings: torch.nn.Embedding, new_num_tokens: Optional[int] = None\n    ) -> torch.nn.Embedding:\n        \"\"\" Build a resized Embedding Module from a provided token Embedding Module.\n            Increasing the size will add newly initialized vectors at the end\n            Reducing the size will remove vectors from the end\n\n        Args:\n            old_embeddings: ``torch.nn.Embedding``\n                Old embeddings to be resized.\n            new_num_tokens: (`optional`) int\n                New number of tokens in the embedding matrix.\n                Increasing the size will add newly initialized vectors at the end\n                Reducing the size will remove vectors from the end\n                If not provided or None: return the provided token Embedding Module.\n        Return: ``torch.nn.Embedding``\n            Pointer to the resized Embedding Module or the old Embedding Module if new_num_tokens is None\n        \"\"\"\n        if new_num_tokens is None:\n            return old_embeddings\n\n        old_num_tokens, old_embedding_dim = old_embeddings.weight.size()\n        if old_num_tokens == new_num_tokens:\n            return old_embeddings\n\n        # Build new embeddings\n        new_embeddings = nn.Embedding(new_num_tokens, old_embedding_dim)\n        new_embeddings.to(old_embeddings.weight.device)\n\n        # initialize all new embeddings (in particular added tokens)\n        self._init_weights(new_embeddings)\n\n        # Copy token embeddings from the previous weights\n        num_tokens_to_copy = min(old_num_tokens, new_num_tokens)\n        new_embeddings.weight.data[:num_tokens_to_copy, :] = old_embeddings.weight.data[:num_tokens_to_copy, :]\n\n        return new_embeddings\n\n    def init_weights(self):\n        \"\"\" Initialize and prunes weights if needed. \"\"\"\n        # Initialize weights\n        self.apply(self._init_weights)\n\n        # Prune heads if needed\n        if self.config.pruned_heads:\n            self.prune_heads(self.config.pruned_heads)\n\n        # Tie weights if needed\n        self.tie_weights()\n\n    def prune_heads(self, heads_to_prune: Dict):\n        \"\"\" Prunes heads of the base model.\n\n            Arguments:\n\n                heads_to_prune: dict with keys being selected layer indices (`int`) and associated values being the list of heads to prune in said layer (list of `int`).\n                E.g. {1: [0, 2], 2: [2, 3]} will prune heads 0 and 2 on layer 1 and heads 2 and 3 on layer 2.\n        \"\"\"\n        # save new sets of pruned heads as union of previously stored pruned heads and newly pruned heads\n        for layer, heads in heads_to_prune.items():\n            union_heads = set(self.config.pruned_heads.get(layer, [])) | set(heads)\n            self.config.pruned_heads[layer] = list(union_heads)  # Unfortunately we have to store it as list for JSON\n\n        self.base_model._prune_heads(heads_to_prune)\n\n    def save_pretrained(self, save_directory):\n        \"\"\" Save a model and its configuration file to a directory, so that it\n            can be re-loaded using the `:func:`~transformers.PreTrainedModel.from_pretrained`` class method.\n\n            Arguments:\n                save_directory: directory to which to save.\n        \"\"\"\n        assert os.path.isdir(\n            save_directory\n        ), \"Saving path should be a directory where the model and configuration can be saved\"\n\n        # Only save the model itself if we are using distributed training\n        model_to_save = self.module if hasattr(self, \"module\") else self\n\n        # Attach architecture to the config\n        model_to_save.config.architectures = [model_to_save.__class__.__name__]\n\n        # If we save using the predefined names, we can load using `from_pretrained`\n        output_model_file = os.path.join(save_directory, WEIGHTS_NAME)\n\n        if getattr(self.config, \"xla_device\", False):\n            import torch_xla.core.xla_model as xm\n\n            if xm.is_master_ordinal():\n                # Save configuration file\n                model_to_save.config.save_pretrained(save_directory)\n            # xm.save takes care of saving only from master\n            xm.save(model_to_save.state_dict(), output_model_file)\n        else:\n            model_to_save.config.save_pretrained(save_directory)\n            torch.save(model_to_save.state_dict(), output_model_file)\n\n        logger.info(\"Model weights saved in {}\".format(output_model_file))\n\n    @classmethod\n    def from_pretrained(cls, pretrained_model_name_or_path, *model_args, **kwargs):\n        r\"\"\"Instantiate a pretrained pytorch model from a pre-trained model configuration.\n\n        The model is set in evaluation mode by default using ``model.eval()`` (Dropout modules are deactivated)\n        To train the model, you should first set it back in training mode with ``model.train()``\n\n        The warning ``Weights from XXX not initialized from pretrained model`` means that the weights of XXX do not come pre-trained with the rest of the model.\n        It is up to you to train those weights with a downstream fine-tuning task.\n\n        The warning ``Weights from XXX not used in YYY`` means that the layer XXX is not used by YYY, therefore those weights are discarded.\n\n        Parameters:\n            pretrained_model_name_or_path: either:\n              - a string with the `shortcut name` of a pre-trained model to load from cache or download, e.g.: ``bert-base-uncased``.\n              - a string with the `identifier name` of a pre-trained model that was user-uploaded to our S3, e.g.: ``dbmdz/bert-base-german-cased``.\n              - a path to a `directory` containing model weights saved using :func:`~transformers.PreTrainedModel.save_pretrained`, e.g.: ``./my_model_directory/``.\n              - a path or url to a `tensorflow index checkpoint file` (e.g. `./tf_model/model.ckpt.index`). In this case, ``from_tf`` should be set to True and a configuration object should be provided as ``config`` argument. This loading path is slower than converting the TensorFlow checkpoint in a PyTorch model using the provided conversion scripts and loading the PyTorch model afterwards.\n              - None if you are both providing the configuration and state dictionary (resp. with keyword arguments ``config`` and ``state_dict``)\n\n            model_args: (`optional`) Sequence of positional arguments:\n                All remaning positional arguments will be passed to the underlying model's ``__init__`` method\n\n            config: (`optional`) one of:\n                - an instance of a class derived from :class:`~transformers.PretrainedConfig`, or\n                - a string valid as input to :func:`~transformers.PretrainedConfig.from_pretrained()`\n                Configuration for the model to use instead of an automatically loaded configuation. Configuration can be automatically loaded when:\n                    - the model is a model provided by the library (loaded with the ``shortcut-name`` string of a pretrained model), or\n                    - the model was saved using :func:`~transformers.PreTrainedModel.save_pretrained` and is reloaded by suppling the save directory.\n                    - the model is loaded by suppling a local directory as ``pretrained_model_name_or_path`` and a configuration JSON file named `config.json` is found in the directory.\n\n            state_dict: (`optional`) dict:\n                an optional state dictionnary for the model to use instead of a state dictionary loaded from saved weights file.\n                This option can be used if you want to create a model from a pretrained configuration but load your own weights.\n                In this case though, you should check if using :func:`~transformers.PreTrainedModel.save_pretrained` and :func:`~transformers.PreTrainedModel.from_pretrained` is not a simpler option.\n\n            cache_dir: (`optional`) string:\n                Path to a directory in which a downloaded pre-trained model\n                configuration should be cached if the standard cache should not be used.\n\n            force_download: (`optional`) boolean, default False:\n                Force to (re-)download the model weights and configuration files and override the cached versions if they exists.\n\n            resume_download: (`optional`) boolean, default False:\n                Do not delete incompletely recieved file. Attempt to resume the download if such a file exists.\n\n            proxies: (`optional`) dict, default None:\n                A dictionary of proxy servers to use by protocol or endpoint, e.g.: {'http': 'foo.bar:3128', 'http://hostname': 'foo.bar:4012'}.\n                The proxies are used on each request.\n\n            output_loading_info: (`optional`) boolean:\n                Set to ``True`` to also return a dictionnary containing missing keys, unexpected keys and error messages.\n\n            kwargs: (`optional`) Remaining dictionary of keyword arguments:\n                Can be used to update the configuration object (after it being loaded) and initiate the model. (e.g. ``output_attention=True``). Behave differently depending on whether a `config` is provided or automatically loaded:\n\n                - If a configuration is provided with ``config``, ``**kwargs`` will be directly passed to the underlying model's ``__init__`` method (we assume all relevant updates to the configuration have already been done)\n                - If a configuration is not provided, ``kwargs`` will be first passed to the configuration class initialization function (:func:`~transformers.PretrainedConfig.from_pretrained`). Each key of ``kwargs`` that corresponds to a configuration attribute will be used to override said attribute with the supplied ``kwargs`` value. Remaining keys that do not correspond to any configuration attribute will be passed to the underlying model's ``__init__`` function.\n\n        Examples::\n\n            # For example purposes. Not runnable.\n            model = BertModel.from_pretrained('bert-base-uncased')    # Download model and configuration from S3 and cache.\n            model = BertModel.from_pretrained('./test/saved_model/')  # E.g. model was saved using `save_pretrained('./test/saved_model/')`\n            model = BertModel.from_pretrained('bert-base-uncased', output_attention=True)  # Update configuration during loading\n            assert model.config.output_attention == True\n            # Loading from a TF checkpoint file instead of a PyTorch model (slower)\n            config = BertConfig.from_json_file('./tf_model/my_tf_model_config.json')\n            model = BertModel.from_pretrained('./tf_model/my_tf_checkpoint.ckpt.index', from_tf=True, config=config)\n\n        \"\"\"\n        config = kwargs.pop(\"config\", None)\n        state_dict = kwargs.pop(\"state_dict\", None)\n        cache_dir = kwargs.pop(\"cache_dir\", None)\n        from_tf = kwargs.pop(\"from_tf\", False)\n        force_download = kwargs.pop(\"force_download\", False)\n        resume_download = kwargs.pop(\"resume_download\", False)\n        proxies = kwargs.pop(\"proxies\", None)\n        output_loading_info = kwargs.pop(\"output_loading_info\", False)\n        local_files_only = kwargs.pop(\"local_files_only\", False)\n        use_cdn = kwargs.pop(\"use_cdn\", True)\n\n        # Load config if we don't provide a configuration\n        if not isinstance(config, PretrainedConfig):\n            config_path = config if config is not None else pretrained_model_name_or_path\n            config, model_kwargs = cls.config_class.from_pretrained(\n                config_path,\n                *model_args,\n                cache_dir=cache_dir,\n                return_unused_kwargs=True,\n                force_download=force_download,\n                resume_download=resume_download,\n                proxies=proxies,\n                local_files_only=local_files_only,\n                **kwargs,\n            )\n        else:\n            model_kwargs = kwargs\n\n        # Load model\n        if pretrained_model_name_or_path is not None:\n            if os.path.isdir(pretrained_model_name_or_path):\n                if from_tf and os.path.isfile(os.path.join(pretrained_model_name_or_path, TF_WEIGHTS_NAME + \".index\")):\n                    # Load from a TF 1.0 checkpoint\n                    archive_file = os.path.join(pretrained_model_name_or_path, TF_WEIGHTS_NAME + \".index\")\n                elif from_tf and os.path.isfile(os.path.join(pretrained_model_name_or_path, TF2_WEIGHTS_NAME)):\n                    # Load from a TF 2.0 checkpoint\n                    archive_file = os.path.join(pretrained_model_name_or_path, TF2_WEIGHTS_NAME)\n                elif os.path.isfile(os.path.join(pretrained_model_name_or_path, WEIGHTS_NAME)):\n                    # Load from a PyTorch checkpoint\n                    archive_file = os.path.join(pretrained_model_name_or_path, WEIGHTS_NAME)\n                else:\n                    raise EnvironmentError(\n                        \"Error no file named {} found in directory {} or `from_tf` set to False\".format(\n                            [WEIGHTS_NAME, TF2_WEIGHTS_NAME, TF_WEIGHTS_NAME + \".index\"],\n                            pretrained_model_name_or_path,\n                        )\n                    )\n            elif os.path.isfile(pretrained_model_name_or_path) or is_remote_url(pretrained_model_name_or_path):\n                archive_file = pretrained_model_name_or_path\n            elif os.path.isfile(pretrained_model_name_or_path + \".index\"):\n                assert (\n                    from_tf\n                ), \"We found a TensorFlow checkpoint at {}, please set from_tf to True to load from this checkpoint\".format(\n                    pretrained_model_name_or_path + \".index\"\n                )\n                archive_file = pretrained_model_name_or_path + \".index\"\n            else:\n                archive_file = hf_bucket_url(\n                    pretrained_model_name_or_path,\n                    filename=(TF2_WEIGHTS_NAME if from_tf else WEIGHTS_NAME),\n                    use_cdn=use_cdn,\n                )\n\n            try:\n                # Load from URL or cache if already cached\n                resolved_archive_file = cached_path(\n                    archive_file,\n                    cache_dir=cache_dir,\n                    force_download=force_download,\n                    proxies=proxies,\n                    resume_download=resume_download,\n                    local_files_only=local_files_only,\n                )\n                if resolved_archive_file is None:\n                    raise EnvironmentError\n            except EnvironmentError:\n                msg = (\n                    f\"Can't load weights for '{pretrained_model_name_or_path}'. Make sure that:\\n\\n\"\n                    f\"- '{pretrained_model_name_or_path}' is a correct model identifier listed on 'https://huggingface.co/models'\\n\\n\"\n                    f\"- or '{pretrained_model_name_or_path}' is the correct path to a directory containing a file named one of {WEIGHTS_NAME}, {TF2_WEIGHTS_NAME}, {TF_WEIGHTS_NAME}.\\n\\n\"\n                )\n                raise EnvironmentError(msg)\n\n            if resolved_archive_file == archive_file:\n                logger.info(\"loading weights file {}\".format(archive_file))\n            else:\n                logger.info(\"loading weights file {} from cache at {}\".format(archive_file, resolved_archive_file))\n        else:\n            resolved_archive_file = None\n\n        # Instantiate model.\n        model = cls(config, *model_args, **model_kwargs)\n\n        if state_dict is None and not from_tf:\n            try:\n                state_dict = torch.load(resolved_archive_file, map_location=\"cpu\")\n            except Exception:\n                raise OSError(\n                    \"Unable to load weights from pytorch checkpoint file. \"\n                    \"If you tried to load a PyTorch model from a TF 2.0 checkpoint, please set from_tf=True. \"\n                )\n\n        missing_keys = []\n        unexpected_keys = []\n        error_msgs = []\n\n        if from_tf:\n            if resolved_archive_file.endswith(\".index\"):\n                # Load from a TensorFlow 1.X checkpoint - provided by original authors\n                model = cls.load_tf_weights(model, config, resolved_archive_file[:-6])  # Remove the '.index'\n            else:\n                # Load from our TensorFlow 2.0 checkpoints\n                try:\n                    from transformers import load_tf2_checkpoint_in_pytorch_model\n\n                    model = load_tf2_checkpoint_in_pytorch_model(model, resolved_archive_file, allow_missing_keys=True)\n                except ImportError:\n                    logger.error(\n                        \"Loading a TensorFlow model in PyTorch, requires both PyTorch and TensorFlow to be installed. Please see \"\n                        \"https://pytorch.org/ and https://www.tensorflow.org/install/ for installation instructions.\"\n                    )\n                    raise\n        else:\n            # Convert old format to new format if needed from a PyTorch state_dict\n            old_keys = []\n            new_keys = []\n            for key in state_dict.keys():\n                new_key = None\n                if \"gamma\" in key:\n                    new_key = key.replace(\"gamma\", \"weight\")\n                if \"beta\" in key:\n                    new_key = key.replace(\"beta\", \"bias\")\n                if new_key:\n                    old_keys.append(key)\n                    new_keys.append(new_key)\n            for old_key, new_key in zip(old_keys, new_keys):\n                state_dict[new_key] = state_dict.pop(old_key)\n\n            # copy state_dict so _load_from_state_dict can modify it\n            metadata = getattr(state_dict, \"_metadata\", None)\n            state_dict = state_dict.copy()\n            if metadata is not None:\n                state_dict._metadata = metadata\n\n            # PyTorch's `_load_from_state_dict` does not copy parameters in a module's descendants\n            # so we need to apply the function recursively.\n            def load(module: nn.Module, prefix=\"\"):\n                local_metadata = {} if metadata is None else metadata.get(prefix[:-1], {})\n                module._load_from_state_dict(\n                    state_dict, prefix, local_metadata, True, missing_keys, unexpected_keys, error_msgs,\n                )\n                for name, child in module._modules.items():\n                    if child is not None:\n                        load(child, prefix + name + \".\")\n\n            # Make sure we are able to load base models as well as derived models (with heads)\n            start_prefix = \"\"\n            model_to_load = model\n            has_prefix_module = any(s.startswith(cls.base_model_prefix) for s in state_dict.keys())\n            if not hasattr(model, cls.base_model_prefix) and has_prefix_module:\n                start_prefix = cls.base_model_prefix + \".\"\n            if hasattr(model, cls.base_model_prefix) and not has_prefix_module:\n                model_to_load = getattr(model, cls.base_model_prefix)\n\n            load(model_to_load, prefix=start_prefix)\n\n            if model.__class__.__name__ != model_to_load.__class__.__name__:\n                base_model_state_dict = model_to_load.state_dict().keys()\n                head_model_state_dict_without_base_prefix = [\n                    key.split(cls.base_model_prefix + \".\")[-1] for key in model.state_dict().keys()\n                ]\n\n                missing_keys.extend(head_model_state_dict_without_base_prefix - base_model_state_dict)\n\n            if len(missing_keys) > 0:\n                logger.info(\n                    \"Weights of {} not initialized from pretrained model: {}\".format(\n                        model.__class__.__name__, missing_keys\n                    )\n                )\n            if len(unexpected_keys) > 0:\n                logger.info(\n                    \"Weights from pretrained model not used in {}: {}\".format(\n                        model.__class__.__name__, unexpected_keys\n                    )\n                )\n            if len(error_msgs) > 0:\n                raise RuntimeError(\n                    \"Error(s) in loading state_dict for {}:\\n\\t{}\".format(\n                        model.__class__.__name__, \"\\n\\t\".join(error_msgs)\n                    )\n                )\n        model.tie_weights()  # make sure token embedding weights are still tied if needed\n\n        # Set model in evaluation mode to deactivate DropOut modules by default\n        model.eval()\n\n        if output_loading_info:\n            loading_info = {\n                \"missing_keys\": missing_keys,\n                \"unexpected_keys\": unexpected_keys,\n                \"error_msgs\": error_msgs,\n            }\n            return model, loading_info\n\n        if hasattr(config, \"xla_device\") and config.xla_device:\n            import torch_xla.core.xla_model as xm\n\n            model = xm.send_cpu_data_to_device(model, xm.xla_device())\n            model.to(xm.xla_device())\n\n        return model\n\n    def prepare_inputs_for_generation(self, input_ids, **kwargs):\n        return {\"input_ids\": input_ids}\n\n    def prepare_logits_for_generation(self, logits, **kwargs):\n        return logits\n\n    def _use_cache(self, outputs, use_cache):\n        \"\"\"During generation, decide whether to pass the `past` variable to the next forward pass.\"\"\"\n        if len(outputs)  torch.LongTensor:\n        r\"\"\" Generates sequences for models with a LM head. The method currently supports greedy decoding, beam-search decoding, sampling with temperature, sampling with top-k or nucleus sampling.\n\n        Adapted in part from `Facebook's XLM beam search code`_.\n\n        .. _`Facebook's XLM beam search code`:\n           https://github.com/facebookresearch/XLM/blob/9e6f6814d17be4fe5b15f2e6c43eb2b2d76daeb4/src/model/transformer.py#L529\n\n\n        Parameters:\n\n            input_ids: (`optional`) `torch.LongTensor` of shape `(batch_size, sequence_length)`\n                The sequence used as a prompt for the generation. If `None` the method initializes\n                it as an empty `torch.LongTensor` of shape `(1,)`.\n\n            max_length: (`optional`) int\n                The max length of the sequence to be generated.  Between `min_length` and infinity. Default to 20.\n\n            min_length: (`optional`) int\n                The min length of the sequence to be generated.  Between 0 and infinity. Default to 0.\n\n            do_sample: (`optional`) bool\n                If set to `False` greedy decoding is used. Otherwise sampling is used. Defaults to `False` as defined in `configuration_utils.PretrainedConfig`.\n\n            early_stopping: (`optional`) bool\n                if set to `True` beam search is stopped when at least `num_beams` sentences finished per batch. Defaults to `False` as defined in `configuration_utils.PretrainedConfig`.\n\n            num_beams: (`optional`) int\n                Number of beams for beam search. Must be between 1 and infinity. 1 means no beam search. Default to 1.\n\n            temperature: (`optional`) float\n                The value used to module the next token probabilities. Must be strictly positive. Default to 1.0.\n\n            top_k: (`optional`) int\n                The number of highest probability vocabulary tokens to keep for top-k-filtering. Between 1 and infinity. Default to 50.\n\n            top_p: (`optional`) float\n                The cumulative probability of parameter highest probability vocabulary tokens to keep for nucleus sampling. Must be between 0 and 1. Default to 1.\n\n            repetition_penalty: (`optional`) float\n                The parameter for repetition penalty. Between 1.0 and infinity. 1.0 means no penalty. Default to 1.0.\n\n            pad_token_id: (`optional`) int\n                Padding token. Default to specicic model pad_token_id or None if it does not exist.\n\n            bos_token_id: (`optional`) int\n                BOS token. Defaults to `bos_token_id` as defined in the models config.\n\n            eos_token_id: (`optional`) int\n                EOS token. Defaults to `eos_token_id` as defined in the models config.\n\n            length_penalty: (`optional`) float\n                Exponential penalty to the length. Default to 1.\n\n            no_repeat_ngram_size: (`optional`) int\n                If set to int > 0, all ngrams of size `no_repeat_ngram_size` can only occur once.\n            bad_words_ids: (`optional`) list of lists of int\n                `bad_words_ids` contains tokens that are not allowed to be generated. In order to get the tokens of the words that should not appear in the generated text, use `tokenizer.encode(bad_word, add_prefix_space=True)`.\n\n            num_return_sequences: (`optional`) int\n                The number of independently computed returned sequences for each element in the batch. Default to 1.\n\n            attention_mask (`optional`) obj: `torch.LongTensor` of same shape as `input_ids`\n                Mask to avoid performing attention on padding token indices.\n                Mask values selected in ``[0, 1]``:\n                ``1`` for tokens that are NOT MASKED, ``0`` for MASKED tokens.\n                Defaults to `None`.\n\n                `What are attention masks? `__\n\n            decoder_start_token_id=None: (`optional`) int\n                If an encoder-decoder model starts decoding with a different token than BOS.\n                Defaults to `None` and is changed to `BOS` later.\n\n            use_cache: (`optional`) bool\n                If `use_cache` is True, past key values are used to speed up decoding if applicable to model. Defaults to `True`.\n\n            model_specific_kwargs: (`optional`) dict\n                Additional model specific kwargs will be forwarded to the `forward` function of the model.\n\n        Return:\n\n            output: `torch.LongTensor` of shape `(batch_size * num_return_sequences, sequence_length)`\n                sequence_length is either equal to max_length or shorter if all batches finished early due to the `eos_token_id`\n\n        Examples::\n\n            tokenizer = AutoTokenizer.from_pretrained('distilgpt2')   # Initialize tokenizer\n            model = AutoModelWithLMHead.from_pretrained('distilgpt2')    # Download model and configuration from S3 and cache.\n            outputs = model.generate(max_length=40)  # do greedy decoding\n            print('Generated: {}'.format(tokenizer.decode(outputs[0], skip_special_tokens=True)))\n\n            tokenizer = AutoTokenizer.from_pretrained('openai-gpt')   # Initialize tokenizer\n            model = AutoModelWithLMHead.from_pretrained('openai-gpt')    # Download model and configuration from S3 and cache.\n            input_context = 'The dog'\n            input_ids = tokenizer.encode(input_context, return_tensors='pt')  # encode input context\n            outputs = model.generate(input_ids=input_ids, num_beams=5, num_return_sequences=3, temperature=1.5)  # generate 3 independent sequences using beam search decoding (5 beams) with sampling from initial context 'The dog'\n            for i in range(3): #  3 output sequences were generated\n                print('Generated {}: {}'.format(i, tokenizer.decode(outputs[i], skip_special_tokens=True)))\n\n            tokenizer = AutoTokenizer.from_pretrained('distilgpt2')   # Initialize tokenizer\n            model = AutoModelWithLMHead.from_pretrained('distilgpt2')    # Download model and configuration from S3 and cache.\n            input_context = 'The dog'\n            input_ids = tokenizer.encode(input_context, return_tensors='pt')  # encode input context\n            outputs = model.generate(input_ids=input_ids, max_length=40, temperature=0.7, num_return_sequences=3)  # 3 generate sequences using by sampling\n            for i in range(3): #  3 output sequences were generated\n                print('Generated {}: {}'.format(i, tokenizer.decode(outputs[i], skip_special_tokens=True)))\n\n            tokenizer = AutoTokenizer.from_pretrained('ctrl')   # Initialize tokenizer\n            model = AutoModelWithLMHead.from_pretrained('ctrl')    # Download model and configuration from S3 and cache.\n            input_context = 'Legal My neighbor is'  # \"Legal\" is one of the control codes for ctrl\n            input_ids = tokenizer.encode(input_context, return_tensors='pt')  # encode input context\n            outputs = model.generate(input_ids=input_ids, max_length=50, temperature=0.7, repetition_penalty=1.2)  # generate sequences\n            print('Generated: {}'.format(tokenizer.decode(outputs[0], skip_special_tokens=True)))\n\n            tokenizer = AutoTokenizer.from_pretrained('gpt2')   # Initialize tokenizer\n            model = AutoModelWithLMHead.from_pretrained('gpt2')    # Download model and configuration from S3 and cache.\n            input_context = 'My cute dog'  # \"Legal\" is one of the control codes for ctrl\n            bad_words_ids = [tokenizer.encode(bad_word, add_prefix_space=True) for bad_word in ['idiot', 'stupid', 'shut up']]\n            input_ids = tokenizer.encode(input_context, return_tensors='pt')  # encode input context\n            outputs = model.generate(input_ids=input_ids, max_length=100, do_sample=True, bad_words_ids=bad_words_ids)  # generate sequences without allowing bad_words to be generated\n        \"\"\"\n\n        # We cannot generate if the model does not have a LM head\n        if self.get_output_embeddings() is None:\n            raise AttributeError(\n                \"You tried to generate sequences with a model that does not have a LM Head.\"\n                \"Please use another model class (e.g. `OpenAIGPTLMHeadModel`, `XLNetLMHeadModel`, `GPT2LMHeadModel`, `CTRLLMHeadModel`, `T5WithLMHeadModel`, `TransfoXLLMHeadModel`, `XLMWithLMHeadModel`, `BartForConditionalGeneration` )\"\n            )\n\n        max_length = max_length if max_length is not None else self.config.max_length\n        min_length = min_length if min_length is not None else self.config.min_length\n        do_sample = do_sample if do_sample is not None else self.config.do_sample\n        early_stopping = early_stopping if early_stopping is not None else self.config.early_stopping\n        use_cache = use_cache if use_cache is not None else self.config.use_cache\n        num_beams = num_beams if num_beams is not None else self.config.num_beams\n        temperature = temperature if temperature is not None else self.config.temperature\n        top_k = top_k if top_k is not None else self.config.top_k\n        top_p = top_p if top_p is not None else self.config.top_p\n        repetition_penalty = repetition_penalty if repetition_penalty is not None else self.config.repetition_penalty\n        bos_token_id = bos_token_id if bos_token_id is not None else self.config.bos_token_id\n        pad_token_id = pad_token_id if pad_token_id is not None else self.config.pad_token_id\n        eos_token_id = eos_token_id if eos_token_id is not None else self.config.eos_token_id\n        length_penalty = length_penalty if length_penalty is not None else self.config.length_penalty\n        no_repeat_ngram_size = (\n            no_repeat_ngram_size if no_repeat_ngram_size is not None else self.config.no_repeat_ngram_size\n        )\n        bad_words_ids = bad_words_ids if bad_words_ids is not None else self.config.bad_words_ids\n        num_return_sequences = (\n            num_return_sequences if num_return_sequences is not None else self.config.num_return_sequences\n        )\n        decoder_start_token_id = (\n            decoder_start_token_id if decoder_start_token_id is not None else self.config.decoder_start_token_id\n        )\n\n        if input_ids is not None:\n            batch_size = input_ids.shape[0]  # overriden by the input batch_size\n        else:\n            batch_size = 1\n\n        assert isinstance(max_length, int) and max_length > 0, \"`max_length` should be a strictly positive integer.\"\n        assert isinstance(min_length, int) and min_length >= 0, \"`min_length` should be a positive integer.\"\n        assert isinstance(do_sample, bool), \"`do_sample` should be a boolean.\"\n        assert isinstance(early_stopping, bool), \"`early_stopping` should be a boolean.\"\n        assert isinstance(use_cache, bool), \"`use_cache` should be a boolean.\"\n        assert isinstance(num_beams, int) and num_beams > 0, \"`num_beams` should be a strictly positive integer.\"\n        assert temperature > 0, \"`temperature` should be strictly positive.\"\n        assert isinstance(top_k, int) and top_k >= 0, \"`top_k` should be a positive integer.\"\n        assert 0 = 1.0, \"`repetition_penalty` should be >= 1.\"\n        assert input_ids is not None or (\n            isinstance(bos_token_id, int) and bos_token_id >= 0\n        ), \"If input_ids is not defined, `bos_token_id` should be a positive integer.\"\n        assert pad_token_id is None or (\n            isinstance(pad_token_id, int) and (pad_token_id >= 0)\n        ), \"`pad_token_id` should be a positive integer.\"\n        assert (eos_token_id is None) or (\n            isinstance(eos_token_id, int) and (eos_token_id >= 0)\n        ), \"`eos_token_id` should be a positive integer.\"\n        assert length_penalty > 0, \"`length_penalty` should be strictly positive.\"\n        assert (\n            isinstance(no_repeat_ngram_size, int) and no_repeat_ngram_size >= 0\n        ), \"`no_repeat_ngram_size` should be a positive integer.\"\n        assert (\n            isinstance(num_return_sequences, int) and num_return_sequences > 0\n        ), \"`num_return_sequences` should be a strictly positive integer.\"\n        assert (\n            bad_words_ids is None or isinstance(bad_words_ids, list) and isinstance(bad_words_ids[0], list)\n        ), \"`bad_words_ids` is either `None` or a list of lists of tokens that should not be generated\"\n\n        if input_ids is None:\n            assert isinstance(bos_token_id, int) and bos_token_id >= 0, (\n                \"you should either supply a context to complete as `input_ids` input \"\n                \"or a `bos_token_id` (integer >= 0) as a first token to start the generation.\"\n            )\n            input_ids = torch.full(\n                (batch_size, 1), bos_token_id, dtype=torch.long, device=next(self.parameters()).device,\n            )\n        else:\n            assert input_ids.dim() == 2, \"Input prompt should be of shape (batch_size, sequence length).\"\n\n        # not allow to duplicate outputs when greedy decoding\n        if do_sample is False:\n            if num_beams == 1:\n                # no_beam_search greedy generation conditions\n                assert (\n                    num_return_sequences == 1\n                ), \"Greedy decoding will always produce the same output for num_beams == 1 and num_return_sequences > 1. Please set num_return_sequences = 1\"\n\n            else:\n                # beam_search greedy generation conditions\n                assert (\n                    num_beams >= num_return_sequences\n                ), \"Greedy beam search decoding cannot return more sequences than it has beams. Please set num_beams >= num_return_sequences\"\n\n        # create attention mask if necessary\n        # TODO (PVP): this should later be handled by the forward fn() in each model in the future see PR 3140\n        if (attention_mask is None) and (pad_token_id is not None) and (pad_token_id in input_ids):\n            attention_mask = input_ids.ne(pad_token_id).long()\n        elif attention_mask is None:\n            attention_mask = input_ids.new_ones(input_ids.shape)\n\n        # set pad_token_id to eos_token_id if not set. Important that this is done after\n        # attention_mask is created\n        if pad_token_id is None and eos_token_id is not None:\n            logger.warning(\n                \"Setting `pad_token_id` to {} (first `eos_token_id`) to generate sequence\".format(eos_token_id)\n            )\n            pad_token_id = eos_token_id\n\n        # current position and vocab size\n        if hasattr(self.config, \"vocab_size\"):\n            vocab_size = self.config.vocab_size\n        elif (\n            self.config.is_encoder_decoder\n            and hasattr(self.config, \"decoder\")\n            and hasattr(self.config.decoder, \"vocab_size\")\n        ):\n            vocab_size = self.config.decoder.vocab_size\n\n        # set effective batch size and effective batch multiplier according to do_sample\n        if do_sample:\n            effective_batch_size = batch_size * num_return_sequences\n            effective_batch_mult = num_return_sequences\n        else:\n            effective_batch_size = batch_size\n            effective_batch_mult = 1\n\n        if self.config.is_encoder_decoder:\n            if decoder_start_token_id is None:\n                decoder_start_token_id = bos_token_id\n\n            assert (\n                decoder_start_token_id is not None\n            ), \"decoder_start_token_id or bos_token_id has to be defined for encoder-decoder generation\"\n            assert hasattr(self, \"get_encoder\"), \"{} should have a 'get_encoder' function defined\".format(self)\n            assert callable(self.get_encoder), \"{} should be a method\".format(self.get_encoder)\n\n            # get encoder and store encoder outputs\n            encoder = self.get_encoder()\n\n            encoder_outputs: tuple = encoder(input_ids, attention_mask=attention_mask)\n\n        # Expand input ids if num_beams > 1 or num_return_sequences > 1\n        if num_return_sequences > 1 or num_beams > 1:\n            input_ids_len = input_ids.shape[-1]\n            input_ids = input_ids.unsqueeze(1).expand(batch_size, effective_batch_mult * num_beams, input_ids_len)\n            attention_mask = attention_mask.unsqueeze(1).expand(\n                batch_size, effective_batch_mult * num_beams, input_ids_len\n            )\n\n            input_ids = input_ids.contiguous().view(\n                effective_batch_size * num_beams, input_ids_len\n            )  # shape: (batch_size * num_return_sequences * num_beams, cur_len)\n            attention_mask = attention_mask.contiguous().view(\n                effective_batch_size * num_beams, input_ids_len\n            )  # shape: (batch_size * num_return_sequences * num_beams, cur_len)\n\n        if self.config.is_encoder_decoder:\n            # create empty decoder_input_ids\n            input_ids = torch.full(\n                (effective_batch_size * num_beams, 1),\n                decoder_start_token_id,\n                dtype=torch.long,\n                device=next(self.parameters()).device,\n            )\n            cur_len = 1\n\n            assert (\n                batch_size == encoder_outputs[0].shape[0]\n            ), f\"expected encoder_outputs[0] to have 1st dimension bs={batch_size}, got {encoder_outputs[0].shape[0]} \"\n\n            # expand batch_idx to assign correct encoder output for expanded input_ids (due to num_beams > 1 and num_return_sequences > 1)\n            expanded_batch_idxs = (\n                torch.arange(batch_size)\n                .view(-1, 1)\n                .repeat(1, num_beams * effective_batch_mult)\n                .view(-1)\n                .to(input_ids.device)\n            )\n            # expand encoder_outputs\n            encoder_outputs = (encoder_outputs[0].index_select(0, expanded_batch_idxs), *encoder_outputs[1:])\n\n        else:\n            encoder_outputs = None\n            cur_len = input_ids.shape[-1]\n\n        if num_beams > 1:\n            output = self._generate_beam_search(\n                input_ids,\n                cur_len=cur_len,\n                max_length=max_length,\n                min_length=min_length,\n                do_sample=do_sample,\n                early_stopping=early_stopping,\n                temperature=temperature,\n                top_k=top_k,\n                top_p=top_p,\n                repetition_penalty=repetition_penalty,\n                no_repeat_ngram_size=no_repeat_ngram_size,\n                bad_words_ids=bad_words_ids,\n                bos_token_id=bos_token_id,\n                pad_token_id=pad_token_id,\n                decoder_start_token_id=decoder_start_token_id,\n                eos_token_id=eos_token_id,\n                batch_size=effective_batch_size,\n                num_return_sequences=num_return_sequences,\n                length_penalty=length_penalty,\n                num_beams=num_beams,\n                vocab_size=vocab_size,\n                encoder_outputs=encoder_outputs,\n                attention_mask=attention_mask,\n                use_cache=use_cache,\n                model_specific_kwargs=model_specific_kwargs,\n            )\n        else:\n            output = self._generate_no_beam_search(\n                input_ids,\n                cur_len=cur_len,\n                max_length=max_length,\n                min_length=min_length,\n                do_sample=do_sample,\n                temperature=temperature,\n                top_k=top_k,\n                top_p=top_p,\n                repetition_penalty=repetition_penalty,\n                no_repeat_ngram_size=no_repeat_ngram_size,\n                bad_words_ids=bad_words_ids,\n                bos_token_id=bos_token_id,\n                pad_token_id=pad_token_id,\n                decoder_start_token_id=decoder_start_token_id,\n                eos_token_id=eos_token_id,\n                batch_size=effective_batch_size,\n                encoder_outputs=encoder_outputs,\n                attention_mask=attention_mask,\n                use_cache=use_cache,\n                model_specific_kwargs=model_specific_kwargs,\n            )\n\n        return output\n\n    def _generate_no_beam_search(\n        self,\n        input_ids,\n        cur_len,\n        max_length,\n        min_length,\n        do_sample,\n        temperature,\n        top_k,\n        top_p,\n        repetition_penalty,\n        no_repeat_ngram_size,\n        bad_words_ids,\n        bos_token_id,\n        pad_token_id,\n        eos_token_id,\n        decoder_start_token_id,\n        batch_size,\n        encoder_outputs,\n        attention_mask,\n        use_cache,\n        model_specific_kwargs,\n    ):\n        \"\"\" Generate sequences for each example without beam search (num_beams == 1).\n            All returned sequence are generated independantly.\n        \"\"\"\n        # length of generated sentences / unfinished sentences\n        unfinished_sents = input_ids.new(batch_size).fill_(1)\n        sent_lengths = input_ids.new(batch_size).fill_(max_length)\n\n        past = encoder_outputs  # defined for encoder-decoder models, None for decoder-only models\n\n        while cur_len  0:\n                # calculate a list of banned tokens to prevent repetitively generating the same ngrams\n                # from fairseq: https://github.com/pytorch/fairseq/blob/a07cb6f40480928c9e0548b737aadd36ee66ac76/fairseq/sequence_generator.py#L345\n                banned_tokens = calc_banned_ngram_tokens(input_ids, batch_size, no_repeat_ngram_size, cur_len)\n                for batch_idx in range(batch_size):\n                    next_token_logits[batch_idx, banned_tokens[batch_idx]] = -float(\"inf\")\n\n            if bad_words_ids is not None:\n                # calculate a list of banned tokens according to bad words\n                banned_tokens = calc_banned_bad_words_ids(input_ids, bad_words_ids)\n\n                for batch_idx in range(batch_size):\n                    next_token_logits[batch_idx, banned_tokens[batch_idx]] = -float(\"inf\")\n\n            # set eos token prob to zero if min_length is not reached\n            if eos_token_id is not None and cur_len  more likely to sample low probability tokens)\n                if temperature != 1.0:\n                    next_token_logits = next_token_logits / temperature\n                # Top-p/top-k filtering\n                next_token_logits = top_k_top_p_filtering(next_token_logits, top_k=top_k, top_p=top_p)\n                # Sample\n                probs = F.softmax(next_token_logits, dim=-1)\n                next_token = torch.multinomial(probs, num_samples=1).squeeze(1)\n            else:\n                # Greedy decoding\n                next_token = torch.argmax(next_token_logits, dim=-1)\n\n            # update generations and finished sentences\n            if eos_token_id is not None:\n                # pad finished sentences if eos_token_id exist\n                tokens_to_add = next_token * unfinished_sents + (pad_token_id) * (1 - unfinished_sents)\n            else:\n                tokens_to_add = next_token\n\n            # add token and increase length by one\n            input_ids = torch.cat([input_ids, tokens_to_add.unsqueeze(-1)], dim=-1)\n            cur_len = cur_len + 1\n\n            if eos_token_id is not None:\n                eos_in_sents = tokens_to_add == eos_token_id\n                # if sentence is unfinished and the token to add is eos, sent_lengths is filled with current length\n                is_sents_unfinished_and_token_to_add_is_eos = unfinished_sents.mul(eos_in_sents.long()).bool()\n                sent_lengths.masked_fill_(is_sents_unfinished_and_token_to_add_is_eos, cur_len)\n                # unfinished_sents is set to zero if eos in sentence\n                unfinished_sents.mul_((~eos_in_sents).long())\n\n            # stop when there is a  in each sentence, or if we exceed the maximul length\n            if unfinished_sents.max() == 0:\n                break\n\n            # extend attention_mask for new generated input if only decoder\n            if self.config.is_encoder_decoder is False:\n                attention_mask = torch.cat(\n                    [attention_mask, attention_mask.new_ones((attention_mask.shape[0], 1))], dim=-1\n                )\n\n        # if there are different sentences lengths in the batch, some batches have to be padded\n        if sent_lengths.min().item() != sent_lengths.max().item():\n            assert pad_token_id is not None, \"`Pad_token_id` has to be defined if batches have different lengths\"\n            # finished sents are filled with pad_token\n            decoded = input_ids.new(batch_size, sent_lengths.max().item()).fill_(pad_token_id)\n        else:\n            decoded = input_ids\n\n        for hypo_idx, hypo in enumerate(input_ids):\n            decoded[hypo_idx, : sent_lengths[hypo_idx]] = hypo[: sent_lengths[hypo_idx]]\n\n        return decoded\n\n    def _generate_beam_search(\n        self,\n        input_ids,\n        cur_len,\n        max_length,\n        min_length,\n        do_sample,\n        early_stopping,\n        temperature,\n        top_k,\n        top_p,\n        repetition_penalty,\n        no_repeat_ngram_size,\n        bad_words_ids,\n        bos_token_id,\n        pad_token_id,\n        eos_token_id,\n        decoder_start_token_id,\n        batch_size,\n        num_return_sequences,\n        length_penalty,\n        num_beams,\n        vocab_size,\n        encoder_outputs,\n        attention_mask,\n        use_cache,\n        model_specific_kwargs,\n    ):\n        \"\"\" Generate sequences for each example with beam search.\n        \"\"\"\n\n        # generated hypotheses\n        generated_hyps = [\n            BeamHypotheses(num_beams, max_length, length_penalty, early_stopping=early_stopping)\n            for _ in range(batch_size)\n        ]\n\n        # scores for each sentence in the beam\n        beam_scores = torch.zeros((batch_size, num_beams), dtype=torch.float, device=input_ids.device)\n\n        # for greedy decoding it is made sure that only tokens of the first beam are considered to avoid sampling the exact same tokens three times\n        if do_sample is False:\n            beam_scores[:, 1:] = -1e9\n        beam_scores = beam_scores.view(-1)  # shape (batch_size * num_beams,)\n\n        # cache compute states\n        past = encoder_outputs  # defined for encoder-decoder models, None for decoder-only models\n\n        # done sentences\n        done = [False for _ in range(batch_size)]\n\n        while cur_len  0:\n                # calculate a list of banned tokens to prevent repetitively generating the same ngrams\n                num_batch_hypotheses = batch_size * num_beams\n                # from fairseq: https://github.com/pytorch/fairseq/blob/a07cb6f40480928c9e0548b737aadd36ee66ac76/fairseq/sequence_generator.py#L345\n                banned_batch_tokens = calc_banned_ngram_tokens(\n                    input_ids, num_batch_hypotheses, no_repeat_ngram_size, cur_len\n                )\n                for i, banned_tokens in enumerate(banned_batch_tokens):\n                    scores[i, banned_tokens] = -float(\"inf\")\n\n            if bad_words_ids is not None:\n                # calculate a list of banned tokens according to bad words\n                banned_tokens = calc_banned_bad_words_ids(input_ids, bad_words_ids)\n\n                for i, banned_tokens in enumerate(banned_tokens):\n                    scores[i, banned_tokens] = -float(\"inf\")\n\n            assert scores.shape == (batch_size * num_beams, vocab_size), \"Shapes of scores: {} != {}\".format(\n                scores.shape, (batch_size * num_beams, vocab_size)\n            )\n\n            if do_sample:\n                _scores = scores + beam_scores[:, None].expand_as(scores)  # (batch_size * num_beams, vocab_size)\n                # Top-p/top-k filtering\n                _scores = top_k_top_p_filtering(\n                    _scores, top_k=top_k, top_p=top_p, min_tokens_to_keep=2\n                )  # (batch_size * num_beams, vocab_size)\n                # re-organize to group the beam together to sample from all beam_idxs\n                _scores = _scores.contiguous().view(\n                    batch_size, num_beams * vocab_size\n                )  # (batch_size, num_beams * vocab_size)\n\n                # Sample 2 next tokens for each beam (so we have some spare tokens and match output of greedy beam search)\n                probs = F.softmax(_scores, dim=-1)\n                next_tokens = torch.multinomial(probs, num_samples=2 * num_beams)  # (batch_size, num_beams * 2)\n                # Compute next scores\n                next_scores = torch.gather(_scores, -1, next_tokens)  # (batch_size, num_beams * 2)\n                # sort the sampled vector to make sure that the first num_beams samples are the best\n                next_scores, next_scores_indices = torch.sort(next_scores, descending=True, dim=1)\n                next_tokens = torch.gather(next_tokens, -1, next_scores_indices)  # (batch_size, num_beams * 2)\n\n            else:\n                next_scores = scores + beam_scores[:, None].expand_as(scores)  # (batch_size * num_beams, vocab_size)\n\n                # re-organize to group the beam together (we are keeping top hypothesis accross beams)\n                next_scores = next_scores.view(\n                    batch_size, num_beams * vocab_size\n                )  # (batch_size, num_beams * vocab_size)\n\n                next_scores, next_tokens = torch.topk(next_scores, 2 * num_beams, dim=1, largest=True, sorted=True)\n\n            assert next_scores.size() == next_tokens.size() == (batch_size, 2 * num_beams)\n\n            # next batch beam content\n            next_batch_beam = []\n\n            # for each sentence\n            for batch_idx in range(batch_size):\n\n                # if we are done with this sentence\n                if done[batch_idx]:\n                    assert (\n                        len(generated_hyps[batch_idx]) >= num_beams\n                    ), \"Batch can only be done if at least {} beams have been generated\".format(num_beams)\n                    assert (\n                        eos_token_id is not None and pad_token_id is not None\n                    ), \"generated beams >= num_beams -> eos_token_id and pad_token have to be defined\"\n                    next_batch_beam.extend([(0, pad_token_id, 0)] * num_beams)  # pad the batch\n                    continue\n\n                # next sentence beam content\n                next_sent_beam = []\n\n                # next tokens for this sentence\n                for beam_token_rank, (beam_token_id, beam_token_score) in enumerate(\n                    zip(next_tokens[batch_idx], next_scores[batch_idx])\n                ):\n                    # get beam and token IDs\n                    beam_id = beam_token_id // vocab_size\n                    token_id = beam_token_id % vocab_size\n\n                    effective_beam_id = batch_idx * num_beams + beam_id\n                    # add to generated hypotheses if end of sentence or last iteration\n                    if (eos_token_id is not None) and (token_id.item() == eos_token_id):\n                        # if beam_token does not belong to top num_beams tokens, it should not be added\n                        is_beam_token_worse_than_top_num_beams = beam_token_rank >= num_beams\n                        if is_beam_token_worse_than_top_num_beams:\n                            continue\n                        generated_hyps[batch_idx].add(\n                            input_ids[effective_beam_id].clone(), beam_token_score.item(),\n                        )\n                    else:\n                        # add next predicted token if it is not eos_token\n                        next_sent_beam.append((beam_token_score, token_id, effective_beam_id))\n\n                    # the beam for next step is full\n                    if len(next_sent_beam) == num_beams:\n                        break\n\n                # Check if were done so that we can save a pad step if all(done)\n                done[batch_idx] = done[batch_idx] or generated_hyps[batch_idx].is_done(\n                    next_scores[batch_idx].max().item(), cur_len=cur_len\n                )\n\n                # update next beam content\n                assert len(next_sent_beam) == num_beams, \"Beam should always be full\"\n                next_batch_beam.extend(next_sent_beam)\n                assert len(next_batch_beam) == num_beams * (batch_idx + 1)\n\n            # stop when we are done with each sentence\n            if all(done):\n                break\n\n            # sanity check / prepare next batch\n            assert len(next_batch_beam) == batch_size * num_beams\n            beam_scores = beam_scores.new([x[0] for x in next_batch_beam])\n            beam_tokens = input_ids.new([x[1] for x in next_batch_beam])\n            beam_idx = input_ids.new([x[2] for x in next_batch_beam])\n\n            # re-order batch and update current length\n            input_ids = input_ids[beam_idx, :]\n            input_ids = torch.cat([input_ids, beam_tokens.unsqueeze(1)], dim=-1)\n            cur_len = cur_len + 1\n\n            # re-order internal states\n            if past is not None:\n                past = self._reorder_cache(past, beam_idx)\n\n            # extend attention_mask for new generated input if only decoder\n            if self.config.is_encoder_decoder is False:\n                attention_mask = torch.cat(\n                    [attention_mask, attention_mask.new_ones((attention_mask.shape[0], 1))], dim=-1\n                )\n\n        # finalize all open beam hypotheses and end to generated hypotheses\n        for batch_idx in range(batch_size):\n            if done[batch_idx]:\n                continue\n\n            # test that beam scores match previously calculated scores if not eos and batch_idx not done\n            if eos_token_id is not None and all(\n                (token_id % vocab_size).item() != eos_token_id for token_id in next_tokens[batch_idx]\n            ):\n                assert torch.all(\n                    next_scores[batch_idx, :num_beams] == beam_scores.view(batch_size, num_beams)[batch_idx]\n                ), \"If batch_idx is not done, final next scores: {} have to equal to accumulated beam_scores: {}\".format(\n                    next_scores[:, :num_beams][batch_idx], beam_scores.view(batch_size, num_beams)[batch_idx],\n                )\n\n            # need to add best num_beams hypotheses to generated hyps\n            for beam_id in range(num_beams):\n                effective_beam_id = batch_idx * num_beams + beam_id\n                final_score = beam_scores[effective_beam_id].item()\n                final_tokens = input_ids[effective_beam_id]\n                generated_hyps[batch_idx].add(final_tokens, final_score)\n\n        # depending on whether greedy generation is wanted or not define different output_batch_size and output_num_return_sequences_per_batch\n        output_batch_size = batch_size if do_sample else batch_size * num_return_sequences\n        output_num_return_sequences_per_batch = 1 if do_sample else num_return_sequences\n\n        # select the best hypotheses\n        sent_lengths = input_ids.new(output_batch_size)\n        best = []\n\n        # retrieve best hypotheses\n        for i, hypotheses in enumerate(generated_hyps):\n            sorted_hyps = sorted(hypotheses.beams, key=lambda x: x[0])\n            for j in range(output_num_return_sequences_per_batch):\n                effective_batch_idx = output_num_return_sequences_per_batch * i + j\n                best_hyp = sorted_hyps.pop()[1]\n                sent_lengths[effective_batch_idx] = len(best_hyp)\n                best.append(best_hyp)\n\n        # shorter batches are filled with pad_token\n        if sent_lengths.min().item() != sent_lengths.max().item():\n            assert pad_token_id is not None, \"`Pad_token_id` has to be defined\"\n            sent_max_len = min(sent_lengths.max().item() + 1, max_length)\n            decoded = input_ids.new(output_batch_size, sent_max_len).fill_(pad_token_id)\n\n            # fill with hypothesis and eos_token_id if necessary\n            for i, hypo in enumerate(best):\n                decoded[i, : sent_lengths[i]] = hypo\n                if sent_lengths[i]  Tuple[Tensor]:\n        return tuple(layer_past.index_select(1, beam_idx) for layer_past in past)\n\n\ndef calc_banned_ngram_tokens(prev_input_ids: Tensor, num_hypos: int, no_repeat_ngram_size: int, cur_len: int) -> None:\n    \"\"\"Copied from fairseq for no_repeat_ngram in beam_search\"\"\"\n    if cur_len + 1  Iterable[int]:\n    banned_tokens = []\n\n    def _tokens_match(prev_tokens, tokens):\n        if len(tokens) == 0:\n            # if bad word tokens is just one token always ban it\n            return True\n        if len(tokens) > len(prev_input_ids):\n            # if bad word tokens are longer then prev input_ids they can't be equal\n            return False\n\n        if prev_tokens[-len(tokens) :] == tokens:\n            # if tokens match\n            return True\n        else:\n            return False\n\n    for prev_input_ids_slice in prev_input_ids:\n        banned_tokens_slice = []\n\n        for banned_token_seq in bad_words_ids:\n            assert len(banned_token_seq) > 0, \"Banned words token sequences {} cannot have an empty list\".format(\n                bad_words_ids\n            )\n\n            if _tokens_match(prev_input_ids_slice.tolist(), banned_token_seq[:-1]) is False:\n                # if tokens do not match continue\n                continue\n\n            banned_tokens_slice.append(banned_token_seq[-1])\n\n        banned_tokens.append(banned_tokens_slice)\n\n    return banned_tokens\n\n\ndef top_k_top_p_filtering(\n    logits: Tensor,\n    top_k: int = 0,\n    top_p: float = 1.0,\n    filter_value: float = -float(\"Inf\"),\n    min_tokens_to_keep: int = 1,\n) -> Tensor:\n    \"\"\" Filter a distribution of logits using top-k and/or nucleus (top-p) filtering\n        Args:\n            logits: logits distribution shape (batch size, vocabulary size)\n            if top_k > 0: keep only top k tokens with highest probability (top-k filtering).\n            if top_p = top_p (nucleus filtering).\n                Nucleus filtering is described in Holtzman et al. (http://arxiv.org/abs/1904.09751)\n            Make sure we keep at least min_tokens_to_keep per batch example in the output\n        From: https://gist.github.com/thomwolf/1a5a29f6962089e871b94cbd09daf317\n    \"\"\"\n    if top_k > 0:\n        top_k = min(max(top_k, min_tokens_to_keep), logits.size(-1))  # Safety check\n        # Remove all tokens with a probability less than the last token of the top-k\n        indices_to_remove = logits  top_p\n        if min_tokens_to_keep > 1:\n            # Keep at least min_tokens_to_keep (set to min_tokens_to_keep-1 because we add the first one below)\n            sorted_indices_to_remove[..., :min_tokens_to_keep] = 0\n        # Shift the indices to the right to keep also the first token above the threshold\n        sorted_indices_to_remove[..., 1:] = sorted_indices_to_remove[..., :-1].clone()\n        sorted_indices_to_remove[..., 0] = 0\n\n        # scatter sorted tensors to original indexing\n        indices_to_remove = sorted_indices_to_remove.scatter(1, sorted_indices, sorted_indices_to_remove)\n        logits[indices_to_remove] = filter_value\n    return logits\n\n\nclass BeamHypotheses(object):\n    def __init__(self, num_beams, max_length, length_penalty, early_stopping):\n        \"\"\"\n        Initialize n-best list of hypotheses.\n        \"\"\"\n        self.max_length = max_length - 1  # ignoring bos_token\n        self.length_penalty = length_penalty\n        self.early_stopping = early_stopping\n        self.num_beams = num_beams\n        self.beams = []\n        self.worst_score = 1e9\n\n    def __len__(self):\n        \"\"\"\n        Number of hypotheses in the list.\n        \"\"\"\n        return len(self.beams)\n\n    def add(self, hyp, sum_logprobs):\n        \"\"\"\n        Add a new hypothesis to the list.\n        \"\"\"\n        score = sum_logprobs / len(hyp) ** self.length_penalty\n        if len(self)  self.worst_score:\n            self.beams.append((score, hyp))\n            if len(self) > self.num_beams:\n                sorted_scores = sorted([(s, idx) for idx, (s, _) in enumerate(self.beams)])\n                del self.beams[sorted_scores[0][1]]\n                self.worst_score = sorted_scores[1][0]\n            else:\n                self.worst_score = min(score, self.worst_score)\n\n    def is_done(self, best_sum_logprobs, cur_len=None):\n        \"\"\"\n        If there are enough hypotheses and that none of the hypotheses being generated\n        can become better than the worst one in the heap, then we are done with this sentence.\n        \"\"\"\n\n        if len(self) = cur_score\n            return ret\n\n\nclass Conv1D(nn.Module):\n    def __init__(self, nf, nx):\n        \"\"\" Conv1D layer as defined by Radford et al. for OpenAI GPT (and also used in GPT-2)\n            Basically works like a Linear layer but the weights are transposed\n        \"\"\"\n        super().__init__()\n        self.nf = nf\n        w = torch.empty(nx, nf)\n        nn.init.normal_(w, std=0.02)\n        self.weight = nn.Parameter(w)\n        self.bias = nn.Parameter(torch.zeros(nf))\n\n    def forward(self, x):\n        size_out = x.size()[:-1] + (self.nf,)\n        x = torch.addmm(self.bias, x.view(-1, x.size(-1)), self.weight)\n        x = x.view(*size_out)\n        return x\n\n\nclass PoolerStartLogits(nn.Module):\n    \"\"\" Compute SQuAD start_logits from sequence hidden states. \"\"\"\n\n    def __init__(self, config):\n        super().__init__()\n        self.dense = nn.Linear(config.hidden_size, 1)\n\n    def forward(self, hidden_states, p_mask=None):\n        \"\"\" Args:\n            **p_mask**: (`optional`) ``torch.FloatTensor`` of shape `(batch_size, seq_len)`\n                invalid position mask such as query and special symbols (PAD, SEP, CLS)\n                1.0 means token should be masked.\n        \"\"\"\n        x = self.dense(hidden_states).squeeze(-1)\n\n        if p_mask is not None:\n            if next(self.parameters()).dtype == torch.float16:\n                x = x * (1 - p_mask) - 65500 * p_mask\n            else:\n                x = x * (1 - p_mask) - 1e30 * p_mask\n\n        return x\n\n\nclass PoolerEndLogits(nn.Module):\n    \"\"\" Compute SQuAD end_logits from sequence hidden states and start token hidden state.\n    \"\"\"\n\n    def __init__(self, config):\n        super().__init__()\n        self.dense_0 = nn.Linear(config.hidden_size * 2, config.hidden_size)\n        self.activation = nn.Tanh()\n        self.LayerNorm = nn.LayerNorm(config.hidden_size, eps=config.layer_norm_eps)\n        self.dense_1 = nn.Linear(config.hidden_size, 1)\n\n    def forward(self, hidden_states, start_states=None, start_positions=None, p_mask=None):\n        \"\"\" Args:\n            One of ``start_states``, ``start_positions`` should be not None.\n            If both are set, ``start_positions`` overrides ``start_states``.\n\n            **start_states**: ``torch.LongTensor`` of shape identical to hidden_states\n                hidden states of the first tokens for the labeled span.\n            **start_positions**: ``torch.LongTensor`` of shape ``(batch_size,)``\n                position of the first token for the labeled span:\n            **p_mask**: (`optional`) ``torch.FloatTensor`` of shape ``(batch_size, seq_len)``\n                Mask of invalid position such as query and special symbols (PAD, SEP, CLS)\n                1.0 means token should be masked.\n        \"\"\"\n        assert (\n            start_states is not None or start_positions is not None\n        ), \"One of start_states, start_positions should be not None\"\n        if start_positions is not None:\n            slen, hsz = hidden_states.shape[-2:]\n            start_positions = start_positions[:, None, None].expand(-1, -1, hsz)  # shape (bsz, 1, hsz)\n            start_states = hidden_states.gather(-2, start_positions)  # shape (bsz, 1, hsz)\n            start_states = start_states.expand(-1, slen, -1)  # shape (bsz, slen, hsz)\n\n        x = self.dense_0(torch.cat([hidden_states, start_states], dim=-1))\n        x = self.activation(x)\n        x = self.LayerNorm(x)\n        x = self.dense_1(x).squeeze(-1)\n\n        if p_mask is not None:\n            if next(self.parameters()).dtype == torch.float16:\n                x = x * (1 - p_mask) - 65500 * p_mask\n            else:\n                x = x * (1 - p_mask) - 1e30 * p_mask\n\n        return x\n\n\nclass PoolerAnswerClass(nn.Module):\n    \"\"\" Compute SQuAD 2.0 answer class from classification and start tokens hidden states. \"\"\"\n\n    def __init__(self, config):\n        super().__init__()\n        self.dense_0 = nn.Linear(config.hidden_size * 2, config.hidden_size)\n        self.activation = nn.Tanh()\n        self.dense_1 = nn.Linear(config.hidden_size, 1, bias=False)\n\n    def forward(self, hidden_states, start_states=None, start_positions=None, cls_index=None):\n        \"\"\"\n        Args:\n            One of ``start_states``, ``start_positions`` should be not None.\n            If both are set, ``start_positions`` overrides ``start_states``.\n\n            **start_states**: ``torch.LongTensor`` of shape identical to ``hidden_states``.\n                hidden states of the first tokens for the labeled span.\n            **start_positions**: ``torch.LongTensor`` of shape ``(batch_size,)``\n                position of the first token for the labeled span.\n            **cls_index**: torch.LongTensor of shape ``(batch_size,)``\n                position of the CLS token. If None, take the last token.\n\n            note(Original repo):\n                no dependency on end_feature so that we can obtain one single `cls_logits`\n                for each sample\n        \"\"\"\n        hsz = hidden_states.shape[-1]\n        assert (\n            start_states is not None or start_positions is not None\n        ), \"One of start_states, start_positions should be not None\"\n        if start_positions is not None:\n            start_positions = start_positions[:, None, None].expand(-1, -1, hsz)  # shape (bsz, 1, hsz)\n            start_states = hidden_states.gather(-2, start_positions).squeeze(-2)  # shape (bsz, hsz)\n\n        if cls_index is not None:\n            cls_index = cls_index[:, None, None].expand(-1, -1, hsz)  # shape (bsz, 1, hsz)\n            cls_token_state = hidden_states.gather(-2, cls_index).squeeze(-2)  # shape (bsz, hsz)\n        else:\n            cls_token_state = hidden_states[:, -1, :]  # shape (bsz, hsz)\n\n        x = self.dense_0(torch.cat([start_states, cls_token_state], dim=-1))\n        x = self.activation(x)\n        x = self.dense_1(x).squeeze(-1)\n\n        return x\n\n\nclass SQuADHead(nn.Module):\n    r\"\"\" A SQuAD head inspired by XLNet.\n\n    Parameters:\n        config (:class:`~transformers.XLNetConfig`): Model configuration class with all the parameters of the model.\n\n    Inputs:\n        **hidden_states**: ``torch.FloatTensor`` of shape ``(batch_size, seq_len, hidden_size)``\n            hidden states of sequence tokens\n        **start_positions**: ``torch.LongTensor`` of shape ``(batch_size,)``\n            position of the first token for the labeled span.\n        **end_positions**: ``torch.LongTensor`` of shape ``(batch_size,)``\n            position of the last token for the labeled span.\n        **cls_index**: torch.LongTensor of shape ``(batch_size,)``\n            position of the CLS token. If None, take the last token.\n        **is_impossible**: ``torch.LongTensor`` of shape ``(batch_size,)``\n            Whether the question has a possible answer in the paragraph or not.\n        **p_mask**: (`optional`) ``torch.FloatTensor`` of shape ``(batch_size, seq_len)``\n            Mask of invalid position such as query and special symbols (PAD, SEP, CLS)\n            1.0 means token should be masked.\n\n    Outputs: `Tuple` comprising various elements depending on the configuration (config) and inputs:\n        **loss**: (`optional`, returned if both ``start_positions`` and ``end_positions`` are provided) ``torch.FloatTensor`` of shape ``(1,)``:\n            Classification loss as the sum of start token, end token (and is_impossible if provided) classification losses.\n        **start_top_log_probs**: (`optional`, returned if ``start_positions`` or ``end_positions`` is not provided)\n            ``torch.FloatTensor`` of shape ``(batch_size, config.start_n_top)``\n            Log probabilities for the top config.start_n_top start token possibilities (beam-search).\n        **start_top_index**: (`optional`, returned if ``start_positions`` or ``end_positions`` is not provided)\n            ``torch.LongTensor`` of shape ``(batch_size, config.start_n_top)``\n            Indices for the top config.start_n_top start token possibilities (beam-search).\n        **end_top_log_probs**: (`optional`, returned if ``start_positions`` or ``end_positions`` is not provided)\n            ``torch.FloatTensor`` of shape ``(batch_size, config.start_n_top * config.end_n_top)``\n            Log probabilities for the top ``config.start_n_top * config.end_n_top`` end token possibilities (beam-search).\n        **end_top_index**: (`optional`, returned if ``start_positions`` or ``end_positions`` is not provided)\n            ``torch.LongTensor`` of shape ``(batch_size, config.start_n_top * config.end_n_top)``\n            Indices for the top ``config.start_n_top * config.end_n_top`` end token possibilities (beam-search).\n        **cls_logits**: (`optional`, returned if ``start_positions`` or ``end_positions`` is not provided)\n            ``torch.FloatTensor`` of shape ``(batch_size,)``\n            Log probabilities for the ``is_impossible`` label of the answers.\n    \"\"\"\n\n    def __init__(self, config):\n        super().__init__()\n        self.start_n_top = config.start_n_top\n        self.end_n_top = config.end_n_top\n\n        self.start_logits = PoolerStartLogits(config)\n        self.end_logits = PoolerEndLogits(config)\n        self.answer_class = PoolerAnswerClass(config)\n\n    def forward(\n        self, hidden_states, start_positions=None, end_positions=None, cls_index=None, is_impossible=None, p_mask=None,\n    ):\n        outputs = ()\n\n        start_logits = self.start_logits(hidden_states, p_mask=p_mask)\n\n        if start_positions is not None and end_positions is not None:\n            # If we are on multi-GPU, let's remove the dimension added by batch splitting\n            for x in (start_positions, end_positions, cls_index, is_impossible):\n                if x is not None and x.dim() > 1:\n                    x.squeeze_(-1)\n\n            # during training, compute the end logits based on the ground truth of the start position\n            end_logits = self.end_logits(hidden_states, start_positions=start_positions, p_mask=p_mask)\n\n            loss_fct = CrossEntropyLoss()\n            start_loss = loss_fct(start_logits, start_positions)\n            end_loss = loss_fct(end_logits, end_positions)\n            total_loss = (start_loss + end_loss) / 2\n\n            if cls_index is not None and is_impossible is not None:\n                # Predict answerability from the representation of CLS and START\n                cls_logits = self.answer_class(hidden_states, start_positions=start_positions, cls_index=cls_index)\n                loss_fct_cls = nn.BCEWithLogitsLoss()\n                cls_loss = loss_fct_cls(cls_logits, is_impossible)\n\n                # note(zhiliny): by default multiply the loss by 0.5 so that the scale is comparable to start_loss and end_loss\n                total_loss += cls_loss * 0.5\n\n            outputs = (total_loss,) + outputs\n\n        else:\n            # during inference, compute the end logits based on beam search\n            bsz, slen, hsz = hidden_states.size()\n            start_log_probs = F.softmax(start_logits, dim=-1)  # shape (bsz, slen)\n\n            start_top_log_probs, start_top_index = torch.topk(\n                start_log_probs, self.start_n_top, dim=-1\n            )  # shape (bsz, start_n_top)\n            start_top_index_exp = start_top_index.unsqueeze(-1).expand(-1, -1, hsz)  # shape (bsz, start_n_top, hsz)\n            start_states = torch.gather(hidden_states, -2, start_top_index_exp)  # shape (bsz, start_n_top, hsz)\n            start_states = start_states.unsqueeze(1).expand(-1, slen, -1, -1)  # shape (bsz, slen, start_n_top, hsz)\n\n            hidden_states_expanded = hidden_states.unsqueeze(2).expand_as(\n                start_states\n            )  # shape (bsz, slen, start_n_top, hsz)\n            p_mask = p_mask.unsqueeze(-1) if p_mask is not None else None\n            end_logits = self.end_logits(hidden_states_expanded, start_states=start_states, p_mask=p_mask)\n            end_log_probs = F.softmax(end_logits, dim=1)  # shape (bsz, slen, start_n_top)\n\n            end_top_log_probs, end_top_index = torch.topk(\n                end_log_probs, self.end_n_top, dim=1\n            )  # shape (bsz, end_n_top, start_n_top)\n            end_top_log_probs = end_top_log_probs.view(-1, self.start_n_top * self.end_n_top)\n            end_top_index = end_top_index.view(-1, self.start_n_top * self.end_n_top)\n\n            start_states = torch.einsum(\"blh,bl->bh\", hidden_states, start_log_probs)\n            cls_logits = self.answer_class(hidden_states, start_states=start_states, cls_index=cls_index)\n\n            outputs = (start_top_log_probs, start_top_index, end_top_log_probs, end_top_index, cls_logits,) + outputs\n\n        # return start_top_log_probs, start_top_index, end_top_log_probs, end_top_index, cls_logits\n        # or (if labels are provided) (total_loss,)\n        return outputs\n\n\nclass SequenceSummary(nn.Module):\n    r\"\"\" Compute a single vector summary of a sequence hidden states according to various possibilities:\n        Args of the config class:\n            summary_type:\n                - 'last' => [default] take the last token hidden state (like XLNet)\n                - 'first' => take the first token hidden state (like Bert)\n                - 'mean' => take the mean of all tokens hidden states\n                - 'cls_index' => supply a Tensor of classification token position (GPT/GPT-2)\n                - 'attn' => Not implemented now, use multi-head attention\n            summary_use_proj: Add a projection after the vector extraction\n            summary_proj_to_labels: If True, the projection outputs to config.num_labels classes (otherwise to hidden_size). Default: False.\n            summary_activation: 'tanh' or another string => add an activation to the output, Other => no activation. Default\n            summary_first_dropout: Add a dropout before the projection and activation\n            summary_last_dropout: Add a dropout after the projection and activation\n    \"\"\"\n\n    def __init__(self, config: PretrainedConfig):\n        super().__init__()\n\n        self.summary_type = getattr(config, \"summary_type\", \"last\")\n        if self.summary_type == \"attn\":\n            # We should use a standard multi-head attention module with absolute positional embedding for that.\n            # Cf. https://github.com/zihangdai/xlnet/blob/master/modeling.py#L253-L276\n            # We can probably just use the multi-head attention module of PyTorch >=1.1.0\n            raise NotImplementedError\n\n        self.summary = Identity()\n        if hasattr(config, \"summary_use_proj\") and config.summary_use_proj:\n            if hasattr(config, \"summary_proj_to_labels\") and config.summary_proj_to_labels and config.num_labels > 0:\n                num_classes = config.num_labels\n            else:\n                num_classes = config.hidden_size\n            self.summary = nn.Linear(config.hidden_size, num_classes)\n\n        activation_string = getattr(config, \"summary_activation\", None)\n        self.activation: Callable = (get_activation(activation_string) if activation_string else Identity())\n\n        self.first_dropout = Identity()\n        if hasattr(config, \"summary_first_dropout\") and config.summary_first_dropout > 0:\n            self.first_dropout = nn.Dropout(config.summary_first_dropout)\n\n        self.last_dropout = Identity()\n        if hasattr(config, \"summary_last_dropout\") and config.summary_last_dropout > 0:\n            self.last_dropout = nn.Dropout(config.summary_last_dropout)\n\n    def forward(self, hidden_states, cls_index=None):\n        \"\"\" hidden_states: float Tensor in shape [bsz, ..., seq_len, hidden_size], the hidden-states of the last layer.\n            cls_index: [optional] position of the classification token if summary_type == 'cls_index',\n                shape (bsz,) or more generally (bsz, ...) where ... are optional leading dimensions of hidden_states.\n                if summary_type == 'cls_index' and cls_index is None:\n                    we take the last token of the sequence as classification token\n        \"\"\"\n        if self.summary_type == \"last\":\n            output = hidden_states[:, -1]\n        elif self.summary_type == \"first\":\n            output = hidden_states[:, 0]\n        elif self.summary_type == \"mean\":\n            output = hidden_states.mean(dim=1)\n        elif self.summary_type == \"cls_index\":\n            if cls_index is None:\n                cls_index = torch.full_like(hidden_states[..., :1, :], hidden_states.shape[-2] - 1, dtype=torch.long,)\n            else:\n                cls_index = cls_index.unsqueeze(-1).unsqueeze(-1)\n                cls_index = cls_index.expand((-1,) * (cls_index.dim() - 1) + (hidden_states.size(-1),))\n            # shape of cls_index: (bsz, XX, 1, hidden_size) where XX are optional leading dim of hidden_states\n            output = hidden_states.gather(-2, cls_index).squeeze(-2)  # shape (bsz, XX, hidden_size)\n        elif self.summary_type == \"attn\":\n            raise NotImplementedError\n\n        output = self.first_dropout(output)\n        output = self.summary(output)\n        output = self.activation(output)\n        output = self.last_dropout(output)\n\n        return output\n\n\ndef create_position_ids_from_input_ids(input_ids, padding_idx):\n    \"\"\" Replace non-padding symbols with their position numbers. Position numbers begin at\n    padding_idx+1. Padding symbols are ignored. This is modified from fairseq's\n    `utils.make_positions`.\n\n    :param torch.Tensor x:\n    :return torch.Tensor:\n    \"\"\"\n    # The series of casts and type-conversions here are carefully balanced to both work with ONNX export and XLA.\n    mask = input_ids.ne(padding_idx).int()\n    incremental_indices = torch.cumsum(mask, dim=1).type_as(mask) * mask\n    return incremental_indices.long() + padding_idx\n\n\ndef prune_linear_layer(layer, index, dim=0):\n    \"\"\" Prune a linear layer (a model parameters) to keep only entries in index.\n        Return the pruned layer as a new layer with requires_grad=True.\n        Used to remove heads.\n    \"\"\"\n    index = index.to(layer.weight.device)\n    W = layer.weight.index_select(dim, index).clone().detach()\n    if layer.bias is not None:\n        if dim == 1:\n            b = layer.bias.clone().detach()\n        else:\n            b = layer.bias[index].clone().detach()\n    new_size = list(layer.weight.size())\n    new_size[dim] = len(index)\n    new_layer = nn.Linear(new_size[1], new_size[0], bias=layer.bias is not None).to(layer.weight.device)\n    new_layer.weight.requires_grad = False\n    new_layer.weight.copy_(W.contiguous())\n    new_layer.weight.requires_grad = True\n    if layer.bias is not None:\n        new_layer.bias.requires_grad = False\n        new_layer.bias.copy_(b.contiguous())\n        new_layer.bias.requires_grad = True\n    return new_layer\n\n\ndef prune_conv1d_layer(layer, index, dim=1):\n    \"\"\" Prune a Conv1D layer (a model parameters) to keep only entries in index.\n        A Conv1D work as a Linear layer (see e.g. BERT) but the weights are transposed.\n        Return the pruned layer as a new layer with requires_grad=True.\n        Used to remove heads.\n    \"\"\"\n    index = index.to(layer.weight.device)\n    W = layer.weight.index_select(dim, index).clone().detach()\n    if dim == 0:\n        b = layer.bias.clone().detach()\n    else:\n        b = layer.bias[index].clone().detach()\n    new_size = list(layer.weight.size())\n    new_size[dim] = len(index)\n    new_layer = Conv1D(new_size[1], new_size[0]).to(layer.weight.device)\n    new_layer.weight.requires_grad = False\n    new_layer.weight.copy_(W.contiguous())\n    new_layer.weight.requires_grad = True\n    new_layer.bias.requires_grad = False\n    new_layer.bias.copy_(b.contiguous())\n    new_layer.bias.requires_grad = True\n    return new_layer\n\n\ndef prune_layer(layer, index, dim=None):\n    \"\"\" Prune a Conv1D or nn.Linear layer (a model parameters) to keep only entries in index.\n        Return the pruned layer as a new layer with requires_grad=True.\n        Used to remove heads.\n    \"\"\"\n    if isinstance(layer, nn.Linear):\n        return prune_linear_layer(layer, index, dim=0 if dim is None else dim)\n    elif isinstance(layer, Conv1D):\n        return prune_conv1d_layer(layer, index, dim=1 if dim is None else dim)\n    else:\n        raise ValueError(\"Can't prune layer of class {}\".format(layer.__class__))\n\n\ndef apply_chunking_to_forward(\n    chunk_size: int, chunk_dim: int, forward_fn: Callable[..., torch.Tensor], *input_tensors\n) -> torch.Tensor:\n    \"\"\"\n    This function chunks the `input_tensors` into smaller input tensor parts of size `chunk_size` over the dimension `chunk_dim`.\n    It then applies a layer `forward_fn` to each chunk independently to save memory.\n    If the `forward_fn` is independent across the `chunk_dim` this function will yield the\n    same result as not applying it.\n\n    Args:\n        chunk_size: int - the chunk size of a chunked tensor. `num_chunks` = `len(input_tensors[0]) / chunk_size`\n        chunk_dim: int - the dimension over which the input_tensors should be chunked\n        forward_fn: fn - the forward fn of the model\n        input_tensors: tuple(torch.Tensor) - the input tensors of `forward_fn` which are chunked\n    Returns:\n        a Tensor with the same shape the foward_fn would have given if applied\n\n\n    Examples::\n\n        # rename the usual forward() fn to forward_chunk()\n        def forward_chunk(self, hidden_states):\n            hidden_states = self.decoder(hidden_states)\n            return hidden_states\n\n        # implement a chunked forward function\n        def forward(self, hidden_states):\n            return apply_chunking_to_forward(self.chunk_size_lm_head, self.seq_len_dim, self.forward_chunk, hidden_states)\n    \"\"\"\n\n    assert len(input_tensors) > 0, \"{} has to be a tuple/list of tensors\".format(input_tensors)\n    tensor_shape = input_tensors[0].shape\n    assert all(\n        input_tensor.shape == tensor_shape for input_tensor in input_tensors\n    ), \"All input tenors have to be of the same shape\"\n\n    # inspect.signature exist since python 3.5 and is a python method -> no problem with backward compability\n    num_args_in_forward_chunk_fn = len(inspect.signature(forward_fn).parameters)\n    assert num_args_in_forward_chunk_fn == len(\n        input_tensors\n    ), \"forward_chunk_fn expects {} arguments, but only {} input tensors are given\".format(\n        num_args_in_forward_chunk_fn, len(input_tensors)\n    )\n\n    if chunk_size > 0:\n        assert (\n            input_tensors[0].shape[chunk_dim] % chunk_size == 0\n        ), \"The dimension to be chunked {} has to be a multiple of the chunk size {}\".format(\n            input_tensors[0].shape[chunk_dim], chunk_size\n        )\n\n        num_chunks = input_tensors[0].shape[chunk_dim] // chunk_size\n\n        # chunk input tensor into tuples\n        input_tensors_chunks = tuple(input_tensor.chunk(num_chunks, dim=chunk_dim) for input_tensor in input_tensors)\n        # apply forward fn to every tuple\n        output_chunks = tuple(forward_fn(*input_tensors_chunk) for input_tensors_chunk in zip(*input_tensors_chunks))\n        # concatenate output at same dimension\n        return torch.cat(output_chunks, dim=chunk_dim)\n\n    return forward_fn(*input_tensors)\n\n","fileReadMetaData":{"startLine":340,"endLine":2204,"totalLines":2204,"remainingLines":0},"updatedFilePath":"/Users/mandixit5/Documents/running-swe-polybench5/huggingface__transformers-4759/src/transformers/modeling_utils.py"},{"status":"success","message":"\nFile successfully read, file name configuration_transfo_xl.py with file path: enc_file_88jgkl/Documents/running-swe-polybench5/huggingface__transformers-4759/src/transformers/configuration_transfo_xl.py\n\n**File Read Information:**\n- Lines read: 1 to 208 (208 lines)\n- Total lines in file: 208\n- Remaining lines: 0\n\nContent:\n# coding=utf-8\n# Copyright 2018 Google AI, Google Brain and Carnegie Mellon University Authors and the HuggingFace Inc. team.\n# Copyright (c) 2018, NVIDIA CORPORATION.  All rights reserved.\n#\n# Licensed under the Apache License, Version 2.0 (the \"License\");\n# you may not use this file except in compliance with the License.\n# You may obtain a copy of the License at\n#\n#     http://www.apache.org/licenses/LICENSE-2.0\n#\n# Unless required by applicable law or agreed to in writing, software\n# distributed under the License is distributed on an \"AS IS\" BASIS,\n# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n# See the License for the specific language governing permissions and\n# limitations under the License.\n\"\"\" Transformer XL configuration \"\"\"\n\n\nimport logging\n\nfrom .configuration_utils import PretrainedConfig\n\n\nlogger = logging.getLogger(__name__)\n\nTRANSFO_XL_PRETRAINED_CONFIG_ARCHIVE_MAP = {\n    \"transfo-xl-wt103\": \"https://s3.amazonaws.com/models.huggingface.co/bert/transfo-xl-wt103-config.json\",\n}\n\n\nclass TransfoXLConfig(PretrainedConfig):\n    \"\"\"\n        This is the configuration class to store the configuration of a :class:`~transformers.TransfoXLModel`.\n        It is used to instantiate a Transformer XL model according to the specified arguments, defining the model\n        architecture. Instantiating a configuration with the defaults will yield a similar configuration to that of\n        the `Transformer XL `__ architecture.\n\n        Configuration objects inherit from  :class:`~transformers.PretrainedConfig` and can be used\n        to control the model outputs. Read the documentation from  :class:`~transformers.PretrainedConfig`\n        for more information.\n\n        Args:\n            vocab_size (:obj:`int`, optional, defaults to 267735):\n                Vocabulary size of the Transformer XL model. Defines the different tokens that\n                can be represented by the `inputs_ids` passed to the forward method of :class:`~transformers.TransfoXLModel`.\n            cutoffs (:obj:`List[int]`, optional, defaults to :obj:`[20000, 40000, 200000]`):\n                Cutoffs for the adaptive softmax\n            d_model (:obj:`int`, optional, defaults to 1024):\n                Dimensionality of the model's hidden states.\n            d_embed (:obj:`int`, optional, defaults to 1024):\n                Dimensionality of the embeddings\n            n_head (:obj:`int`, optional, defaults to 16):\n                Number of attention heads for each attention layer in the Transformer encoder.\n            d_head (:obj:`int`, optional, defaults to 64):\n                Dimensionality of the model's heads.\n            d_inner (:obj:`int`, optional, defaults to 4096):\n                Inner dimension in FF\n            div_val (:obj:`int`, optional, defaults to 4):\n                Divident value for adapative input and softmax\n            pre_lnorm (:obj:`boolean`, optional, defaults to :obj:`False`):\n                Apply LayerNorm to the input instead of the output\n            n_layer (:obj:`int`, optional, defaults to 18):\n                Number of hidden layers in the Transformer encoder.\n            tgt_len (:obj:`int`, optional, defaults to 128):\n                Number of tokens to predict\n            ext_len (:obj:`int`, optional, defaults to 0):\n                Length of the extended context\n            mem_len (:obj:`int`, optional, defaults to 1600):\n                Length of the retained previous heads\n            clamp_len (:obj:`int`, optional, defaults to 1000):\n                use the same pos embeddings after clamp_len\n            same_length (:obj:`boolean`, optional, defaults to :obj:`True`):\n                Use the same attn length for all tokens\n            proj_share_all_but_first (:obj:`boolean`, optional, defaults to :obj:`True`):\n                True to share all but first projs, False not to share.\n            attn_type (:obj:`int`, optional, defaults to 0):\n                Attention type. 0 for Transformer-XL, 1 for Shaw et al, 2 for Vaswani et al, 3 for Al Rfou et al.\n            sample_softmax (:obj:`int`, optional, defaults to -1):\n                number of samples in sampled softmax\n            adaptive (:obj:`boolean`, optional, defaults to :obj:`True`):\n                use adaptive softmax\n            tie_weight (:obj:`boolean`, optional, defaults to :obj:`True`):\n                tie the word embedding and softmax weights\n            dropout (:obj:`float`, optional, defaults to 0.1):\n                The dropout probabilitiy for all fully connected layers in the embeddings, encoder, and pooler.\n            dropatt (:obj:`float`, optional, defaults to 0):\n                The dropout ratio for the attention probabilities.\n            untie_r (:obj:`boolean`, optional, defaults to :obj:`True`):\n                Untie relative position biases\n            init (:obj:`string`, optional, defaults to `normal`):\n                Parameter initializer to use\n            init_range (:obj:`float`, optional, defaults to 0.01):\n                Parameters initialized by U(-init_range, init_range).\n            proj_init_std (:obj:`float`, optional, defaults to 0.01):\n                Parameters initialized by N(0, init_std)\n            init_std (:obj:`float`, optional, defaults to 0.02):\n                Parameters initialized by N(0, init_std)\n            layer_norm_epsilon (:obj:`float`, optional, defaults to 1e-5):\n                The epsilon to use in the layer normalization layers\n\n        Example::\n\n            from transformers import TransfoXLConfig, TransfoXLModel\n\n            # Initializing a Transformer XL configuration\n            configuration = TransfoXLConfig()\n\n            # Initializing a model from the configuration\n            model = TransfoXLModel(configuration)\n\n            # Accessing the model configuration\n            configuration = model.config\n    \"\"\"\n\n    model_type = \"transfo-xl\"\n\n    def __init__(\n        self,\n        vocab_size=267735,\n        cutoffs=[20000, 40000, 200000],\n        d_model=1024,\n        d_embed=1024,\n        n_head=16,\n        d_head=64,\n        d_inner=4096,\n        div_val=4,\n        pre_lnorm=False,\n        n_layer=18,\n        tgt_len=128,\n        ext_len=0,\n        mem_len=1600,\n        clamp_len=1000,\n        same_length=True,\n        proj_share_all_but_first=True,\n        attn_type=0,\n        sample_softmax=-1,\n        adaptive=True,\n        tie_weight=True,\n        dropout=0.1,\n        dropatt=0.0,\n        untie_r=True,\n        init=\"normal\",\n        init_range=0.01,\n        proj_init_std=0.01,\n        init_std=0.02,\n        layer_norm_epsilon=1e-5,\n        eos_token_id=0,\n        **kwargs\n    ):\n        super().__init__(eos_token_id=eos_token_id, **kwargs)\n\n        self.vocab_size = vocab_size\n        self.cutoffs = []\n        self.cutoffs.extend(cutoffs)\n        self.tie_weight = tie_weight\n        if proj_share_all_but_first:\n            self.tie_projs = [False] + [True] * len(self.cutoffs)\n        else:\n            self.tie_projs = [False] + [False] * len(self.cutoffs)\n        self.d_model = d_model\n        self.d_embed = d_embed\n        self.d_head = d_head\n        self.d_inner = d_inner\n        self.div_val = div_val\n        self.pre_lnorm = pre_lnorm\n        self.n_layer = n_layer\n        self.n_head = n_head\n        self.tgt_len = tgt_len\n        self.ext_len = ext_len\n        self.mem_len = mem_len\n        self.same_length = same_length\n        self.attn_type = attn_type\n        self.clamp_len = clamp_len\n        self.sample_softmax = sample_softmax\n        self.adaptive = adaptive\n        self.dropout = dropout\n        self.dropatt = dropatt\n        self.untie_r = untie_r\n        self.init = init\n        self.init_range = init_range\n        self.proj_init_std = proj_init_std\n        self.init_std = init_std\n        self.layer_norm_epsilon = layer_norm_epsilon\n\n    @property\n    def max_position_embeddings(self):\n        return self.tgt_len + self.ext_len + self.mem_len\n\n    @property\n    def n_token(self):  # Backward compatibility\n        return self.vocab_size\n\n    @n_token.setter\n    def n_token(self, value):  # Backward compatibility\n        self.vocab_size = value\n\n    @property\n    def hidden_size(self):\n        return self.d_model\n\n    @property\n    def num_attention_heads(self):\n        return self.n_head\n\n    @property\n    def num_hidden_layers(self):\n        return self.n_layer\n\n","fileReadMetaData":{"startLine":1,"endLine":208,"totalLines":208,"remainingLines":0},"updatedFilePath":"/Users/mandixit5/Documents/running-swe-polybench5/huggingface__transformers-4759/src/transformers/configuration_transfo_xl.py"}]}
```

6. **Tool call: grep**
Input:
```json
{
  "pattern": "crit|cutoffs|div_val|tie_projs|out_layers|out_projs|AdaptiveSoftmax|ProjectedAdaptive",
  "searchPath": "/running-swe-polybench5/huggingface__transformers-4759/src/transformers/modeling_transfo_xl.py",
  "outputMode": "grouped",
  "context": 3,
  "headLimit": 300,
  "toolPurpose": "- I want to locate adaptive embedding and adaptive softmax coupling strictly within the Transformer-XL production source in the isolated task checkout."
}
```
Output:
```
{"success":false,"error":"Search failed","details":"spawn ENOTDIR","code":"ENOTDIR","context":"Error occurred while searching: /running-swe-polybench5/huggingface__transformers-4759/src/transformers/modeling_transfo_xl.py"}
```

7. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git status --short",
      "cwd": "/running-swe-polybench5/huggingface__transformers-4759",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to inspect current working-tree status strictly within the isolated task checkout `/running-swe-polybench5/huggingface__transformers-4759`."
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
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git status --short'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

8. **Tool call: grep**
Input:
```json
{
  "pattern": "class ProjectedAdaptiveLogSoftmax|def __init__|cutoff_ends|out_layers|out_projs",
  "searchPath": "/running-swe-polybench5/huggingface__transformers-4759/src/transformers",
  "glob": [
    "modeling_transfo_xl_utilities.py"
  ],
  "outputMode": "grouped",
  "context": 6,
  "headLimit": 150,
  "toolPurpose": "- I want to inspect the adaptive softmax implementation strictly within the isolated task checkout to ensure resizing keeps output layers, projections, and cutoffs consistent."
}
```
Output:
```
{"success":true,"mode":"content","numFiles":1,"numLines":27,"pagination":{"offset":0,"limit":150,"returned":27,"total":27,"hasMore":false},"matchesByFile":{"modeling_transfo_xl_utilities.py":[{"file":"modeling_transfo_xl_utilities.py","line":30,"content":"class ProjectedAdaptiveLogSoftmax(nn.Module):","contextBefore":[{"line":24,"content":""},{"line":25,"content":""},{"line":26,"content":"# CUDA_MAJOR = int(torch.version.cuda.split('.')[0])"},{"line":27,"content":"# CUDA_MINOR = int(torch.version.cuda.split('.')[1])"},{"line":28,"content":""},{"line":29,"content":""}],"matches":["class ProjectedAdaptiveLogSoftmax"]},{"file":"modeling_transfo_xl_utilities.py","line":31,"content":"def __init__(self, n_token, d_embed, d_proj, cutoffs, div_val=1, keep_order=False):","contextAfter":[{"line":32,"content":"super().__init__()"},{"line":33,"content":""},{"line":34,"content":"self.n_token = n_token"},{"line":35,"content":"self.d_embed = d_embed"},{"line":36,"content":"self.d_proj = d_proj"},{"line":37,"content":""}],"matches":["def __init__"]},{"file":"modeling_transfo_xl_utilities.py","line":39,"content":"self.cutoff_ends = [0] + self.cutoffs","contextBefore":[{"line":33,"content":""},{"line":34,"content":"self.n_token = n_token"},{"line":35,"content":"self.d_embed = d_embed"},{"line":36,"content":"self.d_proj = d_proj"},{"line":37,"content":""},{"line":38,"content":"self.cutoffs = cutoffs + [n_token]"}],"contextAfter":[{"line":40,"content":"self.div_val = div_val"},{"line":41,"content":""},{"line":42,"content":"self.shortlist_size = self.cutoffs[0]"},{"line":43,"content":"self.n_clusters = len(self.cutoffs) - 1"},{"line":44,"content":"self.head_size = self.shortlist_size + self.n_clusters"},{"line":45,"content":""}],"matches":["cutoff_ends"]},{"file":"modeling_transfo_xl_utilities.py","line":50,"content":"self.out_layers = nn.ModuleList()","contextBefore":[{"line":44,"content":"self.head_size = self.shortlist_size + self.n_clusters"},{"line":45,"content":""},{"line":46,"content":"if self.n_clusters > 0:"},{"line":47,"content":"self.cluster_weight = nn.Parameter(torch.zeros(self.n_clusters, self.d_embed))"},{"line":48,"content":"self.cluster_bias = nn.Parameter(torch.zeros(self.n_clusters))"},{"line":49,"content":""}],"matches":["out_layers"]},{"file":"modeling_transfo_xl_utilities.py","line":51,"content":"self.out_projs = nn.ParameterList()","contextAfter":[{"line":52,"content":""},{"line":53,"content":"if div_val == 1:"},{"line":54,"content":"for i in range(len(self.cutoffs)):"},{"line":55,"content":"if d_proj != d_embed:"}],"matches":["out_projs"]},{"file":"modeling_transfo_xl_utilities.py","line":56,"content":"self.out_projs.append(nn.Parameter(torch.FloatTensor(d_proj, d_embed)))","contextBefore":[{"line":52,"content":""},{"line":53,"content":"if div_val == 1:"},{"line":54,"content":"for i in range(len(self.cutoffs)):"},{"line":55,"content":"if d_proj != d_embed:"}],"contextAfter":[{"line":57,"content":"else:"}],"matches":["out_projs"]},{"file":"modeling_transfo_xl_utilities.py","line":58,"content":"self.out_projs.append(None)","contextBefore":[{"line":57,"content":"else:"}],"contextAfter":[{"line":59,"content":""}],"matches":["out_projs"]},{"file":"modeling_transfo_xl_utilities.py","line":60,"content":"self.out_layers.append(nn.Linear(d_embed, n_token))","contextBefore":[{"line":59,"content":""}],"contextAfter":[{"line":61,"content":"else:"},{"line":62,"content":"for i in range(len(self.cutoffs)):"}],"matches":["out_layers"]},{"file":"modeling_transfo_xl_utilities.py","line":63,"content":"l_idx, r_idx = self.cutoff_ends[i], self.cutoff_ends[i + 1]","contextBefore":[{"line":61,"content":"else:"},{"line":62,"content":"for i in range(len(self.cutoffs)):"}],"contextAfter":[{"line":64,"content":"d_emb_i = d_embed // (div_val ** i)"},{"line":65,"content":""}],"matches":["cutoff_ends"]},{"file":"modeling_transfo_xl_utilities.py","line":66,"content":"self.out_projs.append(nn.Parameter(torch.FloatTensor(d_proj, d_emb_i)))","contextBefore":[{"line":64,"content":"d_emb_i = d_embed // (div_val ** i)"},{"line":65,"content":""}],"contextAfter":[{"line":67,"content":""}],"matches":["out_projs"]},{"file":"modeling_transfo_xl_utilities.py","line":68,"content":"self.out_layers.append(nn.Linear(d_emb_i, r_idx - l_idx))","contextBefore":[{"line":67,"content":""}],"contextAfter":[{"line":69,"content":""},{"line":70,"content":"self.keep_order = keep_order"},{"line":71,"content":""},{"line":72,"content":"def _compute_logit(self, hidden, weight, bias, proj):"},{"line":73,"content":"if proj is None:"},{"line":74,"content":"logit = F.linear(hidden, weight, bias=bias)"}],"matches":["out_layers"]},{"file":"modeling_transfo_xl_utilities.py","line":113,"content":"logit = self._compute_logit(hidden, self.out_layers[0].weight, self.out_layers[0].bias, self.out_projs[0])","contextBefore":[{"line":107,"content":"if hidden.size(0) != labels.size(0):"},{"line":108,"content":"raise RuntimeError(\"Input and labels should have the same size \" \"in the batch dimension.\")"},{"line":109,"content":"else:"},{"line":110,"content":"hidden = hidden.view(-1, hidden.size(-1))"},{"line":111,"content":""},{"line":112,"content":"if self.n_clusters == 0:"}],"contextAfter":[{"line":114,"content":"if labels is not None:"},{"line":115,"content":"out = -F.log_softmax(logit, dim=-1).gather(1, labels.unsqueeze(1)).squeeze(1)"},{"line":116,"content":"else:"},{"line":117,"content":"out = F.log_softmax(logit, dim=-1)"},{"line":118,"content":"else:"},{"line":119,"content":"# construct weights and biases"}],"matches":["out_layers","out_projs"]},{"file":"modeling_transfo_xl_utilities.py","line":123,"content":"l_idx, r_idx = self.cutoff_ends[i], self.cutoff_ends[i + 1]","contextBefore":[{"line":117,"content":"out = F.log_softmax(logit, dim=-1)"},{"line":118,"content":"else:"},{"line":119,"content":"# construct weights and biases"},{"line":120,"content":"weights, biases = [], []"},{"line":121,"content":"for i in range(len(self.cutoffs)):"},{"line":122,"content":"if self.div_val == 1:"}],"matches":["cutoff_ends"]},{"file":"modeling_transfo_xl_utilities.py","line":124,"content":"weight_i = self.out_layers[0].weight[l_idx:r_idx]","matches":["out_layers"]},{"file":"modeling_transfo_xl_utilities.py","line":125,"content":"bias_i = self.out_layers[0].bias[l_idx:r_idx]","contextAfter":[{"line":126,"content":"else:"}],"matches":["out_layers"]},{"file":"modeling_transfo_xl_utilities.py","line":127,"content":"weight_i = self.out_layers[i].weight","contextBefore":[{"line":126,"content":"else:"}],"matches":["out_layers"]},{"file":"modeling_transfo_xl_utilities.py","line":128,"content":"bias_i = self.out_layers[i].bias","contextAfter":[{"line":129,"content":""},{"line":130,"content":"if i == 0:"},{"line":131,"content":"weight_i = torch.cat([weight_i, self.cluster_weight], dim=0)"},{"line":132,"content":"bias_i = torch.cat([bias_i, self.cluster_bias], dim=0)"},{"line":133,"content":""},{"line":134,"content":"weights.append(weight_i)"}],"matches":["out_layers"]},{"file":"modeling_transfo_xl_utilities.py","line":137,"content":"head_weight, head_bias, head_proj = weights[0], biases[0], self.out_projs[0]","contextBefore":[{"line":131,"content":"weight_i = torch.cat([weight_i, self.cluster_weight], dim=0)"},{"line":132,"content":"bias_i = torch.cat([bias_i, self.cluster_bias], dim=0)"},{"line":133,"content":""},{"line":134,"content":"weights.append(weight_i)"},{"line":135,"content":"biases.append(bias_i)"},{"line":136,"content":""}],"contextAfter":[{"line":138,"content":""},{"line":139,"content":"head_logit = self._compute_logit(hidden, head_weight, head_bias, head_proj)"},{"line":140,"content":"head_logprob = F.log_softmax(head_logit, dim=1)"},{"line":141,"content":""},{"line":142,"content":"if labels is None:"},{"line":143,"content":"out = hidden.new_empty((head_logit.size(0), self.n_token))"}],"matches":["out_projs"]},{"file":"modeling_transfo_xl_utilities.py","line":171,"content":"weight_i, bias_i, proj_i = weights[i], biases[i], self.out_projs[i]","contextBefore":[{"line":165,"content":"if i == 0:"},{"line":166,"content":"if labels is not None:"},{"line":167,"content":"logprob_i = head_logprob_i.gather(1, target_i[:, None]).squeeze(1)"},{"line":168,"content":"else:"},{"line":169,"content":"out[:, : self.cutoffs[0]] = head_logprob[:, : self.cutoffs[0]]"},{"line":170,"content":"else:"}],"contextAfter":[{"line":172,"content":""},{"line":173,"content":"tail_logit_i = self._compute_logit(hidden_i, weight_i, bias_i, proj_i)"},{"line":174,"content":"tail_logprob_i = F.log_softmax(tail_logit_i, dim=1)"},{"line":175,"content":"cluster_prob_idx = self.cutoffs[0] + i - 1  # No probability for the head cluster"},{"line":176,"content":"if labels is not None:"},{"line":177,"content":"logprob_i = head_logprob_i[:, cluster_prob_idx] + tail_logprob_i.gather("}],"matches":["out_projs"]},{"file":"modeling_transfo_xl_utilities.py","line":207,"content":"logit = self._compute_logit(hidden, self.out_layers[0].weight, self.out_layers[0].bias, self.out_projs[0])","contextBefore":[{"line":201,"content":"parameter passed to ``AdaptiveLogSoftmaxWithLoss`` constructor."},{"line":202,"content":"Shape:"},{"line":203,"content":"- Input: :math:`(N, in\\_features)`"},{"line":204,"content":"- Output: :math:`(N, n\\_classes)`"},{"line":205,"content":"\"\"\""},{"line":206,"content":"if self.n_clusters == 0:"}],"contextAfter":[{"line":208,"content":"return F.log_softmax(logit, dim=-1)"},{"line":209,"content":"else:"},{"line":210,"content":"# construct weights and biases"},{"line":211,"content":"weights, biases = [], []"},{"line":212,"content":"for i in range(len(self.cutoffs)):"},{"line":213,"content":"if self.div_val == 1:"}],"matches":["out_layers","out_projs"]},{"file":"modeling_transfo_xl_utilities.py","line":214,"content":"l_idx, r_idx = self.cutoff_ends[i], self.cutoff_ends[i + 1]","contextBefore":[{"line":208,"content":"return F.log_softmax(logit, dim=-1)"},{"line":209,"content":"else:"},{"line":210,"content":"# construct weights and biases"},{"line":211,"content":"weights, biases = [], []"},{"line":212,"content":"for i in range(len(self.cutoffs)):"},{"line":213,"content":"if self.div_val == 1:"}],"matches":["cutoff_ends"]},{"file":"modeling_transfo_xl_utilities.py","line":215,"content":"weight_i = self.out_layers[0].weight[l_idx:r_idx]","matches":["out_layers"]},{"file":"modeling_transfo_xl_utilities.py","line":216,"content":"bias_i = self.out_layers[0].bias[l_idx:r_idx]","contextAfter":[{"line":217,"content":"else:"}],"matches":["out_layers"]},{"file":"modeling_transfo_xl_utilities.py","line":218,"content":"weight_i = self.out_layers[i].weight","contextBefore":[{"line":217,"content":"else:"}],"matches":["out_layers"]},{"file":"modeling_transfo_xl_utilities.py","line":219,"content":"bias_i = self.out_layers[i].bias","contextAfter":[{"line":220,"content":""},{"line":221,"content":"if i == 0:"},{"line":222,"content":"weight_i = torch.cat([weight_i, self.cluster_weight], dim=0)"},{"line":223,"content":"bias_i = torch.cat([bias_i, self.cluster_bias], dim=0)"},{"line":224,"content":""},{"line":225,"content":"weights.append(weight_i)"}],"matches":["out_layers"]},{"file":"modeling_transfo_xl_utilities.py","line":228,"content":"head_weight, head_bias, head_proj = weights[0], biases[0], self.out_projs[0]","contextBefore":[{"line":222,"content":"weight_i = torch.cat([weight_i, self.cluster_weight], dim=0)"},{"line":223,"content":"bias_i = torch.cat([bias_i, self.cluster_bias], dim=0)"},{"line":224,"content":""},{"line":225,"content":"weights.append(weight_i)"},{"line":226,"content":"biases.append(bias_i)"},{"line":227,"content":""}],"contextAfter":[{"line":229,"content":"head_logit = self._compute_logit(hidden, head_weight, head_bias, head_proj)"},{"line":230,"content":""},{"line":231,"content":"out = hidden.new_empty((head_logit.size(0), self.n_token))"},{"line":232,"content":"head_logprob = F.log_softmax(head_logit, dim=1)"},{"line":233,"content":""},{"line":234,"content":"cutoff_values = [0] + self.cutoffs"}],"matches":["out_projs"]},{"file":"modeling_transfo_xl_utilities.py","line":241,"content":"weight_i, bias_i, proj_i = weights[i], biases[i], self.out_projs[i]","contextBefore":[{"line":235,"content":"for i in range(len(cutoff_values) - 1):"},{"line":236,"content":"start_idx, stop_idx = cutoff_values[i], cutoff_values[i + 1]"},{"line":237,"content":""},{"line":238,"content":"if i == 0:"},{"line":239,"content":"out[:, : self.cutoffs[0]] = head_logprob[:, : self.cutoffs[0]]"},{"line":240,"content":"else:"}],"contextAfter":[{"line":242,"content":""},{"line":243,"content":"tail_logit_i = self._compute_logit(hidden, weight_i, bias_i, proj_i)"},{"line":244,"content":"tail_logprob_i = F.log_softmax(tail_logit_i, dim=1)"},{"line":245,"content":""},{"line":246,"content":"logprob_i = head_logprob[:, -i] + tail_logprob_i"},{"line":247,"content":"out[:, start_idx, stop_idx] = logprob_i"}],"matches":["out_projs"]}]}}
```

9. **Tool call: edit_file**
Input:
```json
{
  "operations": [
    {
      "filePath": "/Users/mandixit5/Documents/running-swe-polybench5/huggingface__transformers-4759/src/transformers/modeling_transfo_xl.py",
      "originalContent": "class TransfoXLPreTrainedModel(PreTrainedModel):\n    \"\"\" An abstract class to handle weights initialization and\n        a simple interface for downloading and loading pretrained models.\n    \"\"\"\n\n    config_class = TransfoXLConfig\n    load_tf_weights = load_tf_weights_in_transfo_xl\n    base_model_prefix = \"transformer\"\n\n    def _init_weight(self, weight):\n        if self.config.init == \"uniform\":\n            nn.init.uniform_(weight, -self.config.init_range, self.config.init_range)\n        elif self.config.init == \"normal\":\n            nn.init.normal_(weight, 0.0, self.config.init_std)\n\n    def _init_bias(self, bias):\n        nn.init.constant_(bias, 0.0)\n\n    def _init_weights(self, m):\n        \"\"\" Initialize the weights.\n        \"\"\"\n        classname = m.__class__.__name__\n        if classname.find(\"Linear\") != -1:\n            if hasattr(m, \"weight\") and m.weight is not None:\n                self._init_weight(m.weight)\n            if hasattr(m, \"bias\") and m.bias is not None:\n                self._init_bias(m.bias)\n        elif classname.find(\"AdaptiveEmbedding\") != -1:\n            if hasattr(m, \"emb_projs\"):\n                for i in range(len(m.emb_projs)):\n                    if m.emb_projs[i] is not None:\n                        nn.init.normal_(m.emb_projs[i], 0.0, self.config.proj_init_std)\n        elif classname.find(\"Embedding\") != -1:\n            if hasattr(m, \"weight\"):\n                self._init_weight(m.weight)\n        elif classname.find(\"ProjectedAdaptiveLogSoftmax\") != -1:\n            if hasattr(m, \"cluster_weight\") and m.cluster_weight is not None:\n                self._init_weight(m.cluster_weight)\n            if hasattr(m, \"cluster_bias\") and m.cluster_bias is not None:\n                self._init_bias(m.cluster_bias)\n            if hasattr(m, \"out_projs\"):\n                for i in range(len(m.out_projs)):\n                    if m.out_projs[i] is not None:\n                        nn.init.normal_(m.out_projs[i], 0.0, self.config.proj_init_std)\n        elif classname.find(\"LayerNorm\") != -1:\n            if hasattr(m, \"weight\"):\n                nn.init.normal_(m.weight, 1.0, self.config.init_std)\n            if hasattr(m, \"bias\") and m.bias is not None:\n                self._init_bias(m.bias)\n        else:\n            if hasattr(m, \"r_emb\"):\n                self._init_weight(m.r_emb)\n            if hasattr(m, \"r_w_bias\"):\n                self._init_weight(m.r_w_bias)\n            if hasattr(m, \"r_r_bias\"):\n                self._init_weight(m.r_r_bias)\n            if hasattr(m, \"r_bias\"):\n                self._init_bias(m.r_bias)\n\n\nTRANSFO_XL_START_DOCSTRING = r\"\"\"",
      "newContent": "class TransfoXLPreTrainedModel(PreTrainedModel):\n    \"\"\" An abstract class to handle weights initialization and\n        a simple interface for downloading and loading pretrained models.\n    \"\"\"\n\n    config_class = TransfoXLConfig\n    load_tf_weights = load_tf_weights_in_transfo_xl\n    base_model_prefix = \"transformer\"\n\n    def resize_token_embeddings(self, new_num_tokens=None):\n        \"\"\"Resize Transformer-XL's adaptive input and output embeddings.\"\"\"\n        base_model = getattr(self, self.base_model_prefix, self)\n        old_num_tokens = base_model.get_input_embeddings().n_token\n        model_embeds = base_model._resize_token_embeddings(new_num_tokens)\n        if new_num_tokens is None:\n            return model_embeds\n\n        self.config.vocab_size = new_num_tokens\n        base_model.vocab_size = new_num_tokens\n        base_model.n_token = new_num_tokens\n\n        if hasattr(self, \"crit\"):\n            old_output_embeddings = self.crit.out_layers[-1]\n            new_num_tokens_layer = old_output_embeddings.out_features + new_num_tokens - old_num_tokens\n            if new_num_tokens_layer ", line 2, in 
ModuleNotFoundError: No module named 'transformers'
__CMD_FINISHED__ 1
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 2 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk python3 -m compileall -q src/transformers/modeling_transfo_xl.py'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

13. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "PYTHONPATH=src /Users/mandixit5/.slingshot/bin/rtk python3 - ", line 2, in 
  File "/Users/mandixit5/Documents/running-swe-polybench5/huggingface__transformers-4759/src/transformers/__init__.py", line 99, in 
    from .pipelines import (
  File "/Users/mandixit5/Documents/running-swe-polybench5/huggingface__transformers-4759/src/transformers/pipelines.py", line 36, in 
    from .tokenization_auto import AutoTokenizer
  File "/Users/mandixit5/Documents/running-swe-polybench5/huggingface__transformers-4759/src/transformers/tokenization_auto.py", line 48, in 
    from .tokenization_camembert import CamembertTokenizer
  File "/Users/mandixit5/Documents/running-swe-polybench5/huggingface__transformers-4759/src/transformers/tokenization_camembert.py", line 23, in 
    import sentencepiece as spm
ModuleNotFoundError: No module named 'sentencepiece'
__CMD_FINISHED__ 1
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

14. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "PYTHONPATH=src /Users/mandixit5/.slingshot/bin/rtk python3 - ", line 4, in 
  File "/Users/mandixit5/Documents/running-swe-polybench5/huggingface__transformers-4759/src/transformers/__init__.py", line 99, in 
    from .pipelines import (
  File "/Users/mandixit5/Documents/running-swe-polybench5/huggingface__transformers-4759/src/transformers/pipelines.py", line 36, in 
    from .tokenization_auto import AutoTokenizer
  File "/Users/mandixit5/Documents/running-swe-polybench5/huggingface__transformers-4759/src/transformers/tokenization_auto.py", line 55, in 
    from .tokenization_marian import MarianTokenizer
  File "/Users/mandixit5/Documents/running-swe-polybench5/huggingface__transformers-4759/src/transformers/tokenization_marian.py", line 234, in 
    def load_spm(path: str) -> sentencepiece.SentencePieceProcessor:
AttributeError: module 'sentencepiece' has no attribute 'SentencePieceProcessor'
__CMD_FINISHED__ 1
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

15. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "PYTHONPATH=src /Users/mandixit5/.slingshot/bin/rtk python3 -  /Users/mandixit5/Documents/running-swe-polybench5/swe-results/huggingface__transformers-4759.patch",
      "cwd": "/running-swe-polybench5/huggingface__transformers-4759",
      "profileName": "zsh",
      "readTerminalFullOutput": false,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to generate the requested canonical patch from the production-only working-tree diff and write it to the exact benchmark output path."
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
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc 'git --no-pager diff -- src/transformers/modeling_transfo_xl.py > /Users/mandixit5/Documents/running-swe-polybench5/swe-results/huggingface__transformers-4759.patch'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Output (last 1 lines, 18 chars) ---
__CMD_FINISHED__ 0
--- End of Output ---
═════════════════════════════════════════════════════════════════════════

```

18. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk grep '^diff --git\\|^--- \\|^+++ ' /Users/mandixit5/Documents/running-swe-polybench5/swe-results/huggingface__transformers-4759.patch",
      "cwd": "/running-swe-polybench5/huggingface__transformers-4759",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git apply --check /Users/mandixit5/Documents/running-swe-polybench5/swe-results/huggingface__transformers-4759.patch",
      "cwd": "/running-swe-polybench5/huggingface__transformers-4759",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff --name-only",
      "cwd": "/running-swe-polybench5/huggingface__transformers-4759",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git status --short",
      "cwd": "/running-swe-polybench5/huggingface__transformers-4759",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to verify the generated patch headers contain only the Transformer-XL production file, confirm the patch applies cleanly, and ensure the checkout has no test files or artifacts among its changes."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 4
Number of Successful Commands: 3
Number of Failed Commands: 1
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 4                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk grep '"'"'^diff --git\|^--- \|^+++ '"'"' /Users/mandixit5/Documents/running-swe-polybench5/swe-results/huggingface__transformers-4759.patch'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
diff --git a/src/transformers/modeling_transfo_xl.py b/src/transformers/modeling_transfo_xl.py
--- a/src/transformers/modeling_transfo_xl.py
+++ b/src/transformers/modeling_transfo_xl.py
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 2 of 4                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git apply --check /Users/mandixit5/Documents/running-swe-polybench5/swe-results/huggingface__transformers-4759.patch'
Status: ERROR
─────────────────────────────────────────────────────────────────────────
Output:
Command failed with exit code 1.

--- Full Output ---
error: patch failed: src/transformers/modeling_transfo_xl.py:457
error: src/transformers/modeling_transfo_xl.py: patch does not apply
__CMD_FINISHED__ 1
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 3 of 4                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff --name-only'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
src/transformers/modeling_transfo_xl.py

Changes:

__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 4 of 4                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git status --short'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
M src/transformers/modeling_transfo_xl.py__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

19. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff --check",
      "cwd": "/running-swe-polybench5/huggingface__transformers-4759",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git apply --check --cached /Users/mandixit5/Documents/running-swe-polybench5/swe-results/huggingface__transformers-4759.patch",
      "cwd": "/running-swe-polybench5/huggingface__transformers-4759",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git apply --check --reverse /Users/mandixit5/Documents/running-swe-polybench5/swe-results/huggingface__transformers-4759.patch",
      "cwd": "/running-swe-polybench5/huggingface__transformers-4759",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to finish patch validation by checking whitespace and validating the patch against the unchanged index and in reverse against the current modified working tree."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 3
Number of Successful Commands: 3
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 3                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff --check'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 2 of 3                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git apply --check --cached /Users/mandixit5/Documents/running-swe-polybench5/swe-results/huggingface__transformers-4759.patch'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 3 of 3                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git apply --check --reverse /Users/mandixit5/Documents/running-swe-polybench5/swe-results/huggingface__transformers-4759.patch'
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

Implemented the Transformer-XL adaptive embedding resize fix.

### Changes
- Resizes the correct adaptive input embedding partition.
- Resizes adaptive softmax output weights and bias.
- Preserves existing token parameters.
- Supports vocabulary growth and shrinkage above the largest cutoff.
- Updates vocabulary and cutoff metadata.
- Reties weights when configured.

### Verification
- Focused checks passed for:
  - Adaptive embeddings (`div_val=4`)
  - Standard embeddings (`div_val=1`)
  - Tied and untied output weights
  - Vocabulary growth and shrinkage
  - Forward output dimensions
- Python compilation passed.
- `git diff --check` passed.
- Patch apply validation passed.
- Patch contains only:
  - `src/transformers/modeling_transfo_xl.py`
- No test files or test artifacts are included.

Patch created at:

`/Users/mandixit5/Documents/running-swe-polybench5/swe-results/huggingface__transformers-4759.patch`

---
