# huggingface__transformers-22158

Local evaluation result: resolved.

Submitted patch SHA-256: `213fd6204b53b67c6b3e6313388fe2d2c22a93780aac55e5c119d22b52d6d46c`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; sed -n 15,420p src/transformers/image_transforms.py; grep -rn "to_pil_image\|do_rescale" src/transformers --include=*.py | grep -v "do_rescale: \|self.do_rescale\|if do_rescale" | head -80
~~~

#### 2. bash

~~~
cd /testbed; sed -n 1,330p tests/test_image_transforms.py; git log --oneline -8 -- src/transformers/image_transforms.py tests/test_image_transforms.py; sed -n 330,1000p src/transformers/models/oneformer/image_processing_oneformer.py
~~~

**Result 1**

~~~
exit code 0, 1.2s
3b22bfbc6 Create MaskedImageCompletionOutput and fix ViT docs (#22152)
b45192ec4 Fix big model inference for T5 models in float16 (#22095)
7f5ad6c35 Translation Italian: perf_train_cpu and perf_train_cpu_many (#22151)

import warnings
from typing import Iterable, List, Optional, Tuple, Union

import numpy as np

from .image_utils import (
    ChannelDimension,
    ImageInput,
    get_channel_dimension_axis,
    get_image_size,
    infer_channel_dimension_format,
    to_numpy_array,
)
from .utils import ExplicitEnum, TensorType, is_jax_tensor, is_tf_tensor, is_torch_tensor
from .utils.import_utils import (
    is_flax_available,
    is_tf_available,
    is_torch_available,
    is_vision_available,
    requires_backends,
)


if is_vision_available():
    import PIL

    from .image_utils import PILImageResampling

if is_torch_available():
    import torch

if is_tf_available():
    import tensorflow as tf

if is_flax_available():
    import jax.numpy as jnp


def to_channel_dimension_format(
    image: np.ndarray,
    channel_dim: Union[ChannelDimension, str],
    input_channel_dim: Optional[Union[ChannelDimension, str]] = None,
) -> np.ndarray:
    """
    Converts `image` to the channel dimension format specified by `channel_dim`.

    Args:
        image (`numpy.ndarray`):
            The image to have its channel dimension set.
        channel_dim (`ChannelDimension`):
            The channel dimension format to use.

    Returns:
        `np.ndarray`: The image with the channel dimension set to `channel_dim`.
    """
    if not isinstance(image, np.ndarray):
        raise ValueError(f"Input image must be of type np.ndarray, got {type(image)}")

    if input_channel_dim is None:
        input_channel_dim = infer_channel_dimension_format(image)

    target_channel_dim = ChannelDimension(channel_dim)
    if input_channel_dim == target_channel_dim:
        return image

    if target_channel_dim == ChannelDimension.FIRST:
        image = image.transpose((2, 0, 1))
    elif target_channel_dim == ChannelDimension.LAST:
        image = image.transpose((1, 2, 0))
    else:
        raise ValueError("Unsupported channel dimension format: {}".format(channel_dim))

    return image


def rescale(
    image: np.ndarray, scale: float, data_format: Optional[ChannelDimension] = None, dtype=np.float32
) -> np.ndarray:
    """
    Rescales `image` by `scale`.

    Args:
        image (`np.ndarray`):
            The image to rescale.
        scale (`float`):
            The scale to use for rescaling the image.
        data_format (`ChannelDimension`, *optional*):
            The channel dimension format of the image. If not provided, it will be the same as the input image.
        dtype (`np.dtype`, *optional*, defaults to `np.float32`):
            The dtype of the output image. Defaults to `np.float32`. Used for backwards compatibility with feature
            extractors.

    Returns:
        `np.ndarray`: The rescaled image.
    """
    if not isinstance(image, np.ndarray):
        raise ValueError(f"Input image must be of type np.ndarray, got {type(image)}")

    rescaled_image = image * scale
    if data_format is not None:
        rescaled_image = to_channel_dimension_format(rescaled_image, data_format)
    rescaled_image = rescaled_image.astype(dtype)
    return rescaled_image


def to_pil_image(
    image: Union[np.ndarray, "PIL.Image.Image", "torch.Tensor", "tf.Tensor", "jnp.ndarray"],
    do_rescale: Optional[bool] = None,
) -> "PIL.Image.Image":
    """
    Converts `image` to a PIL Image. Optionally rescales it and puts the channel dimension back as the last axis if
    needed.

    Args:
        image (`PIL.Image.Image` or `numpy.ndarray` or `torch.Tensor` or `tf.Tensor`):
            The image to convert to the `PIL.Image` format.
        do_rescale (`bool`, *optional*):
            Whether or not to apply the scaling factor (to make pixel values integers between 0 and 255). Will default
            to `True` if the image type is a floating type and casting to `int` would result in a loss of precision,
            and `False` otherwise.

    Returns:
        `PIL.Image.Image`: The converted image.
    """
    requires_backends(to_pil_image, ["vision"])

    if isinstance(image, PIL.Image.Image):
        return image

    # Convert all tensors to numpy arrays before converting to PIL image
    if is_torch_tensor(image) or is_tf_tensor(image):
        image = image.numpy()
    elif is_jax_tensor(image):
        image = np.array(image)
    elif not isinstance(image, np.ndarray):
        raise ValueError("Input image type not supported: {}".format(type(image)))

    # If the channel as been moved to first dim, we put it back at the end.
    image = to_channel_dimension_format(image, ChannelDimension.LAST)

    # If there is a single channel, we squeeze it, as otherwise PIL can't handle it.
    image = np.squeeze(image, axis=-1) if image.shape[-1] == 1 else image

    # PIL.Image can only store uint8 values, so we rescale the image to be between 0 and 255 if needed.
    if do_rescale is None:
        if np.all(0 <= image) and np.all(image <= 1):
            do_rescale = True
        elif np.allclose(image, image.astype(int)):
            do_rescale = False
        else:
            raise ValueError(
                "The image to be converted to a PIL image contains values outside the range [0, 1], "
                f"got [{image.min()}, {image.max()}] which cannot be converted to uint8."
            )

    if do_rescale:
        image = rescale(image, 255)

    image = image.astype(np.uint8)
    return PIL.Image.fromarray(image)


# Logic adapted from torchvision resizing logic: https://github.com/pytorch/vision/blob/511924c1ced4ce0461197e5caa64ce5b9e558aab/torchvision/transforms/functional.py#L366
def get_resize_output_image_size(
    input_image: np.ndarray,
    size: Union[int, Tuple[int, int], List[int], Tuple[int]],
    default_to_square: bool = True,
    max_size: Optional[int] = None,

...[12089 characters omitted]...
      do_rescale (`bool`, *optional*, defaults to `True`):
src/transformers/models/efficientformer/image_processing_efficientformer.py:67:            Whether to rescale the image by the specified scale `rescale_factor`. Can be overridden by the `do_rescale`
src/transformers/models/efficientformer/image_processing_efficientformer.py:265:                Rescale factor to rescale the image by if `do_rescale` is set to `True`.
src/transformers/models/clip/image_processing_clip.py:71:        do_rescale (`bool`, *optional*, defaults to `True`):
src/transformers/models/clip/image_processing_clip.py:72:            Whether to rescale the image by the specified scale `rescale_factor`. Can be overridden by `do_rescale` in
src/transformers/models/clip/image_processing_clip.py:258:                Rescale factor to rescale the image by if `do_rescale` is set to `True`.
src/transformers/models/mobilenet_v2/image_processing_mobilenet_v2.py:72:        do_rescale (`bool`, *optional*, defaults to `True`):
src/transformers/models/mobilenet_v2/image_processing_mobilenet_v2.py:73:            Whether to rescale the image by the specified scale `rescale_factor`. Can be overridden by the `do_rescale`
src/transformers/models/mobilenet_v2/image_processing_mobilenet_v2.py:262:                Rescale factor to rescale the image by if `do_rescale` is set to `True`.
src/transformers/models/deta/image_processing_deta.py:462:        do_rescale (`bool`, *optional*, defaults to `True`):
src/transformers/models/deta/image_processing_deta.py:464:            `do_rescale` parameter in the `preprocess` method.
src/transformers/models/efficientnet/image_processing_efficientnet.py:60:        do_rescale (`bool`, *optional*, defaults to `True`):
src/transformers/models/efficientnet/image_processing_efficientnet.py:61:            Whether to rescale the image by the specified scale `rescale_factor`. Can be overridden by the `do_rescale`
src/transformers/models/efficientnet/image_processing_efficientnet.py:264:                Rescale factor to rescale the image by if `do_rescale` is set to `True`.
src/transformers/models/vit_hybrid/image_processing_vit_hybrid.py:71:        do_rescale (`bool`, *optional*, defaults to `True`):
src/transformers/models/vit_hybrid/image_processing_vit_hybrid.py:72:            Whether to rescale the image by the specified scale `rescale_factor`. Can be overridden by `do_rescale` in
src/transformers/models/vit_hybrid/image_processing_vit_hybrid.py:258:                Rescale factor to rescale the image by if `do_rescale` is set to `True`.
src/transformers/models/layoutlmv2/image_processing_layoutlmv2.py:22:from ...image_transforms import resize, to_channel_dimension_format, to_pil_image
src/transformers/models/layoutlmv2/image_processing_layoutlmv2.py:59:    pil_image = to_pil_image(image)
src/transformers/models/levit/image_processing_levit.py:69:        do_rescale (`bool`, *optional*, defaults to `True`):
src/transformers/models/levit/image_processing_levit.py:71:            `do_rescale` parameter in the `preprocess` method.
src/transformers/models/mask2former/image_processing_mask2former.py:360:        do_rescale (`bool`, *optional*, defaults to `True`):
src/transformers/models/mask2former/image_processing_mask2former.py:363:            Rescale the input by the given factor. Only has an effect if `do_rescale` is set to `True`.
src/transformers/models/mask2former/image_processing_mask2former.py:590:            do_rescale=do_rescale,
src/transformers/models/mask2former/image_processing_mask2former.py:623:            do_rescale=False,
src/transformers/models/mask2former/image_processing_mask2former.py:674:            raise ValueError("If `do_rescale` is True, `rescale_factor` must be provided.")
src/transformers/models/mask2former/image_processing_mask2former.py:705:                do_rescale=do_rescale,
src/transformers/models/align/convert_align_tf_to_hf.py:334:        do_rescale=False,
src/transformers/models/tvlt/image_processing_tvlt.py:95:        do_rescale (`bool`, *optional*, defaults to `True`):
src/transformers/models/tvlt/image_processing_tvlt.py:96:            Whether to rescale the image by the specified scale `rescale_factor`. Can be overridden by the `do_rescale`
src/transformers/models/tvlt/image_processing_tvlt.py:350:                Rescale factor to rescale the image by if `do_rescale` is set to `True`.
src/transformers/models/tvlt/image_processing_tvlt.py:435:                    do_rescale=do_rescale,
src/transformers/models/oneformer/image_processing_oneformer.py:364:        do_rescale (`bool`, *optional*, defaults to `True`):
src/transformers/models/oneformer/image_processing_oneformer.py:367:            Rescale the input by the given factor. Only has an effect if `do_rescale` is set to `True`.
src/transformers/models/oneformer/image_processing_oneformer.py:567:            do_rescale=do_rescale,
src/transformers/models/oneformer/image_processing_oneformer.py:598:            do_rescale=False,
src/transformers/models/oneformer/image_processing_oneformer.py:664:            raise ValueError("If `do_rescale` is True, `rescale_factor` must be provided.")
src/transformers/models/oneformer/image_processing_oneformer.py:694:                do_rescale=do_rescale,
src/transformers/models/detr/image_processing_detr.py:740:        do_rescale (`bool`, *optional*, defaults to `True`):
src/transformers/models/detr/image_processing_detr.py:742:            `do_rescale` parameter in the `preprocess` method.
src/transformers/models/chinese_clip/image_processing_chinese_clip.py:71:        do_rescale (`bool`, *optional*, defaults to `True`):
src/transformers/models/chinese_clip/image_processing_chinese_clip.py:72:            Whether to rescale the image by the specified scale `rescale_factor`. Can be overridden by `do_rescale` in
src/transformers/models/chinese_clip/image_processing_chinese_clip.py:256:                Rescale factor to rescale the image by if `do_rescale` is set to `True`.
src/transformers/models/owlvit/image_processing_owlvit.py:115:        do_rescale (`bool`, *optional*, defaults to `True`):
src/transformers/models/owlvit/image_processing_owlvit.py:118:            The factor to use for rescaling the image. Only has an effect if `do_rescale` is set to `True`.
src/transformers/models/owlvit/image_processing_owlvit.py:136:        do_rescale=True,
src/transformers/models/owlvit/image_processing_owlvit.py:154:            kwargs["do_rescale"] = rescale_val
src/transformers/models/owlvit/image_processing_owlvit.py:265:                The factor to rescale the input by. Only has an effect if `do_rescale` is set to `True`.
src/transformers/models/yolos/image_processing_yolos.py:670:        do_rescale (`bool`, *optional*, defaults to `True`):
src/transformers/models/yolos/image_processing_yolos.py:672:            `do_rescale` parameter in the `preprocess` method.
src/transformers/models/mobilenet_v1/image_processing_mobilenet_v1.py:68:        do_rescale (`bool`, *optional*, defaults to `True`):
src/transformers/models/mobilenet_v1/image_processing_mobilenet_v1.py:69:            Whether to rescale the image by the specified scale `rescale_factor`. Can be overridden by the `do_rescale`
src/transformers/models/mobilenet_v1/image_processing_mobilenet_v1.py:256:                Rescale factor to rescale the image by if `do_rescale` is set to `True`.
src/transformers/models/vit/image_processing_vit.py:53:        do_rescale (`bool`, *optional*, defaults to `True`):
src/transformers/models/vit/image_processing_vit.py:54:            Whether to rescale the image by the specified scale `rescale_factor`. Can be overridden by the `do_rescale`
src/transformers/models/vit/image_processing_vit.py:213:                Rescale factor to rescale the image by if `do_rescale` is set to `True`.
src/transformers/models/bit/image_processing_bit.py:71:        do_rescale (`bool`, *optional*, defaults to `True`):
src/transformers/models/bit/image_processing_bit.py:72:            Whether to rescale the image by the specified scale `rescale_factor`. Can be overridden by `do_rescale` in
src/transformers/models/bit/image_processing_bit.py:258:                Rescale factor to rescale the image by if `do_rescale` is set to `True`.
src/transformers/models/bridgetower/image_processing_bridgetower.py:132:        do_rescale (`bool`, *optional*, defaults to `True`):
src/transformers/models/bridgetower/image_processing_bridgetower.py:133:            Whether to rescale the image by the specified scale `rescale_factor`. Can be overridden by the `do_rescale`
src/transformers/models/bridgetower/image_processing_bridgetower.py:136:            Scale factor to use if rescaling the image. Only has an effect if `do_rescale` is set to `True`. Can be
src/transformers/models/bridgetower/image_processing_bridgetower.py:429:                Rescale factor to rescale the image by if `do_rescale` is set to `True`.
src/transformers/models/maskformer/image_processing_maskformer.py:364:        do_rescale (`bool`, *optional*, defaults to `True`):
src/transformers/models/maskformer/image_processing_maskformer.py:367:            Rescale the input by the given factor. Only has an effect if `do_rescale` is set to `True`.
src/transformers/models/maskformer/image_processing_maskformer.py:611:            do_rescale=do_rescale,
src/transformers/models/maskformer/image_processing_maskformer.py:644:            do_rescale=False,
src/transformers/models/maskformer/image_processing_maskformer.py:705:            raise ValueError("If `do_rescale` is True, `rescale_factor` must be provided.")
src/transformers/models/maskformer/image_processing_maskformer.py:736:                do_rescale=do_rescale,
src/transformers/models/flava/image_processing_flava.py:151:        do_rescale (`bool`, *optional*, defaults to `True`):
src/transformers/models/flava/image_processing_flava.py:152:            Whether to rescale the image by the specified scale `rescale_factor`. Can be overridden by the `do_rescale`

~~~

**Result 2**

~~~
exit code 0, 0.4s
# coding=utf-8
# Copyright 2022 HuggingFace Inc.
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

import numpy as np
from parameterized import parameterized

from transformers.testing_utils import require_flax, require_tf, require_torch, require_vision
from transformers.utils.import_utils import is_flax_available, is_tf_available, is_torch_available, is_vision_available


if is_torch_available():
    import torch

if is_tf_available():
    import tensorflow as tf

if is_flax_available():
    import jax

if is_vision_available():
    import PIL.Image

    from transformers.image_transforms import (
        center_crop,
        center_to_corners_format,
        convert_to_rgb,
        corners_to_center_format,
        get_resize_output_image_size,
        id_to_rgb,
        normalize,
        pad,
        resize,
        rgb_to_id,
        to_channel_dimension_format,
        to_pil_image,
    )


def get_random_image(height, width, num_channels=3, channels_first=True):
    shape = (num_channels, height, width) if channels_first else (height, width, num_channels)
    random_array = np.random.randint(0, 256, shape, dtype=np.uint8)
    return random_array


@require_vision
class ImageTransformsTester(unittest.TestCase):
    @parameterized.expand(
        [
            ("numpy_float_channels_first", (3, 4, 5), np.float32),
            ("numpy_float_channels_last", (4, 5, 3), np.float32),
            ("numpy_float_channels_first", (3, 4, 5), np.float64),
            ("numpy_float_channels_last", (4, 5, 3), np.float64),
            ("numpy_int_channels_first", (3, 4, 5), np.int32),
            ("numpy_uint_channels_first", (3, 4, 5), np.uint8),
        ]
    )
    @require_vision
    def test_to_pil_image(self, name, image_shape, dtype):
        image = np.random.randint(0, 256, image_shape).astype(dtype)
        pil_image = to_pil_image(image)
        self.assertIsInstance(pil_image, PIL.Image.Image)
        self.assertEqual(pil_image.size, (5, 4))

        # make sure image is correctly rescaled
        self.assertTrue(np.abs(np.asarray(pil_image)).sum() > 0)

    @parameterized.expand(
        [
            ("numpy_float_channels_first", (3, 4, 5), np.float32),
            ("numpy_float_channels_first", (3, 4, 5), np.float64),
            ("numpy_float_channels_last", (4, 5, 3), np.float32),
            ("numpy_float_channels_last", (4, 5, 3), np.float64),
        ]
    )
    @require_vision
    def test_to_pil_image_from_float(self, name, image_shape, dtype):
        image = np.random.rand(*image_shape).astype(dtype)
        pil_image = to_pil_image(image)
        self.assertIsInstance(pil_image, PIL.Image.Image)
        self.assertEqual(pil_image.size, (5, 4))

        # make sure image is correctly rescaled
        self.assertTrue(np.abs(np.asarray(pil_image)).sum() > 0)

        # Make sure that an exception is raised if image is not in [0, 1]
        image = np.random.randn(*image_shape).astype(dtype)
        with self.assertRaises(ValueError):
            to_pil_image(image)

    @require_tf
    def test_to_pil_image_from_tensorflow(self):
        # channels_first
        image = tf.random.uniform((3, 4, 5))
        pil_image = to_pil_image(image)
        self.assertIsInstance(pil_image, PIL.Image.Image)
        self.assertEqual(pil_image.size, (5, 4))

        # channels_last
        image = tf.random.uniform((4, 5, 3))
        pil_image = to_pil_image(image)
        self.assertIsInstance(pil_image, PIL.Image.Image)
        self.assertEqual(pil_image.size, (5, 4))

    @require_torch
    def test_to_pil_image_from_torch(self):
        # channels first
        image = torch.rand((3, 4, 5))
        pil_image = to_pil_image(image)
        self.assertIsInstance(pil_image, PIL.Image.Image)
        self.assertEqual(pil_image.size, (5, 4))

        # channels last
        image = torch.rand((4, 5, 3))
        pil_image = to_pil_image(image)
        self.assertIsInstance(pil_image, PIL.Image.Image)
        self.assertEqual(pil_image.size, (5, 4))

    @require_flax
    def test_to_pil_image_from_jax(self):
        key = jax.random.PRNGKey(0)
        # channel first
        image = jax.random.uniform(key, (3, 4, 5))
        pil_image = to_pil_image(image)
        self.assertIsInstance(pil_image, PIL.Image.Image)
        self.assertEqual(pil_image.size, (5, 4))

        # channel last
        image = jax.random.uniform(key, (4, 5, 3))
        pil_image = to_pil_image(image)
        self.assertIsInstance(pil_image, PIL.Image.Image)
        self.assertEqual(pil_image.size, (5, 4))

    def test_to_channel_dimension_format(self):
        # Test that function doesn't reorder if channel dim matches the input.
        image = np.random.rand(3, 4, 5)
        image = to_channel_dimension_format(image, "channels_first")
        self.assertEqual(image.shape, (3, 4, 5))

        image = np.random.rand(4, 5, 3)
        image = to_channel_dimension_format(image, "channels_last")
        self.assertEqual(image.shape, (4, 5, 3))

        # Test that function reorders if channel dim doesn't match the input.
        image = np.random.rand(3, 4, 5)
        image = to_channel_dimension_format(image, "channels_last")
        self.assertEqual(image.shape, (4, 5, 3))

        image = np.random.rand(4, 5, 3)
        image = to_channel_dimension_format(image, "channels_first")
        self.assertEqual(image.shape, (3, 4, 5))

    def test_get_resize_output_image_size(self):
        image = np.random.randint(0, 25
...[28165 characters omitted]...
annotations(self, label, num_class_obj):
        annotation_classes = label["classes"]
        annotation_masks = label["masks"]

        texts = ["a semantic photo"] * self.num_text
        classes = []
        masks = []

        for idx in range(len(annotation_classes)):
            class_id = annotation_classes[idx]
            mask = annotation_masks[idx]
            if not np.all(mask is False):
                if class_id not in classes:
                    cls_name = self.metadata[str(class_id)]
                    classes.append(class_id)
                    masks.append(mask)
                    num_class_obj[cls_name] += 1
                else:
                    idx = classes.index(class_id)
                    masks[idx] += mask
                    masks[idx] = np.clip(masks[idx], 0, 1)

        num = 0
        for i, cls_name in enumerate(self.metadata["class_names"]):
            if num_class_obj[cls_name] > 0:
                for _ in range(num_class_obj[cls_name]):
                    if num >= len(texts):
                        break
                    texts[num] = f"a photo with a {cls_name}"
                    num += 1

        classes = np.array(classes)
        masks = np.array(masks)
        return classes, masks, texts

    def get_instance_annotations(self, label, num_class_obj):
        annotation_classes = label["classes"]
        annotation_masks = label["masks"]

        texts = ["an instance photo"] * self.num_text
        classes = []
        masks = []

        for idx in range(len(annotation_classes)):
            class_id = annotation_classes[idx]
            mask = annotation_masks[idx]

            if class_id in self.metadata["thing_ids"]:
                if not np.all(mask is False):
                    cls_name = self.metadata[str(class_id)]
                    classes.append(class_id)
                    masks.append(mask)
                    num_class_obj[cls_name] += 1

        num = 0
        for i, cls_name in enumerate(self.metadata["class_names"]):
            if num_class_obj[cls_name] > 0:
                for _ in range(num_class_obj[cls_name]):
                    if num >= len(texts):
                        break
                    texts[num] = f"a photo with a {cls_name}"
                    num += 1

        classes = np.array(classes)
        masks = np.array(masks)
        return classes, masks, texts

    def get_panoptic_annotations(self, label, num_class_obj):
        annotation_classes = label["classes"]
        annotation_masks = label["masks"]

        texts = ["an panoptic photo"] * self.num_text
        classes = []
        masks = []

        for idx in range(len(annotation_classes)):
            class_id = annotation_classes[idx]
            mask = annotation_masks[idx].data
            if not np.all(mask is False):
                cls_name = self.metadata[str(class_id)]
                classes.append(class_id)
                masks.append(mask)
                num_class_obj[cls_name] += 1

        num = 0
        for i, cls_name in enumerate(self.metadata["class_names"]):
            if num_class_obj[cls_name] > 0:
                for _ in range(num_class_obj[cls_name]):
                    if num >= len(texts):
                        break
                    texts[num] = f"a photo with a {cls_name}"
                    num += 1

        classes = np.array(classes)
        masks = np.array(masks)
        return classes, masks, texts

    def encode_inputs(
        self,
        pixel_values_list: List[ImageInput],
        task_inputs: List[str],
        segmentation_maps: ImageInput = None,
        instance_id_to_semantic_id: Optional[Union[List[Dict[int, int]], Dict[int, int]]] = None,
        ignore_index: Optional[int] = None,
        reduce_labels: bool = False,
        return_tensors: Optional[Union[str, TensorType]] = None,
        **kwargs,
    ):
        """
        Pad images up to the largest image in a batch and create a corresponding `pixel_mask`.

        OneFormer addresses semantic segmentation with a mask classification paradigm, thus input segmentation maps
        will be converted to lists of binary masks and their respective labels. Let's see an example, assuming
        `segmentation_maps = [[2,6,7,9]]`, the output will contain `mask_labels =
        [[1,0,0,0],[0,1,0,0],[0,0,1,0],[0,0,0,1]]` (four binary masks) and `class_labels = [2,6,7,9]`, the labels for
        each mask.

        Args:
            pixel_values_list (`List[ImageInput]`):
                List of images (pixel values) to be padded. Each image should be a tensor of shape `(channels, height,
                width)`.

            task_inputs (`List[str]`):
                List of task values.

            segmentation_maps (`ImageInput`, *optional*):
                The corresponding semantic segmentation maps with the pixel-wise annotations.

             (`bool`, *optional*, defaults to `True`):
                Whether or not to pad images up to the largest image in a batch and create a pixel mask.

                If left to the default, will return a pixel mask that is:

                - 1 for pixels that are real (i.e. **not masked**),
                - 0 for pixels that are padding (i.e. **masked**).

            instance_id_to_semantic_id (`List[Dict[int, int]]` or `Dict[int, int]`, *optional*):
                A mapping between object instance ids and class ids. If passed, `segmentation_maps` is treated as an
                instance segmentation map where each pixel represents an instance id. Can be provided as a single
                dictionary with a global/dataset-level mapping or as a list of dictionaries (one per image), to map
                instance ids in each image separately.

            return_tensors (`str` or [`~file_utils.TensorType`], *optional*):
                If set, will return tensors instead of NumPy arrays. If set to `'pt'`, return PyTorch `torch.Tensor`
                objects.

        Returns:
            [`BatchFeature`]: A [`BatchFeature`] with the following fields:

            - **pixel_values** -- Pixel values to be fed to a model.
            - **pixel_mask** -- Pixel mask to be fed to a model (when `=True` or if `pixel_mask` is in
              `self.model_input_names`).
            - **mask_labels** -- Optional list of mask labels of shape `(labels, height, width)` to be fed to a model
              (when `annotations` are provided).
            - **class_labels** -- Optional list of class labels of shape `(labels)` to be fed to a model (when
              `annotations` are provided). They identify the labels of `mask_labels`, e.g. the label of
              `mask_labels[i][j]` if `class_labels[i][j]`.
            - **text_inputs** -- Optional list of text string entries to be fed to a model (when `annotations` are
              provided). They identify the binary masks present in the image.
        """
        if "pad_and_return_pixel_mask" in kwargs:
            warnings.warn(
                "The `pad_and_return_pixel_mask` argument has no effect and will be removed in v4.27", FutureWarning
            )

        ignore_index = self.ignore_index if ignore_index is None else ignore_index
        reduce_labels = self.do_reduce_labels if reduce_labels is None else reduce_labels
        pixel_values_list = [to_numpy_array(pixel_values) for pixel_values in pixel_values_list]
        pad_size = get_max_height_width(pixel_values_list)
        encoded_inputs = self.pad(pixel_values_list, return_tensors=return_tensors)

        annotations = None
        if segmentation_maps is not None:
            segmentation_maps = map(np.array, segmentation_maps)
            annotations = []
            for idx, segmentation_map in enumerate(segmentation_maps):
                # Use instance2class_id mapping per image
                if isinstance(instance_id_to_semantic_id, list):
                    instance_id = instance_id_to_semantic_id[idx]
                else:
                    instance_id = instance_id_to_semantic_id
                # Use instance2class_id mapping per image
                masks, classes = self.convert_segmentation_map_to_binary_masks(
                    segmentation_map, instance_id, ignore_index=ignore_index, reduce_labels=reduce_labels
                )
                annotations.append({"masks": masks, "classes": classes})

        if annotations is not None:
            mask_labels = []
            class_labels = []
            text_inputs = []

            num_class_obj = {}
            for cls_name in self.metadata["class_names"]:
                num_class_obj[cls_name] = 0

            for i, label in enumerate(annotations):
                task = task_inputs[i]
                if task == "semantic":
                    classes, masks, texts = self.get_semantic_annotations(label, num_class_obj)
                elif task == "instance":
                    classes, masks, texts = self.get_instance_annotations(label, num_class_obj)
                elif task == "panoptic":
                    classes, masks, texts = self.get_panoptic_annotations(label, num_class_obj)
                else:
                    raise ValueError(f"{task} was not expected, expected `semantic`, `instance` or `panoptic`")

                # we cannot batch them since they don't share a common class size
                masks = [mask[None, ...] for mask in masks]
                masks = [
                    self._pad_image(image=mask, output_size=pad_size, constant_values=ignore_index) for mask in masks
                ]
                masks = np.concatenate(masks, axis=0)
                mask_labels.append(torch.from_numpy(masks))
                class_labels.append(torch.from_numpy(classes).long())
                text_inputs.append(texts)

            encoded_inputs["mask_labels"] = mask_labels
            encoded_inputs["class_labels"] = class_labels
            encoded_inputs["text_inputs"] = text_inputs


~~~

#### 3. bash

~~~
cd /testbed; git log --oneline -8 -- src/transformers/image_transforms.py tests/test_image_transforms.py; sed -n 255,345p src/transformers/image_transforms.py; sed -n 165,300p tests/test_image_transforms.py; grep -rn "to_pil_image(" src/transformers --include=*.py | grep -v "def "
~~~

#### 4. bash

~~~
cd /testbed; sed -n 535,640p src/transformers/models/oneformer/image_processing_oneformer.py; sed -n 645,740p src/transformers/models/oneformer/image_processing_oneformer.py; sed -n 255,300p src/transformers/models/oneformer/image_processing_oneformer.py
~~~

#### 5. bash

~~~
cd /testbed; grep -rln "segmentation_map\|def resize_annotation" src/transformers --include=image_processing*.py; sed -n 595,670p src/transformers/models/maskformer/image_processing_maskformer.py; sed -n 575,640p src/transformers/models/mask2former/image_processing_mask2former.py; grep -n "def resize_annotation" -A45 src/transformers/models/detr/image_processing_detr.py; grep -n "_preprocess_segmentation_map" -A45 src/transformers/models/segformer/image_processing_segformer.py | head -60
~~~

**Result 3**

~~~
exit code 0, 2.6s
4063fd9cb Add check before int casting for PIL conversion (#21969)
633e5e89f [Refactor] Relative imports wherever we can (#21880)
6f79d2644 Update quality tooling for formatting (#21480)
491e95187 Move convert_to_rgb to image_transforms module (#20784)
30d8919ab in the resize() function in image_transforms.py, the line 267: (#20728)
b58beebe7 Add vision requirement to image transforms (#20712)
cf1b8c34c Fix donut image processor (#20625)
ae1cffaf3 Add Donut image processor (#20425)
        image (`PIL.Image.Image` or `np.ndarray` or `torch.Tensor`):
            The image to resize.
        size (`Tuple[int, int]`):
            The size to use for resizing the image.
        resample (`int`, *optional*, defaults to `PILImageResampling.BILINEAR`):
            The filter to user for resampling.
        reducing_gap (`int`, *optional*):
            Apply optimization by resizing the image in two steps. The bigger `reducing_gap`, the closer the result to
            the fair resampling. See corresponding Pillow documentation for more details.
        data_format (`ChannelDimension`, *optional*):
            The channel dimension format of the output image. If unset, will use the inferred format from the input.
        return_numpy (`bool`, *optional*, defaults to `True`):
            Whether or not to return the resized image as a numpy array. If False a `PIL.Image.Image` object is
            returned.

    Returns:
        `np.ndarray`: The resized image.
    """
    requires_backends(resize, ["vision"])

    resample = resample if resample is not None else PILImageResampling.BILINEAR

    if not len(size) == 2:
        raise ValueError("size must have 2 elements")

    # For all transformations, we want to keep the same data format as the input image unless otherwise specified.
    # The resized image from PIL will always have channels last, so find the input format first.
    data_format = infer_channel_dimension_format(image) if data_format is None else data_format

    # To maintain backwards compatibility with the resizing done in previous image feature extractors, we use
    # the pillow library to resize the image and then convert back to numpy
    if not isinstance(image, PIL.Image.Image):
        image = to_pil_image(image)
    height, width = size
    # PIL images are in the format (width, height)
    resized_image = image.resize((width, height), resample=resample, reducing_gap=reducing_gap)

    if return_numpy:
        resized_image = np.array(resized_image)
        # If the input image channel dimension was of size 1, then it is dropped when converting to a PIL image
        # so we need to add it back if necessary.
        resized_image = np.expand_dims(resized_image, axis=-1) if resized_image.ndim == 2 else resized_image
        # The image is always in channels last format after converting from a PIL image
        resized_image = to_channel_dimension_format(
            resized_image, data_format, input_channel_dim=ChannelDimension.LAST
        )
    return resized_image


def normalize(
    image: np.ndarray,
    mean: Union[float, Iterable[float]],
    std: Union[float, Iterable[float]],
    data_format: Optional[ChannelDimension] = None,
) -> np.ndarray:
    """
    Normalizes `image` using the mean and standard deviation specified by `mean` and `std`.

    image = (image - mean) / std

    Args:
        image (`np.ndarray`):
            The image to normalize.
        mean (`float` or `Iterable[float]`):
            The mean to use for normalization.
        std (`float` or `Iterable[float]`):
            The standard deviation to use for normalization.
        data_format (`ChannelDimension`, *optional*):
            The channel dimension format of the output image. If unset, will use the inferred format from the input.
    """
    requires_backends(normalize, ["vision"])

    if isinstance(image, PIL.Image.Image):
        warnings.warn(
            "PIL.Image.Image inputs are deprecated and will be removed in v4.26.0. Please use numpy arrays instead.",
            FutureWarning,
        )
        # Convert PIL image to numpy array with the same logic as in the previous feature extractor normalize -
        # casting to numpy array and dividing by 255.
        image = to_numpy_array(image)
        image = rescale(image, scale=1 / 255)

    if not isinstance(image, np.ndarray):
        raise ValueError("image must be a numpy array")

    input_data_format = infer_channel_dimension_format(image)
    channel_axis = get_channel_dimension_axis(image)
    num_channels = image.shape[channel_axis]

    if isinstance(mean, Iterable):
        if len(mean) != num_channels:

    def test_get_resize_output_image_size(self):
        image = np.random.randint(0, 256, (3, 224, 224))

        # Test the output size defaults to (x, x) if an int is given.
        self.assertEqual(get_resize_output_image_size(image, 10), (10, 10))
        self.assertEqual(get_resize_output_image_size(image, [10]), (10, 10))
        self.assertEqual(get_resize_output_image_size(image, (10,)), (10, 10))

        # Test the output size is the same as the input if a two element tuple/list is given.
        self.assertEqual(get_resize_output_image_size(image, (10, 20)), (10, 20))
        self.assertEqual(get_resize_output_image_size(image, [10, 20]), (10, 20))
        self.assertEqual(get_resize_output_image_size(image, (10, 20), default_to_square=True), (10, 20))
        # To match pytorch behaviour, max_size is only relevant if size is an int
        self.assertEqual(get_resize_output_image_size(image, (10, 20), max_size=5), (10, 20))

        # Test output size = (int(size * height / width), size) if size is an int and height > width
        image = np.random.randint(0, 256, (3, 50, 40))
        self.assertEqual(get_resize_output_image_size(image, 20, default_to_square=False), (25, 20))

        # Test output size = (size, int(size * width / height)) if size is an int and width <= height
        image = np.random.randint(0, 256, (3, 40, 50))
        self.assertEqual(get_resize_output_image_size(image, 20, default_to_square=False), (20, 25))

        # Test size is resized if longer size > max_size
        image = np.random.randint(0, 256, (3, 50, 40))
        self.assertEqual(get_resize_output_image_size(image, 20, default_to_square=False, max_size=22), (22, 17))

        # Test correct channel dimension is returned if output size if height == 3
        # Defaults to input format - channels first
        image = np.random.randint(0, 256, (3, 18, 97))
        resized_image = resize(image, (3, 20))
        self.assertEqual(resized_image.shape, (3, 3, 20))

        # Defaults to input format - channels last
        image = np.random.randint(0, 256, (18, 97, 3))
        resized_image = resize(image, (3, 20))
        self.assertEqual(resized_image.shape, (3, 20, 3))

        image = np.random.randint(0, 256, (3, 18, 97))
        resized_image = resize(image, (3, 20), data_format="channels_last")
        self.assertEqual(resized_image.shape, (3, 20, 3))

        image = np.random.randint(0, 256, (18, 97, 3))
        resized_image = resize(image, (3, 20), data_format="channels_first")
        self.assertEqual(resized_image.shape, (3, 3, 20))

    def test_resize(self):
        image = np.random.randint(0, 256, (3, 224, 224))

        # Check the channel order is the same by default
        resized_image = resize(image, (30, 40))
        self.assertIsInstance(resized_image, np.ndarray)
        self.assertEqual(resized_image.shape, (3, 30, 40))

        # Check channel order is changed if specified
        resized_image = resize(image, (30, 40), data_format="channels_last")
        self.assertIsInstance(resized_image, np.ndarray)
        self.assertEqual(resized_image.shape, (30, 40, 3))

        # Check PIL.Image.Image is return if return_numpy=False
        resized_image = resize(image, (30, 40), return_numpy=False)
        self.assertIsInstance(resized_image, PIL.Image.Image)
        # PIL size is in (width, height) order
        self.assertEqual(resized_image.size, (40, 30))

    def test_normalize(self):
        image = np.random.randint(0, 256, (224, 224, 3)) / 255

        # Test that exception is raised if inputs are incorrect
        # Not a numpy array image
        with self.assertRaises(ValueError):
            normalize(5, 5, 5)

        # Number of mean values != number of channels
        with self.assertRaises(ValueError):
            normalize(image, mean=(0.5, 0.6), std=1)

        # Number of std values != number of channels
        with self.assertRaises(ValueError):
            normalize(image, mean=1, std=(0.5, 0.6))

        # Test result is correct - output data format is channels_first and normalization
        # correctly computed
        mean = (0.5, 0.6, 0.7)
        std = (0.1, 0.2, 0.3)
        expected_image = ((image - mean) / std).transpose((2, 0, 1))

        normalized_image = normalize(image, mean=mean, std=std, data_format="channels_first")
        self.assertIsInstance(normalized_image, np.ndarray)
        self.assertEqual(normalized_image.shape, (3, 224, 224))
        self.assertTrue(np.allclose(normalized_image, expected_image))

    def test_center_crop(self):
        image = np.random.randint(0, 256, (3, 224, 224))

        # Test that exception is raised if inputs are incorrect
        with self.assertRaises(ValueError):
            center_crop(image, 10)

        # Test result is correct - output data format is channels_first and center crop
        # correctly computed
        expected_image = image[:, 52:172, 82:142].transpose(1, 2, 0)
        cropped_image = center_crop(image, (120, 60), data_format="channels_last")
        self.assertIsInstance(cropped_image, np.ndarray)
        self.assertEqual(cropped_image.shape, (120, 60, 3))
        self.assertTrue(np.allclose(cropped_image, expected_image))

        # Test that image is padded with zeros if crop size is larger than image size
        expected_image = np.zeros((300, 260, 3))
        expected_image[38:262, 18:242, :] = image.transpose((1, 2, 0))
        cropped_image = center_crop(image, (300, 260), data_format="channels_last")
        self.assertIsInstance(cropped_image, np.ndarray)
        self.assertEqual(cropped_image.shape, (300, 260, 3))
        self.assertTrue(np.allclose(cropped_image, expected_image))

    def test_center_to_corners_format(self):
        bbox_center = np.array([[10, 20, 4, 8], [15, 16, 3, 4]])
        expected = np.array([[8, 16, 12, 24], [13.5, 14, 16.5, 18]])
        self.assertTrue(np.allclose(center_to_corners_format(bbox_center), expected))

        # Check that the function and inverse function are inverse of each other
        self.assertTrue(np.allclose(corners_to_center_format(center_to_corners_format(bbox_center)), bbox_center))

    def test_corners_to_center_format(self):
        bbox_corners = np.array([[8, 16, 12, 24], [13.5, 14, 16.5, 18]])
        expected = np.array([[10, 20, 4, 8], [15, 16, 3, 4]])
        self.assertTrue(np.allclose(corners_to_center_format(bbox_corners), expected))

        # Check that the function and inverse function are inverse of each other
        self.assertTrue(np.allclose(center_to_corners_format(corners_to_center_format(bbox_corners)), bbox_corners))

    def test_rgb_to_id(self):
        # test list input
        rgb = [125, 4, 255]
        self.assertEqual(rgb_to_id(rgb), 16712829)
src/transformers/models/layoutlmv3/image_processing_layoutlmv3.py:60:    pil_image = to_pil_image(image)
src/transformers/models/layoutlmv2/image_processing_layoutlmv2.py:59:    pil_image = to_pil_image(image)
src/transformers/image_utils.py:483:            image = self.to_pil_image(image)
src/transformers/image_utils.py:625:            image = self.to_pil_image(image)
src/transformers/image_transforms.py:287:        image = to_pil_image(image)
src/transformers/image_transforms.py:459:        new_image = to_pil_image(new_image)

~~~

**Result 4**

~~~
exit code 0, 0.4s
        image_mean: Optional[Union[float, List[float]]] = None,
        image_std: Optional[Union[float, List[float]]] = None,
    ):
        if do_resize:
            image = self.resize(image, size=size, resample=resample)
        if do_rescale:
            image = self.rescale(image, rescale_factor=rescale_factor)
        if do_normalize:
            image = self.normalize(image, mean=image_mean, std=image_std)
        return image

    def _preprocess_image(
        self,
        image: ImageInput,
        do_resize: bool = None,
        size: Dict[str, int] = None,
        resample: PILImageResampling = None,
        do_rescale: bool = None,
        rescale_factor: float = None,
        do_normalize: bool = None,
        image_mean: Optional[Union[float, List[float]]] = None,
        image_std: Optional[Union[float, List[float]]] = None,
        data_format: Optional[Union[str, ChannelDimension]] = None,
    ) -> np.ndarray:
        """Preprocesses a single image."""
        # All transformations expect numpy arrays.
        image = to_numpy_array(image)
        image = self._preprocess(
            image=image,
            do_resize=do_resize,
            size=size,
            resample=resample,
            do_rescale=do_rescale,
            rescale_factor=rescale_factor,
            do_normalize=do_normalize,
            image_mean=image_mean,
            image_std=image_std,
        )
        if data_format is not None:
            image = to_channel_dimension_format(image, data_format)
        return image

    def _preprocess_mask(
        self,
        segmentation_map: ImageInput,
        do_resize: bool = None,
        size: Dict[str, int] = None,
    ) -> np.ndarray:
        """Preprocesses a single mask."""
        segmentation_map = to_numpy_array(segmentation_map)
        # Add channel dimension if missing - needed for certain transformations
        added_channel_dim = False
        if segmentation_map.ndim == 2:
            added_channel_dim = True
            segmentation_map = segmentation_map[None, ...]
        # TODO: (Amy)
        # Remork segmentation map processing to include reducing labels and resizing which doesn't
        # drop segment IDs > 255.
        segmentation_map = self._preprocess(
            image=segmentation_map,
            do_resize=do_resize,
            resample=PILImageResampling.NEAREST,
            size=size,
            do_rescale=False,
            do_normalize=False,
        )
        # Remove extra channel dimension if added for processing
        if added_channel_dim:
            segmentation_map = segmentation_map.squeeze(0)
        return segmentation_map

    def preprocess(
        self,
        images: ImageInput,
        task_inputs: Optional[List[str]] = None,
        segmentation_maps: Optional[ImageInput] = None,
        instance_id_to_semantic_id: Optional[Dict[int, int]] = None,
        do_resize: Optional[bool] = None,
        size: Optional[Dict[str, int]] = None,
        resample: PILImageResampling = None,
        do_rescale: Optional[bool] = None,
        rescale_factor: Optional[float] = None,
        do_normalize: Optional[bool] = None,
        image_mean: Optional[Union[float, List[float]]] = None,
        image_std: Optional[Union[float, List[float]]] = None,
        ignore_index: Optional[int] = None,
        do_reduce_labels: Optional[bool] = None,
        return_tensors: Optional[Union[str, TensorType]] = None,
        data_format: Union[str, ChannelDimension] = ChannelDimension.FIRST,
        **kwargs,
    ) -> BatchFeature:
        if "pad_and_return_pixel_mask" in kwargs:
            warnings.warn(
                "The `pad_and_return_pixel_mask` argument is deprecated and will be removed in v4.27",
                FutureWarning,
            )
        if "reduce_labels" in kwargs:
            warnings.warn(
                "The `reduce_labels` argument is deprecated and will be removed in a v4.27. Please use"
                " `do_reduce_labels` instead.",
                FutureWarning,
            )
            if do_reduce_labels is not None:
                raise ValueError(
                    "You cannot use both `reduce_labels` and `do_reduce_labels` arguments. Please use"
                    " `do_reduce_labels` instead."
            # Default value
            task_inputs = ["panoptic"]

        do_resize = do_resize if do_resize is not None else self.do_resize
        size = size if size is not None else self.size
        size = get_size_dict(size, default_to_square=False, max_size=self._max_size)
        resample = resample if resample is not None else self.resample
        do_rescale = do_rescale if do_rescale is not None else self.do_rescale
        rescale_factor = rescale_factor if rescale_factor is not None else self.rescale_factor
        do_normalize = do_normalize if do_normalize is not None else self.do_normalize
        image_mean = image_mean if image_mean is not None else self.image_mean
        image_std = image_std if image_std is not None else self.image_std
        ignore_index = ignore_index if ignore_index is not None else self.ignore_index
        do_reduce_labels = do_reduce_labels if do_reduce_labels is not None else self.do_reduce_labels

        if do_resize is not None and size is None:
            raise ValueError("If `do_resize` is True, `size` must be provided.")

        if do_rescale is not None and rescale_factor is None:
            raise ValueError("If `do_rescale` is True, `rescale_factor` must be provided.")

        if do_normalize is not None and (image_mean is None or image_std is None):
            raise ValueError("If `do_normalize` is True, `image_mean` and `image_std` must be provided.")

        if not valid_images(images):
            raise ValueError(
                "Invalid image type. Must be of type PIL.Image.Image, numpy.ndarray, "
                "torch.Tensor, tf.Tensor or jax.ndarray."
            )

        if segmentation_maps is not None and not valid_images(segmentation_maps):
            raise ValueError(
                "Invalid segmentation map type. Must be of type PIL.Image.Image, numpy.ndarray, "
                "torch.Tensor, tf.Tensor or jax.ndarray."
            )

        images = make_list_of_images(images)
        if segmentation_maps is not None:
            segmentation_maps = make_list_of_images(segmentation_maps, expected_ndims=2)

        if segmentation_maps is not None and len(images) != len(segmentation_maps):
            raise ValueError("Images and segmentation maps must have the same length.")

        images = [
            self._preprocess_image(
                image,
                do_resize=do_resize,
                size=size,
                resample=resample,
                do_rescale=do_rescale,
                rescale_factor=rescale_factor,
                do_normalize=do_normalize,
                image_mean=image_mean,
                image_std=image_std,
                data_format=data_format,
            )
            for image in images
        ]

        if segmentation_maps is not None:
            segmentation_maps = [
                self._preprocess_mask(segmentation_map, do_resize, size) for segmentation_map in segmentation_maps
            ]
        encoded_inputs = self.encode_inputs(
            images,
            task_inputs,
            segmentation_maps,
            instance_id_to_semantic_id,
            ignore_index,
            do_reduce_labels,
            return_tensors,
        )
        return encoded_inputs

    # Copied from transformers.models.detr.image_processing_detr.DetrImageProcessor._pad_image
    def _pad_image(
        self,
        image: np.ndarray,
        output_size: Tuple[int, int],
        constant_values: Union[float, Iterable[float]] = 0,
        data_format: Optional[ChannelDimension] = None,
    ) -> np.ndarray:
        """
        Pad an image with zeros to the given size.
        """
        input_height, input_width = get_image_size(image)
        output_height, output_width = output_size

        pad_bottom = output_height - input_height
        pad_right = output_width - input_width
        padding = ((0, pad_bottom), (0, pad_right))
        padded_image = pad(
            image, padding, mode=PaddingMode.CONSTANT, constant_values=constant_values, data_format=data_format
        )
        return padded_image


    return segmentation, segments


# Copied from transformers.models.maskformer.image_processing_maskformer.convert_segmentation_map_to_binary_masks
def convert_segmentation_map_to_binary_masks(
    segmentation_map: "np.ndarray",
    instance_id_to_semantic_id: Optional[Dict[int, int]] = None,
    ignore_index: Optional[int] = None,
    reduce_labels: bool = False,
):
    if reduce_labels and ignore_index is None:
        raise ValueError("If `reduce_labels` is True, `ignore_index` must be provided.")

    if reduce_labels:
        segmentation_map = np.where(segmentation_map == 0, ignore_index, segmentation_map - 1)

    # Get unique ids (class or instance ids based on input)
    all_labels = np.unique(segmentation_map)

    # Drop background label if applicable
    if ignore_index is not None:
        all_labels = all_labels[all_labels != ignore_index]

    # Generate a binary mask for each object instance
    binary_masks = [(segmentation_map == i) for i in all_labels]
    binary_masks = np.stack(binary_masks, axis=0)  # (num_labels, height, width)

    # Convert instance ids to class ids
    if instance_id_to_semantic_id is not None:
        labels = np.zeros(all_labels.shape[0])

        for label in all_labels:
            class_id = instance_id_to_semantic_id[label + 1 if reduce_labels else label]
            labels[all_labels == label] = class_id - 1 if reduce_labels else class_id
    else:
        labels = all_labels

    return binary_masks.astype(np.float32), labels.astype(np.int64)


def get_oneformer_resize_output_image_size(
    image: np.ndarray,
    size: Union[int, Tuple[int, int], List[int], Tuple[int]],
    max_size: Optional[int] = None,
    default_to_square: bool = True,

~~~

#### 6. bash

~~~
cd /testbed; sed -n 15,60p tests/models/oneformer/test_image_processing_oneformer.py; grep -n "def \|class " tests/models/{oneformer,maskformer,mask2former}/test_image_processing_*.py; grep -n "def test_call_with_segmentation_maps" -A75 tests/models/maskformer/test_image_processing_maskformer.py; sed -n 60,175p tests/models/oneformer/test_image_processing_oneformer.py
~~~

**Result 5**

~~~
exit code 0, 0.5s
src/transformers/models/deta/image_processing_deta.py
src/transformers/models/mask2former/image_processing_mask2former.py
src/transformers/models/oneformer/image_processing_oneformer.py
src/transformers/models/detr/image_processing_detr.py
src/transformers/models/yolos/image_processing_yolos.py
src/transformers/models/maskformer/image_processing_maskformer.py
src/transformers/models/conditional_detr/image_processing_conditional_detr.py
src/transformers/models/beit/image_processing_beit.py
src/transformers/models/segformer/image_processing_segformer.py
src/transformers/models/deformable_detr/image_processing_deformable_detr.py
        do_rescale: bool = None,
        rescale_factor: float = None,
        do_normalize: bool = None,
        image_mean: Optional[Union[float, List[float]]] = None,
        image_std: Optional[Union[float, List[float]]] = None,
        data_format: Optional[Union[str, ChannelDimension]] = None,
    ) -> np.ndarray:
        """Preprocesses a single image."""
        # All transformations expect numpy arrays.
        image = to_numpy_array(image)
        image = self._preprocess(
            image=image,
            do_resize=do_resize,
            size=size,
            size_divisor=size_divisor,
            resample=resample,
            do_rescale=do_rescale,
            rescale_factor=rescale_factor,
            do_normalize=do_normalize,
            image_mean=image_mean,
            image_std=image_std,
        )
        if data_format is not None:
            image = to_channel_dimension_format(image, data_format)
        return image

    def _preprocess_mask(
        self,
        segmentation_map: ImageInput,
        do_resize: bool = None,
        size: Dict[str, int] = None,
        size_divisor: int = 0,
    ) -> np.ndarray:
        """Preprocesses a single mask."""
        segmentation_map = to_numpy_array(segmentation_map)
        # Add channel dimension if missing - needed for certain transformations
        added_channel_dim = False
        if segmentation_map.ndim == 2:
            added_channel_dim = True
            segmentation_map = segmentation_map[None, ...]
        # TODO: (Amy)
        # Remork segmentation map processing to include reducing labels and resizing which doesn't
        # drop segment IDs > 255.
        segmentation_map = self._preprocess(
            image=segmentation_map,
            do_resize=do_resize,
            resample=PILImageResampling.NEAREST,
            size=size,
            size_divisor=size_divisor,
            do_rescale=False,
            do_normalize=False,
        )
        # Remove extra channel dimension if added for processing
        if added_channel_dim:
            segmentation_map = segmentation_map.squeeze(0)
        return segmentation_map

    def preprocess(
        self,
        images: ImageInput,
        segmentation_maps: Optional[ImageInput] = None,
        instance_id_to_semantic_id: Optional[Dict[int, int]] = None,
        do_resize: Optional[bool] = None,
        size: Optional[Dict[str, int]] = None,
        size_divisor: Optional[int] = None,
        resample: PILImageResampling = None,
        do_rescale: Optional[bool] = None,
        rescale_factor: Optional[float] = None,
        do_normalize: Optional[bool] = None,
        image_mean: Optional[Union[float, List[float]]] = None,
        image_std: Optional[Union[float, List[float]]] = None,
        ignore_index: Optional[int] = None,
        do_reduce_labels: Optional[bool] = None,
        return_tensors: Optional[Union[str, TensorType]] = None,
        data_format: Union[str, ChannelDimension] = ChannelDimension.FIRST,
        **kwargs,
        rescale_factor: float = None,
        do_normalize: bool = None,
        image_mean: Optional[Union[float, List[float]]] = None,
        image_std: Optional[Union[float, List[float]]] = None,
        data_format: Optional[Union[str, ChannelDimension]] = None,
    ) -> np.ndarray:
        """Preprocesses a single image."""
        # All transformations expect numpy arrays.
        image = to_numpy_array(image)
        image = self._preprocess(
            image=image,
            do_resize=do_resize,
            size=size,
            size_divisor=size_divisor,
            resample=resample,
            do_rescale=do_rescale,
            rescale_factor=rescale_factor,
            do_normalize=do_normalize,
            image_mean=image_mean,
            image_std=image_std,
        )
        if data_format is not None:
            image = to_channel_dimension_format(image, data_format)
        return image

    def _preprocess_mask(
        self,
        segmentation_map: ImageInput,
        do_resize: bool = None,
        size: Dict[str, int] = None,
        size_divisor: int = 0,
    ) -> np.ndarray:
        """Preprocesses a single mask."""
        segmentation_map = to_numpy_array(segmentation_map)
        # Add channel dimension if missing - needed for certain transformations
        added_channel_dim = False
        if segmentation_map.ndim == 2:
            added_channel_dim = True
            segmentation_map = segmentation_map[None, ...]
        # TODO: (Amy)
        # Remork segmentation map processing to include reducing labels and resizing which doesn't
        # drop segment IDs > 255.
        segmentation_map = self._preprocess(
            image=segmentation_map,
            do_resize=do_resize,
            resample=PILImageResampling.NEAREST,
            size=size,
            size_divisor=size_divisor,
            do_rescale=False,
            do_normalize=False,
        )
        # Remove extra channel dimension if added for processing
        if added_channel_dim:
            segmentation_map = segmentation_map.squeeze(0)
        return segmentation_map

    def preprocess(
        self,
        images: ImageInput,
        segmentation_maps: Optional[ImageInput] = None,
        instance_id_to_semantic_id: Optional[Dict[int, int]] = None,
        do_resize: Optional[bool] = None,
        size: Optional[Dict[str, int]] = None,
        size_divisor: Optional[int] = None,
        resample: PILImageResampling = None,
        do_rescale: Optional[bool] = None,
523:def resize_annotation(
524-    annotation: Dict[str, Any],
525-    orig_size: Tuple[int, int],
526-    target_size: Tuple[int, int],
527-    threshold: float = 0.5,
528-    resample: PILImageResampling = PILImageResampling.NEAREST,
529-):
530-    """
531-    Resizes an annotation to a target size.
532-
533-    Args:
534-        annotation (`Dict[str, Any]`):
535-            The annotation dictionary.
536-        orig_size (`Tuple[int, int]`):
537-            The original size of the input image.
538-        target_size (`Tuple[int, int]`):
539-            The target size of the image, as returned by the preprocessing `resize` step.
540-        threshold (`float`, *optional*, defaults to 0.5):
541-            The threshold used to binarize the segmentation masks.
542-        resample (`PILImageResampling`, defaults to `PILImageResampling.NEAREST`):
543-            The resampling filter to use when resizing the masks.
544-    """
545-    ratios = tuple(float(s) / float(s_orig) for s, s_orig in zip(target_size, orig_size))
546-    ratio_height, ratio_width = ratios
547-
548-    new_annotation = {}
549-    new_annotation["size"] = target_size
550-
551-    for key, value in annotation.items():
552-        if key == "boxes":
553-            boxes = value
554-            scaled_boxes = boxes * np.asarray([ratio_width, ratio_height, ratio_width, ratio_height], dtype=np.float32)
555-            new_annotation["boxes"] = scaled_boxes
556-        elif key == "area":
557-            area = value
558-            scaled_area = area * (ratio_width * ratio_height)
559-            new_annotation["area"] = scaled_area
560-        elif key == "masks":
561-            masks = value[:, None]
562-            masks = np.array([resize(mask, target_size, resample=resample) for mask in masks])
563-            masks = masks.astype(np.float32)
564-            masks = masks[:, 0] > threshold
565-            new_annotation["masks"] = masks
566-        elif key == "size":
567-            new_annotation["size"] = target_size
568-        else:
--
907:    def resize_annotation(
908-        self,
909-        annotation,
910-        orig_size,
911-        size,
912-        resample: PILImageResampling = PILImageResampling.NEAREST,
913-    ) -> Dict:
914-        """
915-        Resize the annotation to match the resized image. If size is an int, smaller edge of the mask will be matched
916-        to this number.
917-        """
918-        return resize_annotation(annotation, orig_size=orig_size, target_size=size, resample=resample)
919-
920-    def rescale(
921-        self, image: np.ndarray, rescale_factor: Union[float, int], data_format: Optional[ChannelDimension] = None
922-    ) -> np.ndarray:
923-        """
924-        Rescale the image by the given factor.
925-        """
926-        return rescale(image, rescale_factor, data_format=data_format)
927-
928-    def normalize(
929-        self,
930-        image: np.ndarray,
931-        mean: Union[float, Iterable[float]],
932-        std: Union[float, Iterable[float]],
933-        data_format: Optional[ChannelDimension] = None,
934-    ) -> np.ndarray:
935-        """
936-        Normalize the image with the given mean and standard deviation.
937-        """
938-        return normalize(image, mean=mean, std=std, data_format=data_format)
939-
940-    def normalize_annotation(self, annotation: Dict, image_size: Tuple[int, int]) -> Dict:
941-        """
942-        Normalize the boxes in the annotation from `[top_left_x, top_left_y, bottom_right_x, bottom_right_y]` to
943-        `[center_x, center_y, width, height]` format.
944-        """
945-        return normalize_annotation(annotation, image_size=image_size)
946-
947-    def pad_and_create_pixel_mask(
948-        self,
949-        pixel_values_list: List[ImageInput],
950-        return_tensors: Optional[Union[str, TensorType]] = None,
951-        data_format: Optional[ChannelDimension] = None,
952-    ) -> BatchFeature:

~~~

**Result 6**

~~~
exit code 0, 0.3s


import json
import unittest

import numpy as np
from huggingface_hub import hf_hub_download

from transformers.testing_utils import require_torch, require_vision
from transformers.utils import is_torch_available, is_vision_available

from ...test_image_processing_common import ImageProcessingSavingTestMixin, prepare_image_inputs


if is_torch_available():
    import torch

    if is_vision_available():
        from transformers import OneFormerImageProcessor
        from transformers.models.oneformer.image_processing_oneformer import binary_mask_to_rle
        from transformers.models.oneformer.modeling_oneformer import OneFormerForUniversalSegmentationOutput

if is_vision_available():
    from PIL import Image


def prepare_metadata(class_info_file, repo_path="shi-labs/oneformer_demo"):
    with open(hf_hub_download(repo_path, class_info_file, repo_type="dataset"), "r") as f:
        class_info = json.load(f)
    metadata = {}
    class_names = []
    thing_ids = []
    for key, info in class_info.items():
        metadata[key] = info["name"]
        class_names.append(info["name"])
        if info["isthing"]:
            thing_ids.append(int(key))
    metadata["thing_ids"] = thing_ids
    metadata["class_names"] = class_names
    return metadata


class OneFormerImageProcessorTester(unittest.TestCase):
    def __init__(
        self,
        parent,
tests/models/oneformer/test_image_processing_oneformer.py:41:def prepare_metadata(class_info_file, repo_path="shi-labs/oneformer_demo"):
tests/models/oneformer/test_image_processing_oneformer.py:57:class OneFormerImageProcessorTester(unittest.TestCase):
tests/models/oneformer/test_image_processing_oneformer.py:58:    def __init__(
tests/models/oneformer/test_image_processing_oneformer.py:102:    def prepare_image_processor_dict(self):
tests/models/oneformer/test_image_processing_oneformer.py:117:    def get_expected_values(self, image_inputs, batched=False):
tests/models/oneformer/test_image_processing_oneformer.py:148:    def get_fake_oneformer_outputs(self):
tests/models/oneformer/test_image_processing_oneformer.py:158:class OneFormerImageProcessingTest(ImageProcessingSavingTestMixin, unittest.TestCase):
tests/models/oneformer/test_image_processing_oneformer.py:159:    image_processing_class = OneFormerImageProcessor if (is_vision_available() and is_torch_available()) else None
tests/models/oneformer/test_image_processing_oneformer.py:161:    image_processing_class = image_processing_class
tests/models/oneformer/test_image_processing_oneformer.py:163:    def setUp(self):
tests/models/oneformer/test_image_processing_oneformer.py:167:    def image_processor_dict(self):
tests/models/oneformer/test_image_processing_oneformer.py:170:    def test_image_proc_properties(self):
tests/models/oneformer/test_image_processing_oneformer.py:184:    def test_batch_feature(self):
tests/models/oneformer/test_image_processing_oneformer.py:187:    def test_call_pil(self):
tests/models/oneformer/test_image_processing_oneformer.py:221:    def test_call_numpy(self):
tests/models/oneformer/test_image_processing_oneformer.py:255:    def test_call_pytorch(self):
tests/models/oneformer/test_image_processing_oneformer.py:289:    def test_equivalence_pad_and_create_pixel_mask(self):
tests/models/oneformer/test_image_processing_oneformer.py:319:    def comm_get_image_processor_inputs(
tests/models/oneformer/test_image_processing_oneformer.py:352:    def test_init_without_params(self):
tests/models/oneformer/test_image_processing_oneformer.py:355:    def test_call_with_segmentation_maps(self):
tests/models/oneformer/test_image_processing_oneformer.py:356:        def common(is_instance_map=False, segmentation_type=None):
tests/models/oneformer/test_image_processing_oneformer.py:378:    def test_binary_mask_to_rle(self):
tests/models/oneformer/test_image_processing_oneformer.py:389:    def test_post_process_semantic_segmentation(self):
tests/models/oneformer/test_image_processing_oneformer.py:416:    def test_post_process_instance_segmentation(self):
tests/models/oneformer/test_image_processing_oneformer.py:437:    def test_post_process_panoptic_segmentation(self):
tests/models/maskformer/test_image_processing_maskformer.py:41:class MaskFormerImageProcessingTester(unittest.TestCase):
tests/models/maskformer/test_image_processing_maskformer.py:42:    def __init__(
tests/models/maskformer/test_image_processing_maskformer.py:79:    def prepare_image_processor_dict(self):
tests/models/maskformer/test_image_processing_maskformer.py:92:    def get_expected_values(self, image_inputs, batched=False):
tests/models/maskformer/test_image_processing_maskformer.py:123:    def get_fake_maskformer_outputs(self):
tests/models/maskformer/test_image_processing_maskformer.py:133:class MaskFormerImageProcessingTest(ImageProcessingSavingTestMixin, unittest.TestCase):
tests/models/maskformer/test_image_processing_maskformer.py:134:    image_processing_class = MaskFormerImageProcessor if (is_vision_available() and is_torch_available()) else None
tests/models/maskformer/test_image_processing_maskformer.py:136:    def setUp(self):
tests/models/maskformer/test_image_processing_maskformer.py:140:    def image_processor_dict(self):
tests/models/maskformer/test_image_processing_maskformer.py:143:    def test_image_processor_properties(self):
tests/models/maskformer/test_image_processing_maskformer.py:154:    def test_image_processor_from_dict_with_kwargs(self):
tests/models/maskformer/test_image_processing_maskformer.py:165:    def test_batch_feature(self):
tests/models/maskformer/test_image_processing_maskformer.py:168:    def test_call_pil(self):
tests/models/maskformer/test_image_processing_maskformer.py:200:    def test_call_numpy(self):
tests/models/maskformer/test_image_processing_maskformer.py:233:    def test_call_pytorch(self):
tests/models/maskformer/test_image_processing_maskformer.py:266:    def test_equivalence_pad_and_create_pixel_mask(self):
tests/models/maskformer/test_image_proces
...[5155 characters omitted]...
        inst2class = {}
tests/models/mask2former/test_image_processing_mask2former.py:405:        # verify the class labels
tests/models/mask2former/test_image_processing_mask2former.py:417:    def test_integration_semantic_segmentation(self):
tests/models/mask2former/test_image_processing_mask2former.py:447:        # verify the class labels
tests/models/mask2former/test_image_processing_mask2former.py:459:    def test_integration_panoptic_segmentation(self):
tests/models/mask2former/test_image_processing_mask2former.py:469:        def rgb_to_id(color):
tests/models/mask2former/test_image_processing_mask2former.py:476:        def create_panoptic_map(annotation, segments_info):
tests/models/mask2former/test_image_processing_mask2former.py:483:            inst2class = {segment["id"]: segment["category_id"] for segment in segments_info}
tests/models/mask2former/test_image_processing_mask2former.py:506:        # verify the class labels
tests/models/mask2former/test_image_processing_mask2former.py:524:    def test_binary_mask_to_rle(self):
tests/models/mask2former/test_image_processing_mask2former.py:535:    def test_post_process_semantic_segmentation(self):
tests/models/mask2former/test_image_processing_mask2former.py:549:    def test_post_process_instance_segmentation(self):
tests/models/mask2former/test_image_processing_mask2former.py:573:    def test_post_process_panoptic_segmentation(self):
tests/models/mask2former/test_image_processing_mask2former.py:585:    def test_post_process_label_fusing(self):
336:    def test_call_with_segmentation_maps(self):
337-        def common(is_instance_map=False, segmentation_type=None):
338-            inputs = self.comm_get_image_processing_inputs(
339-                with_segmentation_maps=True, is_instance_map=is_instance_map, segmentation_type=segmentation_type
340-            )
341-
342-            mask_labels = inputs["mask_labels"]
343-            class_labels = inputs["class_labels"]
344-            pixel_values = inputs["pixel_values"]
345-
346-            # check the batch_size
347-            for mask_label, class_label in zip(mask_labels, class_labels):
348-                self.assertEqual(mask_label.shape[0], class_label.shape[0])
349-                # this ensure padding has happened
350-                self.assertEqual(mask_label.shape[1:], pixel_values.shape[2:])
351-
352-        common()
353-        common(is_instance_map=True)
354-        common(is_instance_map=False, segmentation_type="pil")
355-        common(is_instance_map=True, segmentation_type="pil")
356-
357-    def test_integration_instance_segmentation(self):
358-        # load 2 images and corresponding annotations from the hub
359-        repo_id = "nielsr/image-segmentation-toy-data"
360-        image1 = Image.open(
361-            hf_hub_download(repo_id=repo_id, filename="instance_segmentation_image_1.png", repo_type="dataset")
362-        )
363-        image2 = Image.open(
364-            hf_hub_download(repo_id=repo_id, filename="instance_segmentation_image_2.png", repo_type="dataset")
365-        )
366-        annotation1 = Image.open(
367-            hf_hub_download(repo_id=repo_id, filename="instance_segmentation_annotation_1.png", repo_type="dataset")
368-        )
369-        annotation2 = Image.open(
370-            hf_hub_download(repo_id=repo_id, filename="instance_segmentation_annotation_2.png", repo_type="dataset")
371-        )
372-
373-        # get instance segmentations and instance-to-segmentation mappings
374-        def get_instance_segmentation_and_mapping(annotation):
375-            instance_seg = np.array(annotation)[:, :, 1]
376-            class_id_map = np.array(annotation)[:, :, 0]
377-            class_labels = np.unique(class_id_map)
378-
379-            # create mapping between instance IDs and semantic category IDs
380-            inst2class = {}
381-            for label in class_labels:
382-                instance_ids = np.unique(instance_seg[class_id_map == label])
383-                inst2class.update({i: label for i in instance_ids})
384-
385-            return instance_seg, inst2class
386-
387-        instance_seg1, inst2class1 = get_instance_segmentation_and_mapping(annotation1)
388-        instance_seg2, inst2class2 = get_instance_segmentation_and_mapping(annotation2)
389-
390-        # create a image processor
391-        image_processing = MaskFormerImageProcessor(reduce_labels=True, ignore_index=255, size=(512, 512))
392-
393-        # prepare the images and annotations
394-        inputs = image_processing(
395-            [image1, image2],
396-            [instance_seg1, instance_seg2],
397-            instance_id_to_semantic_id=[inst2class1, inst2class2],
398-            return_tensors="pt",
399-        )
400-
401-        # verify the pixel values and pixel mask
402-        self.assertEqual(inputs["pixel_values"].shape, (2, 3, 512, 512))
403-        self.assertEqual(inputs["pixel_mask"].shape, (2, 512, 512))
404-
405-        # verify the class labels
406-        self.assertEqual(len(inputs["class_labels"]), 2)
407-        self.assertTrue(torch.allclose(inputs["class_labels"][0], torch.tensor([30, 55])))
408-        self.assertTrue(torch.allclose(inputs["class_labels"][1], torch.tensor([4, 4, 23, 55])))
409-
410-        # verify the mask labels
411-        self.assertEqual(len(inputs["mask_labels"]), 2)
        parent,
        batch_size=7,
        num_channels=3,
        min_resolution=30,
        max_resolution=400,
        size=None,
        do_resize=True,
        do_normalize=True,
        image_mean=[0.5, 0.5, 0.5],
        image_std=[0.5, 0.5, 0.5],
        num_labels=10,
        do_reduce_labels=False,
        ignore_index=255,
        repo_path="shi-labs/oneformer_demo",
        class_info_file="ade20k_panoptic.json",
        num_text=10,
    ):
        self.parent = parent
        self.batch_size = batch_size
        self.num_channels = num_channels
        self.min_resolution = min_resolution
        self.max_resolution = max_resolution
        self.do_resize = do_resize
        self.size = {"shortest_edge": 32, "longest_edge": 1333} if size is None else size
        self.do_normalize = do_normalize
        self.image_mean = image_mean
        self.image_std = image_std
        self.class_info_file = class_info_file
        self.metadata = prepare_metadata(class_info_file, repo_path)
        self.num_text = num_text
        self.repo_path = repo_path

        # for the post_process_functions
        self.batch_size = 2
        self.num_queries = 10
        self.num_classes = 10
        self.height = 3
        self.width = 4
        self.num_labels = num_labels
        self.do_reduce_labels = do_reduce_labels
        self.ignore_index = ignore_index

    def prepare_image_processor_dict(self):
        return {
            "do_resize": self.do_resize,
            "size": self.size,
            "do_normalize": self.do_normalize,
            "image_mean": self.image_mean,
            "image_std": self.image_std,
            "num_labels": self.num_labels,
            "do_reduce_labels": self.do_reduce_labels,
            "ignore_index": self.ignore_index,
            "class_info_file": self.class_info_file,
            "metadata": self.metadata,
            "num_text": self.num_text,
        }

    def get_expected_values(self, image_inputs, batched=False):
        """
        This function computes the expected height and width when providing images to OneFormerImageProcessor,
        assuming do_resize is set to True with a scalar size.
        """
        if not batched:
            image = image_inputs[0]
            if isinstance(image, Image.Image):
                w, h = image.size
            else:
                h, w = image.shape[1], image.shape[2]
            if w < h:
                expected_height = int(self.size["shortest_edge"] * h / w)
                expected_width = self.size["shortest_edge"]
            elif w > h:
                expected_height = self.size["shortest_edge"]
                expected_width = int(self.size["shortest_edge"] * w / h)
            else:
                expected_height = self.size["shortest_edge"]
                expected_width = self.size["shortest_edge"]

        else:
            expected_values = []
            for image in image_inputs:
                expected_height, expected_width = self.get_expected_values([image])
                expected_values.append((expected_height, expected_width))
            expected_height = max(expected_values, key=lambda item: item[0])[0]
            expected_width = max(expected_values, key=lambda item: item[1])[1]

        return expected_height, expected_width

    def get_fake_oneformer_outputs(self):
        return OneFormerForUniversalSegmentationOutput(
            # +1 for null class
            class_queries_logits=torch.randn((self.batch_size, self.num_queries, self.num_classes + 1)),
            masks_queries_logits=torch.randn((self.batch_size, self.num_queries, self.height, self.width)),
        )


@require_torch
@require_vision
class OneFormerImageProcessingTest(ImageProcessingSavingTestMixin, unittest.TestCase):
    image_processing_class = OneFormerImageProcessor if (is_vision_available() and is_torch_available()) else None
    # only for test_image_processing_common.test_image_proc_to_json_string
    image_processing_class = image_processing_class

    def setUp(self):
        self.image_processing_tester = OneFormerImageProcessorTester(self)

    @property
    def image_processor_dict(self):
        return self.image_processing_tester.prepare_image_processor_dict()

    def test_image_proc_properties(self):
        image_processor = self.image_processing_class(**self.image_processor_dict)
        self.assertTrue(hasattr(image_processor, "image_mean"))
        self.assertTrue(hasattr(image_processor, "image_std"))
        self.assertTrue(hasattr(image_processor, "do_normalize"))
        self.assertTrue(hasattr(image_processor, "do_resize"))

~~~

#### 7. bash

~~~
{
 "command": "cd /testbed; git show 4063fd9cb | head -150; sed -n 385,425p src/transformers/image_utils.py; sed -n 440,475p src/transformers/image_transforms.py; grep -n \"do_reduce_labels\\|reduce_labels\" src/transformers/models/{oneformer,maskformer,mask2former}/image_processing*.py; ls ~/.cache/huggingface/hub 2>/dev/null; python -m pytest -q tests/models/{oneformer,maskformer,mask2former,segformer,beit}/test_image_processing* tests/test_image_transforms.py 2>&1 | tail -60",
 "timeout_s": 900
}
~~~

#### 8. bash

~~~
cd /testbed; grep -n "def prepare_metadata" -A22 src/transformers/models/oneformer/image_processing_oneformer.py; grep -n "def __init__" -A60 src/transformers/models/oneformer/image_processing_oneformer.py; sed -n 1,42p tests/models/segformer/test_image_processing_segformer.py; grep -n "def test_reduce_labels" -B2 -A25 tests/models/{segformer,beit}/test_image_processing*.py; sed -n 300,336p tests/models/maskformer/test_image_processing_maskformer.py; tail -30 tests/models/mask2former/test_image_processing_mask2former.py
~~~

**Result 7**

~~~
exit code 0, 32.1s
commit 4063fd9cba6b72ebfd5c663a307ab9d5ff1a153d
Author: [author removed]
Date:   Tue Mar 7 11:14:09 2023 +0000

    Add check before int casting for PIL conversion (#21969)

    * Add check before int casting for PIL conversion

    * Line length

    * Tidier logic

diff --git a/src/transformers/image_transforms.py b/src/transformers/image_transforms.py
index 0ae19c43c..16016d970 100644
--- a/src/transformers/image_transforms.py
+++ b/src/transformers/image_transforms.py
@@ -131,7 +131,8 @@ def to_pil_image(
             The image to convert to the `PIL.Image` format.
         do_rescale (`bool`, *optional*):
             Whether or not to apply the scaling factor (to make pixel values integers between 0 and 255). Will default
-            to `True` if the image type is a floating type, `False` otherwise.
+            to `True` if the image type is a floating type and casting to `int` would result in a loss of precision,
+            and `False` otherwise.

     Returns:
         `PIL.Image.Image`: The converted image.
@@ -156,9 +157,20 @@ def to_pil_image(
     image = np.squeeze(image, axis=-1) if image.shape[-1] == 1 else image

     # PIL.Image can only store uint8 values, so we rescale the image to be between 0 and 255 if needed.
-    do_rescale = isinstance(image.flat[0], (float, np.float32, np.float64)) if do_rescale is None else do_rescale
+    if do_rescale is None:
+        if np.all(0 <= image) and np.all(image <= 1):
+            do_rescale = True
+        elif np.allclose(image, image.astype(int)):
+            do_rescale = False
+        else:
+            raise ValueError(
+                "The image to be converted to a PIL image contains values outside the range [0, 1], "
+                f"got [{image.min()}, {image.max()}] which cannot be converted to uint8."
+            )
+
     if do_rescale:
         image = rescale(image, 255)
+
     image = image.astype(np.uint8)
     return PIL.Image.fromarray(image)

diff --git a/tests/test_image_transforms.py b/tests/test_image_transforms.py
index 2287fdbf2..0efefc7c8 100644
--- a/tests/test_image_transforms.py
+++ b/tests/test_image_transforms.py
@@ -96,6 +96,11 @@ class ImageTransformsTester(unittest.TestCase):
         # make sure image is correctly rescaled
         self.assertTrue(np.abs(np.asarray(pil_image)).sum() > 0)

+        # Make sure that an exception is raised if image is not in [0, 1]
+        image = np.random.randn(*image_shape).astype(dtype)
+        with self.assertRaises(ValueError):
+            to_pil_image(image)
+
     @require_tf
     def test_to_pil_image_from_tensorflow(self):
         # channels_first

        Args:
            image (`PIL.Image.Image` or `np.ndarray` or `torch.Tensor`):
                The image to expand.
        """
        self._ensure_format_supported(image)

        # Do nothing if PIL image
        if isinstance(image, PIL.Image.Image):
            return image

        if is_torch_tensor(image):
            image = image.unsqueeze(0)
        else:
            image = np.expand_dims(image, axis=0)
        return image

    def normalize(self, image, mean, std, rescale=False):
        """
        Normalizes `image` with `mean` and `std`. Note that this will trigger a conversion of `image` to a NumPy array
        if it's a PIL Image.

        Args:
            image (`PIL.Image.Image` or `np.ndarray` or `torch.Tensor`):
                The image to normalize.
            mean (`List[float]` or `np.ndarray` or `torch.Tensor`):
                The mean (per channel) to use for normalization.
            std (`List[float]` or `np.ndarray` or `torch.Tensor`):
                The standard deviation (per channel) to use for normalization.
            rescale (`bool`, *optional*, defaults to `False`):
                Whether or not to rescale the image to be between 0 and 1. If a PIL image is provided, scaling will
                happen automatically.
        """
        self._ensure_format_supported(image)

        if isinstance(image, PIL.Image.Image):
            image = self.to_numpy_array(image, rescale=True)
        # If the input image is a PIL image, it automatically gets rescaled. If it's another
        # type it may need rescaling.
        elif rescale:
            if isinstance(image, np.ndarray):
    new_shape = image.shape[:-2] + (new_height, new_width)
    new_image = np.zeros_like(image, shape=new_shape)

    # If the image is too small, pad it with zeros
    top_pad = (new_height - orig_height) // 2
    bottom_pad = top_pad + orig_height
    left_pad = (new_width - orig_width) // 2
    right_pad = left_pad + orig_width
    new_image[..., top_pad:bottom_pad, left_pad:right_pad] = image

    top += top_pad
    bottom += top_pad
    left += left_pad
    right += left_pad

    new_image = new_image[..., max(0, top) : min(new_height, bottom), max(0, left) : min(new_width, right)]
    new_image = to_channel_dimension_format(new_image, output_data_format)

    if not return_numpy:
        new_image = to_pil_image(new_image)

    return new_image


def _center_to_corners_format_torch(bboxes_center: "torch.Tensor") -> "torch.Tensor":
    center_x, center_y, width, height = bboxes_center.unbind(-1)
    bbox_corners = torch.stack(
        # top left x, top left y, bottom right x, bottom right y
        [(center_x - 0.5 * width), (center_y - 0.5 * height), (center_x + 0.5 * width), (center_y + 0.5 * height)],
        dim=-1,
    )
    return bbox_corners


def _center_to_corners_format_numpy(bboxes_center: np.ndarray) -> np.ndarray:
    center_x, center_y, width, height = bboxes_center.T
src/transformers/models/oneformer/image_processing_oneformer.py:264:    reduce_labels: bool = False,
src/transformers/models/oneformer/image_processing_oneformer.py:266:    if reduce_labels and ignore_index is None:
src/transformers/models/oneformer/image_processing_oneformer.py:267:        raise ValueError("If `reduce_labels` is True
...[4624 characters omitted]...
cessing_maskformer.py:422:                "The `reduce_labels` argument is deprecated and will be removed in v4.27. Please use "
src/transformers/models/maskformer/image_processing_maskformer.py:423:                "`do_reduce_labels` instead.",
src/transformers/models/maskformer/image_processing_maskformer.py:426:            do_reduce_labels = kwargs.pop("reduce_labels")
src/transformers/models/maskformer/image_processing_maskformer.py:442:        self.do_reduce_labels = do_reduce_labels
src/transformers/models/maskformer/image_processing_maskformer.py:476:    def reduce_labels(self):
src/transformers/models/maskformer/image_processing_maskformer.py:478:            "The `reduce_labels` property is deprecated and will be removed in v4.27. Please use "
src/transformers/models/maskformer/image_processing_maskformer.py:479:            "`do_reduce_labels` instead.",
src/transformers/models/maskformer/image_processing_maskformer.py:482:        return self.do_reduce_labels
src/transformers/models/maskformer/image_processing_maskformer.py:552:        reduce_labels: bool = False,
src/transformers/models/maskformer/image_processing_maskformer.py:555:        reduce_labels = reduce_labels if reduce_labels is not None else self.reduce_labels
src/transformers/models/maskformer/image_processing_maskformer.py:561:            reduce_labels=reduce_labels,
src/transformers/models/maskformer/image_processing_maskformer.py:667:        do_reduce_labels: Optional[bool] = None,
src/transformers/models/maskformer/image_processing_maskformer.py:677:        if "reduce_labels" in kwargs:
src/transformers/models/maskformer/image_processing_maskformer.py:679:                "The `reduce_labels` argument is deprecated and will be removed in v4.27. Please use"
src/transformers/models/maskformer/image_processing_maskformer.py:680:                " `do_reduce_labels` instead.",
src/transformers/models/maskformer/image_processing_maskformer.py:683:            if do_reduce_labels is not None:
src/transformers/models/maskformer/image_processing_maskformer.py:685:                    "Cannot use both `reduce_labels` and `do_reduce_labels`. Please use `do_reduce_labels` instead."
src/transformers/models/maskformer/image_processing_maskformer.py:699:        do_reduce_labels = do_reduce_labels if do_reduce_labels is not None else self.do_reduce_labels
src/transformers/models/maskformer/image_processing_maskformer.py:752:            images, segmentation_maps, instance_id_to_semantic_id, ignore_index, do_reduce_labels, return_tensors
src/transformers/models/maskformer/image_processing_maskformer.py:823:        reduce_labels: bool = False,
src/transformers/models/maskformer/image_processing_maskformer.py:879:        reduce_labels = self.do_reduce_labels if reduce_labels is None else reduce_labels
src/transformers/models/maskformer/image_processing_maskformer.py:897:                    segmentation_map, instance_id, ignore_index=ignore_index, reduce_labels=reduce_labels
src/transformers/models/mask2former/image_processing_mask2former.py:263:    reduce_labels: bool = False,
src/transformers/models/mask2former/image_processing_mask2former.py:265:    if reduce_labels and ignore_index is None:
src/transformers/models/mask2former/image_processing_mask2former.py:266:        raise ValueError("If `reduce_labels` is True, `ignore_index` must be provided.")
src/transformers/models/mask2former/image_processing_mask2former.py:268:    if reduce_labels:
src/transformers/models/mask2former/image_processing_mask2former.py:287:            class_id = instance_id_to_semantic_id[label + 1 if reduce_labels else label]
src/transformers/models/mask2former/image_processing_mask2former.py:288:            labels[all_labels == label] = class_id - 1 if reduce_labels else class_id
src/transformers/models/mask2former/image_processing_mask2former.py:374:        reduce_labels (`bool`, *optional*, defaults to `False`):
src/transformers/models/mask2former/image_processing_mask2former.py:395:        reduce_labels: bool = False,
src/transformers/models/mask2former/image_processing_mask2former.py:431:        self.reduce_labels = reduce_labels
src/transformers/models/mask2former/image_processing_mask2former.py:532:        reduce_labels: bool = False,
src/transformers/models/mask2former/image_processing_mask2former.py:534:        reduce_labels = reduce_labels if reduce_labels is not None else self.reduce_labels
src/transformers/models/mask2former/image_processing_mask2former.py:540:            reduce_labels=reduce_labels,
src/transformers/models/mask2former/image_processing_mask2former.py:646:        reduce_labels: Optional[bool] = None,
src/transformers/models/mask2former/image_processing_mask2former.py:668:        reduce_labels = reduce_labels if reduce_labels is not None else self.reduce_labels
src/transformers/models/mask2former/image_processing_mask2former.py:721:            images, segmentation_maps, instance_id_to_semantic_id, ignore_index, reduce_labels, return_tensors
src/transformers/models/mask2former/image_processing_mask2former.py:792:        reduce_labels: bool = False,
src/transformers/models/mask2former/image_processing_mask2former.py:844:        reduce_labels = self.reduce_labels if reduce_labels is None else reduce_labels
src/transformers/models/mask2former/image_processing_mask2former.py:867:                    segmentation_map, instance_id, ignore_index=ignore_index, reduce_labels=reduce_labels
/usr/local/lib/python3.10/site-packages/huggingface_hub/file_download.py:309: in _request_wrapper
    response = http_backoff(method=method, url=url, **params, retry_on_exceptions=(), retry_on_status_codes=(429,))
/usr/local/lib/python3.10/site-packages/huggingface_hub/utils/_http.py:310: in http_backoff
    response = session.request(method=method, url=url, **kwargs)
/usr/local/lib/python3.10/site-packages/requests/sessions.py:589: in request
    resp = self.send(prep, **send_kwargs)
/usr/local/lib/python3.10/site-packages/requests/sessions.py:703: in send
    r = adapter.send(request, **kwargs)
/usr/local/lib/python3.10/site-packages/huggingface_hub/utils/_http.py:107: in send
    raise OfflineModeIsEnabled(
E   huggingface_hub.errors.OfflineModeIsEnabled: Cannot reach https://huggingface.co/datasets/shi-labs/oneformer_demo/resolve/main/ade20k_panoptic.json: offline mode is enabled. To disable it, please unset the `HF_HUB_OFFLINE` environment variable.

The above exception was the direct cause of the following exception:
tests/models/oneformer/test_image_processing_oneformer.py:88: in __init__
    self.metadata = prepare_metadata(class_info_file, repo_path)
tests/models/oneformer/test_image_processing_oneformer.py:42: in prepare_metadata
    with open(hf_hub_download(repo_path, class_info_file, repo_type="dataset"), "r") as f:
/usr/local/lib/python3.10/site-packages/huggingface_hub/utils/_validators.py:114: in _inner_fn
    return fn(*args, **kwargs)
/usr/local/lib/python3.10/site-packages/huggingface_hub/file_download.py:1010: in hf_hub_download
    return _hf_hub_download_to_cache_dir(
/usr/local/lib/python3.10/site-packages/huggingface_hub/file_download.py:1117: in _hf_hub_download_to_cache_dir
    _raise_on_head_call_error(head_call_error, force_download, local_files_only)
/usr/local/lib/python3.10/site-packages/huggingface_hub/file_download.py:1661: in _raise_on_head_call_error
    raise LocalEntryNotFoundError(
E   huggingface_hub.errors.LocalEntryNotFoundError: An error happened while trying to locate the file on the Hub and we cannot find the requested files in the local cache. Please check your connection and try again or make sure your Internet connection is on.
_ ERROR collecting tests/models/maskformer/test_image_processing_maskformer.py _
/usr/local/lib/python3.10/unittest/case.py:461: in __hash__
    return hash((type(self), self._testMethodName))
E   AttributeError: 'MaskFormerImageProcessingTester' object has no attribute '_testMethodName'
_ ERROR collecting tests/models/mask2former/test_image_processing_mask2former.py _
/usr/local/lib/python3.10/unittest/case.py:461: in __hash__
    return hash((type(self), self._testMethodName))
E   AttributeError: 'Mask2FormerImageProcessingTester' object has no attribute '_testMethodName'
__ ERROR collecting tests/models/segformer/test_image_processing_segformer.py __
/usr/local/lib/python3.10/unittest/case.py:461: in __hash__
    return hash((type(self), self._testMethodName))
E   AttributeError: 'SegformerImageProcessingTester' object has no attribute '_testMethodName'
_______ ERROR collecting tests/models/beit/test_image_processing_beit.py _______
/usr/local/lib/python3.10/unittest/case.py:461: in __hash__
    return hash((type(self), self._testMethodName))
E   AttributeError: 'BeitImageProcessingTester' object has no attribute '_testMethodName'
=============================== warnings summary ===============================
src/transformers/modeling_utils.py:1740
  /testbed/src/transformers/modeling_utils.py:1740: DeprecationWarning: invalid escape sequence '\d'
    reg = re.compile("(.*?)-\d{5}-of-\d{5}")

src/transformers/models/maskformer/modeling_maskformer.py:1244
  /testbed/src/transformers/models/maskformer/modeling_maskformer.py:1244: DeprecationWarning: invalid escape sequence '\e'
    """

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
ERROR tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessorTester
ERROR tests/models/maskformer/test_image_processing_maskformer.py::MaskFormerImageProcessingTester
ERROR tests/models/mask2former/test_image_processing_mask2former.py::Mask2FormerImageProcessingTester
ERROR tests/models/segformer/test_image_processing_segformer.py::SegformerImageProcessingTester
ERROR tests/models/beit/test_image_processing_beit.py::BeitImageProcessingTester
!!!!!!!!!!!!!!!!!!! Interrupted: 5 errors during collection !!!!!!!!!!!!!!!!!!!!
2 warnings, 5 errors in 9.98s

~~~

**Result 8**

~~~
exit code 0, 1.2s
324:def prepare_metadata(repo_path, class_info_file):
325-    with open(hf_hub_download(repo_path, class_info_file, repo_type="dataset"), "r") as f:
326-        class_info = json.load(f)
327-    metadata = {}
328-    class_names = []
329-    thing_ids = []
330-    for key, info in class_info.items():
331-        metadata[key] = info["name"]
332-        class_names.append(info["name"])
333-        if info["isthing"]:
334-            thing_ids.append(int(key))
335-    metadata["thing_ids"] = thing_ids
336-    metadata["class_names"] = class_names
337-    return metadata
338-
339-
340-class OneFormerImageProcessor(BaseImageProcessor):
341-    r"""
342-    Constructs a OneFormer image processor. The image processor can be used to prepare image(s), task input(s) and
343-    optional text inputs and targets for the model.
344-
345-    This image processor inherits from [`BaseImageProcessor`] which contains most of the main methods. Users should
346-    refer to this superclass for more information regarding those methods.
393:    def __init__(
394-        self,
395-        do_resize: bool = True,
396-        size: Dict[str, int] = None,
397-        resample: PILImageResampling = PILImageResampling.BILINEAR,
398-        do_rescale: bool = True,
399-        rescale_factor: float = 1 / 255,
400-        do_normalize: bool = True,
401-        image_mean: Union[float, List[float]] = None,
402-        image_std: Union[float, List[float]] = None,
403-        ignore_index: Optional[int] = None,
404-        do_reduce_labels: bool = False,
405-        repo_path: str = "shi-labs/oneformer_demo",
406-        class_info_file: str = None,
407-        num_text: Optional[int] = None,
408-        **kwargs,
409-    ):
410-        if "max_size" in kwargs:
411-            self._max_size = kwargs.pop("max_size")
412-        else:
413-            self._max_size = 1333
414-
415-        size = size if size is not None else {"shortest_edge": 800, "longest_edge": self._max_size}
416-        size = get_size_dict(size, max_size=self._max_size, default_to_square=False)
417-
418-        if "reduce_labels" in kwargs:
419-            warnings.warn(
420-                "The `reduce_labels` argument is deprecated and will be removed in v4.27. "
421-                "Please use `do_reduce_labels` instead.",
422-                FutureWarning,
423-            )
424-            do_reduce_labels = kwargs.pop("reduce_labels")
425-
426-        super().__init__(**kwargs)
427-        self.do_resize = do_resize
428-        self.size = size
429-        self.resample = resample
430-        self.do_rescale = do_rescale
431-        self.rescale_factor = rescale_factor
432-        self.do_normalize = do_normalize
433-        self.image_mean = image_mean if image_mean is not None else IMAGENET_DEFAULT_MEAN
434-        self.image_std = image_std if image_std is not None else IMAGENET_DEFAULT_STD
435-        self.ignore_index = ignore_index
436-        self.do_reduce_labels = do_reduce_labels
437-        self.class_info_file = class_info_file
438-        self.repo_path = repo_path
439-        self.metadata = prepare_metadata(repo_path, class_info_file)
440-        self.num_text = num_text
441-
442-    def resize(
443-        self,
444-        image: np.ndarray,
445-        size: Dict[str, int],
446-        resample: PILImageResampling = PILImageResampling.BILINEAR,
447-        data_format=None,
448-        **kwargs,
449-    ) -> np.ndarray:
450-        """
451-        Resize the image to the given size. Size can be min_size (scalar) or `(height, width)` tuple. If size is an
452-        int, smaller edge of the image will be matched to this number.
453-        """
# coding=utf-8
# Copyright 2021 HuggingFace Inc.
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

import numpy as np
from datasets import load_dataset

from transformers.testing_utils import require_torch, require_vision
from transformers.utils import is_torch_available, is_vision_available

from ...test_image_processing_common import ImageProcessingSavingTestMixin, prepare_image_inputs


if is_torch_available():
    import torch

if is_vision_available():
    from PIL import Image

    from transformers import SegformerImageProcessor


class SegformerImageProcessingTester(unittest.TestCase):
    def __init__(
        self,
        parent,
        batch_size=7,
        num_channels=3,
tests/models/segformer/test_image_processing_segformer.py-329-        self.assertTrue(encoding["labels"].max().item() <= 255)
tests/models/segformer/test_image_processing_segformer.py-330-
tests/models/segformer/test_image_processing_segformer.py:331:    def test_reduce_labels(self):
tests/models/segformer/test_image_processing_segformer.py-332-        # Initialize image_processing
tests/models/segformer/test_image_processing_segformer.py-333-        image_processing = self.image_processing_class(**self.image_processor_dict)
tests/models/segformer/test_image_processing_segformer.py-334-
tests/models/segformer/test_image_processing_segformer.py-335-        # ADE20k has 150 classes, and the background is included, so labels should be between 0 and 150
tests/models/segformer/test_image_processing_segformer.py-336-        image, map = prepare_semantic_single_inputs()
tests/models/segformer/test_image_processing_segformer.py-337-        encoding = image_processing(image, map, return_tensors="pt")
tests/models/segformer/test_image_processing_segformer.py-338-        self.assertTrue(encoding["labels"].min().item() >= 0)
tests/models/segformer/test_image_processing_segformer.py-339-        self.assertTrue(encoding["labels"].max().item() <= 150)
tests/models/segformer/test_image_processing_segformer.py-340-
tests/models/segformer/test_image_processing_segformer.py-341-        image_processing.do_reduce_labels = True
tests/models/segformer/test_image_processing_segformer.py-342-        encoding = image_processing(image, map, return_tensors="pt")
tests/models/segformer/test_image_processing_segformer.py-343-        self.assertTrue(encoding["labels"].min().item() >= 0)
tests/models/segformer/test_image_processing_segformer.py-344-        self.assertTrue(encoding["labels"].max().item() <= 255)
--
tests/models/beit/test_image_processing_beit.py-343-        self.assertTrue(encoding["labels"].max().item() <= 255)
tests/models/beit/test_image_processing_beit.py-344-
tests/models/beit/test_image_processing_beit.py:345:    def test_reduce_labels(self):
tests/models/beit/test_image_processing_beit.py-346-        # Initialize image_processing
tests/models/beit/test_image_processing_beit.py-347-        image_processing = self.image_processing_class(**self.image_processor_dict)
tests/models/beit/test_image_processing_beit.py-348-
tests/models/beit/test_image_processing_beit.py-349-        # ADE20k has 150 classes, and the background is included, so labels should be between 0 and 150
tests/models/beit/test_image_processing_beit.py-350-        image, map = prepare_semantic_single_inputs()
tests/models/beit/test_image_processing_beit.py-351-        encoding = image_processing(image, map, return_tensors="pt")
tests/models/beit/test_image_processing_beit.py-352-        self.assertTrue(encoding["labels"].min().item() >= 0)
tests/models/beit/test_image_processing_beit.py-353-        self.assertTrue(encoding["labels"].max().item() <= 150)
tests/models/beit/test_image_processing_beit.py-354-
tests/models/beit/test_image_processing_beit.py-355-        image_processing.do_reduce_labels = True
tests/models/beit/test_image_processing_beit.py-356-        encoding = image_processing(image, map, return_tensors="pt")
tests/models/beit/test_image_processing_beit.py-357-        self.assertTrue(encoding["labels"].min().item() >= 0)
tests/models/beit/test_image_processing_beit.py-358-        self.assertTrue(encoding["labels"].max().item() <= 255)
                labels_expanded = list(range(num_labels)) * 2
                instance_id_to_semantic_id = {
                    instance_id: label_id for instance_id, label_id in enumerate(labels_expanded)
                }
            annotations = [
                np.random.randint(0, high * 2, (img.size[1], img.size[0])).astype(np.uint8) for img in image_inputs
            ]
            if segmentation_type == "pil":
                annotations = [Image.fromarray(annotation) for annotation in annotations]

        inputs = image_processing(
            image_inputs,
            annotations,
            return_tensors="pt",
            instance_id_to_semantic_id=instance_id_to_semantic_id,
            pad_and_return_pixel_mask=True,
        )

        return inputs

    def test_init_without_params(self):
        pass

    def test_with_size_divisor(self):
        size_divisors = [8, 16, 32]
        weird_input_sizes = [(407, 802), (582, 1094)]
        for size_divisor in size_divisors:
            image_processor_dict = {**self.image_processor_dict, **{"size_divisor": size_divisor}}
            image_processing = self.image_processing_class(**image_processor_dict)
            for weird_input_size in weird_input_sizes:
                inputs = image_processing([np.ones((3, *weird_input_size))], return_tensors="pt")
                pixel_values = inputs["pixel_values"]
                # check if divisible
                self.assertTrue((pixel_values.shape[-1] % size_divisor) == 0)
                self.assertTrue((pixel_values.shape[-2] % size_divisor) == 0)

    def test_call_with_segmentation_maps(self):
            self.assertTrue("segments_info" in el)
            self.assertEqual(type(el["segments_info"]), list)
            self.assertEqual(el["segmentation"].shape, (384, 384))

    def test_post_process_label_fusing(self):
        image_processor = self.image_processing_class(num_labels=self.image_processor_tester.num_classes)
        outputs = self.image_processor_tester.get_fake_mask2former_outputs()

        segmentation = image_processor.post_process_panoptic_segmentation(
            outputs, threshold=0, mask_threshold=0, overlap_mask_area_threshold=0
        )
        unfused_segments = [el["segments_info"] for el in segmentation]

        fused_segmentation = image_processor.post_process_panoptic_segmentation(
            outputs, threshold=0, mask_threshold=0, overlap_mask_area_threshold=0, label_ids_to_fuse={1}
        )
        fused_segments = [el["segments_info"] for el in fused_segmentation]

        for el_unfused, el_fused in zip(unfused_segments, fused_segments):
            if len(el_unfused) == 0:
                self.assertEqual(len(el_unfused), len(el_fused))
                continue

            # Get number of segments to be fused
            fuse_targets = [1 for el in el_unfused if el["label_id"] in {1}]
            num_to_fuse = 0 if len(fuse_targets) == 0 else sum(fuse_targets) - 1
            # Expected number of segments after fusing
            expected_num_segments = max([el["id"] for el in el_unfused]) - num_to_fuse
            num_segments_fused = max([el["id"] for el in el_fused])
            self.assertEqual(num_segments_fused, expected_num_segments)

~~~

#### 9. edit

~~~
{
 "path": "/testbed/tests/test_image_transforms.py",
 "old": "            to_pil_image(image)\n\n    @require_tf\n    def test_to_pil_image_from_tensorflow(self):",
 "new": "            to_pil_image(image)\n\n    @parameterized.expand(\n        [\n            (\"bool\", bool),\n            (\"uint8\", np.uint8),\n            (\"int32\", np.int32),\n            (\"int64\", np.int64),\n            (\"float32\", np.float32),\n            (\"float64\", np.float64),\n        ]\n    )\n    @require_vision\n    def test_to_pil_image_from_mask(self, name, dtype):\n        # Make sure a mask with only 0 and 1 (or only one of them) keeps its values\n        binary_mask = np.array([[0, 1, 1, 0], [1, 0, 0, 1], [0, 0, 1, 1]])\n        for mask in (binary_mask, np.zeros_like(binary_mask), np.ones_like(binary_mask)):\n            pil_image = to_pil_image(mask[None, ...].astype(dtype))\n            self.assertIsInstance(pil_image, PIL.Image.Image)\n            self.assertEqual(pil_image.size, (4, 3))\n            np.testing.assert_array_equal(np.asarray(pil_image), mask)\n\n        # Rescaling can still be requested explicitly\n        pil_image = to_pil_image(binary_mask[None, ...].astype(dtype), do_rescale=True)\n        np.testing.assert_array_equal(np.asarray(pil_image), binary_mask * 255)\n\n    @require_vision\n    def test_to_pil_image_rescales_fractional_values(self):\n        image = np.array([[0.0, 0.2], [0.6, 1.0]], dtype=np.float64)[None, ...]\n        np.testing.assert_array_equal(np.asarray(to_pil_image(image)), [[0, 51], [153, 255]])\n\n    @require_torch\n    def test_to_pil_image_from_torch_mask(self):\n        mask = torch.tensor([[0, 1, 1], [1, 0, 0]], dtype=torch.long)\n        np.testing.assert_array_equal(np.asarray(to_pil_image(mask[None, ...])), mask.numpy())\n\n    @require_tf\n    def test_to_pil_image_from_tensorflow(self):"
}
~~~

**Result 9**

~~~
Edited /testbed/tests/test_image_transforms.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "/testbed/tests/test_image_transforms.py",
 "old": "        self.assertEqual(resized_image.size, (40, 30))\n\n    def test_normalize(self):",
 "new": "        self.assertEqual(resized_image.size, (40, 30))\n\n        # Check a binary mask is still a binary mask after resizing\n        mask = np.zeros((1, 20, 20), dtype=np.int64)\n        mask[:, :, 10:] = 1\n        resized_mask = resize(mask, (10, 10), resample=PIL.Image.NEAREST)\n        self.assertEqual(resized_mask.shape, (1, 10, 10))\n        np.testing.assert_array_equal(resized_mask, mask[:, ::2, ::2])\n\n    def test_normalize(self):"
}
~~~

**Result 10**

~~~
Edited /testbed/tests/test_image_transforms.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/tests/models/maskformer/test_image_processing_maskformer.py",
 "old": "    def test_integration_instance_segmentation(self):",
 "new": "    def test_call_with_binary_segmentation_maps(self):\n        image = np.random.randint(0, 255, (3, 64, 64))\n        segmentation_map = torch.zeros((64, 64), dtype=torch.long)\n        segmentation_map[:, 32:] = 1\n\n        # semantic map: the labels are kept\n        image_processor = self.image_processing_class(size=(32, 32), ignore_index=255)\n        inputs = image_processor([image], segmentation_maps=[segmentation_map], return_tensors=\"pt\")\n        self.assertEqual(inputs[\"class_labels\"][0].tolist(), [0, 1])\n        self.assertTrue(torch.all(inputs[\"mask_labels\"][0][1][:, 16:] == 1))\n        self.assertTrue(torch.all(inputs[\"mask_labels\"][0][1][:, :16] == 0))\n\n        # instance map with reduced labels: 0 is ignored, instance 1 is mapped to its class\n        image_processor = self.image_processing_class(size=(32, 32), ignore_index=255, do_reduce_labels=True)\n        inputs = image_processor(\n            [image],\n            segmentation_maps=[segmentation_map],\n            instance_id_to_semantic_id={1: 4},\n            return_tensors=\"pt\",\n        )\n        self.assertEqual(inputs[\"class_labels\"][0].tolist(), [3])\n        self.assertEqual(inputs[\"mask_labels\"][0].sum().item(), 32 * 16)\n\n    def test_integration_instance_segmentation(self):"
}
~~~

**Result 11**

~~~
Edited /testbed/tests/models/maskformer/test_image_processing_maskformer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "/testbed/tests/models/mask2former/test_image_processing_mask2former.py",
 "old": "    def test_integration_instance_segmentation(self):",
 "new": "    def test_call_with_binary_segmentation_maps(self):\n        image = np.random.randint(0, 255, (3, 64, 64))\n        segmentation_map = torch.zeros((64, 64), dtype=torch.long)\n        segmentation_map[:, 32:] = 1\n\n        # semantic map: the labels are kept\n        image_processor = self.image_processing_class(size=(32, 32), ignore_index=255)\n        inputs = image_processor([image], segmentation_maps=[segmentation_map], return_tensors=\"pt\")\n        self.assertEqual(inputs[\"class_labels\"][0].tolist(), [0, 1])\n        self.assertTrue(torch.all(inputs[\"mask_labels\"][0][1][:, 16:] == 1))\n        self.assertTrue(torch.all(inputs[\"mask_labels\"][0][1][:, :16] == 0))\n\n        # instance map with reduced labels: 0 is ignored, instance 1 is mapped to its class\n        image_processor = self.image_processing_class(size=(32, 32), ignore_index=255, reduce_labels=True)\n        inputs = image_processor(\n            [image],\n            segmentation_maps=[segmentation_map],\n            instance_id_to_semantic_id={1: 4},\n            return_tensors=\"pt\",\n        )\n        self.assertEqual(inputs[\"class_labels\"][0].tolist(), [3])\n        self.assertEqual(inputs[\"mask_labels\"][0].sum().item(), 32 * 16)\n\n    def test_integration_instance_segmentation(self):"
}
~~~

**Result 12**

~~~
Edited /testbed/tests/models/mask2former/test_image_processing_mask2former.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "/testbed/tests/models/oneformer/test_image_processing_oneformer.py",
 "old": "    def test_binary_mask_to_rle(self):",
 "new": "    def test_call_with_binary_segmentation_maps(self):\n        image_processor = self.image_processing_class(**self.image_processor_dict)\n        image = np.random.randint(0, 255, (3, 512, 512))\n        # segmentation map with only 0 and 1\n        segmentation_map = torch.randint(0, 2, (512, 512), dtype=torch.long)\n\n        inputs = image_processor(\n            [image],\n            task_inputs=[\"panoptic\"],\n            segmentation_maps=[segmentation_map],\n            return_tensors=\"pt\",\n            instance_id_to_semantic_id={1: 4},\n            do_reduce_labels=True,\n            ignore_index=None,\n        )\n        self.assertEqual(inputs[\"class_labels\"][0].tolist(), [3])\n        self.assertEqual(inputs[\"mask_labels\"][0].unique().tolist(), [0, 1])\n\n        # semantic map without reduced labels: the labels are kept\n        inputs = image_processor(\n            [image], task_inputs=[\"semantic\"], segmentation_maps=[segmentation_map], return_tensors=\"pt\"\n        )\n        self.assertEqual(inputs[\"class_labels\"][0].tolist(), [0, 1])\n\n    def test_binary_mask_to_rle(self):"
}
~~~

**Result 13**

~~~
Edited /testbed/tests/models/oneformer/test_image_processing_oneformer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; mkdir -p /tmp/t; cat > /tmp/t/run.py <<'E'\n# run test files offline, with a local stand-in for the OneFormer class info file\nimport json, sys, pytest, huggingface_hub\norig = huggingface_hub.hf_hub_download\njson.dump({str(i): {\"name\": f\"c{i}\", \"isthing\": i % 2} for i in range(150)}, open(\"/tmp/t/info.json\", \"w\"))\ndef fake(repo_id, filename=None, *a, **k):\n    if filename == \"ade20k_panoptic.json\": return \"/tmp/t/info.json\"\n    return orig(repo_id, filename, *a, **k)\nhuggingface_hub.hf_hub_download = fake\nsys.path.insert(0, \"/testbed\")\nsys.exit(pytest.main(sys.argv[1:]))\nE\ncat > /tmp/t/all.sh <<'E'\ncd /testbed\npython /tmp/t/run.py -q --tb=line -p no:cacheprovider tests/test_image_transforms.py tests/utils/test_image_utils.py $(for f in $(ls tests/models/*/test_image_processing_*.py); do grep -oP '^class \\K\\w+(?=\\(.*Mixin)' $f | sed \"s#^#$f::#\"; done) 2>&1 | grep -E \"^(FAILED|ERROR)|passed|failed\" | cut -c1-220\nE\nbash /tmp/t/all.sh | sort > /tmp/t/before; cat /tmp/t/before",
 "timeout_s": 1800
}
~~~

**Result 14**

~~~
exit code 0, 22.2s
25 failed, 448 passed, 37 skipped, 24 warnings in 11.44s
FAILED tests/models/beit/test_image_processing_beit.py::BeitImageProcessingTest::test_call_segmentation_maps
FAILED tests/models/beit/test_image_processing_beit.py::BeitImageProcessingTest::test_reduce_labels
FAILED tests/models/mask2former/test_image_processing_mask2former.py::Mask2FormerImageProcessingTest::test_call_with_binary_segmentation_maps
FAILED tests/models/mask2former/test_image_processing_mask2former.py::Mask2FormerImageProcessingTest::test_integration_instance_segmentation
FAILED tests/models/mask2former/test_image_processing_mask2former.py::Mask2FormerImageProcessingTest::test_integration_panoptic_segmentation
FAILED tests/models/mask2former/test_image_processing_mask2former.py::Mask2FormerImageProcessingTest::test_integration_semantic_segmentation
FAILED tests/models/maskformer/test_image_processing_maskformer.py::MaskFormerImageProcessingTest::test_call_with_binary_segmentation_maps
FAILED tests/models/maskformer/test_image_processing_maskformer.py::MaskFormerImageProcessingTest::test_integration_instance_segmentation
FAILED tests/models/maskformer/test_image_processing_maskformer.py::MaskFormerImageProcessingTest::test_integration_panoptic_segmentation
FAILED tests/models/maskformer/test_image_processing_maskformer.py::MaskFormerImageProcessingTest::test_integration_semantic_segmentation
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_call_with_binary_segmentation_maps
FAILED tests/models/segformer/test_image_processing_segformer.py::SegformerImageProcessingTest::test_call_segmentation_maps
FAILED tests/models/segformer/test_image_processing_segformer.py::SegformerImageProcessingTest::test_reduce_labels
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_resize - A...
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_from_mask_0_bool
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_from_mask_1_uint8
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_from_mask_2_int32
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_from_mask_3_int64
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_from_mask_4_float32
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_from_mask_5_float64
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_from_torch_mask
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_exif_transpose
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_l - Co...
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_la - C...
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_rgba

~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/transformers/image_transforms.py",
 "old": "        if np.all(0 <= image) and np.all(image <= 1):\n            do_rescale = True\n        elif np.allclose(image, image.astype(int)):\n            do_rescale = False\n        else:",
 "new": "        # Integer values are kept as is, whatever their dtype and range. In particular, this makes sure a segmentation\n        # map with only 0 and 1 isn't mistaken for an image with pixel values between 0 and 1.\n        if np.allclose(image, image.astype(int)):\n            do_rescale = False\n        elif np.all(0 <= image) and np.all(image <= 1):\n            do_rescale = True\n        else:"
}
~~~

**Result 15**

~~~
Edited /testbed/src/transformers/image_transforms.py (1 replacement(s)).
~~~

#### 16. bash

~~~
{
 "command": "bash /tmp/t/all.sh | sort > /tmp/t/after; diff /tmp/t/before /tmp/t/after; cd /testbed; python /tmp/t/run.py -q --tb=short -p no:cacheprovider tests/models/*/test_image_processing_*.py -k \"binary_seg\" --continue-on-collection-errors 2>&1 | grep -E \"^E  |passed\" | sort | uniq -c| tail; git diff src; git status --short",
 "timeout_s": 1800
}
~~~

**Result 16**

~~~
exit code 0, 25.6s
1c1
< 25 failed, 448 passed, 37 skipped, 24 warnings in 11.44s
---
> 14 failed, 459 passed, 37 skipped, 24 warnings in 9.27s
4d3
< FAILED tests/models/mask2former/test_image_processing_mask2former.py::Mask2FormerImageProcessingTest::test_call_with_binary_segmentation_maps
8d6
< FAILED tests/models/maskformer/test_image_processing_maskformer.py::MaskFormerImageProcessingTest::test_call_with_binary_segmentation_maps
12d9
< FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_call_with_binary_segmentation_maps
15,22d11
< FAILED tests/test_image_transforms.py::ImageTransformsTester::test_resize - A...
< FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_from_mask_0_bool
< FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_from_mask_1_uint8
< FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_from_mask_2_int32
< FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_from_mask_3_int64
< FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_from_mask_4_float32
< FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_from_mask_5_float64
< FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_from_torch_mask
      1 E   AttributeError: 'MobileViTImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'OneFormerImageProcessorTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'OwlViTImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'PoolFormerImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'SegformerImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'Swin2SRImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'ViTImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'VideoMAEImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'ViltImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'YolosImageProcessingTester' object has no attribute '_testMethodName'
diff --git a/src/transformers/image_transforms.py b/src/transformers/image_transforms.py
index 16016d970..864f3fbf6 100644
--- a/src/transformers/image_transforms.py
+++ b/src/transformers/image_transforms.py
@@ -158,10 +158,12 @@ def to_pil_image(

     # PIL.Image can only store uint8 values, so we rescale the image to be between 0 and 255 if needed.
     if do_rescale is None:
-        if np.all(0 <= image) and np.all(image <= 1):
-            do_rescale = True
-        elif np.allclose(image, image.astype(int)):
+        # Integer values are kept as is, whatever their dtype and range. In particular, this makes sure a segmentation
+        # map with only 0 and 1 isn't mistaken for an image with pixel values between 0 and 1.
+        if np.allclose(image, image.astype(int)):
             do_rescale = False
+        elif np.all(0 <= image) and np.all(image <= 1):
+            do_rescale = True
         else:
             raise ValueError(
                 "The image to be converted to a PIL image contains values outside the range [0, 1], "
 M src/transformers/image_transforms.py
 M tests/models/mask2former/test_image_processing_mask2former.py
 M tests/models/maskformer/test_image_processing_maskformer.py
 M tests/models/oneformer/test_image_processing_oneformer.py
 M tests/test_image_transforms.py

~~~

**Assistant**

~~~
Segmentation maps that contain only 0 and 1 now keep their values through resizing, so the `KeyError: 255` from the issue is gone. The fix covers OneFormer, MaskFormer and Mask2Former, plus every other processor that uses the shared `resize`.

**Cause:** `resize` calls `to_pil_image` in `src/transformers/image_transforms.py`. That function treated any array with all values between 0 and 1 as a normalised image and multiplied it by 255. A 0/1 mask therefore became 0/255.

**Fix:** `to_pil_image` now checks first whether the values are whole numbers, and if so leaves them alone. Only fractional values between 0 and 1 are scaled up. This matches what the docstring already said, and passing `do_rescale` explicitly works as before.

**Behaviour change:** a float image made up only of exact 0.0 and 1.0 values, such as pure black and white, is also no longer scaled by default. Pass `do_rescale=True` to `to_pil_image` if you want that.

**Tests:** I added these, and they failed before the fix and pass now:
- 0/1, all-zero and all-one masks in several dtypes, plus a torch mask
- resizing a binary mask
- binary segmentation maps for the three processors, with the OneFormer test using the issue's own call arguments

I ran the image-transform, image-utils and image-processor tests before and after. The only difference is that the new tests now pass. 14 existing tests fail both before and after; they load images or datasets from the network, which isn't available here.

The OneFormer tests also need a class-info file from the Hub, so I ran them with a local stand-in for it.

**Not changed:** segment IDs above 255 are still cut off during resizing, which the code already marks as a separate TODO.
~~~

Session completed.
