# huggingface__transformers-30934

Local evaluation result: resolved.

Submitted patch SHA-256: `bccfcbeafec51c0977cee40be7e50f542cf754a5522defa4aacb2c0cad346f8b`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; grep -n "def center_crop" -A95 src/transformers/image_transforms.py; grep -n "def test_center_crop" -A45 tests/test_image_transforms.py; grep -rn "new_height - orig_height\|ceil(.*pad\|// 2$" src/transformers --include=*image*.py --include=*feature_extr*.py --include=*processing*.py | head -40
~~~

**Result 1**

~~~
exit code 0, 0.5s
a75574554 PaliGemma - fix processor with no input text (#30916)
d502bd647 Bump requests from 2.31.0 to 2.32.0 in /examples/research_projects/decision_transformer (#30925)
8871b2615 FEAT / Trainer: LOMO optimizer support (#30178)
407:def center_crop(
408-    image: np.ndarray,
409-    size: Tuple[int, int],
410-    data_format: Optional[Union[str, ChannelDimension]] = None,
411-    input_data_format: Optional[Union[str, ChannelDimension]] = None,
412-    return_numpy: Optional[bool] = None,
413-) -> np.ndarray:
414-    """
415-    Crops the `image` to the specified `size` using a center crop. Note that if the image is too small to be cropped to
416-    the size given, it will be padded (so the returned result will always be of size `size`).
417-
418-    Args:
419-        image (`np.ndarray`):
420-            The image to crop.
421-        size (`Tuple[int, int]`):
422-            The target size for the cropped image.
423-        data_format (`str` or `ChannelDimension`, *optional*):
424-            The channel dimension format for the output image. Can be one of:
425-                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
426-                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
427-            If unset, will use the inferred format of the input image.
428-        input_data_format (`str` or `ChannelDimension`, *optional*):
429-            The channel dimension format for the input image. Can be one of:
430-                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
431-                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
432-            If unset, will use the inferred format of the input image.
433-        return_numpy (`bool`, *optional*):
434-            Whether or not to return the cropped image as a numpy array. Used for backwards compatibility with the
435-            previous ImageFeatureExtractionMixin method.
436-                - Unset: will return the same type as the input image.
437-                - `True`: will return a numpy array.
438-                - `False`: will return a `PIL.Image.Image` object.
439-    Returns:
440-        `np.ndarray`: The cropped image.
441-    """
442-    requires_backends(center_crop, ["vision"])
443-
444-    if return_numpy is not None:
445-        warnings.warn("return_numpy is deprecated and will be removed in v.4.33", FutureWarning)
446-
447-    return_numpy = True if return_numpy is None else return_numpy
448-
449-    if not isinstance(image, np.ndarray):
450-        raise ValueError(f"Input image must be of type np.ndarray, got {type(image)}")
451-
452-    if not isinstance(size, Iterable) or len(size) != 2:
453-        raise ValueError("size must have 2 elements representing the height and width of the output image")
454-
455-    if input_data_format is None:
456-        input_data_format = infer_channel_dimension_format(image)
457-    output_data_format = data_format if data_format is not None else input_data_format
458-
459-    # We perform the crop in (C, H, W) format and then convert to the output format
460-    image = to_channel_dimension_format(image, ChannelDimension.FIRST, input_data_format)
461-
462-    orig_height, orig_width = get_image_size(image, ChannelDimension.FIRST)
463-    crop_height, crop_width = size
464-    crop_height, crop_width = int(crop_height), int(crop_width)
465-
466-    # In case size is odd, (image_shape[0] + size[0]) // 2 won't give the proper result.
467-    top = (orig_height - crop_height) // 2
468-    bottom = top + crop_height
469-    # In case size is odd, (image_shape[1] + size[1]) // 2 won't give the proper result.
470-    left = (orig_width - crop_width) // 2
471-    right = left + crop_width
472-
473-    # Check if cropped area is within image boundaries
474-    if top >= 0 and bottom <= orig_height and left >= 0 and right <= orig_width:
475-        image = image[..., top:bottom, left:right]
476-        image = to_channel_dimension_format(image, output_data_format, ChannelDimension.FIRST)
477-        return image
478-
479-    # Otherwise, we may need to pad if the image is too small. Oh joy...
480-    new_height = max(crop_height, orig_height)
481-    new_width = max(crop_width, orig_width)
482-    new_shape = image.shape[:-2] + (new_height, new_width)
483-    new_image = np.zeros_like(image, shape=new_shape)
484-
485-    # If the image is too small, pad it with zeros
486-    top_pad = (new_height - orig_height) // 2
487-    bottom_pad = top_pad + orig_height
488-    left_pad = (new_width - orig_width) // 2
489-    right_pad = left_pad + orig_width
490-    new_image[..., top_pad:bottom_pad, left_pad:right_pad] = image
491-
492-    top += top_pad
493-    bottom += top_pad
494-    left += left_pad
495-    right += left_pad
496-
497-    new_image = new_image[..., max(0, top) : min(new_height, bottom), max(0, left) : min(new_width, right)]
498-    new_image = to_channel_dimension_format(new_image, output_data_format, ChannelDimension.FIRST)
499-
500-    if not return_numpy:
501-        new_image = to_pil_image(new_image)
502-
349:    def test_center_crop(self):
350-        image = np.random.randint(0, 256, (3, 224, 224))
351-
352-        # Test that exception is raised if inputs are incorrect
353-        with self.assertRaises(ValueError):
354-            center_crop(image, 10)
355-
356-        # Test result is correct - output data format is channels_first and center crop
357-        # correctly computed
358-        expected_image = image[:, 52:172, 82:142].transpose(1, 2, 0)
359-        cropped_image = center_crop(image, (120, 60), data_format="channels_last")
360-        self.assertIsInstance(cropped_image, np.ndarray)
361-        self.assertEqual(cropped_image.shape, (120, 60, 3))
362-        self.assertTrue(np.allclose(cropped_image, expected_image))
363-
364-        # Test that image is padded with zeros if crop size is larger than image size
365-        expected_image = np.zeros((300, 260, 3))
366-        expected_image[38:262, 18:242, :] = image.transpose((1, 2, 0))
367-        cropped_image = center_crop(image, (300, 260), data_format="channels_last")
368-        self.assertIsInstance(cropped_image, np.ndarray)
369-        self.assertEqual(cropped_image.shape, (300, 260, 3))
370-        self.assertTrue(np.allclose(cropped_image, expected_image))
371-
372-        # Test image with 4 channels is cropped correctly
373-        image = np.random.randint(0, 256, (224, 224, 4))
374-        expected_image = image[52:172, 82:142, :]
375-        self.assertTrue(np.allclose(center_crop(image, (120, 60), input_data_format="channels_last"), expected_image))
376-
377-    def test_center_to_corners_format(self):
378-        bbox_center = np.array([[10, 20, 4, 8], [15, 16, 3, 4]])
379-        expected = np.array([[8, 16, 12, 24], [13.5, 14, 16.5, 18]])
380-        self.assertTrue(np.allclose(center_to_corners_format(bbox_center), expected))
381-
382-        # Check that the function and inverse function are inverse of each other
383-        self.assertTrue(np.allclose(corners_to_center_format(center_to_corners_format(bbox_center)), bbox_center))
384-
385-    def test_corners_to_center_format(self):
386-        bbox_corners = np.array([[8, 16, 12, 24], [13.5, 14, 16.5, 18]])
387-        expected = np.array([[10, 20, 4, 8], [15, 16, 3, 4]])
388-        self.assertTrue(np.allclose(corners_to_center_format(bbox_corners), expected))
389-
390-        # Check that the function and inverse function are inverse of each other
391-        self.assertTrue(np.allclose(center_to_corners_format(corners_to_center_format(bbox_corners)), bbox_corners))
392-
393-    def test_rgb_to_id(self):
394-        # test list input
src/transformers/models/llava_next/image_processing_llava_next.py:476:        paste_x = (target_width - new_width) // 2
src/transformers/models/llava_next/image_processing_llava_next.py:477:        paste_y = (target_height - new_height) // 2
src/transformers/models/idefics2/image_processing_idefics2.py:415:        mid_width = width // 2
src/transformers/models/idefics2/image_processing_idefics2.py:416:        mid_height = height // 2
src/transformers/models/nougat/image_processing_nougat.py:278:        pad_top = delta_height // 2
src/transformers/models/nougat/image_processing_nougat.py:279:        pad_left = delta_width // 2
src/transformers/models/dpt/image_processing_dpt.py:273:            pad_size_left = pad_size // 2
src/transformers/models/donut/image_processing_donut.py:215:            pad_top = delta_height // 2
src/transformers/models/donut/image_processing_donut.py:216:            pad_left = delta_width // 2
src/transformers/models/fuyu/image_processing_fuyu.py:659:                            math.ceil(image_unpadded_h[batch_index, subseq_index] / patch_height) * patch_height,
src/transformers/models/fuyu/image_processing_fuyu.py:663:                            math.ceil(image_unpadded_w[batch_index, subseq_index] / patch_width) * patch_width,
src/transformers/image_utils.py:641:        top = (image_shape[0] - size[0]) // 2
src/transformers/image_utils.py:643:        left = (image_shape[1] - size[1]) // 2
src/transformers/image_utils.py:671:        top_pad = (new_shape[-2] - image_shape[0]) // 2
src/transformers/image_utils.py:673:        left_pad = (new_shape[-1] - image_shape[1]) // 2
src/transformers/image_transforms.py:467:    top = (orig_height - crop_height) // 2
src/transformers/image_transforms.py:470:    left = (orig_width - crop_width) // 2
src/transformers/image_transforms.py:486:    top_pad = (new_height - orig_height) // 2
src/transformers/image_transforms.py:488:    left_pad = (new_width - orig_width) // 2

~~~

#### 2. bash

~~~
grep -rn "def center_crop" src/transformers | head -60; grep -n "def center_crop" -A75 src/transformers/image_utils.py; grep -n "center_crop" tests/utils/*.py; python -c 'import transformers; print(transformers.__file__)'
~~~

**Result 2**

~~~
exit code 0, 6.3s
src/transformers/models/owlvit/image_processing_owlvit.py:225:    def center_crop(
src/transformers/models/bridgetower/image_processing_bridgetower.py:276:    def center_crop(
src/transformers/models/perceiver/image_processing_perceiver.py:134:    def center_crop(
src/transformers/image_utils.py:613:    def center_crop(self, image, size):
src/transformers/image_transforms.py:407:def center_crop(
src/transformers/image_processing_utils.py:630:    def center_crop(
613:    def center_crop(self, image, size):
614-        """
615-        Crops `image` to the given size using a center crop. Note that if the image is too small to be cropped to the
616-        size given, it will be padded (so the returned result has the size asked).
617-
618-        Args:
619-            image (`PIL.Image.Image` or `np.ndarray` or `torch.Tensor` of shape (n_channels, height, width) or (height, width, n_channels)):
620-                The image to resize.
621-            size (`int` or `Tuple[int, int]`):
622-                The size to which crop the image.
623-
624-        Returns:
625-            new_image: A center cropped `PIL.Image.Image` or `np.ndarray` or `torch.Tensor` of shape: (n_channels,
626-            height, width).
627-        """
628-        self._ensure_format_supported(image)
629-
630-        if not isinstance(size, tuple):
631-            size = (size, size)
632-
633-        # PIL Image.size is (width, height) but NumPy array and torch Tensors have (height, width)
634-        if is_torch_tensor(image) or isinstance(image, np.ndarray):
635-            if image.ndim == 2:
636-                image = self.expand_dims(image)
637-            image_shape = image.shape[1:] if image.shape[0] in [1, 3] else image.shape[:2]
638-        else:
639-            image_shape = (image.size[1], image.size[0])
640-
641-        top = (image_shape[0] - size[0]) // 2
642-        bottom = top + size[0]  # In case size is odd, (image_shape[0] + size[0]) // 2 won't give the proper result.
643-        left = (image_shape[1] - size[1]) // 2
644-        right = left + size[1]  # In case size is odd, (image_shape[1] + size[1]) // 2 won't give the proper result.
645-
646-        # For PIL Images we have a method to crop directly.
647-        if isinstance(image, PIL.Image.Image):
648-            return image.crop((left, top, right, bottom))
649-
650-        # Check if image is in (n_channels, height, width) or (height, width, n_channels) format
651-        channel_first = True if image.shape[0] in [1, 3] else False
652-
653-        # Transpose (height, width, n_channels) format images
654-        if not channel_first:
655-            if isinstance(image, np.ndarray):
656-                image = image.transpose(2, 0, 1)
657-            if is_torch_tensor(image):
658-                image = image.permute(2, 0, 1)
659-
660-        # Check if cropped area is within image boundaries
661-        if top >= 0 and bottom <= image_shape[0] and left >= 0 and right <= image_shape[1]:
662-            return image[..., top:bottom, left:right]
663-
664-        # Otherwise, we may need to pad if the image is too small. Oh joy...
665-        new_shape = image.shape[:-2] + (max(size[0], image_shape[0]), max(size[1], image_shape[1]))
666-        if isinstance(image, np.ndarray):
667-            new_image = np.zeros_like(image, shape=new_shape)
668-        elif is_torch_tensor(image):
669-            new_image = image.new_zeros(new_shape)
670-
671-        top_pad = (new_shape[-2] - image_shape[0]) // 2
672-        bottom_pad = top_pad + image_shape[0]
673-        left_pad = (new_shape[-1] - image_shape[1]) // 2
674-        right_pad = left_pad + image_shape[1]
675-        new_image[..., top_pad:bottom_pad, left_pad:right_pad] = image
676-
677-        top += top_pad
678-        bottom += top_pad
679-        left += left_pad
680-        right += left_pad
681-
682-        new_image = new_image[
683-            ..., max(0, top) : min(new_image.shape[-2], bottom), max(0, left) : min(new_image.shape[-1], right)
684-        ]
685-
686-        return new_image
687-
688-    def flip_channel_order(self, image):
tests/utils/test_image_utils.py:439:    def test_center_crop_image(self):
tests/utils/test_image_utils.py:446:            cropped_image = feature_extractor.center_crop(image, size)
tests/utils/test_image_utils.py:453:    def test_center_crop_array(self):
tests/utils/test_image_utils.py:461:            cropped_array = feature_extractor.center_crop(array, size)
tests/utils/test_image_utils.py:468:            cropped_image = feature_extractor.center_crop(image, size)
tests/utils/test_image_utils.py:472:    def test_center_crop_tensor(self):
tests/utils/test_image_utils.py:481:            cropped_tensor = feature_extractor.center_crop(tensor, size)
tests/utils/test_image_utils.py:488:            cropped_image = feature_extractor.center_crop(image, size)
/testbed/src/transformers/__init__.py

~~~

**Assistant**

~~~
The same padding code is duplicated in `image_utils.py`. I'll look at its tests and the per-model overrides before writing tests.
~~~

#### 3. bash

~~~
sed -n 436,500p tests/utils/test_image_utils.py; for f in owlvit bridgetower perceiver; do grep -n "def center_crop" -A55 src/transformers/models/$f/image_processing_$f.py | grep -v '^--' | tail -38; done; sed -n 14,40p src/transformers/image_transforms.py; sed -n 14,60p src/transformers/image_utils.py; grep -rn "center_crop(" src/transformers examples --include=*.py | grep -v "self.center_crop\|image_processing_" | head -20; git log --oneline -5 -S"top_pad" -- src/transformers
~~~

**Result 3**

~~~
exit code 0, 8.3s
        normalized_tensor = feature_extractor.normalize(tensor, torch.tensor(mean), torch.tensor(std))
        self.assertTrue(torch.equal(normalized_tensor, expected))

    def test_center_crop_image(self):
        feature_extractor = ImageFeatureExtractionMixin()
        image = get_random_image(16, 32)

        # Test various crop sizes: bigger on all dimensions, on one of the dimensions only and on both dimensions.
        crop_sizes = [8, (8, 64), 20, (32, 64)]
        for size in crop_sizes:
            cropped_image = feature_extractor.center_crop(image, size)
            self.assertTrue(isinstance(cropped_image, PIL.Image.Image))

            # PIL Image.size is transposed compared to NumPy or PyTorch (width first instead of height first).
            expected_size = (size, size) if isinstance(size, int) else (size[1], size[0])
            self.assertEqual(cropped_image.size, expected_size)

    def test_center_crop_array(self):
        feature_extractor = ImageFeatureExtractionMixin()
        image = get_random_image(16, 32)
        array = feature_extractor.to_numpy_array(image)

        # Test various crop sizes: bigger on all dimensions, on one of the dimensions only and on both dimensions.
        crop_sizes = [8, (8, 64), 20, (32, 64)]
        for size in crop_sizes:
            cropped_array = feature_extractor.center_crop(array, size)
            self.assertTrue(isinstance(cropped_array, np.ndarray))

            expected_size = (size, size) if isinstance(size, int) else size
            self.assertEqual(cropped_array.shape[-2:], expected_size)

            # Check result is consistent with PIL.Image.crop
            cropped_image = feature_extractor.center_crop(image, size)
            self.assertTrue(np.array_equal(cropped_array, feature_extractor.to_numpy_array(cropped_image)))

    @require_torch
    def test_center_crop_tensor(self):
        feature_extractor = ImageFeatureExtractionMixin()
        image = get_random_image(16, 32)
        array = feature_extractor.to_numpy_array(image)
        tensor = torch.tensor(array)

        # Test various crop sizes: bigger on all dimensions, on one of the dimensions only and on both dimensions.
        crop_sizes = [8, (8, 64), 20, (32, 64)]
        for size in crop_sizes:
            cropped_tensor = feature_extractor.center_crop(tensor, size)
            self.assertTrue(isinstance(cropped_tensor, torch.Tensor))

            expected_size = (size, size) if isinstance(size, int) else size
            self.assertEqual(cropped_tensor.shape[-2:], expected_size)

            # Check result is consistent with PIL.Image.crop
            cropped_image = feature_extractor.center_crop(image, size)
            self.assertTrue(torch.equal(cropped_tensor, torch.tensor(feature_extractor.to_numpy_array(cropped_image))))


@require_vision
class LoadImageTester(unittest.TestCase):
    def test_load_img_url(self):
        img = load_image(INVOICE_URL)
        img_arr = np.array(img)

        self.assertEqual(img_arr.shape, (1061, 750, 3))

    @is_flaky()
243-                image is used.
244-            input_data_format (`str` or `ChannelDimension`, *optional*):
245-                The channel dimension format of the input image. If not provided, it will be inferred.
246-        """
247-        crop_size = get_size_dict(crop_size, default_to_square=True)
248-        if "height" not in crop_size or "width" not in crop_size:
249-            raise ValueError("crop_size dictionary must contain height and width keys")
250-
251-        return center_crop(
252-            image,
253-            (crop_size["height"], crop_size["width"]),
254-            data_format=data_format,
255-            input_data_format=input_data_format,
256-            **kwargs,
257-        )
258-
259-    # Copied from transformers.models.detr.image_processing_detr.DetrImageProcessor.rescale
260-    def rescale(
261-        self,
262-        image: np.ndarray,
263-        rescale_factor: float,
264-        data_format: Optional[Union[str, ChannelDimension]] = None,
265-        input_data_format: Optional[Union[str, ChannelDimension]] = None,
266-    ) -> np.ndarray:
267-        """
268-        Rescale the image by the given factor. image = image * rescale_factor.
269-
270-        Args:
271-            image (`np.ndarray`):
272-                Image to rescale.
273-            rescale_factor (`float`):
274-                The value to use for rescaling.
275-            data_format (`str` or `ChannelDimension`, *optional*):
276-                The channel dimension format for the output image. If unset, the channel dimension format of the input
277-                image is used. Can be one of:
278-                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
279-                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
280-            input_data_format (`str` or `ChannelDimension`, *optional*):
294-                The channel dimension format of the image. If not provided, it will be the same as the input image.
295-            input_data_format (`ChannelDimension` or `str`, *optional*):
296-                The channel dimension format of the input image. If not provided, it will be inferred from the input
297-                image.
298-        """
299-        output_size = size["shortest_edge"]
300-        return center_crop(
301-            image,
302-            size=(output_size, output_size),
303-            data_format=data_format,
304-            input_data_format=input_data_format,
305-            **kwargs,
306-        )
307-
308-    # Copied from transformers.models.vilt.image_processing_vilt.ViltImageProcessor._pad_image
309-    def _pad_image(
310-        self,
311-        image: np.ndarray,
312-        output_size: Tuple[int, int],
313-        constant_values: Union[float, Iterable[float]] = 0,
314-        data_format: Optional[ChannelDimension] = None,
315-        input_data_format: Optional[Union[str, ChannelDimension]] = None,
316-    ) -> np.ndarray:
317-        """
318-        Pad an image with zeros to the given size.
319-        """
320-        input_height, input_width = get_image_size(image, channel_dim=input_data_format)
321-        output_height, output_width = output_size
322-
323-        pad_bottom = output_height - input_height
324-        pad_right = output_width - input_width
325-        padding = ((0, pad_bottom), (0, pad_right))
326-        padded_image = pad(
327-            image,
328-            padding,
329-            mode=PaddingMode.CONSTANT,
330-            constant_values=constant_values,
331-            data_format=data_format,
152-                Image to center crop.
153-            crop_size (`Dict[str, int]`):
154-                Desired output size after applying the center crop.
155-            size (`Dict[str, int]`, *optional*):
156-                Size of the image after resizing. If not provided, the self.size attribute will be used.
157-            data_format (`str` or `ChannelDimension`, *optional*):
158-                The channel dimension format of the image. If not provided, it will be the same as the input image.
159-            input_data_format (`str` or `ChannelDimension`, *optional*):
160-                The channel dimension format of the input image. If not provided, it will be inferred.
161-        """
162-        size = self.size if size is None else size
163-        size = get_size_dict(size)
164-        crop_size = get_size_dict(crop_size, param_name="crop_size")
165-
166-        height, width = get_image_size(image, channel_dim=input_data_format)
167-        min_dim = min(height, width)
168-        cropped_height = (size["height"] / crop_size["height"]) * min_dim
169-        cropped_width = (size["width"] / crop_size["width"]) * min_dim
170-        return center_crop(
171-            image,
172-            size=(cropped_height, cropped_width),
173-            data_format=data_format,
174-            input_data_format=input_data_format,
175-            **kwargs,
176-        )
177-
178-    # Copied from transformers.models.vit.image_processing_vit.ViTImageProcessor.resize with PILImageResampling.BILINEAR->PILImageResampling.BICUBIC
179-    def resize(
180-        self,
181-        image: np.ndarray,
182-        size: Dict[str, int],
183-        resample: PILImageResampling = PILImageResampling.BICUBIC,
184-        data_format: Optional[Union[str, ChannelDimension]] = None,
185-        input_data_format: Optional[Union[str, ChannelDimension]] = None,
186-        **kwargs,
187-    ) -> np.ndarray:
188-        """
189-        Resize an image to `(size["height"], size["width"])`.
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

# limitations under the License.

import base64
import os
from io import BytesIO
from typing import TYPE_CHECKING, Dict, Iterable, List, Optional, Tuple, Union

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
    logging,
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


logger = logging.get_logger(__name__)
src/transformers/image_utils.py:613:    def center_crop(self, image, size):
src/transformers/image_transforms.py:407:def center_crop(
examples/research_projects/vqgan-clip/img_processing.py:18:    img = TF.center_crop(img, output_size=2 * [target_image_size])
examples/tensorflow/image-classification/run_image_classification.py:186:def center_crop(image, size):
examples/tensorflow/image-classification/run_image_classification.py:360:        image = center_crop(image, size=image_size)
0f68a7f40 Add Pix2Struct (#21400)
5041bc351 Image transforms add center crop (#19718)
a2864a50e Improve semantic segmentation models (#14355)
1dc96a760 Add SegFormer (#14019)
090e3e689 Add center_crop to ImageFeatureExtractoMixin (#11066)

~~~

**Assistant**

~~~
The mixin's tests require the array and tensor crops to match `PIL.Image.crop`. That also settles which side gets the extra padding pixel (top/left). Tests first.
~~~

#### 4. edit

~~~
{
 "path": "tests/test_image_transforms.py",
 "old": "        self.assertTrue(np.allclose(center_crop(image, (120, 60), input_data_format=\"channels_last\"), expected_image))\n\n    def test_center_to_corners_format(self):",
 "new": "        self.assertTrue(np.allclose(center_crop(image, (120, 60), input_data_format=\"channels_last\"), expected_image))\n\n        # Test output has the requested size, whatever the parity of the image and crop sizes\n        for image_size in [(4, 4), (3, 3), (10, 10), (11, 11), (3, 4), (4, 3), (3, 11), (11, 3)]:\n            for crop_size in [(8, 8), (7, 7), (7, 8), (8, 7)]:\n                with self.subTest(image_size=image_size, crop_size=crop_size):\n                    image = np.random.randint(1, 256, (3, *image_size), dtype=np.uint8)\n                    cropped_image = center_crop(image, crop_size)\n                    self.assertEqual(cropped_image.shape, (3, *crop_size))\n\n                    # Check result is consistent with PIL.Image.crop\n                    top = (image_size[0] - crop_size[0]) // 2\n                    left = (image_size[1] - crop_size[1]) // 2\n                    pil_image = PIL.Image.fromarray(image.transpose(1, 2, 0))\n                    pil_image = pil_image.crop((left, top, left + crop_size[1], top + crop_size[0]))\n                    self.assertTrue(np.array_equal(cropped_image.transpose(1, 2, 0), np.array(pil_image)))\n\n        # Test an odd sized image is padded correctly with a channels_last output\n        image = np.random.randint(0, 256, (3, 3, 5))\n        expected_image = np.zeros((8, 8, 3))\n        expected_image[3:6, 2:7, :] = image.transpose(1, 2, 0)\n        cropped_image = center_crop(image, (8, 8), data_format=\"channels_last\")\n        self.assertEqual(cropped_image.shape, (8, 8, 3))\n        self.assertTrue(np.allclose(cropped_image, expected_image))\n\n    def test_center_to_corners_format(self):"
}
~~~

**Result 4**

~~~
Edited tests/test_image_transforms.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. edit

~~~
{
 "path": "tests/utils/test_image_utils.py",
 "old": "        crop_sizes = [8, (8, 64), 20, (32, 64)]",
 "new": "        crop_sizes = [8, (8, 64), 20, (32, 64), 21, (17, 33), (8, 35), (21, 9)]",
 "replace_all": true
}
~~~

**Result 5**

~~~
Edited tests/utils/test_image_utils.py (3 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
sed -n 15,60p tests/test_image_transforms.py; python -m pytest -q tests/test_image_transforms.py tests/utils/test_image_utils.py -k center_crop 2>&1 | tail -40
~~~

**Result 6**

~~~
exit code 0, 8.7s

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
        flip_channel_order,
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

self = <tests.utils.test_image_utils.ImageFeatureExtractionTester testMethod=test_center_crop_tensor>

    @require_torch
    def test_center_crop_tensor(self):
        feature_extractor = ImageFeatureExtractionMixin()
        image = get_random_image(16, 32)
        array = feature_extractor.to_numpy_array(image)
        tensor = torch.tensor(array)

        # Test various crop sizes: bigger on all dimensions, on one of the dimensions only and on both dimensions.
        crop_sizes = [8, (8, 64), 20, (32, 64), 21, (17, 33), (8, 35), (21, 9)]
        for size in crop_sizes:
            cropped_tensor = feature_extractor.center_crop(tensor, size)
            self.assertTrue(isinstance(cropped_tensor, torch.Tensor))

            expected_size = (size, size) if isinstance(size, int) else size
>           self.assertEqual(cropped_tensor.shape[-2:], expected_size)
E           AssertionError: torch.Size([20, 21]) != (21, 21)

tests/utils/test_image_utils.py:485: AssertionError
=============================== warnings summary ===============================
<frozen importlib._bootstrap>:241
  <frozen importlib._bootstrap>:241: DeprecationWarning: builtin type SwigPyPacked has no __module__ attribute

<frozen importlib._bootstrap>:241
  <frozen importlib._bootstrap>:241: DeprecationWarning: builtin type SwigPyObject has no __module__ attribute

../usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1373
  /usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1373: PytestConfigWarning: Unknown config option: doctest_glob

    self._warn_or_fail_if_strict(f"Unknown config option: {key}\n")

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/test_image_transforms.py::ImageTransformsTester::test_center_crop
FAILED tests/utils/test_image_utils.py::ImageFeatureExtractionTester::test_center_crop_array
FAILED tests/utils/test_image_utils.py::ImageFeatureExtractionTester::test_center_crop_tensor
3 failed, 1 passed, 52 deselected, 3 warnings in 2.00s
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute

~~~

**Assistant**

~~~
They fail for the reason in the issue, in both implementations. The fix is to round the padding up, so it cancels the floored negative crop offset exactly.
~~~

#### 7. edit

~~~
{
 "path": "src/transformers/image_transforms.py",
 "old": "    # If the image is too small, pad it with zeros\n    top_pad = (new_height - orig_height) // 2\n    bottom_pad = top_pad + orig_height\n    left_pad = (new_width - orig_width) // 2",
 "new": "    # If the image is too small, pad it with zeros. `top` and `left` are rounded down, so the padding has to be rounded\n    # up for the crop to start within the padded image when the difference between the sizes is odd.\n    top_pad = ceil((new_height - orig_height) / 2)\n    bottom_pad = top_pad + orig_height\n    left_pad = ceil((new_width - orig_width) / 2)"
}
~~~

**Result 7**

~~~
Edited src/transformers/image_transforms.py (1 replacement(s)).
~~~

#### 8. edit

~~~
{
 "path": "src/transformers/image_transforms.py",
 "old": "import warnings\nfrom typing import Iterable, List, Optional, Tuple, Union\n",
 "new": "import warnings\nfrom math import ceil\nfrom typing import Iterable, List, Optional, Tuple, Union\n"
}
~~~

**Result 8**

~~~
Edited src/transformers/image_transforms.py (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "src/transformers/image_utils.py",
 "old": "        top_pad = (new_shape[-2] - image_shape[0]) // 2\n        bottom_pad = top_pad + image_shape[0]\n        left_pad = (new_shape[-1] - image_shape[1]) // 2",
 "new": "        # `top` and `left` are rounded down, so the padding has to be rounded up for the crop to start within the padded\n        # image when the difference between the sizes is odd.\n        top_pad = ceil((new_shape[-2] - image_shape[0]) / 2)\n        bottom_pad = top_pad + image_shape[0]\n        left_pad = ceil((new_shape[-1] - image_shape[1]) / 2)"
}
~~~

#### 10. edit

~~~
{
 "path": "src/transformers/image_utils.py",
 "old": "from io import BytesIO\nfrom typing import",
 "new": "from io import BytesIO\nfrom math import ceil\nfrom typing import"
}
~~~

**Result 9**

~~~
Edited src/transformers/image_utils.py (1 replacement(s)).
~~~

**Result 10**

~~~
Edited src/transformers/image_utils.py (1 replacement(s)).
~~~

#### 11. bash

~~~
{
 "command": "python -m pytest -q tests/test_image_transforms.py tests/utils/test_image_utils.py tests/models/{clip,owlvit,bridgetower,mobilenet_v2,levit,videomae,vivit,tvp}/test_image_processing*.py 2>&1 | tail -25\npython - <<'E' 2>/dev/null\nfrom transformers.image_transforms import center_crop\nimport numpy as np\nprint([center_crop(np.ones((3,n,n)), (8,8)).shape for n in (4,10,11,3)])\nE\nruff check src/transformers/image_*.py tests/test_image_transforms.py; ruff format --check src/transformers/image_*.py tests/test_image_transforms.py tests/utils/test_image_utils.py\nsed -n 180,205p examples/tensorflow/image-classification/run_image_classification.py",
 "timeout_s": 900
}
~~~

**Result 11**

~~~
exit code 0, 21.0s
<frozen importlib._bootstrap>:241
  <frozen importlib._bootstrap>:241: DeprecationWarning: builtin type SwigPyObject has no __module__ attribute

../usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1373
  /usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1373: PytestConfigWarning: Unknown config option: doctest_glob

    self._warn_or_fail_if_strict(f"Unknown config option: {key}\n")

tests/models/videomae/test_image_processing_videomae.py::VideoMAEImageProcessingTest::test_call_numpy
  /testbed/src/transformers/feature_extraction_utils.py:142: UserWarning: Creating a tensor from a list of numpy.ndarrays is extremely slow. Please consider converting the list to a single numpy.ndarray with numpy.array() before converting to a tensor. (Triggered internally at ../torch/csrc/utils/tensor_new.cpp:278.)
    return torch.tensor(value)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_base64
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_base64_encoded_bytes
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_base64_prefix
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_exif_transpose
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_l - re...
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_la - r...
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_rgba
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_url - ...
FAILED tests/utils/test_image_utils.py::LoadImageTester::test_load_img_url_timeout
9 failed, 141 passed, 2 skipped, 4 warnings in 7.70s
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute
[(3, 8, 8), (3, 8, 8), (3, 8, 8), (3, 8, 8)]
5 files left unchanged
    ignore_mismatched_sizes: bool = field(
        default=False,
        metadata={"help": "Will enable to load a pretrained model whose head dimensions are different."},
    )


def center_crop(image, size):
    size = (size, size) if isinstance(size, int) else size
    orig_height, orig_width, _ = image.shape
    crop_height, crop_width = size
    top = (orig_height - orig_width) // 2
    left = (orig_width - crop_width) // 2
    image = tf.image.crop_to_bounding_box(image, top, left, crop_height, crop_width)
    return image


# Numpy and TensorFlow compatible version of PyTorch RandomResizedCrop. Code adapted from:
# https://pytorch.org/vision/main/_modules/torchvision/transforms/transforms.html#RandomResizedCrop
def random_crop(image, scale=(0.08, 1.0), ratio=(3.0 / 4.0, 4.0 / 3.0)):
    height, width, _ = image.shape
    area = height * width
    log_ratio = np.log(ratio)
    for _ in range(10):
        target_area = np.random.uniform(*scale) * area
        aspect_ratio = np.exp(np.random.uniform(*log_ratio))
        w = int(round(np.sqrt(target_area * aspect_ratio)))

~~~

**Assistant**

~~~
The nine remaining failures are all in `LoadImageTester`. I'll check what causes them.
~~~

#### 12. bash

~~~
python -m pytest -q tests/utils/test_image_utils.py -k LoadImageTester 2>&1 | grep -E "^E  +[a-zA-Z.]+(Error|Exception)" | cut -c1-160 | sort | uniq -c; git diff src
~~~

**Result 12**

~~~
exit code 0, 12.2s
      3 E           requests.exceptions.ConnectionError: (MaxRetryError('HTTPSConnectionPool(host=\'huggingface.co\', port=443): Max retries exceeded with url: /dataset
      4 E           requests.exceptions.ConnectionError: HTTPSConnectionPool(host='huggingface.co', port=443): Max retries exceeded with url: /datasets/hf-internal-test
      2 E           requests.exceptions.ConnectionError: HTTPSConnectionPool(host='huggingface.co', port=443): Max retries exceeded with url: /spaces/impira/docquery/re
diff --git a/src/transformers/image_transforms.py b/src/transformers/image_transforms.py
index 016fae440..0e73ddab1 100644
--- a/src/transformers/image_transforms.py
+++ b/src/transformers/image_transforms.py
@@ -14,6 +14,7 @@
 # limitations under the License.

 import warnings
+from math import ceil
 from typing import Iterable, List, Optional, Tuple, Union

 import numpy as np
@@ -482,10 +483,11 @@ def center_crop(
     new_shape = image.shape[:-2] + (new_height, new_width)
     new_image = np.zeros_like(image, shape=new_shape)

-    # If the image is too small, pad it with zeros
-    top_pad = (new_height - orig_height) // 2
+    # If the image is too small, pad it with zeros. `top` and `left` are rounded down, so the padding has to be rounded
+    # up for the crop to start within the padded image when the difference between the sizes is odd.
+    top_pad = ceil((new_height - orig_height) / 2)
     bottom_pad = top_pad + orig_height
-    left_pad = (new_width - orig_width) // 2
+    left_pad = ceil((new_width - orig_width) / 2)
     right_pad = left_pad + orig_width
     new_image[..., top_pad:bottom_pad, left_pad:right_pad] = image

diff --git a/src/transformers/image_utils.py b/src/transformers/image_utils.py
index aaa9e4ead..5fbad2634 100644
--- a/src/transformers/image_utils.py
+++ b/src/transformers/image_utils.py
@@ -16,6 +16,7 @@
 import base64
 import os
 from io import BytesIO
+from math import ceil
 from typing import TYPE_CHECKING, Dict, Iterable, List, Optional, Tuple, Union

 import numpy as np
@@ -668,9 +669,11 @@ class ImageFeatureExtractionMixin:
         elif is_torch_tensor(image):
             new_image = image.new_zeros(new_shape)

-        top_pad = (new_shape[-2] - image_shape[0]) // 2
+        # `top` and `left` are rounded down, so the padding has to be rounded up for the crop to start within the padded
+        # image when the difference between the sizes is odd.
+        top_pad = ceil((new_shape[-2] - image_shape[0]) / 2)
         bottom_pad = top_pad + image_shape[0]
-        left_pad = (new_shape[-1] - image_shape[1]) // 2
+        left_pad = ceil((new_shape[-1] - image_shape[1]) / 2)
         right_pad = left_pad + image_shape[1]
         new_image[..., top_pad:bottom_pad, left_pad:right_pad] = image


~~~

**Assistant**

~~~
`center_crop` now always returns the requested size. The issue's example gives `(3, 8, 8)` for all four arrays, including the 3×3 one that used to come back as `(3, 7, 7)`.

**Cause:** when the image is smaller than the crop, both the crop offset (negative here) and the padding were rounded down. If the size difference was odd, the crop started one pixel outside the padded image and that row or column was lost. So the trigger is an odd difference between image and crop size, not an odd image size as such: a 4×4 image cropped to 7×7 failed too.

**Fix:** the padding is now rounded up, in two places:
- `center_crop` in `src/transformers/image_transforms.py`, which the image processors use.
- `ImageFeatureExtractionMixin.center_crop` in `src/transformers/image_utils.py`, which had the same bug for NumPy arrays and torch tensors.

With an odd difference, the extra zero row or column goes on the top or left. This matches `PIL.Image.crop`, which the existing mixin tests already require. Even differences and plain crops give the same output as before.

**Tests:** I extended the existing `center_crop` tests with odd and even size combinations, mixed pad-and-crop cases, exact pixel placement against PIL, and channels-last output. They failed before the fix and pass now, as do the image processor tests I ran for eight models (CLIP, OwlViT, BridgeTower and others). Nine `LoadImageTester` tests fail here only because they download images and there is no network.

**Separate bug, not changed:** the `center_crop` helper in `examples/tensorflow/image-classification/run_image_classification.py` computes `top` from `orig_height - orig_width`, where `crop_height` looks intended.
~~~

Session completed.
