# huggingface__transformers-5122

Local evaluation result: resolved.

Submitted patch SHA-256: `481adb5cf69f1cdf685ce762a560b08896ef84d3169d75b1cb9fa1709af160b6`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cat src/transformers/data/data_collator.py; git log --oneline | head -5; git log --oneline -- src/transformers/data/data_collator.py tests/test_data_collator.py | head; git status --short
~~~

**Result 1**

~~~
exit code 0, 0.3s
from dataclasses import dataclass
from typing import Any, Callable, Dict, List, NewType, Tuple

import torch
from torch.nn.utils.rnn import pad_sequence

from ..tokenization_utils import PreTrainedTokenizer


InputDataClass = NewType("InputDataClass", Any)

"""
A DataCollator is a function that takes a list of samples from a Dataset
and collate them into a batch, as a dictionary of Tensors.
"""
DataCollator = NewType("DataCollator", Callable[[List[InputDataClass]], Dict[str, torch.Tensor]])


def default_data_collator(features: List[InputDataClass]) -> Dict[str, torch.Tensor]:
    """
    Very simple data collator that:
    - simply collates batches of dict-like objects
    - Performs special handling for potential keys named:
        - `label`: handles a single value (int or float) per object
        - `label_ids`: handles a list of values per object
    - does not do any additional preprocessing

    i.e., Property names of the input object will be used as corresponding inputs to the model.
    See glue and ner for example of how it's useful.
    """

    # In this function we'll make the assumption that all `features` in the batch
    # have the same attributes.
    # So we will look at the first element as a proxy for what attributes exist
    # on the whole batch.
    if not isinstance(features[0], dict):
        features = [vars(f) for f in features]

    first = features[0]
    batch = {}

    # Special handling for labels.
    # Ensure that tensor is created with the correct type
    # (it should be automatically the case, but let's make sure of it.)
    if "label" in first:
        dtype = torch.long if type(first["label"]) is int else torch.float
        batch["labels"] = torch.tensor([f["label"] for f in features], dtype=dtype)
    elif "label_ids" in first:
        if isinstance(first["label_ids"], torch.Tensor):
            batch["labels"] = torch.stack([f["label_ids"] for f in features])
        else:
            dtype = torch.long if type(first["label_ids"][0]) is int else torch.float
            batch["labels"] = torch.tensor([f["label_ids"] for f in features], dtype=dtype)

    # Handling of all other possible keys.
    # Again, we will use the first element to figure out which key/values are not None for this model.
    for k, v in first.items():
        if k not in ("label", "label_ids") and v is not None and not isinstance(v, str):
            if isinstance(v, torch.Tensor):
                batch[k] = torch.stack([f[k] for f in features])
            else:
                batch[k] = torch.tensor([f[k] for f in features], dtype=torch.long)

    return batch


@dataclass
class DataCollatorForLanguageModeling:
    """
    Data collator used for language modeling.
    - collates batches of tensors, honoring their tokenizer's pad_token
    - preprocesses batches for masked language modeling
    """

    tokenizer: PreTrainedTokenizer
    mlm: bool = True
    mlm_probability: float = 0.15

    def __call__(self, examples: List[torch.Tensor]) -> Dict[str, torch.Tensor]:
        batch = self._tensorize_batch(examples)
        if self.mlm:
            inputs, labels = self.mask_tokens(batch)
            return {"input_ids": inputs, "labels": labels}
        else:
            return {"input_ids": batch, "labels": batch}

    def _tensorize_batch(self, examples: List[torch.Tensor]) -> torch.Tensor:
        length_of_first = examples[0].size(0)
        are_tensors_same_length = all(x.size(0) == length_of_first for x in examples)
        if are_tensors_same_length:
            return torch.stack(examples, dim=0)
        else:
            if self.tokenizer._pad_token is None:
                raise ValueError(
                    "You are attempting to pad samples but the tokenizer you are using"
                    f" ({self.tokenizer.__class__.__name__}) does not have one."
                )
            return pad_sequence(examples, batch_first=True, padding_value=self.tokenizer.pad_token_id)

    def mask_tokens(self, inputs: torch.Tensor) -> Tuple[torch.Tensor, torch.Tensor]:
        """
        Prepare masked tokens inputs/labels for masked language modeling: 80% MASK, 10% random, 10% original.
        """

        if self.tokenizer.mask_token is None:
            raise ValueError(
                "This tokenizer does not have a mask token which is necessary for masked language modeling. Remove the --mlm flag if you want to use this tokenizer."
            )

        labels = inputs.clone()
        # We sample a few tokens in each sequence for masked-LM training (with probability args.mlm_probability defaults to 0.15 in Bert/RoBERTa)
        probability_matrix = torch.full(labels.shape, self.mlm_probability)
        special_tokens_mask = [
            self.tokenizer.get_special_tokens_mask(val, already_has_special_tokens=True) for val in labels.tolist()
        ]
        probability_matrix.masked_fill_(torch.tensor(special_tokens_mask, dtype=torch.bool), value=0.0)
        if self.tokenizer._pad_token is not None:
            padding_mask = labels.eq(self.tokenizer.pad_token_id)
            probability_matrix.masked_fill_(padding_mask, value=0.0)
        masked_indices = torch.bernoulli(probability_matrix).bool()
        labels[~masked_indices] = -100  # We only compute loss on masked tokens

        # 80% of the time, we replace masked input tokens with tokenizer.mask_token ([MASK])
        indices_replaced = torch.bernoulli(torch.full(labels.shape, 0.8)).bool() & masked_indices
        inputs[indices_replaced] = self.tokenizer.convert_tokens_to_ids(self.tokenizer.mask_token)

        # 10% of the time, we replace masked input tokens with random word
        indices_random = torch.bernoulli(torch.full(labels.shape, 0.5)).bool() & masked_indices & ~indices_replaced
        random_words = torch.randint(len(self.tokenizer), labels.shape, dtype=torch.long)
        inputs[indices_random] = random_words[indices_random]

        # The rest of the time (10% of the time) we keep the masked input tokens unchanged
        return inputs, labels
