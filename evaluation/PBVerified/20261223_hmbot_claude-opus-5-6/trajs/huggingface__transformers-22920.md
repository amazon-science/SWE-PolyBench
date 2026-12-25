# huggingface__transformers-22920

Local evaluation result: resolved.

Submitted patch SHA-256: `c7df444666d16c8b29cb7cdef2ba322e9bbeadbfab06a190a5fa5be5c0a50404`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; cat src/transformers/models/sam/image_processing_sam.py | sed -n 1,520p; git log --oneline -- src/transformers/models/sam | head
~~~

**Result 1**

~~~
exit code 0, 0.4s
1e1cb6f8e Fix `FillMaskPipelineTests` (#22894)
9fdf158aa Add inputs_embeds functionality when generating with GPT-Neox  (#22916)
ec93b895c fix CLAP integration tests (#22834)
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
from ...image_transforms import convert_to_rgb, normalize, pad, rescale, resize, to_channel_dimension_format
from ...image_utils import (
    IMAGENET_DEFAULT_MEAN,
    IMAGENET_DEFAULT_STD,
    ChannelDimension,
    ImageInput,
    PILImageResampling,
    get_image_size,
    infer_channel_dimension_format,
    make_list_of_images,
    to_numpy_array,
    valid_images,
)
from ...utils import TensorType, is_torch_available, is_torchvision_available, logging, requires_backends


if is_torch_available():
    import torch
    import torch.nn.functional as F

if is_torchvision_available():
    from torchvision.ops.boxes import batched_nms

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
        resample (`PILImageResampling`, *optional*, defaults to `PILImageResampling.BICUBIC`):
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

        self.do_resize = do_resize
        self.size = size
        self.resample = resample
        self.do_rescale = do_rescale
        self.rescale_factor = rescale_factor
        self.do_normalize = do_normaliz
...[9510 characters omitted]...
scale_factor is not None else self.rescale_factor
        do_normalize = do_normalize if do_normalize is not None else self.do_normalize
        image_mean = image_mean if image_mean is not None else self.image_mean
        image_std = image_std if image_std is not None else self.image_std
        do_pad = do_pad if do_pad is not None else self.do_pad
        pad_size = pad_size if pad_size is not None else self.pad_size
        pad_size = get_size_dict(pad_size, default_to_square=True)
        do_convert_rgb = do_convert_rgb if do_convert_rgb is not None else self.do_convert_rgb

        images = make_list_of_images(images)

        if not valid_images(images):
            raise ValueError(
                "Invalid image type. Must be of type PIL.Image.Image, numpy.ndarray, "
                "torch.Tensor, tf.Tensor or jax.ndarray."
            )

        if do_resize and (size is None or resample is None):
            raise ValueError("Size and resample must be specified if do_resize is True.")

        if do_rescale and rescale_factor is None:
            raise ValueError("Rescale factor must be specified if do_rescale is True.")

        if do_normalize and (image_mean is None or image_std is None):
            raise ValueError("Image mean and std must be specified if do_normalize is True.")

        if do_pad and pad_size is None:
            raise ValueError("Pad size must be specified if do_pad is True.")

        # PIL RGBA images are converted to RGB
        if do_convert_rgb:
            images = [convert_to_rgb(image) for image in images]

        # All transformations expect numpy arrays.
        images = [to_numpy_array(image) for image in images]

        original_sizes = [get_image_size(image) for image in images]

        if do_resize:
            images = [self.resize(image=image, size=size, resample=resample) for image in images]

        reshaped_input_sizes = [get_image_size(image) for image in images]

        if do_rescale:
            images = [self.rescale(image=image, scale=rescale_factor) for image in images]

        if do_normalize:
            images = [self.normalize(image=image, mean=image_mean, std=image_std) for image in images]

        if do_pad:
            images = [self.pad_image(image=image, pad_size=pad_size) for image in images]

        images = [to_channel_dimension_format(image, data_format) for image in images]
        encoded_outputs = BatchFeature(
            data={
                "pixel_values": images,
                "original_sizes": original_sizes,
                "reshaped_input_sizes": reshaped_input_sizes,
            },
            tensor_type=return_tensors,
        )
        return encoded_outputs

    def post_process_masks(
        self, masks, original_sizes, reshaped_input_sizes, mask_threshold=0.0, binarize=True, pad_size=None
    ):
        """
        Remove padding and upscale masks to the original image size.

        Args:
            masks (`torch.Tensor`):
                Batched masks from the mask_decoder in (batch_size, num_channels, height, width) format.
            original_sizes (`torch.Tensor`):
                The original size of the images before resizing for input to the model, in (height, width) format.
            reshaped_input_sizes (`torch.Tensor`):
                The size of the image input to the model, in (height, width) format. Used to remove padding.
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

        output_masks = []
        for i, original_size in enumerate(original_sizes):
            interpolated_mask = F.interpolate(masks[i], target_image_size, mode="bilinear", align_corners=False)
            interpolated_mask = interpolated_mask[..., : reshaped_input_sizes[i][0], : reshaped_input_sizes[i][1]]
            interpolated_mask = F.interpolate(interpolated_mask, original_size, mode="bilinear", align_corners=False)
            if binarize:
                interpolated_mask = interpolated_mask > mask_threshold
            output_masks.append(interpolated_mask)

        return output_masks

    def post_process_for_mask_generation(self, all_masks, all_scores, all_boxes, crops_nms_thresh):
        """
        Post processes mask that are generated by calling the Non Maximum Suppression algorithm on the predicted masks.

        Args:
            all_masks (`List[torch.Tensor]`):
                List of all predicted segmentation masks
            all_scores (`List[torch.Tensor]`):
                List of all predicted iou scores
            all_boxes (`List[torch.Tensor]`):
                List of all bounding boxes of the predicted masks
            crops_nms_thresh (`float`):
                Threshold for NMS (Non Maximum Suppression) algorithm.
        """
        return _postprocess_for_mg(all_masks, all_scores, all_boxes, crops_nms_thresh)

    def generate_crop_boxes(
        self,
        image,
        target_size,
        crop_n_layers: int = 0,
        overlap_ratio: float = 512 / 1500,
        points_per_crop: Optional[int] = 32,
        crop_n_points_downscale_factor: Optional[List[int]] = 1,
        device: Optional["torch.device"] = None,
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
        """
        return _generate_crop_boxes(
            image, target_size, crop_n_layers, overlap_ratio, points_per_crop, crop_n_points_downscale_factor, device
        )

    def filter_masks(
        self,
        masks,
        iou_scores,
        original_size,
        cropped_box_image,
        pred_iou_thresh=0.88,
        stability_score_thresh=0.95,
        mask_threshold=0,
        stability_score_offset=1,
    ):
        """
        Filters the predicted masks by selecting only the ones that meets several criteria. The first criterion being
        that the iou scores needs to be greater than `pred_iou_thresh`. The second criterion is that the stability
        score needs to be greater than `stability_score_thresh`. The method also converts the predicted masks to
        bounding boxes and pad the predicted masks if necessary.

        Args:
            masks (`torch.Tensor`):
                Input masks.
            iou_scores (`torch.Tensor`):
                List of IoU scores.
            original_size (`Tuple[int,int]`):
                Size of the orginal image.
            cropped_box_image (`np.array`):
                The cropped image.
            pred_iou_thresh (`float`, *optional*, defaults to 0.88):
                The threshold for the iou scores.
            stability_score_thresh (`float`, *optional*, defaults to 0.95):
                The threshold for the stability score.
            mask_threshold (`float`, *optional*, defaults to 0):
                The threshold for the predicted masks.
            stability_score_offset (`float`, *optional*, defaults to 1):
                The offset for the stability score used in the `_compute_stability_score` method.

        """
        requires_backends(self, ["torch"])
        original_height, original_width = original_size
        iou_scores = iou_scores.flatten(0, 1)
        masks = masks.flatten(0, 1)

        if masks.shape[0] != iou_scores.shape[0]:
            raise ValueError("masks and iou_scores must have the same batch size.")

        if masks.device != iou_scores.device:
            iou_scores = iou_scores.to(masks.device)

        batch_size = masks.shape[0]

        keep_mask = torch.ones(batch_size, dtype=torch.bool, device=masks.device)

        if pred_iou_thresh > 0.0:
            keep_mask = keep_mask & (iou_scores > pred_iou_thresh)

        # compute stability score
        if stability_score_thresh > 0.0:
            stability_scores = _compute_stability_score(masks, mask_threshold, stability_score_offset)
f14303778 Add `automatic-mask-generation` pipeline for Segment Anything Model (SAM) (#22840)
10dd3a7d1 [`SAM`] Change to `facebook/sam-vit-base` (#22891)
474bf508d Add Segment Anything Model (SAM) (#22654)

~~~

#### 2. bash

~~~
cd /testbed; cat tests/models/sam/test_processor_sam.py src/transformers/models/sam/processing_sam.py; ls tests/models/sam; grep -rn "post_process_masks\|reshaped_input_sizes" --include=*.py --include=*.mdx . | grep -v "sam/image_processing_sam\|test_processor_sam"; python -c 'import torch,transformers,numpy;print(torch.__version__,transformers.__file__,numpy.__version__)'; pip list 2>/dev/null | grep -i "tensorflow\|torchvision\|jax"
~~~

**Result 2**

~~~
exit code 0, 4.8s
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

from transformers.testing_utils import require_torchvision, require_vision
from transformers.utils import is_vision_available


if is_vision_available():
    from PIL import Image

    from transformers import AutoProcessor, SamImageProcessor, SamProcessor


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
from ...utils import TensorType, is_torch_available


if is_torch_available():
    import torch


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

        if isinstance(original_sizes, torch.Tensor):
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
            if not all([point.shape == input_points[0].shape for point in input_points]):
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
            encoding_image_processor.update({"input_boxes": input_boxes})
        if input_points is not None:
            if return_tensors == "pt":
                input_points = torch.from_numpy(input_points)
                # point batch size of 1 by default
                input_points = input_points.unsqueeze(1) if len(input_points.shape) != 4 else input_points
            encoding_image_processor.update({"input_points": input_points})
        if input_labels is not None:
            if return_tensors == "pt":
                input_labels = torch.from_numpy(input_labels)
                # point batch size of 1 by default
                input_labels = input_labels.unsqueeze(1) if len(input_labels.shape) != 3 else input_labels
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
            if isinstance(input_points, torch.Tensor):
                input_points = input_points.numpy().tolist()

            if not isinstance(input_points, list) and not isinstance(input_points[0], list):
                raise ValueError("Input points must be a list of list of floating integers.")
            input_points = [np.array(input_point) for input_point in input_points]
        else:
            input_points = None

        if input_labels is not None:
            if isinstance(input_labels, torch.Tensor):
                input_labels = input_labels.numpy().tolist()

            if not isinstance(input_labels, list) and not isinstance(input_labels[0], list):
                raise ValueError("Input labels must be a list of list integers.")
            input_labels = [np.array(label) for label in input_labels]
        else:
            input_labels = None

        if input_boxes is not None:
            if isinstance(input_boxes, torch.Tensor):
                input_boxes = input_boxes.numpy().tolist()

            if (
                not isinstance(input_boxes, list)
                and not isinstance(input_boxes[0], list)
                and not isinstance(input_boxes[0][0], list)
            ):
                raise ValueError("Input boxes must be a list of list of list of floating integers.")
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
__init__.py
test_modeling_sam.py
test_processor_sam.py
./src/transformers/models/sam/processing_sam.py:247:    def post_process_masks(self, *args, **kwargs):
./src/transformers/models/sam/processing_sam.py:248:        return self.image_processor.post_process_masks(*args, **kwargs)
./src/transformers/pipelines/mask_generation.py:226:        reshaped_input_sizes = model_inputs.pop("reshaped_input_sizes").tolist()
./src/transformers/pipelines/mask_generation.py:232:        masks = self.image_processor.post_process_masks(
./src/transformers/pipelines/mask_generation.py:233:            low_resolution_masks, original_sizes, reshaped_input_sizes, mask_threshold, binarize=False
./docs/source/en/model_doc/sam.mdx:58:masks = processor.image_processor.post_process_masks(
./docs/source/en/model_doc/sam.mdx:59:    outputs.pred_masks.cpu(), inputs["original_sizes"].cpu(), inputs["reshaped_input_sizes"].cpu()
2.5.1+cpu /testbed/src/transformers/__init__.py 2.1.2
torchvision               0.20.1+cpu

~~~

#### 3. bash

~~~
cd /testbed; grep -n "def \|original_height\|original_size" src/transformers/models/sam/image_processing_sam.py | sed -n 20,200p; sed -n 520,640p src/transformers/models/sam/image_processing_sam.py; sed -n 195,260p src/transformers/pipelines/mask_generation.py; sed -n 35,75p docs/source/en/model_doc/sam.mdx; grep -rn "target_sizes.*\(tolist\|numpy\|is_torch_tensor\|isinstance\)" src/transformers/models | head; git log --oneline -- tests/models/sam
~~~

**Result 3**

~~~
exit code 0, 0.5s
486:            original_size (`Tuple[int,int]`):
501:        original_height, original_width = original_size
531:            converted_boxes, cropped_box_image, [0, 0, original_width, original_height]
538:        masks = _pad_masks(masks, cropped_box_image, original_height, original_width)
545:def _compute_stability_score(masks: "torch.Tensor", mask_threshold: float, stability_score_offset: int):
556:def _build_point_grid(n_per_side: int) -> np.ndarray:
566:def _normalize_coordinates(
567:    target_size: int, coords: np.ndarray, original_size: Tuple[int, int], is_bounding_box=False
573:    old_height, old_width = original_size
594:def _generate_crop_boxes(
630:    original_size = get_image_size(image)
637:    crop_boxes, layer_idxs = _generate_per_layer_crops(crop_n_layers, overlap_ratio, original_size)
640:        crop_boxes, image, points_grid, layer_idxs, target_size, original_size
653:def _generate_per_layer_crops(crop_n_layers, overlap_ratio, original_size):
663:    im_height, im_width = original_size
687:def _generate_crop_images(crop_boxes, image, points_grid, layer_idxs, target_size, original_size):
709:        normalized_points = _normalize_coordinates(target_size, points, original_size)
715:def _pad_masks(masks, crop_box: List[int], orig_height: int, orig_width: int):
725:def _is_box_near_crop_edge(boxes, crop_box, orig_box, atol=20.0):
743:def _batched_mask_to_box(masks: "torch.Tensor"):
792:def _mask_to_rle_pytorch(input_mask: "torch.Tensor"):
815:def _rle_to_mask(rle: Dict[str, Any]) -> np.ndarray:
829:def _postprocess_for_mg(rle_masks, iou_scores, mask_boxes, amg_crops_nms_thresh=0.7):
            stability_scores = _compute_stability_score(masks, mask_threshold, stability_score_offset)
            keep_mask = keep_mask & (stability_scores > stability_score_thresh)

        scores = iou_scores[keep_mask]
        masks = masks[keep_mask]

        # binarize masks
        masks = masks > mask_threshold
        converted_boxes = _batched_mask_to_box(masks)

        keep_mask = ~_is_box_near_crop_edge(
            converted_boxes, cropped_box_image, [0, 0, original_width, original_height]
        )

        scores = scores[keep_mask]
        masks = masks[keep_mask]
        converted_boxes = converted_boxes[keep_mask]

        masks = _pad_masks(masks, cropped_box_image, original_height, original_width)
        # conversion to rle is necessary to run non-maximum suppresion
        masks = _mask_to_rle_pytorch(masks)

        return masks, scores, converted_boxes


def _compute_stability_score(masks: "torch.Tensor", mask_threshold: float, stability_score_offset: int):
    # One mask is always contained inside the other.
    # Save memory by preventing unnecesary cast to torch.int64
    intersections = (
        (masks > (mask_threshold + stability_score_offset)).sum(-1, dtype=torch.int16).sum(-1, dtype=torch.int32)
    )
    unions = (masks > (mask_threshold - stability_score_offset)).sum(-1, dtype=torch.int16).sum(-1, dtype=torch.int32)
    stability_scores = intersections / unions
    return stability_scores


def _build_point_grid(n_per_side: int) -> np.ndarray:
    """Generates a 2D grid of points evenly spaced in [0,1]x[0,1]."""
    offset = 1 / (2 * n_per_side)
    points_one_side = np.linspace(offset, 1 - offset, n_per_side)
    points_x = np.tile(points_one_side[None, :], (n_per_side, 1))
    points_y = np.tile(points_one_side[:, None], (1, n_per_side))
    points = np.stack([points_x, points_y], axis=-1).reshape(-1, 2)
    return points


def _normalize_coordinates(
    target_size: int, coords: np.ndarray, original_size: Tuple[int, int], is_bounding_box=False
) -> np.ndarray:
    """
    Expects a numpy array of length 2 in the final dimension. Requires the original image size in (height, width)
    format.
    """
    old_height, old_width = original_size

    scale = target_size * 1.0 / max(old_height, old_width)
    new_height, new_width = old_height * scale, old_width * scale
    new_width = int(new_width + 0.5)
    new_height = int(new_height + 0.5)

    coords = deepcopy(coords).astype(float)

    if is_bounding_box:
        coords = coords.reshape(-1, 2, 2)

    coords[..., 0] = coords[..., 0] * (new_width / old_width)
    coords[..., 1] = coords[..., 1] * (new_height / old_height)

    if is_bounding_box:
        coords = coords.reshape(-1, 4)

    return coords


def _generate_crop_boxes(
    image,
    target_size: int,  # Is it tuple here?
    crop_n_layers: int = 0,
    overlap_ratio: float = 512 / 1500,
    points_per_crop: Optional[int] = 32,
    crop_n_points_downscale_factor: Optional[List[int]] = 1,
    device: Optional["torch.device"] = None,
) -> Tuple[List[List[int]], List[int]]:
    """
    Generates a list of crop boxes of different sizes. Each layer has (2**i)**2 boxes for the ith layer.

    Args:
        image (Union[`numpy.ndarray`, `PIL.Image`, `torch.Tensor`]):
            Image to generate crops for.
        target_size (`int`):
            Size of the smallest crop.
        crop_n_layers (`int`, *optional*):
            If `crops_n_layers>0`, mask prediction will be run again on crops of the image. Sets the number of layers
            to run, where each layer has 2**i_layer number of image crops.
        overlap_ratio (`int`, *optional*):
            Sets the degree to which crops overlap. In the first crop layer, crops will overlap by this fraction of the
            image length. Later layers with more crops scale down this overlap.
        points_per_crop (`int`, *optional*):
            Number of points to sample per crop.
        crop_n_points_downscale_factor (`int`, *optional*):
            The number of points-per-side sampled in layer n is scaled down by crop_n_points_downscale_factor**n.
        device (`torch.device`, *optional*):
            Device to run the crop generation on. Defaults to CPU.
    """
    if device is None:
        device = torch.device("cpu")

    if isinstance(image, list):
        raise ValueError("Only one image is allowed for crop generation.")
    image = to_numpy_array(image)
    original_size = get_image_size(image)

    points_grid = []
    for i in range(crop_n_layers + 1):
        n_points = int(points_per_crop / (crop_n_points_downscale_factor**i))
        points_grid.append(_build_point_grid(n_points))

    crop_boxes, layer_idxs = _generate_per_layer_crops(crop_n_layers, overlap_ratio, original_size)

    cropped_images, point_grid_per_crop = _generate_crop_images(
        crop_boxes, image, points_grid, layer_idxs, target_size, original_size
        points_per_batch = points_per_batch if points_per_batch is not None else n_points

        if points_per_batch <= 0:
            raise ValueError(
                "Cannot have points_per_batch<=0. Must be >=1 to returned batched outputs. "
                "To return all points at once, set points_per_batch to None"
            )

        for i in range(0, n_points, points_per_batch):
            batched_points = grid_points[:, i : i + points_per_batch, :, :]
            labels = input_labels[:, i : i + points_per_batch]
            is_last = i == n_points - points_per_batch
            yield {
                "input_points": batched_points,
                "input_labels": labels,
                "input_boxes": crop_boxes,
                "is_last": is_last,
                **model_inputs,
            }

    def _forward(
        self,
        model_inputs,
        pred_iou_thresh=0.88,
        stability_score_thresh=0.95,
        mask_threshold=0,
        stability_score_offset=1,
    ):
        input_boxes = model_inputs.pop("input_boxes")
        is_last = model_inputs.pop("is_last")
        original_sizes = model_inputs.pop("original_sizes").tolist()
        reshaped_input_sizes = model_inputs.pop("reshaped_input_sizes").tolist()

        model_outputs = self.model(**model_inputs)

        # post processing happens here in order to avoid CPU GPU copies of ALL the masks
        low_resolution_masks = model_outputs["pred_masks"]
        masks = self.image_processor.post_process_masks(
            low_resolution_masks, original_sizes, reshaped_input_sizes, mask_threshold, binarize=False
        )
        iou_scores = model_outputs["iou_scores"]
        masks, iou_scores, boxes = self.image_processor.filter_masks(
            masks[0],
            iou_scores[0],
            original_sizes[0],
            input_boxes[0],
            pred_iou_thresh,
            stability_score_thresh,
            mask_threshold,
            stability_score_offset,
        )
        return {
            "masks": masks,
            "is_last": is_last,
            "boxes": boxes,
            "iou_scores": iou_scores,
        }

    def postprocess(
        self,
        model_outputs,
        output_rle_mask=False,
        output_bboxes_mask=False,
        crops_nms_thresh=0.7,
    ):
        all_scores = []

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
outputs = model(**inputs)

masks = processor.image_processor.post_process_masks(
    outputs.pred_masks.cpu(), inputs["original_sizes"].cpu(), inputs["reshaped_input_sizes"].cpu()
)
scores = outputs.iou_scores
```

Resources:

- [Demo notebook](https://github.com/huggingface/notebooks/blob/main/examples/segment_anything.ipynb) for using the model
- [Demo notebook](https://github.com/huggingface/notebooks/blob/main/examples/automatic_mask_generation.ipynb) for using automatic mask generation pipeline.

## SamConfig

[[autodoc]] SamConfig

## SamVisionConfig

[[autodoc]] SamVisionConfig
src/transformers/models/mobilenet_v2/image_processing_mobilenet_v2.py:363:                target_sizes = target_sizes.numpy()
src/transformers/models/detr/image_processing_detr.py:1367:        max_h, max_w = max_target_sizes.max(0)[0].tolist()
src/transformers/models/dpt/image_processing_dpt.py:369:                target_sizes = target_sizes.numpy()
src/transformers/models/mobilevit/image_processing_mobilevit.py:351:                target_sizes = target_sizes.numpy()
src/transformers/models/beit/image_processing_beit.py:529:                target_sizes = target_sizes.numpy()
src/transformers/models/segformer/image_processing_segformer.py:469:                target_sizes = target_sizes.numpy()
f14303778 Add `automatic-mask-generation` pipeline for Segment Anything Model (SAM) (#22840)
474bf508d Add Segment Anything Model (SAM) (#22654)

~~~

#### 4. edit

~~~
{
 "path": "/testbed/tests/models/sam/test_processor_sam.py",
 "old": "            self.assertAlmostEqual(input_feat_extract[key].sum(), input_processor[key].sum(), delta=1e-2)\n",
 "new": "            self.assertAlmostEqual(input_feat_extract[key].sum(), input_processor[key].sum(), delta=1e-2)\n\n    def test_post_process_masks_from_processor_outputs(self):\n        processor = SamProcessor(image_processor=self.get_image_processor())\n        image_input = self.prepare_image_inputs()\n        pred_masks = torch.ones((1, 1, 3, 256, 256))\n\n        for return_tensors in [None, \"np\", \"pt\"]:\n            with self.subTest(return_tensors=return_tensors):\n                inputs = processor(images=image_input, return_tensors=return_tensors)\n                original_sizes, reshaped_input_sizes = inputs[\"original_sizes\"], inputs[\"reshaped_input_sizes\"]\n                for post_process in [processor.post_process_masks, processor.image_processor.post_process_masks]:\n                    masks = post_process(pred_masks, original_sizes, reshaped_input_sizes)\n                    self.assertEqual(len(masks), 1)\n                    self.assertEqual(masks[0].shape, (1, 3, 30, 400))\n                    self.assertEqual(masks[0].dtype, torch.bool)\n\n    def test_post_process_masks_size_types(self):\n        processor = SamProcessor(image_processor=self.get_image_processor())\n        pred_masks = torch.randn((2, 1, 3, 16, 16))\n        original_sizes = [[60, 90], [80, 40]]\n        reshaped_input_sizes = [[683, 1024], [1024, 512]]\n\n        expected = processor.post_process_masks(pred_masks, original_sizes, reshaped_input_sizes, binarize=False)\n        self.assertEqual([mask.shape for mask in expected], [(1, 3, 60, 90), (1, 3, 80, 40)])\n\n        converters = {\n            \"torch\": torch.tensor,\n            \"numpy\": np.array,\n            \"list of tuples\": lambda sizes: [tuple(size) for size in sizes],\n            \"list of torch\": lambda sizes: [torch.tensor(size) for size in sizes],\n            \"list of numpy\": lambda sizes: [np.array(size) for size in sizes],\n        }\n        for name, convert in converters.items():\n            with self.subTest(sizes=name):\n                masks = processor.post_process_masks(\n                    pred_masks, convert(original_sizes), convert(reshaped_input_sizes), binarize=False\n                )\n                self.assertEqual(len(masks), len(expected))\n                for mask, expected_mask in zip(masks, expected):\n                    self.assertTrue(torch.equal(mask, expected_mask))\n\n    def test_post_process_masks_mask_types(self):\n        processor = SamProcessor(image_processor=self.get_image_processor())\n        pred_masks = torch.randn((1, 1, 3, 16, 16))\n        original_sizes = [[60, 90]]\n        reshaped_input_sizes = [[683, 1024]]\n        expected = processor.post_process_masks(pred_masks, original_sizes, reshaped_input_sizes)\n\n        for masks in [list(pred_masks), pred_masks.numpy(), list(pred_masks.numpy())]:\n            output = processor.post_process_masks(masks, np.array(original_sizes), np.array(reshaped_input_sizes))\n            self.assertTrue(torch.equal(output[0], expected[0]))\n\n        with self.assertRaises(ValueError):\n            processor.post_process_masks([[1, 0], [0, 1]], np.array(original_sizes), np.array(reshaped_input_sizes))\n"
}
~~~

**Result 4**

~~~
Edited /testbed/tests/models/sam/test_processor_sam.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. edit

~~~
{
 "path": "/testbed/tests/models/sam/test_processor_sam.py",
 "old": "from transformers.utils import is_vision_available\n\n\nif is_vision_available():\n    from PIL import Image\n\n    from transformers import AutoProcessor, SamImageProcessor, SamProcessor\n",
 "new": "from transformers.utils import is_torch_available, is_vision_available\n\n\nif is_vision_available():\n    from PIL import Image\n\n    from transformers import AutoProcessor, SamImageProcessor, SamProcessor\n\nif is_torch_available():\n    import torch\n"
}
~~~

#### 6. bash

~~~
cd /testbed; python -m pytest -q tests/models/sam/test_processor_sam.py 2>&1 | tail -60
~~~

**Result 5**

~~~
Edited /testbed/tests/models/sam/test_processor_sam.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 6**

~~~
exit code 0, 13.2s
            return torch._C._nn.upsample_nearest1d(input, output_size, scale_factors)
        if input.dim() == 4 and mode == "nearest":
            return torch._C._nn.upsample_nearest2d(input, output_size, scale_factors)
        if input.dim() == 5 and mode == "nearest":
            return torch._C._nn.upsample_nearest3d(input, output_size, scale_factors)

        if input.dim() == 3 and mode == "nearest-exact":
            return torch._C._nn._upsample_nearest_exact1d(input, output_size, scale_factors)
        if input.dim() == 4 and mode == "nearest-exact":
            return torch._C._nn._upsample_nearest_exact2d(input, output_size, scale_factors)
        if input.dim() == 5 and mode == "nearest-exact":
            return torch._C._nn._upsample_nearest_exact3d(input, output_size, scale_factors)

        if input.dim() == 3 and mode == "area":
            assert output_size is not None
            return adaptive_avg_pool1d(input, output_size)
        if input.dim() == 4 and mode == "area":
            assert output_size is not None
            return adaptive_avg_pool2d(input, output_size)
        if input.dim() == 5 and mode == "area":
            assert output_size is not None
            return adaptive_avg_pool3d(input, output_size)

        if input.dim() == 3 and mode == "linear":
            assert align_corners is not None
            return torch._C._nn.upsample_linear1d(
                input, output_size, align_corners, scale_factors
            )
        if input.dim() == 4 and mode == "bilinear":
            assert align_corners is not None
            if antialias:
                return torch._C._nn._upsample_bilinear2d_aa(
                    input, output_size, align_corners, scale_factors
                )
            # Two levels are necessary to prevent TorchScript from touching
            # are_deterministic_algorithms_enabled.
            if not torch.jit.is_scripting():
                if torch.are_deterministic_algorithms_enabled() and (
                    input.is_cuda or input.is_xpu
                ):
                    # Use slow decomp whose backward will be in terms of index_put
                    # importlib is required because the import cannot be top level
                    # (cycle) and cannot be nested (TS doesn't support)
                    return importlib.import_module(
                        "torch._decomp.decompositions"
                    )._upsample_linear_vec(input, output_size, align_corners, scale_factors)
>           return torch._C._nn.upsample_bilinear2d(
                input, output_size, align_corners, scale_factors
            )
E           TypeError: upsample_bilinear2d() received an invalid combination of arguments - got (Tensor, list, bool, NoneType), but expected one of:
E            * (Tensor input, tuple of ints output_size, bool align_corners, tuple of floats scale_factors)
E                 didn't match because some of the arguments have invalid types: (Tensor, !list of [Tensor, Tensor]!, bool, !NoneType!)
E            * (Tensor input, tuple of ints output_size, bool align_corners, float scales_h = None, float scales_w = None, *, Tensor out = None)

/usr/local/lib/python3.10/site-packages/torch/nn/functional.py:4580: TypeError
=========================== short test summary info ============================
FAILED tests/models/sam/test_processor_sam.py::SamProcessorTest::test_post_process_masks_from_processor_outputs
FAILED tests/models/sam/test_processor_sam.py::SamProcessorTest::test_post_process_masks_mask_types
FAILED tests/models/sam/test_processor_sam.py::SamProcessorTest::test_post_process_masks_size_types
3 failed, 2 passed in 4.94s

~~~

**Assistant**

~~~
The new tests reproduce the issue's error. Next, the fix in `post_process_masks`.
~~~

#### 7. edit

~~~
{
 "path": "/testbed/src/transformers/models/sam/image_processing_sam.py",
 "old": "        for i, original_size in enumerate(original_sizes):\n            interpolated_mask = F.interpolate(masks[i], target_image_size, mode=\"bilinear\", align_corners=False)\n            interpolated_mask = interpolated_mask[..., : reshaped_input_sizes[i][0], : reshaped_input_sizes[i][1]]\n            interpolated_mask",
 "new": "        for i, original_size in enumerate(original_sizes):\n            mask = masks[i]\n            if isinstance(mask, np.ndarray):\n                mask = torch.from_numpy(mask)\n            elif not isinstance(mask, torch.Tensor):\n                raise ValueError(\"Input masks should be a list of `torch.Tensor` or a list of `np.ndarray`.\")\n\n            # `F.interpolate` only accepts sizes made of python integers, not of tensor or array elements\n            original_size = tuple(int(dim) for dim in original_size)\n            input_height, input_width = (int(dim) for dim in reshaped_input_sizes[i])\n\n            interpolated_mask = F.interpolate(mask, target_image_size, mode=\"bilinear\", align_corners=False)\n            interpolated_mask = interpolated_mask[..., :input_height, :input_width]\n            interpolated_mask"
}
~~~

**Result 7**

~~~
Edited /testbed/src/transformers/models/sam/image_processing_sam.py (1 replacement(s)).
~~~

#### 8. edit

~~~
{
 "path": "/testbed/src/transformers/models/sam/image_processing_sam.py",
 "old": "            masks (`torch.Tensor`):\n                Batched masks from the mask_decoder in (batch_size, num_channels, height, width) format.\n            original_sizes (`torch.Tensor`):\n                The original size of the images before resizing for input to the model, in (height, width) format.\n            reshaped_input_sizes (`torch.Tensor`):",
 "new": "            masks (`Union[torch.Tensor, np.ndarray, List[torch.Tensor], List[np.ndarray]]`):\n                Batched masks from the mask_decoder in (batch_size, num_channels, height, width) format.\n            original_sizes (`Union[torch.Tensor, np.ndarray, List[Tuple[int, int]]]`):\n                The original size of the images before resizing for input to the model, in (height, width) format.\n            reshaped_input_sizes (`Union[torch.Tensor, np.ndarray, List[Tuple[int, int]]]`):"
}
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/models/sam 2>&1 | tail -15; black --check src/transformers/models/sam tests/models/sam; ruff src/transformers/models/sam tests/models/sam; git diff src",
 "timeout_s": 900
}
~~~

**Result 8**

~~~
Edited /testbed/src/transformers/models/sam/image_processing_sam.py (1 replacement(s)).
~~~

**Result 9**

~~~
exit code 0, 34.4s
....s.sss...........s..s...s..sssss.s...s.ss.....ssssssssssssssss.....   [100%]
=============================== warnings summary ===============================
src/transformers/modeling_utils.py:1825
  /testbed/src/transformers/modeling_utils.py:1825: DeprecationWarning: invalid escape sequence '\d'
    reg = re.compile("(.*?)-\d{5}-of-\d{5}")

tests/models/sam/test_modeling_sam.py::SamModelTest::test_save_load
tests/models/sam/test_modeling_sam.py::SamModelTest::test_tied_model_weights_key_ignore
  /testbed/src/transformers/modeling_utils.py:442: FutureWarning: You are using `torch.load` with `weights_only=False` (the current default value), which uses the default pickle module implicitly. It is possible to construct malicious pickle data which will execute arbitrary code during unpickling (See https://github.com/pytorch/pytorch/blob/main/SECURITY.md#untrusted-models for more details). In a future release, the default value for `weights_only` will be flipped to `True`. This limits the functions that could be executed during unpickling. Arbitrary objects will no longer be allowed to be loaded via this mode unless they are explicitly allowlisted by the user via `torch.serialization.add_safe_globals`. We recommend you start setting `weights_only=True` for any use case where you don't have full control of the loaded file. Please open an issue on GitHub for any issues related to this experimental feature.
    return torch.load(checkpoint_file, map_location="cpu")

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
38 passed, 32 skipped, 3 warnings in 16.22s
All done! ✨ 🍰 ✨
9 files would be left unchanged.
/usr/bin/bash: line 1: ruff: command not found
diff --git a/src/transformers/models/sam/image_processing_sam.py b/src/transformers/models/sam/image_processing_sam.py
index 361567f70..8cdc0a098 100644
--- a/src/transformers/models/sam/image_processing_sam.py
+++ b/src/transformers/models/sam/image_processing_sam.py
@@ -378,11 +378,11 @@ class SamImageProcessor(BaseImageProcessor):
         Remove padding and upscale masks to the original image size.

         Args:
-            masks (`torch.Tensor`):
+            masks (`Union[torch.Tensor, np.ndarray, List[torch.Tensor], List[np.ndarray]]`):
                 Batched masks from the mask_decoder in (batch_size, num_channels, height, width) format.
-            original_sizes (`torch.Tensor`):
+            original_sizes (`Union[torch.Tensor, np.ndarray, List[Tuple[int, int]]]`):
                 The original size of the images before resizing for input to the model, in (height, width) format.
-            reshaped_input_sizes (`torch.Tensor`):
+            reshaped_input_sizes (`Union[torch.Tensor, np.ndarray, List[Tuple[int, int]]]`):
                 The size of the image input to the model, in (height, width) format. Used to remove padding.
             mask_threshold (`float`, *optional*, defaults to 0.0):
                 The threshold to use for binarizing the masks.
@@ -401,8 +401,18 @@ class SamImageProcessor(BaseImageProcessor):

         output_masks = []
         for i, original_size in enumerate(original_sizes):
-            interpolated_mask = F.interpolate(masks[i], target_image_size, mode="bilinear", align_corners=False)
-            interpolated_mask = interpolated_mask[..., : reshaped_input_sizes[i][0], : reshaped_input_sizes[i][1]]
+            mask = masks[i]
+            if isinstance(mask, np.ndarray):
+                mask = torch.from_numpy(mask)
+            elif not isinstance(mask, torch.Tensor):
+                raise ValueError("Input masks should be a list of `torch.Tensor` or a list of `np.ndarray`.")
+
+            # `F.interpolate` only accepts sizes made of python integers, not of tensor or array elements
+            original_size = tuple(int(dim) for dim in original_size)
+            input_height, input_width = (int(dim) for dim in reshaped_input_sizes[i])
+
+            interpolated_mask = F.interpolate(mask, target_image_size, mode="bilinear", align_corners=False)
+            interpolated_mask = interpolated_mask[..., :input_height, :input_width]
             interpolated_mask = F.interpolate(interpolated_mask, original_size, mode="bilinear", align_corners=False)
             if binarize:
                 interpolated_mask = interpolated_mask > mask_threshold

~~~

**Assistant**

~~~
The notebook's `post_process_masks(...)` call now works when you pass it the tensors the processor returns.

**Cause:** this wasn't a problem with your dependencies; I got the same `TypeError` here with torch 2.5.1. The processor returns `original_sizes` as a tensor. Looping over it hands `F.interpolate` a size made of tensor elements, but it only accepts plain Python integers. The mask generation pipeline avoided this by converting the sizes with `.tolist()` first.

**Fix** (`SamImageProcessor.post_process_masks` in `src/transformers/models/sam/image_processing_sam.py`):
- **Sizes:** each image's original and reshaped sizes are converted to integers before use. Tensors, NumPy arrays and lists of either now all work and give the same result as plain lists of integers.
- **Masks:** NumPy masks are now accepted too, so output from `return_tensors="np"` can be used. Any other mask type raises a clear `ValueError`.
- **Docs:** the docstring lists the accepted types.

`SamProcessor.post_process_masks` calls the same method, so it is fixed as well.

**Tests:** I added tests to `tests/models/sam/test_processor_sam.py` for the issue's scenario, each size and mask type, and the invalid-mask error. They failed before the fix, and the SAM test folder now passes (38 passed, 32 skipped). I didn't run the notebook itself because there is no network here to download the model. `ruff` isn't installed here either, so only the `black` formatting check was run.
~~~

Session completed.
