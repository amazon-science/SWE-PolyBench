# huggingface__transformers-21345

Local evaluation result: resolved.

Submitted patch SHA-256: `c0fc97b0a52f929f06d3ed80cb9792d0ff35de2395fc6bdf09ce49891d3eca9a`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cat src/transformers/activations.py tests/utils/test_activations.py; git log --oneline -5 -- src/transformers/activations.py tests/utils/test_activations.py; python -c 'import torch,transformers; print(torch.__version__, transformers.__file__)'
~~~

#### 2. bash

~~~
grep -rn "gelu_python\|gelu_10\|gelu_fast\|gelu_accurate\|NewGELUActivation\|FastGELUActivation" --include=* -r src tests docs templates utils | grep -v "^src/transformers/activations.py" | head -60; git log -5 --format='%h %ad %s'; git log --oneline -S"gelu_python" -- src tests docs | head; git status --short
~~~

**Result 1**

~~~
exit code 0, 11.7s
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

import math
from collections import OrderedDict

import torch
from packaging import version
from torch import Tensor, nn

from .utils import logging


logger = logging.get_logger(__name__)


class NewGELUActivation(nn.Module):
    """
    Implementation of the GELU activation function currently in Google BERT repo (identical to OpenAI GPT). Also see
    the Gaussian Error Linear Units paper: https://arxiv.org/abs/1606.08415
    """

    def forward(self, input: Tensor) -> Tensor:
        return 0.5 * input * (1.0 + torch.tanh(math.sqrt(2.0 / math.pi) * (input + 0.044715 * torch.pow(input, 3.0))))


class GELUActivation(nn.Module):
    """
    Original Implementation of the GELU activation function in Google BERT repo when initially created. For
    information: OpenAI GPT's GELU is slightly different (and gives slightly different results): 0.5 * x * (1 +
    torch.tanh(math.sqrt(2 / math.pi) * (x + 0.044715 * torch.pow(x, 3)))) This is now written in C in nn.functional
    Also see the Gaussian Error Linear Units paper: https://arxiv.org/abs/1606.08415
    """

    def __init__(self, use_gelu_python: bool = False):
        super().__init__()
        if use_gelu_python:
            self.act = self._gelu_python
        else:
            self.act = nn.functional.gelu

    def _gelu_python(self, input: Tensor) -> Tensor:
        return input * 0.5 * (1.0 + torch.erf(input / math.sqrt(2.0)))

    def forward(self, input: Tensor) -> Tensor:
        return self.act(input)


class FastGELUActivation(nn.Module):
    """
    Applies GELU approximation that is slower than QuickGELU but more accurate. See: https://github.com/hendrycks/GELUs
    """

    def forward(self, input: Tensor) -> Tensor:
        return 0.5 * input * (1.0 + torch.tanh(input * 0.7978845608 * (1.0 + 0.044715 * input * input)))


class QuickGELUActivation(nn.Module):
    """
    Applies GELU approximation that is fast but somewhat inaccurate. See: https://github.com/hendrycks/GELUs
    """

    def forward(self, input: Tensor) -> Tensor:
        return input * torch.sigmoid(1.702 * input)


class ClippedGELUActivation(nn.Module):
    """
    Clip the range of possible GeLU outputs between [min, max]. This is especially useful for quantization purpose, as
    it allows mapping negatives values in the GeLU spectrum. For more information on this trick, please refer to
    https://arxiv.org/abs/2004.09602.

    Gaussian Error Linear Unit. Original Implementation of the gelu activation function in Google Bert repo when
    initially created.

    For information: OpenAI GPT's gelu is slightly different (and gives slightly different results): 0.5 * x * (1 +
    torch.tanh(math.sqrt(2 / math.pi) * (x + 0.044715 * torch.pow(x, 3)))). See https://arxiv.org/abs/1606.08415
    """

    def __init__(self, min: float, max: float):
        if min > max:
            raise ValueError(f"min should be < max (got min: {min}, max: {max})")

        super().__init__()
        self.min = min
        self.max = max

    def forward(self, x: Tensor) -> Tensor:
        return torch.clip(gelu(x), self.min, self.max)


