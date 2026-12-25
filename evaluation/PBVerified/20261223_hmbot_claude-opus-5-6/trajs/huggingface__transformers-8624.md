# huggingface__transformers-8624

Local evaluation result: resolved.

Submitted patch SHA-256: `f9f6334d05f5b0ec9fdab67e2a8b5f2ed8b47f9b243ec835068119e6dbb19341`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -rn "steps_trained_in_current_epoch\|epochs_trained" --include=*.py . | grep -v "^./examples/research" | head -80; python -c 'import transformers; print(transformers.__file__)'
~~~

#### 2. bash

~~~
cd /testbed; cat tests/test_trainer.py; git log --oneline -8 -- src/transformers/trainer.py tests/test_trainer.py
~~~

#### 3. bash

~~~
cd /testbed; grep -n "def " src/transformers/trainer.py; sed -n 560,860p src/transformers/trainer.py
~~~

**Result 1**

~~~
exit code 0, 13.1s
cdfa56af [Tokenizer Doc] Improve tokenizer summary (#8622)
2f9d49b3 Adding PrefixConstrainedLogitsProcessor (#8529)
3bc15400 New TF loading weights (#8490)
./src/transformers/trainer.py:671:        epochs_trained = 0
./src/transformers/trainer.py:672:        steps_trained_in_current_epoch = 0
./src/transformers/trainer.py:677:            epochs_trained = self.state.global_step // num_update_steps_per_epoch
./src/transformers/trainer.py:678:            steps_trained_in_current_epoch = self.state.global_step % (num_update_steps_per_epoch)
./src/transformers/trainer.py:681:            logger.info("  Continuing training from epoch %d", epochs_trained)
./src/transformers/trainer.py:683:            logger.info("  Will skip the first %d steps in the first epoch", steps_trained_in_current_epoch)
./src/transformers/trainer.py:709:        for epoch in range(epochs_trained, num_train_epochs):
./src/transformers/trainer.py:731:                if steps_trained_in_current_epoch > 0:
./src/transformers/trainer.py:732:                    steps_trained_in_current_epoch -= 1
./src/transformers/trainer_tf.py:489:            epochs_trained = 0
./src/transformers/trainer_tf.py:490:            steps_trained_in_current_epoch = 0
./src/transformers/trainer_tf.py:500:                epochs_trained = self.global_step // self.steps_per_epoch
./src/transformers/trainer_tf.py:501:                steps_trained_in_current_epoch = self.global_step % self.steps_per_epoch
./src/transformers/trainer_tf.py:504:                logger.info("  Continuing training from epoch %d", epochs_trained)
./src/transformers/trainer_tf.py:506:                logger.info("  Will skip the first %d steps in the first epoch", steps_trained_in_current_epoch)
./src/transformers/trainer_tf.py:530:            for epoch_iter in range(epochs_trained, int(epochs)):
./src/transformers/trainer_tf.py:538:                    if steps_trained_in_current_epoch > 0:
./src/transformers/trainer_tf.py:539:                        steps_trained_in_current_epoch -= 1
./examples/distillation/run_squad_w_distillation.py:164:    epochs_trained = 0
./examples/distillation/run_squad_w_distillation.py:165:    steps_trained_in_current_epoch = 0
./examples/distillation/run_squad_w_distillation.py:172:            epochs_trained = global_step // (len(train_dataloader) // args.gradient_accumulation_steps)
./examples/distillation/run_squad_w_distillation.py:173:            steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)
./examples/distillation/run_squad_w_distillation.py:176:            logger.info("  Continuing training from epoch %d", epochs_trained)
./examples/distillation/run_squad_w_distillation.py:178:            logger.info("  Will skip the first %d steps in the first epoch", steps_trained_in_current_epoch)
./examples/distillation/run_squad_w_distillation.py:185:        epochs_trained, int(args.num_train_epochs), desc="Epoch", disable=args.local_rank not in [-1, 0]
./examples/distillation/run_squad_w_distillation.py:195:            if steps_trained_in_current_epoch > 0:
./examples/distillation/run_squad_w_distillation.py:196:                steps_trained_in_current_epoch -= 1
./examples/text-classification/run_xnli.py:134:    epochs_trained = 0
./examples/text-classification/run_xnli.py:135:    steps_trained_in_current_epoch = 0
./examples/text-classification/run_xnli.py:140:        epochs_trained = global_step // (len(train_dataloader) // args.gradient_accumulation_steps)
./examples/text-classification/run_xnli.py:141:        steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)
./examples/text-classification/run_xnli.py:144:        logger.info("  Continuing training from epoch %d", epochs_trained)
./examples/text-classification/run_xnli.py:146:        logger.info("  Will skip the first %d steps in the first epoch", steps_trained_in_current_epoch)
./examples/text-classification/run_xnli.py:151:        epochs_trained, int(args.num_train_epochs), desc="Epoch", disable=args.local_rank not in [-1, 0]
./examples/text-classification/run_xnli.py:158:            if steps_trained_in_current_epoch > 0:
./examples/text-classification/run_xnli.py:159:                steps_trained_in_current_epoch -= 1
./examples/bert-loses-patience/run_glue_with_pabee.py:146:    epochs_trained = 0
./examples/bert-loses-patience/run_glue_with_pabee.py:147:    steps_trained_in_current_epoch = 0
./examples/bert-loses-patience/run_glue_with_pabee.py:152:        epochs_trained = global_step // (len(train_dataloader) // args.gradient_accumulation_steps)
./examples/bert-loses-patience/run_glue_with_pabee.py:153:        steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)
./examples/bert-loses-patience/run_glue_with_pabee.py:156:        logger.info("  Continuing training from epoch %d", epochs_trained)
./examples/bert-loses-patience/run_glue_with_pabee.py:160:            steps_trained_in_current_epoch,
./examples/bert-loses-patience/run_glue_with_pabee.py:166:        epochs_trained,
./examples/bert-loses-patience/run_glue_with_pabee.py:177:            if steps_trained_in_current_epoch > 0:
./examples/bert-loses-patience/run_glue_with_pabee.py:178:                steps_trained_in_current_epoch -= 1
./examples/movement-pruning/masked_run_squad.py:211:    epochs_trained = 0
./examples/movement-pruning/masked_run_squad.py:212:    steps_trained_in_current_epoch = 0
./examples/movement-pruning/masked_run_squad.py:219:            epochs_trained = global_step // (len(train_dataloader) // args.gradient_accumulation_steps)
./examples/movement-pruning/masked_run_squad.py:220:            steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)
./examples/movement-pruning/masked_run_squad.py:223:            logger.info("  Continuing training from epoch %d", epochs_trained)
./examples/movement-pruning/masked_run_squad.py:225:            logger.info("  Will skip the first %d steps in the first epoch", steps_trained_in_current_epoch)
./examples/movement-pruning/masked_run_squad.py:232:        epochs_trained, int(args.num_train_epochs), desc="Epoch", disable=args.local_rank not in [-1, 0]
./examples/movement-pruning/masked_run_squad.py:242:            if steps_trained_in_current_epoch > 0:
./examples/movement-pruning/masked_run_squad.py:243:                steps_trained_in_current_epoch -= 1
./examples/movement-pruning/masked_run_glue.py:203:    epochs_trained = 0
./examples/movement-pruning/masked_run_glue.py:204:    steps_trained_in_current_epoch = 0
./examples/movement-pruning/masked_run_glue.py:212:        epochs_trained = global_step // (len(train_dataloader) // args.gradient_accumulation_steps)
./examples/movement-pruning/masked_run_glue.py:213:        steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)
./examples/movement-pruning/masked_run_glue.py:216:        logger.info("  Continuing training from epoch %d", epochs_trained)
./examples/movement-pruning/masked_run_glue.py:218:        logger.info("  Will skip the first %d steps in the first epoch", steps_trained_in_current_epoch)
./examples/movement-pruning/masked_run_glue.py:223:        epochs_trained,
./examples/movement-pruning/masked_run_glue.py:234:            if steps_trained_in_current_epoch > 0:
./examples/movement-pruning/masked_run_glue.py:235:                steps_trained_in_current_epoch -= 1
./examples/question-answering/run_squad.py:146:    epochs_trained = 0
./examples/question-answering/run_squad.py:147:    steps_trained_in_current_epoch = 0
./examples/question-answering/run_squad.py:154:            epochs_trained = global_step // (len(train_dataloader) // args.gradient_accumulation_steps)
./examples/question-answering/run_squad.py:155:            steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)
./examples/question-answering/run_squad.py:158:            logger.info("  Continuing training from epoch %d", epochs_trained)
./examples/question-answering/run_squad.py:160:            logger.info("  Will skip the first %d steps in the first epoch", steps_trained_in_current_epoch)
./examples/question-answering/run_squad.py:167:        epochs_trained, int(args.num_train_epochs), desc="Epoch", disable=args.local_rank not in [-1, 0]
./examples/question-answering/run_squad.py:177:            if steps_trained_in_current_epoch > 0:
./examples/question-answering/run_squad.py:178:                steps_trained_in_current_epoch -= 1
2026-12-23 06:28:06.812417: I tensorflow/tsl/cuda/cudart_stub.cc:28] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 06:28:07.924152: I tensorflow/tsl/cuda/cudart_stub.cc:28] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 06:28:07.931256: I tensorflow/core/platform/cpu_feature_guard.cc:182] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
2026-12-23 06:28:10.033969: W tensorflow/compiler/tf2tensorrt/utils/py_utils.cc:38] TF-TRT Warning: Could not find TensorRT
/usr/local/lib/python3.8/site-packages/torch/cuda/__init__.py:52: UserWarning: CUDA initialization: Found no NVIDIA driver on your system. Please check that you have an NVIDIA GPU and installed a driver from http://www.nvidia.com/Download/index.aspx (Triggered internally at  /pytorch/c10/cuda/CUDAFunctions.cpp:100.)
  return torch._C._cuda_getDeviceCount() > 0
/testbed/src/transformers/__init__.py

~~~

**Result 2**

~~~
exit code 0, 0.3s
# coding=utf-8
# Copyright 2018 the HuggingFace Inc. team.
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

import dataclasses
import os
import tempfile
import unittest

import numpy as np

from transformers import AutoTokenizer, EvaluationStrategy, PretrainedConfig, TrainingArguments, is_torch_available
from transformers.file_utils import WEIGHTS_NAME
from transformers.testing_utils import (
    get_tests_dir,
    require_datasets,
    require_optuna,
    require_sentencepiece,
    require_tokenizers,
    require_torch,
    slow,
)
from transformers.utils.hp_naming import TrialShortNamer


if is_torch_available():
    import torch
    from torch.utils.data import IterableDataset

    from transformers import (
        AutoModelForMaskedLM,
        AutoModelForSequenceClassification,
        DataCollatorForLanguageModeling,
        GlueDataset,
        GlueDataTrainingArguments,
        LineByLineTextDataset,
        PreTrainedModel,
        TextDataset,
        Trainer,
        TrainerState,
    )


PATH_SAMPLE_TEXT = f"{get_tests_dir()}/fixtures/sample_text.txt"


class RegressionDataset:
    def __init__(self, a=2, b=3, length=64, seed=42, label_names=None):
        np.random.seed(seed)
        self.label_names = ["labels"] if label_names is None else label_names
        self.length = length
        self.x = np.random.normal(size=(length,)).astype(np.float32)
        self.ys = [a * self.x + b + np.random.normal(scale=0.1, size=(length,)) for _ in self.label_names]
        self.ys = [y.astype(np.float32) for y in self.ys]

    def __len__(self):
        return self.length

    def __getitem__(self, i):
        result = {name: y[i] for name, y in zip(self.label_names, self.ys)}
        result["input_x"] = self.x[i]
        return result


