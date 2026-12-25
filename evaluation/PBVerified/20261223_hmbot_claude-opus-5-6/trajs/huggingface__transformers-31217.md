# huggingface__transformers-31217

Local evaluation result: unresolved.

Submitted patch SHA-256: `1dfe38995c0e530d5ada1672016bf648690b8239cfd2aee2e38ce6893f531d95`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cat src/transformers/pipelines/visual_question_answering.py; git log --oneline -5 -- src/transformers/pipelines/visual_question_answering.py; git status --short | head
~~~

#### 2. bash

~~~
cat tests/pipelines/test_pipelines_visual_question_answering.py; cat src/transformers/pipelines/pt_utils.py; grep -n "class KeyDataset\|class KeyPairDataset" -r src tests docs
~~~

**Result 1**

~~~
exit code 0, 1.4s
from typing import Union

from ..utils import add_end_docstrings, is_torch_available, is_vision_available, logging
from .base import Pipeline, build_pipeline_init_args


if is_vision_available():
    from PIL import Image

    from ..image_utils import load_image

if is_torch_available():
    from ..models.auto.modeling_auto import MODEL_FOR_VISUAL_QUESTION_ANSWERING_MAPPING_NAMES

logger = logging.get_logger(__name__)


@add_end_docstrings(build_pipeline_init_args(has_tokenizer=True, has_image_processor=True))
class VisualQuestionAnsweringPipeline(Pipeline):
    """
    Visual Question Answering pipeline using a `AutoModelForVisualQuestionAnswering`. This pipeline is currently only
    available in PyTorch.

    Example:

    ```python
    >>> from transformers import pipeline

    >>> oracle = pipeline(model="dandelin/vilt-b32-finetuned-vqa")
    >>> image_url = "https://huggingface.co/datasets/Narsil/image_dummy/raw/main/lena.png"
    >>> oracle(question="What is she wearing ?", image=image_url)
    [{'score': 0.948, 'answer': 'hat'}, {'score': 0.009, 'answer': 'fedora'}, {'score': 0.003, 'answer': 'clothes'}, {'score': 0.003, 'answer': 'sun hat'}, {'score': 0.002, 'answer': 'nothing'}]

    >>> oracle(question="What is she wearing ?", image=image_url, top_k=1)
    [{'score': 0.948, 'answer': 'hat'}]

    >>> oracle(question="Is this a person ?", image=image_url, top_k=1)
    [{'score': 0.993, 'answer': 'yes'}]

    >>> oracle(question="Is this a man ?", image=image_url, top_k=1)
    [{'score': 0.996, 'answer': 'no'}]
    ```

    Learn more about the basics of using a pipeline in the [pipeline tutorial](../pipeline_tutorial)

    This visual question answering pipeline can currently be loaded from [`pipeline`] using the following task
    identifiers: `"visual-question-answering", "vqa"`.

    The models that this pipeline can use are models that have been fine-tuned on a visual question answering task. See
    the up-to-date list of available models on
    [huggingface.co/models](https://huggingface.co/models?filter=visual-question-answering).
    """

    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.check_model_type(MODEL_FOR_VISUAL_QUESTION_ANSWERING_MAPPING_NAMES)

    def _sanitize_parameters(self, top_k=None, padding=None, truncation=None, timeout=None, **kwargs):
        preprocess_params, postprocess_params = {}, {}
        if padding is not None:
            preprocess_params["padding"] = padding
        if truncation is not None:
            preprocess_params["truncation"] = truncation
        if timeout is not None:
            preprocess_params["timeout"] = timeout
        if top_k is not None:
            postprocess_params["top_k"] = top_k
        return preprocess_params, {}, postprocess_params

    def __call__(self, image: Union["Image.Image", str], question: str = None, **kwargs):
        r"""
        Answers open-ended questions about images. The pipeline accepts several types of inputs which are detailed
        below:

        - `pipeline(image=image, question=question)`
        - `pipeline({"image": image, "question": question})`
        - `pipeline([{"image": image, "question": question}])`
        - `pipeline([{"image": image, "question": question}, {"image": image, "question": question}])`

        Args:
            image (`str`, `List[str]`, `PIL.Image` or `List[PIL.Image]`):
                The pipeline handles three types of images:

                - A string containing a http link pointing to an image
                - A string containing a local path to an image
                - An image loaded in PIL directly

                The pipeline accepts either a single image or a batch of images. If given a single image, it can be
                broadcasted to multiple questions.
            question (`str`, `List[str]`):
                The question(s) asked. If given a single question, it can be broadcasted to multiple images.
            top_k (`int`, *optional*, defaults to 5):
                The number of top labels that will be returned by the pipeline. If the provided number is higher than
                the number of labels available in the model configuration, it will default to the number of labels.
            timeout (`float`, *optional*, defaults to None):
                The maximum time in seconds to wait for fetching images from the web. If None, no timeout is set and
                the call may block forever.
        Return:
            A dictionary or a list of dictionaries containing the result. The dictionaries contain the following keys:

            - **label** (`str`) -- The label identified by the model.
            - **score** (`int`) -- The score attributed by the model for that label.
        """
        if isinstance(image, (Image.Image, str)) and isinstance(question, str):
            inputs = {"image": image, "question": question}
        else:
            """
            Supports the following format
            - {"image": image, "question": question}
            - [{"image": image, "question": question}]
            - Generator and datasets
            """
            inputs = image
        results = super().__call__(inputs, **kwargs)
        return results

    def preprocess(self, inputs, padding=False, truncation=False, timeout=None):
        image = load_image(inputs["image"], timeout=timeout)
        model_inputs = self.tokenizer(
            inputs["question"], return_tensors=self.framework, padding=padding, truncation=truncation
        )
        image_features = self.image_processor(images=image, return_tensors=self.framework)
        model_inputs.update(image_features)
        return model_inputs

    def _forward(self, model_inputs, **generate_kwargs):
        if self.model.can_generate():
            model_outputs = self.model.generate(**model_inputs, **generate_kwargs)
        else:
            model_outputs = self.model(**model_inputs)
        return model_outputs

    def postprocess(self, model_outputs, top_k=5):
        if self.model.can_generate():
            return [
                {"answer": self.tokenizer.decode(output_ids, skip_special_tokens=True).strip()}
                for output_ids in model_outputs
            ]
        else:
            if top_k > self.model.config.num_labels:
                top_k = self.model.config.num_labels

            if self.framework == "pt":
                probs = model_outputs.logits.sigmoid()[0]
                scores, ids = probs.topk(top_k)
            else:
                raise ValueError(f"Unsupported framework: {self.framework}")

            scores = scores.tolist()
            ids = ids.tolist()
            return [{"score": score, "answer": self.model.config.id2label[_id]} for score, _id in zip(scores, ids)]
