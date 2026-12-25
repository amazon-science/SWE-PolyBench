# huggingface__transformers-27663

Local evaluation result: unresolved.

Submitted patch SHA-256: `a8e2493589ae464721fff19b056adb0aa323c0803bae79474e9d7e192ec78290`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rn "def get_size_with_aspect_ratio" src tests examples; cat src/transformers/models/yolos/image_processing_yolos.py | sed -n 90,260p; grep -rn "max_original_size" src --include=*.py
~~~

#### 2. bash

~~~
cd /testbed; cat tests/models/yolos/test_image_processing_yolos.py; git log --oneline -8 -- src/transformers/models/yolos/image_processing_yolos.py; python -c 'import transformers; print(transformers.__file__)'
~~~

**Result 1**

~~~
exit code 0, 2.2s
45b70384a Generate: fix speculative decoding (#28166)
01c081d13 [docs] Trainer docs (#28145)
ee298a16a Align backbone stage selection with out_indices & out_features (#27606)
 M setup.py
src/transformers/models/deta/image_processing_deta.py:80:def get_size_with_aspect_ratio(image_size, size, max_size=None) -> Tuple[int, int]:
src/transformers/models/detr/image_processing_detr.py:85:def get_size_with_aspect_ratio(image_size, size, max_size=None) -> Tuple[int, int]:
src/transformers/models/yolos/image_processing_yolos.py:103:def get_size_with_aspect_ratio(image_size, size, max_size=None) -> Tuple[int, int]:
src/transformers/models/conditional_detr/image_processing_conditional_detr.py:88:def get_size_with_aspect_ratio(image_size, size, max_size=None) -> Tuple[int, int]:
src/transformers/models/deformable_detr/image_processing_deformable_detr.py:86:def get_size_with_aspect_ratio(image_size, size, max_size=None) -> Tuple[int, int]:
    if input_data_format is None:
        input_data_format = infer_channel_dimension_format(images[0])

    if input_data_format == ChannelDimension.FIRST:
        _, max_height, max_width = max_across_indices([img.shape for img in images])
    elif input_data_format == ChannelDimension.LAST:
        max_height, max_width, _ = max_across_indices([img.shape for img in images])
    else:
        raise ValueError(f"Invalid channel dimension format: {input_data_format}")
    return (max_height, max_width)


# Copied from transformers.models.detr.image_processing_detr.get_size_with_aspect_ratio
def get_size_with_aspect_ratio(image_size, size, max_size=None) -> Tuple[int, int]:
    """
    Computes the output image size given the input image size and the desired output size.

    Args:
        image_size (`Tuple[int, int]`):
            The input image size.
        size (`int`):
            The desired output size.
        max_size (`int`, *optional*):
            The maximum allowed output size.
    """
    height, width = image_size
    if max_size is not None:
        min_original_size = float(min((height, width)))
        max_original_size = float(max((height, width)))
        if max_original_size / min_original_size * size > max_size:
            size = int(round(max_size * min_original_size / max_original_size))

    if (height <= width and height == size) or (width <= height and width == size):
        return height, width

    if width < height:
        ow = size
        oh = int(size * height / width)
    else:
        oh = size
        ow = int(size * width / height)
    return (oh, ow)


# Copied from transformers.models.detr.image_processing_detr.get_resize_output_image_size
def get_resize_output_image_size(
    input_image: np.ndarray,
    size: Union[int, Tuple[int, int], List[int]],
    max_size: Optional[int] = None,
    input_data_format: Optional[Union[str, ChannelDimension]] = None,
) -> Tuple[int, int]:
    """
    Computes the output image size given the input image size and the desired output size. If the desired output size
    is a tuple or list, the output image size is returned as is. If the desired output size is an integer, the output
    image size is computed by keeping the aspect ratio of the input image size.

    Args:
        input_image (`np.ndarray`):
            The image to resize.
        size (`int` or `Tuple[int, int]` or `List[int]`):
            The desired output size.
        max_size (`int`, *optional*):
            The maximum allowed output size.
        input_data_format (`ChannelDimension` or `str`, *optional*):
            The channel dimension format of the input image. If not provided, it will be inferred from the input image.
    """
    image_size = get_image_size(input_image, input_data_format)
    if isinstance(size, (list, tuple)):
        return size

    return get_size_with_aspect_ratio(image_size, size, max_size)


# Copied from transformers.models.detr.image_processing_detr.get_numpy_to_framework_fn
def get_numpy_to_framework_fn(arr) -> Callable:
    """
    Returns a function that converts a numpy array to the framework of the input array.

    Args:
        arr (`np.ndarray`): The array to convert.
    """
    if isinstance(arr, np.ndarray):
        return np.array
    if is_tf_available() and is_tf_tensor(arr):
        import tensorflow as tf

        return tf.convert_to_tensor
    if is_torch_available() and is_torch_tensor(arr):
        import torch

        return torch.tensor
    if is_flax_available() and is_jax_tensor(arr):
        import jax.numpy as jnp

        return jnp.array
    raise ValueError(f"Cannot convert arrays of type {type(arr)}")


# Copied from transformers.models.detr.image_processing_detr.safe_squeeze
def safe_squeeze(arr: np.ndarray, axis: Optional[int] = None) -> np.ndarray:
    """
    Squeezes an array, but only if the axis specified has dim 1.
    """
    if axis is None:
        return arr.squeeze()

    try:
        return arr.squeeze(axis=axis)
    except ValueError:
        return arr


# Copied from transformers.models.detr.image_processing_detr.normalize_annotation
def normalize_annotation(annotation: Dict, image_size: Tuple[int, int]) -> Dict:
    image_height, image_width = image_size
    norm_annotation = {}
    for key, value in annotation.items():
        if key == "boxes":
            boxes = value
            boxes = corners_to_center_format(boxes)
            boxes /= np.asarray([image_width, image_height, image_width, image_height], dtype=np.float32)
            norm_annotation[key] = boxes
        else:
            norm_annotation[key] = value
    return norm_annotation


# Copied from transformers.models.detr.image_processing_detr.max_across_indices
def max_across_indices(values: Iterable[Any]) -> List[Any]:
    """
    Return the maximum value across all indices of an iterable of values.
    """
    return [max(values_i) for values_i in zip(*values)]


# Copied from transformers.models.detr.image_processing_detr.make_pixel_mask
def make_pixel_mask(
    image: np.ndarray, output_size: Tuple[int, int], input_data_format: Optional[Union[str, ChannelDimension]] = None
) -> np.ndarray:
    """
    Make a pixel mask for the image, where 1 indicates a valid pixel and 0 indicates padding.

    Args:
        image (`np.ndarray`):
            Image to make the pixel mask for.
        output_size (`Tuple[int, int]`):
            Output size of the mask.
    """
    input_height, input_width = get_image_size(image, channel_dim=input_data_format)
    mask = np.zeros(output_size, dtype=np.int64)
    mask[:input_height, :input_width] = 1
    return mask


# Copied from transformers.models.detr.image_processing_detr.convert_coco_poly_to_mask
def convert_coco_poly_to_mask(segmentations, height: int, width: int) -> np.ndarray:
    """
    Convert a COCO polygon annotation to a mask.

    Args:
        segmentations (`List[List[float]]`):
            List of polygons, each polygon represented by a list of x-y coordinates.
        height (`int`):
            Height of the mask.
        width (`int`):
            Width of the mask.
    """
    try:
        from pycocotools import mask as coco_mask
    except ImportError:
        raise ImportError("Pycocotools is not installed in your environment.")
src/transformers/models/deta/image_processing_deta.py:95:        max_original_size = float(max((height, width)))
src/transformers/models/deta/image_processing_deta.py:96:        if max_original_size / min_original_size * size > max_size:
src/transformers/models/deta/image_processing_deta.py:97:            size = int(round(max_size * min_original_size / max_original_size))
src/transformers/models/detr/image_processing_detr.py:100:        max_original_size = float(max((height, width)))
src/transformers/models/detr/image_processing_detr.py:101:        if max_original_size / min_original_size * size > max_size:
src/transformers/models/detr/image_processing_detr.py:102:            size = int(round(max_size * min_original_size / max_original_size))
src/transformers/models/yolos/image_processing_yolos.py:118:        max_original_size = float(max((height, width)))
src/transformers/models/yolos/image_processing_yolos.py:119:        if max_original_size / min_original_size * size > max_size:
src/transformers/models/yolos/image_processing_yolos.py:120:            size = int(round(max_size * min_original_size / max_original_size))
src/transformers/models/conditional_detr/image_processing_conditional_detr.py:103:        max_original_size = float(max((height, width)))
src/transformers/models/conditional_detr/image_processing_conditional_detr.py:104:        if max_original_size / min_original_size * size > max_size:
src/transformers/models/conditional_detr/image_processing_conditional_detr.py:105:            size = int(round(max_size * min_original_size / max_original_size))
src/transformers/models/deformable_detr/image_processing_deformable_detr.py:101:        max_original_size = float(max((height, width)))
src/transformers/models/deformable_detr/image_processing_deformable_detr.py:102:        if max_original_size / min_original_size * size > max_size:
src/transformers/models/deformable_detr/image_processing_deformable_detr.py:103:            size = int(round(max_size * min_original_size / max_original_size))

~~~

**Result 2**

~~~
exit code 0, 12.0s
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


import json
import pathlib
import unittest

from transformers.testing_utils import require_torch, require_vision, slow
from transformers.utils import is_torch_available, is_vision_available

from ...test_image_processing_common import AnnotationFormatTestMixin, ImageProcessingTestMixin, prepare_image_inputs


if is_torch_available():
    import torch

if is_vision_available():
    from PIL import Image

    from transformers import YolosImageProcessor


class YolosImageProcessingTester(unittest.TestCase):
    def __init__(
        self,
        parent,
        batch_size=7,
        num_channels=3,
        min_resolution=30,
        max_resolution=400,
        do_resize=True,
        size=None,
        do_normalize=True,
        image_mean=[0.5, 0.5, 0.5],
        image_std=[0.5, 0.5, 0.5],
        do_rescale=True,
        rescale_factor=1 / 255,
        do_pad=True,
    ):
        # by setting size["longest_edge"] > max_resolution we're effectively not testing this :p
        size = size if size is not None else {"shortest_edge": 18, "longest_edge": 1333}
        self.parent = parent
        self.batch_size = batch_size
        self.num_channels = num_channels
        self.min_resolution = min_resolution
        self.max_resolution = max_resolution
        self.do_resize = do_resize
        self.size = size
        self.do_normalize = do_normalize
        self.image_mean = image_mean
        self.image_std = image_std
        self.do_rescale = do_rescale
        self.rescale_factor = rescale_factor
        self.do_pad = do_pad

    def prepare_image_processor_dict(self):
        return {
            "do_resize": self.do_resize,
            "size": self.size,
            "do_normalize": self.do_normalize,
            "image_mean": self.image_mean,
            "image_std": self.image_std,
            "do_rescale": self.do_rescale,
            "rescale_factor": self.rescale_factor,
            "do_pad": self.do_pad,
        }

    def get_expected_values(self, image_inputs, batched=False):
        """
        This function computes the expected height and width when providing images to YolosImageProcessor,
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

    def expected_output_image_shape(self, images):
        height, width = self.get_expected_values(images, batched=True)
        return self.num_channels, height, width

    def prepare_image_inputs(self, equal_resolution=False, numpify=False, torchify=False):
        return prepare_image_inputs(
            batch_size=self.batch_size,
            num_channels=self.num_channels,
            min_resolution=self.min_resolution,
            max_resolution=self.max_resolution,
            equal_resolution=equal_resolution,
            numpify=numpify,
            torchify=torchify,
        )


@require_torch
@require_vision
class YolosImageProcessingTest(AnnotationFormatTestMixin, ImageProcessingTestMixin, unittest.TestCase):
    image_processing_class = YolosImageProcessor if is_vision_available() else None

    def setUp(self):
        self.image_processor_tester = YolosImageProcessingTester(self)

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
        self.assertEqual(image_processor.size, {"shortest_edge": 18, "longest_edge": 1333})
        self.assertEqual(image_processor.do_pad, True)

        image_processor = self.image_processing_class.from_dict(
            self.image_processor_dict, size=42, max_size=84, pad_and_return_pixel_mask=False
        )
        self.assertEqual(image_processor.size, {"shortest_edge": 42, "longest_edge": 84})
        self.assertEqual(image_processor.do_pad, False)

    def test_equivalence_padding(self):
        # Initialize image_processings
        image_processing_1 = self.image_processing_class(**self.image_processor_dict)
        image_processing_2 = self.image_processing_class(do_resize=False, do_normalize=False, do_rescale=False)
        # create random PyTorch tensors
        image_inputs = self.image_processor_tester.prepare_image_inputs(equal_resolution=False, torchify=True)
        for image in image_inputs:
            self.assertIsInstance(image, torch.Tensor)

        # Test whether the method "pad" and calling the image processor return the same tensors
        encoded_images_with_method = image_processing_1.pad(image_inputs, return_tensors="pt")
        encoded_images = image_processing_2(image_inputs, return_tensors="pt")

        self.assertTrue(
            torch.allclose(encoded_images_with_method["pixel_values"], encoded_images["pixel_values"], atol=1e-4)
        )

    @slow
    def test_call_pytorch_with_coco_detection_annotations(self):
        # prepare image and target
        image = Image.open("./tests/fixtures/tests_samples/COCO/000000039769.png")
        with open("./tests/fixtures/tests_samples/COCO/coco_annotations.txt", "r") as f:
            target = json.loads(f.read())

        target = {"image_id": 39769, "annotations": target}

        # encode them
        image_processing = YolosImageProcessor.from_pretrained("hustvl/yolos-small")
        encoding = image_processing(images=image, annotations=target, return_tensors="pt")

        # verify pixel values
        expected_shape = torch.Size([1, 3, 800, 1066])
        self.assertEqual(encoding["pixel_values"].shape, expected_shape)

        expected_slice = torch.tensor([0.2796, 0.3138, 0.3481])
        self.assertTrue(torch.allclose(encoding["pixel_values"][0, 0, 0, :3], expected_slice, atol=1e-4))

        # verify area
        expected_area = torch.tensor([5887.9600, 11250.2061, 489353.8438, 837122.7500, 147967.5156, 165732.3438])
        self.assertTrue(torch.allclose(encoding["labels"][0]["area"], expected_area))
        # verify boxes
        expected_boxes_shape = torch.Size([6, 4])
        self.assertEqual(encoding["labels"][0]["boxes"].shape, expected_boxes_shape)
        expected_boxes_slice = torch.tensor([0.5503, 0.2765, 0.0604, 0.2215])
        self.assertTrue(torch.allclose(encoding["labels"][0]["boxes"][0], expected_boxes_slice, atol=1e-3))
        # verify image_id
        expected_image_id = torch.tensor([39769])
        self.assertTrue(torch.allclose(encoding["labels"][0]["image_id"], expected_image_id))
        # verify is_crowd
        expected_is_crowd = torch.tensor([0, 0, 0, 0, 0, 0])
        self.assertTrue(torch.allclose(encoding["labels"][0]["iscrowd"], expected_is_crowd))
        # verify class_labels
        expected_class_labels = torch.tensor([75, 75, 63, 65, 17, 17])
        self.assertTrue(torch.allclose(encoding["labels"][0]["class_labels"], expected_class_labels))
        # verify orig_size
        expected_orig_size = torch.tensor([480, 640])
        self.assertTrue(torch.allclose(encoding["labels"][0]["orig_size"], expected_orig_size))
        # verify size
        expected_size = torch.tensor([800, 1066])
        self.assertTrue(torch.allclose(encoding["labels"][0]["size"], expected_size))

    @slow
    def test_call_pytorch_with_coco_panoptic_annotations(self):
        # prepare image, target and masks_path
        image = Image.open("./tests/fixtures/tests_samples/COCO/000000039769.png")
        with open("./tests/fixtures/tests_samples/COCO/coco_panoptic_annotations.txt", "r") as f:
            target = json.loads(f.read())

        target = {"file_name": "000000039769.png", "image_id": 39769, "segments_info": target}

        masks_path = pathlib.Path("./tests/fixtures/tests_samples/COCO/coco_panoptic")

        # encode them
        image_processing = YolosImageProcessor(format="coco_panoptic")
        encoding = image_processing(images=image, annotations=target, masks_path=masks_path, return_tensors="pt")

        # verify pixel values
        expected_shape = torch.Size([1, 3, 800, 1066])
        self.assertEqual(encoding["pixel_values"].shape, expected_shape)

        expected_slice = torch.tensor([0.2796, 0.3138, 0.3481])
        self.assertTrue(torch.allclose(encoding["pixel_values"][0, 0, 0, :3], expected_slice, atol=1e-4))

        # verify area
        expected_area = torch.tensor([147979.6875, 165527.0469, 484638.5938, 11292.9375, 5879.6562, 7634.1147])
        self.assertTrue(torch.allclose(encoding["labels"][0]["area"], expected_area))
        # verify boxes
        expected_boxes_shape = torch.Size([6, 4])
        self.assertEqual(encoding["labels"][0]["boxes"].shape, expected_boxes_shape)
        expected_boxes_slice = torch.tensor([0.2625, 0.5437, 0.4688, 0.8625])
        self.assertTrue(torch.allclose(encoding["labels"][0]["boxes"][0], expected_boxes_slice, atol=1e-3))
        # verify image_id
        expected_image_id = torch.tensor([39769])
        self.assertTrue(torch.allclose(encoding["labels"][0]["image_id"], expected_image_id))
        # verify is_crowd
        expected_is_crowd = torch.tensor([0, 0, 0, 0, 0, 0])
        self.assertTrue(torch.allclose(encoding["labels"][0]["iscrowd"], expected_is_crowd))
        # verify class_labels
        expected_class_labels = torch.tensor([17, 17, 63, 75, 75, 93])
        self.assertTrue(torch.allclose(encoding["labels"][0]["class_labels"], expected_class_labels))
        # verify masks
        expected_masks_sum = 822873
        self.assertEqual(encoding["labels"][0]["masks"].sum().item(), expected_masks_sum)
        # verify orig_size
        expected_orig_size = torch.tensor([480, 640])
        self.assertTrue(torch.allclose(encoding["labels"][0]["orig_size"], expected_orig_size))
        # verify size
        expected_size = torch.tensor([800, 1066])
        self.assertTrue(torch.allclose(encoding["labels"][0]["size"], expected_size))
1a585c122 Remove warning when Annotion enum is created (#28048)
7e35f3707 Fix a couple of typos and add an illustrative test (#26941)
facc66457 Keypoints 0.0 are confusing ../transformers/models/detr/image_processing_detr.py which are fixed (#26250)
f3c1a172b Fixing docstring in get_resize_output_image_size function (#27191)
40ea9ab2a Add many missing spaces in adjacent strings (#26751)
1b2381c46 ImageProcessor - check if input pixel values between 0-255 (#25688)
e50c9253f YOLOS - reset default return_pixel_mask value (#25559)
6bca43bb9 Input data format (#25464)
/testbed/src/transformers/__init__.py

~~~

**Assistant**

~~~
The faulty helper lives in DETR and is copied into YOLOS, DETA, Conditional DETR and Deformable DETR. I'll check the other `longest_edge`/`max_size` implementations and how the siblings are tested.
~~~

#### 3. bash

~~~
cd /testbed; grep -rn -B1 "def get_size_with_aspect_ratio" src/transformers/models; grep -rln "get_size_with_aspect_ratio\|max_size" src/transformers --include=*.py; grep -n "def get_resize_output_image_size" -A75 src/transformers/image_transforms.py; for m in vilt bridgetower; do grep -n "def get_resize_output_image_size" -A35 src/transformers/models/$m/image_processing_$m.py; done; grep -rn "def test_.*\(max_size\|longest\|aspect\|resize\)" tests --include=test_image*
~~~

**Result 3**

~~~
exit code 0, 0.5s
src/transformers/models/deta/image_processing_deta.py-79-# Copied from transformers.models.detr.image_processing_detr.get_size_with_aspect_ratio
src/transformers/models/deta/image_processing_deta.py:80:def get_size_with_aspect_ratio(image_size, size, max_size=None) -> Tuple[int, int]:
--
src/transformers/models/detr/image_processing_detr.py-84-
src/transformers/models/detr/image_processing_detr.py:85:def get_size_with_aspect_ratio(image_size, size, max_size=None) -> Tuple[int, int]:
--
src/transformers/models/yolos/image_processing_yolos.py-102-# Copied from transformers.models.detr.image_processing_detr.get_size_with_aspect_ratio
src/transformers/models/yolos/image_processing_yolos.py:103:def get_size_with_aspect_ratio(image_size, size, max_size=None) -> Tuple[int, int]:
--
src/transformers/models/conditional_detr/image_processing_conditional_detr.py-87-# Copied from transformers.models.detr.image_processing_detr.get_size_with_aspect_ratio
src/transformers/models/conditional_detr/image_processing_conditional_detr.py:88:def get_size_with_aspect_ratio(image_size, size, max_size=None) -> Tuple[int, int]:
--
src/transformers/models/deformable_detr/image_processing_deformable_detr.py-85-# Copied from transformers.models.detr.image_processing_detr.get_size_with_aspect_ratio
src/transformers/models/deformable_detr/image_processing_deformable_detr.py:86:def get_size_with_aspect_ratio(image_size, size, max_size=None) -> Tuple[int, int]:
src/transformers/models/deta/image_processing_deta.py
src/transformers/models/deprecated/transfo_xl/tokenization_transfo_xl.py
src/transformers/models/tvp/image_processing_tvp.py
src/transformers/models/mask2former/convert_mask2former_original_pytorch_checkpoint_to_pytorch.py
src/transformers/models/mask2former/image_processing_mask2former.py
src/transformers/models/mask2former/modeling_mask2former.py
src/transformers/models/oneformer/modeling_oneformer.py
src/transformers/models/oneformer/image_processing_oneformer.py
src/transformers/models/oneformer/convert_to_hf_oneformer.py
src/transformers/models/detr/image_processing_detr.py
src/transformers/models/detr/modeling_detr.py
src/transformers/models/owlvit/image_processing_owlvit.py
src/transformers/models/sam/image_processing_sam.py
src/transformers/models/yolos/image_processing_yolos.py
src/transformers/models/yolos/modeling_yolos.py
src/transformers/models/bridgetower/image_processing_bridgetower.py
src/transformers/models/maskformer/convert_maskformer_original_pytorch_checkpoint_to_pytorch.py
src/transformers/models/maskformer/image_processing_maskformer.py
src/transformers/models/maskformer/modeling_maskformer.py
src/transformers/models/table_transformer/convert_table_transformer_to_hf_no_timm.py
src/transformers/models/table_transformer/convert_table_transformer_to_hf.py
src/transformers/models/table_transformer/modeling_table_transformer.py
src/transformers/models/conditional_detr/modeling_conditional_detr.py
src/transformers/models/conditional_detr/image_processing_conditional_detr.py
src/transformers/models/vilt/image_processing_vilt.py
src/transformers/models/deformable_detr/modeling_deformable_detr.py
src/transformers/models/deformable_detr/image_processing_deformable_detr.py
src/transformers/image_utils.py
src/transformers/image_transforms.py
src/transformers/image_processing_utils.py
209:def get_resize_output_image_size(
210-    input_image: np.ndarray,
211-    size: Union[int, Tuple[int, int], List[int], Tuple[int]],
212-    default_to_square: bool = True,
213-    max_size: Optional[int] = None,
214-    input_data_format: Optional[Union[str, ChannelDimension]] = None,
215-) -> tuple:
216-    """
217-    Find the target (height, width) dimension of the output image after resizing given the input image and the desired
218-    size.
219-
220-    Args:
221-        input_image (`np.ndarray`):
222-            The image to resize.
223-        size (`int` or `Tuple[int, int]` or List[int] or Tuple[int]):
224-            The size to use for resizing the image. If `size` is a sequence like (h, w), output size will be matched to
225-            this.
226-
227-            If `size` is an int and `default_to_square` is `True`, then image will be resized to (size, size). If
228-            `size` is an int and `default_to_square` is `False`, then smaller edge of the image will be matched to this
229-            number. i.e, if height > width, then image will be rescaled to (size * height / width, size).
230-        default_to_square (`bool`, *optional*, defaults to `True`):
231-            How to convert `size` when it is a single int. If set to `True`, the `size` will be converted to a square
232-            (`size`,`size`). If set to `False`, will replicate
233-            [`torchvision.transforms.Resize`](https://pytorch.org/vision/stable/transforms.html#torchvision.transforms.Resize)
234-            with support for resizing only the smallest edge and providing an optional `max_size`.
235-        max_size (`int`, *optional*):
236-            The maximum allowed for the longer edge of the resized image: if the longer edge of the image is greater
237-            than `max_size` after being resized according to `size`, then the image is resized again so that the longer
238-            edge is equal to `max_size`. As a result, `size` might be overruled, i.e the smaller edge may be shorter
239-            than `size`. Only used if `default_to_square` is `False`.
240-        input_data_format (`ChannelDimension`, *optional*):
241-            The channel dimension format of the input image. If unset, will use the inferred format from the input.
242-
243-    Returns:
244-        `tuple`: The target (height, width) dimension of the output image after resizing.
245-    """
246-    if isinstance(size, (tuple, list)):
247-        if len(size) == 2:
248-            return tuple(size)
249-        elif len(size) == 1:
250-            # Perform same logic as if size was an int
251-            size = size[0]
252-        else:
253-            raise ValueError("size must have 1 or 2 elements if it is a list or tuple")
254-
255-    if default_to_square:
256-        return (size, size)
257-
258-    height, width = get_image_size(input_image, input_data_format)
259-    short, long = (width, height) if width <= height else (height, width)
260-    requested_new_short = size
261-
262-    new_short, new_long = requested_new_short, int(requested_new_short * long / short)
263-
264-    if max_size is not None:
265-        if max_size <= requested_new_short:
266-            raise ValueError(
267-                f"max_size = {max_size} must be strictly greater than the requested "
268-                f"size for the smaller edge size = {size}"
269-            )
270-        if new_long > max_size:
271-            new_short, new_long = int(max_size * new_short / new_long), max_size
272-
273-    return (new_long, new_short) if width <= height else (new_short, new_long)
274-
275-
276-def resize(
277-    image: np.ndarray,
278-    size: Tuple[int, int],
279-    resample: "PILImageResampling" = None,
280-    reducing_gap: Optional[int] = None,
281-    data_format: Optional[ChannelDimension] = None,
282-    return_numpy: bool = True,
283-    input_data_format: Optional[Union[str, ChannelDimension]] = None,
284-) -> np.ndarray:
89:def get_resize_output_image_size(
90-    input_image: np.ndarray,
91-    shorter: int = 800,
92-    longer: int = 1333,
93-    size_divisor: int = 32,
94-    input_data_format: Optional[Union[str, ChannelDimension]] = None,
95-) -> Tuple[int, int]:
96-    input_height, input_width = get_image_size(input_image, input_data_format)
97-    min_size, max_size = shorter, longer
98-
99-    scale = min_size / min(input_height, input_width)
100-
101-    if input_height < input_width:
102-        new_height = min_size
103-        new_width = scale * input_width
104-    else:
105-        new_height = scale * input_height
106-        new_width = min_size
107-
108-    if max(new_height, new_width) > max_size:
109-        scale = max_size / max(new_height, new_width)
110-        new_height = scale * new_height
111-        new_width = scale * new_width
112-
113-    new_height, new_width = int(new_height + 0.5), int(new_width + 0.5)
114-    new_height = new_height // size_divisor * size_divisor
115-    new_width = new_width // size_divisor * size_divisor
116-
117-    return new_height, new_width
118-
119-
120-class ViltImageProcessor(BaseImageProcessor):
121-    r"""
122-    Constructs a ViLT image processor.
123-
124-    Args:
92:def get_resize_output_image_size(
93-    input_image: np.ndarray,
94-    shorter: int = 800,
95-    longer: int = 1333,
96-    size_divisor: int = 32,
97-    input_data_format: Optional[Union[str, ChannelDimension]] = None,
98-) -> Tuple[int, int]:
99-    input_height, input_width = get_image_size(input_image, input_data_format)
100-    min_size, max_size = shorter, longer
101-
102-    scale = min_size / min(input_height, input_width)
103-
104-    if input_height < input_width:
105-        new_height = min_size
106-        new_width = scale * input_width
107-    else:
108-        new_height = scale * input_height
109-        new_width = min_size
110-
111-    if max(new_height, new_width) > max_size:
112-        scale = max_size / max(new_height, new_width)
113-        new_height = scale * new_height
114-        new_width = scale * new_width
115-
116-    new_height, new_width = int(new_height + 0.5), int(new_width + 0.5)
117-    new_height = new_height // size_divisor * size_divisor
118-    new_width = new_width // size_divisor * size_divisor
119-
120-    return new_height, new_width
121-
122-
123-class BridgeTowerImageProcessor(BaseImageProcessor):
124-    r"""
125-    Constructs a BridgeTower image processor.
126-
127-    Args:
tests/models/fuyu/test_image_processing_fuyu.py:49:    def test_scale_to_target_aspect_ratio(self):
tests/utils/test_image_utils.py:267:    def test_resize_image_and_array(self):
tests/utils/test_image_utils.py:292:    def test_resize_image_and_array_non_default_to_square(self):
tests/utils/test_image_utils.py:344:    def test_resize_tensor(self):
tests/test_image_transforms.py:193:    def test_get_resize_output_image_size(self):
tests/test_image_transforms.py:247:    def test_resize(self):

~~~

#### 4. bash

~~~
cd /testbed; for m in detr deta conditional_detr deformable_detr; do echo "== $m"; grep -n "def test_\|@slow\|^    from\|^    import\|image_processing_class = " tests/models/$m/test_image_processing_$m.py; done; sed -n 95,155p tests/models/deta/test_image_processing_deta.py; sed -n 130,215p tests/test_image_processing_common.py; sed -n 80,125p src/transformers/models/detr/image_processing_detr.py; git log --oneline -4 -- tests/models/deta/test_image_processing_deta.py
~~~

**Result 4**

~~~
exit code 0, 0.7s
== detr
28:    import torch
31:    from PIL import Image
33:    from transformers import DetrImageProcessor
131:    image_processing_class = DetrImageProcessor if is_vision_available() else None
140:    def test_image_processor_properties(self):
151:    def test_image_processor_from_dict_with_kwargs(self):
162:    def test_should_raise_if_annotation_format_invalid(self):
184:    def test_valid_coco_detection_annotations(self):
219:    @slow
220:    def test_call_pytorch_with_coco_detection_annotations(self):
263:    @slow
264:    def test_call_pytorch_with_coco_panoptic_annotations(self):
== deta
28:    import torch
31:    from PIL import Image
33:    from transformers import DetaImageProcessor
131:    image_processing_class = DetaImageProcessor if is_vision_available() else None
140:    def test_image_processor_properties(self):
150:    def test_image_processor_from_dict_with_kwargs(self):
155:    @slow
156:    def test_call_pytorch_with_coco_detection_annotations(self):
199:    @slow
200:    def test_call_pytorch_with_coco_panoptic_annotations(self):
== conditional_detr
28:    import torch
31:    from PIL import Image
33:    from transformers import ConditionalDetrImageProcessor
131:    image_processing_class = ConditionalDetrImageProcessor if is_vision_available() else None
140:    def test_image_processor_properties(self):
148:    def test_image_processor_from_dict_with_kwargs(self):
159:    @slow
160:    def test_call_pytorch_with_coco_detection_annotations(self):
203:    @slow
204:    def test_call_pytorch_with_coco_panoptic_annotations(self):
== deformable_detr
28:    import torch
31:    from PIL import Image
33:    from transformers import DeformableDetrImageProcessor
131:    image_processing_class = DeformableDetrImageProcessor if is_vision_available() else None
140:    def test_image_processor_properties(self):
150:    def test_image_processor_from_dict_with_kwargs(self):
161:    @slow
162:    def test_call_pytorch_with_coco_detection_annotations(self):
205:    @slow
206:    def test_call_pytorch_with_coco_panoptic_annotations(self):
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

    def expected_output_image_shape(self, images):
        height, width = self.get_expected_values(images, batched=True)
        return self.num_channels, height, width

    def prepare_image_inputs(self, equal_resolution=False, numpify=False, torchify=False):
        return prepare_image_inputs(
            batch_size=self.batch_size,
            num_channels=self.num_channels,
            min_resolution=self.min_resolution,
            max_resolution=self.max_resolution,
            equal_resolution=equal_resolution,
            numpify=numpify,
            torchify=torchify,
        )


@require_torch
@require_vision
class DetaImageProcessingTest(AnnotationFormatTestMixin, ImageProcessingTestMixin, unittest.TestCase):
    image_processing_class = DetaImageProcessor if is_vision_available() else None

    def setUp(self):
        self.image_processor_tester = DetaImageProcessingTester(self)

    @property
    def image_processor_dict(self):
        return self.image_processor_tester.prepare_image_processor_dict()

    def test_image_processor_properties(self):
        image_processing = self.image_processing_class(**self.image_processor_dict)
        self.assertTrue(hasattr(image_processing, "image_mean"))
        self.assertTrue(hasattr(image_processing, "image_std"))
        self.assertTrue(hasattr(image_processing, "do_normalize"))
        self.assertTrue(hasattr(image_processing, "do_resize"))
        self.assertTrue(hasattr(image_processing, "do_rescale"))
        self.assertTrue(hasattr(image_processing, "do_pad"))
        self.assertTrue(hasattr(image_processing, "size"))

    def test_image_processor_from_dict_with_kwargs(self):
        image_processor = self.image_processing_class.from_dict(self.image_processor_dict)
        self.assertEqual(image_processor.size, {"shortest_edge": 18, "longest_edge": 1333})
        self.assertEqual(image_processor.do_pad, True)

    @slow
    test_cast_dtype = None

    def test_image_processor_to_json_string(self):
        image_processor = self.image_processing_class(**self.image_processor_dict)
        obj = json.loads(image_processor.to_json_string())
        for key, value in self.image_processor_dict.items():
            self.assertEqual(obj[key], value)

    def test_image_processor_to_json_file(self):
        image_processor_first = self.image_processing_class(**self.image_processor_dict)

        with tempfile.TemporaryDirectory() as tmpdirname:
            json_file_path = os.path.join(tmpdirname, "image_processor.json")
            image_processor_first.to_json_file(json_file_path)
            image_processor_second = self.image_processing_class.from_json_file(json_file_path)

        self.assertEqual(image_processor_second.to_dict(), image_processor_first.to_dict())

    def test_image_processor_from_and_save_pretrained(self):
        image_processor_first = self.image_processing_class(**self.image_processor_dict)

        with tempfile.TemporaryDirectory() as tmpdirname:
            saved_file = image_processor_first.save_pretrained(tmpdirname)[0]
            check_json_file_has_correct_format(saved_file)
            image_processor_second = self.image_processing_class.from_pretrained(tmpdirname)

        self.assertEqual(image_processor_second.to_dict(), image_processor_first.to_dict())

    def test_init_without_params(self):
        image_processor = self.image_processing_class()
        self.assertIsNotNone(image_processor)

    @require_torch
    @require_vision
    def test_cast_dtype_device(self):
        if self.test_cast_dtype is not None:
            # Initialize image_processor
            image_processor = self.image_processing_class(**self.image_processor_dict)

            # create random PyTorch tensors
            image_inputs = self.image_processor_tester.prepare_image_inputs(equal_resolution=False, torchify=True)

            encoding = image_processor(image_inputs, return_tensors="pt")
            # for layoutLM compatiblity
            self.assertEqual(encoding.pixel_values.device, torch.device("cpu"))
            self.assertEqual(encoding.pixel_values.dtype, torch.float32)

            encoding = image_processor(image_inputs, return_tensors="pt").to(torch.float16)
            self.assertEqual(encoding.pixel_values.device, torch.device("cpu"))
            self.assertEqual(encoding.pixel_values.dtype, torch.float16)

            encoding = image_processor(image_inputs, return_tensors="pt").to("cpu", torch.bfloat16)
            self.assertEqual(encoding.pixel_values.device, torch.device("cpu"))
            self.assertEqual(encoding.pixel_values.dtype, torch.bfloat16)

            with self.assertRaises(TypeError):
                _ = image_processor(image_inputs, return_tensors="pt").to(torch.bfloat16, "cpu")

            # Try with text + image feature
            encoding = image_processor(image_inputs, return_tensors="pt")
            encoding.update({"input_ids": torch.LongTensor([[1, 2, 3], [4, 5, 6]])})
            encoding = encoding.to(torch.float16)

            self.assertEqual(encoding.pixel_values.device, torch.device("cpu"))
            self.assertEqual(encoding.pixel_values.dtype, torch.float16)
            self.assertEqual(encoding.input_ids.dtype, torch.long)

    def test_call_pil(self):
        # Initialize image_processing
        image_processing = self.image_processing_class(**self.image_processor_dict)
        # create random PIL images
        image_inputs = self.image_processor_tester.prepare_image_inputs(equal_resolution=False)
        for image in image_inputs:
            self.assertIsInstance(image, Image.Image)

        # Test not batched input
        encoded_images = image_processing(image_inputs[0], return_tensors="pt").pixel_values
        expected_output_image_shape = self.image_processor_tester.expected_output_image_shape([image_inputs[0]])
        self.assertEqual(tuple(encoded_images.shape), (1, *expected_output_image_shape))

        # Test batched
        encoded_images = image_processing(image_inputs, return_tensors="pt").pixel_values
        expected_output_image_shape = self.image_processor_tester.expected_output_image_shape(image_inputs)
        self.assertEqual(
            tuple(encoded_images.shape), (self.image_processor_tester.batch_size, *expected_output_image_shape)
        )
logger = logging.get_logger(__name__)  # pylint: disable=invalid-name

SUPPORTED_ANNOTATION_FORMATS = (AnnotationFormat.COCO_DETECTION, AnnotationFormat.COCO_PANOPTIC)


def get_size_with_aspect_ratio(image_size, size, max_size=None) -> Tuple[int, int]:
    """
    Computes the output image size given the input image size and the desired output size.

    Args:
        image_size (`Tuple[int, int]`):
            The input image size.
        size (`int`):
            The desired output size.
        max_size (`int`, *optional*):
            The maximum allowed output size.
    """
    height, width = image_size
    if max_size is not None:
        min_original_size = float(min((height, width)))
        max_original_size = float(max((height, width)))
        if max_original_size / min_original_size * size > max_size:
            size = int(round(max_size * min_original_size / max_original_size))

    if (height <= width and height == size) or (width <= height and width == size):
        return height, width

    if width < height:
        ow = size
        oh = int(size * height / width)
    else:
        oh = size
        ow = int(size * width / height)
    return (oh, ow)


def get_resize_output_image_size(
    input_image: np.ndarray,
    size: Union[int, Tuple[int, int], List[int]],
    max_size: Optional[int] = None,
    input_data_format: Optional[Union[str, ChannelDimension]] = None,
) -> Tuple[int, int]:
    """
    Computes the output image size given the input image size and the desired output size. If the desired output size
    is a tuple or list, the output image size is returned as is. If the desired output size is an integer, the output
    image size is computed by keeping the aspect ratio of the input image size.
7e35f3707 Fix a couple of typos and add an illustrative test (#26941)
41d56ea6d Refactor image processor testers (#25450)
b324557aa Removal of deprecated vision methods and specify deprecation versions (#24570)
6f79d2644 Update quality tooling for formatting (#21480)

~~~

**Solver note**

~~~
Only the five copies of `get_size_with_aspect_ratio` need the fix, since the shared helper and the ViLT/BridgeTower versions already cap the long side. The early return is at risk too, so I'm adding tests to all five files first.


~~~

#### 5. edit

~~~
{
 "path": "/testbed/tests/models/yolos/test_image_processing_yolos.py",
 "old": "    @slow\n    def test_call_pytorch_with_coco_detection_annotations(self):\n",
 "new": "    def test_resize_max_size_respected(self):\n        image_processor = self.image_processing_class(**self.image_processor_dict)\n        size = {\"shortest_edge\": 800, \"longest_edge\": 1333}\n\n        # (input height, input width), (expected height, expected width)\n        cases = [\n            ((100, 1500), (89, 1333)),  # very thin image\n            ((1500, 100), (1333, 89)),\n            ((89, 1335), (89, 1333)),  # shortest edge already has the target size\n            ((1335, 89), (1333, 89)),\n            ((480, 640), (800, 1066)),  # longest edge isn't reached\n            ((800, 1333), (800, 1333)),\n        ]\n        for (height, width), expected_shape in cases:\n            with self.subTest(height=height, width=width):\n                image = torch.randint(0, 256, (3, height, width), dtype=torch.uint8)\n                pixel_values = image_processor(image, size=size, return_tensors=\"pt\")[\"pixel_values\"]\n                self.assertEqual(tuple(pixel_values.shape), (1, 3, *expected_shape))\n\n    @slow\n    def test_call_pytorch_with_coco_detection_annotations(self):\n"
}
~~~

**Result 5**

~~~
Edited /testbed/tests/models/yolos/test_image_processing_yolos.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "/testbed/tests/models/detr/test_image_processing_detr.py",
 "old": "    @slow\n    def test_call_pytorch_with_coco_detection_annotations(self):\n",
 "new": "    def test_resize_max_size_respected(self):\n        image_processor = self.image_processing_class(**self.image_processor_dict)\n        size = {\"shortest_edge\": 800, \"longest_edge\": 1333}\n\n        # (input height, input width), (expected height, expected width)\n        cases = [\n            ((100, 1500), (89, 1333)),  # very thin image\n            ((1500, 100), (1333, 89)),\n            ((89, 1335), (89, 1333)),  # shortest edge already has the target size\n            ((1335, 89), (1333, 89)),\n            ((480, 640), (800, 1066)),  # longest edge isn't reached\n            ((800, 1333), (800, 1333)),\n        ]\n        for (height, width), expected_shape in cases:\n            with self.subTest(height=height, width=width):\n                image = torch.randint(0, 256, (3, height, width), dtype=torch.uint8)\n                pixel_values = image_processor(image, size=size, return_tensors=\"pt\")[\"pixel_values\"]\n                self.assertEqual(tuple(pixel_values.shape), (1, 3, *expected_shape))\n\n    @slow\n    def test_call_pytorch_with_coco_detection_annotations(self):\n"
}
~~~

**Result 6**

~~~
Edited /testbed/tests/models/detr/test_image_processing_detr.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/tests/models/deta/test_image_processing_deta.py",
 "old": "    @slow\n    def test_call_pytorch_with_coco_detection_annotations(self):\n",
 "new": "    def test_resize_max_size_respected(self):\n        image_processor = self.image_processing_class(**self.image_processor_dict)\n        size = {\"shortest_edge\": 800, \"longest_edge\": 1333}\n\n        # (input height, input width), (expected height, expected width)\n        cases = [\n            ((100, 1500), (89, 1333)),  # very thin image\n            ((1500, 100), (1333, 89)),\n            ((89, 1335), (89, 1333)),  # shortest edge already has the target size\n            ((1335, 89), (1333, 89)),\n            ((480, 640), (800, 1066)),  # longest edge isn't reached\n            ((800, 1333), (800, 1333)),\n        ]\n        for (height, width), expected_shape in cases:\n            with self.subTest(height=height, width=width):\n                image = torch.randint(0, 256, (3, height, width), dtype=torch.uint8)\n                pixel_values = image_processor(image, size=size, return_tensors=\"pt\")[\"pixel_values\"]\n                self.assertEqual(tuple(pixel_values.shape), (1, 3, *expected_shape))\n\n    @slow\n    def test_call_pytorch_with_coco_detection_annotations(self):\n"
}
~~~

**Result 7**

~~~
Edited /testbed/tests/models/deta/test_image_processing_deta.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "/testbed/tests/models/conditional_detr/test_image_processing_conditional_detr.py",
 "old": "    @slow\n    def test_call_pytorch_with_coco_detection_annotations(self):\n",
 "new": "    def test_resize_max_size_respected(self):\n        image_processor = self.image_processing_class(**self.image_processor_dict)\n        size = {\"shortest_edge\": 800, \"longest_edge\": 1333}\n\n        # (input height, input width), (expected height, expected width)\n        cases = [\n            ((100, 1500), (89, 1333)),  # very thin image\n            ((1500, 100), (1333, 89)),\n            ((89, 1335), (89, 1333)),  # shortest edge already has the target size\n            ((1335, 89), (1333, 89)),\n            ((480, 640), (800, 1066)),  # longest edge isn't reached\n            ((800, 1333), (800, 1333)),\n        ]\n        for (height, width), expected_shape in cases:\n            with self.subTest(height=height, width=width):\n                image = torch.randint(0, 256, (3, height, width), dtype=torch.uint8)\n                pixel_values = image_processor(image, size=size, return_tensors=\"pt\")[\"pixel_values\"]\n                self.assertEqual(tuple(pixel_values.shape), (1, 3, *expected_shape))\n\n    @slow\n    def test_call_pytorch_with_coco_detection_annotations(self):\n"
}
~~~

**Result 8**

~~~
Edited /testbed/tests/models/conditional_detr/test_image_processing_conditional_detr.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "/testbed/tests/models/deformable_detr/test_image_processing_deformable_detr.py",
 "old": "    @slow\n    def test_call_pytorch_with_coco_detection_annotations(self):\n",
 "new": "    def test_resize_max_size_respected(self):\n        image_processor = self.image_processing_class(**self.image_processor_dict)\n        size = {\"shortest_edge\": 800, \"longest_edge\": 1333}\n\n        # (input height, input width), (expected height, expected width)\n        cases = [\n            ((100, 1500), (89, 1333)),  # very thin image\n            ((1500, 100), (1333, 89)),\n            ((89, 1335), (89, 1333)),  # shortest edge already has the target size\n            ((1335, 89), (1333, 89)),\n            ((480, 640), (800, 1066)),  # longest edge isn't reached\n            ((800, 1333), (800, 1333)),\n        ]\n        for (height, width), expected_shape in cases:\n            with self.subTest(height=height, width=width):\n                image = torch.randint(0, 256, (3, height, width), dtype=torch.uint8)\n                pixel_values = image_processor(image, size=size, return_tensors=\"pt\")[\"pixel_values\"]\n                self.assertEqual(tuple(pixel_values.shape), (1, 3, *expected_shape))\n\n    @slow\n    def test_call_pytorch_with_coco_detection_annotations(self):\n"
}
~~~

**Result 9**

~~~
Edited /testbed/tests/models/deformable_detr/test_image_processing_deformable_detr.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q -k max_size_respected tests/models/{yolos,detr,deta,conditional_detr,deformable_detr}/test_image_processing_*.py 2>&1 | grep -E \"AssertionError|^(FAILED|SUBFAIL)|Error|passed|failed\" | cut -c1-200; for m in detr deta conditional_detr deformable_detr yolos; do python - <<EOF\nimport ast\ns=open(\"src/transformers/models/$m/image_processing_$m.py\").read()\nprint(\"$m\", s.count(\"    return (oh, ow)\\n\"), s.count(\"        return height, width\\n\"))\nEOF\ndone",
 "timeout_s": 600
}
~~~

**Result 10**

~~~
exit code 0, 31.8s
E               AssertionError: Tuples differ: (1, 3, 89, 1335) != (1, 3, 89, 1333)
tests/models/yolos/test_image_processing_yolos.py:193: AssertionError
E               AssertionError: Tuples differ: (1, 3, 89, 1335) != (1, 3, 89, 1333)
tests/models/detr/test_image_processing_detr.py:236: AssertionError
E               AssertionError: Tuples differ: (1, 3, 89, 1335) != (1, 3, 89, 1333)
tests/models/deta/test_image_processing_deta.py:172: AssertionError
E               AssertionError: Tuples differ: (1, 3, 89, 1335) != (1, 3, 89, 1333)
tests/models/conditional_detr/test_image_processing_conditional_detr.py:176: AssertionError
E               AssertionError: Tuples differ: (1, 3, 89, 1335) != (1, 3, 89, 1333)
tests/models/deformable_detr/test_image_processing_deformable_detr.py:178: AssertionError
FAILED tests/models/yolos/test_image_processing_yolos.py::YolosImageProcessingTest::test_resize_max_size_respected
FAILED tests/models/detr/test_image_processing_detr.py::DetrImageProcessingTest::test_resize_max_size_respected
FAILED tests/models/deta/test_image_processing_deta.py::DetaImageProcessingTest::test_resize_max_size_respected
FAILED tests/models/conditional_detr/test_image_processing_conditional_detr.py::ConditionalDetrImageProcessingTest::test_resize_max_size_respected
FAILED tests/models/deformable_detr/test_image_processing_deformable_detr.py::DeformableDetrImageProcessingTest::test_resize_max_size_respected
5 failed, 73 deselected, 3 warnings in 12.27s
detr 1 1
deta 1 1
conditional_detr 1 1
deformable_detr 1 1
yolos 1 1

~~~

**Solver note**

~~~
The tests reproduce the issue's shape, (89, 1335): the short edge rounds up from 88.87 to 89, and the long edge is derived from that without a second cap. The early return is just the special case of this single capped computation.


~~~

#### 11. edit

~~~
{
 "path": "/testbed/src/transformers/models/detr/image_processing_detr.py",
 "old": "    if (height <= width and height == size) or (width <= height and width == size):\n        return height, width\n\n    if width < height:\n        ow = size\n        oh = int(size * height / width)\n    else:\n        oh = size\n        ow = int(size * width / height)\n    return (oh, ow)\n",
 "new": "    if width < height:\n        ow = size\n        oh = int(size * height / width)\n    else:\n        oh = size\n        ow = int(size * width / height)\n\n    # The shortest edge may have been rounded up, in which case the longest edge can exceed `max_size`\n    if max_size is not None:\n        oh, ow = min(oh, max_size), min(ow, max_size)\n    return (oh, ow)\n"
}
~~~

**Result 11**

~~~
Edited /testbed/src/transformers/models/detr/image_processing_detr.py (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/src/transformers/models/yolos/image_processing_yolos.py",
 "old": "    if (height <= width and height == size) or (width <= height and width == size):\n        return height, width\n\n    if width < height:\n        ow = size\n        oh = int(size * height / width)\n    else:\n        oh = size\n        ow = int(size * width / height)\n    return (oh, ow)\n",
 "new": "    if width < height:\n        ow = size\n        oh = int(size * height / width)\n    else:\n        oh = size\n        ow = int(size * width / height)\n\n    # The shortest edge may have been rounded up, in which case the longest edge can exceed `max_size`\n    if max_size is not None:\n        oh, ow = min(oh, max_size), min(ow, max_size)\n    return (oh, ow)\n"
}
~~~

**Result 12**

~~~
Edited /testbed/src/transformers/models/yolos/image_processing_yolos.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/transformers/models/deta/image_processing_deta.py",
 "old": "    if (height <= width and height == size) or (width <= height and width == size):\n        return height, width\n\n    if width < height:\n        ow = size\n        oh = int(size * height / width)\n    else:\n        oh = size\n        ow = int(size * width / height)\n    return (oh, ow)\n",
 "new": "    if width < height:\n        ow = size\n        oh = int(size * height / width)\n    else:\n        oh = size\n        ow = int(size * width / height)\n\n    # The shortest edge may have been rounded up, in which case the longest edge can exceed `max_size`\n    if max_size is not None:\n        oh, ow = min(oh, max_size), min(ow, max_size)\n    return (oh, ow)\n"
}
~~~

**Result 13**

~~~
Edited /testbed/src/transformers/models/deta/image_processing_deta.py (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/src/transformers/models/conditional_detr/image_processing_conditional_detr.py",
 "old": "    if (height <= width and height == size) or (width <= height and width == size):\n        return height, width\n\n    if width < height:\n        ow = size\n        oh = int(size * height / width)\n    else:\n        oh = size\n        ow = int(size * width / height)\n    return (oh, ow)\n",
 "new": "    if width < height:\n        ow = size\n        oh = int(size * height / width)\n    else:\n        oh = size\n        ow = int(size * width / height)\n\n    # The shortest edge may have been rounded up, in which case the longest edge can exceed `max_size`\n    if max_size is not None:\n        oh, ow = min(oh, max_size), min(ow, max_size)\n    return (oh, ow)\n"
}
~~~

**Result 14**

~~~
Edited /testbed/src/transformers/models/conditional_detr/image_processing_conditional_detr.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/transformers/models/deformable_detr/image_processing_deformable_detr.py",
 "old": "    if (height <= width and height == size) or (width <= height and width == size):\n        return height, width\n\n    if width < height:\n        ow = size\n        oh = int(size * height / width)\n    else:\n        oh = size\n        ow = int(size * width / height)\n    return (oh, ow)\n",
 "new": "    if width < height:\n        ow = size\n        oh = int(size * height / width)\n    else:\n        oh = size\n        ow = int(size * width / height)\n\n    # The shortest edge may have been rounded up, in which case the longest edge can exceed `max_size`\n    if max_size is not None:\n        oh, ow = min(oh, max_size), min(ow, max_size)\n    return (oh, ow)\n"
}
~~~

**Result 15**

~~~
Edited /testbed/src/transformers/models/deformable_detr/image_processing_deformable_detr.py (1 replacement(s)).
~~~

**Assistant**

~~~
Next: the full test files, the copy-consistency check, lint, and an old-versus-new comparison over many sizes.
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/models/{yolos,detr,deta,conditional_detr,deformable_detr}/test_image_processing_*.py 2>&1 | tail -8; python utils/check_copies.py && echo copies ok; ruff check $(git diff --name-only | grep -v setup.py); ruff format --check $(git diff --name-only| grep -v setup.py); git status --short\npython - <<'EOF'\nimport subprocess,random,re\nfrom typing import Tuple\nfrom transformers.models.detr.image_processing_detr import get_size_with_aspect_ratio as new\nsrc=subprocess.check_output([\"git\",\"show\",\"HEAD:src/transformers/models/detr/image_processing_detr.py\"],text=True)\ni=src.index(\"def get_size_with_aspect_ratio\"); ns={\"Tuple\":Tuple}\nexec(src[i:src.index(\"\\ndef \",i+5)],ns); old=ns[\"get_size_with_aspect_ratio\"]\nrandom.seed(0); bad=ch=0\nfor _ in range(500000):\n    h,w=random.randint(1,3000),random.randint(1,3000); m=random.choice([None,1333,84]); s=random.choice([18,42,800,h,w])\n    o,n=old((h,w),s,m),new((h,w),s,m)\n    e=o if m is None else tuple(min(x,m) for x in o)\n    bad+= n!=e; ch+= n!=o\nprint(\"unexpected\",bad,\"capped\",ch)\nEOF",
 "timeout_s": 900
}
~~~

**Result 16**

~~~
exit code 0, 262.2s
tests/models/detr/test_image_processing_detr.py::DetrImageProcessingTest::test_valid_coco_detection_annotations
  /usr/local/lib/python3.10/site-packages/huggingface_hub/file_download.py:945: FutureWarning: `resume_download` is deprecated and will be removed in version 1.0.0. Downloads always resume when possible. If you want to force a new download, use `force_download=True`.
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/detr/test_image_processing_detr.py::DetrImageProcessingTest::test_valid_coco_detection_annotations
1 failed, 67 passed, 10 skipped, 4 warnings in 3.68s
copies ok
10 files left unchanged
 M setup.py
 M src/transformers/models/conditional_detr/image_processing_conditional_detr.py
 M src/transformers/models/deformable_detr/image_processing_deformable_detr.py
 M src/transformers/models/deta/image_processing_deta.py
 M src/transformers/models/detr/image_processing_detr.py
 M src/transformers/models/yolos/image_processing_yolos.py
 M tests/models/conditional_detr/test_image_processing_conditional_detr.py
 M tests/models/deformable_detr/test_image_processing_deformable_detr.py
 M tests/models/deta/test_image_processing_deta.py
 M tests/models/detr/test_image_processing_detr.py
 M tests/models/yolos/test_image_processing_yolos.py
2026-12-23 09:18:56.892533: E external/local_xla/xla/stream_executor/cuda/cuda_dnn.cc:9261] Unable to register cuDNN factory: Attempting to register factory for plugin cuDNN when one has already been registered
2026-12-23 09:18:56.893359: E external/local_xla/xla/stream_executor/cuda/cuda_fft.cc:607] Unable to register cuFFT factory: Attempting to register factory for plugin cuFFT when one has already been registered
2026-12-23 09:18:56.918178: E external/local_xla/xla/stream_executor/cuda/cuda_blas.cc:1515] Unable to register cuBLAS factory: Attempting to register factory for plugin cuBLAS when one has already been registered
2026-12-23 09:18:57.845441: W tensorflow/compiler/tf2tensorrt/utils/py_utils.cc:38] TF-TRT Warning: Could not find TensorRT
unexpected 0 capped 31724