class SiLUActivation(nn.Module):
    """
    See Gaussian Error Linear Units (Hendrycks et al., https://arxiv.org/abs/1606.08415) where the SiLU (Sigmoid Linear
    Unit) was originally introduced and coined, and see Sigmoid-Weighted Linear Units for Neural Network Function
    Approximation in Reinforcement Learning (Elfwing et al., https://arxiv.org/abs/1702.03118) and Swish: a Self-Gated
    Activation Function (Ramachandran et al., https://arxiv.org/abs/1710.05941v1) where the SiLU was experimented with
    later.
    """

    def forward(self, input: Tensor) -> Tensor:
        return nn.functional.silu(input)


class MishActivation(nn.Module):
    """
    See Mish: A Self-Regularized Non-Monotonic Activation Function (Misra., https://arxiv.org/abs/1908.08681). Also
    visit the official repository for the paper: https://github.com/digantamisra98/Mish
    """

    def __init__(self):
        super().__init__()
        if version.parse(torch.__version__) < version.parse("1.9.0"):
            self.act = self._mish_python
        else:
            self.act = nn.functional.mish

    def _mish_python(self, input: Tensor) -> Tensor:
        return input * torch.tanh(nn.functional.softplus(input))

    def forward(self, input: Tensor) -> Tensor:
        return self.act(input)


class LinearActivation(nn.Module):
    """
    Applies the linear activation function, i.e. forwarding input directly to output.
    """

    def forward(self, input: Tensor) -> Tensor:
        return input


class ClassInstantier(OrderedDict):
    def __getitem__(self, key):
        content = super().__getitem__(key)
        cls, kwargs = content if isinstance(content, tuple) else (content, {})
        return cls(**kwargs)


ACT2CLS = {
    "gelu": GELUActivation,
    "gelu_10": (ClippedGELUActivation, {"min": -10, "max": 10}),
    "gelu_fast": FastGELUActivation,
    "gelu_new": NewGELUActivation,
    "gelu_python": (GELUActivation, {"use_gelu_python": True}),
    "linear": LinearActivation,
    "mish": MishActivation,
    "quick_gelu": QuickGELUActivation,
    "relu": nn.ReLU,
    "relu6": nn.ReLU6,
    "sigmoid": nn.Sigmoid,
    "silu": SiLUActivation,
    "swish": SiLUActivation,
    "tanh": nn.Tanh,
}
ACT2FN = ClassInstantier(ACT2CLS)


def get_activation(activation_string):
    if activation_string in ACT2FN:
        return ACT2FN[activation_string]
    else:
        raise KeyError(f"function {activation_string} not found in ACT2FN mapping {list(ACT2FN.keys())}")


# For backwards compatibility with: from activations import gelu_python
gelu_python = get_activation("gelu_python")
gelu_new = get_activation("gelu_new")
gelu = get_activation("gelu")
gelu_fast = get_activation("gelu_fast")
quick_gelu = get_activation("quick_gelu")
silu = get_activation("silu")
mish = get_activation("mish")
linear_act = get_activation("linear")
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

import unittest

from transformers import is_torch_available
from transformers.testing_utils import require_torch


if is_torch_available():
    import torch

    from transformers.activations import gelu_new, gelu_python, get_activation


@require_torch
class TestActivations(unittest.TestCase):
    def test_gelu_versions(self):
        x = torch.tensor([-100, -1, -0.1, 0, 0.1, 1.0, 100])
        torch_builtin = get_activation("gelu")
        self.assertTrue(torch.allclose(gelu_python(x), torch_builtin(x)))
        self.assertFalse(torch.allclose(gelu_python(x), gelu_new(x)))

    def test_gelu_10(self):
        x = torch.tensor([-100, -1, -0.1, 0, 0.1, 1.0, 100])
        torch_builtin = get_activation("gelu")
        gelu10 = get_activation("gelu_10")

        y_gelu = torch_builtin(x)
        y_gelu_10 = gelu10(x)

        clipped_mask = torch.where(y_gelu_10 < 10.0, 1, 0)

        self.assertTrue(torch.max(y_gelu_10).item() == 10.0)
        self.assertTrue(torch.allclose(y_gelu * clipped_mask, y_gelu_10 * clipped_mask))

    def test_get_activation(self):
        get_activation("gelu")
        get_activation("gelu_10")
        get_activation("gelu_fast")
        get_activation("gelu_new")
        get_activation("gelu_python")
        get_activation("linear")
        get_activation("mish")
        get_activation("quick_gelu")
        get_activation("relu")
        get_activation("sigmoid")
        get_activation("silu")
        get_activation("swish")
        get_activation("tanh")
        with self.assertRaises(KeyError):
            get_activation("bogus")
        with self.assertRaises(KeyError):
            get_activation(None)

    def test_activations_are_distinct_objects(self):
        act1 = get_activation("gelu")
        act1.a = 1
        act2 = get_activation("gelu")
        self.assertEqual(act1.a, 1)
        with self.assertRaises(AttributeError):
            _ = act2.a