a3f9221a4 Add generate kwargs to VQA pipeline (#29134)
1d489b3e6 Task-specific pipeline init args (#28439)
09dc99517 Add Blip2 model in VQA pipeline (#25532)
d114a6b71 Add timeout parameter to load_image function (#25184)
5b7ffd549 Avoid importing all models when instantiating a pipeline (#24960)

~~~

#### 3. bash

~~~
sed -n 1130,1290p src/transformers/pipelines/base.py; sed -n 60,160p src/transformers/pipelines/zero_shot_object_detection.py; grep -n "def __call__" -A60 src/transformers/pipelines/document_question_answering.py; grep -rn "vqa\|visual-question" docs/source/en --include=*.md | head -20
~~~

**Result 2**

~~~
exit code 0, 0.6s
# Copyright 2022 The HuggingFace Team. All rights reserved.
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

from transformers import MODEL_FOR_VISUAL_QUESTION_ANSWERING_MAPPING, is_vision_available
from transformers.pipelines import pipeline
from transformers.testing_utils import (
    is_pipeline_test,
    is_torch_available,
    nested_simplify,
    require_tf,
    require_torch,
    require_torch_accelerator,
    require_vision,
    slow,
    torch_device,
)

from .test_pipelines_common import ANY


if is_torch_available():
    import torch


if is_vision_available():
    from PIL import Image
else:

    class Image:
        @staticmethod
        def open(*args, **kwargs):
            pass


@is_pipeline_test
@require_torch
@require_vision
class VisualQuestionAnsweringPipelineTests(unittest.TestCase):
    model_mapping = MODEL_FOR_VISUAL_QUESTION_ANSWERING_MAPPING

    def get_test_pipeline(self, model, tokenizer, processor):
        vqa_pipeline = pipeline("visual-question-answering", model="hf-internal-testing/tiny-vilt-random-vqa")
        examples = [
            {
                "image": Image.open("./tests/fixtures/tests_samples/COCO/000000039769.png"),
                "question": "How many cats are there?",
            },
            {
                "image": "./tests/fixtures/tests_samples/COCO/000000039769.png",
                "question": "How many cats are there?",
            },
        ]
        return vqa_pipeline, examples

    def run_pipeline_test(self, vqa_pipeline, examples):
        outputs = vqa_pipeline(examples, top_k=1)
        self.assertEqual(
            outputs,
            [
                [{"score": ANY(float), "answer": ANY(str)}],
                [{"score": ANY(float), "answer": ANY(str)}],
            ],
        )

    @require_torch
    def test_small_model_pt(self):
        vqa_pipeline = pipeline("visual-question-answering", model="hf-internal-testing/tiny-vilt-random-vqa")
        image = "./tests/fixtures/tests_samples/COCO/000000039769.png"
        question = "How many cats are there?"

        outputs = vqa_pipeline(image=image, question="How many cats are there?", top_k=2)
        self.assertEqual(
            outputs, [{"score": ANY(float), "answer": ANY(str)}, {"score": ANY(float), "answer": ANY(str)}]
        )

        outputs = vqa_pipeline({"image": image, "question": question}, top_k=2)
        self.assertEqual(
            outputs, [{"score": ANY(float), "answer": ANY(str)}, {"score": ANY(float), "answer": ANY(str)}]
        )

    @require_torch
    @require_torch_accelerator
    def test_small_model_pt_blip2(self):
        vqa_pipeline = pipeline(
            "visual-question-answering", model="hf-internal-testing/tiny-random-Blip2ForConditionalGeneration"
        )
        image = "./tests/fixtures/tests_samples/COCO/000000039769.png"
        question = "How many cats are there?"

        outputs = vqa_pipeline(image=image, question=question)
        self.assertEqual(outputs, [{"answer": ANY(str)}])

        outputs = vqa_pipeline({"image": image, "question": question})
        self.assertEqual(outputs, [{"answer": ANY(str)}])

        outputs = vqa_pipeline([{"image": image, "question": question}, {"image": image, "question": question}])
        self.assertEqual(outputs, [[{"answer": ANY(str)}]] * 2)

        vqa_pipeline = pipeline(
            "visual-question-answering",
            model="hf-internal-testing/tiny-random-Blip2ForConditionalGeneration",
            model_kwargs={"torch_dtype": torch.float16},
            device=torch_device,
        )
        self.assertEqual(vqa_pipeline.model.device, torch.device("{}:0".format(torch_device)))
        self.assertEqual(vqa_pipeline.model.language_model.dtype, torch.float16)
        self.assertEqual(vqa_pipeline.model.vision_model.dtype, torch.float16)

        outputs = vqa_pipeline(image=image, question=question)
        self.assertEqual(outputs, [{"answer": ANY(str)}])

    @slow
    @require_torch
    def test_large_model_pt(self):
        vqa_pipeline = pipeline("visual-question-answering", model="dandelin/vilt-b32-finetuned-vqa")
        image = "./tests/fixtures/tests_samples/COCO/000000039769.png"
        question = "How many cats are there?"

        outputs = vqa_pipeline(image=image, question=question, top_k=2)
        self.assertEqual(
            nested_simplify(outputs, decimals=4), [{"score": 0.8799, "answer": "2"}, {"score": 0.296, "answer": "1"}]
        )

        outputs = vqa_pipeline({"image": image, "question": question}, top_k=2)
        self.assertEqual(
            nested_simplify(outputs, decimals=4), [{"score": 0.8799, "answer": "2"}, {"score": 0.296, "answer": "1"}]
        )

        outputs = vqa_pipeline(
            [{"image": image, "question": question}, {"image": image, "question": question}], top_k=2
        )
        self.assertEqual(
            nested_simplify(outputs, decimals=4),
            [[{"score": 0.8799, "answer": "2"}, {"score": 0.296, "answer": "1"}]] * 2,
        )

    @slow
    @require_torch
    @require_torch_accelerator
    def test_large_model_pt_blip2(self):
        vqa_pipeline = pipeline(
            "visual-question-answering",
            model="Salesforce/blip2-opt-2.7b",
            model_kwargs={"torch_dtype": torch.float16},
            device=torch_device,
        )
        self.assertEqual(vqa_pipeline.model.device, torch.device("{}:0".format(torch_device)))
        self.assertEqual(vqa_pipeline.model.lang
...[3637 characters omitted]...
r_batch_index].unsqueeze(0) for el in element)
                    elif isinstance(element[0], np.ndarray):
                        loader_batched[k] = tuple(np.expand_dims(el[self._loader_batch_index], 0) for el in element)
                    continue
                if k in {"hidden_states", "past_key_values", "attentions"} and isinstance(element, tuple):
                    # Those are stored as lists of tensors so need specific unbatching.
                    if isinstance(element[0], torch.Tensor):
                        loader_batched[k] = tuple(el[self._loader_batch_index].unsqueeze(0) for el in element)
                    elif isinstance(element[0], np.ndarray):
                        loader_batched[k] = tuple(np.expand_dims(el[self._loader_batch_index], 0) for el in element)
                    continue
                if element is None:
                    # This can happen for optional data that get passed around
                    loader_batched[k] = None
                elif isinstance(element[self._loader_batch_index], torch.Tensor):
                    # Take correct batch data, but make it looked like batch_size=1
                    # For compatibility with other methods within transformers

                    loader_batched[k] = element[self._loader_batch_index].unsqueeze(0)
                elif isinstance(element[self._loader_batch_index], np.ndarray):
                    # Take correct batch data, but make it looked like batch_size=1
                    # For compatibility with other methods within transformers
                    loader_batched[k] = np.expand_dims(element[self._loader_batch_index], 0)
                else:
                    # This is typically a list, so no need to `unsqueeze`.
                    loader_batched[k] = element[self._loader_batch_index]
            # Recreate the element by reusing the original class to make it look
            # batch_size=1
            result = self._loader_batch_data.__class__(loader_batched)
        self._loader_batch_index += 1
        return result

    def __next__(self):
        if self._loader_batch_index is not None and self._loader_batch_index < self.loader_batch_size:
            # We are currently unrolling a batch so we just need to return
            # the current item within a batch
            return self.loader_batch_item()

        # We're out of items within a batch
        item = next(self.iterator)
        processed = self.infer(item, **self.params)
        # We now have a batch of "inferred things".
        if self.loader_batch_size is not None:
            # Try to infer the size of the batch
            if isinstance(processed, torch.Tensor):
                first_tensor = processed
            elif isinstance(processed, tuple):
                first_tensor = processed[0]
            else:
                key = list(processed.keys())[0]
                first_tensor = processed[key]

            if isinstance(first_tensor, list):
                observed_batch_size = len(first_tensor)
            else:
                observed_batch_size = first_tensor.shape[0]
            if 0 < observed_batch_size < self.loader_batch_size:
                # could be last batch so we can't unroll as many
                # elements.
                self.loader_batch_size = observed_batch_size
            # Setting internal index to unwrap the batch
            self._loader_batch_data = processed[0] if isinstance(processed, tuple) else processed
            self._loader_batch_index = 0
            return self.loader_batch_item()
        else:
            # We're not unrolling batches
            return processed


class PipelineChunkIterator(PipelineIterator):
    def __init__(self, loader, infer, params, loader_batch_size=None):
        """
        Roughly equivalent to

        ```
        for iterator in loader:
            for item in iterator:
                yield infer(item, **params)
        ```

                Arguments:
                    loader (`torch.utils.data.DataLoader` or any iterator):
                        The iterator that will be used to apply `infer` on.
                    infer (any function):
                        The function to apply of each element of `loader`.
                    params (`dict`):
                        The parameters passed to `infer` along with every item
        """
        super().__init__(loader, infer, params)

    def __iter__(self):
        self.iterator = iter(self.loader)
        self.subiterator = None
        return self

    def __next__(self):
        if self.subiterator is None:
            "Subiterator None means we haven't started a `preprocess` iterator. so start it"
            self.subiterator = self.infer(next(self.iterator), **self.params)
        try:
            # Try to return next item
            processed = next(self.subiterator)
        except StopIteration:
            # When a preprocess iterator ends, we can start lookig at the next item
            # ChunkIterator will keep feeding until ALL elements of iterator
            # all have created their subiterator and have been iterating against.
            #
            # Another way to look at it, is we're basically flattening lists of lists
            # into a single list, but with generators
            self.subiterator = self.infer(next(self.iterator), **self.params)
            processed = next(self.subiterator)
        return processed


class PipelinePackIterator(PipelineIterator):
    """
    Roughly equivalent to

    ```
    packed =  []
    for item in loader:
        packed.append(item)
        if item["is_last"]:
            yield packed
            packed = []
    ```

        but it also handles cases where `item` are batched (meaning it's a dict of Tensor with first dimension > 1. In
        that case it does

    ```
    packed =  []
    for batch in loader:
        # item is batched
        for item in batch:
            packed.append(item)
            if item["is_last"]:
                yield packed
                packed = []
    ```

        Arguments:
            loader (`torch.utils.data.DataLoader` or any iterator):
                The iterator that will be used to apply `infer` on.
            infer (any function):
                The function to apply of each element of `loader`.
            params (`dict`):
                The parameters passed to `infer` along with every item
            loader_batch_size (`int`, *optional*):
                If specified, the items of `loader` are supposed to come as batch, and are loader_batched here making
                it roughly behave as


    ```
    for items in loader:
        for i in loader_batch_size:
            item = items[i]
            yield infer(item, **params)
    ```"""

    def __iter__(self):
        self.iterator = iter(self.loader)
        return self

    def __next__(self):
        # Extremely similar to PipelineIterator in its unpacking mechanism
        # BUT, we have an extra required item which is the presence of `is_last`
        # That is because everything is flattened by `PipelineChunkIterator` we
        # need to keep track of how to regroup here in the original `process`
        # boundaries so that `process` and `postprocess` see the same data.

        # This iterator accumulates items (possibly while unbatching) until it
        # its a `is_last` and then just passes it on to the caller.
        is_last = False
        accumulator = []
        if self._loader_batch_index is not None and self._loader_batch_index < self.loader_batch_size:
            while self._loader_batch_index < self.loader_batch_size:
                item = self.loader_batch_item()
                is_last = item.pop("is_last")
                accumulator.append(item)
                if is_last:
                    return accumulator

        while not is_last:
            processed = self.infer(next(self.iterator), **self.params)
            if self.loader_batch_size is not None:
                if isinstance(processed, torch.Tensor):
                    first_tensor = processed
                else:
                    key = list(processed.keys())[0]
                    first_tensor = processed[key]
                if isinstance(first_tensor, list):
                    observed_batch_size = len(first_tensor)
                else:
                    observed_batch_size = first_tensor.shape[0]
                if 0 < observed_batch_size < self.loader_batch_size:
                    # could be last batch so we can't unroll as many
                    # elements.
                    self.loader_batch_size = observed_batch_size
                self._loader_batch_data = processed
                self._loader_batch_index = 0
                while self._loader_batch_index < self.loader_batch_size:
                    item = self.loader_batch_item()
                    is_last = item.pop("is_last")
                    accumulator.append(item)
                    if is_last:
                        return accumulator
            else:
                item = processed
                is_last = item.pop("is_last")
                accumulator.append(item)
        return accumulator


class KeyDataset(Dataset):
    def __init__(self, dataset: Dataset, key: str):
        self.dataset = dataset
        self.key = key

    def __len__(self):
        return len(self.dataset)

    def __getitem__(self, i):
        return self.dataset[i][self.key]


class KeyPairDataset(Dataset):
    def __init__(self, dataset: Dataset, key1: str, key2: str):
        self.dataset = dataset
        self.key1 = key1
        self.key2 = key2

    def __len__(self):
        return len(self.dataset)

    def __getitem__(self, i):
        return {"text": self.dataset[i][self.key1], "text_pair": self.dataset[i][self.key2]}
src/transformers/pipelines/pt_utils.py:299:class KeyDataset(Dataset):
src/transformers/pipelines/pt_utils.py:311:class KeyPairDataset(Dataset):

~~~

**Result 3**

~~~
exit code 0, 0.5s
    def postprocess(self, model_outputs: ModelOutput, **postprocess_parameters: Dict) -> Any:
        """
        Postprocess will receive the raw outputs of the `_forward` method, generally tensors, and reformat them into
        something more friendly. Generally it will output a list or a dict or results (containing just strings and
        numbers).
        """
        raise NotImplementedError("postprocess not implemented")

    def get_inference_context(self):
        return torch.no_grad

    def forward(self, model_inputs, **forward_params):
        with self.device_placement():
            if self.framework == "tf":
                model_inputs["training"] = False
                model_outputs = self._forward(model_inputs, **forward_params)
            elif self.framework == "pt":
                inference_context = self.get_inference_context()
                with inference_context():
                    model_inputs = self._ensure_tensor_on_device(model_inputs, device=self.device)
                    model_outputs = self._forward(model_inputs, **forward_params)
                    model_outputs = self._ensure_tensor_on_device(model_outputs, device=torch.device("cpu"))
            else:
                raise ValueError(f"Framework {self.framework} is not supported")
        return model_outputs

    def get_iterator(
        self, inputs, num_workers: int, batch_size: int, preprocess_params, forward_params, postprocess_params
    ):
        if isinstance(inputs, collections.abc.Sized):
            dataset = PipelineDataset(inputs, self.preprocess, preprocess_params)
        else:
            if num_workers > 1:
                logger.warning(
                    "For iterable dataset using num_workers>1 is likely to result"
                    " in errors since everything is iterable, setting `num_workers=1`"
                    " to guarantee correctness."
                )
                num_workers = 1
            dataset = PipelineIterator(inputs, self.preprocess, preprocess_params)
        if "TOKENIZERS_PARALLELISM" not in os.environ:
            logger.info("Disabling tokenizer parallelism, we're using DataLoader multithreading already")
            os.environ["TOKENIZERS_PARALLELISM"] = "false"
        # TODO hack by collating feature_extractor and image_processor
        feature_extractor = self.feature_extractor if self.feature_extractor is not None else self.image_processor
        collate_fn = no_collate_fn if batch_size == 1 else pad_collate_fn(self.tokenizer, feature_extractor)
        dataloader = DataLoader(dataset, num_workers=num_workers, batch_size=batch_size, collate_fn=collate_fn)
        model_iterator = PipelineIterator(dataloader, self.forward, forward_params, loader_batch_size=batch_size)
        final_iterator = PipelineIterator(model_iterator, self.postprocess, postprocess_params)
        return final_iterator

    def __call__(self, inputs, *args, num_workers=None, batch_size=None, **kwargs):
        if args:
            logger.warning(f"Ignoring args : {args}")

        if num_workers is None:
            if self._num_workers is None:
                num_workers = 0
            else:
                num_workers = self._num_workers
        if batch_size is None:
            if self._batch_size is None:
                batch_size = 1
            else:
                batch_size = self._batch_size

        preprocess_params, forward_params, postprocess_params = self._sanitize_parameters(**kwargs)

        # Fuse __init__ params and __call__ params without modifying the __init__ ones.
        preprocess_params = {**self._preprocess_params, **preprocess_params}
        forward_params = {**self._forward_params, **forward_params}
        postprocess_params = {**self._postprocess_params, **postprocess_params}

        self.call_count += 1
        if self.call_count > 10 and self.framework == "pt" and self.device.type == "cuda":
            logger.warning_once(
                "You seem to be using the pipelines sequentially on GPU. In order to maximize efficiency please use a"
                " dataset",
            )

        is_dataset = Dataset is not None and isinstance(inputs, Dataset)
        is_generator = isinstance(inputs, types.GeneratorType)
        is_list = isinstance(inputs, list)

        is_iterable = is_dataset or is_generator or is_list

        # TODO make the get_iterator work also for `tf` (and `flax`).
        can_use_iterator = self.framework == "pt" and (is_dataset or is_generator or is_list)

        if is_list:
            if can_use_iterator:
                final_iterator = self.get_iterator(
                    inputs, num_workers, batch_size, preprocess_params, forward_params, postprocess_params
                )
                outputs = list(final_iterator)
                return outputs
            else:
                return self.run_multi(inputs, preprocess_params, forward_params, postprocess_params)
        elif can_use_iterator:
            return self.get_iterator(
                inputs, num_workers, batch_size, preprocess_params, forward_params, postprocess_params
            )
        elif is_iterable:
            return self.iterate(inputs, preprocess_params, forward_params, postprocess_params)
        elif self.framework == "pt" and isinstance(self, ChunkPipeline):
            return next(
                iter(
                    self.get_iterator(
                        [inputs], num_workers, batch_size, preprocess_params, forward_params, postprocess_params
                    )
                )
            )
        else:
            return self.run_single(inputs, preprocess_params, forward_params, postprocess_params)

    def run_multi(self, inputs, preprocess_params, forward_params, postprocess_params):
        return [self.run_single(item, preprocess_params, forward_params, postprocess_params) for item in inputs]

    def run_single(self, inputs, preprocess_params, forward_params, postprocess_params):

...[4317 characters omitted]...
or `List[str]` or `List[List[str]]`):
                What the model should recognize in the image.

            threshold (`float`, *optional*, defaults to 0.1):
                The probability necessary to make a prediction.

            top_k (`int`, *optional*, defaults to None):
                The number of top predictions that will be returned by the pipeline. If the provided number is `None`
                or higher than the number of predictions available, it will default to the number of predictions.

            timeout (`float`, *optional*, defaults to None):
                The maximum time in seconds to wait for fetching images from the web. If None, no timeout is set and
                the call may block forever.


        Return:
            A list of lists containing prediction results, one list per input image. Each list contains dictionaries
            with the following keys:

            - **label** (`str`) -- Text query corresponding to the found object.
            - **score** (`float`) -- Score corresponding to the object (between 0 and 1).
            - **box** (`Dict[str,int]`) -- Bounding box of the detected object in image's original size. It is a
              dictionary with `x_min`, `x_max`, `y_min`, `y_max` keys.
        """
        if "text_queries" in kwargs:
            candidate_labels = kwargs.pop("text_queries")

        if isinstance(image, (str, Image.Image)):
            inputs = {"image": image, "candidate_labels": candidate_labels}
        else:
            inputs = image
        results = super().__call__(inputs, **kwargs)
        return results

    def _sanitize_parameters(self, **kwargs):
        preprocess_params = {}
        if "timeout" in kwargs:
            preprocess_params["timeout"] = kwargs["timeout"]
        postprocess_params = {}
        if "threshold" in kwargs:
            postprocess_params["threshold"] = kwargs["threshold"]
        if "top_k" in kwargs:
            postprocess_params["top_k"] = kwargs["top_k"]
        return preprocess_params, {}, postprocess_params

    def preprocess(self, inputs, timeout=None):
        image = load_image(inputs["image"], timeout=timeout)
        candidate_labels = inputs["candidate_labels"]
        if isinstance(candidate_labels, str):
            candidate_labels = candidate_labels.split(",")

        target_size = torch.tensor([[image.height, image.width]], dtype=torch.int32)
        for i, candidate_label in enumerate(candidate_labels):
            text_inputs = self.tokenizer(candidate_label, return_tensors=self.framework)
            image_features = self.image_processor(image, return_tensors=self.framework)
            yield {
                "is_last": i == len(candidate_labels) - 1,
194:    def __call__(
195-        self,
196-        image: Union["Image.Image", str],
197-        question: Optional[str] = None,
198-        word_boxes: Tuple[str, List[float]] = None,
199-        **kwargs,
200-    ):
201-        """
202-        Answer the question(s) given as inputs by using the document(s). A document is defined as an image and an
203-        optional list of (word, box) tuples which represent the text in the document. If the `word_boxes` are not
204-        provided, it will use the Tesseract OCR engine (if available) to extract the words and boxes automatically for
205-        LayoutLM-like models which require them as input. For Donut, no OCR is run.
206-
207-        You can invoke the pipeline several ways:
208-
209-        - `pipeline(image=image, question=question)`
210-        - `pipeline(image=image, question=question, word_boxes=word_boxes)`
211-        - `pipeline([{"image": image, "question": question}])`
212-        - `pipeline([{"image": image, "question": question, "word_boxes": word_boxes}])`
213-
214-        Args:
215-            image (`str` or `PIL.Image`):
216-                The pipeline handles three types of images:
217-
218-                - A string containing a http link pointing to an image
219-                - A string containing a local path to an image
220-                - An image loaded in PIL directly
221-
222-                The pipeline accepts either a single image or a batch of images. If given a single image, it can be
223-                broadcasted to multiple questions.
224-            question (`str`):
225-                A question to ask of the document.
226-            word_boxes (`List[str, Tuple[float, float, float, float]]`, *optional*):
227-                A list of words and bounding boxes (normalized 0->1000). If you provide this optional input, then the
228-                pipeline will use these words and boxes instead of running OCR on the image to derive them for models
229-                that need them (e.g. LayoutLM). This allows you to reuse OCR'd results across many invocations of the
230-                pipeline without having to re-run it each time.
231-            top_k (`int`, *optional*, defaults to 1):
232-                The number of answers to return (will be chosen by order of likelihood). Note that we return less than
233-                top_k answers if there are not enough options available within the context.
234-            doc_stride (`int`, *optional*, defaults to 128):
235-                If the words in the document are too long to fit with the question for the model, it will be split in
236-                several chunks with some overlap. This argument controls the size of that overlap.
237-            max_answer_len (`int`, *optional*, defaults to 15):
238-                The maximum length of predicted answers (e.g., only answers with a shorter length are considered).
239-            max_seq_len (`int`, *optional*, defaults to 384):
240-                The maximum length of the total sentence (context + question) in tokens of each chunk passed to the
241-                model. The context will be split in several chunks (using `doc_stride` as overlap) if needed.
242-            max_question_len (`int`, *optional*, defaults to 64):
243-                The maximum length of the question after tokenization. It will be truncated if needed.
244-            handle_impossible_answer (`bool`, *optional*, defaults to `False`):
245-                Whether or not we accept impossible as an answer.
246-            lang (`str`, *optional*):
247-                Language to use while running OCR. Defaults to english.
248-            tesseract_config (`str`, *optional*):
249-                Additional flags to pass to tesseract while running OCR.
250-            timeout (`float`, *optional*, defaults to None):
251-                The maximum time in seconds to wait for fetching images from the web. If None, no timeout is set and
252-                the call may block forever.
253-
254-        Return:
docs/source/en/quicktour.md:68:| Visual question answering    | answer a question about the image, given an image and a question                                             | Multimodal      | pipeline(task=“vqa”)                          |
docs/source/en/tasks/idefics.md:44:  - [Visual question answering](#visual-question-answering)
docs/source/en/tasks/idefics.md:228:     <img src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/transformers/tasks/idefics-vqa.jpg" alt="Image of a couple having a picnic"/>
docs/source/en/tasks/document_question_answering.md:28:- Fine-tune [LayoutLMv2](../model_doc/layoutlmv2) on the [DocVQA dataset](https://huggingface.co/datasets/nielsr/docvqa_1200_examples_donut).
docs/source/en/tasks/document_question_answering.md:85:>>> dataset = load_dataset("nielsr/docvqa_1200_examples")
docs/source/en/tasks/document_question_answering.md:152:     <img src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/transformers/tasks/docvqa_example.jpg" alt="DocVQA Image Example"/>
docs/source/en/tasks/document_question_answering.md:388:>>> repo_id = "MariaK/layoutlmv2-base-uncased_finetuned_docvqa"
docs/source/en/tasks/document_question_answering.md:458:>>> qa_pipeline = pipeline("document-question-answering", model="MariaK/layoutlmv2-base-uncased_finetuned_docvqa")
docs/source/en/tasks/document_question_answering.md:479:>>> processor = AutoProcessor.from_pretrained("MariaK/layoutlmv2-base-uncased_finetuned_docvqa")
docs/source/en/tasks/document_question_answering.md:480:>>> model = AutoModelForDocumentQuestionAnswering.from_pretrained("MariaK/layoutlmv2-base-uncased_finetuned_docvqa")
docs/source/en/tasks/visual_question_answering.md:33:- Fine-tune a classification VQA model, specifically [ViLT](../model_doc/vilt), on the [`Graphcore/vqa` dataset](https://huggingface.co/datasets/Graphcore/vqa).
docs/source/en/tasks/visual_question_answering.md:70:For illustration purposes, in this guide we use a very small sample of the annotated visual question answering `Graphcore/vqa` dataset.
docs/source/en/tasks/visual_question_answering.md:71:You can find the full dataset on [🤗 Hub](https://huggingface.co/datasets/Graphcore/vqa).
docs/source/en/tasks/visual_question_answering.md:73:As an alternative to the [`Graphcore/vqa` dataset](https://huggingface.co/datasets/Graphcore/vqa), you can download the
docs/source/en/tasks/visual_question_answering.md:83:>>> dataset = load_dataset("Graphcore/vqa", split="validation[:200]")
docs/source/en/tasks/visual_question_answering.md:132:     <img src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/transformers/tasks/vqa-example.png" alt="VQA Image Example"/>
docs/source/en/tasks/visual_question_answering.md:309:>>> pipe = pipeline("visual-question-answering", model="MariaK/vilt_finetuned_200")
docs/source/en/pipeline_tutorial.md:272:>>> vqa = pipeline(model="impira/layoutlm-document-qa")
docs/source/en/pipeline_tutorial.md:273:>>> output = vqa(
docs/source/en/model_doc/nougat.md:71:>>> filepath = hf_hub_download(repo_id="hf-internal-testing/fixtures_docvqa", filename="nougat_paper.png", repo_type="dataset")

~~~

**Assistant**

~~~
Next I'll check how the sibling pipelines treat list and dataset inputs, and what the docs promise.
~~~

#### 4. bash

~~~
sed -n 110,235p src/transformers/pipelines/question_answering.py; grep -rn -i "broadcast\|cartesian" src/transformers/pipelines tests/pipelines docs/source/en/*pipeline*; git log --oneline -3
~~~

**Result 4**

~~~
exit code 0, 0.2s
    Args:
        start (`np.ndarray`): Individual start logits for each token.
        end (`np.ndarray`): Individual end logits for each token.
        p_mask (`np.ndarray`): A mask with 1 for values that cannot be in the answer
        attention_mask (`np.ndarray`): The attention mask generated by the tokenizer
        min_null_score(`float`): The minimum null (empty) answer score seen so far.
        topk (`int`): Indicates how many possible answer span(s) to extract from the model output.
        handle_impossible_answer(`bool`): Whether to allow null (empty) answers
        max_answer_len (`int`): Maximum size of the answer to extract from the model's output.
    """
    # Ensure padded tokens & question tokens cannot belong to the set of candidate answers.
    undesired_tokens = np.abs(np.array(p_mask) - 1)

    if attention_mask is not None:
        undesired_tokens = undesired_tokens & attention_mask

    # Generate mask
    undesired_tokens_mask = undesired_tokens == 0.0

    # Make sure non-context indexes in the tensor cannot contribute to the softmax
    start = np.where(undesired_tokens_mask, -10000.0, start)
    end = np.where(undesired_tokens_mask, -10000.0, end)

    # Normalize logits and spans to retrieve the answer
    start = np.exp(start - start.max(axis=-1, keepdims=True))
    start = start / start.sum()

    end = np.exp(end - end.max(axis=-1, keepdims=True))
    end = end / end.sum()

    if handle_impossible_answer:
        min_null_score = min(min_null_score, (start[0, 0] * end[0, 0]).item())

    # Mask CLS
    start[0, 0] = end[0, 0] = 0.0

    starts, ends, scores = decode_spans(start, end, top_k, max_answer_len, undesired_tokens)
    return starts, ends, scores, min_null_score


class QuestionAnsweringArgumentHandler(ArgumentHandler):
    """
    QuestionAnsweringPipeline requires the user to provide multiple arguments (i.e. question & context) to be mapped to
    internal [`SquadExample`].

    QuestionAnsweringArgumentHandler manages all the possible to create a [`SquadExample`] from the command-line
    supplied arguments.
    """

    def normalize(self, item):
        if isinstance(item, SquadExample):
            return item
        elif isinstance(item, dict):
            for k in ["question", "context"]:
                if k not in item:
                    raise KeyError("You need to provide a dictionary with keys {question:..., context:...}")
                elif item[k] is None:
                    raise ValueError(f"`{k}` cannot be None")
                elif isinstance(item[k], str) and len(item[k]) == 0:
                    raise ValueError(f"`{k}` cannot be empty")

            return QuestionAnsweringPipeline.create_sample(**item)
        raise ValueError(f"{item} argument needs to be of type (SquadExample, dict)")

    def __call__(self, *args, **kwargs):
        # Detect where the actual inputs are
        if args is not None and len(args) > 0:
            if len(args) == 1:
                inputs = args[0]
            elif len(args) == 2 and {type(el) for el in args} == {str}:
                inputs = [{"question": args[0], "context": args[1]}]
            else:
                inputs = list(args)
        # Generic compatibility with sklearn and Keras
        # Batched data
        elif "X" in kwargs:
            inputs = kwargs["X"]
        elif "data" in kwargs:
            inputs = kwargs["data"]
        elif "question" in kwargs and "context" in kwargs:
            if isinstance(kwargs["question"], list) and isinstance(kwargs["context"], str):
                inputs = [{"question": Q, "context": kwargs["context"]} for Q in kwargs["question"]]
            elif isinstance(kwargs["question"], list) and isinstance(kwargs["context"], list):
                if len(kwargs["question"]) != len(kwargs["context"]):
                    raise ValueError("Questions and contexts don't have the same lengths")

                inputs = [{"question": Q, "context": C} for Q, C in zip(kwargs["question"], kwargs["context"])]
            elif isinstance(kwargs["question"], str) and isinstance(kwargs["context"], str):
                inputs = [{"question": kwargs["question"], "context": kwargs["context"]}]
            else:
                raise ValueError("Arguments can't be understood")
        else:
            raise ValueError(f"Unknown arguments {kwargs}")

        # When user is sending a generator we need to trust it's a valid example
        generator_types = (types.GeneratorType, Dataset) if Dataset is not None else (types.GeneratorType,)
        if isinstance(inputs, generator_types):
            return inputs

        # Normalize inputs
        if isinstance(inputs, dict):
            inputs = [inputs]
        elif isinstance(inputs, Iterable):
            # Copy to avoid overriding arguments
            inputs = list(inputs)
        else:
            raise ValueError(f"Invalid arguments {kwargs}")

        for i, item in enumerate(inputs):
            inputs[i] = self.normalize(item)

        return inputs


@add_end_docstrings(build_pipeline_init_args(has_tokenizer=True))
class QuestionAnsweringPipeline(ChunkPipeline):
    """
    Question Answering pipeline using any `ModelForQuestionAnswering`. See the [question answering
    examples](../task_summary#question-answering) for more information.

    Example:

    ```python
    >>> from transformers import pipeline

    >>> oracle = pipeline(model="deepset/roberta-base-squad2")
src/transformers/pipelines/visual_question_answering.py:89:                broadcasted to multiple questions.
src/transformers/pipelines/visual_question_answering.py:91:                The question(s) asked. If given a single question, it can be broadcasted to multiple images.
src/transformers/pipelines/document_question_answering.py:223:                broadcasted to multiple questions.
tests/pipelines/test_pipelines_feature_extraction.py:208:        # there's a bug within FunnelModel (output with shape [1, 4, 2, 1] doesn't match the broadcast shape [1, 4, 2, 2])
c73ee1333 [docs] Spanish translation of tokenizer_summary.md (#31154)
8a1a23ae4 Fix GPU OOM for `mistral.py::Mask4DTestHard` (#31212)
df5abae89 Set greater_is_better to False if metric_for_best_model ends with "loss" (#31142)

~~~

#### 5. bash

~~~
grep -rn "KeyDataset\|KeyPairDataset" src tests docs/source/en | grep -v "^src/transformers/pipelines/pt_utils"; sed -n 170,262p docs/source/en/pipeline_tutorial.md; sed -n 20,130p docs/source/en/main_classes/pipelines.md
~~~

**Result 5**

~~~
exit code 0, 0.3s
src/transformers/pipelines/text_generation.py:11:    from .pt_utils import KeyDataset
src/transformers/pipelines/text_generation.py:254:            text_inputs, (list, tuple, KeyDataset) if is_torch_available() else (list, tuple)
src/transformers/pipelines/base.py:68:    from .pt_utils import KeyDataset
src/transformers/pipelines/base.py:71:    KeyDataset = None
tests/pipelines/test_pipelines_text_generation.py:184:        from transformers.pipelines.pt_utils import KeyDataset
tests/pipelines/test_pipelines_text_generation.py:206:        key_dataset = KeyDataset(dataset, "text")
docs/source/en/pipeline_tutorial.md:205:# KeyDataset is a util that will just output the item we're interested in.
docs/source/en/pipeline_tutorial.md:206:from transformers.pipelines.pt_utils import KeyDataset
docs/source/en/pipeline_tutorial.md:212:for out in pipe(KeyDataset(dataset, "audio")):
docs/source/en/main_classes/pipelines.md:67:from transformers.pipelines.pt_utils import KeyDataset
docs/source/en/main_classes/pipelines.md:73:# KeyDataset (only *pt*) will simply return the item in the dict returned by the dataset item
docs/source/en/main_classes/pipelines.md:74:# as we're not interested in the *target* part of the dataset. For sentence pair use KeyPairDataset
docs/source/en/main_classes/pipelines.md:75:for out in tqdm(pipe(KeyDataset(dataset, "file"))):
docs/source/en/main_classes/pipelines.md:117:from transformers.pipelines.pt_utils import KeyDataset
docs/source/en/main_classes/pipelines.md:122:for out in pipe(KeyDataset(dataset, "text"), batch_size=8, truncation="only_first"):
>>> transcriber = pipeline(model="openai/whisper-large-v2", chunk_length_s=30)
>>> transcriber("https://huggingface.co/datasets/reach-vb/random-audios/resolve/main/ted_60.wav")
{'text': " So in college, I was a government major, which means I had to write a lot of papers. Now, when a normal student writes a paper, they might spread the work out a little like this. So, you know. You get started maybe a little slowly, but you get enough done in the first week that with some heavier days later on, everything gets done and things stay civil. And I would want to do that like that. That would be the plan. I would have it all ready to go, but then actually the paper would come along, and then I would kind of do this. And that would happen every single paper. But then came my 90-page senior thesis, a paper you're supposed to spend a year on. I knew for a paper like that, my normal workflow was not an option, it was way too big a project. So I planned things out and I decided I kind of had to go something like this. This is how the year would go. So I'd start off light and I'd bump it up"}
```

If you can't find a parameter that would really help you out, feel free to [request it](https://github.com/huggingface/transformers/issues/new?assignees=&labels=feature&template=feature-request.yml)!


## Using pipelines on a dataset

The pipeline can also run inference on a large dataset. The easiest way we recommend doing this is by using an iterator:

```py
def data():
    for i in range(1000):
        yield f"My example {i}"


pipe = pipeline(model="openai-community/gpt2", device=0)
generated_characters = 0
for out in pipe(data()):
    generated_characters += len(out[0]["generated_text"])
```

The iterator `data()` yields each result, and the pipeline automatically
recognizes the input is iterable and will start fetching the data while
it continues to process it on the GPU (this uses [DataLoader](https://pytorch.org/docs/stable/data.html#torch.utils.data.DataLoader) under the hood).
This is important because you don't have to allocate memory for the whole dataset
and you can feed the GPU as fast as possible.

Since batching could speed things up, it may be useful to try tuning the `batch_size` parameter here.

The simplest way to iterate over a dataset is to just load one from 🤗 [Datasets](https://github.com/huggingface/datasets/):

```py
# KeyDataset is a util that will just output the item we're interested in.
from transformers.pipelines.pt_utils import KeyDataset
from datasets import load_dataset

pipe = pipeline(model="hf-internal-testing/tiny-random-wav2vec2", device=0)
dataset = load_dataset("hf-internal-testing/librispeech_asr_dummy", "clean", split="validation[:10]")

for out in pipe(KeyDataset(dataset, "audio")):
    print(out)
```


## Using pipelines for a webserver

<Tip>
Creating an inference engine is a complex topic which deserves it's own
page.
</Tip>

[Link](./pipeline_webserver)

## Vision pipeline

Using a [`pipeline`] for vision tasks is practically identical.

Specify your task and pass your image to the classifier. The image can be a link, a local path or a base64-encoded image. For example, what species of cat is shown below?

![pipeline-cat-chonk](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/pipeline-cat-chonk.jpeg)

```py
>>> from transformers import pipeline

>>> vision_classifier = pipeline(model="google/vit-base-patch16-224")
>>> preds = vision_classifier(
...     images="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/pipeline-cat-chonk.jpeg"
... )
>>> preds = [{"score": round(pred["score"], 4), "label": pred["label"]} for pred in preds]
>>> preds
[{'score': 0.4335, 'label': 'lynx, catamount'}, {'score': 0.0348, 'label': 'cougar, puma, catamount, mountain lion, painter, panther, Felis concolor'}, {'score': 0.0324, 'label': 'snow leopard, ounce, Panthera uncia'}, {'score': 0.0239, 'label': 'Egyptian cat'}, {'score': 0.0229, 'label': 'tiger cat'}]
```

## Text pipeline

Using a [`pipeline`] for NLP tasks is practically identical.

```py
>>> from transformers import pipeline

>>> # This model is a `zero-shot-classification` model.
>>> # It will classify text, except you are free to choose any label you might imagine
>>> classifier = pipeline(model="facebook/bart-large-mnli")
>>> classifier(
...     "I have a problem with my iphone that needs to be resolved asap!!",
...     candidate_labels=["urgent", "not urgent", "phone", "tablet", "computer"],
... )
{'sequence': 'I have a problem with my iphone that needs to be resolved asap!!', 'labels': ['urgent', 'phone', 'computer', 'not urgent', 'tablet'], 'scores': [0.504, 0.479, 0.013, 0.003, 0.002]}
```

the complex code from the library, offering a simple API dedicated to several tasks, including Named Entity
Recognition, Masked Language Modeling, Sentiment Analysis, Feature Extraction and Question Answering. See the
[task summary](../task_summary) for examples of use.

There are two categories of pipeline abstractions to be aware about:

- The [`pipeline`] which is the most powerful object encapsulating all other pipelines.
- Task-specific pipelines are available for [audio](#audio), [computer vision](#computer-vision), [natural language processing](#natural-language-processing), and [multimodal](#multimodal) tasks.

## The pipeline abstraction

The *pipeline* abstraction is a wrapper around all the other available pipelines. It is instantiated as any other
pipeline but can provide additional quality of life.

Simple call on one item:

```python
>>> pipe = pipeline("text-classification")
>>> pipe("This restaurant is awesome")
[{'label': 'POSITIVE', 'score': 0.9998743534088135}]
```

If you want to use a specific model from the [hub](https://huggingface.co) you can ignore the task if the model on
the hub already defines it:

```python
>>> pipe = pipeline(model="FacebookAI/roberta-large-mnli")
>>> pipe("This restaurant is awesome")
[{'label': 'NEUTRAL', 'score': 0.7313136458396912}]
```

To call a pipeline on many items, you can call it with a *list*.

```python
>>> pipe = pipeline("text-classification")
>>> pipe(["This restaurant is awesome", "This restaurant is awful"])
[{'label': 'POSITIVE', 'score': 0.9998743534088135},
 {'label': 'NEGATIVE', 'score': 0.9996669292449951}]
```

To iterate over full datasets it is recommended to use a `dataset` directly. This means you don't need to allocate
the whole dataset at once, nor do you need to do batching yourself. This should work just as fast as custom loops on
GPU. If it doesn't don't hesitate to create an issue.

```python
import datasets
from transformers import pipeline
from transformers.pipelines.pt_utils import KeyDataset
from tqdm.auto import tqdm

pipe = pipeline("automatic-speech-recognition", model="facebook/wav2vec2-base-960h", device=0)
dataset = datasets.load_dataset("superb", name="asr", split="test")

# KeyDataset (only *pt*) will simply return the item in the dict returned by the dataset item
# as we're not interested in the *target* part of the dataset. For sentence pair use KeyPairDataset
for out in tqdm(pipe(KeyDataset(dataset, "file"))):
    print(out)
    # {"text": "NUMBER TEN FRESH NELLY IS WAITING ON YOU GOOD NIGHT HUSBAND"}
    # {"text": ....}
    # ....
```

For ease of use, a generator is also possible:


```python
from transformers import pipeline

pipe = pipeline("text-classification")


def data():
    while True:
        # This could come from a dataset, a database, a queue or HTTP request
        # in a server
        # Caveat: because this is iterative, you cannot use `num_workers > 1` variable
        # to use multiple threads to preprocess data. You can still have 1 thread that
        # does the preprocessing while the main runs the big inference
        yield "This is a test"


for out in pipe(data()):
    print(out)
    # {"text": "NUMBER TEN FRESH NELLY IS WAITING ON YOU GOOD NIGHT HUSBAND"}
    # {"text": ....}
    # ....
```

[[autodoc]] pipeline

## Pipeline batching

All pipelines can use batching. This will work
whenever the pipeline uses its streaming ability (so when passing lists or `Dataset` or `generator`).

```python
from transformers import pipeline
from transformers.pipelines.pt_utils import KeyDataset
import datasets

dataset = datasets.load_dataset("imdb", name="plain_text", split="unsupervised")
pipe = pipeline("text-classification", device=0)
for out in pipe(KeyDataset(dataset, "text"), batch_size=8, truncation="only_first"):
    print(out)
    # [{'label': 'POSITIVE', 'score': 0.9998743534088135}]
    # Exactly the same output as before, but the content are passed
    # as batches to the model
```

<Tip warning={true}>


~~~

#### 6. bash

~~~
{
 "command": "sed -n 254,300p src/transformers/pipelines/document_question_answering.py; grep -n \"def __call__\" -A45 src/transformers/pipelines/image_to_text.py src/transformers/pipelines/zero_shot_image_classification.py | grep -v '\"\"\"' | tail -60; grep -n \"class PipelineDataset\" -A18 src/transformers/pipelines/pt_utils.py; python -c 'import transformers; print(transformers.__file__)'; ls ~/.cache/huggingface/hub 2>/dev/null; timeout 300 python -m pytest tests/pipelines/test_pipelines_visual_question_answering.py -q 2>&1 | tail -15",
 "timeout_s": 400
}
~~~

**Result 6**

~~~
exit code 0, 7.3s
        Return:
            A `dict` or a list of `dict`: Each result comes as a dictionary with the following keys:

            - **score** (`float`) -- The probability associated to the answer.
            - **start** (`int`) -- The start word index of the answer (in the OCR'd version of the input or provided
              `word_boxes`).
            - **end** (`int`) -- The end word index of the answer (in the OCR'd version of the input or provided
              `word_boxes`).
            - **answer** (`str`) -- The answer to the question.
            - **words** (`list[int]`) -- The index of each word/box pair that is in the answer
        """
        if isinstance(question, str):
            inputs = {"question": question, "image": image}
            if word_boxes is not None:
                inputs["word_boxes"] = word_boxes
        else:
            inputs = image
        return super().__call__(inputs, **kwargs)

    def preprocess(
        self,
        input,
        padding="do_not_pad",
        doc_stride=None,
        max_seq_len=None,
        word_boxes: Tuple[str, List[float]] = None,
        lang=None,
        tesseract_config="",
        timeout=None,
    ):
        # NOTE: This code mirrors the code in question answering and will be implemented in a follow up PR
        # to support documents with enough tokens that overflow the model's window
        if max_seq_len is None:
            max_seq_len = self.tokenizer.model_max_length

        if doc_stride is None:
            doc_stride = min(max_seq_len // 2, 256)

        image = None
        image_features = {}
        if input.get("image", None) is not None:
            image = load_image(input["image"], timeout=timeout)
            if self.image_processor is not None:
                image_features.update(self.image_processor(images=image, return_tensors=self.framework))
            elif self.feature_extractor is not None:
                image_features.update(self.feature_extractor(images=image, return_tensors=self.framework))
            elif self.model_type == ModelType.VisionEncoderDecoder:
src/transformers/pipelines/image_to_text.py-128-        image = load_image(image, timeout=timeout)
src/transformers/pipelines/image_to_text.py-129-
src/transformers/pipelines/image_to_text.py-130-        if prompt is not None:
src/transformers/pipelines/image_to_text.py-131-            if not isinstance(prompt, str):
src/transformers/pipelines/image_to_text.py-132-                raise ValueError(
src/transformers/pipelines/image_to_text.py-133-                    f"Received an invalid text input, got - {type(prompt)} - but expected a single string. "
src/transformers/pipelines/image_to_text.py-134-                    "Note also that one single text can be provided for conditional image to text generation."
src/transformers/pipelines/image_to_text.py-135-                )
src/transformers/pipelines/image_to_text.py-136-
src/transformers/pipelines/image_to_text.py-137-            model_type = self.model.config.model_type
src/transformers/pipelines/image_to_text.py-138-
src/transformers/pipelines/image_to_text.py-139-            if model_type == "git":
src/transformers/pipelines/image_to_text.py-140-                model_inputs = self.image_processor(images=image, return_tensors=self.framework)
src/transformers/pipelines/image_to_text.py-141-                input_ids = self.tokenizer(text=prompt, add_special_tokens=False).input_ids
src/transformers/pipelines/image_to_text.py-142-                input_ids = [self.tokenizer.cls_token_id] + input_ids
--
src/transformers/pipelines/zero_shot_image_classification.py:76:    def __call__(self, images: Union[str, List[str], "Image", List["Image"]], **kwargs):
src/transformers/pipelines/zero_shot_image_classification.py-78-        Assign labels to the image(s) passed as inputs.
src/transformers/pipelines/zero_shot_image_classification.py-79-
src/transformers/pipelines/zero_shot_image_classification.py-80-        Args:
src/transformers/pipelines/zero_shot_image_classification.py-81-            images (`str`, `List[str]`, `PIL.Image` or `List[PIL.Image]`):
src/transformers/pipelines/zero_shot_image_classification.py-82-                The pipeline handles three types of images:
src/transformers/pipelines/zero_shot_image_classification.py-83-
src/transformers/pipelines/zero_shot_image_classification.py-84-                - A string containing a http link pointing to an image
src/transformers/pipelines/zero_shot_image_classification.py-85-                - A string containing a local path to an image
src/transformers/pipelines/zero_shot_image_classification.py-86-                - An image loaded in PIL directly
src/transformers/pipelines/zero_shot_image_classification.py-87-
src/transformers/pipelines/zero_shot_image_classification.py-88-            candidate_labels (`List[str]`):
src/transformers/pipelines/zero_shot_image_classification.py-89-                The candidate labels for this image
src/transformers/pipelines/zero_shot_image_classification.py-90-
src/transformers/pipelines/zero_shot_image_classification.py-91-            hypothesis_template (`str`, *optional*, defaults to `"This is a photo of {}"`):
src/transformers/pipelines/zero_shot_image_classification.py-92-                The sentence used in cunjunction with *candidate_labels* to attempt the image classification by
src/transformers/pipelines/zero_shot_image_classification.py-93-                replacing the placeholder with the candidate_labels. Then likelihood is estimated by using
src/transformers/pipelines/zero_shot_image_classification.py-94-                logits_per_image
src/transformers/pipelines/zero_shot_image_classification.py-95-
src/transformers/pipelines/zero_shot_image_classification.py-96-            timeout (`float`, *optional*, defaults to None):
src/transformers/pipelines/zero_shot_image_classification.py-97-                The maximum time in seconds to wait for fetching images from the web. If None, no timeout is set and
src/transformers/pipelines/zero_shot_image_classification.py-98-                the call may block forever.
src/transformers/pipelines/zero_shot_image_classification.py-99-
src/transformers/pipelines/zero_shot_image_classification.py-100-        Return:
src/transformers/pipelines/zero_shot_image_classification.py-101-            A list of dictionaries containing result, one dictionary per proposed label. The dictionaries contain the
src/transformers/pipelines/zero_shot_image_classification.py-102-            following keys:
src/transformers/pipelines/zero_shot_image_classification.py-103-
src/transformers/pipelines/zero_shot_image_classification.py-104-            - **label** (`str`) -- The label identified by the model. It is one of the suggested `candidate_label`.
src/transformers/pipelines/zero_shot_image_classification.py-105-            - **score** (`float`) -- The score attributed by the model for that label (between 0 and 1).
src/transformers/pipelines/zero_shot_image_classification.py-107-        return super().__call__(images, **kwargs)
src/transformers/pipelines/zero_shot_image_classification.py-108-
src/transformers/pipelines/zero_shot_image_classification.py-109-    def _sanitize_parameters(self, **kwargs):
src/transformers/pipelines/zero_shot_image_classification.py-110-        preprocess_params = {}
src/transformers/pipelines/zero_shot_image_classification.py-111-        if "candidate_labels" in kwargs:
src/transformers/pipelines/zero_shot_image_classification.py-112-            preprocess_params["candidate_labels"] = kwargs["candidate_labels"]
src/transformers/pipelines/zero_shot_image_classification.py-113-        if "timeout" in kwargs:
src/transformers/pipelines/zero_shot_image_classification.py-114-            preprocess_params["timeout"] = kwargs["timeout"]
src/transformers/pipelines/zero_shot_image_classification.py-115-        if "hypothesis_template" in kwargs:
src/transformers/pipelines/zero_shot_image_classification.py-116-            preprocess_params["hypothesis_template"] = kwargs["hypothesis_template"]
src/transformers/pipelines/zero_shot_image_classification.py-117-
src/transformers/pipelines/zero_shot_image_classification.py-118-        return preprocess_params, {}, {}
src/transformers/pipelines/zero_shot_image_classification.py-119-
src/transformers/pipelines/zero_shot_image_classification.py-120-    def preprocess(self, image, candidate_labels=None, hypothesis_template="This is a photo of {}.", timeout=None):
src/transformers/pipelines/zero_shot_image_classification.py-121-        image = load_image(image, timeout=timeout)
8:class PipelineDataset(Dataset):
9-    def __init__(self, dataset, process, params):
10-        self.dataset = dataset
11-        self.process = process
12-        self.params = params
13-
14-    def __len__(self):
15-        return len(self.dataset)
16-
17-    def __getitem__(self, i):
18-        item = self.dataset[i]
19-        processed = self.process(item, **self.params)
20-        return processed
21-
22-
23-class PipelineIterator(IterableDataset):
24-    def __init__(self, loader, infer, params, loader_batch_size=None):
25-        """
26-        Roughly equivalent to
/testbed/src/transformers/__init__.py
version.txt
  <frozen importlib._bootstrap>:241: DeprecationWarning: builtin type SwigPyPacked has no __module__ attribute

<frozen importlib._bootstrap>:241
  <frozen importlib._bootstrap>:241: DeprecationWarning: builtin type SwigPyObject has no __module__ attribute

../usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1373
  /usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1373: PytestConfigWarning: Unknown config option: doctest_glob

    self._warn_or_fail_if_strict(f"Unknown config option: {key}\n")

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/pipelines/test_pipelines_visual_question_answering.py::VisualQuestionAnsweringPipelineTests::test_small_model_pt
1 failed, 4 skipped, 3 warnings in 1.29s
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute

~~~

**Solver note**

~~~
The repo confirms single inputs are broadcast to batches, and lists are paired item by item with a ValueError on length mismatch; I'm writing tests against a small local ViLT that check batch results against single-call results.


~~~

#### 7. edit

~~~
{
 "path": "tests/pipelines/test_pipelines_visual_question_answering.py",
 "old": "    @require_torch\n    @require_torch_accelerator\n    def test_small_model_pt_blip2(self):",
 "new": "    def get_tiny_random_pipeline(self):\n        \"\"\"Builds a tiny ViLT locally, so that the ways of passing the inputs can be tested without the hub.\"\"\"\n        questions = \" \".join(self.questions).lower().replace(\"?\", \" ?\").replace(\"'\", \" ' \").split()\n        vocab = [\"[PAD]\", \"[UNK]\", \"[CLS]\", \"[SEP]\", \"[MASK]\"] + sorted(set(questions))\n        with tempfile.TemporaryDirectory() as tmpdirname:\n            vocab_file = os.path.join(tmpdirname, \"vocab.txt\")\n            with open(vocab_file, \"w\", encoding=\"utf-8\") as f:\n                f.write(\"\\n\".join(vocab))\n            tokenizer = BertTokenizer(vocab_file, model_max_length=40)\n        config = ViltConfig(\n            vocab_size=len(vocab),\n            hidden_size=16,\n            num_hidden_layers=1,\n            num_attention_heads=2,\n            intermediate_size=16,\n            image_size=32,\n            patch_size=8,\n            num_labels=5,\n        )\n        torch.manual_seed(0)\n        return VisualQuestionAnsweringPipeline(\n            model=ViltForQuestionAnswering(config).eval(),\n            tokenizer=tokenizer,\n            image_processor=ViltImageProcessor(size={\"shortest_edge\": 32}, size_divisor=8),\n        )\n\n    images = [\n        \"./tests/fixtures/tests_samples/COCO/000000039769.png\",\n        \"./tests/fixtures/tests_samples/COCO/000000004016.png\",\n    ]\n    questions = [\"What's in the image?\", \"How many cats are there?\"]\n\n    def check_pairs(self, vqa_pipeline, outputs, pairs):\n        expected = [vqa_pipeline({\"image\": image, \"question\": question}, top_k=2) for image, question in pairs]\n        self.assertEqual(nested_simplify(outputs), nested_simplify(expected))\n\n    def test_image_list(self):\n        vqa_pipeline = self.get_tiny_random_pipeline()\n        question = self.questions[0]\n        pairs = [(image, question) for image in self.images]\n\n        self.check_pairs(vqa_pipeline, vqa_pipeline(question=question, image=self.images, top_k=2), pairs)\n        self.check_pairs(vqa_pipeline, vqa_pipeline(self.images, question, top_k=2, batch_size=2), pairs)\n        pil_images = [Image.open(image) for image in self.images]\n        self.check_pairs(vqa_pipeline, vqa_pipeline(image=pil_images, question=question, top_k=2), pairs)\n        self.check_pairs(vqa_pipeline, vqa_pipeline(image=self.images[:1], question=question, top_k=2), pairs[:1])\n        self.assertEqual(vqa_pipeline(image=[], question=question), [])\n\n    def test_question_list(self):\n        vqa_pipeline = self.get_tiny_random_pipeline()\n        pairs = [(self.images[0], question) for question in self.questions]\n\n        for image in [self.images[0], Image.open(self.images[0])]:\n            outputs = vqa_pipeline(image=image, question=self.questions, top_k=2)\n            self.check_pairs(vqa_pipeline, outputs, pairs)\n        self.assertEqual(vqa_pipeline(image=self.images[0], question=[]), [])\n\n    def test_image_and_question_lists(self):\n        vqa_pipeline = self.get_tiny_random_pipeline()\n        outputs = vqa_pipeline(image=self.images, question=self.questions, top_k=2)\n        self.check_pairs(vqa_pipeline, outputs, list(zip(self.images, self.questions)))\n\n        with self.assertRaises(ValueError):\n            vqa_pipeline(image=self.images, question=self.questions[:1])\n\n    def test_dataset(self):\n        vqa_pipeline = self.get_tiny_random_pipeline()\n        rows = [{\"image\": image, \"question\": question} for image, question in zip(self.images, self.questions)]\n        images, questions = KeyDataset(rows, \"image\"), KeyDataset(rows, \"question\")\n\n        outputs = vqa_pipeline(image=images, question=self.questions[0], top_k=2)\n        # Datasets are streamed, as in the other pipelines\n        self.assertNotIsInstance(outputs, list)\n        self.assertEqual(len(outputs), 2)\n        self.check_pairs(vqa_pipeline, list(outputs), [(image, self.questions[0]) for image in self.images])\n\n        outputs = vqa_pipeline(image=self.images[0], question=questions, top_k=2)\n        self.check_pairs(vqa_pipeline, list(outputs), [(self.images[0], question) for question in self.questions])\n\n        for question in [questions, self.questions]:\n            outputs = vqa_pipeline(image=images, question=question, top_k=2)\n            self.check_pairs(vqa_pipeline, list(outputs), list(zip(self.images, self.questions)))\n\n    def test_generator(self):\n        vqa_pipeline = self.get_tiny_random_pipeline()\n        outputs = vqa_pipeline(image=(image for image in self.images), question=self.questions[0], top_k=2)\n        self.assertNotIsInstance(outputs, list)\n        self.check_pairs(vqa_pipeline, list(outputs), [(image, self.questions[0]) for image in self.images])\n\n        outputs = vqa_pipeline(image=self.images[0], question=(question for question in self.questions), top_k=2)\n        self.check_pairs(vqa_pipeline, list(outputs), [(self.images[0], question) for question in self.questions])\n\n        with self.assertRaises(ValueError):\n            vqa_pipeline(image=(image for image in self.images), question=self.questions)\n\n    def test_dict_inputs(self):\n        vqa_pipeline = self.get_tiny_random_pipeline()\n        pairs = list(zip(self.images, self.questions))\n        rows = [{\"image\": image, \"question\": question} for image, question in pairs]\n\n        self.check_pairs(vqa_pipeline, vqa_pipeline(rows, top_k=2), pairs)\n        self.check_pairs(vqa_pipeline, list(vqa_pipeline((row for row in rows), top_k=2)), pairs)\n        self.check_pairs(vqa_pipeline, [vqa_pipeline(*pairs[0], top_k=2)], pairs[:1])\n        # The question of a dictionary is the one that is used\n        self.check_pairs(vqa_pipeline, vqa_pipeline(rows, question=self.questions[0], top_k=2), pairs)\n        self.check_pairs(vqa_pipeline, [vqa_pipeline(rows[1], question=self.questions[0], top_k=2)], pairs[1:])\n\n    @require_torch\n    @require_torch_accelerator\n    def test_small_model_pt_blip2(self):"
}
~~~

**Result 7**

~~~
Edited tests/pipelines/test_pipelines_visual_question_answering.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "tests/pipelines/test_pipelines_visual_question_answering.py",
 "old": "import unittest\n\nfrom transformers import MODEL_FOR_VISUAL_QUESTION_ANSWERING_MAPPING, is_vision_available\nfrom transformers.pipelines import pipeline\n",
 "new": "import os\nimport tempfile\nimport unittest\n\nfrom transformers import (\n    MODEL_FOR_VISUAL_QUESTION_ANSWERING_MAPPING,\n    BertTokenizer,\n    ViltConfig,\n    is_vision_available,\n)\nfrom transformers.pipelines import VisualQuestionAnsweringPipeline, pipeline\n"
}
~~~

**Result 8**

~~~
Edited tests/pipelines/test_pipelines_visual_question_answering.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "tests/pipelines/test_pipelines_visual_question_answering.py",
 "old": "    import torch\n\n\nif is_vision_available():\n    from PIL import Image\n",
 "new": "    import torch\n\n    from transformers import ViltForQuestionAnswering\n    from transformers.pipelines.pt_utils import KeyDataset\n\n\nif is_vision_available():\n    from PIL import Image\n\n    from transformers import ViltImageProcessor\n"
}
~~~

**Result 9**

~~~
Edited tests/pipelines/test_pipelines_visual_question_answering.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
{
 "command": "ls tests/fixtures/tests_samples/COCO/; python -m pytest tests/pipelines/test_pipelines_visual_question_answering.py -q 2>&1 | grep -E \"^E  |^FAILED|passed|failed\"",
 "timeout_s": 400
}
~~~

**Result 10**

~~~
exit code 0, 4.8s
000000004016.png
000000039769.png
coco_annotations.txt
coco_panoptic
coco_panoptic_annotations.txt
E       TypeError: string indices must be integers
E       TypeError: string indices must be integers
E       TypeError: string indices must be integers
E       TypeError: string indices must be integers
E       TypeError: string indices must be integers
E       socket.gaierror: [Errno -3] Temporary failure in name resolution
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
E           urllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPSConnection object at 0x7fffbd3705b0>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution
E           urllib3.exceptions.MaxRetryError: HTTPSConnectionPool(host='huggingface.co', port=443): Max retries exceeded with url: /hf-internal-testing/tiny-vilt-random-vqa/resolve/main/config.json (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0x7fffbd3705b0>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution'))
E           requests.exceptions.ConnectionError: (MaxRetryError("HTTPSConnectionPool(host='huggingface.co', port=443): Max retries exceeded with url: /hf-internal-testing/tiny-vilt-random-vqa/resolve/main/config.json (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0x7fffbd3705b0>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution'))"), '(Request ID: 689fe80d-0c58-49e5-a70a-8e63034cbc1d)')
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
        """Raise an appropriate error when the HEAD call failed and we cannot locate a local file."""
                raise ValueError("Force download failed due to the above error.") from head_call_error
E           huggingface_hub.errors.LocalEntryNotFoundError: An error happened while trying to locate the file on the Hub and we cannot find the requested files in the local cache. Please check your connection and try again or make sure your Internet connection is on.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
E           OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like hf-internal-testing/tiny-vilt-random-vqa is not the path to a directory containing a file named config.json.
E           Checkout your internet connection or see how to run the library in offline mode at 'https://huggingface.co/docs/transformers/installation#offline-mode'.
FAILED tests/pipelines/test_pipelines_visual_question_answering.py::VisualQuestionAnsweringPipelineTests::test_dataset
FAILED tests/pipelines/test_pipelines_visual_question_answering.py::VisualQuestionAnsweringPipelineTests::test_generator
FAILED tests/pipelines/test_pipelines_visual_question_answering.py::VisualQuestionAnsweringPipelineTests::test_image_and_question_lists
FAILED tests/pipelines/test_pipelines_visual_question_answering.py::VisualQuestionAnsweringPipelineTests::test_image_list
FAILED tests/pipelines/test_pipelines_visual_question_answering.py::VisualQuestionAnsweringPipelineTests::test_question_list
FAILED tests/pipelines/test_pipelines_visual_question_answering.py::VisualQuestionAnsweringPipelineTests::test_small_model_pt
6 failed, 1 passed, 4 skipped, 3 warnings in 1.86s

~~~

**Solver note**

~~~
The five new list, dataset and generator tests fail with the issue's TypeError, while the dict-input test passes; the only other failure is the existing hub test, which needs network. I'm making the fix next.


~~~

#### 11. edit

~~~
{
 "path": "src/transformers/pipelines/pt_utils.py",
 "old": "class KeyPairDataset(Dataset):",
 "new": "class ImageQuestionDataset(Dataset):\n    \"\"\"\n    Lazily pairs images with questions. `images` and `questions` are either both sized collections (list or `Dataset`)\n    of the same length, or one of them is a single item, which is then broadcasted to every item of the other one.\n    \"\"\"\n\n    def __init__(self, images, questions):\n        self.images = images\n        self.questions = questions\n        self.has_many_images = isinstance(images, (list, Dataset))\n        self.has_many_questions = isinstance(questions, (list, Dataset))\n        if self.has_many_images and self.has_many_questions and len(images) != len(questions):\n            raise ValueError(\n                f\"Images and questions don't have the same lengths, got {len(images)} images and {len(questions)} \"\n                \"questions\"\n            )\n\n    def __len__(self):\n        return len(self.images) if self.has_many_images else len(self.questions)\n\n    def __getitem__(self, i):\n        image = self.images[i] if self.has_many_images else self.images\n        question = self.questions[i] if self.has_many_questions else self.questions\n        return self.pair(image, question)\n\n    @staticmethod\n    def pair(image, question):\n        # A dictionary already holds both the image and its question\n        return image if isinstance(image, dict) else {\"image\": image, \"question\": question}\n\n\nclass KeyPairDataset(Dataset):"
}
~~~

**Result 11**

~~~
Edited src/transformers/pipelines/pt_utils.py (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "src/transformers/pipelines/visual_question_answering.py",
 "old": "        if isinstance(image, (Image.Image, str)) and isinstance(question, str):\n            inputs = {\"image\": image, \"question\": question}\n        else:\n            \"\"\"\n            Supports the following format\n            - {\"image\": image, \"question\": question}\n            - [{\"image\": image, \"question\": question}]\n            - Generator and datasets\n            \"\"\"\n            inputs = image\n        results = super().__call__(inputs, **kwargs)\n        return results\n",
 "new": "        if question is None or isinstance(image, dict):\n            \"\"\"\n            Supports the following format\n            - {\"image\": image, \"question\": question}\n            - [{\"image\": image, \"question\": question}]\n            - Generator and datasets\n            \"\"\"\n            inputs = image\n        else:\n            inputs = self._pair_inputs(image, question)\n        results = super().__call__(inputs, **kwargs)\n        return results\n\n    @staticmethod\n    def _pair_inputs(image, question):\n        \"\"\"\n        Pairs the image(s) with the question(s), a single image or question being broadcasted. Lists give a list, while\n        datasets and generators are kept lazy.\n        \"\"\"\n        batch_types = (list, Dataset, types.GeneratorType)\n        stream_types = (IterableDataset, types.GeneratorType)\n        batches = [value for value in (image, question) if isinstance(value, batch_types)]\n\n        if len(batches) == 0:\n            return {\"image\": image, \"question\": question}\n\n        if any(isinstance(batch, stream_types) for batch in batches):\n            if len(batches) == 2:\n                raise ValueError(\n                    \"A generator or iterable dataset can only be combined with a single image or question. To use \"\n                    'several of both, yield dictionaries instead: {\"image\": image, \"question\": question}'\n                )\n            if batches[0] is image:\n                return (ImageQuestionDataset.pair(item, question) for item in image)\n            return (ImageQuestionDataset.pair(image, item) for item in question)\n\n        pairs = ImageQuestionDataset(image, question)\n        if all(isinstance(batch, list) for batch in batches):\n            return [pairs[i] for i in range(len(pairs))]\n        return pairs\n"
}
~~~

**Result 12**

~~~
Edited src/transformers/pipelines/visual_question_answering.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "src/transformers/pipelines/visual_question_answering.py",
 "old": "if is_torch_available():\n    from ..models.auto.modeling_auto import MODEL_FOR_VISUAL_QUESTION_ANSWERING_MAPPING_NAMES\n",
 "new": "if is_torch_available():\n    from torch.utils.data import Dataset, IterableDataset\n\n    from ..models.auto.modeling_auto import MODEL_FOR_VISUAL_QUESTION_ANSWERING_MAPPING_NAMES\n    from .pt_utils import ImageQuestionDataset\n"
}
~~~

**Result 13**

~~~
Edited src/transformers/pipelines/visual_question_answering.py (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "src/transformers/pipelines/visual_question_answering.py",
 "old": "from typing import Union\n",
 "new": "import types\nfrom typing import List, Optional, Union\n"
}
~~~

**Result 14**

~~~
Edited src/transformers/pipelines/visual_question_answering.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "src/transformers/pipelines/visual_question_answering.py",
 "old": "    def __call__(self, image: Union[\"Image.Image\", str], question: str = None, **kwargs):",
 "new": "    def __call__(\n        self,\n        image: Union[\"Image.Image\", str, List[\"Image.Image\"], List[str], \"Dataset\"],\n        question: Optional[Union[str, List[str], \"Dataset\"]] = None,\n        **kwargs,\n    ):"
}
~~~

**Result 15**

~~~
Edited src/transformers/pipelines/visual_question_answering.py (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "src/transformers/pipelines/visual_question_answering.py",
 "old": "        - `pipeline(image=image, question=question)`\n        - `pipeline({\"image\": image, \"question\": question})`",
 "new": "        - `pipeline(image=image, question=question)`\n        - `pipeline(image=[image, image], question=question)`\n        - `pipeline(image=image, question=[question, question])`\n        - `pipeline(image=[image, image], question=[question, question])`\n        - `pipeline({\"image\": image, \"question\": question})`"
}
~~~

**Result 16**

~~~
Edited src/transformers/pipelines/visual_question_answering.py (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "src/transformers/pipelines/visual_question_answering.py",
 "old": "            image (`str`, `List[str]`, `PIL.Image` or `List[PIL.Image]`):",
 "new": "            image (`str`, `List[str]`, `PIL.Image`, `List[PIL.Image]`, `Dataset` or generator):"
}
~~~

**Result 17**

~~~
Edited src/transformers/pipelines/visual_question_answering.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "src/transformers/pipelines/visual_question_answering.py",
 "old": "            question (`str`, `List[str]`):\n                The question(s) asked. If given a single question, it can be broadcasted to multiple images.",
 "new": "            question (`str`, `List[str]`, `Dataset` or generator):\n                The question(s) asked. If given a single question, it can be broadcasted to multiple images. If given\n                multiple images and multiple questions, there must be as many of both, and each question is asked about\n                the image at the same position. For datasets (e.g. `KeyDataset(dataset, \"image\")`) and generators, the\n                results are returned as an iterator."
}
~~~

**Result 18**

~~~
Edited src/transformers/pipelines/visual_question_answering.py (1 replacement(s)).
~~~

#### 19. bash

~~~
{
 "command": "python -m pytest tests/pipelines/test_pipelines_visual_question_answering.py -q 2>&1 | grep -E \"^FAILED|passed|failed\"; ruff check src/transformers/pipelines tests/pipelines/test_pipelines_visual_question_answering.py; ruff format --check src/transformers/pipelines tests/pipelines/test_pipelines_visual_question_answering.py; python utils/check_dummies.py; python utils/check_repo.py 2>&1 | tail -3; git diff src; git status --short",
 "timeout_s": 400
}
~~~

**Result 19**

~~~
exit code 0, 24.7s
            Additional parameters are passed to
        # passed down into the recursive call, and its value will be respected.
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
        """Raise an appropriate error when the HEAD call failed and we cannot locate a local file."""
                raise ValueError("Force download failed due to the above error.") from head_call_error
        #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
FAILED tests/pipelines/test_pipelines_visual_question_answering.py::VisualQuestionAnsweringPipelineTests::test_small_model_pt
1 failed, 6 passed, 4 skipped, 3 warnings in 3.65s
All checks passed!
32 files already formatted
Checking all auto mappings could be imported.
Checking all objects are equally (across frameworks) in the main __init__.
Checking the DEPRECATED_MODELS constant is up to date.
diff --git a/src/transformers/pipelines/pt_utils.py b/src/transformers/pipelines/pt_utils.py
index 652d1eb54..ad1b4993c 100644
--- a/src/transformers/pipelines/pt_utils.py
+++ b/src/transformers/pipelines/pt_utils.py
@@ -308,6 +308,37 @@ class KeyDataset(Dataset):
         return self.dataset[i][self.key]


+class ImageQuestionDataset(Dataset):
+    """
+    Lazily pairs images with questions. `images` and `questions` are either both sized collections (list or `Dataset`)
+    of the same length, or one of them is a single item, which is then broadcasted to every item of the other one.
+    """
+
+    def __init__(self, images, questions):
+        self.images = images
+        self.questions = questions
+        self.has_many_images = isinstance(images, (list, Dataset))
+        self.has_many_questions = isinstance(questions, (list, Dataset))
+        if self.has_many_images and self.has_many_questions and len(images) != len(questions):
+            raise ValueError(
+                f"Images and questions don't have the same lengths, got {len(images)} images and {len(questions)} "
+                "questions"
+            )
+
+    def __len__(self):
+        return len(self.images) if self.has_many_images else len(self.questions)
+
+    def __getitem__(self, i):
+        image = self.images[i] if self.has_many_images else self.images
+        question = self.questions[i] if self.has_many_questions else self.questions
+        return self.pair(image, question)
+
+    @staticmethod
+    def pair(image, question):
+        # A dictionary already holds both the image and its question
+        return image if isinstance(image, dict) else {"image": image, "question": question}
+
+
 class KeyPairDataset(Dataset):
     def __init__(self, dataset: Dataset, key1: str, key2: str):
         self.dataset = dataset
diff --git a/src/transformers/pipelines/visual_question_answering.py b/src/transformers/pipelines/visual_question_answering.py
index 9106b19d3..aff1d358b 100644
--- a/src/transformers/pipelines/visual_question_answering.py
+++ b/src/transformers/pipelines/visual_question_answering.py
@@ -1,4 +1,5 @@
-from typing import Union
+import types
+from typing import List, Optional, Union

 from ..utils import add_end_docstrings, is_torch_available, is_vision_available, logging
 from .base import Pipeline, build_pipeline_init_args
@@ -10,7 +11,10 @@ if is_vision_available():
     from ..image_utils import load_image

 if is_torch_available():
+    from torch.utils.data import Dataset, IterableDataset
+
     from ..models.auto.modeling_auto import MODEL_FOR_VISUAL_QUESTION_ANSWERING_MAPPING_NAMES
+    from .pt_utils import ImageQuestionDataset

 logger = logging.get_logger(__name__)

@@ -67,18 +71,26 @@ class VisualQuestionAnsweringPipeline(Pipeline):
             postprocess_params["top_k"] = top_k
         return preprocess_params, {}, postprocess_params

-    def __call__(self, image: Union["Image.Image", str], question: str = None, **kwargs):
+    def __call__(
+        self,
+        image: Union["Image.Image", str, List["Image.Image"], List[str], "Dataset"],
+        question: Optional[Union[str, List[str], "Dataset"]] = None,
+        **kwargs,
+    ):
         r"""
         Answers open-ended questions about images. The pipeline accepts several types of inputs which are detailed
         below:

         - `pipeline(image=image, question=question)`
+        - `pipeline(image=[image, image], question=question)`
+        - `pipeline(image=image, question=[question, question])`
+        - `pipeline(image=[image, image], question=[question, question])`
         - `pipeline({"image": image, "question": question})`
         - `pipeline([{"image": image, "question": question}])`
         - `pipeline([{"image": image, "question": question}, {"image": image, "question": question}])`

         Args:
-            image (`str`, `List[str]`, `PIL.Image` or `List[PIL.Image]`):
+            image (`str`, `List[str]`, `PIL.Image`, `List[PIL.Image]`, `Dataset` or generator):
                 The pipeline handles three types of images:

                 - A string containing a http link pointing to an image
@@ -87,8 +99,11 @@ class VisualQuestionAnsweringPipeline(Pipeline):

                 The pipeline accepts either a single image or a batch of images. If given a single image, it can be
                 broadcasted to multiple questions.
-            question (`str`, `List[str]`):
-                The question(s) asked. If given a single question, it can be broadcasted to multiple images.
+            question (`str`, `List[str]`, `Dataset` or generator):
+                The question(s) asked. If given a single question, it can be broadcasted to multiple images. If given
+                multiple images and multiple questions, there must be as many of both, and each question is asked about
+                the image at the same position. For datasets (e.g. `KeyDataset(dataset, "image")`) and generators, the
+                results are returned as an iterator.
             top_k (`int`, *optional*, defaults to 5):
                 The number of top labels that will be returned by the pipeline. If the provided number is higher than
                 the number of labels available in the model configuration, it will default to the number of labels.
@@ -101,9 +116,7 @@ class VisualQuestionAnsweringPipeline(Pipeline):
             - **label** (`str`) -- The label identified by the model.
             - **score** (`int`) -- The score attributed by the model for that label.
         """
-        if isinstance(image, (Image.Image, str)) and isinstance(question, str):
-            inputs = {"image": image, "question": question}
-        else:
+        if question is None or isinstance(image, dict):
             """
             Supports the following format
             - {"image": image, "question": question}
@@ -111,9 +124,39 @@ class VisualQuestionAnsweringPipeline(Pipeline):
             - Generator and datasets
             """
             inputs = image
+        else:
+            inputs = self._pair_inputs(image, question)
         results = super().__call__(inputs, **kwargs)
         return results

+    @staticmethod
+    def _pair_inputs(image, question):
+        """
+        Pairs the image(s) with the question(s), a single image or question being broadcasted. Lists give a list, while
+        datasets and generators are kept lazy.
+        """
+        batch_types = (list, Dataset, types.GeneratorType)
+        stream_types = (IterableDataset, types.GeneratorType)
+        batches = [value for value in (image, question) if isinstance(value, batch_types)]
+
+        if len(batches) == 0:
+            return {"image": image, "question": question}
+
+        if any(isinstance(batch, stream_types) for batch in batches):
+            if len(batches) == 2:
+                raise ValueError(
+                    "A generator or iterable dataset can only be combined with a single image or question. To use "
+                    'several of both, yield dictionaries instead: {"image": image, "question": question}'
+                )
+            if batches[0] is image:
+                return (ImageQuestionDataset.pair(item, question) for item in image)
+            return (ImageQuestionDataset.pair(image, item) for item in question)
+
+        pairs = ImageQuestionDataset(image, question)
+        if all(isinstance(batch, list) for batch in batches):
+            return [pairs[i] for i in range(len(pairs))]
+        return pairs
+
     def preprocess(self, inputs, padding=False, truncation=False, timeout=None):
         image = load_image(inputs["image"], timeout=timeout)
         model_inputs = self.tokenizer(
 M src/transformers/pipelines/pt_utils.py
 M src/transformers/pipelines/visual_question_answering.py
 M tests/pipelines/test_pipelines_visual_question_answering.py

~~~

**Assistant**

~~~
The VQA pipeline now accepts lists, so the call in the issue returns one result per image, with the question asked about each one.

All six tests I added pass. The hub isn't reachable here, so they use a tiny ViLT built locally with local images; I haven't run the issue's snippet with the real model. The existing `test_small_model_pt` fails because it can't download its model, as it did before my change. Four existing tests are skipped here.

**How inputs are combined now**

| Input | Result |
|---|---|
| List of images with one question, or one image with a list of questions | The single item is used for every item in the list. |
| List of images with a list of questions | They are paired by position; different lengths raise `ValueError`. |
| `KeyDataset(dataset, "image")` or a generator on one side, a single item on the other | The single item is reused, and results come back as an iterator so nothing is loaded up front. |
| A dataset with another dataset or a list | They are paired by position, also as an iterator. |
| A generator or iterable dataset with another batch | `ValueError`, because lengths can't be checked. |
| Dictionaries, or a list, dataset or generator of them | Unchanged; the question inside the dictionary is still the one used. |

The changes are in `visual_question_answering.py` (including its docs) and a small lazy pairing dataset, `ImageQuestionDataset`, in `pt_utils.py`.

**Worth checking in review**
- **Two lists:** the issue doesn't cover this case. I paired by position because `QuestionAnsweringPipeline` does that. From memory, later transformers releases ask every question about every image instead; if you want that, it's a small change in `_pair_inputs`.
- **Datasets return an iterator, not a list:** this follows the pipeline docs, but callers who want a list need `list(...)`.
- **Same gap elsewhere:** `DocumentQuestionAnsweringPipeline` has similar wording about batches of images but doesn't combine lists either. I left it alone because the issue is about VQA, and it's unclear how its `word_boxes` should be shared across several images.
~~~

Session completed.