class DynamicShapesDataset:
    def __init__(self, length=64, seed=42, batch_size=8):
        self.length = length
        np.random.seed(seed)
        sizes = np.random.randint(1, 20, (length // batch_size,))
        # For easy batching, we make every batch_size consecutive samples the same size.
        self.xs = [np.random.normal(size=(s,)) for s in sizes.repeat(batch_size)]
        self.ys = [np.random.normal(size=(s,)) for s in sizes.repeat(batch_size)]

    def __len__(self):
        return self.length

    def __getitem__(self, i):
        return {"input_x": self.xs[i], "labels": self.ys[i]}


class AlmostAccuracy:
    def __init__(self, thresh=0.25):
        self.thresh = thresh

    def __call__(self, eval_pred):
        predictions, labels = eval_pred
        true = np.abs(predictions - labels) <= self.thresh
        return {"accuracy": true.astype(np.float32).mean().item()}


class RegressionModelConfig(PretrainedConfig):
    def __init__(self, a=0, b=0, double_output=False, **kwargs):
        super().__init__(**kwargs)
        self.a = a
        self.b = b
        self.double_output = double_output


if is_torch_available():

    class SampleIterableDataset(IterableDataset):
        """
        Criteria is not whether it is IterableDataset or not, criteria is whether __len__ is implemented
        """

        def __init__(self, file_path, tokenizer):
            self.ds = TextDataset(file_path=file_path, tokenizer=tokenizer, block_size=64)

        def __iter__(self):
            for i in range(len(self.ds)):
                yield self.ds[i]

    class RegressionModel(torch.nn.Module):
        def __init__(self, a=0, b=0, double_output=False):
            super().__init__()
            self.a = torch.nn.Parameter(torch.tensor(a).float())
            self.b = torch.nn.Parameter(torch.tensor(b).float())
            self.double_output = double_output
            self.config = None

        def forward(self, input_x=None, labels=None, **kwargs):
            y = input_x * self.a + self.b
            if labels is None:
                return (y, y) if self.double_output else (y,)
            loss = torch.nn.functional.mse_loss(y, labels)
            return (loss, y, y) if self.double_output else (loss, y)

    class RegressionPreTrainedModel(PreTrainedModel):
        config_class = RegressionModelConfig
        base_model_prefix = "regression"

        def __init__(self, config):
            super().__init__(config)
            self.a = torch.nn.Parameter(torch.tensor(config.a).float())
            self.b = torch.nn.Parameter(torch.tensor(config.b).float())
            self.double_output = config.double_output

        def forward(self, input_x=None, labels=None, **kwargs):
            y = input_x * self.a + self.b
            if labels is None:
                return (y, y) if self.double_output else (y,)
            loss = torch.nn.functional.mse_loss(y, labels)
            return (loss, y, y) if self.double_output else (loss, y)

    def get_regression_trainer(a=0, b=0, double_output=False, train_len=64, eval_len=64, pretrained=True, **kwargs):
        label_names = kwargs.get("label_names", None)
        train_dataset = RegressionDataset(length=train_len, label_names=label_names)
        eval_dataset = RegressionDataset(length=eval_len, label_names=label_names)
        if pretrained:
            config = RegressionModelConfig(a=a, b=b, double_output=double_output)
            model = RegressionPreTrainedModel(config)
        else:
            model = RegressionModel(a=a, b=b, double_output=double_output)
        compute_metrics = kwargs.pop("compute_metrics", None)
        data_collator = kwargs.pop("data_collator", None)
        optimizers = kwargs.pop
...[16456 characters omitted]...
qual(state, state1)

    def test_load_best_model_at_end(self):
        total = int(self.n_epochs * 64 / self.batch_size)
        with tempfile.TemporaryDirectory() as tmpdir:
            trainer = get_regression_trainer(
                a=1.5,
                b=2.5,
                output_dir=tmpdir,
                learning_rate=0.1,
                eval_steps=5,
                evaluation_strategy="steps",
                load_best_model_at_end=True,
            )
            self.assertFalse(trainer.args.greater_is_better)
            trainer.train()
            self.check_saved_checkpoints(tmpdir, 5, total)
            self.check_best_model_has_been_loaded(tmpdir, 5, total, trainer, "eval_loss")

        with tempfile.TemporaryDirectory() as tmpdir:
            trainer = get_regression_trainer(
                a=1.5,
                b=2.5,
                output_dir=tmpdir,
                learning_rate=0.1,
                eval_steps=5,
                evaluation_strategy="steps",
                load_best_model_at_end=True,
                metric_for_best_model="accuracy",
                compute_metrics=AlmostAccuracy(),
            )
            self.assertTrue(trainer.args.greater_is_better)
            trainer.train()
            self.check_saved_checkpoints(tmpdir, 5, total)
            self.check_best_model_has_been_loaded(tmpdir, 5, total, trainer, "eval_accuracy", greater_is_better=True)

        # Save is done every eval regardless of the strategy
        with tempfile.TemporaryDirectory() as tmpdir:
            trainer = get_regression_trainer(
                a=1.5,
                b=2.5,
                output_dir=tmpdir,
                learning_rate=0.1,
                evaluation_strategy="epoch",
                load_best_model_at_end=True,
                metric_for_best_model="accuracy",
                compute_metrics=AlmostAccuracy(),
            )
            self.assertTrue(trainer.args.greater_is_better)
            trainer.train()
            self.check_saved_checkpoints(tmpdir, 64 // self.batch_size, total)
            self.check_best_model_has_been_loaded(
                tmpdir, 64 // self.batch_size, total, trainer, "eval_accuracy", greater_is_better=True
            )

        # Test this works with a non PreTrainedModel
        with tempfile.TemporaryDirectory() as tmpdir:
            trainer = get_regression_trainer(
                output_dir=tmpdir,
                learning_rate=0.1,
                eval_steps=5,
                evaluation_strategy="steps",
                load_best_model_at_end=True,
                pretrained=False,
            )
            self.assertFalse(trainer.args.greater_is_better)
            trainer.train()
            self.check_saved_checkpoints(tmpdir, 5, total, is_pretrained=False)
            self.check_best_model_has_been_loaded(tmpdir, 5, total, trainer, "eval_loss", is_pretrained=False)

    @slow
    def test_trainer_eval_mrpc(self):
        MODEL_ID = "bert-base-cased-finetuned-mrpc"
        tokenizer = AutoTokenizer.from_pretrained(MODEL_ID)
        model = AutoModelForSequenceClassification.from_pretrained(MODEL_ID)
        data_args = GlueDataTrainingArguments(
            task_name="mrpc", data_dir=f"{get_tests_dir()}/fixtures/tests_samples/MRPC", overwrite_cache=True
        )
        eval_dataset = GlueDataset(data_args, tokenizer=tokenizer, mode="dev")

        training_args = TrainingArguments(output_dir="./examples", no_cuda=True)
        trainer = Trainer(model=model, args=training_args, eval_dataset=eval_dataset)
        result = trainer.evaluate()
        self.assertLess(result["eval_loss"], 0.2)

    @slow
    def test_trainer_eval_lm(self):
        MODEL_ID = "distilroberta-base"
        tokenizer = AutoTokenizer.from_pretrained(MODEL_ID)
        dataset = LineByLineTextDataset(
            tokenizer=tokenizer,
            file_path=PATH_SAMPLE_TEXT,
            block_size=tokenizer.max_len_single_sentence,
        )
        self.assertEqual(len(dataset), 31)

    def test_trainer_iterable_dataset(self):
        # Simulate Language Modeling with an IterableDataset, with no __len__ method
        # Pick-up a tiny model, so it works on CPU
        # See Issue #5990: https://github.com/huggingface/transformers/issues/5990
        MODEL_ID = "sshleifer/tiny-distilbert-base-cased"
        model = AutoModelForMaskedLM.from_pretrained(MODEL_ID)
        tokenizer = AutoTokenizer.from_pretrained(MODEL_ID)
        train_dataset = SampleIterableDataset(file_path=PATH_SAMPLE_TEXT, tokenizer=tokenizer)
        training_args = TrainingArguments(output_dir="./examples", no_cuda=True, max_steps=2)
        data_collator = DataCollatorForLanguageModeling(tokenizer=tokenizer, mlm=True, mlm_probability=0.15)

        training_args = TrainingArguments(output_dir="./examples", no_cuda=True, max_steps=2)
        trainer = Trainer(model=model, args=training_args, train_dataset=train_dataset, data_collator=data_collator)
        trainer.train()

        loader = trainer.get_train_dataloader()
        self.assertIsInstance(loader, torch.utils.data.DataLoader)
        self.assertIsInstance(loader.sampler, torch.utils.data.dataloader._InfiniteConstantSampler)

        # Exception if giving iterable dataset and no max_steps
        with self.assertRaises(ValueError):
            training_args = TrainingArguments(output_dir="./examples", no_cuda=True)
            _ = Trainer(model=model, args=training_args, train_dataset=train_dataset, data_collator=data_collator)

        # Exception if eval_dataset is iterable in __init__
        with self.assertRaises(ValueError):
            training_args = TrainingArguments(output_dir="./examples", no_cuda=True, max_steps=2)
            _ = Trainer(
                model=model,
                args=training_args,
                train_dataset=train_dataset,
                eval_dataset=train_dataset,
                data_collator=data_collator,
            )

        # Exception if predicting with iterable dataset
        with self.assertRaises(ValueError):
            training_args = TrainingArguments(output_dir="./examples", no_cuda=True)
            trainer = Trainer(model=model, args=training_args, data_collator=data_collator)
            trainer.predict(train_dataset)

        # Exception if evaluating with iterable dataset
        with self.assertRaises(ValueError):
            training_args = TrainingArguments(output_dir="./examples", no_cuda=True)
            trainer = Trainer(model=model, args=training_args, data_collator=data_collator)
            trainer.evaluate(train_dataset)

    def test_num_train_epochs_in_training(self):
        # len(train_dl) < gradient_accumulation_steps shouldn't give ``ZeroDivisionError`` when ``max_steps`` is given.
        # It should give 1 update step for each epoch.
        trainer = get_regression_trainer(
            max_steps=3, train_len=64, per_device_train_batch_size=16, gradient_accumulation_steps=5
        )
        train_output = trainer.train()
        self.assertEqual(train_output.global_step, 3)

        # Even ``max_steps`` is not specified, we still expect 1 update step for each epoch if
        # len(train_dl) < gradient_accumulation_steps.
        trainer = get_regression_trainer(train_len=64, per_device_train_batch_size=16, gradient_accumulation_steps=5)
        train_output = trainer.train()
        self.assertEqual(train_output.global_step, int(self.n_epochs))

    def test_flos_extraction(self):
        trainer = get_regression_trainer(learning_rate=0.1)

        def assert_flos_extraction(trainer, wrapped_model_to_check):
            self.assertEqual(trainer.model, trainer._actual_model(wrapped_model_to_check))
            self.assertGreaterEqual(getattr(trainer._actual_model(wrapped_model_to_check).config, "total_flos", 0), 0)

        # with plain model
        assert_flos_extraction(trainer, trainer.model)

        # with enforced DataParallel
        assert_flos_extraction(trainer, torch.nn.DataParallel(trainer.model))


@require_torch
@require_optuna
class TrainerHyperParameterIntegrationTest(unittest.TestCase):
    def setUp(self):
        args = TrainingArguments(".")
        self.n_epochs = args.num_train_epochs
        self.batch_size = args.train_batch_size

    def test_hyperparameter_search(self):
        class MyTrialShortNamer(TrialShortNamer):
            DEFAULTS = {"a": 0, "b": 0}

        def hp_space(trial):
            return {}

        def model_init(trial):
            if trial is not None:
                a = trial.suggest_int("a", -4, 4)
                b = trial.suggest_int("b", -4, 4)
            else:
                a = 0
                b = 0
            config = RegressionModelConfig(a=a, b=b, double_output=False)

            return RegressionPreTrainedModel(config)

        def hp_name(trial):
            return MyTrialShortNamer.shortname(trial.params)

        with tempfile.TemporaryDirectory() as tmp_dir:
            trainer = get_regression_trainer(
                output_dir=tmp_dir,
                learning_rate=0.1,
                logging_steps=1,
                evaluation_strategy=EvaluationStrategy.EPOCH,
                num_train_epochs=4,
                disable_tqdm=True,
                load_best_model_at_end=True,
                logging_dir="runs",
                run_name="test",
                model_init=model_init,
            )
            trainer.hyperparameter_search(direction="minimize", hp_space=hp_space, hp_name=hp_name, n_trials=4)
f6fe41c9 Reset loss to zero on logging in Trainer to avoid bfloat16 issues (#8561)
dd52804f Remove deprecated (#8604)
c89bdfbe Reorganize repo (#8580)
bf8625e7 add evaluate doc - trainer.evaluate returns 'epoch' from training (#8273)
61073099 fixed default labels for QA model (#8399)
04e442d5 Make Trainer evaluation handle dynamic seq_length (#8336)
4c19f3ba Clean Trainer tests and datasets dep (#8268)
8f1c960e Fix two bugs with --logging_first_step (#8193)

~~~

**Result 3**

~~~
exit code 0, 0.2s
218:    def __init__(
307:    def add_callback(self, callback):
318:    def pop_callback(self, callback):
334:    def remove_callback(self, callback):
345:    def _remove_unused_columns(self, dataset: "datasets.Dataset", description: Optional[str] = None):
361:    def _get_train_sampler(self) -> Optional[torch.utils.data.sampler.Sampler]:
375:    def get_train_dataloader(self) -> DataLoader:
397:    def _get_eval_sampler(self, eval_dataset: Dataset) -> Optional[torch.utils.data.sampler.Sampler]:
405:    def get_eval_dataloader(self, eval_dataset: Optional[Dataset] = None) -> DataLoader:
434:    def get_test_dataloader(self, test_dataset: Dataset) -> DataLoader:
460:    def create_optimizer_and_scheduler(self, num_training_steps: int):
490:    def num_examples(self, dataloader: DataLoader) -> int:
498:    def _hp_search_setup(self, trial: Union["optuna.Trial", Dict[str, Any]]):
519:    def _report_to_hp_search(
534:    def _tune_save_checkpoint(self):
546:    def call_model_init(self, trial=None):
560:    def train(self, model_path: Optional[str] = None, trial: Union["optuna.Trial", Dict[str, Any]] = None):
822:    def _maybe_log_save_evaluate(self, tr_loss, model, trial, epoch):
850:    def _save_checkpoint(self, model, trial, metrics=None):
907:    def _load_optimizer_and_scheduler(self, model_path):
935:    def hyperparameter_search(
1017:    def log(self, logs: Dict[str, float]) -> None:
1034:    def _prepare_inputs(self, inputs: Dict[str, Union[torch.Tensor, Any]]) -> Dict[str, Union[torch.Tensor, Any]]:
1048:    def training_step(self, model: nn.Module, inputs: Dict[str, Union[torch.Tensor, Any]]) -> torch.Tensor:
1092:    def compute_loss(self, model, inputs):
1105:    def is_local_process_zero(self) -> bool:
1115:    def is_world_process_zero(self) -> bool:
1125:    def save_model(self, output_dir: Optional[str] = None):
1137:    def _save_tpu(self, output_dir: Optional[str] = None):
1157:    def _save(self, output_dir: Optional[str] = None):
1175:    def store_flos(self):
1183:    def _sorted_checkpoints(self, checkpoint_prefix=PREFIX_CHECKPOINT_DIR, use_mtime=False) -> List[str]:
1207:    def _rotate_checkpoints(self, use_mtime=False) -> None:
1222:    def evaluate(self, eval_dataset: Optional[Dataset] = None) -> Dict[str, float]:
1263:    def predict(self, test_dataset: Dataset) -> PredictionOutput:
1295:    def prediction_loop(
1397:    def _gather_and_numpify(self, tensors, name):
1411:    def prediction_step(
1471:    def floating_point_ops(self, inputs: Dict[str, Union[torch.Tensor, Any]]):
1494:    def _actual_model(
    def train(self, model_path: Optional[str] = None, trial: Union["optuna.Trial", Dict[str, Any]] = None):
        """
        Main training entry point.

        Args:
            model_path (:obj:`str`, `optional`):
                Local path to the model if the model to train has been instantiated from a local path. If present,
                training will resume from the optimizer/scheduler states loaded here.
            trial (:obj:`optuna.Trial` or :obj:`Dict[str, Any]`, `optional`):
                The trial run or the hyperparameter dictionary for hyperparameter search.
        """
        # This might change the seed so needs to run first.
        self._hp_search_setup(trial)

        # Model re-init
        if self.model_init is not None:
            # Seed must be set before instantiating the model when using model_init.
            set_seed(self.args.seed)

            model = self.call_model_init(trial)

            self.model = model.to(self.args.device)

            # Reinitializes optimizer and scheduler
            self.optimizer, self.lr_scheduler = None, None

        # Keeping track whether we can can len() on the dataset or not
        train_dataset_is_sized = isinstance(self.train_dataset, collections.abc.Sized)

        # Data loader and number of training steps
        train_dataloader = self.get_train_dataloader()

        # Setting up training control variables:
        # number of training epochs: num_train_epochs
        # number of training steps per epoch: num_update_steps_per_epoch
        # total number of training steps to execute: max_steps
        if train_dataset_is_sized:
            num_update_steps_per_epoch = len(train_dataloader) // self.args.gradient_accumulation_steps
            num_update_steps_per_epoch = max(num_update_steps_per_epoch, 1)
            if self.args.max_steps > 0:
                max_steps = self.args.max_steps
                num_train_epochs = self.args.max_steps // num_update_steps_per_epoch + int(
                    self.args.max_steps % num_update_steps_per_epoch > 0
                )
            else:
                max_steps = math.ceil(self.args.num_train_epochs * num_update_steps_per_epoch)
                num_train_epochs = math.ceil(self.args.num_train_epochs)
        else:
            # see __init__. max_steps is set when the dataset has no __len__
            max_steps = self.args.max_steps
            num_train_epochs = 1
            num_update_steps_per_epoch = max_steps

        self.create_optimizer_and_scheduler(num_training_steps=max_steps)
        self.state = TrainerState()
        self.state.is_hyper_param_search = trial is not None

        # Check if saved optimizer or scheduler states exist
        self._load_optimizer_and_scheduler(model_path)

        # Mixed precision training with apex (torch < 1.6)
        model = self.model
        if self.args.fp16 and _use_apex:
            if not is_apex_available():
                raise ImportError("Please install apex from https://www.github.com/nvidia/apex to use fp16 training.")
            model, self.optimizer = amp.initialize(model, self.optimizer, opt_level=self.args.fp16_opt_level)

        # Multi-gpu training (should be after apex fp16 initialization)
        if self.args.n_gpu > 1:
            model = torch.nn.DataParallel(model)

        # Distributed training (should be after apex fp16 initialization)
        if s
...[1414 characters omitted]...
e = %d", self.args.per_device_train_batch_size)
        logger.info("  Total train batch size (w. parallel, distributed & accumulation) = %d", total_train_batch_size)
        logger.info("  Gradient Accumulation steps = %d", self.args.gradient_accumulation_steps)
        logger.info("  Total optimization steps = %d", max_steps)

        self.state.epoch = 0
        epochs_trained = 0
        steps_trained_in_current_epoch = 0

        # Check if continuing training from a checkpoint
        if model_path and os.path.isfile(os.path.join(model_path, "trainer_state.json")):
            self.state = TrainerState.load_from_json(os.path.join(model_path, "trainer_state.json"))
            epochs_trained = self.state.global_step // num_update_steps_per_epoch
            steps_trained_in_current_epoch = self.state.global_step % (num_update_steps_per_epoch)

            logger.info("  Continuing training from checkpoint, will skip to saved global_step")
            logger.info("  Continuing training from epoch %d", epochs_trained)
            logger.info("  Continuing training from global step %d", self.state.global_step)
            logger.info("  Will skip the first %d steps in the first epoch", steps_trained_in_current_epoch)

        # Update the references
        self.callback_handler.model = self.model
        self.callback_handler.optimizer = self.optimizer
        self.callback_handler.lr_scheduler = self.lr_scheduler
        self.callback_handler.train_dataloader = train_dataloader
        self.state.trial_name = self.hp_name(trial) if self.hp_name is not None else None
        self.state.trial_params = hp_params(trial) if trial is not None else None
        # This should be the same if the state has been saved but in case the training arguments changed, it's safer
        # to set this after the load.
        self.state.max_steps = max_steps
        self.state.num_train_epochs = num_train_epochs
        self.state.is_local_process_zero = self.is_local_process_zero()
        self.state.is_world_process_zero = self.is_world_process_zero()

        # tr_loss is a tensor to avoid synchronization of TPUs through .item()
        tr_loss = torch.tensor(0.0).to(self.args.device)
        # _total_loss_scalar is updated everytime .item() has to be called on tr_loss and stores the sum of all losses
        self._total_loss_scalar = 0.0
        self._globalstep_last_logged = 0
        self._total_flos = self.state.total_flos
        model.zero_grad()

        self.control = self.callback_handler.on_train_begin(self.args, self.state, self.control)

        for epoch in range(epochs_trained, num_train_epochs):
            if isinstance(train_dataloader, DataLoader) and isinstance(train_dataloader.sampler, DistributedSampler):
                train_dataloader.sampler.set_epoch(epoch)

            if is_torch_tpu_available():
                parallel_loader = pl.ParallelLoader(train_dataloader, [self.args.device]).per_device_loader(
                    self.args.device
                )
                epoch_iterator = parallel_loader
            else:
                epoch_iterator = train_dataloader

            # Reset the past mems state at the beginning of each epoch if necessary.
            if self.args.past_index >= 0:
                self._past = None

            steps_in_epoch = len(epoch_iterator) if train_dataset_is_sized else self.args.max_steps
            self.control = self.callback_handler.on_epoch_begin(self.args, self.state, self.control)

            for step, inputs in enumerate(epoch_iterator):

                # Skip past any already trained steps if resuming training
                if steps_trained_in_current_epoch > 0:
                    steps_trained_in_current_epoch -= 1
                    continue

                if (step + 1) % self.args.gradient_accumulation_steps == 0:
                    self.control = self.callback_handler.on_step_begin(self.args, self.state, self.control)

                if (
                    ((step + 1) % self.args.gradient_accumulation_steps != 0)
                    and self.args.local_rank != -1
                    and _use_ddp_no_sync
                ):
                    with model.no_sync():
                        tr_loss += self.training_step(model, inputs)
                else:
                    tr_loss += self.training_step(model, inputs)
                self._total_flos += self.floating_point_ops(inputs)

                if (step + 1) % self.args.gradient_accumulation_steps == 0 or (
                    # last step in epoch but step is always smaller than gradient_accumulation_steps
                    steps_in_epoch <= self.args.gradient_accumulation_steps
                    and (step + 1) == steps_in_epoch
                ):
                    if self.args.fp16 and _use_native_amp:
                        self.scaler.unscale_(self.optimizer)
                        torch.nn.utils.clip_grad_norm_(model.parameters(), self.args.max_grad_norm)
                    elif self.args.fp16 and _use_apex:
                        torch.nn.utils.clip_grad_norm_(amp.master_params(self.optimizer), self.args.max_grad_norm)
                    else:
                        torch.nn.utils.clip_grad_norm_(model.parameters(), self.args.max_grad_norm)

                    if is_torch_tpu_available():
                        xm.optimizer_step(self.optimizer)
                    elif self.args.fp16 and _use_native_amp:
                        self.scaler.step(self.optimizer)
                        self.scaler.update()
                    else:
                        self.optimizer.step()

                    self.lr_scheduler.step()
                    model.zero_grad()
                    self.state.global_step += 1
                    self.state.epoch = epoch + (step + 1) / steps_in_epoch
                    self.control = self.callback_handler.on_step_end(self.args, self.state, self.control)

                    self._maybe_log_save_evaluate(tr_loss, model, trial, epoch)

                if self.control.should_epoch_stop or self.control.should_training_stop:
                    break

            self.control = self.callback_handler.on_epoch_end(self.args, self.state, self.control)
            self._maybe_log_save_evaluate(tr_loss, model, trial, epoch)

            if self.args.tpu_metrics_debug or self.args.debug:
                if is_torch_tpu_available():
                    # tpu-comment: Logging debug metrics for PyTorch/XLA (compile, execute times, ops, etc.)
                    xm.master_print(met.metrics_report())
                else:
                    logger.warning(
                        "You enabled PyTorch/XLA debug metrics but you don't have a TPU "
                        "configured. Check your training configuration if this is unexpected."
                    )
            if self.control.should_training_stop:
                break

        if self.args.past_index and hasattr(self, "_past"):
            # Clean the state at the end of training
            delattr(self, "_past")

        logger.info("\n\nTraining completed. Do not forget to share your model on huggingface.co/models =)\n\n")
        if self.args.load_best_model_at_end and self.state.best_model_checkpoint is not None:
            logger.info(
                f"Loading best model from {self.state.best_model_checkpoint} (score: {self.state.best_metric})."
            )
            if isinstance(model, PreTrainedModel):
                self.model = model.from_pretrained(self.state.best_model_checkpoint)
                self.model = self.model.to(self.args.device)
            else:
                state_dict = torch.load(os.path.join(self.state.best_model_checkpoint, WEIGHTS_NAME))
                self.model.load_state_dict(state_dict)

        if self._total_flos is not None:
            self.store_flos()
            self.log({"total_flos": self.state.total_flos})

        self.control = self.callback_handler.on_train_end(self.args, self.state, self.control)
        # add remaining tr_loss
        self._total_loss_scalar += tr_loss.item()

        return TrainOutput(self.state.global_step, self._total_loss_scalar / self.state.global_step)

    def _maybe_log_save_evaluate(self, tr_loss, model, trial, epoch):
        if self.control.should_log:
            logs: Dict[str, float] = {}
            tr_loss_scalar = tr_loss.item()
            # reset tr_loss to zero
            tr_loss -= tr_loss

            logs["loss"] = tr_loss_scalar / (self.state.global_step - self._globalstep_last_logged)
            # backward compatibility for pytorch schedulers
            logs["learning_rate"] = (
                self.lr_scheduler.get_last_lr()[0]
                if version.parse(torch.__version__) >= version.parse("1.4")
                else self.lr_scheduler.get_lr()[0]
            )
            self._total_loss_scalar += tr_loss_scalar
            self._globalstep_last_logged = self.state.global_step

            self.log(logs)

        metrics = None
        if self.control.should_evaluate:
            metrics = self.evaluate()
            self._report_to_hp_search(trial, epoch, metrics)

        if self.control.should_save:
            self._save_checkpoint(model, trial, metrics=metrics)
            self.control = self.callback_handler.on_save(self.args, self.state, self.control)

    def _save_checkpoint(self, model, trial, metrics=None):
        # In all cases (even distributed/parallel), self.model is always a reference
        # to the model we want to save.
        if hasattr(model, "module"):
            assert model.module is self.model, f"Module {model.module} should be a reference to self.model"
        else:
            assert model is self.model, f"Model {model} should be a reference to self.model"
        # Save model checkpoint
        checkpoint_folder = f"{PREFIX_CHECKPOINT_DIR}-{self.state.global_step}"

        if self.hp_search_backend is not None and trial is not None:

~~~

#### 4. bash

~~~
cd /testbed; grep -n "def test_can_resume\|def test_resume\|def check_trainer_state\|def check_saved" tests/test_trainer.py; sed -n 175,215p tests/test_trainer.py; grep -n "def test_can_resume_training" -B2 -A75 tests/test_trainer.py
~~~

**Result 4**

~~~
exit code 0, 0.2s
205:    def check_saved_checkpoints(self, output_dir, freq, total, is_pretrained=True):
468:    def test_can_resume_training(self):
            train_dataset=train_dataset,
            eval_dataset=eval_dataset,
            compute_metrics=compute_metrics,
            optimizers=optimizers,
            model_init=model_init,
        )


@require_torch
@require_sentencepiece
@require_tokenizers
class TrainerIntegrationTest(unittest.TestCase):
    def setUp(self):
        args = TrainingArguments(".")
        self.n_epochs = args.num_train_epochs
        self.batch_size = args.train_batch_size
        trainer = get_regression_trainer(learning_rate=0.1)
        trainer.train()
        self.default_trained_model = (trainer.model.a, trainer.model.b)

        trainer = get_regression_trainer(learning_rate=0.1, seed=314)
        trainer.train()
        self.alternate_trained_model = (trainer.model.a, trainer.model.b)

    def check_trained_model(self, model, alternate_seed=False):
        # Checks a training seeded with learning_rate = 0.1
        (a, b) = self.alternate_trained_model if alternate_seed else self.default_trained_model
        self.assertTrue(torch.allclose(model.a, a))
        self.assertTrue(torch.allclose(model.b, b))

    def check_saved_checkpoints(self, output_dir, freq, total, is_pretrained=True):
        file_list = [WEIGHTS_NAME, "training_args.bin", "optimizer.pt", "scheduler.pt", "trainer_state.json"]
        if is_pretrained:
            file_list.append("config.json")
        for step in range(freq, total, freq):
            checkpoint = os.path.join(output_dir, f"checkpoint-{step}")
            self.assertTrue(os.path.isdir(checkpoint))
            for filename in file_list:
                self.assertTrue(os.path.isfile(os.path.join(checkpoint, filename)))

    def check_best_model_has_been_loaded(
466-            self.check_saved_checkpoints(tmpdir, 5, int(self.n_epochs * 64 / self.batch_size), False)
467-
468:    def test_can_resume_training(self):
469-        if torch.cuda.device_count() > 2:
470-            # This test will fail for more than 2 GPUs since the batch size will get bigger and with the number of
471-            # save_steps, the checkpoint will resume training at epoch 2 or more (so the data seen by the model
472-            # won't be the same since the training dataloader is shuffled).
473-            return
474-        with tempfile.TemporaryDirectory() as tmpdir:
475-            trainer = get_regression_trainer(output_dir=tmpdir, train_len=128, save_steps=5, learning_rate=0.1)
476-            trainer.train()
477-            (a, b) = trainer.model.a.item(), trainer.model.b.item()
478-            state = dataclasses.asdict(trainer.state)
479-
480-            checkpoint = os.path.join(tmpdir, "checkpoint-5")
481-
482-            # Reinitialize trainer and load model
483-            model = RegressionPreTrainedModel.from_pretrained(checkpoint)
484-            trainer = Trainer(model, trainer.args, train_dataset=trainer.train_dataset)
485-
486-            trainer.train(model_path=checkpoint)
487-            (a1, b1) = trainer.model.a.item(), trainer.model.b.item()
488-            state1 = dataclasses.asdict(trainer.state)
489-            self.assertEqual(a, a1)
490-            self.assertEqual(b, b1)
491-            self.assertEqual(state, state1)
492-
493-        # With a regular model that is not a PreTrainedModel
494-        with tempfile.TemporaryDirectory() as tmpdir:
495-            trainer = get_regression_trainer(
496-                output_dir=tmpdir, train_len=128, save_steps=5, learning_rate=0.1, pretrained=False
497-            )
498-            trainer.train()
499-            (a, b) = trainer.model.a.item(), trainer.model.b.item()
500-            state = dataclasses.asdict(trainer.state)
501-
502-            checkpoint = os.path.join(tmpdir, "checkpoint-5")
503-
504-            # Reinitialize trainer and load model
505-            model = RegressionModel()
506-            state_dict = torch.load(os.path.join(checkpoint, WEIGHTS_NAME))
507-            model.load_state_dict(state_dict)
508-            trainer = Trainer(model, trainer.args, train_dataset=trainer.train_dataset)
509-
510-            trainer.train(model_path=checkpoint)
511-            (a1, b1) = trainer.model.a.item(), trainer.model.b.item()
512-            state1 = dataclasses.asdict(trainer.state)
513-            self.assertEqual(a, a1)
514-            self.assertEqual(b, b1)
515-            self.assertEqual(state, state1)
516-
517-    def test_load_best_model_at_end(self):
518-        total = int(self.n_epochs * 64 / self.batch_size)
519-        with tempfile.TemporaryDirectory() as tmpdir:
520-            trainer = get_regression_trainer(
521-                a=1.5,
522-                b=2.5,
523-                output_dir=tmpdir,
524-                learning_rate=0.1,
525-                eval_steps=5,
526-                evaluation_strategy="steps",
527-                load_best_model_at_end=True,
528-            )
529-            self.assertFalse(trainer.args.greater_is_better)
530-            trainer.train()
531-            self.check_saved_checkpoints(tmpdir, 5, total)
532-            self.check_best_model_has_been_loaded(tmpdir, 5, total, trainer, "eval_loss")
533-
534-        with tempfile.TemporaryDirectory() as tmpdir:
535-            trainer = get_regression_trainer(
536-                a=1.5,
537-                b=2.5,
538-                output_dir=tmpdir,
539-                learning_rate=0.1,
540-                eval_steps=5,
541-                evaluation_strategy="steps",
542-                load_best_model_at_end=True,
543-                metric_for_best_model="accuracy",

~~~

#### 5. bash

~~~
cd /testbed; sed -n 85,130p src/transformers/trainer_tf.py; sed -n 440,770p src/transformers/trainer_tf.py; ls tests | grep -i trainer
~~~

**Result 5**

~~~
exit code 0, 0.2s
            % tf.__version__
        )

        self.model = model
        self.args = args
        self.train_dataset = train_dataset
        self.eval_dataset = eval_dataset
        self.compute_metrics = compute_metrics
        self.optimizer, self.lr_scheduler = optimizers
        self.gradient_accumulator = GradientAccumulator()
        self.global_step = 0
        self.epoch_logging = 0

        if tb_writer is not None:
            self.tb_writer = tb_writer
        else:
            self.tb_writer = tf.summary.create_file_writer(self.args.logging_dir)

        if is_wandb_available():
            self.setup_wandb()
        elif os.environ.get("WANDB_DISABLED") != "true":
            logger.info(
                "You are instantiating a Trainer but W&B is not installed. To use wandb logging, "
                "run `pip install wandb; wandb login` see https://docs.wandb.com/huggingface."
            )

        if is_comet_available():
            self.setup_comet()
        elif os.environ.get("COMET_MODE") != "DISABLED":
            logger.info(
                "To use comet_ml logging, run `pip/conda install comet_ml` "
                "see https://www.comet.ml/docs/python-sdk/huggingface/"
            )

        set_seed(self.args.seed)

    def get_train_tfdataset(self) -> tf.data.Dataset:
        """
        Returns the training :class:`~tf.data.Dataset`.

        Subclass and override this method if you want to inject some custom behavior.
        """
        if self.train_dataset is None:
            raise ValueError("Trainer: training requires a train_dataset.")

        self.total_train_batch_size = self.args.train_batch_size * self.args.gradient_accumulation_steps
        inputs = self._get_step_inputs(batch, nb_instances_in_batch)

        logits = self.args.strategy.run(self.prediction_step, inputs)

        return logits

    def train(self) -> None:
        """
        Train method to train the model.
        """
        train_ds = self.get_train_tfdataset()

        if self.args.debug:
            tf.summary.trace_on(graph=True, profiler=True)

        self.gradient_accumulator.reset()

        num_update_steps_per_epoch = self.num_train_examples / self.total_train_batch_size

        # In fact, ``self.args.dataloader_drop_last`` has no effect in `trainer_tf.py`, because
        # the dataset is repeated before being batched.
        # It has the effect only when TPU is used which requires explicit tensor shape in order to make
        # the gradient accumulation implementation work.
        approx = math.floor if self.args.dataloader_drop_last else math.ceil
        num_update_steps_per_epoch = approx(num_update_steps_per_epoch)

        # At least one update for each epoch.
        num_update_steps_per_epoch = max(num_update_steps_per_epoch, 1)
        self.steps_per_epoch = num_update_steps_per_epoch

        if self.args.max_steps > 0:
            t_total = self.args.max_steps
            epochs = (self.args.max_steps // self.steps_per_epoch) + int(
                self.args.max_steps % self.steps_per_epoch > 0
            )
        else:
            t_total = self.steps_per_epoch * self.args.num_train_epochs
            epochs = self.args.num_train_epochs

        # Since ``self.args.num_train_epochs`` can be `float`, we make ``epochs`` be a `float` always.
        epochs = float(epochs)

        with self.args.strategy.scope():
            self.create_optimizer_and_scheduler(num_training_steps=t_total)
            folder = os.path.join(self.args.output_dir, PREFIX_CHECKPOINT_DIR)
            ckpt = tf.train.Checkpoint(optimizer=self.optimizer, model=self.model)
            self.model.ckpt_manager = tf.train.CheckpointManager(ckpt, folder, max_to_keep=self.args.save_total_limit)

            iterations = self.optimizer.iterations
            epochs_trained = 0
            steps_trained_in_current_epoch = 0
            if self.model.ckpt_manager.latest_checkpoint:

                logger.info(
                    "Checkpoint file %s found and restoring from checkpoint", self.model.ckpt_manager.latest_checkpoint
                )
                ckpt.restore(self.model.ckpt_manager.latest_checkpoint).expect_partial()

                self.global_step = iterations.numpy()

                epochs_trained = self.global_step // self.steps_per_epoch
                steps_trained_in_current_epoch = self.global_step % self.steps_per_epoch

                logger.info("  Continuing training from checkpoint, will skip to saved global_step")
                logger.info("  Continuing training from epoch %d", epochs_trained)
                logger.info("  Continuing training from global step %d", self.global_step)
                logger.info("  Will skip the first %d steps in the first epoch", steps_trained_in_current_epoch)

            tf.summary.experimental.set_step(self.global_step)

            with self.tb_writer.as_default():
                tf.summary.text("args", self.args.to_json_string())

            self.tb_writer.flush()

            logger.info("***** Running training *****")
            logger.info("  Num examples = %d", self.num_train_examples)
            # TODO: We might want to print a more precise ``epochs`` if self.args.max_steps > 0 ?
            logger.info("  Num Epochs = %d", epochs)
            logger.info("  Instantaneous batch size per device = %d", self.args.per_device_train_batch_size)
            logger.info(
                "  Total train batch size (w. parallel, distributed & accumulation) = %d", self.total_train_batch_size
            )
            logger.info("  Gradient Accumulation steps = %d", self.args.gradient_accumulation_steps)
            logger.info("  Steps per epoch = %d", self.steps_per_epoch)
            logger.info("  Total optimization steps = %d", t_total)

            self.train_loss = tf.keras.metrics.Sum()
            start_time = datetime.datetime.now()

            for epoch_iter in range(epochs_trained, int(epochs)):
                # Reset the past mems state at the beginning of each epoch if necessary.
                if self.args.past_index >= 0:
                    self._past = None

                for step, batch in enumerate(train_ds):

                    # Skip past any already trained steps if resuming training
                    if steps_trained_in_current_epoch > 0:
                        steps_trained_in_current_epoch -= 1
                        continue

                    self.distributed_training_steps(batch)

                    self.global_step = iterations.numpy()
                    self.epoch_logging = epoch_iter + (step + 1) / self.steps_per_epoch

                    training_loss = self.train_loss.result() / (step + 1)

                    if self.args.debug:
                        logs = {}
                        logs["loss"] = training_loss.numpy()
                        logs["epoch"] = self.epoch_logging

                        self.log(logs)

                    if self.global_step == 1 and self.args.debug:
                        with self.tb_writer.as_default():
                            tf.summary.trace_export(
                                name="training", step=self.global_step, profiler_outdir=self.args.logging_dir
                            )

                    if (
                        self.args.eval_steps > 0
                        and self.args.evaluate_during_training
                        and self.global_step % self.args.eval_steps == 0
                    ):
                        self.evaluate()

                    if (self.args.logging_steps > 0 and self.global_step % self.args.logging_steps == 0) or (
                        self.global_step == 1 and self.args.logging_first_step
                    ):
                        logs = {}
                        logs["loss"] = training_loss.numpy()
                        logs["learning_rate"] = self.lr_scheduler(self.global_step).numpy()
                        logs["epoch"] = self.epoch_logging

                        self.log(logs)

                    if self.args.save_steps > 0 and self.global_step % self.args.save_steps == 0:
                        ckpt_save_path = self.model.ckpt_manager.save()

                        logger.info("Saving checkpoint for step {} at {}".format(self.global_step, ckpt_save_path))

                    if self.args.max_steps > 0 and self.global_step >= t_total:
                        break

                    if self.global_step % self.steps_per_epoch == 0:
                        break

                self.train_loss.reset_states()

                if self.args.max_steps > 0 and self.global_step >= self.args.max_steps:
                    break

            end_time = datetime.datetime.now()

            logger.info("Training took: {}".format(str(end_time - start_time)))

        if self.args.past_index and hasattr(self, "_past"):
            # Clean the state at the end of training
            delattr(self, "_past")

    def training_step(self, features, labels, nb_instances_in_global_batch):
        """
        Perform a training step on features and labels.

        Subclass and override to inject some custom behavior.
        """
        per_example_loss, _ = self.run_model(features, labels, True)
        scaled_loss = per_example_loss / tf.cast(nb_instances_in_global_batch, dtype=per_example_loss.dtype)
        gradients = tf.gradients(scaled_loss, self.model.trainable_variables)
        gradients = [
            g if g is not None else tf.zeros_like(v) for g, v in zip(gradients, self.model.trainable_variables)
        ]

        if self.args.gradient_accumulation_steps > 1:
            self.gradient_accumulator(gradients)

        self.train_loss.update_state(scaled_loss)

        if self.args.gradient_accumulation_steps == 1:
            return gradients

    def apply_gradients(self, features, labels, nb_instances_in_global_batch):
        if self.args.gradient_accumulation_steps == 1:
            gradients = self.training_step(features, labels, nb_instances_in_global_batch)

            self.optimizer.apply_gradients(list(zip(gradients, self.model.trainable_variables)))
        else:
            for _ in tf.range(self.args.gradient_accumulation_steps):
                reduced_features = {
                    k: ft[: self.args.train_batch_size // self.args.n_replicas] for k, ft in features.items()
                }
                reduced_labels = labels[: self.args.train_batch_size // self.args.n_replicas]

                self.training_step(reduced_features, reduced_labels, nb_instances_in_global_batch)

                features = {
                    k: tf.concat(
                        [ft[self.args.train_batch_size // self.args.n_replicas :], reduced_features[k]],
                        axis=0,
                    )
                    for k, ft in features.items()
                }

                labels = tf.concat(
                    [labels[self.args.train_batch_size // self.args.n_replicas :], reduced_labels], axis=0
                )

            gradients = self.gradient_accumulator.gradients
            gradients = [
                (tf.clip_by_value(grad, -self.args.max_grad_norm, self.args.max_grad_norm)) for grad in gradients
            ]

            self.optimizer.apply_gradients(list(zip(gradients, self.model.trainable_variables)))
            self.gradient_accumulator.reset()

    @tf.function
    def distributed_training_steps(self, batch):
        with self.args.strategy.scope():

            nb_instances_in_batch = self._compute_nb_instances(batch)
            inputs = self._get_step_inputs(batch, nb_instances_in_batch)

            self.args.strategy.run(self.apply_gradients, inputs)

    @staticmethod
    def _compute_nb_instances(batch):

        labels = batch[-1]
        if isinstance(labels, PerReplica):
            labels = tf.concat(labels.values, axis=0)

        nb_instances = tf.reduce_sum(tf.cast(labels != -100, dtype=tf.int32))

        return nb_instances

    @staticmethod
    def _get_step_inputs(batch, nb_instances):

        features, labels = batch

        if isinstance(labels, PerReplica):
            # need to make a `PerReplica` objects for ``nb_instances``
            nb_instances = PerReplica([nb_instances] * len(labels.values))

        step_inputs = (features, labels, nb_instances)

        return step_inputs

    def run_model(self, features, labels, training):
        """
        Computes the loss of the given features and labels pair.

        Subclass and override this method if you want to inject some custom behavior.

        Args:
            features (:obj:`tf.Tensor`): A batch of input features.
            labels (:obj:`tf.Tensor`): A batch of labels.
            training (:obj:`bool`): Whether or not to run the model in training mode.

        Returns:
            A tuple of two :obj:`tf.Tensor`: The loss and logits.
        """

        if self.args.past_index >= 0 and getattr(self, "_past", None) is not None:
            features["mems"] = self._past

        if isinstance(labels, (dict)):
            outputs = self.model(features, training=training, **labels)[:2]
        else:
            outputs = self.model(features, labels=labels, training=training)[:2]

        loss, logits = outputs[:2]

        if self.args.past_index >= 0:
            self._past = outputs[self.args.past_index]

        return loss, logits

    def predict(self, test_dataset: tf.data.Dataset) -> PredictionOutput:
        """
        Run prediction and returns predictions and potential metrics.

        Depending on the dataset and your use case, your test dataset may contain labels. In that case, this method
        will also return metrics, like in :obj:`evaluate()`.

        Args:
            test_dataset (:class:`~tf.data.Dataset`):
                Dataset to run the predictions on. The dataset should yield tuples of ``(features, labels)`` where
                ``features`` is a dict of input features and ``labels`` is the labels. If ``labels`` is a tensor, the
                loss is calculated by the model by calling ``model(features, labels=labels)``. If ``labels`` is a dict,
                such as when using a QuestionAnswering head model with multiple targets, the loss is instead calculated
                by calling ``model(features, **labels)``

        Returns: `NamedTuple` A namedtuple with the following keys:

            - predictions (:obj:`np.ndarray`): The predictions on :obj:`test_dataset`.
            - label_ids (:obj:`np.ndarray`, `optional`): The labels (if the dataset contained some).
            - metrics (:obj:`Dict[str, float]`, `optional`): The potential dictionary of metrics (if the dataset
              contained labels).
        """
        test_ds, steps, num_examples = self.get_test_tfdataset(test_dataset)

        return self.prediction_loop(test_ds, steps, num_examples, description="Prediction")

    def save_model(self, output_dir: Optional[str] = None):
        """
        Will save the model, so you can reload it using :obj:`from_pretrained()`.
        """
        output_dir = output_dir if output_dir is not None else self.args.output_dir

        logger.info("Saving model in {}".format(output_dir))

        if not isinstance(self.model, TFPreTrainedModel):
            raise ValueError("Trainer.model appears to not be a PreTrainedModel")

        self.model.save_pretrained(output_dir)
test_trainer.py
test_trainer_callback.py
test_trainer_distributed.py
test_trainer_tpu.py
test_trainer_utils.py

~~~

#### 6. bash

~~~
cd /testbed; grep -rln "steps_trained_in_current_epoch" . --include=*.py --include=*.md --include=*.rst --include=*.ipynb; echo; for f in $(grep -rl "steps_trained_in_current_epoch" examples templates --include=*.py); do echo "== $f"; grep -n "steps_trained_in_current_epoch\|gradient_accumulation_steps == 0\|gradient_accumulation_steps$" $f; done; sed -n 120,240p examples/text-classification/run_xnli.py
~~~

**Result 6**

~~~
exit code 0, 0.5s
./src/transformers/trainer.py
./src/transformers/trainer_tf.py
./examples/distillation/run_squad_w_distillation.py
./examples/text-classification/run_xnli.py
./examples/bert-loses-patience/run_glue_with_pabee.py
./examples/movement-pruning/masked_run_squad.py
./examples/movement-pruning/masked_run_glue.py
./examples/question-answering/run_squad.py

== examples/distillation/run_squad_w_distillation.py
157:        * args.gradient_accumulation_steps
165:    steps_trained_in_current_epoch = 0
173:            steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)
178:            logger.info("  Will skip the first %d steps in the first epoch", steps_trained_in_current_epoch)
195:            if steps_trained_in_current_epoch > 0:
196:                steps_trained_in_current_epoch -= 1
254:                loss = loss / args.gradient_accumulation_steps
263:            if (step + 1) % args.gradient_accumulation_steps == 0:
== examples/text-classification/run_xnli.py
127:        * args.gradient_accumulation_steps
135:    steps_trained_in_current_epoch = 0
141:        steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)
146:        logger.info("  Will skip the first %d steps in the first epoch", steps_trained_in_current_epoch)
158:            if steps_trained_in_current_epoch > 0:
159:                steps_trained_in_current_epoch -= 1
175:                loss = loss / args.gradient_accumulation_steps
184:            if (step + 1) % args.gradient_accumulation_steps == 0:
== examples/bert-loses-patience/run_glue_with_pabee.py
139:        * args.gradient_accumulation_steps
147:    steps_trained_in_current_epoch = 0
153:        steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)
160:            steps_trained_in_current_epoch,
177:            if steps_trained_in_current_epoch > 0:
178:                steps_trained_in_current_epoch -= 1
195:                loss = loss / args.gradient_accumulation_steps
204:            if (step + 1) % args.gradient_accumulation_steps == 0:
== examples/movement-pruning/masked_run_squad.py
198:        * args.gradient_accumulation_steps
212:    steps_trained_in_current_epoch = 0
220:            steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)
225:            logger.info("  Will skip the first %d steps in the first epoch", steps_trained_in_current_epoch)
242:            if steps_trained_in_current_epoch > 0:
243:                steps_trained_in_current_epoch -= 1
338:                loss = loss / args.gradient_accumulation_steps
347:            if (step + 1) % args.gradient_accumulation_steps == 0:
== examples/movement-pruning/masked_run_glue.py
190:        * args.gradient_accumulation_steps
204:    steps_trained_in_current_epoch = 0
213:        steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)
218:        logger.info("  Will skip the first %d steps in the first epoch", steps_trained_in_current_epoch)
234:            if steps_trained_in_current_epoch > 0:
235:                steps_trained_in_current_epoch -= 1
308:                loss = loss / args.gradient_accumulation_steps
317:            if (step + 1) % args.gradient_accumulation_steps == 0 or (
318:                # last step in epoch but step is always smaller than gradient_accumulation_steps
319:                len(epoch_iterator) <= args.gradient_accumulation_steps
== examples/question-answering/run_squad.py
139:        * args.gradient_accumulation_steps
147:    steps_trained_in_current_epoch = 0
155:            steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)
160:            logger.info("  Will skip the first %d steps in the first epoch", steps_trained_in_current_epoch)
177:            if steps_trained_in_current_epoch > 0:
178:                steps_trained_in_current_epoch -= 1
211:                loss = loss / args.gradient_accumulation_steps
220:            if (step + 1) % args.gradient_accumulation_steps == 0:
    logger.info("***** Running training *****")
    logger.info("  Num examples = %d", len(train_dataset))
    logger.info("  Num Epochs = %d", args.num_train_epochs)
    logger.info("  Instantaneous batch size per GPU = %d", args.per_gpu_train_batch_size)
    logger.info(
        "  Total train batch size (w. parallel, distributed & accumulation) = %d",
        args.train_batch_size
        * args.gradient_accumulation_steps
        * (torch.distributed.get_world_size() if args.local_rank != -1 else 1),
    )
    logger.info("  Gradient Accumulation steps = %d", args.gradient_accumulation_steps)
    logger.info("  Total optimization steps = %d", t_total)

    global_step = 0
    epochs_trained = 0
    steps_trained_in_current_epoch = 0
    # Check if continuing training from a checkpoint
    if os.path.exists(args.model_name_or_path):
        # set global_step to gobal_step of last saved checkpoint from model path
        global_step = int(args.model_name_or_path.split("-")[-1].split("/")[0])
        epochs_trained = global_step // (len(train_dataloader) // args.gradient_accumulation_steps)
        steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)

        logger.info("  Continuing training from checkpoint, will skip to saved global_step")
        logger.info("  Continuing training from epoch %d", epochs_trained)
        logger.info("  Continuing training from global step %d", global_step)
        logger.info("  Will skip the first %d steps in the first epoch", steps_trained_in_current_epoch)

    tr_loss, logging_loss = 0.0, 0.0
    model.zero_grad()
    train_iterator = trange(
        epochs_trained, int(args.num_train_epochs), desc="Epoch", disable=args.local_rank not in [-1, 0]
    )
    set_seed(args)  # Added here for reproductibility
    for _ in train_iterator:
        epoch_iterator = tqdm(train_dataloader, desc="Iteration", disable=args.local_rank not in [-1, 0])
        for step, batch in enumerate(epoch_iterator):
            # Skip past any already trained steps if resuming training
            if steps_trained_in_current_epoch > 0:
                steps_trained_in_current_epoch -= 1
                continue

            model.train()
            batch = tuple(t.to(args.device) for t in batch)
            inputs = {"input_ids": batch[0], "attention_mask": batch[1], "labels": batch[3]}
            if args.model_type != "distilbert":
                inputs["token_type_ids"] = (
                    batch[2] if args.model_type in ["bert"] else None
                )  # XLM and DistilBERT don't use segment_ids
            outputs = model(**inputs)
            loss = outputs[0]  # model outputs are always tuple in transformers (see doc)

            if args.n_gpu > 1:
                loss = loss.mean()  # mean() to average on multi-gpu parallel training
            if args.gradient_accumulation_steps > 1:
                loss = loss / args.gradient_accumulation_steps

            if args.fp16:
                with amp.scale_loss(loss, optimizer) as scaled_loss:
                    scaled_loss.backward()
            else:
                loss.backward()

            tr_loss += loss.item()
            if (step + 1) % args.gradient_accumulation_steps == 0:
                if args.fp16:
                    torch.nn.utils.clip_grad_norm_(amp.master_params(optimizer), args.max_grad_norm)
                else:
                    torch.nn.utils.clip_grad_norm_(model.parameters(), args.max_grad_norm)

                optimizer.step()
                scheduler.step()  # Update learning rate schedule
                model.zero_grad()
                global_step += 1

                if args.local_rank in [-1, 0] and args.logging_steps > 0 and global_step % args.logging_steps == 0:
                    # Log metrics
                    if (
                        args.local_rank == -1 and args.evaluate_during_training
                    ):  # Only evaluate when single GPU otherwise metrics may not average well
                        results = evaluate(args, model, tokenizer)
                        for key, value in results.items():
                            tb_writer.add_scalar("eval_{}".format(key), value, global_step)
                    tb_writer.add_scalar("lr", scheduler.get_lr()[0], global_step)
                    tb_writer.add_scalar("loss", (tr_loss - logging_loss) / args.logging_steps, global_step)
                    logging_loss = tr_loss

                if args.local_rank in [-1, 0] and args.save_steps > 0 and global_step % args.save_steps == 0:
                    # Save model checkpoint
                    output_dir = os.path.join(args.output_dir, "checkpoint-{}".format(global_step))
                    if not os.path.exists(output_dir):
                        os.makedirs(output_dir)
                    model_to_save = (
                        model.module if hasattr(model, "module") else model
                    )  # Take care of distributed/parallel training
                    model_to_save.save_pretrained(output_dir)
                    tokenizer.save_pretrained(output_dir)

                    torch.save(args, os.path.join(output_dir, "training_args.bin"))
                    logger.info("Saving model checkpoint to %s", output_dir)

                    torch.save(optimizer.state_dict(), os.path.join(output_dir, "optimizer.pt"))
                    torch.save(scheduler.state_dict(), os.path.join(output_dir, "scheduler.pt"))
                    logger.info("Saving optimizer and scheduler states to %s", output_dir)

            if args.max_steps > 0 and global_step > args.max_steps:
                epoch_iterator.close()
                break
        if args.max_steps > 0 and global_step > args.max_steps:
            train_iterator.close()
            break

    if args.local_rank in [-1, 0]:
        tb_writer.close()

    return global_step, tr_loss / global_step


def evaluate(args, model, tokenizer, prefix=""):
    eval_task_names = (args.task_name,)
    eval_outputs_dirs = (args.output_dir,)

~~~

**Solver note**

~~~
The PyTorch Trainer counts update steps but skips batches, and six example scripts share that line, while TFTrainer is fine. I'm writing the tests first.


~~~

#### 7. edit

~~~
{
 "path": "/testbed/tests/test_trainer.py",
 "old": "            self.assertEqual(state, state1)\n\n    def test_load_best_model_at_end(self):",
 "new": "            self.assertEqual(state, state1)\n\n    def test_resume_training_with_gradient_accumulation(self):\n        if torch.cuda.device_count() > 2:\n            # This test will fail for more than 2 GPUs since the batch size will get bigger and with the number of\n            # save_steps, the checkpoint will resume training at epoch 2 or more (so the data seen by the model\n            # won't be the same since the training dataloader is shuffled).\n            return\n        for pretrained in [True, False]:\n            with self.subTest(pretrained=pretrained), tempfile.TemporaryDirectory() as tmpdir:\n                trainer = get_regression_trainer(\n                    output_dir=tmpdir,\n                    train_len=128,\n                    gradient_accumulation_steps=2,\n                    per_device_train_batch_size=4,\n                    save_steps=5,\n                    learning_rate=0.1,\n                    pretrained=pretrained,\n                )\n                trainer.train()\n                (a, b) = trainer.model.a.item(), trainer.model.b.item()\n                state = dataclasses.asdict(trainer.state)\n\n                checkpoint = os.path.join(tmpdir, \"checkpoint-5\")\n\n                # Reinitialize trainer and load model\n                if pretrained:\n                    model = RegressionPreTrainedModel.from_pretrained(checkpoint)\n                else:\n                    model = RegressionModel()\n                    model.load_state_dict(torch.load(os.path.join(checkpoint, WEIGHTS_NAME)))\n                trainer = Trainer(model, trainer.args, train_dataset=trainer.train_dataset)\n\n                trainer.train(model_path=checkpoint)\n                (a1, b1) = trainer.model.a.item(), trainer.model.b.item()\n                state1 = dataclasses.asdict(trainer.state)\n                self.assertEqual(a, a1)\n                self.assertEqual(b, b1)\n                self.assertEqual(state, state1)\n\n    def test_resume_training_skips_batches_already_seen(self):\n        # (number of batches, gradient_accumulation_steps, global_step, epoch after one more update)\n        cases = [\n            # Values of the original issue\n            (27484, 4, 2748, 10996 / 27484),\n            # No gradient accumulation\n            (16, 1, 5, 6 / 16),\n            # Checkpoint in the second epoch\n            (16, 2, 11, 1 + 8 / 16),\n            # Checkpoint at the end of an epoch: nothing to skip in the next one\n            (16, 2, 8, 1 + 2 / 16),\n            # Number of batches not a multiple of gradient_accumulation_steps\n            (18, 4, 6, 1 + 12 / 18),\n            # Fewer batches than gradient_accumulation_steps: one update per epoch, nothing to skip\n            (4, 5, 2, 3.0),\n        ]\n        for num_batches, accumulation_steps, global_step, expected_epoch in cases:\n            with self.subTest(num_batches=num_batches, accumulation_steps=accumulation_steps, global_step=global_step):\n                with tempfile.TemporaryDirectory() as tmpdir:\n                    state = TrainerState(global_step=global_step)\n                    state.save_to_json(os.path.join(tmpdir, \"trainer_state.json\"))\n                    trainer = get_regression_trainer(\n                        output_dir=tmpdir,\n                        train_len=num_batches * max(1, torch.cuda.device_count()),\n                        per_device_train_batch_size=1,\n                        gradient_accumulation_steps=accumulation_steps,\n                        max_steps=global_step + 1,\n                    )\n                    trainer.train(model_path=tmpdir)\n                    self.assertEqual(trainer.state.global_step, global_step + 1)\n                    self.assertAlmostEqual(trainer.state.epoch, expected_epoch)\n\n    def test_load_best_model_at_end(self):"
}
~~~

**Result 7**

~~~
Edited /testbed/tests/test_trainer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/test_trainer.py -q -k \"resume\" 2>&1 | grep -v Warning | tail -60",
 "timeout_s": 600
}
~~~

#### 9. bash

~~~
cd /testbed; for f in $(grep -rl "steps_trained_in_current_epoch" examples); do echo "== $f"; grep -n -B8 -A14 "steps_trained_in_current_epoch = global_step" $f; done
~~~

**Result 8**

~~~
exit code 0, 6.3s
        if torch.cuda.device_count() > 2:
            # This test will fail for more than 2 GPUs since the batch size will get bigger and with the number of
            # save_steps, the checkpoint will resume training at epoch 2 or more (so the data seen by the model
            # won't be the same since the training dataloader is shuffled).
            return
        for pretrained in [True, False]:
            with self.subTest(pretrained=pretrained), tempfile.TemporaryDirectory() as tmpdir:
                trainer = get_regression_trainer(
                    output_dir=tmpdir,
                    train_len=128,
                    gradient_accumulation_steps=2,
                    per_device_train_batch_size=4,
                    save_steps=5,
                    learning_rate=0.1,
                    pretrained=pretrained,
                )
                trainer.train()
                (a, b) = trainer.model.a.item(), trainer.model.b.item()
                state = dataclasses.asdict(trainer.state)

                checkpoint = os.path.join(tmpdir, "checkpoint-5")

                # Reinitialize trainer and load model
                if pretrained:
                    model = RegressionPreTrainedModel.from_pretrained(checkpoint)
                else:
                    model = RegressionModel()
                    model.load_state_dict(torch.load(os.path.join(checkpoint, WEIGHTS_NAME)))
                trainer = Trainer(model, trainer.args, train_dataset=trainer.train_dataset)

                trainer.train(model_path=checkpoint)
                (a1, b1) = trainer.model.a.item(), trainer.model.b.item()
                state1 = dataclasses.asdict(trainer.state)
>               self.assertEqual(a, a1)
E               AssertionError: 1.8493156433105469 != 1.851129174232483

tests/test_trainer.py:551: AssertionError
----------------------------- Captured stdout call -----------------------------
{'epoch': 3.0}
{'epoch': 3.0}
{'epoch': 3.0}
{'epoch': 2.8125}
----------------------------- Captured stderr call -----------------------------

  0%|          | 0/24 [00:00<?, ?it/s]


100%|██████████| 24/24 [00:00<00:00, 2319.48it/s]
100%|██████████| 24/24 [00:00<00:00, 2272.67it/s]

  0%|          | 0/24 [00:00<?, ?it/s]


100%|██████████| 24/24 [00:00<00:00, 2325.11it/s]
100%|██████████| 24/24 [00:00<00:00, 2280.49it/s]

  0%|          | 0/48 [00:00<?, ?it/s]


100%|██████████| 48/48 [00:00<00:00, 1213.21it/s]
100%|██████████| 48/48 [00:00<00:00, 1206.65it/s]

  0%|          | 0/48 [00:00<?, ?it/s]


100%|██████████| 48/48 [00:00<00:00, 1385.28it/s]
100%|██████████| 48/48 [00:00<00:00, 1376.49it/s]
=============================== warnings summary ===============================
../usr/local/lib/python3.8/site-packages/torch/utils/tensorboard/__init__.py:3
../usr/local/lib/python3.8/site-packages/torch/utils/tensorboard/__init__.py:3
    if not hasattr(tensorboard, '__version__') or LooseVersion(tensorboard.__version__) < LooseVersion('1.15'):

../usr/local/lib/python3.8/site-packages/torch/cuda/__init__.py:52
    return torch._C._cuda_getDeviceCount() > 0

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/test_trainer.py::TrainerIntegrationTest::test_resume_training_skips_batches_already_seen
FAILED tests/test_trainer.py::TrainerIntegrationTest::test_resume_training_with_gradient_accumulation
2 failed, 1 passed, 18 deselected, 3 warnings in 0.79s

~~~

**Result 9**

~~~
exit code 0, 0.3s
== examples/distillation/run_squad_w_distillation.py
165-    steps_trained_in_current_epoch = 0
166-    # Check if continuing training from a checkpoint
167-    if os.path.exists(args.model_name_or_path):
168-        try:
169-            # set global_step to gobal_step of last saved checkpoint from model path
170-            checkpoint_suffix = args.model_name_or_path.split("-")[-1].split("/")[0]
171-            global_step = int(checkpoint_suffix)
172-            epochs_trained = global_step // (len(train_dataloader) // args.gradient_accumulation_steps)
173:            steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)
174-
175-            logger.info("  Continuing training from checkpoint, will skip to saved global_step")
176-            logger.info("  Continuing training from epoch %d", epochs_trained)
177-            logger.info("  Continuing training from global step %d", global_step)
178-            logger.info("  Will skip the first %d steps in the first epoch", steps_trained_in_current_epoch)
179-        except ValueError:
180-            logger.info("  Starting fine-tuning.")
181-
182-    tr_loss, logging_loss = 0.0, 0.0
183-    model.zero_grad()
184-    train_iterator = trange(
185-        epochs_trained, int(args.num_train_epochs), desc="Epoch", disable=args.local_rank not in [-1, 0]
186-    )
187-    # Added here for reproductibility
== examples/text-classification/run_xnli.py
133-    global_step = 0
134-    epochs_trained = 0
135-    steps_trained_in_current_epoch = 0
136-    # Check if continuing training from a checkpoint
137-    if os.path.exists(args.model_name_or_path):
138-        # set global_step to gobal_step of last saved checkpoint from model path
139-        global_step = int(args.model_name_or_path.split("-")[-1].split("/")[0])
140-        epochs_trained = global_step // (len(train_dataloader) // args.gradient_accumulation_steps)
141:        steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)
142-
143-        logger.info("  Continuing training from checkpoint, will skip to saved global_step")
144-        logger.info("  Continuing training from epoch %d", epochs_trained)
145-        logger.info("  Continuing training from global step %d", global_step)
146-        logger.info("  Will skip the first %d steps in the first epoch", steps_trained_in_current_epoch)
147-
148-    tr_loss, logging_loss = 0.0, 0.0
149-    model.zero_grad()
150-    train_iterator = trange(
151-        epochs_trained, int(args.num_train_epochs), desc="Epoch", disable=args.local_rank not in [-1, 0]
152-    )
153-    set_seed(args)  # Added here for reproductibility
154-    for _ in train_iterator:
155-        epoch_iterator = tqdm(train_dataloader, desc="Iteration", disable=args.local_rank not in [-1, 0])
== examples/bert-loses-patience/run_glue_with_pabee.py
145-    global_step = 0
146-    epochs_trained = 0
147-    steps_trained_in_current_epoch = 0
148-    # Check if continuing training from a checkpoint
149-    if os.path.exists(args.model_name_or_path):
150-        # set global_step to gobal_step of last saved checkpoint from model path
151-        global_step = int(args.model_name_or_path.split("-")[-1].split("/")[0])
152-        epochs_trained = global_step // (len(train_dataloader) // args.gradient_accumulation_steps)
153:        steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)
154-
155-        logger.info("  Continuing training from checkpoint, will skip to saved global_step")
156-        logger.info("  Continuing training from epoch %d", epochs_trained)
157-        logger.info("  Continuing training from global step %d", global_step)
158-        logger.info(
159-            "  Will skip the first %d steps in the first epoch",
160-            steps_trained_in_current_epoch,
161-        )
162-
163-    tr_loss, logging_loss = 0.0, 0.0
164-    model.zero_grad()
165-    train_iterator = trange(
166-        epochs_trained,
167-        int(args.num_train_epochs),
== examples/movement-pruning/masked_run_squad.py
212-    steps_trained_in_current_epoch = 0
213-    # Check if continuing training from a checkpoint
214-    if os.path.exists(args.model_name_or_path):
215-        # set global_step to global_step of last saved checkpoint from model path
216-        try:
217-            checkpoint_suffix = args.model_name_or_path.split("-")[-1].split("/")[0]
218-            global_step = int(checkpoint_suffix)
219-            epochs_trained = global_step // (len(train_dataloader) // args.gradient_accumulation_steps)
220:            steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)
221-
222-            logger.info("  Continuing training from checkpoint, will skip to saved global_step")
223-            logger.info("  Continuing training from epoch %d", epochs_trained)
224-            logger.info("  Continuing training from global step %d", global_step)
225-            logger.info("  Will skip the first %d steps in the first epoch", steps_trained_in_current_epoch)
226-        except ValueError:
227-            logger.info("  Starting fine-tuning.")
228-
229-    tr_loss, logging_loss = 0.0, 0.0
230-    model.zero_grad()
231-    train_iterator = trange(
232-        epochs_trained, int(args.num_train_epochs), desc="Epoch", disable=args.local_rank not in [-1, 0]
233-    )
234-    # Added here for reproducibility
== examples/movement-pruning/masked_run_glue.py
205-    # Check if continuing training from a checkpoint
206-    if os.path.exists(args.model_name_or_path):
207-        # set global_step to global_step of last saved checkpoint from model path
208-        try:
209-            global_step = int(args.model_name_or_path.split("-")[-1].split("/")[0])
210-        except ValueError:
211-            global_step = 0
212-        epochs_trained = global_step // (len(train_dataloader) // args.gradient_accumulation_steps)
213:        steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)
214-
215-        logger.info("  Continuing training from checkpoint, will skip to saved global_step")
216-        logger.info("  Continuing training from epoch %d", epochs_trained)
217-        logger.info("  Continuing training from global step %d", global_step)
218-        logger.info("  Will skip the first %d steps in the first epoch", steps_trained_in_current_epoch)
219-
220-    tr_loss, logging_loss = 0.0, 0.0
221-    model.zero_grad()
222-    train_iterator = trange(
223-        epochs_trained,
224-        int(args.num_train_epochs),
225-        desc="Epoch",
226-        disable=args.local_rank not in [-1, 0],
227-    )
== examples/question-answering/run_squad.py
147-    steps_trained_in_current_epoch = 0
148-    # Check if continuing training from a checkpoint
149-    if os.path.exists(args.model_name_or_path):
150-        try:
151-            # set global_step to gobal_step of last saved checkpoint from model path
152-            checkpoint_suffix = args.model_name_or_path.split("-")[-1].split("/")[0]
153-            global_step = int(checkpoint_suffix)
154-            epochs_trained = global_step // (len(train_dataloader) // args.gradient_accumulation_steps)
155:            steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)
156-
157-            logger.info("  Continuing training from checkpoint, will skip to saved global_step")
158-            logger.info("  Continuing training from epoch %d", epochs_trained)
159-            logger.info("  Continuing training from global step %d", global_step)
160-            logger.info("  Will skip the first %d steps in the first epoch", steps_trained_in_current_epoch)
161-        except ValueError:
162-            logger.info("  Starting fine-tuning.")
163-
164-    tr_loss, logging_loss = 0.0, 0.0
165-    model.zero_grad()
166-    train_iterator = trange(
167-        epochs_trained, int(args.num_train_epochs), desc="Epoch", disable=args.local_rank not in [-1, 0]
168-    )
169-    # Added here for reproductibility

~~~

**Assistant**

~~~
The tests fail for the reason in the issue, so I'll apply the same conversion in the `Trainer` and the six example loops.
~~~

#### 10. edit

~~~
{
 "path": "/testbed/src/transformers/trainer.py",
 "old": "            steps_trained_in_current_epoch = self.state.global_step % (num_update_steps_per_epoch)\n",
 "new": "            steps_trained_in_current_epoch = self.state.global_step % (num_update_steps_per_epoch)\n            # global_step counts update steps, but we skip batches from the dataloader when resuming.\n            steps_trained_in_current_epoch *= self.args.gradient_accumulation_steps\n"
}
~~~

**Result 10**

~~~
Edited /testbed/src/transformers/trainer.py (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/src/transformers/trainer.py",
 "old": "  Will skip the first %d steps in the first epoch\"",
 "new": "  Will skip the first %d batches in the first epoch\""
}
~~~

**Result 11**

~~~
Edited /testbed/src/transformers/trainer.py (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/examples/distillation/run_squad_w_distillation.py",
 "old": "            steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)\n",
 "new": "            steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)\n            # global_step counts update steps, but we skip batches from the dataloader when resuming.\n            steps_trained_in_current_epoch *= args.gradient_accumulation_steps\n"
}
~~~

**Result 12**

~~~
Edited /testbed/examples/distillation/run_squad_w_distillation.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/examples/distillation/run_squad_w_distillation.py",
 "old": "  Will skip the first %d steps in the first epoch\"",
 "new": "  Will skip the first %d batches in the first epoch\""
}
~~~

**Result 13**

~~~
Edited /testbed/examples/distillation/run_squad_w_distillation.py (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/examples/movement-pruning/masked_run_squad.py",
 "old": "            steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)\n",
 "new": "            steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)\n            # global_step counts update steps, but we skip batches from the dataloader when resuming.\n            steps_trained_in_current_epoch *= args.gradient_accumulation_steps\n"
}
~~~

**Result 14**

~~~
Edited /testbed/examples/movement-pruning/masked_run_squad.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/examples/movement-pruning/masked_run_squad.py",
 "old": "  Will skip the first %d steps in the first epoch\"",
 "new": "  Will skip the first %d batches in the first epoch\""
}
~~~

**Result 15**

~~~
Edited /testbed/examples/movement-pruning/masked_run_squad.py (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/examples/question-answering/run_squad.py",
 "old": "            steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)\n",
 "new": "            steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)\n            # global_step counts update steps, but we skip batches from the dataloader when resuming.\n            steps_trained_in_current_epoch *= args.gradient_accumulation_steps\n"
}
~~~

#### 17. edit

~~~
{
 "path": "/testbed/examples/question-answering/run_squad.py",
 "old": "  Will skip the first %d steps in the first epoch\"",
 "new": "  Will skip the first %d batches in the first epoch\""
}
~~~

**Result 16**

~~~
Edited /testbed/examples/question-answering/run_squad.py (1 replacement(s)).
~~~

**Result 17**

~~~
Edited /testbed/examples/question-answering/run_squad.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/examples/text-classification/run_xnli.py",
 "old": "        steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)\n",
 "new": "        steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)\n        # global_step counts update steps, but we skip batches from the dataloader when resuming.\n        steps_trained_in_current_epoch *= args.gradient_accumulation_steps\n"
}
~~~

**Result 18**

~~~
Edited /testbed/examples/text-classification/run_xnli.py (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/examples/text-classification/run_xnli.py",
 "old": "  Will skip the first %d steps in the first epoch\"",
 "new": "  Will skip the first %d batches in the first epoch\""
}
~~~

**Result 19**

~~~
Edited /testbed/examples/text-classification/run_xnli.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/examples/bert-loses-patience/run_glue_with_pabee.py",
 "old": "        steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)\n",
 "new": "        steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)\n        # global_step counts update steps, but we skip batches from the dataloader when resuming.\n        steps_trained_in_current_epoch *= args.gradient_accumulation_steps\n"
}
~~~

**Result 20**

~~~
Edited /testbed/examples/bert-loses-patience/run_glue_with_pabee.py (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "/testbed/examples/bert-loses-patience/run_glue_with_pabee.py",
 "old": "  Will skip the first %d steps in the first epoch\"",
 "new": "  Will skip the first %d batches in the first epoch\""
}
~~~

**Result 21**

~~~
Edited /testbed/examples/bert-loses-patience/run_glue_with_pabee.py (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "/testbed/examples/movement-pruning/masked_run_glue.py",
 "old": "        steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)\n",
 "new": "        steps_trained_in_current_epoch = global_step % (len(train_dataloader) // args.gradient_accumulation_steps)\n        # global_step counts update steps, but we skip batches from the dataloader when resuming.\n        steps_trained_in_current_epoch *= args.gradient_accumulation_steps\n"
}
~~~

**Result 22**

~~~
Edited /testbed/examples/movement-pruning/masked_run_glue.py (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "/testbed/examples/movement-pruning/masked_run_glue.py",
 "old": "  Will skip the first %d steps in the first epoch\"",
 "new": "  Will skip the first %d batches in the first epoch\""
}
~~~

**Result 23**

~~~
Edited /testbed/examples/movement-pruning/masked_run_glue.py (1 replacement(s)).
~~~

#### 24. bash

~~~
{
 "command": "cd /testbed; git diff --stat; python -m pytest tests/test_trainer.py tests/test_trainer_callback.py tests/test_trainer_utils.py -q 2>&1 | tail -15; F=$(git diff --name-only); python -m py_compile $F && echo compiled; black --check --line-length 119 $F; flake8 $F; git status --short",
 "timeout_s": 900
}
~~~

**Result 24**

~~~
exit code 0, 24.0s
 .../bert-loses-patience/run_glue_with_pabee.py     |  4 +-
 examples/distillation/run_squad_w_distillation.py  |  4 +-
 examples/movement-pruning/masked_run_glue.py       |  4 +-
 examples/movement-pruning/masked_run_squad.py      |  4 +-
 examples/question-answering/run_squad.py           |  4 +-
 examples/text-classification/run_xnli.py           |  4 +-
 src/transformers/trainer.py                        |  4 +-
 tests/test_trainer.py                              | 70 ++++++++++++++++++++++
 8 files changed, 91 insertions(+), 7 deletions(-)
../usr/local/lib/python3.8/site-packages/torch/utils/tensorboard/__init__.py:3
../usr/local/lib/python3.8/site-packages/torch/utils/tensorboard/__init__.py:3
  /usr/local/lib/python3.8/site-packages/torch/utils/tensorboard/__init__.py:3: DeprecationWarning: distutils Version classes are deprecated. Use packaging.version instead.
    if not hasattr(tensorboard, '__version__') or LooseVersion(tensorboard.__version__) < LooseVersion('1.15'):

../usr/local/lib/python3.8/site-packages/torch/cuda/__init__.py:52
  /usr/local/lib/python3.8/site-packages/torch/cuda/__init__.py:52: UserWarning: CUDA initialization: Found no NVIDIA driver on your system. Please check that you have an NVIDIA GPU and installed a driver from http://www.nvidia.com/Download/index.aspx (Triggered internally at  /pytorch/c10/cuda/CUDAFunctions.cpp:100.)
    return torch._C._cuda_getDeviceCount() > 0

tests/test_trainer.py::TrainerIntegrationTest::test_trainer_iterable_dataset
  /testbed/src/transformers/data/datasets/language_modeling.py:40: FutureWarning: This dataset will be removed from the library soon, preprocessing should be handled with the 🤗 Datasets library. You can have a look at this example script for pointers: https://github.com/huggingface/transformers/blob/master/examples/language-modeling/run_mlm.py
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
22 passed, 3 skipped, 4 warnings in 6.84s
compiled
/bin/bash: line 1: black: command not found
/bin/bash: line 1: flake8: command not found
 M examples/bert-loses-patience/run_glue_with_pabee.py
 M examples/distillation/run_squad_w_distillation.py
 M examples/movement-pruning/masked_run_glue.py
 M examples/movement-pruning/masked_run_squad.py
 M examples/question-answering/run_squad.py
 M examples/text-classification/run_xnli.py
 M src/transformers/trainer.py
 M tests/test_trainer.py

~~~

**Assistant**

~~~
Resuming from a checkpoint with gradient accumulation now skips the right number of batches. With the issue's numbers (step 2748, accumulation 4), it skips 10,992 batches instead of 2,748.

**Cause:** `global_step` counts optimizer updates, but the resume loop skips dataloader batches one at a time. The number to skip was never multiplied by `gradient_accumulation_steps`, so part of the epoch was trained on again.

**Fix:**
- **Trainer:** in `src/transformers/trainer.py`, the number of steps left over in the current epoch is now multiplied by `gradient_accumulation_steps`. The log message now says "batches" instead of "steps".
- **Example scripts:** six scripts had the same bug in their own training loops and got the same fix: `run_squad.py`, `run_xnli.py`, `run_squad_w_distillation.py`, `run_glue_with_pabee.py`, `masked_run_squad.py` and `masked_run_glue.py`.
- **`TFTrainer`:** I left this alone, because each batch it draws already covers a full accumulated step.

**Difference from the issue's suggestion:** I kept the epoch calculation based on updates per epoch, rather than `(global_step * accumulation) // len(train_dataloader)`. The suggested formula drifts when the number of batches isn't a multiple of the accumulation steps, because the leftover batches at the end of each epoch don't produce an update.

**Tests:** I added two tests to `tests/test_trainer.py`, which failed before the fix:
- One checks that a resumed run ends with exactly the same weights and state as an uninterrupted one.
- The other checks the resume position for the issue's numbers, no accumulation, later epochs, uneven batch counts and very short epochs.

The trainer test files now pass (22 passed, 3 skipped). I only checked that the example scripts compile, not that they run, and `black` and `flake8` aren't installed here, so formatting is unchecked.
~~~

Session completed.
