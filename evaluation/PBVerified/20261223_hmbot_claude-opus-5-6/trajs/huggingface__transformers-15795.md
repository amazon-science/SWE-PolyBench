# huggingface__transformers-15795

Local evaluation result: resolved.

Submitted patch SHA-256: `af7bb9a186fe19efd77c3222206417e620bb5eaf8649645105611699650f832b`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && cat src/transformers/hf_argparser.py; git log --oneline -8 -- src/transformers/hf_argparser.py tests/utils/test_hf_argparser.py; python --version; python -c 'import transformers; print(transformers.__file__)'; grep -n python_requires setup.py
~~~

#### 2. bash

~~~
cd /testbed && cat tests/utils/test_hf_argparser.py; git status --short; grep -rn "from __future__ import annotations\|PEP 563\|postponed" --include=*.py . | head -20; ls /usr/bin/python3* /opt/*/envs 2>/dev/null
~~~

**Result 1**

~~~
exit code 0, 1.8s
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
from copy import copy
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
        self.dataclass_types = list(dataclass_types)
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
                    "This implementation is not compatible with Postponed Evaluation of Annotations (PEP 563), "
                    "which can be opted in from Python 3.7 with `from __future__ import annotations`. "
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

            # A variable to store kwargs for a boolean field, if needed
            # so that we can init a `no_*` complement argument (see below)
            bool_kwargs = {}
            if isinstance(field.type, type) and issubclass(field.type, Enum):
                kwargs["choices"] = [x.value for x in field.type]
                kwargs["type"] = type(kwargs["choices"][0])
                if field.default is not dataclasses.MISSING:
                    kwargs["default"] = field.default
                else:
                    kwargs["required"] = True
            elif field.type is bool or field.type == Optional[bool]:
                # Copy the currect kwargs to use to instantiate a `no_*` complement argument below.
                # We do not init it here because the `no_*` alternative must be instantiated after the real argument
                bool_kwargs = copy(kwargs)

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
                    kwargs["const"] = True
            elif (
                hasattr(field.type, "__origin__")
                and re.search(r"^(typing\.List|list)\[(.*)\]$", str(field.type)) is not None
            ):
                kwargs["nargs"] = "+"
                kwargs["type"] = field.type.__args__[0]
                if not all(x == kwargs["type"] for x in field.type.__args__):
                    raise ValueError(f"{field.name} cannot be a List of mixed types")
                if field.default_factory is not dataclasses.MISSING:
                    kwargs["default"] = field.default_factory()
                elif field.default is dataclasses.MISSING:
                    kwargs["required"] = True
            else:
                kwargs["type"] = field.type
                if field.default is not dataclasses.MISSING:
                    kwargs["default"] = field.default
                elif field.default_factory is not dataclasses.MISSING:
                    kwargs["default"] = field.default_factory()
                else:
                    kwargs["required"] = True
            parser.add_argument(field_name, **kwargs)

            # Add a complement `no_*` argument for a boolean field AFTER the initial field has already been added.
            # Order is important for arguments with the same destination!
            # We use a copy of earlier kwargs because the original kwargs have changed a lot before reaching down
            # here and we do not need those changes/additional keys.
            if field.default is True and (field.type is bool or field.type == Optional[bool]):
                bool_kwargs["default"] = False
                parser.add_argument(f"--no_{field.name}", action="store_false", dest=field.name, **bool_kwargs)

    def parse_args_into_dataclasses(
        self, args=None, return_remaining_strings=False, look_for_args_file=True, args_filename=None
    ) -> Tuple[DataClass, ...]:
        """
        Parse command-line args into instances of the specified dataclass types.

        This relies on argparse's `ArgumentParser.parse_known_args`. See the doc at:
        docs.python.org/3.7/library/argparse.html#argparse.ArgumentParser.parse_args

        Args:
            args:
                List of strings to parse. The default is taken from sys.argv. (same as argparse.ArgumentParser)
            return_remaining_strings:
                If true, also return a list of remaining argument strings.
            look_for_args_file:
                If true, will look for a ".args" file with the same base name as the entry point script for this
                process, and will append its potential content to the command line args.
            args_filename:
                If not None, will uses this file instead of the ".args" file specified in the previous argument.

        Returns:
            Tuple consisting of:

                - the dataclass instances in the same order as they were passed to the initializer.abspath
                - if applicable, an additional namespace for more (non-dataclass backed) arguments added to the parser
                  after initialization.
                - The potential list of remaining argument strings. (same as argparse.ArgumentParser.parse_known_args)
        """
        if args_filename or (look_for_args_file and len(sys.argv)):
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
            keys = {f.name for f in dataclasses.fields(dtype) if f.init}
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
        Alternative helper method that does not use `argparse` at all, instead loading a json file and populating the
        dataclass types.
        """
        data = json.loads(Path(json_file).read_text())
        outputs = []
        for dtype in self.dataclass_types:
            keys = {f.name for f in dataclasses.fields(dtype) if f.init}
            inputs = {k: v for k, v in data.items() if k in keys}
            obj = dtype(**inputs)
            outputs.append(obj)
        return (*outputs,)

    def parse_dict(self, args: dict) -> Tuple[DataClass, ...]:
        """
        Alternative helper method that does not use `argparse` at all, instead uses a dict and populating the dataclass
        types.
        """
        outputs = []
        for dtype in self.dataclass_types:
            keys = {f.name for f in dataclasses.fields(dtype) if f.init}
            inputs = {k: v for k, v in args.items() if k in keys}
            obj = dtype(**inputs)
            outputs.append(obj)
        return (*outputs,)
544fd9876 Support modern list type hints in HfArgumentParser (#15951)
29c10a41d [Test refactor 1/5] Per-folder tests reorganization (#15725)
05a12a090 Fix `HfArgumentParser` when passing a generator (#15758)
7af55d3a1 Replace assertion with ValueError exception (#14098)
57420b103 Add missing whitespace to multiline strings (#13916)
12b4d66a8 Update no_* argument (HfArgumentParser) (#13865)
63f2b9ab3 Print defaults when using --help for scripts (#12930)
c9486fd0f Fix default bool in argparser (#12424)
Python 3.10.18
/testbed/src/transformers/__init__.py
401:    python_requires=">=3.6.0",

~~~

**Result 2**

~~~
exit code 2, 0.8s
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
        expected.add_argument("--baz", type=string_to_bool, default=True, const=True, nargs="?")
        # A boolean no_* argument always has to come after its "default: True" regular counter-part
        # and its default must be set to False
        expected.add_argument("--no_baz", action="store_false", default=False, dest="baz")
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
./src/transformers/hf_argparser.py:87:                    "This implementation is not compatible with Postponed Evaluation of Annotations (PEP 563), "
./src/transformers/hf_argparser.py:88:                    "which can be opted in from Python 3.7 with `from __future__ import annotations`. "

~~~

**Assistant**

~~~
I'll look for other code that reads dataclass field types, then write the tests before the fix.
~~~

#### 3. bash

~~~
cd /testbed && grep -rnE "\.type\b.*(fields|Optional)|field\.type|f\.type|get_type_hints" --include=*.py src tests examples utils templates | head -20; grep -rln "HfArgumentParser(" --include=*.py src tests examples | head -60; grep -rn "HfArgumentParser" docs/source --include=*.mdx -l | head; git show 544fd9876 --stat | cat
~~~

**Result 3**

~~~
exit code 0, 0.6s
src/transformers/models/squeezebert/configuration_squeezebert.py:141:        self.type_vocab_size = type_vocab_size
src/transformers/models/nystromformer/configuration_nystromformer.py:127:        self.type_vocab_size = type_vocab_size
src/transformers/models/layoutlm/modeling_tf_layoutlm.py:66:        self.type_vocab_size = config.type_vocab_size
src/transformers/models/layoutlm/modeling_tf_layoutlm.py:85:                shape=[self.type_vocab_size, self.hidden_size],
src/transformers/models/realm/configuration_realm.py:167:        self.type_vocab_size = type_vocab_size
src/transformers/models/roformer/modeling_tf_roformer.py:140:        self.type_vocab_size = config.type_vocab_size
src/transformers/models/roformer/modeling_tf_roformer.py:157:                shape=[self.type_vocab_size, self.embedding_size],
src/transformers/models/roformer/configuration_roformer.py:129:        self.type_vocab_size = type_vocab_size
src/transformers/models/ibert/configuration_ibert.py:123:        self.type_vocab_size = type_vocab_size
src/transformers/models/fnet/configuration_fnet.py:118:        self.type_vocab_size = type_vocab_size
src/transformers/models/yoso/configuration_yoso.py:137:        self.type_vocab_size = type_vocab_size
src/transformers/models/lxmert/modeling_tf_lxmert.py:187:        self.type_vocab_size = config.type_vocab_size
src/transformers/models/lxmert/modeling_tf_lxmert.py:205:                shape=[self.type_vocab_size, self.hidden_size],
src/transformers/models/lxmert/configuration_lxmert.py:155:        self.type_vocab_size = type_vocab_size
src/transformers/models/albert/modeling_tf_albert.py:121:        self.type_vocab_size = config.type_vocab_size
src/transformers/models/albert/modeling_tf_albert.py:139:                shape=[self.type_vocab_size, self.embedding_size],
src/transformers/models/albert/configuration_albert.py:151:        self.type_vocab_size = type_vocab_size
src/transformers/models/roberta/modeling_tf_roberta.py:86:        self.type_vocab_size = config.type_vocab_size
src/transformers/models/roberta/modeling_tf_roberta.py:104:                shape=[self.type_vocab_size, self.hidden_size],
src/transformers/models/splinter/configuration_splinter.py:124:        self.type_vocab_size = type_vocab_size
src/transformers/hf_argparser.py
tests/utils/test_hf_argparser.py
tests/trainer/test_trainer_distributed.py
tests/trainer/test_trainer_tpu.py
tests/sagemaker/scripts/pytorch/run_glue_model_parallelism.py
examples/research_projects/rag-end2end-retriever/use_own_knowledge_dataset.py
examples/research_projects/wav2vec2/run_pretrain.py
examples/research_projects/wav2vec2/run_common_voice.py
examples/research_projects/wav2vec2/run_asr.py
examples/research_projects/adversarial/run_hans.py
examples/research_projects/robust-speech-event/run_speech_recognition_ctc_bnb.py
examples/research_projects/robust-speech-event/run_speech_recognition_ctc_streaming.py
examples/research_projects/codeparrot/scripts/bpe_training.py
examples/research_projects/codeparrot/scripts/validation_loss.py
examples/research_projects/codeparrot/scripts/human_eval.py
examples/research_projects/codeparrot/scripts/codeparrot_training.py
examples/research_projects/codeparrot/scripts/preprocessing.py
examples/research_projects/codeparrot/scripts/initialize_model.py
examples/research_projects/xtreme-s/run_xtreme_s.py
examples/research_projects/mlm_wwm/run_mlm_wwm.py
examples/research_projects/performer/run_mlm_performer.py
examples/research_projects/rag/use_own_knowledge_dataset.py
examples/research_projects/zero-shot-distillation/distill_classifier.py
examples/research_projects/jax-projects/model_parallel/run_clm_mp.py
examples/research_projects/jax-projects/wav2vec2/run_wav2vec2_pretrain_flax.py
examples/research_projects/jax-projects/hybrid_clip/run_hybrid_clip.py
examples/research_projects/jax-projects/dataset-streaming/run_mlm_flax_stream.py
examples/research_projects/quantization-qdqbert/run_quant_qa.py
examples/tensorflow/multiple-choice/run_swag.py
examples/tensorflow/text-classification/run_text_classification.py
examples/tensorflow/text-classification/run_glue.py
examples/tensorflow/language-modeling/run_clm.py
examples/tensorflow/language-modeling/run_mlm.py
examples/tensorflow/benchmarking/run_benchmark_tf.py
examples/tensorflow/benchmarking/plot_csv_file.py
examples/tensorflow/token-classification/run_ner.py
examples/tensorflow/question-answering/run_qa.py
examples/tensorflow/summarization/run_summarization.py
examples/tensorflow/translation/run_translation.py
examples/flax/text-classification/run_flax_glue.py
examples/flax/language-modeling/run_mlm_flax.py
examples/flax/language-modeling/run_clm_flax.py
examples/flax/language-modeling/run_t5_mlm_flax.py
examples/flax/vision/run_image_classification.py
examples/flax/token-classification/run_flax_ner.py
examples/flax/image-captioning/run_image_captioning_flax.py
examples/flax/image-captioning/create_model_from_encoder_decoder_models.py
examples/flax/question-answering/run_qa.py
examples/flax/summarization/run_summarization_flax.py
examples/pytorch/multiple-choice/run_swag.py
examples/pytorch/text-classification/run_xnli.py
examples/pytorch/text-classification/run_glue.py
examples/pytorch/image-classification/run_image_classification.py
examples/pytorch/contrastive-image-text/run_clip.py
examples/pytorch/speech-recognition/run_speech_recognition_ctc.py
examples/pytorch/speech-recognition/run_speech_recognition_seq2seq.py
examples/pytorch/audio-classification/run_audio_classification.py
examples/pytorch/language-modeling/run_clm.py
examples/pytorch/language-modeling/run_mlm.py
examples/pytorch/language-modeling/run_plm.py
docs/source/testing.mdx
docs/source/internal/trainer_utils.mdx
commit 544fd9876b3cea64b83e7eeb8e57501cc464b764
Author: [author removed]
Date:   Mon Mar 7 16:22:48 2022 +0100

    Support modern list type hints in HfArgumentParser (#15951)

    * Support modern list type hint in HfArgumentParser

    * Fix formatting with black

 src/transformers/hf_argparser.py | 3 ++-
 1 file changed, 2 insertions(+), 1 deletion(-)

~~~

#### 4. create

~~~
{
 "path": "/testbed/tests/utils/test_hf_argparser_pep_563.py",
 "content": "# Copyright 2022 The HuggingFace Team. All rights reserved.\n#\n# Licensed under the Apache License, Version 2.0 (the \"License\");\n# you may not use this file except in compliance with the License.\n# You may obtain a copy of the License at\n#\n#     http://www.apache.org/licenses/LICENSE-2.0\n#\n# Unless required by applicable law or agreed to in writing, software\n# distributed under the License is distributed on an \"AS IS\" BASIS,\n# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n# See the License for the specific language governing permissions and\n# limitations under the License.\n\n# This import turns every annotation of this file into a string (PEP 563), do not remove it.\nfrom __future__ import annotations\n\nimport argparse\nimport dataclasses\nimport sys\nimport unittest\nfrom argparse import Namespace\nfrom dataclasses import dataclass, field\nfrom enum import Enum\nfrom typing import List, Optional\n\nfrom transformers import HfArgumentParser, TrainingArguments\nfrom transformers.hf_argparser import string_to_bool\n\n\ndef list_field(default=None, metadata=None):\n    return field(default_factory=lambda: default, metadata=metadata)\n\n\nclass BasicEnum(Enum):\n    titi = \"titi\"\n    toto = \"toto\"\n\n\n@dataclass\nclass BasicExample:\n    foo: int\n    bar: float\n    baz: str\n    flag: bool\n\n\n@dataclass\nclass WithDefaultExample:\n    foo: int = 42\n    baz: str = field(default=\"toto\", metadata={\"help\": \"help message\"})\n\n\n@dataclass\nclass WithDefaultBoolExample:\n    foo: bool = False\n    baz: bool = True\n    opt: Optional[bool] = None\n\n\n@dataclass\nclass EnumExample:\n    foo: BasicEnum = \"toto\"\n    opt: Optional[BasicEnum] = None\n\n\n@dataclass\nclass OptionalExample:\n    foo: Optional[int] = None\n    bar: Optional[float] = field(default=None, metadata={\"help\": \"help message\"})\n    baz: Optional[str] = None\n    ces: Optional[List[str]] = list_field(default=[])\n    des: Optional[List[int]] = list_field(default=[])\n\n\n@dataclass\nclass ListExample:\n    foo_int: List[int] = list_field(default=[])\n    foo_str: List[str] = list_field(default=[\"Hallo\", \"Bonjour\", \"Hello\"])\n    foo_float: List[float] = list_field(default=[0.1, 0.2, 0.3])\n\n\n@dataclass\nclass RequiredExample:\n    required_list: List[int] = field()\n    required_str: str = field()\n    required_enum: BasicEnum = field()\n\n\n@dataclass\nclass BuiltinGenericExample:\n    foo: list[int] = list_field(default=[1])\n    bar: Optional[list[str]] = None\n\n\n@dataclass\nclass UnionOperatorExample:\n    foo: int | None = None\n    bar: None | float = None\n    ces: List[str] | None = None\n    des: list[int] | None = None\n    enum: BasicEnum | None = None\n    opt: bool | None = None\n    flag: bool | None = True\n\n\n@dataclass\nclass PostponedTrainingArguments(TrainingArguments):\n    extra: Optional[int] = None\n\n\nclass HfArgumentParserPep563Test(unittest.TestCase):\n    def argparsersEqual(self, a: argparse.ArgumentParser, b: argparse.ArgumentParser) -> bool:\n        self.assertEqual(len(a._actions), len(b._actions))\n        for x, y in zip(a._actions, b._actions):\n            xx = {k: v for k, v in vars(x).items() if k != \"container\"}\n            yy = {k: v for k, v in vars(y).items() if k != \"container\"}\n            self.assertEqual(xx, yy)\n\n    def test_annotations_are_postponed(self):\n        self.assertEqual([f.type for f in dataclasses.fields(BasicExample)], [\"int\", \"float\", \"str\", \"bool\"])\n\n    def test_basic(self):\n        expected = argparse.ArgumentParser()\n        expected.add_argument(\"--foo\", type=int, required=True)\n        expected.add_argument(\"--bar\", type=float, required=True)\n        expected.add_argument(\"--baz\", type=str, required=True)\n        expected.add_argument(\"--flag\", type=string_to_bool, default=False, const=True, nargs=\"?\")\n        # The same dataclass can be used for several parsers\n        for _ in range(2):\n            parser = HfArgumentParser(BasicExample)\n            self.argparsersEqual(parser, expected)\n\n        args = [\"--foo\", \"1\", \"--baz\", \"quux\", \"--bar\", \"0.5\"]\n        (example,) = parser.parse_args_into_dataclasses(args, look_for_args_file=False)\n        self.assertEqual(example, BasicExample(foo=1, bar=0.5, baz=\"quux\", flag=False))\n\n    def test_with_default(self):\n        expected = argparse.ArgumentParser()\n        expected.add_argument(\"--foo\", default=42, type=int)\n        expected.add_argument(\"--baz\", default=\"toto\", type=str, help=\"help message\")\n        self.argparsersEqual(HfArgumentParser(WithDefaultExample), expected)\n\n    def test_with_default_bool(self):\n        expected = argparse.ArgumentParser()\n        expected.add_argument(\"--foo\", type=string_to_bool, default=False, const=True, nargs=\"?\")\n        expected.add_argument(\"--baz\", type=string_to_bool, default=True, const=True, nargs=\"?\")\n        expected.add_argument(\"--no_baz\", action=\"store_false\", default=False, dest=\"baz\")\n        expected.add_argument(\"--opt\", type=string_to_bool, default=None)\n        self.argparsersEqual(HfArgumentParser(WithDefaultBoolExample), expected)\n\n    def test_with_enum(self):\n        expected = argparse.ArgumentParser()\n        expected.add_argument(\"--foo\", default=\"toto\", choices=[\"titi\", \"toto\"], type=str)\n        expected.add_argument(\"--opt\", default=None, choices=[\"titi\", \"toto\"], type=str)\n        self.argparsersEqual(HfArgumentParser(EnumExample), expected)\n\n    def test_with_list(self):\n        expected = argparse.ArgumentParser()\n        expected.add_argument(\"--foo_int\", nargs=\"+\", default=[], type=int)\n        expected.add_argument(\"--foo_str\", nargs=\"+\", default=[\"Hallo\", \"Bonjour\", \"Hello\"], type=str)\n        expected.add_argument(\"--foo_float\", nargs=\"+\", default=[0.1, 0.2, 0.3], type=float)\n        self.argparsersEqual(HfArgumentParser(ListExample), expected)\n\n    def test_with_optional(self):\n        parser = HfArgumentParser(OptionalExample)\n\n        expected = argparse.ArgumentParser()\n        expected.add_argument(\"--foo\", default=None, type=int)\n        expected.add_argument(\"--bar\", default=None, type=float, help=\"help message\")\n        expected.add_argument(\"--baz\", default=None, type=str)\n        expected.add_argument(\"--ces\", nargs=\"+\", default=[], type=str)\n        expected.add_argument(\"--des\", nargs=\"+\", default=[], type=int)\n        self.argparsersEqual(parser, expected)\n\n        args = parser.parse_args(\"--foo 12 --bar 3.14 --baz 42 --ces a b c --des 1 2 3\".split())\n        self.assertEqual(args, Namespace(foo=12, bar=3.14, baz=\"42\", ces=[\"a\", \"b\", \"c\"], des=[1, 2, 3]))\n\n    def test_with_required(self):\n        expected = argparse.ArgumentParser()\n        expected.add_argument(\"--required_list\", nargs=\"+\", type=int, required=True)\n        expected.add_argument(\"--required_str\", type=str, required=True)\n        expected.add_argument(\"--required_enum\", type=str, choices=[\"titi\", \"toto\"], required=True)\n        self.argparsersEqual(HfArgumentParser(RequiredExample), expected)\n\n    @unittest.skipIf(sys.version_info < (3, 9), \"`list[int]` can only be evaluated from Python 3.9\")\n    def test_with_builtin_generic(self):\n        expected = argparse.ArgumentParser()\n        expected.add_argument(\"--foo\", nargs=\"+\", default=[1], type=int)\n        expected.add_argument(\"--bar\", nargs=\"+\", type=str)\n        self.argparsersEqual(HfArgumentParser(BuiltinGenericExample), expected)\n\n    @unittest.skipIf(sys.version_info < (3, 10), \"`X | Y` can only be evaluated from Python 3.10\")\n    def test_with_union_operator(self):\n        expected = argparse.ArgumentParser()\n        expected.add_argument(\"--foo\", default=None, type=int)\n        expected.add_argument(\"--bar\", default=None, type=float)\n        expected.add_argument(\"--ces\", nargs=\"+\", type=str)\n        expected.add_argument(\"--des\", nargs=\"+\", type=int)\n        expected.add_argument(\"--enum\", default=None, choices=[\"titi\", \"toto\"], type=str)\n        expected.add_argument(\"--opt\", type=string_to_bool, default=None)\n        expected.add_argument(\"--flag\", type=string_to_bool, default=True, const=True, nargs=\"?\")\n        expected.add_argument(\"--no_flag\", action=\"store_false\", default=False, dest=\"flag\")\n        self.argparsersEqual(HfArgumentParser(UnionOperatorExample), expected)\n\n    def test_parse_dict(self):\n        args_dict = {\"foo\": 12, \"bar\": 3.14, \"baz\": \"42\", \"flag\": True}\n        parsed_args = HfArgumentParser(BasicExample).parse_dict(args_dict)[0]\n        self.assertEqual(parsed_args, BasicExample(**args_dict))\n\n    def test_unresolvable_annotation(self):\n        class LocalEnum(Enum):\n            a = \"a\"\n\n        @dataclass\n        class LocalExample:\n            foo: LocalEnum = \"a\"\n\n        with self.assertRaisesRegex(RuntimeError, \"LocalEnum\"):\n            HfArgumentParser(LocalExample)\n\n    def test_integration_training_args(self):\n        # Fields inherited from a class of another module\n        parser = HfArgumentParser(PostponedTrainingArguments)\n        args = parser.parse_args([\"--output_dir\", \"out\", \"--extra\", \"3\", \"--max_steps\", \"5\"])\n        self.assertEqual((args.output_dir, args.extra, args.max_steps), (\"out\", 3, 5))\n"
}
~~~

**Result 4**

~~~
Created /testbed/tests/utils/test_hf_argparser_pep_563.py. (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. edit

~~~
{
 "path": "/testbed/tests/utils/test_hf_argparser.py",
 "old": "class HfArgumentParserTest(unittest.TestCase):",
 "new": "@dataclass\nclass StringLiteralAnnotationExample:\n    foo: int\n    required_enum: \"BasicEnum\" = field()\n    opt: \"Optional[bool]\" = None\n    baz: \"str\" = field(default=\"toto\", metadata={\"help\": \"help message\"})\n    foo_str: \"List[str]\" = list_field(default=[\"Hallo\", \"Bonjour\", \"Hello\"])\n    nested: Optional[\"BasicEnum\"] = None\n\n\nclass HfArgumentParserTest(unittest.TestCase):"
}
~~~

**Result 5**

~~~
Edited /testbed/tests/utils/test_hf_argparser.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "/testbed/tests/utils/test_hf_argparser.py",
 "old": "    def test_parse_dict(self):",
 "new": "    def test_with_string_literal_annotation(self):\n        parser = HfArgumentParser(StringLiteralAnnotationExample)\n\n        expected = argparse.ArgumentParser()\n        expected.add_argument(\"--foo\", type=int, required=True)\n        expected.add_argument(\"--required_enum\", type=str, choices=[\"titi\", \"toto\"], required=True)\n        expected.add_argument(\"--opt\", type=string_to_bool, default=None)\n        expected.add_argument(\"--baz\", default=\"toto\", type=str, help=\"help message\")\n        expected.add_argument(\"--foo_str\", nargs=\"+\", default=[\"Hallo\", \"Bonjour\", \"Hello\"], type=str)\n        expected.add_argument(\"--nested\", type=str, choices=[\"titi\", \"toto\"], default=None)\n        self.argparsersEqual(parser, expected)\n\n    def test_unresolvable_annotation_of_non_argument(self):\n        # Only the fields that become arguments need a type that can be resolved\n        @dataclass\n        class Example:\n            foo: Optional[int] = None\n            cache: \"NotDefinedAnywhere\" = field(default=None, init=False)  # noqa: F821\n\n        expected = argparse.ArgumentParser()\n        expected.add_argument(\"--foo\", default=None, type=int)\n        self.argparsersEqual(HfArgumentParser(Example), expected)\n\n    def test_parse_dict(self):"
}
~~~

**Result 6**

~~~
Edited /testbed/tests/utils/test_hf_argparser.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
cd /testbed && python -m pytest -q tests/utils/test_hf_argparser.py tests/utils/test_hf_argparser_pep_563.py 2>&1 | tail -30
~~~

**Result 7**

~~~
exit code 0, 29.9s
            if not field.init:
                continue
            field_name = f"--{field.name}"
            kwargs = field.metadata.copy()
            # field.metadata is not used at all by Data Classes,
            # it is provided as a third-party extension mechanism.
            if isinstance(field.type, str):
>               raise ImportError(
                    "This implementation is not compatible with Postponed Evaluation of Annotations (PEP 563), "
                    "which can be opted in from Python 3.7 with `from __future__ import annotations`. "
                    "We will add compatibility when Python 3.9 is released."
                )
E               ImportError: This implementation is not compatible with Postponed Evaluation of Annotations (PEP 563), which can be opted in from Python 3.7 with `from __future__ import annotations`. We will add compatibility when Python 3.9 is released.

src/transformers/hf_argparser.py:86: ImportError
=========================== short test summary info ============================
FAILED tests/utils/test_hf_argparser.py::HfArgumentParserTest::test_with_string_literal_annotation
FAILED tests/utils/test_hf_argparser_pep_563.py::HfArgumentParserPep563Test::test_basic
FAILED tests/utils/test_hf_argparser_pep_563.py::HfArgumentParserPep563Test::test_integration_training_args
FAILED tests/utils/test_hf_argparser_pep_563.py::HfArgumentParserPep563Test::test_parse_dict
FAILED tests/utils/test_hf_argparser_pep_563.py::HfArgumentParserPep563Test::test_unresolvable_annotation
FAILED tests/utils/test_hf_argparser_pep_563.py::HfArgumentParserPep563Test::test_with_builtin_generic
FAILED tests/utils/test_hf_argparser_pep_563.py::HfArgumentParserPep563Test::test_with_default
FAILED tests/utils/test_hf_argparser_pep_563.py::HfArgumentParserPep563Test::test_with_default_bool
FAILED tests/utils/test_hf_argparser_pep_563.py::HfArgumentParserPep563Test::test_with_enum
FAILED tests/utils/test_hf_argparser_pep_563.py::HfArgumentParserPep563Test::test_with_list
FAILED tests/utils/test_hf_argparser_pep_563.py::HfArgumentParserPep563Test::test_with_optional
FAILED tests/utils/test_hf_argparser_pep_563.py::HfArgumentParserPep563Test::test_with_required
FAILED tests/utils/test_hf_argparser_pep_563.py::HfArgumentParserPep563Test::test_with_union_operator
13 failed, 11 passed in 2.46s

~~~

**Assistant**

~~~
The new tests fail for the issue's reason, so I'll make the fix now.
~~~

#### 8. bash

~~~
cd /testbed && grep -n "field.type" src/transformers/hf_argparser.py; sed -n 15,60p docs/source/internal/trainer_utils.mdx; cat .circleci/config.yml | grep -n "python:3" | sort | uniq -c | head -4
~~~

**Result 8**

~~~
exit code 0, 0.4s
85:            if isinstance(field.type, str):
91:            typestring = str(field.type)
98:                        field.type = collection[prim_type]
103:                    field.type = prim_type
108:            if isinstance(field.type, type) and issubclass(field.type, Enum):
109:                kwargs["choices"] = [x.value for x in field.type]
115:            elif field.type is bool or field.type == Optional[bool]:
122:                if field.type is bool or (field.default is not None and field.default is not dataclasses.MISSING):
132:                hasattr(field.type, "__origin__")
133:                and re.search(r"^(typing\.List|list)\[(.*)\]$", str(field.type)) is not None
136:                kwargs["type"] = field.type.__args__[0]
137:                if not all(x == kwargs["type"] for x in field.type.__args__):
144:                kwargs["type"] = field.type
157:            if field.default is True and (field.type is bool or field.type == Optional[bool]):
This page lists all the utility functions used by [`Trainer`].

Most of those are only useful if you are studying the code of the Trainer in the library.

## Utilities

[[autodoc]] EvalPrediction

[[autodoc]] IntervalStrategy

[[autodoc]] set_seed

[[autodoc]] torch_distributed_zero_first

## Callbacks internals

[[autodoc]] trainer_callback.CallbackHandler

## Distributed Evaluation

[[autodoc]] trainer_pt_utils.DistributedTensorGatherer

## Distributed Evaluation

[[autodoc]] HfArgumentParser

## Debug Utilities

[[autodoc]] debug_utils.DebugUnderflowOverflow
      1 106:            - image: circleci/python:3.7
      1 139:            - image: circleci/python:3.6
      1 176:            - image: circleci/python:3.6
      1 208:            - image: circleci/python:3.7

~~~

#### 9. edit

~~~
{
 "path": "/testbed/src/transformers/hf_argparser.py",
 "old": "            if isinstance(field.type, str):\n                raise ImportError(\n                    \"This implementation is not compatible with Postponed Evaluation of Annotations (PEP 563), \"\n                    \"which can be opted in from Python 3.7 with `from __future__ import annotations`. \"\n                    \"We will add compatibility when Python 3.9 is released.\"\n                )\n            typestring = str(field.type)\n            for prim_type in (int, float, str):\n                for collection in (List,):\n                    if (\n                        typestring == f\"typing.Union[{collection[prim_type]}, NoneType]\"\n                        or typestring == f\"typing.Optional[{collection[prim_type]}]\"\n                    ):\n                        field.type = collection[prim_type]\n                if (\n                    typestring == f\"typing.Union[{prim_type.__name__}, NoneType]\"\n                    or typestring == f\"typing.Optional[{prim_type.__name__}]\"\n                ):\n                    field.type = prim_type\n\n            # A variable to store kwargs for a boolean field, if needed\n            # so that we can init a `no_*` complement argument (see below)\n            bool_kwargs = {}\n            if isinstance(field.type, type) and issubclass(field.type, Enum):\n                kwargs[\"choices\"] = [x.value for x in field.type]",
 "new": "            field_type = _unwrap_optional(field_types[field.name])\n\n            # A variable to store kwargs for a boolean field, if needed\n            # so that we can init a `no_*` complement argument (see below)\n            bool_kwargs = {}\n            if isinstance(field_type, type) and issubclass(field_type, Enum):\n                kwargs[\"choices\"] = [x.value for x in field_type]"
}
~~~

**Result 9**

~~~
Edited /testbed/src/transformers/hf_argparser.py (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/src/transformers/hf_argparser.py",
 "old": "            elif field.type is bool or field.type == Optional[bool]:\n                # Copy",
 "new": "            elif field_type is bool or field_type == Optional[bool]:\n                # Copy"
}
~~~

**Result 10**

~~~
Edited /testbed/src/transformers/hf_argparser.py (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/src/transformers/hf_argparser.py",
 "old": "                if field.type is bool or (field.default is not None",
 "new": "                if field_type is bool or (field.default is not None"
}
~~~

**Result 11**

~~~
Edited /testbed/src/transformers/hf_argparser.py (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/src/transformers/hf_argparser.py",
 "old": "                hasattr(field.type, \"__origin__\")\n                and re.search(r\"^(typing\\.List|list)\\[(.*)\\]$\", str(field.type)) is not None\n            ):\n                kwargs[\"nargs\"] = \"+\"\n                kwargs[\"type\"] = field.type.__args__[0]\n                if not all(x == kwargs[\"type\"] for x in field.type.__args__):",
 "new": "                hasattr(field_type, \"__origin__\")\n                and re.search(r\"^(typing\\.List|list)\\[(.*)\\]$\", str(field_type)) is not None\n            ):\n                kwargs[\"nargs\"] = \"+\"\n                kwargs[\"type\"] = field_type.__args__[0]\n                if not all(x == kwargs[\"type\"] for x in field_type.__args__):"
}
~~~

**Result 12**

~~~
Edited /testbed/src/transformers/hf_argparser.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/transformers/hf_argparser.py",
 "old": "                kwargs[\"type\"] = field.type\n",
 "new": "                kwargs[\"type\"] = field_type\n"
}
~~~

**Result 13**

~~~
Edited /testbed/src/transformers/hf_argparser.py (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/src/transformers/hf_argparser.py",
 "old": "            if field.default is True and (field.type is bool or field.type == Optional[bool]):",
 "new": "            if field.default is True and (field_type is bool or field_type == Optional[bool]):"
}
~~~

**Result 14**

~~~
Edited /testbed/src/transformers/hf_argparser.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/transformers/hf_argparser.py",
 "old": "            parser = self\n        for field",
 "new": "            parser = self\n        field_types = _get_field_types(dtype)\n        for field"
}
~~~

**Result 15**

~~~
Edited /testbed/src/transformers/hf_argparser.py (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/src/transformers/hf_argparser.py",
 "old": "class HfArgumentParser(ArgumentParser):",
 "new": "def _get_field_types(dtype: DataClassType) -> Dict[str, Any]:\n    \"\"\"\n    Returns the type of each field of `dtype` that is an argument of its `__init__`, by field name.\n\n    Annotations that are strings, be it because they are written that way or because of the Postponed Evaluation of\n    Annotations (PEP 563, `from __future__ import annotations`), are resolved to the actual types.\n    \"\"\"\n    field_types = {field.name: field.type for field in dataclasses.fields(dtype) if field.init}\n    try:\n        type_hints = get_type_hints(dtype)\n    except (NameError, TypeError) as e:\n        # `get_type_hints` resolves all the annotations of the class or none: its failure only matters if we need it.\n        if any(isinstance(field_type, str) for field_type in field_types.values()):\n            raise RuntimeError(\n                f\"Could not resolve the type annotations of {dtype}: {e}. Annotations that are strings (which they all \"\n                \"are with `from __future__ import annotations`) can only use names defined in the global scope of the \"\n                \"module and syntax supported by the running Python version (`list[int]` requires Python 3.9, `X | Y` \"\n                \"requires Python 3.10).\"\n            ) from e\n        return field_types\n    return {name: type_hints.get(name, field_type) for name, field_type in field_types.items()}\n\n\ndef _unwrap_optional(field_type: Any) -> Any:\n    \"\"\"\n    Returns `X` for `Optional[X]` (or `X | None`), and any other type unchanged. `Optional[bool]` is also returned\n    unchanged, since it is not parsed like `bool`.\n    \"\"\"\n    # `X | Y` has its own type, which only exists from Python 3.10\n    is_union = getattr(field_type, \"__origin__\", None) is Union or isinstance(\n        field_type, getattr(types, \"UnionType\", ())\n    )\n    if not is_union or field_type == Optional[bool]:\n        return field_type\n    not_none_types = [x for x in field_type.__args__ if x is not type(None)]\n    return not_none_types[0] if len(not_none_types) == 1 else field_type\n\n\nclass HfArgumentParser(ArgumentParser):"
}
~~~

#### 17. edit

~~~
{
 "path": "/testbed/src/transformers/hf_argparser.py",
 "old": "import sys\nfrom argparse",
 "new": "import sys\nimport types\nfrom argparse"
}
~~~

**Result 16**

~~~
Edited /testbed/src/transformers/hf_argparser.py (1 replacement(s)).
~~~

**Result 17**

~~~
Edited /testbed/src/transformers/hf_argparser.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/src/transformers/hf_argparser.py",
 "old": "from typing import Any, Iterable, List, NewType, Optional, Tuple, Union\n",
 "new": "from typing import Any, Dict, Iterable, NewType, Optional, Tuple, Union, get_type_hints\n"
}
~~~

**Result 18**

~~~
Edited /testbed/src/transformers/hf_argparser.py (1 replacement(s)).
~~~

#### 19. bash (JSON string)

~~~
"cd /testbed && grep -n \"field\\.type\\|List\" src/transformers/hf_argparser.py; python -m pytest -q tests/utils/test_hf_argparser.py tests/utils/test_hf_argparser_pep_563.py 2>&1 | tail -15\nblack --check src/transformers/hf_argparser.py tests/utils/test_hf_argparser*.py; flake8 src/transformers/hf_argparser.py tests/utils/test_hf_argparser*.py; isort --check src/transformers/hf_argparser.py tests/utils/test_hf_argparser*.py\ncat > /tmp/cmp.py <<'E'\nimport importlib.util, subprocess\nfrom transformers import *\nimport transformers as t\nfrom transformers import hf_argparser as new\nsrc=subprocess.check_output([\"git\",\"show\",\"HEAD:src/transformers/hf_argparser.py\"],text=True)\nopen(\"/tmp/old_ap.py\",\"w\").write(src)\ns=importlib.util.spec_from_file_location(\"old_ap\",\"/tmp/old_ap.py\");old=importlib.util.module_from_spec(s);s.loader.exec_module(old)\ndef d(p): return [{k:(getattr(v,'__name__',v)) for k,v in vars(a).items() if k!='container'} for a in p._actions]\nfor n in [\"TrainingArguments\",\"Seq2SeqTrainingArguments\",\"TFTrainingArguments\",\"PyTorchBenchmarkArguments\",\"TensorFlowBenchmarkArguments\",\"GlueDataTrainingArguments\",\"SquadDataTrainingArguments\"]:\n    try: c=getattr(t,n); \n    except Exception as e: print(n,\"skip\",e); continue\n    try:\n        a=d(new.HfArgumentParser(c)); b=d(old.HfArgumentParser(c)); print(n, a==b, [(x,y) for x,y in zip(a,b) if x!=y])\n    except Exception as e: print(n,type(e),str(e)[:300])\nE\npython /tmp/cmp.py 2>&1 | tail -20; git status --short"
~~~

**Result 19**

~~~
exit code 0, 41.6s
52:    field_types = {field.name: field.type for field in dataclasses.fields(dtype) if field.init}
155:                and re.search(r"^(typing\.List|list)\[(.*)\]$", str(field_type)) is not None
160:                    raise ValueError(f"{field.name} cannot be a List of mixed types")
194:                List of strings to parse. The default is taken from sys.argv. (same as argparse.ArgumentParser)
........................                                                 [100%]
24 passed in 1.97s
All done! ✨ 🍰 ✨
3 files would be left unchanged.
    class FlaxBartForConditionalGeneration(FlaxBartPreTrainedModel):
  File "/testbed/src/transformers/models/bart/modeling_flax_bart.py", line 1461, in FlaxBartForConditionalGeneration
    attention_mask: Optional[jnp.DeviceArray] = None,
AttributeError: module 'jax.numpy' has no attribute 'DeviceArray'

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "/tmp/cmp.py", line 2, in <module>
    from transformers import *
  File "<frozen importlib._bootstrap>", line 1073, in _handle_fromlist
  File "<frozen importlib._bootstrap>", line 1075, in _handle_fromlist
  File "/testbed/src/transformers/file_utils.py", line 2794, in __getattr__
    value = getattr(module, name)
  File "/testbed/src/transformers/file_utils.py", line 2793, in __getattr__
    module = self._get_module(self._class_to_module[name])
  File "/testbed/src/transformers/file_utils.py", line 2805, in _get_module
    raise RuntimeError(
RuntimeError: Failed to import transformers.models.bart.modeling_flax_bart because of the following error (look up to see its traceback):
module 'jax.numpy' has no attribute 'DeviceArray'
 M src/transformers/hf_argparser.py
 M tests/utils/test_hf_argparser.py
?? tests/utils/test_hf_argparser_pep_563.py

~~~

#### 20. bash

~~~
{
 "command": "cd /testbed && sed -i '/import \\*/d' /tmp/cmp.py && python /tmp/cmp.py 2>&1 | tail -20; python -m pytest -q tests/utils/test_hf_argparser.py tests/benchmark tests/trainer/test_trainer.py 2>&1 | tail -8; git diff src",
 "timeout_s": 900
}
~~~

