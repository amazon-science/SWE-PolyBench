# huggingface__transformers-7075

Local evaluation result: resolved.

Submitted patch SHA-256: `13bd24ff21ccfe1e72a9be90a5e15fa2800de40af25e8aeea5b5700d5130fcfc`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; cat src/transformers/benchmark/benchmark_args_utils.py src/transformers/benchmark/benchmark_args.py src/transformers/benchmark/benchmark_args_tf.py; grep -rnE "no_(inference|cuda|tpu|speed|memory|env_print|multi_process|multiprocess)|benchmark" --include=* -rIl . --exclude-dir=.git | head -80
~~~

**Result 1**

~~~
exit code 0, 0.3s
28cf8730 [testing] skip decorators: docs, tests, bugs (#7334)
df536438 [code quality] fix confused flake8 (#7309)
78387cc6 [s2s] only save metrics.json from rank zero (#7331)
# coding=utf-8
# Copyright 2018 The HuggingFace Inc. team.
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

import dataclasses
import json
from dataclasses import dataclass, field
from time import time
from typing import List

from ..utils import logging


logger = logging.get_logger(__name__)


def list_field(default=None, metadata=None):
    return field(default_factory=lambda: default, metadata=metadata)


@dataclass
class BenchmarkArguments:
    """
    BenchMarkArguments are arguments we use in our benchmark scripts
    **which relate to the training loop itself**.

    Using `HfArgumentParser` we can turn this class
    into argparse arguments to be able to specify them on
    the command line.
    """

    models: List[str] = list_field(
        default=[],
        metadata={
            "help": "Model checkpoints to be provided to the AutoModel classes. Leave blank to benchmark the base version of all available models"
        },
    )

    batch_sizes: List[int] = list_field(
        default=[8], metadata={"help": "List of batch sizes for which memory and time performance will be evaluated"}
    )

    sequence_lengths: List[int] = list_field(
        default=[8, 32, 128, 512],
        metadata={"help": "List of sequence lengths for which memory and time performance will be evaluated"},
    )

    no_inference: bool = field(default=False, metadata={"help": "Don't benchmark inference of model"})
    no_cuda: bool = field(default=False, metadata={"help": "Whether to run on available cuda devices"})
    no_tpu: bool = field(default=False, metadata={"help": "Whether to run on available tpu devices"})
    fp16: bool = field(default=False, metadata={"help": "Use FP16 to accelerate inference."})
    training: bool = field(default=False, metadata={"help": "Benchmark training of model"})
    verbose: bool = field(default=False, metadata={"help": "Verbose memory tracing"})
    no_speed: bool = field(default=False, metadata={"help": "Don't perform speed measurements"})
    no_memory: bool = field(default=False, metadata={"help": "Don't perform memory measurements"})
    trace_memory_line_by_line: bool = field(default=False, metadata={"help": "Trace memory line by line"})
    save_to_csv: bool = field(default=False, metadata={"help": "Save result to a CSV file"})
    log_print: bool = field(default=False, metadata={"help": "Save all print statements in a log file"})
    no_env_print: bool = field(default=False, metadata={"help": "Don't print environment information"})
    no_multi_process: bool = field(
        default=False,
        metadata={
            "help": "Don't use multiprocessing for memory and speed measurement. It is highly recommended to use multiprocessing for accurate CPU and GPU memory measurements. This option should only be used for debugging / testing and on TPU."
        },
    )
    inference_time_csv_file: str = field(
        default=f"inference_time_{round(time())}.csv",
        metadata={"help": "CSV filename used if saving time results to csv."},
    )
    inference_memory_csv_file: str = field(
        default=f"inference_memory_{round(time())}.csv",
        metadata={"help": "CSV filename used if saving memory results to csv."},
    )
    train_time_csv_file: str = field(
        default=f"train_time_{round(time())}.csv",
        metadata={"help": "CSV filename used if saving time results to csv for training."},
    )
    train_memory_csv_file: str = field(
        default=f"train_memory_{round(time())}.csv",
        metadata={"help": "CSV filename used if saving memory results to csv for training."},
    )
    env_info_csv_file: str = field(
        default=f"env_info_{round(time())}.csv",
        metadata={"help": "CSV filename used if saving environment information."},
    )
    log_filename: str = field(
        default=f"log_{round(time())}.csv",
        metadata={"help": "Log filename used if print statements are saved in log."},
    )
    repeat: int = field(default=3, metadata={"help": "Times an experiment will be run."})
    only_pretrain_model: bool = field(
        default=False,
        metadata={
            "help": "Instead of loading the model as defined in `config.architectures` if exists, just load the pretrain model weights."
        },
    )

    def to_json_string(self):
        """
        Serializes this instance to a JSON string.
        """
        return json.dumps(dataclasses.asdict(self), indent=2)

    @property
    def model_names(self):
        assert (
            len(self.models) > 0
        ), "Please make sure you provide at least one model name / model identifier, *e.g.* `--models bert-base-cased` or `args.models = ['bert-base-cased']."
        return self.models

    @property
    def do_multi_processing(self):
        if self.no_multi_process:
            return False
        elif self.is_tpu:
            logger.info("Multiprocessing is currently not possible on TPU.")
            return False
        else:
            return True
# coding=utf-8
# Copyright 2018 The HuggingFace Inc. team.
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

from dataclasses import dataclass, field
from typing import Tuple

from ..file_utils import cached_property, is_torch_available, is_torch_tpu_available, torch_required
from ..utils import logging
from .benchmark_args_utils import BenchmarkArguments


if is_torch_available():
    import torch

if is_torch_tpu_available():
    import torch_xla.core.xla_model as xm


logger = logging.get_logger(__name__)


@dataclass
class PyTorchBenchmarkArguments(BenchmarkArguments):
    torchscript: bool = field(default=False, metadata={"help": "Trace the models using torchscript"})
    torch_xla_tpu_print_metrics: bool = field(default=False, metadata={"help": "Print Xla/PyTorch tpu metrics"})
    fp16_opt_level: str = field(
        default="O1",
        metadata={
            "help": (
                "For fp16: Apex AMP optimization level selected in ['O0', 'O1', 'O2', and 'O3']."
                "See details at https://nvidia.github.io/apex/amp.html"
            )
        },
    )

    @cached_property
    @torch_required
    def _setup_devices(self) -> Tuple["torch.device", int]:
        logger.info("PyTorch: setting up devices")
        if self.no_cuda:
            device = torch.device("cpu")
            n_gpu = 0
        elif is_torch_tpu_available():
            device = xm.xla_device()
            n_gpu = 0
        else:
            device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
            n_gpu = torch.cuda.device_count()
        return device, n_gpu

    @property
    def is_tpu(self):
        return is_torch_tpu_available() and not self.no_tpu

    @property
    @torch_required
    def device_idx(self) -> int:
        # TODO(PVP): currently only single GPU is supported
        return torch.cuda.current_device()

    @property
    @torch_required
    def device(self) -> "torch.device":
        return self._setup_devices[0]

    @property
    @torch_required
    def n_gpu(self):
        return self._setup_devices[1]

    @property
    def is_gpu(self):
        return self.n_gpu > 0
# coding=utf-8
# Copyright 2018 The HuggingFace Inc. team.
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

from dataclasses import dataclass, field
from typing import Tuple

from ..file_utils import cached_property, is_tf_available, tf_required
from ..utils import logging
from .benchmark_args_utils import BenchmarkArguments


if is_tf_available():
    import tensorflow as tf


logger = logging.get_logger(__name__)


@dataclass
class TensorFlowBenchmarkArguments(BenchmarkArguments):
    tpu_name: str = field(
        default=None,
        metadata={"help": "Name of TPU"},
    )
    device_idx: int = field(
        default=0,
        metadata={"help": "CPU / GPU device index. Defaults to 0."},
    )
    eager_mode: bool = field(default=False, metadata={"help": "Benchmark models in eager model."})
    use_xla: bool = field(
        default=False,
        metadata={
            "help": "Benchmark models using XLA JIT compilation. Note that `eager_model` has to be set to `False`."
        },
    )

    @cached_property
    @tf_required
    def _setup_tpu(self) -> Tuple["tf.distribute.cluster_resolver.TPUClusterResolver"]:
        if not self.no_tpu:
            try:
                if self.tpu_name:
                    tpu = tf.distribute.cluster_resolver.TPUClusterResolver(self.tpu_name)
                else:
                    tpu = tf.distribute.cluster_resolver.TPUClusterResolver()
            except ValueError:
                tpu = None
        return tpu

    @cached_property
    @tf_required
    def _setup_strategy(self) -> Tuple["tf.distribute.Strategy", "tf.distribute.cluster_resolver.TPUClusterResolver"]:
        if self.is_tpu:
            tf.config.experimental_connect_to_cluster(self._setup_tpu)
            tf.tpu.experimental.initialize_tpu_system(self._setup_tpu)

            strategy = tf.distribute.experimental.TPUStrategy(self._setup_tpu)
        else:
            # currently no multi gpu is allowed
            if self.is_gpu:
                # TODO: Currently only single GPU is supported
                tf.config.experimental.set_visible_devices(self.gpu_list[self.device_idx], "GPU")
                strategy = tf.distribute.OneDeviceStrategy(device=f"/gpu:{self.device_idx}")
            else:
                tf.config.experimental.set_visible_devices([], "GPU")  # disable GPU
                strategy = tf.distribute.OneDeviceStrategy(device=f"/cpu:{self.device_idx}")

        return strategy

    @property
    @tf_required
    def is_tpu(self) -> bool:
        return self._setup_tpu is not None

    @property
    @tf_required
    def strategy(self) -> "tf.distribute.Strategy":
        return self._setup_strategy

    @property
    @tf_required
    def gpu_list(self):
        return tf.config.list_physical_devices("GPU")

    @property
    @tf_required
    def n_gpu(self) -> int:
        if not self.no_cuda:
            return len(self.gpu_list)
        return 0

    @property
    def is_gpu(self) -> bool:
        return self.n_gpu > 0
./src/transformers/tokenization_transfo_xl.py
./src/transformers/__init__.py
./src/transformers/modeling_mmbt.py
./src/transformers/training_args.py
./src/transformers/benchmark/benchmark.py
./src/transformers/benchmark/benchmark_args_tf.py
./src/transformers/benchmark/benchmark_tf.py
./src/transformers/benchmark/benchmark_utils.py
./src/transformers/benchmark/benchmark_args.py
./src/transformers/benchmark/benchmark_args_utils.py
./src/transformers/convert_marian_to_pytorch.py
./src/transformers/training_args_tf.py
./src/transformers.egg-info/SOURCES.txt
./.github/ISSUE_TEMPLATE/---new-benchmark.md
./.github/ISSUE_TEMPLATE/question-help.md
./templates/adding_a_new_example_script/run_xxx.py
./docs/source/serialization.rst
./docs/source/model_summary.rst
./docs/source/benchmarks.rst
./docs/source/model_doc/distilbert.rst
./docs/source/model_doc/mobilebert.rst
./docs/source/model_doc/t5.rst
./docs/source/model_doc/albert.rst
./docs/source/model_doc/bertgeneration.rst
./docs/source/model_doc/dpr.rst
./docs/source/model_doc/gpt.rst
./docs/source/model_doc/electra.rst
./docs/source/model_doc/xlmroberta.rst
./docs/source/main_classes/processors.rst
./docs/source/index.rst
./docs/source/_static/js/custom.js
./tests/test_benchmark.py
./tests/test_trainer.py
./tests/test_benchmark_tf.py
./notebooks/README.md
./notebooks/05-benchmark.ipynb
./notebooks/04-onnx-export.ipynb
./examples/distillation/README.md
./examples/distillation/run_squad_w_distillation.py
./examples/README.md
./examples/text-generation/run_generation.py
./examples/text-generation/pplm/run_pplm_discrim_train.py
./examples/text-generation/pplm/run_pplm.py
./examples/text-classification/README.md
./examples/text-classification/run_xnli.py
./examples/text-classification/run_pl_glue.py
./examples/seq2seq/README.md
./examples/seq2seq/bertabs/README.md
./examples/seq2seq/bertabs/run_summarization.py
./examples/bert-loses-patience/run_glue_with_pabee.py
./examples/bertology/run_bertology.py
./examples/benchmarking/README.md
./examples/benchmarking/run_benchmark_tf.py
./examples/benchmarking/run_benchmark.py
./examples/test_examples.py
./examples/deebert/run_glue_deebert.py
./examples/contrib/run_transfo_xl.py
./examples/contrib/mm-imdb/run_mmimdb.py
./examples/contrib/run_swag.py
./examples/movement-pruning/masked_run_squad.py
./examples/movement-pruning/README.md
./examples/movement-pruning/masked_run_glue.py
./examples/question-answering/run_squad.py
./model_cards/seiya/oubiobert-base-uncased/README.md
./model_cards/indobenchmark/indobert-base-p2/README.md
./model_cards/indobenchmark/indobert-lite-large-p1/README.md
./model_cards/indobenchmark/indobert-base-p1/README.md
./model_cards/indobenchmark/indobert-large-p1/README.md
./model_cards/indobenchmark/indobert-lite-base-p2/README.md
./model_cards/indobenchmark/indobert-lite-large-p2/README.md
./model_cards/indobenchmark/indobert-lite-base-p1/README.md
./model_cards/indobenchmark/indobert-large-p2/README.md
./model_cards/amberoad/bert-multilingual-passage-reranking-msmarco/README.md
./model_cards/lordtt13/emo-mobilebert/README.md
./model_cards/t5-large-README.md
./model_cards/microsoft/MiniLM-L12-H384-uncased/README.md
./model_cards/microsoft/Multilingual-MiniLM-L12-H384/README.md
./model_cards/mrm8488/t5-base-finetuned-break_data-question-retrieval/README.md
./model_cards/mrm8488/t5-base-finetuned-squadv2/README.md
./model_cards/mrm8488/t5-base-finetuned-emotion/README.md

~~~

#### 2. bash

~~~
cd /testbed; cat src/transformers/hf_argparser.py tests/test_hf_argparser.py; cat tests/test_benchmark.py; cat examples/benchmarking/run_benchmark*.py; ls examples/benchmarking; git log --oneline -8 -- src/transformers/benchmark
~~~

**Result 2**

~~~
exit code 0, 0.2s
import dataclasses
import json
import sys
from argparse import ArgumentParser
from enum import Enum
from pathlib import Path
from typing import Any, Iterable, List, NewType, Optional, Tuple, Union


DataClass = NewType("DataClass", Any)
DataClassType = NewType("DataClassType", Any)


class HfArgumentParser(ArgumentParser):
    """
    This subclass of `argparse.ArgumentParser` uses type hints on dataclasses
    to generate arguments.

    The class is designed to play well with the native argparse. In particular,
    you can add more (non-dataclass backed) arguments to the parser after initialization
    and you'll get the output back after parsing as an additional namespace.
    """

    dataclass_types: Iterable[DataClassType]

    def __init__(self, dataclass_types: Union[DataClassType, Iterable[DataClassType]], **kwargs):
        """
        Args:
            dataclass_types:
                Dataclass type, or list of dataclass types for which we will "fill" instances
                with the parsed args.
            kwargs:
                (Optional) Passed to `argparse.ArgumentParser()` in the regular way.
        """
        super().__init__(**kwargs)
        if dataclasses.is_dataclass(dataclass_types):
            dataclass_types = [dataclass_types]
        self.dataclass_types = dataclass_types
        for dtype in self.dataclass_types:
            self._add_dataclass_arguments(dtype)

    def _add_dataclass_arguments(self, dtype: DataClassType):
        for field in dataclasses.fields(dtype):
            field_name = f"--{field.name}"
            kwargs = field.metadata.copy()
            # field.metadata is not used at all by Data Classes,
            # it is provided as a third-party extension mechanism.
            if isinstance(field.type, str):
                raise ImportError(
                    "This implementation is not compatible with Postponed Evaluation of Annotations (PEP 563),"
                    "which can be opted in from Python 3.7 with `from __future__ import annotations`."
                    "We will add compatibility when Python 3.9 is released."
                )
            typestring = str(field.type)
            for prim_type in (int, float, str):
                for collection in (List,):
                    if typestring == f"typing.Union[{collection[prim_type]}, NoneType]":
                        field.type = collection[prim_type]
                if typestring == f"typing.Union[{prim_type.__name__}, NoneType]":
                    field.type = prim_type

            if isinstance(field.type, type) and issubclass(field.type, Enum):
                kwargs["choices"] = list(field.type)
                kwargs["type"] = field.type
                if field.default is not dataclasses.MISSING:
                    kwargs["default"] = field.default
            elif field.type is bool or field.type is Optional[bool]:
                kwargs["action"] = "store_false" if field.default is True else "store_true"
                if field.default is True:
                    field_name = f"--no-{field.name}"
                    kwargs["dest"] = field.name
            elif hasattr(field.type, "__origin__") and issubclass(field.type.__origin__, List):
                kwargs["nargs"] = "+"
                kwargs["type"] = field.type.__args__[0]
                assert all(
                    x == kwargs["type"] for x in field.type.__args__
                ), "{} cannot be a List of mixed types".format(field.name)
                if field.default_factory is not dataclasses.MISSING:
                    kwargs["default"] = field.default_factory()
            else:
                kwargs["type"] = field.type
                if field.default is not dataclasses.MISSING:
                    kwargs["default"] = field.default
                elif field.default_factory is not dataclasses.MISSING:
                    kwargs["default"] = field.default_factory()
                else:
                    kwargs["required"] = True
            self.add_argument(field_name, **kwargs)

    def parse_args_into_dataclasses(
        self, args=None, return_remaining_strings=False, look_for_args_file=True, args_filename=None
    ) -> Tuple[DataClass, ...]:
        """
        Parse command-line args into instances of the specified dataclass types.

        This relies on argparse's `ArgumentParser.parse_known_args`.
        See the doc at:
        docs.python.org/3.7/library/argparse.html#argparse.ArgumentParser.parse_args

        Args:
            args:
                List of strings to parse. The default is taken from sys.argv.
                (same as argparse.ArgumentParser)
            return_remaining_strings:
                If true, also return a list of remaining argument strings.
            look_for_args_file:
                If true, will look for a ".args" file with the same base name
                as the entry point script for this process, and will append its
                potential content to the command line args.
            args_filename:
                If not None, will uses this file instead of the ".args" file
                specified in the previous argument.

        Returns:
            Tuple consisting of:
                - the dataclass instances in the same order as they
                  were passed to the initializer.abspath
                - if applicable, an additional namespace for more
                  (non-dataclass backed) arguments added to the parser
                  after initialization.
                - The potential list of remaining argument strings.
                  (same as argparse.ArgumentParser.parse_known_args)
        """
        if args_filename or (look_for_args_file and len(sys.argv)):
            if args_filename:
                args_file = Path(args_filename)
            else:
                args_file = Path(sys.argv[0]).with_suffix(".args")

            if args_file.exists():
                fargs = args_file.read_text(
...[10709 characters omitted]...
ny-gpt2"
        benchmark_args = PyTorchBenchmarkArguments(
            models=[MODEL_ID],
            training=False,
            no_inference=False,
            fp16=True,
            sequence_lengths=[8],
            batch_sizes=[1],
            no_multi_process=True,
        )
        benchmark = PyTorchBenchmark(benchmark_args)
        results = benchmark.run()
        self.check_results_dict_not_empty(results.time_inference_result)
        self.check_results_dict_not_empty(results.memory_inference_result)

    def test_inference_no_model_no_architectures(self):
        MODEL_ID = "sshleifer/tiny-gpt2"
        config = AutoConfig.from_pretrained(MODEL_ID)
        # set architectures equal to `None`
        config.architectures = None
        benchmark_args = PyTorchBenchmarkArguments(
            models=[MODEL_ID],
            training=True,
            no_inference=False,
            sequence_lengths=[8],
            batch_sizes=[1],
            no_multi_process=True,
        )
        benchmark = PyTorchBenchmark(benchmark_args, configs=[config])
        results = benchmark.run()
        self.check_results_dict_not_empty(results.time_inference_result)
        self.check_results_dict_not_empty(results.memory_inference_result)

    def test_train_no_configs(self):
        MODEL_ID = "sshleifer/tiny-gpt2"
        benchmark_args = PyTorchBenchmarkArguments(
            models=[MODEL_ID],
            training=True,
            no_inference=True,
            sequence_lengths=[8],
            batch_sizes=[1],
            no_multi_process=True,
        )
        benchmark = PyTorchBenchmark(benchmark_args)
        results = benchmark.run()
        self.check_results_dict_not_empty(results.time_train_result)
        self.check_results_dict_not_empty(results.memory_train_result)

    @unittest.skipIf(torch_device == "cpu", "Can't do half precision")
    def test_train_no_configs_fp16(self):
        MODEL_ID = "sshleifer/tiny-gpt2"
        benchmark_args = PyTorchBenchmarkArguments(
            models=[MODEL_ID],
            training=True,
            no_inference=True,
            sequence_lengths=[8],
            batch_sizes=[1],
            fp16=True,
            no_multi_process=True,
        )
        benchmark = PyTorchBenchmark(benchmark_args)
        results = benchmark.run()
        self.check_results_dict_not_empty(results.time_train_result)
        self.check_results_dict_not_empty(results.memory_train_result)

    def test_inference_with_configs(self):
        MODEL_ID = "sshleifer/tiny-gpt2"
        config = AutoConfig.from_pretrained(MODEL_ID)
        benchmark_args = PyTorchBenchmarkArguments(
            models=[MODEL_ID],
            training=False,
            no_inference=False,
            sequence_lengths=[8],
            batch_sizes=[1],
            no_multi_process=True,
        )
        benchmark = PyTorchBenchmark(benchmark_args, configs=[config])
        results = benchmark.run()
        self.check_results_dict_not_empty(results.time_inference_result)
        self.check_results_dict_not_empty(results.memory_inference_result)

    def test_inference_encoder_decoder_with_configs(self):
        MODEL_ID = "sshleifer/tinier_bart"
        config = AutoConfig.from_pretrained(MODEL_ID)
        benchmark_args = PyTorchBenchmarkArguments(
            models=[MODEL_ID],
            training=False,
            no_inference=False,
            sequence_lengths=[8],
            batch_sizes=[1],
            no_multi_process=True,
        )
        benchmark = PyTorchBenchmark(benchmark_args, configs=[config])
        results = benchmark.run()
        self.check_results_dict_not_empty(results.time_inference_result)
        self.check_results_dict_not_empty(results.memory_inference_result)

    def test_train_with_configs(self):
        MODEL_ID = "sshleifer/tiny-gpt2"
        config = AutoConfig.from_pretrained(MODEL_ID)
        benchmark_args = PyTorchBenchmarkArguments(
            models=[MODEL_ID],
            training=True,
            no_inference=True,
            sequence_lengths=[8],
            batch_sizes=[1],
            no_multi_process=True,
        )
        benchmark = PyTorchBenchmark(benchmark_args, configs=[config])
        results = benchmark.run()
        self.check_results_dict_not_empty(results.time_train_result)
        self.check_results_dict_not_empty(results.memory_train_result)

    def test_train_encoder_decoder_with_configs(self):
        MODEL_ID = "sshleifer/tinier_bart"
        config = AutoConfig.from_pretrained(MODEL_ID)
        benchmark_args = PyTorchBenchmarkArguments(
            models=[MODEL_ID],
            training=True,
            no_inference=True,
            sequence_lengths=[8],
            batch_sizes=[1],
            no_multi_process=True,
        )
        benchmark = PyTorchBenchmark(benchmark_args, configs=[config])
        results = benchmark.run()
        self.check_results_dict_not_empty(results.time_train_result)
        self.check_results_dict_not_empty(results.memory_train_result)

    def test_save_csv_files(self):
        MODEL_ID = "sshleifer/tiny-gpt2"
        with tempfile.TemporaryDirectory() as tmp_dir:
            benchmark_args = PyTorchBenchmarkArguments(
                models=[MODEL_ID],
                training=True,
                no_inference=False,
                save_to_csv=True,
                sequence_lengths=[8],
                batch_sizes=[1],
                inference_time_csv_file=os.path.join(tmp_dir, "inf_time.csv"),
                train_memory_csv_file=os.path.join(tmp_dir, "train_mem.csv"),
                inference_memory_csv_file=os.path.join(tmp_dir, "inf_mem.csv"),
                train_time_csv_file=os.path.join(tmp_dir, "train_time.csv"),
                env_info_csv_file=os.path.join(tmp_dir, "env.csv"),
                no_multi_process=True,
            )
            benchmark = PyTorchBenchmark(benchmark_args)
            benchmark.run()
            self.assertTrue(Path(os.path.join(tmp_dir, "inf_time.csv")).exists())
            self.assertTrue(Path(os.path.join(tmp_dir, "train_time.csv")).exists())
            self.assertTrue(Path(os.path.join(tmp_dir, "inf_mem.csv")).exists())
            self.assertTrue(Path(os.path.join(tmp_dir, "train_mem.csv")).exists())
            self.assertTrue(Path(os.path.join(tmp_dir, "env.csv")).exists())

    def test_trace_memory(self):
        MODEL_ID = "sshleifer/tiny-gpt2"

        def _check_summary_is_not_empty(summary):
            self.assertTrue(hasattr(summary, "sequential"))
            self.assertTrue(hasattr(summary, "cumulative"))
            self.assertTrue(hasattr(summary, "current"))
            self.assertTrue(hasattr(summary, "total"))

        with tempfile.TemporaryDirectory() as tmp_dir:
            benchmark_args = PyTorchBenchmarkArguments(
                models=[MODEL_ID],
                training=True,
                no_inference=False,
                sequence_lengths=[8],
                batch_sizes=[1],
                log_filename=os.path.join(tmp_dir, "log.txt"),
                log_print=True,
                trace_memory_line_by_line=True,
                no_multi_process=True,
            )
            benchmark = PyTorchBenchmark(benchmark_args)
            result = benchmark.run()
            _check_summary_is_not_empty(result.inference_summary)
            _check_summary_is_not_empty(result.train_summary)
            self.assertTrue(Path(os.path.join(tmp_dir, "log.txt")).exists())
# coding=utf-8
# Copyright 2020 The HuggingFace Inc. team.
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
""" Benchmarking the library on inference and training """

from transformers import HfArgumentParser, PyTorchBenchmark, PyTorchBenchmarkArguments


def main():
    parser = HfArgumentParser(PyTorchBenchmarkArguments)
    benchmark_args = parser.parse_args_into_dataclasses()[0]
    benchmark = PyTorchBenchmark(args=benchmark_args)
    benchmark.run()


if __name__ == "__main__":
    main()
# coding=utf-8
# Copyright 2018 The HuggingFace Inc. team.
# Copyright (c) 2020, NVIDIA CORPORATION.  All rights reserved.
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
""" Benchmarking the library on inference and training in TensorFlow"""

from transformers import HfArgumentParser, TensorFlowBenchmark, TensorFlowBenchmarkArguments


def main():
    parser = HfArgumentParser(TensorFlowBenchmarkArguments)
    benchmark_args = parser.parse_args_into_dataclasses()[0]
    benchmark = TensorFlowBenchmark(args=benchmark_args)
    benchmark.run()


if __name__ == "__main__":
    main()
README.md
plot_csv_file.py
run_benchmark.py
run_benchmark_tf.py
a75c64d8 Black 20 release
77abd1e7 Centralize logging (#6434)
a5737779 Update repo to isort v5 (#6686)
268bf346 typo (#6225)
c0b93a1c correct the correction (#6163)
a2f6d521 typos (#6162)
89a78be5  fix benchmark for longformer (#5808)
aefc0c04 fix benchmark non standard model (#5801)

~~~

#### 3. bash

~~~
cd /testbed; cat tests/test_benchmark_tf.py; cat src/transformers/benchmark/benchmark_utils.py; grep -rnE "\bno_[a-z_]+" src/transformers/benchmark examples/benchmarking docs/source/benchmarking.rst notebooks
~~~

**Result 3**

~~~
exit code 2, 0.2s
import os
import tempfile
import unittest
from pathlib import Path

from transformers import AutoConfig, is_tf_available
from transformers.testing_utils import require_tf


if is_tf_available():
    import tensorflow as tf

    from transformers import TensorFlowBenchmark, TensorFlowBenchmarkArguments


@require_tf
class TFBenchmarkTest(unittest.TestCase):
    def check_results_dict_not_empty(self, results):
        for model_result in results.values():
            for batch_size, sequence_length in zip(model_result["bs"], model_result["ss"]):
                result = model_result["result"][batch_size][sequence_length]
                self.assertIsNotNone(result)

    def test_inference_no_configs_eager(self):
        MODEL_ID = "sshleifer/tiny-gpt2"
        benchmark_args = TensorFlowBenchmarkArguments(
            models=[MODEL_ID],
            training=False,
            no_inference=False,
            sequence_lengths=[8],
            batch_sizes=[1],
            eager_mode=True,
            no_multi_process=True,
        )
        benchmark = TensorFlowBenchmark(benchmark_args)
        results = benchmark.run()
        self.check_results_dict_not_empty(results.time_inference_result)
        self.check_results_dict_not_empty(results.memory_inference_result)

    def test_inference_no_configs_only_pretrain(self):
        MODEL_ID = "sshleifer/tiny-distilbert-base-uncased-finetuned-sst-2-english"
        benchmark_args = TensorFlowBenchmarkArguments(
            models=[MODEL_ID],
            training=False,
            no_inference=False,
            sequence_lengths=[8],
            batch_sizes=[1],
            no_multi_process=True,
            only_pretrain_model=True,
        )
        benchmark = TensorFlowBenchmark(benchmark_args)
        results = benchmark.run()
        self.check_results_dict_not_empty(results.time_inference_result)
        self.check_results_dict_not_empty(results.memory_inference_result)

    def test_inference_no_configs_graph(self):
        MODEL_ID = "sshleifer/tiny-gpt2"
        benchmark_args = TensorFlowBenchmarkArguments(
            models=[MODEL_ID],
            training=False,
            no_inference=False,
            sequence_lengths=[8],
            batch_sizes=[1],
            no_multi_process=True,
        )
        benchmark = TensorFlowBenchmark(benchmark_args)
        results = benchmark.run()
        self.check_results_dict_not_empty(results.time_inference_result)
        self.check_results_dict_not_empty(results.memory_inference_result)

    def test_inference_with_configs_eager(self):
        MODEL_ID = "sshleifer/tiny-gpt2"
        config = AutoConfig.from_pretrained(MODEL_ID)
        benchmark_args = TensorFlowBenchmarkArguments(
            models=[MODEL_ID],
            training=False,
            no_inference=False,
            sequence_lengths=[8],
            batch_sizes=[1],
            eager_mode=True,
            no_multi_process=True,
        )
        benchmark = TensorFlowBenchmark(benchmark_args, [config])
        results = benchmark.run()
        self.check_results_dict_not_empty(results.time_inference_result)
        self.check_results_dict_not_empty(results.memory_inference_result)

    def test_inference_with_configs_graph(self):
        MODEL_ID = "sshleifer/tiny-gpt2"
        config = AutoConfig.from_pretrained(MODEL_ID)
        benchmark_args = TensorFlowBenchmarkArguments(
            models=[MODEL_ID],
            training=False,
            no_inference=False,
            sequence_lengths=[8],
            batch_sizes=[1],
            no_multi_process=True,
        )
        benchmark = TensorFlowBenchmark(benchmark_args, [config])
        results = benchmark.run()
        self.check_results_dict_not_empty(results.time_inference_result)
        self.check_results_dict_not_empty(results.memory_inference_result)

    def test_train_no_configs(self):
        MODEL_ID = "sshleifer/tiny-gpt2"
        benchmark_args = TensorFlowBenchmarkArguments(
            models=[MODEL_ID],
            training=True,
            no_inference=True,
            sequence_lengths=[8],
            batch_sizes=[1],
            no_multi_process=True,
        )
        benchmark = TensorFlowBenchmark(benchmark_args)
        results = benchmark.run()
        self.check_results_dict_not_empty(results.time_train_result)
        self.check_results_dict_not_empty(results.memory_train_result)

    def test_train_with_configs(self):
        MODEL_ID = "sshleifer/tiny-gpt2"
        config = AutoConfig.from_pretrained(MODEL_ID)
        benchmark_args = TensorFlowBenchmarkArguments(
            models=[MODEL_ID],
            training=True,
            no_inference=True,
            sequence_lengths=[8],
            batch_sizes=[1],
            no_multi_process=True,
        )
        benchmark = TensorFlowBenchmark(benchmark_args, [config])
        results = benchmark.run()
        self.check_results_dict_not_empty(results.time_train_result)
        self.check_results_dict_not_empty(results.memory_train_result)

    def test_inference_encoder_decoder_with_configs(self):
        MODEL_ID = "patrickvonplaten/t5-tiny-random"
        config = AutoConfig.from_pretrained(MODEL_ID)
        benchmark_args = TensorFlowBenchmarkArguments(
            models=[MODEL_ID],
            training=False,
            no_inference=False,
            sequence_lengths=[8],
            batch_sizes=[1],
            no_multi_process=True,
        )
        benchmark = TensorFlowBenchmark(benchmark_args, configs=[config])
        results = benchmark.run()
        self.check_results_dict_not_empty(results.time_inference_result)
        self.check_results_dict_not_empty(results.memory_inference_result)

    @unittest.skipIf(is_tf_available() and len(tf.config.list_physical_devices("GPU")) == 0, "Cannot do xla on CPU.")
    def test_inference_no_configs_xla(self):
        MODEL_ID = "sshleifer/tiny-gpt2"
        benchmark_args = TensorFlowBenchmarkArguments(
            models=
...[37998 characters omitted]...
elf, result_dict, filename):
        if not self.args.save_to_csv:
            return
        self.print_fn("Saving results to csv.")
        with open(filename, mode="w") as csv_file:

            assert len(self.args.model_names) > 0, "At least 1 model should be defined, but got {}".format(
                self.model_names
            )

            fieldnames = ["model", "batch_size", "sequence_length"]
            writer = csv.DictWriter(csv_file, fieldnames=fieldnames + ["result"])
            writer.writeheader()

            for model_name in self.args.model_names:
                result_dict_model = result_dict[model_name]["result"]
                for bs in result_dict_model:
                    for ss in result_dict_model[bs]:
                        result_model = result_dict_model[bs][ss]
                        writer.writerow(
                            {
                                "model": model_name,
                                "batch_size": bs,
                                "sequence_length": ss,
                                "result": ("{}" if not isinstance(result_model, float) else "{:.4f}").format(
                                    result_model
                                ),
                            }
                        )
src/transformers/benchmark/benchmark.py:120:            with torch.no_grad():
src/transformers/benchmark/benchmark.py:126:            with torch.no_grad():
src/transformers/benchmark/benchmark.py:131:            with torch.no_grad():
src/transformers/benchmark/benchmark.py:232:                    "Memory Benchmarking is currently not implemented for TPU. Please disable memory benchmarking with `--no_memory` or `args.no_memory=True`"
src/transformers/benchmark/benchmark_args_tf.py:53:        if not self.no_tpu:
src/transformers/benchmark/benchmark_args_tf.py:101:        if not self.no_cuda:
src/transformers/benchmark/benchmark_tf.py:251:                        "Memory Benchmarking is currently not implemented for TPU. Please disable memory benchmarking with `args.no_memory=True`"
src/transformers/benchmark/benchmark_utils.py:587:        if not self.args.no_memory and os.getenv("TRANSFORMERS_USE_MULTIPROCESSING") == 0:
src/transformers/benchmark/benchmark_utils.py:589:                "Memory consumption will not be measured accurately if `args.no_multi_process` is set to `True.` The flag 'TRANSFORMERS_USE_MULTIPROCESSING' should only be disabled for debugging / testing."
src/transformers/benchmark/benchmark_utils.py:672:                    if not self.args.no_inference:
src/transformers/benchmark/benchmark_utils.py:673:                        if not self.args.no_memory:
src/transformers/benchmark/benchmark_utils.py:676:                        if not self.args.no_speed:
src/transformers/benchmark/benchmark_utils.py:681:                        if not self.args.no_memory:
src/transformers/benchmark/benchmark_utils.py:684:                        if not self.args.no_speed:
src/transformers/benchmark/benchmark_utils.py:688:        if not self.args.no_inference:
src/transformers/benchmark/benchmark_utils.py:689:            if not self.args.no_speed:
src/transformers/benchmark/benchmark_utils.py:698:            if not self.args.no_memory:
src/transformers/benchmark/benchmark_utils.py:708:            if not self.args.no_speed:
src/transformers/benchmark/benchmark_utils.py:717:            if not self.args.no_memory:
src/transformers/benchmark/benchmark_utils.py:726:        if not self.args.no_env_print:
src/transformers/benchmark/benchmark_args.py:53:        if self.no_cuda:
src/transformers/benchmark/benchmark_args.py:66:        return is_torch_tpu_available() and not self.no_tpu
src/transformers/benchmark/benchmark_args_utils.py:60:    no_inference: bool = field(default=False, metadata={"help": "Don't benchmark inference of model"})
src/transformers/benchmark/benchmark_args_utils.py:61:    no_cuda: bool = field(default=False, metadata={"help": "Whether to run on available cuda devices"})
src/transformers/benchmark/benchmark_args_utils.py:62:    no_tpu: bool = field(default=False, metadata={"help": "Whether to run on available tpu devices"})
src/transformers/benchmark/benchmark_args_utils.py:66:    no_speed: bool = field(default=False, metadata={"help": "Don't perform speed measurements"})
src/transformers/benchmark/benchmark_args_utils.py:67:    no_memory: bool = field(default=False, metadata={"help": "Don't perform memory measurements"})
src/transformers/benchmark/benchmark_args_utils.py:71:    no_env_print: bool = field(default=False, metadata={"help": "Don't print environment information"})
src/transformers/benchmark/benchmark_args_utils.py:72:    no_multi_process: bool = field(
src/transformers/benchmark/benchmark_args_utils.py:125:        if self.no_multi_process:
examples/benchmarking/plot_csv_file.py:34:    no_log_scale: bool = field(
examples/benchmarking/plot_csv_file.py:96:        if not self.args.no_log_scale:
/bin/grep: docs/source/benchmarking.rst: No such file or directory
notebooks/05-benchmark.ipynb:511:            "                        [--no_inference] [--no_cuda] [--no_tpu] [--fp16]\n",
notebooks/05-benchmark.ipynb:512:            "                        [--training] [--verbose] [--no_speed] [--no_memory]\n",
notebooks/05-benchmark.ipynb:514:            "                        [--log_print] [--no_env_print] [--no_multi_process]\n",
notebooks/05-benchmark.ipynb:538:            "  --no_inference        Don't benchmark inference of model\n",
notebooks/05-benchmark.ipynb:539:            "  --no_cuda             Whether to run on available cuda devices\n",
notebooks/05-benchmark.ipynb:540:            "  --no_tpu              Whether to run on available tpu devices\n",
notebooks/05-benchmark.ipynb:544:            "  --no_speed            Don't perform speed measurments\n",
notebooks/05-benchmark.ipynb:545:            "  --no_memory           Don't perform memory measurments\n",
notebooks/05-benchmark.ipynb:550:            "  --no_env_print        Don't print environment information\n",
notebooks/05-benchmark.ipynb:551:            "  --no_multi_process    Don't use multiprocessing for memory and speed\n",
notebooks/05-benchmark.ipynb:597:        "Great, we are ready to run our first memory benchmark. By default, both the *required memory* and *time* for inference is enabled. To disable benchmarking on *time*, we add `--no_speed`.\n",
notebooks/05-benchmark.ipynb:630:        "!python run_benchmark.py --no_speed --save_to_csv \\\n",
notebooks/05-benchmark.ipynb:1095:        "!python plot_csv_file.py --csv_file plots_pt/required_memory.csv --figure_png_file=plots_pt/required_memory_plot.png --no_log_scale --short_model_names a-ware-roberta a-aware-xlm aodiniz-bert deepset-roberta mrm8488-long\n",
notebooks/05-benchmark.ipynb:1155:        "!python run_benchmark.py --no_speed --save_to_csv \\\n",
notebooks/05-benchmark.ipynb:1162:        "                                --no_env_print"
notebooks/05-benchmark.ipynb:1218:        "                          --no_log_scale \\\n",
notebooks/05-benchmark.ipynb:1277:        "!TF_CPP_MIN_LOG_LEVEL=3 python run_benchmark_tf.py --no_speed --save_to_csv \\\n",
notebooks/05-benchmark.ipynb:1284:        "                                --no_env_print \\"
notebooks/05-benchmark.ipynb:1360:        "!python plot_csv_file.py --csv_file plots_tf/required_memory_2.csv --figure_png_file=plots_tf/required_memory_plot_2.png --no_log_scale --short_model_names aodiniz-bert deepset-roberta --plot_along_batch\n",
notebooks/05-benchmark.ipynb:1399:        "The next step is to measure the inference time of these two models. Instead of disabling time measurement with `--no_speed`, we will now disable memory measurement with `--no_memory`."
notebooks/05-benchmark.ipynb:1414:        "!TF_CPP_MIN_LOG_LEVEL=3 python run_benchmark_tf.py --no_memory --save_to_csv \\\n",
notebooks/05-benchmark.ipynb:1421:        "                                --no_env_print \\"
notebooks/05-benchmark.ipynb:1463:        "!python plot_csv_file.py --csv_file plots_tf/time_2.csv --figure_png_file=plots_tf/time_plot_2.png --no_log_scale --short_model_names aodiniz-bert deepset-roberta --is_time\n",
notebooks/05-benchmark.ipynb:1517:        "!TF_CPP_MIN_LOG_LEVEL=3 python run_benchmark_tf.py --no_memory --save_to_csv \\\n",
notebooks/05-benchmark.ipynb:1523:        "                                --no_env_print \\\n",
notebooks/05-benchmark.ipynb:1756:        "                                 no_speed=True,\n",
notebooks/05-benchmark.ipynb:1757:        "                                 no_inference=True,\n",
notebooks/05-benchmark.ipynb:1764:        "                                 no_env_print=True,\n",
notebooks/05-benchmark.ipynb:1838:        "!python plot_csv_file.py --csv_file plots_pt/training_mem_fp16.csv --figure_png_file=plots_pt/training_mem_fp16.png --no_log_scale\n",
notebooks/05-benchmark.ipynb:1899:        "                                 no_inference=True,\n",
notebooks/05-benchmark.ipynb:1901:        "                                 no_memory=True,\n",
notebooks/05-benchmark.ipynb:1907:        "                                 no_env_print=True,\n",
notebooks/05-benchmark.ipynb:1909:        "                                 no_multi_process=True,  # google colab has problems with multi processing\n",
notebooks/05-benchmark.ipynb:1951:        "The option `no_multi_process` disabled multi-processing here. This option should in general only be used for testing or debugging. Enabling multi-processing is crucial to ensure accurate memory consumption measurement, but is less important when only measuring speed. The main reason it is disabled here is that google colab sometimes raises \"CUDA initialization\" due to the notebook's environment. \n",
notebooks/05-benchmark.ipynb:1970:        "!python plot_csv_file.py --csv_file plots_pt/training_speed_fp16.csv --figure_png_file=plots_pt/training_speed_fp16.png --no_log_scale --is_time\n",

~~~

**Solver note**

~~~
The old `no_inference=` and `no_multi_process=` names have to stay accepted as deprecated keywords, since the existing tests rely on them. I'm checking the remaining usages next.


~~~

#### 4. bash

~~~
cd /testbed; python -c 'import transformers,torch;print(transformers.__file__,torch.__version__, transformers.is_tf_available())'; python -m pytest -q tests/test_benchmark.py tests/test_benchmark_tf.py tests/test_hf_argparser.py 2>&1 | tail -30; sed -n 1,60p tests/test_benchmark.py; sed -n 60,140p tests/test_hf_argparser.py; sed -n 125,170p src/transformers/hf_argparser.py
~~~

#### 5. bash

~~~
cd /testbed; sed -n 575,740p src/transformers/benchmark/benchmark_utils.py; sed -n 215,245p src/transformers/benchmark/benchmark.py; sed -n 235,262p src/transformers/benchmark/benchmark_tf.py; grep -rnE "Benchmark(Arguments|\()|run_benchmark" --include=*.py --include=*.rst --include=*.md --include=*.ipynb --include=*.yml . .github .circleci | grep -v "^./tests\|^./src" ; grep -nE "no_|disable|--" docs/source/benchmarks.rst examples/benchmarking/README.md; grep -rnE "no_(multi_process|env_print|speed|memory|inference)" --include=* -rIl . --exclude-dir=.git
~~~

#### 6. bash

~~~
cd /testbed; sed -n 505,600p notebooks/05-benchmark.ipynb; sed -n 625,635p notebooks/05-benchmark.ipynb; sed -n 1150,1165p notebooks/05-benchmark.ipynb; sed -n 1272,1288p notebooks/05-benchmark.ipynb; sed -n 1395,1425p notebooks/05-benchmark.ipynb; sed -n 1512,1526p notebooks/05-benchmark.ipynb; sed -n 1745,1770p notebooks/05-benchmark.ipynb; sed -n 1890,1912p notebooks/05-benchmark.ipynb; grep -n "deprecat" -r src/transformers/*.py | head -20; cat examples/benchmarking/plot_csv_file.py | sed -n 20,60p
~~~

**Result 4**

~~~
exit code 0, 10.7s
/testbed/src/transformers/__init__.py 2.4.1+cu121 False
                raise EnvironmentError
            config_dict = cls._dict_from_json_file(resolved_config_file)

        except EnvironmentError:
            msg = (
                f"Can't load config for '{pretrained_model_name_or_path}'. Make sure that:\n\n"
                f"- '{pretrained_model_name_or_path}' is a correct model identifier listed on 'https://huggingface.co/models'\n\n"
                f"- or '{pretrained_model_name_or_path}' is the correct path to a directory containing a {CONFIG_NAME} file\n\n"
            )
>           raise EnvironmentError(msg)
E           OSError: Can't load config for 'sshleifer/tiny-gpt2'. Make sure that:
E
E           - 'sshleifer/tiny-gpt2' is a correct model identifier listed on 'https://huggingface.co/models'
E
E           - or 'sshleifer/tiny-gpt2' is the correct path to a directory containing a config.json file

src/transformers/configuration_utils.py:365: OSError
=========================== short test summary info ============================
FAILED tests/test_benchmark.py::BenchmarkTest::test_inference_encoder_decoder_with_configs
FAILED tests/test_benchmark.py::BenchmarkTest::test_inference_no_configs - OS...
FAILED tests/test_benchmark.py::BenchmarkTest::test_inference_no_configs_only_pretrain
FAILED tests/test_benchmark.py::BenchmarkTest::test_inference_no_model_no_architectures
FAILED tests/test_benchmark.py::BenchmarkTest::test_inference_torchscript - O...
FAILED tests/test_benchmark.py::BenchmarkTest::test_inference_with_configs - ...
FAILED tests/test_benchmark.py::BenchmarkTest::test_save_csv_files - OSError:...
FAILED tests/test_benchmark.py::BenchmarkTest::test_trace_memory - OSError: C...
FAILED tests/test_benchmark.py::BenchmarkTest::test_train_encoder_decoder_with_configs
FAILED tests/test_benchmark.py::BenchmarkTest::test_train_no_configs - OSErro...
FAILED tests/test_benchmark.py::BenchmarkTest::test_train_with_configs - OSEr...
11 failed, 8 passed, 13 skipped in 3.90s
import os
import tempfile
import unittest
from pathlib import Path

from transformers import AutoConfig, is_torch_available
from transformers.testing_utils import require_torch, torch_device


if is_torch_available():
    from transformers import PyTorchBenchmark, PyTorchBenchmarkArguments


@require_torch
class BenchmarkTest(unittest.TestCase):
    def check_results_dict_not_empty(self, results):
        for model_result in results.values():
            for batch_size, sequence_length in zip(model_result["bs"], model_result["ss"]):
                result = model_result["result"][batch_size][sequence_length]
                self.assertIsNotNone(result)

    def test_inference_no_configs(self):
        MODEL_ID = "sshleifer/tiny-gpt2"
        benchmark_args = PyTorchBenchmarkArguments(
            models=[MODEL_ID],
            training=False,
            no_inference=False,
            sequence_lengths=[8],
            batch_sizes=[1],
            no_multi_process=True,
        )
        benchmark = PyTorchBenchmark(benchmark_args)
        results = benchmark.run()
        self.check_results_dict_not_empty(results.time_inference_result)
        self.check_results_dict_not_empty(results.memory_inference_result)

    def test_inference_no_configs_only_pretrain(self):
        MODEL_ID = "sshleifer/tiny-distilbert-base-uncased-finetuned-sst-2-english"
        benchmark_args = PyTorchBenchmarkArguments(
            models=[MODEL_ID],
            training=False,
            no_inference=False,
            sequence_lengths=[8],
            batch_sizes=[1],
            no_multi_process=True,
            only_pretrain_model=True,
        )
        benchmark = PyTorchBenchmark(benchmark_args)
        results = benchmark.run()
        self.check_results_dict_not_empty(results.time_inference_result)
        self.check_results_dict_not_empty(results.memory_inference_result)

    def test_inference_torchscript(self):
        MODEL_ID = "sshleifer/tiny-gpt2"
        benchmark_args = PyTorchBenchmarkArguments(
            models=[MODEL_ID],
            training=False,
            no_inference=False,
            torchscript=True,
            sequence_lengths=[8],


class HfArgumentParserTest(unittest.TestCase):
    def argparsersEqual(self, a: argparse.ArgumentParser, b: argparse.ArgumentParser) -> bool:
        """
        Small helper to check pseudo-equality of parsed arguments on `ArgumentParser` instances.
        """
        self.assertEqual(len(a._actions), len(b._actions))
        for x, y in zip(a._actions, b._actions):
            xx = {k: v for k, v in vars(x).items() if k != "container"}
            yy = {k: v for k, v in vars(y).items() if k != "container"}
            self.assertEqual(xx, yy)

    def test_basic(self):
        parser = HfArgumentParser(BasicExample)

        expected = argparse.ArgumentParser()
        expected.add_argument("--foo", type=int, required=True)
        expected.add_argument("--bar", type=float, required=True)
        expected.add_argument("--baz", type=str, required=True)
        expected.add_argument("--flag", action="store_true")
        self.argparsersEqual(parser, expected)

    def test_with_default(self):
        parser = HfArgumentParser(WithDefaultExample)

        expected = argparse.ArgumentParser()
        expected.add_argument("--foo", default=42, type=int)
        expected.add_argument("--baz", default="toto", type=str, help="help message")
        self.argparsersEqual(parser, expected)

    def test_with_default_bool(self):
        parser = HfArgumentParser(WithDefaultBoolExample)

        expected = argparse.ArgumentParser()
        expected.add_argument("--foo", action="store_true")
        expected.add_argument("--no-baz", action="store_false", dest="baz")
        self.argparsersEqual(parser, expected)

        args = parser.parse_args([])
        self.assertEqual(args, Namespace(foo=False, baz=True))

        args = parser.parse_args(["--foo", "--no-baz"])
        self.assertEqual(args, Namespace(foo=True, baz=False))

    def test_with_enum(self):
        parser = HfArgumentParser(EnumExample)

        expected = argparse.ArgumentParser()
        expected.add_argument("--foo", default=BasicEnum.toto, choices=list(BasicEnum), type=BasicEnum)
        self.argparsersEqual(parser, expected)

        args = parser.parse_args([])
        self.assertEqual(args.foo, BasicEnum.toto)

        args = parser.parse_args(["--foo", "titi"])
        self.assertEqual(args.foo, BasicEnum.titi)

    def test_with_list(self):
        parser = HfArgumentParser(ListExample)

        expected = argparse.ArgumentParser()
        expected.add_argument("--foo_int", nargs="+", default=[], type=int)
        expected.add_argument("--bar_int", nargs="+", default=[1, 2, 3], type=int)
        expected.add_argument("--foo_str", nargs="+", default=["Hallo", "Bonjour", "Hello"], type=str)
        expected.add_argument("--foo_float", nargs="+", default=[0.1, 0.2, 0.3], type=float)

        self.argparsersEqual(parser, expected)

        args = parser.parse_args([])
        self.assertEqual(
            args,
            Namespace(foo_int=[], bar_int=[1, 2, 3], foo_str=["Hallo", "Bonjour", "Hello"], foo_float=[0.1, 0.2, 0.3]),
        )

        args = parser.parse_args("--foo_int 1 --bar_int 2 3 --foo_str a b c --foo_float 0.1 0.7".split())
        self.assertEqual(args, Namespace(foo_int=[1], bar_int=[2, 3], foo_str=["a", "b", "c"], foo_float=[0.1, 0.7]))

    def test_with_optional(self):
        parser = HfArgumentParser(OptionalExample)

            if args_filename:
                args_file = Path(args_filename)
            else:
                args_file = Path(sys.argv[0]).with_suffix(".args")

            if args_file.exists():
                fargs = args_file.read_text().split()
                args = fargs + args if args is not None else fargs + sys.argv[1:]
                # in case of duplicate arguments the first one has precedence
                # so we append rather than prepend.
        namespace, remaining_args = self.parse_known_args(args=args)
        outputs = []
        for dtype in self.dataclass_types:
            keys = {f.name for f in dataclasses.fields(dtype)}
            inputs = {k: v for k, v in vars(namespace).items() if k in keys}
            for k in keys:
                delattr(namespace, k)
            obj = dtype(**inputs)
            outputs.append(obj)
        if len(namespace.__dict__) > 0:
            # additional namespace.
            outputs.append(namespace)
        if return_remaining_strings:
            return (*outputs, remaining_args)
        else:
            if remaining_args:
                raise ValueError(f"Some specified arguments are not used by the HfArgumentParser: {remaining_args}")

            return (*outputs,)

    def parse_json_file(self, json_file: str) -> Tuple[DataClass, ...]:
        """
        Alternative helper method that does not use `argparse` at all,
        instead loading a json file and populating the dataclass types.
        """
        data = json.loads(Path(json_file).read_text())
        outputs = []
        for dtype in self.dataclass_types:
            keys = {f.name for f in dataclasses.fields(dtype)}
            inputs = {k: v for k, v in data.items() if k in keys}
            obj = dtype(**inputs)
            outputs.append(obj)
        return (*outputs,)

    def parse_dict(self, args: dict) -> Tuple[DataClass, ...]:
        """

~~~

**Result 5**

~~~
exit code 0, 0.3s
    configs: PretrainedConfig
    framework: str

    def __init__(self, args: BenchmarkArguments = None, configs: PretrainedConfig = None):
        self.args = args
        if configs is None:
            self.config_dict = {
                model_name: AutoConfig.from_pretrained(model_name) for model_name in self.args.model_names
            }
        else:
            self.config_dict = {model_name: config for model_name, config in zip(self.args.model_names, configs)}

        if not self.args.no_memory and os.getenv("TRANSFORMERS_USE_MULTIPROCESSING") == 0:
            logger.warning(
                "Memory consumption will not be measured accurately if `args.no_multi_process` is set to `True.` The flag 'TRANSFORMERS_USE_MULTIPROCESSING' should only be disabled for debugging / testing."
            )

        self._print_fn = None
        self._framework_version = None
        self._environment_info = None

    @property
    def print_fn(self):
        if self._print_fn is None:
            if self.args.log_print:

                def print_and_log(*args):
                    with open(self.args.log_filename, "a") as log_file:
                        log_file.write("".join(args) + "\n")
                    print(*args)

                self._print_fn = print_and_log
            else:
                self._print_fn = print
        return self._print_fn

    @property
    @abstractmethod
    def framework_version(self):
        pass

    @abstractmethod
    def _inference_speed(self, model_name: str, batch_size: int, sequence_length: int) -> float:
        pass

    @abstractmethod
    def _train_speed(self, model_name: str, batch_size: int, sequence_length: int) -> float:
        pass

    @abstractmethod
    def _inference_memory(
        self, model_name: str, batch_size: int, sequence_length: int
    ) -> [Memory, Optional[MemorySummary]]:
        pass

    @abstractmethod
    def _train_memory(
        self, model_name: str, batch_size: int, sequence_length: int
    ) -> [Memory, Optional[MemorySummary]]:
        pass

    def inference_speed(self, *args, **kwargs) -> float:
        return separate_process_wrapper_fn(self._inference_speed, self.args.do_multi_processing)(*args, **kwargs)

    def train_speed(self, *args, **kwargs) -> float:
        return separate_process_wrapper_fn(self._train_speed, self.args.do_multi_processing)(*args, **kwargs)

    def inference_memory(self, *args, **kwargs) -> [Memory, Optional[MemorySummary]]:
        return separate_process_wrapper_fn(self._inference_memory, self.args.do_multi_processing)(*args, **kwargs)

    def train_memory(self, *args, **kwargs) -> [Memory, Optional[MemorySummary]]:
        return separate_process_wrapper_fn(self._train_memory, self.args.do_multi_processing)(*args, **kwargs)

    def run(self):
        result_dict = {model_name: {} for model_name in self.args.model_names}
        inference_result_time = copy.deepcopy(result_dict)
        inference_result_memory = copy.deepcopy(result_dict)
        train_result_time = copy.deepcopy(result_dict)
        train_result_memory = copy.deepcopy(result_dict)

        for c, model_name in enumerate(self.args.model_names):
            self.print_fn(f"{c + 1} / {len(self.args.model_names)}")

            model_dict = {
                "bs": self.args.batch_sizes,
                "ss": self.args.sequence_lengths,
                "result": {i: {} for i in self.args.batch_sizes},
            }
            inference_result_time[model_name] = copy.deepcopy(model_dict)
            inference_result_memory[model_name] = copy.deepcopy(model_dict)
            train_result_time[model_name] = copy.deepcopy(model_dict)
            train_result_memory[model_name] = copy.deepcopy(model_dict)

            inference_summary = train_summary = None

            for batch_size in self.args.batch_sizes:
                for sequence_length in self.args.sequence_lengths:
                    if not self.args.no_inference:
                        if not self.args.no_memory:
                            memory, inference_summary = self.inference_memory(model_name, batch_size, sequence_length)
                            inference_result_memory[model_name]["result"][batch_size][sequence_length] = memory
                        if not self.args.no_speed:
                            time = self.inference_speed(model_name, batch_size, sequence_length)
                            inference_result_time[model_name]["result"][batch_size][sequence_length] = time

                    if self.args.training:
                        if not self.args.no_memory:
                            memory, train_summary = self.train_memory(model_name, batch_size, sequence_length)
                            train_result_memory[model_name]["result"][batch_size][sequence_length] = memory
                        if not self.args.no_speed:
                            time = self.train_speed(model_name, batch_size, sequence_length)
                            train_result_time[model_name]["result"][batch_size][sequence_length] = time

        if not self.args.no_inference:
            if not self.args.no_speed:
                self.print_fn("\n" + 20 * "=" + ("INFERENCE - SPEED - RESULT").center(40) + 20 * "=")
                self.print_results(inference_result_time, type_label="Time in s")
                self.save_to_csv(inference_result_time, self.args.inference_time_csv_file)
                if self.args.is_tpu:
                    self.print_fn(
                        "TPU was used for inference. Note that the time after compilation stabilized (after ~10 inferences model.forward(..) calls) was measured."
                    )

            if not self.args.no_memory:
                self.print_fn("\n" + 20 * "=" + ("INFERENCE - MEMORY - RESULT").center(40) + 20 * "=")
                self.print_results(inference_result_memory, type_label="Memory in MB")
                self.save_to_csv(inference_result_memory, self.args.inference
...[4927 characters omitted]...
lass:`~transformers.TensorFlowBenchmark` expect an object of type :class:`~transformers.PyTorchBenchmarkArguments` and :class:`~transformers.TensorFlowBenchmarkArguments`, respectively, for instantiation. :class:`~transformers.PyTorchBenchmarkArguments` and :class:`~transformers.TensorFlowBenchmarkArguments` are data classes and contain all relevant configurations for their corresponding benchmark class.
./docs/source/benchmarks.rst:25:    >>> from transformers import PyTorchBenchmark, PyTorchBenchmarkArguments
./docs/source/benchmarks.rst:27:    >>> args = PyTorchBenchmarkArguments(models=["bert-base-uncased"], batch_sizes=[8], sequence_lengths=[8, 32, 128, 512])
./docs/source/benchmarks.rst:28:    >>> benchmark = PyTorchBenchmark(args)
./docs/source/benchmarks.rst:31:    >>> from transformers import TensorFlowBenchmark, TensorFlowBenchmarkArguments
./docs/source/benchmarks.rst:33:    >>> args = TensorFlowBenchmarkArguments(models=["bert-base-uncased"], batch_sizes=[8], sequence_lengths=[8, 32, 128, 512])
./docs/source/benchmarks.rst:34:    >>> benchmark = TensorFlowBenchmark(args)
./docs/source/benchmarks.rst:46:    python examples/benchmarking/run_benchmark.py --help
./docs/source/benchmarks.rst:49:    python examples/benchmarking/run_benchmark_tf.py --help
./docs/source/benchmarks.rst:151:This information can optionally be saved in a `.csv` file when adding the argument :obj:`save_to_csv=True` to :class:`~transformers.PyTorchBenchmarkArguments` and :class:`~transformers.TensorFlowBenchmarkArguments` respectively.
./docs/source/benchmarks.rst:160:    >>> from transformers import PyTorchBenchmark, PyTorchBenchmarkArguments, BertConfig
./docs/source/benchmarks.rst:162:    >>> args = PyTorchBenchmarkArguments(models=["bert-base", "bert-384-hid", "bert-6-lay"], batch_sizes=[8], sequence_lengths=[8, 32, 128, 512])
./docs/source/benchmarks.rst:167:    >>> benchmark = PyTorchBenchmark(args, configs=[config_base, config_384_hid, config_6_lay])
./docs/source/benchmarks.rst:229:    >>> from transformers import TensorFlowBenchmark, TensorFlowBenchmarkArguments, BertConfig
./docs/source/benchmarks.rst:231:    >>> args = TensorFlowBenchmarkArguments(models=["bert-base", "bert-384-hid", "bert-6-lay"], batch_sizes=[8], sequence_lengths=[8, 32, 128, 512])
./docs/source/benchmarks.rst:236:    >>> benchmark = TensorFlowBenchmark(args, configs=[config_base, config_384_hid, config_6_lay])
./notebooks/05-benchmark.ipynb:444:        "Looks good! Now we import `transformers` and download the scripts `run_benchmark.py`, `run_benchmark_tf.py`, and `plot_csv_file.py` which can be found under `transformers/examples/benchmarking`.\n",
./notebooks/05-benchmark.ipynb:446:        "`run_benchmark_tf.py` and `run_benchmark.py` are very simple scripts leveraging the `PyTorchBenchmark` and `TensorFlowBenchmark` classes, respectively."
./notebooks/05-benchmark.ipynb:465:        "!rm -f run_benchmark.py\n",
./notebooks/05-benchmark.ipynb:466:        "!rm -f run_benchmark_tf.py\n",
./notebooks/05-benchmark.ipynb:468:        "!wget https://raw.githubusercontent.com/huggingface/transformers/master/examples/benchmarking/run_benchmark.py -qq\n",
./notebooks/05-benchmark.ipynb:469:        "!wget https://raw.githubusercontent.com/huggingface/transformers/master/examples/benchmarking/run_benchmark_tf.py -qq\n",
./notebooks/05-benchmark.ipynb:485:        "Information about the input arguments to the *run_benchmark* scripts can be accessed by running `!python run_benchmark.py --help` for PyTorch and `!python run_benchmark_tf.py --help` for TensorFlow."
./notebooks/05-benchmark.ipynb:500:        "!python run_benchmark.py --help"
./notebooks/05-benchmark.ipynb:508:            "usage: run_benchmark.py [-h] [--models MODELS [MODELS ...]]\n",
./notebooks/05-benchmark.ipynb:630:        "!python run_benchmark.py --no_speed --save_to_csv \\\n",
./notebooks/05-benchmark.ipynb:1155:        "!python run_benchmark.py --no_speed --save_to_csv \\\n",
./notebooks/05-benchmark.ipynb:1277:        "!TF_CPP_MIN_LOG_LEVEL=3 python run_benchmark_tf.py --no_speed --save_to_csv \\\n",
./notebooks/05-benchmark.ipynb:1414:        "!TF_CPP_MIN_LOG_LEVEL=3 python run_benchmark_tf.py --no_memory --save_to_csv \\\n",
./notebooks/05-benchmark.ipynb:1517:        "!TF_CPP_MIN_LOG_LEVEL=3 python run_benchmark_tf.py --no_memory --save_to_csv \\\n",
./notebooks/05-benchmark.ipynb:1556:        "Cool, now it should be straightforward to benchmark your favorite models. All the inference time measurements can also be done using the `run_benchmark.py` script for PyTorch."
./notebooks/05-benchmark.ipynb:1585:        "from transformers import BartConfig, PyTorchBenchmark, PyTorchBenchmarkArguments"
./notebooks/05-benchmark.ipynb:1733:        "Cool, now we can benchmark these configs against the baseline config. This time, instead of using the benchmarking script we will directly use the `PyTorchBenchmark` class. The class expects the argument `args` which has to be of type `PyTorchBenchmarkArguments` and optionally a list of configs.\n",
./notebooks/05-benchmark.ipynb:1755:        "args = PyTorchBenchmarkArguments(models=[\"bart-base\", \"bart-768-hid\", \"bart-8-head\", \"bart-10000-voc\", \"bart-8-lay\"], \n",
./notebooks/05-benchmark.ipynb:1768:        "benchmark = PyTorchBenchmark(configs=[config_baseline, config_768_hidden, config_8_heads, config_10000_vocab, config_8_layers], args=args)\n",
./notebooks/05-benchmark.ipynb:1898:        "args = PyTorchBenchmarkArguments(models=[\"bart-8-head\", \"bart-8-lay\"], \n",
./notebooks/05-benchmark.ipynb:1914:        "benchmark = PyTorchBenchmark(configs=[config_8_heads, config_8_layers], args=args)\n",
./examples/benchmarking/run_benchmark_tf.py:18:from transformers import HfArgumentParser, TensorFlowBenchmark, TensorFlowBenchmarkArguments
./examples/benchmarking/run_benchmark_tf.py:22:    parser = HfArgumentParser(TensorFlowBenchmarkArguments)
./examples/benchmarking/run_benchmark_tf.py:24:    benchmark = TensorFlowBenchmark(args=benchmark_args)
./examples/benchmarking/run_benchmark.py:18:from transformers import HfArgumentParser, PyTorchBenchmark, PyTorchBenchmarkArguments
./examples/benchmarking/run_benchmark.py:22:    parser = HfArgumentParser(PyTorchBenchmarkArguments)
./examples/benchmarking/run_benchmark.py:24:    benchmark = PyTorchBenchmark(args=benchmark_args)
docs/source/benchmarks.rst:46:    python examples/benchmarking/run_benchmark.py --help
docs/source/benchmarks.rst:49:    python examples/benchmarking/run_benchmark_tf.py --help
docs/source/benchmarks.rst:60:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:62:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:67:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:70:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:72:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:77:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:106:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:108:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:113:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:116:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:118:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:123:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:170:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:172:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:185:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:188:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:190:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:203:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:239:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:241:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:254:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:257:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:259:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:272:    --------------------------------------------------------------------------------
docs/source/benchmarks.rst:309:- The option :obj:`no_multi_processing` should only be set to :obj:`True` for testing and debugging. To ensure accurate memory measurement it is recommended to run each memory benchmark in a separate process by making sure :obj:`no_multi_processing` is set to :obj:`True`.
examples/benchmarking/README.md:8:|:----------|:-------------|:-------------|------:|
./src/transformers/benchmark/benchmark.py
./src/transformers/benchmark/benchmark_tf.py
./src/transformers/benchmark/benchmark_utils.py
./src/transformers/benchmark/benchmark_args_utils.py
./tests/test_benchmark.py
./tests/test_benchmark_tf.py
./docs/source/benchmarks.rst
./notebooks/05-benchmark.ipynb

~~~

**Result 6**

~~~
exit code 0, 0.3s
          "output_type": "stream",
          "text": [
            "2020-06-26 11:51:47.129203: I tensorflow/stream_executor/platform/default/dso_loader.cc:44] Successfully opened dynamic library libcudart.so.10.1\n",
            "usage: run_benchmark.py [-h] [--models MODELS [MODELS ...]]\n",
            "                        [--batch_sizes BATCH_SIZES [BATCH_SIZES ...]]\n",
            "                        [--sequence_lengths SEQUENCE_LENGTHS [SEQUENCE_LENGTHS ...]]\n",
            "                        [--no_inference] [--no_cuda] [--no_tpu] [--fp16]\n",
            "                        [--training] [--verbose] [--no_speed] [--no_memory]\n",
            "                        [--trace_memory_line_by_line] [--save_to_csv]\n",
            "                        [--log_print] [--no_env_print] [--no_multi_process]\n",
            "                        [--with_lm_head]\n",
            "                        [--inference_time_csv_file INFERENCE_TIME_CSV_FILE]\n",
            "                        [--inference_memory_csv_file INFERENCE_MEMORY_CSV_FILE]\n",
            "                        [--train_time_csv_file TRAIN_TIME_CSV_FILE]\n",
            "                        [--train_memory_csv_file TRAIN_MEMORY_CSV_FILE]\n",
            "                        [--env_info_csv_file ENV_INFO_CSV_FILE]\n",
            "                        [--log_filename LOG_FILENAME] [--repeat REPEAT]\n",
            "                        [--only_pretrain_model] [--torchscript]\n",
            "                        [--torch_xla_tpu_print_metrics]\n",
            "                        [--fp16_opt_level FP16_OPT_LEVEL]\n",
            "\n",
            "optional arguments:\n",
            "  -h, --help            show this help message and exit\n",
            "  --models MODELS [MODELS ...]\n",
            "                        Model checkpoints to be provided to the AutoModel\n",
            "                        classes. Leave blank to benchmark the base version of\n",
            "                        all available models\n",
            "  --batch_sizes BATCH_SIZES [BATCH_SIZES ...]\n",
            "                        List of batch sizes for which memory and time\n",
            "                        performance will be evaluated\n",
            "  --sequence_lengths SEQUENCE_LENGTHS [SEQUENCE_LENGTHS ...]\n",
            "                        List of sequence lengths for which memory and time\n",
            "                        performance will be evaluated\n",
            "  --no_inference        Don't benchmark inference of model\n",
            "  --no_cuda             Whether to run on available cuda devices\n",
            "  --no_tpu              Whether to run on available tpu devices\n",
            "  --fp16                Use FP16 to accelerate inference.\n",
            "  --training            Benchmark training of model\n",
            "  --verbose             Verbose memory tracing\n",
            "  --no_speed            Don't perform speed measurments\n",
            "  --no_memory           Don't perform memory measurments\n",
            "  --trace_memory_line_by_line\n",
            "                        Trace memory line by line\n",
            "  --save_to_csv         Save result to a CSV file\n",
            "  --log_print           Save all print statements in a log file\n",
            "  --no_env_print        Don't print environment information\n",
            "  --no_multi_process    Don't use multiprocessing for memory and speed\n",
            "                        measurement. It is highly recommended to use\n",
            "                        multiprocessing for accurate CPU and GPU memory\n",
            "                        measurements. This option should only be used for\n",
            "                        debugging / testing and on TPU.\n",
            "  --with_lm_head        Use model with its language model head\n",
            "                        (MODEL_WITH_LM_HEAD_MAPPING instead of MODEL_MAPPING)\n",
            "  --inference_time_csv_file INFERENCE_TIME_CSV_FILE\n",
            "                        CSV filename used if saving time results to csv.\n",
            "  --inference_memory_csv_file INFERENCE_MEMORY_CSV_FILE\n",
            "                        CSV filename used if saving memory results to csv.\n",
            "  --train_time_csv_file TRAIN_TIME_CSV_FILE\n",
            "                        CSV filename used if saving time results to csv for\n",
            "                        training.\n",
            "  --train_memory_csv_file TRAIN_MEMORY_CSV_FILE\n",
            "                        CSV filename used if saving memory results to csv for\n",
            "                        training.\n",
            "  --env_info_csv_file ENV_INFO_CSV_FILE\n",
            "                        CSV filename used if saving environment information.\n",
            "  --log_filename LOG_FILENAME\n",
            "                        Log filename used if print statements are saved in\n",
            "                        log.\n",
            "  --repeat REPEAT       Times an experiment will be run.\n",
            "  --only_pretrain_model\n",
            "                        Instead of loading the model as defined in\n",
            "                        `config.architectures` if exists, just load the\n",
            "                        pretrain model weights.\n",
            "  --torchscript         Trace the models using torchscript\n",
            "  --torch_xla_tpu_print_metrics\n",
            "                        Print Xla/PyTorch tpu metrics\n",
            "  --fp16_opt_level FP16_OPT_LEVEL\n",
            "                        For fp16: Apex AMP optimization level selected in\n",
            "                        ['O0', 'O1', 'O2', and 'O3'].See details at\n",
            "                        https://nvidia.github.
...[2458 characters omitted]...
                                --env_info_csv_file plots_tf/env.csv \\\n",
        "                                --models aodiniz/bert_uncased_L-10_H-512_A-8_cord19-200616_squad2 \\\n",
        "                                         deepset/roberta-base-squad2 \\\n",
        "                                --sequence_lengths 512 \\\n",
        "                                --batch_sizes 64 128 256 512 \\\n",
        "                                --no_env_print \\"
      ],
      "execution_count": null,
      "outputs": [
        {
      },
      "source": [
        "The model implemented in TensorFlow requires more memory than the one implemented in PyTorch. Let's say for whatever reason we have decided to use TensorFlow instead of PyTorch. \n",
        "\n",
        "The next step is to measure the inference time of these two models. Instead of disabling time measurement with `--no_speed`, we will now disable memory measurement with `--no_memory`."
      ]
    },
    {
      "cell_type": "code",
      "metadata": {
        "id": "m8qfllt9uPZg",
        "colab_type": "code",
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 302
        },
        "outputId": "b185f547-fbe6-4287-b8a0-6229d3eec377"
      },
      "source": [
        "!TF_CPP_MIN_LOG_LEVEL=3 python run_benchmark_tf.py --no_memory --save_to_csv \\\n",
        "                                --inference_time_csv_file plots_tf/time_2.csv \\\n",
        "                                --env_info_csv_file plots_tf/env.csv \\\n",
        "                                --models aodiniz/bert_uncased_L-10_H-512_A-8_cord19-200616_squad2 \\\n",
        "                                         deepset/roberta-base-squad2 \\\n",
        "                                --sequence_lengths 8 32 128 512 \\\n",
        "                                --batch_sizes 256 \\\n",
        "                                --no_env_print \\"
      ],
      "execution_count": null,
      "outputs": [
        {
          "height": 202
        },
        "outputId": "56276801-6d56-444c-8ac8-75471136aa84"
      },
      "source": [
        "!TF_CPP_MIN_LOG_LEVEL=3 python run_benchmark_tf.py --no_memory --save_to_csv \\\n",
        "                                --inference_time_csv_file plots_tf/time_xla_1.csv \\\n",
        "                                --env_info_csv_file plots_tf/env.csv \\\n",
        "                                --models aodiniz/bert_uncased_L-10_H-512_A-8_cord19-200616_squad2 \\\n",
        "                                --sequence_lengths 512 \\\n",
        "                                --batch_sizes 8 64 256 \\\n",
        "                                --no_env_print \\\n",
        "                                --use_xla"
      ],
      "execution_count": null,
        "id": "Lv_WvM2jr79r",
        "colab_type": "code",
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 554
        },
        "outputId": "939dc355-036f-45ad-c996-e6cb136c7a59"
      },
      "source": [
        "# define args\n",
        "args = PyTorchBenchmarkArguments(models=[\"bart-base\", \"bart-768-hid\", \"bart-8-head\", \"bart-10000-voc\", \"bart-8-lay\"], \n",
        "                                 no_speed=True,\n",
        "                                 no_inference=True,\n",
        "                                 training=True, \n",
        "                                 train_memory_csv_file=\"plots_pt/training_mem_fp16.csv\", \n",
        "                                 save_to_csv=True, \n",
        "                                 env_info_csv_file=\"plots_pt/env.csv\",\n",
        "                                 sequence_lengths=[64, 128, 256, 512],\n",
        "                                 batch_sizes=[8],\n",
        "                                 no_env_print=True,\n",
        "                                 fp16=True)  # let's train on fp16\n",
        "\n",
        "# create benchmark\n",
        "benchmark = PyTorchBenchmark(configs=[config_baseline, config_768_hidden, config_8_heads, config_10000_vocab, config_8_layers], args=args)\n",
        "\n",
        "# run benchmark\n",
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 269
        },
        "outputId": "7054af8a-3050-4aca-f503-e229ed365cb0"
      },
      "source": [
        "# define args\n",
        "args = PyTorchBenchmarkArguments(models=[\"bart-8-head\", \"bart-8-lay\"], \n",
        "                                 no_inference=True,\n",
        "                                 training=True,\n",
        "                                 no_memory=True,\n",
        "                                 train_time_csv_file=\"plots_pt/training_speed_fp16.csv\", \n",
        "                                 save_to_csv=True, \n",
        "                                 env_info_csv_file=\"plots_pt/env.csv\",\n",
        "                                 sequence_lengths=[32, 128, 512],\n",
        "                                 batch_sizes=[8],\n",
        "                                 no_env_print=True,\n",
        "                                 repeat=1, # to make speed measurement faster but less accurate\n",
        "                                 no_multi_process=True,  # google colab has problems with multi processing\n",
        "                                 fp16=True\n",
        "                                 )\n",
        "\n",
src/transformers/configuration_transfo_xl.py:144:                "The config parameter `tie_weight` is deprecated. Please use `tie_word_embeddings` instead.",
src/transformers/modeling_albert.py:688:                Used to hide legacy arguments that have been deprecated.
src/transformers/modeling_albert.py:710:                "The `masked_lm_labels` argument is deprecated and will be removed in a future version, use `labels` instead.",
src/transformers/modeling_albert.py:838:            Used to hide legacy arguments that have been deprecated.
src/transformers/modeling_albert.py:842:                "The `masked_lm_labels` argument is deprecated and will be removed in a future version, use `labels` instead.",
src/transformers/modeling_auto.py:704:        This class is deprecated and will be removed in a future version. Please use
src/transformers/modeling_auto.py:742:            "The class `AutoModelWithLMHead` is deprecated and will be removed in a future version. Please use "
src/transformers/modeling_auto.py:783:            "The class `AutoModelWithLMHead` is deprecated and will be removed in a future version. Please use "
src/transformers/modeling_bart.py:534:                "The `decoder_cached_states` argument is deprecated and will be removed in a future version, use `past_key_values` instead.",
src/transformers/modeling_bart.py:540:                "The `decoder_past_key_values` argument is deprecated and will be removed in a future version, use `past_key_values` instead.",
src/transformers/modeling_bart.py:885:                "The `decoder_past_key_values` argument is deprecated and will be removed in a future version, use `past_key_values` instead.",
src/transformers/modeling_bart.py:1044:                "The `lm_labels` argument is deprecated and will be removed in a future version, use `labels` instead.",
src/transformers/modeling_bart.py:1050:                "The `decoder_cached_states` argument is deprecated and will be removed in a future version, use `past_key_values` instead.",
src/transformers/modeling_bart.py:1056:                "The `decoder_past_key_values` argument is deprecated and will be removed in a future version, use `past_key_values` instead.",
src/transformers/modeling_bert.py:899:                Used to hide legacy arguments that have been deprecated.
src/transformers/modeling_bert.py:919:                "The `masked_lm_labels` argument is deprecated and will be removed in a future version, use `labels` instead.",
src/transformers/modeling_bert.py:1125:            Used to hide legacy arguments that have been deprecated.
src/transformers/modeling_bert.py:1129:                "The `masked_lm_labels` argument is deprecated and will be removed in a future version, use `labels` instead.",
src/transformers/modeling_ctrl.py:363:                "The `past` argument is deprecated and will be removed in a future version, use `past_key_values` instead.",
src/transformers/modeling_ctrl.py:542:                "The `past` argument is deprecated and will be removed in a future version, use `past_key_values` instead.",
    Arguments pertaining to which model/config/tokenizer we are going to fine-tune, or train from scratch.
    """

    csv_file: str = field(
        metadata={"help": "The csv file to plot."},
    )
    plot_along_batch: bool = field(
        default=False,
        metadata={"help": "Whether to plot along batch size or sequence lengh. Defaults to sequence length."},
    )
    is_time: bool = field(
        default=False,
        metadata={"help": "Whether the csv file has time results or memory results. Defaults to memory results."},
    )
    no_log_scale: bool = field(
        default=False,
        metadata={"help": "Disable logarithmic scale when plotting"},
    )
    is_train: bool = field(
        default=False,
        metadata={
            "help": "Whether the csv file has training results or inference results. Defaults to inference results."
        },
    )
    figure_png_file: Optional[str] = field(
        default=None,
        metadata={"help": "Filename under which the plot will be saved. If unused no plot is saved."},
    )
    short_model_names: Optional[List[str]] = list_field(
        default=None, metadata={"help": "List of model names that are used instead of the ones in the csv file."}
    )


def can_convert_to_int(string):
    try:
        int(string)
        return True
    except ValueError:
        return False



~~~

**Solver note**

~~~
The deprecated names must work on both backends, but TF isn't installed and models can't be downloaded here. So I'm writing tests that build tiny models from in-memory configs.


~~~

#### 7. edit

~~~
{
 "path": "tests/test_benchmark.py",
 "old": "from transformers import AutoConfig, is_torch_available\nfrom transformers.testing_utils import require_torch, torch_device\n\n\nif is_torch_available():\n    from transformers import PyTorchBenchmark, PyTorchBenchmarkArguments\n\n\n",
 "new": "from transformers import AutoConfig, GPT2Config, HfArgumentParser, is_torch_available\nfrom transformers.benchmark.benchmark_args_tf import TensorFlowBenchmarkArguments\nfrom transformers.benchmark.benchmark_args_utils import BenchmarkArguments\nfrom transformers.testing_utils import require_torch, torch_device\n\n\nif is_torch_available():\n    from transformers import PyTorchBenchmark, PyTorchBenchmarkArguments\n\n\nPOSITIVE_ARGS = [\"inference\", \"cuda\", \"tpu\", \"speed\", \"memory\", \"env_print\", \"multi_process\"]\n\n\n@require_torch\nclass BenchmarkArgumentsTest(unittest.TestCase):\n    @property\n    def args_classes(self):\n        return [BenchmarkArguments, PyTorchBenchmarkArguments, TensorFlowBenchmarkArguments]\n\n    def test_no_negative_fields(self):\n        for args_class in self.args_classes:\n            names = [f.name for f in dataclasses.fields(args_class)]\n            self.assertEqual([name for name in names if name.startswith(\"no_\")], [])\n            for name in POSITIVE_ARGS:\n                self.assertIn(name, names)\n\n    def test_help_is_positive(self):\n        for args_class in self.args_classes:\n            for f in dataclasses.fields(args_class):\n                self.assertNotIn(\"Don't\", f.metadata[\"help\"])\n\n    def test_defaults(self):\n        for args_class in self.args_classes:\n            args = args_class()\n            for name in POSITIVE_ARGS:\n                self.assertIs(getattr(args, name), True)\n            for name in [\"training\", \"fp16\", \"verbose\", \"save_to_csv\", \"log_print\", \"trace_memory_line_by_line\"]:\n                self.assertIs(getattr(args, name), False)\n\n    def test_positive_args(self):\n        for args_class in self.args_classes:\n            for name in POSITIVE_ARGS:\n                args = args_class(**{name: False})\n                for other in POSITIVE_ARGS:\n                    self.assertIs(getattr(args, other), other != name)\n\n    def test_deprecated_args(self):\n        for args_class in self.args_classes:\n            for name in POSITIVE_ARGS:\n                for value in [True, False]:\n                    with self.assertWarns(FutureWarning):\n                        args = args_class(**{f\"no_{name}\": value})\n                    self.assertIs(getattr(args, name), not value)\n                    self.assertNotIn(f\"no_{name}\", json.loads(args.to_json_string()))\n\n    def test_deprecated_attributes(self):\n        for args_class in self.args_classes:\n            for name in POSITIVE_ARGS:\n                args = args_class()\n                with self.assertWarns(FutureWarning):\n                    setattr(args, f\"no_{name}\", True)\n                self.assertIs(getattr(args, name), False)\n                with self.assertWarns(FutureWarning):\n                    self.assertIs(getattr(args, f\"no_{name}\"), True)\n\n    def test_deprecated_and_positive_arg(self):\n        for args_class in self.args_classes:\n            with self.assertRaises(ValueError):\n                args_class(no_cuda=True, cuda=True)\n\n    def test_unknown_arg(self):\n        for args_class in self.args_classes:\n            with self.assertRaises(TypeError):\n                args_class(no_training=True)\n\n    def test_command_line(self):\n        for args_class in self.args_classes:\n            parser = HfArgumentParser(args_class)\n            args = parser.parse_args_into_dataclasses([], look_for_args_file=False)[0]\n            for name in POSITIVE_ARGS:\n                self.assertIs(getattr(args, name), True)\n                parsed = parser.parse_args_into_dataclasses([f\"--no-{name}\"], look_for_args_file=False)[0]\n                self.assertIs(getattr(parsed, name), False)\n\n    def test_cuda_and_multi_process(self):\n        args = PyTorchBenchmarkArguments(cuda=False, multi_process=False)\n        self.assertEqual(args.device.type, \"cpu\")\n        self.assertEqual(args.n_gpu, 0)\n        self.assertFalse(args.do_multi_processing)\n        self.assertFalse(PyTorchBenchmarkArguments(tpu=False).is_tpu)\n        self.assertTrue(PyTorchBenchmarkArguments(tpu=False).do_multi_processing)\n\n    def test_run_selected_measurements(self):\n        config = GPT2Config(vocab_size=20, n_positions=8, n_ctx=8, n_embd=4, n_layer=1, n_head=1)\n        for inference, speed, memory in itertools.product([True, False], repeat=3):\n            args = PyTorchBenchmarkArguments(\n                models=[\"tiny\"],\n                training=True,\n                inference=inference,\n                speed=speed,\n                memory=memory,\n                env_print=False,\n                cuda=False,\n                multi_process=False,\n                sequence_lengths=[8],\n                batch_sizes=[1],\n                repeat=1,\n            )\n            results = PyTorchBenchmark(args, configs=[config]).run()\n            for result, is_measured in [\n                (results.time_inference_result, inference and speed),\n                (results.memory_inference_result, inference and memory),\n                (results.time_train_result, speed),\n                (results.memory_train_result, memory),\n            ]:\n                self.assertEqual(8 in result[\"tiny\"][\"result\"][1], is_measured)\n\n\n"
}
~~~

**Result 7**

~~~
Edited tests/test_benchmark.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "tests/test_benchmark.py",
 "old": "import os\nimport tempfile",
 "new": "import dataclasses\nimport itertools\nimport json\nimport os\nimport tempfile"
}
~~~

**Result 8**

~~~
Edited tests/test_benchmark.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "tests/test_benchmark_tf.py",
 "old": "    def test_inference_no_configs_eager(self):",
 "new": "    def test_disable_devices(self):\n        args = TensorFlowBenchmarkArguments(tpu=False, cuda=False)\n        self.assertFalse(args.is_tpu)\n        self.assertEqual(args.n_gpu, 0)\n        self.assertFalse(args.is_gpu)\n\n    def test_inference_no_configs_eager(self):"
}
~~~

**Result 9**

~~~
Edited tests/test_benchmark_tf.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
cd /testbed; python -m pytest -q tests/test_benchmark.py -k BenchmarkArgumentsTest 2>&1 | tail -14; sed -n 722,745p src/transformers/benchmark/benchmark_utils.py; sed -n 226,236p src/transformers/benchmark/benchmark.py; sed -n 244,254p src/transformers/benchmark/benchmark_tf.py; sed -n 300,312p docs/source/benchmarks.rst; sed -n 415,475p notebooks/05-benchmark.ipynb; grep -n "pip install" notebooks/05-benchmark.ipynb; sed -n 1951p notebooks/05-benchmark.ipynb; grep -rn "FutureWarning" src/transformers/*.py | head -3
~~~

**Result 10**

~~~~~~~~~~~~~~~~~~~~~~~~~
exit code 0, 4.0s

tests/test_benchmark.py:104: TypeError
=========================== short test summary info ============================
FAILED tests/test_benchmark.py::BenchmarkArgumentsTest::test_command_line - A...
FAILED tests/test_benchmark.py::BenchmarkArgumentsTest::test_cuda_and_multi_process
FAILED tests/test_benchmark.py::BenchmarkArgumentsTest::test_defaults - Attri...
FAILED tests/test_benchmark.py::BenchmarkArgumentsTest::test_deprecated_and_positive_arg
FAILED tests/test_benchmark.py::BenchmarkArgumentsTest::test_deprecated_args
FAILED tests/test_benchmark.py::BenchmarkArgumentsTest::test_deprecated_attributes
FAILED tests/test_benchmark.py::BenchmarkArgumentsTest::test_help_is_positive
FAILED tests/test_benchmark.py::BenchmarkArgumentsTest::test_no_negative_fields
FAILED tests/test_benchmark.py::BenchmarkArgumentsTest::test_positive_args - ...
FAILED tests/test_benchmark.py::BenchmarkArgumentsTest::test_run_selected_measurements
10 failed, 1 passed, 13 deselected in 3.19s
            if self.args.trace_memory_line_by_line:
                self.print_fn("\n" + 20 * "=" + ("TRAIN - MEMOMRY - LINE BY LINE - SUMMARY").center(40) + 20 * "=")
                self.print_memory_trace_statistics(train_summary)

        if not self.args.no_env_print:
            self.print_fn("\n" + 20 * "=" + ("ENVIRONMENT INFORMATION").center(40) + 20 * "=")
            self.print_fn(
                "\n".join(["- {}: {}".format(prop, val) for prop, val in self.environment_info.items()]) + "\n"
            )

        if self.args.save_to_csv:
            with open(self.args.env_info_csv_file, mode="w", newline="") as csv_file:
                writer = csv.writer(csv_file)
                for key, value in self.environment_info.items():
                    writer.writerow([key, value])

        return BenchmarkOutput(
            inference_result_time,
            inference_result_memory,
            train_result_time,
            train_result_memory,
            inference_summary,
            train_summary,
        )
            if self.args.trace_memory_line_by_line:
                trace = start_memory_tracing("transformers")

            if self.args.is_tpu:
                # tpu
                raise NotImplementedError(
                    "Memory Benchmarking is currently not implemented for TPU. Please disable memory benchmarking with `--no_memory` or `args.no_memory=True`"
                )
            elif self.args.is_gpu:
                if not is_py3nvml_available():
                    logger.warning(
                        self.args.eager_mode
                    ), "`args.eager_mode` is set to `False`. Make sure to run model in eager mode to measure memory consumption line by line."
                    trace = start_memory_tracing("transformers")

                if self.args.is_tpu:
                    # tpu
                    raise NotImplementedError(
                        "Memory Benchmarking is currently not implemented for TPU. Please disable memory benchmarking with `args.no_memory=True`"
                    )
                elif self.args.is_gpu:
                    # gpu


Benchmark best practices
~~~~~~~~~~~~~~~~~~~~~~~~

This section lists a couple of best practices one should be aware of when benchmarking a model.

- Currently, only single device benchmarking is supported. When benchmarking on GPU, it is recommended that the user
  specifies on which device the code should be run by setting the ``CUDA_VISIBLE_DEVICES`` environment variable in the shell, `e.g.` ``export CUDA_VISIBLE_DEVICES=0`` before running the code.
- The option :obj:`no_multi_processing` should only be set to :obj:`True` for testing and debugging. To ensure accurate memory measurement it is recommended to run each memory benchmark in a separate process by making sure :obj:`no_multi_processing` is set to :obj:`True`.
- One should always state the environment information when sharing the results of a model benchmark. Results can vary heavily between different GPU devices, library versions, etc., so that benchmark results on their own are not very useful for the community.


            "  Building wheel for gputil (setup.py) ... \u001b[?25l\u001b[?25hdone\n",
            "Gen RAM Free: 12.8 GB  | Proc size: 160.0 MB\n",
            "GPU RAM Free: 16280MB | Used: 0MB | Util   0% | Total 16280MB\n"
          ],
          "name": "stdout"
        }
      ]
    },
    {
      "cell_type": "code",
      "metadata": {
        "id": "NuS2CKuQ4qSk",
        "colab_type": "code",
        "colab": {}
      },
      "source": [
        "# If GPU RAM Util > 0% => crash notebook on purpose\n",
        "# !kill -9 -1"
      ],
      "execution_count": null,
      "outputs": []
    },
    {
      "cell_type": "markdown",
      "metadata": {
        "id": "ikdYDXsj6Nzv",
        "colab_type": "text"
      },
      "source": [
        "Looks good! Now we import `transformers` and download the scripts `run_benchmark.py`, `run_benchmark_tf.py`, and `plot_csv_file.py` which can be found under `transformers/examples/benchmarking`.\n",
        "\n",
        "`run_benchmark_tf.py` and `run_benchmark.py` are very simple scripts leveraging the `PyTorchBenchmark` and `TensorFlowBenchmark` classes, respectively."
      ]
    },
    {
      "cell_type": "code",
      "metadata": {
        "id": "Dylftiyd1IG1",
        "colab_type": "code",
        "cellView": "both",
        "colab": {}
      },
      "source": [
        "# install transformes\n",
        "!pip uninstall -y transformers\n",
        "!pip install -q git+https://github.com/huggingface/transformers.git\n",
        "\n",
        "# install py3nvml to track GPU memory usage\n",
        "!pip install -q py3nvml\n",
        "\n",
        "!rm -f run_benchmark.py\n",
        "!rm -f run_benchmark_tf.py\n",
        "!rm -f plot_csv_file.py\n",
        "!wget https://raw.githubusercontent.com/huggingface/transformers/master/examples/benchmarking/run_benchmark.py -qq\n",
        "!wget https://raw.githubusercontent.com/huggingface/transformers/master/examples/benchmarking/run_benchmark_tf.py -qq\n",
        "!wget https://raw.githubusercontent.com/huggingface/transformers/master/examples/benchmarking/plot_csv_file.py -qq\n",
        "\n",
        "# import pandas to pretty print csv files\n",
        "import pandas as pd"
      ],
      "execution_count": null,
460:        "!pip install -q git+https://github.com/huggingface/transformers.git\n",
463:        "!pip install -q py3nvml\n",
        "The option `no_multi_process` disabled multi-processing here. This option should in general only be used for testing or debugging. Enabling multi-processing is crucial to ensure accurate memory consumption measurement, but is less important when only measuring speed. The main reason it is disabled here is that google colab sometimes raises \"CUDA initialization\" due to the notebook's environment. \n",
src/transformers/configuration_transfo_xl.py:145:                FutureWarning,
src/transformers/configuration_xlnet.py:211:                FutureWarning,
src/transformers/modeling_albert.py:711:                FutureWarning,

~~~~~~~~~~~~~~~~~~~~~~~~~

**Assistant**

~~~
The tests fail for the issue's reason. Now the source.
~~~

#### 11. edit

~~~
{
 "path": "src/transformers/benchmark/benchmark_args_utils.py",
 "old": "@dataclass\nclass BenchmarkArguments:\n    \"\"\"\n    BenchMarkArguments are arguments we use in our benchmark scripts\n    **which relate to the training loop itself**.\n\n    Using `HfArgumentParser` we can turn this class\n    into argparse arguments to be able to specify them on\n    the command line.\n    \"\"\"\n\n",
 "new": "def _deprecated_negation(deprecated_arg, positive_arg):\n    \"\"\"Property that exposes the negation of `positive_arg` under its former name `deprecated_arg`.\"\"\"\n\n    def warn():\n        warnings.warn(\n            f\"The benchmark argument `{deprecated_arg}` is deprecated and will be removed in a future version, \"\n            f\"use its negation `{positive_arg}` instead.\",\n            FutureWarning,\n            stacklevel=3,\n        )\n\n    def getter(self):\n        warn()\n        return not getattr(self, positive_arg)\n\n    def setter(self, value):\n        warn()\n        setattr(self, positive_arg, not value)\n\n    return property(getter, setter)\n\n\ndef accept_deprecated_args(cls):\n    \"\"\"\n    Class decorator, to be applied on top of `@dataclass`, that keeps the former negative `no_...` arguments listed in\n    `cls.deprecated_args` working, both as keyword arguments and as attributes.\n    \"\"\"\n    dataclass_init = cls.__init__\n\n    @functools.wraps(dataclass_init)\n    def __init__(self, *args, **kwargs):\n        deprecated_kwargs = {arg: kwargs.pop(arg) for arg in cls.deprecated_args if arg in kwargs}\n        for deprecated_arg in deprecated_kwargs:\n            positive_arg = deprecated_arg[len(\"no_\") :]\n            if positive_arg in kwargs:\n                raise ValueError(f\"`{deprecated_arg}` is deprecated and cannot be combined with `{positive_arg}`.\")\n        dataclass_init(self, *args, **kwargs)\n        for deprecated_arg, value in deprecated_kwargs.items():\n            setattr(self, deprecated_arg, value)\n\n    cls.__init__ = __init__\n    for deprecated_arg in cls.deprecated_args:\n        setattr(cls, deprecated_arg, _deprecated_negation(deprecated_arg, deprecated_arg[len(\"no_\") :]))\n    return cls\n\n\n@accept_deprecated_args\n@dataclass\nclass BenchmarkArguments:\n    \"\"\"\n    BenchMarkArguments are arguments we use in our benchmark scripts\n    **which relate to the training loop itself**.\n\n    Using `HfArgumentParser` we can turn this class\n    into argparse arguments to be able to specify them on\n    the command line.\n    \"\"\"\n\n    # Former negative names of `inference`, `cuda`, etc. Not annotated on purpose, so that it is not a dataclass field.\n    deprecated_args = [\n        \"no_inference\",\n        \"no_cuda\",\n        \"no_tpu\",\n        \"no_speed\",\n        \"no_memory\",\n        \"no_env_print\",\n        \"no_multi_process\",\n    ]\n\n"
}
~~~

**Result 11**

~~~
Edited src/transformers/benchmark/benchmark_args_utils.py (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "src/transformers/benchmark/benchmark_args_utils.py",
 "old": "import dataclasses\nimport json\n",
 "new": "import dataclasses\nimport functools\nimport json\nimport warnings\n"
}
~~~

**Result 12**

~~~
Edited src/transformers/benchmark/benchmark_args_utils.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "src/transformers/benchmark/benchmark_args_utils.py",
 "old": "    no_inference: bool = field(default=False, metadata={\"help\": \"Don't benchmark inference of model\"})\n    no_cuda: bool = field(default=False, metadata={\"help\": \"Whether to run on available cuda devices\"})\n    no_tpu: bool = field(default=False, metadata={\"help\": \"Whether to run on available tpu devices\"})\n",
 "new": "    inference: bool = field(\n        default=True,\n        metadata={\"help\": \"Whether to benchmark inference of model. Inference can be disabled via --no-inference.\"},\n    )\n    cuda: bool = field(\n        default=True,\n        metadata={\"help\": \"Whether to run on available cuda devices. Cuda can be disabled via --no-cuda.\"},\n    )\n    tpu: bool = field(\n        default=True, metadata={\"help\": \"Whether to run on available tpu devices. TPU can be disabled via --no-tpu.\"}\n    )\n"
}
~~~

**Result 13**

~~~
Edited src/transformers/benchmark/benchmark_args_utils.py (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "src/transformers/benchmark/benchmark_args_utils.py",
 "old": "    no_speed: bool = field(default=False, metadata={\"help\": \"Don't perform speed measurements\"})\n    no_memory: bool = field(default=False, metadata={\"help\": \"Don't perform memory measurements\"})\n",
 "new": "    speed: bool = field(\n        default=True,\n        metadata={\"help\": \"Whether to perform speed measurements. Speed measurements can be disabled via --no-speed.\"},\n    )\n    memory: bool = field(\n        default=True,\n        metadata={\n            \"help\": \"Whether to perform memory measurements. Memory measurements can be disabled via --no-memory.\"\n        },\n    )\n"
}
~~~

**Result 14**

~~~
Edited src/transformers/benchmark/benchmark_args_utils.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "src/transformers/benchmark/benchmark_args_utils.py",
 "old": "    no_env_print: bool = field(default=False, metadata={\"help\": \"Don't print environment information\"})\n    no_multi_process: bool = field(\n        default=False,\n        metadata={\n            \"help\": \"Don't use multiprocessing for memory and speed measurement. It is highly recommended to use multiprocessing for accurate CPU and GPU memory measurements. This option should only be used for debugging / testing and on TPU.\"\n        },\n    )",
 "new": "    env_print: bool = field(\n        default=True,\n        metadata={\n            \"help\": \"Whether to print environment information. Environment printing can be disabled via --no-env_print.\"\n        },\n    )\n    multi_process: bool = field(\n        default=True,\n        metadata={\n            \"help\": \"Whether to use multiprocessing for memory and speed measurement. It is highly recommended to use multiprocessing for accurate CPU and GPU memory measurements. Multiprocessing can be disabled via --no-multi_process, which should only be done for debugging / testing and on TPU.\"\n        },\n    )"
}
~~~

**Result 15**

~~~
Edited src/transformers/benchmark/benchmark_args_utils.py (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "src/transformers/benchmark/benchmark_args_utils.py",
 "old": "        if self.no_multi_process:",
 "new": "        if not self.multi_process:"
}
~~~

**Result 16**

~~~
Edited src/transformers/benchmark/benchmark_args_utils.py (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "src/transformers/benchmark/benchmark_args.py",
 "old": "from .benchmark_args_utils import BenchmarkArguments\n",
 "new": "from .benchmark_args_utils import BenchmarkArguments, accept_deprecated_args\n"
}
~~~

**Result 17**

~~~
Edited src/transformers/benchmark/benchmark_args.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "src/transformers/benchmark/benchmark_args.py",
 "old": "@dataclass\nclass",
 "new": "@accept_deprecated_args\n@dataclass\nclass"
}
~~~

**Result 18**

~~~
Edited src/transformers/benchmark/benchmark_args.py (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "src/transformers/benchmark/benchmark_args.py",
 "old": "        if self.no_cuda:",
 "new": "        if not self.cuda:"
}
~~~

**Result 19**

~~~
Edited src/transformers/benchmark/benchmark_args.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "src/transformers/benchmark/benchmark_args.py",
 "old": "and not self.no_tpu",
 "new": "and self.tpu"
}
~~~

**Result 20**

~~~
Edited src/transformers/benchmark/benchmark_args.py (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "src/transformers/benchmark/benchmark_args_tf.py",
 "old": "from .benchmark_args_utils import BenchmarkArguments\n",
 "new": "from .benchmark_args_utils import BenchmarkArguments, accept_deprecated_args\n"
}
~~~

**Result 21**

~~~
Edited src/transformers/benchmark/benchmark_args_tf.py (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "src/transformers/benchmark/benchmark_args_tf.py",
 "old": "@dataclass\nclass",
 "new": "@accept_deprecated_args\n@dataclass\nclass"
}
~~~

**Result 22**

~~~
Edited src/transformers/benchmark/benchmark_args_tf.py (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "src/transformers/benchmark/benchmark_args_tf.py",
 "old": "        if not self.no_tpu:\n            try:",
 "new": "        tpu = None\n        if self.tpu:\n            try:"
}
~~~

**Result 23**

~~~
Edited src/transformers/benchmark/benchmark_args_tf.py (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "src/transformers/benchmark/benchmark_args_tf.py",
 "old": "            except ValueError:\n                tpu = None\n",
 "new": "            except ValueError:\n                pass\n"
}
~~~

**Result 24**

~~~
Edited src/transformers/benchmark/benchmark_args_tf.py (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "src/transformers/benchmark/benchmark_args_tf.py",
 "old": "        if not self.no_cuda:",
 "new": "        if self.cuda:"
}
~~~

**Result 25**

~~~
Edited src/transformers/benchmark/benchmark_args_tf.py (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "src/transformers/benchmark/benchmark_utils.py",
 "old": "not self.args.no_",
 "new": "self.args.",
 "replace_all": true
}
~~~

**Result 26**

~~~
Edited src/transformers/benchmark/benchmark_utils.py (12 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "src/transformers/benchmark/benchmark_utils.py",
 "old": "if `args.no_multi_process` is set to `True.` The flag",
 "new": "if `args.multi_process` is set to `False`. The flag"
}
~~~

**Result 27**

~~~
Edited src/transformers/benchmark/benchmark_utils.py (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "src/transformers/benchmark/benchmark.py",
 "old": "`--no_memory` or `args.no_memory=True`",
 "new": "`--no-memory` or `args.memory=False`"
}
~~~

**Result 28**

~~~
Edited src/transformers/benchmark/benchmark.py (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "src/transformers/benchmark/benchmark_tf.py",
 "old": "with `args.no_memory=True`",
 "new": "with `--no-memory` or `args.memory=False`"
}
~~~

**Result 29**

~~~
Edited src/transformers/benchmark/benchmark_tf.py (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "docs/source/benchmarks.rst",
 "old": "- The option :obj:`no_multi_processing` should only be set to :obj:`True` for testing and debugging. To ensure accurate memory measurement it is recommended to run each memory benchmark in a separate process by making sure :obj:`no_multi_processing` is set to :obj:`True`.",
 "new": "- The option :obj:`multi_process` should only be set to :obj:`False` for testing and debugging. To ensure accurate memory measurement it is recommended to run each memory benchmark in a separate process by making sure :obj:`multi_process` is set to :obj:`True`."
}
~~~

**Result 30**

~~~
Edited docs/source/benchmarks.rst (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "examples/benchmarking/run_benchmark.py",
 "old": "    parser = HfArgumentParser(PyTorchBenchmarkArguments)\n",
 "new": "    parser = HfArgumentParser(PyTorchBenchmarkArguments)\n    # keep accepting the former spelling of the flags, *e.g.* `--no_cuda` instead of `--no-cuda`\n    for arg in PyTorchBenchmarkArguments.deprecated_args:\n        parser.add_argument(f\"--{arg}\", dest=arg[len(\"no_\") :], action=\"store_false\", help=argparse.SUPPRESS)\n"
}
~~~

**Result 31**

~~~
Edited examples/benchmarking/run_benchmark.py (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "examples/benchmarking/run_benchmark.py",
 "old": "from transformers import Hf",
 "new": "import argparse\n\nfrom transformers import Hf"
}
~~~

**Result 32**

~~~
Edited examples/benchmarking/run_benchmark.py (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "examples/benchmarking/run_benchmark_tf.py",
 "old": "    parser = HfArgumentParser(TensorFlowBenchmarkArguments)\n",
 "new": "    parser = HfArgumentParser(TensorFlowBenchmarkArguments)\n    # keep accepting the former spelling of the flags, *e.g.* `--no_cuda` instead of `--no-cuda`\n    for arg in TensorFlowBenchmarkArguments.deprecated_args:\n        parser.add_argument(f\"--{arg}\", dest=arg[len(\"no_\") :], action=\"store_false\", help=argparse.SUPPRESS)\n"
}
~~~

**Result 33**

~~~
Edited examples/benchmarking/run_benchmark_tf.py (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "examples/benchmarking/run_benchmark_tf.py",
 "old": "from transformers import Hf",
 "new": "import argparse\n\nfrom transformers import Hf"
}
~~~

**Result 34**

~~~
Edited examples/benchmarking/run_benchmark_tf.py (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "notebooks/05-benchmark.ipynb",
 "old": "--no_speed",
 "new": "--no-speed",
 "replace_all": true
}
~~~

**Result 35**

~~~
Edited notebooks/05-benchmark.ipynb (7 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "notebooks/05-benchmark.ipynb",
 "old": "--no_memory",
 "new": "--no-memory",
 "replace_all": true
}
~~~

**Result 36**

~~~
Edited notebooks/05-benchmark.ipynb (5 replacement(s)).
~~~

#### 37. edit

~~~
{
 "path": "notebooks/05-benchmark.ipynb",
 "old": "--no_env_print",
 "new": "--no-env_print",
 "replace_all": true
}
~~~

**Result 37**

~~~
Edited notebooks/05-benchmark.ipynb (6 replacement(s)).
~~~

#### 38. edit

~~~
{
 "path": "notebooks/05-benchmark.ipynb",
 "old": "[--no_inference] [--no_cuda] [--no_tpu]",
 "new": "[--no-inference] [--no-cuda] [--no-tpu]"
}
~~~

**Result 38**

~~~
Edited notebooks/05-benchmark.ipynb (1 replacement(s)).
~~~

#### 39. edit

~~~
{
 "path": "notebooks/05-benchmark.ipynb",
 "old": "--no_multi_process",
 "new": "--no-multi_process",
 "replace_all": true
}
~~~

**Result 39**

~~~
Edited notebooks/05-benchmark.ipynb (2 replacement(s)).
~~~

#### 40. edit

~~~
{
 "path": "notebooks/05-benchmark.ipynb",
 "old": "            \"  --no_inference        Don't benchmark inference of model\\n\",\n            \"  --no_cuda             Whether to run on available cuda devices\\n\",\n            \"  --no_tpu              Whether to run on available tpu devices\\n\",\n",
 "new": "            \"  --no-inference        Whether to benchmark inference of model. Inference can\\n\",\n            \"                        be disabled via --no-inference.\\n\",\n            \"  --no-cuda             Whether to run on available cuda devices. Cuda can be\\n\",\n            \"                        disabled via --no-cuda.\\n\",\n            \"  --no-tpu              Whether to run on available tpu devices. TPU can be\\n\",\n            \"                        disabled via --no-tpu.\\n\",\n"
}
~~~

**Result 40**

~~~
Edited notebooks/05-benchmark.ipynb (1 replacement(s)).
~~~

#### 41. edit

~~~
{
 "path": "notebooks/05-benchmark.ipynb",
 "old": "            \"  --no-speed            Don't perform speed measurments\\n\",\n            \"  --no-memory           Don't perform memory measurments\\n\",\n",
 "new": "            \"  --no-speed            Whether to perform speed measurements. Speed\\n\",\n            \"                        measurements can be disabled via --no-speed.\\n\",\n            \"  --no-memory           Whether to perform memory measurements. Memory\\n\",\n            \"                        measurements can be disabled via --no-memory.\\n\",\n"
}
~~~

**Result 41**

~~~
Edited notebooks/05-benchmark.ipynb (1 replacement(s)).
~~~

#### 42. edit

~~~
{
 "path": "notebooks/05-benchmark.ipynb",
 "old": "            \"  --no-env_print        Don't print environment information\\n\",\n            \"  --no-multi_process    Don't use multiprocessing for memory and speed\\n\",\n            \"                        measurement. It is highly recommended to use\\n\",\n            \"                        multiprocessing for accurate CPU and GPU memory\\n\",\n            \"                        measurements. This option should only be used for\\n\",\n            \"                        debugging / testing and on TPU.\\n\",\n",
 "new": "            \"  --no-env_print        Whether to print environment information. Environment\\n\",\n            \"                        printing can be disabled via --no-env_print.\\n\",\n            \"  --no-multi_process    Whether to use multiprocessing for memory and speed\\n\",\n            \"                        measurement. It is highly recommended to use\\n\",\n            \"                        multiprocessing for accurate CPU and GPU memory\\n\",\n            \"                        measurements. Multiprocessing can be disabled via\\n\",\n            \"                        --no-multi_process, which should only be done for\\n\",\n            \"                        debugging / testing and on TPU.\\n\",\n"
}
~~~

**Result 42**

~~~
Edited notebooks/05-benchmark.ipynb (1 replacement(s)).
~~~

#### 43. edit

~~~
{
 "path": "notebooks/05-benchmark.ipynb",
 "old": " no_speed=True,",
 "new": " speed=False,",
 "replace_all": true
}
~~~

**Result 43**

~~~
Edited notebooks/05-benchmark.ipynb (1 replacement(s)).
~~~

#### 44. edit

~~~
{
 "path": "notebooks/05-benchmark.ipynb",
 "old": " no_inference=True,",
 "new": " inference=False,",
 "replace_all": true
}
~~~

**Result 44**

~~~
Edited notebooks/05-benchmark.ipynb (2 replacement(s)).
~~~

#### 45. edit

~~~
{
 "path": "notebooks/05-benchmark.ipynb",
 "old": " no_memory=True,",
 "new": " memory=False,",
 "replace_all": true
}
~~~

**Result 45**

~~~
Edited notebooks/05-benchmark.ipynb (1 replacement(s)).
~~~

#### 46. edit

~~~
{
 "path": "notebooks/05-benchmark.ipynb",
 "old": " no_env_print=True,",
 "new": " env_print=False,",
 "replace_all": true
}
~~~

**Result 46**

~~~
Edited notebooks/05-benchmark.ipynb (2 replacement(s)).
~~~

#### 47. edit

~~~
{
 "path": "notebooks/05-benchmark.ipynb",
 "old": " no_multi_process=True,",
 "new": " multi_process=False,"
}
~~~

**Result 47**

~~~
Edited notebooks/05-benchmark.ipynb (1 replacement(s)).
~~~

#### 48. edit

~~~
{
 "path": "notebooks/05-benchmark.ipynb",
 "old": "The option `no_multi_process` disabled multi-processing here. This option should in general only be used for testing or debugging.",
 "new": "Setting `multi_process=False` disabled multi-processing here. Multi-processing should in general only be disabled for testing or debugging."
}
~~~

**Result 48**

~~~
Edited notebooks/05-benchmark.ipynb (1 replacement(s)).
~~~

**Assistant**

~~~
Now I'll verify: the tests, the scripts' flags in both spellings, the TF path with a stubbed `tf`, and style and notebook validity.
~~~

#### 49. bash

~~~
cd /testbed; python -m pytest -q tests/test_benchmark.py tests/test_benchmark_tf.py tests/test_hf_argparser.py 2>&1 | tail -14
python examples/benchmarking/run_benchmark.py --help | sed -n 1,75p
cat > /tmp/chk.py <<'E'
import sys, runpy, json
from unittest import mock
import transformers
json.load(open("notebooks/05-benchmark.ipynb"))
P="examples/benchmarking/run_benchmark.py"
names=["inference","cuda","tpu","speed","memory","env_print","multi_process"]
for n in names:
    for f in ("--no-","--no_"):
        with mock.patch.object(transformers,"PyTorchBenchmark") as B, mock.patch.object(sys,"argv",[P,"--models","x",f+n]):
            runpy.run_path(P,run_name="__main__")
            a=B.call_args[1]["args"]; assert [getattr(a,m) for m in names]==[m!=n for m in names]
import transformers.benchmark.benchmark_args_tf as t, transformers.file_utils as fu
from transformers import TensorFlowBenchmarkArguments as _x
E
sed -i '$d' /tmp/chk.py
cat >> /tmp/chk.py <<'E'
fu._tf_available=True
t.tf=mock.MagicMock(); t.tf.config.list_physical_devices.return_value=[1]
A=t.TensorFlowBenchmarkArguments
a=A(tpu=False,cuda=False); assert not a.is_tpu and a.n_gpu==0
a=A(tpu=False); assert not a.is_tpu and a.n_gpu==1
assert A().is_tpu
t.tf.distribute.cluster_resolver.TPUClusterResolver.side_effect=ValueError
assert not A().is_tpu
import pickle; assert pickle.loads(pickle.dumps(A(speed=False)))==A(speed=False)
print("ok")
E
python /tmp/chk.py
F="src/transformers/benchmark tests/test_benchmark.py tests/test_benchmark_tf.py examples/benchmarking"
black --check --line-length 119 --target-version py35 $F; isort --check-only $F; flake8 $F
git diff --stat; grep -rnE "\bno_(inference|cuda|tpu|speed|memory|env_print|multi_process)" src/transformers/benchmark docs/source/benchmarks.rst notebooks/05-benchmark.ipynb
~~~

**Result 49**

~~~
exit code 0, 11.4s
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/test_benchmark.py::BenchmarkTest::test_inference_encoder_decoder_with_configs
FAILED tests/test_benchmark.py::BenchmarkTest::test_inference_no_configs - OS...
FAILED tests/test_benchmark.py::BenchmarkTest::test_inference_no_configs_only_pretrain
FAILED tests/test_benchmark.py::BenchmarkTest::test_inference_no_model_no_architectures
FAILED tests/test_benchmark.py::BenchmarkTest::test_inference_torchscript - O...
FAILED tests/test_benchmark.py::BenchmarkTest::test_inference_with_configs - ...
FAILED tests/test_benchmark.py::BenchmarkTest::test_save_csv_files - OSError:...
FAILED tests/test_benchmark.py::BenchmarkTest::test_trace_memory - OSError: C...
FAILED tests/test_benchmark.py::BenchmarkTest::test_train_encoder_decoder_with_configs
FAILED tests/test_benchmark.py::BenchmarkTest::test_train_no_configs - OSErro...
FAILED tests/test_benchmark.py::BenchmarkTest::test_train_with_configs - OSEr...
11 failed, 19 passed, 14 skipped, 12 warnings in 4.08s
usage: run_benchmark.py [-h] [--models MODELS [MODELS ...]]
                        [--batch_sizes BATCH_SIZES [BATCH_SIZES ...]]
                        [--sequence_lengths SEQUENCE_LENGTHS [SEQUENCE_LENGTHS ...]]
                        [--no-inference] [--no-cuda] [--no-tpu] [--fp16]
                        [--training] [--verbose] [--no-speed] [--no-memory]
                        [--trace_memory_line_by_line] [--save_to_csv]
                        [--log_print] [--no-env_print] [--no-multi_process]
                        [--inference_time_csv_file INFERENCE_TIME_CSV_FILE]
                        [--inference_memory_csv_file INFERENCE_MEMORY_CSV_FILE]
                        [--train_time_csv_file TRAIN_TIME_CSV_FILE]
                        [--train_memory_csv_file TRAIN_MEMORY_CSV_FILE]
                        [--env_info_csv_file ENV_INFO_CSV_FILE]
                        [--log_filename LOG_FILENAME] [--repeat REPEAT]
                        [--only_pretrain_model] [--torchscript]
                        [--torch_xla_tpu_print_metrics]
                        [--fp16_opt_level FP16_OPT_LEVEL]

optional arguments:
  -h, --help            show this help message and exit
  --models MODELS [MODELS ...]
                        Model checkpoints to be provided to the AutoModel
                        classes. Leave blank to benchmark the base version of
                        all available models
  --batch_sizes BATCH_SIZES [BATCH_SIZES ...]
                        List of batch sizes for which memory and time
                        performance will be evaluated
  --sequence_lengths SEQUENCE_LENGTHS [SEQUENCE_LENGTHS ...]
                        List of sequence lengths for which memory and time
                        performance will be evaluated
  --no-inference        Whether to benchmark inference of model. Inference can
                        be disabled via --no-inference.
  --no-cuda             Whether to run on available cuda devices. Cuda can be
                        disabled via --no-cuda.
  --no-tpu              Whether to run on available tpu devices. TPU can be
                        disabled via --no-tpu.
  --fp16                Use FP16 to accelerate inference.
  --training            Benchmark training of model
  --verbose             Verbose memory tracing
  --no-speed            Whether to perform speed measurements. Speed
                        measurements can be disabled via --no-speed.
  --no-memory           Whether to perform memory measurements. Memory
                        measurements can be disabled via --no-memory.
  --trace_memory_line_by_line
                        Trace memory line by line
  --save_to_csv         Save result to a CSV file
  --log_print           Save all print statements in a log file
  --no-env_print        Whether to print environment information. Environment
                        printing can be disabled via --no-env_print.
  --no-multi_process    Whether to use multiprocessing for memory and speed
                        measurement. It is highly recommended to use
                        multiprocessing for accurate CPU and GPU memory
                        measurements. Multiprocessing can be disabled via
                        --no-multi_process, which should only be done for
                        debugging / testing and on TPU.
  --inference_time_csv_file INFERENCE_TIME_CSV_FILE
                        CSV filename used if saving time results to csv.
  --inference_memory_csv_file INFERENCE_MEMORY_CSV_FILE
                        CSV filename used if saving memory results to csv.
  --train_time_csv_file TRAIN_TIME_CSV_FILE
                        CSV filename used if saving time results to csv for
                        training.
  --train_memory_csv_file TRAIN_MEMORY_CSV_FILE
                        CSV filename used if saving memory results to csv for
                        training.
  --env_info_csv_file ENV_INFO_CSV_FILE
                        CSV filename used if saving environment information.
  --log_filename LOG_FILENAME
                        Log filename used if print statements are saved in
                        log.
  --repeat REPEAT       Times an experiment will be run.
  --only_pretrain_model
                        Instead of loading the model as defined in
                        `config.architectures` if exists, just load the
                        pretrain model weights.
  --torchscript         Trace the models using torchscript
ok
/bin/bash: line 32: black: command not found
/bin/bash: line 32: isort: command not found
/bin/bash: line 32: flake8: command not found
 docs/source/benchmarks.rst                         |   2 +-
 examples/benchmarking/run_benchmark.py             |   5 +
 examples/benchmarking/run_benchmark_tf.py          |   5 +
 notebooks/05-benchmark.ipynb                       |  67 ++++++------
 src/transformers/benchmark/benchmark.py            |   2 +-
 src/transformers/benchmark/benchmark_args.py       |   7 +-
 src/transformers/benchmark/benchmark_args_tf.py    |  10 +-
 src/transformers/benchmark/benchmark_args_utils.py | 101 ++++++++++++++++--
 src/transformers/benchmark/benchmark_tf.py         |   2 +-
 src/transformers/benchmark/benchmark_utils.py      |  26 ++---
 tests/test_benchmark.py                            | 115 ++++++++++++++++++++-
 tests/test_benchmark_tf.py                         |   6 ++
 12 files changed, 284 insertions(+), 64 deletions(-)
src/transformers/benchmark/benchmark_args_utils.py:95:        "no_inference",
src/transformers/benchmark/benchmark_args_utils.py:96:        "no_cuda",
src/transformers/benchmark/benchmark_args_utils.py:97:        "no_tpu",
src/transformers/benchmark/benchmark_args_utils.py:98:        "no_speed",
src/transformers/benchmark/benchmark_args_utils.py:99:        "no_memory",
src/transformers/benchmark/benchmark_args_utils.py:100:        "no_env_print",
src/transformers/benchmark/benchmark_args_utils.py:101:        "no_multi_process",
Binary file src/transformers/benchmark/__pycache__/benchmark_args_utils.cpython-38.pyc matches

~~~

**Assistant**

~~~
The benchmark arguments are now all positively formulated: `inference`, `cuda`, `tpu`, `speed`, `memory`, `env_print` and `multi_process`, each defaulting to `True`. Their help texts now read "Whether to …" and say how to switch the option off.

**Tests:** My new tests pass. The same 11 tests in `tests/test_benchmark.py` fail before and after the change, because they download models and there is no network here. To cover real runs, I added one that benchmarks a tiny model built from a local config. TensorFlow isn't installed, so I only checked its argument handling with a stubbed `tf`. `black`, `isort` and `flake8` weren't available, so formatting is unchecked.

**What changes for users**
- **Python:** the old names still work as keywords and as attributes (`no_cuda=True`, `args.no_memory = True`), but give a `FutureWarning`. Passing both forms, such as `no_cuda` and `cuda`, raises a `ValueError`.
- **Command line:** options that default to `True` get a `--no-` flag, so `--no_cuda` becomes `--no-cuda`. The two `run_benchmark` scripts still accept the old spelling, but it is hidden from `--help` and gives no warning.
- **JSON or dict configs:** `HfArgumentParser` silently ignores names it doesn't know, so old `no_...` keys loaded through `parse_json_file` or `parse_dict` no longer have any effect. They need renaming.

**Also fixed**
- Turning TPU off in the TensorFlow arguments used to crash on an unset variable; it now works.
- The benchmark docs told readers to set `no_multi_processing` to `True` for accurate memory results, which was backwards. They now recommend `multi_process=True`.
- The error messages and the benchmark notebook use the new names.

I left `no_log_scale` in `plot_csv_file.py` alone, since it belongs to a separate plotting script. The existing tests still use the old names, so they now also cover the deprecated path and will emit warnings until they are moved over.
~~~

Session completed.
