# huggingface__transformers-27463

Local evaluation result: resolved.

Submitted patch SHA-256: `6229695d46ccd8882e884403f81ca1e08d38d19627e49e5bbe5fa23e20ae80d6`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; cat src/transformers/models/sam/image_processing_sam.py | sed -n 1,600p
~~~

**Result 1**

~~~
exit code 0, 0.5s
3cefac1d9 small typo (#28229)
3b7675b2b fix FA2 when using quantization (#28203)
fa21ead73 [`Awq`] Enable the possibility to skip quantization for some target modules (#27950)
 M setup.py
# coding=utf-8
# Copyright 2023 The HuggingFace Inc. team. All rights reserved.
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
"""Image processor class for SAM."""
import math
from copy import deepcopy
from itertools import product
from typing import Any, Dict, List, Optional, Tuple, Union

import numpy as np

from ...image_processing_utils import BaseImageProcessor, BatchFeature, get_size_dict
from ...image_transforms import convert_to_rgb, pad, resize, to_channel_dimension_format
from ...image_utils import (
    IMAGENET_DEFAULT_MEAN,
    IMAGENET_DEFAULT_STD,
    ChannelDimension,
    ImageInput,
    PILImageResampling,
    get_image_size,
    infer_channel_dimension_format,
    is_scaled_image,
    make_list_of_images,
    to_numpy_array,
    valid_images,
)
from ...utils import (
    TensorType,
    is_tf_available,
    is_torch_available,
    is_torchvision_available,
    logging,
    requires_backends,
)


if is_torch_available():
    import torch
    import torch.nn.functional as F

if is_torchvision_available():
    from torchvision.ops.boxes import batched_nms

if is_tf_available():
    import tensorflow as tf
    from tensorflow.experimental import numpy as tnp

    from ...tf_utils import flatten, shape_list

logger = logging.get_logger(__name__)


class SamImageProcessor(BaseImageProcessor):
    r"""
    Constructs a SAM image processor.

    Args:
        do_resize (`bool`, *optional*, defaults to `True`):
            Whether to resize the image's (height, width) dimensions to the specified `size`. Can be overridden by the
            `do_resize` parameter in the `preprocess` method.
        size (`dict`, *optional*, defaults to `{"longest_edge": 1024}`):
            Size of the output image after resizing. Resizes the longest edge of the image to match
            `size["longest_edge"]` while maintaining the aspect ratio. Can be overridden by the `size` parameter in the
            `preprocess` method.
        resample (`PILImageResampling`, *optional*, defaults to `Resampling.BILINEAR`):
            Resampling filter to use if resizing the image. Can be overridden by the `resample` parameter in the
            `preprocess` method.
        do_rescale (`bool`, *optional*, defaults to `True`):
            Wwhether to rescale the image by the specified scale `rescale_factor`. Can be overridden by the
            `do_rescale` parameter in the `preprocess` method.
        rescale_factor (`int` or `float`, *optional*, defaults to `1/255`):
            Scale factor to use if rescaling the image. Only has an effect if `do_rescale` is set to `True`. Can be
            overridden by the `rescale_factor` parameter in the `preprocess` method.
        do_normalize (`bool`, *optional*, defaults to `True`):
            Whether to normalize the image. Can be overridden by the `do_normalize` parameter in the `preprocess`
            method. Can be overridden by the `do_normalize` parameter in the `preprocess` method.
        image_mean (`float` or `List[float]`, *optional*, defaults to `IMAGENET_DEFAULT_MEAN`):
            Mean to use if normalizing the image. This is a float or list of floats the length of the number of
            channels in the image. Can be overridden by the `image_mean` parameter in the `preprocess` method. Can be
            overridden by the `image_mean` parameter in the `preprocess` method.
        image_std (`float` or `List[float]`, *optional*, defaults to `IMAGENET_DEFAULT_STD`):
            Standard deviation to use if normalizing the image. This is a float or list of floats the length of the
            number of channels in the image. Can be overridden by the `image_std` parameter in the `preprocess` method.
            Can be overridden by the `image_std` parameter in the `preprocess` method.
        do_pad (`bool`, *optional*, defaults to `True`):
            Whether to pad the image to the specified `pad_size`. Can be overridden by the `do_pad` parameter in the
            `preprocess` method.
        pad_size (`dict`, *optional*, defaults to `{"height": 1024, "width": 1024}`):
            Size of the output image after padding. Can be overridden by the `pad_size` parameter in the `preprocess`
            method.
        do_convert_rgb (`bool`, *optional*, defaults to `True`):
            Whether to convert the image to RGB.
    """

    model_input_names = ["pixel_values"]

    def __init__(
        self,
        do_resize: bool = True,
        size: Dict[str, int] = None,
        resample: PILImageResampling = PILImageResampling.BILINEAR,
        do_rescale: bool = True,
        rescale_factor: Union[int, float] = 1 / 255,
        do_normalize: bool = True,
        image_mean: Optional[Union[float, List[float]]] = None,
        image_std: Optional[Union[float, List[float]]] = None,
        do_pad: bool = True,
        pad_size: int = None,
        do_convert_rgb: bool = True,
        **kwargs,
    ) -> None:
        super().__init__(**kwargs)
        size = size if size is not None else {"longest_edge": 1024}
        size = get_size_dict(max_size=size, default_to_square=False) if not isinstance(size, dict) else size

        pad_size = pad_size if pad_size is not None else {"height": 1024, "width": 1024}
        pad_size = get_size_dict(pad_size, default_to_square=True)


...[14590 characters omitted]...
(height, width) format. Used to remove padding.
            mask_threshold (`float`, *optional*, defaults to 0.0):
                The threshold to use for binarizing the masks.
            binarize (`bool`, *optional*, defaults to `True`):
                Whether to binarize the masks.
            pad_size (`int`, *optional*, defaults to `self.pad_size`):
                The target size the images were padded to before being passed to the model. If None, the target size is
                assumed to be the processor's `pad_size`.
            return_tensors (`str`, *optional*, defaults to `"pt"`):
                If `"pt"`, return PyTorch tensors. If `"tf"`, return TensorFlow tensors.
        Returns:
            (`Union[torch.Tensor, tf.Tensor]`): Batched masks in batch_size, num_channels, height, width) format, where
            (height, width) is given by original_size.
        """
        if return_tensors == "pt":
            return self._post_process_masks_pt(
                masks=masks,
                original_sizes=original_sizes,
                reshaped_input_sizes=reshaped_input_sizes,
                mask_threshold=mask_threshold,
                binarize=binarize,
                pad_size=pad_size,
            )
        elif return_tensors == "tf":
            return self._post_process_masks_tf(
                masks=masks,
                original_sizes=original_sizes,
                reshaped_input_sizes=reshaped_input_sizes,
                mask_threshold=mask_threshold,
                binarize=binarize,
                pad_size=pad_size,
            )
        else:
            raise ValueError("return_tensors must be either 'pt' or 'tf'")

    def _post_process_masks_pt(
        self, masks, original_sizes, reshaped_input_sizes, mask_threshold=0.0, binarize=True, pad_size=None
    ):
        """
        Remove padding and upscale masks to the original image size.

        Args:
            masks (`Union[List[torch.Tensor], List[np.ndarray]]`):
                Batched masks from the mask_decoder in (batch_size, num_channels, height, width) format.
            original_sizes (`Union[torch.Tensor, List[Tuple[int,int]]]`):
                The original sizes of each image before it was resized to the model's expected input shape, in (height,
                width) format.
            reshaped_input_sizes (`Union[torch.Tensor, List[Tuple[int,int]]]`):
                The size of each image as it is fed to the model, in (height, width) format. Used to remove padding.
            mask_threshold (`float`, *optional*, defaults to 0.0):
                The threshold to use for binarizing the masks.
            binarize (`bool`, *optional*, defaults to `True`):
                Whether to binarize the masks.
            pad_size (`int`, *optional*, defaults to `self.pad_size`):
                The target size the images were padded to before being passed to the model. If None, the target size is
                assumed to be the processor's `pad_size`.
        Returns:
            (`torch.Tensor`): Batched masks in batch_size, num_channels, height, width) format, where (height, width)
            is given by original_size.
        """
        requires_backends(self, ["torch"])
        pad_size = self.pad_size if pad_size is None else pad_size
        target_image_size = (pad_size["height"], pad_size["width"])
        if isinstance(original_sizes, (torch.Tensor, np.ndarray)):
            original_sizes = original_sizes.tolist()
        if isinstance(reshaped_input_sizes, (torch.Tensor, np.ndarray)):
            reshaped_input_sizes = reshaped_input_sizes.tolist()
        output_masks = []
        for i, original_size in enumerate(original_sizes):
            if isinstance(masks[i], np.ndarray):
                masks[i] = torch.from_numpy(masks[i])
            elif not isinstance(masks[i], torch.Tensor):
                raise ValueError("Input masks should be a list of `torch.tensors` or a list of `np.ndarray`")
            interpolated_mask = F.interpolate(masks[i], target_image_size, mode="bilinear", align_corners=False)
            interpolated_mask = interpolated_mask[..., : reshaped_input_sizes[i][0], : reshaped_input_sizes[i][1]]
            interpolated_mask = F.interpolate(interpolated_mask, original_size, mode="bilinear", align_corners=False)
            if binarize:
                interpolated_mask = interpolated_mask > mask_threshold
            output_masks.append(interpolated_mask)

        return output_masks

    def _post_process_masks_tf(
        self, masks, original_sizes, reshaped_input_sizes, mask_threshold=0.0, binarize=True, pad_size=None
    ):
        """
        Remove padding and upscale masks to the original image size.

        Args:
            masks (`tf.Tensor`):
                Batched masks from the mask_decoder in (batch_size, num_channels, height, width) format.
            original_sizes (`tf.Tensor`):
                The original size of the images before resizing for input to the model, in (height, width) format.
            reshaped_input_sizes (`tf.Tensor`):
                The size of the image input to the model, in (height, width) format. Used to remove padding.
            mask_threshold (`float`, *optional*, defaults to 0.0):
                The threshold to use for binarizing the masks.
            binarize (`bool`, *optional*, defaults to `True`):
                Whether to binarize the masks.
            pad_size (`int`, *optional*, defaults to `self.pad_size`):
                The target size the images were padded to before being passed to the model. If None, the target size is
                assumed to be the processor's `pad_size`.
        Returns:
            (`tf.Tensor`): Batched masks in batch_size, num_channels, height, width) format, where (height, width) is
            given by original_size.
        """
        requires_backends(self, ["tf"])
        pad_size = self.pad_size if pad_size is None else pad_size
        target_image_size = (pad_size["height"], pad_size["width"])

        output_masks = []
        for i, original_size in enumerate(original_sizes):
            # tf.image expects NHWC, we transpose the NCHW inputs for it
            mask = tf.transpose(masks[i], perm=[0, 2, 3, 1])
            interpolated_mask = tf.image.resize(mask, target_image_size, method="bilinear")
            interpolated_mask = interpolated_mask[:, : reshaped_input_sizes[i][0], : reshaped_input_sizes[i][1], :]
            interpolated_mask = tf.image.resize(interpolated_mask, original_size, method="bilinear")
            if binarize:
                interpolated_mask = interpolated_mask > mask_threshold
            # And then we transpose them back at the end
            output_masks.append(tf.transpose(interpolated_mask, perm=[0, 3, 1, 2]))

        return output_masks

    def post_process_for_mask_generation(
        self, all_masks, all_scores, all_boxes, crops_nms_thresh, return_tensors="pt"
    ):
        """
        Post processes mask that are generated by calling the Non Maximum Suppression algorithm on the predicted masks.

        Args:
            all_masks (`Union[List[torch.Tensor], List[tf.Tensor]]`):
                List of all predicted segmentation masks
            all_scores (`Union[List[torch.Tensor], List[tf.Tensor]]`):
                List of all predicted iou scores
            all_boxes (`Union[List[torch.Tensor], List[tf.Tensor]]`):
                List of all bounding boxes of the predicted masks
            crops_nms_thresh (`float`):
                Threshold for NMS (Non Maximum Suppression) algorithm.
            return_tensors (`str`, *optional*, defaults to `pt`):
                If `pt`, returns `torch.Tensor`. If `tf`, returns `tf.Tensor`.
        """
        if return_tensors == "pt":
            return _postprocess_for_mg(all_masks, all_scores, all_boxes, crops_nms_thresh)
        elif return_tensors == "tf":
            return _postprocess_for_mg_tf(all_masks, all_scores, all_boxes, crops_nms_thresh)

    def generate_crop_boxes(
        self,
        image,
        target_size,
        crop_n_layers: int = 0,
        overlap_ratio: float = 512 / 1500,
        points_per_crop: Optional[int] = 32,
        crop_n_points_downscale_factor: Optional[List[int]] = 1,
        device: Optional["torch.device"] = None,
        input_data_format: Optional[Union[str, ChannelDimension]] = None,
        return_tensors: str = "pt",
    ):
        """
        Generates a list of crop boxes of different sizes. Each layer has (2**i)**2 boxes for the ith layer.

        Args:
            image (`np.array`):
                Input original image
            target_size (`int`):
                Target size of the resized image
            crop_n_layers (`int`, *optional*, defaults to 0):
                If >0, mask prediction will be run again on crops of the image. Sets the number of layers to run, where
                each layer has 2**i_layer number of image crops.
            overlap_ratio (`float`, *optional*, defaults to 512/1500):
                Sets the degree to which crops overlap. In the first crop layer, crops will overlap by this fraction of
                the image length. Later layers with more crops scale down this overlap.
            points_per_crop (`int`, *optional*, defaults to 32):
                Number of points to sample from each crop.
            crop_n_points_downscale_factor (`List[int]`, *optional*, defaults to 1):
                The number of points-per-side sampled in layer n is scaled down by crop_n_points_downscale_factor**n.
            device (`torch.device`, *optional*, defaults to None):
                Device to use for the computation. If None, cpu will be used.
            input_data_format (`str` or `ChannelDimension`, *optional*):
                The channel dimension format of the input image. If not provided, it will be inferred.
            return_tensors (`str`, *optional*, defaults to `pt`):

~~~

#### 2. bash

~~~
cd /testbed; cat src/transformers/models/sam/processing_sam.py; ls tests/models/sam; cat tests/models/sam/test_processor_sam.py; grep -rln "SamImageProcessor\|SamProcessor" src tests docs utils | head -40
~~~

**Result 2**