ca2d0f98 ElectraForMultipleChoice (#4954)
279d8e24 support local_files_only option for tf models (#5116)
355954ff Create distilbert-base-uncased-distilled-squad-README.md
18177a1a lm_labels => labels (#5080)
efeb75b8 Remove misleading comment
20fa8289 Make default_data_collator more flexible and deprecate old behavior (#5060)
1affde2f Make DataCollator a callable (#5015)
4dd5cf22 Fix argument label (#4792)
dd9d483d Trainer (#3800)

~~~

#### 2. bash

~~~
cat tests/test_data_collator.py; grep -rn "default_data_collator\|label_ids\b.*None\|label=None" --include=*.py src examples templates tests | head -60
~~~

**Result 2**

~~~
exit code 0, 0.2s
/usr/bin/cat: tests/test_data_collator.py: No such file or directory
src/transformers/trainer.py:22:from .data.data_collator import DataCollator, default_data_collator
src/transformers/trainer.py:180:        self.data_collator = data_collator if data_collator is not None else default_data_collator
src/transformers/trainer.py:758:        label_ids: torch.Tensor = None
src/transformers/trainer.py:784:                    if label_ids is None:
src/transformers/trainer.py:793:            if label_ids is not None:
src/transformers/trainer.py:799:            if label_ids is not None:
src/transformers/trainer.py:805:        if label_ids is not None:
src/transformers/trainer.py:808:        if self.compute_metrics is not None and preds is not None and label_ids is not None:
src/transformers/modeling_bert.py:787:        next_sentence_label=None,
src/transformers/modeling_bert.py:1127:        next_sentence_label=None,
src/transformers/__init__.py:380:    from .data.data_collator import default_data_collator, DataCollator, DataCollatorForLanguageModeling
src/transformers/data/data_collator.py:19:def default_data_collator(features: List[InputDataClass]) -> Dict[str, torch.Tensor]:
src/transformers/data/data_collator.py:58:        if k not in ("label", "label_ids") and v is not None and not isinstance(v, str):
src/transformers/trainer_tf.py:185:        label_ids: np.ndarray = None
src/transformers/trainer_tf.py:210:                        if label_ids is None:
src/transformers/trainer_tf.py:220:                    if label_ids is None:
src/transformers/trainer_tf.py:227:        if self.compute_metrics is not None and preds is not None and label_ids is not None:
src/transformers/modeling_albert.py:604:        sentence_order_label=None,
examples/text-generation/pplm/run_pplm.py:105:    class_label=None,
examples/text-generation/pplm/run_pplm.py:325:    class_label=None,
examples/text-generation/pplm/run_pplm.py:426:    class_label=None,
examples/text-classification/run_xnli.py:263:        out_label_ids = None
examples/adversarial/run_hans.py:33:    default_data_collator,
examples/adversarial/run_hans.py:90:    batch = default_data_collator(features)
examples/bertology/run_bertology.py:38:    default_data_collator,
examples/bertology/run_bertology.py:427:        eval_dataset, sampler=eval_sampler, batch_size=args.batch_size, collate_fn=default_data_collator
examples/contrib/mm-imdb/run_mmimdb.py:259:    out_label_ids = None
examples/contrib/run_swag.py:50:    def __init__(self, swag_id, context_sentence, start_ending, ending_0, ending_1, ending_2, ending_3, label=None):
examples/movement-pruning/masked_run_glue.py:440:        out_label_ids = None
examples/token-classification/utils_ner.py:60:    label_ids: Optional[List[int]] = None
tests/test_trainer.py:14:        default_data_collator,
tests/test_trainer.py:29:        batch = default_data_collator(features)
tests/test_trainer.py:36:        batch = default_data_collator(features)
tests/test_trainer.py:43:        batch = default_data_collator(features)
tests/test_trainer.py:55:        data_collator = default_data_collator
tests/test_trainer.py:66:        data_collator = default_data_collator

~~~

#### 3. bash

~~~
cat src/transformers/data/datasets/glue.py src/transformers/data/processors/glue.py | head -330; cat src/transformers/data/processors/utils.py | head -80
~~~

**Result 3**

~~~
exit code 0, 0.2s
import logging
import os
import time
from dataclasses import dataclass, field
from enum import Enum
from typing import List, Optional, Union

import torch
from filelock import FileLock
from torch.utils.data.dataset import Dataset

from ...tokenization_roberta import RobertaTokenizer, RobertaTokenizerFast
from ...tokenization_utils import PreTrainedTokenizer
from ...tokenization_xlm_roberta import XLMRobertaTokenizer
from ..processors.glue import glue_convert_examples_to_features, glue_output_modes, glue_processors
from ..processors.utils import InputFeatures


logger = logging.getLogger(__name__)


@dataclass
class GlueDataTrainingArguments:
    """
    Arguments pertaining to what data we are going to input our model for training and eval.

    Using `HfArgumentParser` we can turn this class
    into argparse arguments to be able to specify them on
    the command line.
    """

    task_name: str = field(metadata={"help": "The name of the task to train on: " + ", ".join(glue_processors.keys())})
    data_dir: str = field(
        metadata={"help": "The input data dir. Should contain the .tsv files (or other data files) for the task."}
    )
    max_seq_length: int = field(
        default=128,
        metadata={
            "help": "The maximum total input sequence length after tokenization. Sequences longer "
            "than this will be truncated, sequences shorter will be padded."
        },
    )
    overwrite_cache: bool = field(
        default=False, metadata={"help": "Overwrite the cached training and evaluation sets"}
    )

    def __post_init__(self):
        self.task_name = self.task_name.lower()


class Split(Enum):
    train = "train"
    dev = "dev"
    test = "test"


class GlueDataset(Dataset):
    """
    This will be superseded by a framework-agnostic approach
    soon.
    """

    args: GlueDataTrainingArguments
    output_mode: str
    features: List[InputFeatures]

    def __init__(
        self,
        args: GlueDataTrainingArguments,
        tokenizer: PreTrainedTokenizer,
        limit_length: Optional[int] = None,
        mode: Union[str, Split] = Split.train,
        cache_dir: Optional[str] = None,
    ):
        self.args = args
        self.processor = glue_processors[args.task_name]()
        self.output_mode = glue_output_modes[args.task_name]
        if isinstance(mode, str):
            try:
                mode = Split[mode]
            except KeyError:
                raise KeyError("mode is not a valid split name")
        # Load data features from cache or dataset file
        cached_features_file = os.path.join(
            cache_dir if cache_dir is not None else args.data_dir,
            "cached_{}_{}_{}_{}".format(
                mode.value, tokenizer.__class__.__name__, str(args.max_seq_length), args.task_name,
            ),
        )
        label_list = self.processor.get_labels()
        if args.task_name in ["mnli", "mnli-mm"] and tokenizer.__class__ in (
            RobertaTokenizer,
            RobertaTokenizerFast,
            XLMRobertaTokenizer,
        ):
            # HACK(label indices are swapped in RoBERTa pretrained model)
            label_list[1], label_list[2] = label_list[2], label_list[1]
        self.label_list = label_list

        # Make sure only the first process in distributed training processes the dataset,
        # and the others will use the cache.
        lock_path = cached_features_file + ".lock"
        with FileLock(lock_path):

            if os.path.exists(cached_features_file) and not args.overwrite_cache:
                start = time.time()
                self.features = torch.load(cached_features_file)
                logger.info(
                    f"Loading features from cached file {cached_features_file} [took %.3f s]", time.time() - start
                )
            else:
                logger.info(f"Creating features from dataset file at {args.data_dir}")

                if mode == Split.dev:
                    examples = self.processor.get_dev_examples(args.data_dir)
                elif mode == Split.test:
                    examples = self.processor.get_test_examples(args.data_dir)
                else:
                    examples = self.processor.get_train_examples(args.data_dir)
                if limit_length is not None:
                    examples = examples[:limit_length]
                self.features = glue_convert_examples_to_features(
                    examples,
                    tokenizer,
                    max_length=args.max_seq_length,
                    label_list=label_list,
                    output_mode=self.output_mode,
                )
                start = time.time()
                torch.save(self.features, cached_features_file)
                # ^ This seems to take a lot of time so I want to investigate why and how we can improve.
                logger.info(
                    "Saving features into cached file %s [took %.3f s]", cached_features_file, time.time() - start
                )

    def __len__(self):
        return len(self.features)

    def __getitem__(self, i) -> InputFeatures:
        return self.features[i]

    def get_labels(self):
        return self.label_list
# coding=utf-8
# Copyright 2018 The Google AI Language Team Authors and The HuggingFace Inc. team.
# Copyright (c) 2018, NVIDIA CORPORATION.  All rights reserved.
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
""" GLUE processors and helpers """

import logging
import os
from enum import Enum
from typing import List, Optional, Union

from ...file_utils import is_tf_available
from ...tokenization_utils import PreTrainedTokenizer
from .utils import DataProcessor, InputExample, InputFeatures


if is_tf_available():
    import tensorflow as tf

logger = logging.getLogger(__name__)


def glue_convert_examples_to_features(
    examples: Union[List[InputExample], "tf.data.Dataset"],
    tokenizer: PreTrainedTokenizer,
    max_length: Optional[int] = None,
    task=None,
    label_list=None,
    output_mode=None,
):
    """
    Loads a data file into a list of ``InputFeatures``

    Args:
        examples: List of ``InputExamples`` or ``tf.data.Dataset`` containing the examples.
        tokenizer: Instance of a tokenizer that will tokenize the examples
        max_length: Maximum example length. Defaults to the tokenizer's max_len
        task: GLUE task
        label_list: List of labels. Can be obtained from the processor using the ``processor.get_labels()`` method
        output_mode: String indicating the output mode. Either ``regression`` or ``classification``

    Returns:
        If the ``examples`` input is a ``tf.data.Dataset``, will return a ``tf.data.Dataset``
        containing the task-specific features. If the input is a list of ``InputExamples``, will return
        a list of task-specific ``InputFeatures`` which can be fed to the model.

    """
    if is_tf_available() and isinstance(examples, tf.data.Dataset):
        if task is None:
            raise ValueError("When calling glue_convert_examples_to_features from TF, the task parameter is required.")
        return _tf_glue_convert_examples_to_features(examples, tokenizer, max_length=max_length, task=task)
    return _glue_convert_examples_to_features(
        examples, tokenizer, max_length=max_length, task=task, label_list=label_list, output_mode=output_mode
    )


if is_tf_available():

    def _tf_glue_convert_examples_to_features(
        examples: tf.data.Dataset, tokenizer: PreTrainedTokenizer, task=str, max_length: Optional[int] = None,
    ) -> tf.data.Dataset:
        """
        Returns:
            A ``tf.data.Dataset`` containing the task-specific features.

        """
        processor = glue_processors[task]()
        examples = [processor.tfds_map(processor.get_example_from_tensor_dict(example)) for example in examples]
        features = glue_convert_examples_to_features(examples, tokenizer, max_length=max_length, task=task)

        def gen():
            for ex in features:
                yield (
                    {
                        "input_ids": ex.input_ids,
                        "attention_mask": ex.attention_mask,
                        "token_type_ids": ex.token_type_ids,
                    },
                    ex.label,
                )

        return tf.data.Dataset.from_generator(
            gen,
            ({"input_ids": tf.int32, "attention_mask": tf.int32, "token_type_ids": tf.int32}, tf.int64),
            (
                {
                    "input_ids": tf.TensorShape([None]),
                    "attention_mask": tf.TensorShape([None]),
                    "token_type_ids": tf.TensorShape([None]),
                },
                tf.TensorShape([]),
            ),
        )


def _glue_convert_examples_to_features(
    examples: List[InputExample],
    tokenizer: PreTrainedTokenizer,
    max_length: Optional[int] = None,
    task=None,
    label_list=None,
    output_mode=None,
):
    if max_length is None:
        max_length = tokenizer.max_len

    if task is not None:
        processor = glue_processors[task]()
        if label_list is None:
            label_list = processor.get_labels()
            logger.info("Using label list %s for task %s" % (label_list, task))
        if output_mode is None:
            output_mode = glue_output_modes[task]
            logger.info("Using output mode %s for task %s" % (output_mode, task))

    label_map = {label: i for i, label in enumerate(label_list)}

    def label_from_example(example: InputExample) -> Union[int, float, None]:
        if example.label is None:
            return None
        if output_mode == "classification":
            return label_map[example.label]
        elif output_mode == "regression":
            return float(example.label)
        raise KeyError(output_mode)

    labels = [label_from_example(example) for example in examples]

    batch_encoding = tokenizer.batch_encode_plus(
        [(example.text_a, example.text_b) for example in examples], max_length=max_length, pad_to_max_length=True,
    )

    features = []
    for i in range(len(examples)):
        inputs = {k: batch_encoding[k][i] for k in batch_encoding}

        feature = InputFeatures(**inputs, label=labels[i])
        features.append(feature)

    for i, example in enumerate(examples[:5]):
        logger.info("*** Example ***")
        logger.info("guid: %s" % (example.guid))
        logger.info("features: %s" % features[i])

    return features


class OutputMode(Enum):
    classification = "classification"
    regression = "regression"


class MrpcProcessor(DataProcessor):
    """Processor for the MRPC data set (GLUE version)."""

    def get_example_from_tensor_dict(self, tensor_dict):
        """See base class."""
        return InputExample(
            tensor_dict["idx"].numpy(),
            tensor_dict["sentence1"].numpy().decode("utf-8"),
            tensor_dict["sentence2"].numpy().decode("utf-8"),
            str(tensor_dict["label"].numpy()),
        )

    def get_train_examples(self, data_dir):
        """See base class."""
        logger.info("LOOKING AT {}".format(os.path.join(data_dir, "train.tsv")))
        return self._create_examples(self._read_tsv(os.path.join(data_dir, "train.tsv")), "train")

    def get_dev_examples(self, data_dir):
        """See base class."""
        return self._create_examples(self._read_tsv(os.path.join(data_dir, "dev.tsv")), "dev")

    def get_test_examples(self, data_dir):
        """See base class."""
        return self._create_examples(self._read_tsv(os.path.join(data_dir, "test.tsv")), "test")
# coding=utf-8
# Copyright 2018 The Google AI Language Team Authors and The HuggingFace Inc. team.
# Copyright (c) 2018, NVIDIA CORPORATION.  All rights reserved.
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

import csv
import dataclasses
import json
import logging
from dataclasses import dataclass
from typing import List, Optional, Union

from ...file_utils import is_tf_available, is_torch_available


logger = logging.getLogger(__name__)


@dataclass
class InputExample:
    """
    A single training/test example for simple sequence classification.

    Args:
        guid: Unique id for the example.
        text_a: string. The untokenized text of the first sequence. For single
            sequence tasks, only this sequence must be specified.
        text_b: (Optional) string. The untokenized text of the second sequence.
            Only must be specified for sequence pair tasks.
        label: (Optional) string. The label of the example. This should be
            specified for train and dev examples, but not for test examples.
    """

    guid: str
    text_a: str
    text_b: Optional[str] = None
    label: Optional[str] = None

    def to_json_string(self):
        """Serializes this instance to a JSON string."""
        return json.dumps(dataclasses.asdict(self), indent=2) + "\n"


@dataclass(frozen=True)
class InputFeatures:
    """
    A single set of features of data.
    Property names are the same names as the corresponding inputs to a model.

    Args:
        input_ids: Indices of input sequence tokens in the vocabulary.
        attention_mask: Mask to avoid performing attention on padding token indices.
            Mask values selected in ``[0, 1]``:
            Usually  ``1`` for tokens that are NOT MASKED, ``0`` for MASKED (padded) tokens.
        token_type_ids: (Optional) Segment token indices to indicate first and second
            portions of the inputs. Only some models use them.
        label: (Optional) Label corresponding to the input. Int for classification problems,
            float for regression problems.
    """

    input_ids: List[int]
    attention_mask: Optional[List[int]] = None
    token_type_ids: Optional[List[int]] = None
    label: Optional[Union[int, float]] = None

    def to_json_string(self):
        """Serializes this instance to a JSON string."""
        return json.dumps(dataclasses.asdict(self)) + "\n"


~~~

#### 4. bash

~~~
cat tests/test_trainer.py; sed -n 690,825p src/transformers/trainer.py; git log -3 --stat -- tests/test_trainer.py
~~~

**Result 4**

~~~
exit code 0, 0.2s
import unittest

from transformers import AutoTokenizer, TrainingArguments, is_torch_available

from .utils import require_torch


if is_torch_available():
    import torch
    from transformers import (
        Trainer,
        LineByLineTextDataset,
        AutoModelForSequenceClassification,
        default_data_collator,
        DataCollatorForLanguageModeling,
        GlueDataset,
        GlueDataTrainingArguments,
        TextDataset,
    )


PATH_SAMPLE_TEXT = "./tests/fixtures/sample_text.txt"


@require_torch
class DataCollatorIntegrationTest(unittest.TestCase):
    def test_default_with_dict(self):
        features = [{"labels": i, "inputs": [0, 1, 2, 3, 4, 5]} for i in range(8)]
        batch = default_data_collator(features)
        self.assertTrue(batch["labels"].equal(torch.tensor(list(range(8)))))
        self.assertEqual(batch["labels"].dtype, torch.long)
        self.assertEqual(batch["inputs"].shape, torch.Size([8, 6]))

        # With label_ids
        features = [{"label_ids": [0, 1, 2], "inputs": [0, 1, 2, 3, 4, 5]} for i in range(8)]
        batch = default_data_collator(features)
        self.assertTrue(batch["labels"].equal(torch.tensor([[0, 1, 2]] * 8)))
        self.assertEqual(batch["labels"].dtype, torch.long)
        self.assertEqual(batch["inputs"].shape, torch.Size([8, 6]))

        # Features can already be tensors
        features = [{"labels": i, "inputs": torch.randint(10, [10])} for i in range(8)]
        batch = default_data_collator(features)
        self.assertTrue(batch["labels"].equal(torch.tensor(list(range(8)))))
        self.assertEqual(batch["labels"].dtype, torch.long)
        self.assertEqual(batch["inputs"].shape, torch.Size([8, 10]))

    def test_default_classification(self):
        MODEL_ID = "bert-base-cased-finetuned-mrpc"
        tokenizer = AutoTokenizer.from_pretrained(MODEL_ID)
        data_args = GlueDataTrainingArguments(
            task_name="mrpc", data_dir="./tests/fixtures/tests_samples/MRPC", overwrite_cache=True
        )
        dataset = GlueDataset(data_args, tokenizer=tokenizer, mode="dev")
        data_collator = default_data_collator
        batch = data_collator(dataset.features)
        self.assertEqual(batch["labels"].dtype, torch.long)

    def test_default_regression(self):
        MODEL_ID = "distilroberta-base"
        tokenizer = AutoTokenizer.from_pretrained(MODEL_ID)
        data_args = GlueDataTrainingArguments(
            task_name="sts-b", data_dir="./tests/fixtures/tests_samples/STS-B", overwrite_cache=True
        )
        dataset = GlueDataset(data_args, tokenizer=tokenizer, mode="dev")
        data_collator = default_data_collator
        batch = data_collator(dataset.features)
        self.assertEqual(batch["labels"].dtype, torch.float)

    def test_lm_tokenizer_without_padding(self):
        tokenizer = AutoTokenizer.from_pretrained("gpt2")
        data_collator = DataCollatorForLanguageModeling(tokenizer, mlm=False)
        # ^ causal lm

        dataset = LineByLineTextDataset(tokenizer, file_path=PATH_SAMPLE_TEXT, block_size=512)
        examples = [dataset[i] for i in range(len(dataset))]
        with self.assertRaises(ValueError):
            # Expect error due to padding token missing on gpt2:
            data_collator(examples)

        dataset = TextDataset(tokenizer, file_path=PATH_SAMPLE_TEXT, block_size=512, overwrite_cache=True)
        examples = [dataset[i] for i in range(len(dataset))]
        batch = data_collator(examples)
        self.assertIsInstance(batch, dict)
        self.assertEqual(batch["input_ids"].shape, torch.Size((2, 512)))
        self.assertEqual(batch["labels"].shape, torch.Size((2, 512)))

    def test_lm_tokenizer_with_padding(self):
        tokenizer = AutoTokenizer.from_pretrained("distilroberta-base")
        data_collator = DataCollatorForLanguageModeling(tokenizer)
        # ^ masked lm

        dataset = LineByLineTextDataset(tokenizer, file_path=PATH_SAMPLE_TEXT, block_size=512)
        examples = [dataset[i] for i in range(len(dataset))]
        batch = data_collator(examples)
        self.assertIsInstance(batch, dict)
        self.assertEqual(batch["input_ids"].shape, torch.Size((31, 107)))
        self.assertEqual(batch["labels"].shape, torch.Size((31, 107)))

        dataset = TextDataset(tokenizer, file_path=PATH_SAMPLE_TEXT, block_size=512, overwrite_cache=True)
        examples = [dataset[i] for i in range(len(dataset))]
        batch = data_collator(examples)
        self.assertIsInstance(batch, dict)
        self.assertEqual(batch["input_ids"].shape, torch.Size((2, 512)))
        self.assertEqual(batch["labels"].shape, torch.Size((2, 512)))


@require_torch
class TrainerIntegrationTest(unittest.TestCase):
    def test_trainer_eval_mrpc(self):
        MODEL_ID = "bert-base-cased-finetuned-mrpc"
        tokenizer = AutoTokenizer.from_pretrained(MODEL_ID)
        model = AutoModelForSequenceClassification.from_pretrained(MODEL_ID)
        data_args = GlueDataTrainingArguments(
            task_name="mrpc", data_dir="./tests/fixtures/tests_samples/MRPC", overwrite_cache=True
        )
        eval_dataset = GlueDataset(data_args, tokenizer=tokenizer, mode="dev")

        training_args = TrainingArguments(output_dir="./examples", no_cuda=True)
        trainer = Trainer(model=model, args=training_args, eval_dataset=eval_dataset)
        result = trainer.evaluate()
        self.assertLess(result["eval_loss"], 0.2)

    def test_trainer_eval_lm(self):
        MODEL_ID = "distilroberta-base"
        tokenizer = AutoTokenizer.from_pretrained(MODEL_ID)
        dataset = LineByLineTextDataset(
            tokenizer=tokenizer, file_path=PATH_SAMPLE_TEXT, block_size=tokenizer.max_len_single_sentence,
        )
        self.assertEqual(len(dataset), 31)
            shutil.rmtree(checkpoint)

    def evaluate(
        self, eval_dataset: Optional[Dataset] = None, prediction_loss_only: Optional[bool] = None,
    ) -> Dict[str, float]:
        """
        Run evaluation and return metrics.

        The calling script will be responsible for providing a method to compute metrics, as they are
        task-dependent.

        Args:
            eval_dataset: (Optional) Pass a dataset if you wish to override
            the one on the instance.
        Returns:
            A dict containing:
                - the eval loss
                - the potential metrics computed from the predictions
        """
        eval_dataloader = self.get_eval_dataloader(eval_dataset)

        output = self._prediction_loop(eval_dataloader, description="Evaluation")

        self._log(output.metrics)

        if self.args.tpu_metrics_debug:
            # tpu-comment: Logging debug metrics for PyTorch/XLA (compile, execute times, ops, etc.)
            xm.master_print(met.metrics_report())

        return output.metrics

    def predict(self, test_dataset: Dataset) -> PredictionOutput:
        """
        Run prediction and return predictions and potential metrics.

        Depending on the dataset and your use case, your test dataset may contain labels.
        In that case, this method will also return metrics, like in evaluate().
        """
        test_dataloader = self.get_test_dataloader(test_dataset)

        return self._prediction_loop(test_dataloader, description="Prediction")

    def _prediction_loop(
        self, dataloader: DataLoader, description: str, prediction_loss_only: Optional[bool] = None
    ) -> PredictionOutput:
        """
        Prediction/evaluation loop, shared by `evaluate()` and `predict()`.

        Works both with or without labels.
        """

        prediction_loss_only = prediction_loss_only if prediction_loss_only is not None else self.prediction_loss_only

        model = self.model
        # multi-gpu eval
        if self.args.n_gpu > 1:
            model = torch.nn.DataParallel(model)
        else:
            model = self.model
        # Note: in torch.distributed mode, there's no point in wrapping the model
        # inside a DistributedDataParallel as we'll be under `no_grad` anyways.

        batch_size = dataloader.batch_size
        logger.info("***** Running %s *****", description)
        logger.info("  Num examples = %d", self.num_examples(dataloader))
        logger.info("  Batch size = %d", batch_size)
        eval_losses: List[float] = []
        preds: torch.Tensor = None
        label_ids: torch.Tensor = None
        model.eval()

        if is_torch_tpu_available():
            dataloader = pl.ParallelLoader(dataloader, [self.args.device]).per_device_loader(self.args.device)

        for inputs in tqdm(dataloader, desc=description):
            has_labels = any(inputs.get(k) is not None for k in ["labels", "lm_labels", "masked_lm_labels"])

            for k, v in inputs.items():
                inputs[k] = v.to(self.args.device)

            with torch.no_grad():
                outputs = model(**inputs)
                if has_labels:
                    step_eval_loss, logits = outputs[:2]
                    eval_losses += [step_eval_loss.mean().item()]
                else:
                    logits = outputs[0]

            if not prediction_loss_only:
                if preds is None:
                    preds = logits.detach()
                else:
                    preds = torch.cat((preds, logits.detach()), dim=0)
                if inputs.get("labels") is not None:
                    if label_ids is None:
                        label_ids = inputs["labels"].detach()
                    else:
                        label_ids = torch.cat((label_ids, inputs["labels"].detach()), dim=0)

        if self.args.local_rank != -1:
            # In distributed mode, concatenate all results from all nodes:
            if preds is not None:
                preds = self.distributed_concat(preds, num_total_examples=self.num_examples(dataloader))
            if label_ids is not None:
                label_ids = self.distributed_concat(label_ids, num_total_examples=self.num_examples(dataloader))
        elif is_torch_tpu_available():
            # tpu-comment: Get all predictions and labels from all worker shards of eval dataset
            if preds is not None:
                preds = xm.mesh_reduce("eval_preds", preds, torch.cat)
            if label_ids is not None:
                label_ids = xm.mesh_reduce("eval_label_ids", label_ids, torch.cat)

        # Finally, turn the aggregated tensors into numpy arrays.
        if preds is not None:
            preds = preds.cpu().numpy()
        if label_ids is not None:
            label_ids = label_ids.cpu().numpy()

        if self.compute_metrics is not None and preds is not None and label_ids is not None:
            metrics = self.compute_metrics(EvalPrediction(predictions=preds, label_ids=label_ids))
        else:
            metrics = {}
        if len(eval_losses) > 0:
            metrics["eval_loss"] = np.mean(eval_losses)

        # Prefix all keys with eval_
        for key in list(metrics.keys()):
            if not key.startswith("eval_"):
                metrics[f"eval_{key}"] = metrics.pop(key)

        return PredictionOutput(predictions=preds, label_ids=label_ids, metrics=metrics)

    def distributed_concat(self, tensor: torch.Tensor, num_total_examples: int) -> torch.Tensor:
        assert self.args.local_rank != -1

        output_tensors = [tensor.clone() for _ in range(torch.distributed.get_world_size())]
commit 20fa82898495f516b221115fc3ef9ec8ebf50b1e
Author: [author removed]
Date:   Wed Jun 17 15:24:51 2020 -0400

    Make default_data_collator more flexible and deprecate old behavior (#5060)

    * Make default_data_collator more flexible

    * Accept tensors for all features

    * Document code

    * Refactor

    * Formatting

 tests/test_trainer.py | 21 +++++++++++++++++++++
 1 file changed, 21 insertions(+)

commit 1affde2f10c653e36601dd7a3e6a2525ae7ced57
Author: [author removed]
Date:   Mon Jun 15 11:58:33 2020 -0400

    Make DataCollator a callable (#5015)

    * Make DataCollator a callable

    * Update src/transformers/data/data_collator.py

    Co-authored-by: Julien Chaumond <[email removed]>

 tests/test_trainer.py | 18 +++++++++---------
 1 file changed, 9 insertions(+), 9 deletions(-)

commit 4dd5cf22073f86f559479945fcec568190267fb5
Author: [author removed]
Date:   Fri Jun 5 15:20:29 2020 -0400

    Fix argument label (#4792)

    * Fix argument label

    * Fix test

 tests/test_trainer.py | 4 ++--
 1 file changed, 2 insertions(+), 2 deletions(-)

~~~

#### 5. bash

~~~
sed -n 170,300p src/transformers/trainer_tf.py; sed -n 60,125p examples/adversarial/run_hans.py; grep -n "label" examples/adversarial/utils_hans.py examples/multiple-choice/utils_multiple_choice.py; sed -n 150,220p examples/text-classification/run_glue.py; ls tests/fixtures/tests_samples/*; grep -rn "\"labels\"\]\|'labels'\]" src/transformers/*.py src/transformers/data
~~~

**Result 5**

~~~
exit code 0, 0.2s

    def _prediction_loop(
        self, dataset: tf.data.Dataset, description: str, prediction_loss_only: Optional[bool] = None
    ) -> PredictionOutput:
        """
        Prediction/evaluation loop, shared by `evaluate()` and `predict()`.

        Works both with or without labels.
        """

        prediction_loss_only = prediction_loss_only if prediction_loss_only is not None else self.prediction_loss_only

        logger.info("***** Running %s *****", description)
        logger.info("  Batch size = %d", self.args.eval_batch_size)

        label_ids: np.ndarray = None
        preds: np.ndarray = None

        step: int = 1

        for features, labels in dataset:
            step = tf.convert_to_tensor(step, dtype=tf.int64)
            loss, logits = self._evaluate_steps(features, labels)
            loss = tf.reduce_mean(loss)

            if not prediction_loss_only:
                if isinstance(logits, tuple):
                    logits = logits[0]

                if isinstance(labels, tuple):
                    labels = labels[0]

                if self.args.n_gpu > 1:
                    for val in logits.values:
                        if preds is None:
                            preds = val.numpy()
                        else:
                            preds = np.append(preds, val.numpy(), axis=0)

                    for val in labels.values:
                        if label_ids is None:
                            label_ids = val.numpy()
                        else:
                            label_ids = np.append(label_ids, val.numpy(), axis=0)
                else:
                    if preds is None:
                        preds = logits.numpy()
                    else:
                        preds = np.append(preds, logits.numpy(), axis=0)

                    if label_ids is None:
                        label_ids = labels.numpy()
                    else:
                        label_ids = np.append(label_ids, labels.numpy(), axis=0)

            step += 1

        if self.compute_metrics is not None and preds is not None and label_ids is not None:
            metrics = self.compute_metrics(EvalPrediction(predictions=preds, label_ids=label_ids))
        else:
            metrics = {}

        metrics["eval_loss"] = loss.numpy()

        for key in list(metrics.keys()):
            if not key.startswith("eval_"):
                metrics[f"eval_{key}"] = metrics.pop(key)

        return PredictionOutput(predictions=preds, label_ids=label_ids, metrics=metrics)

    def _log(self, logs: Dict[str, float]) -> None:
        if self.tb_writer:
            with self.tb_writer.as_default():
                for k, v in logs.items():
                    tf.summary.scalar(k, v, step=self.global_step)
            self.tb_writer.flush()
        if is_wandb_available():
            wandb.log(logs, step=self.global_step)
        output = {**logs, **{"step": self.global_step}}
        logger.info(output)

    def evaluate(
        self, eval_dataset: Optional[tf.data.Dataset] = None, prediction_loss_only: Optional[bool] = None
    ) -> Dict[str, float]:
        """
        Prediction/evaluation loop, shared by `evaluate()` and `predict()`.
        """
        eval_ds = self.get_eval_tfdataset(eval_dataset)

        output = self._prediction_loop(eval_ds, description="Evaluation")

        logs = {**output.metrics}
        logs["epoch"] = self.epoch_logging
        self._log(logs)

        return output.metrics

    def train(self) -> None:
        """
        Train method to train the model.
        """
        train_ds = self.get_train_tfdataset()

        if self.args.debug:
            tf.summary.trace_on(graph=True, profiler=True)

        self.gradient_accumulator.reset()

        with self.args.strategy.scope():
            optimizer, lr_scheduler = self.get_optimizers()
            iterations = optimizer.iterations
            folder = os.path.join(self.args.output_dir, PREFIX_CHECKPOINT_DIR)
            ckpt = tf.train.Checkpoint(optimizer=optimizer, model=self.model)
            self.model.ckpt_manager = tf.train.CheckpointManager(ckpt, folder, max_to_keep=self.args.save_total_limit)

            if self.model.ckpt_manager.latest_checkpoint:
                logger.info(
                    "Checkpoint file %s found and restoring from checkpoint", self.model.ckpt_manager.latest_checkpoint
                )

                ckpt.restore(self.model.ckpt_manager.latest_checkpoint).expect_partial()

        if iterations.numpy() > 0:
            logger.info("Start the training from the last checkpoint")
            start_epoch = (iterations.numpy() // self.train_steps) + 1
        else:
            start_epoch = 1

        tf.summary.experimental.set_step(iterations)

        epochs = 1 if self.args.max_steps > 0 else self.args.num_train_epochs


@dataclass
class DataTrainingArguments:
    """
    Arguments pertaining to what data we are going to input our model for training and eval.
    """

    task_name: str = field(
        metadata={"help": "The name of the task to train selected in the list: " + ", ".join(hans_processors.keys())}
    )
    data_dir: str = field(
        metadata={"help": "The input data dir. Should contain the .tsv files (or other data files) for the task."}
    )
    max_seq_length: int = field(
        default=128,
        metadata={
            "help": "The maximum total input sequence length after tokenization. Sequences longer "
            "than this will be truncated, sequences shorter will be padded."
        },
    )
    overwrite_cache: bool = field(
        default=False, metadata={"help": "Overwrite the cached training and evaluation sets"}
    )


def hans_data_collator(features: List[InputFeatures]) -> Dict[str, torch.Tensor]:
    """
    Data collator that removes the "pairID" key if present.
    """
    batch = default_data_collator(features)
    _ = batch.pop("pairID", None)
    return batch


def main():
    # See all possible arguments in src/transformers/training_args.py
    # or by passing the --help flag to this script.
    # We now keep distinct sets of args, for a cleaner separation of concerns.

    parser = HfArgumentParser((ModelArguments, DataTrainingArguments, TrainingArguments))
    model_args, data_args, training_args = parser.parse_args_into_dataclasses()

    if (
        os.path.exists(training_args.output_dir)
        and os.listdir(training_args.output_dir)
        and training_args.do_train
        and not training_args.overwrite_output_dir
    ):
        raise ValueError(
            f"Output directory ({training_args.output_dir}) already exists and is not empty. Use --overwrite_output_dir to overcome."
        )

    # Setup logging
    logging.basicConfig(
        format="%(asctime)s - %(levelname)s - %(name)s -   %(message)s",
        datefmt="%m/%d/%Y %H:%M:%S",
        level=logging.INFO if training_args.local_rank in [-1, 0] else logging.WARN,
    )
    logger.warning(
        "Process rank: %s, device: %s, n_gpu: %s, distributed training: %s, 16-bits training: %s",
        training_args.local_rank,
        training_args.device,
        training_args.n_gpu,
        bool(training_args.local_rank != -1),
        training_args.fp16,
examples/adversarial/utils_hans.py:42:        label: (Optional) string. The label of the example. This should be
examples/adversarial/utils_hans.py:50:    label: Optional[str] = None
examples/adversarial/utils_hans.py:67:        label: (Optional) Label corresponding to the input. Int for classification problems,
examples/adversarial/utils_hans.py:75:    label: Optional[Union[int, float]] = None
examples/adversarial/utils_hans.py:119:                    label_list = processor.get_labels()
examples/adversarial/utils_hans.py:126:                    self.features = hans_convert_examples_to_features(examples, label_list, max_seq_length, tokenizer)
examples/adversarial/utils_hans.py:158:            label_list = processor.get_labels()
examples/adversarial/utils_hans.py:161:            self.features = hans_convert_examples_to_features(examples, label_list, max_seq_length, tokenizer)
examples/adversarial/utils_hans.py:175:                        ex.label,
examples/adversarial/utils_hans.py:221:    def get_labels(self):
examples/adversarial/utils_hans.py:235:            label = line[-1]
examples/adversarial/utils_hans.py:236:            examples.append(InputExample(guid=guid, text_a=text_a, text_b=text_b, label=label, pairID=pairID))
examples/adversarial/utils_hans.py:241:    examples: List[InputExample], label_list: List[str], max_length: int, tokenizer: PreTrainedTokenizer,
examples/adversarial/utils_hans.py:250:        label_list: List of labels. Can be obtained from the processor using the ``processor.get_labels()`` method.
examples/adversarial/utils_hans.py:258:    label_map = {label: i for i, label in enumerate(label_list)}
examples/adversarial/utils_hans.py:274:        label = label_map[example.label] if example.label in label_map else 0
examples/adversarial/utils_hans.py:278:        features.append(InputFeatures(**inputs, label=label, pairID=pairID))
examples/adversarial/utils_hans.py:288:hans_tasks_num_labels = {
examples/multiple-choice/utils_multiple_choice.py:47:        label: (Optional) string. The label of the example. This should be
examples/multiple-choice/utils_multiple_choice.py:55:    label: Optional[str]
examples/multiple-choice/utils_multiple_choice.py:69:    label: Optional[int]
examples/multiple-choice/utils_multiple_choice.py:116:                    label_list = processor.get_labels()
examples/multiple-choice/utils_multiple_choice.py:124:                    self.features = convert_examples_to_features(examples, label_list, max_seq_length, tokenizer,)
examples/multiple-choice/utils_multiple_choice.py:158:            label_list = processor.get_labels()
examples/multiple-choice/utils_multiple_choice.py:167:            self.features = convert_examples_to_features(examples, label_list, max_seq_length, tokenizer,)
examples/multiple-choice/utils_multiple_choice.py:181:                        ex.label,
examples/multiple-choice/utils_multiple_choice.py:231:    def get_labels(self):
examples/multiple-choice/utils_multiple_choice.py:232:        """Gets the list of labels for this data set."""
examples/multiple-choice/utils_multiple_choice.py:266:    def get_labels(self):
examples/multiple-choice/utils_multiple_choice.py:297:                        label=truth,
examples/multiple-choice/utils_multiple_choice.py:322:    def get_labels(self):
examples/multiple-choice/utils_multiple_choice.py:341:                label=line[7],
examples/multiple-choice/utils_multiple_choice.py:366:            "For swag testing, the input file does not contain a label column. It can not be tested in current code"
examples/multiple-choice/utils_multiple_choice.py:371:    def get_labels(self):
examples/multiple-choice/utils_multiple_choice.py:381:        if type == "train" and lines[0][-1] != "label":
examples/multiple-choice/utils_multiple_choice.py:382:            raise ValueError("For training, the input file must contain a label column.")
examples/multiple-choice/utils_multiple_choice.py:392:                label=line[11],
examples/multiple-choice/utils_multiple_choice.py:417:    def get_labels(self):
examples/multiple-choice/utils_multiple_choice.py:429:        # There are two types of labels. They should be normalized
examples/multiple-choice/utils_multiple_choice.py:475:                        label=truth,
examples/multiple-choice/utils_multiple_choice.py:481:            assert examples[0].label is not None
examples/multiple-choice/utils_multiple_choice.py:492:    examples: List[InputExample], label_list: List[str], max_length: int, tokenizer: PreTrainedTokenizer,
examples/multiple-choice/utils_multiple_choice.py:498:    label_map = {label: i for i, label in enumerate(label_list)}
examples/multiple-choice/utils_multiple_choice.py:530:        label = label_map[example.label]
examples/multiple-choice/utils_multiple_choice.py:546:                label=label,

    def build_compute_metrics_fn(task_name: str) -> Callable[[EvalPrediction], Dict]:
        def compute_metrics_fn(p: EvalPrediction):
            if output_mode == "classification":
                preds = np.argmax(p.predictions, axis=1)
            elif output_mode == "regression":
                preds = np.squeeze(p.predictions)
            return glue_compute_metrics(task_name, preds, p.label_ids)

        return compute_metrics_fn

    # Initialize our Trainer
    trainer = Trainer(
        model=model,
        args=training_args,
        train_dataset=train_dataset,
        eval_dataset=eval_dataset,
        compute_metrics=build_compute_metrics_fn(data_args.task_name),
    )

    # Training
    if training_args.do_train:
        trainer.train(
            model_path=model_args.model_name_or_path if os.path.isdir(model_args.model_name_or_path) else None
        )
        trainer.save_model()
        # For convenience, we also re-save the tokenizer to the same directory,
        # so that you can share your model easily on huggingface.co/models =)
        if trainer.is_world_master():
            tokenizer.save_pretrained(training_args.output_dir)

    # Evaluation
    eval_results = {}
    if training_args.do_eval:
        logger.info("*** Evaluate ***")

        # Loop to handle MNLI double evaluation (matched, mis-matched)
        eval_datasets = [eval_dataset]
        if data_args.task_name == "mnli":
            mnli_mm_data_args = dataclasses.replace(data_args, task_name="mnli-mm")
            eval_datasets.append(
                GlueDataset(mnli_mm_data_args, tokenizer=tokenizer, mode="dev", cache_dir=model_args.cache_dir)
            )

        for eval_dataset in eval_datasets:
            trainer.compute_metrics = build_compute_metrics_fn(eval_dataset.args.task_name)
            eval_result = trainer.evaluate(eval_dataset=eval_dataset)

            output_eval_file = os.path.join(
                training_args.output_dir, f"eval_results_{eval_dataset.args.task_name}.txt"
            )
            if trainer.is_world_master():
                with open(output_eval_file, "w") as writer:
                    logger.info("***** Eval results {} *****".format(eval_dataset.args.task_name))
                    for key, value in eval_result.items():
                        logger.info("  %s = %s", key, value)
                        writer.write("%s = %s\n" % (key, value))

            eval_results.update(eval_result)

    if training_args.do_predict:
        logging.info("*** Test ***")
        test_datasets = [test_dataset]
        if data_args.task_name == "mnli":
            mnli_mm_data_args = dataclasses.replace(data_args, task_name="mnli-mm")
            test_datasets.append(
                GlueDataset(mnli_mm_data_args, tokenizer=tokenizer, mode="test", cache_dir=model_args.cache_dir)
            )

        for test_dataset in test_datasets:
            predictions = trainer.predict(test_dataset=test_dataset).predictions
tests/fixtures/tests_samples/GermEval:
dev.txt
labels.txt
train.txt

tests/fixtures/tests_samples/MRPC:
dev.tsv
train.tsv

tests/fixtures/tests_samples/SQUAD:
dev-v2.0.json
train-v2.0.json

tests/fixtures/tests_samples/STS-B:
dev.tsv
train.tsv
src/transformers/trainer.py:785:                        label_ids = inputs["labels"].detach()
src/transformers/trainer.py:787:                        label_ids = torch.cat((label_ids, inputs["labels"].detach()), dim=0)
src/transformers/data/data_collator.py:47:        batch["labels"] = torch.tensor([f["label"] for f in features], dtype=dtype)
src/transformers/data/data_collator.py:50:            batch["labels"] = torch.stack([f["label_ids"] for f in features])
src/transformers/data/data_collator.py:53:            batch["labels"] = torch.tensor([f["label_ids"] for f in features], dtype=dtype)

~~~

**Assistant**

~~~
The prediction loop already handles batches without labels, so the bug is in the collator. I'll check that the GLUE processors produce `None` labels for test splits, and write the tests first.
~~~

#### 6. bash

~~~
grep -n "class .*Processor\|label = \|label=\|set_type ==" src/transformers/data/processors/glue.py
~~~

**Result 6**

~~~
exit code 0, 0.1s
148:        feature = InputFeatures(**inputs, label=labels[i])
164:class MrpcProcessor(DataProcessor):
202:            label = None if set_type == "test" else line[0]
203:            examples.append(InputExample(guid=guid, text_a=text_a, text_b=text_b, label=label))
207:class MnliProcessor(DataProcessor):
244:            label = None if set_type.startswith("test") else line[-1]
245:            examples.append(InputExample(guid=guid, text_a=text_a, text_b=text_b, label=label))
249:class MnliMismatchedProcessor(MnliProcessor):
261:class ColaProcessor(DataProcessor):
291:        test_mode = set_type == "test"
299:            label = None if test_mode else line[1]
300:            examples.append(InputExample(guid=guid, text_a=text_a, text_b=None, label=label))
304:class Sst2Processor(DataProcessor):
335:        text_index = 1 if set_type == "test" else 0
341:            label = None if set_type == "test" else line[1]
342:            examples.append(InputExample(guid=guid, text_a=text_a, text_b=None, label=label))
346:class StsbProcessor(DataProcessor):
383:            label = None if set_type == "test" else line[-1]
384:            examples.append(InputExample(guid=guid, text_a=text_a, text_b=text_b, label=label))
388:class QqpProcessor(DataProcessor):
418:        test_mode = set_type == "test"
429:                label = None if test_mode else line[5]
432:            examples.append(InputExample(guid=guid, text_a=text_a, text_b=text_b, label=label))
436:class QnliProcessor(DataProcessor):
473:            label = None if set_type == "test" else line[-1]
474:            examples.append(InputExample(guid=guid, text_a=text_a, text_b=text_b, label=label))
478:class RteProcessor(DataProcessor):
515:            label = None if set_type == "test" else line[-1]
516:            examples.append(InputExample(guid=guid, text_a=text_a, text_b=text_b, label=label))
520:class WnliProcessor(DataProcessor):
557:            label = None if set_type == "test" else line[-1]
558:            examples.append(InputExample(guid=guid, text_a=text_a, text_b=text_b, label=label))

~~~

#### 7. edit

~~~
{
 "path": "tests/test_trainer.py",
 "old": "        self.assertEqual(batch[\"inputs\"].shape, torch.Size([8, 10]))\n\n    def test_default_classification(self):",
 "new": "        self.assertEqual(batch[\"inputs\"].shape, torch.Size([8, 10]))\n\n    def test_default_with_no_labels(self):\n        for key in [\"label\", \"label_ids\", \"labels\"]:\n            with self.subTest(key=key):\n                features = [{key: None, \"inputs\": [0, 1, 2, 3, 4, 5]} for i in range(8)]\n                batch = default_data_collator(features)\n                self.assertEqual(set(batch.keys()), {\"inputs\"})\n                self.assertEqual(batch[\"inputs\"].shape, torch.Size([8, 6]))\n\n        # An empty `label` does not hide `label_ids`\n        features = [{\"label\": None, \"label_ids\": [0, 1, 2], \"inputs\": [0, 1, 2, 3, 4, 5]} for i in range(8)]\n        batch = default_data_collator(features)\n        self.assertTrue(batch[\"labels\"].equal(torch.tensor([[0, 1, 2]] * 8)))\n\n        # Objects such as the features of a GLUE test set\n        features = [InputFeatures(input_ids=[0, 1, 2], attention_mask=[1, 1, 1]) for i in range(8)]\n        batch = default_data_collator(features)\n        self.assertEqual(set(batch.keys()), {\"input_ids\", \"attention_mask\"})\n\n    def test_default_with_falsy_labels(self):\n        # 0 is a label like any other\n        for label, dtype in [(0, torch.long), (0.0, torch.float)]:\n            batch = default_data_collator([{\"label\": label, \"inputs\": [0, 1, 2]} for i in range(8)])\n            self.assertTrue(batch[\"labels\"].equal(torch.zeros(8, dtype=dtype)))\n\n    def test_default_classification(self):"
}
~~~

**Result 7**

~~~
Edited tests/test_trainer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "tests/test_trainer.py",
 "old": "        GlueDataTrainingArguments,\n        TextDataset,\n    )",
 "new": "        GlueDataTrainingArguments,\n        InputFeatures,\n        TextDataset,\n    )"
}
~~~

**Result 8**

~~~
Edited tests/test_trainer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "tests/test_trainer.py",
 "old": "@require_torch\nclass TrainerIntegrationTest(unittest.TestCase):\n",
 "new": "@require_torch\nclass TrainerIntegrationTest(unittest.TestCase):\n    def test_trainer_predict_without_labels(self):\n        config = DistilBertConfig(vocab_size=10, dim=8, n_layers=1, n_heads=2, hidden_dim=8)\n        model = AutoModelForSequenceClassification.from_config(config)\n        test_dataset = [InputFeatures(input_ids=[0, 1, 2], attention_mask=[1, 1, 1]) for i in range(10)]\n\n        training_args = TrainingArguments(output_dir=\"./examples\", no_cuda=True)\n        trainer = Trainer(model=model, args=training_args)\n        output = trainer.predict(test_dataset)\n        self.assertEqual(output.predictions.shape, (10, 2))\n        self.assertIsNone(output.label_ids)\n        self.assertEqual(output.metrics, {})\n\n"
}
~~~

**Result 9**

~~~
Edited tests/test_trainer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "tests/test_trainer.py",
 "old": "        DataCollatorForLanguageModeling,\n        GlueDataset,",
 "new": "        DataCollatorForLanguageModeling,\n        DistilBertConfig,\n        GlueDataset,"
}
~~~

**Result 10**

~~~
Edited tests/test_trainer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. bash

~~~
python -c 'import transformers; print(transformers.__file__)'; python -m pytest tests/test_trainer.py -q 2>&1 | grep -v Warning | tail -40
~~~

**Result 11**

~~~
exit code 0, 15.0s
2026-12-23 06:09:44.429168: I tensorflow/tsl/cuda/cudart_stub.cc:28] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 06:09:45.106670: I tensorflow/core/platform/cpu_feature_guard.cc:182] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
2026-12-23 06:09:46.230831: W tensorflow/compiler/tf2tensorrt/utils/py_utils.cc:38] TF-TRT Warning: Could not find TensorRT
/testbed/src/transformers/__init__.py
        - Performs special handling for potential keys named:
            - `label`: handles a single value (int or float) per object
            - `label_ids`: handles a list of values per object
        - does not do any additional preprocessing

        i.e., Property names of the input object will be used as corresponding inputs to the model.
        See glue and ner for example of how it's useful.
        """

        # In this function we'll make the assumption that all `features` in the batch
        # have the same attributes.
        # So we will look at the first element as a proxy for what attributes exist
        # on the whole batch.
        if not isinstance(features[0], dict):
            features = [vars(f) for f in features]

        first = features[0]
        batch = {}

        # Special handling for labels.
        # Ensure that tensor is created with the correct type
        # (it should be automatically the case, but let's make sure of it.)
        if "label" in first:
            dtype = torch.long if type(first["label"]) is int else torch.float
>           batch["labels"] = torch.tensor([f["label"] for f in features], dtype=dtype)
E           TypeError: must be real number, not NoneType

src/transformers/data/data_collator.py:47: TypeError
----------------------------- Captured stderr call -----------------------------

Prediction:   0%|          | 0/2 [00:00<?, ?it/s]
Prediction:   0%|          | 0/2 [00:00<?, ?it/s]
=========================== short test summary info ============================
FAILED tests/test_trainer.py::DataCollatorIntegrationTest::test_default_classification
FAILED tests/test_trainer.py::DataCollatorIntegrationTest::test_default_regression
FAILED tests/test_trainer.py::DataCollatorIntegrationTest::test_default_with_no_labels
FAILED tests/test_trainer.py::DataCollatorIntegrationTest::test_lm_tokenizer_with_padding
FAILED tests/test_trainer.py::DataCollatorIntegrationTest::test_lm_tokenizer_without_padding
FAILED tests/test_trainer.py::TrainerIntegrationTest::test_trainer_eval_lm - ...
FAILED tests/test_trainer.py::TrainerIntegrationTest::test_trainer_eval_mrpc
FAILED tests/test_trainer.py::TrainerIntegrationTest::test_trainer_predict_without_labels
8 failed, 2 passed in 4.84s

~~~

**Assistant**

~~~
The two new no-label tests fail with the error from the issue. The other six failures look like tests that download models, which I'll confirm after the fix.
~~~

#### 12. edit

~~~
{
 "path": "src/transformers/data/data_collator.py",
 "old": "    # (it should be automatically the case, but let's make sure of it.)\n    if \"label\" in first:\n        dtype",
 "new": "    # (it should be automatically the case, but let's make sure of it.)\n    # Labels can be None (e.g. for a test set), in which case the batch has no labels.\n    if first.get(\"label\") is not None:\n        dtype"
}
~~~

**Result 12**

~~~
Edited src/transformers/data/data_collator.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "src/transformers/data/data_collator.py",
 "old": "    elif \"label_ids\" in first:",
 "new": "    elif first.get(\"label_ids\") is not None:"
}
~~~

**Result 13**

~~~
Edited src/transformers/data/data_collator.py (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "src/transformers/data/data_collator.py",
 "old": "        - `label_ids`: handles a list of values per object\n    - does not",
 "new": "        - `label_ids`: handles a list of values per object\n    - ignores keys whose value is None (e.g. the labels of a test set)\n    - does not"
}
~~~

**Result 14**

~~~
Edited src/transformers/data/data_collator.py (1 replacement(s)).
~~~

#### 15. bash

~~~
python -m pytest tests/test_trainer.py -q 2>&1 | grep -E "^E  |FAILED|passed" ; git diff src; flake8 src/transformers/data/data_collator.py tests/test_trainer.py; black --version && black --check --line-length 119 --target-version py35 src/transformers/data/data_collator.py tests/test_trainer.py
~~~

**Result 15**

~~~
exit code 127, 7.2s
E           OSError: Model name 'bert-base-cased-finetuned-mrpc' was not found in tokenizers model name list (bert-base-uncased, bert-large-uncased, bert-base-cased, bert-large-cased, bert-base-multilingual-uncased, bert-base-multilingual-cased, bert-base-chinese, bert-base-german-cased, bert-large-uncased-whole-word-masking, bert-large-cased-whole-word-masking, bert-large-uncased-whole-word-masking-finetuned-squad, bert-large-cased-whole-word-masking-finetuned-squad, bert-base-cased-finetuned-mrpc, bert-base-german-dbmdz-cased, bert-base-german-dbmdz-uncased, TurkuNLP/bert-base-finnish-cased-v1, TurkuNLP/bert-base-finnish-uncased-v1, wietsedv/bert-base-dutch-cased). We assumed 'bert-base-cased-finetuned-mrpc' was a path, a model identifier, or url to a directory containing vocabulary files named ['vocab.txt'] but couldn't find such vocabulary files at this path or url.
E               OSError
E           OSError: Can't load config for 'distilroberta-base'. Make sure that:
E
E           - 'distilroberta-base' is a correct model identifier listed on 'https://huggingface.co/models'
E
E           - or 'distilroberta-base' is the correct path to a directory containing a config.json file
E               OSError
E           OSError: Can't load config for 'distilroberta-base'. Make sure that:
E
E           - 'distilroberta-base' is a correct model identifier listed on 'https://huggingface.co/models'
E
E           - or 'distilroberta-base' is the correct path to a directory containing a config.json file
E               OSError
E           OSError: Can't load config for 'gpt2'. Make sure that:
E
E           - 'gpt2' is a correct model identifier listed on 'https://huggingface.co/models'
E
E           - or 'gpt2' is the correct path to a directory containing a config.json file
E               OSError
E           OSError: Can't load config for 'distilroberta-base'. Make sure that:
E
E           - 'distilroberta-base' is a correct model identifier listed on 'https://huggingface.co/models'
E
E           - or 'distilroberta-base' is the correct path to a directory containing a config.json file
E           OSError: Model name 'bert-base-cased-finetuned-mrpc' was not found in tokenizers model name list (bert-base-uncased, bert-large-uncased, bert-base-cased, bert-large-cased, bert-base-multilingual-uncased, bert-base-multilingual-cased, bert-base-chinese, bert-base-german-cased, bert-large-uncased-whole-word-masking, bert-large-cased-whole-word-masking, bert-large-uncased-whole-word-masking-finetuned-squad, bert-large-cased-whole-word-masking-finetuned-squad, bert-base-cased-finetuned-mrpc, bert-base-german-dbmdz-cased, bert-base-german-dbmdz-uncased, TurkuNLP/bert-base-finnish-cased-v1, TurkuNLP/bert-base-finnish-uncased-v1, wietsedv/bert-base-dutch-cased). We assumed 'bert-base-cased-finetuned-mrpc' was a path, a model identifier, or url to a directory containing vocabulary files named ['vocab.txt'] but couldn't find such vocabulary files at this path or url.
FAILED tests/test_trainer.py::DataCollatorIntegrationTest::test_default_classification
FAILED tests/test_trainer.py::DataCollatorIntegrationTest::test_default_regression
FAILED tests/test_trainer.py::DataCollatorIntegrationTest::test_lm_tokenizer_with_padding
FAILED tests/test_trainer.py::DataCollatorIntegrationTest::test_lm_tokenizer_without_padding
FAILED tests/test_trainer.py::TrainerIntegrationTest::test_trainer_eval_lm - ...
FAILED tests/test_trainer.py::TrainerIntegrationTest::test_trainer_eval_mrpc
6 failed, 4 passed in 6.12s
diff --git a/src/transformers/data/data_collator.py b/src/transformers/data/data_collator.py
index 5e014d33..3c93f4f5 100644
--- a/src/transformers/data/data_collator.py
+++ b/src/transformers/data/data_collator.py
@@ -23,6 +23,7 @@ def default_data_collator(features: List[InputDataClass]) -> Dict[str, torch.Ten
     - Performs special handling for potential keys named:
         - `label`: handles a single value (int or float) per object
         - `label_ids`: handles a list of values per object
+    - ignores keys whose value is None (e.g. the labels of a test set)
     - does not do any additional preprocessing

     i.e., Property names of the input object will be used as corresponding inputs to the model.
@@ -42,10 +43,11 @@ def default_data_collator(features: List[InputDataClass]) -> Dict[str, torch.Ten
     # Special handling for labels.
     # Ensure that tensor is created with the correct type
     # (it should be automatically the case, but let's make sure of it.)
-    if "label" in first:
+    # Labels can be None (e.g. for a test set), in which case the batch has no labels.
+    if first.get("label") is not None:
         dtype = torch.long if type(first["label"]) is int else torch.float
         batch["labels"] = torch.tensor([f["label"] for f in features], dtype=dtype)
-    elif "label_ids" in first:
+    elif first.get("label_ids") is not None:
         if isinstance(first["label_ids"], torch.Tensor):
             batch["labels"] = torch.stack([f["label_ids"] for f in features])
         else:
/usr/bin/bash: line 1: flake8: command not found
/usr/bin/bash: line 1: black: command not found

~~~

**Assistant**

~~~
Predicting on the GLUE test sets no longer crashes: when examples have no labels, the batch is now built without a `labels` entry.

**Cause:** every GLUE processor sets `label=None` for test examples. `default_data_collator` only checked that the `label` field existed, so it tried to turn a list of `None` values into a tensor.

**Fix** (`src/transformers/data/data_collator.py`): `label` and `label_ids` are now used only when they are not `None`, which is how the function already treated every other field. A label of `0` or `0.0` still counts as a label. `Trainer.predict` already handled batches without labels, so it needed no change; it returns predictions with `label_ids=None` and no metrics.

**Tests:** I added three tests to `tests/test_trainer.py`, and all pass:
- **Missing labels:** `None` for `label`, `label_ids` and `labels`, plus unlabelled `InputFeatures` objects like those in a GLUE test set.
- **Zero labels:** `0` and `0.0` are kept.
- **Full prediction run:** `Trainer.predict` on unlabelled data with a tiny DistilBERT. This and the missing-labels test failed with the issue's `TypeError` before the fix.

Six existing tests in that file can't run here because they need to download pretrained models and there is no network. They failed before the fix too, so run them on a machine with network access. `flake8` and `black` aren't installed here, so I haven't checked style.

The collator still looks only at the first example in a batch to decide whether labels exist, so a batch mixing labelled and unlabelled examples isn't supported.
~~~

Session completed.