**Result 20**

~~~
exit code 0, 151.2s
2026-12-23 07:30:39.836469: I external/local_xla/xla/tsl/cuda/cudart_stub.cc:31] Could not find cuda drivers on your machine, GPU will not be used.
2026-12-23 07:30:40.299690: I tensorflow/core/platform/cpu_feature_guard.cc:210] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
TrainingArguments True []
Seq2SeqTrainingArguments True []
TFTrainingArguments True []
PyTorchBenchmarkArguments True []
TensorFlowBenchmarkArguments True []
GlueDataTrainingArguments True []
SquadDataTrainingArguments True []
...........FsFFFFFFFFFsFFFFFsFFFFFF...s..s..s..s......s............s...s [ 77%]
s.....ssss.diff --git a/src/transformers/hf_argparser.py b/src/transformers/hf_argparser.py
index 59ceeb514..123c7a73e 100644
--- a/src/transformers/hf_argparser.py
+++ b/src/transformers/hf_argparser.py
@@ -16,11 +16,12 @@ import dataclasses
 import json
 import re
 import sys
+import types
 from argparse import ArgumentDefaultsHelpFormatter, ArgumentParser, ArgumentTypeError
 from copy import copy
 from enum import Enum
 from pathlib import Path
-from typing import Any, Iterable, List, NewType, Optional, Tuple, Union
+from typing import Any, Dict, Iterable, NewType, Optional, Tuple, Union, get_type_hints


 DataClass = NewType("DataClass", Any)