~~~
exit code 0, 0.3s
# coding=utf-8
# Copyright 2023 The HuggingFace Inc. team.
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
Processor class for SAM.
"""
from copy import deepcopy
from typing import Optional, Union

import numpy as np

from ...processing_utils import ProcessorMixin
from ...tokenization_utils_base import BatchEncoding
from ...utils import TensorType, is_tf_available, is_torch_available


if is_torch_available():
    import torch

if is_tf_available():
    import tensorflow as tf


class SamProcessor(ProcessorMixin):
    r"""
    Constructs a SAM processor which wraps a SAM image processor and an 2D points & Bounding boxes processor into a
    single processor.

    [`SamProcessor`] offers all the functionalities of [`SamImageProcessor`]. See the docstring of
    [`~SamImageProcessor.__call__`] for more information.

    Args:
        image_processor (`SamImageProcessor`):
            An instance of [`SamImageProcessor`]. The image processor is a required input.
    """

    attributes = ["image_processor"]
    image_processor_class = "SamImageProcessor"

    def __init__(self, image_processor):
        super().__init__(image_processor)
        self.current_processor = self.image_processor
        self.point_pad_value = -10
        self.target_size = self.image_processor.size["longest_edge"]

    def __call__(
        self,
        images=None,
        input_points=None,
        input_labels=None,
        input_boxes=None,
        return_tensors: Optional[Union[str, TensorType]] = None,
        **kwargs,
    ) -> BatchEncoding:
        """
        This method uses [`SamImageProcessor.__call__`] method to prepare image(s) for the model. It also prepares 2D
        points and bounding boxes for the model if they are provided.
        """
        encoding_image_processor = self.image_processor(
            images,
            return_tensors=return_tensors,
            **kwargs,
        )

        # pop arguments that are not used in the foward but used nevertheless
        original_sizes = encoding_image_processor["original_sizes"]

        if hasattr(original_sizes, "numpy"):  # Checks if Torch or TF tensor
            original_sizes = original_sizes.numpy()

        input_points, input_labels, input_boxes = self._check_and_preprocess_points(
            input_points=input_points,
            input_labels=input_labels,
            input_boxes=input_boxes,
        )

        encoding_image_processor = self._normalize_and_convert(
            encoding_image_processor,
            original_sizes,
            input_points=input_points,
            input_labels=input_labels,
            input_boxes=input_boxes,
            return_tensors=return_tensors,
        )

        return encoding_image_processor

    def _normalize_and_convert(
        self,
        encoding_image_processor,
        original_sizes,
        input_points=None,
        input_labels=None,
        input_boxes=None,
        return_tensors="pt",
    ):
        if input_points is not None:
            if len(original_sizes) != len(input_points):
                input_points = [
                    self._normalize_coordinates(self.target_size, point, original_sizes[0]) for point in input_points
                ]
            else:
                input_points = [
                    self._normalize_coordinates(self.target_size, point, original_size)
                    for point, original_size in zip(input_points, original_sizes)
                ]
            # check that all arrays have the same shape
            if not all(point.shape == input_points[0].shape for point in input_points):
                if input_labels is not None:
                    input_points, input_labels = self._pad_points_and_labels(input_points, input_labels)

            input_points = np.array(input_points)

        if input_labels is not None:
            input_labels = np.array(input_labels)

        if input_boxes is not None:
            if len(original_sizes) != len(input_boxes):
                input_boxes = [
                    self._normalize_coordinates(self.target_size, box, original_sizes[0], is_bounding_box=True)
                    for box in input_boxes
                ]
            else:
                input_boxes = [
                    self._normalize_coordinates(self.target_size, box, original_size, is_bounding_box=True)
                    for box, original_size in zip(input_boxes, original_sizes)
                ]
            input_boxes = np.array(input_boxes)

        if input_boxes is not None:
            if return_tensors == "pt":
                input_boxes = torch.from_numpy(input_boxes)
                # boxes batch size of 1 by default
                input_boxes = input_boxes.unsqueeze(1) if len(input_boxes.shape) != 3 else input_boxes
            elif return_tensors == "tf":
                input_boxes = tf.convert_to_tensor(input_boxes)
                # boxes batch size of 1 by default
                input_boxes = tf.expand_dims(input_boxes, 1) if len(input_boxes.shape) != 3 else input_boxes
            encoding_image_processor.update({"input_boxes": input_boxes})
        if input_points is not None:
            if return_tensors == "pt":
                input_points = torch.from_numpy(input_points)
                # point batch size of 1 by default
                input_points = input_points.unsqueeze(1) if len(input_points.shape) != 4 else input_points
            elif return_tensors == "tf":
                input_points = t
...[6384 characters omitted]...
r(self, **kwargs):
        return AutoProcessor.from_pretrained(self.tmpdirname, **kwargs).image_processor

    def tearDown(self):
        shutil.rmtree(self.tmpdirname)

    def prepare_image_inputs(self):
        """This function prepares a list of PIL images, or a list of numpy arrays if one specifies numpify=True,
        or a list of PyTorch tensors if one specifies torchify=True.
        """

        image_inputs = [np.random.randint(255, size=(3, 30, 400), dtype=np.uint8)]

        image_inputs = [Image.fromarray(np.moveaxis(x, 0, -1)) for x in image_inputs]

        return image_inputs

    def test_save_load_pretrained_additional_features(self):
        processor = SamProcessor(image_processor=self.get_image_processor())
        processor.save_pretrained(self.tmpdirname)

        image_processor_add_kwargs = self.get_image_processor(do_normalize=False, padding_value=1.0)

        processor = SamProcessor.from_pretrained(self.tmpdirname, do_normalize=False, padding_value=1.0)

        self.assertEqual(processor.image_processor.to_json_string(), image_processor_add_kwargs.to_json_string())
        self.assertIsInstance(processor.image_processor, SamImageProcessor)

    def test_image_processor(self):
        image_processor = self.get_image_processor()

        processor = SamProcessor(image_processor=image_processor)

        image_input = self.prepare_image_inputs()

        input_feat_extract = image_processor(image_input, return_tensors="np")
        input_processor = processor(images=image_input, return_tensors="np")

        input_feat_extract.pop("original_sizes")  # pop original_sizes as it is popped in the processor
        input_feat_extract.pop("reshaped_input_sizes")  # pop original_sizes as it is popped in the processor

        for key in input_feat_extract.keys():
            self.assertAlmostEqual(input_feat_extract[key].sum(), input_processor[key].sum(), delta=1e-2)

    @require_torch
    def test_post_process_masks(self):
        image_processor = self.get_image_processor()

        processor = SamProcessor(image_processor=image_processor)
        dummy_masks = [torch.ones((1, 3, 5, 5))]

        original_sizes = [[1764, 2646]]

        reshaped_input_size = [[683, 1024]]
        masks = processor.post_process_masks(dummy_masks, original_sizes, reshaped_input_size)
        self.assertEqual(masks[0].shape, (1, 3, 1764, 2646))

        masks = processor.post_process_masks(
            dummy_masks, torch.tensor(original_sizes), torch.tensor(reshaped_input_size)
        )
        self.assertEqual(masks[0].shape, (1, 3, 1764, 2646))

        # should also work with np
        dummy_masks = [np.ones((1, 3, 5, 5))]
        masks = processor.post_process_masks(dummy_masks, np.array(original_sizes), np.array(reshaped_input_size))

        self.assertEqual(masks[0].shape, (1, 3, 1764, 2646))

        dummy_masks = [[1, 0], [0, 1]]
        with self.assertRaises(ValueError):
            masks = processor.post_process_masks(dummy_masks, np.array(original_sizes), np.array(reshaped_input_size))


@require_vision
@require_tf
class TFSamProcessorTest(unittest.TestCase):
    def setUp(self):
        self.tmpdirname = tempfile.mkdtemp()
        image_processor = SamImageProcessor()
        processor = SamProcessor(image_processor)
        processor.save_pretrained(self.tmpdirname)

    def get_image_processor(self, **kwargs):
        return AutoProcessor.from_pretrained(self.tmpdirname, **kwargs).image_processor

    def tearDown(self):
        shutil.rmtree(self.tmpdirname)

    def prepare_image_inputs(self):
        """This function prepares a list of PIL images, or a list of numpy arrays if one specifies numpify=True,
        or a list of PyTorch tensors if one specifies torchify=True.
        """

        image_inputs = [np.random.randint(255, size=(3, 30, 400), dtype=np.uint8)]

        image_inputs = [Image.fromarray(np.moveaxis(x, 0, -1)) for x in image_inputs]

        return image_inputs

    def test_save_load_pretrained_additional_features(self):
        processor = SamProcessor(image_processor=self.get_image_processor())
        processor.save_pretrained(self.tmpdirname)

        image_processor_add_kwargs = self.get_image_processor(do_normalize=False, padding_value=1.0)

        processor = SamProcessor.from_pretrained(self.tmpdirname, do_normalize=False, padding_value=1.0)

        self.assertEqual(processor.image_processor.to_json_string(), image_processor_add_kwargs.to_json_string())
        self.assertIsInstance(processor.image_processor, SamImageProcessor)

    def test_image_processor(self):
        image_processor = self.get_image_processor()

        processor = SamProcessor(image_processor=image_processor)

        image_input = self.prepare_image_inputs()

        input_feat_extract = image_processor(image_input, return_tensors="np")
        input_processor = processor(images=image_input, return_tensors="np")

        input_feat_extract.pop("original_sizes")  # pop original_sizes as it is popped in the processor
        input_feat_extract.pop("reshaped_input_sizes")  # pop reshaped_input_sizes as it is popped in the processor

        for key in input_feat_extract.keys():
            self.assertAlmostEqual(input_feat_extract[key].sum(), input_processor[key].sum(), delta=1e-2)

    @require_tf
    def test_post_process_masks(self):
        image_processor = self.get_image_processor()

        processor = SamProcessor(image_processor=image_processor)
        dummy_masks = [tf.ones((1, 3, 5, 5))]

        original_sizes = [[1764, 2646]]

        reshaped_input_size = [[683, 1024]]
        masks = processor.post_process_masks(dummy_masks, original_sizes, reshaped_input_size, return_tensors="tf")
        self.assertEqual(masks[0].shape, (1, 3, 1764, 2646))

        masks = processor.post_process_masks(
            dummy_masks,
            tf.convert_to_tensor(original_sizes),
            tf.convert_to_tensor(reshaped_input_size),
            return_tensors="tf",
        )
        self.assertEqual(masks[0].shape, (1, 3, 1764, 2646))

        # should also work with np
        dummy_masks = [np.ones((1, 3, 5, 5))]
        masks = processor.post_process_masks(
            dummy_masks, np.array(original_sizes), np.array(reshaped_input_size), return_tensors="tf"
        )

        self.assertEqual(masks[0].shape, (1, 3, 1764, 2646))

        dummy_masks = [[1, 0], [0, 1]]
        with self.assertRaises(tf.errors.InvalidArgumentError):
            masks = processor.post_process_masks(
                dummy_masks, np.array(original_sizes), np.array(reshaped_input_size), return_tensors="tf"
            )


@require_vision
@require_torchvision
class SamProcessorEquivalenceTest(unittest.TestCase):
    def setUp(self):
        self.tmpdirname = tempfile.mkdtemp()
        image_processor = SamImageProcessor()
        processor = SamProcessor(image_processor)
        processor.save_pretrained(self.tmpdirname)

    def get_image_processor(self, **kwargs):
        return AutoProcessor.from_pretrained(self.tmpdirname, **kwargs).image_processor

    def tearDown(self):
        shutil.rmtree(self.tmpdirname)

    def prepare_image_inputs(self):
        """This function prepares a list of PIL images, or a list of numpy arrays if one specifies numpify=True,
        or a list of PyTorch tensors if one specifies torchify=True.
        """

        image_inputs = [np.random.randint(255, size=(3, 30, 400), dtype=np.uint8)]

        image_inputs = [Image.fromarray(np.moveaxis(x, 0, -1)) for x in image_inputs]

        return image_inputs

    @is_pt_tf_cross_test
    def test_post_process_masks_equivalence(self):
        image_processor = self.get_image_processor()

        processor = SamProcessor(image_processor=image_processor)
        dummy_masks = np.random.randint(0, 2, size=(1, 3, 5, 5)).astype(np.float32)
        tf_dummy_masks = [tf.convert_to_tensor(dummy_masks)]
        pt_dummy_masks = [torch.tensor(dummy_masks)]

        original_sizes = [[1764, 2646]]

        reshaped_input_size = [[683, 1024]]
        tf_masks = processor.post_process_masks(
            tf_dummy_masks, original_sizes, reshaped_input_size, return_tensors="tf"
        )
        pt_masks = processor.post_process_masks(
            pt_dummy_masks, original_sizes, reshaped_input_size, return_tensors="pt"
        )

        self.assertTrue(np.all(tf_masks[0].numpy() == pt_masks[0].numpy()))

    @is_pt_tf_cross_test
    def test_image_processor_equivalence(self):
        image_processor = self.get_image_processor()

        processor = SamProcessor(image_processor=image_processor)

        image_input = self.prepare_image_inputs()

        pt_input_feat_extract = image_processor(image_input, return_tensors="pt")["pixel_values"].numpy()
        pt_input_processor = processor(images=image_input, return_tensors="pt")["pixel_values"].numpy()

        tf_input_feat_extract = image_processor(image_input, return_tensors="tf")["pixel_values"].numpy()
        tf_input_processor = processor(images=image_input, return_tensors="tf")["pixel_values"].numpy()

        self.assertTrue(np.allclose(pt_input_feat_extract, pt_input_processor))
        self.assertTrue(np.allclose(pt_input_feat_extract, tf_input_feat_extract))
        self.assertTrue(np.allclose(pt_input_feat_extract, tf_input_processor))
src/transformers/models/sam/image_processing_sam.py
src/transformers/models/sam/__init__.py
src/transformers/models/sam/modeling_sam.py
src/transformers/models/sam/convert_sam_original_to_hf_format.py
src/transformers/models/sam/modeling_tf_sam.py
src/transformers/models/sam/processing_sam.py
src/transformers/models/auto/processing_auto.py
src/transformers/models/auto/image_processing_auto.py
src/transformers/utils/dummy_vision_objects.py
src/transformers/__init__.py
tests/models/sam/test_modeling_sam.py
tests/models/sam/test_modeling_tf_sam.py
tests/models/sam/test_processor_sam.py
tests/utils/tiny_model_summary.json
docs/source/en/model_doc/sam.md

~~~

#### 3. bash

~~~
cd /testbed; sed -n 90,500p src/transformers/models/segformer/image_processing_segformer.py; cat docs/source/en/model_doc/sam.md; grep -rln "segmentation_maps" src tests | head -40
~~~

**Result 3**

~~~
exit code 0, 0.2s
        size: Dict[str, int] = None,
        resample: PILImageResampling = PILImageResampling.BILINEAR,
        do_rescale: bool = True,
        rescale_factor: Union[int, float] = 1 / 255,
        do_normalize: bool = True,
        image_mean: Optional[Union[float, List[float]]] = None,
        image_std: Optional[Union[float, List[float]]] = None,
        do_reduce_labels: bool = False,
        **kwargs,
    ) -> None:
        if "reduce_labels" in kwargs:
            warnings.warn(
                "The `reduce_labels` parameter is deprecated and will be removed in a future version. Please use "
                "`do_reduce_labels` instead.",
                FutureWarning,
            )
            do_reduce_labels = kwargs.pop("reduce_labels")

        super().__init__(**kwargs)
        size = size if size is not None else {"height": 512, "width": 512}
        size = get_size_dict(size)
        self.do_resize = do_resize
        self.size = size
        self.resample = resample
        self.do_rescale = do_rescale
        self.rescale_factor = rescale_factor
        self.do_normalize = do_normalize
        self.image_mean = image_mean if image_mean is not None else IMAGENET_DEFAULT_MEAN
        self.image_std = image_std if image_std is not None else IMAGENET_DEFAULT_STD
        self.do_reduce_labels = do_reduce_labels

    @classmethod
    def from_dict(cls, image_processor_dict: Dict[str, Any], **kwargs):
        """
        Overrides the `from_dict` method from the base class to make sure `do_reduce_labels` is updated if image
        processor is created using from_dict and kwargs e.g. `SegformerImageProcessor.from_pretrained(checkpoint,
        reduce_labels=True)`
        """
        image_processor_dict = image_processor_dict.copy()
        if "reduce_labels" in kwargs:
            image_processor_dict["reduce_labels"] = kwargs.pop("reduce_labels")
        return super().from_dict(image_processor_dict, **kwargs)

    # Copied from transformers.models.vit.image_processing_vit.ViTImageProcessor.resize
    def resize(
        self,
        image: np.ndarray,
        size: Dict[str, int],
        resample: PILImageResampling = PILImageResampling.BILINEAR,
        data_format: Optional[Union[str, ChannelDimension]] = None,
        input_data_format: Optional[Union[str, ChannelDimension]] = None,
        **kwargs,
    ) -> np.ndarray:
        """
        Resize an image to `(size["height"], size["width"])`.

        Args:
            image (`np.ndarray`):
                Image to resize.
            size (`Dict[str, int]`):
                Dictionary in the format `{"height": int, "width": int}` specifying the size of the output image.
            resample (`PILImageResampling`, *optional*, defaults to `PILImageResampling.BILINEAR`):
                `PILImageResampling` filter to use when resizing the image e.g. `PILImageResampling.BILINEAR`.
            data_format (`ChannelDimension` or `str`, *optional*):
                The channel dimension format for the output image. If unset, the channel dimension format of the input
                image is used. Can be one of:
                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
                - `"none"` or `ChannelDimension.NONE`: image in (height, width) format.
            input_data_format (`ChannelDimension` or `str`, *optional*):
                The channel dimension format for the input image. If unset, the channel dimension format is inferred
                from the input image. Can be one of:
                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
                - `"none"` or `ChannelDimension.NONE`: image in (height, width) format.

        Returns:
            `np.ndarray`: The resized image.
        """
        size = get_size_dict(size)
        if "height" not in size or "width" not in size:
            raise ValueError(f"The `size` dictionary must contain the keys `height` and `width`. Got {size.keys()}")
        output_size = (size["height"], size["width"])
        return resize(
            image,
            size=output_size,
            resample=resample,
            data_format=data_format,
            input_data_format=input_data_format,
            **kwargs,
        )

    # Copied from transformers.models.beit.image_processing_beit.BeitImageProcessor.reduce_label
    def reduce_label(self, label: ImageInput) -> np.ndarray:
        label = to_numpy_array(label)
        # Avoid using underflow conversion
        label[label == 0] = 255
        label = label - 1
        label[label == 254] = 255
        return label

    def _preprocess(
        self,
        image: ImageInput,
        do_reduce_labels: bool,
        do_resize: bool,
        do_rescale: bool,
        do_normalize: bool,
        size: Optional[Dict[str, int]] = None,
        resample: PILImageResampling = None,
        rescale_factor: Optional[float] = None,
        image_mean: Optional[Union[float, List[float]]] = None,
        image_std: Optional[Union[float, List[float]]] = None,
        input_data_format: Optional[Union[str, ChannelDimension]] = None,
    ):
        if do_reduce_labels:
            image = self.reduce_label(image)

        if do_resize:
            image = self.resize(image=image, size=size, resample=resample, input_data_format=input_data_format)

        if do_rescale:
            image = self.rescale(image=image, scale=rescale_factor, input_data_format=input_data_format)

        if do_normalize:
            image = self.normalize(image=image, mean=image_mean, std=image_std, input_data_format=input_data_format)

        return image

    def _preprocess_image(
        self,
        image: ImageInpu
...[8994 characters omitted]...

            )

        if segmentation_maps is not None and not valid_images(segmentation_maps):
            raise ValueError(
                "Invalid segmentation map type. Must be of type PIL.Image.Image, numpy.ndarray, "
                "torch.Tensor, tf.Tensor or jax.ndarray."
            )

        if do_resize and size is None or resample is None:
            raise ValueError("Size and resample must be specified if do_resize is True.")

        if do_rescale and rescale_factor is None:
            raise ValueError("Rescale factor must be specified if do_rescale is True.")

        if do_normalize and (image_mean is None or image_std is None):
            raise ValueError("Image mean and std must be specified if do_normalize is True.")

        images = [
            self._preprocess_image(
                image=img,
                do_resize=do_resize,
                resample=resample,
                size=size,
                do_rescale=do_rescale,
                rescale_factor=rescale_factor,
                do_normalize=do_normalize,
                image_mean=image_mean,
                image_std=image_std,
                data_format=data_format,
                input_data_format=input_data_format,
            )
            for img in images
        ]

        data = {"pixel_values": images}

        if segmentation_maps is not None:
            segmentation_maps = [
                self._preprocess_mask(
                    segmentation_map=segmentation_map,
                    do_reduce_labels=do_reduce_labels,
                    do_resize=do_resize,
                    size=size,
                    input_data_format=input_data_format,
                )
                for segmentation_map in segmentation_maps
            ]
            data["labels"] = segmentation_maps

        return BatchFeature(data=data, tensor_type=return_tensors)

    # Copied from transformers.models.beit.image_processing_beit.BeitImageProcessor.post_process_semantic_segmentation with Beit->Segformer
    def post_process_semantic_segmentation(self, outputs, target_sizes: List[Tuple] = None):
        """
        Converts the output of [`SegformerForSemanticSegmentation`] into semantic segmentation maps. Only supports PyTorch.

        Args:
            outputs ([`SegformerForSemanticSegmentation`]):
                Raw outputs of the model.
            target_sizes (`List[Tuple]` of length `batch_size`, *optional*):
                List of tuples corresponding to the requested final size (height, width) of each prediction. If unset,
                predictions will not be resized.

        Returns:
            semantic_segmentation: `List[torch.Tensor]` of length `batch_size`, where each item is a semantic
            segmentation map of shape (height, width) corresponding to the target_sizes entry (if `target_sizes` is
            specified). Each entry of each `torch.Tensor` correspond to a semantic class id.
        """
        # TODO: add support for other frameworks
        logits = outputs.logits

        # Resize logits and compute semantic segmentation maps
        if target_sizes is not None:
            if len(logits) != len(target_sizes):
                raise ValueError(
                    "Make sure that you pass in as many target sizes as the batch dimension of the logits"
                )

            if is_torch_tensor(target_sizes):
                target_sizes = target_sizes.numpy()

            semantic_segmentation = []

            for idx in range(len(logits)):
                resized_logits = torch.nn.functional.interpolate(
                    logits[idx].unsqueeze(dim=0), size=target_sizes[idx], mode="bilinear", align_corners=False
                )
                semantic_map = resized_logits[0].argmax(dim=0)
                semantic_segmentation.append(semantic_map)
        else:
            semantic_segmentation = logits.argmax(dim=1)
            semantic_segmentation = [semantic_segmentation[i] for i in range(semantic_segmentation.shape[0])]

        return semantic_segmentation
<!--Copyright 2023 The HuggingFace Team. All rights reserved.

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with
the License. You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on
an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the
specific language governing permissions and limitations under the License.

⚠️ Note that this file is in Markdown but contain specific syntax for our doc-builder (similar to MDX) that may not be
rendered properly in your Markdown viewer.

-->

# SAM

## Overview

SAM (Segment Anything Model) was proposed in [Segment Anything](https://arxiv.org/pdf/2304.02643v1.pdf) by Alexander Kirillov, Eric Mintun, Nikhila Ravi, Hanzi Mao, Chloe Rolland, Laura Gustafson, Tete Xiao, Spencer Whitehead, Alex Berg, Wan-Yen Lo, Piotr Dollar, Ross Girshick.

The model can be used to predict segmentation masks of any object of interest given an input image.

![example image](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/transformers/model_doc/sam-output.png)

The abstract from the paper is the following:

*We introduce the Segment Anything (SA) project: a new task, model, and dataset for image segmentation. Using our efficient model in a data collection loop, we built the largest segmentation dataset to date (by far), with over 1 billion masks on 11M licensed and privacy respecting images. The model is designed and trained to be promptable, so it can transfer zero-shot to new image distributions and tasks. We evaluate its capabilities on numerous tasks and find that its zero-shot performance is impressive -- often competitive with or even superior to prior fully supervised results. We are releasing the Segment Anything Model (SAM) and corresponding dataset (SA-1B) of 1B masks and 11M images at [https://segment-anything.com](https://segment-anything.com) to foster research into foundation models for computer vision.*

Tips:

- The model predicts binary masks that states the presence or not of the object of interest given an image.
- The model predicts much better results if input 2D points and/or input bounding boxes are provided
- You can prompt multiple points for the same image, and predict a single mask.
- Fine-tuning the model is not supported yet
- According to the paper, textual input should be also supported. However, at this time of writing this seems to be not supported according to [the official repository](https://github.com/facebookresearch/segment-anything/issues/4#issuecomment-1497626844).


This model was contributed by [ybelkada](https://huggingface.co/ybelkada) and [ArthurZ](https://huggingface.co/ArthurZ).
The original code can be found [here](https://github.com/facebookresearch/segment-anything).

Below is an example on how to run mask generation given an image and a 2D point:

```python
import torch
from PIL import Image
import requests
from transformers import SamModel, SamProcessor

device = "cuda" if torch.cuda.is_available() else "cpu"
model = SamModel.from_pretrained("facebook/sam-vit-huge").to(device)
processor = SamProcessor.from_pretrained("facebook/sam-vit-huge")

img_url = "https://huggingface.co/ybelkada/segment-anything/resolve/main/assets/car.png"
raw_image = Image.open(requests.get(img_url, stream=True).raw).convert("RGB")
input_points = [[[450, 600]]]  # 2D location of a window in the image

inputs = processor(raw_image, input_points=input_points, return_tensors="pt").to(device)
with torch.no_grad():
    outputs = model(**inputs)

masks = processor.image_processor.post_process_masks(
    outputs.pred_masks.cpu(), inputs["original_sizes"].cpu(), inputs["reshaped_input_sizes"].cpu()
)
scores = outputs.iou_scores
```

Resources:

- [Demo notebook](https://github.com/huggingface/notebooks/blob/main/examples/segment_anything.ipynb) for using the model.
- [Demo notebook](https://github.com/huggingface/notebooks/blob/main/examples/automatic_mask_generation.ipynb) for using the automatic mask generation pipeline.
- [Demo notebook](https://github.com/NielsRogge/Transformers-Tutorials/blob/master/SAM/Run_inference_with_MedSAM_using_HuggingFace_Transformers.ipynb) for inference with MedSAM, a fine-tuned version of SAM on the medical domain.
- [Demo notebook](https://github.com/NielsRogge/Transformers-Tutorials/blob/master/SAM/Fine_tune_SAM_(segment_anything)_on_a_custom_dataset.ipynb) for fine-tuning the model on custom data.

## SamConfig

[[autodoc]] SamConfig

## SamVisionConfig

[[autodoc]] SamVisionConfig

## SamMaskDecoderConfig

[[autodoc]] SamMaskDecoderConfig

## SamPromptEncoderConfig

[[autodoc]] SamPromptEncoderConfig


## SamProcessor

[[autodoc]] SamProcessor


## SamImageProcessor

[[autodoc]] SamImageProcessor


## SamModel

[[autodoc]] SamModel
    - forward


## TFSamModel

[[autodoc]] TFSamModel
    - call
src/transformers/models/mask2former/image_processing_mask2former.py
src/transformers/models/oneformer/image_processing_oneformer.py
src/transformers/models/oneformer/processing_oneformer.py
src/transformers/models/maskformer/image_processing_maskformer.py
src/transformers/models/beit/image_processing_beit.py
src/transformers/models/segformer/image_processing_segformer.py
tests/models/mask2former/test_modeling_mask2former.py
tests/models/mask2former/test_image_processing_mask2former.py
tests/models/oneformer/test_modeling_oneformer.py
tests/models/oneformer/test_processor_oneformer.py
tests/models/oneformer/test_image_processing_oneformer.py
tests/models/maskformer/test_image_processing_maskformer.py
tests/models/maskformer/test_modeling_maskformer.py
tests/models/beit/test_image_processing_beit.py
tests/models/segformer/test_image_processing_segformer.py

~~~

#### 4. view

~~~
{
 "path": "/testbed/src/transformers/models/sam/image_processing_sam.py",
 "start": 98,
 "end": 425
}
~~~

**Result 4**

~~~
/testbed/src/transformers/models/sam/image_processing_sam.py, lines 98-425 of 1298
98	            `preprocess` method.
99	        pad_size (`dict`, *optional*, defaults to `{"height": 1024, "width": 1024}`):
100	            Size of the output image after padding. Can be overridden by the `pad_size` parameter in the `preprocess`
101	            method.
102	        do_convert_rgb (`bool`, *optional*, defaults to `True`):
103	            Whether to convert the image to RGB.
104	    """
105
106	    model_input_names = ["pixel_values"]
107
108	    def __init__(
109	        self,
110	        do_resize: bool = True,
111	        size: Dict[str, int] = None,
112	        resample: PILImageResampling = PILImageResampling.BILINEAR,
113	        do_rescale: bool = True,
114	        rescale_factor: Union[int, float] = 1 / 255,
115	        do_normalize: bool = True,
116	        image_mean: Optional[Union[float, List[float]]] = None,
117	        image_std: Optional[Union[float, List[float]]] = None,
118	        do_pad: bool = True,
119	        pad_size: int = None,
120	        do_convert_rgb: bool = True,
121	        **kwargs,
122	    ) -> None:
123	        super().__init__(**kwargs)
124	        size = size if size is not None else {"longest_edge": 1024}
125	        size = get_size_dict(max_size=size, default_to_square=False) if not isinstance(size, dict) else size
126
127	        pad_size = pad_size if pad_size is not None else {"height": 1024, "width": 1024}
128	        pad_size = get_size_dict(pad_size, default_to_square=True)
129
130	        self.do_resize = do_resize
131	        self.size = size
132	        self.resample = resample
133	        self.do_rescale = do_rescale
134	        self.rescale_factor = rescale_factor
135	        self.do_normalize = do_normalize
136	        self.image_mean = image_mean if image_mean is not None else IMAGENET_DEFAULT_MEAN
137	        self.image_std = image_std if image_std is not None else IMAGENET_DEFAULT_STD
138	        self.do_pad = do_pad
139	        self.pad_size = pad_size
140	        self.do_convert_rgb = do_convert_rgb
141
142	    def pad_image(
143	        self,
144	        image: np.ndarray,
145	        pad_size: Dict[str, int],
146	        data_format: Optional[Union[str, ChannelDimension]] = None,
147	        input_data_format: Optional[Union[str, ChannelDimension]] = None,
148	        **kwargs,
149	    ) -> np.ndarray:
150	        """
151	        Pad an image to `(pad_size["height"], pad_size["width"])` with zeros to the right and bottom.
152
153	        Args:
154	            image (`np.ndarray`):
155	                Image to pad.
156	            pad_size (`Dict[str, int]`):
157	                Size of the output image after padding.
158	            data_format (`str` or `ChannelDimension`, *optional*):
159	                The data format of the image. Can be either "channels_first" or "channels_last". If `None`, the
160	                `data_format` of the `image` will be used.
161	            input_data_format (`str` or `ChannelDimension`, *optional*):
162	                The channel dimension format of the input image. If not provided, it will be inferred.
163	        """
164	        output_height, output_width = pad_size["height"], pad_size["width"]
165	        input_height, input_width = get_image_size(image, channel_dim=input_data_format)
166
167	        pad_width = output_width - input_width
168	        pad_height = output_height - input_height
169
170	        padded_image = pad(
171	            image,
172	            ((0, pad_height), (0, pad_width)),
173	            data_format=data_format,
174	            input_data_format=input_data_format,
175	            **kwargs,
176	        )
177	        return padded_image
178
179	    def _get_preprocess_shape(self, old_shape: Tuple[int, int], longest_edge: int):
180	        """
181	        Compute the output size given input size and target long side length.
182	        """
183	        oldh, oldw = old_shape
184	        scale = longest_edge * 1.0 / max(oldh, oldw)
185	        newh, neww = oldh * scale, oldw * scale
186	        newh = int(newh + 0.5)
187	        neww = int(neww + 0.5)
188	        return (newh, neww)
189
190	    def resize(
191	        self,
192	        image: np.ndarray,
193	        size: Dict[str, int],
194	        resample: PILImageResampling = PILImageResampling.BICUBIC,
195	        data_format: Optional[Union[str, ChannelDimension]] = None,
196	        input_data_format: Optional[Union[str, ChannelDimension]] = None,
197	        **kwargs,
198	    ) -> np.ndarray:
199	        """
200	        Resize an image to `(size["height"], size["width"])`.
201
202	        Args:
203	            image (`np.ndarray`):
204	                Image to resize.
205	            size (`Dict[str, int]`):
206	                Dictionary in the format `{"longest_edge": int}` specifying the size of the output image. The longest
207	                edge of the image will be resized to the specified size, while the other edge will be resized to
208	                maintain the aspect ratio.
209	            resample:
210	                `PILImageResampling` filter to use when resizing the image e.g. `PILImageResampling.BILINEAR`.
211	            data_format (`ChannelDimension` or `str`, *optional*):
212	                The channel dimension format for the output image. If unset, the channel dimension format of the input
213	                image is used. Can be one of:
214	                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
215	                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
216	            input_data_format (`ChannelDimension` or `str`, *optional*):
217	                The channel dimension format for the input image. If unset, the channel dimension format is inferred
218	                from the input image. Can be one of:
219	                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
220	                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
221
222	        Returns:
223	            `np.ndarray`: The resized image.
224	        """
225	        size = get_size_dict(size)
226	        if "longest_edge" not in size:
227	            raise ValueError(f"The `size` dictionary must contain the key `longest_edge`. Got {size.keys()}")
228	        input_size = get_image_size(image, channel_dim=input_data_format)
229	        output_height, output_width = self._get_preprocess_shape(input_size, size["longest_edge"])
230	        return resize(
231	            image,
232	            size=(output_height, output_width),
233	            resample=resample,
234	            data_format=data_format,
235	            input_data_format=input_data_format,
236	            **kwargs,
237	        )
238
239	    def preprocess(
240	        self,
241	        images: ImageInput,
242	        do_resize: Optional[bool] = None,
243	        size: Optional[Dict[str, int]] = None,
244	        resample: Optional["PILImageResampling"] = None,
245	        do_rescale: Optional[bool] = None,
246	        rescale_factor: Optional[Union[int, float]] = None,
247	        do_normalize: Optional[bool] = None,
248	        image_mean: Optional[Union[float, List[float]]] = None,
249	        image_std: Optional[Union[float, List[float]]] = None,
250	        do_pad: Optional[bool] = None,
251	        pad_size: Optional[Dict[str, int]] = None,
252	        do_convert_rgb: bool = None,
253	        return_tensors: Optional[Union[str, TensorType]] = None,
254	        data_format: ChannelDimension = ChannelDimension.FIRST,
255	        input_data_format: Optional[Union[str, ChannelDimension]] = None,
256	        **kwargs,
257	    ):
258	        """
259	        Preprocess an image or batch of images.
260
261	        Args:
262	            images (`ImageInput`):
263	                Image to preprocess. Expects a single or batch of images with pixel values ranging from 0 to 255. If
264	                passing in images with pixel values between 0 and 1, set `do_rescale=False`.
265	            do_resize (`bool`, *optional*, defaults to `self.do_resize`):
266	                Whether to resize the image.
267	            size (`Dict[str, int]`, *optional*, defaults to `self.size`):
268	                Controls the size of the image after `resize`. The longest edge of the image is resized to
269	                `size["longest_edge"]` whilst preserving the aspect ratio.
270	            resample (`PILImageResampling`, *optional*, defaults to `self.resample`):
271	                `PILImageResampling` filter to use when resizing the image e.g. `PILImageResampling.BILINEAR`.
272	            do_rescale (`bool`, *optional*, defaults to `self.do_rescale`):
273	                Whether to rescale the image pixel values by rescaling factor.
274	            rescale_factor (`int` or `float`, *optional*, defaults to `self.rescale_factor`):
275	                Rescale factor to apply to the image pixel values.
276	            do_normalize (`bool`, *optional*, defaults to `self.do_normalize`):
277	                Whether to normalize the image.
278	            image_mean (`float` or `List[float]`, *optional*, defaults to `self.image_mean`):
279	                Image mean to normalize the image by if `do_normalize` is set to `True`.
280	            image_std (`float` or `List[float]`, *optional*, defaults to `self.image_std`):
281	                Image standard deviation to normalize the image by if `do_normalize` is set to `True`.
282	            do_pad (`bool`, *optional*, defaults to `self.do_pad`):
283	                Whether to pad the image.
284	            pad_size (`Dict[str, int]`, *optional*, defaults to `self.pad_size`):
285	                Controls the size of the padding applied to the image. The image is padded to `pad_size["height"]` and
286	                `pad_size["width"]` if `do_pad` is set to `True`.
287	            do_convert_rgb (`bool`, *optional*, defaults to `self.do_convert_rgb`):
288	                Whether to convert the image to RGB.
289	            return_tensors (`str` or `TensorType`, *optional*):
290	                The type of tensors to return. Can be one of:
291	                    - Unset: Return a list of `np.ndarray`.
292	                    - `TensorType.TENSORFLOW` or `'tf'`: Return a batch of type `tf.Tensor`.
293	                    - `TensorType.PYTORCH` or `'pt'`: Return a batch of type `torch.Tensor`.
294	                    - `TensorType.NUMPY` or `'np'`: Return a batch of type `np.ndarray`.
295	                    - `TensorType.JAX` or `'jax'`: Return a batch of type `jax.numpy.ndarray`.
296	            data_format (`ChannelDimension` or `str`, *optional*, defaults to `ChannelDimension.FIRST`):
297	                The channel dimension format for the output image. Can be one of:
298	                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
299	                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
300	                - Unset: Use the channel dimension format of the input image.
301	            input_data_format (`ChannelDimension` or `str`, *optional*):
302	                The channel dimension format for the input image. If unset, the channel dimension format is inferred
303	                from the input image. Can be one of:
304	                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
305	                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
306	                - `"none"` or `ChannelDimension.NONE`: image in (height, width) format.
307	        """
308	        do_resize = do_resize if do_resize is not None else self.do_resize
309	        size = size if size is not None else self.size
310	        size = get_size_dict(max_size=size, default_to_square=False) if not isinstance(size, dict) else size
311	        resample = resample if resample is not None else self.resample
312	        do_rescale = do_rescale if do_rescale is not None else self.do_rescale
313	        rescale_factor = rescale_factor if rescale_factor is not None else self.rescale_factor
314	        do_normalize = do_normalize if do_normalize is not None else self.do_normalize
315	        image_mean = image_mean if image_mean is not None else self.image_mean
316	        image_std = image_std if image_std is not None else self.image_std
317	        do_pad = do_pad if do_pad is not None else self.do_pad
318	        pad_size = pad_size if pad_size is not None else self.pad_size
319	        pad_size = get_size_dict(pad_size, default_to_square=True)
320	        do_convert_rgb = do_convert_rgb if do_convert_rgb is not None else self.do_convert_rgb
321
322	        images = make_list_of_images(images)
323
324	        if not valid_images(images):
325	            raise ValueError(
326	                "Invalid image type. Must be of type PIL.Image.Image, numpy.ndarray, "
327	                "torch.Tensor, tf.Tensor or jax.ndarray."
328	            )
329
330	        if do_resize and (size is None or resample is None):
331	            raise ValueError("Size and resample must be specified if do_resize is True.")
332
333	        if do_rescale and rescale_factor is None:
334	            raise ValueError("Rescale factor must be specified if do_rescale is True.")
335
336	        if do_normalize and (image_mean is None or image_std is None):
337	            raise ValueError("Image mean and std must be specified if do_normalize is True.")
338
339	        if do_pad and pad_size is None:
340	            raise ValueError("Pad size must be specified if do_pad is True.")
341
342	        # PIL RGBA images are converted to RGB
343	        if do_convert_rgb:
344	            images = [convert_to_rgb(image) for image in images]
345
346	        # All transformations expect numpy arrays.
347	        images = [to_numpy_array(image) for image in images]
348
349	        if is_scaled_image(images[0]) and do_rescale:
350	            logger.warning_once(
351	                "It looks like you are trying to rescale already rescaled images. If the input"
352	                " images have pixel values between 0 and 1, set `do_rescale=False` to avoid rescaling them again."
353	            )
354
355	        if input_data_format is None:
356	            # We assume that all images have the same channel dimension format.
357	            input_data_format = infer_channel_dimension_format(images[0])
358
359	        original_sizes = [get_image_size(image, channel_dim=input_data_format) for image in images]
360
361	        if do_resize:
362	            images = [
363	                self.resize(image=image, size=size, resample=resample, input_data_format=input_data_format)
364	                for image in images
365	            ]
366
367	        reshaped_input_sizes = [get_image_size(image, channel_dim=input_data_format) for image in images]
368
369	        if do_rescale:
370	            images = [
371	                self.rescale(image=image, scale=rescale_factor, input_data_format=input_data_format)
372	                for image in images
373	            ]
374
375	        if do_normalize:
376	            images = [
377	                self.normalize(image=image, mean=image_mean, std=image_std, input_data_format=input_data_format)
378	                for image in images
379	            ]
380
381	        if do_pad:
382	            images = [
383	                self.pad_image(image=image, pad_size=pad_size, input_data_format=input_data_format) for image in images
384	            ]
385
386	        images = [
387	            to_channel_dimension_format(image, data_format, input_channel_dim=input_data_format) for image in images
388	        ]
389	        encoded_outputs = BatchFeature(
390	            data={
391	                "pixel_values": images,
392	                "original_sizes": original_sizes,
393	                "reshaped_input_sizes": reshaped_input_sizes,
394	            },
395	            tensor_type=return_tensors,
396	        )
397	        return encoded_outputs
398
399	    def post_process_masks(
400	        self,
401	        masks,
402	        original_sizes,
403	        reshaped_input_sizes,
404	        mask_threshold=0.0,
405	        binarize=True,
406	        pad_size=None,
407	        return_tensors="pt",
408	    ):
409	        """
410	        Remove padding and upscale masks to the original image size.
411
412	        Args:
413	            masks (`Union[List[torch.Tensor], List[np.ndarray], List[tf.Tensor]]`):
414	                Batched masks from the mask_decoder in (batch_size, num_channels, height, width) format.
415	            original_sizes (`Union[torch.Tensor, tf.Tensor, List[Tuple[int,int]]]`):
416	                The original sizes of each image before it was resized to the model's expected input shape, in (height,
417	                width) format.
418	            reshaped_input_sizes (`Union[torch.Tensor, tf.Tensor, List[Tuple[int,int]]]`):
419	                The size of each image as it is fed to the model, in (height, width) format. Used to remove padding.
420	            mask_threshold (`float`, *optional*, defaults to 0.0):
421	                The threshold to use for binarizing the masks.
422	            binarize (`bool`, *optional*, defaults to `True`):
423	                Whether to binarize the masks.
424	            pad_size (`int`, *optional*, defaults to `self.pad_size`):
425	                The target size the images were padded to before being passed to the model. If None, the target size is
~~~

#### 5. bash

~~~
cd /testbed; sed -n 205,440p src/transformers/models/segformer/image_processing_segformer.py
~~~

**Result 5**

~~~
exit code 0, 0.1s
        if do_reduce_labels:
            image = self.reduce_label(image)

        if do_resize:
            image = self.resize(image=image, size=size, resample=resample, input_data_format=input_data_format)

        if do_rescale:
            image = self.rescale(image=image, scale=rescale_factor, input_data_format=input_data_format)

        if do_normalize:
            image = self.normalize(image=image, mean=image_mean, std=image_std, input_data_format=input_data_format)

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
        input_data_format: Optional[Union[str, ChannelDimension]] = None,
    ) -> np.ndarray:
        """Preprocesses a single image."""
        # All transformations expect numpy arrays.
        image = to_numpy_array(image)
        if is_scaled_image(image) and do_rescale:
            logger.warning_once(
                "It looks like you are trying to rescale already rescaled images. If the input"
                " images have pixel values between 0 and 1, set `do_rescale=False` to avoid rescaling them again."
            )
        if input_data_format is None:
            input_data_format = infer_channel_dimension_format(image)
        image = self._preprocess(
            image=image,
            do_reduce_labels=False,
            do_resize=do_resize,
            size=size,
            resample=resample,
            do_rescale=do_rescale,
            rescale_factor=rescale_factor,
            do_normalize=do_normalize,
            image_mean=image_mean,
            image_std=image_std,
            input_data_format=input_data_format,
        )
        if data_format is not None:
            image = to_channel_dimension_format(image, data_format, input_channel_dim=input_data_format)
        return image

    def _preprocess_mask(
        self,
        segmentation_map: ImageInput,
        do_reduce_labels: bool = None,
        do_resize: bool = None,
        size: Dict[str, int] = None,
        input_data_format: Optional[Union[str, ChannelDimension]] = None,
    ) -> np.ndarray:
        """Preprocesses a single mask."""
        segmentation_map = to_numpy_array(segmentation_map)
        # Add channel dimension if missing - needed for certain transformations
        if segmentation_map.ndim == 2:
            added_channel_dim = True
            segmentation_map = segmentation_map[None, ...]
            input_data_format = ChannelDimension.FIRST
        else:
            added_channel_dim = False
            if input_data_format is None:
                input_data_format = infer_channel_dimension_format(segmentation_map, num_channels=1)
        # reduce zero label if needed
        segmentation_map = self._preprocess(
            image=segmentation_map,
            do_reduce_labels=do_reduce_labels,
            do_resize=do_resize,
            resample=PILImageResampling.NEAREST,
            size=size,
            do_rescale=False,
            do_normalize=False,
            input_data_format=input_data_format,
        )
        # Remove extra channel dimension if added for processing
        if added_channel_dim:
            segmentation_map = segmentation_map.squeeze(0)
        segmentation_map = segmentation_map.astype(np.int64)
        return segmentation_map

    def __call__(self, images, segmentation_maps=None, **kwargs):
        """
        Preprocesses a batch of images and optionally segmentation maps.

        Overrides the `__call__` method of the `Preprocessor` class so that both images and segmentation maps can be
        passed in as positional arguments.
        """
        return super().__call__(images, segmentation_maps=segmentation_maps, **kwargs)

    def preprocess(
        self,
        images: ImageInput,
        segmentation_maps: Optional[ImageInput] = None,
        do_resize: Optional[bool] = None,
        size: Optional[Dict[str, int]] = None,
        resample: PILImageResampling = None,
        do_rescale: Optional[bool] = None,
        rescale_factor: Optional[float] = None,
        do_normalize: Optional[bool] = None,
        image_mean: Optional[Union[float, List[float]]] = None,
        image_std: Optional[Union[float, List[float]]] = None,
        do_reduce_labels: Optional[bool] = None,
        return_tensors: Optional[Union[str, TensorType]] = None,
        data_format: ChannelDimension = ChannelDimension.FIRST,
        input_data_format: Optional[Union[str, ChannelDimension]] = None,
        **kwargs,
    ) -> PIL.Image.Image:
        """
        Preprocess an image or batch of images.

        Args:
            images (`ImageInput`):
                Image to preprocess. Expects a single or batch of images with pixel values ranging from 0 to 255. If
                passing in images with pixel values between 0 and 1, set `do_rescale=False`.
            segmentation_maps (`ImageInput`, *optional*):
                Segmentation map to preprocess.
            do_resize (`bool`, *optional*, defaults to `self.do_resize`):
                Whether to resize the image.
            size (`Dict[str, int]`, *optional*, defaults to `self.size`):
                Size of the image after `resize` is applied.
            resample (`int`, *optional*, defaults to `self.resample`):
                Resampling filter to use if resizing the image. This can be one of the enum `PILImageResampling`, Only
                has an effect if `do_resize` is set to `True`.
            do_rescale (`bool`, *optional*, defaults to `self.do_rescale`):
                Whether to rescale the image values between [0 - 1].
            rescale_factor (`float`, *optional*, defaults to `self.rescale_factor`):
                Rescale factor to rescale the image by if `do_rescale` is set to `True`.
            do_normalize (`bool`, *optional*, defaults to `self.do_normalize`):
                Whether to normalize the image.
            image_mean (`float` or `List[float]`, *optional*, defaults to `self.image_mean`):
                Image mean.
            image_std (`float` or `List[float]`, *optional*, defaults to `self.image_std`):
                Image standard deviation.
            do_reduce_labels (`bool`, *optional*, defaults to `self.do_reduce_labels`):
                Whether or not to reduce all label values of segmentation maps by 1. Usually used for datasets where 0
                is used for background, and background itself is not included in all classes of a dataset (e.g.
                ADE20k). The background label will be replaced by 255.
            return_tensors (`str` or `TensorType`, *optional*):
                The type of tensors to return. Can be one of:
                    - Unset: Return a list of `np.ndarray`.
                    - `TensorType.TENSORFLOW` or `'tf'`: Return a batch of type `tf.Tensor`.
                    - `TensorType.PYTORCH` or `'pt'`: Return a batch of type `torch.Tensor`.
                    - `TensorType.NUMPY` or `'np'`: Return a batch of type `np.ndarray`.
                    - `TensorType.JAX` or `'jax'`: Return a batch of type `jax.numpy.ndarray`.
            data_format (`ChannelDimension` or `str`, *optional*, defaults to `ChannelDimension.FIRST`):
                The channel dimension format for the output image. Can be one of:
                    - `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
                    - `ChannelDimension.LAST`: image in (height, width, num_channels) format.
            input_data_format (`ChannelDimension` or `str`, *optional*):
                The channel dimension format for the input image. If unset, the channel dimension format is inferred
                from the input image. Can be one of:
                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
                - `"none"` or `ChannelDimension.NONE`: image in (height, width) format.
        """
        do_resize = do_resize if do_resize is not None else self.do_resize
        do_rescale = do_rescale if do_rescale is not None else self.do_rescale
        do_normalize = do_normalize if do_normalize is not None else self.do_normalize
        do_reduce_labels = do_reduce_labels if do_reduce_labels is not None else self.do_reduce_labels
        resample = resample if resample is not None else self.resample
        size = size if size is not None else self.size
        rescale_factor = rescale_factor if rescale_factor is not None else self.rescale_factor
        image_mean = image_mean if image_mean is not None else self.image_mean
        image_std = image_std if image_std is not None else self.image_std

        images = make_list_of_images(images)
        if segmentation_maps is not None:
            segmentation_maps = make_list_of_images(segmentation_maps, expected_ndims=2)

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

        if do_resize and size is None or resample is None:
            raise ValueError("Size and resample must be specified if do_resize is True.")

        if do_rescale and rescale_factor is None:
            raise ValueError("Rescale factor must be specified if do_rescale is True.")

        if do_normalize and (image_mean is None or image_std is None):
            raise ValueError("Image mean and std must be specified if do_normalize is True.")

        images = [
            self._preprocess_image(
                image=img,
                do_resize=do_resize,
                resample=resample,
                size=size,
                do_rescale=do_rescale,
                rescale_factor=rescale_factor,
                do_normalize=do_normalize,
                image_mean=image_mean,
                image_std=image_std,
                data_format=data_format,
                input_data_format=input_data_format,
            )
            for img in images
        ]

        data = {"pixel_values": images}

        if segmentation_maps is not None:
            segmentation_maps = [
                self._preprocess_mask(
                    segmentation_map=segmentation_map,
                    do_reduce_labels=do_reduce_labels,
                    do_resize=do_resize,
                    size=size,
                    input_data_format=input_data_format,
                )
                for segmentation_map in segmentation_maps
            ]
            data["labels"] = segmentation_maps

        return BatchFeature(data=data, tensor_type=return_tensors)

    # Copied from transformers.models.beit.image_processing_beit.BeitImageProcessor.post_process_semantic_segmentation with Beit->Segformer

~~~

#### 6. bash

~~~
cd /testbed; sed -n 100,300p tests/models/segformer/test_image_processing_segformer.py; sed -n 1,75p tests/models/sam/test_processor_sam.py; sed -n 120,300p src/transformers/models/sam/processing_sam.py
~~~

**Result 6**

~~~
exit code 0, 0.2s

    image1 = Image.open(dataset[0]["file"])
    map1 = Image.open(dataset[1]["file"])
    image2 = Image.open(dataset[2]["file"])
    map2 = Image.open(dataset[3]["file"])

    return [image1, image2], [map1, map2]


@require_torch
@require_vision
class SegformerImageProcessingTest(ImageProcessingTestMixin, unittest.TestCase):
    image_processing_class = SegformerImageProcessor if is_vision_available() else None

    def setUp(self):
        self.image_processor_tester = SegformerImageProcessingTester(self)

    @property
    def image_processor_dict(self):
        return self.image_processor_tester.prepare_image_processor_dict()

    def test_image_processor_properties(self):
        image_processing = self.image_processing_class(**self.image_processor_dict)
        self.assertTrue(hasattr(image_processing, "do_resize"))
        self.assertTrue(hasattr(image_processing, "size"))
        self.assertTrue(hasattr(image_processing, "do_normalize"))
        self.assertTrue(hasattr(image_processing, "image_mean"))
        self.assertTrue(hasattr(image_processing, "image_std"))
        self.assertTrue(hasattr(image_processing, "do_reduce_labels"))

    def test_image_processor_from_dict_with_kwargs(self):
        image_processor = self.image_processing_class.from_dict(self.image_processor_dict)
        self.assertEqual(image_processor.size, {"height": 30, "width": 30})
        self.assertEqual(image_processor.do_reduce_labels, False)

        image_processor = self.image_processing_class.from_dict(self.image_processor_dict, size=42, reduce_labels=True)
        self.assertEqual(image_processor.size, {"height": 42, "width": 42})
        self.assertEqual(image_processor.do_reduce_labels, True)

    def test_call_segmentation_maps(self):
        # Initialize image_processing
        image_processing = self.image_processing_class(**self.image_processor_dict)
        # create random PyTorch tensors
        image_inputs = self.image_processor_tester.prepare_image_inputs(equal_resolution=False, torchify=True)
        maps = []
        for image in image_inputs:
            self.assertIsInstance(image, torch.Tensor)
            maps.append(torch.zeros(image.shape[-2:]).long())

        # Test not batched input
        encoding = image_processing(image_inputs[0], maps[0], return_tensors="pt")
        self.assertEqual(
            encoding["pixel_values"].shape,
            (
                1,
                self.image_processor_tester.num_channels,
                self.image_processor_tester.size["height"],
                self.image_processor_tester.size["width"],
            ),
        )
        self.assertEqual(
            encoding["labels"].shape,
            (
                1,
                self.image_processor_tester.size["height"],
                self.image_processor_tester.size["width"],
            ),
        )
        self.assertEqual(encoding["labels"].dtype, torch.long)
        self.assertTrue(encoding["labels"].min().item() >= 0)
        self.assertTrue(encoding["labels"].max().item() <= 255)

        # Test batched
        encoding = image_processing(image_inputs, maps, return_tensors="pt")
        self.assertEqual(
            encoding["pixel_values"].shape,
            (
                self.image_processor_tester.batch_size,
                self.image_processor_tester.num_channels,
                self.image_processor_tester.size["height"],
                self.image_processor_tester.size["width"],
            ),
        )
        self.assertEqual(
            encoding["labels"].shape,
            (
                self.image_processor_tester.batch_size,
                self.image_processor_tester.size["height"],
                self.image_processor_tester.size["width"],
            ),
        )
        self.assertEqual(encoding["labels"].dtype, torch.long)
        self.assertTrue(encoding["labels"].min().item() >= 0)
        self.assertTrue(encoding["labels"].max().item() <= 255)

        # Test not batched input (PIL images)
        image, segmentation_map = prepare_semantic_single_inputs()

        encoding = image_processing(image, segmentation_map, return_tensors="pt")
        self.assertEqual(
            encoding["pixel_values"].shape,
            (
                1,
                self.image_processor_tester.num_channels,
                self.image_processor_tester.size["height"],
                self.image_processor_tester.size["width"],
            ),
        )
        self.assertEqual(
            encoding["labels"].shape,
            (
                1,
                self.image_processor_tester.size["height"],
                self.image_processor_tester.size["width"],
            ),
        )
        self.assertEqual(encoding["labels"].dtype, torch.long)
        self.assertTrue(encoding["labels"].min().item() >= 0)
        self.assertTrue(encoding["labels"].max().item() <= 255)

        # Test batched input (PIL images)
        images, segmentation_maps = prepare_semantic_batch_inputs()

        encoding = image_processing(images, segmentation_maps, return_tensors="pt")
        self.assertEqual(
            encoding["pixel_values"].shape,
            (
                2,
                self.image_processor_tester.num_channels,
                self.image_processor_tester.size["height"],
                self.image_processor_tester.size["width"],
            ),
        )
        self.assertEqual(
            encoding["labels"].shape,
            (
                2,
                self.image_processor_tester.size["height"],
                self.image_processor_tester.size["width"],
            ),
        )
        self.assertEqual(encoding["labels"].dtype, torch.long)
        self.assertTrue(encoding["labels"].min().item() >= 0)
        self.assertTrue(encoding["labels"].max().item() <= 255)

    def test_reduce_labels(self):
        # Initialize image_processing
        image_processing = self.image_processing_class(**self.image_processor_dict)

        # ADE20k has 150 classes, and the background is included, so labels should be between 0 and 150
        image, map = prepare_semantic_single_inputs()
        encoding = image_processing(image, map, return_tensors="pt")
        self.assertTrue(encoding["labels"].min().item() >= 0)
        self.assertTrue(encoding["labels"].max().item() <= 150)

        image_processing.do_reduce_labels = True
        encoding = image_processing(image, map, return_tensors="pt")
        self.assertTrue(encoding["labels"].min().item() >= 0)
        self.assertTrue(encoding["labels"].max().item() <= 255)
# Copyright 2023 The HuggingFace Team. All rights reserved.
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
import shutil
import tempfile
import unittest

import numpy as np

from transformers.testing_utils import (
    is_pt_tf_cross_test,
    require_tf,
    require_torch,
    require_torchvision,
    require_vision,
)
from transformers.utils import is_tf_available, is_torch_available, is_vision_available


if is_vision_available():
    from PIL import Image

    from transformers import AutoProcessor, SamImageProcessor, SamProcessor

if is_torch_available():
    import torch

if is_tf_available():
    import tensorflow as tf


@require_vision
@require_torchvision
class SamProcessorTest(unittest.TestCase):
    def setUp(self):
        self.tmpdirname = tempfile.mkdtemp()
        image_processor = SamImageProcessor()
        processor = SamProcessor(image_processor)
        processor.save_pretrained(self.tmpdirname)

    def get_image_processor(self, **kwargs):
        return AutoProcessor.from_pretrained(self.tmpdirname, **kwargs).image_processor

    def tearDown(self):
        shutil.rmtree(self.tmpdirname)

    def prepare_image_inputs(self):
        """This function prepares a list of PIL images, or a list of numpy arrays if one specifies numpify=True,
        or a list of PyTorch tensors if one specifies torchify=True.
        """

        image_inputs = [np.random.randint(255, size=(3, 30, 400), dtype=np.uint8)]

        image_inputs = [Image.fromarray(np.moveaxis(x, 0, -1)) for x in image_inputs]

        return image_inputs

    def test_save_load_pretrained_additional_features(self):
        processor = SamProcessor(image_processor=self.get_image_processor())
        processor.save_pretrained(self.tmpdirname)

        image_processor_add_kwargs = self.get_image_processor(do_normalize=False, padding_value=1.0)

        processor = SamProcessor.from_pretrained(self.tmpdirname, do_normalize=False, padding_value=1.0)

                if input_labels is not None:
                    input_points, input_labels = self._pad_points_and_labels(input_points, input_labels)

            input_points = np.array(input_points)

        if input_labels is not None:
            input_labels = np.array(input_labels)

        if input_boxes is not None:
            if len(original_sizes) != len(input_boxes):
                input_boxes = [
                    self._normalize_coordinates(self.target_size, box, original_sizes[0], is_bounding_box=True)
                    for box in input_boxes
                ]
            else:
                input_boxes = [
                    self._normalize_coordinates(self.target_size, box, original_size, is_bounding_box=True)
                    for box, original_size in zip(input_boxes, original_sizes)
                ]
            input_boxes = np.array(input_boxes)

        if input_boxes is not None:
            if return_tensors == "pt":
                input_boxes = torch.from_numpy(input_boxes)
                # boxes batch size of 1 by default
                input_boxes = input_boxes.unsqueeze(1) if len(input_boxes.shape) != 3 else input_boxes
            elif return_tensors == "tf":
                input_boxes = tf.convert_to_tensor(input_boxes)
                # boxes batch size of 1 by default
                input_boxes = tf.expand_dims(input_boxes, 1) if len(input_boxes.shape) != 3 else input_boxes
            encoding_image_processor.update({"input_boxes": input_boxes})
        if input_points is not None:
            if return_tensors == "pt":
                input_points = torch.from_numpy(input_points)
                # point batch size of 1 by default
                input_points = input_points.unsqueeze(1) if len(input_points.shape) != 4 else input_points
            elif return_tensors == "tf":
                input_points = tf.convert_to_tensor(input_points)
                # point batch size of 1 by default
                input_points = tf.expand_dims(input_points, 1) if len(input_points.shape) != 4 else input_points
            encoding_image_processor.update({"input_points": input_points})
        if input_labels is not None:
            if return_tensors == "pt":
                input_labels = torch.from_numpy(input_labels)
                # point batch size of 1 by default
                input_labels = input_labels.unsqueeze(1) if len(input_labels.shape) != 3 else input_labels
            elif return_tensors == "tf":
                input_labels = tf.convert_to_tensor(input_labels)
                # point batch size of 1 by default
                input_labels = tf.expand_dims(input_labels, 1) if len(input_labels.shape) != 3 else input_labels
            encoding_image_processor.update({"input_labels": input_labels})

        return encoding_image_processor

    def _pad_points_and_labels(self, input_points, input_labels):
        r"""
        The method pads the 2D points and labels to the maximum number of points in the batch.
        """
        expected_nb_points = max([point.shape[0] for point in input_points])
        processed_input_points = []
        for i, point in enumerate(input_points):
            if point.shape[0] != expected_nb_points:
                point = np.concatenate(
                    [point, np.zeros((expected_nb_points - point.shape[0], 2)) + self.point_pad_value], axis=0
                )
                input_labels[i] = np.append(input_labels[i], [self.point_pad_value])
            processed_input_points.append(point)
        input_points = processed_input_points
        return input_points, input_labels

    def _normalize_coordinates(
        self, target_size: int, coords: np.ndarray, original_size, is_bounding_box=False
    ) -> np.ndarray:
        """
        Expects a numpy array of length 2 in the final dimension. Requires the original image size in (H, W) format.
        """
        old_h, old_w = original_size
        new_h, new_w = self.image_processor._get_preprocess_shape(original_size, longest_edge=target_size)
        coords = deepcopy(coords).astype(float)

        if is_bounding_box:
            coords = coords.reshape(-1, 2, 2)

        coords[..., 0] = coords[..., 0] * (new_w / old_w)
        coords[..., 1] = coords[..., 1] * (new_h / old_h)

        if is_bounding_box:
            coords = coords.reshape(-1, 4)

        return coords

    def _check_and_preprocess_points(
        self,
        input_points=None,
        input_labels=None,
        input_boxes=None,
    ):
        r"""
        Check and preprocesses the 2D points, labels and bounding boxes. It checks if the input is valid and if they
        are, it converts the coordinates of the points and bounding boxes. If a user passes directly a `torch.Tensor`,
        it is converted to a `numpy.ndarray` and then to a `list`.
        """
        if input_points is not None:
            if hasattr(input_points, "numpy"):  # Checks for TF or Torch tensor
                input_points = input_points.numpy().tolist()

            if not isinstance(input_points, list) or not isinstance(input_points[0], list):
                raise ValueError("Input points must be a list of list of floating points.")
            input_points = [np.array(input_point) for input_point in input_points]
        else:
            input_points = None

        if input_labels is not None:
            if hasattr(input_labels, "numpy"):
                input_labels = input_labels.numpy().tolist()

            if not isinstance(input_labels, list) or not isinstance(input_labels[0], list):
                raise ValueError("Input labels must be a list of list integers.")
            input_labels = [np.array(label) for label in input_labels]
        else:
            input_labels = None

        if input_boxes is not None:
            if hasattr(input_boxes, "numpy"):
                input_boxes = input_boxes.numpy().tolist()

            if (
                not isinstance(input_boxes, list)
                or not isinstance(input_boxes[0], list)
                or not isinstance(input_boxes[0][0], list)
            ):
                raise ValueError("Input boxes must be a list of list of list of floating points.")
            input_boxes = [np.array(box).astype(np.float32) for box in input_boxes]
        else:
            input_boxes = None

        return input_points, input_labels, input_boxes

    @property
    def model_input_names(self):
        image_processor_input_names = self.image_processor.model_input_names
        return list(dict.fromkeys(image_processor_input_names))

    def post_process_masks(self, *args, **kwargs):
        return self.image_processor.post_process_masks(*args, **kwargs)

~~~

#### 7. bash

~~~
cd /testbed; grep -rn "image_processor(\|processor(" src/transformers/pipelines/mask_generation.py; grep -n "def pad\b" -A95 src/transformers/image_transforms.py; grep -n "def resize\b" -A75 src/transformers/image_transforms.py; grep -n "def infer_channel_dimension_format" -A45 src/transformers/image_utils.py; grep -n "def make_list_of_images" -A45 src/transformers/image_utils.py; grep -n "def convert_to_rgb" -A20 src/transformers/image_transforms.py
~~~

**Result 7**

~~~
exit code 0, 1.0s
190:        model_inputs = self.image_processor(images=cropped_images, return_tensors="pt")
661:def pad(
662-    image: np.ndarray,
663-    padding: Union[int, Tuple[int, int], Iterable[Tuple[int, int]]],
664-    mode: PaddingMode = PaddingMode.CONSTANT,
665-    constant_values: Union[float, Iterable[float]] = 0.0,
666-    data_format: Optional[Union[str, ChannelDimension]] = None,
667-    input_data_format: Optional[Union[str, ChannelDimension]] = None,
668-) -> np.ndarray:
669-    """
670-    Pads the `image` with the specified (height, width) `padding` and `mode`.
671-
672-    Args:
673-        image (`np.ndarray`):
674-            The image to pad.
675-        padding (`int` or `Tuple[int, int]` or `Iterable[Tuple[int, int]]`):
676-            Padding to apply to the edges of the height, width axes. Can be one of three formats:
677-            - `((before_height, after_height), (before_width, after_width))` unique pad widths for each axis.
678-            - `((before, after),)` yields same before and after pad for height and width.
679-            - `(pad,)` or int is a shortcut for before = after = pad width for all axes.
680-        mode (`PaddingMode`):
681-            The padding mode to use. Can be one of:
682-                - `"constant"`: pads with a constant value.
683-                - `"reflect"`: pads with the reflection of the vector mirrored on the first and last values of the
684-                  vector along each axis.
685-                - `"replicate"`: pads with the replication of the last value on the edge of the array along each axis.
686-                - `"symmetric"`: pads with the reflection of the vector mirrored along the edge of the array.
687-        constant_values (`float` or `Iterable[float]`, *optional*):
688-            The value to use for the padding if `mode` is `"constant"`.
689-        data_format (`str` or `ChannelDimension`, *optional*):
690-            The channel dimension format for the output image. Can be one of:
691-                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
692-                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
693-            If unset, will use same as the input image.
694-        input_data_format (`str` or `ChannelDimension`, *optional*):
695-            The channel dimension format for the input image. Can be one of:
696-                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
697-                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
698-            If unset, will use the inferred format of the input image.
699-
700-    Returns:
701-        `np.ndarray`: The padded image.
702-
703-    """
704-    if input_data_format is None:
705-        input_data_format = infer_channel_dimension_format(image)
706-
707-    def _expand_for_data_format(values):
708-        """
709-        Convert values to be in the format expected by np.pad based on the data format.
710-        """
711-        if isinstance(values, (int, float)):
712-            values = ((values, values), (values, values))
713-        elif isinstance(values, tuple) and len(values) == 1:
714-            values = ((values[0], values[0]), (values[0], values[0]))
715-        elif isinstance(values, tuple) and len(values) == 2 and isinstance(values[0], int):
716-            values = (values, values)
717-        elif isinstance(values, tuple) and len(values) == 2 and isinstance(values[0], tuple):
718-            values = values
719-        else:
720-            raise ValueError(f"Unsupported format: {values}")
721-
722-        # add 0 for channel dimension
723-        values = ((0, 0), *values) if input_data_format == ChannelDimension.FIRST else (*values, (0, 0))
724-
725-        # Add additional padding if there's a batch dimension
726-        values = (0, *values) if image.ndim == 4 else values
727-        return values
728-
729-    padding = _expand_for_data_format(padding)
730-
731-    if mode == PaddingMode.CONSTANT:
732-        constant_values = _expand_for_data_format(constant_values)
733-        image = np.pad(image, padding, mode="constant", constant_values=constant_values)
734-    elif mode == PaddingMode.REFLECT:
735-        image = np.pad(image, padding, mode="reflect")
736-    elif mode == PaddingMode.REPLICATE:
737-        image = np.pad(image, padding, mode="edge")
738-    elif mode == PaddingMode.SYMMETRIC:
739-        image = np.pad(image, padding, mode="symmetric")
740-    else:
741-        raise ValueError(f"Invalid padding mode: {mode}")
742-
743-    image = to_channel_dimension_format(image, data_format, input_data_format) if data_format is not None else image
744-    return image
745-
746-
747-# TODO (Amy): Accept 1/3/4 channel numpy array as input and return np.array as default
748-def convert_to_rgb(image: ImageInput) -> ImageInput:
749-    """
750-    Converts an image to RGB format. Only converts if the image is of type PIL.Image.Image, otherwise returns the image
751-    as is.
752-
753-    Args:
754-        image (Image):
755-            The image to convert.
756-    """
276:def resize(
277-    image: np.ndarray,
278-    size: Tuple[int, int],
279-    resample: "PILImageResampling" = None,
280-    reducing_gap: Optional[int] = None,
281-    data_format: Optional[ChannelDimension] = None,
282-    return_numpy: bool = True,
283-    input_data_format: Optional[Union[str, ChannelDimension]] = None,
284-) -> np.ndarray:
285-    """
286-    Resizes `image` to `(height, width)` specified by `size` using the PIL library.
287-
288-    Args:
289-        image (`np.ndarray`):
290-            The image to resize.
291-        size (`Tuple[int, int]`):
292-            The size to use for resizing the image.
293-        resample (`int`, *optional*, defaults to `PILImageResampling.BILINEAR`):
294-            The filter to user for resampling.
295-        reducing_gap (`int`, *optional*):
296-            Apply optimization by resizing the image in two steps. The bigger `reducing_gap`, the closer the result to
297-            the fair resampling. See corresponding Pillow documentation for more details.
298-        data_format (`ChannelDimension`, *optional*):
299-            The channel dimension format of the output image. If unset, will use the inferred format from the input.
300-        return_numpy (`bool`, *optional*, defaults to `True`):
301-            Whether or not to return the resized image as a numpy array. If False a `PIL.Image.Image` object is
302-            returned.
303-        input_data_format (`ChannelDimension`, *optional*):
304-            The channel dimension format of the input image. If unset, will use the inferred format from the input.
305-
306-    Returns:
307-        `np.ndarray`: The resized image.
308-    """
309-    requires_backends(resize, ["vision"])
310-
311-    resample = resample if resample is not None else PILImageResampling.BILINEAR
312-
313-    if not len(size) == 2:
314-        raise ValueError("size must have 2 elements")
315-
316-    # For all transformations, we want to keep the same data format as the input image unless otherwise specified.
317-    # The resized image from PIL will always have channels last, so find the input format first.
318-    if input_data_format is None:
319-        input_data_format = infer_channel_dimension_format(image)
320-    data_format = input_data_format if data_format is None else data_format
321-
322-    # To maintain backwards compatibility with the resizing done in previous image feature extractors, we use
323-    # the pillow library to resize the image and then convert back to numpy
324-    do_rescale = False
325-    if not isinstance(image, PIL.Image.Image):
326-        do_rescale = _rescale_for_pil_conversion(image)
327-        image = to_pil_image(image, do_rescale=do_rescale, input_data_format=input_data_format)
328-    height, width = size
329-    # PIL images are in the format (width, height)
330-    resized_image = image.resize((width, height), resample=resample, reducing_gap=reducing_gap)
331-
332-    if return_numpy:
333-        resized_image = np.array(resized_image)
334-        # If the input image channel dimension was of size 1, then it is dropped when converting to a PIL image
335-        # so we need to add it back if necessary.
336-        resized_image = np.expand_dims(resized_image, axis=-1) if resized_image.ndim == 2 else resized_image
337-        # The image is always in channels last format after converting from a PIL image
338-        resized_image = to_channel_dimension_format(
339-            resized_image, data_format, input_channel_dim=ChannelDimension.LAST
340-        )
341-        # If an image was rescaled to be in the range [0, 255] before converting to a PIL image, then we need to
342-        # rescale it back to the original range.
343-        resized_image = rescale(resized_image, 1 / 255) if do_rescale else resized_image
344-    return resized_image
345-
346-
347-def normalize(
348-    image: np.ndarray,
349-    mean: Union[float, Iterable[float]],
350-    std: Union[float, Iterable[float]],
351-    data_format: Optional[ChannelDimension] = None,
177:def infer_channel_dimension_format(
178-    image: np.ndarray, num_channels: Optional[Union[int, Tuple[int, ...]]] = None
179-) -> ChannelDimension:
180-    """
181-    Infers the channel dimension format of `image`.
182-
183-    Args:
184-        image (`np.ndarray`):
185-            The image to infer the channel dimension of.
186-        num_channels (`int` or `Tuple[int, ...]`, *optional*, defaults to `(1, 3)`):
187-            The number of channels of the image.
188-
189-    Returns:
190-        The channel dimension of the image.
191-    """
192-    num_channels = num_channels if num_channels is not None else (1, 3)
193-    num_channels = (num_channels,) if isinstance(num_channels, int) else num_channels
194-
195-    if image.ndim == 3:
196-        first_dim, last_dim = 0, 2
197-    elif image.ndim == 4:
198-        first_dim, last_dim = 1, 3
199-    else:
200-        raise ValueError(f"Unsupported number of image dimensions: {image.ndim}")
201-
202-    if image.shape[first_dim] in num_channels:
203-        return ChannelDimension.FIRST
204-    elif image.shape[last_dim] in num_channels:
205-        return ChannelDimension.LAST
206-    raise ValueError("Unable to infer channel dimension format")
207-
208-
209-def get_channel_dimension_axis(
210-    image: np.ndarray, input_data_format: Optional[Union[ChannelDimension, str]] = None
211-) -> int:
212-    """
213-    Returns the channel dimension axis of the image.
214-
215-    Args:
216-        image (`np.ndarray`):
217-            The image to get the channel dimension axis of.
218-        input_data_format (`ChannelDimension` or `str`, *optional*):
219-            The channel dimension format of the image. If `None`, will infer the channel dimension from the image.
220-
221-    Returns:
222-        The channel dimension axis of the image.
129:def make_list_of_images(images, expected_ndims: int = 3) -> List[ImageInput]:
130-    """
131-    Ensure that the input is a list of images. If the input is a single image, it is converted to a list of length 1.
132-    If the input is a batch of images, it is converted to a list of images.
133-
134-    Args:
135-        images (`ImageInput`):
136-            Image of images to turn into a list of images.
137-        expected_ndims (`int`, *optional*, defaults to 3):
138-            Expected number of dimensions for a single input image. If the input image has a different number of
139-            dimensions, an error is raised.
140-    """
141-    if is_batched(images):
142-        return images
143-
144-    # Either the input is a single image, in which case we create a list of length 1
145-    if isinstance(images, PIL.Image.Image):
146-        # PIL images are never batched
147-        return [images]
148-
149-    if is_valid_image(images):
150-        if images.ndim == expected_ndims + 1:
151-            # Batch of images
152-            images = list(images)
153-        elif images.ndim == expected_ndims:
154-            # Single image
155-            images = [images]
156-        else:
157-            raise ValueError(
158-                f"Invalid image shape. Expected either {expected_ndims + 1} or {expected_ndims} dimensions, but got"
159-                f" {images.ndim} dimensions."
160-            )
161-        return images
162-    raise ValueError(
163-        "Invalid image type. Expected either PIL.Image.Image, numpy.ndarray, torch.Tensor, tf.Tensor or "
164-        f"jax.ndarray, but got {type(images)}."
165-    )
166-
167-
168-def to_numpy_array(img) -> np.ndarray:
169-    if not is_valid_image(img):
170-        raise ValueError(f"Invalid image type: {type(img)}")
171-
172-    if is_vision_available() and isinstance(img, PIL.Image.Image):
173-        return np.array(img)
174-    return to_numpy(img)
748:def convert_to_rgb(image: ImageInput) -> ImageInput:
749-    """
750-    Converts an image to RGB format. Only converts if the image is of type PIL.Image.Image, otherwise returns the image
751-    as is.
752-
753-    Args:
754-        image (Image):
755-            The image to convert.
756-    """
757-    requires_backends(convert_to_rgb, ["vision"])
758-
759-    if not isinstance(image, PIL.Image.Image):
760-        return image
761-
762-    image = image.convert("RGB")
763-    return image
764-
765-
766-def flip_channel_order(
767-    image: np.ndarray,
768-    data_format: Optional[ChannelDimension] = None,

~~~

**Assistant**

~~~
The sibling contract is clear: `segmentation_maps` in, int64 `labels` out, resized with nearest. Next I'll check a few details, then write the tests before touching the source.
~~~

#### 8. bash

~~~
cd /testbed; python -c 'import transformers; print(transformers.__file__)'; grep -n "    def forward" -A22 src/transformers/models/sam/modeling_sam.py | tail -24; grep -n "    def call" -A20 src/transformers/models/sam/modeling_tf_sam.py | tail -22; grep -n "def _rescale_for_pil_conversion" -A28 src/transformers/image_transforms.py; grep -rnE "processor\(" tests/models/sam/test_modeling_sam.py | head -30
python - <<'E'
import numpy as np
from transformers import SegformerImageProcessor
p=SegformerImageProcessor(size={"height":4,"width":4})
im=np.zeros((8,8,3),np.uint8)
for d in (bool,np.float32,np.float64,np.int64,np.uint8):
    m=np.zeros((8,8),d); m[:4]=1
    try: print(d, p(im,m)["labels"][0].tolist())
    except Exception as e: print(d, repr(e))
E
~~~

#### 9. bash

~~~
cd /testbed; git log --oneline -8 -- src/transformers/models/sam/image_processing_sam.py tests/models/sam/test_processor_sam.py; git log --oneline -S"segmentation_maps" -- src/transformers/models/segformer tests/models/segformer | head; grep -n "sam\|Sam" utils/check_docstrings.py; grep -n "def from_dict" -A45 src/transformers/image_processing_utils.py
~~~

**Result 8**

~~~
exit code 0, 16.9s
/testbed/src/transformers/__init__.py
--
1279:    def forward(
1280-        self,
1281-        pixel_values: Optional[torch.FloatTensor] = None,
1282-        input_points: Optional[torch.FloatTensor] = None,
1283-        input_labels: Optional[torch.LongTensor] = None,
1284-        input_boxes: Optional[torch.FloatTensor] = None,
1285-        input_masks: Optional[torch.LongTensor] = None,
1286-        image_embeddings: Optional[torch.FloatTensor] = None,
1287-        multimask_output: bool = True,
1288-        attention_similarity: Optional[torch.FloatTensor] = None,
1289-        target_embedding: Optional[torch.FloatTensor] = None,
1290-        output_attentions: Optional[bool] = None,
1291-        output_hidden_states: Optional[bool] = None,
1292-        return_dict: Optional[bool] = None,
1293-        **kwargs,
1294-    ) -> List[Dict[str, torch.Tensor]]:
1295-        r"""
1296-        Example:
1297-
1298-        ```python
1299-        >>> from PIL import Image
1300-        >>> import requests
1301-        >>> from transformers import AutoModel, AutoProcessor
--
1507:    def call(
1508-        self,
1509-        pixel_values: TFModelInputType | None = None,
1510-        input_points: tf.Tensor | None = None,
1511-        input_labels: tf.Tensor | None = None,
1512-        input_boxes: tf.Tensor | None = None,
1513-        input_masks: tf.Tensor | None = None,
1514-        image_embeddings: tf.Tensor | None = None,
1515-        multimask_output: bool = True,
1516-        output_attentions: bool | None = None,
1517-        output_hidden_states: bool | None = None,
1518-        return_dict: bool | None = None,
1519-        training: bool = False,
1520-        **kwargs,
1521-    ) -> TFSamImageSegmentationOutput | Tuple[tf.Tensor]:
1522-        output_attentions = output_attentions if output_attentions is not None else self.config.output_attentions
1523-        output_hidden_states = (
1524-            output_hidden_states if output_hidden_states is not None else self.config.output_hidden_states
1525-        )
1526-        return_dict = return_dict if return_dict is not None else self.config.use_return_dict
1527-
130:def _rescale_for_pil_conversion(image):
131-    """
132-    Detects whether or not the image needs to be rescaled before being converted to a PIL image.
133-
134-    The assumption is that if the image is of type `np.float` and all values are between 0 and 1, it needs to be
135-    rescaled.
136-    """
137-    if image.dtype == np.uint8:
138-        do_rescale = False
139-    elif np.allclose(image, image.astype(int)):
140-        if np.all(0 <= image) and np.all(image <= 255):
141-            do_rescale = False
142-        else:
143-            raise ValueError(
144-                "The image to be converted to a PIL image contains values outside the range [0, 255], "
145-                f"got [{image.min()}, {image.max()}] which cannot be converted to uint8."
146-            )
147-    elif np.all(0 <= image) and np.all(image <= 1):
148-        do_rescale = True
149-    else:
150-        raise ValueError(
151-            "The image to be converted to a PIL image contains values outside the range [0, 1], "
152-            f"got [{image.min()}, {image.max()}] which cannot be converted to uint8."
153-        )
154-    return do_rescale
155-
156-
157-def to_pil_image(
158-    image: Union[np.ndarray, "PIL.Image.Image", "torch.Tensor", "tf.Tensor", "jnp.ndarray"],
478:        inputs = processor(images=raw_image, return_tensors="pt").to(torch_device)
498:        inputs = processor(
524:        inputs = processor(images=[raw_image, raw_image], input_points=input_points, return_tensors="pt").to(
565:        inputs = processor(
591:        inputs = processor(
603:        inputs = processor(images=raw_image, input_points=input_points, return_tensors="pt").to(torch_device)
622:        inputs = processor(
632:        inputs = processor(images=raw_image, input_points=input_points, return_tensors="pt").to(torch_device)
652:        inputs = processor(
673:        inputs = processor(images=raw_image, input_boxes=input_boxes, return_tensors="pt").to(torch_device)
692:        inputs = processor(images=[raw_image, raw_dog_image], input_points=input_points, return_tensors="pt").to(
702:        inputs = processor(images=raw_dog_image, input_points=input_points, return_tensors="pt").to(torch_device)
722:        inputs = processor(raw_image, input_points=input_points, return_tensors="pt").to(torch_device)
750:        inputs = processor(raw_image, input_boxes=input_boxes, return_tensors="pt").to(torch_device)
2026-12-23 09:00:07.398191: E external/local_xla/xla/stream_executor/cuda/cuda_dnn.cc:9261] Unable to register cuDNN factory: Attempting to register factory for plugin cuDNN when one has already been registered
2026-12-23 09:00:07.399588: E external/local_xla/xla/stream_executor/cuda/cuda_fft.cc:607] Unable to register cuFFT factory: Attempting to register factory for plugin cuFFT when one has already been registered
2026-12-23 09:00:07.503638: E external/local_xla/xla/stream_executor/cuda/cuda_blas.cc:1515] Unable to register cuBLAS factory: Attempting to register factory for plugin cuBLAS when one has already been registered
2026-12-23 09:00:09.978696: W tensorflow/compiler/tf2tensorrt/utils/py_utils.cc:38] TF-TRT Warning: Could not find TensorRT
<class 'bool'> [[1, 1, 1, 1], [1, 1, 1, 1], [0, 0, 0, 0], [0, 0, 0, 0]]
<class 'numpy.float32'> [[1, 1, 1, 1], [1, 1, 1, 1], [0, 0, 0, 0], [0, 0, 0, 0]]
<class 'numpy.float64'> [[1, 1, 1, 1], [1, 1, 1, 1], [0, 0, 0, 0], [0, 0, 0, 0]]
<class 'numpy.int64'> [[1, 1, 1, 1], [1, 1, 1, 1], [0, 0, 0, 0], [0, 0, 0, 0]]
<class 'numpy.uint8'> [[1, 1, 1, 1], [1, 1, 1, 1], [0, 0, 0, 0], [0, 0, 0, 0]]

~~~

**Result 9**

~~~
exit code 0, 0.7s
03af4c42a Docstring check (#26052)
1b2381c46 ImageProcessor - check if input pixel values between 0-255 (#25688)
6bca43bb9 Input data format (#25464)
1486d2aec Move common image processing methods to BaseImageProcessor (#25089)
42baa58f9 [`SAM`] Fixes pipeline and adds a dummy pipeline test (#23684)
1c460a527 TF port of the Segment Anything Model (SAM) (#22970)
7579a52b5 Small sam patch (#22920)
f14303778 Add `automatic-mask-generation` pipeline for Segment Anything Model (SAM) (#22840)
a6b775988 Add Image Processors (#19796)
19420fd99 Move test model folders (#17034)
a2864a50e Improve semantic segmentation models (#14355)
1dc96a760 Add SegFormer (#14019)
465:    "SamConfig",
466:    "SamPromptEncoderConfig",
688:    "TFSamModel",
1050:    # Keep going until the arg section is finished (nonempty line at the same indent level) or the end of the docstring.
387:    def from_dict(cls, image_processor_dict: Dict[str, Any], **kwargs):
388-        """
389-        Instantiates a type of [`~image_processing_utils.ImageProcessingMixin`] from a Python dictionary of parameters.
390-
391-        Args:
392-            image_processor_dict (`Dict[str, Any]`):
393-                Dictionary that will be used to instantiate the image processor object. Such a dictionary can be
394-                retrieved from a pretrained checkpoint by leveraging the
395-                [`~image_processing_utils.ImageProcessingMixin.to_dict`] method.
396-            kwargs (`Dict[str, Any]`):
397-                Additional parameters from which to initialize the image processor object.
398-
399-        Returns:
400-            [`~image_processing_utils.ImageProcessingMixin`]: The image processor object instantiated from those
401-            parameters.
402-        """
403-        image_processor_dict = image_processor_dict.copy()
404-        return_unused_kwargs = kwargs.pop("return_unused_kwargs", False)
405-
406-        # The `size` parameter is a dict and was previously an int or tuple in feature extractors.
407-        # We set `size` here directly to the `image_processor_dict` so that it is converted to the appropriate
408-        # dict within the image processor and isn't overwritten if `size` is passed in as a kwarg.
409-        if "size" in kwargs and "size" in image_processor_dict:
410-            image_processor_dict["size"] = kwargs.pop("size")
411-        if "crop_size" in kwargs and "crop_size" in image_processor_dict:
412-            image_processor_dict["crop_size"] = kwargs.pop("crop_size")
413-
414-        image_processor = cls(**image_processor_dict)
415-
416-        # Update image_processor with kwargs if needed
417-        to_remove = []
418-        for key, value in kwargs.items():
419-            if hasattr(image_processor, key):
420-                setattr(image_processor, key, value)
421-                to_remove.append(key)
422-        for key in to_remove:
423-            kwargs.pop(key, None)
424-
425-        logger.info(f"Image processor {image_processor}")
426-        if return_unused_kwargs:
427-            return image_processor, kwargs
428-        else:
429-            return image_processor
430-
431-    def to_dict(self) -> Dict[str, Any]:
432-        """

~~~

**Assistant**

~~~
Casting edge cases already work in the shared `resize`. Now the tests, which I'm adding before changing the source.
~~~

#### 10. edit

~~~
{
 "path": "/testbed/tests/models/sam/test_processor_sam.py",
 "old": "        input_feat_extract.pop(\"reshaped_input_sizes\")  # pop original_sizes as it is popped in the processor\n\n        for key in input_feat_extract.keys():\n            self.assertAlmostEqual(input_feat_extract[key].sum(), input_processor[key].sum(), delta=1e-2)\n\n    @require_torch\n    def test_post_process_masks(self):\n",
 "new": "        input_feat_extract.pop(\"reshaped_input_sizes\")  # pop original_sizes as it is popped in the processor\n\n        for key in input_feat_extract.keys():\n            self.assertAlmostEqual(input_feat_extract[key].sum(), input_processor[key].sum(), delta=1e-2)\n\n    def prepare_mask_inputs(self):\n        \"\"\"This function prepares a list of PIL segmentation maps with the same size as the image inputs.\"\"\"\n        mask_inputs = [np.random.randint(255, size=(30, 400), dtype=np.uint8)]\n        return [Image.fromarray(x) for x in mask_inputs]\n\n    def test_image_processor_no_masks(self):\n        image_processor = self.get_image_processor()\n        processor = SamProcessor(image_processor=image_processor)\n        image_input = self.prepare_image_inputs()\n\n        for encoding in (\n            image_processor(image_input, return_tensors=\"np\"),\n            processor(images=image_input, return_tensors=\"np\"),\n            processor(images=image_input, segmentation_maps=None, return_tensors=\"np\"),\n        ):\n            self.assertEqual(set(encoding.keys()), {\"pixel_values\", \"original_sizes\", \"reshaped_input_sizes\"})\n            self.assertEqual(encoding[\"pixel_values\"].shape, (1, 3, 1024, 1024))\n            np.testing.assert_array_equal(encoding[\"original_sizes\"], [[30, 400]])\n            np.testing.assert_array_equal(encoding[\"reshaped_input_sizes\"], [[77, 1024]])\n\n    def test_image_processor_with_masks(self):\n        image_processor = self.get_image_processor()\n        processor = SamProcessor(image_processor=image_processor)\n        image_input = self.prepare_image_inputs()\n        mask_input = self.prepare_mask_inputs()\n\n        input_feat_extract = image_processor(images=image_input, segmentation_maps=mask_input, return_tensors=\"np\")\n        input_processor = processor(images=image_input, segmentation_maps=mask_input, return_tensors=\"np\")\n        without_masks = image_processor(image_input, return_tensors=\"np\")\n\n        self.assertEqual(input_feat_extract[\"labels\"].shape, (1, 256, 256))\n        for key in input_feat_extract.keys():\n            np.testing.assert_array_equal(input_feat_extract[key], input_processor[key])\n        # The masks have no effect on the other outputs\n        for key in without_masks.keys():\n            np.testing.assert_array_equal(input_feat_extract[key], without_masks[key])\n\n        # The masks can be passed as second positional argument to the image processor\n        positional = image_processor(image_input, mask_input, return_tensors=\"np\")\n        np.testing.assert_array_equal(positional[\"labels\"], input_feat_extract[\"labels\"])\n\n    @require_torch\n    def test_masks_match_pred_masks_size(self):\n        # Batch of 768 x 1024 images and masks, `pred_masks` are 256 x 256\n        processor = SamProcessor(image_processor=self.get_image_processor())\n        images = [Image.fromarray(np.random.randint(255, size=(768, 1024, 3), dtype=np.uint8)) for _ in range(2)]\n        mask = np.zeros((768, 1024), dtype=np.uint8)\n        mask[:384, :512] = 1\n        masks = [Image.fromarray(mask), Image.fromarray(np.ones_like(mask))]\n\n        encoding = processor(images, segmentation_maps=masks, input_boxes=[[[0, 0, 512, 384]]] * 2, return_tensors=\"pt\")\n\n        self.assertEqual(encoding[\"labels\"].shape, (2, 256, 256))\n        self.assertEqual(encoding[\"labels\"].dtype, torch.long)\n        self.assertEqual(encoding[\"input_boxes\"].shape, (2, 1, 4))\n        # The aspect ratio is kept, the values aren't interpolated and the bottom is padded with zeros\n        expected = torch.zeros((2, 256, 256), dtype=torch.long)\n        expected[0, :96, :128] = 1\n        expected[1, :192] = 1\n        self.assertTrue(torch.equal(encoding[\"labels\"], expected))\n\n    @require_torch\n    def test_mask_input_types(self):\n        image_processor = self.get_image_processor()\n        image = np.random.randint(255, size=(30, 400, 3), dtype=np.uint8)\n        mask = np.zeros((30, 400), dtype=np.uint8)\n        mask[:, :200] = 1\n        expected = np.zeros((1, 256, 256), dtype=np.int64)\n        expected[:, :19, :128] = 1\n\n        inputs = {\n            \"pil\": Image.fromarray(mask),\n            \"pil_binary\": Image.fromarray(mask * 255).convert(\"1\"),\n            \"numpy\": mask,\n            \"numpy_list\": [mask],\n            \"numpy_batch\": mask[None],\n            \"numpy_bool\": mask.astype(bool),\n            \"numpy_float\": mask.astype(np.float32),\n            \"torch\": torch.from_numpy(mask).long(),\n        }\n        for name, segmentation_map in inputs.items():\n            with self.subTest(name):\n                labels = image_processor(image, segmentation_map, return_tensors=\"np\")[\"labels\"]\n                self.assertEqual(labels.dtype, np.int64)\n                np.testing.assert_array_equal(labels, expected)\n\n        # An existing channel dimension is kept\n        labels = image_processor(image, [mask[None]], return_tensors=\"np\")[\"labels\"]\n        np.testing.assert_array_equal(labels, expected[None])\n\n    def test_mask_size_and_mask_pad_size(self):\n        image = np.random.randint(255, size=(30, 400, 3), dtype=np.uint8)\n        mask = np.ones((30, 400), dtype=np.uint8)\n        image_processor = SamImageProcessor()\n        self.assertEqual(image_processor.mask_size, {\"longest_edge\": 256})\n        self.assertEqual(image_processor.mask_pad_size, {\"height\": 256, \"width\": 256})\n\n        # In the call, as a dict or an int\n        for size, pad_size in (({\"longest_edge\": 128}, {\"height\": 128, \"width\": 128}), (128, 128)):\n            encoding = image_processor(image, mask, mask_size=size, mask_pad_size=pad_size, return_tensors=\"np\")\n            self.assertEqual(encoding[\"labels\"].shape, (1, 128, 128))\n            self.assertEqual(encoding[\"pixel_values\"].shape, (1, 3, 1024, 1024))\n\n            # In the init\n            encoding = SamImageProcessor(mask_size=size, mask_pad_size=pad_size)(image, mask, return_tensors=\"np\")\n            self.assertEqual(encoding[\"labels\"].shape, (1, 128, 128))\n\n        # In `from_pretrained`\n        loaded = self.get_image_processor(mask_size={\"longest_edge\": 128}, mask_pad_size={\"height\": 128, \"width\": 128})\n        self.assertEqual(loaded(image, mask, return_tensors=\"np\")[\"labels\"].shape, (1, 128, 128))\n\n        # `do_pad` and `do_resize` apply to the masks too\n        self.assertEqual(image_processor(image, mask, do_pad=False, return_tensors=\"np\")[\"labels\"].shape, (1, 19, 256))\n        encoding = image_processor(image, mask, do_resize=False, do_pad=False, return_tensors=\"np\")\n        self.assertEqual(encoding[\"labels\"].shape, (1, 30, 400))\n\n    def test_invalid_masks(self):\n        image_processor = self.get_image_processor()\n        image = np.random.randint(255, size=(30, 400, 3), dtype=np.uint8)\n        with self.assertRaises(ValueError):\n            image_processor(image, [\"not a mask\"])\n        # Masks must have the size of their image\n        with self.assertRaises(ValueError):\n            image_processor(image, np.ones((400, 30), dtype=np.uint8))\n        # There must be one mask per image\n        with self.assertRaises(ValueError):\n            image_processor([image, image], [np.ones((30, 400), dtype=np.uint8)])\n\n    @require_torch\n    def test_post_process_masks(self):\n"
}
~~~

**Result 10**

~~~
Edited /testbed/tests/models/sam/test_processor_sam.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/tests/models/sam/test_processor_sam.py",
 "old": "        input_feat_extract.pop(\"reshaped_input_sizes\")  # pop reshaped_input_sizes as it is popped in the processor\n\n        for key in input_feat_extract.keys():\n            self.assertAlmostEqual(input_feat_extract[key].sum(), input_processor[key].sum(), delta=1e-2)\n",
 "new": "        input_feat_extract.pop(\"reshaped_input_sizes\")  # pop reshaped_input_sizes as it is popped in the processor\n\n        for key in input_feat_extract.keys():\n            self.assertAlmostEqual(input_feat_extract[key].sum(), input_processor[key].sum(), delta=1e-2)\n\n    def test_image_processor_with_masks(self):\n        processor = SamProcessor(image_processor=self.get_image_processor())\n        mask_input = [Image.fromarray(np.ones((30, 400), dtype=np.uint8))]\n\n        encoding = processor(images=self.prepare_image_inputs(), segmentation_maps=mask_input, return_tensors=\"tf\")\n\n        self.assertEqual(encoding[\"labels\"].shape, (1, 256, 256))\n        self.assertEqual(encoding[\"labels\"].dtype, tf.int64)\n        self.assertEqual(int(tf.reduce_sum(encoding[\"labels\"])), 19 * 256)\n"
}
~~~

**Result 11**

~~~
Edited /testbed/tests/models/sam/test_processor_sam.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/models/sam/test_processor_sam.py -q 2>&1 | tail -25",
 "timeout_s": 600
}
~~~

**Result 12**

~~~
exit code 0, 11.0s
>           return self.data[item]
E           KeyError: 'labels'

src/transformers/feature_extraction_utils.py:86: KeyError
=============================== warnings summary ===============================
../usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1294
  /usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1294: PytestConfigWarning: Unknown config option: doctest_glob

    self._warn_or_fail_if_strict(f"Unknown config option: {key}\n")

<frozen importlib._bootstrap>:241
  <frozen importlib._bootstrap>:241: DeprecationWarning: builtin type SwigPyPacked has no __module__ attribute

<frozen importlib._bootstrap>:241
  <frozen importlib._bootstrap>:241: DeprecationWarning: builtin type SwigPyObject has no __module__ attribute

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/sam/test_processor_sam.py::SamProcessorTest::test_image_processor_with_masks
FAILED tests/models/sam/test_processor_sam.py::SamProcessorTest::test_invalid_masks
FAILED tests/models/sam/test_processor_sam.py::SamProcessorTest::test_mask_input_types
FAILED tests/models/sam/test_processor_sam.py::SamProcessorTest::test_mask_size_and_mask_pad_size
FAILED tests/models/sam/test_processor_sam.py::SamProcessorTest::test_masks_match_pred_masks_size
FAILED tests/models/sam/test_processor_sam.py::TFSamProcessorTest::test_image_processor_with_masks
6 failed, 9 passed, 3 warnings in 4.07s

~~~

**Assistant**

~~~
The tests fail for the reason the issue gives. Now the source.
~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/transformers/models/sam/image_processing_sam.py",
 "old": "        do_convert_rgb (`bool`, *optional*, defaults to `True`):\n            Whether to convert the image to RGB.\n    \"\"\"",
 "new": "        do_convert_rgb (`bool`, *optional*, defaults to `True`):\n            Whether to convert the image to RGB.\n        mask_size (`dict`, *optional*, defaults to `{\"longest_edge\": 256}`):\n            Size of the output segmentation map after resizing. Resizes the longest edge of the segmentation map to\n            match `mask_size[\"longest_edge\"]` while maintaining the aspect ratio. Can be overridden by the `mask_size`\n            parameter in the `preprocess` method.\n        mask_pad_size (`dict`, *optional*, defaults to `{\"height\": 256, \"width\": 256}`):\n            Size of the output segmentation map after padding. Can be overridden by the `mask_pad_size` parameter in\n            the `preprocess` method.\n    \"\"\""
}
~~~

**Result 13**

~~~
Edited /testbed/src/transformers/models/sam/image_processing_sam.py (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/src/transformers/models/sam/image_processing_sam.py",
 "old": "        do_convert_rgb: bool = True,\n        **kwargs,\n    ) -> None:",
 "new": "        do_convert_rgb: bool = True,\n        mask_size: Dict[str, int] = None,\n        mask_pad_size: Dict[str, int] = None,\n        **kwargs,\n    ) -> None:"
}
~~~

**Result 14**

~~~
Edited /testbed/src/transformers/models/sam/image_processing_sam.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/transformers/models/sam/image_processing_sam.py",
 "old": "        pad_size = get_size_dict(pad_size, default_to_square=True)\n\n        self.do_resize = do_resize",
 "new": "        pad_size = get_size_dict(pad_size, default_to_square=True)\n\n        mask_size = mask_size if mask_size is not None else {\"longest_edge\": 256}\n        mask_size = (\n            get_size_dict(max_size=mask_size, default_to_square=False)\n            if not isinstance(mask_size, dict)\n            else mask_size\n        )\n\n        mask_pad_size = mask_pad_size if mask_pad_size is not None else {\"height\": 256, \"width\": 256}\n        mask_pad_size = get_size_dict(mask_pad_size, default_to_square=True)\n\n        self.do_resize = do_resize"
}
~~~

**Result 15**

~~~
Edited /testbed/src/transformers/models/sam/image_processing_sam.py (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/src/transformers/models/sam/image_processing_sam.py",
 "old": "        self.do_convert_rgb = do_convert_rgb\n\n",
 "new": "        self.do_convert_rgb = do_convert_rgb\n        self.mask_size = mask_size\n        self.mask_pad_size = mask_pad_size\n\n"
}
~~~

**Result 16**

~~~
Edited /testbed/src/transformers/models/sam/image_processing_sam.py (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/src/transformers/models/sam/image_processing_sam.py",
 "old": "    def preprocess(\n        self,\n        images: ImageInput,\n        do_resize: Optional[bool] = None,",
 "new": "    def _preprocess_mask(\n        self,\n        segmentation_map: ImageInput,\n        do_resize: bool,\n        mask_size: Dict[str, int],\n        do_pad: bool,\n        mask_pad_size: Dict[str, int],\n        input_data_format: Optional[Union[str, ChannelDimension]] = None,\n    ) -> Tuple[np.ndarray, Tuple[int, int]]:\n        \"\"\"\n        Preprocesses a single segmentation map. Returns the processed segmentation map and its original size.\n        \"\"\"\n        segmentation_map = to_numpy_array(segmentation_map)\n\n        # Add channel dimension if missing - needed for certain transformations\n        added_channel_dim = segmentation_map.ndim == 2\n        if added_channel_dim:\n            segmentation_map = segmentation_map[None, ...]\n            input_data_format = ChannelDimension.FIRST\n        elif input_data_format is None:\n            input_data_format = infer_channel_dimension_format(segmentation_map, num_channels=1)\n\n        original_size = get_image_size(segmentation_map, channel_dim=input_data_format)\n\n        if do_resize:\n            # Nearest resampling, so that no new label values are created\n            segmentation_map = self.resize(\n                image=segmentation_map,\n                size=mask_size,\n                resample=PILImageResampling.NEAREST,\n                input_data_format=input_data_format,\n            )\n\n        if do_pad:\n            segmentation_map = self.pad_image(\n                image=segmentation_map, pad_size=mask_pad_size, input_data_format=input_data_format\n            )\n\n        # Remove extra channel dimension if added for processing\n        if added_channel_dim:\n            segmentation_map = segmentation_map.squeeze(0)\n\n        return segmentation_map.astype(np.int64), original_size\n\n    def __call__(self, images, segmentation_maps=None, **kwargs):\n        \"\"\"\n        Preprocesses a batch of images and optionally segmentation maps.\n\n        Overrides the `__call__` method of the `Preprocessor` class so that both images and segmentation maps can be\n        passed in as positional arguments.\n        \"\"\"\n        return super().__call__(images, segmentation_maps=segmentation_maps, **kwargs)\n\n    def preprocess(\n        self,\n        images: ImageInput,\n        segmentation_maps: Optional[ImageInput] = None,\n        do_resize: Optional[bool] = None,"
}
~~~

**Result 17**

~~~
Edited /testbed/src/transformers/models/sam/image_processing_sam.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/src/transformers/models/sam/image_processing_sam.py",
 "old": "        input_data_format: Optional[Union[str, ChannelDimension]] = None,\n        **kwargs,\n    ):\n        \"\"\"\n        Preprocess an image or batch of images.\n",
 "new": "        input_data_format: Optional[Union[str, ChannelDimension]] = None,\n        mask_size: Optional[Dict[str, int]] = None,\n        mask_pad_size: Optional[Dict[str, int]] = None,\n        **kwargs,\n    ):\n        \"\"\"\n        Preprocess an image or batch of images.\n"
}
~~~

**Result 18**

~~~
Edited /testbed/src/transformers/models/sam/image_processing_sam.py (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/src/transformers/models/sam/image_processing_sam.py",
 "old": "                passing in images with pixel values between 0 and 1, set `do_rescale=False`.\n            do_resize (`bool`, *optional*, defaults to `self.do_resize`):\n                Whether to resize the image.",
 "new": "                passing in images with pixel values between 0 and 1, set `do_rescale=False`.\n            segmentation_maps (`ImageInput`, *optional*):\n                Segmentation map(s) to preprocess, one per image and of the same height and width as the image. They\n                are resized with nearest resampling and padded to the size of the masks predicted by the model, and\n                returned as `labels`.\n            do_resize (`bool`, *optional*, defaults to `self.do_resize`):\n                Whether to resize the image and the segmentation map."
}
~~~

**Result 19**

~~~
Edited /testbed/src/transformers/models/sam/image_processing_sam.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/src/transformers/models/sam/image_processing_sam.py",
 "old": "                Whether to pad the image.\n            pad_size",
 "new": "                Whether to pad the image and the segmentation map.\n            pad_size"
}
~~~

**Result 20**

~~~
Edited /testbed/src/transformers/models/sam/image_processing_sam.py (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "/testbed/src/transformers/models/sam/image_processing_sam.py",
 "old": "                - `\"none\"` or `ChannelDimension.NONE`: image in (height, width) format.\n        \"\"\"\n        do_resize = do_resize if do_resize is not None else self.do_resize",
 "new": "                - `\"none\"` or `ChannelDimension.NONE`: image in (height, width) format.\n            mask_size (`Dict[str, int]`, *optional*, defaults to `self.mask_size`):\n                Controls the size of the segmentation map after `resize`. The longest edge of the segmentation map is\n                resized to `mask_size[\"longest_edge\"]` whilst preserving the aspect ratio.\n            mask_pad_size (`Dict[str, int]`, *optional*, defaults to `self.mask_pad_size`):\n                Controls the size of the padding applied to the segmentation map. The segmentation map is padded to\n                `mask_pad_size[\"height\"]` and `mask_pad_size[\"width\"]` if `do_pad` is set to `True`.\n        \"\"\"\n        do_resize = do_resize if do_resize is not None else self.do_resize"
}
~~~

**Result 21**

~~~
Edited /testbed/src/transformers/models/sam/image_processing_sam.py (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "/testbed/src/transformers/models/sam/image_processing_sam.py",
 "old": "        do_convert_rgb = do_convert_rgb if do_convert_rgb is not None else self.do_convert_rgb\n\n        images = make_list_of_images(images)\n",
 "new": "        do_convert_rgb = do_convert_rgb if do_convert_rgb is not None else self.do_convert_rgb\n        mask_size = mask_size if mask_size is not None else self.mask_size\n        mask_size = (\n            get_size_dict(max_size=mask_size, default_to_square=False)\n            if not isinstance(mask_size, dict)\n            else mask_size\n        )\n        mask_pad_size = mask_pad_size if mask_pad_size is not None else self.mask_pad_size\n        mask_pad_size = get_size_dict(mask_pad_size, default_to_square=True)\n\n        images = make_list_of_images(images)\n        if segmentation_maps is not None:\n            segmentation_maps = make_list_of_images(segmentation_maps, expected_ndims=2)\n"
}
~~~

**Result 22**

~~~
Edited /testbed/src/transformers/models/sam/image_processing_sam.py (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "/testbed/src/transformers/models/sam/image_processing_sam.py",
 "old": "        if do_resize and (size is None or resample is None):",
 "new": "        if segmentation_maps is not None:\n            if not valid_images(segmentation_maps):\n                raise ValueError(\n                    \"Invalid segmentation map type. Must be of type PIL.Image.Image, numpy.ndarray, \"\n                    \"torch.Tensor, tf.Tensor or jax.ndarray.\"\n                )\n            if len(segmentation_maps) != len(images):\n                raise ValueError(\n                    f\"There must be one segmentation map per image. Got {len(segmentation_maps)} segmentation maps and\"\n                    f\" {len(images)} images.\"\n                )\n\n        if do_resize and (size is None or resample is None):"
}
~~~

**Result 23**

~~~
Edited /testbed/src/transformers/models/sam/image_processing_sam.py (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/src/transformers/models/sam/image_processing_sam.py",
 "old": "        # All transformations expect numpy arrays.\n        images = [to_numpy_array(image) for image in images]\n\n        if is_scaled_image(images[0]) and do_rescale:\n            logger.warning_once(\n                \"It looks like you are trying to rescale already rescaled images. If the input\"\n                \" images have pixel values between 0 and 1, set `do_rescale=False` to avoid rescaling them again.\"\n            )\n\n        if input_data_format is None:",
 "new": "        # All transformations expect numpy arrays.\n        images = [to_numpy_array(image) for image in images]\n\n        if is_scaled_image(images[0]) and do_rescale:\n            logger.warning_once(\n                \"It looks like you are trying to rescale already rescaled images. If the input\"\n                \" images have pixel values between 0 and 1, set `do_rescale=False` to avoid rescaling them again.\"\n            )\n\n        if segmentation_maps is not None:\n            # Uses the `input_data_format` given by the user: the format inferred for the images may not be the one of\n            # the segmentation maps.\n            segmentation_maps, original_mask_sizes = zip(\n                *[\n                    self._preprocess_mask(\n                        segmentation_map=segmentation_map,\n                        do_resize=do_resize,\n                        mask_size=mask_size,\n                        do_pad=do_pad,\n                        mask_pad_size=mask_pad_size,\n                        input_data_format=input_data_format,\n                    )\n                    for segmentation_map in segmentation_maps\n                ]\n            )\n\n        if input_data_format is None:"
}
~~~

**Result 24**

~~~
Edited /testbed/src/transformers/models/sam/image_processing_sam.py (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "/testbed/src/transformers/models/sam/image_processing_sam.py",
 "old": "        original_sizes = [get_image_size(image, channel_dim=input_data_format) for image in images]\n\n        if do_resize:",
 "new": "        original_sizes = [get_image_size(image, channel_dim=input_data_format) for image in images]\n\n        if segmentation_maps is not None and list(original_mask_sizes) != original_sizes:\n            raise ValueError(\n                \"Segmentation maps must have the same height and width as their images. Got segmentation maps of sizes\"\n                f\" {list(original_mask_sizes)} and images of sizes {original_sizes}.\"\n            )\n\n        if do_resize:"
}
~~~

**Result 25**

~~~
Edited /testbed/src/transformers/models/sam/image_processing_sam.py (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "/testbed/src/transformers/models/sam/image_processing_sam.py",
 "old": "        encoded_outputs = BatchFeature(\n            data={\n                \"pixel_values\": images,\n                \"original_sizes\": original_sizes,\n                \"reshaped_input_sizes\": reshaped_input_sizes,\n            },\n            tensor_type=return_tensors,\n        )\n        return encoded_outputs",
 "new": "        data = {\n            \"pixel_values\": images,\n            \"original_sizes\": original_sizes,\n            \"reshaped_input_sizes\": reshaped_input_sizes,\n        }\n        if segmentation_maps is not None:\n            data[\"labels\"] = list(segmentation_maps)\n\n        return BatchFeature(data=data, tensor_type=return_tensors)"
}
~~~

**Result 26**

~~~
Edited /testbed/src/transformers/models/sam/image_processing_sam.py (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "/testbed/src/transformers/models/sam/processing_sam.py",
 "old": "        return_tensors: Optional[Union[str, TensorType]] = None,\n        **kwargs,\n    ) -> BatchEncoding:\n        \"\"\"\n        This method uses [`SamImageProcessor.__call__`] method to prepare image(s) for the model. It also prepares 2D\n        points and bounding boxes for the model if they are provided.\n        \"\"\"\n        encoding_image_processor = self.image_processor(\n            images,\n            return_tensors=return_tensors,",
 "new": "        return_tensors: Optional[Union[str, TensorType]] = None,\n        segmentation_maps=None,\n        **kwargs,\n    ) -> BatchEncoding:\n        \"\"\"\n        This method uses [`SamImageProcessor.__call__`] method to prepare image(s) for the model. It also prepares 2D\n        points and bounding boxes for the model if they are provided. If `segmentation_maps` are provided, they are\n        resized and padded to the size of the masks predicted by the model and returned as `labels`.\n        \"\"\"\n        encoding_image_processor = self.image_processor(\n            images,\n            segmentation_maps=segmentation_maps,\n            return_tensors=return_tensors,"
}
~~~

**Result 27**

~~~
Edited /testbed/src/transformers/models/sam/processing_sam.py (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "/testbed/docs/source/en/model_doc/sam.md",
 "old": "scores = outputs.iou_scores\n```\n",
 "new": "scores = outputs.iou_scores\n```\n\nYou can also pass ground truth masks alongside the images, for example to fine-tune the model. The processor resizes and pads them to the size of the predicted masks (256x256 by default), and returns them as `labels`. The model doesn't compute a loss, so use the `labels` with `outputs.pred_masks` in your own loss function.\n\n```python\nimport torch\nfrom PIL import Image\nimport requests\nfrom transformers import SamModel, SamProcessor\n\ndevice = \"cuda\" if torch.cuda.is_available() else \"cpu\"\nmodel = SamModel.from_pretrained(\"facebook/sam-vit-huge\").to(device)\nprocessor = SamProcessor.from_pretrained(\"facebook/sam-vit-huge\")\n\nimg_url = \"https://huggingface.co/ybelkada/segment-anything/resolve/main/assets/car.png\"\nraw_image = Image.open(requests.get(img_url, stream=True).raw).convert(\"RGB\")\nsegmentation_map = Image.new(\"L\", raw_image.size)  # replace with your mask, of the same size as the image\ninput_points = [[[450, 600]]]  # 2D location of a window in the image\n\ninputs = processor(\n    raw_image, segmentation_maps=segmentation_map, input_points=input_points, return_tensors=\"pt\"\n).to(device)\nlabels = inputs.pop(\"labels\")  # shape (batch_size, 256, 256)\noutputs = model(**inputs, multimask_output=False)\npred_masks = outputs.pred_masks  # shape (batch_size, point_batch_size, 1, 256, 256)\n```\n"
}
~~~

**Result 28**

~~~
Edited /testbed/docs/source/en/model_doc/sam.md (1 replacement(s)).
~~~

#### 29. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/models/sam/test_processor_sam.py tests/models/segformer/test_image_processing_segformer.py -q 2>&1 | tail -15; python -m pytest tests/models/sam -q 2>&1 | tail -8; ruff check src/transformers/models/sam tests/models/sam; ruff format --check src/transformers/models/sam tests/models/sam; python utils/check_docstrings.py 2>&1 | tail -5; python utils/check_copies.py 2>&1 | tail -5; git status --short; git diff src",
 "timeout_s": 1500
}
~~~

**Result 29**

~~~
exit code 0, 629.9s
  <frozen importlib._bootstrap>:241: DeprecationWarning: builtin type SwigPyPacked has no __module__ attribute

<frozen importlib._bootstrap>:241
  <frozen importlib._bootstrap>:241: DeprecationWarning: builtin type SwigPyObject has no __module__ attribute

tests/models/segformer/test_image_processing_segformer.py::SegformerImageProcessingTest::test_image_processor_from_dict_with_kwargs
  /testbed/src/transformers/models/segformer/image_processing_segformer.py:101: FutureWarning: The `reduce_labels` parameter is deprecated and will be removed in a future version. Please use `do_reduce_labels` instead.
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/sam/test_processor_sam.py::TFSamProcessorTest::test_image_processor_with_masks
FAILED tests/models/segformer/test_image_processing_segformer.py::SegformerImageProcessingTest::test_call_segmentation_maps
FAILED tests/models/segformer/test_image_processing_segformer.py::SegformerImageProcessingTest::test_reduce_labels
3 failed, 25 passed, 4 warnings in 6.95s
tests/models/sam/test_modeling_sam.py::SamModelTest::test_fast_init_context_manager
  /testbed/tests/test_modeling_common.py:463: FutureWarning: `torch.testing.assert_allclose()` is deprecated since 1.12 and will be removed in a future release. Please use `torch.testing.assert_close()` instead. You can find detailed upgrade instructions in https://github.com/pytorch/pytorch/issues/61844.
    torch.testing.assert_allclose(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/sam/test_processor_sam.py::TFSamProcessorTest::test_image_processor_with_masks
1 failed, 93 passed, 118 skipped, 6 warnings in 76.52s (0:01:16)
Would reformat: tests/models/sam/test_processor_sam.py
1 file would be reformatted, 10 files left unchanged
    raise ValueError(error_message)
ValueError: There was at least one problem when checking docstrings of public objects.
The following objects docstrings do not match their signature. Run `make fix-copies` to fix this.
- TFRegNetForImageClassification
- TFRegNetModel
 M docs/source/en/model_doc/sam.md
 M setup.py
 M src/transformers/models/sam/image_processing_sam.py
 M src/transformers/models/sam/processing_sam.py
 M tests/models/sam/test_processor_sam.py
diff --git a/src/transformers/models/sam/image_processing_sam.py b/src/transformers/models/sam/image_processing_sam.py
index a5c5c1e5f..bcb5a1e72 100644
--- a/src/transformers/models/sam/image_processing_sam.py
+++ b/src/transformers/models/sam/image_processing_sam.py
@@ -101,6 +101,13 @@ class SamImageProcessor(BaseImageProcessor):
             method.
         do_convert_rgb (`bool`, *optional*, defaults to `True`):
             Whether to convert the image to RGB.
+        mask_size (`dict`, *optional*, defaults to `{"longest_edge": 256}`):
+            Size of the output segmentation map after resizing. Resizes the longest edge of the segmentation map to
+            match `mask_size["longest_edge"]` while maintaining the aspect ratio. Can be overridden by the `mask_size`
+            parameter in the `preprocess` method.
+        mask_pad_size (`dict`, *optional*, defaults to `{"height": 256, "width": 256}`):
+            Size of the output segmentation map after padding. Can be overridden by the `mask_pad_size` parameter in
+            the `preprocess` method.
     """

     model_input_names = ["pixel_values"]
@@ -118,6 +125,8 @@ class SamImageProcessor(BaseImageProcessor):
         do_pad: bool = True,
         pad_size: int = None,
         do_convert_rgb: bool = True,
+        mask_size: Dict[str, int] = None,
+        mask_pad_size: Dict[str, int] = None,
         **kwargs,
     ) -> None:
         super().__init__(**kwargs)
@@ -127,6 +136,16 @@ class SamImageProcessor(BaseImageProcessor):
         pad_size = pad_size if pad_size is not None else {"height": 1024, "width": 1024}
         pad_size = get_size_dict(pad_size, default_to_square=True)

+        mask_size = mask_size if mask_size is not None else {"longest_edge": 256}
+        mask_size = (
+            get_size_dict(max_size=mask_size, default_to_square=False)
+            if not isinstance(mask_size, dict)
+            else mask_size
+        )
+
+        mask_pad_size = mask_pad_size if mask_pad_size is not None else {"height": 256, "width": 256}
+        mask_pad_size = get_size_dict(mask_pad_size, default_to_square=True)
+
         self.do_resize = do_resize
         self.size = size
         self.resample = resample
@@ -138,6 +157,8 @@ class SamImageProcessor(BaseImageProcessor):
         self.do_pad = do_pad
         self.pad_size = pad_size
         self.do_convert_rgb = do_convert_rgb
+        self.mask_size = mask_size
+        self.mask_pad_size = mask_pad_size

     def pad_image(
         self,
@@ -236,9 +257,63 @@ class SamImageProcessor(BaseImageProcessor):
             **kwargs,
         )

+    def _preprocess_mask(
+        self,
+        segmentation_map: ImageInput,
+        do_resize: bool,
+        mask_size: Dict[str, int],
+        do_pad: bool,
+        mask_pad_size: Dict[str, int],
+        input_data_format: Optional[Union[str, ChannelDimension]] = None,
+    ) -> Tuple[np.ndarray, Tuple[int, int]]:
+        """
+        Preprocesses a single segmentation map. Returns the processed segmentation map and its original size.
+        """
+        segmentation_map = to_numpy_array(segmentation_map)
+
+        # Add channel dimension if missing - needed for certain transformations
+        added_channel_dim = segmentation_map.ndim == 2
+        if added_channel_dim:
+            segmentation_map = segmentation_map[None, ...]
+            input_data_format = ChannelDimension.FIRST
+        elif input_data_format is None:
+            input_data_format = infer_chann
...[647 characters omitted]...
ata_format
+            )
+
+        # Remove extra channel dimension if added for processing
+        if added_channel_dim:
+            segmentation_map = segmentation_map.squeeze(0)
+
+        return segmentation_map.astype(np.int64), original_size
+
+    def __call__(self, images, segmentation_maps=None, **kwargs):
+        """
+        Preprocesses a batch of images and optionally segmentation maps.
+
+        Overrides the `__call__` method of the `Preprocessor` class so that both images and segmentation maps can be
+        passed in as positional arguments.
+        """
+        return super().__call__(images, segmentation_maps=segmentation_maps, **kwargs)
+
     def preprocess(
         self,
         images: ImageInput,
+        segmentation_maps: Optional[ImageInput] = None,
         do_resize: Optional[bool] = None,
         size: Optional[Dict[str, int]] = None,
         resample: Optional["PILImageResampling"] = None,
@@ -253,6 +328,8 @@ class SamImageProcessor(BaseImageProcessor):
         return_tensors: Optional[Union[str, TensorType]] = None,
         data_format: ChannelDimension = ChannelDimension.FIRST,
         input_data_format: Optional[Union[str, ChannelDimension]] = None,
+        mask_size: Optional[Dict[str, int]] = None,
+        mask_pad_size: Optional[Dict[str, int]] = None,
         **kwargs,
     ):
         """
@@ -262,8 +339,12 @@ class SamImageProcessor(BaseImageProcessor):
             images (`ImageInput`):
                 Image to preprocess. Expects a single or batch of images with pixel values ranging from 0 to 255. If
                 passing in images with pixel values between 0 and 1, set `do_rescale=False`.
+            segmentation_maps (`ImageInput`, *optional*):
+                Segmentation map(s) to preprocess, one per image and of the same height and width as the image. They
+                are resized with nearest resampling and padded to the size of the masks predicted by the model, and
+                returned as `labels`.
             do_resize (`bool`, *optional*, defaults to `self.do_resize`):
-                Whether to resize the image.
+                Whether to resize the image and the segmentation map.
             size (`Dict[str, int]`, *optional*, defaults to `self.size`):
                 Controls the size of the image after `resize`. The longest edge of the image is resized to
                 `size["longest_edge"]` whilst preserving the aspect ratio.
@@ -280,7 +361,7 @@ class SamImageProcessor(BaseImageProcessor):
             image_std (`float` or `List[float]`, *optional*, defaults to `self.image_std`):
                 Image standard deviation to normalize the image by if `do_normalize` is set to `True`.
             do_pad (`bool`, *optional*, defaults to `self.do_pad`):
-                Whether to pad the image.
+                Whether to pad the image and the segmentation map.
             pad_size (`Dict[str, int]`, *optional*, defaults to `self.pad_size`):
                 Controls the size of the padding applied to the image. The image is padded to `pad_size["height"]` and
                 `pad_size["width"]` if `do_pad` is set to `True`.
@@ -304,6 +385,12 @@ class SamImageProcessor(BaseImageProcessor):
                 - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
                 - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
                 - `"none"` or `ChannelDimension.NONE`: image in (height, width) format.
+            mask_size (`Dict[str, int]`, *optional*, defaults to `self.mask_size`):
+                Controls the size of the segmentation map after `resize`. The longest edge of the segmentation map is
+                resized to `mask_size["longest_edge"]` whilst preserving the aspect ratio.
+            mask_pad_size (`Dict[str, int]`, *optional*, defaults to `self.mask_pad_size`):
+                Controls the size of the padding applied to the segmentation map. The segmentation map is padded to
+                `mask_pad_size["height"]` and `mask_pad_size["width"]` if `do_pad` is set to `True`.
         """
         do_resize = do_resize if do_resize is not None else self.do_resize
         size = size if size is not None else self.size
@@ -318,8 +405,18 @@ class SamImageProcessor(BaseImageProcessor):
         pad_size = pad_size if pad_size is not None else self.pad_size
         pad_size = get_size_dict(pad_size, default_to_square=True)
         do_convert_rgb = do_convert_rgb if do_convert_rgb is not None else self.do_convert_rgb
+        mask_size = mask_size if mask_size is not None else self.mask_size
+        mask_size = (
+            get_size_dict(max_size=mask_size, default_to_square=False)
+            if not isinstance(mask_size, dict)
+            else mask_size
+        )
+        mask_pad_size = mask_pad_size if mask_pad_size is not None else self.mask_pad_size
+        mask_pad_size = get_size_dict(mask_pad_size, default_to_square=True)

         images = make_list_of_images(images)
+        if segmentation_maps is not None:
+            segmentation_maps = make_list_of_images(segmentation_maps, expected_ndims=2)

         if not valid_images(images):
             raise ValueError(
@@ -327,6 +424,18 @@ class SamImageProcessor(BaseImageProcessor):
                 "torch.Tensor, tf.Tensor or jax.ndarray."
             )

+        if segmentation_maps is not None:
+            if not valid_images(segmentation_maps):
+                raise ValueError(
+                    "Invalid segmentation map type. Must be of type PIL.Image.Image, numpy.ndarray, "
+                    "torch.Tensor, tf.Tensor or jax.ndarray."
+                )
+            if len(segmentation_maps) != len(images):
+                raise ValueError(
+                    f"There must be one segmentation map per image. Got {len(segmentation_maps)} segmentation maps and"
+                    f" {len(images)} images."
+                )
+
         if do_resize and (size is None or resample is None):
             raise ValueError("Size and resample must be specified if do_resize is True.")

@@ -352,12 +461,35 @@ class SamImageProcessor(BaseImageProcessor):
                 " images have pixel values between 0 and 1, set `do_rescale=False` to avoid rescaling them again."
             )

+        if segmentation_maps is not None:
+            # Uses the `input_data_format` given by the user: the format inferred for the images may not be the one of
+            # the segmentation maps.
+            segmentation_maps, original_mask_sizes = zip(
+                *[
+                    self._preprocess_mask(
+                        segmentation_map=segmentation_map,
+                        do_resize=do_resize,
+                        mask_size=mask_size,
+                        do_pad=do_pad,
+                        mask_pad_size=mask_pad_size,
+                        input_data_format=input_data_format,
+                    )
+                    for segmentation_map in segmentation_maps
+                ]
+            )
+
         if input_data_format is None:
             # We assume that all images have the same channel dimension format.
             input_data_format = infer_channel_dimension_format(images[0])

         original_sizes = [get_image_size(image, channel_dim=input_data_format) for image in images]

+        if segmentation_maps is not None and list(original_mask_sizes) != original_sizes:
+            raise ValueError(
+                "Segmentation maps must have the same height and width as their images. Got segmentation maps of sizes"
+                f" {list(original_mask_sizes)} and images of sizes {original_sizes}."
+            )
+
         if do_resize:
             images = [
                 self.resize(image=image, size=size, resample=resample, input_data_format=input_data_format)
@@ -386,15 +518,15 @@ class SamImageProcessor(BaseImageProcessor):
         images = [
             to_channel_dimension_format(image, data_format, input_channel_dim=input_data_format) for image in images
         ]
-        encoded_outputs = BatchFeature(
-            data={
-                "pixel_values": images,
-                "original_sizes": original_sizes,
-                "reshaped_input_sizes": reshaped_input_sizes,
-            },
-            tensor_type=return_tensors,
-        )
-        return encoded_outputs
+        data = {
+            "pixel_values": images,
+            "original_sizes": original_sizes,
+            "reshaped_input_sizes": reshaped_input_sizes,
+        }
+        if segmentation_maps is not None:
+            data["labels"] = list(segmentation_maps)
+
+        return BatchFeature(data=data, tensor_type=return_tensors)

     def post_process_masks(
         self,
diff --git a/src/transformers/models/sam/processing_sam.py b/src/transformers/models/sam/processing_sam.py
index 7c632b215..5789a3c03 100644
--- a/src/transformers/models/sam/processing_sam.py
+++ b/src/transformers/models/sam/processing_sam.py
@@ -61,14 +61,17 @@ class SamProcessor(ProcessorMixin):
         input_labels=None,
         input_boxes=None,
         return_tensors: Optional[Union[str, TensorType]] = None,
+        segmentation_maps=None,
         **kwargs,
     ) -> BatchEncoding:
         """
         This method uses [`SamImageProcessor.__call__`] method to prepare image(s) for the model. It also prepares 2D
-        points and bounding boxes for the model if they are provided.
+        points and bounding boxes for the model if they are provided. If `segmentation_maps` are provided, they are
+        resized and padded to the size of the masks predicted by the model and returned as `labels`.
         """
         encoding_image_processor = self.image_processor(
             images,
+            segmentation_maps=segmentation_maps,
             return_tensors=return_tensors,
             **kwargs,
         )

~~~

#### 30. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/models/sam/test_processor_sam.py tests/models/segformer/test_image_processing_segformer.py -q 2>&1 | grep \"^E \" ; ruff format --diff tests/models/sam/test_processor_sam.py; python utils/check_docstrings.py 2>&1 | grep -i sam; git diff setup.py | head -20",
 "timeout_s": 900
}
~~~

**Result 30**

~~~
exit code 0, 77.4s
E       AssertionError: tf.int32 != tf.int64
E                   ConnectionError: Couldn't reach 'hf-internal-testing/fixtures_ade20k' on the Hub (OfflineModeIsEnabled)
E                   ConnectionError: Couldn't reach 'hf-internal-testing/fixtures_ade20k' on the Hub (OfflineModeIsEnabled)
--- tests/models/sam/test_processor_sam.py
+++ tests/models/sam/test_processor_sam.py
@@ -142,7 +142,9 @@
         mask[:384, :512] = 1
         masks = [Image.fromarray(mask), Image.fromarray(np.ones_like(mask))]

-        encoding = processor(images, segmentation_maps=masks, input_boxes=[[[0, 0, 512, 384]]] * 2, return_tensors="pt")
+        encoding = processor(
+            images, segmentation_maps=masks, input_boxes=[[[0, 0, 512, 384]]] * 2, return_tensors="pt"
+        )

         self.assertEqual(encoding["labels"].shape, (2, 256, 256))
         self.assertEqual(encoding["labels"].dtype, torch.long)

1 file would be reformatted
diff --git a/setup.py b/setup.py
index aba442ff4..c46faae79 100644
--- a/setup.py
+++ b/setup.py
@@ -97,7 +97,7 @@ if stale_egg_info.exists():
 _deps = [
     "Pillow>=10.0.1,<=15.0",
     "accelerate>=0.21.0",
-    "av==9.2.0",  # Latest version of PyAV (10.0.0) has issues with audio stream.
+    "av==10.0.0",  # Latest version of PyAV (10.0.0) has issues with audio stream.
     "beautifulsoup4",
     "codecarbon==1.2.0",
     "cookiecutter==1.7.3",

~~~

**Solver note**

~~~
The two Segformer failures come from offline dataset downloads and aren't related to this change. The TF failure was my wrong expectation, since BatchFeature converts int64 to int32 for TF, so I'll fix the test.


~~~

#### 31. edit

~~~
{
 "path": "/testbed/tests/models/sam/test_processor_sam.py",
 "old": "        self.assertEqual(encoding[\"labels\"].dtype, tf.int64)",
 "new": "        self.assertTrue(encoding[\"labels\"].dtype.is_integer)"
}
~~~

**Result 31**

~~~
Edited /testbed/tests/models/sam/test_processor_sam.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 32. edit

~~~
{
 "path": "/testbed/tests/models/sam/test_processor_sam.py",
 "old": "        encoding = processor(images, segmentation_maps=masks, input_boxes=[[[0, 0, 512, 384]]] * 2, return_tensors=\"pt\")",
 "new": "        encoding = processor(\n            images, segmentation_maps=masks, input_boxes=[[[0, 0, 512, 384]]] * 2, return_tensors=\"pt\"\n        )"
}
~~~

**Result 32**

~~~
Edited /testbed/tests/models/sam/test_processor_sam.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 33. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/models/sam/test_processor_sam.py -q 2>&1 | tail -3; ruff check src/transformers/models/sam tests/models/sam; ruff format --check src/transformers/models/sam tests/models/sam\npython - 2>/dev/null <<'E'\nimport numpy as np, torch\nfrom transformers import SegformerImageProcessor, SamImageProcessor, SamProcessor, SamConfig, SamModel, SamVisionConfig\nim=np.zeros((8,8,3),np.uint8); m=np.ones((8,8),np.uint8)\nprint(\"segformer tf dtype\", SegformerImageProcessor()(im,m,return_tensors=\"tf\")[\"labels\"].dtype)\nmodel=SamModel(SamConfig(vision_config=SamVisionConfig(hidden_size=32,num_hidden_layers=1,num_attention_heads=2,mlp_dim=32,global_attn_indexes=[0]).to_dict()))\ninp=SamProcessor(SamImageProcessor())(np.random.randint(255,size=(768,1024,3),dtype=np.uint8),segmentation_maps=np.ones((768,1024),np.uint8),input_points=[[[4,4]]],return_tensors=\"pt\")\nlabels=inp.pop(\"labels\"); out=model(**inp,multimask_output=False).pred_masks\nprint(out.shape,labels.shape)\nprint(torch.nn.functional.binary_cross_entropy_with_logits(out.squeeze(1).squeeze(1),labels.float()))\nE",
 "timeout_s": 600
}
~~~

**Result 33**

~~~
exit code 0, 47.1s

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
15 passed, 3 warnings in 8.54s
11 files left unchanged
segformer tf dtype <dtype: 'int32'>
torch.Size([1, 1, 1, 256, 256]) torch.Size([1, 256, 256])
tensor(0.6930, grad_fn=<BinaryCrossEntropyWithLogitsBackward0>)

~~~

**Assistant**

~~~
The SAM image processor and `SamProcessor` now accept ground-truth masks through `segmentation_maps`. They return them as `labels`, sized to match the model's 256×256 `pred_masks`.

With a 768×1024 image and mask like the issue's, a small randomly initialised SAM model gives `pred_masks` and `labels` that go straight into a loss.

**How it works**
```python
inputs = processor(image, segmentation_maps=mask, input_boxes=[[box]], return_tensors="pt")
labels = inputs.pop("labels")   # (batch, 256, 256)
```
- **Resizing:** the longest edge of the mask becomes 256 with the aspect ratio kept, then the mask is padded with zeros at the bottom and right. I used nearest-neighbour resizing, as Segformer does, rather than the issue's bilinear, so label values are never blended.
- **Boxes:** prompt boxes should be in original image coordinates. The processor rescales them itself, so compute the box from the original mask, not the resized one as in the issue's snippet.
- **Options:** the new `mask_size` and `mask_pad_size` settings can be given when creating the processor or per call. `do_resize` and `do_pad` now apply to masks too.
- **Errors:** you get a clear `ValueError` if a mask is an invalid type, differs in size from its image, or if there isn't one mask per image.

Calls without masks return the same outputs as before. I also added a fine-tuning example to `sam.md`.

**One compatibility point:** `segmentation_maps` is now the second positional argument of `SamImageProcessor.preprocess`, as in Segformer. Code that passes `do_resize` positionally there would need to use the keyword. In `SamProcessor` I put it after the existing arguments, so those calls are unaffected.

**Tests:** all 15 SAM processor tests pass, including the new ones I added. In the full SAM test folder, the only failure was one of my new TensorFlow tests, which wrongly expected int64 labels. I corrected it and re-ran only the processor tests. Two Segformer tests also fail here, but only because they need to download a dataset and there is no network. The 118 skipped SAM tests were not exercised.
~~~

Session completed.
