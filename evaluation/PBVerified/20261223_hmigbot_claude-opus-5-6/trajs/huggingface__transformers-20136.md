# huggingface__transformers-20136

Local evaluation result: resolved.

Submitted patch SHA-256: `7cd6c5d52ce9a91dd8bae71a25e9d8f3e87186102cd21cbcb21126d18928927c`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; git status --short; grep -rln -i owlvit . --include=* --exclude-dir=.git; cat src/transformers/models/owlvit/processing_owlvit.py src/transformers/models/owlvit/feature_extraction_owlvit.py; cat docs/source/en/model_doc/owlvit.mdx; git log --oneline -- src/transformers/models/owlvit
~~~

#### 2. bash

~~~
cd /testbed && sed -n 1,140p src/transformers/models/owlvit/modeling_owlvit.py; echo -------; sed -n 560,1500p src/transformers/models/owlvit/modeling_owlvit.py
~~~

#### 3. bash

~~~
cd /testbed && ls tests/models/owlvit; cat tests/models/owlvit/test_processor_owlvit.py; sed -n 1,60p tests/models/owlvit/test_modeling_owlvit.py; sed -n 330,900p tests/models/owlvit/test_modeling_owlvit.py
~~~

**Result 1**

~~~
exit code 0, 5.4s
fda125638 Downgrade log warning -> info (#20202)
36b063ed4 Update README.md (#20188)
536e60d2c mark `test_save_load_fast_init_from_base` as `is_flaky` (#20200)
./src/transformers/models/__init__.py
./src/transformers/models/owlvit/__init__.py
./src/transformers/models/owlvit/feature_extraction_owlvit.py
./src/transformers/models/owlvit/configuration_owlvit.py
./src/transformers/models/owlvit/modeling_owlvit.py
./src/transformers/models/owlvit/processing_owlvit.py
./src/transformers/models/owlvit/convert_owlvit_original_flax_to_hf.py
./src/transformers/models/auto/tokenization_auto.py
./src/transformers/models/auto/processing_auto.py
./src/transformers/models/auto/modeling_auto.py
./src/transformers/models/auto/configuration_auto.py
./src/transformers/models/auto/feature_extraction_auto.py
./src/transformers/utils/dummy_pt_objects.py
./src/transformers/utils/dummy_vision_objects.py
./src/transformers/pipelines/__init__.py
./src/transformers/pipelines/zero_shot_object_detection.py
./src/transformers/__init__.py
./src/transformers/onnx/features.py
./src/transformers.egg-info/SOURCES.txt
./src/transformers.egg-info/PKG-INFO
./utils/create_dummy_models.py
./utils/documentation_tests.txt
./utils/check_repo.py
./README_ja.md
./README.md
./README_es.md
./README_zh-hans.md
./docs/source/en/index.mdx
./docs/source/en/model_doc/owlvit.mdx
./docs/source/en/_toctree.yml
./docs/source/de/index.mdx
./docs/source/ko/index.mdx
./README_ko.md
./tests/models/owlvit/test_modeling_owlvit.py
./tests/models/owlvit/test_feature_extraction_owlvit.py
./tests/models/owlvit/test_processor_owlvit.py
./tests/pipelines/test_pipelines_zero_shot_object_detection.py
./tests/onnx/test_onnx_v2.py
./notebooks/README.md
./README_zh-hant.md
# coding=utf-8
# Copyright 2022 The HuggingFace Inc. team.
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
"""
Image/Text processor class for OWL-ViT
"""
from typing import List

import numpy as np

from transformers import is_flax_available, is_tf_available, is_torch_available

from ...processing_utils import ProcessorMixin
from ...tokenization_utils_base import BatchEncoding


class OwlViTProcessor(ProcessorMixin):
    r"""
    Constructs an OWL-ViT processor which wraps [`OwlViTFeatureExtractor`] and [`CLIPTokenizer`]/[`CLIPTokenizerFast`]
    into a single processor that interits both the feature extractor and tokenizer functionalities. See the
    [`~OwlViTProcessor.__call__`] and [`~OwlViTProcessor.decode`] for more information.

    Args:
        feature_extractor ([`OwlViTFeatureExtractor`]):
            The feature extractor is a required input.
        tokenizer ([`CLIPTokenizer`, `CLIPTokenizerFast`]):
            The tokenizer is a required input.
    """
    feature_extractor_class = "OwlViTFeatureExtractor"
    tokenizer_class = ("CLIPTokenizer", "CLIPTokenizerFast")

    def __init__(self, feature_extractor, tokenizer):
        super().__init__(feature_extractor, tokenizer)

    def __call__(self, text=None, images=None, padding="max_length", return_tensors="np", **kwargs):
        """
        Main method to prepare for the model one or several text(s) and image(s). This method forwards the `text` and
        `kwargs` arguments to CLIPTokenizerFast's [`~CLIPTokenizerFast.__call__`] if `text` is not `None` to encode:
        the text. To prepare the image(s), this method forwards the `images` and `kwrags` arguments to
        CLIPFeatureExtractor's [`~CLIPFeatureExtractor.__call__`] if `images` is not `None`. Please refer to the
        doctsring of the above two methods for more information.

        Args:
            text (`str`, `List[str]`, `List[List[str]]`):
                The sequence or batch of sequences to be encoded. Each sequence can be a string or a list of strings
                (pretokenized string). If the sequences are provided as list of strings (pretokenized), you must set
                `is_split_into_words=True` (to lift the ambiguity with a batch of sequences).
            images (`PIL.Image.Image`, `np.ndarray`, `torch.Tensor`, `List[PIL.Image.Image]`, `List[np.ndarray]`,
            `List[torch.Tensor]`):
                The image or batch of images to be prepared. Each image can be a PIL image, NumPy array or PyTorch
                tensor. In case of a NumPy array/PyTorch tensor, each image should be of shape (C, H, W), where C is a
                number of channels, H and W are image height and width.
            return_tensors (`str` or [`~utils.TensorType`], *optional*):
                If set, will return tensors of a particular framework. Acceptable values are:
                - `'tf'`: Return TensorFlow `tf.constant` objects.
                - `'pt'`: Return PyTorch `torch.Tensor` objects.
                - `'np'`: Return NumPy `np.ndarray` objects.
                - `'jax'`: Return JAX `jnp.ndarray` objects.
        Returns:
            [`BatchEncoding`]: A [`BatchEncoding`] with the following fields:
            - **input_ids** -- List of token ids to be fed to a model. Returned when `text` is not `None`.
            - **attention_mask** -- List of indices specifying which tokens should be attended to by the model (when
              `return_attention_mask=True` or if *"attention_mask"* is in `self.model_input_names` and if `text` is not
              `None`).
            - **pixel_values** -- Pixel values to be fed to a model. Returned when `images` is not `None`.
        """

        if text is None and images is None:
            raise ValueError(
...[11288 characters omitted]...
ient is to pass
        PIL images.

        </Tip>

        Args:
            images (`PIL.Image.Image`, `np.ndarray`, `torch.Tensor`, `List[PIL.Image.Image]`, `List[np.ndarray]`, `List[torch.Tensor]`):
                The image or batch of images to be prepared. Each image can be a PIL image, NumPy array or PyTorch
                tensor. In case of a NumPy array/PyTorch tensor, each image should be of shape (C, H, W) or (H, W, C),
                where C is a number of channels, H and W are image height and width.

            return_tensors (`str` or [`~utils.TensorType`], *optional*, defaults to `'np'`):
                If set, will return tensors of a particular framework. Acceptable values are:

                - `'tf'`: Return TensorFlow `tf.constant` objects.
                - `'pt'`: Return PyTorch `torch.Tensor` objects.
                - `'np'`: Return NumPy `np.ndarray` objects.
                - `'jax'`: Return JAX `jnp.ndarray` objects.

        Returns:
            [`BatchFeature`]: A [`BatchFeature`] with the following fields:

            - **pixel_values** -- Pixel values to be fed to a model.
        """
        # Input type checking for clearer error
        valid_images = False

        # Check that images has a valid type
        if isinstance(images, (Image.Image, np.ndarray)) or is_torch_tensor(images):
            valid_images = True
        elif isinstance(images, (list, tuple)):
            if isinstance(images[0], (Image.Image, np.ndarray)) or is_torch_tensor(images[0]):
                valid_images = True

        if not valid_images:
            raise ValueError(
                "Images must of type `PIL.Image.Image`, `np.ndarray` or `torch.Tensor` (single example), "
                "`List[PIL.Image.Image]`, `List[np.ndarray]` or `List[torch.Tensor]` (batch of examples)."
            )

        is_batched = bool(
            isinstance(images, (list, tuple))
            and (isinstance(images[0], (Image.Image, np.ndarray)) or is_torch_tensor(images[0]))
        )

        if not is_batched:
            images = [images]

        # transformations (resizing + center cropping + normalization)
        if self.do_resize and self.size is not None and self.resample is not None:
            images = [
                self.resize(image=image, size=self.size, resample=self.resample, default_to_square=True)
                for image in images
            ]
        if self.do_center_crop and self.crop_size is not None:
            images = [self.center_crop(image, self.crop_size) for image in images]
        if self.do_normalize:
            images = [self.normalize(image=image, mean=self.image_mean, std=self.image_std) for image in images]

        # return as BatchFeature
        data = {"pixel_values": images}
        encoded_inputs = BatchFeature(data=data, tensor_type=return_tensors)

        return encoded_inputs
<!--Copyright 2022 The HuggingFace Team. All rights reserved.

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with
the License. You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on
an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the
specific language governing permissions and limitations under the License.
-->

# OWL-ViT

## Overview

The OWL-ViT (short for Vision Transformer for Open-World Localization) was proposed in [Simple Open-Vocabulary Object Detection with Vision Transformers](https://arxiv.org/abs/2205.06230) by Matthias Minderer, Alexey Gritsenko, Austin Stone, Maxim Neumann, Dirk Weissenborn, Alexey Dosovitskiy, Aravindh Mahendran, Anurag Arnab, Mostafa Dehghani, Zhuoran Shen, Xiao Wang, Xiaohua Zhai, Thomas Kipf, and Neil Houlsby. OWL-ViT is an open-vocabulary object detection network trained on a variety of (image, text) pairs. It can be used to query an image with one or multiple text queries to search for and detect target objects described in text.

The abstract from the paper is the following:

*Combining simple architectures with large-scale pre-training has led to massive improvements in image classification. For object detection, pre-training and scaling approaches are less well established, especially in the long-tailed and open-vocabulary setting, where training data is relatively scarce. In this paper, we propose a strong recipe for transferring image-text models to open-vocabulary object detection. We use a standard Vision Transformer architecture with minimal modifications, contrastive image-text pre-training, and end-to-end detection fine-tuning. Our analysis of the scaling properties of this setup shows that increasing image-level pre-training and model size yield consistent improvements on the downstream detection task. We provide the adaptation strategies and regularizations needed to attain very strong performance on zero-shot text-conditioned and one-shot image-conditioned object detection. Code and models are available on GitHub.*

## Usage

OWL-ViT is a zero-shot text-conditioned object detection model. OWL-ViT uses [CLIP](clip) as its multi-modal backbone, with a ViT-like Transformer to get visual features and a causal language model to get the text features. To use CLIP for detection, OWL-ViT removes the final token pooling layer of the vision model and attaches a lightweight classification and box head to each transformer output token. Open-vocabulary classification is enabled by replacing the fixed classification layer weights with the class-name embeddings obtained from the text model. The authors first train CLIP from scratch and fine-tune it end-to-end with the classification and box heads on standard detection datasets using a bipartite matching loss. One or multiple text queries per image can be used to perform zero-shot text-conditioned object detection.

[`OwlViTFeatureExtractor`] can be used to resize (or rescale) and normalize images for the model and [`CLIPTokenizer`] is used to encode the text. [`OwlViTProcessor`] wraps [`OwlViTFeatureExtractor`] and [`CLIPTokenizer`] into a single instance to both encode the text and prepare the images. The following example shows how to perform object detection using [`OwlViTProcessor`] and [`OwlViTForObjectDetection`].


```python
>>> import requests
>>> from PIL import Image
>>> import torch

>>> from transformers import OwlViTProcessor, OwlViTForObjectDetection

>>> processor = OwlViTProcessor.from_pretrained("google/owlvit-base-patch32")
>>> model = OwlViTForObjectDetection.from_pretrained("google/owlvit-base-patch32")

>>> url = "http://images.cocodataset.org/val2017/000000039769.jpg"
>>> image = Image.open(requests.get(url, stream=True).raw)
>>> texts = [["a photo of a cat", "a photo of a dog"]]
>>> inputs = processor(text=texts, images=image, return_tensors="pt")
>>> outputs = model(**inputs)

>>> # Target image sizes (height, width) to rescale box predictions [batch_size, 2]
>>> target_sizes = torch.Tensor([image.size[::-1]])
>>> # Convert outputs (bounding boxes and class logits) to COCO API
>>> results = processor.post_process(outputs=outputs, target_sizes=target_sizes)

>>> i = 0  # Retrieve predictions for the first image for the corresponding text queries
>>> text = texts[i]
>>> boxes, scores, labels = results[i]["boxes"], results[i]["scores"], results[i]["labels"]

>>> score_threshold = 0.1
>>> for box, score, label in zip(boxes, scores, labels):
...     box = [round(i, 2) for i in box.tolist()]
...     if score >= score_threshold:
...         print(f"Detected {text[label]} with confidence {round(score.item(), 3)} at location {box}")
Detected a photo of a cat with confidence 0.707 at location [324.97, 20.44, 640.58, 373.29]
Detected a photo of a cat with confidence 0.717 at location [1.46, 55.26, 315.55, 472.17]
```

This model was contributed by [adirik](https://huggingface.co/adirik). The original code can be found [here](https://github.com/google-research/scenic/tree/main/scenic/projects/owl_vit).

## OwlViTConfig

[[autodoc]] OwlViTConfig
    - from_text_vision_configs

## OwlViTTextConfig

[[autodoc]] OwlViTTextConfig

## OwlViTVisionConfig

[[autodoc]] OwlViTVisionConfig

## OwlViTFeatureExtractor

[[autodoc]] OwlViTFeatureExtractor
    - __call__

## OwlViTProcessor

[[autodoc]] OwlViTProcessor

## OwlViTModel

[[autodoc]] OwlViTModel
    - forward
    - get_text_features
    - get_image_features

## OwlViTTextModel

[[autodoc]] OwlViTTextModel
    - forward

## OwlViTVisionModel

[[autodoc]] OwlViTVisionModel
    - forward

## OwlViTForObjectDetection

[[autodoc]] OwlViTForObjectDetection
    - forward
6cc06d173 Fix type - update any PIL.Image.Resampling (#20172)
cbbeca3d1 [OWL-ViT] Make model consistent with CLIP (#20144)
905e5773a [processor] Add 'model input names' property (#20117)
8827e1b21 clean up vision/text config dict arguments (#19954)
803475fb6 Add checkpoint links in a few config classes (#19910)
a23819ed6 Clean up deprecation warnings (#19654)
bf0e09414 Fix redundant normalization of OWL-ViT text embeddings (#19712)
a26d71d6a Export TensorFlow models to ONNX with dynamic input shapes (#19255)
e6f221c8d [JAX] Replace all jax.tree_* calls with jax.tree_util.tree_* (#18361)
6678350c0 fixes bugs to handle non-dict output (#18897)
5d81a5683 Owlvit memory leak fix (#18734)
46d0e26a2 Adds OWLViT to models exportable with ONNX (#18588)
8c4a11493 Revert to  and safely handle flag in owlvit config (#18750)
f28f24082 fix owlvit tests, update docstring examples (#18586)
f762f373c Fix resizing bug in OWL-ViT (#18573)
f62cb8313 Adds CLIP to models exportable with ONNX (#18515)
a64bcb564 Fix OwlViT torchscript tests (#18347)
9caf68a63 Owlvit test fixes (#18303)
002915aa2 Owlvit docs test (#18257)
06d98e272 Fix OwlViT tests (#18253)
12d66b470 Add OWL-ViT model for zero-shot object detection (#17938)

~~~

**Result 2**

~~~
exit code 0, 1.2s
# coding=utf-8
# Copyright 2022 Google AI and The HuggingFace Team. All rights reserved.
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
""" PyTorch OWL-ViT model."""


import warnings
from dataclasses import dataclass
from typing import Any, Dict, Optional, Tuple, Union

import numpy as np
import torch
import torch.utils.checkpoint
from torch import nn

from ...activations import ACT2FN
from ...modeling_outputs import BaseModelOutput, BaseModelOutputWithPooling
from ...modeling_utils import PreTrainedModel
from ...utils import (
    ModelOutput,
    add_start_docstrings,
    add_start_docstrings_to_model_forward,
    logging,
    replace_return_docstrings,
)
from .configuration_owlvit import OwlViTConfig, OwlViTTextConfig, OwlViTVisionConfig


logger = logging.get_logger(__name__)

_CHECKPOINT_FOR_DOC = "google/owlvit-base-patch32"

# See all OwlViT models at https://huggingface.co/models?filter=owlvit
OWLVIT_PRETRAINED_MODEL_ARCHIVE_LIST = [
    "google/owlvit-base-patch32",
    "google/owlvit-base-patch16",
    "google/owlvit-large-patch14",
]


# Copied from transformers.models.bart.modeling_bart._expand_mask
def _expand_mask(mask: torch.Tensor, dtype: torch.dtype, tgt_len: Optional[int] = None):
    """
    Expands attention_mask from `[bsz, seq_len]` to `[bsz, 1, tgt_seq_len, src_seq_len]`.
    """
    bsz, src_len = mask.size()
    tgt_len = tgt_len if tgt_len is not None else src_len

    expanded_mask = mask[:, None, None, :].expand(bsz, 1, tgt_len, src_len).to(dtype)

    inverted_mask = 1.0 - expanded_mask

    return inverted_mask.masked_fill(inverted_mask.to(torch.bool), torch.finfo(dtype).min)


# Copied from transformers.models.clip.modeling_clip.contrastive_loss with clip->owlvit
def contrastive_loss(logits: torch.Tensor) -> torch.Tensor:
    return nn.functional.cross_entropy(logits, torch.arange(len(logits), device=logits.device))


# Copied from transformers.models.clip.modeling_clip.clip_loss with clip->owlvit
def owlvit_loss(similarity: torch.Tensor) -> torch.Tensor:
    caption_loss = contrastive_loss(similarity)
    image_loss = contrastive_loss(similarity.t())
    return (caption_loss + image_loss) / 2.0


@dataclass
class OwlViTOutput(ModelOutput):
    """
    Args:
        loss (`torch.FloatTensor` of shape `(1,)`, *optional*, returned when `return_loss` is `True`):
            Contrastive loss for image-text similarity.
        logits_per_image (`torch.FloatTensor` of shape `(image_batch_size, text_batch_size)`):
            The scaled dot product scores between `image_embeds` and `text_embeds`. This represents the image-text
            similarity scores.
        logits_per_text (`torch.FloatTensor` of shape `(text_batch_size, image_batch_size)`):
            The scaled dot product scores between `text_embeds` and `image_embeds`. This represents the text-image
            similarity scores.
        text_embeds (`torch.FloatTensor` of shape `(batch_size * num_max_text_queries, output_dim`):
            The text embeddings obtained by applying the projection layer to the pooled output of [`OwlViTTextModel`].
        image_embeds (`torch.FloatTensor` of shape `(batch_size, output_dim`):
            The image embeddings obtained by applying the projection layer to the pooled output of
            [`OwlViTVisionModel`].
        text_model_output (Tuple[`BaseModelOutputWithPooling`]):
            The output of the [`OwlViTTextModel`].
        vision_model_output (`BaseModelOutputWithPooling`):
            The output of the [`OwlViTVisionModel`].
    """

    loss: Optional[torch.FloatTensor] = None
    logits_per_image: torch.FloatTensor = None
    logits_per_text: torch.FloatTensor = None
    text_embeds: torch.FloatTensor = None
    image_embeds: torch.FloatTensor = None
    text_model_output: BaseModelOutputWithPooling = None
    vision_model_output: BaseModelOutputWithPooling = None

    def to_tuple(self) -> Tuple[Any]:
        return tuple(
            self[k] if k not in ["text_model_output", "vision_model_output"] else getattr(self, k).to_tuple()
            for k in self.keys()
        )


@dataclass
class OwlViTObjectDetectionOutput(ModelOutput):
    """
    Output type of [`OwlViTForObjectDetection`].

    Args:
        loss (`torch.FloatTensor` of shape `(1,)`, *optional*, returned when `labels` are provided)):
            Total loss as a linear combination of a negative log-likehood (cross-entropy) for class prediction and a
            bounding box loss. The latter is defined as a linear combination of the L1 loss and the generalized
            scale-invariant IoU loss.
        loss_dict (`Dict`, *optional*):
            A dictionary containing the individual losses. Useful for logging.
        logits (`torch.FloatTensor` of shape `(batch_size, num_patches, num_queries)`):
            Classification logits (including no-object) for all queries.
        pred_boxes (`torch.FloatTensor` of shape `(batch_size, num_patches, 4)`):
            Normalized boxes coordinates for all queries, represented as (center_x, center_y, width, height). These
            values are normalized in [0, 1], relative to the size of each individual image in the batch (disregarding
            possible padding). You can use [`~OwlViTFeatureExtractor.post_process`] to retrieve the unnormalized
            bounding boxes.
        text_embeds (`torch.FloatTensor` of shape `(batch_size, num_max_text_queries, output_dim`):
            The text embeddings obtained by applying the projection layer
...[26044 characters omitted]...
dictionHead(config)

        self.layer_norm = nn.LayerNorm(config.vision_config.hidden_size)
        self.sigmoid = nn.Sigmoid()

    def normalize_grid_corner_coordinates(self, feature_map: torch.FloatTensor):
        # Computes normalized xy corner coordinates from feature_map.
        if not feature_map.ndim == 4:
            raise ValueError("Expected input shape is [batch_size, num_patches, num_patches, hidden_dim]")

        device = feature_map.device
        num_patches = feature_map.shape[1]

        box_coordinates = np.stack(
            np.meshgrid(np.arange(1, num_patches + 1), np.arange(1, num_patches + 1)), axis=-1
        ).astype(np.float32)
        box_coordinates /= np.array([num_patches, num_patches], np.float32)

        # Flatten (h, w, 2) -> (h*w, 2)
        box_coordinates = box_coordinates.reshape(
            box_coordinates.shape[0] * box_coordinates.shape[1], box_coordinates.shape[2]
        )
        box_coordinates = torch.from_numpy(box_coordinates).to(device)

        return box_coordinates

    def compute_box_bias(self, feature_map: torch.FloatTensor) -> torch.FloatTensor:
        # The box center is biased to its position on the feature grid
        box_coordinates = self.normalize_grid_corner_coordinates(feature_map)
        box_coordinates = torch.clip(box_coordinates, 0.0, 1.0)

        # Unnormalize xy
        box_coord_bias = torch.log(box_coordinates + 1e-4) - torch.log1p(-box_coordinates + 1e-4)

        # The box size is biased to the patch size
        box_size = torch.full_like(box_coord_bias, 1.0 / feature_map.shape[-2])
        box_size_bias = torch.log(box_size + 1e-4) - torch.log1p(-box_size + 1e-4)

        # Compute box bias
        box_bias = torch.cat([box_coord_bias, box_size_bias], dim=-1)
        return box_bias

    def box_predictor(
        self,
        image_feats: torch.FloatTensor,
        feature_map: torch.FloatTensor,
    ) -> torch.FloatTensor:
        """
        Args:
            image_feats:
                Features extracted from the image, returned by the `image_text_embedder` method.
            feature_map:
                A spatial re-arrangement of image_features, also returned by the `image_text_embedder` method.
        Returns:
            pred_boxes:
                List of predicted boxes (cxcywh normalized to 0, 1) nested within a dictionary.
        """
        # Bounding box detection head [batch_size, num_boxes, 4].
        pred_boxes = self.box_head(image_feats)

        # Compute the location of each token on the grid and use it to compute a bias for the bbox prediction
        pred_boxes += self.compute_box_bias(feature_map)
        pred_boxes = self.sigmoid(pred_boxes)
        return pred_boxes

    def class_predictor(
        self,
        image_feats: torch.FloatTensor,
        query_embeds: torch.FloatTensor,
        query_mask: torch.Tensor,
    ) -> Tuple[torch.FloatTensor]:
        """
        Args:
            image_feats:
                Features extracted from the `image_text_embedder`.
            query_embeds:
                Text query embeddings.
            query_mask:
                Must be provided with query_embeddings. A mask indicating which query embeddings are valid.
        """
        (pred_logits, image_class_embeds) = self.class_head(image_feats, query_embeds, query_mask)

        return (pred_logits, image_class_embeds)

    def image_text_embedder(
        self,
        input_ids: torch.Tensor,
        pixel_values: torch.FloatTensor,
        attention_mask: torch.Tensor,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
    ) -> Tuple[torch.FloatTensor]:

        # Encode text and image
        outputs = self.owlvit(
            pixel_values=pixel_values,
            input_ids=input_ids,
            attention_mask=attention_mask,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=True,
        )

        # Resize class token
        last_hidden_state = outputs.vision_model_output[0]
        image_embeds = self.owlvit.vision_model.post_layernorm(last_hidden_state)
        new_size = tuple(np.array(image_embeds.shape) - np.array((0, 1, 0)))
        class_token_out = torch.broadcast_to(image_embeds[:, :1, :], new_size)

        # Merge image embedding with class tokens
        image_embeds = image_embeds[:, 1:, :] * class_token_out
        image_embeds = self.layer_norm(image_embeds)

        # Resize to [batch_size, num_patches, num_patches, hidden_size]
        new_size = (
            image_embeds.shape[0],
            int(np.sqrt(image_embeds.shape[1])),
            int(np.sqrt(image_embeds.shape[1])),
            image_embeds.shape[-1],
        )
        image_embeds = image_embeds.reshape(new_size)
        text_embeds = outputs.text_embeds

        # Last hidden states from text and vision transformers
        text_model_last_hidden_state = outputs[-2][0]
        vision_model_last_hidden_state = outputs[-1][0]

        return (text_embeds, image_embeds, text_model_last_hidden_state, vision_model_last_hidden_state)

    @add_start_docstrings_to_model_forward(OWLVIT_OBJECT_DETECTION_INPUTS_DOCSTRING)
    @replace_return_docstrings(output_type=OwlViTObjectDetectionOutput, config_class=OwlViTConfig)
    def forward(
        self,
        input_ids: torch.Tensor,
        pixel_values: torch.FloatTensor,
        attention_mask: Optional[torch.Tensor] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_dict: Optional[bool] = None,
    ) -> OwlViTObjectDetectionOutput:
        r"""
        Returns:

        Examples:
        ```python
        >>> import requests
        >>> from PIL import Image
        >>> import torch
        >>> from transformers import OwlViTProcessor, OwlViTForObjectDetection

        >>> processor = OwlViTProcessor.from_pretrained("google/owlvit-base-patch32")
        >>> model = OwlViTForObjectDetection.from_pretrained("google/owlvit-base-patch32")

        >>> url = "http://images.cocodataset.org/val2017/000000039769.jpg"
        >>> image = Image.open(requests.get(url, stream=True).raw)
        >>> texts = [["a photo of a cat", "a photo of a dog"]]
        >>> inputs = processor(text=texts, images=image, return_tensors="pt")
        >>> outputs = model(**inputs)

        >>> # Target image sizes (height, width) to rescale box predictions [batch_size, 2]
        >>> target_sizes = torch.Tensor([image.size[::-1]])
        >>> # Convert outputs (bounding boxes and class logits) to COCO API
        >>> results = processor.post_process(outputs=outputs, target_sizes=target_sizes)

        >>> i = 0  # Retrieve predictions for the first image for the corresponding text queries
        >>> text = texts[i]
        >>> boxes, scores, labels = results[i]["boxes"], results[i]["scores"], results[i]["labels"]

        >>> score_threshold = 0.1
        >>> for box, score, label in zip(boxes, scores, labels):
        ...     box = [round(i, 2) for i in box.tolist()]
        ...     if score >= score_threshold:
        ...         print(f"Detected {text[label]} with confidence {round(score.item(), 3)} at location {box}")
        Detected a photo of a cat with confidence 0.707 at location [324.97, 20.44, 640.58, 373.29]
        Detected a photo of a cat with confidence 0.717 at location [1.46, 55.26, 315.55, 472.17]
        ```"""
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        return_dict = return_dict if return_dict is not None else self.config.return_dict

        # Embed images and text queries
        outputs = self.image_text_embedder(
            input_ids=input_ids,
            pixel_values=pixel_values,
            attention_mask=attention_mask,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
        )

        # Last hidden states of text and vision transformers
        text_model_last_hidden_state = outputs[2]
        vision_model_last_hidden_state = outputs[3]

        query_embeds = outputs[0]
        feature_map = outputs[1]

        batch_size, num_patches, num_patches, hidden_dim = feature_map.shape
        image_feats = torch.reshape(feature_map, (batch_size, num_patches * num_patches, hidden_dim))

        # Reshape from [batch_size * max_text_queries, hidden_dim] -> [batch_size, max_text_queries, hidden_dim]
        max_text_queries = input_ids.shape[0] // batch_size
        query_embeds = query_embeds.reshape(batch_size, max_text_queries, query_embeds.shape[-1])

        # If first token is 0, then this is a padded query [batch_size, num_queries].
        input_ids = input_ids.reshape(batch_size, max_text_queries, input_ids.shape[-1])
        query_mask = input_ids[..., 0] > 0

        # Predict object classes [batch_size, num_patches, num_queries+1]
        (pred_logits, class_embeds) = self.class_predictor(image_feats, query_embeds, query_mask)

        # Predict object boxes
        pred_boxes = self.box_predictor(image_feats, feature_map)

        if not return_dict:
            output = (
                pred_logits,
                pred_boxes,
                query_embeds,
                feature_map,
                class_embeds,
                text_model_last_hidden_state,
                vision_model_last_hidden_state,
            )
            output = tuple(x for x in output if x is not None)
            return output

        return OwlViTObjectDetectionOutput(
            image_embeds=feature_map,
            text_embeds=query_embeds,
            pred_boxes=pred_boxes,
            logits=pred_logits,
            class_embeds=class_embeds,
            text_model_last_hidden_state=text_model_last_hidden_state,
            vision_model_last_hidden_state=vision_model_last_hidden_state,
        )

~~~

**Result 3**

~~~
exit code 0, 1.3s
__init__.py
test_feature_extraction_owlvit.py
test_modeling_owlvit.py
test_processor_owlvit.py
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

import json
import os
import shutil
import tempfile
import unittest

import numpy as np
import pytest

from transformers import CLIPTokenizer, CLIPTokenizerFast
from transformers.models.clip.tokenization_clip import VOCAB_FILES_NAMES
from transformers.testing_utils import require_vision
from transformers.utils import FEATURE_EXTRACTOR_NAME, is_vision_available


if is_vision_available():
    from PIL import Image

    from transformers import OwlViTFeatureExtractor, OwlViTProcessor


@require_vision
class OwlViTProcessorTest(unittest.TestCase):
    def setUp(self):
        self.tmpdirname = tempfile.mkdtemp()

        # fmt: off
        vocab = ["", "l", "o", "w", "e", "r", "s", "t", "i", "d", "n", "lo", "l</w>", "w</w>", "r</w>", "t</w>", "low</w>", "er</w>", "lowest</w>", "newer</w>", "wider", "<unk>", "<|startoftext|>", "<|endoftext|>"]
        # fmt: on
        vocab_tokens = dict(zip(vocab, range(len(vocab))))
        merges = ["#version: 0.2", "l o", "lo w</w>", "e r</w>", ""]
        self.special_tokens_map = {"unk_token": "<unk>"}

        self.vocab_file = os.path.join(self.tmpdirname, VOCAB_FILES_NAMES["vocab_file"])
        self.merges_file = os.path.join(self.tmpdirname, VOCAB_FILES_NAMES["merges_file"])
        with open(self.vocab_file, "w", encoding="utf-8") as fp:
            fp.write(json.dumps(vocab_tokens) + "\n")
        with open(self.merges_file, "w", encoding="utf-8") as fp:
            fp.write("\n".join(merges))

        feature_extractor_map = {
            "do_resize": True,
            "size": 20,
            "do_center_crop": True,
            "crop_size": 18,
            "do_normalize": True,
            "image_mean": [0.48145466, 0.4578275, 0.40821073],
            "image_std": [0.26862954, 0.26130258, 0.27577711],
        }
        self.feature_extractor_file = os.path.join(self.tmpdirname, FEATURE_EXTRACTOR_NAME)
        with open(self.feature_extractor_file, "w", encoding="utf-8") as fp:
            json.dump(feature_extractor_map, fp)

    def get_tokenizer(self, **kwargs):
        return CLIPTokenizer.from_pretrained(self.tmpdirname, pad_token="!", **kwargs)

    def get_rust_tokenizer(self, **kwargs):
        return CLIPTokenizerFast.from_pretrained(self.tmpdirname, pad_token="!", **kwargs)

    def get_feature_extractor(self, **kwargs):
        return OwlViTFeatureExtractor.from_pretrained(self.tmpdirname, **kwargs)

    def tearDown(self):
        shutil.rmtree(self.tmpdirname)

    def prepare_image_inputs(self):
        """This function prepares a list of PIL images, or a list of numpy arrays if one specifies numpify=True,
        or a list of PyTorch tensors if one specifies torchify=True.
        """

        image_inputs = [np.random.randint(255, size=(3, 30, 400), dtype=np.uint8)]

        image_inputs = [Image.fromarray(np.moveaxis(x, 0, -1)) for x in image_inputs]

        return image_inputs

    def test_save_load_pretrained_default(self):
        tokenizer_slow = self.get_tokenizer()
        tokenizer_fast = self.get_rust_tokenizer()
        feature_extractor = self.get_feature_extractor()

        processor_slow = OwlViTProcessor(tokenizer=tokenizer_slow, feature_extractor=feature_extractor)
        processor_slow.save_pretrained(self.tmpdirname)
        processor_slow = OwlViTProcessor.from_pretrained(self.tmpdirname, use_fast=False)

        processor_fast = OwlViTProcessor(tokenizer=tokenizer_fast, feature_extractor=feature_extractor)
        processor_fast.save_pretrained(self.tmpdirname)
        processor_fast = OwlViTProcessor.from_pretrained(self.tmpdirname)

        self.assertEqual(processor_slow.tokenizer.get_vocab(), tokenizer_slow.get_vocab())
        self.assertEqual(processor_fast.tokenizer.get_vocab(), tokenizer_fast.get_vocab())
        self.assertEqual(tokenizer_slow.get_vocab(), tokenizer_fast.get_vocab())
        self.assertIsInstance(processor_slow.tokenizer, CLIPTokenizer)
        self.assertIsInstance(processor_fast.tokenizer, CLIPTokenizerFast)

        self.assertEqual(processor_slow.feature_extractor.to_json_string(), feature_extractor.to_json_string())
        self.assertEqual(processor_fast.feature_extractor.to_json_string(), feature_extractor.to_json_string())
        self.assertIsInstance(processor_slow.feature_extractor, OwlViTFeatureExtractor)
        self.assertIsInstance(processor_fast.feature_extractor, OwlViTFeatureExtractor)

    def test_save_load_pretrained_additional_features(self):
        processor = OwlViTProcessor(tokenizer=self.get_tokenizer(), feature_extractor=self.get_feature_extractor())
        processor.save_pretrained(self.tmpdirname)

        tokenizer_add_kwargs = self.get_tokenizer(bos_token="(BOS)", eos_token="(EOS)")
        feature_extractor_add_kwargs = self.get_feature_extractor(do_normalize=False)

        processor = OwlViTProcessor.from_pretrained(
            self.tmpdirname, bos_token="(BOS)", eos_token="(EOS)", do_normalize=False
        )

        self.assertEqual(processor.tokenizer.get_vocab(), tokenizer_add_kwargs.get_vocab())
        self.assertIsInstance(processor.tokenizer, CLIPTokenizerFast)

        self.assertEqual(processor.feature_extractor.to_json_string(), feature_extractor_add_kwargs.to_json_string())
        self.assertIsInstance(processor.feature_extractor, OwlViTFeatu
...[15784 characters omitted]...
f.vision_model_tester.batch_size,
            (self.vision_model_tester.image_size // self.vision_model_tester.patch_size) ** 2,
            4,
        )
        pred_logits_size = (
            self.vision_model_tester.batch_size,
            (self.vision_model_tester.image_size // self.vision_model_tester.patch_size) ** 2,
            4,
        )
        pred_class_embeds_size = (
            self.vision_model_tester.batch_size,
            (self.vision_model_tester.image_size // self.vision_model_tester.patch_size) ** 2,
            self.text_model_tester.hidden_size,
        )
        self.parent.assertEqual(result.pred_boxes.shape, pred_boxes_size)
        self.parent.assertEqual(result.logits.shape, pred_logits_size)
        self.parent.assertEqual(result.class_embeds.shape, pred_class_embeds_size)

    def prepare_config_and_inputs_for_common(self):
        config_and_inputs = self.prepare_config_and_inputs()
        config, pixel_values, input_ids, attention_mask = config_and_inputs
        inputs_dict = {
            "pixel_values": pixel_values,
            "input_ids": input_ids,
            "attention_mask": attention_mask,
        }
        return config, inputs_dict


@require_torch
class OwlViTForObjectDetectionTest(ModelTesterMixin, unittest.TestCase):
    all_model_classes = (OwlViTForObjectDetection,) if is_torch_available() else ()
    fx_compatible = False
    test_head_masking = False
    test_pruning = False
    test_resize_embeddings = False
    test_attention_outputs = False

    def setUp(self):
        self.model_tester = OwlViTForObjectDetectionTester(self)

    def test_model(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_model(*config_and_inputs)

    @unittest.skip(reason="Hidden_states is tested in individual model tests")
    def test_hidden_states_output(self):
        pass

    @unittest.skip(reason="Inputs_embeds is tested in individual model tests")
    def test_inputs_embeds(self):
        pass

    @unittest.skip(reason="Retain_grad is tested in individual model tests")
    def test_retain_grad_hidden_states_attentions(self):
        pass

    @unittest.skip(reason="OwlViTModel does not have input/output embeddings")
    def test_model_common_attributes(self):
        pass

    @unittest.skip(reason="Test_initialization is tested in individual model tests")
    def test_initialization(self):
        pass

    @unittest.skip(reason="Test_forward_signature is tested in individual model tests")
    def test_forward_signature(self):
        pass

    @unittest.skip(reason="Test_save_load_fast_init_from_base is tested in individual model tests")
    def test_save_load_fast_init_from_base(self):
        pass

    @unittest.skip(reason="OWL-ViT does not support training yet")
    def test_training(self):
        pass

    @unittest.skip(reason="OWL-ViT does not support training yet")
    def test_training_gradient_checkpointing(self):
        pass

    def _create_and_check_torchscript(self, config, inputs_dict):
        if not self.test_torchscript:
            return

        configs_no_init = _config_zero_init(config)  # To be sure we have no Nan
        configs_no_init.torchscript = True
        configs_no_init.return_dict = False
        for model_class in self.all_model_classes:
            model = model_class(config=configs_no_init).to(torch_device)
            model.eval()

            try:
                input_ids = inputs_dict["input_ids"]
                pixel_values = inputs_dict["pixel_values"]  # OWLVIT needs pixel_values
                traced_model = torch.jit.trace(model, (input_ids, pixel_values))
            except RuntimeError:
                self.fail("Couldn't trace module.")

            with tempfile.TemporaryDirectory() as tmp_dir_name:
                pt_file_name = os.path.join(tmp_dir_name, "traced_model.pt")

                try:
                    torch.jit.save(traced_model, pt_file_name)
                except Exception:
                    self.fail("Couldn't save module.")

                try:
                    loaded_model = torch.jit.load(pt_file_name)
                except Exception:
                    self.fail("Couldn't load module.")

            loaded_model = loaded_model.to(torch_device)
            loaded_model.eval()

            model_state_dict = model.state_dict()
            loaded_model_state_dict = loaded_model.state_dict()

            self.assertEqual(set(model_state_dict.keys()), set(loaded_model_state_dict.keys()))

            models_equal = True
            for layer_name, p1 in model_state_dict.items():
                p2 = loaded_model_state_dict[layer_name]
                if p1.data.ne(p2.data).sum() > 0:
                    models_equal = False

            self.assertTrue(models_equal)

    def test_model_outputs_equivalence(self):
        config, inputs_dict = self.model_tester.prepare_config_and_inputs_for_common()

        def set_nan_tensor_to_zero(t):
            t[t != t] = 0
            return t

        def check_equivalence(model, tuple_inputs, dict_inputs, additional_kwargs={}):
            with torch.no_grad():
                tuple_output = model(**tuple_inputs, return_dict=False, **additional_kwargs)
                dict_output = model(**dict_inputs, return_dict=True, **additional_kwargs).to_tuple()

                def recursive_check(tuple_object, dict_object):
                    if isinstance(tuple_object, (List, Tuple)):
                        for tuple_iterable_value, dict_iterable_value in zip(tuple_object, dict_object):
                            recursive_check(tuple_iterable_value, dict_iterable_value)
                    elif isinstance(tuple_object, Dict):
                        for tuple_iterable_value, dict_iterable_value in zip(
                            tuple_object.values(), dict_object.values()
                        ):
                            recursive_check(tuple_iterable_value, dict_iterable_value)
                    elif tuple_object is None:
                        return
                    else:
                        self.assertTrue(
                            torch.allclose(
                                set_nan_tensor_to_zero(tuple_object), set_nan_tensor_to_zero(dict_object), atol=1e-5
                            ),
                            msg=(
                                "Tuple and dict output are not equal. Difference:"
                                f" {torch.max(torch.abs(tuple_object - dict_object))}. Tuple has `nan`:"
                                f" {torch.isnan(tuple_object).any()} and `inf`: {torch.isinf(tuple_object)}. Dict has"
                                f" `nan`: {torch.isnan(dict_object).any()} and `inf`: {torch.isinf(dict_object)}."
                            ),
                        )

                recursive_check(tuple_output, dict_output)

        for model_class in self.all_model_classes:
            model = model_class(config).to(torch_device)
            model.eval()

            tuple_inputs = self._prepare_for_class(inputs_dict, model_class)
            dict_inputs = self._prepare_for_class(inputs_dict, model_class)
            check_equivalence(model, tuple_inputs, dict_inputs)

    @slow
    def test_model_from_pretrained(self):
        for model_name in OWLVIT_PRETRAINED_MODEL_ARCHIVE_LIST[:1]:
            model = OwlViTForObjectDetection.from_pretrained(model_name)
            self.assertIsNotNone(model)


# We will verify our results on an image of cute cats
def prepare_img():
    url = "http://images.cocodataset.org/val2017/000000039769.jpg"
    im = Image.open(requests.get(url, stream=True).raw)
    return im


@require_vision
@require_torch
class OwlViTModelIntegrationTest(unittest.TestCase):
    @slow
    def test_inference(self):
        model_name = "google/owlvit-base-patch32"
        model = OwlViTModel.from_pretrained(model_name).to(torch_device)
        processor = OwlViTProcessor.from_pretrained(model_name)

        image = prepare_img()
        inputs = processor(
            text=[["a photo of a cat", "a photo of a dog"]],
            images=image,
            max_length=16,
            padding="max_length",
            return_tensors="pt",
        ).to(torch_device)

        # forward pass
        with torch.no_grad():
            outputs = model(**inputs)

        # verify the logits
        self.assertEqual(
            outputs.logits_per_image.shape,
            torch.Size((inputs.pixel_values.shape[0], inputs.input_ids.shape[0])),
        )
        self.assertEqual(
            outputs.logits_per_text.shape,
            torch.Size((inputs.input_ids.shape[0], inputs.pixel_values.shape[0])),
        )
        expected_logits = torch.tensor([[3.4613, 0.9403]], device=torch_device)
        self.assertTrue(torch.allclose(outputs.logits_per_image, expected_logits, atol=1e-3))

    @slow
    def test_inference_object_detection(self):
        model_name = "google/owlvit-base-patch32"
        model = OwlViTForObjectDetection.from_pretrained(model_name).to(torch_device)

        processor = OwlViTProcessor.from_pretrained(model_name)

        image = prepare_img()
        inputs = processor(
            text=[["a photo of a cat", "a photo of a dog"]],
            images=image,
            max_length=16,
            padding="max_length",
            return_tensors="pt",
        ).to(torch_device)

        with torch.no_grad():
            outputs = model(**inputs)

        num_queries = int((model.config.vision_config.image_size / model.config.vision_config.patch_size) ** 2)
        self.assertEqual(outputs.pred_boxes.shape, torch.Size((1, num_queries, 4)))

        expected_slice_boxes = torch.tensor(
            [[0.0691, 0.0445, 0.1373], [0.1592, 0.0456, 0.3192], [0.1632, 0.0423, 0.2478]]
        ).to(torch_device)
        self.assertTrue(torch.allclose(outputs.pred_boxes[0, :3, :3], expected_slice_boxes, atol=1e-4))

~~~

#### 4. bash

~~~
cd /testbed && sed -n 75,170p src/transformers/models/owlvit/processing_owlvit.py; echo ------; sed -n 15,140p src/transformers/models/owlvit/feature_extraction_owlvit.py
~~~

#### 5. bash

~~~
cd /testbed && sed -n 108,160p src/transformers/models/owlvit/modeling_owlvit.py; grep -n "^class\|^def\|    def \|DOCSTRING" src/transformers/models/owlvit/modeling_owlvit.py; sed -n 540,690p src/transformers/models/owlvit/modeling_owlvit.py
~~~

**Result 4**

~~~
exit code 0, 1.7s
              `None`).
            - **pixel_values** -- Pixel values to be fed to a model. Returned when `images` is not `None`.
        """

        if text is None and images is None:
            raise ValueError("You have to specify at least one text or image. Both cannot be none.")

        if text is not None:
            if isinstance(text, str) or (isinstance(text, List) and not isinstance(text[0], List)):
                encodings = [self.tokenizer(text, padding=padding, return_tensors=return_tensors, **kwargs)]

            elif isinstance(text, List) and isinstance(text[0], List):
                encodings = []

                # Maximum number of queries across batch
                max_num_queries = max([len(t) for t in text])

                # Pad all batch samples to max number of text queries
                for t in text:
                    if len(t) != max_num_queries:
                        t = t + [" "] * (max_num_queries - len(t))

                    encoding = self.tokenizer(t, padding=padding, return_tensors=return_tensors, **kwargs)
                    encodings.append(encoding)
            else:
                raise TypeError("Input text should be a string, a list of strings or a nested list of strings")

            if return_tensors == "np":
                input_ids = np.concatenate([encoding["input_ids"] for encoding in encodings], axis=0)
                attention_mask = np.concatenate([encoding["attention_mask"] for encoding in encodings], axis=0)

            elif return_tensors == "jax" and is_flax_available():
                import jax.numpy as jnp

                input_ids = jnp.concatenate([encoding["input_ids"] for encoding in encodings], axis=0)
                attention_mask = jnp.concatenate([encoding["attention_mask"] for encoding in encodings], axis=0)

            elif return_tensors == "pt" and is_torch_available():
                import torch

                input_ids = torch.cat([encoding["input_ids"] for encoding in encodings], dim=0)
                attention_mask = torch.cat([encoding["attention_mask"] for encoding in encodings], dim=0)

            elif return_tensors == "tf" and is_tf_available():
                import tensorflow as tf

                input_ids = tf.stack([encoding["input_ids"] for encoding in encodings], axis=0)
                attention_mask = tf.stack([encoding["attention_mask"] for encoding in encodings], axis=0)

            else:
                raise ValueError("Target return tensor type could not be returned")

            encoding = BatchEncoding()
            encoding["input_ids"] = input_ids
            encoding["attention_mask"] = attention_mask

        if images is not None:
            image_features = self.feature_extractor(images, return_tensors=return_tensors, **kwargs)

        if text is not None and images is not None:
            encoding["pixel_values"] = image_features.pixel_values
            return encoding
        elif text is not None:
            return encoding
        else:
            return BatchEncoding(data=dict(**image_features), tensor_type=return_tensors)

    def post_process(self, *args, **kwargs):
        """
        This method forwards all its arguments to [`OwlViTFeatureExtractor.post_process`]. Please refer to the
        docstring of this method for more information.
        """
        return self.feature_extractor.post_process(*args, **kwargs)

    def batch_decode(self, *args, **kwargs):
        """
        This method forwards all its arguments to CLIPTokenizerFast's [`~PreTrainedTokenizer.batch_decode`]. Please
        refer to the docstring of this method for more information.
        """
        return self.tokenizer.batch_decode(*args, **kwargs)

    def decode(self, *args, **kwargs):
        """
        This method forwards all its arguments to CLIPTokenizerFast's [`~PreTrainedTokenizer.decode`]. Please refer to
        the docstring of this method for more information.
        """
        return self.tokenizer.decode(*args, **kwargs)

    @property
    def model_input_names(self):
        tokenizer_input_names = self.tokenizer.model_input_names
        feature_extractor_input_names = self.feature_extractor.model_input_names
        return list(dict.fromkeys(tokenizer_input_names + feature_extractor_input_names))
------
"""Feature extractor class for OwlViT."""

from typing import List, Optional, Union

import numpy as np
from PIL import Image

from transformers.image_utils import PILImageResampling

from ...feature_extraction_utils import BatchFeature, FeatureExtractionMixin
from ...image_utils import ImageFeatureExtractionMixin, is_torch_tensor
from ...utils import TensorType, is_torch_available, logging


if is_torch_available():
    import torch

logger = logging.get_logger(__name__)


def center_to_corners_format(x):
    """
    Converts a PyTorch tensor of bounding boxes of center format (center_x, center_y, width, height) to corners format
    (left, top, right, bottom).
    """
    x_center, y_center, width, height = x.unbind(-1)
    boxes = [(x_center - 0.5 * width), (y_center - 0.5 * height), (x_center + 0.5 * width), (y_center + 0.5 * height)]
    return torch.stack(boxes, dim=-1)


class OwlViTFeatureExtractor(FeatureExtractionMixin, ImageFeatureExtractionMixin):
    r"""
    Constructs an OWL-ViT feature extractor.

    This feature extractor inherits from [`FeatureExtractionMixin`] which contains most of the main methods. Users
    should refer to this superclass for more information regarding those methods.

    Args:
        do_resize (`bool`, *optional*, defaults to `True`):
            Whether to resize the shorter edge of the input to a certain `size`.
        size (`int` or `Tuple[int, int]`, *optional*, defaults to (768, 768)):
            The size to use for resizing the image. Only has an effect if `do_resize` is set to `True`. If `size` is a
            sequence like (h, w), output size will be matched to this. If `size` is an int, then image will be resized
            to (size, size).
        resample (`int`, *optional*, defaults to `PILImageResampling.BICUBIC`):
            An optional resampling filter. This can be one of `PILImageResampling.NEAREST`, `PILImageResampling.BOX`,
            `PILImageResampling.BILINEAR`, `PILImageResampling.HAMMING`, `PILImageResampling.BICUBIC` or
            `PILImageResampling.LANCZOS`. Only has an effect if `do_resize` is set to `True`.
        do_center_crop (`bool`, *optional*, defaults to `False`):
            Whether to crop the input at the center. If the input size is smaller than `crop_size` along any edge, the
            image is padded with 0's and then center cropped.
        crop_size (`int`, *optional*, defaults to 768):
        do_normalize (`bool`, *optional*, defaults to `True`):
            Whether or not to normalize the input with `image_mean` and `image_std`. Desired output size when applying
            center-cropping. Only has an effect if `do_center_crop` is set to `True`.
        image_mean (`List[int]`, *optional*, defaults to `[0.48145466, 0.4578275, 0.40821073]`):
            The sequence of means for each channel, to be used when normalizing images.
        image_std (`List[int]`, *optional*, defaults to `[0.26862954, 0.26130258, 0.27577711]`):
            The sequence of standard deviations for each channel, to be used when normalizing images.
    """

    model_input_names = ["pixel_values"]

    def __init__(
        self,
        do_resize=True,
        size=(768, 768),
        resample=PILImageResampling.BICUBIC,
        crop_size=768,
        do_center_crop=False,
        do_normalize=True,
        image_mean=None,
        image_std=None,
        **kwargs
    ):
        # Early versions of the OWL-ViT config on the hub had "rescale" as a flag. This clashes with the
        # vision feature extractor method `rescale` as it would be set as an attribute during the super().__init__
        # call. This is for backwards compatibility.
        if "rescale" in kwargs:
            rescale_val = kwargs.pop("rescale")
            kwargs["do_rescale"] = rescale_val

        super().__init__(**kwargs)
        self.size = size
        self.resample = resample
        self.crop_size = crop_size
        self.do_resize = do_resize
        self.do_center_crop = do_center_crop
        self.do_normalize = do_normalize
        self.image_mean = image_mean if image_mean is not None else [0.48145466, 0.4578275, 0.40821073]
        self.image_std = image_std if image_std is not None else [0.26862954, 0.26130258, 0.27577711]

    def post_process(self, outputs, target_sizes):
        """
        Converts the output of [`OwlViTForObjectDetection`] into the format expected by the COCO api.

        Args:
            outputs ([`OwlViTObjectDetectionOutput`]):
                Raw outputs of the model.
            target_sizes (`torch.Tensor` of shape `(batch_size, 2)`):
                Tensor containing the size (h, w) of each image of the batch. For evaluation, this must be the original
                image size (before any data augmentation). For visualization, this should be the image size after data
                augment, but before padding.
        Returns:
            `List[Dict]`: A list of dictionaries, each dictionary containing the scores, labels and boxes for an image
            in the batch as predicted by the model.
        """
        logits, boxes = outputs.logits, outputs.pred_boxes

        if len(logits) != len(target_sizes):
            raise ValueError("Make sure that you pass in as many target sizes as the batch dimension of the logits")
        if target_sizes.shape[1] != 2:
            raise ValueError("Each element of target_sizes must contain the size (h, w) of each image of the batch")

        probs = torch.max(logits, dim=-1)
        scores = torch.sigmoid(probs.values)
        labels = probs.indices

        # Convert to [x0, y0, x1, y1] format
        boxes = center_to_corners_format(boxes)

        # Convert from relative [0, 1] to absolute [0, height] coordinates
        img_h, img_w = target_sizes.unbind(1)
        scale_fct = torch.stack([img_w, img_h, img_w, img_h], dim=1)
        boxes = boxes * scale_fct[:, None, :]


~~~

#### 6. bash

~~~
cd /testbed && sed -n 875,1215p src/transformers/models/owlvit/modeling_owlvit.py
~~~

#### 7. bash

~~~
cd /testbed && sed -n 125,260p tests/models/owlvit/test_processor_owlvit.py; echo -----; sed -n 15,260p tests/models/owlvit/test_feature_extraction_owlvit.py
~~~

**Result 5**

~~~
exit code 0, 1.4s
    vision_model_output: BaseModelOutputWithPooling = None

    def to_tuple(self) -> Tuple[Any]:
        return tuple(
            self[k] if k not in ["text_model_output", "vision_model_output"] else getattr(self, k).to_tuple()
            for k in self.keys()
        )


@dataclass
class OwlViTObjectDetectionOutput(ModelOutput):
    """
    Output type of [`OwlViTForObjectDetection`].

    Args:
        loss (`torch.FloatTensor` of shape `(1,)`, *optional*, returned when `labels` are provided)):
            Total loss as a linear combination of a negative log-likehood (cross-entropy) for class prediction and a
            bounding box loss. The latter is defined as a linear combination of the L1 loss and the generalized
            scale-invariant IoU loss.
        loss_dict (`Dict`, *optional*):
            A dictionary containing the individual losses. Useful for logging.
        logits (`torch.FloatTensor` of shape `(batch_size, num_patches, num_queries)`):
            Classification logits (including no-object) for all queries.
        pred_boxes (`torch.FloatTensor` of shape `(batch_size, num_patches, 4)`):
            Normalized boxes coordinates for all queries, represented as (center_x, center_y, width, height). These
            values are normalized in [0, 1], relative to the size of each individual image in the batch (disregarding
            possible padding). You can use [`~OwlViTFeatureExtractor.post_process`] to retrieve the unnormalized
            bounding boxes.
        text_embeds (`torch.FloatTensor` of shape `(batch_size, num_max_text_queries, output_dim`):
            The text embeddings obtained by applying the projection layer to the pooled output of [`OwlViTTextModel`].
        image_embeds (`torch.FloatTensor` of shape `(batch_size, patch_size, patch_size, output_dim`):
            Pooled output of [`OwlViTVisionModel`]. OWL-ViT represents images as a set of image patches and computes
            image embeddings for each patch.
        class_embeds (`torch.FloatTensor` of shape `(batch_size, num_patches, hidden_size)`):
            Class embeddings of all image patches. OWL-ViT represents images as a set of image patches where the total
            number of patches is (image_size / patch_size)**2.
        text_model_last_hidden_state (`torch.FloatTensor` of shape `(batch_size, sequence_length, hidden_size)`)):
            Last hidden states extracted from the [`OwlViTTextModel`].
        vision_model_last_hidden_state (`torch.FloatTensor` of shape `(batch_size, num_patches + 1, hidden_size)`)):
            Last hidden states extracted from the [`OwlViTVisionModel`]. OWL-ViT represents images as a set of image
            patches where the total number of patches is (image_size / patch_size)**2.
    """

    loss: Optional[torch.FloatTensor] = None
    loss_dict: Optional[Dict] = None
    logits: torch.FloatTensor = None
    pred_boxes: torch.FloatTensor = None
    text_embeds: torch.FloatTensor = None
    image_embeds: torch.FloatTensor = None
    class_embeds: torch.FloatTensor = None
    text_model_last_hidden_state: Optional[torch.FloatTensor] = None
    vision_model_last_hidden_state: Optional[torch.FloatTensor] = None

53:def _expand_mask(mask: torch.Tensor, dtype: torch.dtype, tgt_len: Optional[int] = None):
68:def contrastive_loss(logits: torch.Tensor) -> torch.Tensor:
73:def owlvit_loss(similarity: torch.Tensor) -> torch.Tensor:
80:class OwlViTOutput(ModelOutput):
110:    def to_tuple(self) -> Tuple[Any]:
118:class OwlViTObjectDetectionOutput(ModelOutput):
162:class OwlViTVisionEmbeddings(nn.Module):
163:    def __init__(self, config: OwlViTVisionConfig):
182:    def forward(self, pixel_values: torch.FloatTensor) -> torch.Tensor:
194:class OwlViTTextEmbeddings(nn.Module):
195:    def __init__(self, config: OwlViTTextConfig):
203:    def forward(
224:class OwlViTAttention(nn.Module):
227:    def __init__(self, config):
246:    def _shape(self, tensor: torch.Tensor, seq_len: int, bsz: int):
249:    def forward(
329:class OwlViTMLP(nn.Module):
330:    def __init__(self, config):
337:    def forward(self, hidden_states: torch.Tensor) -> torch.Tensor:
345:class OwlViTEncoderLayer(nn.Module):
346:    def __init__(self, config: OwlViTConfig):
354:    def forward(
395:class OwlViTPreTrainedModel(PreTrainedModel):
406:    def _init_weights(self, module):
448:    def _set_gradient_checkpointing(self, module, value=False):
453:OWLVIT_START_DOCSTRING = r"""
464:OWLVIT_TEXT_INPUTS_DOCSTRING = r"""
485:OWLVIT_VISION_INPUTS_DOCSTRING = r"""
499:OWLVIT_INPUTS_DOCSTRING = r"""
524:OWLVIT_OBJECT_DETECTION_INPUTS_DOCSTRING = r"""
540:class OwlViTEncoder(nn.Module):
549:    def __init__(self, config: OwlViTConfig):
554:    def forward(
600:                def create_custom_forward(module):
601:                    def custom_forward(*inputs):
635:class OwlViTTextTransformer(nn.Module):
636:    def __init__(self, config: OwlViTTextConfig):
644:    @add_start_docstrings_to_model_forward(OWLVIT_TEXT_INPUTS_DOCSTRING)
646:    def forward(
706:    def _build_causal_attention_mask(self, bsz, seq_len):
716:class OwlViTTextModel(OwlViTPreTrainedModel):
719:    def __init__(self, config: OwlViTTextConfig):
725:    def get_input_embeddings(self) -> nn.Module:
728:    def set_input_embeddings(self, value):
731:    @add_start_docstrings_to_model_forward(OWLVIT_TEXT_INPUTS_DOCSTRING)
733:    def forward(
768:class OwlViTVisionTransformer(nn.Module):
769:    def __init__(self, config: OwlViTVisionConfig):
778:    @add_start_docstrings_to_model_forward(OWLVIT_VISION_INPUTS_DOCSTRING)
780:    def forward(
822:class OwlViTVisionModel(OwlViTPreTrainedModel):
826:    def __init__(self, config: OwlViTVisionConfig):
832:    def get_input_embeddings(self) -> nn.Module:
835:    @add_start_docstrings_to_model_forward(OWLVIT_VISION_INPUTS_DOCSTRING)
837:    def forward(
872:@add_start_docstrings(OWLVIT_START_DOCSTRING)
873:class OwlViTModel(OwlViTPreTrainedModel):
876:    def __init__(self, config: OwlViTConfig):
908:    @add_start_docstrings_to_model_forward(OWLVIT_TEXT_INPUTS_DOCSTRING)
909:    def get_text_features(
953:    @add_start_docstrings_to_model_forward(OWLVIT_VISION_INPUTS_DOCSTRING)
954:    def get_image_features(
1000:    @add_start_docstrings_to_model_forward(OWLVIT_INPUTS_DOCSTRING)
1002:    def forward(
1096:class OwlViTBoxPredictionHead(nn.Module):
1097:    def __init__(self, config: OwlViTConfig):
1106:    def forward(self, image_features: torch.Tensor) -> torch.FloatTensor:
1115:class OwlViTClassPredictionHead(nn.Module):
1116:    def __init__(self, config: OwlViTConfig):
1127:    def forward(
1160:class OwlViTForObjectDetection(OwlViTPreTrainedModel):
1163:    def __init__(self, config: OwlViTConfig):
1173:    def normalize_grid_corner_coordinates(self, feature_map: torch.FloatTensor):
1194:    def compute_box_bias(self, feature_map: torch.FloatTensor) -> torch.FloatTensor:
1210:    def box_predictor(
1233:    def class_predictor(
1252:    def image_text_embedder(
1297:    @add_start_docstrings_to_model_forward(OWLVIT_OBJECT_DETECTION_INPUTS_DOCSTRING)
1299:    def forward(
class OwlViTEncoder(nn.Module):
    """
    Transformer encoder consisting of `config.num_hidden_layers` self attention layers. Each layer is a
    [`OwlViTEncoderLayer`].

    Args:
        config: OwlViTConfig
    """

    def __init__(self, config: OwlViTConfig):
        super().__init__()
        self.layers = nn.ModuleList([OwlViTEncoderLayer(config) for _ in range(config.num_hidden_layers)])
        self.gradient_checkpointing = False

    def forward(
        self,
        inputs_embeds,
        attention_mask: Optional[torch.Tensor] = None,
        causal_attention_mask: Optional[torch.Tensor] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_dict: Optional[bool] = None,
    ) -> Union[Tuple, BaseModelOutput]:
        r"""
        Args:
            inputs_embeds (`torch.FloatTensor` of shape `(batch_size, sequence_length, hidden_size)`).
            attention_mask (`torch.Tensor` of shape `(batch_size, sequence_length)`, *optional*):
                Mask to avoid performing attention on padding token indices. Mask values selected in `[0, 1]`:
                - 1 for tokens that are **not masked**,
                - 0 for tokens that are **masked**.
                [What are attention masks?](../glossary#attention-mask)
            causal_attention_mask (`torch.Tensor` of shape `(batch_size, sequence_length)`, *optional*):
                Causal mask for the text model. Mask values selected in `[0, 1]`:
                - 1 for tokens that are **not masked**,
                - 0 for tokens that are **masked**.
                [What are attention masks?](../glossary#attention-mask)
            output_attentions (`bool`, *optional*):
                Whether or not to return the attentions tensors of all attention layers. See `attentions` under
                returned tensors for more detail.
            output_hidden_states (`bool`, *optional*):
                Whether or not to return the hidden states of all layers. See `hidden_states` under returned tensors
                for more detail.
            return_dict (`bool`, *optional*):
                Whether or not to return a [`~utils.ModelOutput`] instead of a plain tuple.
        """
        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        encoder_states = () if output_hidden_states else None
        all_attentions = () if output_attentions else None

        hidden_states = inputs_embeds
        for encoder_layer in self.layers:
            if output_hidden_states:
                encoder_states = encoder_states + (hidden_states,)
            if self.gradient_checkpointing and self.training:

                def create_custom_forward(module):
                    def custom_forward(*inputs):
                        return module(*inputs, output_attentions)

                    return custom_forward

                layer_outputs = torch.utils.checkpoint.checkpoint(
                    create_custom_forward(encoder_layer),
                    hidden_states,
                    attention_mask,
                    causal_attention_mask,
                )
            else:
                layer_outputs = encoder_layer(
                    hidden_states,
                    attention_mask,
                    causal_attention_mask,
                    output_attentions=output_attentions,
                )

            hidden_states = layer_outputs[0]

            if output_attentions:
                all_attentions = all_attentions + (layer_outputs[1],)

        if output_hidden_states:
            encoder_states = encoder_states + (hidden_states,)

        if not return_dict:
            return tuple(v for v in [hidden_states, encoder_states, all_attentions] if v is not None)
        return BaseModelOutput(
            last_hidden_state=hidden_states, hidden_states=encoder_states, attentions=all_attentions
        )


class OwlViTTextTransformer(nn.Module):
    def __init__(self, config: OwlViTTextConfig):
        super().__init__()
        self.config = config
        embed_dim = config.hidden_size
        self.embeddings = OwlViTTextEmbeddings(config)
        self.encoder = OwlViTEncoder(config)
        self.final_layer_norm = nn.LayerNorm(embed_dim)

    @add_start_docstrings_to_model_forward(OWLVIT_TEXT_INPUTS_DOCSTRING)
    @replace_return_docstrings(output_type=BaseModelOutputWithPooling, config_class=OwlViTTextConfig)
    def forward(
        self,
        input_ids: torch.Tensor,
        attention_mask: Optional[torch.Tensor] = None,
        position_ids: Optional[torch.Tensor] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_dict: Optional[bool] = None,
    ) -> Union[Tuple, BaseModelOutputWithPooling]:
        r"""
        Returns:

        """
        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        input_shape = input_ids.size()
        input_ids = input_ids.view(-1, input_shape[-1])
        hidden_states = self.embeddings(input_ids=input_ids, position_ids=position_ids)

        num_samples, seq_len = input_shape  # num_samples = batch_size * num_max_text_queries
        # OWLVIT's text model uses causal mask, prepare it here.
        # https://github.com/openai/CLIP/blob/cfcffb90e69f37bf2ff1e988237a0fbe41f33c04/clip/model.py#L324
        causal_attention_mask = self._build_causal_attention_mask(num_samples, seq_len).to(hidden_states.device)
        # expand attention_mask
        if attention_mask is not None:
            # [num_samples, seq_len] -> [num_samples, 1, tgt_seq_len, src_seq_len]
            attention_mask = _expand_mask(attention_mask, hidden_states.dtype)

        encoder_outputs = self.encoder(
            inputs_embeds=hidden_states,
            attention_mask=attention_mask,
            causal_attention_mask=causal_attention_mask,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )

        last_hidden_state = encoder_outputs[0]
        last_hidden_state = self.final_layer_norm(last_hidden_state)

        # take features from the end of tokens embedding (end of token is the highest number in each sequence)

~~~

#### 8. bash

~~~
cd /testbed && sed -n 17,60p tests/models/owlvit/test_modeling_owlvit.py; sed -n 520,660p tests/models/owlvit/test_modeling_owlvit.py; cat src/transformers/pipelines/zero_shot_object_detection.py | sed -n 90,260p; sed -n 330,420p src/transformers/models/owlvit/configuration_owlvit.py; grep -rn "def center_to_corners\|def box_iou\|def generalized_box_iou\|def box_area" src | head -20; grep -n -i owlvit utils/check_repo.py utils/documentation_tests.txt src/transformers/__init__.py docs/source/en/index.mdx; python -c 'import transformers; print(transformers.__file__)'
~~~

**Result 6**

~~~
exit code 0, 2.1s

    def __init__(self, config: OwlViTConfig):
        super().__init__(config)

        if not isinstance(config.text_config, OwlViTTextConfig):
            raise ValueError(
                "config.text_config is expected to be of type OwlViTTextConfig but is of type"
                f" {type(config.text_config)}."
            )

        if not isinstance(config.vision_config, OwlViTVisionConfig):
            raise ValueError(
                "config.vision_config is expected to be of type OwlViTVisionConfig but is of type"
                f" {type(config.vision_config)}."
            )

        text_config = config.text_config
        vision_config = config.vision_config

        self.projection_dim = config.projection_dim
        self.text_embed_dim = text_config.hidden_size
        self.vision_embed_dim = vision_config.hidden_size

        self.text_model = OwlViTTextTransformer(text_config)
        self.vision_model = OwlViTVisionTransformer(vision_config)

        self.visual_projection = nn.Linear(self.vision_embed_dim, self.projection_dim, bias=False)
        self.text_projection = nn.Linear(self.text_embed_dim, self.projection_dim, bias=False)
        self.logit_scale = nn.Parameter(torch.ones([]) * config.logit_scale_init_value)

        # Initialize weights and apply final processing
        self.post_init()

    @add_start_docstrings_to_model_forward(OWLVIT_TEXT_INPUTS_DOCSTRING)
    def get_text_features(
        self,
        input_ids: Optional[torch.Tensor] = None,
        attention_mask: Optional[torch.Tensor] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_dict: Optional[bool] = None,
    ) -> torch.FloatTensor:
        r"""
        Returns:
            text_features (`torch.FloatTensor` of shape `(batch_size, output_dim`): The text embeddings obtained by
            applying the projection layer to the pooled output of [`OwlViTTextModel`].

        Examples:
        ```python
        >>> from transformers import OwlViTProcessor, OwlViTModel

        >>> model = OwlViTModel.from_pretrained("google/owlvit-base-patch32")
        >>> processor = OwlViTProcessor.from_pretrained("google/owlvit-base-patch32")
        >>> inputs = processor(
        ...     text=[["a photo of a cat", "a photo of a dog"], ["photo of a astranaut"]], return_tensors="pt"
        ... )
        >>> text_features = model.get_text_features(**inputs)
        ```"""
        # Use OWL-ViT model's config for some fields (if specified) instead of those of vision & text components.
        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        # Get embeddings for all text queries in all batch samples
        text_output = self.text_model(
            input_ids=input_ids,
            attention_mask=attention_mask,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )

        pooled_output = text_output[1]
        text_features = self.text_projection(pooled_output)
        return text_features

    @add_start_docstrings_to_model_forward(OWLVIT_VISION_INPUTS_DOCSTRING)
    def get_image_features(
        self,
        pixel_values: Optional[torch.FloatTensor] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_dict: Optional[bool] = None,
    ) -> torch.FloatTensor:
        r"""
        Returns:
            image_features (`torch.FloatTensor` of shape `(batch_size, output_dim`): The image embeddings obtained by
            applying the projection layer to the pooled output of [`OwlViTVisionModel`].

        Examples:
        ```python
        >>> from PIL import Image
        >>> import requests
        >>> from transformers import OwlViTProcessor, OwlViTModel

        >>> model = OwlViTModel.from_pretrained("google/owlvit-base-patch32")
        >>> processor = OwlViTProcessor.from_pretrained("google/owlvit-base-patch32")
        >>> url = "http://images.cocodataset.org/val2017/000000039769.jpg"
        >>> image = Image.open(requests.get(url, stream=True).raw)
        >>> inputs = processor(images=image, return_tensors="pt")
        >>> image_features = model.get_image_features(**inputs)
        ```"""
        # Use OWL-ViT model's config for some fields (if specified) instead of those of vision & text components.
        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        vision_outputs = self.vision_model(
            pixel_values=pixel_values,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )

        pooled_output = vision_outputs[1]  # pooled_output

        # Return projected output
        image_features = self.visual_projection(pooled_output)

        return image_features

    @add_start_docstrings_to_model_forward(OWLVIT_INPUTS_DOCSTRING)
    @replace_return_docstrings(output_type=OwlViTOutput, config_class=OwlViTConfig)
    def forward(
        self,
        input_ids: Optional[torch.LongTensor] = None,
        pixel_values: Optional[torch.FloatTensor] = None,
        attention_mask: Optional[torch.Tensor] = None,
        return_loss: Optional[bool] = None,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_base_image_embeds: Optional[bool] = None,
        return_dict: Optional[bool] = None,
    ) -> Union[Tuple, OwlViTOutput]:
        r"""
        Returns:

        Examples:
        ```python
        >>> from PIL import Image
        >>> import requests
        >>> from transformers import OwlViTProcessor, OwlViTModel

        >>> model = OwlViTModel.from_pretrained("google/owlvit-base-patch32")
        >>> processor = OwlViTProcessor.from_pretrained("google/owlvit-base-patch32")
        >>> url = "http://images.cocodataset.org/val2017/000000039769.jpg"
        >>> image = Image.open(requests.get(url, stream=True).raw)
        >>> inputs = processor(text=[["a photo of a cat", "a photo of a dog"]], images=image, return_tensors="pt")
        >>> outputs = model(**inputs)
        >>> logits_per_image = outputs.logits_per_image  # this is the image-text similarity score
        >>> probs = logits_per_image.softmax(dim=1)  # we can take the softmax to get the label probabilities
        ```"""
        # Use OWL-ViT model's config for some fields (if specified) instead of those of vision & text components.
        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        vision_outputs = self.vision_model(
            pixel_values=pixel_values,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )

        # Get embeddings for all text queries in all batch samples
        text_outputs = self.text_model(
            input_ids=input_ids,
            attention_mask=attention_mask,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )

        text_embeds = text_outputs[1]
        text_embeds = self.text_projection(text_embeds)
        image_embeds = vision_outputs[1]
        image_embeds = self.visual_projection(image_embeds)

        # normalized features
        image_embeds = image_embeds / torch.linalg.norm(image_embeds, ord=2, dim=-1, keepdim=True)
        text_embeds = text_embeds / torch.linalg.norm(text_embeds, ord=2, dim=-1, keepdim=True)

        # cosine similarity as logits
        logit_scale = self.logit_scale.exp()
        logits_per_text = torch.matmul(text_embeds, image_embeds.t()) * logit_scale
        logits_per_image = logits_per_text.t()

        loss = None
        if return_loss:
            loss = owlvit_loss(logits_per_text)

        if return_base_image_embeds:
            warnings.warn(
                "`return_base_image_embeds` is deprecated and will be removed in v4.27 of Transformers, one can "
                " obtain the base (unprojected) image embeddings from outputs.vision_model_output.",
                FutureWarning,
            )
            last_hidden_state = vision_outputs[0]
            image_embeds = self.vision_model.post_layernorm(last_hidden_state)

        if not return_dict:
            output = (logits_per_image, logits_per_text, text_embeds, image_embeds, text_outputs, vision_outputs)
            return ((loss,) + output) if loss is not None else output

        return OwlViTOutput(
            loss=loss,
            logits_per_image=logits_per_image,
            logits_per_text=logits_per_text,
            text_embeds=text_embeds,
            image_embeds=image_embeds,
            text_model_output=text_outputs,
            vision_model_output=vision_outputs,
        )


class OwlViTBoxPredictionHead(nn.Module):
    def __init__(self, config: OwlViTConfig):
        super().__init__()

        width = config.vision_config.hidden_size
        self.dense0 = nn.Linear(width, width)
        self.dense1 = nn.Linear(width, width)
        self.gelu = nn.GELU()
        self.dense2 = nn.Linear(width, 4)

    def forward(self, image_features: torch.Tensor) -> torch.FloatTensor:
        output = self.dense0(image_features)
        output = self.gelu(output)
        output = self.dense1(output)
        output = self.gelu(output)
        output = self.dense2(output)
        return output


class OwlViTClassPredictionHead(nn.Module):
    def __init__(self, config: OwlViTConfig):
        super().__init__()

        out_dim = config.text_config.hidden_size
        query_dim = config.vision_config.hidden_size

        self.dense0 = nn.Linear(query_dim, out_dim)
        self.logit_shift = nn.Linear(query_dim, 1)
        self.logit_scale = nn.Linear(query_dim, 1)
        self.elu = nn.ELU()

    def forward(
        self,
        image_embeds: torch.FloatTensor,
        query_embeds: torch.FloatTensor,
        query_mask: torch.Tensor,
    ) -> Tuple[torch.FloatTensor]:

        image_class_embeds = self.dense0(image_embeds)

        # Normalize image and text features
        image_class_embeds /= torch.linalg.norm(image_class_embeds, dim=-1, keepdim=True) + 1e-6
        query_embeds /= torch.linalg.norm(query_embeds, dim=-1, keepdim=True) + 1e-6

        # Get class predictions
        pred_logits = torch.einsum("...pd,...qd->...pq", image_class_embeds, query_embeds)

        # Apply a learnable shift and scale to logits
        logit_shift = self.logit_shift(image_embeds)
        logit_scale = self.logit_scale(image_embeds)
        logit_scale = self.elu(logit_scale) + 1
        pred_logits = (pred_logits + logit_shift) * logit_scale

        if query_mask is not None:
            if query_mask.ndim > 1:
                query_mask = torch.unsqueeze(query_mask, dim=-2)

            pred_logits = pred_logits.to(torch.float64)
            pred_logits = torch.where(query_mask == 0, -1e6, pred_logits)
            pred_logits = pred_logits.to(torch.float32)

        return (pred_logits, image_class_embeds)


class OwlViTForObjectDetection(OwlViTPreTrainedModel):
    config_class = OwlViTConfig

    def __init__(self, config: OwlViTConfig):
        super().__init__(config)

        self.owlvit = OwlViTModel(config)
        self.class_head = OwlViTClassPredictionHead(config)
        self.box_head = OwlViTBoxPredictionHead(config)

        self.layer_norm = nn.LayerNorm(config.vision_config.hidden_size)
        self.sigmoid = nn.Sigmoid()

    def normalize_grid_corner_coordinates(self, feature_map: torch.FloatTensor):
        # Computes normalized xy corner coordinates from feature_map.
        if not feature_map.ndim == 4:
            raise ValueError("Expected input shape is [batch_size, num_patches, num_patches, hidden_dim]")

        device = feature_map.device
        num_patches = feature_map.shape[1]

        box_coordinates = np.stack(
            np.meshgrid(np.arange(1, num_patches + 1), np.arange(1, num_patches + 1)), axis=-1
        ).astype(np.float32)
        box_coordinates /= np.array([num_patches, num_patches], np.float32)

        # Flatten (h, w, 2) -> (h*w, 2)
        box_coordinates = box_coordinates.reshape(
            box_coordinates.shape[0] * box_coordinates.shape[1], box_coordinates.shape[2]
        )
        box_coordinates = torch.from_numpy(box_coordinates).to(device)

        return box_coordinates

    def compute_box_bias(self, feature_map: torch.FloatTensor) -> torch.FloatTensor:
        # The box center is biased to its position on the feature grid
        box_coordinates = self.normalize_grid_corner_coordinates(feature_map)
        box_coordinates = torch.clip(box_coordinates, 0.0, 1.0)

        # Unnormalize xy
        box_coord_bias = torch.log(box_coordinates + 1e-4) - torch.log1p(-box_coordinates + 1e-4)

        # The box size is biased to the patch size
        box_size = torch.full_like(box_coord_bias, 1.0 / feature_map.shape[-2])
        box_size_bias = torch.log(box_size + 1e-4) - torch.log1p(-box_size + 1e-4)

        # Compute box bias
        box_bias = torch.cat([box_coord_bias, box_size_bias], dim=-1)
        return box_bias

    def box_predictor(
        self,
        image_feats: torch.FloatTensor,
        feature_map: torch.FloatTensor,
    ) -> torch.FloatTensor:
        """

~~~

**Result 7**

~~~
exit code 0, 1.0s

        self.assertEqual(processor.tokenizer.get_vocab(), tokenizer_add_kwargs.get_vocab())
        self.assertIsInstance(processor.tokenizer, CLIPTokenizerFast)

        self.assertEqual(processor.feature_extractor.to_json_string(), feature_extractor_add_kwargs.to_json_string())
        self.assertIsInstance(processor.feature_extractor, OwlViTFeatureExtractor)

    def test_feature_extractor(self):
        feature_extractor = self.get_feature_extractor()
        tokenizer = self.get_tokenizer()

        processor = OwlViTProcessor(tokenizer=tokenizer, feature_extractor=feature_extractor)

        image_input = self.prepare_image_inputs()

        input_feat_extract = feature_extractor(image_input, return_tensors="np")
        input_processor = processor(images=image_input, return_tensors="np")

        for key in input_feat_extract.keys():
            self.assertAlmostEqual(input_feat_extract[key].sum(), input_processor[key].sum(), delta=1e-2)

    def test_tokenizer(self):
        feature_extractor = self.get_feature_extractor()
        tokenizer = self.get_tokenizer()

        processor = OwlViTProcessor(tokenizer=tokenizer, feature_extractor=feature_extractor)

        input_str = "lower newer"

        encoded_processor = processor(text=input_str, return_tensors="np")

        encoded_tok = tokenizer(input_str, return_tensors="np")

        for key in encoded_tok.keys():
            self.assertListEqual(encoded_tok[key][0].tolist(), encoded_processor[key][0].tolist())

    def test_processor(self):
        feature_extractor = self.get_feature_extractor()
        tokenizer = self.get_tokenizer()

        processor = OwlViTProcessor(tokenizer=tokenizer, feature_extractor=feature_extractor)

        input_str = "lower newer"
        image_input = self.prepare_image_inputs()

        inputs = processor(text=input_str, images=image_input)

        self.assertListEqual(list(inputs.keys()), ["input_ids", "attention_mask", "pixel_values"])

        # test if it raises when no input is passed
        with pytest.raises(ValueError):
            processor()

    def test_processor_with_text_list(self):
        model_name = "google/owlvit-base-patch32"
        processor = OwlViTProcessor.from_pretrained(model_name)

        input_text = ["cat", "nasa badge"]
        inputs = processor(text=input_text)

        seq_length = 16
        self.assertListEqual(list(inputs.keys()), ["input_ids", "attention_mask"])
        self.assertEqual(inputs["input_ids"].shape, (2, seq_length))

        # test if it raises when no input is passed
        with pytest.raises(ValueError):
            processor()

    def test_processor_with_nested_text_list(self):
        model_name = "google/owlvit-base-patch32"
        processor = OwlViTProcessor.from_pretrained(model_name)

        input_texts = [["cat", "nasa badge"], ["person"]]
        inputs = processor(text=input_texts)

        seq_length = 16
        batch_size = len(input_texts)
        num_max_text_queries = max([len(texts) for texts in input_texts])

        self.assertListEqual(list(inputs.keys()), ["input_ids", "attention_mask"])
        self.assertEqual(inputs["input_ids"].shape, (batch_size * num_max_text_queries, seq_length))

        # test if it raises when no input is passed
        with pytest.raises(ValueError):
            processor()

    def test_processor_case(self):
        model_name = "google/owlvit-base-patch32"
        processor = OwlViTProcessor.from_pretrained(model_name)

        input_texts = ["cat", "nasa badge"]
        inputs = processor(text=input_texts)

        seq_length = 16
        input_ids = inputs["input_ids"]
        predicted_ids = [
            [49406, 2368, 49407, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
            [49406, 6841, 11301, 49407, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
        ]

        self.assertListEqual(list(inputs.keys()), ["input_ids", "attention_mask"])
        self.assertEqual(inputs["input_ids"].shape, (2, seq_length))
        self.assertListEqual(list(input_ids[0]), predicted_ids[0])
        self.assertListEqual(list(input_ids[1]), predicted_ids[1])

    def test_tokenizer_decode(self):
        feature_extractor = self.get_feature_extractor()
        tokenizer = self.get_tokenizer()

        processor = OwlViTProcessor(tokenizer=tokenizer, feature_extractor=feature_extractor)

        predicted_ids = [[1, 4, 5, 8, 1, 0, 8], [3, 4, 3, 1, 1, 8, 9]]

        decoded_processor = processor.batch_decode(predicted_ids)
        decoded_tok = tokenizer.batch_decode(predicted_ids)

        self.assertListEqual(decoded_tok, decoded_processor)

    def test_model_input_names(self):
        feature_extractor = self.get_feature_extractor()
        tokenizer = self.get_tokenizer()

        processor = OwlViTProcessor(tokenizer=tokenizer, feature_extractor=feature_extractor)

        input_str = "lower newer"
        image_input = self.prepare_image_inputs()

        inputs = processor(text=input_str, images=image_input)

        self.assertListEqual(list(inputs.keys()), processor.model_input_names)
-----


import unittest

import numpy as np

from transformers.testing_utils import require_torch, require_vision
from transformers.utils import is_torch_available, is_vision_available

from ...test_feature_extraction_common import FeatureExtractionSavingTestMixin, prepare_image_inputs


if is_torch_available():
    import torch

if is_vision_available():
    from PIL import Image

    from transformers import OwlViTFeatureExtractor


class OwlViTFeatureExtractionTester(unittest.TestCase):
    def __init__(
        self,
        parent,
        batch_size=7,
        num_channels=3,
        image_size=18,
        min_resolution=30,
        max_resolution=400,
        do_resize=True,
        size=20,
        do_center_crop=True,
        crop_size=18,
        do_normalize=True,
        image_mean=[0.48145466, 0.4578275, 0.40821073],
        image_std=[0.26862954, 0.26130258, 0.27577711],
        do_convert_rgb=True,
    ):
        self.parent = parent
        self.batch_size = batch_size
        self.num_channels = num_channels
        self.image_size = image_size
        self.min_resolution = min_resolution
        self.max_resolution = max_resolution
        self.do_resize = do_resize
        self.size = size
        self.do_center_crop = do_center_crop
        self.crop_size = crop_size
        self.do_normalize = do_normalize
        self.image_mean = image_mean
        self.image_std = image_std
        self.do_convert_rgb = do_convert_rgb

    def prepare_feat_extract_dict(self):
        return {
            "do_resize": self.do_resize,
            "size": self.size,
            "do_center_crop": self.do_center_crop,
            "crop_size": self.crop_size,
            "do_normalize": self.do_normalize,
            "image_mean": self.image_mean,
            "image_std": self.image_std,
            "do_convert_rgb": self.do_convert_rgb,
        }


@require_torch
@require_vision
class OwlViTFeatureExtractionTest(FeatureExtractionSavingTestMixin, unittest.TestCase):

    feature_extraction_class = OwlViTFeatureExtractor if is_vision_available() else None

    def setUp(self):
        self.feature_extract_tester = OwlViTFeatureExtractionTester(self)

    @property
    def feat_extract_dict(self):
        return self.feature_extract_tester.prepare_feat_extract_dict()

    def test_feat_extract_properties(self):
        feature_extractor = self.feature_extraction_class(**self.feat_extract_dict)
        self.assertTrue(hasattr(feature_extractor, "do_resize"))
        self.assertTrue(hasattr(feature_extractor, "size"))
        self.assertTrue(hasattr(feature_extractor, "do_center_crop"))
        self.assertTrue(hasattr(feature_extractor, "center_crop"))
        self.assertTrue(hasattr(feature_extractor, "do_normalize"))
        self.assertTrue(hasattr(feature_extractor, "image_mean"))
        self.assertTrue(hasattr(feature_extractor, "image_std"))
        self.assertTrue(hasattr(feature_extractor, "do_convert_rgb"))

    def test_call_pil(self):
        # Initialize feature_extractor
        feature_extractor = self.feature_extraction_class(**self.feat_extract_dict)
        # create random PIL images
        image_inputs = prepare_image_inputs(self.feature_extract_tester, equal_resolution=False)

        for image in image_inputs:
            self.assertIsInstance(image, Image.Image)

        # Test not batched input
        encoded_images = feature_extractor(image_inputs[0], return_tensors="pt").pixel_values
        self.assertEqual(
            encoded_images.shape,
            (
                1,
                self.feature_extract_tester.num_channels,
                self.feature_extract_tester.crop_size,
                self.feature_extract_tester.crop_size,
            ),
        )

        # Test batched
        encoded_images = feature_extractor(image_inputs, return_tensors="pt").pixel_values
        self.assertEqual(
            encoded_images.shape,
            (
                self.feature_extract_tester.batch_size,
                self.feature_extract_tester.num_channels,
                self.feature_extract_tester.crop_size,
                self.feature_extract_tester.crop_size,
            ),
        )

    def test_call_numpy(self):
        # Initialize feature_extractor
        feature_extractor = self.feature_extraction_class(**self.feat_extract_dict)
        # create random numpy tensors
        image_inputs = prepare_image_inputs(self.feature_extract_tester, equal_resolution=False, numpify=True)
        for image in image_inputs:
            self.assertIsInstance(image, np.ndarray)

        # Test not batched input
        encoded_images = feature_extractor(image_inputs[0], return_tensors="pt").pixel_values
        self.assertEqual(
            encoded_images.shape,
            (
                1,
                self.feature_extract_tester.num_channels,
                self.feature_extract_tester.crop_size,
                self.feature_extract_tester.crop_size,
            ),
        )

        # Test batched
        encoded_images = feature_extractor(image_inputs, return_tensors="pt").pixel_values
        self.assertEqual(
            encoded_images.shape,
            (
                self.feature_extract_tester.batch_size,
                self.feature_extract_tester.num_channels,
                self.feature_extract_tester.crop_size,
                self.feature_extract_tester.crop_size,
            ),
        )

    def test_call_pytorch(self):
        # Initialize feature_extractor
        feature_extractor = self.feature_extraction_class(**self.feat_extract_dict)
        # create random PyTorch tensors
        image_inputs = prepare_image_inputs(self.feature_extract_tester, equal_resolution=False, torchify=True)
        for image in image_inputs:
            self.assertIsInstance(image, torch.Tensor)

        # Test not batched input
        encoded_images = feature_extractor(image_inputs[0], return_tensors="pt").pixel_values
        self.assertEqual(
            encoded_images.shape,
            (
                1,
                self.feature_extract_tester.num_channels,
                self.feature_extract_tester.crop_size,
                self.feature_extract_tester.crop_size,
            ),
        )

        # Test batched
        encoded_images = feature_extractor(image_inputs, return_tensors="pt").pixel_values
        self.assertEqual(
            encoded_images.shape,
            (
                self.feature_extract_tester.batch_size,
                self.feature_extract_tester.num_channels,
                self.feature_extract_tester.crop_size,
                self.feature_extract_tester.crop_size,
            ),
        )

~~~

**Result 8**

~~~
exit code 0, 7.0s

import inspect
import os
import tempfile
import unittest
from typing import Dict, List, Tuple

import numpy as np

import requests
from transformers import OwlViTConfig, OwlViTTextConfig, OwlViTVisionConfig
from transformers.testing_utils import require_torch, require_vision, slow, torch_device
from transformers.utils import is_torch_available, is_vision_available

from ...test_configuration_common import ConfigTester
from ...test_modeling_common import (
    ModelTesterMixin,
    _config_zero_init,
    floats_tensor,
    ids_tensor,
    random_attention_mask,
)


if is_torch_available():
    import torch
    from torch import nn

    from transformers import OwlViTForObjectDetection, OwlViTModel, OwlViTTextModel, OwlViTVisionModel
    from transformers.models.owlvit.modeling_owlvit import OWLVIT_PRETRAINED_MODEL_ARCHIVE_LIST


if is_vision_available():
    from PIL import Image

    from transformers import OwlViTProcessor


class OwlViTVisionModelTester:
    def __init__(
        self,
        parent,
        batch_size=12,
        image_size=32,
            self.assertIsNotNone(model)


class OwlViTForObjectDetectionTester:
    def __init__(self, parent, is_training=True):
        self.parent = parent
        self.text_model_tester = OwlViTTextModelTester(parent)
        self.vision_model_tester = OwlViTVisionModelTester(parent)
        self.is_training = is_training
        self.text_config = self.text_model_tester.get_config().to_dict()
        self.vision_config = self.vision_model_tester.get_config().to_dict()

    def prepare_config_and_inputs(self):
        text_config, input_ids, attention_mask = self.text_model_tester.prepare_config_and_inputs()
        vision_config, pixel_values = self.vision_model_tester.prepare_config_and_inputs()
        config = self.get_config()
        return config, pixel_values, input_ids, attention_mask

    def get_config(self):
        return OwlViTConfig.from_text_vision_configs(self.text_config, self.vision_config, projection_dim=64)

    def create_and_check_model(self, config, pixel_values, input_ids, attention_mask):
        model = OwlViTForObjectDetection(config).to(torch_device).eval()
        with torch.no_grad():
            result = model(
                pixel_values=pixel_values,
                input_ids=input_ids,
                attention_mask=attention_mask,
                return_dict=True,
            )

        pred_boxes_size = (
            self.vision_model_tester.batch_size,
            (self.vision_model_tester.image_size // self.vision_model_tester.patch_size) ** 2,
            4,
        )
        pred_logits_size = (
            self.vision_model_tester.batch_size,
            (self.vision_model_tester.image_size // self.vision_model_tester.patch_size) ** 2,
            4,
        )
        pred_class_embeds_size = (
            self.vision_model_tester.batch_size,
            (self.vision_model_tester.image_size // self.vision_model_tester.patch_size) ** 2,
            self.text_model_tester.hidden_size,
        )
        self.parent.assertEqual(result.pred_boxes.shape, pred_boxes_size)
        self.parent.assertEqual(result.logits.shape, pred_logits_size)
        self.parent.assertEqual(result.class_embeds.shape, pred_class_embeds_size)

    def prepare_config_and_inputs_for_common(self):
        config_and_inputs = self.prepare_config_and_inputs()
        config, pixel_values, input_ids, attention_mask = config_and_inputs
        inputs_dict = {
            "pixel_values": pixel_values,
            "input_ids": input_ids,
            "attention_mask": attention_mask,
        }
        return config, inputs_dict


@require_torch
class OwlViTForObjectDetectionTest(ModelTesterMixin, unittest.TestCase):
    all_model_classes = (OwlViTForObjectDetection,) if is_torch_available() else ()
    fx_compatible = False
    test_head_masking = False
    test_pruning = False
    test_resize_embeddings = False
    test_attention_outputs = False

    def setUp(self):
        self.model_tester = OwlViTForObjectDetectionTester(self)

    def test_model(self):
        config_and_inputs = self.model_tester.prepare_config_and_inputs()
        self.model_tester.create_and_check_model(*config_and_inputs)

    @unittest.skip(reason="Hidden_states is tested in individual model tests")
    def test_hidden_states_output(self):
        pass

    @unittest.skip(reason="Inputs_embeds is tested in individual model tests")
    def test_inputs_embeds(self):
        pass

    @unittest.skip(reason="Retain_grad is tested in individual model tests")
    def test_retain_grad_hidden_states_attentions(self):
        pass

    @unittest.skip(reason="OwlViTModel does not have input/output embeddings")
    def test_model_common_attributes(self):
        pass

    @unittest.skip(reason="Test_initialization is tested in individual model tests")
    def test_initialization(self):
        pass

    @unittest.skip(reason="Test_forward_signature is tested in individual model tests")
    def test_forward_signature(self):
        pass

    @unittest.skip(reason="Test_save_load_fast_init_from_base is tested in individual model tests")
    def test_save_load_fast_init_from_base(self):
        pass

    @unittest.skip(reason="OWL-ViT does not support training yet")
    def test_training(self):
        pass

    @unittest.skip(reason="OWL-ViT does not support training yet")
    def test_training_gradient_checkpointing(self):
        pass

    def _create_and_check_torchscript(self, config, inputs_dict):
        if not self.test_torchscript:
            return

        configs_no_init = _config_zero_init(config)  # To be sure we have no Nan
        configs_no_init.torchscript = True
        configs_no_init.return_dict = False
        for model_class in self.all_model_classes:
            model = model_class(config=configs_no_init).to(torch_device)
            model.eval()

            try:
                input_ids = inputs_dict["input_ids"]
                pixel_values
...[6272 characters omitted]...
a NumPy array/PyTorch tensor, each image should be of shape (C, H, W), where C is a
                number of channels, H and W are image height and width.
            return_tensors (`str` or [`~utils.TensorType`], *optional*):
                If set, will return tensors of a particular framework. Acceptable values are:
                - `'tf'`: Return TensorFlow `tf.constant` objects.
                - `'pt'`: Return PyTorch `torch.Tensor` objects.
                - `'np'`: Return NumPy `np.ndarray` objects.
                - `'jax'`: Return JAX `jnp.ndarray` objects.
        Returns:
            [`BatchEncoding`]: A [`BatchEncoding`] with the following fields:
            - **input_ids** -- List of token ids to be fed to a model. Returned when `text` is not `None`.
            - **attention_mask** -- List of indices specifying which tokens should be attended to by the model (when
              `return_attention_mask=True` or if *"attention_mask"* is in `self.model_input_names` and if `text` is not
              `None`).
            - **pixel_values** -- Pixel values to be fed to a model. Returned when `images` is not `None`.
        """

        if text is None and images is None:
            raise ValueError("You have to specify at least one text or image. Both cannot be none.")

        if text is not None:
            if isinstance(text, str) or (isinstance(text, List) and not isinstance(text[0], List)):
                encodings = [self.tokenizer(text, padding=padding, return_tensors=return_tensors, **kwargs)]

            elif isinstance(text, List) and isinstance(text[0], List):
                encodings = []

                # Maximum number of queries across batch
                max_num_queries = max([len(t) for t in text])

                # Pad all batch samples to max number of text queries
                for t in text:
                    if len(t) != max_num_queries:
                        t = t + [" "] * (max_num_queries - len(t))

                    encoding = self.tokenizer(t, padding=padding, return_tensors=return_tensors, **kwargs)
                    encodings.append(encoding)
            else:
                raise TypeError("Input text should be a string, a list of strings or a nested list of strings")

            if return_tensors == "np":
                input_ids = np.concatenate([encoding["input_ids"] for encoding in encodings], axis=0)
                attention_mask = np.concatenate([encoding["attention_mask"] for encoding in encodings], axis=0)

            elif return_tensors == "pt" and is_torch_available():
                import torch

                input_ids = torch.cat([encoding["input_ids"] for encoding in encodings], dim=0)
                attention_mask = torch.cat([encoding["attention_mask"] for encoding in encodings], dim=0)

            elif return_tensors == "tf" and is_tf_available():
                import tensorflow as tf

                input_ids = tf.stack([encoding["input_ids"] for encoding in encodings], axis=0)
                attention_mask = tf.stack([encoding["attention_mask"] for encoding in encodings], axis=0)
        """
        config_dict = {}
        config_dict["text_config"] = text_config
        config_dict["vision_config"] = vision_config

        return cls.from_dict(config_dict, **kwargs)

    def to_dict(self):
        """
        Serializes this instance to a Python dictionary. Override the default [`~PretrainedConfig.to_dict`].

        Returns:
            `Dict[str, any]`: Dictionary of all the attributes that make up this configuration instance,
        """
        output = copy.deepcopy(self.__dict__)
        output["text_config"] = self.text_config.to_dict()
        output["vision_config"] = self.vision_config.to_dict()
        output["model_type"] = self.__class__.model_type
        return output


class OwlViTOnnxConfig(OnnxConfig):
    @property
    def inputs(self) -> Mapping[str, Mapping[int, str]]:
        return OrderedDict(
            [
                ("input_ids", {0: "batch", 1: "sequence"}),
                ("pixel_values", {0: "batch", 1: "num_channels", 2: "height", 3: "width"}),
                ("attention_mask", {0: "batch", 1: "sequence"}),
            ]
        )

    @property
    def outputs(self) -> Mapping[str, Mapping[int, str]]:
        return OrderedDict(
            [
                ("logits_per_image", {0: "batch"}),
                ("logits_per_text", {0: "batch"}),
                ("text_embeds", {0: "batch"}),
                ("image_embeds", {0: "batch"}),
            ]
        )

    @property
    def atol_for_validation(self) -> float:
        return 1e-4

    def generate_dummy_inputs(
        self,
        processor: "ProcessorMixin",
        batch_size: int = -1,
        seq_length: int = -1,
        framework: Optional["TensorType"] = None,
    ) -> Mapping[str, Any]:

        text_input_dict = super().generate_dummy_inputs(
            processor.tokenizer, batch_size=batch_size, seq_length=seq_length, framework=framework
        )
        image_input_dict = super().generate_dummy_inputs(
            processor.feature_extractor, batch_size=batch_size, framework=framework
        )
        return {**text_input_dict, **image_input_dict}

    @property
    def default_onnx_opset(self) -> int:
        return 14
src/transformers/models/detr/feature_extraction_detr.py:42:def center_to_corners_format(x):
src/transformers/models/detr/modeling_detr.py:2230:def box_area(boxes: Tensor) -> Tensor:
src/transformers/models/detr/modeling_detr.py:2247:def box_iou(boxes1, boxes2):
src/transformers/models/detr/modeling_detr.py:2263:def generalized_box_iou(boxes1, boxes2):
src/transformers/models/detr/modeling_detr.py:2288:def center_to_corners_format(x):
src/transformers/models/owlvit/feature_extraction_owlvit.py:35:def center_to_corners_format(x):
src/transformers/models/yolos/modeling_yolos.py:1228:def box_area(boxes: Tensor) -> Tensor:
src/transformers/models/yolos/modeling_yolos.py:1245:def box_iou(boxes1, boxes2):
src/transformers/models/yolos/modeling_yolos.py:1262:def generalized_box_iou(boxes1, boxes2):
src/transformers/models/yolos/feature_extraction_yolos.py:40:def center_to_corners_format(x):
src/transformers/models/table_transformer/modeling_table_transformer.py:1826:def box_area(boxes: Tensor) -> Tensor:
src/transformers/models/table_transformer/modeling_table_transformer.py:1843:def box_iou(boxes1, boxes2):
src/transformers/models/table_transformer/modeling_table_transformer.py:1860:def generalized_box_iou(boxes1, boxes2):
src/transformers/models/table_transformer/modeling_table_transformer.py:1935:def center_to_corners_format(x):
src/transformers/models/conditional_detr/modeling_conditional_detr.py:2541:def box_area(boxes: Tensor) -> Tensor:
src/transformers/models/conditional_detr/modeling_conditional_detr.py:2558:def box_iou(boxes1, boxes2):
src/transformers/models/conditional_detr/modeling_conditional_detr.py:2575:def generalized_box_iou(boxes1, boxes2):
src/transformers/models/conditional_detr/modeling_conditional_detr.py:2600:def center_to_corners_format(x):
src/transformers/models/conditional_detr/feature_extraction_conditional_detr.py:40:def center_to_corners_format(x):
src/transformers/models/deformable_detr/feature_extraction_deformable_detr.py:40:def center_to_corners_format(x):
utils/check_repo.py:204:    "OwlViTTextModel",
utils/check_repo.py:205:    "OwlViTVisionModel",
utils/check_repo.py:206:    "OwlViTForObjectDetection",
utils/documentation_tests.txt:118:src/transformers/models/owlvit/modeling_owlvit.py
src/transformers/__init__.py:314:    "models.owlvit": [
src/transformers/__init__.py:315:        "OWLVIT_PRETRAINED_CONFIG_ARCHIVE_MAP",
src/transformers/__init__.py:316:        "OwlViTConfig",
src/transformers/__init__.py:317:        "OwlViTProcessor",
src/transformers/__init__.py:318:        "OwlViTTextConfig",
src/transformers/__init__.py:319:        "OwlViTVisionConfig",
src/transformers/__init__.py:731:    _import_structure["models.owlvit"].append("OwlViTFeatureExtractor")
src/transformers/__init__.py:1737:    _import_structure["models.owlvit"].extend(
src/transformers/__init__.py:1739:            "OWLVIT_PRETRAINED_MODEL_ARCHIVE_LIST",
src/transformers/__init__.py:1740:            "OwlViTModel",
src/transformers/__init__.py:1741:            "OwlViTPreTrainedModel",
src/transformers/__init__.py:1742:            "OwlViTTextModel",
src/transformers/__init__.py:1743:            "OwlViTVisionModel",
src/transformers/__init__.py:1744:            "OwlViTForObjectDetection",
src/transformers/__init__.py:3428:    from .models.owlvit import (
src/transformers/__init__.py:3429:        OWLVIT_PRETRAINED_CONFIG_ARCHIVE_MAP,
src/transformers/__init__.py:3430:        OwlViTConfig,
src/transformers/__init__.py:3431:        OwlViTProcessor,
src/transformers/__init__.py:3432:        OwlViTTextConfig,
src/transformers/__init__.py:3433:        OwlViTVisionConfig,
src/transformers/__init__.py:3793:        from .models.owlvit import OwlViTFeatureExtractor
src/transformers/__init__.py:4600:        from .models.owlvit import (
src/transformers/__init__.py:4601:            OWLVIT_PRETRAINED_MODEL_ARCHIVE_LIST,
src/transformers/__init__.py:4602:            OwlViTForObjectDetection,
src/transformers/__init__.py:4603:            OwlViTModel,
src/transformers/__init__.py:4604:            OwlViTPreTrainedModel,
src/transformers/__init__.py:4605:            OwlViTTextModel,
src/transformers/__init__.py:4606:            OwlViTVisionModel,
docs/source/en/index.mdx:143:1. **[OWL-ViT](model_doc/owlvit)** (from Google AI) released with the paper [Simple Open-Vocabulary Object Detection with Vision Transformers](https://arxiv.org/abs/2205.06230) by Matthias Minderer, Alexey Gritsenko, Austin Stone, Maxim Neumann, Dirk Weissenborn, Alexey Dosovitskiy, Aravindh Mahendran, Anurag Arnab, Mostafa Dehghani, Zhuoran Shen, Xiao Wang, Xiaohua Zhai, Thomas Kipf, and Neil Houlsby.
/testbed/src/transformers/__init__.py

~~~

**Assistant**

~~~
The gap is clear: the processor has no `query_images`, and the detection model has no image-query path. I'll write the tests first, before touching the source.
~~~

#### 9. edit

~~~
{
 "path": "tests/models/owlvit/test_processor_owlvit.py",
 "old": "    def test_processor_with_text_list(self):",
 "new": "    def test_processor_query_images(self):\n        feature_extractor = self.get_feature_extractor()\n        tokenizer = self.get_tokenizer()\n\n        processor = OwlViTProcessor(tokenizer=tokenizer, feature_extractor=feature_extractor)\n\n        image_input = self.prepare_image_inputs()\n        query_input = self.prepare_image_inputs()\n\n        inputs = processor(images=image_input, query_images=query_input)\n\n        self.assertListEqual(list(inputs.keys()), [\"query_pixel_values\", \"pixel_values\"])\n        expected_query = feature_extractor(query_input, return_tensors=\"np\").pixel_values\n        expected_image = feature_extractor(image_input, return_tensors=\"np\").pixel_values\n        self.assertTrue(np.array_equal(inputs[\"query_pixel_values\"], expected_query))\n        self.assertTrue(np.array_equal(inputs[\"pixel_values\"], expected_image))\n\n        # a single (unbatched) query image gets a batch dimension, like `images`\n        inputs = processor(images=image_input[0], query_images=query_input[0])\n        self.assertTrue(np.array_equal(inputs[\"query_pixel_values\"], expected_query))\n\n        # query images on their own, like text on its own\n        inputs = processor(query_images=query_input)\n        self.assertListEqual(list(inputs.keys()), [\"query_pixel_values\"])\n\n        # test if it raises when no input is passed\n        with pytest.raises(ValueError):\n            processor()\n\n    def test_processor_with_text_list(self):"
}
~~~

**Result 9**

~~~
Edited tests/models/owlvit/test_processor_owlvit.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "tests/models/owlvit/test_modeling_owlvit.py",
 "old": "        self.model_tester.create_and_check_model(*config_and_inputs)\n\n    @unittest.skip(reason=\"Hidden_states is tested in individual model tests\")\n    def test_hidden_states_output(self):\n        pass\n\n    @unittest.skip(reason=\"Inputs_embeds is tested in individual model tests\")\n    def test_inputs_embeds(self):\n        pass\n\n    @unittest.skip(reason=\"Retain_grad is tested in individual model tests\")\n    def test_retain_grad_hidden_states_attentions(self):\n        pass\n\n    @unittest.skip(reason=\"OwlViTModel does not have input/output embeddings\")\n    def test_model_common_attributes(self):\n        pass\n\n    @unittest.skip(reason=\"Test_initialization is tested in individual model tests\")\n    def test_initialization(self):\n        pass\n\n    @unittest.skip(reason=\"Test_forward_signature is tested in individual model tests\")",
 "new": "        self.model_tester.create_and_check_model(*config_and_inputs)\n\n    def test_image_guided_detection(self):\n        config, pixel_values, _, _ = self.model_tester.prepare_config_and_inputs()\n        vision_tester = self.model_tester.vision_model_tester\n        batch_size = vision_tester.batch_size\n        num_patches = (vision_tester.image_size // vision_tester.patch_size) ** 2\n        embed_dim = self.model_tester.text_model_tester.hidden_size\n        model = OwlViTForObjectDetection(config).to(torch_device).eval()\n\n        # One, then two query images per target image\n        for num_queries in (1, 2):\n            query_pixel_values = floats_tensor([batch_size * num_queries, *pixel_values.shape[1:]]).to(torch_device)\n            with torch.no_grad():\n                result = model.image_guided_detection(pixel_values=pixel_values, query_pixel_values=query_pixel_values)\n                forward_result = model(pixel_values=pixel_values, query_pixel_values=query_pixel_values)\n                tuple_result = model(\n                    pixel_values=pixel_values, query_pixel_values=query_pixel_values, return_dict=False\n                )\n\n            self.assertEqual(result.logits.shape, (batch_size, num_patches, num_queries))\n            self.assertEqual(result.target_pred_boxes.shape, (batch_size, num_patches, 4))\n            self.assertEqual(result.query_pred_boxes.shape, (batch_size * num_queries, num_patches, 4))\n            self.assertEqual(result.class_embeds.shape, (batch_size, num_patches, embed_dim))\n\n            self.assertEqual(len(result.to_tuple()), len(tuple_result))\n            for expected, from_forward, from_tuple in zip(\n                result.to_tuple(), forward_result.to_tuple(), tuple_result\n            ):\n                self.assertTrue(torch.allclose(expected, from_forward, atol=1e-5))\n                self.assertTrue(torch.allclose(expected, from_tuple, atol=1e-5))\n\n    def test_image_guided_detection_batch_consistency(self):\n        config, pixel_values, _, _ = self.model_tester.prepare_config_and_inputs()\n        query_pixel_values = floats_tensor(pixel_values.shape).to(torch_device)\n        model = OwlViTForObjectDetection(config).to(torch_device).eval()\n\n        # Every target image is matched with its own query image\n        with torch.no_grad():\n            batched = model.image_guided_detection(pixel_values, query_pixel_values)\n            single = model.image_guided_detection(pixel_values[1:2], query_pixel_values[1:2])\n        self.assertTrue(torch.allclose(batched.logits[1:2], single.logits, atol=1e-4))\n        self.assertTrue(torch.allclose(batched.target_pred_boxes[1:2], single.target_pred_boxes, atol=1e-4))\n\n    def test_invalid_queries(self):\n        config, pixel_values, input_ids, _ = self.model_tester.prepare_config_and_inputs()\n        model = OwlViTForObjectDetection(config).to(torch_device).eval()\n\n        with self.assertRaises(ValueError):\n            model(pixel_values=pixel_values)\n        with self.assertRaises(ValueError):\n            model(input_ids=input_ids)\n        with self.assertRaises(ValueError):\n            model(input_ids=input_ids, pixel_values=pixel_values, query_pixel_values=pixel_values)\n        with self.assertRaises(ValueError):\n            model(pixel_values=pixel_values, query_pixel_values=pixel_values[:-1])\n\n    @unittest.skip(reason=\"Hidden_states is tested in individual model tests\")\n    def test_hidden_states_output(self):\n        pass\n\n    @unittest.skip(reason=\"Inputs_embeds is tested in individual model tests\")\n    def test_inputs_embeds(self):\n        pass\n\n    @unittest.skip(reason=\"Retain_grad is tested in individual model tests\")\n    def test_retain_grad_hidden_states_attentions(self):\n        pass\n\n    @unittest.skip(reason=\"OwlViTModel does not have input/output embeddings\")\n    def test_model_common_attributes(self):\n        pass\n\n    @unittest.skip(reason=\"Test_initialization is tested in individual model tests\")\n    def test_initialization(self):\n        pass\n\n    @unittest.skip(reason=\"Test_forward_signature is tested in individual model tests\")"
}
~~~

**Result 10**

~~~
Edited tests/models/owlvit/test_modeling_owlvit.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "tests/models/owlvit/test_modeling_owlvit.py",
 "old": "    @slow\n    def test_inference_object_detection(self):",
 "new": "    @slow\n    def test_inference_one_shot_object_detection(self):\n        model_name = \"google/owlvit-base-patch32\"\n        model = OwlViTForObjectDetection.from_pretrained(model_name).to(torch_device)\n\n        processor = OwlViTProcessor.from_pretrained(model_name)\n\n        image = prepare_img()\n        query_image = prepare_img()\n        inputs = processor(\n            images=image,\n            query_images=query_image,\n            max_length=16,\n            padding=\"max_length\",\n            return_tensors=\"pt\",\n        ).to(torch_device)\n\n        with torch.no_grad():\n            outputs = model.image_guided_detection(**inputs)\n\n        num_queries = int((model.config.vision_config.image_size / model.config.vision_config.patch_size) ** 2)\n        self.assertEqual(outputs.target_pred_boxes.shape, torch.Size((1, num_queries, 4)))\n\n    @slow\n    def test_inference_object_detection(self):"
}
~~~

#### 12. bash

~~~
cd /testbed && tail -25 tests/models/owlvit/test_feature_extraction_owlvit.py; sed -n 138,165p src/transformers/models/owlvit/feature_extraction_owlvit.py; sed -n 522,540p src/transformers/models/owlvit/modeling_owlvit.py; sed -n 768,820p src/transformers/models/owlvit/modeling_owlvit.py; sed -n 2222,2262p src/transformers/models/detr/modeling_detr.py; cat src/transformers/pipelines/zero_shot_object_detection.py | grep -n "model(\|processor\|feature_extractor"
~~~

**Result 11**

~~~
Edited tests/models/owlvit/test_modeling_owlvit.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 12**

~~~
exit code 0, 1.6s
            self.assertIsInstance(image, torch.Tensor)

        # Test not batched input
        encoded_images = feature_extractor(image_inputs[0], return_tensors="pt").pixel_values
        self.assertEqual(
            encoded_images.shape,
            (
                1,
                self.feature_extract_tester.num_channels,
                self.feature_extract_tester.crop_size,
                self.feature_extract_tester.crop_size,
            ),
        )

        # Test batched
        encoded_images = feature_extractor(image_inputs, return_tensors="pt").pixel_values
        self.assertEqual(
            encoded_images.shape,
            (
                self.feature_extract_tester.batch_size,
                self.feature_extract_tester.num_channels,
                self.feature_extract_tester.crop_size,
                self.feature_extract_tester.crop_size,
            ),
        )
        scale_fct = torch.stack([img_w, img_h, img_w, img_h], dim=1)
        boxes = boxes * scale_fct[:, None, :]

        results = [{"scores": s, "labels": l, "boxes": b} for s, l, b in zip(scores, labels, boxes)]

        return results

    def __call__(
        self,
        images: Union[
            Image.Image, np.ndarray, "torch.Tensor", List[Image.Image], List[np.ndarray], List["torch.Tensor"]  # noqa
        ],
        return_tensors: Optional[Union[str, TensorType]] = None,
        **kwargs
    ) -> BatchFeature:
        """
        Main method to prepare for the model one or several image(s).

        <Tip warning={true}>

        NumPy arrays and PyTorch tensors are converted to PIL images when resizing, so the most efficient is to pass
        PIL images.

        </Tip>

        Args:
            images (`PIL.Image.Image`, `np.ndarray`, `torch.Tensor`, `List[PIL.Image.Image]`, `List[np.ndarray]`, `List[torch.Tensor]`):
                The image or batch of images to be prepared. Each image can be a PIL image, NumPy array or PyTorch
"""

OWLVIT_OBJECT_DETECTION_INPUTS_DOCSTRING = r"""
    Args:
        pixel_values (`torch.FloatTensor` of shape `(batch_size, num_channels, height, width)`):
            Pixel values.
        input_ids (`torch.LongTensor` of shape `(batch_size * num_max_text_queries, sequence_length)`):
            Indices of input sequence tokens in the vocabulary. Indices can be obtained using [`CLIPTokenizer`]. See
            [`PreTrainedTokenizer.encode`] and [`PreTrainedTokenizer.__call__`] for details. [What are input
            IDs?](../glossary#input-ids)
        attention_mask (`torch.Tensor` of shape `(batch_size, num_max_text_queries, sequence_length)`, *optional*):
            Mask to avoid performing attention on padding token indices. Mask values selected in `[0, 1]`:
            - 1 for tokens that are **not masked**,
            - 0 for tokens that are **masked**.
            [What are attention masks?](../glossary#attention-mask)
"""


class OwlViTEncoder(nn.Module):
class OwlViTVisionTransformer(nn.Module):
    def __init__(self, config: OwlViTVisionConfig):
        super().__init__()
        self.config = config

        self.embeddings = OwlViTVisionEmbeddings(config)
        self.pre_layernorm = nn.LayerNorm(config.hidden_size)
        self.encoder = OwlViTEncoder(config)
        self.post_layernorm = nn.LayerNorm(config.hidden_size)

    @add_start_docstrings_to_model_forward(OWLVIT_VISION_INPUTS_DOCSTRING)
    @replace_return_docstrings(output_type=BaseModelOutputWithPooling, config_class=OwlViTVisionConfig)
    def forward(
        self,
        pixel_values: torch.FloatTensor,
        output_attentions: Optional[bool] = None,
        output_hidden_states: Optional[bool] = None,
        return_dict: Optional[bool] = None,
    ) -> Union[Tuple, BaseModelOutputWithPooling]:
        r"""
        Returns:

        """
        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
        output_hidden_states = (
            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
        )
        return_dict = return_dict if return_dict is not None else self.config.use_return_dict

        hidden_states = self.embeddings(pixel_values)
        hidden_states = self.pre_layernorm(hidden_states)
        encoder_outputs = self.encoder(
            inputs_embeds=hidden_states,
            output_attentions=output_attentions,
            output_hidden_states=output_hidden_states,
            return_dict=return_dict,
        )

        last_hidden_state = encoder_outputs[0]
        pooled_output = last_hidden_state[:, 0, :]

        pooled_output = self.post_layernorm(pooled_output)

        if not return_dict:
            return (last_hidden_state, pooled_output) + encoder_outputs[1:]

        return BaseModelOutputWithPooling(
            last_hidden_state=last_hidden_state,
            pooler_output=pooled_output,
            hidden_states=encoder_outputs.hidden_states,
            attentions=encoder_outputs.attentions,
        )

def _upcast(t: Tensor) -> Tensor:
    # Protects from numerical overflows in multiplications by upcasting to the equivalent higher type
    if t.is_floating_point():
        return t if t.dtype in (torch.float32, torch.float64) else t.float()
    else:
        return t if t.dtype in (torch.int32, torch.int64) else t.int()


def box_area(boxes: Tensor) -> Tensor:
    """
    Computes the area of a set of bounding boxes, which are specified by its (x1, y1, x2, y2) coordinates.

    Args:
        boxes (`torch.FloatTensor` of shape `(number_of_boxes, 4)`):
            Boxes for which the area will be computed. They are expected to be in (x1, y1, x2, y2) format with `0 <= x1
            < x2` and `0 <= y1 < y2`.

    Returns:
        `torch.FloatTensor`: a tensor containing the area for each box.
    """
    boxes = _upcast(boxes)
    return (boxes[:, 2] - boxes[:, 0]) * (boxes[:, 3] - boxes[:, 1])


# modified from torchvision to also return the union
def box_iou(boxes1, boxes2):
    area1 = box_area(boxes1)
    area2 = box_area(boxes2)

    left_top = torch.max(boxes1[:, None, :2], boxes2[:, :2])  # [N,M,2]
    right_bottom = torch.min(boxes1[:, None, 2:], boxes2[:, 2:])  # [N,M,2]

    width_height = (right_bottom - left_top).clamp(min=0)  # [N,M,2]
    inter = width_height[:, :, 0] * width_height[:, :, 1]  # [N,M]

    union = area1[:, None] + area2 - inter

    iou = inter / union
    return iou, union


131:        inputs = self._processor(text=inputs["text_queries"], images=images, return_tensors="pt")
137:        outputs = self.model(**model_inputs)
145:        outputs = self.feature_extractor.post_process(
189:    # Replication of OwlViTProcessor __call__ method, since pipelines don't auto infer processor's yet!
190:    def _processor(self, text=None, images=None, padding="max_length", return_tensors="np", **kwargs):
270:            image_features = self.feature_extractor(images, return_tensors=return_tensors, **kwargs)

~~~

#### 13. bash

~~~
cd /testbed && wc -l tests/models/owlvit/test_feature_extraction_owlvit.py; grep -n "def test_call_pil" tests/models/owlvit/test_feature_extraction_owlvit.py; grep -rn "torchvision" src/transformers/models/*/feature_ext*.py | head -3
~~~

**Result 13**

~~~
exit code 0, 1.7s
201 tests/models/owlvit/test_feature_extraction_owlvit.py
106:    def test_call_pil(self):

~~~

#### 14. edit

~~~
{
 "path": "tests/models/owlvit/test_feature_extraction_owlvit.py",
 "old": "    def test_call_pil(self):",
 "new": "    def test_post_process_image_guided_detection(self):\n        feature_extractor = self.feature_extraction_class(**self.feat_extract_dict)\n        # Image 0: two nearly identical boxes and one far away. Image 1: only low scores.\n        boxes = torch.tensor([[[0.25, 0.25, 0.5, 0.5], [0.25, 0.25, 0.5, 0.48], [0.8, 0.8, 0.2, 0.2]]] * 2)\n        logits = torch.tensor([[[2.0], [3.0], [1.0]], [[-2.0], [-3.0], [-4.0]]])\n        outputs = OwlViTImageGuidedObjectDetectionOutput(logits=logits.clone(), target_pred_boxes=boxes.clone())\n        target_sizes = torch.tensor([[100, 200], [100, 200]])\n\n        results = feature_extractor.post_process_image_guided_detection(\n            outputs, threshold=0.5, nms_threshold=0.3, target_sizes=target_sizes\n        )\n        self.assertEqual(len(results), 2)\n        self.assertTrue(torch.allclose(results[0][\"scores\"], torch.sigmoid(torch.tensor([3.0, 1.0]))))\n        self.assertEqual(results[0][\"labels\"].tolist(), [0, 0])\n        expected_boxes = torch.tensor([[0.0, 1.0, 100.0, 49.0], [140.0, 70.0, 180.0, 90.0]])\n        self.assertTrue(torch.allclose(results[0][\"boxes\"], expected_boxes, atol=1e-3))\n        self.assertEqual(results[1][\"boxes\"].shape, (0, 4))\n\n        # The model outputs are left untouched\n        self.assertTrue(torch.equal(outputs.logits, logits))\n        self.assertTrue(torch.equal(outputs.target_pred_boxes, boxes))\n\n        # No suppression, relative coordinates\n        results = feature_extractor.post_process_image_guided_detection(outputs, nms_threshold=1.0)\n        self.assertEqual([len(r[\"scores\"]) for r in results], [3, 3])\n        self.assertLessEqual(results[0][\"boxes\"].max().item(), 1.0)\n\n        # Overlapping boxes that match different query images are both kept\n        logits = torch.tensor([[[2.0, 0.0], [0.0, 3.0], [1.0, 0.0]]])\n        outputs = OwlViTImageGuidedObjectDetectionOutput(logits=logits, target_pred_boxes=boxes[:1])\n        results = feature_extractor.post_process_image_guided_detection(outputs)\n        self.assertEqual(results[0][\"labels\"].tolist(), [1, 0, 0])\n\n        with self.assertRaises(ValueError):\n            feature_extractor.post_process_image_guided_detection(outputs, target_sizes=target_sizes)\n\n    def test_call_pil(self):"
}
~~~

#### 15. edit

~~~
{
 "path": "tests/models/owlvit/test_feature_extraction_owlvit.py",
 "old": "if is_torch_available():\n    import torch\n",
 "new": "if is_torch_available():\n    import torch\n\n    from transformers.models.owlvit.modeling_owlvit import OwlViTImageGuidedObjectDetectionOutput\n"
}
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed && python -m pytest -q tests/models/owlvit 2>&1 | tail -30",
 "timeout_s": 900
}
~~~

**Result 14**

~~~
Edited tests/models/owlvit/test_feature_extraction_owlvit.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 15**

~~~
Edited tests/models/owlvit/test_feature_extraction_owlvit.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 16**

~~~
exit code 0, 17.6s

==================================== ERRORS ====================================
____ ERROR collecting tests/models/owlvit/test_feature_extraction_owlvit.py ____
ImportError while importing test module '/testbed/tests/models/owlvit/test_feature_extraction_owlvit.py'.
Hint: make sure your test modules/packages have valid Python names.
Traceback:
/usr/local/lib/python3.10/importlib/__init__.py:126: in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
tests/models/owlvit/test_feature_extraction_owlvit.py:30: in <module>
    from transformers.models.owlvit.modeling_owlvit import OwlViTImageGuidedObjectDetectionOutput
E   ImportError: cannot import name 'OwlViTImageGuidedObjectDetectionOutput' from 'transformers.models.owlvit.modeling_owlvit' (/testbed/src/transformers/models/owlvit/modeling_owlvit.py)
=============================== warnings summary ===============================
<frozen importlib._bootstrap>:283
  <frozen importlib._bootstrap>:283: DeprecationWarning: the load_module() method is deprecated and slated for removal in Python 3.12; use exec_module() instead

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
ERROR tests/models/owlvit/test_feature_extraction_owlvit.py
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
1 warning, 1 error in 5.27s

~~~

**Assistant**

~~~
Fails for the expected reason. Now the source: processor and feature extractor first.
~~~

#### 17. edit

~~~
{
 "path": "src/transformers/models/owlvit/processing_owlvit.py",
 "old": "    def __call__(self, text=None, images=None, padding=\"max_length\", return_tensors=\"np\", **kwargs):\n        \"\"\"\n        Main method to prepare for the model one or several text(s) and image(s). This method forwards the `text` and\n        `kwargs` arguments to CLIPTokenizerFast's [`~CLIPTokenizerFast.__call__`] if `text` is not `None` to encode:\n        the text. To prepare the image(s), this method forwards the `images` and `kwrags` arguments to\n        CLIPFeatureExtractor's [`~CLIPFeatureExtractor.__call__`] if `images` is not `None`. Please refer to the\n        doctsring of the above two methods for more information.",
 "new": "    def __call__(\n        self, text=None, images=None, padding=\"max_length\", return_tensors=\"np\", query_images=None, **kwargs\n    ):\n        \"\"\"\n        Main method to prepare for the model one or several text(s) and image(s). This method forwards the `text` and\n        `kwargs` arguments to CLIPTokenizerFast's [`~CLIPTokenizerFast.__call__`] if `text` is not `None` to encode:\n        the text. To prepare the image(s), this method forwards the `images` (and `query_images`) and `kwargs`\n        arguments to OwlViTFeatureExtractor's [`~OwlViTFeatureExtractor.__call__`] if `images` (or `query_images`) is\n        not `None`. Please refer to the doctsring of the above two methods for more information."
}
~~~

**Result 17**

~~~
Edited src/transformers/models/owlvit/processing_owlvit.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "src/transformers/models/owlvit/processing_owlvit.py",
 "old": "                - `'jax'`: Return JAX `jnp.ndarray` objects.\n        Returns:",
 "new": "                - `'jax'`: Return JAX `jnp.ndarray` objects.\n            query_images (`PIL.Image.Image`, `np.ndarray`, `torch.Tensor`, `List[PIL.Image.Image]`, `List[np.ndarray]`,\n            `List[torch.Tensor]`):\n                The query image or batch of query images to be prepared, each showing an object to search for in the\n                target `images`. Accepts the same formats as `images`. To use several query images per target image,\n                pass a flat list with the queries of the first target image first, and the same number of queries for\n                each target image.\n        Returns:"
}
~~~

**Result 18**

~~~
Edited src/transformers/models/owlvit/processing_owlvit.py (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "src/transformers/models/owlvit/processing_owlvit.py",
 "old": "            - **pixel_values** -- Pixel values to be fed to a model. Returned when `images` is not `None`.\n        \"\"\"\n\n        if text is None and images is None:\n            raise ValueError(\"You have to specify at least one text or image. Both cannot be none.\")\n\n        if text is not None:",
 "new": "            - **query_pixel_values** -- Pixel values of the query images to be fed to a model. Returned when\n              `query_images` is not `None`.\n            - **pixel_values** -- Pixel values to be fed to a model. Returned when `images` is not `None`.\n        \"\"\"\n\n        if text is None and query_images is None and images is None:\n            raise ValueError(\"You have to specify at least one text, query image or image. All three cannot be none.\")\n\n        encoding = BatchEncoding()\n\n        if text is not None:"
}
~~~

**Result 19**

~~~
Edited src/transformers/models/owlvit/processing_owlvit.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "src/transformers/models/owlvit/processing_owlvit.py",
 "old": "            encoding = BatchEncoding()\n            encoding[\"input_ids\"] = input_ids\n            encoding[\"attention_mask\"] = attention_mask\n\n        if images is not None:\n            image_features = self.feature_extractor(images, return_tensors=return_tensors, **kwargs)\n\n        if text is not None and images is not None:\n            encoding[\"pixel_values\"] = image_features.pixel_values\n            return encoding\n        elif text is not None:\n            return encoding\n        else:\n            return BatchEncoding(data=dict(**image_features), tensor_type=return_tensors)",
 "new": "            encoding[\"input_ids\"] = input_ids\n            encoding[\"attention_mask\"] = attention_mask\n\n        if query_images is not None:\n            query_image_features = self.feature_extractor(query_images, return_tensors=return_tensors, **kwargs)\n            encoding[\"query_pixel_values\"] = query_image_features.pixel_values\n\n        if images is not None:\n            image_features = self.feature_extractor(images, return_tensors=return_tensors, **kwargs)\n            encoding[\"pixel_values\"] = image_features.pixel_values\n\n        return encoding"
}
~~~

#### 21. bash

~~~
cd /testbed && grep -n "encoding\b" src/transformers/models/owlvit/processing_owlvit.py
~~~

**Result 20**

~~~
Edited src/transformers/models/owlvit/processing_owlvit.py (1 replacement(s)).
~~~

**Result 21**

~~~
exit code 0, 0.5s
92:        encoding = BatchEncoding()
109:                    encoding = self.tokenizer(t, padding=padding, return_tensors=return_tensors, **kwargs)
110:                    encodings.append(encoding)
115:                input_ids = np.concatenate([encoding["input_ids"] for encoding in encodings], axis=0)
116:                attention_mask = np.concatenate([encoding["attention_mask"] for encoding in encodings], axis=0)
121:                input_ids = jnp.concatenate([encoding["input_ids"] for encoding in encodings], axis=0)
122:                attention_mask = jnp.concatenate([encoding["attention_mask"] for encoding in encodings], axis=0)
127:                input_ids = torch.cat([encoding["input_ids"] for encoding in encodings], dim=0)
128:                attention_mask = torch.cat([encoding["attention_mask"] for encoding in encodings], dim=0)
133:                input_ids = tf.stack([encoding["input_ids"] for encoding in encodings], axis=0)
134:                attention_mask = tf.stack([encoding["attention_mask"] for encoding in encodings], axis=0)
139:            encoding["input_ids"] = input_ids
140:            encoding["attention_mask"] = attention_mask
144:            encoding["query_pixel_values"] = query_image_features.pixel_values
148:            encoding["pixel_values"] = image_features.pixel_values
150:        return encoding

~~~

#### 22. edit

~~~
{
 "path": "src/transformers/models/owlvit/processing_owlvit.py",
 "old": "        return self.feature_extractor.post_process(*args, **kwargs)\n",
 "new": "        return self.feature_extractor.post_process(*args, **kwargs)\n\n    def post_process_image_guided_detection(self, *args, **kwargs):\n        \"\"\"\n        This method forwards all its arguments to [`OwlViTFeatureExtractor.post_process_image_guided_detection`].\n        Please refer to the docstring of this method for more information.\n        \"\"\"\n        return self.feature_extractor.post_process_image_guided_detection(*args, **kwargs)\n"
}
~~~

**Result 22**

~~~
Edited src/transformers/models/owlvit/processing_owlvit.py (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "src/transformers/models/owlvit/feature_extraction_owlvit.py",
 "old": "    return torch.stack(boxes, dim=-1)\n\n",
 "new": "    return torch.stack(boxes, dim=-1)\n\n\ndef box_iou(box, boxes):\n    \"\"\"\n    Computes the intersection over union of a single box of shape `(4,)` with each of the `boxes` of shape `(num_boxes,\n    4)`. All boxes are expected in corners format (left, top, right, bottom).\n    \"\"\"\n    left_top = torch.max(box[:2], boxes[:, :2])\n    right_bottom = torch.min(box[2:], boxes[:, 2:])\n    intersection = (right_bottom - left_top).clamp(min=0).prod(dim=-1)\n\n    area = (box[2:] - box[:2]).prod()\n    areas = (boxes[:, 2:] - boxes[:, :2]).prod(dim=-1)\n    return intersection / (area + areas - intersection)\n\n"
}
~~~

**Result 23**

~~~
Edited src/transformers/models/owlvit/feature_extraction_owlvit.py (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "src/transformers/models/owlvit/feature_extraction_owlvit.py",
 "old": "        results = [{\"scores\": s, \"labels\": l, \"boxes\": b} for s, l, b in zip(scores, labels, boxes)]\n\n        return results\n",
 "new": "        results = [{\"scores\": s, \"labels\": l, \"boxes\": b} for s, l, b in zip(scores, labels, boxes)]\n\n        return results\n\n    def post_process_image_guided_detection(self, outputs, threshold=0.0, nms_threshold=0.3, target_sizes=None):\n        \"\"\"\n        Converts the output of [`OwlViTForObjectDetection.image_guided_detection`] into the format expected by the COCO\n        api.\n\n        Args:\n            outputs ([`OwlViTImageGuidedObjectDetectionOutput`]):\n                Raw outputs of the model.\n            threshold (`float`, *optional*, defaults to 0.0):\n                Only boxes with a score above this value are returned.\n            nms_threshold (`float`, *optional*, defaults to 0.3):\n                Intersection over union above which, of two boxes that match the same query image, only the box with the\n                highest score is kept. Set it to 1.0 to disable non-maximum suppression.\n            target_sizes (`torch.Tensor` of shape `(batch_size, 2)`, *optional*):\n                Tensor containing the size (h, w) of each target image of the batch. If set, the boxes are returned in\n                absolute coordinates, otherwise they are relative to the image size.\n        Returns:\n            `List[Dict]`: A list of dictionaries, one per target image, each dictionary containing the scores, labels\n            and boxes for an image in the batch as predicted by the model, sorted by decreasing score. The labels are\n            the indices of the matching query images.\n        \"\"\"\n        logits, boxes = outputs.logits, outputs.target_pred_boxes\n\n        if target_sizes is not None:\n            if len(logits) != len(target_sizes):\n                raise ValueError(\"Make sure that you pass in as many target sizes as the batch dimension of the logits\")\n            if target_sizes.shape[1] != 2:\n                raise ValueError(\"Each element of target_sizes must contain the size (h, w) of each image of the batch\")\n\n        probs = torch.max(logits, dim=-1)\n        batch_scores = torch.sigmoid(probs.values)\n        batch_labels = probs.indices\n\n        # Convert to [x0, y0, x1, y1] format\n        batch_boxes = center_to_corners_format(boxes)\n\n        results = []\n        for i, (scores, labels, boxes) in enumerate(zip(batch_scores, batch_labels, batch_boxes)):\n            # Candidate boxes, best score first\n            order = torch.argsort(scores, descending=True)\n            order = order[scores[order] > threshold]\n            scores, labels, boxes = scores[order], labels[order], boxes[order]\n\n            # Apply non-maximum suppression (NMS)\n            if nms_threshold < 1.0:\n                keep = torch.ones_like(labels, dtype=torch.bool)\n                for j in range(len(boxes)):\n                    if keep[j]:\n                        overlaps = (box_iou(boxes[j], boxes) > nms_threshold) & (labels == labels[j])\n                        # Only suppress boxes with a lower score than the current one\n                        overlaps[: j + 1] = False\n                        keep &= ~overlaps\n                scores, labels, boxes = scores[keep], labels[keep], boxes[keep]\n\n            # Convert from relative [0, 1] to absolute [0, height] coordinates\n            if target_sizes is not None:\n                img_h, img_w = target_sizes[i]\n                boxes = boxes * torch.stack([img_w, img_h, img_w, img_h]).to(boxes.device)\n\n            results.append({\"scores\": scores, \"labels\": labels, \"boxes\": boxes})\n\n        return results\n"
}
~~~

**Result 24**

~~~
Edited src/transformers/models/owlvit/feature_extraction_owlvit.py (1 replacement(s)).
~~~

**Assistant**

~~~
`encoding` is also a loop variable in the nested-text branch, so it would shadow my new accumulator. I'll fix that, then do the model.
~~~

#### 25. edit

~~~
{
 "path": "src/transformers/models/owlvit/processing_owlvit.py",
 "old": "                    encoding = self.tokenizer(t, padding=padding, return_tensors=return_tensors, **kwargs)\n                    encodings.append(encoding)",
 "new": "                    encodings.append(self.tokenizer(t, padding=padding, return_tensors=return_tensors, **kwargs))"
}
~~~

**Result 25**

~~~
Edited src/transformers/models/owlvit/processing_owlvit.py (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "src/transformers/models/owlvit/modeling_owlvit.py",
 "old": "    text_model_last_hidden_state: Optional[torch.FloatTensor] = None\n    vision_model_last_hidden_state: Optional[torch.FloatTensor] = None\n\n",
 "new": "    text_model_last_hidden_state: Optional[torch.FloatTensor] = None\n    vision_model_last_hidden_state: Optional[torch.FloatTensor] = None\n\n\n@dataclass\nclass OwlViTImageGuidedObjectDetectionOutput(ModelOutput):\n    \"\"\"\n    Output type of [`OwlViTForObjectDetection.image_guided_detection`].\n\n    Args:\n        logits (`torch.FloatTensor` of shape `(batch_size, num_patches, num_queries)`):\n            Classification logits of the target image patches for all query images.\n        target_pred_boxes (`torch.FloatTensor` of shape `(batch_size, num_patches, 4)`):\n            Normalized boxes coordinates for all patches of the target images, represented as (center_x, center_y,\n            width, height). These values are normalized in [0, 1], relative to the size of each individual target image\n            in the batch (disregarding possible padding). You can use\n            [`~OwlViTFeatureExtractor.post_process_image_guided_detection`] to retrieve the unnormalized bounding\n            boxes.\n        query_pred_boxes (`torch.FloatTensor` of shape `(batch_size * num_queries, num_patches, 4)`):\n            Normalized boxes coordinates for all patches of the query images, in the same format as\n            `target_pred_boxes`.\n        query_embeds (`torch.FloatTensor` of shape `(batch_size, num_queries, output_dim)`):\n            Class embeddings of the query objects, one per query image.\n        image_embeds (`torch.FloatTensor` of shape `(batch_size, patch_size, patch_size, output_dim)`):\n            Image embeddings of each patch of the target images.\n        query_image_embeds (`torch.FloatTensor` of shape `(batch_size * num_queries, patch_size, patch_size, output_dim)`):\n            Image embeddings of each patch of the query images.\n        class_embeds (`torch.FloatTensor` of shape `(batch_size, num_patches, hidden_size)`):\n            Class embeddings of all target image patches. OWL-ViT represents images as a set of image patches where the\n            total number of patches is (image_size / patch_size)**2.\n        vision_model_last_hidden_state (`torch.FloatTensor` of shape `(batch_size, num_patches + 1, hidden_size)`)):\n            Last hidden states extracted from the [`OwlViTVisionModel`] for the target images.\n    \"\"\"\n\n    logits: torch.FloatTensor = None\n    target_pred_boxes: torch.FloatTensor = None\n    query_pred_boxes: torch.FloatTensor = None\n    query_embeds: torch.FloatTensor = None\n    image_embeds: torch.FloatTensor = None\n    query_image_embeds: torch.FloatTensor = None\n    class_embeds: torch.FloatTensor = None\n    vision_model_last_hidden_state: Optional[torch.FloatTensor] = None\n\n"
}
~~~

**Result 26**

~~~
Edited src/transformers/models/owlvit/modeling_owlvit.py (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "src/transformers/models/owlvit/modeling_owlvit.py",
 "old": "OWLVIT_OBJECT_DETECTION_INPUTS_DOCSTRING = r\"\"\"\n    Args:\n        pixel_values (`torch.FloatTensor` of shape `(batch_size, num_channels, height, width)`):\n            Pixel values.\n        input_ids (`torch.LongTensor` of shape `(batch_size * num_max_text_queries, sequence_length)`):\n            Indices of input sequence tokens in the vocabulary. Indices can be obtained using [`CLIPTokenizer`]. See\n            [`PreTrainedTokenizer.encode`] and [`PreTrainedTokenizer.__call__`] for details. [What are input\n            IDs?](../glossary#input-ids)\n        attention_mask (`torch.Tensor` of shape `(batch_size, num_max_text_queries, sequence_length)`, *optional*):\n            Mask to avoid performing attention on padding token indices. Mask values selected in `[0, 1]`:\n            - 1 for tokens that are **not masked**,\n            - 0 for tokens that are **masked**.\n            [What are attention masks?](../glossary#attention-mask)\n\"\"\"\n",
 "new": "OWLVIT_OBJECT_DETECTION_INPUTS_DOCSTRING = r\"\"\"\n    Args:\n        pixel_values (`torch.FloatTensor` of shape `(batch_size, num_channels, height, width)`):\n            Pixel values.\n        input_ids (`torch.LongTensor` of shape `(batch_size * num_max_text_queries, sequence_length)`, *optional*):\n            Indices of input sequence tokens in the vocabulary. Indices can be obtained using [`CLIPTokenizer`]. See\n            [`PreTrainedTokenizer.encode`] and [`PreTrainedTokenizer.__call__`] for details. [What are input\n            IDs?](../glossary#input-ids). Required unless `query_pixel_values` is passed.\n        attention_mask (`torch.Tensor` of shape `(batch_size, num_max_text_queries, sequence_length)`, *optional*):\n            Mask to avoid performing attention on padding token indices. Mask values selected in `[0, 1]`:\n            - 1 for tokens that are **not masked**,\n            - 0 for tokens that are **masked**.\n            [What are attention masks?](../glossary#attention-mask)\n        query_pixel_values (`torch.FloatTensor` of shape `(batch_size * num_queries, num_channels, height, width)`, *optional*):\n            Pixel values of the query image(s) to search for in the target images, instead of the text queries in\n            `input_ids`. If passed, the output is the one of [`OwlViTForObjectDetection.image_guided_detection`].\n\"\"\"\n\nOWLVIT_IMAGE_GUIDED_OBJECT_DETECTION_INPUTS_DOCSTRING = r\"\"\"\n    Args:\n        pixel_values (`torch.FloatTensor` of shape `(batch_size, num_channels, height, width)`):\n            Pixel values of the target image(s).\n        query_pixel_values (`torch.FloatTensor` of shape `(batch_size * num_queries, num_channels, height, width)`):\n            Pixel values of the query image(s) to search for in the target images. The queries of each target image\n            follow each other, and each target image has the same number of queries.\n        output_attentions (`bool`, *optional*):\n            Whether or not to compute the attentions tensors of all attention layers.\n        output_hidden_states (`bool`, *optional*):\n            Whether or not to compute the hidden states of all layers.\n        return_dict (`bool`, *optional*):\n            Whether or not to return a [`~utils.ModelOutput`] instead of a plain tuple.\n\"\"\"\n"
}
~~~

**Result 27**

~~~
Edited src/transformers/models/owlvit/modeling_owlvit.py (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "src/transformers/models/owlvit/modeling_owlvit.py",
 "old": "        image_embeds: torch.FloatTensor,\n        query_embeds: torch.FloatTensor,\n        query_mask: torch.Tensor,\n    ) -> Tuple[torch.FloatTensor]:\n\n        image_class_embeds = self.dense0(image_embeds)\n",
 "new": "        image_embeds: torch.FloatTensor,\n        query_embeds: Optional[torch.FloatTensor] = None,\n        query_mask: Optional[torch.Tensor] = None,\n    ) -> Tuple[torch.FloatTensor]:\n\n        image_class_embeds = self.dense0(image_embeds)\n\n        # Without queries there is nothing to classify, return the (unnormalized) class embeddings only\n        if query_embeds is None:\n            return (None, image_class_embeds)\n"
}
~~~

**Result 28**

~~~
Edited src/transformers/models/owlvit/modeling_owlvit.py (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "src/transformers/models/owlvit/modeling_owlvit.py",
 "old": "        image_feats: torch.FloatTensor,\n        query_embeds: torch.FloatTensor,\n        query_mask: torch.Tensor,\n    ) -> Tuple[torch.FloatTensor]:\n        \"\"\"\n        Args:\n            image_feats:\n                Features extracted from the `image_text_embedder`.\n            query_embeds:\n                Text query embeddings.\n            query_mask:\n                Must be provided with query_embeddings. A mask indicating which query embeddings are valid.\n        \"\"\"",
 "new": "        image_feats: torch.FloatTensor,\n        query_embeds: Optional[torch.FloatTensor] = None,\n        query_mask: Optional[torch.Tensor] = None,\n    ) -> Tuple[torch.FloatTensor]:\n        \"\"\"\n        Args:\n            image_feats:\n                Features extracted from the `image_text_embedder` or `image_embedder`.\n            query_embeds:\n                Text or image query embeddings. If not provided, only the class embeddings of the image are computed\n                and the returned logits are `None`.\n            query_mask:\n                A mask indicating which query embeddings are valid. If not provided, all of them are.\n        \"\"\""
}
~~~

**Result 29**

~~~
Edited src/transformers/models/owlvit/modeling_owlvit.py (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "src/transformers/models/owlvit/modeling_owlvit.py",
 "old": "    def image_text_embedder(\n        self,",
 "new": "    def compute_feature_map(self, last_hidden_state: torch.FloatTensor) -> torch.FloatTensor:\n        # Computes the [batch_size, num_patches, num_patches, hidden_size] feature map from the last hidden state of\n        # the vision model.\n        image_embeds = self.owlvit.vision_model.post_layernorm(last_hidden_state)\n\n        # Resize class token\n        new_size = tuple(np.array(image_embeds.shape) - np.array((0, 1, 0)))\n        class_token_out = torch.broadcast_to(image_embeds[:, :1, :], new_size)\n\n        # Merge image embedding with class tokens\n        image_embeds = image_embeds[:, 1:, :] * class_token_out\n        image_embeds = self.layer_norm(image_embeds)\n\n        # Resize to [batch_size, num_patches, num_patches, hidden_size]\n        new_size = (\n            image_embeds.shape[0],\n            int(np.sqrt(image_embeds.shape[1])),\n            int(np.sqrt(image_embeds.shape[1])),\n            image_embeds.shape[-1],\n        )\n        return image_embeds.reshape(new_size)\n\n    def image_embedder(\n        self,\n        pixel_values: torch.FloatTensor,\n        output_attentions: Optional[bool] = None,\n        output_hidden_states: Optional[bool] = None,\n    ) -> Tuple[torch.FloatTensor]:\n\n        # Encode image\n        vision_outputs = self.owlvit.vision_model(\n            pixel_values=pixel_values,\n            output_attentions=output_attentions,\n            output_hidden_states=output_hidden_states,\n            return_dict=True,\n        )\n        last_hidden_state = vision_outputs[0]\n\n        return (self.compute_feature_map(last_hidden_state), last_hidden_state)\n\n    def embed_image_query(\n        self, query_image_feats: torch.FloatTensor, query_feature_map: torch.FloatTensor\n    ) -> Tuple[torch.FloatTensor]:\n        \"\"\"\n        Selects the class embedding that represents the object shown in each query image.\n\n        Args:\n            query_image_feats:\n                Features extracted from the query images, flattened to `[num_query_images, num_patches, hidden_dim]`.\n            query_feature_map:\n                Feature map of the query images, returned by the `image_embedder` method.\n        Returns:\n            The query embeddings of shape `[num_query_images, output_dim]` and the predicted boxes of all patches of\n            the query images.\n        \"\"\"\n        _, class_embeds = self.class_predictor(query_image_feats)\n        pred_boxes = self.box_predictor(query_image_feats, query_feature_map)\n\n        # The query object is expected to fill the query image: compute the IoU of each box with the whole image, i.e.\n        # with the box [0, 0, 1, 1]\n        centers, sizes = pred_boxes[..., :2], pred_boxes[..., 2:]\n        left_top = (centers - 0.5 * sizes).clamp(min=0.0)\n        right_bottom = (centers + 0.5 * sizes).clamp(max=1.0)\n        intersection = (right_bottom - left_top).clamp(min=0.0).prod(dim=-1)\n        ious = intersection / (1.0 + sizes.prod(dim=-1) - intersection)\n\n        # Use an adaptive threshold to consider all boxes within 80% of the best IoU\n        is_candidate = ious >= 0.8 * ious.max(dim=-1, keepdim=True).values\n\n        # Among these, the patch that differs most from the average patch is the least likely to be background\n        mean_embeds = class_embeds.mean(dim=1)\n        mean_similarity = torch.einsum(\"bd,bpd->bp\", mean_embeds, class_embeds)\n        mean_similarity = mean_similarity.masked_fill(~is_candidate, float(\"inf\"))\n        best_patches = mean_similarity.argmin(dim=-1)\n\n        query_embeds = class_embeds[torch.arange(class_embeds.shape[0], device=class_embeds.device), best_patches]\n\n        return (query_embeds, pred_boxes)\n\n    def image_text_embedder(\n        self,"
}
~~~

**Result 30**

~~~
Edited src/transformers/models/owlvit/modeling_owlvit.py (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "src/transformers/models/owlvit/modeling_owlvit.py",
 "old": "        # Resize class token\n        last_hidden_state = outputs.vision_model_output[0]\n        image_embeds = self.owlvit.vision_model.post_layernorm(last_hidden_state)\n        new_size = tuple(np.array(image_embeds.shape) - np.array((0, 1, 0)))\n        class_token_out = torch.broadcast_to(image_embeds[:, :1, :], new_size)\n\n        # Merge image embedding with class tokens\n        image_embeds = image_embeds[:, 1:, :] * class_token_out\n        image_embeds = self.layer_norm(image_embeds)\n\n        # Resize to [batch_size, num_patches, num_patches, hidden_size]\n        new_size = (\n            image_embeds.shape[0],\n            int(np.sqrt(image_embeds.shape[1])),\n            int(np.sqrt(image_embeds.shape[1])),\n            image_embeds.shape[-1],\n        )\n        image_embeds = image_embeds.reshape(new_size)\n        text_embeds = outputs.text_embeds",
 "new": "        image_embeds = self.compute_feature_map(outputs.vision_model_output[0])\n        text_embeds = outputs.text_embeds"
}
~~~

**Result 31**

~~~
Edited src/transformers/models/owlvit/modeling_owlvit.py (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "src/transformers/models/owlvit/modeling_owlvit.py",
 "old": "    @add_start_docstrings_to_model_forward(OWLVIT_OBJECT_DETECTION_INPUTS_DOCSTRING)\n    @replace_return_docstrings(output_type=OwlViTObjectDetectionOutput, config_class=OwlViTConfig)\n    def forward(\n        self,\n        input_ids: torch.Tensor,\n        pixel_values: torch.FloatTensor,\n        attention_mask: Optional[torch.Tensor] = None,\n        output_attentions: Optional[bool] = None,\n        output_hidden_states: Optional[bool] = None,\n        return_dict: Optional[bool] = None,\n    ) -> OwlViTObjectDetectionOutput:",
 "new": "    @add_start_docstrings_to_model_forward(OWLVIT_IMAGE_GUIDED_OBJECT_DETECTION_INPUTS_DOCSTRING)\n    @replace_return_docstrings(output_type=OwlViTImageGuidedObjectDetectionOutput, config_class=OwlViTConfig)\n    def image_guided_detection(\n        self,\n        pixel_values: torch.FloatTensor,\n        query_pixel_values: torch.FloatTensor,\n        output_attentions: Optional[bool] = None,\n        output_hidden_states: Optional[bool] = None,\n        return_dict: Optional[bool] = None,\n    ) -> Union[Tuple, OwlViTImageGuidedObjectDetectionOutput]:\n        r\"\"\"\n        Returns:\n\n        Examples:\n        ```python\n        >>> import requests\n        >>> from PIL import Image\n        >>> import torch\n        >>> from transformers import OwlViTProcessor, OwlViTForObjectDetection\n\n        >>> processor = OwlViTProcessor.from_pretrained(\"google/owlvit-base-patch32\")\n        >>> model = OwlViTForObjectDetection.from_pretrained(\"google/owlvit-base-patch32\")\n\n        >>> url = \"http://images.cocodataset.org/val2017/000000039769.jpg\"\n        >>> image = Image.open(requests.get(url, stream=True).raw)\n        >>> query_url = \"http://images.cocodataset.org/val2017/000000001675.jpg\"\n        >>> query_image = Image.open(requests.get(query_url, stream=True).raw)\n        >>> inputs = processor(images=image, query_images=query_image, return_tensors=\"pt\")\n\n        >>> with torch.no_grad():\n        ...     outputs = model.image_guided_detection(**inputs)\n\n        >>> # Target image sizes (height, width) to rescale box predictions [batch_size, 2]\n        >>> target_sizes = torch.Tensor([image.size[::-1]])\n        >>> # Convert outputs (bounding boxes and class logits) to COCO API\n        >>> results = processor.post_process_image_guided_detection(outputs=outputs, target_sizes=target_sizes)\n\n        >>> # Retrieve predictions for the first image, best match first\n        >>> boxes, scores = results[0][\"boxes\"], results[0][\"scores\"]\n        ```\"\"\"\n        return_dict = return_dict if return_dict is not None else self.config.return_dict\n\n        batch_size = pixel_values.shape[0]\n        if query_pixel_values.shape[0] == 0 or query_pixel_values.shape[0] % batch_size != 0:\n            raise ValueError(\n                \"The number of query images has to be a multiple of the number of target images, but got\"\n                f\" {query_pixel_values.shape[0]} query images for {batch_size} target images.\"\n            )\n\n        # Compute feature maps for the target and query images\n        feature_map, vision_model_last_hidden_state = self.image_embedder(\n            pixel_values=pixel_values,\n            output_attentions=output_attentions,\n            output_hidden_states=output_hidden_states,\n        )\n        query_feature_map = self.image_embedder(pixel_values=query_pixel_values)[0]\n\n        # [batch_size, num_patches, num_patches, hidden_dim] -> [batch_size, num_patches * num_patches, hidden_dim]\n        image_feats = torch.flatten(feature_map, 1, 2)\n        query_image_feats = torch.flatten(query_feature_map, 1, 2)\n\n        # Get the embedding of the object in each query image [batch_size, num_queries, output_dim]\n        query_embeds, query_pred_boxes = self.embed_image_query(query_image_feats, query_feature_map)\n        query_embeds = query_embeds.reshape(batch_size, -1, query_embeds.shape[-1])\n\n        # Predict object classes [batch_size, num_patches, num_queries]\n        (pred_logits, class_embeds) = self.class_predictor(image_feats, query_embeds)\n\n        # Predict object boxes\n        target_pred_boxes = self.box_predictor(image_feats, feature_map)\n\n        if not return_dict:\n            return (\n                pred_logits,\n                target_pred_boxes,\n                query_pred_boxes,\n                query_embeds,\n                feature_map,\n                query_feature_map,\n                class_embeds,\n                vision_model_last_hidden_state,\n            )\n\n        return OwlViTImageGuidedObjectDetectionOutput(\n            logits=pred_logits,\n            target_pred_boxes=target_pred_boxes,\n            query_pred_boxes=query_pred_boxes,\n            query_embeds=query_embeds,\n            image_embeds=feature_map,\n            query_image_embeds=query_feature_map,\n            class_embeds=class_embeds,\n            vision_model_last_hidden_state=vision_model_last_hidden_state,\n        )\n\n    @add_start_docstrings_to_model_forward(OWLVIT_OBJECT_DETECTION_INPUTS_DOCSTRING)\n    @replace_return_docstrings(output_type=OwlViTObjectDetectionOutput, config_class=OwlViTConfig)\n    def forward(\n        self,\n        input_ids: Optional[torch.Tensor] = None,\n        pixel_values: Optional[torch.FloatTensor] = None,\n        attention_mask: Optional[torch.Tensor] = None,\n        output_attentions: Optional[bool] = None,\n        output_hidden_states: Optional[bool] = None,\n        return_dict: Optional[bool] = None,\n        query_pixel_values: Optional[torch.FloatTensor] = None,\n    ) -> Union[Tuple, OwlViTObjectDetectionOutput, OwlViTImageGuidedObjectDetectionOutput]:"
}
~~~

**Result 32**

~~~
Edited src/transformers/models/owlvit/modeling_owlvit.py (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "src/transformers/models/owlvit/modeling_owlvit.py",
 "old": "        Detected a photo of a cat with confidence 0.717 at location [1.46, 55.26, 315.55, 472.17]\n        ```\"\"\"\n        output_hidden_states = (",
 "new": "        Detected a photo of a cat with confidence 0.717 at location [1.46, 55.26, 315.55, 472.17]\n        ```\"\"\"\n        if pixel_values is None:\n            raise ValueError(\"You have to specify pixel_values\")\n        if (input_ids is None) == (query_pixel_values is None):\n            raise ValueError(\"You have to specify either text queries (input_ids) or image queries (query_pixel_values)\")\n\n        if query_pixel_values is not None:\n            return self.image_guided_detection(\n                pixel_values=pixel_values,\n                query_pixel_values=query_pixel_values,\n                output_attentions=output_attentions,\n                output_hidden_states=output_hidden_states,\n                return_dict=return_dict,\n            )\n\n        output_hidden_states = ("
}
~~~

**Result 33**

~~~
Edited src/transformers/models/owlvit/modeling_owlvit.py (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "docs/source/en/model_doc/owlvit.mdx",
 "old": "This model was contributed by [adirik]",
 "new": "Instead of text queries, OWL-ViT can also be queried with an image of the target object (one-shot image-guided object detection). Pass the query image as `query_images` to [`OwlViTProcessor`] and use [`OwlViTForObjectDetection.image_guided_detection`]:\n\n```python\n>>> query_url = \"http://images.cocodataset.org/val2017/000000001675.jpg\"\n>>> query_image = Image.open(requests.get(query_url, stream=True).raw)\n>>> inputs = processor(images=image, query_images=query_image, return_tensors=\"pt\")\n>>> with torch.no_grad():\n...     outputs = model.image_guided_detection(**inputs)\n\n>>> # Convert outputs to COCO API and remove overlapping boxes\n>>> results = processor.post_process_image_guided_detection(\n...     outputs=outputs, nms_threshold=0.3, target_sizes=target_sizes\n... )\n>>> # Predictions for the first image, best match first\n>>> boxes, scores = results[0][\"boxes\"], results[0][\"scores\"]\n```\n\nThis model was contributed by [adirik]"
}
~~~

**Result 34**

~~~
Edited docs/source/en/model_doc/owlvit.mdx (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "docs/source/en/model_doc/owlvit.mdx",
 "old": "[[autodoc]] OwlViTFeatureExtractor\n    - __call__",
 "new": "[[autodoc]] OwlViTFeatureExtractor\n    - __call__\n    - post_process\n    - post_process_image_guided_detection"
}
~~~

**Result 35**

~~~
Edited docs/source/en/model_doc/owlvit.mdx (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "docs/source/en/model_doc/owlvit.mdx",
 "old": "[[autodoc]] OwlViTForObjectDetection\n    - forward",
 "new": "[[autodoc]] OwlViTForObjectDetection\n    - forward\n    - image_guided_detection"
}
~~~

#### 37. bash

~~~
{
 "command": "cd /testbed && python -m pytest -q tests/models/owlvit tests/pipelines/test_pipelines_zero_shot_object_detection.py 2>&1 | tail -30; black --check src/transformers/models/owlvit tests/models/owlvit; flake8 src/transformers/models/owlvit tests/models/owlvit; isort --check src/transformers/models/owlvit tests/models/owlvit; python utils/check_copies.py; python utils/check_repo.py 2>&1 | tail -5; doc-builder style src/transformers/models/owlvit --max_len 119 --check_only; git stash -q; python -m pytest -q tests/models/owlvit tests/pipelines/test_pipelines_zero_shot_object_detection.py 2>&1 | tail -12; git stash pop",
 "timeout_s": 1500
}
~~~

**Result 36**

~~~
Edited docs/source/en/model_doc/owlvit.mdx (1 replacement(s)).
~~~

**Result 37**

~~~
exit code 0, 183.8s

==================================== ERRORS ====================================
____ ERROR collecting tests/models/owlvit/test_feature_extraction_owlvit.py ____
/usr/local/lib/python3.10/unittest/case.py:461: in __hash__
    return hash((type(self), self._testMethodName))
E   AttributeError: 'OwlViTFeatureExtractionTester' object has no attribute '_testMethodName'
=============================== warnings summary ===============================
<frozen importlib._bootstrap>:283
  <frozen importlib._bootstrap>:283: DeprecationWarning: the load_module() method is deprecated and slated for removal in Python 3.12; use exec_module() instead

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
ERROR tests/models/owlvit/test_feature_extraction_owlvit.py::OwlViTFeatureExtractionTester
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
1 warning, 1 error in 9.89s
would reformat src/transformers/models/owlvit/processing_owlvit.py
would reformat src/transformers/models/owlvit/feature_extraction_owlvit.py
would reformat tests/models/owlvit/test_modeling_owlvit.py
would reformat src/transformers/models/owlvit/modeling_owlvit.py

Oh no! 💥 💔 💥
4 files would be reformatted, 6 files would be left unchanged.
/usr/bin/bash: line 1: flake8: command not found
/usr/bin/bash: line 1: isort: command not found
    value = self._get_module(name)
  File "/testbed/src/transformers/utils/import_utils.py", line 1060, in _get_module
    raise RuntimeError(
RuntimeError: Failed to import transformers.models.rag.modeling_rag because of the following error (look up to see its traceback):
module 'pyarrow' has no attribute 'PyExtensionType'
Traceback (most recent call last):
  File "/usr/local/bin/doc-builder", line 8, in <module>
    sys.exit(main())
  File "/usr/local/lib/python3.10/site-packages/doc_builder/commands/doc_builder_cli.py", line 47, in main
    args.func(args)
  File "/usr/local/lib/python3.10/site-packages/doc_builder/commands/style.py", line 28, in style_command
    raise ValueError(f"{len(changed)} files should be restyled!")
ValueError: 2 files should be restyled!
/usr/local/lib/python3.10/unittest/case.py:461: in __hash__
    return hash((type(self), self._testMethodName))
E   AttributeError: 'OwlViTFeatureExtractionTester' object has no attribute '_testMethodName'
=============================== warnings summary ===============================
<frozen importlib._bootstrap>:283
  <frozen importlib._bootstrap>:283: DeprecationWarning: the load_module() method is deprecated and slated for removal in Python 3.12; use exec_module() instead

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
ERROR tests/models/owlvit/test_feature_extraction_owlvit.py::OwlViTFeatureExtractionTester
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
1 warning, 1 error in 1.82s
On branch _current
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   docs/source/en/model_doc/owlvit.mdx
	modified:   src/transformers/models/owlvit/feature_extraction_owlvit.py
	modified:   src/transformers/models/owlvit/modeling_owlvit.py
	modified:   src/transformers/models/owlvit/processing_owlvit.py
	modified:   tests/models/owlvit/test_feature_extraction_owlvit.py
	modified:   tests/models/owlvit/test_modeling_owlvit.py
	modified:   tests/models/owlvit/test_processor_owlvit.py

no changes added to commit (use "git add" and/or "git commit -a")
Dropped refs/stash@{0} (c19783ce6ea86e83def4545e8247db21258add14)

~~~

**Assistant**

~~~
That collection error (the Tester subclassing `TestCase`) also happens with my changes stashed, so it isn't mine. I'll select the real test class explicitly and look at the formatting diffs.
~~~

#### 38. bash

~~~
{
 "command": "cd /testbed && T=\"tests/models/owlvit/test_modeling_owlvit.py tests/models/owlvit/test_processor_owlvit.py tests/pipelines/test_pipelines_zero_shot_object_detection.py\"; python -m pytest -q $T 2>&1 | tail -40; python -m pytest -q tests/models/owlvit/test_feature_extraction_owlvit.py::OwlViTFeatureExtractionTest 2>&1 | tail -20; python -m unittest tests.models.owlvit.test_feature_extraction_owlvit 2>&1 | tail -8",
 "timeout_s": 1500
}
~~~

#### 39. bash

~~~
cd /testbed && black --diff -q src/transformers/models/owlvit tests/models/owlvit; rm -rf /tmp/o && cp -r src/transformers/models/owlvit /tmp/o && doc-builder style /tmp/o --max_len 119; diff -r src/transformers/models/owlvit /tmp/o; git status --short
~~~

**Result 38**

~~~
exit code 0, 85.2s
        except LocalEntryNotFoundError:
            # We try to see if we have a cached version (not up to date):
            resolved_file = try_to_load_from_cache(path_or_repo_id, full_filename, cache_dir=cache_dir, revision=revision)
            if resolved_file is not None and resolved_file != _CACHED_NO_EXIST:
                return resolved_file
            if not _raise_exceptions_for_missing_entries or not _raise_exceptions_for_connection_errors:
                return None
>           raise EnvironmentError(
                f"We couldn't connect to '{HUGGINGFACE_CO_RESOLVE_ENDPOINT}' to load this file, couldn't find it in the"
                f" cached files and it looks like {path_or_repo_id} is not the path to a directory containing a file named"
                f" {full_filename}.\nCheckout your internet connection or see how to run the library in offline mode at"
                " 'https://huggingface.co/docs/transformers/installation#offline-mode'."
            )
E           OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like hf-internal-testing/tiny-random-owlvit-object-detection is not the path to a directory containing a file named config.json.
E           Checkout your internet connection or see how to run the library in offline mode at 'https://huggingface.co/docs/transformers/installation#offline-mode'.

src/transformers/utils/hub.py:443: OSError
=============================== warnings summary ===============================
<frozen importlib._bootstrap>:283
  <frozen importlib._bootstrap>:283: DeprecationWarning: the load_module() method is deprecated and slated for removal in Python 3.12; use exec_module() instead

tests/models/owlvit/test_modeling_owlvit.py: 10 warnings
  /testbed/src/transformers/modeling_utils.py:399: FutureWarning: You are using `torch.load` with `weights_only=False` (the current default value), which uses the default pickle module implicitly. It is possible to construct malicious pickle data which will execute arbitrary code during unpickling (See https://github.com/pytorch/pytorch/blob/main/SECURITY.md#untrusted-models for more details). In a future release, the default value for `weights_only` will be flipped to `True`. This limits the functions that could be executed during unpickling. Arbitrary objects will no longer be allowed to be loaded via this mode unless they are explicitly allowlisted by the user via `torch.serialization.add_safe_globals`. We recommend you start setting `weights_only=True` for any use case where you don't have full control of the loaded file. Please open an issue on GitHub for any issues related to this experimental feature.
    return torch.load(checkpoint_file, map_location="cpu")

tests/models/owlvit/test_modeling_owlvit.py::OwlViTModelTest::test_training
  /testbed/src/transformers/models/glpn/modeling_glpn.py:637: DeprecationWarning: invalid escape sequence '\s'
    """

tests/models/owlvit/test_modeling_owlvit.py::OwlViTModelTest::test_training
  /testbed/src/transformers/models/maskformer/modeling_maskformer.py:2066: DeprecationWarning: invalid escape sequence '\e'
    """

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/owlvit/test_processor_owlvit.py::OwlViTProcessorTest::test_processor_case
FAILED tests/models/owlvit/test_processor_owlvit.py::OwlViTProcessorTest::test_processor_with_nested_text_list
FAILED tests/models/owlvit/test_processor_owlvit.py::OwlViTProcessorTest::test_processor_with_text_list
FAILED tests/pipelines/test_pipelines_zero_shot_object_detection.py::ZeroShotObjectDetectionPipelineTests::test_small_model_pt
4 failed, 129 passed, 89 skipped, 13 warnings in 56.63s
.........                                                                [100%]
9 passed in 2.59s
.........
----------------------------------------------------------------------
Ran 9 tests in 0.347s

OK

~~~

**Result 39**

~~~
exit code 0, 6.4s
--- src/transformers/models/owlvit/processing_owlvit.py	2026-12-23 08:09:13.624737 +0000
+++ src/transformers/models/owlvit/processing_owlvit.py	2026-12-23 08:10:46.922420 +0000
@@ -41,13 +41,11 @@
     tokenizer_class = ("CLIPTokenizer", "CLIPTokenizerFast")

     def __init__(self, feature_extractor, tokenizer):
         super().__init__(feature_extractor, tokenizer)

-    def __call__(
-        self, text=None, images=None, padding="max_length", return_tensors="np", query_images=None, **kwargs
-    ):
+    def __call__(self, text=None, images=None, padding="max_length", return_tensors="np", query_images=None, **kwargs):
         """
         Main method to prepare for the model one or several text(s) and image(s). This method forwards the `text` and
         `kwargs` arguments to CLIPTokenizerFast's [`~CLIPTokenizerFast.__call__`] if `text` is not `None` to encode:
         the text. To prepare the image(s), this method forwards the `images` (and `query_images`) and `kwargs`
         arguments to OwlViTFeatureExtractor's [`~OwlViTFeatureExtractor.__call__`] if `images` (or `query_images`) is
--- src/transformers/models/owlvit/feature_extraction_owlvit.py	2026-12-23 08:09:13.623737 +0000
+++ src/transformers/models/owlvit/feature_extraction_owlvit.py	2026-12-23 08:10:47.059597 +0000
@@ -179,13 +179,17 @@
         """
         logits, boxes = outputs.logits, outputs.target_pred_boxes

         if target_sizes is not None:
             if len(logits) != len(target_sizes):
-                raise ValueError("Make sure that you pass in as many target sizes as the batch dimension of the logits")
+                raise ValueError(
+                    "Make sure that you pass in as many target sizes as the batch dimension of the logits"
+                )
             if target_sizes.shape[1] != 2:
-                raise ValueError("Each element of target_sizes must contain the size (h, w) of each image of the batch")
+                raise ValueError(
+                    "Each element of target_sizes must contain the size (h, w) of each image of the batch"
+                )

         probs = torch.max(logits, dim=-1)
         batch_scores = torch.sigmoid(probs.values)
         batch_labels = probs.indices

--- tests/models/owlvit/test_modeling_owlvit.py	2026-12-23 08:09:13.624737 +0000
+++ tests/models/owlvit/test_modeling_owlvit.py	2026-12-23 08:10:47.864405 +0000
@@ -616,13 +616,11 @@
             self.assertEqual(result.target_pred_boxes.shape, (batch_size, num_patches, 4))
             self.assertEqual(result.query_pred_boxes.shape, (batch_size * num_queries, num_patches, 4))
             self.assertEqual(result.class_embeds.shape, (batch_size, num_patches, embed_dim))

             self.assertEqual(len(result.to_tuple()), len(tuple_result))
-            for expected, from_forward, from_tuple in zip(
-                result.to_tuple(), forward_result.to_tuple(), tuple_result
-            ):
+            for expected, from_forward, from_tuple in zip(result.to_tuple(), forward_result.to_tuple(), tuple_result):
                 self.assertTrue(torch.allclose(expected, from_forward, atol=1e-5))
                 self.assertTrue(torch.allclose(expected, from_tuple, atol=1e-5))

     def test_image_guided_detection_batch_consistency(self):
         config, pixel_values, _, _ = self.model_tester.prepare_config_and_inputs()
--- src/transformers/models/owlvit/modeling_owlvit.py	2026-12-23 08:09:13.623737 +0000
+++ src/transformers/models/owlvit/modeling_owlvit.py	2026-12-23 08:10:48.519267 +0000
@@ -1562,11 +1562,13 @@
         Detected a photo of a cat with confidence 0.717 at location [1.46, 55.26, 315.55, 472.17]
         ```"""
         if pixel_values is None:
             raise ValueError("You have to specify pixel_values")
         if (input_ids is None) == (query_pixel_values is None):
-            raise ValueError("You have to specify either text queries (input_ids) or image queries (query_pixel_values)")
+            raise ValueError(
+                "You have to specify either text queries (input_ids) or image queries (query_pixel_values)"
+            )

         if query_pixel_values is not None:
             return self.image_guided_detection(
                 pixel_values=pixel_values,
                 query_pixel_values=query_pixel_values,
Overwriting content of /tmp/o/feature_extraction_owlvit.py.
Overwriting content of /tmp/o/processing_owlvit.py.
Cleaned 2 files!
diff -r src/transformers/models/owlvit/feature_extraction_owlvit.py /tmp/o/feature_extraction_owlvit.py
170,171c170,171
<                 Intersection over union above which, of two boxes that match the same query image, only the box with the
<                 highest score is kept. Set it to 1.0 to disable non-maximum suppression.
---
>                 Intersection over union above which, of two boxes that match the same query image, only the box with
>                 the highest score is kept. Set it to 1.0 to disable non-maximum suppression.
diff -r src/transformers/models/owlvit/processing_owlvit.py /tmp/o/processing_owlvit.py
72c72
<             query_images (`PIL.Image.Image`, `np.ndarray`, `torch.Tensor`, `List[PIL.Image.Image]`, `List[np.ndarray]`,
---
>             query_images (`PIL.Image.Image`, `np.ndarray`, `torch.Tensor`, `List[PIL.Image.Image]`, `List[np.ndarray]`,:
 M docs/source/en/model_doc/owlvit.mdx
 M src/transformers/models/owlvit/feature_extraction_owlvit.py
 M src/transformers/models/owlvit/modeling_owlvit.py
 M src/transformers/models/owlvit/processing_owlvit.py
 M tests/models/owlvit/test_feature_extraction_owlvit.py
 M tests/models/owlvit/test_modeling_owlvit.py
 M tests/models/owlvit/test_processor_owlvit.py

~~~

**Solver note**

~~~
The four failures all need Hub downloads, so I'm applying the formatting fixes and checking the nested-text cases offline. Then I'll compare the query selection against a plain-loop version.


~~~

#### 40. edit

~~~
{
 "path": "src/transformers/models/owlvit/processing_owlvit.py",
 "old": "    def __call__(\n        self, text=None, images=None, padding=\"max_length\", return_tensors=\"np\", query_images=None, **kwargs\n    ):",
 "new": "    def __call__(self, text=None, images=None, padding=\"max_length\", return_tensors=\"np\", query_images=None, **kwargs):"
}
~~~

**Result 40**

~~~
Edited src/transformers/models/owlvit/processing_owlvit.py (1 replacement(s)).
~~~

#### 41. edit

~~~
{
 "path": "src/transformers/models/owlvit/processing_owlvit.py",
 "old": "            query_images (`PIL.Image.Image`, `np.ndarray`, `torch.Tensor`, `List[PIL.Image.Image]`, `List[np.ndarray]`,\n            `List[torch.Tensor]`):\n                The",
 "new": "            query_images (`PIL.Image.Image`, `np.ndarray`, `torch.Tensor` or a list of these, *optional*):\n                The"
}
~~~

**Result 41**

~~~
Edited src/transformers/models/owlvit/processing_owlvit.py (1 replacement(s)).
~~~

#### 42. edit

~~~
{
 "path": "src/transformers/models/owlvit/feature_extraction_owlvit.py",
 "old": "                Intersection over union above which, of two boxes that match the same query image, only the box with the\n                highest score is kept. Set",
 "new": "                Intersection over union above which, of two boxes that match the same query image, only the box with\n                the highest score is kept. Set"
}
~~~

**Result 42**

~~~
Edited src/transformers/models/owlvit/feature_extraction_owlvit.py (1 replacement(s)).
~~~

#### 43. edit

~~~
{
 "path": "src/transformers/models/owlvit/feature_extraction_owlvit.py",
 "old": "                raise ValueError(\"Make sure that you pass in as many target sizes as the batch dimension of the logits\")\n            if target_sizes.shape[1] != 2:\n                raise ValueError(\"Each element of target_sizes must contain the size (h, w) of each image of the batch\")\n",
 "new": "                raise ValueError(\n                    \"Make sure that you pass in as many target sizes as the batch dimension of the logits\"\n                )\n            if target_sizes.shape[1] != 2:\n                raise ValueError(\n                    \"Each element of target_sizes must contain the size (h, w) of each image of the batch\"\n                )\n"
}
~~~

**Result 43**

~~~
Edited src/transformers/models/owlvit/feature_extraction_owlvit.py (1 replacement(s)).
~~~

#### 44. edit

~~~
{
 "path": "src/transformers/models/owlvit/modeling_owlvit.py",
 "old": "            raise ValueError(\"You have to specify either text queries (input_ids) or image queries (query_pixel_values)\")\n",
 "new": "            raise ValueError(\n                \"You have to specify either text queries (input_ids) or image queries (query_pixel_values)\"\n            )\n"
}
~~~

**Result 44**

~~~
Edited src/transformers/models/owlvit/modeling_owlvit.py (1 replacement(s)).
~~~

#### 45. edit

~~~
{
 "path": "tests/models/owlvit/test_modeling_owlvit.py",
 "old": "            for expected, from_forward, from_tuple in zip(\n                result.to_tuple(), forward_result.to_tuple(), tuple_result\n            ):",
 "new": "            for expected, from_forward, from_tuple in zip(result.to_tuple(), forward_result.to_tuple(), tuple_result):"
}
~~~

**Result 45**

~~~
Edited tests/models/owlvit/test_modeling_owlvit.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 46. bash

~~~
{
 "command": "cd /testbed && black --check src/transformers/models/owlvit tests/models/owlvit; doc-builder style src/transformers/models/owlvit --max_len 119 --check_only; python utils/check_copies.py && echo copies ok\ncat > /tmp/chk.py <<'E'\nimport torch\nfrom tests.models.owlvit.test_processor_owlvit import OwlViTProcessorTest as T\nfrom tests.models.owlvit.test_modeling_owlvit import OwlViTForObjectDetectionTester as MT\nfrom transformers import OwlViTProcessor, OwlViTForObjectDetection\nfrom transformers.models.detr.modeling_detr import box_iou, center_to_corners_format\nimport unittest\nt=T(); t.setUp()\np=OwlViTProcessor(tokenizer=t.get_tokenizer(),feature_extractor=t.get_feature_extractor())\nim=t.prepare_image_inputs()\nfor rt in (\"np\",\"pt\"):\n    e=p(text=[[\"lower\",\"newer\"],[\"lower\"]],images=im,return_tensors=rt,max_length=16)\n    print(list(e.keys()),e[\"input_ids\"].shape,type(e[\"input_ids\"]),e[\"pixel_values\"].shape)\ne=p(query_images=im,images=im,return_tensors=\"pt\",max_length=16,padding=\"max_length\").to(\"cpu\"); print({k:v.shape for k,v in e.items()})\nt.tearDown()\nclass U(unittest.TestCase): pass\nmt=MT(U()); torch.manual_seed(0)\ncfg,_,_,_=mt.prepare_config_and_inputs()\nm=OwlViTForObjectDetection(cfg).eval()\ntorch.nn.init.normal_(m.box_head.dense2.weight, std=3.)\nf=torch.randn(200,8,8,cfg.vision_config.hidden_size); fl=f.flatten(1,2)\nwith torch.no_grad():\n    q,b=m.embed_image_query(fl,f); _,c=m.class_predictor(fl)\n    ncand=[]\n    for i in range(200):\n        iou=box_iou(torch.tensor([[0.,0,1,1]]),center_to_corners_format(b[i]))[0][0]\n        s=(iou>=iou.max()*.8).nonzero()[:,0]; ncand.append(len(s))\n        best=s[(c[i][s]@c[i].mean(0)).argmin()]\n        assert torch.equal(c[i][best],q[i]),i\nprint(\"selection ok\",max(ncand),min(ncand))\nE\nPYTHONPATH=. python /tmp/chk.py 2>&1 | tail -8\npython -m pytest -q tests/models/owlvit/test_modeling_owlvit.py tests/models/owlvit/test_processor_owlvit.py 2>&1 | tail -6; python -m pytest -q tests/models/owlvit/test_feature_extraction_owlvit.py::OwlViTFeatureExtractionTest 2>&1 | tail -2; git diff src/transformers/models/owlvit/processing_owlvit.py | head -120",
 "timeout_s": 900
}
~~~

**Result 46**

~~~
exit code 0, 102.8s
All done! ✨ 🍰 ✨
10 files would be left unchanged.
copies ok
ftfy or spacy is not installed using BERT BasicTokenizer instead of ftfy.
Special tokens have been added in the vocabulary, make sure the associated word embeddings are fine-tuned or trained.
['input_ids', 'attention_mask', 'pixel_values'] (4, 16) <class 'numpy.ndarray'> (1, 3, 18, 18)
['input_ids', 'attention_mask', 'pixel_values'] torch.Size([4, 16]) <class 'torch.Tensor'> torch.Size([1, 3, 18, 18])
{'query_pixel_values': torch.Size([1, 3, 18, 18]), 'pixel_values': torch.Size([1, 3, 18, 18])}
selection ok 4 1
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/owlvit/test_processor_owlvit.py::OwlViTProcessorTest::test_processor_case
FAILED tests/models/owlvit/test_processor_owlvit.py::OwlViTProcessorTest::test_processor_with_nested_text_list
FAILED tests/models/owlvit/test_processor_owlvit.py::OwlViTProcessorTest::test_processor_with_text_list
3 failed, 129 passed, 82 skipped, 13 warnings in 52.31s
.........                                                                [100%]
9 passed in 1.89s
diff --git a/src/transformers/models/owlvit/processing_owlvit.py b/src/transformers/models/owlvit/processing_owlvit.py
index 707fa4769..17422284c 100644
--- a/src/transformers/models/owlvit/processing_owlvit.py
+++ b/src/transformers/models/owlvit/processing_owlvit.py
@@ -43,13 +43,13 @@ class OwlViTProcessor(ProcessorMixin):
     def __init__(self, feature_extractor, tokenizer):
         super().__init__(feature_extractor, tokenizer)

-    def __call__(self, text=None, images=None, padding="max_length", return_tensors="np", **kwargs):
+    def __call__(self, text=None, images=None, padding="max_length", return_tensors="np", query_images=None, **kwargs):
         """
         Main method to prepare for the model one or several text(s) and image(s). This method forwards the `text` and
         `kwargs` arguments to CLIPTokenizerFast's [`~CLIPTokenizerFast.__call__`] if `text` is not `None` to encode:
-        the text. To prepare the image(s), this method forwards the `images` and `kwrags` arguments to
-        CLIPFeatureExtractor's [`~CLIPFeatureExtractor.__call__`] if `images` is not `None`. Please refer to the
-        doctsring of the above two methods for more information.
+        the text. To prepare the image(s), this method forwards the `images` (and `query_images`) and `kwargs`
+        arguments to OwlViTFeatureExtractor's [`~OwlViTFeatureExtractor.__call__`] if `images` (or `query_images`) is
+        not `None`. Please refer to the doctsring of the above two methods for more information.

         Args:
             text (`str`, `List[str]`, `List[List[str]]`):
@@ -67,17 +67,26 @@ class OwlViTProcessor(ProcessorMixin):
                 - `'pt'`: Return PyTorch `torch.Tensor` objects.
                 - `'np'`: Return NumPy `np.ndarray` objects.
                 - `'jax'`: Return JAX `jnp.ndarray` objects.
+            query_images (`PIL.Image.Image`, `np.ndarray`, `torch.Tensor` or a list of these, *optional*):
+                The query image or batch of query images to be prepared, each showing an object to search for in the
+                target `images`. Accepts the same formats as `images`. To use several query images per target image,
+                pass a flat list with the queries of the first target image first, and the same number of queries for
+                each target image.
         Returns:
             [`BatchEncoding`]: A [`BatchEncoding`] with the following fields:
             - **input_ids** -- List of token ids to be fed to a model. Returned when `text` is not `None`.
             - **attention_mask** -- List of indices specifying which tokens should be attended to by the model (when
               `return_attention_mask=True` or if *"attention_mask"* is in `self.model_input_names` and if `text` is not
               `None`).
+            - **query_pixel_values** -- Pixel values of the query images to be fed to a model. Returned when
+              `query_images` is not `None`.
             - **pixel_values** -- Pixel values to be fed to a model. Returned when `images` is not `None`.
         """

-        if text is None and images is None:
-            raise ValueError("You have to specify at least one text or image. Both cannot be none.")
+        if text is None and query_images is None and images is None:
+            raise ValueError("You have to specify at least one text, query image or image. All three cannot be none.")
+
+        encoding = BatchEncoding()

         if text is not None:
             if isinstance(text, str) or (isinstance(text, List) and not isinstance(text[0], List)):
@@ -94,8 +103,7 @@ class OwlViTProcessor(ProcessorMixin):
                     if len(t) != max_num_queries:
                         t = t + [" "] * (max_num_queries - len(t))

-                    encoding = self.tokenizer(t, padding=padding, return_tensors=return_tensors, **kwargs)
-                    encodings.append(encoding)
+                    encodings.append(self.tokenizer(t, padding=padding, return_tensors=return_tensors, **kwargs))
             else:
                 raise TypeError("Input text should be a string, a list of strings or a nested list of strings")

@@ -124,20 +132,18 @@ class OwlViTProcessor(ProcessorMixin):
             else:
                 raise ValueError("Target return tensor type could not be returned")

-            encoding = BatchEncoding()
             encoding["input_ids"] = input_ids
             encoding["attention_mask"] = attention_mask

+        if query_images is not None:
+            query_image_features = self.feature_extractor(query_images, return_tensors=return_tensors, **kwargs)
+            encoding["query_pixel_values"] = query_image_features.pixel_values
+
         if images is not None:
             image_features = self.feature_extractor(images, return_tensors=return_tensors, **kwargs)
-
-        if text is not None and images is not None:
             encoding["pixel_values"] = image_features.pixel_values
-            return encoding
-        elif text is not None:
-            return encoding
-        else:
-            return BatchEncoding(data=dict(**image_features), tensor_type=return_tensors)
+
+        return encoding

     def post_process(self, *args, **kwargs):
         """
@@ -146,6 +152,13 @@ class OwlViTProcessor(ProcessorMixin):
         """
         return self.feature_extractor.post_process(*args, **kwargs)

+    def post_process_image_guided_detection(self, *args, **kwargs):
+        """
+        This method forwards all its arguments to [`OwlViTFeatureExtractor.post_process_image_guided_detection`].
+        Please refer to the docstring of this method for more information.
+        """
+        return self.feature_extractor.post_process_image_guided_detection(*args, **kwargs)
+
     def batch_decode(self, *args, **kwargs):
         """
         This method forwards all its arguments to CLIPTokenizerFast's [`~PreTrainedTokenizer.batch_decode`]. Please

~~~

**Assistant**

~~~
OWL-ViT can now find objects in an image using a picture of the object instead of text. I tested it only on small, randomly initialised models, because the pretrained weights can't be downloaded here. Detection quality on real images, including the docs example, is therefore unchecked.

**What changed**
- **Processor:** `OwlViTProcessor` accepts `query_images`, alone or with `images`, and returns them as `query_pixel_values`.
- **Model:** `OwlViTForObjectDetection.image_guided_detection(pixel_values, query_pixel_values)` is new. As the issue asked, `forward()` also takes either text or image queries, and raises a `ValueError` if it gets both or neither. The order of the existing arguments is unchanged.
- **Query embedding:** I don't use the pooled `OwlViTModel` embedding the issue suggested, because the detection head compares against its own class embeddings. Instead, the model looks at the patches whose predicted boxes best cover the query image and uses the one least like the average patch. As far as I recall, this is also how the original OWL-ViT code does it.
- **Several queries:** you can pass more than one query image per target image, as long as each target has the same number.
- **Post-processing:** `post_process_image_guided_detection` is available on the feature extractor and the processor. It applies a score threshold, removes overlapping boxes and can scale boxes to the image size.
- **Docs:** the OWL-ViT page has a usage example and lists the new methods.

**Choosing a threshold:** the score threshold defaults to 0, so you get every box left after overlap removal, best first. I couldn't pick a sensible cut-off without the real weights, so you will probably want to set one.

**Tests**
- I added tests for the processor, model and post-processing, and they pass, as do the existing OWL-ViT tests that can run offline.
- Three existing processor tests and one pipeline test fail because they download from the Hub. I checked nested text queries, which one of them covers, separately offline.
- I also added a slow test on the real checkpoint, which hasn't been run. Running it and the docs example with network access is the best next check.
- Running pytest on the whole OWL-ViT test folder stops at a collection error in the feature extractor test file. This happens without my changes too, and that file's tests pass when run directly.
~~~

Session completed.