@@ -41,6 +42,44 @@ def string_to_bool(v):
         )


+def _get_field_types(dtype: DataClassType) -> Dict[str, Any]:
+    """
+    Returns the type of each field of `dtype` that is an argument of its `__init__`, by field name.
+
+    Annotations that are strings, be it because they are written that way or because of the Postponed Evaluation of
+    Annotations (PEP 563, `from __future__ import annotations`), are resolved to the actual types.
+    """
+    field_types = {field.name: field.type for field in dataclasses.fields(dtype) if field.init}
+    try:
+        type_hints = get_type_hints(dtype)
+    except (NameError, TypeError) as e:
+        # `get_type_hints` resolves all the annotations of the class or none: its failure only matters if we need it.
+        if any(isinstance(field_type, str) for field_type in field_types.values()):
+            raise RuntimeError(
+                f"Could not resolve the type annotations of {dtype}: {e}. Annotations that are strings (which they all "
+                "are with `from __future__ import annotations`) can only use names defined in the global scope of the "
+                "module and syntax supported by the running Python version (`list[int]` requires Python 3.9, `X | Y` "
+                "requires Python 3.10)."
+            ) from e
+        return field_types
+    return {name: type_hints.get(name, field_type) for name, field_type in field_types.items()}
+
+
+def _unwrap_optional(field_type: Any) -> Any:
+    """
+    Returns `X` for `Optional[X]` (or `X | None`), and any other type unchanged. `Optional[bool]` is also returned
+    unchanged, since it is not parsed like `bool`.
+    """
+    # `X | Y` has its own type, which only exists from Python 3.10
+    is_union = getattr(field_type, "__origin__", None) is Union or isinstance(
+        field_type, getattr(types, "UnionType", ())
+    )
+    if not is_union or field_type == Optional[bool]:
+        return field_type
+    not_none_types = [x for x in field_type.__args__ if x is not type(None)]
+    return not_none_types[0] if len(not_none_types) == 1 else field_type
+
+
 class HfArgumentParser(ArgumentParser):
     """
     This subclass of `argparse.ArgumentParser` uses type hints on dataclasses to generate arguments.
@@ -75,6 +114,7 @@ class HfArgumentParser(ArgumentParser):
             parser = self.add_argument_group(dtype._argument_group_name)
         else:
             parser = self
+        field_types = _get_field_types(dtype)
         for field in dataclasses.fields(dtype):
             if not field.init:
                 continue
@@ -82,44 +122,26 @@ class HfArgumentParser(ArgumentParser):
             kwargs = field.metadata.copy()
             # field.metadata is not used at all by Data Classes,
             # it is provided as a third-party extension mechanism.
-            if isinstance(field.type, str):
-                raise ImportError(
-                    "This implementation is not compatible with Postponed Evaluation of Annotations (PEP 563), "
-                    "which can be opted in from Python 3.7 with `from __future__ import annotations`. "
-                    "We will add compatibility when Python 3.9 is released."
-                )
-            typestring = str(field.type)
-            for prim_type in (int, float, str):
-                for collection in (List,):
-                    if (
-                        typestring == f"typing.Union[{collection[prim_type]}, NoneType]"
-                        or typestring == f"typing.Optional[{collection[prim_type]}]"
-                    ):
-                        field.type = collection[prim_type]
-                if (
-                    typestring == f"typing.Union[{prim_type.__name__}, NoneType]"
-                    or typestring == f"typing.Optional[{prim_type.__name__}]"
-                ):
-                    field.type = prim_type
+            field_type = _unwrap_optional(field_types[field.name])

             # A variable to store kwargs for a boolean field, if needed
             # so that we can init a `no_*` complement argument (see below)
             bool_kwargs = {}
-            if isinstance(field.type, type) and issubclass(field.type, Enum):
-                kwargs["choices"] = [x.value for x in field.type]
+            if isinstance(field_type, type) and issubclass(field_type, Enum):
+                kwargs["choices"] = [x.value for x in field_type]
                 kwargs["type"] = type(kwargs["choices"][0])
                 if field.default is not dataclasses.MISSING:
                     kwargs["default"] = field.default
                 else:
                     kwargs["required"] = True
-            elif field.type is bool or field.type == Optional[bool]:
+            elif field_type is bool or field_type == Optional[bool]:
                 # Copy the currect kwargs to use to instantiate a `no_*` complement argument below.
                 # We do not init it here because the `no_*` alternative must be instantiated after the real argument
                 bool_kwargs = copy(kwargs)

                 # Hack because type=bool in argparse does not behave as we want.
                 kwargs["type"] = string_to_bool
-                if field.type is bool or (field.default is not None and field.default is not dataclasses.MISSING):
+                if field_type is bool or (field.default is not None and field.default is not dataclasses.MISSING):
                     # Default value is False if we have no default when of type bool.
                     default = False if field.default is dataclasses.MISSING else field.default
                     # This is the value that will get picked if we don't include --field_name in any way
@@ -129,19 +151,19 @@ class HfArgumentParser(ArgumentParser):
                     # This is the value that will get picked if we do --field_name (without value)
                     kwargs["const"] = True
             elif (
-                hasattr(field.type, "__origin__")
-                and re.search(r"^(typing\.List|list)\[(.*)\]$", str(field.type)) is not None
+                hasattr(field_type, "__origin__")
+                and re.search(r"^(typing\.List|list)\[(.*)\]$", str(field_type)) is not None
             ):
                 kwargs["nargs"] = "+"
-                kwargs["type"] = field.type.__args__[0]
-                if not all(x == kwargs["type"] for x in field.type.__args__):
+                kwargs["type"] = field_type.__args__[0]
+                if not all(x == kwargs["type"] for x in field_type.__args__):
                     raise ValueError(f"{field.name} cannot be a List of mixed types")
                 if field.default_factory is not dataclasses.MISSING:
                     kwargs["default"] = field.default_factory()
                 elif field.default is dataclasses.MISSING:
                     kwargs["required"] = True
             else:
-                kwargs["type"] = field.type
+                kwargs["type"] = field_type
                 if field.default is not dataclasses.MISSING:
                     kwargs["default"] = field.default
                 elif field.default_factory is not dataclasses.MISSING:
@@ -154,7 +176,7 @@ class HfArgumentParser(ArgumentParser):
             # Order is important for arguments with the same destination!
             # We use a copy of earlier kwargs because the original kwargs have changed a lot before reaching down
             # here and we do not need those changes/additional keys.
-            if field.default is True and (field.type is bool or field.type == Optional[bool]):
+            if field.default is True and (field_type is bool or field_type == Optional[bool]):
                 bool_kwargs["default"] = False
                 parser.add_argument(f"--no_{field.name}", action="store_false", dest=field.name, **bool_kwargs)


~~~

**Assistant**

~~~
The benchmark tests fail and the pytest run dies partway through. I'll run the same tests on an untouched checkout to see whether my change caused it.
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed && rm -rf /tmp/base && mkdir /tmp/base && git archive HEAD | tar x -C /tmp/base\nfor d in /tmp/base /testbed; do cd $d; echo \"== $d\"; PYTHONPATH=$d/src python -c 'import transformers;print(transformers.__file__)'; for t in tests/benchmark tests/trainer/test_trainer.py; do PYTHONPATH=$d/src timeout 400 python -m pytest -q -rf $t > /tmp/o.txt 2>&1; echo \"exit $?\"; grep -E \"^FAILED|passed|failed|^E  .*Error|Fatal\" /tmp/o.txt | cut -c1-170 | sort | uniq -c | tail -30 ; done; done; rm -rf /tmp/base /tmp/cmp.py /tmp/old_ap.py; cd /testbed; git status --short",
 "timeout_s": 1700
}
~~~

**Result 21**

~~~
exit code 0, 293.3s
== /tmp/base
/tmp/base/src/transformers/__init__.py
exit 1
     21         # etag is None == we don't have a connection or we passed local_files_only.
      1 21 failed, 3 skipped, 18 warnings in 7.50s
     21 E                       FileNotFoundError: Cannot find the requested files in the cached path and outgoing traffic has been disabled. To enable model look-ups and downloa
      1 E           OSError: Can't load config for 'patrickvonplaten/t5-tiny-random'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have
      2 E           OSError: Can't load config for 'sgugger/tiny-distilbert-classification'. If you were trying to load it from 'https://huggingface.co/models', make sure you don
      2 E           OSError: Can't load config for 'sshleifer/tinier_bart'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local d
     16 E           OSError: Can't load config for 'sshleifer/tiny-gpt2'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local dir
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_inference_encoder_decoder_with_configs
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_inference_no_configs
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_inference_no_configs_only_pretrain
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_inference_no_model_no_architectures
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_inference_torchscript
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_inference_with_configs
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_save_csv_files
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_trace_memory - ...
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_train_encoder_decoder_with_configs
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_train_no_configs
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_train_with_configs
      1 FAILED tests/benchmark/test_benchmark_tf.py::TFBenchmarkTest::test_inference_encoder_decoder_with_configs
      1 FAILED tests/benchmark/test_benchmark_tf.py::TFBenchmarkTest::test_inference_no_configs_eager
      1 FAILED tests/benchmark/test_benchmark_tf.py::TFBenchmarkTest::test_inference_no_configs_graph
      1 FAILED tests/benchmark/test_benchmark_tf.py::TFBenchmarkTest::test_inference_no_configs_only_pretrain
      1 FAILED tests/benchmark/test_benchmark_tf.py::TFBenchmarkTest::test_inference_with_configs_eager
      1 FAILED tests/benchmark/test_benchmark_tf.py::TFBenchmarkTest::test_inference_with_configs_graph
      1 FAILED tests/benchmark/test_benchmark_tf.py::TFBenchmarkTest::test_save_csv_files
      1 FAILED tests/benchmark/test_benchmark_tf.py::TFBenchmarkTest::test_trace_memory
      1 FAILED tests/benchmark/test_benchmark_tf.py::TFBenchmarkTest::test_train_no_configs
      1 FAILED tests/benchmark/test_benchmark_tf.py::TFBenchmarkTest::test_train_with_configs
exit 1
== /testbed
/testbed/src/transformers/__init__.py
exit 1
     21         # etag is None == we don't have a connection or we passed local_files_only.
      1 21 failed, 3 skipped, 18 warnings in 5.83s
     21 E                       FileNotFoundError: Cannot find the requested files in the cached path and outgoing traffic has been disabled. To enable model look-ups and downloa
      1 E           OSError: Can't load config for 'patrickvonplaten/t5-tiny-random'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have
      2 E           OSError: Can't load config for 'sgugger/tiny-distilbert-classification'. If you were trying to load it from 'https://huggingface.co/models', make sure you don
      2 E           OSError: Can't load config for 'sshleifer/tinier_bart'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local d
     16 E           OSError: Can't load config for 'sshleifer/tiny-gpt2'. If you were trying to load it from 'https://huggingface.co/models', make sure you don't have a local dir
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_inference_encoder_decoder_with_configs
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_inference_no_configs
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_inference_no_configs_only_pretrain
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_inference_no_model_no_architectures
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_inference_torchscript
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_inference_with_configs
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_save_csv_files
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_trace_memory - ...
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_train_encoder_decoder_with_configs
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_train_no_configs
      1 FAILED tests/benchmark/test_benchmark.py::BenchmarkTest::test_train_with_configs
      1 FAILED tests/benchmark/test_benchmark_tf.py::TFBenchmarkTest::test_inference_encoder_decoder_with_configs
      1 FAILED tests/benchmark/test_benchmark_tf.py::TFBenchmarkTest::test_inference_no_configs_eager
      1 FAILED tests/benchmark/test_benchmark_tf.py::TFBenchmarkTest::test_inference_no_configs_graph
      1 FAILED tests/benchmark/test_benchmark_tf.py::TFBenchmarkTest::test_inference_no_configs_only_pretrain
      1 FAILED tests/benchmark/test_benchmark_tf.py::TFBenchmarkTest::test_inference_with_configs_eager
      1 FAILED tests/benchmark/test_benchmark_tf.py::TFBenchmarkTest::test_inference_with_configs_graph
      1 FAILED tests/benchmark/test_benchmark_tf.py::TFBenchmarkTest::test_save_csv_files
      1 FAILED tests/benchmark/test_benchmark_tf.py::TFBenchmarkTest::test_trace_memory
      1 FAILED tests/benchmark/test_benchmark_tf.py::TFBenchmarkTest::test_train_no_configs
      1 FAILED tests/benchmark/test_benchmark_tf.py::TFBenchmarkTest::test_train_with_configs
exit 1
 M src/transformers/hf_argparser.py
 M tests/utils/test_hf_argparser.py
?? tests/utils/test_hf_argparser_pep_563.py

~~~

**Assistant**

~~~
`HfArgumentParser` now accepts dataclasses from modules that use `from __future__ import annotations`, and individual annotations written as strings, such as `foo: "Optional[bool]"`. Before, both raised an `ImportError`.

The fix is in `src/transformers/hf_argparser.py`:
- **Resolving types:** string annotations are turned into real types with `typing.get_type_hints`. This also works for fields inherited from a class in another module, for example a subclass of `TrainingArguments`.
- **Optional types:** one rule now handles `Optional[X]` for any `X`, replacing the old text matching that only knew a few types. `Optional[SomeEnum]` now works too, as do `X | None` on Python 3.10+ and `Optional[list[int]]` on 3.9+.
- **Types that can't be resolved:** if a string annotation names something defined inside a function, or uses syntax your Python version doesn't support, you get a `RuntimeError` explaining why. Dataclasses that don't use string annotations for their arguments are unaffected.
- **No side effects:** the parser no longer changes the dataclass's own field types.

**Tests:** all 24 argument parser tests pass on Python 3.10, the only version I ran. They include a new file, `tests/utils/test_hf_argparser_pep_563.py`, and two new cases in the existing one. For seven of the library's own argument classes, including `TrainingArguments`, the old and new code generate identical arguments.

**Not confirmed:**
- **Benchmark tests:** 21 of them fail with or without this change, because they need to download models and there is no network here.
- **Trainer tests:** `tests/trainer/test_trainer.py` exits with an error before finishing, also with or without this change. I didn't look into why, so it doesn't tell us anything about this fix.
~~~

Session completed.
