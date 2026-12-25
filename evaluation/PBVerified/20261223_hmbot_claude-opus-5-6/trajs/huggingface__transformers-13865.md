# huggingface__transformers-13865

Local evaluation result: resolved.

Submitted patch SHA-256: `c621f46c4f9a0ab2eb6d0a1bd6b3a1e99d8089ba6de72e98a70fd92278a220cc`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; cat src/transformers/hf_argparser.py; cat tests/test_hf_argparser.py; python --version; git log --oneline -- src/transformers/hf_argparser.py tests/test_hf_argparser.py
~~~

**Result 1**

~~~
exit code 0, 0.8s
3a8de58c5 Add Mistral GPT-2 Stability Tweaks (#13573)
955fd4fea [docs/gpt-j] fix typo (#13851)
de948350c Delete convert_multiberts_checkpoint_to_pytorch.py (#13852)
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

import dataclasses
import json
import re
import sys
from argparse import ArgumentDefaultsHelpFormatter, ArgumentParser, ArgumentTypeError
from enum import Enum
from pathlib import Path
from typing import Any, Iterable, List, NewType, Optional, Tuple, Union


DataClass = NewType("DataClass", Any)
DataClassType = NewType("DataClassType", Any)


# From https://stackoverflow.com/questions/15008758/parsing-boolean-values-with-argparse
def string_to_bool(v):
    if isinstance(v, bool):
        return v
    if v.lower() in ("yes", "true", "t", "y", "1"):
        return True
    elif v.lower() in ("no", "false", "f", "n", "0"):
        return False
    else:
        raise ArgumentTypeError(
            f"Truthy value expected: got {v} but expected one of yes/no, true/false, t/f, y/n, 1/0 (case insensitive)."
        )


class HfArgumentParser(ArgumentParser):
    """
    This subclass of `argparse.ArgumentParser` uses type hints on dataclasses to generate arguments.

    The class is designed to play well with the native argparse. In particular, you can add more (non-dataclass backed)
    arguments to the parser after initialization and you'll get the output back after parsing as an additional
    namespace. Optional: To create sub argument groups use the `_argument_group_name` attribute in the dataclass.
    """

    dataclass_types: Iterable[DataClassType]

    def __init__(self, dataclass_types: Union[DataClassType, Iterable[DataClassType]], **kwargs):
        """
        Args:
            dataclass_types:
                Dataclass type, or list of dataclass types for which we will "fill" instances with the parsed args.
            kwargs:
                (Optional) Passed to `argparse.ArgumentParser()` in the regular way.
        """
        # To make the default appear when using --help
        if "formatter_class" not in kwargs:
            kwargs["formatter_class"] = ArgumentDefaultsHelpFormatter
        super().__init__(**kwargs)
        if dataclasses.is_dataclass(dataclass_types):
            dataclass_types = [dataclass_types]
        self.dataclass_types = dataclass_types
        for dtype in self.dataclass_types:
            self._add_dataclass_arguments(dtype)

    def _add_dataclass_arguments(self, dtype: DataClassType):
        if hasattr(dtype, "_argument_group_name"):
            parser = self.add_argument_group(dtype._argument_group_name)
        else:
            parser = self
        for field in dataclasses.fields(dtype):
            if not field.init:
                continue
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
                    if (
                        typestring == f"typing.Union[{collection[prim_type]}, NoneType]"
                        or typestring == f"typing.Optional[{collection[prim_type]}]"
                    ):
                        field.type = collection[prim_type]
                if (
                    typestring == f"typing.Union[{prim_type.__name__}, NoneType]"
                    or typestring == f"typing.Optional[{prim_type.__name__}]"
                ):
                    field.type = prim_type

            if isinstance(field.type, type) and issubclass(field.type, Enum):
                kwargs["choices"] = [x.value for x in field.type]
                kwargs["type"] = type(kwargs["choices"][0])
                if field.default is not dataclasses.MISSING:
                    kwargs["default"] = field.default
                else:
                    kwargs["required"] = True
            elif field.type is bool or field.type == Optional[bool]:
                if field.default is True:
                    parser.add_argument(f"--no_{field.name}", action="store_false", dest=field.name, **kwargs)

                # Hack because type=bool in argparse does not behave as we want.
                kwargs["type"] = string_to_bool
                if field.type is bool or (field.default is not None and field.default is not dataclasses.MISSING):
                    # Default value is False if we have no default when of type bool.
                    default = False if field.default is dataclasses.MISSING else field.default
                    # This is the value that will get picked if we don't include --field_name in any way
                    kwargs["default"] = default
                    # This tells argparse we accept 0 or 1 value after --field_name
                    kwargs["nargs"] = "?"
                    # This is the value that will get picked if we do --field_name (without value)

...[5051 characters omitted]...
      return (*outputs,)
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

import argparse
import unittest
from argparse import Namespace
from dataclasses import dataclass, field
from enum import Enum
from typing import List, Optional

from transformers import HfArgumentParser, TrainingArguments
from transformers.hf_argparser import string_to_bool


def list_field(default=None, metadata=None):
    return field(default_factory=lambda: default, metadata=metadata)


@dataclass
class BasicExample:
    foo: int
    bar: float
    baz: str
    flag: bool


@dataclass
class WithDefaultExample:
    foo: int = 42
    baz: str = field(default="toto", metadata={"help": "help message"})


@dataclass
class WithDefaultBoolExample:
    foo: bool = False
    baz: bool = True
    opt: Optional[bool] = None


class BasicEnum(Enum):
    titi = "titi"
    toto = "toto"


@dataclass
class EnumExample:
    foo: BasicEnum = "toto"

    def __post_init__(self):
        self.foo = BasicEnum(self.foo)


@dataclass
class OptionalExample:
    foo: Optional[int] = None
    bar: Optional[float] = field(default=None, metadata={"help": "help message"})
    baz: Optional[str] = None
    ces: Optional[List[str]] = list_field(default=[])
    des: Optional[List[int]] = list_field(default=[])


@dataclass
class ListExample:
    foo_int: List[int] = list_field(default=[])
    bar_int: List[int] = list_field(default=[1, 2, 3])
    foo_str: List[str] = list_field(default=["Hallo", "Bonjour", "Hello"])
    foo_float: List[float] = list_field(default=[0.1, 0.2, 0.3])


@dataclass
class RequiredExample:
    required_list: List[int] = field()
    required_str: str = field()
    required_enum: BasicEnum = field()

    def __post_init__(self):
        self.required_enum = BasicEnum(self.required_enum)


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
        expected.add_argument("--flag", type=string_to_bool, default=False, const=True, nargs="?")
        self.argparsersEqual(parser, expected)

        args = ["--foo", "1", "--baz", "quux", "--bar", "0.5"]
        (example,) = parser.parse_args_into_dataclasses(args, look_for_args_file=False)
        self.assertFalse(example.flag)

    def test_with_default(self):
        parser = HfArgumentParser(WithDefaultExample)

        expected = argparse.ArgumentParser()
        expected.add_argument("--foo", default=42, type=int)
        expected.add_argument("--baz", default="toto", type=str, help="help message")
        self.argparsersEqual(parser, expected)

    def test_with_default_bool(self):
        parser = HfArgumentParser(WithDefaultBoolExample)

        expected = argparse.ArgumentParser()
        expected.add_argument("--foo", type=string_to_bool, default=False, const=True, nargs="?")
        expected.add_argument("--no_baz", action="store_false", dest="baz")
        expected.add_argument("--baz", type=string_to_bool, default=True, const=True, nargs="?")
        expected.add_argument("--opt", type=string_to_bool, default=None)
        self.argparsersEqual(parser, expected)

        args = parser.parse_args([])
        self.assertEqual(args, Namespace(foo=False, baz=True, opt=None))

        args = parser.parse_args(["--foo", "--no_baz"])
        self.assertEqual(args, Namespace(foo=True, baz=False, opt=None))

        args = parser.parse_args(["--foo", "--baz"])
        self.assertEqual(args, Namespace(foo=True, baz=True, opt=None))

        args = parser.parse_args(["--foo", "True", "--baz", "True", "--opt", "True"])
        self.assertEqual(args, Namespace(foo=True, baz=True, opt=True))

        args = parser.parse_args(["--foo", "False", "--baz", "False", "--opt", "False"])
        self.assertEqual(args, Namespace(foo=False, baz=False, opt=False))

    def test_with_enum(self):
        parser = HfArgumentParser(EnumExample)

        expected = argparse.ArgumentParser()
        expected.add_argument("--foo", default="toto", choices=["titi", "toto"], type=str)
        self.argparsersEqual(parser, expected)

        args = parser.parse_args([])
        self.assertEqual(args.foo, "toto")
        enum_ex = parser.parse_args_into_dataclasses([])[0]
        self.assertEqual(enum_ex.foo, BasicEnum.toto)

        args = parser.parse_args(["--foo", "titi"])
        self.assertEqual(args.foo, "titi")
        enum_ex = parser.parse_args_into_dataclasses(["--foo", "titi"])[0]
        self.assertEqual(enum_ex.foo, BasicEnum.titi)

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

        expected = argparse.ArgumentParser()
        expected.add_argument("--foo", default=None, type=int)
        expected.add_argument("--bar", default=None, type=float, help="help message")
        expected.add_argument("--baz", default=None, type=str)
        expected.add_argument("--ces", nargs="+", default=[], type=str)
        expected.add_argument("--des", nargs="+", default=[], type=int)
        self.argparsersEqual(parser, expected)

        args = parser.parse_args([])
        self.assertEqual(args, Namespace(foo=None, bar=None, baz=None, ces=[], des=[]))

        args = parser.parse_args("--foo 12 --bar 3.14 --baz 42 --ces a b c --des 1 2 3".split())
        self.assertEqual(args, Namespace(foo=12, bar=3.14, baz="42", ces=["a", "b", "c"], des=[1, 2, 3]))

    def test_with_required(self):
        parser = HfArgumentParser(RequiredExample)

        expected = argparse.ArgumentParser()
        expected.add_argument("--required_list", nargs="+", type=int, required=True)
        expected.add_argument("--required_str", type=str, required=True)
        expected.add_argument("--required_enum", type=str, choices=["titi", "toto"], required=True)
        self.argparsersEqual(parser, expected)

    def test_parse_dict(self):
        parser = HfArgumentParser(BasicExample)

        args_dict = {
            "foo": 12,
            "bar": 3.14,
            "baz": "42",
            "flag": True,
        }

        parsed_args = parser.parse_dict(args_dict)[0]
        args = BasicExample(**args_dict)
        self.assertEqual(parsed_args, args)

    def test_integration_training_args(self):
        parser = HfArgumentParser(TrainingArguments)
        self.assertIsNotNone(parser)
Python 3.8.20
63f2b9ab3 Print defaults when using --help for scripts (#12930)
c9486fd0f Fix default bool in argparser (#12424)
8994c1e47 Add optional grouped parsers description to HfArgumentParser (#12042)
acc3bd9d2 Enforce string-formatting with f-strings (#10980)
3f1714f8a Adding required flags to non-default arguments in hf_argparser (#10688)
c526bde31 fix typing error for HfArgumentParser for Optional[bool] (#10672)
fa1a8d102 Tentative fix for HFArgumentParser in Python 3.8
7c6d63298 [traner] fix --lr_scheduler_type choices (#9800)
893120fac Allow --arg Value for booleans in HfArgumentParser (#9823)
33b742283 [trainer] remove `--model_parallel` (#9451)
e34e45536 Makes HfArgumentParser compatible with Python 3.9 (#9479)
00aa9dbca Copyright (#8970)
acf56408d Smarter prediction loop and no- -> no_ in console args (#8151)
08f534d2d Doc styling (#8067)
bb9559a7f Don't use `store_xxx` on optional bools (#7786)
1a779ad7e Specify config filename (#6626)
96c3329f1 Fix #6428 (#6437)
838dc06ff parse arguments from dict (#4869)
f9414f755 Tensorflow improvements (#4530)
96f57c9cc [Benchmark] Memory benchmark utils (#4198)
6a1768802 per_device instead of per_gpu/error thrown when argument unknown (#4618)
e4fd5e399 Use with_extension to change the extension (#4203)
b8686174b Merge pull request #3934 from huggingface/examples_args_from_files
dd9d483d0 Trainer (#3800)
b169ac9c2 [examples] Generate argparsers from type hints on dataclasses (#3669)

~~~

#### 2. bash

~~~
cd /testbed; grep -rnE "\-\-no_|HfArgumentParser\b.*no_|\"no_|'no_" --include=*.py --include=*.md --include=*.rst --include=*.mdx --include=*.sh . | grep -v "no_cuda\|no_grad" | head -60
~~~

**Result 2**

~~~
exit code 0, 0.4s
./src/transformers/models/fsmt/convert_fsmt_original_pytorch_checkpoint_to_pytorch.py:199:        "scale_embedding": not args["no_scale_embedding"],
./src/transformers/models/layoutlmv2/modeling_layoutlmv2.py:1150:            >>> processor = LayoutLMv2Processor.from_pretrained('microsoft/layoutlmv2-base-uncased', revision="no_ocr")
./src/transformers/models/mobilebert/modeling_tf_mobilebert.py:108:NORM2FN = {"layer_norm": TFLayerNorm, "no_norm": TFNoNorm}
./src/transformers/models/mobilebert/modeling_mobilebert.py:153:NORM2FN = {"layer_norm": nn.LayerNorm, "no_norm": NoNorm}
./src/transformers/models/mobilebert/configuration_mobilebert.py:85:        normalization_type (:obj:`str`, `optional`, defaults to :obj:`"no_norm"`):
./src/transformers/models/mobilebert/configuration_mobilebert.py:131:        normalization_type="no_norm",
./src/transformers/configuration_utils.py:268:        self.no_repeat_ngram_size = kwargs.pop("no_repeat_ngram_size", 0)
./src/transformers/hf_argparser.py:113:                    parser.add_argument(f"--no_{field.name}", action="store_false", dest=field.name, **kwargs)
./src/transformers/benchmark/benchmark_args_tf.py:36:        "no_inference",
./src/transformers/benchmark/benchmark_args_tf.py:38:        "no_tpu",
./src/transformers/benchmark/benchmark_args_tf.py:39:        "no_speed",
./src/transformers/benchmark/benchmark_args_tf.py:40:        "no_memory",
./src/transformers/benchmark/benchmark_args_tf.py:41:        "no_env_print",
./src/transformers/benchmark/benchmark_args_tf.py:42:        "no_multi_process",
./src/transformers/benchmark/benchmark_args.py:39:        "no_inference",
./src/transformers/benchmark/benchmark_args.py:41:        "no_tpu",
./src/transformers/benchmark/benchmark_args.py:42:        "no_speed",
./src/transformers/benchmark/benchmark_args.py:43:        "no_memory",
./src/transformers/benchmark/benchmark_args.py:44:        "no_env_print",
./src/transformers/benchmark/benchmark_args.py:45:        "no_multi_process",
./src/transformers/benchmark/benchmark_args.py:58:                    f"{deprecated_arg} is depreciated. Please use --no_{positive_arg} or {positive_arg}={kwargs[positive_arg]}"
./docs/source/model_doc/tapas.rst:63:  use the ones with absolute position embeddings by passing in an additional argument ``revision="no_reset"`` when
./docs/source/model_doc/layoutlmv2.rst:184:    processor = LayoutLMv2Processor.from_pretrained("microsoft/layoutlmv2-base-uncased", revision="no_ocr")
./docs/source/model_doc/layoutlmv2.rst:206:    processor = LayoutLMv2Processor.from_pretrained("microsoft/layoutlmv2-base-uncased", revision="no_ocr")
./docs/source/model_doc/layoutlmv2.rst:244:    processor = LayoutLMv2Processor.from_pretrained("microsoft/layoutlmv2-base-uncased", revision="no_ocr")
./docs/source/model_doc/marian.rst:141:     'NORWAY': ['nb_NO', 'nb', 'nn_NO', 'nn', 'nog', 'no_nb', 'no'],
./tests/test_tokenization_common.py:1366:                # RIGHT & LEFT PADDING - Check that nothing is done for 'longest' and 'no_padding'
./tests/test_tokenization_common.py:1481:                # Test 'longest' and 'no_padding' don't do anything
./tests/test_tokenization_common.py:1678:                # check 'no_padding' is unsensitive to a max length
./tests/test_generation_utils.py:92:            "no_repeat_ngram_size": 2,
./tests/test_generation_utils.py:124:                NoRepeatNGramLogitsProcessor(process_kwargs["no_repeat_ngram_size"]),
./tests/test_tokenization_layoutlmv2.py:390:                # Test 'longest' and 'no_padding' don't do anything
./tests/test_tokenization_layoutlmv2.py:867:                # check 'no_padding' is unsensitive to a max length
./tests/test_tokenization_layoutlmv2.py:1108:                # RIGHT & LEFT PADDING - Check that nothing is done for 'longest' and 'no_padding'
./tests/test_hf_argparser.py:129:        expected.add_argument("--no_baz", action="store_false", dest="baz")
./tests/test_hf_argparser.py:137:        args = parser.parse_args(["--foo", "--no_baz"])
./tests/test_tokenization_tapas.py:471:                # Test 'longest' and 'no_padding' don't do anything
./tests/test_tokenization_tapas.py:727:                # check 'no_padding' is unsensitive to a max length
./tests/test_tokenization_tapas.py:942:                # RIGHT & LEFT PADDING - Check that nothing is done for 'longest' and 'no_padding'
./tests/test_modeling_tapas.py:643:        model = TapasForQuestionAnswering.from_pretrained("google/tapas-small-finetuned-sqa", revision="no_reset").to(
./examples/research_projects/seq2seq-distillation/README.md:355:+ Tip: You can get the same simple distillation logic by using `distillation.py --no_teacher ` followed by identical arguments as the ones in `train_distilbart_cnn.sh`.
./examples/research_projects/seq2seq-distillation/_test_seq2seq_examples_multi_gpu.py:42:    "no_teacher": False,
./examples/research_projects/seq2seq-distillation/_test_seq2seq_examples_multi_gpu.py:70:    "no_cache": False,
./examples/research_projects/seq2seq-distillation/_test_seq2seq_examples.py:55:    "no_teacher": False,
./examples/research_projects/seq2seq-distillation/_test_seq2seq_examples.py:83:    "no_cache": False,
./examples/research_projects/seq2seq-distillation/distillation.py:252:    parser.add_argument("--no_teacher", action="store_true", default=False)
./examples/tensorflow/benchmarking/run_benchmark_tf.py:29:        arg_error_msg = "Arg --no_{0} is no longer used, please use --no-{0} instead."
./examples/tensorflow/benchmarking/run_benchmark_tf.py:37:                # arg[5:] removes '--no_'
./examples/tensorflow/question-answering/run_qa.py:598:                {"id": k, "prediction_text": v, "no_answer_probability": 0.0} for k, v in predictions.items()
./examples/flax/question-answering/run_qa.py:661:                {"id": k, "prediction_text": v, "no_answer_probability": 0.0} for k, v in predictions.items()
./examples/pytorch/language-modeling/run_clm_no_trainer.py:180:        "--no_keep_linebreaks", action="store_true", help="Do not keep line breaks when using TXT files."
./examples/pytorch/benchmarking/run_benchmark.py:27:        arg_error_msg = "Arg --no_{0} is no longer used, please use --no-{0} instead."
./examples/pytorch/benchmarking/run_benchmark.py:35:                # arg[5:] removes '--no_'
./examples/pytorch/question-answering/run_qa_beam_search_no_trainer.py:617:                {"id": k, "prediction_text": v, "no_answer_probability": scores_diff_json[k]}
./examples/pytorch/question-answering/run_qa_beam_search.py:586:                {"id": k, "prediction_text": v, "no_answer_probability": scores_diff_json[k]}
./examples/pytorch/question-answering/run_qa_no_trainer.py:622:                {"id": k, "prediction_text": v, "no_answer_probability": 0.0} for k, v in predictions.items()
./examples/pytorch/question-answering/run_qa.py:555:                {"id": k, "prediction_text": v, "no_answer_probability": 0.0} for k, v in predictions.items()
./examples/legacy/run_transfo_xl.py:54:    parser.add_argument("--no_log", action="store_true", help="do not log the eval result")

~~~

#### 3. view

~~~
{
 "path": "src/transformers/hf_argparser.py",
 "start": 72,
 "end": 155
}
~~~

**Result 3**

~~~
src/transformers/hf_argparser.py, lines 72-155 of 232
72	    def _add_dataclass_arguments(self, dtype: DataClassType):
73	        if hasattr(dtype, "_argument_group_name"):
74	            parser = self.add_argument_group(dtype._argument_group_name)
75	        else:
76	            parser = self
77	        for field in dataclasses.fields(dtype):
78	            if not field.init:
79	                continue
80	            field_name = f"--{field.name}"
81	            kwargs = field.metadata.copy()
82	            # field.metadata is not used at all by Data Classes,
83	            # it is provided as a third-party extension mechanism.
84	            if isinstance(field.type, str):
85	                raise ImportError(
86	                    "This implementation is not compatible with Postponed Evaluation of Annotations (PEP 563),"
87	                    "which can be opted in from Python 3.7 with `from __future__ import annotations`."
88	                    "We will add compatibility when Python 3.9 is released."
89	                )
90	            typestring = str(field.type)
91	            for prim_type in (int, float, str):
92	                for collection in (List,):
93	                    if (
94	                        typestring == f"typing.Union[{collection[prim_type]}, NoneType]"
95	                        or typestring == f"typing.Optional[{collection[prim_type]}]"
96	                    ):
97	                        field.type = collection[prim_type]
98	                if (
99	                    typestring == f"typing.Union[{prim_type.__name__}, NoneType]"
100	                    or typestring == f"typing.Optional[{prim_type.__name__}]"
101	                ):
102	                    field.type = prim_type
103
104	            if isinstance(field.type, type) and issubclass(field.type, Enum):
105	                kwargs["choices"] = [x.value for x in field.type]
106	                kwargs["type"] = type(kwargs["choices"][0])
107	                if field.default is not dataclasses.MISSING:
108	                    kwargs["default"] = field.default
109	                else:
110	                    kwargs["required"] = True
111	            elif field.type is bool or field.type == Optional[bool]:
112	                if field.default is True:
113	                    parser.add_argument(f"--no_{field.name}", action="store_false", dest=field.name, **kwargs)
114
115	                # Hack because type=bool in argparse does not behave as we want.
116	                kwargs["type"] = string_to_bool
117	                if field.type is bool or (field.default is not None and field.default is not dataclasses.MISSING):
118	                    # Default value is False if we have no default when of type bool.
119	                    default = False if field.default is dataclasses.MISSING else field.default
120	                    # This is the value that will get picked if we don't include --field_name in any way
121	                    kwargs["default"] = default
122	                    # This tells argparse we accept 0 or 1 value after --field_name
123	                    kwargs["nargs"] = "?"
124	                    # This is the value that will get picked if we do --field_name (without value)
125	                    kwargs["const"] = True
126	            elif (
127	                hasattr(field.type, "__origin__") and re.search(r"^typing\.List\[(.*)\]$", str(field.type)) is not None
128	            ):
129	                kwargs["nargs"] = "+"
130	                kwargs["type"] = field.type.__args__[0]
131	                assert all(
132	                    x == kwargs["type"] for x in field.type.__args__
133	                ), f"{field.name} cannot be a List of mixed types"
134	                if field.default_factory is not dataclasses.MISSING:
135	                    kwargs["default"] = field.default_factory()
136	                elif field.default is dataclasses.MISSING:
137	                    kwargs["required"] = True
138	            else:
139	                kwargs["type"] = field.type
140	                if field.default is not dataclasses.MISSING:
141	                    kwargs["default"] = field.default
142	                elif field.default_factory is not dataclasses.MISSING:
143	                    kwargs["default"] = field.default_factory()
144	                else:
145	                    kwargs["required"] = True
146	            parser.add_argument(field_name, **kwargs)
147
148	    def parse_args_into_dataclasses(
149	        self, args=None, return_remaining_strings=False, look_for_args_file=True, args_filename=None
150	    ) -> Tuple[DataClass, ...]:
151	        """
152	        Parse command-line args into instances of the specified dataclass types.
153
154	        This relies on argparse's `ArgumentParser.parse_known_args`. See the doc at:
155	        docs.python.org/3.7/library/argparse.html#argparse.ArgumentParser.parse_args
~~~

#### 4. bash

~~~
cd /testbed; git show 63f2b9ab3 --stat | head -40; git show c9486fd0f --stat -p -- src/transformers/hf_argparser.py tests | head -120; grep -rn "_argument_group_name" --include=*.py . ; grep -rnE "^    \w+: (Optional\[)?bool\]? = (field\()?(default=)?(True|field)" --include=*.py src | head -30
~~~

**Result 4**

~~~
exit code 0, 0.6s
commit 63f2b9ab33dc0014197221a60a54cac6859845cc
Author: [author removed]
Date:   Wed Jul 28 11:37:20 2021 -0400

    Print defaults when using --help for scripts (#12930)

 src/transformers/hf_argparser.py | 5 ++++-
 1 file changed, 4 insertions(+), 1 deletion(-)
commit c9486fd0f515c38b0a525ceb5348c4b8bf2d4d9c
Author: [author removed]
Date:   Wed Jun 30 07:57:05 2021 -0400

    Fix default bool in argparser (#12424)

    * Fix default bool in argparser

    * Add more to test
---
 src/transformers/hf_argparser.py | 4 ++--
 tests/test_hf_argparser.py       | 6 +++++-
 2 files changed, 7 insertions(+), 3 deletions(-)

diff --git a/src/transformers/hf_argparser.py b/src/transformers/hf_argparser.py
index 176362250..b6f23ec4e 100644
--- a/src/transformers/hf_argparser.py
+++ b/src/transformers/hf_argparser.py
@@ -112,8 +112,8 @@ class HfArgumentParser(ArgumentParser):
                 # Hack because type=bool in argparse does not behave as we want.
                 kwargs["type"] = string_to_bool
                 if field.type is bool or (field.default is not None and field.default is not dataclasses.MISSING):
-                    # Default value is True if we have no default when of type bool.
-                    default = True if field.default is dataclasses.MISSING else field.default
+                    # Default value is False if we have no default when of type bool.
+                    default = False if field.default is dataclasses.MISSING else field.default
                     # This is the value that will get picked if we don't include --field_name in any way
                     kwargs["default"] = default
                     # This tells argparse we accept 0 or 1 value after --field_name
diff --git a/tests/test_hf_argparser.py b/tests/test_hf_argparser.py
index 787990b86..44a52035d 100644
--- a/tests/test_hf_argparser.py
+++ b/tests/test_hf_argparser.py
@@ -106,9 +106,13 @@ class HfArgumentParserTest(unittest.TestCase):
         expected.add_argument("--foo", type=int, required=True)
         expected.add_argument("--bar", type=float, required=True)
         expected.add_argument("--baz", type=str, required=True)
-        expected.add_argument("--flag", type=string_to_bool, default=True, const=True, nargs="?")
+        expected.add_argument("--flag", type=string_to_bool, default=False, const=True, nargs="?")
         self.argparsersEqual(parser, expected)

+        args = ["--foo", "1", "--baz", "quux", "--bar", "0.5"]
+        (example,) = parser.parse_args_into_dataclasses(args, look_for_args_file=False)
+        self.assertFalse(example.flag)
+
     def test_with_default(self):
         parser = HfArgumentParser(WithDefaultExample)

./src/transformers/hf_argparser.py:49:    namespace. Optional: To create sub argument groups use the `_argument_group_name` attribute in the dataclass.
./src/transformers/hf_argparser.py:73:        if hasattr(dtype, "_argument_group_name"):
./src/transformers/hf_argparser.py:74:            parser = self.add_argument_group(dtype._argument_group_name)
src/transformers/models/mbart/modeling_flax_mbart.py:246:    bias: bool = True
src/transformers/models/wav2vec2/modeling_flax_wav2vec2.py:427:    bias: bool = True
src/transformers/models/marian/modeling_flax_marian.py:239:    bias: bool = True
src/transformers/models/albert/modeling_flax_albert.py:589:    add_pooling_layer: bool = True
src/transformers/models/roberta/modeling_flax_roberta.py:612:    add_pooling_layer: bool = True
src/transformers/models/gpt2/modeling_flax_gpt2.py:103:    use_bias: bool = True
src/transformers/models/gpt2/modeling_flax_gpt2.py:123:    causal: bool = True
src/transformers/models/vit/modeling_flax_vit.py:448:    add_pooling_layer: bool = True
src/transformers/models/big_bird/modeling_flax_big_bird.py:1427:    add_pooling_layer: bool = True
src/transformers/models/beit/modeling_flax_beit.py:636:    add_pooling_layer: bool = True
src/transformers/models/bart/modeling_flax_bart.py:235:    bias: bool = True
src/transformers/models/bert/modeling_flax_bert.py:617:    add_pooling_layer: bool = True
src/transformers/models/pegasus/modeling_flax_pegasus.py:239:    bias: bool = True
src/transformers/pipelines/__init__.py:301:    use_fast: bool = True,
src/transformers/tokenization_utils_fast.py:90:    can_save_slow_tokenizer: bool = True
src/transformers/data/datasets/glue.py:56:    overwrite_cache: bool = field(
src/transformers/data/datasets/squad.py:75:    overwrite_cache: bool = field(
src/transformers/data/datasets/squad.py:78:    version_2_with_negative: bool = field(
src/transformers/data/data_collator.py:592:    mlm: bool = True
src/transformers/trainer_callback.py:84:    is_local_process_zero: bool = True
src/transformers/trainer_callback.py:85:    is_world_process_zero: bool = True
src/transformers/training_args.py:384:    overwrite_output_dir: bool = field(
src/transformers/training_args.py:394:    do_train: bool = field(default=False, metadata={"help": "Whether to run training."})
src/transformers/training_args.py:395:    do_eval: bool = field(default=False, metadata={"help": "Whether to run eval on the dev set."})
src/transformers/training_args.py:396:    do_predict: bool = field(default=False, metadata={"help": "Whether to run predictions on the test set."})
src/transformers/training_args.py:401:    prediction_loss_only: bool = field(
src/transformers/training_args.py:472:    log_on_each_node: bool = field(
src/transformers/training_args.py:483:    logging_first_step: bool = field(default=False, metadata={"help": "Log the first global_step"})
src/transformers/training_args.py:500:    save_on_each_node: bool = field(
src/transformers/training_args.py:506:    no_cuda: bool = field(default=False, metadata={"help": "Do not use CUDA even when it is available"})

~~~

**Assistant**

~~~
Argparse fills a shared `dest` from the first action registered. So `--no_x` has to come after `--x`, and its help should show the default False. I'll write the tests first.
~~~

#### 5. edit

~~~
{
 "path": "tests/test_hf_argparser.py",
 "old": "        expected.add_argument(\"--no_baz\", action=\"store_false\", dest=\"baz\")\n        expected.add_argument(\"--baz\", type=string_to_bool, default=True, const=True, nargs=\"?\")\n        expected.add_argument(\"--opt\", type=string_to_bool, default=None)",
 "new": "        expected.add_argument(\"--baz\", type=string_to_bool, default=True, const=True, nargs=\"?\")\n        # A `no_*` argument must come after its regular counterpart: argparse uses the default of the first argument\n        # registered for a given destination.\n        expected.add_argument(\"--no_baz\", action=\"store_false\", default=False, dest=\"baz\")\n        expected.add_argument(\"--opt\", type=string_to_bool, default=None)"
}
~~~

**Result 5**

~~~
Edited tests/test_hf_argparser.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "tests/test_hf_argparser.py",
 "old": "    def test_with_enum(self):",
 "new": "    def test_true_default_bool_help(self):\n        help_message = \"Whether to keep line breaks when using TXT files or not.\"\n\n        @dataclass\n        class PlainExample:\n            keep_linebreaks: bool = field(default=True, metadata={\"help\": help_message})\n\n        @dataclass\n        class OptionalBoolExample:\n            keep_linebreaks: Optional[bool] = field(default=True, metadata={\"help\": help_message})\n\n        @dataclass\n        class GroupedExample:\n            _argument_group_name = \"data\"\n            keep_linebreaks: bool = field(default=True, metadata={\"help\": help_message})\n\n        for dataclass_type in (PlainExample, OptionalBoolExample, GroupedExample):\n            with self.subTest(dataclass_type=dataclass_type.__name__):\n                parser = HfArgumentParser(dataclass_type)\n                help_text = \" \".join(parser.format_help().split())\n                self.assertIn(\n                    f\"--keep_linebreaks [KEEP_LINEBREAKS] {help_message} (default: True) \"\n                    f\"--no_keep_linebreaks {help_message} (default: False)\",\n                    help_text,\n                )\n\n                for args, value in (\n                    ([], True),\n                    ([\"--keep_linebreaks\"], True),\n                    ([\"--keep_linebreaks\", \"False\"], False),\n                    ([\"--no_keep_linebreaks\"], False),\n                ):\n                    (example,) = parser.parse_args_into_dataclasses(args, look_for_args_file=False)\n                    self.assertIs(example.keep_linebreaks, value)\n\n    def test_with_enum(self):"
}
~~~

**Result 6**

~~~
Edited tests/test_hf_argparser.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "tests/test_hf_argparser.py",
 "old": "        parser = HfArgumentParser(TrainingArguments)\n        self.assertIsNotNone(parser)",
 "new": "        parser = HfArgumentParser(TrainingArguments)\n        self.assertIsNotNone(parser)\n\n        args = parser.parse_args([\"--output_dir\", \"out\"])\n        self.assertTrue(args.dataloader_pin_memory)\n        self.assertTrue(args.skip_memory_metrics)\n        args = parser.parse_args([\"--output_dir\", \"out\", \"--no_dataloader_pin_memory\", \"--no_skip_memory_metrics\"])\n        self.assertFalse(args.dataloader_pin_memory)\n        self.assertFalse(args.skip_memory_metrics)"
}
~~~

#### 8. bash

~~~
cd /testbed; python -m pytest -q tests/test_hf_argparser.py 2>&1 | tail -30
~~~

**Result 7**

~~~
Edited tests/test_hf_argparser.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 8**

~~~
exit code 0, 2.6s
    self.assertEqual(xx, yy)
E   AssertionError: {'opt[13 chars] ['--no_baz'], 'dest': 'baz', 'nargs': 0, 'con[104 chars]None} != {'opt[13 chars] ['--baz'], 'dest': 'baz', 'nargs': '?', 'cons[141 chars]None}
E     {'choices': None,
E   -  'const': False,
E   ?           ^^^^
E
E   +  'const': True,
E   ?           ^^^
E
E      'default': True,
E      'dest': 'baz',
E      'help': None,
E      'metavar': None,
E   -  'nargs': 0,
E   ?           ^
E
E   +  'nargs': '?',
E   ?           ^^^
E
E   -  'option_strings': ['--no_baz'],
E   ?                        ---
E
E   +  'option_strings': ['--baz'],
E      'required': False,
E   -  'type': None}
E   +  'type': <function string_to_bool at 0x7fffe85fddc0>}
=========================== short test summary info ============================
FAILED tests/test_hf_argparser.py::HfArgumentParserTest::test_true_default_bool_help
FAILED tests/test_hf_argparser.py::HfArgumentParserTest::test_with_default_bool
2 failed, 8 passed in 0.24s

~~~

**Assistant**

~~~
Both fail for the reason in the issue. Now the fix.
~~~

#### 9. edit

~~~
{
 "path": "src/transformers/hf_argparser.py",
 "old": "                if field.default is True:\n                    parser.add_argument(f\"--no_{field.name}\", action=\"store_false\", dest=field.name, **kwargs)\n\n                # Hack",
 "new": "                # Hack"
}
~~~

**Result 9**

~~~
Edited src/transformers/hf_argparser.py (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "src/transformers/hf_argparser.py",
 "old": "            parser.add_argument(field_name, **kwargs)\n\n    def parse_args_into",
 "new": "            parser.add_argument(field_name, **kwargs)\n\n            # Add a complementary `--no_*` flag for boolean fields that default to True. Both arguments share the same\n            # destination and argparse uses the default of the first one registered, so this has to come AFTER the\n            # regular argument. Its own default is only used for display in the help message.\n            if field.default is True and (field.type is bool or field.type == Optional[bool]):\n                no_kwargs = {**field.metadata, \"default\": False}\n                parser.add_argument(f\"--no_{field.name}\", action=\"store_false\", dest=field.name, **no_kwargs)\n\n    def parse_args_into"
}
~~~

**Result 10**

~~~
Edited src/transformers/hf_argparser.py (1 replacement(s)).
~~~

#### 11. bash

~~~
cd /testbed; python -m pytest -q tests/test_hf_argparser.py tests/test_benchmark.py tests/test_trainer.py 2>&1 | tail -8; python examples/pytorch/language-modeling/run_clm.py -h | grep -A4 -E "^  --(no_)?(keep_line|dataloader_pin|skip_mem)"; black --check -l 119 src/transformers/hf_argparser.py tests/test_hf_argparser.py; flake8 src/transformers/hf_argparser.py tests/test_hf_argparser.py; git status --short
~~~

**Result 11**

~~~
exit code 0, 6.7s
    imports = re.findall("^\s*import\s+(\S+)\s*$", content, flags=re.MULTILINE)

src/transformers/models/auto/dynamic.py:78
  /testbed/src/transformers/models/auto/dynamic.py:78: DeprecationWarning: invalid escape sequence \s
    imports += re.findall("^\s*from\s+(\S+)\s+import", content, flags=re.MULTILINE)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
10 passed, 58 skipped, 2 warnings in 0.95s
None of PyTorch, TensorFlow >= 2.0, or Flax have been found. Models won't be available and only tokenizers, configuration and file/data utilities can be used.
Traceback (most recent call last):
  File "examples/pytorch/language-modeling/run_clm.py", line 61, in <module>
    MODEL_CONFIG_CLASSES = list(MODEL_FOR_CAUSAL_LM_MAPPING.keys())
AttributeError: 'NoneType' object has no attribute 'keys'
Traceback (most recent call last):
  File "/usr/local/bin/black", line 8, in <module>
    sys.exit(patched_main())
  File "/usr/local/lib/python3.8/site-packages/black/__init__.py", line 6985, in patched_main
    patch_click()
  File "/usr/local/lib/python3.8/site-packages/black/__init__.py", line 6974, in patch_click
    from click import _unicodefun  # type: ignore
ImportError: cannot import name '_unicodefun' from 'click' (/usr/local/lib/python3.8/site-packages/click/__init__.py)
/usr/bin/bash: line 1: flake8: command not found
 M src/transformers/hf_argparser.py
 M tests/test_hf_argparser.py

~~~

**Assistant**

~~~
`run_clm.py` needs PyTorch, which isn't installed here, so I'll check the help output through `TrainingArguments` directly.
~~~

#### 12. bash

~~~
cd /testbed; python -c "
from transformers import HfArgumentParser, TrainingArguments
HfArgumentParser(TrainingArguments, prog='x').print_help()" 2>/dev/null | grep -A3 -E "^  --(no_)?(dataloader_pin|skip_mem)"; git diff src
~~~

**Result 12**

~~~
exit code 0, 1.5s
  --dataloader_pin_memory [DATALOADER_PIN_MEMORY]
                        Whether or not to pin memory for DataLoader. (default:
                        True)
  --no_dataloader_pin_memory
                        Whether or not to pin memory for DataLoader. (default:
                        False)
  --skip_memory_metrics [SKIP_MEMORY_METRICS]
                        Whether or not to skip adding of memory profiler
                        reports to metrics. (default: True)
  --no_skip_memory_metrics
                        Whether or not to skip adding of memory profiler
                        reports to metrics. (default: False)
  --use_legacy_prediction_loop [USE_LEGACY_PREDICTION_LOOP]
diff --git a/src/transformers/hf_argparser.py b/src/transformers/hf_argparser.py
index 719780015..616e2d078 100644
--- a/src/transformers/hf_argparser.py
+++ b/src/transformers/hf_argparser.py
@@ -109,9 +109,6 @@ class HfArgumentParser(ArgumentParser):
                 else:
                     kwargs["required"] = True
             elif field.type is bool or field.type == Optional[bool]:
-                if field.default is True:
-                    parser.add_argument(f"--no_{field.name}", action="store_false", dest=field.name, **kwargs)
-
                 # Hack because type=bool in argparse does not behave as we want.
                 kwargs["type"] = string_to_bool
                 if field.type is bool or (field.default is not None and field.default is not dataclasses.MISSING):
@@ -145,6 +142,13 @@ class HfArgumentParser(ArgumentParser):
                     kwargs["required"] = True
             parser.add_argument(field_name, **kwargs)

+            # Add a complementary `--no_*` flag for boolean fields that default to True. Both arguments share the same
+            # destination and argparse uses the default of the first one registered, so this has to come AFTER the
+            # regular argument. Its own default is only used for display in the help message.
+            if field.default is True and (field.type is bool or field.type == Optional[bool]):
+                no_kwargs = {**field.metadata, "default": False}
+                parser.add_argument(f"--no_{field.name}", action="store_false", dest=field.name, **no_kwargs)
+
     def parse_args_into_dataclasses(
         self, args=None, return_remaining_strings=False, look_for_args_file=True, args_filename=None
     ) -> Tuple[DataClass, ...]:

~~~

**Assistant**

~~~
The help output no longer shows `(default: True)` for both `--x` and `--no_x`. The `--no_*` flag now shows `(default: False)` and is listed right after the option it turns off:

```
--dataloader_pin_memory [DATALOADER_PIN_MEMORY]
                      Whether or not to pin memory for DataLoader. (default: True)
--no_dataloader_pin_memory
                      Whether or not to pin memory for DataLoader. (default: False)
```

**Cause:** for every boolean that defaults to `True`, `HfArgumentParser` also adds a `--no_*` flag. That flag showed the main option's default instead of its own.

**Fix:** the change is in `src/transformers/hf_argparser.py`, so it covers every script that uses this parser, not just `run_clm.py`. The `--no_*` flag now has its own default of `False`. It's added after the main option because argparse takes the real default from whichever of the two comes first.

**What stays the same:** parsing works as before. With no flag the value is still `True`, and `--no_x` or `--x False` turns it off. I kept both forms, since neither is deprecated and existing commands may use either. Both still share the same description text, so only the default tells them apart.

**Tests:** I updated `tests/test_hf_argparser.py` with the issue's options, `Optional[bool]` fields and grouped arguments. The two tests that check the help text and argument order failed before the fix, and the whole file passes now.

**Not checked:** I couldn't run `run_clm.py -h` because PyTorch isn't installed here. Instead I checked the real `TrainingArguments` help, plus a test field that copies `keep_linebreaks`. Most of the trainer and benchmark tests I ran were skipped, and `black` and `flake8` don't run in this environment.
~~~

Session completed.
