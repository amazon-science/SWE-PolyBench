# huggingface__transformers-21768

Local evaluation result: resolved.

Submitted patch SHA-256: `6d947b40e9cf685a89a777dd202daa424d42ba8127668155df741b9c6bb1759c`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cat src/transformers/optimization.py | head -420; git log --oneline -5 -- src/transformers/optimization.py; git status --short; grep -rn "LambdaLR\|lr_lambda" --include=*.py . | grep -v "^./src/transformers/optimization.py"
~~~

#### 2. bash

~~~
cat tests/optimization/test_optimization.py; python -c 'import transformers,torch; print(transformers.__file__, torch.__version__)'
~~~

**Result 1**

~~~
exit code 0, 1.6s
# coding=utf-8
# Copyright 2018 The Google AI Language Team Authors and The HuggingFace Inc. team.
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
"""PyTorch optimization for BERT model."""

import math
import warnings
from typing import Callable, Iterable, Optional, Tuple, Union

import torch
from torch import nn
from torch.optim import Optimizer
from torch.optim.lr_scheduler import LambdaLR

from .trainer_utils import SchedulerType
from .utils import logging
from .utils.versions import require_version


logger = logging.get_logger(__name__)


def get_constant_schedule(optimizer: Optimizer, last_epoch: int = -1):
    """
    Create a schedule with a constant learning rate, using the learning rate set in optimizer.

    Args:
        optimizer ([`~torch.optim.Optimizer`]):
            The optimizer for which to schedule the learning rate.
        last_epoch (`int`, *optional*, defaults to -1):
            The index of the last epoch when resuming training.

    Return:
        `torch.optim.lr_scheduler.LambdaLR` with the appropriate schedule.
    """
    return LambdaLR(optimizer, lambda _: 1, last_epoch=last_epoch)


def get_constant_schedule_with_warmup(optimizer: Optimizer, num_warmup_steps: int, last_epoch: int = -1):
    """
    Create a schedule with a constant learning rate preceded by a warmup period during which the learning rate
    increases linearly between 0 and the initial lr set in the optimizer.

    Args:
        optimizer ([`~torch.optim.Optimizer`]):
            The optimizer for which to schedule the learning rate.
        num_warmup_steps (`int`):
            The number of steps for the warmup phase.
        last_epoch (`int`, *optional*, defaults to -1):
            The index of the last epoch when resuming training.

    Return:
        `torch.optim.lr_scheduler.LambdaLR` with the appropriate schedule.
    """

    def lr_lambda(current_step: int):
        if current_step < num_warmup_steps:
            return float(current_step) / float(max(1.0, num_warmup_steps))
        return 1.0

    return LambdaLR(optimizer, lr_lambda, last_epoch=last_epoch)


def get_linear_schedule_with_warmup(optimizer, num_warmup_steps, num_training_steps, last_epoch=-1):
    """
    Create a schedule with a learning rate that decreases linearly from the initial lr set in the optimizer to 0, after
    a warmup period during which it increases linearly from 0 to the initial lr set in the optimizer.

    Args:
        optimizer ([`~torch.optim.Optimizer`]):
            The optimizer for which to schedule the learning rate.
        num_warmup_steps (`int`):
            The number of steps for the warmup phase.
        num_training_steps (`int`):
            The total number of training steps.
        last_epoch (`int`, *optional*, defaults to -1):
            The index of the last epoch when resuming training.

    Return:
        `torch.optim.lr_scheduler.LambdaLR` with the appropriate schedule.
    """

    def lr_lambda(current_step: int):
        if current_step < num_warmup_steps:
            return float(current_step) / float(max(1, num_warmup_steps))
        return max(
            0.0, float(num_training_steps - current_step) / float(max(1, num_training_steps - num_warmup_steps))
        )

    return LambdaLR(optimizer, lr_lambda, last_epoch)


def get_cosine_schedule_with_warmup(
    optimizer: Optimizer, num_warmup_steps: int, num_training_steps: int, num_cycles: float = 0.5, last_epoch: int = -1
):
    """
    Create a schedule with a learning rate that decreases following the values of the cosine function between the
    initial lr set in the optimizer to 0, after a warmup period during which it increases linearly between 0 and the
    initial lr set in the optimizer.

    Args:
        optimizer ([`~torch.optim.Optimizer`]):
            The optimizer for which to schedule the learning rate.
        num_warmup_steps (`int`):
            The number of steps for the warmup phase.
        num_training_steps (`int`):
            The total number of training steps.
        num_cycles (`float`, *optional*, defaults to 0.5):
            The number of waves in the cosine schedule (the defaults is to just decrease from the max value to 0
            following a half-cosine).
        last_epoch (`int`, *optional*, defaults to -1):
            The index of the last epoch when resuming training.

    Return:
        `torch.optim.lr_scheduler.LambdaLR` with the appropriate schedule.
    """

    def lr_lambda(current_step):
        if current_step < num_warmup_steps:
            return float(current_step) / float(max(1, num_warmup_steps))
        progress = float(current_step - num_warmup_steps) / float(max(1, num_training_steps - num_warmup_steps))
        return max(0.0, 0.5 * (1.0 + math.cos(math.pi * float(num_cycles) * 2.0 * progress)))

    return LambdaLR(optimizer, lr_lambda, last_epoch)


