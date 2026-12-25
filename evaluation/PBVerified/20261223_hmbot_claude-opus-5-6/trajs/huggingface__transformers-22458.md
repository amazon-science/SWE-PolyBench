# huggingface__transformers-22458

Local evaluation result: resolved.

Submitted patch SHA-256: `53f0c3669ddd2b0d2bb3e7b193e5f9d350ac96c9e8fb1b92296e891a68281097`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3 && git status --short && cat src/transformers/image_transforms.py | sed -n 1,420p && cat src/transformers/models/vit/image_processing_vit.py
~~~

#### 2. bash

~~~
cd /testbed && grep -rn "to_pil_image\|do_rescale=\|ToPILImage" src/transformers --include=*.py | grep -v "do_rescale=do_rescale" ; cat tests/test_image_transforms.py | sed -n 1,330p; git log --oneline -8 -- src/transformers/image_transforms.py
~~~

**Result 1**

~~~
exit code 0, 2.6s
cd73b9a8c Update: ignore padding support for TransfoXL training when n_clusters==0 (#22457)
2194943a3 Pin ruff (#22455)
4c295a265 Update release instructions (#22454)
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

    # PIL.Image can only store uint8 values so we rescale the image to be between 0 and 255 if needed.
    if do_rescale is None:
        if image.dtype == np.uint8:
            do_rescale = False
        elif np.allclose(image, image.astype(int)):
            if np.all(0 <= image) and np.all(image <= 255):
                do_rescale = False
            else:
                raise ValueError(
                    "The image to be converted to a PIL image contains values outside the range [0
...[14569 characters omitted]...
_std` parameter in the `preprocess` method.
    """

    model_input_names = ["pixel_values"]

    def __init__(
        self,
        do_resize: bool = True,
        size: Optional[Dict[str, int]] = None,
        resample: PILImageResampling = PILImageResampling.BILINEAR,
        do_rescale: bool = True,
        rescale_factor: Union[int, float] = 1 / 255,
        do_normalize: bool = True,
        image_mean: Optional[Union[float, List[float]]] = None,
        image_std: Optional[Union[float, List[float]]] = None,
        **kwargs,
    ) -> None:
        super().__init__(**kwargs)
        size = size if size is not None else {"height": 224, "width": 224}
        size = get_size_dict(size)
        self.do_resize = do_resize
        self.do_rescale = do_rescale
        self.do_normalize = do_normalize
        self.size = size
        self.resample = resample
        self.rescale_factor = rescale_factor
        self.image_mean = image_mean if image_mean is not None else IMAGENET_STANDARD_MEAN
        self.image_std = image_std if image_std is not None else IMAGENET_STANDARD_STD

    def resize(
        self,
        image: np.ndarray,
        size: Dict[str, int],
        resample: PILImageResampling = PILImageResampling.BILINEAR,
        data_format: Optional[Union[str, ChannelDimension]] = None,
        **kwargs,
    ) -> np.ndarray:
        """
        Resize an image to `(size["height"], size["width"])`.

        Args:
            image (`np.ndarray`):
                Image to resize.
            size (`Dict[str, int]`):
                Dictionary in the format `{"height": int, "width": int}` specifying the size of the output image.
            resample:
                `PILImageResampling` filter to use when resizing the image e.g. `PILImageResampling.BILINEAR`.
            data_format (`ChannelDimension` or `str`, *optional*):
                The channel dimension format for the output image. If unset, the channel dimension format of the input
                image is used. Can be one of:
                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.

        Returns:
            `np.ndarray`: The resized image.
        """
        size = get_size_dict(size)
        if "height" not in size or "width" not in size:
            raise ValueError(f"The `size` dictionary must contain the keys `height` and `width`. Got {size.keys()}")
        return resize(
            image, size=(size["height"], size["width"]), resample=resample, data_format=data_format, **kwargs
        )

    def rescale(
        self, image: np.ndarray, scale: float, data_format: Optional[Union[str, ChannelDimension]] = None, **kwargs
    ) -> np.ndarray:
        """
        Rescale an image by a scale factor. image = image * scale.

        Args:
            image (`np.ndarray`):
                Image to rescale.
            scale (`float`):
                The scaling factor to rescale pixel values by.
            data_format (`str` or `ChannelDimension`, *optional*):
                The channel dimension format for the output image. If unset, the channel dimension format of the input
                image is used. Can be one of:
                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.

        Returns:
            `np.ndarray`: The rescaled image.
        """
        return rescale(image, scale=scale, data_format=data_format, **kwargs)

    def normalize(
        self,
        image: np.ndarray,
        mean: Union[float, List[float]],
        std: Union[float, List[float]],
        data_format: Optional[Union[str, ChannelDimension]] = None,
        **kwargs,
    ) -> np.ndarray:
        """
        Normalize an image. image = (image - image_mean) / image_std.

        Args:
            image (`np.ndarray`):
                Image to normalize.
            mean (`float` or `List[float]`):
                Image mean to use for normalization.
            std (`float` or `List[float]`):
                Image standard deviation to use for normalization.
            data_format (`str` or `ChannelDimension`, *optional*):
                The channel dimension format for the output image. If unset, the channel dimension format of the input
                image is used. Can be one of:
                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.

        Returns:
            `np.ndarray`: The normalized image.
        """
        return normalize(image, mean=mean, std=std, data_format=data_format, **kwargs)

    def preprocess(
        self,
        images: ImageInput,
        do_resize: Optional[bool] = None,
        size: Dict[str, int] = None,
        resample: PILImageResampling = None,
        do_rescale: Optional[bool] = None,
        rescale_factor: Optional[float] = None,
        do_normalize: Optional[bool] = None,
        image_mean: Optional[Union[float, List[float]]] = None,
        image_std: Optional[Union[float, List[float]]] = None,
        return_tensors: Optional[Union[str, TensorType]] = None,
        data_format: Union[str, ChannelDimension] = ChannelDimension.FIRST,
        **kwargs,
    ):
        """
        Preprocess an image or batch of images.

        Args:
            images (`ImageInput`):
                Image to preprocess.
            do_resize (`bool`, *optional*, defaults to `self.do_resize`):
                Whether to resize the image.
            size (`Dict[str, int]`, *optional*, defaults to `self.size`):
                Dictionary in the format `{"height": h, "width": w}` specifying the size of the output image after
                resizing.
            resample (`PILImageResampling` filter, *optional*, defaults to `self.resample`):
                `PILImageResampling` filter to use if resizing the image e.g. `PILImageResampling.BILINEAR`. Only has
                an effect if `do_resize` is set to `True`.
            do_rescale (`bool`, *optional*, defaults to `self.do_rescale`):
                Whether to rescale the image values between [0 - 1].
            rescale_factor (`float`, *optional*, defaults to `self.rescale_factor`):
                Rescale factor to rescale the image by if `do_rescale` is set to `True`.
            do_normalize (`bool`, *optional*, defaults to `self.do_normalize`):
                Whether to normalize the image.
            image_mean (`float` or `List[float]`, *optional*, defaults to `self.image_mean`):
                Image mean to use if `do_normalize` is set to `True`.
            image_std (`float` or `List[float]`, *optional*, defaults to `self.image_std`):
                Image standard deviation to use if `do_normalize` is set to `True`.
            return_tensors (`str` or `TensorType`, *optional*):
                The type of tensors to return. Can be one of:
                - Unset: Return a list of `np.ndarray`.
                - `TensorType.TENSORFLOW` or `'tf'`: Return a batch of type `tf.Tensor`.
                - `TensorType.PYTORCH` or `'pt'`: Return a batch of type `torch.Tensor`.
                - `TensorType.NUMPY` or `'np'`: Return a batch of type `np.ndarray`.
                - `TensorType.JAX` or `'jax'`: Return a batch of type `jax.numpy.ndarray`.
            data_format (`ChannelDimension` or `str`, *optional*, defaults to `ChannelDimension.FIRST`):
                The channel dimension format for the output image. Can be one of:
                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
                - Unset: Use the channel dimension format of the input image.
        """
        do_resize = do_resize if do_resize is not None else self.do_resize
        do_rescale = do_rescale if do_rescale is not None else self.do_rescale
        do_normalize = do_normalize if do_normalize is not None else self.do_normalize
        resample = resample if resample is not None else self.resample
        rescale_factor = rescale_factor if rescale_factor is not None else self.rescale_factor
        image_mean = image_mean if image_mean is not None else self.image_mean
        image_std = image_std if image_std is not None else self.image_std

        size = size if size is not None else self.size
        size_dict = get_size_dict(size)

        images = make_list_of_images(images)

        if not valid_images(images):
            raise ValueError(
                "Invalid image type. Must be of type PIL.Image.Image, numpy.ndarray, "
                "torch.Tensor, tf.Tensor or jax.ndarray."
            )

        if do_resize and size is None:
            raise ValueError("Size must be specified if do_resize is True.")

        if do_rescale and rescale_factor is None:
            raise ValueError("Rescale factor must be specified if do_rescale is True.")

        # All transformations expect numpy arrays.
        images = [to_numpy_array(image) for image in images]

        if do_resize:
            images = [self.resize(image=image, size=size_dict, resample=resample) for image in images]

        if do_rescale:
            images = [self.rescale(image=image, scale=rescale_factor) for image in images]

        if do_normalize:
            images = [self.normalize(image=image, mean=image_mean, std=image_std) for image in images]

        images = [to_channel_dimension_format(image, data_format) for image in images]

        data = {"pixel_values": images}
        return BatchFeature(data=data, tensor_type=return_tensors)

~~~

**Result 2**

~~~
exit code 0, 0.9s
src/transformers/models/layoutlmv3/image_processing_layoutlmv3.py:22:from ...image_transforms import normalize, rescale, resize, to_channel_dimension_format, to_pil_image
src/transformers/models/layoutlmv3/image_processing_layoutlmv3.py:60:    pil_image = to_pil_image(image)
src/transformers/models/layoutlmv2/image_processing_layoutlmv2.py:22:from ...image_transforms import resize, to_channel_dimension_format, to_pil_image
src/transformers/models/layoutlmv2/image_processing_layoutlmv2.py:59:    pil_image = to_pil_image(image)
src/transformers/models/mask2former/image_processing_mask2former.py:621:            do_rescale=False,
src/transformers/models/align/convert_align_tf_to_hf.py:334:        do_rescale=False,
src/transformers/models/pix2struct/image_processing_pix2struct.py:24:from ...image_transforms import convert_to_rgb, normalize, to_channel_dimension_format, to_pil_image
src/transformers/models/pix2struct/image_processing_pix2struct.py:166:    image = to_pil_image(image)
src/transformers/models/oneformer/image_processing_oneformer.py:596:            do_rescale=False,
src/transformers/models/owlvit/image_processing_owlvit.py:136:        do_rescale=True,
src/transformers/models/maskformer/image_processing_maskformer.py:642:            do_rescale=False,
src/transformers/models/flava/image_processing_flava.py:693:                    do_rescale=codebook_do_rescale,
src/transformers/models/beit/image_processing_beit.py:348:            do_rescale=False,
src/transformers/models/segformer/image_processing_segformer.py:299:            do_rescale=False,
src/transformers/image_utils.py:299:    def to_pil_image(self, image, rescale=None):
src/transformers/image_utils.py:483:            image = self.to_pil_image(image)
src/transformers/image_utils.py:625:            image = self.to_pil_image(image)
src/transformers/image_transforms.py:121:def to_pil_image(
src/transformers/image_transforms.py:140:    requires_backends(to_pil_image, ["vision"])
src/transformers/image_transforms.py:295:        image = to_pil_image(image)
src/transformers/image_transforms.py:467:        new_image = to_pil_image(new_image)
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

    @require_vision
    def test_to_pil_image_from_mask(self):
        # Make sure binary mask remains a binary mask
        image = np.random.randint(0, 2, (3, 4, 5)).astype(np.uint8)
        pil_image = to_pil_image(image)
        self.assertIsInstance(pil_image, PIL.Image.Image)
        self.assertEqual(pil_image.si
...[345 characters omitted]...
e, (5, 4))

        np_img = np.asarray(pil_image)
        self.assertTrue(np_img.min() == 0)
        self.assertTrue(np_img.max() == 1)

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

        # Check PIL.Image.Image is returned if return_numpy=False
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

        # test numpy array input
        color = np.array(
            [
                [
                    [213, 54, 165],
                    [88, 207, 39],
                    [156, 108, 128],
                ],
c6318c378 to_pil - don't rescale if int and in range 0-255 (#22158)
4063fd9cb Add check before int casting for PIL conversion (#21969)
633e5e89f [Refactor] Relative imports wherever we can (#21880)
491e95187 Move convert_to_rgb to image_transforms module (#20784)
30d8919ab in the resize() function in image_transforms.py, the line 267: (#20728)
b58beebe7 Add vision requirement to image transforms (#20712)
cf1b8c34c Fix donut image processor (#20625)
ae1cffaf3 Add Donut image processor (#20425)

~~~

#### 3. bash

~~~
cd /testbed && sed -n 145,200p src/transformers/image_transforms.py; echo -----; sed -n 250,330p src/transformers/image_transforms.py; echo ----; sed -n 440,480p src/transformers/image_transforms.py; grep -rn "\.fromarray\|\.thumbnail(\|PIL.Image\b.*resize\|reducing_gap" src/transformers --include=*.py | grep -v convert_
~~~

**Result 3**

~~~
exit code 0, 0.8s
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

    # PIL.Image can only store uint8 values so we rescale the image to be between 0 and 255 if needed.
    if do_rescale is None:
        if image.dtype == np.uint8:
            do_rescale = False
        elif np.allclose(image, image.astype(int)):
            if np.all(0 <= image) and np.all(image <= 255):
                do_rescale = False
            else:
                raise ValueError(
                    "The image to be converted to a PIL image contains values outside the range [0, 255], "
                    f"got [{image.min()}, {image.max()}] which cannot be converted to uint8."
                )
        elif np.all(0 <= image) and np.all(image <= 1):
            do_rescale = True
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
) -> tuple:
    """
    Find the target (height, width) dimension of the output image after resizing given the input image and the desired
    size.

    Args:
        input_image (`np.ndarray`):
            The image to resize.
        size (`int` or `Tuple[int, int]` or List[int] or Tuple[int]):
-----

def resize(
    image,
    size: Tuple[int, int],
    resample: "PILImageResampling" = None,
    reducing_gap: Optional[int] = None,
    data_format: Optional[ChannelDimension] = None,
    return_numpy: bool = True,
) -> np.ndarray:
    """
    Resizes `image` to `(height, width)` specified by `size` using the PIL library.

    Args:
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
----
    if top >= 0 and bottom <= orig_height and left >= 0 and right <= orig_width:
        image = image[..., top:bottom, left:right]
        image = to_channel_dimension_format(image, output_data_format)
        return image

    # Otherwise, we may need to pad if the image is too small. Oh joy...
    new_height = max(crop_height, orig_height)
    new_width = max(crop_width, orig_width)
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

src/transformers/models/mask2former/image_processing_mask2former.py:353:            `PIL.Image.Resampling.BICUBIC` or `PIL.Image.Resampling.LANCZOS`. Only has an effect if `do_resize` is set
src/transformers/models/oneformer/image_processing_oneformer.py:360:            `PIL.Image.Resampling.BICUBIC` or `PIL.Image.Resampling.LANCZOS`. Only has an effect if `do_resize` is set
src/transformers/models/detr/image_processing_detr.py:517:        PIL.Image.fromarray(seg_img).save(out, format="PNG")
src/transformers/models/detr/image_processing_detr.py:1480:                seg_img = PIL.Image.fromarray(id_to_rgb(m_id.view(h, w).cpu().numpy()))
src/transformers/models/owlvit/image_processing_owlvit.py:108:            `PIL.Image.Resampling.BICUBIC` or `PIL.Image.Resampling.LANCZOS`. Only has an effect if `do_resize` is set
src/transformers/models/maskformer/image_processing_maskformer.py:357:            `PIL.Image.Resampling.BICUBIC` or `PIL.Image.Resampling.LANCZOS`. Only has an effect if `do_resize` is set
src/transformers/models/dpt/modeling_dpt.py:1116:        >>> depth = Image.fromarray(formatted)
src/transformers/models/conditional_detr/image_processing_conditional_detr.py:530:        PIL.Image.fromarray(seg_img).save(out, format="PNG")
src/transformers/models/donut/image_processing_donut.py:241:            image, size=(height, width), resample=resample, reducing_gap=2.0, data_format=data_format, **kwargs
src/transformers/models/donut/image_processing_donut.py:428:            images = [self.thumbnail(image=image, size=size) for image in images]
src/transformers/models/swin2sr/modeling_swin2sr.py:1166:         >>> # you can visualize `output` with `Image.fromarray`
src/transformers/models/glpn/modeling_glpn.py:744:        >>> depth = Image.fromarray(formatted)
src/transformers/models/deformable_detr/image_processing_deformable_detr.py:528:        PIL.Image.fromarray(seg_img).save(out, format="PNG")
src/transformers/pipelines/image_segmentation.py:188:                mask = Image.fromarray(mask.numpy().astype(np.uint8), mode="L")
src/transformers/pipelines/image_segmentation.py:204:                mask = Image.fromarray(mask.astype(np.uint8), mode="L")
src/transformers/pipelines/depth_estimation.py:104:        depth = Image.fromarray(formatted)
src/transformers/image_utils.py:326:            return PIL.Image.fromarray(image)
src/transformers/onnx/config.py:264:            images.append(Image.fromarray(data.astype("uint8")).convert("RGB"))
src/transformers/image_transforms.py:183:    return PIL.Image.fromarray(image)
src/transformers/image_transforms.py:255:    reducing_gap: Optional[int] = None,
src/transformers/image_transforms.py:269:        reducing_gap (`int`, *optional*):
src/transformers/image_transforms.py:270:            Apply optimization by resizing the image in two steps. The bigger `reducing_gap`, the closer the result to
src/transformers/image_transforms.py:298:    resized_image = image.resize((width, height), resample=resample, reducing_gap=reducing_gap)

~~~

#### 4. bash

~~~
cd /testbed && grep -rnE "(^|[^._a-z])resize\(|np\.uint8|astype\(" src/transformers/models/*/image_processing*.py; ls tests/models/vit; sed -n 80,200p tests/models/vit/test_image_processing_vit.py; grep -n "def \|^class" tests/test_image_processing_common.py; git show c6318c378 --stat; git show c6318c378 -- src | head -80
~~~

**Result 4**

~~~
exit code 0, 0.7s
src/transformers/models/beit/image_processing_beit.py:151:    def resize(
src/transformers/models/beit/image_processing_beit.py:175:        return resize(
src/transformers/models/beit/image_processing_beit.py:353:        segmentation_map = segmentation_map.astype(np.int64)
src/transformers/models/bit/image_processing_bit.py:124:    def resize(
src/transformers/models/bit/image_processing_bit.py:150:        return resize(image, size=output_size, resample=resample, data_format=data_format, **kwargs)
src/transformers/models/blip/image_processing_blip.py:107:    def resize(
src/transformers/models/blip/image_processing_blip.py:134:        return resize(image, size=output_size, resample=resample, data_format=data_format, **kwargs)
src/transformers/models/bridgetower/image_processing_bridgetower.py:194:    def resize(
src/transformers/models/bridgetower/image_processing_bridgetower.py:228:        return resize(image, size=output_size, resample=resample, data_format=data_format, **kwargs)
src/transformers/models/chinese_clip/image_processing_chinese_clip.py:124:    def resize(
src/transformers/models/chinese_clip/image_processing_chinese_clip.py:150:        return resize(image, size=output_size, resample=resample, data_format=data_format, **kwargs)
src/transformers/models/clip/image_processing_clip.py:124:    def resize(
src/transformers/models/clip/image_processing_clip.py:150:        return resize(image, size=output_size, resample=resample, data_format=data_format, **kwargs)
src/transformers/models/conditional_detr/image_processing_conditional_detr.py:267:        mask = np.asarray(mask, dtype=np.uint8)
src/transformers/models/conditional_detr/image_processing_conditional_detr.py:273:        masks = np.zeros((0, height, width), dtype=np.uint8)
src/transformers/models/conditional_detr/image_processing_conditional_detr.py:387:        masks = masks.astype(np.uint8)
src/transformers/models/conditional_detr/image_processing_conditional_detr.py:426:    seg_img = resize(seg_img, (final_w, final_h), resample=PILImageResampling.NEAREST)
src/transformers/models/conditional_detr/image_processing_conditional_detr.py:433:    np_seg_img = seg_img.astype(np.uint8)
src/transformers/models/conditional_detr/image_processing_conditional_detr.py:494:    cur_masks = resize(cur_masks[:, None], processed_size, resample=PILImageResampling.BILINEAR)
src/transformers/models/conditional_detr/image_processing_conditional_detr.py:576:            masks = np.array([resize(mask, target_size, resample=resample) for mask in masks])
src/transformers/models/conditional_detr/image_processing_conditional_detr.py:577:            masks = masks.astype(np.float32)
src/transformers/models/conditional_detr/image_processing_conditional_detr.py:899:    def resize(
src/transformers/models/conditional_detr/image_processing_conditional_detr.py:930:        image = resize(image, size=size, resample=resample, data_format=data_format)
src/transformers/models/convnext/image_processing_convnext.py:116:    def resize(
src/transformers/models/convnext/image_processing_convnext.py:152:            image = resize(image=image, size=resize_size, resample=resample, data_format=data_format, **kwargs)
src/transformers/models/convnext/image_processing_convnext.py:157:            return resize(
src/transformers/models/deformable_detr/image_processing_deformable_detr.py:266:        mask = np.asarray(mask, dtype=np.uint8)
src/transformers/models/deformable_detr/image_processing_deformable_detr.py:272:        masks = np.zeros((0, height, width), dtype=np.uint8)
src/transformers/models/deformable_detr/image_processing_deformable_detr.py:386:        masks = masks.astype(np.uint8)
src/transformers/models/deformable_detr/image_processing_deformable_detr.py:425:    seg_img = resize(seg_img, (final_w, final_h), resample=PILImageResampling.NEAREST)
src/transformers/models/deformable_detr/image_processing_deformable_detr.py:432:    np_seg_img = seg_img.astype(np.uint8)
src/transformers/models/deformable_detr/image_processing_deformable_detr.py:492:    cur_masks = resize(cur_masks[:, None], processed_size, resample=PILImageResampling.BILINEAR)
src/transformers/models/deformable_detr/image_processing_deformable_detr.py:574:            masks = np.array([resize(mask, target_size, resample=resample) for mask in masks])
src/transformers/models/deformable_detr/image_processing_deformable_detr.py:575:            masks = masks.astype(np.float32)
src/transformers/models/deformable_detr/image_processing_deformable_detr.py:897:    def resize(
src/transformers/models/deformable_detr/image_processing_deformable_detr.py:928:        image = resize(image, size=size, resample=resample, data_format=data_format)
src/transformers/models/deit/image_processing_deit.py:110:    def resize(
src/transformers/models/deit/image_processing_deit.py:134:        return resize(
src/transformers/models/deta/image_processing_deta.py:257:        mask = np.asarray(mask, dtype=np.uint8)
src/transformers/models/deta/image_processing_deta.py:263:        masks = np.zeros((0, height, width), dtype=np.uint8)
src/transformers/models/deta/image_processing_deta.py:377:        masks = masks.astype(np.uint8)
src/transformers/models/deta/image_processing_deta.py:434:            masks = np.array([resize(mask, target_size, resample=resample) for mask in masks])
src/transformers/models/deta/image_processing_deta.py:435:            masks = masks.astype(np.float32)
src/transformers/models/deta/image_processing_deta.py:566:    def resize(
src/transformers/models/deta/image_processing_deta.py:588:        image = resize(image, size=size, resample=resample, data_format=data_format)
src/transformers/models/detr/image_processing_detr.py:261:        mask = np.asarray(mask, dtype=np.uint8)
src/transformers/models/detr/image_processing_detr.py:267:        masks = np.zeros((0, height, width), dtype=np.uint8)
src/transformers/models/detr/image_processing_detr.py:379:        masks = masks.astype(np.uint8)
src/transformers/models/detr/i
...[7337 characters omitted]...
t/image_processing_vit.py:126:        return resize(
src/transformers/models/vit_hybrid/image_processing_vit_hybrid.py:124:    def resize(
src/transformers/models/vit_hybrid/image_processing_vit_hybrid.py:150:        return resize(image, size=output_size, resample=resample, data_format=data_format, **kwargs)
src/transformers/models/yolos/image_processing_yolos.py:267:        mask = np.asarray(mask, dtype=np.uint8)
src/transformers/models/yolos/image_processing_yolos.py:273:        masks = np.zeros((0, height, width), dtype=np.uint8)
src/transformers/models/yolos/image_processing_yolos.py:387:        masks = masks.astype(np.uint8)
src/transformers/models/yolos/image_processing_yolos.py:426:    seg_img = resize(seg_img, (final_w, final_h), resample=PILImageResampling.NEAREST)
src/transformers/models/yolos/image_processing_yolos.py:433:    np_seg_img = seg_img.astype(np.uint8)
src/transformers/models/yolos/image_processing_yolos.py:489:            masks = np.array([resize(mask, target_size, resample=resample) for mask in masks])
src/transformers/models/yolos/image_processing_yolos.py:490:            masks = masks.astype(np.float32)
src/transformers/models/yolos/image_processing_yolos.py:811:    def resize(
src/transformers/models/yolos/image_processing_yolos.py:842:        image = resize(image, size=size, resample=resample, data_format=data_format)
__init__.py
test_image_processing_vit.py
test_modeling_flax_vit.py
test_modeling_tf_vit.py
test_modeling_vit.py
        self.image_processor_tester = ViTImageProcessingTester(self)

    @property
    def image_processor_dict(self):
        return self.image_processor_tester.prepare_image_processor_dict()

    def test_image_processor_properties(self):
        image_processing = self.image_processing_class(**self.image_processor_dict)
        self.assertTrue(hasattr(image_processing, "image_mean"))
        self.assertTrue(hasattr(image_processing, "image_std"))
        self.assertTrue(hasattr(image_processing, "do_normalize"))
        self.assertTrue(hasattr(image_processing, "do_resize"))
        self.assertTrue(hasattr(image_processing, "size"))

    def test_image_processor_from_dict_with_kwargs(self):
        image_processor = self.image_processing_class.from_dict(self.image_processor_dict)
        self.assertEqual(image_processor.size, {"height": 18, "width": 18})

        image_processor = self.image_processing_class.from_dict(self.image_processor_dict, size=42)
        self.assertEqual(image_processor.size, {"height": 42, "width": 42})

    def test_batch_feature(self):
        pass

    def test_call_pil(self):
        # Initialize image_processing
        image_processing = self.image_processing_class(**self.image_processor_dict)
        # create random PIL images
        image_inputs = prepare_image_inputs(self.image_processor_tester, equal_resolution=False)
        for image in image_inputs:
            self.assertIsInstance(image, Image.Image)

        # Test not batched input
        encoded_images = image_processing(image_inputs[0], return_tensors="pt").pixel_values
        self.assertEqual(
            encoded_images.shape,
            (
                1,
                self.image_processor_tester.num_channels,
                self.image_processor_tester.size["height"],
                self.image_processor_tester.size["width"],
            ),
        )

        # Test batched
        encoded_images = image_processing(image_inputs, return_tensors="pt").pixel_values
        self.assertEqual(
            encoded_images.shape,
            (
                self.image_processor_tester.batch_size,
                self.image_processor_tester.num_channels,
                self.image_processor_tester.size["height"],
                self.image_processor_tester.size["width"],
            ),
        )

    def test_call_numpy(self):
        # Initialize image_processing
        image_processing = self.image_processing_class(**self.image_processor_dict)
        # create random numpy tensors
        image_inputs = prepare_image_inputs(self.image_processor_tester, equal_resolution=False, numpify=True)
        for image in image_inputs:
            self.assertIsInstance(image, np.ndarray)

        # Test not batched input
        encoded_images = image_processing(image_inputs[0], return_tensors="pt").pixel_values
        self.assertEqual(
            encoded_images.shape,
            (
                1,
                self.image_processor_tester.num_channels,
                self.image_processor_tester.size["height"],
                self.image_processor_tester.size["width"],
            ),
        )

        # Test batched
        encoded_images = image_processing(image_inputs, return_tensors="pt").pixel_values
        self.assertEqual(
            encoded_images.shape,
            (
                self.image_processor_tester.batch_size,
                self.image_processor_tester.num_channels,
                self.image_processor_tester.size["height"],
                self.image_processor_tester.size["width"],
            ),
        )

    def test_call_pytorch(self):
        # Initialize image_processing
        image_processing = self.image_processing_class(**self.image_processor_dict)
        # create random PyTorch tensors
        image_inputs = prepare_image_inputs(self.image_processor_tester, equal_resolution=False, torchify=True)
        for image in image_inputs:
            self.assertIsInstance(image, torch.Tensor)

        # Test not batched input
        encoded_images = image_processing(image_inputs[0], return_tensors="pt").pixel_values
        self.assertEqual(
            encoded_images.shape,
            (
                1,
                self.image_processor_tester.num_channels,
                self.image_processor_tester.size["height"],
                self.image_processor_tester.size["width"],
            ),
        )

        # Test batched
        encoded_images = image_processing(image_inputs, return_tensors="pt").pixel_values
        self.assertEqual(
            encoded_images.shape,
            (
                self.image_processor_tester.batch_size,
                self.image_processor_tester.num_channels,
                self.image_processor_tester.size["height"],
                self.image_processor_tester.size["width"],
            ),
        )
57:def prepare_image_inputs(image_processor_tester, equal_resolution=False, numpify=False, torchify=False):
91:def prepare_video(image_processor_tester, width=10, height=10, numpify=False, torchify=False):
108:def prepare_video_inputs(image_processor_tester, equal_resolution=False, numpify=False, torchify=False):
137:class ImageProcessingSavingTestMixin:
140:    def test_image_processor_to_json_string(self):
146:    def test_image_processor_to_json_file(self):
156:    def test_image_processor_from_and_save_pretrained(self):
166:    def test_init_without_params(self):
172:    def test_cast_dtype_device(self):
206:class ImageProcessorUtilTester(unittest.TestCase):
207:    def test_cached_files_are_used_when_internet_is_down(self):
223:    def test_legacy_load_from_url(self):
231:class ImageProcessorPushToHubTester(unittest.TestCase):
233:    def setUpClass(cls):
238:    def tearDownClass(cls):
254:    def test_push_to_hub(self):
275:    def test_push_to_hub_in_organization(self):
296:    def test_push_to_hub_dynamic_image_processor(self):
314:    def test_image_processor_from_pretrained_subfolder(self):
commit c6318c3788122fad12f078fcc5d080e2d4132b2a
Author: [author removed]
Date:   Tue Mar 14 15:43:44 2023 +0000

    to_pil - don't rescale if int and in range 0-255 (#22158)

    * Don't rescale if in and in range 0-255

    * Raise value error if int values too large

    * Update tests/test_image_transforms.py

    * Update tests/test_image_transforms.py

 src/transformers/image_transforms.py | 16 ++++++++++++----
 tests/test_image_transforms.py       | 23 ++++++++++++++++++++++-
 2 files changed, 34 insertions(+), 5 deletions(-)
commit c6318c3788122fad12f078fcc5d080e2d4132b2a
Author: [author removed]
Date:   Tue Mar 14 15:43:44 2023 +0000

    to_pil - don't rescale if int and in range 0-255 (#22158)

    * Don't rescale if in and in range 0-255

    * Raise value error if int values too large

    * Update tests/test_image_transforms.py

    * Update tests/test_image_transforms.py

diff --git a/src/transformers/image_transforms.py b/src/transformers/image_transforms.py
index 16016d970..8f3fac73d 100644
--- a/src/transformers/image_transforms.py
+++ b/src/transformers/image_transforms.py
@@ -156,12 +156,20 @@ def to_pil_image(
     # If there is a single channel, we squeeze it, as otherwise PIL can't handle it.
     image = np.squeeze(image, axis=-1) if image.shape[-1] == 1 else image

-    # PIL.Image can only store uint8 values, so we rescale the image to be between 0 and 255 if needed.
+    # PIL.Image can only store uint8 values so we rescale the image to be between 0 and 255 if needed.
     if do_rescale is None:
-        if np.all(0 <= image) and np.all(image <= 1):
-            do_rescale = True
-        elif np.allclose(image, image.astype(int)):
+        if image.dtype == np.uint8:
             do_rescale = False
+        elif np.allclose(image, image.astype(int)):
+            if np.all(0 <= image) and np.all(image <= 255):
+                do_rescale = False
+            else:
+                raise ValueError(
+                    "The image to be converted to a PIL image contains values outside the range [0, 255], "
+                    f"got [{image.min()}, {image.max()}] which cannot be converted to uint8."
+                )
+        elif np.all(0 <= image) and np.all(image <= 1):
+            do_rescale = True
         else:
             raise ValueError(
                 "The image to be converted to a PIL image contains values outside the range [0, 1], "

~~~

#### 5. bash

~~~
cd /testbed && sed -n 160,470p src/transformers/models/glpn/image_processing_glpn.py | head -5; for m in segformer mask2former beit; do grep -n "def _preprocess_segmentation\|def _preprocess_mask\|def resize" -A45 src/transformers/models/$m/image_processing_$m.py; done; python -c "import transformers,torch;print(transformers.__file__)"; pip list 2>/dev/null | grep -i "tensorflow\|jax\|flax\|pillow\|numpy\|torch"
~~~

**Result 5**

~~~
exit code 0, 8.0s
            data_format (`ChannelDimension` or `str`, *optional*, defaults to `ChannelDimension.FIRST`):
                The channel dimension format for the output image. Can be one of:
                    - `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
                    - `ChannelDimension.LAST`: image in (height, width, num_channels) format.
        """
140:    def resize(
141-        self,
142-        image: np.ndarray,
143-        size: Dict[str, int],
144-        resample: PILImageResampling = PILImageResampling.BILINEAR,
145-        data_format: Optional[Union[str, ChannelDimension]] = None,
146-        **kwargs,
147-    ) -> np.ndarray:
148-        """
149-        Resize an image to `(size["height"], size["width"])`.
150-
151-        Args:
152-            image (`np.ndarray`):
153-                Image to resize.
154-            size (`Dict[str, int]`):
155-                Size of the output image.
156-            resample (`PILImageResampling`, *optional*, defaults to `PIL.Image.BILINEAR`):
157-                Resampling filter to use when resiizing the image.
158-            data_format (`str` or `ChannelDimension`, *optional*):
159-                The channel dimension format of the image. If not provided, it will be the same as the input image.
160-        """
161-        size = get_size_dict(size)
162-        if "height" not in size or "width" not in size:
163-            raise ValueError(f"The `size` dictionary must contain the keys `height` and `width`. Got {size.keys()}")
164-        return resize(
165-            image, size=(size["height"], size["width"]), resample=resample, data_format=data_format, **kwargs
166-        )
167-
168-    def rescale(
169-        self,
170-        image: np.ndarray,
171-        scale: Union[int, float],
172-        data_format: Optional[Union[str, ChannelDimension]] = None,
173-        **kwargs,
174-    ):
175-        """
176-        Rescale an image by a scale factor. image = image * scale.
177-
178-        Args:
179-            image (`np.ndarray`):
180-                Image to rescale.
181-            scale (`int` or `float`):
182-                Scale to apply to the image.
183-            data_format (`str` or `ChannelDimension`, *optional*):
184-                The channel dimension format of the image. If not provided, it will be the same as the input image.
185-        """
--
278:    def _preprocess_mask(
279-        self,
280-        segmentation_map: ImageInput,
281-        do_reduce_labels: bool = None,
282-        do_resize: bool = None,
283-        size: Dict[str, int] = None,
284-    ) -> np.ndarray:
285-        """Preprocesses a single mask."""
286-        segmentation_map = to_numpy_array(segmentation_map)
287-        # Add channel dimension if missing - needed for certain transformations
288-        added_channel_dim = False
289-        if segmentation_map.ndim == 2:
290-            added_channel_dim = True
291-            segmentation_map = segmentation_map[None, ...]
292-        # reduce zero label if needed
293-        segmentation_map = self._preprocess(
294-            image=segmentation_map,
295-            do_reduce_labels=do_reduce_labels,
296-            do_resize=do_resize,
297-            resample=PILImageResampling.NEAREST,
298-            size=size,
299-            do_rescale=False,
300-            do_normalize=False,
301-        )
302-        # Remove extra channel dimension if added for processing
303-        if added_channel_dim:
304-            segmentation_map = segmentation_map.squeeze(0)
305-        segmentation_map = segmentation_map.astype(np.int64)
306-        return segmentation_map
307-
308-    def __call__(self, images, segmentation_maps=None, **kwargs):
309-        """
310-        Preprocesses a batch of images and optionally segmentation maps.
311-
312-        Overrides the `__call__` method of the `Preprocessor` class so that both images and segmentation maps can be
313-        passed in as positional arguments.
314-        """
315-        return super().__call__(images, segmentation_maps=segmentation_maps, **kwargs)
316-
317-    def preprocess(
318-        self,
319-        images: ImageInput,
320-        segmentation_maps: Optional[ImageInput] = None,
321-        do_resize: Optional[bool] = None,
322-        size: Optional[Dict[str, int]] = None,
323-        resample: PILImageResampling = None,
462:    def resize(
463-        self,
464-        image: np.ndarray,
465-        size: Dict[str, int],
466-        size_divisor: int = 0,
467-        resample: PILImageResampling = PILImageResampling.BILINEAR,
468-        data_format=None,
469-        **kwargs,
470-    ) -> np.ndarray:
471-        """
472-        Resize the image to the given size. Size can be min_size (scalar) or `(height, width)` tuple. If size is an
473-        int, smaller edge of the image will be matched to this number.
474-        """
475-        if "max_size" in kwargs:
476-            warnings.warn(
477-                "The `max_size` parameter is deprecated and will be removed in v4.27. "
478-                "Please specify in `size['longest_edge'] instead`.",
479-                FutureWarning,
480-            )
481-            max_size = kwargs.pop("max_size")
482-        else:
483-            max_size = None
484-        size = get_size_dict(size, max_size=max_size, default_to_square=False)
485-        if "shortest_edge" in size and "longest_edge" in size:
486-            size, max_size = size["shortest_edge"], size["longest_edge"]
487-        elif "height" in size and "width" in size:
488-            size = (size["height"], size["width"])
489-            max_size = None
490-        else:
491-            raise ValueError(
492-                "Size must contain 'height' and 'width' keys or 'shortest_edge' and 'longest_edge' keys. Got"
493-                f" {size.keys()}."
494-            )
495-        size = get_mask2former_resize_output_image_size(
496-            image=image,
497-            size=size,
498-            max_size=max_size,
499-            size_divisor=size_divisor,
500-            default_to_square=False,
501-        )
502-        image = resize(image, size=size, resample=resample, data_format=data_format)
503-        return image
504-
505-    def rescale(
506-        self, image: np.ndarray, rescale_factor: float, data_format: Optional[ChannelDimension] = None
507-    ) -> np.ndarray:
--
598:    def _preprocess_mask(
599-        self,
600-        segmentation_map: ImageInput,
601-        do_resize: bool = None,
602-        size: Dict[str, int] = None,
603-        size_divisor: int = 0,
604-    ) -> np.ndarray:
605-        """Preprocesses a single mask."""
606-        segmentation_map = to_numpy_array(segmentation_map)
607-        # Add channel dimension if missing - needed for certain transformations
608-        added_channel_dim = False
609-        if segmentation_map.ndim == 2:
610-            added_channel_dim = True
611-            segmentation_map = segmentation_map[None, ...]
612-        # TODO: (Amy)
613-        # Remork segmentation map processing to include reducing labels and resizing which doesn't
614-        # drop segment IDs > 255.
615-        segmentation_map = self._preprocess(
616-            image=segmentation_map,
617-            do_resize=do_resize,
618-            resample=PILImageResampling.NEAREST,
619-            size=size,
620-            size_divisor=size_divisor,
621-            do_rescale=False,
622-            do_normalize=False,
623-        )
624-        # Remove extra channel dimension if added for processing
625-        if added_channel_dim:
626-            segmentation_map = segmentation_map.squeeze(0)
627-        return segmentation_map
628-
629-    def preprocess(
630-        self,
631-        images: ImageInput,
632-        segmentation_maps: Optional[ImageInput] = None,
633-        instance_id_to_semantic_id: Optional[Dict[int, int]] = None,
634-        do_resize: Optional[bool] = None,
635-        size: Optional[Dict[str, int]] = None,
636-        size_divisor: Optional[int] = None,
637-        resample: PILImageResampling = None,
638-        do_rescale: Optional[bool] = None,
639-        rescale_factor: Optional[float] = None,
640-        do_normalize: Optional[bool] = None,
641-        image_mean: Optional[Union[float, List[float]]] = None,
642-        image_std: Optional[Union[float, List[float]]] = None,
643-        ignore_index: Optional[int] = None,
151:    def resize(
152-        self,
153-        image: np.ndarray,
154-        size: Dict[str, int],
155-        resample: PILImageResampling = PILImageResampling.BICUBIC,
156-        data_format: Optional[Union[str, ChannelDimension]] = None,
157-        **kwargs,
158-    ) -> np.ndarray:
159-        """
160-        Resize an image to (size["height"], size["width"]).
161-
162-        Args:
163-            image (`np.ndarray`):
164-                Image to resize.
165-            size (`Dict[str, int]`):
166-                Size of the output image.
167-            resample (`PILImageResampling`, *optional*, defaults to `PIL.Image.BICUBIC`):
168-                Resampling filter to use when resiizing the image.
169-            data_format (`str` or `ChannelDimension`, *optional*):
170-                The channel dimension format of the image. If not provided, it will be the same as the input image.
171-        """
172-        size = get_size_dict(size, default_to_square=True, param_name="size")
173-        if "height" not in size or "width" not in size:
174-            raise ValueError(f"The `size` argument must contain `height` and `width` keys. Got {size.keys()}")
175-        return resize(
176-            image, size=(size["height"], size["width"]), resample=resample, data_format=data_format, **kwargs
177-        )
178-
179-    def center_crop(
180-        self,
181-        image: np.ndarray,
182-        size: Dict[str, int],
183-        data_format: Optional[Union[str, ChannelDimension]] = None,
184-        **kwargs,
185-    ) -> np.ndarray:
186-        """
187-        Center crop an image to (size["height"], size["width"]). If the input size is smaller than `size` along any
188-        edge, the image is padded with 0's and then center cropped.
189-
190-        Args:
191-            image (`np.ndarray`):
192-                Image to center crop.
193-            size (`Dict[str, int]`):
194-                Size of the output image.
195-            data_format (`str` or `ChannelDimension`, *optional*):
196-                The channel dimension format of the image. If not provided, it will be the same as the input image.
--
320:    def _preprocess_segmentation_map(
321-        self,
322-        segmentation_map: ImageInput,
323-        do_resize: bool = None,
324-        size: Dict[str, int] = None,
325-        resample: PILImageResampling = None,
326-        do_center_crop: bool = None,
327-        crop_size: Dict[str, int] = None,
328-        do_reduce_labels: bool = None,
329-    ):
330-        """Preprocesses a single segmentation map."""
331-        # All transformations expect numpy arrays.
332-        segmentation_map = to_numpy_array(segmentation_map)
333-        # Add an axis to the segmentation maps for transformations.
334-        if segmentation_map.ndim == 2:
335-            segmentation_map = segmentation_map[None, ...]
336-            added_dimension = True
337-        else:
338-            added_dimension = False
339-        segmentation_map = self._preprocess(
340-            image=segmentation_map,
341-            do_reduce_labels=do_reduce_labels,
342-            do_resize=do_resize,
343-            resample=resample,
344-            size=size,
345-            do_center_crop=do_center_crop,
346-            crop_size=crop_size,
347-            do_normalize=False,
348-            do_rescale=False,
349-        )
350-        # Remove extra axis if added
351-        if added_dimension:
352-            segmentation_map = np.squeeze(segmentation_map, axis=0)
353-        segmentation_map = segmentation_map.astype(np.int64)
354-        return segmentation_map
355-
356-    def __call__(self, images, segmentation_maps=None, **kwargs):
357-        # Overrides the `__call__` method of the `Preprocessor` class such that the images and segmentation maps can both
358-        # be passed in as positional arguments.
359-        return super().__call__(images, segmentation_maps=segmentation_maps, **kwargs)
360-
361-    def preprocess(
362-        self,
363-        images: ImageInput,
364-        segmentation_maps: Optional[ImageInput] = None,
365-        do_resize: bool = None,
/testbed/src/transformers/__init__.py
numpy                     2.1.2
pillow                    11.0.0
torch                     2.5.1+cpu
torchaudio                2.5.1+cpu
torchvision               0.20.1+cpu

~~~

**Solver note**

~~~
`resize` runs through PIL, which quietly scales [0, 1] floats by 255 and never undoes it, so the output range depends on whether `do_resize` ran. I'm writing tests for that first.


~~~

#### 6. bash

~~~
cd /testbed && grep -n "def to_numpy_array" -A12 src/transformers/image_utils.py; grep -n "def to_numpy(" -A18 src/transformers/utils/generic.py; sed -n 15,45p tests/models/vit/test_image_processing_vit.py; sed -n 45,78p tests/models/vit/test_image_processing_vit.py; sed -n 555,582p src/transformers/models/detr/image_processing_detr.py; grep -n "thumbnail" -B3 -A3 src/transformers/models/donut/image_processing_donut.py | tail -20
python - <<'E'
import numpy as np
k=np.arange(256)
for d in (np.float32,np.float64):
    x=(k*(1/255)).astype(d); print((( x*255).astype(np.float32).astype(np.uint8)!=k).sum())
E
~~~

**Result 6**

~~~
exit code 0, 1.2s
134:def to_numpy_array(img) -> np.ndarray:
135-    if not is_valid_image(img):
136-        raise ValueError(f"Invalid image type: {type(img)}")
137-
138-    if is_vision_available() and isinstance(img, PIL.Image.Image):
139-        return np.array(img)
140-    return to_numpy(img)
141-
142-
143-def infer_channel_dimension_format(image: np.ndarray) -> ChannelDimension:
144-    """
145-    Infers the channel dimension format of `image`.
146-
--
350:    def to_numpy_array(self, image, rescale=None, channel_first=True):
351-        """
352-        Converts `image` to a numpy array. Optionally rescales it and puts the channel dimension as the first
353-        dimension.
354-
355-        Args:
356-            image (`PIL.Image.Image` or `np.ndarray` or `torch.Tensor`):
357-                The image to convert to a NumPy array.
358-            rescale (`bool`, *optional*):
359-                Whether or not to apply the scaling factor (to make pixel values floats between 0. and 1.). Will
360-                default to `True` if the image is a PIL Image or an array/tensor of integers, `False` otherwise.
361-            channel_first (`bool`, *optional*, defaults to `True`):
362-                Whether or not to permute the dimensions of the image to put the channel dimension first.
187:def to_numpy(obj):
188-    """
189-    Convert a TensorFlow tensor, PyTorch tensor, Numpy array or python list to a Numpy array.
190-    """
191-    if isinstance(obj, (dict, UserDict)):
192-        return {k: to_numpy(v) for k, v in obj.items()}
193-    elif isinstance(obj, (list, tuple)):
194-        return np.array(obj)
195-    elif is_tf_tensor(obj):
196-        return obj.numpy()
197-    elif is_torch_tensor(obj):
198-        return obj.detach().cpu().numpy()
199-    elif is_jax_tensor(obj):
200-        return np.asarray(obj)
201-    else:
202-        return obj
203-
204-
205-class ModelOutput(OrderedDict):


import unittest

import numpy as np

from transformers.testing_utils import require_torch, require_vision
from transformers.utils import is_torch_available, is_vision_available

from ...test_image_processing_common import ImageProcessingSavingTestMixin, prepare_image_inputs


if is_torch_available():
    import torch

if is_vision_available():
    from PIL import Image

    from transformers import ViTImageProcessor


class ViTImageProcessingTester(unittest.TestCase):
    def __init__(
        self,
        parent,
        batch_size=7,
        num_channels=3,
        image_size=18,
        min_resolution=30,
        max_resolution=400,
        do_resize=True,
        do_resize=True,
        size=None,
        do_normalize=True,
        image_mean=[0.5, 0.5, 0.5],
        image_std=[0.5, 0.5, 0.5],
    ):
        size = size if size is not None else {"height": 18, "width": 18}
        self.parent = parent
        self.batch_size = batch_size
        self.num_channels = num_channels
        self.image_size = image_size
        self.min_resolution = min_resolution
        self.max_resolution = max_resolution
        self.do_resize = do_resize
        self.size = size
        self.do_normalize = do_normalize
        self.image_mean = image_mean
        self.image_std = image_std

    def prepare_image_processor_dict(self):
        return {
            "image_mean": self.image_mean,
            "image_std": self.image_std,
            "do_normalize": self.do_normalize,
            "do_resize": self.do_resize,
            "size": self.size,
        }


@require_torch
@require_vision
class ViTImageProcessingTest(ImageProcessingSavingTestMixin, unittest.TestCase):
    image_processing_class = ViTImageProcessor if is_vision_available() else None

            new_annotation["boxes"] = scaled_boxes
        elif key == "area":
            area = value
            scaled_area = area * (ratio_width * ratio_height)
            new_annotation["area"] = scaled_area
        elif key == "masks":
            masks = value[:, None]
            masks = np.array([resize(mask, target_size, resample=resample) for mask in masks])
            masks = masks.astype(np.float32)
            masks = masks[:, 0] > threshold
            new_annotation["masks"] = masks
        elif key == "size":
            new_annotation["size"] = target_size
        else:
            new_annotation[key] = value

    return new_annotation


# TODO - (Amy) make compatible with other frameworks
def binary_mask_to_rle(mask):
    """
    Converts given binary mask of shape `(height, width)` to the run-length encoding (RLE) format.

    Args:
        mask (`torch.Tensor` or `numpy.array`):
            A binary mask tensor of shape `(height, width)` where 0 denotes background and 1 denotes the target
            segment_id or class_id.
350-            do_align_long_axis (`bool`, *optional*, defaults to `self.do_align_long_axis`):
351-                Whether to align the long axis of the image with the long axis of `size` by rotating by 90 degrees.
352-            do_pad (`bool`, *optional*, defaults to `self.do_pad`):
--
386-            size = size[::-1]
387-        size = get_size_dict(size)
388-        resample = resample if resample is not None else self.resample
389:        do_thumbnail = do_thumbnail if do_thumbnail is not None else self.do_thumbnail
390-        do_align_long_axis = do_align_long_axis if do_align_long_axis is not None else self.do_align_long_axis
391-        do_pad = do_pad if do_pad is not None else self.do_pad
392-        do_rescale = do_rescale if do_rescale is not None else self.do_rescale
--
424-        if do_resize:
425-            images = [self.resize(image=image, size=size, resample=resample) for image in images]
426-
427:        if do_thumbnail:
428:            images = [self.thumbnail(image=image, size=size) for image in images]
429-
430-        if do_pad:
431-            images = [self.pad_image(image=image, size=size, random_padding=random_padding) for image in images]
0
0

~~~

#### 7. edit

~~~
{
 "path": "/testbed/tests/test_image_transforms.py",
 "old": "        # PIL size is in (width, height) order\n        self.assertEqual(resized_image.size, (40, 30))\n\n    def test_normalize(self):",
 "new": "        # PIL size is in (width, height) order\n        self.assertEqual(resized_image.size, (40, 30))\n\n    @parameterized.expand(\n        [\n            (\"channels_first_float32\", (3, 224, 224), np.float32),\n            (\"channels_first_float64\", (3, 224, 224), np.float64),\n            (\"channels_last_float32\", (224, 224, 3), np.float32),\n            (\"single_channel_float32\", (1, 224, 224), np.float32),\n        ]\n    )\n    def test_resize_keeps_value_range(self, name, image_shape, dtype):\n        int_image = np.random.randint(0, 256, image_shape, dtype=np.uint8)\n        expected = resize(int_image, (30, 40))\n\n        # Integer images, and float images with integer values, stay in the range [0, 255]\n        self.assertEqual(expected.dtype, np.uint8)\n        self.assertTrue(np.array_equal(resize(int_image.astype(dtype), (30, 40)), expected))\n\n        # Images with float values in [0, 1] stay in the range [0, 1]\n        resized_image = resize((int_image / 255).astype(dtype), (30, 40))\n        self.assertIsInstance(resized_image, np.ndarray)\n        self.assertEqual(resized_image.shape, expected.shape)\n        self.assertTrue(np.all(resized_image >= 0))\n        self.assertTrue(np.all(resized_image <= 1))\n        self.assertTrue(np.allclose(resized_image, expected / 255, atol=2 / 255))\n\n    def test_resize_float_image_return_pil(self):\n        # PIL images can only hold uint8 values, so the values are in the range [0, 255]\n        resized_image = resize(np.random.rand(3, 224, 224), (30, 40), return_numpy=False)\n        self.assertIsInstance(resized_image, PIL.Image.Image)\n        self.assertEqual(resized_image.size, (40, 30))\n        self.assertTrue(np.asarray(resized_image).max() > 1)\n\n    def test_resize_binary_mask(self):\n        # Masks are never rescaled\n        for dtype in (np.uint8, np.int64, np.float32):\n            mask = np.random.randint(0, 2, (1, 224, 224)).astype(dtype)\n            resized_mask = resize(mask, (30, 40), resample=PIL.Image.NEAREST)\n            self.assertEqual(set(np.unique(resized_mask)), {0, 1})\n\n    def test_resize_invalid_range(self):\n        with self.assertRaises(ValueError):\n            resize(np.random.rand(3, 224, 224) * 2 - 1, (30, 40))\n        with self.assertRaises(ValueError):\n            resize(np.full((3, 224, 224), 256), (30, 40))\n\n    @require_torch\n    def test_resize_from_torch(self):\n        resized_image = resize(torch.rand((3, 224, 224)), (30, 40))\n        self.assertIsInstance(resized_image, np.ndarray)\n        self.assertEqual(resized_image.shape, (3, 30, 40))\n        self.assertTrue(np.all(resized_image >= 0))\n        self.assertTrue(np.all(resized_image <= 1))\n\n        resized_image = resize(torch.randint(0, 256, (3, 224, 224), dtype=torch.uint8), (30, 40))\n        self.assertEqual(resized_image.dtype, np.uint8)\n        self.assertTrue(resized_image.max() > 1)\n\n    def test_normalize(self):"
}
~~~

**Result 7**

~~~
Edited /testbed/tests/test_image_transforms.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "/testbed/tests/models/vit/test_image_processing_vit.py",
 "old": "    def test_batch_feature(self):\n        pass\n",
 "new": "    def test_batch_feature(self):\n        pass\n\n    def test_scaled_inputs_consistent_with_and_without_resize(self):\n        image_processing = self.image_processing_class(**self.image_processor_dict)\n        image = np.random.randint(0, 256, (3, 30, 30), dtype=np.uint8)\n        pil_image = Image.fromarray(image.transpose(1, 2, 0))\n        scaled_image = torch.from_numpy(image).float() / 255\n\n        for do_resize in (True, False):\n            expected = image_processing(pil_image, return_tensors=\"pt\", do_resize=do_resize).pixel_values\n\n            # Pixel values in [0, 255]: rescaled by the image processor\n            outputs = image_processing(\n                (scaled_image * 255).round(), return_tensors=\"pt\", do_resize=do_resize\n            ).pixel_values\n            self.assertTrue(torch.allclose(outputs, expected, atol=1e-4))\n\n            # Pixel values already in [0, 1]: no rescaling needed, whether or not the image is resized\n            outputs = image_processing(\n                scaled_image, return_tensors=\"pt\", do_resize=do_resize, do_rescale=False\n            ).pixel_values\n            self.assertTrue(torch.allclose(outputs, expected, atol=0.05))\n\n            # `do_rescale=True` always applies the rescale factor, whether or not the image is resized\n            outputs = image_processing(\n                scaled_image, return_tensors=\"pt\", do_resize=do_resize, do_normalize=False\n            ).pixel_values\n            self.assertTrue(outputs.max() <= 1 / 255 + 1e-6)\n"
}
~~~

**Result 8**

~~~
Edited /testbed/tests/models/vit/test_image_processing_vit.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
cd /testbed && python -m pytest -q tests/test_image_transforms.py tests/models/vit/test_image_processing_vit.py 2>&1 | grep -E "^(FAILED|E  )|passed|failed"
~~~

**Result 9**

~~~
exit code 0, 8.2s
E   AttributeError: 'ViTImageProcessingTester' object has no attribute '_testMethodName'

~~~

#### 10. bash

~~~
cd /testbed && python -m pytest -q tests/test_image_transforms.py tests/models/vit/test_image_processing_vit.py 2>&1 | tail -30; python -m pytest -q tests/test_image_transforms.py "tests/models/vit/test_image_processing_vit.py::ViTImageProcessingTest" 2>&1 | grep -E "^(FAILED|E  )|passed|failed"
~~~

**Result 10**

~~~
exit code 0, 17.1s

==================================== ERRORS ====================================
________ ERROR collecting tests/models/vit/test_image_processing_vit.py ________
/usr/local/lib/python3.10/unittest/case.py:461: in __hash__
    return hash((type(self), self._testMethodName))
E   AttributeError: 'ViTImageProcessingTester' object has no attribute '_testMethodName'
=========================== short test summary info ============================
ERROR tests/models/vit/test_image_processing_vit.py::ViTImageProcessingTester
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
1 error in 0.77s
E       AssertionError: np.False_ is not true
E   AssertionError: np.False_ is not true
E   AssertionError: np.False_ is not true
E   AssertionError: np.False_ is not true
E   AssertionError: np.False_ is not true
E           RuntimeError: Double did not match Float
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_resize_from_torch
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_resize_keeps_value_range_0_channels_first_float32
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_resize_keeps_value_range_1_channels_first_float64
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_resize_keeps_value_range_2_channels_last_float32
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_resize_keeps_value_range_3_single_channel_float32
FAILED tests/models/vit/test_image_processing_vit.py::ViTImageProcessingTest::test_scaled_inputs_consistent_with_and_without_resize
6 failed, 37 passed, 2 skipped, 1 warning in 2.10s

~~~

**Solver note**

~~~
The failures match what the issue predicted, and the "must stay the same" cases already pass. The ViTImageProcessingTester collection error comes from the pytest version rather than my change, so I'm applying the fix next.


~~~

#### 11. edit

~~~
{
 "path": "/testbed/src/transformers/image_transforms.py",
 "old": "    if do_rescale is None:\n        if image.dtype == np.uint8:\n            do_rescale = False\n        elif np.allclose(image, image.astype(int)):\n            if np.all(0 <= image) and np.all(image <= 255):\n                do_rescale = False\n            else:\n                raise ValueError(\n                    \"The image to be converted to a PIL image contains values outside the range [0, 255], \"\n                    f\"got [{image.min()}, {image.max()}] which cannot be converted to uint8.\"\n                )\n        elif np.all(0 <= image) and np.all(image <= 1):\n            do_rescale = True\n        else:\n            raise ValueError(\n                \"The image to be converted to a PIL image contains values outside the range [0, 1], \"\n                f\"got [{image.min()}, {image.max()}] which cannot be converted to uint8.\"\n            )\n",
 "new": "    do_rescale = _rescale_for_pil_conversion(image) if do_rescale is None else do_rescale\n"
}
~~~

**Result 11**

~~~
Edited /testbed/src/transformers/image_transforms.py (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/src/transformers/image_transforms.py",
 "old": "def to_pil_image(\n",
 "new": "def _rescale_for_pil_conversion(image: np.ndarray) -> bool:\n    \"\"\"\n    Detects whether or not the image needs to be rescaled to the range [0, 255] before being converted to a PIL image.\n\n    The assumption is that if the image is of floating type with non-integer values in the range [0, 1], it needs to\n    be rescaled. An error is raised if the values cannot be converted to `uint8`.\n    \"\"\"\n    if image.dtype == np.uint8:\n        return False\n\n    if np.allclose(image, image.astype(int)):\n        if np.all(0 <= image) and np.all(image <= 255):\n            return False\n        raise ValueError(\n            \"The image to be converted to a PIL image contains values outside the range [0, 255], \"\n            f\"got [{image.min()}, {image.max()}] which cannot be converted to uint8.\"\n        )\n\n    if np.all(0 <= image) and np.all(image <= 1):\n        return True\n    raise ValueError(\n        \"The image to be converted to a PIL image contains values outside the range [0, 1], \"\n        f\"got [{image.min()}, {image.max()}] which cannot be converted to uint8.\"\n    )\n\n\ndef to_pil_image(\n"
}
~~~

**Result 12**

~~~
Edited /testbed/src/transformers/image_transforms.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/transformers/image_transforms.py",
 "old": "    if not isinstance(image, PIL.Image.Image):\n        image = to_pil_image(image)\n    height, width = size",
 "new": "    do_rescale = False\n    if not isinstance(image, PIL.Image.Image):\n        image = to_numpy_array(image)\n        do_rescale = _rescale_for_pil_conversion(image)\n        image = to_pil_image(image, do_rescale=do_rescale)\n    height, width = size"
}
~~~

**Result 13**

~~~
Edited /testbed/src/transformers/image_transforms.py (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/src/transformers/image_transforms.py",
 "old": "            resized_image, data_format, input_channel_dim=ChannelDimension.LAST\n        )\n    return resized_image",
 "new": "            resized_image, data_format, input_channel_dim=ChannelDimension.LAST\n        )\n        # If the image was rescaled to the range [0, 255] for the conversion to a PIL image, then we need to rescale it\n        # back to its original range.\n        resized_image = rescale(resized_image, 1 / 255) if do_rescale else resized_image\n    return resized_image"
}
~~~

**Result 14**

~~~
Edited /testbed/src/transformers/image_transforms.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/transformers/image_transforms.py",
 "old": "            returned.\n\n    Returns:\n        `np.ndarray`: The resized image.\n    \"\"\"\n    requires_backends(resize, [\"vision\"])",
 "new": "            returned.\n\n    Returns:\n        `np.ndarray`: The resized image. Its values are in the same range as the input image: an image with float values\n        in the range [0, 1] is returned with values in the range [0, 1]. The exception is `return_numpy=False`, as a\n        `PIL.Image.Image` can only store integer values in the range [0, 255].\n    \"\"\"\n    requires_backends(resize, [\"vision\"])"
}
~~~

#### 16. bash

~~~
cd /testbed && python -m pytest -q tests/test_image_transforms.py "tests/models/vit/test_image_processing_vit.py::ViTImageProcessingTest" 2>&1 | grep -E "^(FAILED|E  |>|tests.*Error)|passed|failed"; git diff src; sed -n 345,400p src/transformers/image_transforms.py
~~~

**Result 15**

~~~
Edited /testbed/src/transformers/image_transforms.py (1 replacement(s)).
~~~

**Result 16**

~~~
exit code 0, 13.2s
43 passed, 2 skipped in 1.84s
diff --git a/src/transformers/image_transforms.py b/src/transformers/image_transforms.py
index 8f3fac73d..31330ec0b 100644
--- a/src/transformers/image_transforms.py
+++ b/src/transformers/image_transforms.py
@@ -118,6 +118,32 @@ def rescale(
     return rescaled_image


+def _rescale_for_pil_conversion(image: np.ndarray) -> bool:
+    """
+    Detects whether or not the image needs to be rescaled to the range [0, 255] before being converted to a PIL image.
+
+    The assumption is that if the image is of floating type with non-integer values in the range [0, 1], it needs to
+    be rescaled. An error is raised if the values cannot be converted to `uint8`.
+    """
+    if image.dtype == np.uint8:
+        return False
+
+    if np.allclose(image, image.astype(int)):
+        if np.all(0 <= image) and np.all(image <= 255):
+            return False
+        raise ValueError(
+            "The image to be converted to a PIL image contains values outside the range [0, 255], "
+            f"got [{image.min()}, {image.max()}] which cannot be converted to uint8."
+        )
+
+    if np.all(0 <= image) and np.all(image <= 1):
+        return True
+    raise ValueError(
+        "The image to be converted to a PIL image contains values outside the range [0, 1], "
+        f"got [{image.min()}, {image.max()}] which cannot be converted to uint8."
+    )
+
+
 def to_pil_image(
     image: Union[np.ndarray, "PIL.Image.Image", "torch.Tensor", "tf.Tensor", "jnp.ndarray"],
     do_rescale: Optional[bool] = None,
@@ -157,24 +183,7 @@ def to_pil_image(
     image = np.squeeze(image, axis=-1) if image.shape[-1] == 1 else image

     # PIL.Image can only store uint8 values so we rescale the image to be between 0 and 255 if needed.
-    if do_rescale is None:
-        if image.dtype == np.uint8:
-            do_rescale = False
-        elif np.allclose(image, image.astype(int)):
-            if np.all(0 <= image) and np.all(image <= 255):
-                do_rescale = False
-            else:
-                raise ValueError(
-                    "The image to be converted to a PIL image contains values outside the range [0, 255], "
-                    f"got [{image.min()}, {image.max()}] which cannot be converted to uint8."
-                )
-        elif np.all(0 <= image) and np.all(image <= 1):
-            do_rescale = True
-        else:
-            raise ValueError(
-                "The image to be converted to a PIL image contains values outside the range [0, 1], "
-                f"got [{image.min()}, {image.max()}] which cannot be converted to uint8."
-            )
+    do_rescale = _rescale_for_pil_conversion(image) if do_rescale is None else do_rescale

     if do_rescale:
         image = rescale(image, 255)
@@ -276,7 +285,9 @@ def resize(
             returned.

     Returns:
-        `np.ndarray`: The resized image.
+        `np.ndarray`: The resized image. Its values are in the same range as the input image: an image with float values
+        in the range [0, 1] is returned with values in the range [0, 1]. The exception is `return_numpy=False`, as a
+        `PIL.Image.Image` can only store integer values in the range [0, 255].
     """
     requires_backends(resize, ["vision"])

@@ -291,8 +302,11 @@ def resize(

     # To maintain backwards compatibility with the resizing done in previous image feature extractors, we use
     # the pillow library to resize the image and then convert back to numpy
+    do_rescale = False
     if not isinstance(image, PIL.Image.Image):
-        image = to_pil_image(image)
+        image = to_numpy_array(image)
+        do_rescale = _rescale_for_pil_conversion(image)
+        image = to_pil_image(image, do_rescale=do_rescale)
     height, width = size
     # PIL images are in the format (width, height)
     resized_image = image.resize((width, height), resample=resample, reducing_gap=reducing_gap)
@@ -306,6 +320,9 @@ def resize(
         resized_image = to_channel_dimension_format(
             resized_image, data_format, input_channel_dim=ChannelDimension.LAST
         )
+        # If the image was rescaled to the range [0, 255] for the conversion to a PIL image, then we need to rescale it
+        # back to its original range.
+        resized_image = rescale(resized_image, 1 / 255) if do_rescale else resized_image
     return resized_image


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
            raise ValueError(f"mean must have {num_channels} elements if it is an iterable, got {len(mean)}")
    else:
        mean = [mean] * num_channels
    mean = np.array(mean, dtype=image.dtype)

    if isinstance(std, Iterable):
        if len(std) != num_channels:
            raise ValueError(f"std must have {num_channels} elements if it is an iterable, got {len(std)}")
    else:
        std = [std] * num_channels
    std = np.array(std, dtype=image.dtype)

    if input_data_format == ChannelDimension.LAST:
        image = (image - mean) / std
    else:
        image = ((image.T - mean) / std).T

    image = to_channel_dimension_format(image, data_format) if data_format is not None else image
    return image


def center_crop(
    image: np.ndarray,
    size: Tuple[int, int],
    data_format: Optional[Union[str, ChannelDimension]] = None,
    return_numpy: Optional[bool] = None,
) -> np.ndarray:
    """
    Crops the `image` to the specified `size` using a center crop. Note that if the image is too small to be cropped to
    the size given, it will be padded (so the returned result will always be of size `size`).

~~~

**Assistant**

~~~
Both files pass. Next I'll run every image, feature-extraction and processor test, since all the image processors share `resize`.
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed && export HF_HUB_OFFLINE=1; python -m pytest -q -n 8 -k \"not Tester or ImageTransformsTester\" tests/models/*/test_image_processing_*.py tests/test_image_transforms.py tests/utils/test_image_utils.py --continue-on-collection-errors 2>&1 | grep -vE \"_testMethodName\" | grep -E \"^(FAILED|E   )|passed|failed\" | sort | uniq -c | sort -rn | cut -c1-250 | head -50; ruff check src/transformers/image_transforms.py tests/test_image_transforms.py tests/models/vit/test_image_processing_vit.py 2>&1 | tail -3; black --check src/transformers/image_transforms.py tests/test_image_transforms.py tests/models/vit/test_image_processing_vit.py 2>&1 | tail -4",
 "timeout_s": 1500
}
~~~

**Result 17**

~~~
exit code 0, 133.9s
     26         """Raise an appropriate error when the HEAD call failed and we cannot locate a local file."""
     26                 raise ValueError("Force download failed due to the above error.") from head_call_error
     21 E           huggingface_hub.errors.LocalEntryNotFoundError: An error happened while trying to locate the file on the Hub and we cannot find the requested files in the local cache. Please check your connection and try again or make sure your I
     16 E       huggingface_hub.errors.OfflineModeIsEnabled: Cannot reach https://huggingface.co/datasets/shi-labs/oneformer_demo/resolve/main/ade20k_panoptic.json: offline mode is enabled. To disable it, please unset the `HF_HUB_OFFLINE` environment
      8 E   huggingface_hub.errors.OfflineModeIsEnabled: Cannot reach https://huggingface.co/datasets/shi-labs/oneformer_demo/resolve/main/ade20k_panoptic.json: offline mode is enabled. To disable it, please unset the `HF_HUB_OFFLINE` environment var
      8 E   huggingface_hub.errors.LocalEntryNotFoundError: An error happened while trying to locate the file on the Hub and we cannot find the requested files in the local cache. Please check your connection and try again or make sure your Internet
      7         #     _commit_hash: passed when we are chaining several calls to various files (e.g. when loading a tokenizer or
      5 E               huggingface_hub.errors.LocalEntryNotFoundError: Cannot find the requested files in the disk cache and outgoing traffic has been disabled. To enable hf.co look-ups and downloads online, set 'local_files_only' to False.
      4 E                   ConnectionError: Couldn't reach 'hf-internal-testing/fixtures_ade20k' on the Hub (OfflineModeIsEnabled)
      3 E       Checkout your internet connection or see how to run the library in offline mode at 'https://huggingface.co/docs/transformers/installation#offline-mode'."
      2 E       huggingface_hub.errors.OfflineModeIsEnabled: Cannot reach https://huggingface.co/datasets/nielsr/image-segmentation-toy-data/resolve/main/semantic_segmentation_image_1.png: offline mode is enabled. To disable it, please unset the `HF_
      2 E       huggingface_hub.errors.OfflineModeIsEnabled: Cannot reach https://huggingface.co/datasets/nielsr/image-segmentation-toy-data/resolve/main/instance_segmentation_image_1.png: offline mode is enabled. To disable it, please unset the `HF_
      2 E           Checkout your internet connection or see how to run the library in offline mode at 'https://huggingface.co/docs/transformers/installation#offline-mode'.
      2 E                   ConnectionError: Couldn't reach 'nielsr/ade20k-panoptic-demo' on the Hub (OfflineModeIsEnabled)
      1 FAILED tests/models/segformer/test_image_processing_segformer.py::SegformerImageProcessingTest::test_reduce_labels
      1 FAILED tests/models/segformer/test_image_processing_segformer.py::SegformerImageProcessingTest::test_call_segmentation_maps
      1 FAILED tests/models/pix2struct/test_image_processing_pix2struct.py::Pix2StructImageProcessingTest::test_expected_patches
      1 FAILED tests/models/pix2struct/test_image_processing_pix2struct.py::Pix2StructImageProcessingTest::test_call_vqa
      1 FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_post_process_semantic_segmentation
      1 FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_post_process_panoptic_segmentation
      1 FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_post_process_instance_segmentation
      1 FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_init_without_params
      1 FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_image_processor_to_json_string
      1 FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_image_processor_to_json_file
      1 FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_image_processor_from_and_save_pretrained
      1 FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_image_proc_properties
      1 FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_equivalence_pad_and_create_pixel_mask
      1 FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_cast_dtype_device
      1 FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_call_with_segmentation_maps
      1 FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_call_pytorch
      1 FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_call_pil
      1 FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_call_numpy
      1 FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_binary_mask_to_rle
      1 FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_batch_feature
      1 FAILED tests/models/maskformer/test_image_processing_maskformer.py::MaskFormerImageProcessingTest::test_integration_semantic_segmentation
      1 FAILED tests/models/maskformer/test_image_processing_maskformer.py::MaskFormerImageProcessingTest::test_integration_panoptic_segmentation
      1 FAILED tests/models/maskformer/test_image_processing_maskformer.py::MaskFormerImageProcessingTest::test_integration_instance_segmentation
      1 FAILED tests/models/mask2former/test_image_processing_mask2former.py::Mask2FormerImageProcessingTest::test_integration_semantic_segmentation
      1 FAILED tests/models/mask2former/test_image_processing_mask2former.py::Mask2FormerImageProcessingTest::test_integration_panoptic_segmentation
      1 FAILED tests/models/mask2former/test_image_processing_mask2former.py::Mask2FormerImageProcessingTest::test_integration_instance_segmentation
      1 FAILED tests/models/beit/test_image_processing_beit.py::BeitImageProcessingTest::test_reduce_labels
      1 FAILED tests/models/beit/test_image_processing_beit.py::BeitImageProcessingTest::test_call_segmentation_maps
      1 FAILED tests/models/auto/test_image_processing_auto.py::AutoImageProcessorTest::test_revision_not_found
      1 FAILED tests/models/auto/test_image_processing_auto.py::AutoImageProcessorTest::test_repo_not_found
      1 FAILED tests/models/auto/test_image_processing_auto.py::AutoImageProcessorTest::test_image_processor_not_found
      1 FAILED tests/models/auto/test_image_processing_auto.py::AutoImageProcessorTest::test_image_processor_from_model_shortcut
      1 FAILED tests/models/auto/test_image_processing_auto.py::AutoImageProcessorTest::test_from_pretrained_dynamic_image_processor
      1 E       socket.gaierror: [Errno -3] Temporary failure in name resolution
      1 E       huggingface_hub.errors.OfflineModeIsEnabled: Cannot reach https://huggingface.co/ybelkada/fonts/resolve/main/Arial.TTF: offline mode is enabled. To disable it, please unset the `HF_HUB_OFFLINE` environment variable.
      1 E       AssertionError: "hf-internal-testing/config-no-model does not appear to have a file named preprocessor_config.json." does not match "We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached fil
/usr/bin/bash: line 1: ruff: command not found
All done! ✨ 🍰 ✨
3 files would be left unchanged.

~~~

#### 18. bash

~~~
cd /testbed && awk 'length>119' src/transformers/image_transforms.py; git status --short
~~~

**Result 18**

~~~
exit code 0, 0.4s
# Logic adapted from torchvision resizing logic: https://github.com/pytorch/vision/blob/511924c1ced4ce0461197e5caa64ce5b9e558aab/torchvision/transforms/functional.py#L366
            [`torchvision.transforms.Resize`](https://pytorch.org/vision/stable/transforms.html#torchvision.transforms.Resize)
        `np.ndarray`: The resized image. Its values are in the same range as the input image: an image with float values
 M src/transformers/image_transforms.py
 M tests/models/vit/test_image_processing_vit.py
 M tests/test_image_transforms.py

~~~

#### 19. edit

~~~
{
 "path": "/testbed/src/transformers/image_transforms.py",
 "old": "        `np.ndarray`: The resized image. Its values are in the same range as the input image: an image with float values\n        in the range [0, 1] is returned with values in the range [0, 1]. The exception is `return_numpy=False`, as a\n        `PIL.Image.Image` can only store integer values in the range [0, 255].",
 "new": "        `np.ndarray`: The resized image. Its values are in the same range as those of the input image: an image with\n        float values in the range [0, 1] is returned with values in the range [0, 1]. The exception is\n        `return_numpy=False`, as a `PIL.Image.Image` can only store integer values in the range [0, 255]."
}
~~~

**Result 19**

~~~
Edited /testbed/src/transformers/image_transforms.py (1 replacement(s)).
~~~

#### 20. bash

~~~
cd /testbed && python -m pytest -q tests/test_image_transforms.py 2>&1 | tail -2; awk 'length>119' src/transformers/image_transforms.py | wc -l
~~~

**Result 20**

~~~
exit code 0, 4.8s
.............................s.s.                                        [100%]
31 passed, 2 skipped in 0.18s
2

~~~

**Assistant**

~~~
`ViTImageProcessor` now treats float images in [0, 1] the same way whether or not `do_resize` is set. However, the issue's `do_resize=True` example no longer gives matching results on the default settings; see the behaviour change below.

**Cause:** `resize()` converts the image to PIL, which only stores 0–255 integers, so it silently multiplied [0, 1] floats by 255 and never undid it. With resizing on, the later 1/255 rescale happened to cancel that out. With resizing off, the image was divided by 255 a second time.

**Fix** (`src/transformers/image_transforms.py`):
- `resize()` now returns values in the range it was given. If it had to scale up to 0–255 for PIL, it scales back down afterwards.
- The check for whether scaling is needed moved, unchanged, out of `to_pil_image` into a small helper that both functions use.
- Integer images, 0/1 masks and the out-of-range errors behave as before. With `return_numpy=False` you still get a 0–255 PIL image, and the docstring now says so.
- The fix applies to every image processor that uses this `resize()`, not just ViT.

**Behaviour change:** `do_rescale=True` now always multiplies by the rescale factor. For tensors already in [0, 1], such as `ToTensor()` output, pass `do_rescale=False`, with or without resizing:

```py
extractor(to_tens(im), return_tensors="pt", do_rescale=False)
```

Code that passed [0, 1] floats with the default settings and relied on the hidden scaling will now get differently scaled output. The alternative was to skip rescaling whenever an image looks like it is already in [0, 1]. I didn't do that because it means guessing, and it would override an explicit `do_rescale=True`.

**Tests:** I added tests for `resize()` (value ranges, layouts, masks, PIL output, torch input) and a ViT test comparing results with and without resizing. The ones covering this bug failed before the fix, and all of them pass now. In the wider image-processor tests, the remaining failures come from files that have to be downloaded from the Hub, which this offline container can't do. That includes nearly all the OneFormer tests, so OneFormer is effectively unchecked here. TensorFlow and JAX aren't installed, so those inputs weren't tested either.
~~~

Session completed.