f711d683b add MobileNetV2 model (#17845)
baa00f65a Fix exception thrown using MishActivation (#19739)
fb0bd7b7a Fix activations being all the same module (#19728)
a2a3afbc8 PyTorch >= 1.7.0 and TensorFlow >= 2.4.0 (#19016)
02b176c4c Fix torch version comparisons (#18460)
2.5.1+cpu /testbed/src/transformers/__init__.py

~~~

**Result 2**

~~~
exit code 0, 12.5s
src/transformers/models/deberta_v2/configuration_deberta_v2.py:66:            `"relu"`, `"silu"`, `"gelu"`, `"tanh"`, `"gelu_fast"`, `"mish"`, `"linear"`, `"sigmoid"` and `"gelu_new"`
src/transformers/models/deberta/configuration_deberta.py:64:            `"relu"`, `"silu"`, `"gelu"`, `"tanh"`, `"gelu_fast"`, `"mish"`, `"linear"`, `"sigmoid"` and `"gelu_new"`
src/transformers/models/megatron_gpt2/convert_megatron_gpt2_checkpoint.py:282:                activation_function = "gelu_fast"
src/transformers/models/megatron_gpt2/checkpoint_reshaping_and_interoperability.py:350:            activation_function = "gelu_fast"
src/transformers/models/megatron_gpt2/checkpoint_reshaping_and_interoperability.py:657:    elif config.activation_function == "gelu_fast":
src/transformers/models/sew_d/configuration_sew_d.py:71:        hidden_act (`str` or `function`, *optional*, defaults to `"gelu_python"`):
src/transformers/models/sew_d/configuration_sew_d.py:73:            `"relu"`, `"selu"`, `"gelu_python"` and `"gelu_new"` are supported.
src/transformers/models/sew_d/configuration_sew_d.py:186:        hidden_act="gelu_python",
src/transformers/activations_tf.py:58:def gelu_fast(x):
src/transformers/activations_tf.py:72:def gelu_10(x):
src/transformers/activations_tf.py:116:    "gelu_10": gelu_10,
src/transformers/activations_tf.py:117:    "gelu_fast": gelu_fast,
tests/models/bigbird_pegasus/test_modeling_bigbird_pegasus.py:84:        hidden_act="gelu_fast",
tests/utils/test_activations_tf.py:31:    def test_gelu_10(self):
tests/utils/test_activations_tf.py:34:        gelu10 = get_tf_activation("gelu_10")
tests/utils/test_activations_tf.py:37:        y_gelu_10 = gelu10(x)
tests/utils/test_activations_tf.py:39:        clipped_mask = tf.where(y_gelu_10 < 10.0, 1.0, 0.0)
tests/utils/test_activations_tf.py:41:        self.assertEqual(tf.math.reduce_max(y_gelu_10).numpy().item(), 10.0)
tests/utils/test_activations_tf.py:42:        self.assertTrue(np.allclose(y_gelu * clipped_mask, y_gelu_10 * clipped_mask))
tests/utils/test_activations_tf.py:46:        get_tf_activation("gelu_10")
tests/utils/test_activations_tf.py:47:        get_tf_activation("gelu_fast")
tests/utils/test_activations.py:24:    from transformers.activations import gelu_new, gelu_python, get_activation
tests/utils/test_activations.py:32:        self.assertTrue(torch.allclose(gelu_python(x), torch_builtin(x)))
tests/utils/test_activations.py:33:        self.assertFalse(torch.allclose(gelu_python(x), gelu_new(x)))
tests/utils/test_activations.py:35:    def test_gelu_10(self):
tests/utils/test_activations.py:38:        gelu10 = get_activation("gelu_10")
tests/utils/test_activations.py:41:        y_gelu_10 = gelu10(x)
tests/utils/test_activations.py:43:        clipped_mask = torch.where(y_gelu_10 < 10.0, 1, 0)
tests/utils/test_activations.py:45:        self.assertTrue(torch.max(y_gelu_10).item() == 10.0)
tests/utils/test_activations.py:46:        self.assertTrue(torch.allclose(y_gelu * clipped_mask, y_gelu_10 * clipped_mask))
tests/utils/test_activations.py:50:        get_activation("gelu_10")
tests/utils/test_activations.py:51:        get_activation("gelu_fast")
tests/utils/test_activations.py:53:        get_activation("gelu_python")
92ce53aab Wed Feb 1 21:50:38 2023 +0000 Generate: decoder-only models can generate with `inputs_embeds` (#21405)
e5db7051a Wed Feb 1 19:09:36 2023 +0000 Add TF image classification example script (#19956)
3fadb4b21 Wed Feb 1 13:51:46 2023 -0500 Added DagshubCallback (#21404)
8d580779a Wed Feb 1 10:22:05 2023 -0500 Skip batches fast with accelerate (#21390)
77db257e2 Wed Feb 1 20:17:25 2023 +0530 Fix the issue of using only inputs_embeds in convbert model (#21398)
f65fe3663 Implementation of activations as pytorch modules (#15616)
1251072f4 Fix SEW-D implementation differences (#14191)
ef74b0f07 get_activation('relu') provides a simple mapping from strings i… (#2807)

~~~

#### 3. bash

~~~
grep -rnE "(==|in|!=) *[\[(]?[\"']gelu|[\"']gelu_new[\"'] *(,|:|\])" --include=*.py --include=*.mdx src docs examples tests utils | grep -v "configuration_" | head -40; sed -n 340,365p src/transformers/models/megatron_gpt2/checkpoint_reshaping_and_interoperability.py; sed -n 645,670p src/transformers/models/megatron_gpt2/checkpoint_reshaping_and_interoperability.py; grep -n '"torch' setup.py; grep -rn "activations" docs/source/en | head
~~~

#### 4. edit

~~~
{
 "path": "tests/utils/test_activations.py",
 "old": "        get_activation(\"gelu_python\")\n        get_activation(\"linear\")",
 "new": "        get_activation(\"gelu_python\")\n        get_activation(\"gelu_pytorch_tanh\")\n        get_activation(\"linear\")"
}
~~~

**Result 3**

~~~
exit code 0, 1.1s
src/transformers/models/ibert/modeling_ibert.py:431:        if config.hidden_act != "gelu":
src/transformers/models/megatron_gpt2/checkpoint_reshaping_and_interoperability.py:654:    if config.activation_function == "gelu":
src/transformers/models/megatron_gpt2/checkpoint_reshaping_and_interoperability.py:657:    elif config.activation_function == "gelu_fast":
src/transformers/models/megatron_gpt2/checkpoint_reshaping_and_interoperability.py:660:    elif config.activation_function == "gelu_new":
src/transformers/modeling_flax_utils.py:70:    "gelu_new": partial(nn.gelu, approximate=True),
src/transformers/activations_tf.py:118:    "gelu_new": gelu_new,
src/transformers/activations.py:156:    "gelu_new": NewGELUActivation,
docs/source/en/debugging.mdx:203:        self.gelu_act = ACT2FN["gelu_new"]
docs/source/es/debugging.mdx:200:        self.gelu_act = ACT2FN["gelu_new"]
docs/source/it/debugging.mdx:190:        self.gelu_act = ACT2FN["gelu_new"]
tests/models/big_bird/test_modeling_big_bird.py:61:        hidden_act="gelu_new",
tests/models/big_bird/test_modeling_flax_big_bird.py:54:        hidden_act="gelu_new",
tests/models/funnel/test_modeling_tf_funnel.py:60:        hidden_act="gelu_new",
tests/models/funnel/test_modeling_funnel.py:62:        hidden_act="gelu_new",
            "Megatron-LM checkpoint does not contain arguments. This utility only supports Megatron-LM checkpoints"
            " containing all the megatron arguments. This is because it loads all config related to model"
            " architecture, the tensor and pipeline model parallel size from the checkpoint insead of user having to"
            " manually specify all the details. Please save Megatron-LM checkpoint along with all the megatron"
            " arguments to use this utility."
        )

    # Create Transformers GPT2 config from Megatron-LM arguments
    if megatron_args is not None:
        if megatron_args.bias_gelu_fusion:
            activation_function = "gelu_fast"
        elif megatron_args.openai_gelu:
            activation_function = "gelu_new"
        else:
            activation_function = "gelu"
    else:
        # in the very early days this used to be "gelu_new"
        activation_function = "gelu_new"
    vocab_size = (
        megatron_args.padded_vocab_size
        if getattr(megatron_args, "orig_vocab_size", None) is None
        else megatron_args.orig_vocab_size
    )
    print(vocab_size)

    config = GPT2Config(
        "ffn_hidden_size": config.n_inner,
        "tensor_model_parallel_size": args.target_tensor_model_parallel_size,
        "pipeline_model_parallel_size": args.target_pipeline_model_parallel_size,
        "data_parallel_size": args.target_data_parallel_size,
        "make_vocab_size_divisible_by": args.make_vocab_size_divisible_by,
        "rank": 0,
        "tokenizer_type": "GPT2BPETokenizer",
    }

    if config.activation_function == "gelu":
        megatron_args["bias_gelu_fusion"] = False
        megatron_args["openai_gelu"] = False
    elif config.activation_function == "gelu_fast":
        megatron_args["bias_gelu_fusion"] = True
        megatron_args["openai_gelu"] = False
    elif config.activation_function == "gelu_new":
        megatron_args["bias_gelu_fusion"] = False
        megatron_args["openai_gelu"] = True

    margs = types.SimpleNamespace()
    for k, v in megatron_args.items():
        setattr(margs, k, v)

    # params dtype
    if args.target_params_dtype == "fp16":
        dtype = torch.float16
169:    "torch>=1.7,!=1.12.0",
170:    "torchaudio",
171:    "torchvision",
255:extras["torch"] = deps_list("torch")
283:extras["speech"] = deps_list("torchaudio") + extras["audio"]
284:extras["torch-speech"] = deps_list("torchaudio") + extras["audio"]
289:extras["torch-vision"] = deps_list("torchvision") + extras["vision"]
328:    + extras["torch"]
332:    + extras["torch-speech"]
336:    + extras["torch-vision"]
350:    + extras["torch"]
353:    + extras["torch-speech"]
357:    + extras["torch-vision"]
389:extras["torchhub"] = deps_list(
399:    "torch",
docs/source/en/perf_train_gpu_one.mdx:192:    These are the remaining operators: **biases, dropout, activations, and residual connections**. These are the least compute-intensive operations.
docs/source/en/perf_train_gpu_one.mdx:204:4. forward activations saved for gradient computation
docs/source/en/perf_train_gpu_one.mdx:231:There are the input and output that are being passed and returned by the forward and the backward functions and the forward activations saved for gradient computation.
docs/source/en/perf_train_gpu_one.mdx:287:Even when we set the batch size to 1 and use gradient accumulation we can still run out of memory when working with large models. In order to compute the gradients during the backward pass all activations from the forward pass are normally saved. This can create a big memory overhead. Alternatively, one could forget all activations during the forward pass and recompute them on demand during the backward pass. This would however add a significant computational overhead and slow down training.
docs/source/en/perf_train_gpu_one.mdx:289:Gradient checkpointing strikes a compromise between the two approaches and saves strategically selected activations throughout the computational graph so only a fraction of the activations need to be re-computed for the gradients. See [this great article](https://medium.com/tensorflow/fitting-larger-networks-into-memory-583e3c758ff9) explaining the ideas behind gradient checkpointing.
docs/source/en/perf_train_gpu_one.mdx:331:The idea of mixed precision training is that not all variables need to be stored in full (32-bit) floating point precision. If we can reduce the precision the variales and their computations are faster. The main advantage comes from saving the activations in half (16-bit) precision. Although the gradients are also computed in half precision they are converted back to full precision for the optimization step so no memory is saved here. Since the model is present on the GPU in both 16-bit and 32-bit precision this can use more GPU memory (1.5x the original model is on the GPU), especially for small batch sizes. Since some computations are performed in full and some in half precision this approach is also called mixed precision training. Enabling mixed precision training is also just a matter of setting the `fp16` flag to `True`:
docs/source/en/model_summary.mdx:832:model takes as inputs the embeddings of the tokenized text and the final activations of a pretrained on images resnet
docs/source/en/model_doc/reformer.mdx:27:layers instead of the standard residuals, which allows storing activations only once in the training process instead of
docs/source/en/model_doc/gptj.mdx:44:  is not including the activations and data batches, which would again require some more GPU RAM. So one should explore
docs/source/en/main_classes/deepspeed.mdx:660:If you are getting OOMs, because your model or activations don't fit into the GPU memory and you have unutilized CPU

~~~

**Result 4**

~~~
Edited tests/utils/test_activations.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. edit

~~~
{
 "path": "tests/utils/test_activations.py",
 "old": "    def test_gelu_10(self):",
 "new": "    def test_gelu_pytorch_tanh(self):\n        x = torch.cat([torch.tensor([-100, -1, -0.1, 0, 0.1, 1.0, 100]), torch.linspace(-6, 6, 1001)])\n        gelu_pytorch_tanh = get_activation(\"gelu_pytorch_tanh\")\n        y = gelu_pytorch_tanh(x)\n\n        # same function as the existing tanh approximations, up to rounding errors\n        self.assertTrue(torch.allclose(y, gelu_new(x), atol=1e-6))\n        self.assertTrue(torch.allclose(y, get_activation(\"gelu_fast\")(x), atol=1e-6))\n        # but not the exact GELU\n        self.assertFalse(torch.allclose(y, get_activation(\"gelu\")(x), atol=1e-6))\n\n    def test_gelu_pytorch_tanh_old_torch(self):\n        x = torch.tensor([-100, -1, -0.1, 0, 0.1, 1.0, 100])\n        with patch.object(torch, \"__version__\", \"1.11.0\"):\n            act = get_activation(\"gelu_pytorch_tanh\")\n        # `approximate` does not exist before PyTorch 1.12\n        with patch(\"torch.nn.functional.gelu\", side_effect=TypeError):\n            y = act(x)\n        self.assertTrue(torch.allclose(y, gelu_new(x)))\n\n    def test_gelu_10(self):"
}
~~~

#### 6. edit

~~~
{
 "path": "tests/utils/test_activations.py",
 "old": "import unittest\n",
 "new": "import unittest\nfrom unittest.mock import patch\n"
}
~~~

**Result 5**

~~~
Edited tests/utils/test_activations.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 6**

~~~
Edited tests/utils/test_activations.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
python -m pytest -q tests/utils/test_activations.py 2>&1 | tail -15
~~~

#### 8. edit

~~~
{
 "path": "src/transformers/activations.py",
 "old": "class NewGELUActivation(nn.Module):",
 "new": "class PytorchGELUTanh(nn.Module):\n    \"\"\"\n    A fast C implementation of the tanh approximation of the GeLU activation function, available in PyTorch >= 1.12.\n    See https://arxiv.org/abs/1606.08415.\n\n    This implementation is equivalent to `NewGELUActivation` and `FastGELUActivation` but much faster. However, it is\n    not an exact numerical match due to rounding errors. With older versions of PyTorch, it falls back to the (slower)\n    computation of `NewGELUActivation`.\n    \"\"\"\n\n    def __init__(self):\n        super().__init__()\n        if version.parse(torch.__version__) < version.parse(\"1.12.0\"):\n            self.act = NewGELUActivation()\n        else:\n            self.act = self._gelu_pytorch_tanh\n\n    def _gelu_pytorch_tanh(self, input: Tensor) -> Tensor:\n        return nn.functional.gelu(input, approximate=\"tanh\")\n\n    def forward(self, input: Tensor) -> Tensor:\n        return self.act(input)\n\n\nclass NewGELUActivation(nn.Module):"
}
~~~

#### 9. edit

~~~
{
 "path": "src/transformers/activations.py",
 "old": "    \"gelu_python\": (GELUActivation, {\"use_gelu_python\": True}),\n",
 "new": "    \"gelu_python\": (GELUActivation, {\"use_gelu_python\": True}),\n    \"gelu_pytorch_tanh\": PytorchGELUTanh,\n"
}
~~~

**Result 7**

~~~
exit code 0, 10.4s
activation_string = 'gelu_pytorch_tanh'

    def get_activation(activation_string):
        if activation_string in ACT2FN:
            return ACT2FN[activation_string]
        else:
>           raise KeyError(f"function {activation_string} not found in ACT2FN mapping {list(ACT2FN.keys())}")
E           KeyError: "function gelu_pytorch_tanh not found in ACT2FN mapping ['gelu', 'gelu_10', 'gelu_fast', 'gelu_new', 'gelu_python', 'linear', 'mish', 'quick_gelu', 'relu', 'relu6', 'sigmoid', 'silu', 'swish', 'tanh']"

src/transformers/activations.py:175: KeyError
=========================== short test summary info ============================
FAILED tests/utils/test_activations.py::TestActivations::test_gelu_pytorch_tanh
FAILED tests/utils/test_activations.py::TestActivations::test_gelu_pytorch_tanh_old_torch
FAILED tests/utils/test_activations.py::TestActivations::test_get_activation
3 failed, 3 passed in 0.60s

~~~

**Result 8**

~~~
Edited src/transformers/activations.py (1 replacement(s)).
~~~

**Result 9**

~~~
Edited src/transformers/activations.py (1 replacement(s)).
~~~

#### 10. bash

~~~
python -m pytest -q tests/utils/test_activations.py 2>&1 | tail -5
python - <<'E'
import torch
from transformers import GPT2Config, GPT2LMHeadModel
kw=dict(n_layer=2,n_head=2,n_embd=32,vocab_size=100)
a=GPT2LMHeadModel(GPT2Config(activation_function="gelu_new",**kw)).eval()
b=GPT2LMHeadModel(GPT2Config(activation_function="gelu_pytorch_tanh",**kw)).eval()
print(b.load_state_dict(a.state_dict()))
x=torch.arange(20)[None]
print((a(x).logits-b(x).logits).abs().max())
E
python -m black --check src/transformers/activations.py tests/utils/test_activations.py; python -m flake8 src/transformers/activations.py tests/utils/test_activations.py; git diff --stat
~~~

**Result 10**

~~~
exit code 0, 19.1s
......                                                                   [100%]
6 passed in 0.22s
<All keys matched successfully>
tensor(2.9802e-08, grad_fn=<MaxBackward1>)
All done! ✨ 🍰 ✨
2 files would be left unchanged.
/usr/local/bin/python: No module named flake8
 src/transformers/activations.py | 25 +++++++++++++++++++++++++
 tests/utils/test_activations.py | 22 ++++++++++++++++++++++
 2 files changed, 47 insertions(+)

~~~

**Assistant**

~~~
I added a new activation, `gelu_pytorch_tanh`, which uses PyTorch's own `gelu(..., approximate="tanh")`. You select it like any other activation, for example `activation_function="gelu_pytorch_tanh"` in a config or `get_activation("gelu_pytorch_tanh")`. The change is in `src/transformers/activations.py`.

- **Existing models:** nothing changes for them. `gelu_new` and `gelu_fast` behave as before, and using the faster version is opt-in.
- **Name:** I didn't use the issue's example name, `gelu_new_python`. In this file the `_python` suffix already means the slow pure-Python version (`gelu_python`), so it would suggest the opposite of what this does.
- **Older PyTorch:** the project supports PyTorch from 1.7, but the `approximate` argument only exists from 1.12. On older versions it falls back to the `gelu_new` formula, so models still load and give equivalent results without the speedup. `MishActivation` handles old versions the same way.

**Tests:** all of `tests/utils/test_activations.py` passes. That includes new cases checking that the activation matches `gelu_new` and `gelu_fast`, differs from the exact `gelu`, and falls back on old PyTorch (simulated by patching the version). A small randomly initialised GPT-2 gave the same logits with `gelu_new` and the new activation, to within 3e-8. I didn't rerun the issue's speed benchmarks.

**Not covered:**
- The TensorFlow and Flax activation tables don't have this name, so a config using it won't load there.
- The Megatron-GPT2 checkpoint exporter only recognises `gelu`, `gelu_fast` and `gelu_new`. With the new name it won't set the matching GeLU flags in the exported checkpoint.
~~~

Session completed.