def get_cosine_with_hard_restarts_schedule_with_warmup(
    optimizer: Optimizer, num_warmup_steps: int, num_training_steps: int, num_cycles: int = 1, last_epoch: int = -1
):
    """
    Create a schedule with a learning rate that decreases following the values of the cosine function between the
    initial lr set in the optimizer to 0, with several hard restarts, after a warmup period during which it increases
    linearly between 0 and the initial lr set in the optimizer.

    Args:
        optimizer ([`~torch.optim.Optimizer`]):
            The optimizer for which to schedule the learning rate.
        num
...[2853 characters omitted]...
  pct_remaining = 1 - (current_step - num_warmup_steps) / decay_steps
            decay = lr_range * pct_remaining**power + lr_end
            return decay / lr_init  # as LambdaLR multiplies by lr_init

    return LambdaLR(optimizer, lr_lambda, last_epoch)


def get_inverse_sqrt_schedule(
    optimizer: Optimizer, num_warmup_steps: int, timescale: int = None, last_epoch: int = -1
):
    """
    Create a schedule with an inverse square-root learning rate, from the initial lr set in the optimizer, after a
    warmup period which increases lr linearly from 0 to the initial lr set in the optimizer.

    Args:
        optimizer ([`~torch.optim.Optimizer`]):
            The optimizer for which to schedule the learning rate.
        num_warmup_steps (`int`):
            The number of steps for the warmup phase.
        timescale (`int`, *optional*, defaults to `num_warmup_steps`):
            Time scale.
        last_epoch (`int`, *optional*, defaults to -1):
            The index of the last epoch when resuming training.

    Return:
        `torch.optim.lr_scheduler.LambdaLR` with the appropriate schedule.
    """
    # Note: this implementation is adapted from
    # https://github.com/google-research/big_vision/blob/f071ce68852d56099437004fd70057597a95f6ef/big_vision/utils.py#L930

    if timescale is None:
        timescale = num_warmup_steps

    def lr_lambda(current_step: int):
        if current_step < num_warmup_steps:
            return float(current_step) / float(max(1, num_warmup_steps))
        shift = timescale - num_warmup_steps
        decay = 1.0 / math.sqrt((current_step + shift) / timescale)
        return decay

    return LambdaLR(optimizer, lr_lambda, last_epoch=last_epoch)


TYPE_TO_SCHEDULER_FUNCTION = {
    SchedulerType.LINEAR: get_linear_schedule_with_warmup,
    SchedulerType.COSINE: get_cosine_schedule_with_warmup,
    SchedulerType.COSINE_WITH_RESTARTS: get_cosine_with_hard_restarts_schedule_with_warmup,
    SchedulerType.POLYNOMIAL: get_polynomial_decay_schedule_with_warmup,
    SchedulerType.CONSTANT: get_constant_schedule,
    SchedulerType.CONSTANT_WITH_WARMUP: get_constant_schedule_with_warmup,
    SchedulerType.INVERSE_SQRT: get_inverse_sqrt_schedule,
}


def get_scheduler(
    name: Union[str, SchedulerType],
    optimizer: Optimizer,
    num_warmup_steps: Optional[int] = None,
    num_training_steps: Optional[int] = None,
):
    """
    Unified API to get any scheduler from its name.

    Args:
        name (`str` or `SchedulerType`):
            The name of the scheduler to use.
        optimizer (`torch.optim.Optimizer`):
            The optimizer that will be used during training.
        num_warmup_steps (`int`, *optional*):
            The number of warmup steps to do. This is not required by all schedulers (hence the argument being
            optional), the function will raise an error if it's unset and the scheduler type requires it.
        num_training_steps (`int``, *optional*):
            The number of training steps to do. This is not required by all schedulers (hence the argument being
            optional), the function will raise an error if it's unset and the scheduler type requires it.
    """
    name = SchedulerType(name)
    schedule_func = TYPE_TO_SCHEDULER_FUNCTION[name]
    if name == SchedulerType.CONSTANT:
        return schedule_func(optimizer)

    # All other schedulers require `num_warmup_steps`
    if num_warmup_steps is None:
        raise ValueError(f"{name} requires `num_warmup_steps`, please provide that argument.")

    if name == SchedulerType.CONSTANT_WITH_WARMUP:
        return schedule_func(optimizer, num_warmup_steps=num_warmup_steps)

    if name == SchedulerType.INVERSE_SQRT:
        return schedule_func(optimizer, num_warmup_steps=num_warmup_steps)

    # All other schedulers require `num_training_steps`
    if num_training_steps is None:
        raise ValueError(f"{name} requires `num_training_steps`, please provide that argument.")

    return schedule_func(optimizer, num_warmup_steps=num_warmup_steps, num_training_steps=num_training_steps)


class AdamW(Optimizer):
    """
    Implements Adam algorithm with weight decay fix as introduced in [Decoupled Weight Decay
    Regularization](https://arxiv.org/abs/1711.05101).

    Parameters:
        params (`Iterable[nn.parameter.Parameter]`):
            Iterable of parameters to optimize or dictionaries defining parameter groups.
        lr (`float`, *optional*, defaults to 1e-3):
            The learning rate to use.
        betas (`Tuple[float,float]`, *optional*, defaults to (0.9, 0.999)):
            Adam's betas parameters (b1, b2).
        eps (`float`, *optional*, defaults to 1e-6):
            Adam's epsilon for numerical stability.
        weight_decay (`float`, *optional*, defaults to 0):
            Decoupled weight decay to apply.
        correct_bias (`bool`, *optional*, defaults to `True`):
            Whether or not to correct bias in Adam (for instance, in Bert TF repository they use `False`).
        no_deprecation_warning (`bool`, *optional*, defaults to `False`):
            A flag used to disable the deprecation warning (set to `True` to disable the warning).
    """

    def __init__(
        self,
        params: Iterable[nn.parameter.Parameter],
        lr: float = 1e-3,
        betas: Tuple[float, float] = (0.9, 0.999),
        eps: float = 1e-6,
        weight_decay: float = 0.0,
        correct_bias: bool = True,
        no_deprecation_warning: bool = False,
    ):
        if not no_deprecation_warning:
            warnings.warn(
                "This implementation of AdamW is deprecated and will be removed in a future version. Use the PyTorch"
                " implementation torch.optim.AdamW instead, or set `no_deprecation_warning=True` to disable this"
                " warning",
                FutureWarning,
            )
        require_version("torch>=1.5.0")  # add_ with alpha
        if lr < 0.0:
            raise ValueError(f"Invalid learning rate: {lr} - should be >= 0.0")
        if not 0.0 <= betas[0] < 1.0:
            raise ValueError(f"Invalid beta parameter: {betas[0]} - should be in [0.0, 1.0)")
        if not 0.0 <= betas[1] < 1.0:
            raise ValueError(f"Invalid beta parameter: {betas[1]} - should be in [0.0, 1.0)")
        if not 0.0 <= eps:
            raise ValueError(f"Invalid epsilon value: {eps} - should be >= 0.0")
        defaults = {"lr": lr, "betas": betas, "eps": eps, "weight_decay": weight_decay, "correct_bias": correct_bias}
        super().__init__(params, defaults)

    def step(self, closure: Callable = None):
        """
        Performs a single optimization step.

        Arguments:
            closure (`Callable`, *optional*): A closure that reevaluates the model and returns the loss.
        """
        loss = None
        if closure is not None:
            loss = closure()

        for group in self.param_groups:
            for p in group["params"]:
                if p.grad is None:
                    continue
                grad = p.grad.data
                if grad.is_sparse:
                    raise RuntimeError("Adam does not support sparse gradients, please consider SparseAdam instead")

                state = self.state[p]

                # State initialization
                if len(state) == 0:
                    state["step"] = 0
                    # Exponential moving average of gradient values
                    state["exp_avg"] = torch.zeros_like(p.data)
                    # Exponential moving average of squared gradient values
                    state["exp_avg_sq"] = torch.zeros_like(p.data)

                exp_avg, exp_avg_sq = state["exp_avg"], state["exp_avg_sq"]
                beta1, beta2 = group["betas"]

                state["step"] += 1

                # Decay the first and second moment running average coefficient
                # In-place operations to update the averages at the same time
                exp_avg.mul_(beta1).add_(grad, alpha=(1.0 - beta1))
                exp_avg_sq.mul_(beta2).addcmul_(grad, grad, value=1.0 - beta2)
                denom = exp_avg_sq.sqrt().add_(group["eps"])

                step_size = group["lr"]
                if group["correct_bias"]:  # No bias correction for Bert
                    bias_correction1 = 1.0 - beta1 ** state["step"]
                    bias_correction2 = 1.0 - beta2 ** state["step"]
                    step_size = step_size * math.sqrt(bias_correction2) / bias_correction1

                p.data.addcdiv_(exp_avg, denom, value=-step_size)

                # Just adding the square of the weights to the loss function is *not*
                # the correct way of using L2 regularization/weight decay with Adam,
                # since that will interact with the m and v parameters in strange ways.
                #
                # Instead we want to decay the weights in a manner that doesn't interact
                # with the m/v parameters. This is equivalent to adding the square
                # of the weights to the loss with plain (non-momentum) SGD.
                # Add weight decay at the end (fixed version)
                if group["weight_decay"] > 0.0:
5e8c8eb5b Apply ruff flake8-comprehensions (#21694)
a3034c700 Add inverse sqrt learning rate scheduler (#21495)
afe5d42d8 Black preview (#17217)
e3d1a8dab Add a missing space in a deprecation message (#15651)
7732d0fe7 Upgrade black to version ~=22.0 (#15565)
./src/transformers/trainer.py:276:        optimizers (`Tuple[torch.optim.Optimizer, torch.optim.lr_scheduler.LambdaLR]`, *optional*): A tuple
./src/transformers/trainer.py:317:        optimizers: Tuple[torch.optim.Optimizer, torch.optim.lr_scheduler.LambdaLR] = (None, None),
./src/transformers/trainer_callback.py:177:        lr_scheduler (`torch.optim.lr_scheduler.LambdaLR`):
./tests/trainer/test_trainer.py:538:        lr_scheduler = torch.optim.lr_scheduler.LambdaLR(optimizer, lr_lambda=lambda x: 1.0)

~~~

**Result 2**

~~~
exit code 0, 9.4s
# coding=utf-8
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


import os
import tempfile
import unittest

from transformers import is_torch_available
from transformers.testing_utils import require_torch


if is_torch_available():
    import torch
    from torch import nn

    from transformers import (
        Adafactor,
        AdamW,
        get_constant_schedule,
        get_constant_schedule_with_warmup,
        get_cosine_schedule_with_warmup,
        get_cosine_with_hard_restarts_schedule_with_warmup,
        get_inverse_sqrt_schedule,
        get_linear_schedule_with_warmup,
        get_polynomial_decay_schedule_with_warmup,
    )


def unwrap_schedule(scheduler, num_steps=10):
    lrs = []
    for _ in range(num_steps):
        lrs.append(scheduler.get_lr()[0])
        scheduler.step()
    return lrs


def unwrap_and_save_reload_schedule(scheduler, num_steps=10):
    lrs = []
    for step in range(num_steps):
        lrs.append(scheduler.get_lr()[0])
        scheduler.step()
        if step == num_steps // 2:
            with tempfile.TemporaryDirectory() as tmpdirname:
                file_name = os.path.join(tmpdirname, "schedule.bin")
                torch.save(scheduler.state_dict(), file_name)

                state_dict = torch.load(file_name)
                scheduler.load_state_dict(state_dict)
    return lrs


@require_torch
class OptimizationTest(unittest.TestCase):
    def assertListAlmostEqual(self, list1, list2, tol):
        self.assertEqual(len(list1), len(list2))
        for a, b in zip(list1, list2):
            self.assertAlmostEqual(a, b, delta=tol)

    def test_adam_w(self):
        w = torch.tensor([0.1, -0.2, -0.1], requires_grad=True)
        target = torch.tensor([0.4, 0.2, -0.5])
        criterion = nn.MSELoss()
        # No warmup, constant schedule, no gradient clipping
        optimizer = AdamW(params=[w], lr=2e-1, weight_decay=0.0)
        for _ in range(100):
            loss = criterion(w, target)
            loss.backward()
            optimizer.step()
            w.grad.detach_()  # No zero_grad() function on simple tensors. we do it ourselves.
            w.grad.zero_()
        self.assertListAlmostEqual(w.tolist(), [0.4, 0.2, -0.5], tol=1e-2)

    def test_adafactor(self):
        w = torch.tensor([0.1, -0.2, -0.1], requires_grad=True)
        target = torch.tensor([0.4, 0.2, -0.5])
        criterion = nn.MSELoss()
        # No warmup, constant schedule, no gradient clipping
        optimizer = Adafactor(
            params=[w],
            lr=1e-2,
            eps=(1e-30, 1e-3),
            clip_threshold=1.0,
            decay_rate=-0.8,
            beta1=None,
            weight_decay=0.0,
            relative_step=False,
            scale_parameter=False,
            warmup_init=False,
        )
        for _ in range(1000):
            loss = criterion(w, target)
            loss.backward()
            optimizer.step()
            w.grad.detach_()  # No zero_grad() function on simple tensors. we do it ourselves.
            w.grad.zero_()
        self.assertListAlmostEqual(w.tolist(), [0.4, 0.2, -0.5], tol=1e-2)


@require_torch
class ScheduleInitTest(unittest.TestCase):
    m = nn.Linear(50, 50) if is_torch_available() else None
    optimizer = AdamW(m.parameters(), lr=10.0) if is_torch_available() else None
    num_steps = 10

    def assertListAlmostEqual(self, list1, list2, tol, msg=None):
        self.assertEqual(len(list1), len(list2))
        for a, b in zip(list1, list2):
            self.assertAlmostEqual(a, b, delta=tol, msg=msg)

    def test_schedulers(self):
        common_kwargs = {"num_warmup_steps": 2, "num_training_steps": 10}
        # schedulers doct format
        # function: (sched_args_dict, expected_learning_rates)
        scheds = {
            get_constant_schedule: ({}, [10.0] * self.num_steps),
            get_constant_schedule_with_warmup: (
                {"num_warmup_steps": 4},
                [0.0, 2.5, 5.0, 7.5, 10.0, 10.0, 10.0, 10.0, 10.0, 10.0],
            ),
            get_linear_schedule_with_warmup: (
                {**common_kwargs},
                [0.0, 5.0, 10.0, 8.75, 7.5, 6.25, 5.0, 3.75, 2.5, 1.25],
            ),
            get_cosine_schedule_with_warmup: (
                {**common_kwargs},
                [0.0, 5.0, 10.0, 9.61, 8.53, 6.91, 5.0, 3.08, 1.46, 0.38],
            ),
            get_cosine_with_hard_restarts_schedule_with_warmup: (
                {**common_kwargs, "num_cycles": 2},
                [0.0, 5.0, 10.0, 8.53, 5.0, 1.46, 10.0, 8.53, 5.0, 1.46],
            ),
            get_polynomial_decay_schedule_with_warmup: (
                {**common_kwargs, "power": 2.0, "lr_end": 1e-7},
                [0.0, 5.0, 10.0, 7.656, 5.625, 3.906, 2.5, 1.406, 0.625, 0.156],
            ),
            get_inverse_sqrt_schedule: (
                {"num_warmup_steps": 2},
                [0.0, 5.0, 10.0, 8.165, 7.071, 6.325, 5.774, 5.345, 5.0, 4.714],
            ),
        }

        for scheduler_func, data in scheds.items():
            kwargs, expected_learning_rates = data

            scheduler = scheduler_func(self.optimizer, **kwargs)
            self.assertEqual(len([scheduler.get_lr()[0]]), 1)
            lrs_1 = unwrap_schedule(scheduler, self.num_steps)
            self.assertListAlmostEqual(
                lrs_1,
                expected_learning_rates,
                tol=1e-2,
                msg=f"failed for {scheduler_func} in normal scheduler",
            )

            scheduler = scheduler_func(self.optimizer, **kwargs)
            lrs_2 = unwrap_and_save_reload_schedule(scheduler, self.num_steps)
            self.assertListEqual(lrs_1, lrs_2, msg=f"failed for {scheduler_func} in save and reload")
/testbed/src/transformers/__init__.py 2.5.1+cpu

~~~

#### 3. bash

~~~
grep -n "" src/transformers/optimization.py | sed -n '134,232p'; grep -n "lambda\|LambdaLR" src/transformers/optimization.py; grep -n "" src/transformers/optimization.py | sed -n '/class AdafactorSchedule/,$p'; python - <<'E'
import inspect
from torch.optim.lr_scheduler import LambdaLR
print(inspect.getsource(LambdaLR))
E
~~~

#### 4. bash

~~~
grep -rnE "def lr_lambda|def get_.*schedule|AdafactorSchedule|get_adafactor_schedule" --include=*.py --include=*.mdx . | grep -v "^./src/transformers/optimization.py"; grep -n "" src/transformers/optimization.py | sed -n '/scale_fn/p' | head; git log -3 --stat --format=%s -- tests/optimization/test_optimization.py
~~~

**Result 3**

~~~
exit code 0, 7.5s
134:
135:    return LambdaLR(optimizer, lr_lambda, last_epoch)
136:
137:
138:def get_cosine_with_hard_restarts_schedule_with_warmup(
139:    optimizer: Optimizer, num_warmup_steps: int, num_training_steps: int, num_cycles: int = 1, last_epoch: int = -1
140:):
141:    """
142:    Create a schedule with a learning rate that decreases following the values of the cosine function between the
143:    initial lr set in the optimizer to 0, with several hard restarts, after a warmup period during which it increases
144:    linearly between 0 and the initial lr set in the optimizer.
145:
146:    Args:
147:        optimizer ([`~torch.optim.Optimizer`]):
148:            The optimizer for which to schedule the learning rate.
149:        num_warmup_steps (`int`):
150:            The number of steps for the warmup phase.
151:        num_training_steps (`int`):
152:            The total number of training steps.
153:        num_cycles (`int`, *optional*, defaults to 1):
154:            The number of hard restarts to use.
155:        last_epoch (`int`, *optional*, defaults to -1):
156:            The index of the last epoch when resuming training.
157:
158:    Return:
159:        `torch.optim.lr_scheduler.LambdaLR` with the appropriate schedule.
160:    """
161:
162:    def lr_lambda(current_step):
163:        if current_step < num_warmup_steps:
164:            return float(current_step) / float(max(1, num_warmup_steps))
165:        progress = float(current_step - num_warmup_steps) / float(max(1, num_training_steps - num_warmup_steps))
166:        if progress >= 1.0:
167:            return 0.0
168:        return max(0.0, 0.5 * (1.0 + math.cos(math.pi * ((float(num_cycles) * progress) % 1.0))))
169:
170:    return LambdaLR(optimizer, lr_lambda, last_epoch)
171:
172:
173:def get_polynomial_decay_schedule_with_warmup(
174:    optimizer, num_warmup_steps, num_training_steps, lr_end=1e-7, power=1.0, last_epoch=-1
175:):
176:    """
177:    Create a schedule with a learning rate that decreases as a polynomial decay from the initial lr set in the
178:    optimizer to end lr defined by *lr_end*, after a warmup period during which it increases linearly from 0 to the
179:    initial lr set in the optimizer.
180:
181:    Args:
182:        optimizer ([`~torch.optim.Optimizer`]):
183:            The optimizer for which to schedule the learning rate.
184:        num_warmup_steps (`int`):
185:            The number of steps for the warmup phase.
186:        num_training_steps (`int`):
187:            The total number of training steps.
188:        lr_end (`float`, *optional*, defaults to 1e-7):
189:            The end LR.
190:        power (`float`, *optional*, defaults to 1.0):
191:            Power factor.
192:        last_epoch (`int`, *optional*, defaults to -1):
193:            The index of the last epoch when resuming training.
194:
195:    Note: *power* defaults to 1.0 as in the fairseq implementation, which in turn is based on the original BERT
196:    implementation at
197:    https://github.com/google-research/bert/blob/f39e881b169b9d53bea03d2d341b31707a6c052b/optimization.py#L37
198:
199:    Return:
200:        `torch.optim.lr_scheduler.LambdaLR` with the appropriate schedule.
201:
202:    """
203:
204:    lr_init = optimizer.defaults["lr"]
205:    if not (lr_init > lr_end):
206:        raise ValueError(f"lr_end ({lr_end}) must be be smaller than initial lr ({lr_init})")
207:
208:    def lr_lambda(current_step: int):
209:        if current_step < num_warmup_steps:
210:            return float(current_step) / float(max(1, num_warmup_steps))
211:        elif current_step > num_training_steps:
212:            return lr_end / lr_init  # as LambdaLR multiplies by lr_init
213:        else:
214:            lr_range = lr_init - lr_end
215:            decay_steps = num_training_steps - num_warmup_steps
216:            pct_remaining = 1 - (current_step - num_warmup_steps) / decay_steps
217:            decay = lr_range * pct_remaining**power + lr_end
218:            return decay / lr_init  # as LambdaLR multiplies by lr_init
219:
220:    return LambdaLR(optimizer, lr_lambda, last_epoch)
221:
222:
223:def get_inverse_sqrt_schedule(
224:    optimizer: Optimizer, num_warmup_steps: int, timescale: int = None, last_epoch: int = -1
225:):
226:    """
227:    Create a schedule with an inverse square-root learning rate, from the initial lr set in the optimizer, after a
228:    warmup period which increases lr linearly from 0 to the initial lr set in the optimizer.
229:
230:    Args:
231:        optimizer ([`~torch.optim.Optimizer`]):
232:            The optimizer for which to schedule the learning rate.
24:from torch.optim.lr_scheduler import LambdaLR
45:        `torch.optim.lr_scheduler.LambdaLR` with the appropriate schedule.
47:    return LambdaLR(optimizer, lambda _: 1, last_epoch=last_epoch)
64:        `torch.optim.lr_scheduler.LambdaLR` with the appropriate schedule.
67:    def lr_lambda(current_step: int):
72:    return LambdaLR(optimizer, lr_lambda, last_epoch=last_epoch)
91:        `torch.optim.lr_scheduler.LambdaLR` with the appropriate schedule.
94:    def lr_lambda(current_step: int):
101:    return LambdaLR(optimizer, lr_lambda, last_epoch)
126:        `torch.optim.lr_scheduler.LambdaLR` with the appropriate schedule.
129:    def lr_lambda(current_step):
135:    return LambdaLR(optimizer, lr_lambda, last_epoch)
159:        `torch.optim.lr_scheduler.LambdaLR` with the appropriate schedule.
162:    def lr_lambda(current_step):
170:    return LambdaLR(optimizer, lr_lambda, last_epoch)
200:        `torch.optim.lr_scheduler.LambdaLR` with the appropriate schedule.
208:    def lr_lambda(current_step: int):
212:            return lr_end / lr_init  # as LambdaLR multiplies by lr_init
218:            return decay / lr_init  # as LambdaLR multiplies by lr_init
220:    return LambdaLR(optimizer, lr_lambda, last_epoch)
241:        `torch.optim.lr_scheduler.LambdaLR` with the appropriate schedule.
249:    def lr_lambda(current_step: int):
256:    return LambdaLR(optimizer, lr_lambda, last_epoch=last_epoch)
666:class AdafactorSchedule(LambdaLR):
675:        def lr_lambda(_):
680:        super().__init__(optimizer, lr_lambda)
666:class AdafactorSchedule(LambdaLR):
667:    """
668:    Since [`~optimization.Adafactor`] performs its own scheduling, if the training loop relies on a scheduler (e.g.,
669:    for logging), this class creates a proxy object that retrieves the current lr values from the optimizer.
670:
671:    It returns `initial_lr` during startup and the actual `lr` during stepping.
672:    """
673:
674:    def __init__(self, optimizer, initial_lr=0.0):
675:        def lr_lambda(_):
676:            return initial_lr
677:
678:        for group in optimizer.param_groups:
679:            group["initial_lr"] = initial_lr
680:        super().__init__(optimizer, lr_lambda)
681:        for group in optimizer.param_groups:
682:            del group["initial_lr"]
683:
684:    def get_lr(self):
685:        opt = self.optimizer
686:        lrs = [
687:            opt._get_lr(group, opt.state[group["params"][0]])
688:            for group in opt.param_groups
689:            if group["params"][0].grad is not None
690:        ]
691:        if len(lrs) == 0:
692:            lrs = self.base_lrs  # if called before stepping
693:        return lrs
694:
695:
696:def get_adafactor_schedule(optimizer, initial_lr=0.0):
697:    """
698:    Get a proxy schedule for [`~optimization.Adafactor`]
699:
700:    Args:
701:        optimizer ([`~torch.optim.Optimizer`]):
702:            The optimizer for which to schedule the learning rate.
703:        initial_lr (`float`, *optional*, defaults to 0.0):
704:            Initial lr
705:
706:    Return:
707:        [`~optimization.Adafactor`] proxy schedule object.
708:
709:
710:    """
711:    return AdafactorSchedule(optimizer, initial_lr)
class LambdaLR(LRScheduler):
    """Sets the initial learning rate.

    The learning rate of each parameter group is set to the initial lr
    times a given function. When last_epoch=-1, sets initial lr as lr.

    Args:
        optimizer (Optimizer): Wrapped optimizer.
        lr_lambda (function or list): A function which computes a multiplicative
            factor given an integer parameter epoch, or a list of such
            functions, one for each group in optimizer.param_groups.
        last_epoch (int): The index of last epoch. Default: -1.
        verbose (bool | str): If ``True``, prints a message to stdout for
            each update. Default: ``False``.

            .. deprecated:: 2.2
                ``verbose`` is deprecated. Please use ``get_last_lr()`` to access the
                learning rate.

    Example:
        >>> # xdoctest: +SKIP
        >>> # Assuming optimizer has two groups.
        >>> lambda1 = lambda epoch: epoch // 30
        >>> lambda2 = lambda epoch: 0.95 ** epoch
        >>> scheduler = LambdaLR(optimizer, lr_lambda=[lambda1, lambda2])
        >>> for epoch in range(100):
        >>>     train(...)
        >>>     validate(...)
        >>>     scheduler.step()
    """

    def __init__(
        self,
        optimizer: Optimizer,
        lr_lambda: Union[Callable[[int], float], List[Callable[[int], float]]],
        last_epoch=-1,
        verbose="deprecated",
    ):  # noqa: D107
        self.optimizer = optimizer

        self.lr_lambdas: List[Callable[[int], float]]
        if not isinstance(lr_lambda, list) and not isinstance(lr_lambda, tuple):
            self.lr_lambdas = [lr_lambda] * len(optimizer.param_groups)
        else:
            if len(lr_lambda) != len(optimizer.param_groups):
                raise ValueError(
                    f"Expected {len(optimizer.param_groups)} lr_lambdas, but got {len(lr_lambda)}"
                )
            self.lr_lambdas = list(lr_lambda)
        super().__init__(optimizer, last_epoch, verbose)

    def state_dict(self):
        """Return the state of the scheduler as a :class:`dict`.

        It contains an entry for every variable in self.__dict__ which
        is not the optimizer.
        The learning rate lambda functions will only be saved if they are callable objects
        and not if they are functions or lambdas.

        When saving or loading the scheduler, please make sure to also save or load the state of the optimizer.
        """
        state_dict = {
            key: value
            for key, value in self.__dict__.items()
            if key not in ("optimizer", "lr_lambdas")
        }
        state_dict["lr_lambdas"] = [None] * len(self.lr_lambdas)

        for idx, fn in enumerate(self.lr_lambdas):
            if not isinstance(fn, types.FunctionType):
                state_dict["lr_lambdas"][idx] = fn.__dict__.copy()

        return state_dict

    def load_state_dict(self, state_dict):
        """Load the scheduler's state.

        When saving or loading the scheduler, please make sure to also save or load the state of the optimizer.

        Args:
            state_dict (dict): scheduler state. Should be an object returned
                from a call to :meth:`state_dict`.
        """
        lr_lambdas = state_dict.pop("lr_lambdas")
        self.__dict__.update(state_dict)
        # Restore state_dict keys in order to prevent side effects
        # https://github.com/pytorch/pytorch/issues/32756
        state_dict["lr_lambdas"] = lr_lambdas

        for idx, fn in enumerate(lr_lambdas):
            if fn is not None:
                self.lr_lambdas[idx].__dict__.update(fn)

    def get_lr(self):
        """Compute learning rate."""
        _warn_get_lr_called_within_step(self)

        return [
            base_lr * lmbda(self.last_epoch)
            for lmbda, base_lr in zip(self.lr_lambdas, self.base_lrs)
        ]


~~~

**Result 4**

~~~
exit code 0, 1.2s
./src/transformers/utils/dummy_pt_objects.py:7317:def get_constant_schedule(*args, **kwargs):
./src/transformers/utils/dummy_pt_objects.py:7321:def get_constant_schedule_with_warmup(*args, **kwargs):
./src/transformers/utils/dummy_pt_objects.py:7325:def get_cosine_schedule_with_warmup(*args, **kwargs):
./src/transformers/utils/dummy_pt_objects.py:7329:def get_cosine_with_hard_restarts_schedule_with_warmup(*args, **kwargs):
./src/transformers/utils/dummy_pt_objects.py:7333:def get_inverse_sqrt_schedule(*args, **kwargs):
./src/transformers/utils/dummy_pt_objects.py:7337:def get_linear_schedule_with_warmup(*args, **kwargs):
./src/transformers/utils/dummy_pt_objects.py:7341:def get_polynomial_decay_schedule_with_warmup(*args, **kwargs):
./src/transformers/utils/dummy_pt_objects.py:7345:def get_scheduler(*args, **kwargs):
./tests/trainer/test_trainer.py:550:        from transformers.optimization import Adafactor, AdafactorSchedule
./tests/trainer/test_trainer.py:556:        lr_scheduler = AdafactorSchedule(optimizer)
./examples/research_projects/rag-end2end-retriever/lightning_base.py:121:    def get_lr_scheduler(self):
./examples/research_projects/seq2seq-distillation/lightning_base.py:121:    def get_lr_scheduler(self):
./examples/research_projects/rag/lightning_base.py:121:    def get_lr_scheduler(self):
./examples/legacy/pytorch-lightning/lightning_base.py:121:    def get_lr_scheduler(self):
Add inverse sqrt learning rate scheduler (#21495)

 tests/optimization/test_optimization.py | 5 +++++
 1 file changed, 5 insertions(+)
Update quality tooling for formatting (#21480)

 tests/optimization/test_optimization.py | 1 -
 1 file changed, 1 deletion(-)
[Test refactor 1/5] Per-folder tests reorganization (#15725)

 tests/optimization/test_optimization.py | 166 ++++++++++++++++++++++++++++++++
 1 file changed, 166 insertions(+)

~~~

**Assistant**

~~~
Every schedule factory uses a local function, including two the issue doesn't list: `get_inverse_sqrt_schedule` and `AdafactorSchedule`. I'll write the tests first.
~~~

#### 5. edit

~~~
{
 "path": "tests/optimization/test_optimization.py",
 "old": "            scheduler = scheduler_func(self.optimizer, **kwargs)\n            lrs_2 = unwrap_and_save_reload_schedule(scheduler, self.num_steps)\n            self.assertListEqual(lrs_1, lrs_2, msg=f\"failed for {scheduler_func} in save and reload\")\n",
 "new": "            scheduler = scheduler_func(self.optimizer, **kwargs)\n            lrs_2 = unwrap_and_save_reload_schedule(scheduler, self.num_steps)\n            self.assertListEqual(lrs_1, lrs_2, msg=f\"failed for {scheduler_func} in save and reload\")\n\n            # the state of a wrapped schedule holds the schedule function itself, so that has to be picklable\n            scheduler = scheduler_func(self.optimizer, **kwargs)\n            LambdaScheduleWrapper.wrap_scheduler(scheduler)\n            lrs_3 = unwrap_and_save_reload_schedule(scheduler, self.num_steps)\n            self.assertListEqual(lrs_1, lrs_3, msg=f\"failed for {scheduler_func} in wrapped save and reload\")\n\n    def get_optimizer(self):\n        params = [nn.Parameter(torch.ones(2)) for _ in range(2)]\n        return AdamW([{\"params\": params[:1]}, {\"params\": params[1:], \"lr\": 5.0}], lr=10.0, no_deprecation_warning=True)\n\n    def check_pickle(self, scheduler, num_steps=15):\n        # go through the warmup, the decay and past the last training step\n        for fn in scheduler.lr_lambdas:\n            reloaded_fn = pickle.loads(pickle.dumps(fn))\n            self.assertListEqual([fn(i) for i in range(num_steps)], [reloaded_fn(i) for i in range(num_steps)])\n\n        for _ in range(3):\n            scheduler.step()\n        reloaded = pickle.loads(pickle.dumps(scheduler))\n        for _ in range(num_steps):\n            self.assertListEqual(scheduler.get_last_lr(), reloaded.get_last_lr())\n            scheduler.step()\n            reloaded.step()\n\n    def test_schedulers_are_picklable(self):\n        for name in SchedulerType:\n            with self.subTest(name=name):\n                self.check_pickle(\n                    get_scheduler(name, self.get_optimizer(), num_warmup_steps=2, num_training_steps=10)\n                )\n\n    def test_schedulers_with_optional_args_are_picklable(self):\n        common_kwargs = {\"num_warmup_steps\": 2, \"num_training_steps\": 10}\n        scheds = {\n            get_cosine_schedule_with_warmup: {**common_kwargs, \"num_cycles\": 1.5},\n            get_cosine_with_hard_restarts_schedule_with_warmup: {**common_kwargs, \"num_cycles\": 2},\n            get_polynomial_decay_schedule_with_warmup: {**common_kwargs, \"power\": 2.0, \"lr_end\": 1e-3},\n            get_inverse_sqrt_schedule: {\"num_warmup_steps\": 2, \"timescale\": 5},\n        }\n        for scheduler_func, kwargs in scheds.items():\n            with self.subTest(scheduler_func=scheduler_func.__name__):\n                self.check_pickle(scheduler_func(self.get_optimizer(), **kwargs))\n\n    def test_adafactor_schedule_is_picklable(self):\n        for initial_lr in [0.0, 0.5]:\n            with self.subTest(initial_lr=initial_lr):\n                optimizer = Adafactor([nn.Parameter(torch.ones(2))])\n                scheduler = get_adafactor_schedule(optimizer, initial_lr)\n                self.assertListEqual(scheduler.get_lr(), [initial_lr])\n                self.check_pickle(scheduler)\n\n    def test_load_state_dict_without_lambda_state(self):\n        # checkpoints saved when the schedules were plain functions have `None` as the state of each of them\n        for name in SchedulerType:\n            with self.subTest(name=name):\n                kwargs = {\"num_warmup_steps\": 2, \"num_training_steps\": 10}\n                scheduler = get_scheduler(name, self.get_optimizer(), **kwargs)\n                for _ in range(5):\n                    scheduler.step()\n                state_dict = scheduler.state_dict()\n                state_dict[\"lr_lambdas\"] = [None, None]\n\n                reloaded = get_scheduler(name, self.get_optimizer(), **kwargs)\n                reloaded.load_state_dict(state_dict)\n                self.assertListEqual(unwrap_schedule(scheduler), unwrap_schedule(reloaded))\n\n\nclass LambdaScheduleWrapper:\n    \"\"\"See https://github.com/huggingface/transformers/issues/21689\"\"\"\n\n    def __init__(self, fn):\n        self.fn = fn\n\n    def __call__(self, *args, **kwargs):\n        return self.fn(*args, **kwargs)\n\n    @classmethod\n    def wrap_scheduler(cls, scheduler):\n        scheduler.lr_lambdas = list(map(cls, scheduler.lr_lambdas))\n"
}
~~~

**Result 5**

~~~
Edited tests/optimization/test_optimization.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "tests/optimization/test_optimization.py",
 "old": "        get_polynomial_decay_schedule_with_warmup,\n    )\n\n",
 "new": "        get_polynomial_decay_schedule_with_warmup,\n        get_scheduler,\n    )\n    from transformers.optimization import get_adafactor_schedule\n\n"
}
~~~

**Result 6**

~~~
Edited tests/optimization/test_optimization.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "tests/optimization/test_optimization.py",
 "old": "import os\nimport tempfile\nimport unittest\n\nfrom transformers import is_torch_available\nfrom transformers.testing_utils import require_torch\n",
 "new": "import os\nimport pickle\nimport tempfile\nimport unittest\n\nfrom transformers import SchedulerType, is_torch_available\nfrom transformers.testing_utils import require_torch\n"
}
~~~

#### 8. bash

~~~
python -c "from transformers import SchedulerType"; python -m pytest tests/optimization/test_optimization.py -q 2>&1 | grep -v Warn | tail -40
~~~

**Result 7**

~~~
Edited tests/optimization/test_optimization.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 8**

~~~
exit code 0, 15.2s
            with self.subTest(scheduler_func=scheduler_func.__name__):
>               self.check_pickle(scheduler_func(self.get_optimizer(), **kwargs))

tests/optimization/test_optimization.py:216:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

self = <tests.optimization.test_optimization.ScheduleInitTest testMethod=test_schedulers_with_optional_args_are_picklable>
scheduler = <torch.optim.lr_scheduler.LambdaLR object at 0x7fffcdafb910>
num_steps = 15

    def check_pickle(self, scheduler, num_steps=15):
        # go through the warmup, the decay and past the last training step
        for fn in scheduler.lr_lambdas:
>           reloaded_fn = pickle.loads(pickle.dumps(fn))
E           AttributeError: Can't pickle local object 'get_cosine_schedule_with_warmup.<locals>.lr_lambda'

tests/optimization/test_optimization.py:188: AttributeError
=============================== warnings summary ===============================
src/transformers/optimization.py:346
tests/optimization/test_optimization.py::OptimizationTest::test_adam_w
    warnings.warn(

tests/optimization/test_optimization.py::ScheduleInitTest::test_load_state_dict_without_lambda_state
tests/optimization/test_optimization.py::ScheduleInitTest::test_schedulers
    warnings.warn(

tests/optimization/test_optimization.py::ScheduleInitTest::test_load_state_dict_without_lambda_state
tests/optimization/test_optimization.py::ScheduleInitTest::test_schedulers
    _warn_get_lr_called_within_step(self)

tests/optimization/test_optimization.py::ScheduleInitTest::test_schedulers
    state_dict = torch.load(file_name)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/optimization/test_optimization.py::ScheduleInitTest::test_adafactor_schedule_is_picklable
FAILED tests/optimization/test_optimization.py::ScheduleInitTest::test_schedulers
FAILED tests/optimization/test_optimization.py::ScheduleInitTest::test_schedulers_are_picklable
FAILED tests/optimization/test_optimization.py::ScheduleInitTest::test_schedulers_with_optional_args_are_picklable
4 failed, 3 passed, 7 warnings in 3.08s

~~~

**Assistant**

~~~
These fail for the issue's reason: "Can't pickle local object". The backward-compatibility case passes, as it should. Now the source.
~~~

#### 9. edit

~~~
{
 "path": "src/transformers/optimization.py",
 "old": "import math\nimport warnings\nfrom typing",
 "new": "import math\nimport warnings\nfrom functools import partial\nfrom typing"
}
~~~

**Result 9**

~~~
Edited src/transformers/optimization.py (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "src/transformers/optimization.py",
 "old": "logger = logging.get_logger(__name__)\n\n\ndef get_constant_schedule(",
 "new": "logger = logging.get_logger(__name__)\n\n\n# The functions passed to `LambdaLR` are defined at the module level (with their parameters bound by `partial`) rather\n# than as lambdas or local functions, so that the schedulers can be pickled.\n\n\ndef _get_constant_schedule_lr_lambda(current_step: int):\n    return 1\n\n\ndef get_constant_schedule("
}
~~~

**Result 10**

~~~
Edited src/transformers/optimization.py (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "src/transformers/optimization.py",
 "old": "    return LambdaLR(optimizer, lambda _: 1, last_epoch=last_epoch)\n\n\n",
 "new": "    return LambdaLR(optimizer, _get_constant_schedule_lr_lambda, last_epoch=last_epoch)\n\n\ndef _get_constant_schedule_with_warmup_lr_lambda(current_step: int, *, num_warmup_steps: int):\n    if current_step < num_warmup_steps:\n        return float(current_step) / float(max(1.0, num_warmup_steps))\n    return 1.0\n\n\n"
}
~~~

**Result 11**

~~~
Edited src/transformers/optimization.py (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "src/transformers/optimization.py",
 "old": "\n    def lr_lambda(current_step: int):\n        if current_step < num_warmup_steps:\n            return float(current_step) / float(max(1.0, num_warmup_steps))\n        return 1.0\n\n    return LambdaLR(optimizer, lr_lambda, last_epoch=last_epoch)\n\n\n",
 "new": "    lr_lambda = partial(_get_constant_schedule_with_warmup_lr_lambda, num_warmup_steps=num_warmup_steps)\n    return LambdaLR(optimizer, lr_lambda, last_epoch=last_epoch)\n\n\ndef _get_linear_schedule_with_warmup_lr_lambda(current_step: int, *, num_warmup_steps: int, num_training_steps: int):\n    if current_step < num_warmup_steps:\n        return float(current_step) / float(max(1, num_warmup_steps))\n    return max(0.0, float(num_training_steps - current_step) / float(max(1, num_training_steps - num_warmup_steps)))\n\n\n"
}
~~~

**Result 12**

~~~
Edited src/transformers/optimization.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "src/transformers/optimization.py",
 "old": "\n    def lr_lambda(current_step: int):\n        if current_step < num_warmup_steps:\n            return float(current_step) / float(max(1, num_warmup_steps))\n        return max(\n            0.0, float(num_training_steps - current_step) / float(max(1, num_training_steps - num_warmup_steps))\n        )\n\n    return LambdaLR(optimizer, lr_lambda, last_epoch)\n\n\n",
 "new": "    lr_lambda = partial(\n        _get_linear_schedule_with_warmup_lr_lambda,\n        num_warmup_steps=num_warmup_steps,\n        num_training_steps=num_training_steps,\n    )\n    return LambdaLR(optimizer, lr_lambda, last_epoch)\n\n\ndef _get_cosine_schedule_with_warmup_lr_lambda(\n    current_step: int, *, num_warmup_steps: int, num_training_steps: int, num_cycles: float\n):\n    if current_step < num_warmup_steps:\n        return float(current_step) / float(max(1, num_warmup_steps))\n    progress = float(current_step - num_warmup_steps) / float(max(1, num_training_steps - num_warmup_steps))\n    return max(0.0, 0.5 * (1.0 + math.cos(math.pi * float(num_cycles) * 2.0 * progress)))\n\n\n"
}
~~~

**Result 13**

~~~
Edited src/transformers/optimization.py (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "src/transformers/optimization.py",
 "old": "\n    def lr_lambda(current_step):\n        if current_step < num_warmup_steps:\n            return float(current_step) / float(max(1, num_warmup_steps))\n        progress = float(current_step - num_warmup_steps) / float(max(1, num_training_steps - num_warmup_steps))\n        return max(0.0, 0.5 * (1.0 + math.cos(math.pi * float(num_cycles) * 2.0 * progress)))\n\n    return LambdaLR(optimizer, lr_lambda, last_epoch)\n\n\n",
 "new": "    lr_lambda = partial(\n        _get_cosine_schedule_with_warmup_lr_lambda,\n        num_warmup_steps=num_warmup_steps,\n        num_training_steps=num_training_steps,\n        num_cycles=num_cycles,\n    )\n    return LambdaLR(optimizer, lr_lambda, last_epoch)\n\n\ndef _get_cosine_with_hard_restarts_schedule_with_warmup_lr_lambda(\n    current_step: int, *, num_warmup_steps: int, num_training_steps: int, num_cycles: int\n):\n    if current_step < num_warmup_steps:\n        return float(current_step) / float(max(1, num_warmup_steps))\n    progress = float(current_step - num_warmup_steps) / float(max(1, num_training_steps - num_warmup_steps))\n    if progress >= 1.0:\n        return 0.0\n    return max(0.0, 0.5 * (1.0 + math.cos(math.pi * ((float(num_cycles) * progress) % 1.0))))\n\n\n"
}
~~~

**Result 14**

~~~
Edited src/transformers/optimization.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "src/transformers/optimization.py",
 "old": "\n    def lr_lambda(current_step):\n        if current_step < num_warmup_steps:\n            return float(current_step) / float(max(1, num_warmup_steps))\n        progress = float(current_step - num_warmup_steps) / float(max(1, num_training_steps - num_warmup_steps))\n        if progress >= 1.0:\n            return 0.0\n        return max(0.0, 0.5 * (1.0 + math.cos(math.pi * ((float(num_cycles) * progress) % 1.0))))\n\n    return LambdaLR(optimizer, lr_lambda, last_epoch)\n\n\n",
 "new": "    lr_lambda = partial(\n        _get_cosine_with_hard_restarts_schedule_with_warmup_lr_lambda,\n        num_warmup_steps=num_warmup_steps,\n        num_training_steps=num_training_steps,\n        num_cycles=num_cycles,\n    )\n    return LambdaLR(optimizer, lr_lambda, last_epoch)\n\n\ndef _get_polynomial_decay_schedule_with_warmup_lr_lambda(\n    current_step: int,\n    *,\n    num_warmup_steps: int,\n    num_training_steps: int,\n    lr_end: float,\n    power: float,\n    lr_init: float,\n):\n    if current_step < num_warmup_steps:\n        return float(current_step) / float(max(1, num_warmup_steps))\n    elif current_step > num_training_steps:\n        return lr_end / lr_init  # as LambdaLR multiplies by lr_init\n    else:\n        lr_range = lr_init - lr_end\n        decay_steps = num_training_steps - num_warmup_steps\n        pct_remaining = 1 - (current_step - num_warmup_steps) / decay_steps\n        decay = lr_range * pct_remaining**power + lr_end\n        return decay / lr_init  # as LambdaLR multiplies by lr_init\n\n\n"
}
~~~

**Result 15**

~~~
Edited src/transformers/optimization.py (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "src/transformers/optimization.py",
 "old": "    def lr_lambda(current_step: int):\n        if current_step < num_warmup_steps:\n            return float(current_step) / float(max(1, num_warmup_steps))\n        elif current_step > num_training_steps:\n            return lr_end / lr_init  # as LambdaLR multiplies by lr_init\n        else:\n            lr_range = lr_init - lr_end\n            decay_steps = num_training_steps - num_warmup_steps\n            pct_remaining = 1 - (current_step - num_warmup_steps) / decay_steps\n            decay = lr_range * pct_remaining**power + lr_end\n            return decay / lr_init  # as LambdaLR multiplies by lr_init\n\n    return LambdaLR(optimizer, lr_lambda, last_epoch)\n\n\n",
 "new": "    lr_lambda = partial(\n        _get_polynomial_decay_schedule_with_warmup_lr_lambda,\n        num_warmup_steps=num_warmup_steps,\n        num_training_steps=num_training_steps,\n        lr_end=lr_end,\n        power=power,\n        lr_init=lr_init,\n    )\n    return LambdaLR(optimizer, lr_lambda, last_epoch)\n\n\ndef _get_inverse_sqrt_schedule_lr_lambda(current_step: int, *, num_warmup_steps: int, timescale: int):\n    if current_step < num_warmup_steps:\n        return float(current_step) / float(max(1, num_warmup_steps))\n    shift = timescale - num_warmup_steps\n    decay = 1.0 / math.sqrt((current_step + shift) / timescale)\n    return decay\n\n\n"
}
~~~

**Result 16**

~~~
Edited src/transformers/optimization.py (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "src/transformers/optimization.py",
 "old": "    def lr_lambda(current_step: int):\n        if current_step < num_warmup_steps:\n            return float(current_step) / float(max(1, num_warmup_steps))\n        shift = timescale - num_warmup_steps\n        decay = 1.0 / math.sqrt((current_step + shift) / timescale)\n        return decay\n\n    return",
 "new": "    lr_lambda = partial(_get_inverse_sqrt_schedule_lr_lambda, num_warmup_steps=num_warmup_steps, timescale=timescale)\n    return"
}
~~~

**Result 17**

~~~
Edited src/transformers/optimization.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "src/transformers/optimization.py",
 "old": "class AdafactorSchedule(LambdaLR):",
 "new": "def _get_adafactor_schedule_lr_lambda(current_step: int, *, initial_lr: float):\n    return initial_lr\n\n\nclass AdafactorSchedule(LambdaLR):"
}
~~~

**Result 18**

~~~
Edited src/transformers/optimization.py (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "src/transformers/optimization.py",
 "old": "        def lr_lambda(_):\n            return initial_lr\n\n        for group",
 "new": "        lr_lambda = partial(_get_adafactor_schedule_lr_lambda, initial_lr=initial_lr)\n\n        for group"
}
~~~

**Result 19**

~~~
Edited src/transformers/optimization.py (1 replacement(s)).
~~~

#### 20. bash

~~~
{
 "command": "python -m pytest tests/optimization/test_optimization.py -q 2>&1 | grep -v Warn | tail -40; python -m pytest tests/trainer/test_trainer.py -q -k \"adafactor or schedul or resume or custom_optim or checkpoint\" 2>&1 | tail -15; git diff src; black --check src/transformers/optimization.py tests/optimization; ruff src/transformers/optimization.py tests/optimization; python utils/check_repo.py 2>&1 | tail -5",
 "timeout_s": 900
}
~~~

**Result 20**

~~~
exit code 0, 35.2s
.......                                                                  [100%]
=============================== warnings summary ===============================
src/transformers/optimization.py:394
tests/optimization/test_optimization.py::OptimizationTest::test_adam_w
    warnings.warn(

tests/optimization/test_optimization.py::ScheduleInitTest::test_adafactor_schedule_is_picklable
tests/optimization/test_optimization.py::ScheduleInitTest::test_load_state_dict_without_lambda_state
tests/optimization/test_optimization.py::ScheduleInitTest::test_schedulers
tests/optimization/test_optimization.py::ScheduleInitTest::test_schedulers_are_picklable
tests/optimization/test_optimization.py::ScheduleInitTest::test_schedulers_with_optional_args_are_picklable
    warnings.warn(

tests/optimization/test_optimization.py::ScheduleInitTest::test_load_state_dict_without_lambda_state
tests/optimization/test_optimization.py::ScheduleInitTest::test_schedulers
    _warn_get_lr_called_within_step(self)

tests/optimization/test_optimization.py::ScheduleInitTest::test_schedulers
    state_dict = torch.load(file_name)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
7 passed, 10 warnings in 1.69s

==================================== ERRORS ====================================
________________ ERROR collecting tests/trainer/test_trainer.py ________________
ImportError while importing test module '/testbed/tests/trainer/test_trainer.py'.
Hint: make sure your test modules/packages have valid Python names.
Traceback:
/usr/local/lib/python3.10/importlib/__init__.py:126: in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
tests/trainer/test_trainer.py:32: in <module>
    from huggingface_hub import HfFolder, Repository, delete_repo, set_access_token
E   ImportError: cannot import name 'set_access_token' from 'huggingface_hub' (/usr/local/lib/python3.10/site-packages/huggingface_hub/__init__.py)
=========================== short test summary info ============================
ERROR tests/trainer/test_trainer.py
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
1 error in 0.30s
diff --git a/src/transformers/optimization.py b/src/transformers/optimization.py
index 659b92a59..396f76f4d 100644
--- a/src/transformers/optimization.py
+++ b/src/transformers/optimization.py
@@ -16,6 +16,7 @@

 import math
 import warnings
+from functools import partial
 from typing import Callable, Iterable, Optional, Tuple, Union

 import torch
@@ -31,6 +32,14 @@ from .utils.versions import require_version
 logger = logging.get_logger(__name__)


+# The functions passed to `LambdaLR` are defined at the module level (with their parameters bound by `partial`) rather
+# than as lambdas or local functions, so that the schedulers can be pickled.
+
+
+def _get_constant_schedule_lr_lambda(current_step: int):
+    return 1
+
+
 def get_constant_schedule(optimizer: Optimizer, last_epoch: int = -1):
     """
     Create a schedule with a constant learning rate, using the learning rate set in optimizer.
@@ -44,7 +53,13 @@ def get_constant_schedule(optimizer: Optimizer, last_epoch: int = -1):
     Return:
         `torch.optim.lr_scheduler.LambdaLR` with the appropriate schedule.
     """
-    return LambdaLR(optimizer, lambda _: 1, last_epoch=last_epoch)
+    return LambdaLR(optimizer, _get_constant_schedule_lr_lambda, last_epoch=last_epoch)
+
+
+def _get_constant_schedule_with_warmup_lr_lambda(current_step: int, *, num_warmup_steps: int):
+    if current_step < num_warmup_steps:
+        return float(current_step) / float(max(1.0, num_warmup_steps))
+    return 1.0


 def get_constant_schedule_with_warmup(optimizer: Optimizer, num_warmup_steps: int, last_epoch: int = -1):
@@ -63,13 +78,14 @@ def get_constant_schedule_with_warmup(optimizer: Optimizer, num_warmup_steps: in
     Return:
         `torch.optim.lr_scheduler.LambdaLR` with the appropriate schedule.
     """
+    lr_lambda = partial(_get_constant_schedule_with_warmup_lr_lambda, num_warmup_steps=num_warmup_steps)
+    return LambdaLR(optimizer, lr_lambda, last_epoch=last_epoch)

-    def lr_lambda(current_step: int):
-        if current_step < num_warmup_steps:
-            return float(current_step) / float(max(1.0, num_warmup_steps))
-        return 1.0

-    return LambdaLR(optimizer, lr_lambda, last_epoch=last_epoch)
+def _get_linear_schedule_with_warmup_lr_lambda(current_step: int, *, num_warmup_steps: int, num_training_steps: int):
+    if current_step < num_warmup_steps:
+        return float(current_step) / float(max(1, num_warmup_steps))
+    return max(0.0, float(num_training_steps - current_step) / float(max(1, num_training_steps - num_warmup_steps)))


 def get_linear_schedule_with_warmup(optimizer, num_warmup_steps, num_training_steps, last_epoch=-1):
@@ -90,15 +106,21 @@ def get_linear_schedule_with_warmup(optimizer, num_warmup_steps, num_training_st
     Return:
         `torch.optim.lr_scheduler.LambdaLR` with the appropriate schedule.
     """
+    lr_lambda = partial(
+        _get_linear_schedule_with_warmup_lr_lambda,
+        num_warmup_steps=num_warmup_steps,
+        num_training_steps=num_training_steps,
+    )
+    return LambdaLR(optimizer, lr_lambda, last_epoch)

-    def lr_lambda(current_step: int):
-        if current_step < num_warmup_steps:
-            return float(current_step) / float(max(1, num_warmup_steps))
-        return max(
-            0.0, float(num_training_steps - current_step) / float(max(1, num_training_steps - num_warmup_steps))
-        )

-    return LambdaLR(optimizer, lr_lambda, last_epoch)
+def _get_cosine_schedule_with_warmup_lr_lambda(
+    current_step: int, *, num_warmup_steps: int, num_training_steps: int, num_cycles: float
+):
+    if current_step < num_warmup_steps:
+        return float(current_step) / float(max(1, num_warmup_steps))
+    progress = float(current_step - num_warmup_steps) / float(max(1, num_training_steps - num_warmup_steps))
+    return max(0.0, 0.5 * (1.0 + math.cos(math.pi * float(num_cycles) * 2.0 * progress)))


 def get_cosine_schedule_with_warmup(
@@ -125,14 +147,24 @@ def get_cosine_schedule_with_warmup(
     Return:
         `torch.optim.lr_scheduler.LambdaLR` with the appropriate schedule.
     """
+    lr_lambda = partial(
+        _get_cosine_schedule_with_warmup_lr_lambda,
+        num_warmup_steps=num_warmup_steps,
+        num_training_steps=num_training_steps,
+        num_cycles=num_cycles,
+    )
+    return LambdaLR(optimizer, lr_lambda, last_epoch)

-    def lr_lambda(current_step):
-        if current_step < num_warmup_steps:
-            return float(current_step) / float(max(1, num_warmup_steps))
-        progress = float(current_step - num_warmup_steps) / float(max(1, num_training_steps - num_warmup_steps))
-        return max(0.0, 0.5 * (1.0 + math.cos(math.pi * float(num_cycles) * 2.0 * progress)))

-    return LambdaLR(optimizer, lr_lambda, last_epoch)
+def _get_cosine_with_hard_restarts_schedule_with_warmup_lr_lambda(
+    current_step: int, *, num_warmup_steps: int, num_training_steps: int, num_cycles: int
+):
+    if current_step < num_warmup_steps:
+        return float(current_step) / float(max(1, num_warmup_steps))
+    progress = float(current_step - num_warmup_steps) / float(max(1, num_training_steps - num_warmup_steps))
+    if progress >= 1.0:
+        return 0.0
+    return max(0.0, 0.5 * (1.0 + math.cos(math.pi * ((float(num_cycles) * progress) % 1.0))))


 def get_cosine_with_hard_restarts_schedule_with_warmup(
@@ -158,16 +190,34 @@ def get_cosine_with_hard_restarts_schedule_with_warmup(
     Return:
         `torch.optim.lr_scheduler.LambdaLR` with the appropriate schedule.
     """
+    lr_lambda = partial(
+        _get_cosine_with_hard_restarts_schedule_with_warmup_lr_lambda,
+        num_warmup_steps=num_warmup_steps,
+        num_training_steps=num_training_steps,
+        num_cycles=num_cycles,
+    )
+    return LambdaLR(optimizer, lr_lambda, last_epoch)

-    def lr_lambda(current_step):
-        if current_step < num_warmup_steps:
-            return float(current_step) / float(max(1, num_warmup_steps))
-        progress = float(current_step - num_warmup_steps) / float(max(1, num_training_steps - num_warmup_steps))
-        if progress >= 1.0:
-            return 0.0
-        return max(0.0, 0.5 * (1.0 + math.cos(math.pi * ((float(num_cycles) * progress) % 1.0))))

-    return LambdaLR(optimizer, lr_lambda, last_epoch)
+def _get_polynomial_decay_schedule_with_warmup_lr_lambda(
+    current_step: int,
+    *,
+    num_warmup_steps: int,
+    num_training_steps: int,
+    lr_end: float,
+    power: float,
+    lr_init: float,
+):
+    if current_step < num_warmup_steps:
+        return float(current_step) / float(max(1, num_warmup_steps))
+    elif current_step > num_training_steps:
+        return lr_end / lr_init  # as LambdaLR multiplies by lr_init
+    else:
+        lr_range = lr_init - lr_end
+        decay_steps = num_training_steps - num_warmup_steps
+        pct_remaining = 1 - (current_step - num_warmup_steps) / decay_steps
+        decay = lr_range * pct_remaining**power + lr_end
+        return decay / lr_init  # as LambdaLR multiplies by lr_init


 def get_polynomial_decay_schedule_with_warmup(
@@ -205,21 +255,25 @@ def get_polynomial_decay_schedule_with_warmup(
     if not (lr_init > lr_end):
         raise ValueError(f"lr_end ({lr_end}) must be be smaller than initial lr ({lr_init})")

-    def lr_lambda(current_step: int):
-        if current_step < num_warmup_steps:
-            return float(current_step) / float(max(1, num_warmup_steps))
-        elif current_step > num_training_steps:
-            return lr_end / lr_init  # as LambdaLR multiplies by lr_init
-        else:
-            lr_range = lr_init - lr_end
-            decay_steps = num_training_steps - num_warmup_steps
-            pct_remaining = 1 - (current_step - num_warmup_steps) / decay_steps
-            decay = lr_range * pct_remaining**power + lr_end
-            return decay / lr_init  # as LambdaLR multiplies by lr_init
-
+    lr_lambda = partial(
+        _get_polynomial_decay_schedule_with_warmup_lr_lambda,
+        num_warmup_steps=num_warmup_steps,
+        num_training_steps=num_training_steps,
+        lr_end=lr_end,
+        power=power,
+        lr_init=lr_init,
+    )
     return LambdaLR(optimizer, lr_lambda, last_epoch)


+def _get_inverse_sqrt_schedule_lr_lambda(current_step: int, *, num_warmup_steps: int, timescale: int):
+    if current_step < num_warmup_steps:
+        return float(current_step) / float(max(1, num_warmup_steps))
+    shift = timescale - num_warmup_steps
+    decay = 1.0 / math.sqrt((current_step + shift) / timescale)
+    return decay
+
+
 def get_inverse_sqrt_schedule(
     optimizer: Optimizer, num_warmup_steps: int, timescale: int = None, last_epoch: int = -1
 ):
@@ -246,13 +300,7 @@ def get_inverse_sqrt_schedule(
     if timescale is None:
         timescale = num_warmup_steps

-    def lr_lambda(current_step: int):
-        if current_step < num_warmup_steps:
-            return float(current_step) / float(max(1, num_warmup_steps))
-        shift = timescale - num_warmup_steps
-        decay = 1.0 / math.sqrt((current_step + shift) / timescale)
-        return decay
-
+    lr_lambda = partial(_get_inverse_sqrt_schedule_lr_lambda, num_warmup_steps=num_warmup_steps, timescale=timescale)
     return LambdaLR(optimizer, lr_lambda, last_epoch=last_epoch)


@@ -663,6 +711,10 @@ class Adafactor(Optimizer):
         return loss


+def _get_adafactor_schedule_lr_lambda(current_step: int, *, initial_lr: float):
+    return initial_lr
+
+
 class AdafactorSchedule(LambdaLR):
     """
     Since [`~optimization.Adafactor`] performs its own scheduling, if the training loop relies on a scheduler (e.g.,
@@ -672,8 +724,7 @@ class AdafactorSchedule(LambdaLR):
     """

     def __init__(self, optimizer, initial_lr=0.0):
-        def lr_lambda(_):
-            return initial_lr
+        lr_lambda = partial(_get_adafactor_schedule_lr_lambda, initial_lr=initial_lr)

         for group in optimizer.param_groups:
             group["initial_lr"] = initial_lr
would reformat /testbed/tests/optimization/test_optimization.py

Oh no! 💥 💔 💥
1 file would be reformatted, 3 files would be left unchanged.
/usr/bin/bash: line 1: ruff: command not found
Checking all models are in at least one auto class.
/testbed/utils/check_repo.py:599: UserWarning: Full quality checks require all backends to be installed (with `pip install -e .[dev]` in the Transformers repo, the following are missing: TensorFlow, Flax. While it's probably fine as long as you didn't make any change in one of those backends modeling files, you should probably execute the command above to be on the safe side.
  warnings.warn(
Checking all names in auto name mappings are defined.
Checking all keys in auto name mappings are defined in `CONFIG_MAPPING_NAMES`.

~~~

#### 21. edit

~~~
{
 "path": "tests/optimization/test_optimization.py",
 "old": "                self.check_pickle(\n                    get_scheduler(name, self.get_optimizer(), num_warmup_steps=2, num_training_steps=10)\n                )",
 "new": "                self.check_pickle(get_scheduler(name, self.get_optimizer(), num_warmup_steps=2, num_training_steps=10))"
}
~~~

#### 22. bash

~~~
black --check src/transformers/optimization.py tests/optimization; python -m pytest tests/optimization/test_optimization.py -q 2>&1 | tail -1; git status --short
~~~

**Result 21**

~~~
Edited tests/optimization/test_optimization.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 22**

~~~
exit code 0, 21.1s
All done! ✨ 🍰 ✨
4 files would be left unchanged.
7 passed, 10 warnings in 6.08s
 M src/transformers/optimization.py
 M tests/optimization/test_optimization.py

~~~

**Assistant**

~~~
All the learning rate schedulers in `src/transformers/optimization.py` can now be pickled, and so can their schedule functions. Learning rates and public function signatures are unchanged.

**The fix:** I followed the issue's suggestion. Each lambda or local function passed to `LambdaLR` is now a private module-level function, with its parameters bound by `functools.partial`. The constant schedule takes no parameters, so it uses a plain function.

This covers the six functions named in the issue. I also fixed two others with the same problem: `get_inverse_sqrt_schedule` and `AdafactorSchedule` (used by `get_adafactor_schedule`).

**Checkpoints:** scheduler states saved before this change still load and continue with the same learning rates. Wrapped schedules like the issue's `LambdaWrapper` now save and reload correctly through `state_dict()`.

**Tests:** I added these to `tests/optimization/test_optimization.py`, and the whole file passes:
- saving and reloading a wrapped schedule, as in the issue
- pickling every scheduler type, with default and optional arguments, two parameter groups, and steps past the end of training
- pickling the Adafactor schedule
- loading an old-style checkpoint

The pickling tests failed before the fix with "Can't pickle local object".

**Not checked:** `tests/trainer/test_trainer.py` can't run in this environment, because the installed `huggingface_hub` no longer provides `set_access_token`. The trainer integration is therefore untested here. `ruff` isn't installed either, but `black` passes.
~~~

Session completed.
