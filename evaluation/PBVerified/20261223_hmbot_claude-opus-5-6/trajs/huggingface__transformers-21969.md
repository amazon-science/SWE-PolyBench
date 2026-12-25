# huggingface__transformers-21969

Local evaluation result: resolved.

Submitted patch SHA-256: `7e8e06b3bf500c09dc634935ccd95d8ce5106698aa3dd5d1458e51945bd0d043`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3 && git status --short | head && cat src/transformers/image_transforms.py | sed -n 1,420p
~~~

#### 2. bash

~~~
cd /testbed && sed -n 1,330p tests/test_image_transforms.py; git log --oneline -- src/transformers/image_transforms.py | head -20; grep -rn "to_pil_image\|do_rescale=" src/transformers --include=*.py | grep -v "do_rescale=do_rescale"
~~~

**Result 1**

~~~
exit code 0, 1.2s
0bb17295f Disable DDP for neuron (#21953)
bc33fbf95 [CI] Fix ci  (#21940)
fcf813417 Update expected values in `XLMProphetNetModelIntegrationTest` (#21957)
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
            to `True` if the image type is a floating type, `False` otherwise.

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
    do_rescale = isinstance(image.flat[0], (float, np.float32, np.float64)) if do_rescale is None else do_rescale
    if do_rescale:
        image = rescale(image, 255)
    image = image.astype(np.uint8)
    return PIL.Image.fromarray(image)


# Logic adapted from torchvision resizing logic: https://github.com/pytorch/vision/blob/511924c1ced4ce0461197e5caa64ce5b9e558aab/torchvision/transforms/functional.py#L366
def get_resize_output_image_size(
    input_image: np.ndarra
...[1422 characters omitted]...
al*):
            The maximum allowed for the longer edge of the resized image: if the longer edge of the image is greater
            than `max_size` after being resized according to `size`, then the image is resized again so that the longer
            edge is equal to `max_size`. As a result, `size` might be overruled, i.e the smaller edge may be shorter
            than `size`. Only used if `default_to_square` is `False`.

    Returns:
        `tuple`: The target (height, width) dimension of the output image after resizing.
    """
    if isinstance(size, (tuple, list)):
        if len(size) == 2:
            return tuple(size)
        elif len(size) == 1:
            # Perform same logic as if size was an int
            size = size[0]
        else:
            raise ValueError("size must have 1 or 2 elements if it is a list or tuple")

    if default_to_square:
        return (size, size)

    height, width = get_image_size(input_image)
    short, long = (width, height) if width <= height else (height, width)
    requested_new_short = size

    new_short, new_long = requested_new_short, int(requested_new_short * long / short)

    if max_size is not None:
        if max_size <= requested_new_short:
            raise ValueError(
                f"max_size = {max_size} must be strictly greater than the requested "
                f"size for the smaller edge size = {size}"
            )
        if new_long > max_size:
            new_short, new_long = int(max_size * new_short / new_long), max_size

    return (new_long, new_short) if width <= height else (new_short, new_long)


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

    Args:
        image (`np.ndarray`):
            The image to crop.
        size (`Tuple[int, int]`):
            The target size for the cropped image.
        data_format (`str` or `ChannelDimension`, *optional*):
            The channel dimension format for the output image. Can be one of:
                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
            If unset, will use the inferred format of the input image.
        return_numpy (`bool`, *optional*):
            Whether or not to return the cropped image as a numpy array. Used for backwards compatibility with the
            previous ImageFeatureExtractionMixin method.
                - Unset: will return the same type as the input image.
                - `True`: will return a numpy array.
                - `False`: will return a `PIL.Image.Image` object.
    Returns:
        `np.ndarray`: The cropped image.
    """
    requires_backends(center_crop, ["vision"])

    if isinstance(image, PIL.Image.Image):
        warnings.warn(
            "PIL.Image.Image inputs are deprecated and will be removed in v4.26.0. Please use numpy arrays instead.",
            FutureWarning,
        )
        image = to_numpy_array(image)
        return_numpy = False if return_numpy is None else return_numpy
    else:
        return_numpy = True if return_numpy is None else return_numpy

    if not isinstance(image, np.ndarray):
        raise ValueError(f"Input image must be of type np.ndarray, got {type(image)}")

    if not isinstance(size, Iterable) or len(size) != 2:
        raise ValueError("size must have 2 elements representing the height and width of the output image")

    input_data_format = infer_channel_dimension_format(image)
    output_data_format = data_format if data_format is not None else input_data_format

    # We perform the crop in (C, H, W) format and then convert to the output format
    image = to_channel_dimension_format(image, ChannelDimension.FIRST)

    orig_height, orig_width = get_image_size(image)
    crop_height, crop_width = size
    crop_height, crop_width = int(crop_height), int(crop_width)

    # In case size is odd, (image_shape[0] + size[0]) // 2 won't give the proper result.
    top = (orig_height - crop_height) // 2
    bottom = top + crop_height
    # In case size is odd, (image_shape[1] + size[1]) // 2 won't give the proper result.
    left = (orig_width - crop_width) // 2
    right = left + crop_width

    # Check if cropped area is within image boundaries
    if top >= 0 and bottom <= orig_height and left >= 0 and right <= orig_width:

~~~

**Result 2**

~~~
exit code 0, 1.1s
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
        self.assertEqual(get_resize_output_ima
...[311 characters omitted]...
l(get_resize_output_image_size(image, [10, 20]), (10, 20))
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

        # test numpy array input
        color = np.array(
            [
                [
                    [213, 54, 165],
                    [88, 207, 39],
                    [156, 108, 128],
                ],
                [
                    [183, 194, 46],
                    [137, 58, 88],
                    [114, 131, 233],
                ],
            ]
        )
        expected = np.array([[10827477, 2608984, 8416412], [3064503, 5782153, 15303538]])
        self.assertTrue(np.allclose(rgb_to_id(color), expected))

    def test_id_to_rgb(self):
        # test int input
        self.assertEqual(id_to_rgb(16712829), [125, 4, 255])

        # test array input
        id_array = np.array([[10827477, 2608984, 8416412], [3064503, 5782153, 15303538]])
        color = np.array(
            [
                [
                    [213, 54, 165],
                    [88, 207, 39],
                    [156, 108, 128],
                ],
                [
                    [183, 194, 46],
                    [137, 58, 88],
633e5e89f [Refactor] Relative imports wherever we can (#21880)
491e95187 Move convert_to_rgb to image_transforms module (#20784)
30d8919ab in the resize() function in image_transforms.py, the line 267: (#20728)
b58beebe7 Add vision requirement to image transforms (#20712)
cf1b8c34c Fix donut image processor (#20625)
ae1cffaf3 Add Donut image processor (#20425)
81c46679b [Image Transformers] to_pil fix float edge cases (#20406)
b98269425 Add padding image transformation (#19838)
3a780cc57 Image transforms functionality used instead (#20278)
4c7e8d090 Add object detection + segmentation transforms (#20003)
6cc06d173 Fix type - update any PIL.Image.Resampling (#20172)
a6b775988 Add Image Processors (#19796)
5041bc351 Image transforms add center crop (#19718)
a23819ed6 Clean up deprecation warnings (#19654)
4181320b8 Add normalize to image transforms module (#19544)
1973b7716 Image transforms library (#18520)
src/transformers/models/layoutlmv3/image_processing_layoutlmv3.py:22:from ...image_transforms import normalize, rescale, resize, to_channel_dimension_format, to_pil_image
src/transformers/models/layoutlmv3/image_processing_layoutlmv3.py:60:    pil_image = to_pil_image(image)
src/transformers/models/layoutlmv2/image_processing_layoutlmv2.py:22:from ...image_transforms import resize, to_channel_dimension_format, to_pil_image
src/transformers/models/layoutlmv2/image_processing_layoutlmv2.py:59:    pil_image = to_pil_image(image)
src/transformers/models/mask2former/image_processing_mask2former.py:623:            do_rescale=False,
src/transformers/models/align/convert_align_tf_to_hf.py:334:        do_rescale=False,
src/transformers/models/oneformer/image_processing_oneformer.py:598:            do_rescale=False,
src/transformers/models/owlvit/image_processing_owlvit.py:136:        do_rescale=True,
src/transformers/models/maskformer/image_processing_maskformer.py:644:            do_rescale=False,
src/transformers/models/flava/image_processing_flava.py:693:                    do_rescale=codebook_do_rescale,
src/transformers/models/beit/image_processing_beit.py:348:            do_rescale=False,
src/transformers/models/segformer/image_processing_segformer.py:299:            do_rescale=False,
src/transformers/image_utils.py:299:    def to_pil_image(self, image, rescale=None):
src/transformers/image_utils.py:483:            image = self.to_pil_image(image)
src/transformers/image_utils.py:625:            image = self.to_pil_image(image)
src/transformers/image_transforms.py:121:def to_pil_image(
src/transformers/image_transforms.py:139:    requires_backends(to_pil_image, ["vision"])
src/transformers/image_transforms.py:275:        image = to_pil_image(image)
src/transformers/image_transforms.py:447:        new_image = to_pil_image(new_image)

~~~

#### 3. bash

~~~
cd /testbed && sed -n 255,440p src/transformers/image_utils.py; grep -rn "to_pil_image\|ImageFeatureExtractionMixin" src/transformers tests docs/source/en --include=* -l | grep -v pyc
~~~

#### 4. bash

~~~
cd /testbed && sed -n 470,500p src/transformers/image_utils.py; sed -n 610,640p src/transformers/image_utils.py; sed -n 420,460p src/transformers/image_transforms.py; grep -n "to_pil\|def test\|rescale" tests/utils/test_image_utils.py; sed -n 40,240p tests/utils/test_image_utils.py
~~~

#### 5. bash

~~~
cd /testbed && git show 81c46679b | head -150; git log --oneline -5 -- tests/utils/test_image_utils.py; ls tests/models/*/test_image_processing* | wc -l
~~~

**Result 3**

~~~
exit code 0, 1.9s

    Args:
        image (`str` or `PIL.Image.Image`):
            The image to convert to the PIL Image format.

    Returns:
        `PIL.Image.Image`: A PIL Image.
    """
    requires_backends(load_image, ["vision"])
    if isinstance(image, str):
        if image.startswith("http://") or image.startswith("https://"):
            # We need to actually check for a real protocol, otherwise it's impossible to use a local file
            # like http_huggingface_co.png
            image = PIL.Image.open(requests.get(image, stream=True).raw)
        elif os.path.isfile(image):
            image = PIL.Image.open(image)
        else:
            raise ValueError(
                f"Incorrect path or url, URLs must start with `http://` or `https://`, and {image} is not a valid path"
            )
    elif isinstance(image, PIL.Image.Image):
        image = image
    else:
        raise ValueError(
            "Incorrect format used for image. Should be an url linking to an image, a local path, or a PIL image."
        )
    image = PIL.ImageOps.exif_transpose(image)
    image = image.convert("RGB")
    return image


# In the future we can add a TF implementation here when we have TF models.
class ImageFeatureExtractionMixin:
    """
    Mixin that contain utilities for preparing image features.
    """

    def _ensure_format_supported(self, image):
        if not isinstance(image, (PIL.Image.Image, np.ndarray)) and not is_torch_tensor(image):
            raise ValueError(
                f"Got type {type(image)} which is not supported, only `PIL.Image.Image`, `np.array` and "
                "`torch.Tensor` are."
            )

    def to_pil_image(self, image, rescale=None):
        """
        Converts `image` to a PIL Image. Optionally rescales it and puts the channel dimension back as the last axis if
        needed.

        Args:
            image (`PIL.Image.Image` or `numpy.ndarray` or `torch.Tensor`):
                The image to convert to the PIL Image format.
            rescale (`bool`, *optional*):
                Whether or not to apply the scaling factor (to make pixel values integers between 0 and 255). Will
                default to `True` if the image type is a floating type, `False` otherwise.
        """
        self._ensure_format_supported(image)

        if is_torch_tensor(image):
            image = image.numpy()

        if isinstance(image, np.ndarray):
            if rescale is None:
                # rescale default to the array being of floating type.
                rescale = isinstance(image.flat[0], np.floating)
            # If the channel as been moved to first dim, we put it back at the end.
            if image.ndim == 3 and image.shape[0] in [1, 3]:
                image = image.transpose(1, 2, 0)
            if rescale:
                image = image * 255
            image = image.astype(np.uint8)
            return PIL.Image.fromarray(image)
        return image

    def convert_rgb(self, image):
        """
        Converts `PIL.Image.Image` to RGB format.

        Args:
            image (`PIL.Image.Image`):
                The image to convert.
        """
        self._ensure_format_supported(image)
        if not isinstance(image, PIL.Image.Image):
            return image

        return image.convert("RGB")

    def rescale(self, image: np.ndarray, scale: Union[float, int]) -> np.ndarray:
        """
        Rescale a numpy image by scale amount
        """
        self._ensure_format_supported(image)
        return image * scale

    def to_numpy_array(self, image, rescale=None, channel_first=True):
        """
        Converts `image` to a numpy array. Optionally rescales it and puts the channel dimension as the first
        dimension.

        Args:
            image (`PIL.Image.Image` or `np.ndarray` or `torch.Tensor`):
                The image to convert to a NumPy array.
            rescale (`bool`, *optional*):
                Whether or not to apply the scaling factor (to make pixel values floats between 0. and 1.). Will
                default to `True` if the image is a PIL Image or an array/tensor of integers, `False` otherwise.
            channel_first (`bool`, *optional*, defaults to `True`):
                Whether or not to permute the dimensions of the image to put the channel dimension first.
        """
        self._ensure_format_supported(image)

        if isinstance(image, PIL.Image.Image):
            image = np.array(image)

        if is_torch_tensor(image):
            image = image.numpy()

        rescale = isinstance(image.flat[0], np.integer) if rescale is None else rescale

        if rescale:
            image = self.rescale(image.astype(np.float32), 1 / 255.0)

        if channel_first and image.ndim == 3:
            image = image.transpose(2, 0, 1)

        return image

    def expand_dims(self, image):
        """
        Expands 2-dimensional `image` to 3 dimensions.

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
                image = self.rescale(image.astype(np.float32), 1 / 255.0)
            elif is_torch_tensor(image):
                image = self.rescale(image.float(), 1 / 255.0)

        if isinstance(image, np.ndarray):
            if not isinstance(mean, np.ndarray):
                mean = np.array(mean).astype(image.dtype)
            if not isinstance(std, np.ndarray):
                std = np.array(std).astype(image.dtype)
        elif is_torch_tensor(image):
            import torch

            if not isinstance(mean, torch.Tensor):
                mean = torch.tensor(mean)
            if not isinstance(std, torch.Tensor):
src/transformers/models/layoutlmv3/image_processing_layoutlmv3.py
src/transformers/models/layoutlmv2/image_processing_layoutlmv2.py
src/transformers/models/vision_text_dual_encoder/modeling_flax_vision_text_dual_encoder.py
src/transformers/utils/dummy_vision_objects.py
src/transformers/__init__.py
src/transformers/image_utils.py
src/transformers/image_transforms.py
tests/utils/test_image_utils.py
tests/test_image_transforms.py
docs/source/en/internal/image_processing_utils.mdx
docs/source/en/main_classes/feature_extractor.mdx

~~~

**Result 4**

~~~
exit code 0, 0.7s
                The maximum allowed for the longer edge of the resized image: if the longer edge of the image is
                greater than `max_size` after being resized according to `size`, then the image is resized again so
                that the longer edge is equal to `max_size`. As a result, `size` might be overruled, i.e the smaller
                edge may be shorter than `size`. Only used if `default_to_square` is `False`.

        Returns:
            image: A resized `PIL.Image.Image`.
        """
        resample = resample if resample is not None else PILImageResampling.BILINEAR

        self._ensure_format_supported(image)

        if not isinstance(image, PIL.Image.Image):
            image = self.to_pil_image(image)

        if isinstance(size, list):
            size = tuple(size)

        if isinstance(size, int) or len(size) == 1:
            if default_to_square:
                size = (size, size) if isinstance(size, int) else (size[0], size[0])
            else:
                width, height = image.size
                # specified size only for the smallest edge
                short, long = (width, height) if width <= height else (height, width)
                requested_new_short = size if isinstance(size, int) else size[0]

                if short == requested_new_short:
                    return image

                new_short, new_long = requested_new_short, int(requested_new_short * long / short)
        counter clockwise around its centre.

        Args:
            image (`PIL.Image.Image` or `np.ndarray` or `torch.Tensor`):
                The image to rotate. If `np.ndarray` or `torch.Tensor`, will be converted to `PIL.Image.Image` before
                rotating.

        Returns:
            image: A rotated `PIL.Image.Image`.
        """
        resample = resample if resample is not None else PIL.Image.NEAREST

        self._ensure_format_supported(image)

        if not isinstance(image, PIL.Image.Image):
            image = self.to_pil_image(image)

        return image.rotate(
            angle, resample=resample, expand=expand, center=center, translate=translate, fillcolor=fillcolor
        )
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

44:    def test_conversion_image_to_array(self):
48:        # Conversion with defaults (rescale + channel first)
53:        # Conversion with rescale and not channel first
59:        # Conversion with no rescale and channel first
60:        array3 = feature_extractor.to_numpy_array(image, rescale=False)
65:        # Conversion with no rescale and not channel first
66:        array4 = feature_extractor.to_numpy_array(image, rescale=False, channel_first=False)
71:    def test_conversion_array_to_array(self):
75:        # By default, rescale (for an array of ints) and channel permute
87:        # Force rescale to False
88:        array3 = feature_extractor.to_numpy_array(array, rescale=False)
93:        # Force rescale to False and no channel permute
94:        array4 = feature_extractor.to_numpy_array(array, rescale=False, channel_first=False)
99:        # Now test the default rescale for a float array (defaults to False)
105:    def test_make_list_of_images_numpy(self):
135:    def test_make_list_of_images_torch(self):
158:    def test_conversion_torch_to_array(self):
163:        # By default, rescale (for a tensor of ints) and channel permute
175:        # Force rescale to False
176:        array3 = feature_extractor.to_numpy_array(array, rescale=False)
181:        # Force rescale to False and no channel permute
182:        array4 = feature_extractor.to_numpy_array(array, rescale=False, channel_first=False)
187:        # Now test the default rescale for a float tensor (defaults to False)
193:    def test_conversion_image_to_image(self):
197:        # On an image, `to_pil_image1` is a noop.
198:        image1 = feature_extractor.to_pil_image(image)
202:    def test_conversion_array_to_image(self):
206:        # By default, no rescale (for an array of ints)
207:        image1 = feature_extractor.to_pil_image(array)
212:        image2 = feature_extractor.to_pil_image(array.transpose(2, 0, 1))
216:        # If the array has floating type, it's rescaled by default.
217:        image3 = feature_extractor.to_pil_image(array.astype(np.float32) * (1 / 255.0))
221:        # You can override the default to rescale.
222:        image4 = feature_extractor.to_pil_image(array.astype(np.float32), rescale=False)
227:        image5 = fea
...[1313 characters omitted]...
:    def test_load_img_local(self):
490:    def test_load_img_rgba(self):
501:    def test_load_img_la(self):
512:    def test_load_img_l(self):
523:    def test_load_img_exif_transpose(self):
545:    def test_get_image_size(self):
557:    def test_infer_channel_dimension(self):
591:    def test_get_channel_dimension_axis(self):


@require_vision
class ImageFeatureExtractionTester(unittest.TestCase):
    def test_conversion_image_to_array(self):
        feature_extractor = ImageFeatureExtractionMixin()
        image = get_random_image(16, 32)

        # Conversion with defaults (rescale + channel first)
        array1 = feature_extractor.to_numpy_array(image)
        self.assertTrue(array1.dtype, np.float32)
        self.assertEqual(array1.shape, (3, 16, 32))

        # Conversion with rescale and not channel first
        array2 = feature_extractor.to_numpy_array(image, channel_first=False)
        self.assertTrue(array2.dtype, np.float32)
        self.assertEqual(array2.shape, (16, 32, 3))
        self.assertTrue(np.array_equal(array1, array2.transpose(2, 0, 1)))

        # Conversion with no rescale and channel first
        array3 = feature_extractor.to_numpy_array(image, rescale=False)
        self.assertTrue(array3.dtype, np.uint8)
        self.assertEqual(array3.shape, (3, 16, 32))
        self.assertTrue(np.array_equal(array1, array3.astype(np.float32) * (1 / 255.0)))

        # Conversion with no rescale and not channel first
        array4 = feature_extractor.to_numpy_array(image, rescale=False, channel_first=False)
        self.assertTrue(array4.dtype, np.uint8)
        self.assertEqual(array4.shape, (16, 32, 3))
        self.assertTrue(np.array_equal(array2, array4.astype(np.float32) * (1 / 255.0)))

    def test_conversion_array_to_array(self):
        feature_extractor = ImageFeatureExtractionMixin()
        array = np.random.randint(0, 256, (16, 32, 3), dtype=np.uint8)

        # By default, rescale (for an array of ints) and channel permute
        array1 = feature_extractor.to_numpy_array(array)
        self.assertTrue(array1.dtype, np.float32)
        self.assertEqual(array1.shape, (3, 16, 32))
        self.assertTrue(np.array_equal(array1, array.transpose(2, 0, 1).astype(np.float32) * (1 / 255.0)))

        # Same with no permute
        array2 = feature_extractor.to_numpy_array(array, channel_first=False)
        self.assertTrue(array2.dtype, np.float32)
        self.assertEqual(array2.shape, (16, 32, 3))
        self.assertTrue(np.array_equal(array2, array.astype(np.float32) * (1 / 255.0)))

        # Force rescale to False
        array3 = feature_extractor.to_numpy_array(array, rescale=False)
        self.assertTrue(array3.dtype, np.uint8)
        self.assertEqual(array3.shape, (3, 16, 32))
        self.assertTrue(np.array_equal(array3, array.transpose(2, 0, 1)))

        # Force rescale to False and no channel permute
        array4 = feature_extractor.to_numpy_array(array, rescale=False, channel_first=False)
        self.assertTrue(array4.dtype, np.uint8)
        self.assertEqual(array4.shape, (16, 32, 3))
        self.assertTrue(np.array_equal(array4, array))

        # Now test the default rescale for a float array (defaults to False)
        array5 = feature_extractor.to_numpy_array(array2)
        self.assertTrue(array5.dtype, np.float32)
        self.assertEqual(array5.shape, (3, 16, 32))
        self.assertTrue(np.array_equal(array5, array1))

    def test_make_list_of_images_numpy(self):
        # Test a single image is converted to a list of 1 image
        images = np.random.randint(0, 256, (16, 32, 3))
        images_list = make_list_of_images(images)
        self.assertEqual(len(images_list), 1)
        self.assertTrue(np.array_equal(images_list[0], images))
        self.assertIsInstance(images_list, list)

        # Test a batch of images is converted to a list of images
        images = np.random.randint(0, 256, (4, 16, 32, 3))
        images_list = make_list_of_images(images)
        self.assertEqual(len(images_list), 4)
        self.assertTrue(np.array_equal(images_list[0], images[0]))
        self.assertIsInstance(images_list, list)

        # Test a list of images is not modified
        images = [np.random.randint(0, 256, (16, 32, 3)) for _ in range(4)]
        images_list = make_list_of_images(images)
        self.assertEqual(len(images_list), 4)
        self.assertTrue(np.array_equal(images_list[0], images[0]))
        self.assertIsInstance(images_list, list)

        # Test batched masks with no channel dimension are converted to a list of masks
        masks = np.random.randint(0, 2, (4, 16, 32))
        masks_list = make_list_of_images(masks, expected_ndims=2)
        self.assertEqual(len(masks_list), 4)
        self.assertTrue(np.array_equal(masks_list[0], masks[0]))
        self.assertIsInstance(masks_list, list)

    @require_torch
    def test_make_list_of_images_torch(self):
        # Test a single image is converted to a list of 1 image
        images = torch.randint(0, 256, (16, 32, 3))
        images_list = make_list_of_images(images)
        self.assertEqual(len(images_list), 1)
        self.assertTrue(np.array_equal(images_list[0], images))
        self.assertIsInstance(images_list, list)

        # Test a batch of images is converted to a list of images
        images = torch.randint(0, 256, (4, 16, 32, 3))
        images_list = make_list_of_images(images)
        self.assertEqual(len(images_list), 4)
        self.assertTrue(np.array_equal(images_list[0], images[0]))
        self.assertIsInstance(images_list, list)

        # Test a list of images is left unchanged
        images = [torch.randint(0, 256, (16, 32, 3)) for _ in range(4)]
        images_list = make_list_of_images(images)
        self.assertEqual(len(images_list), 4)
        self.assertTrue(np.array_equal(images_list[0], images[0]))
        self.assertIsInstance(images_list, list)

    @require_torch
    def test_conversion_torch_to_array(self):
        feature_extractor = ImageFeatureExtractionMixin()
        tensor = torch.randint(0, 256, (16, 32, 3))
        array = tensor.numpy()

        # By default, rescale (for a tensor of ints) and channel permute
        array1 = feature_extractor.to_numpy_array(array)
        self.assertTrue(array1.dtype, np.float32)
        self.assertEqual(array1.shape, (3, 16, 32))
        self.assertTrue(np.array_equal(array1, array.transpose(2, 0, 1).astype(np.float32) * (1 / 255.0)))

        # Same with no permute
        array2 = feature_extractor.to_numpy_array(array, channel_first=False)
        self.assertTrue(array2.dtype, np.float32)
        self.assertEqual(array2.shape, (16, 32, 3))
        self.assertTrue(np.array_equal(array2, array.astype(np.float32) * (1 / 255.0)))

        # Force rescale to False
        array3 = feature_extractor.to_numpy_array(array, rescale=False)
        self.assertTrue(array3.dtype, np.uint8)
        self.assertEqual(array3.shape, (3, 16, 32))
        self.assertTrue(np.array_equal(array3, array.transpose(2, 0, 1)))

        # Force rescale to False and no channel permute
        array4 = feature_extractor.to_numpy_array(array, rescale=False, channel_first=False)
        self.assertTrue(array4.dtype, np.uint8)
        self.assertEqual(array4.shape, (16, 32, 3))
        self.assertTrue(np.array_equal(array4, array))

        # Now test the default rescale for a float tensor (defaults to False)
        array5 = feature_extractor.to_numpy_array(array2)
        self.assertTrue(array5.dtype, np.float32)
        self.assertEqual(array5.shape, (3, 16, 32))
        self.assertTrue(np.array_equal(array5, array1))

    def test_conversion_image_to_image(self):
        feature_extractor = ImageFeatureExtractionMixin()
        image = get_random_image(16, 32)

        # On an image, `to_pil_image1` is a noop.
        image1 = feature_extractor.to_pil_image(image)
        self.assertTrue(isinstance(image, PIL.Image.Image))
        self.assertTrue(np.array_equal(np.array(image), np.array(image1)))

    def test_conversion_array_to_image(self):
        feature_extractor = ImageFeatureExtractionMixin()
        array = np.random.randint(0, 256, (16, 32, 3), dtype=np.uint8)

        # By default, no rescale (for an array of ints)
        image1 = feature_extractor.to_pil_image(array)
        self.assertTrue(isinstance(image1, PIL.Image.Image))
        self.assertTrue(np.array_equal(np.array(image1), array))

        # If the array is channel-first, proper reordering of the channels is done.
        image2 = feature_extractor.to_pil_image(array.transpose(2, 0, 1))
        self.assertTrue(isinstance(image2, PIL.Image.Image))
        self.assertTrue(np.array_equal(np.array(image2), array))

        # If the array has floating type, it's rescaled by default.
        image3 = feature_extractor.to_pil_image(array.astype(np.float32) * (1 / 255.0))
        self.assertTrue(isinstance(image3, PIL.Image.Image))
        self.assertTrue(np.array_equal(np.array(image3), array))

        # You can override the default to rescale.
        image4 = feature_extractor.to_pil_image(array.astype(np.float32), rescale=False)
        self.assertTrue(isinstance(image4, PIL.Image.Image))
        self.assertTrue(np.array_equal(np.array(image4), array))

        # And with floats + channel first.
        image5 = feature_extractor.to_pil_image(array.transpose(2, 0, 1).astype(np.float32) * (1 / 255.0))
        self.assertTrue(isinstance(image5, PIL.Image.Image))
        self.assertTrue(np.array_equal(np.array(image5), array))

    @require_torch
    def test_conversion_tensor_to_image(self):
        feature_extractor = ImageFeatureExtractionMixin()
        tensor = torch.randint(0, 256, (16, 32, 3))
        array = tensor.numpy()

        # By default, no rescale (for a tensor of ints)
        image1 = feature_extractor.to_pil_image(tensor)
        self.assertTrue(isinstance(image1, PIL.Image.Image))
        self.assertTrue(np.array_equal(np.array(image1), array))

~~~

**Result 5**

~~~
exit code 0, 0.7s
commit 81c46679bd447d5cf81cfe3d797ccdc8ea40e5a4
Author: [author removed]
Date:   Wed Nov 23 13:47:59 2022 +0100

    [Image Transformers] to_pil fix float edge cases (#20406)

    * Correct type checking

    * up

diff --git a/src/transformers/image_transforms.py b/src/transformers/image_transforms.py
index 1909d04e2..a0a52d6fd 100644
--- a/src/transformers/image_transforms.py
+++ b/src/transformers/image_transforms.py
@@ -145,7 +145,7 @@ def to_pil_image(
     image = np.squeeze(image, axis=-1) if image.shape[-1] == 1 else image

     # PIL.Image can only store uint8 values, so we rescale the image to be between 0 and 255 if needed.
-    do_rescale = isinstance(image.flat[0], float) if do_rescale is None else do_rescale
+    do_rescale = isinstance(image.flat[0], (float, np.float32, np.float64)) if do_rescale is None else do_rescale
     if do_rescale:
         image = rescale(image, 255)
     image = image.astype(np.uint8)
diff --git a/tests/test_image_transforms.py b/tests/test_image_transforms.py
index 618181b00..89a6b135b 100644
--- a/tests/test_image_transforms.py
+++ b/tests/test_image_transforms.py
@@ -61,6 +61,8 @@ class ImageTransformsTester(unittest.TestCase):
         [
             ("numpy_float_channels_first", (3, 4, 5), np.float32),
             ("numpy_float_channels_last", (4, 5, 3), np.float32),
+            ("numpy_float_channels_first", (3, 4, 5), np.float64),
+            ("numpy_float_channels_last", (4, 5, 3), np.float64),
             ("numpy_int_channels_first", (3, 4, 5), np.int32),
             ("numpy_uint_channels_first", (3, 4, 5), np.uint8),
         ]
@@ -72,6 +74,27 @@ class ImageTransformsTester(unittest.TestCase):
         self.assertIsInstance(pil_image, PIL.Image.Image)
         self.assertEqual(pil_image.size, (5, 4))

+        # make sure image is correctly rescaled
+        self.assertTrue(np.abs(np.asarray(pil_image)).sum() > 0)
+
+    @parameterized.expand(
+        [
+            ("numpy_float_channels_first", (3, 4, 5), np.float32),
+            ("numpy_float_channels_first", (3, 4, 5), np.float64),
+            ("numpy_float_channels_last", (4, 5, 3), np.float32),
+            ("numpy_float_channels_last", (4, 5, 3), np.float64),
+        ]
+    )
+    @require_vision
+    def test_to_pil_image_from_float(self, name, image_shape, dtype):
+        image = np.random.rand(*image_shape).astype(dtype)
+        pil_image = to_pil_image(image)
+        self.assertIsInstance(pil_image, PIL.Image.Image)
+        self.assertEqual(pil_image.size, (5, 4))
+
+        # make sure image is correctly rescaled
+        self.assertTrue(np.abs(np.asarray(pil_image)).sum() > 0)
+
     @require_tf
     def test_to_pil_image_from_tensorflow(self):
         # channels_first
d18a1cba2 Accept batched tensor of images as input to image processor (#21144)
4181320b8 Add normalize to image transforms module (#19544)
1973b7716 Image transforms library (#18520)
49e44b216 Update feature extractor methods to enable type cast before normalize  (#18499)
29c10a41d [Test refactor 1/5] Per-folder tests reorganization (#15725)
36

~~~

#### 6. edit

~~~
{
 "path": "/testbed/tests/test_image_transforms.py",
 "old": "    @require_tf\n    def test_to_pil_image_from_tensorflow(self):",
 "new": "    @parameterized.expand(\n        [\n            (f\"numpy_{np.dtype(dtype).name}_{layout}\", shape, dtype)\n            for dtype in (np.float16, np.float32, np.float64)\n            for layout, shape in (\n                (\"channels_first\", (3, 4, 5)),\n                (\"channels_last\", (4, 5, 3)),\n                (\"one_channel\", (1, 4, 5)),\n            )\n        ]\n    )\n    @require_vision\n    def test_to_pil_image_float_value_range(self, name, image_shape, dtype):\n        image = np.random.randint(0, 256, image_shape, dtype=np.uint8)\n        image.flat[0], image.flat[1] = 0, 255\n        expected = np.asarray(to_pil_image(image))\n\n        # Floats which are already in [0, 255] are not rescaled\n        self.assertTrue(np.array_equal(np.asarray(to_pil_image(image.astype(dtype))), expected))\n\n        # Floats in [0, 1] are rescaled to [0, 255]\n        rescaled = np.asarray(to_pil_image((image / 255).astype(dtype))).astype(int)\n        self.assertTrue(np.abs(rescaled - expected).max() <= 1)\n\n        # The default can be overridden\n        ones = np.ones(image_shape, dtype=dtype)\n        self.assertEqual(np.asarray(to_pil_image(ones)).max(), 255)\n        self.assertEqual(np.asarray(to_pil_image(ones, do_rescale=False)).max(), 1)\n\n        # Values which can't be stored as uint8 raise an exception, instead of a platform dependent result\n        for low, high in [(-1, 1), (-10, 200), (0, 300), (0, np.nan), (0, np.inf)]:\n            invalid = np.zeros(image_shape, dtype=dtype)\n            invalid.flat[0], invalid.flat[1] = low, high\n            with self.assertRaises(ValueError):\n                to_pil_image(invalid)\n\n    @require_vision\n    def test_to_pil_image_float_rounding_errors(self):\n        # Rounding errors around 0 and 1 don't change how the image is interpreted\n        image = np.array([[[-1e-7, 0.5, 1 + 1e-6]]] * 3, dtype=np.float32)\n        self.assertEqual(np.asarray(to_pil_image(image))[0, :, 0].tolist(), [0, 127, 255])\n\n    @parameterized.expand([(\"bool\", bool), (\"uint8\", np.uint8), (\"int64\", np.int64)])\n    @require_vision\n    def test_to_pil_image_mask_not_rescaled(self, name, dtype):\n        mask = np.random.randint(0, 2, (3, 4, 5)).astype(dtype)\n        self.assertTrue(np.array_equal(np.asarray(to_pil_image(mask)), mask.transpose(1, 2, 0)))\n\n    @require_tf\n    def test_to_pil_image_from_tensorflow(self):"
}
~~~

**Result 6**

~~~
Edited /testbed/tests/test_image_transforms.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/tests/test_image_transforms.py",
 "old": "        self.assertEqual(resized_image.size, (40, 30))\n\n    def test_normalize(self):",
 "new": "        self.assertEqual(resized_image.size, (40, 30))\n\n        # Check the result doesn't depend on the dtype of an image with values in [0, 255]\n        expected_image = resize(image.astype(np.uint8), (30, 40))\n        for dtype in (np.int64, np.float32, np.float64):\n            self.assertTrue(np.array_equal(resize(image.astype(dtype), (30, 40)), expected_image))\n\n    def test_normalize(self):"
}
~~~

**Result 7**

~~~
Edited /testbed/tests/test_image_transforms.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "/testbed/tests/utils/test_image_utils.py",
 "old": "        self.assertTrue(isinstance(image5, PIL.Image.Image))\n        self.assertTrue(np.array_equal(np.array(image5), array))\n\n    @require_torch\n    def test_conversion_tensor_to_image(self):",
 "new": "        self.assertTrue(isinstance(image5, PIL.Image.Image))\n        self.assertTrue(np.array_equal(np.array(image5), array))\n\n        # Floats which are already between 0 and 255 are not rescaled.\n        image6 = feature_extractor.to_pil_image(array.astype(np.float32))\n        self.assertTrue(isinstance(image6, PIL.Image.Image))\n        self.assertTrue(np.array_equal(np.array(image6), array))\n\n        # Floats which can't be stored as uint8 raise an exception.\n        with self.assertRaises(ValueError):\n            feature_extractor.to_pil_image(array.astype(np.float32) - 300)\n\n    @require_torch\n    def test_conversion_tensor_to_image(self):"
}
~~~

#### 9. bash

~~~
cd /testbed && grep -n "def test\|^class\|^from\|^import\|    from" tests/models/mask2former/test_image_processing_mask2former.py; sed -n 150,225p tests/models/mask2former/test_image_processing_mask2former.py; grep -n "resize(" -B3 -A8 src/transformers/models/mask2former/image_processing_mask2former.py | sed -n 1,120p
~~~

**Result 8**

~~~
Edited /testbed/tests/utils/test_image_utils.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 9**

~~~
exit code 0, 0.4s
17:import unittest
19:import numpy as np
20:from datasets import load_dataset
21:from huggingface_hub import hf_hub_download
23:from transformers.testing_utils import require_torch, require_vision
24:from transformers.utils import is_torch_available, is_vision_available
26:from ...test_image_processing_common import ImageProcessingSavingTestMixin, prepare_image_inputs
33:        from transformers import Mask2FormerImageProcessor
34:        from transformers.models.mask2former.image_processing_mask2former import binary_mask_to_rle
35:        from transformers.models.mask2former.modeling_mask2former import Mask2FormerForUniversalSegmentationOutput
38:    from PIL import Image
41:class Mask2FormerImageProcessingTester(unittest.TestCase):
133:class Mask2FormerImageProcessingTest(ImageProcessingSavingTestMixin, unittest.TestCase):
143:    def test_image_processor_properties(self):
154:    def test_image_processor_from_dict_with_kwargs(self):
165:    def test_batch_feature(self):
168:    def test_call_pil(self):
200:    def test_call_numpy(self):
233:    def test_call_pytorch(self):
266:    def test_equivalence_pad_and_create_pixel_mask(self):
320:    def test_init_without_params(self):
323:    def test_with_size_divisor(self):
336:    def test_call_with_segmentation_maps(self):
357:    def test_integration_instance_segmentation(self):
417:    def test_integration_semantic_segmentation(self):
459:    def test_integration_panoptic_segmentation(self):
524:    def test_binary_mask_to_rle(self):
535:    def test_post_process_semantic_segmentation(self):
549:    def test_post_process_instance_segmentation(self):
573:    def test_post_process_panoptic_segmentation(self):
585:    def test_post_process_label_fusing(self):
        self.assertTrue(hasattr(image_processing, "max_size"))
        self.assertTrue(hasattr(image_processing, "ignore_index"))
        self.assertTrue(hasattr(image_processing, "num_labels"))

    def test_image_processor_from_dict_with_kwargs(self):
        image_processor = self.image_processing_class.from_dict(self.image_processor_dict)
        self.assertEqual(image_processor.size, {"shortest_edge": 32, "longest_edge": 1333})
        self.assertEqual(image_processor.size_divisor, 0)

        image_processor = self.image_processing_class.from_dict(
            self.image_processor_dict, size=42, max_size=84, size_divisibility=8
        )
        self.assertEqual(image_processor.size, {"shortest_edge": 42, "longest_edge": 84})
        self.assertEqual(image_processor.size_divisor, 8)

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

        expected_height, expected_width = self.image_processor_tester.get_expected_values(image_inputs)

        self.assertEqual(
            encoded_images.shape,
            (1, self.image_processor_tester.num_channels, expected_height, expected_width),
        )

        # Test batched
        expected_height, expected_width = self.image_processor_tester.get_expected_values(image_inputs, batched=True)

        encoded_images = image_processing(image_inputs, return_tensors="pt").pixel_values
        self.assertEqual(
            encoded_images.shape,
            (
                self.image_processor_tester.batch_size,
                self.image_processor_tester.num_channels,
                expected_height,
                expected_width,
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

        expected_height, expected_width = self.image_processor_tester.get_expected_values(image_inputs)

        self.assertEqual(
            encoded_images.shape,
            (1, self.image_processor_tester.num_channels, expected_height, expected_width),
        )

        # Test batched
        encoded_images = image_processing(image_inputs, return_tensors="pt").pixel_values

        expected_height, expected_width = self.image_processor_tester.get_expected_values(image_inputs, batched=True)

        self.assertEqual(
            encoded_images.shape,
            (
461-        )
462-        return self.size["longest_edge"]
463-
464:    def resize(
465-        self,
466-        image: np.ndarray,
467-        size: Dict[str, int],
468-        size_divisor: int = 0,
469-        resample: PILImageResampling = PILImageResampling.BILINEAR,
470-        data_format=None,
471-        **kwargs,
472-    ) -> np.ndarray:
--
501-            size_divisor=size_divisor,
502-            default_to_square=False,
503-        )
504:        image = resize(image, size=size, resample=resample, data_format=data_format)
505-        return image
506-
507-    def rescale(
508-        self, image: np.ndarray, rescale_factor: float, data_format: Optional[ChannelDimension] = None
509-    ) -> np.ndarray:
510-        """
511-        Rescale the image by the given factor.
512-        """
--
557-        image_std: Optional[Union[float, List[float]]] = None,
558-    ):
559-        if do_resize:
560:            image = self.resize(image, size=size, size_divisor=size_divisor, resample=resample)
561-        if do_rescale:
562-            image = self.rescale(image, rescale_factor=rescale_factor)
563-        if do_normalize:
564-            image = self.normalize(image, mean=image_mean, std=image_std)
565-        return image
566-
567-    def _preprocess_image(
568-        self,

~~~

#### 10. bash

~~~
{
 "command": "cd /testbed && python -m pytest -q -n 8 tests/utils/test_image_utils.py tests/test_image_transforms.py tests/models/*/test_image_processing*.py 2>&1 | tail -40",
 "timeout_s": 1500
}
~~~

**Result 10**

~~~
exit code 0, 58.1s
FAILED tests/models/auto/test_image_processing_auto.py::AutoImageProcessorTest::test_revision_not_found
FAILED tests/models/auto/test_image_processing_auto.py::AutoImageProcessorTest::test_repo_not_found
FAILED tests/models/auto/test_image_processing_auto.py::AutoImageProcessorTest::test_from_pretrained_dynamic_image_processor
FAILED tests/models/auto/test_image_processing_auto.py::AutoImageProcessorTest::test_image_processor_not_found
ERROR tests/models/beit/test_image_processing_beit.py
ERROR tests/models/blip/test_image_processing_blip.py
ERROR tests/models/bridgetower/test_image_processing_bridgetower.py
ERROR tests/models/chinese_clip/test_image_processing_chinese_clip.py
ERROR tests/models/clip/test_image_processing_clip.py
ERROR tests/models/conditional_detr/test_image_processing_conditional_detr.py
ERROR tests/models/convnext/test_image_processing_convnext.py
ERROR tests/models/deformable_detr/test_image_processing_deformable_detr.py
ERROR tests/models/deit/test_image_processing_deit.py
ERROR tests/models/deta/test_image_processing_deta.py
ERROR tests/models/detr/test_image_processing_detr.py
ERROR tests/models/donut/test_image_processing_donut.py
ERROR tests/models/dpt/test_image_processing_dpt.py
ERROR tests/models/efficientformer/test_image_processing_efficientformer.py
ERROR tests/models/efficientnet/test_image_processing_efficientnet.py
ERROR tests/models/flava/test_image_processing_flava.py
ERROR tests/models/glpn/test_image_processing_glpn.py
ERROR tests/models/imagegpt/test_image_processing_imagegpt.py
ERROR tests/models/layoutlmv2/test_image_processing_layoutlmv2.py
ERROR tests/models/layoutlmv3/test_image_processing_layoutlmv3.py
ERROR tests/models/levit/test_image_processing_levit.py
ERROR tests/models/mask2former/test_image_processing_mask2former.py
ERROR tests/models/maskformer/test_image_processing_maskformer.py
ERROR tests/models/mobilenet_v1/test_image_processing_mobilenet_v1.py
ERROR tests/models/mobilenet_v2/test_image_processing_mobilenet_v2.py
ERROR tests/models/mobilevit/test_image_processing_mobilevit.py
ERROR tests/models/oneformer/test_image_processing_oneformer.py
ERROR tests/models/owlvit/test_image_processing_owlvit.py
ERROR tests/models/poolformer/test_image_processing_poolformer.py
ERROR tests/models/segformer/test_image_processing_segformer.py
ERROR tests/models/swin2sr/test_image_processing_swin2sr.py
ERROR tests/models/videomae/test_image_processing_videomae.py
ERROR tests/models/vilt/test_image_processing_vilt.py
ERROR tests/models/vit/test_image_processing_vit.py
ERROR tests/models/yolos/test_image_processing_yolos.py
20 failed, 50 passed, 2 skipped, 5 warnings, 35 errors in 52.13s

~~~

#### 11. bash

~~~
{
 "command": "cd /testbed && python -m pytest -q tests/models/mask2former/test_image_processing_mask2former.py tests/models/clip/test_image_processing_clip.py 2>&1 | grep -E \"^E \" | sort | uniq -c; python -m pytest -q tests/utils/test_image_utils.py tests/test_image_transforms.py 2>&1 | grep -E \"^(E  |FAILED)|passed\" | cut -c1-200; python -m pip list 2>/dev/null | grep -iE \"^(torch|torchvision|datasets|numpy|pillow|tensorflow|jax) \"; sed -n 15,75p src/transformers/image_utils.py",
 "timeout_s": 900
}
~~~

**Result 11**

~~~
exit code 0, 28.3s
      2 E   ImportError: cannot import name 'set_access_token' from 'huggingface_hub' (/usr/local/lib/python3.10/site-packages/huggingface_hub/__init__.py)
E       AssertionError: False is not true
E                   ConnectionError: Couldn't reach 'hf-internal-testing/fixtures_image_utils' on the Hub (OfflineModeIsEnabled)
E                   ConnectionError: Couldn't reach 'hf-internal-testing/fixtures_image_utils' on the Hub (OfflineModeIsEnabled)
E                   ConnectionError: Couldn't reach 'hf-internal-testing/fixtures_image_utils' on the Hub (OfflineModeIsEnabled)
E                   ConnectionError: Couldn't reach 'hf-internal-testing/fixtures_image_utils' on the Hub (OfflineModeIsEnabled)
E           AssertionError: False is not true
E   AssertionError: np.False_ is not true
E   AssertionError: np.False_ is not true
E   AssertionError: np.False_ is not true
E   AssertionError: False is not true
E   AssertionError: False is not true
E   AssertionError: False is not true
E   AssertionError: False is not true
E   AssertionError: False is not true
E   AssertionError: False is not true
FAILED tests/utils/test_image_utils.py::ImageFeatureExtractionTester::test_conversion_array_to_image
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_exif_transpose
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_l - Co...
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_la - C...
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_rgba
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_resize - A...
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_float_value_range_0_numpy_float16_channels_first
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_float_value_range_1_numpy_float16_channels_last
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_float_value_range_2_numpy_float16_one_channel
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_float_value_range_3_numpy_float32_channels_first
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_float_value_range_4_numpy_float32_channels_last
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_float_value_range_5_numpy_float32_one_channel
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_float_value_range_6_numpy_float64_channels_first
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_float_value_range_7_numpy_float64_channels_last
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_to_pil_image_float_value_range_8_numpy_float64_one_channel
15 failed, 45 passed, 2 skipped in 6.49s
datasets                  4.0.0
numpy                     2.1.2
pillow                    11.0.0
torch                     2.5.1+cpu
torchvision               0.20.1+cpu

import os
from typing import TYPE_CHECKING, Dict, Iterable, List, Tuple, Union

import numpy as np
import requests
from packaging import version

from .utils import (
    ExplicitEnum,
    is_jax_tensor,
    is_tf_tensor,
    is_torch_available,
    is_torch_tensor,
    is_vision_available,
    requires_backends,
    to_numpy,
)
from .utils.constants import (  # noqa: F401
    IMAGENET_DEFAULT_MEAN,
    IMAGENET_DEFAULT_STD,
    IMAGENET_STANDARD_MEAN,
    IMAGENET_STANDARD_STD,
    OPENAI_CLIP_MEAN,
    OPENAI_CLIP_STD,
)


if is_vision_available():
    import PIL.Image
    import PIL.ImageOps

    if version.parse(version.parse(PIL.__version__).base_version) >= version.parse("9.1.0"):
        PILImageResampling = PIL.Image.Resampling
    else:
        PILImageResampling = PIL.Image

if TYPE_CHECKING:
    if is_torch_available():
        import torch


ImageInput = Union[
    "PIL.Image.Image", np.ndarray, "torch.Tensor", List["PIL.Image.Image"], List[np.ndarray], List["torch.Tensor"]
]  # noqa


class ChannelDimension(ExplicitEnum):
    FIRST = "channels_first"
    LAST = "channels_last"


def is_valid_image(img):
    return (
        (is_vision_available() and isinstance(img, PIL.Image.Image))
        or isinstance(img, np.ndarray)
        or is_torch_tensor(img)
        or is_tf_tensor(img)
        or is_jax_tensor(img)
    )


~~~

#### 12. edit

~~~
{
 "path": "/testbed/src/transformers/image_utils.py",
 "old": "# In the future we can add a TF implementation here when we have TF models.\nclass ImageFeatureExtractionMixin:",
 "new": "def should_rescale_for_pil_conversion(image: np.ndarray) -> bool:\n    \"\"\"\n    Detects whether `image` has to be multiplied by 255 before it is cast to `np.uint8` to create a PIL image.\n\n    Args:\n        image (`np.ndarray`):\n            The image to be converted to a PIL image.\n\n    Returns:\n        `bool`: `True` if the image has floating type and values between 0 and 1. `False` if it has floating type and\n        values between 0 and 255, or if it doesn't have a floating type.\n\n    Raises:\n        `ValueError`: if the image has floating type and values outside of these ranges. The result of casting such\n        values to `np.uint8` is undefined and differs between platforms.\n    \"\"\"\n    if not np.issubdtype(image.dtype, np.floating):\n        return False\n\n    # The cast to `np.uint8` truncates, so any value in (-1, 256) is safe. This leaves room for rounding errors.\n    min_value, max_value = float(image.min()), float(image.max())\n    if min_value * 255 > -1:\n        if max_value * 255 < 256:\n            return True\n        if max_value < 256:\n            return False\n\n    raise ValueError(\n        \"An image of floating type must have values between 0 and 1 or between 0 and 255 to be converted to a PIL \"\n        f\"image, got values between {min_value} and {max_value}.\"\n    )\n\n\n# In the future we can add a TF implementation here when we have TF models.\nclass ImageFeatureExtractionMixin:"
}
~~~

**Result 12**

~~~
Edited /testbed/src/transformers/image_utils.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/transformers/image_utils.py",
 "old": "                default to `True` if the image type is a floating type, `False` otherwise.\n        \"\"\"\n        self._ensure_format_supported(image)\n\n        if is_torch_tensor(image):\n            image = image.numpy()\n\n        if isinstance(image, np.ndarray):\n            if rescale is None:\n                # rescale default to the array being of floating type.\n                rescale = isinstance(image.flat[0], np.floating)",
 "new": "                default to `True` if the image type is a floating type and its values are between 0 and 1, `False`\n                otherwise.\n        \"\"\"\n        self._ensure_format_supported(image)\n\n        if is_torch_tensor(image):\n            image = image.numpy()\n\n        if isinstance(image, np.ndarray):\n            if rescale is None:\n                rescale = should_rescale_for_pil_conversion(image)"
}
~~~

**Result 13**

~~~
Edited /testbed/src/transformers/image_utils.py (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/src/transformers/image_transforms.py",
 "old": "            to `True` if the image type is a floating type, `False` otherwise.",
 "new": "            to `True` if the image type is a floating type and its values are between 0 and 1, `False` otherwise. If\n            unset, an image of floating type with values outside of the range [0, 255] raises a `ValueError`."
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
 "old": "    do_rescale = isinstance(image.flat[0], (float, np.float32, np.float64)) if do_rescale is None else do_rescale\n",
 "new": "    do_rescale = should_rescale_for_pil_conversion(image) if do_rescale is None else do_rescale\n"
}
~~~

**Result 15**

~~~
Edited /testbed/src/transformers/image_transforms.py (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/src/transformers/image_transforms.py",
 "old": "    infer_channel_dimension_format,\n    to_numpy_array,\n)",
 "new": "    infer_channel_dimension_format,\n    should_rescale_for_pil_conversion,\n    to_numpy_array,\n)"
}
~~~

**Result 16**

~~~
Edited /testbed/src/transformers/image_transforms.py (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/tests/models/mask2former/test_image_processing_mask2former.py",
 "old": "    def test_call_pytorch(self):",
 "new": "    def test_call_numpy_float(self):\n        # The result is the same for an image with values in [0, 255], whether it's stored as integers or floats\n        image_processing = self.image_processing_class(\n            ignore_index=255,\n            size={\"height\": 50, \"width\": 50},\n            image_mean=[0.485, 0.456, 0.406],\n            image_std=[0.229, 0.224, 0.225],\n        )\n        image = np.random.randint(0, 256, (3, 100, 100), dtype=np.uint8)\n        expected = image_processing([image], return_tensors=\"pt\").pixel_values\n        pixel_values = image_processing([image.astype(np.float32)], return_tensors=\"pt\").pixel_values\n        self.assertTrue(torch.equal(pixel_values, expected))\n\n    def test_call_pytorch(self):"
}
~~~

**Result 17**

~~~
Edited /testbed/tests/models/mask2former/test_image_processing_mask2former.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed && cat > /tmp/run.py <<'E'\nimport sys, huggingface_hub\nhuggingface_hub.set_access_token = lambda t: None\nimport pytest\nsys.exit(pytest.main(sys.argv[1:]))\nE\nexport PYTHONPATH=/testbed\nT=\"tests/utils/test_image_utils.py tests/test_image_transforms.py $(ls tests/models/*/test_image_processing*.py tests/models/*/test_feature_extraction*.py tests/models/*/test_processor*.py| tr '\\n' ' ')\"\npython /tmp/run.py -q -p no:cacheprovider $T > /tmp/after.txt 2>&1; tail -3 /tmp/after.txt\ngit stash push -q src; python /tmp/run.py -q -p no:cacheprovider $T > /tmp/before.txt 2>&1; git stash pop -q; tail -1 /tmp/before.txt\nfor f in before after; do grep -E \"^(FAILED|ERROR)\" /tmp/$f.txt | sed 's/ - .*//' | sort > /tmp/$f.l; done; diff /tmp/before.l /tmp/after.l; git status --short",
 "timeout_s": 3000
}
~~~

**Result 18**

~~~
exit code 0, 26.0s
ERROR tests/models/yolos/test_image_processing_yolos.py::YolosImageProcessingTester
!!!!!!!!!!!!!!!!!!! Interrupted: 48 errors during collection !!!!!!!!!!!!!!!!!!!
2 warnings, 48 errors in 7.83s
2 warnings, 48 errors in 5.86s
 M src/transformers/image_transforms.py
 M src/transformers/image_utils.py
 M tests/models/mask2former/test_image_processing_mask2former.py
 M tests/test_image_transforms.py
 M tests/utils/test_image_utils.py

~~~

#### 19. bash

~~~
cd /testbed && grep -E "^E  " /tmp/after.txt | sort | uniq -c; python -m pytest -q tests/utils/test_image_utils.py tests/test_image_transforms.py 2>&1 | tail -8; grep -n "set_access_token\|^from hugg" -A3 tests/test_image_processing_common.py tests/test_feature_extraction_common.py | head -40
~~~

**Result 19**

~~~
exit code 0, 7.1s
      1 E   AttributeError: 'ASTFeatureExtractionTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'BeitImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'BlipImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'BridgeTowerImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'CLIPImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'ChineseCLIPImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'ClapFeatureExtractionTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'ConditionalDetrImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'ConvNextImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'DPTImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'DeformableDetrImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'DeiTImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'DetaImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'DetrImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'DonutImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'EfficientFormerImageProcessorTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'EfficientNetImageProcessorTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'FlavaImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'GLPNImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'ImageGPTImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'LayoutLMv2ImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'LayoutLMv3ImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'LevitImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'MCTCTFeatureExtractionTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'MarkupLMFeatureExtractionTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'Mask2FormerImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'MaskFormerImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'MobileNetV1ImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'MobileNetV2ImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'MobileViTImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'OwlViTImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'PoolFormerImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'SegformerImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'Speech2TextFeatureExtractionTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'SpeechT5FeatureExtractionTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'Swin2SRImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'TvltFeatureExtractionTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'ViTImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'VideoMAEImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'ViltImageProcessingTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'Wav2Vec2FeatureExtractionTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'WhisperFeatureExtractionTester' object has no attribute '_testMethodName'
      1 E   AttributeError: 'YolosImageProcessingTester' object has no attribute '_testMethodName'
      1 E   ImportError: cannot import name 'LayoutXLMTokenizer' from 'transformers.models.layoutxlm' (/testbed/src/transformers/models/layoutxlm/__init__.py)
      1 E   ImportError: cannot import name 'SpeechT5Tokenizer' from 'transformers.models.speecht5' (/testbed/src/transformers/models/speecht5/__init__.py)
      1 E   ModuleNotFoundError: No module named 'sentencepiece'
      2 E   huggingface_hub.errors.LocalEntryNotFoundError: An error happened while trying to locate the file on the Hub and we cannot find the requested files in the local cache. Please check your connection and try again or make sure your Internet connection is on.
      2 E   huggingface_hub.errors.OfflineModeIsEnabled: Cannot reach https://huggingface.co/datasets/shi-labs/oneformer_demo/resolve/main/ade20k_panoptic.json: offline mode is enabled. To disable it, please unset the `HF_HUB_OFFLINE` environment variable.

/usr/local/lib/python3.10/site-packages/datasets/load.py:967: ConnectionError
=========================== short test summary info ============================
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_exif_transpose
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_l - Co...
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_la - C...
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_rgba
4 failed, 56 passed, 2 skipped in 1.45s
tests/test_image_processing_common.py:25:from huggingface_hub import HfFolder, delete_repo, set_access_token
tests/test_image_processing_common.py-26-from requests.exceptions import HTTPError
tests/test_image_processing_common.py-27-
tests/test_image_processing_common.py-28-from transformers import AutoImageProcessor, ViTImageProcessor
--
tests/test_image_processing_common.py:235:        set_access_token(TOKEN)
tests/test_image_processing_common.py-236-        HfFolder.save_token(TOKEN)
tests/test_image_processing_common.py-237-
tests/test_image_processing_common.py-238-    @classmethod
--
tests/test_feature_extraction_common.py:25:from huggingface_hub import HfFolder, delete_repo, set_access_token
tests/test_feature_extraction_common.py-26-from requests.exceptions import HTTPError
tests/test_feature_extraction_common.py-27-
tests/test_feature_extraction_common.py-28-from transformers import AutoFeatureExtractor, Wav2Vec2FeatureExtractor
--
tests/test_feature_extraction_common.py:103:        set_access_token(TOKEN)
tests/test_feature_extraction_common.py-104-        HfFolder.save_token(TOKEN)
tests/test_feature_extraction_common.py-105-
tests/test_feature_extraction_common.py-106-    @classmethod

~~~

**Solver note**

~~~
Only the network-dependent tests still fail in the core files. The per-model tests won't collect because of version mismatches, so I'm shimming them in my runner to compare before and after the fix.


~~~

#### 20. bash

~~~
{
 "command": "cd /testbed && cat > /tmp/run.py <<'E'\nimport sys, unittest, huggingface_hub\nhuggingface_hub.set_access_token = lambda t: None\nunittest.TestCase._testMethodName = \"runTest\"\nimport pytest\nsys.exit(pytest.main(sys.argv[1:]))\nE\nexport PYTHONPATH=/testbed\nT=\"$(ls tests/models/*/test_image_processing*.py tests/models/{clip,layoutlmv2,layoutlmv3,flava,owlvit,vilt,blip,chinese_clip,vision_text_dual_encoder,tvlt}/test_*process*.py tests/models/tvlt/test_feature*.py 2>/dev/null | sort -u | tr '\\n' ' ')\"\nR=\"python /tmp/run.py -q -p no:cacheprovider --continue-on-collection-errors --tb=line\"\ntimeout 1300 $R $T > /tmp/after.txt 2>&1; tail -1 /tmp/after.txt\ncp src/transformers/image_utils.py /tmp/iu.py; cp src/transformers/image_transforms.py /tmp/it.py\ngit stash push -q src; timeout 1300 $R $T > /tmp/before.txt 2>&1; git stash pop -q; tail -1 /tmp/before.txt\nfor f in before after; do grep -E \"^(FAILED|ERROR)\" /tmp/$f.txt | sed 's/ - .*//' | sort > /tmp/$f.l; done; diff /tmp/before.l /tmp/after.l\ncmp src/transformers/image_utils.py /tmp/iu.py; git status --short",
 "timeout_s": 2800
}
~~~

#### 21. bash

~~~
cd /testbed && (black --version && black --check src/transformers/image_*.py tests/test_image_transforms.py tests/utils/test_image_utils.py; ruff --version && ruff src/transformers/image_*.py) 2>&1 | tail; python utils/check_repo.py 2>&1 | tail -5; git diff src
~~~

**Result 20**

~~~
exit code 0, 83.1s
50 failed, 451 passed, 55 skipped, 44 warnings, 1 error in 25.64s
51 failed, 450 passed, 55 skipped, 44 warnings, 1 error in 30.35s
15d14
< FAILED tests/models/mask2former/test_image_processing_mask2former.py::Mask2FormerImageProcessingTest::test_call_numpy_float
 M src/transformers/image_transforms.py
 M src/transformers/image_utils.py
 M tests/models/mask2former/test_image_processing_mask2former.py
 M tests/test_image_transforms.py
 M tests/utils/test_image_utils.py

~~~

**Result 21**

~~~
exit code 0, 56.7s
black, 23.12.1 (compiled: yes)
Python (CPython) 3.10.18
All done! ✨ 🍰 ✨
5 files would be left unchanged.
/usr/bin/bash: line 1: ruff: command not found
Checking all models are in at least one auto class.
/testbed/utils/check_repo.py:342: UserWarning: Full repo consistency checks require all backends to be installed (with `pip install -e .[dev]` in the Transformers repo, the following are missing: TensorFlow, Flax. While it's probably fine as long as you didn't make any change in one of those backends modeling files, you should probably execute the command above to be on the safe side.
  warnings.warn(
Checking all names in auto name mappings are defined.
Checking all keys in auto name mappings are defined in `CONFIG_MAPPING_NAMES`.
diff --git a/src/transformers/image_transforms.py b/src/transformers/image_transforms.py
index 0ae19c43c..003ecc580 100644
--- a/src/transformers/image_transforms.py
+++ b/src/transformers/image_transforms.py
@@ -24,6 +24,7 @@ from .image_utils import (
     get_channel_dimension_axis,
     get_image_size,
     infer_channel_dimension_format,
+    should_rescale_for_pil_conversion,
     to_numpy_array,
 )
 from .utils import ExplicitEnum, TensorType, is_jax_tensor, is_tf_tensor, is_torch_tensor
@@ -131,7 +132,8 @@ def to_pil_image(
             The image to convert to the `PIL.Image` format.
         do_rescale (`bool`, *optional*):
             Whether or not to apply the scaling factor (to make pixel values integers between 0 and 255). Will default
-            to `True` if the image type is a floating type, `False` otherwise.
+            to `True` if the image type is a floating type and its values are between 0 and 1, `False` otherwise. If
+            unset, an image of floating type with values outside of the range [0, 255] raises a `ValueError`.

     Returns:
         `PIL.Image.Image`: The converted image.
@@ -156,7 +158,7 @@ def to_pil_image(
     image = np.squeeze(image, axis=-1) if image.shape[-1] == 1 else image

     # PIL.Image can only store uint8 values, so we rescale the image to be between 0 and 255 if needed.
-    do_rescale = isinstance(image.flat[0], (float, np.float32, np.float64)) if do_rescale is None else do_rescale
+    do_rescale = should_rescale_for_pil_conversion(image) if do_rescale is None else do_rescale
     if do_rescale:
         image = rescale(image, 255)
     image = image.astype(np.uint8)
diff --git a/src/transformers/image_utils.py b/src/transformers/image_utils.py
index 08ec05fa0..9b39604b7 100644
--- a/src/transformers/image_utils.py
+++ b/src/transformers/image_utils.py
@@ -283,6 +283,39 @@ def load_image(image: Union[str, "PIL.Image.Image"]) -> "PIL.Image.Image":
     return image


+def should_rescale_for_pil_conversion(image: np.ndarray) -> bool:
+    """
+    Detects whether `image` has to be multiplied by 255 before it is cast to `np.uint8` to create a PIL image.
+
+    Args:
+        image (`np.ndarray`):
+            The image to be converted to a PIL image.
+
+    Returns:
+        `bool`: `True` if the image has floating type and values between 0 and 1. `False` if it has floating type and
+        values between 0 and 255, or if it doesn't have a floating type.
+
+    Raises:
+        `ValueError`: if the image has floating type and values outside of these ranges. The result of casting such
+        values to `np.uint8` is undefined and differs between platforms.
+    """
+    if not np.issubdtype(image.dtype, np.floating):
+        return False
+
+    # The cast to `np.uint8` truncates, so any value in (-1, 256) is safe. This leaves room for rounding errors.
+    min_value, max_value = float(image.min()), float(image.max())
+    if min_value * 255 > -1:
+        if max_value * 255 < 256:
+            return True
+        if max_value < 256:
+            return False
+
+    raise ValueError(
+        "An image of floating type must have values between 0 and 1 or between 0 and 255 to be converted to a PIL "
+        f"image, got values between {min_value} and {max_value}."
+    )
+
+
 # In the future we can add a TF implementation here when we have TF models.
 class ImageFeatureExtractionMixin:
     """
@@ -306,7 +339,8 @@ class ImageFeatureExtractionMixin:
                 The image to convert to the PIL Image format.
             rescale (`bool`, *optional*):
                 Whether or not to apply the scaling factor (to make pixel values integers between 0 and 255). Will
-                default to `True` if the image type is a floating type, `False` otherwise.
+                default to `True` if the image type is a floating type and its values are between 0 and 1, `False`
+                otherwise.
         """
         self._ensure_format_supported(image)

@@ -315,8 +349,7 @@ class ImageFeatureExtractionMixin:

         if isinstance(image, np.ndarray):
             if rescale is None:
-                # rescale default to the array being of floating type.
-                rescale = isinstance(image.flat[0], np.floating)
+                rescale = should_rescale_for_pil_conversion(image)
             # If the channel as been moved to first dim, we put it back at the end.
             if image.ndim == 3 and image.shape[0] in [1, 3]:
                 image = image.transpose(1, 2, 0)

~~~

**Assistant**

~~~
The Mask2Former processor now gives the same pixel values for a float image with values in 0–255 as for the same image stored as `uint8`. That is the case in the issue. I couldn't run it on Mac and Windows side by side, and I tested with random images, not the Cityscapes checkpoint.

**Cause:** before resizing, the image is converted to PIL. That step multiplied every float image by 255, even if its values were already in 0–255. The results no longer fit in `uint8`, and converting such floats gives different results on different platforms.

**Fix:** the default now depends on the image's values, using one shared check, `should_rescale_for_pil_conversion` in `image_utils.py`:

| Image | What happens |
|---|---|
| Float, values in 0–1 | multiplied by 255, as before (tiny rounding errors tolerated) |
| Float, values in 0–255 | no longer multiplied |
| Any other float values, including NaN or negatives | clear `ValueError` instead of platform-dependent output |
| Integer and boolean | unchanged |

An explicit `do_rescale` or `rescale` argument still takes priority. The fix covers `to_pil_image` in `image_transforms.py`, so every processor that resizes through it benefits. It also covers the older `ImageFeatureExtractionMixin.to_pil_image`, which had the same bug.

**Behaviour to know about:**
- **New errors:** already-normalized images (with negative values) passed to a resizing processor now raise an error; before, they were silently corrupted.
- **Ambiguous images:** a float image whose values are all 0 or 1 is still treated as 0–1 and multiplied by 255.

**Tests:** I added tests for these cases, including a Mask2Former float-versus-`uint8` comparison, and they pass. In the two core image test files, the only failures are four that need to download data.

The per-model processor tests don't load here because of library version mismatches, so I ran them with a temporary workaround outside the repo. 50 tests and one collection error fail both with and without the fix, and the only difference is the new Mask2Former test, which now passes.
~~~

Session completed.