~~~

#### 17. bash

~~~
cd /testbed; python -m pytest -q tests/models/detr/test_image_processing_detr.py -k test_valid_coco 2>&1 | grep -E "^E " | tail -4
~~~

**Result 17**

~~~
exit code 0, 10.0s
E               huggingface_hub.errors.LocalEntryNotFoundError: Cannot find the requested files in the disk cache and outgoing traffic has been disabled. To enable hf.co look-ups and downloads online, set 'local_files_only' to False.
E           OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like facebook/detr-resnet-50 is not the path to a directory containing a file named preprocessor_config.json.
E           Checkout your internet connection or see how to run the library in offline mode at 'https://huggingface.co/docs/transformers/installation#offline-mode'.

~~~

**Assistant**

~~~
`YolosImageProcessor` now keeps the longest edge within `longest_edge`. An image with the issue's proportions (100x1500) comes out as (3, 89, 1333) instead of (3, 89, 1335).

**Cause:** when `longest_edge` applies, `get_size_with_aspect_ratio` works out a smaller short edge and rounds it (88.87 → 89). It then computed the long edge from that rounded value without checking the limit again. A shortcut for images whose short edge already had the target size skipped the limit too, so an 89x1335 image came back unchanged.

**Fix:** the long edge is now capped at `longest_edge` in every case, and the shortcut is gone because the normal calculation gives the same result. The function is shared by copy, so I made the same change in DETR (the original), YOLOS, DETA, Conditional DETR and Deformable DETR. The other resize helpers I checked (the shared one in `image_transforms`, ViLT and BridgeTower) already respect the limit.

**Testing:**
- **New test:** I added `test_resize_max_size_respected` to all five image processor test files. It covers thin images in both orientations, the shortcut case, and images that should not change. It failed in all five before the fix and passes now.
- **Old vs new:** across 500,000 random sizes, the output differs from the old code only where the old result went over the limit.
- **Existing tests:** all pass except `test_valid_coco_detection_annotations` in DETR, which has to download `facebook/detr-resnet-50` and there is no network here. The 10 skipped tests include the slow ones that use pretrained models. The repository's copy check and lint are clean.

**Not changed:** for extremely thin images (such as 1x5000), the short edge still rounds down to 0, as it did before.
~~~

Session completed.
