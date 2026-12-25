# huggingface__transformers-28398

Local evaluation result: resolved.

Submitted patch SHA-256: `050cbb2c4b4da8d6eabe22729e25d1e2f8659bcce3f5e420bc510c53dcd7d073`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short; grep -rn "repo_path\|class_info_file\|prepare_metadata" --include=*.py --include=*.md . | grep -v "^./build"; python -c 'import transformers; print(transformers.__file__)'
~~~

#### 2. bash

~~~
sed -n 15,75p src/transformers/models/oneformer/image_processing_oneformer.py; sed -n 330,560p src/transformers/models/oneformer/image_processing_oneformer.py
~~~

#### 3. bash

~~~
cat tests/models/oneformer/test_image_processing_oneformer.py; sed -n 1,330p tests/models/oneformer/test_processor_oneformer.py
~~~

**Result 1**

~~~
exit code 0, 3.8s
fff8ca8e5 update docs to add the `phi-2` example (#28392)
ee2482b6f CI: limit natten version (#28432)
ffd371039 Fix number of models in README.md (#28430)
./src/transformers/models/regnet/convert_regnet_seer_10b_to_pytorch.py:259:            repo_path_or_name=save_directory / model_name,
./src/transformers/models/regnet/convert_regnet_seer_10b_to_pytorch.py:267:            repo_path_or_name=save_directory / model_name,
./src/transformers/models/regnet/convert_regnet_to_pytorch.py:205:            repo_path_or_name=save_directory / name,
./src/transformers/models/regnet/convert_regnet_to_pytorch.py:214:            repo_path_or_name=save_directory / name,
./src/transformers/models/swinv2/convert_swinv2_timm_to_pytorch.py:199:        repo_path_or_name=Path(pytorch_dump_folder_path, swinv2_name),
./src/transformers/models/deprecated/van/convert_van_to_pytorch.py:151:            repo_path_or_name=save_directory / checkpoint_name,
./src/transformers/models/deprecated/van/convert_van_to_pytorch.py:159:            repo_path_or_name=save_directory / checkpoint_name,
./src/transformers/models/resnet/convert_resnet_to_pytorch.py:110:            repo_path_or_name=save_directory / checkpoint_name,
./src/transformers/models/resnet/convert_resnet_to_pytorch.py:118:            repo_path_or_name=save_directory / checkpoint_name,
./src/transformers/models/marian/convert_marian_to_pytorch.py:281:def make_registry(repo_path="Opus-MT-train/models"):
./src/transformers/models/marian/convert_marian_to_pytorch.py:282:    if not (Path(repo_path) / "fr-en" / "README.md").exists():
./src/transformers/models/marian/convert_marian_to_pytorch.py:284:            f"repo_path:{repo_path} does not exist: "
./src/transformers/models/marian/convert_marian_to_pytorch.py:288:    for p in Path(repo_path).iterdir():
./src/transformers/models/marian/convert_marian_to_pytorch.py:298:def convert_all_sentencepiece_models(model_list=None, repo_path=None, dest_dir=Path("marian_converted")):
./src/transformers/models/marian/convert_marian_to_pytorch.py:305:        model_list: list = make_registry(repo_path=repo_path)
./src/transformers/models/marian/convert_marian_tatoeba_to_pytorch.py:288:    def parse_metadata(self, model_name, repo_path=DEFAULT_MODEL_DIR, method="best"):
./src/transformers/models/marian/convert_marian_tatoeba_to_pytorch.py:289:        p = Path(repo_path) / model_name
./src/transformers/models/oneformer/image_processing_oneformer.py:334:def prepare_metadata(repo_path, class_info_file):
./src/transformers/models/oneformer/image_processing_oneformer.py:335:    with open(hf_hub_download(repo_path, class_info_file, repo_type="dataset"), "r") as f:
./src/transformers/models/oneformer/image_processing_oneformer.py:389:        repo_path (`str`, defaults to `shi-labs/oneformer_demo`, *optional*, defaults to `"shi-labs/oneformer_demo"`):
./src/transformers/models/oneformer/image_processing_oneformer.py:391:        class_info_file (`str`, *optional*):
./src/transformers/models/oneformer/image_processing_oneformer.py:392:            JSON file containing class information for the dataset. It is stored inside on the `repo_path` dataset
./src/transformers/models/oneformer/image_processing_oneformer.py:412:        repo_path: str = "shi-labs/oneformer_demo",
./src/transformers/models/oneformer/image_processing_oneformer.py:413:        class_info_file: str = None,
./src/transformers/models/oneformer/image_processing_oneformer.py:444:        self.class_info_file = class_info_file
./src/transformers/models/oneformer/image_processing_oneformer.py:445:        self.repo_path = repo_path
./src/transformers/models/oneformer/image_processing_oneformer.py:446:        self.metadata = prepare_metadata(repo_path, class_info_file)
./src/transformers/models/oneformer/image_processing_oneformer.py:1214:            if "ade20k" in self.class_info_file and not is_demo and "instance" in task_type:
./src/transformers/models/oneformer/convert_to_hf_oneformer.py:212:            class_info_file = "ade20k_panoptic.json"
./src/transformers/models/oneformer/convert_to_hf_oneformer.py:214:            class_info_file = "coco_panoptic.json"
./src/transformers/models/oneformer/convert_to_hf_oneformer.py:216:            class_info_file = "cityscapes_panoptic.json"
./src/transformers/models/oneformer/convert_to_hf_oneformer.py:227:            class_info_file=class_info_file,
./src/transformers/models/dit/convert_dit_unilm_to_pytorch.py:201:            repo_path_or_name=Path(pytorch_dump_folder_path, model_name),
./src/transformers/models/dit/convert_dit_unilm_to_pytorch.py:207:            repo_path_or_name=Path(pytorch_dump_folder_path, model_name),
./src/transformers/models/maskformer/convert_maskformer_original_pytorch_checkpoint_to_pytorch.py:722:            repo_path_or_name=save_directory / model_name,
./src/transformers/models/maskformer/convert_maskformer_original_pytorch_checkpoint_to_pytorch.py:727:            repo_path_or_name=save_directory / model_name,
./src/transformers/models/dpt/convert_dpt_to_pytorch.py:244:            repo_path_or_name=Path(pytorch_dump_folder_path, model_name),
./src/transformers/models/dpt/convert_dpt_to_pytorch.py:250:            repo_path_or_name=Path(pytorch_dump_folder_path, model_name),
./src/transformers/models/convnext/convert_convnext_to_pytorch.py:219:        repo_path_or_name=Path(pytorch_dump_folder_path, model_name),
./src/transformers/models/glpn/convert_glpn_to_pytorch.py:184:            repo_path_or_name=Path(pytorch_dump_folder_path, model_name),
./src/transformers/models/glpn/convert_glpn_to_pytorch.py:190:            repo_path_or_name=Path(pytorch_dump_folder_path, model_name),
./src/transformers/models/deformable_detr/convert_deformable_detr_to_pytorch.py:202:        model.push_to_hub(repo_path_or_name=model_name, organization="nielsr", commit_message="Add model")
./src/transformers/utils/hub.py:825:        repo_path_or_name = deprecated_kwargs.pop("repo_path_or_name", None)
./src/transformers/utils/hub.py:82
...[1618 characters omitted]...
eckpoint file weights.h5 in repo {repo_path_or_name}!")
./src/transformers/modeling_tf_utils.py:1378:            raise FileNotFoundError(f"Could not find checkpoint file extra_data.pickle in repo {repo_path_or_name}!")
./src/transformers/modeling_tf_utils.py:3068:        Upload the model files to the 🤗 Model Hub while synchronizing a local clone of the repo in `repo_path_or_name`.
./src/transformers/modeling_tf_utils.py:3117:        if "repo_path_or_name" in base_model_card_args:
./src/transformers/modeling_tf_utils.py:3119:                "The `repo_path_or_name` argument is deprecated and will be removed in v5 of Transformers. Use "
./src/transformers/modeling_tf_utils.py:3122:            repo_id = base_model_card_args.pop("repo_path_or_name")
./docs/source/it/add_new_model.md:748:    repo_path_or_name="brand_new_bert",
./tests/models/oneformer/test_processor_oneformer.py:44:def prepare_metadata(class_info_file, repo_path="shi-labs/oneformer_demo"):
./tests/models/oneformer/test_processor_oneformer.py:45:    with open(hf_hub_download(repo_path, class_info_file, repo_type="dataset"), "r") as f:
./tests/models/oneformer/test_processor_oneformer.py:81:        class_info_file="ade20k_panoptic.json",
./tests/models/oneformer/test_processor_oneformer.py:96:        self.class_info_file = class_info_file
./tests/models/oneformer/test_processor_oneformer.py:97:        self.metadata = prepare_metadata(class_info_file)
./tests/models/oneformer/test_processor_oneformer.py:121:            "class_info_file": self.class_info_file,
./tests/models/oneformer/test_processor_oneformer.py:471:            class_info_file="ade20k_panoptic.json",
./tests/models/oneformer/test_processor_oneformer.py:559:            class_info_file="ade20k_panoptic.json",
./tests/models/oneformer/test_processor_oneformer.py:647:            class_info_file="ade20k_panoptic.json",
./tests/models/oneformer/test_processor_oneformer.py:716:            class_info_file="ade20k_panoptic.json",
./tests/models/oneformer/test_processor_oneformer.py:750:            class_info_file="ade20k_panoptic.json",
./tests/models/oneformer/test_processor_oneformer.py:776:            class_info_file="ade20k_panoptic.json",
./tests/models/oneformer/test_image_processing_oneformer.py:41:def prepare_metadata(class_info_file, repo_path="shi-labs/oneformer_demo"):
./tests/models/oneformer/test_image_processing_oneformer.py:42:    with open(hf_hub_download(repo_path, class_info_file, repo_type="dataset"), "r") as f:
./tests/models/oneformer/test_image_processing_oneformer.py:73:        repo_path="shi-labs/oneformer_demo",
./tests/models/oneformer/test_image_processing_oneformer.py:74:        class_info_file="ade20k_panoptic.json",
./tests/models/oneformer/test_image_processing_oneformer.py:87:        self.class_info_file = class_info_file
./tests/models/oneformer/test_image_processing_oneformer.py:88:        self.metadata = prepare_metadata(class_info_file, repo_path)
./tests/models/oneformer/test_image_processing_oneformer.py:90:        self.repo_path = repo_path
./tests/models/oneformer/test_image_processing_oneformer.py:112:            "class_info_file": self.class_info_file,
./tests/models/oneformer/test_image_processing_oneformer.py:193:        self.assertTrue(hasattr(image_processor, "class_info_file"))
./tests/models/oneformer/test_image_processing_oneformer.py:195:        self.assertTrue(hasattr(image_processor, "repo_path"))
./tests/models/oneformer/test_image_processing_oneformer.py:272:            class_info_file="ade20k_panoptic.json",
./tests/models/oneformer/test_image_processing_oneformer.py:274:            repo_path="shi-labs/oneformer_demo",
./tests/models/oneformer/test_image_processing_oneformer.py:299:            class_info_file="ade20k_panoptic.json",
./tests/models/oneformer/test_image_processing_oneformer.py:301:            repo_path="shi-labs/oneformer_demo",
./tests/models/oneformer/test_image_processing_oneformer.py:320:            class_info_file="ade20k_panoptic.json",
./tests/models/oneformer/test_image_processing_oneformer.py:322:            repo_path="shi-labs/oneformer_demo",
./tests/repo_utils/test_get_test_info.py:21:git_repo_path = os.path.abspath(os.path.dirname(os.path.dirname(os.path.dirname(__file__))))
./tests/repo_utils/test_get_test_info.py:22:sys.path.append(os.path.join(git_repo_path, "utils"))
./tests/repo_utils/test_check_copies.py:24:git_repo_path = os.path.abspath(os.path.dirname(os.path.dirname(os.path.dirname(__file__))))
./tests/repo_utils/test_check_copies.py:25:sys.path.append(os.path.join(git_repo_path, "utils"))
./tests/repo_utils/test_check_copies.py:279:def patch_transformer_repo_path(new_folder):
./tests/repo_utils/test_check_copies.py:283:    old_repo_path = check_copies.REPO_PATH
./tests/repo_utils/test_check_copies.py:286:    repo_path = Path(new_folder).resolve()
./tests/repo_utils/test_check_copies.py:287:    check_copies.REPO_PATH = str(repo_path)
./tests/repo_utils/test_check_copies.py:288:    check_copies.PATH_TO_DOCS = str(repo_path / "docs" / "source" / "en")
./tests/repo_utils/test_check_copies.py:289:    check_copies.TRANSFORMERS_PATH = str(repo_path / "src" / "transformers")
./tests/repo_utils/test_check_copies.py:293:        check_copies.REPO_PATH = old_repo_path
./tests/repo_utils/test_check_copies.py:302:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_check_copies.py:315:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_check_copies.py:322:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_check_copies.py:339:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_check_copies.py:355:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_check_dummies.py:20:git_repo_path = os.path.abspath(os.path.dirname(os.path.dirname(os.path.dirname(__file__))))
./tests/repo_utils/test_check_dummies.py:21:sys.path.append(os.path.join(git_repo_path, "utils"))
./tests/repo_utils/test_check_dummies.py:28:check_dummies.PATH_TO_TRANSFORMERS = os.path.join(git_repo_path, "src", "transformers")
./tests/repo_utils/test_check_docstrings.py:21:git_repo_path = os.path.abspath(os.path.dirname(os.path.dirname(os.path.dirname(__file__))))
./tests/repo_utils/test_check_docstrings.py:22:sys.path.append(os.path.join(git_repo_path, "utils"))
./tests/repo_utils/test_tests_fetcher.py:174:def patch_transformer_repo_path(new_folder):
./tests/repo_utils/test_tests_fetcher.py:178:    old_repo_path = tests_fetcher.PATH_TO_REPO
./tests/repo_utils/test_tests_fetcher.py:186:        tests_fetcher.PATH_TO_REPO = old_repo_path
./tests/repo_utils/test_tests_fetcher.py:241:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:307:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:319:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:331:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:347:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:359:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:371:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:384:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:393:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:410:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:424:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:432:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:442:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:471:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:517:            with patch_transformer_repo_path(tmp_folder), CaptureStdout() as cs:
./tests/repo_utils/test_tests_fetcher.py:552:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:561:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:615:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:638:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:681:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:722:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:738:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:762:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:782:            with patch_transformer_repo_path(tmp_folder):
./tests/repo_utils/test_tests_fetcher.py:797:            with patch_transformer_repo_path(tmp_folder):
./examples/research_projects/wav2vec2/test_wav2vec2_deepspeed.py:22:git_repo_path = Path(__file__).resolve().parents[3] / "src"
./examples/research_projects/wav2vec2/test_wav2vec2_deepspeed.py:23:sys.path.insert(1, str(git_repo_path))
./examples/flax/conftest.py:25:git_repo_path = abspath(join(dirname(dirname(dirname(__file__))), "src"))
./examples/flax/conftest.py:26:sys.path.insert(1, git_repo_path)
./examples/pytorch/conftest.py:25:git_repo_path = abspath(join(dirname(dirname(dirname(__file__))), "src"))
./examples/pytorch/conftest.py:26:sys.path.insert(1, git_repo_path)
./conftest.py:30:git_repo_path = abspath(join(dirname(__file__), "src"))
./conftest.py:31:sys.path.insert(1, git_repo_path)
/testbed/src/transformers/__init__.py

~~~

**Result 2**

~~~
exit code 0, 0.2s
"""Image processor class for OneFormer."""

import json
import warnings
from typing import Any, Dict, Iterable, List, Optional, Set, Tuple, Union

import numpy as np
from huggingface_hub import hf_hub_download

from ...image_processing_utils import BaseImageProcessor, BatchFeature, get_size_dict
from ...image_transforms import (
    PaddingMode,
    get_resize_output_image_size,
    pad,
    rescale,
    resize,
    to_channel_dimension_format,
)
from ...image_utils import (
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
    IMAGENET_DEFAULT_MEAN,
    IMAGENET_DEFAULT_STD,
    TensorType,
    is_torch_available,
    is_torch_tensor,
    logging,
)


logger = logging.get_logger(__name__)


if is_torch_available():
    import torch
    from torch import nn


# Copied from transformers.models.detr.image_processing_detr.max_across_indices
def max_across_indices(values: Iterable[Any]) -> List[Any]:
    """
    Return the maximum value across all indices of an iterable of values.
    """
    return [max(values_i) for values_i in zip(*values)]


# Copied from transformers.models.detr.image_processing_detr.get_max_height_width
def get_max_height_width(
    images: List[np.ndarray], input_data_format: Optional[Union[str, ChannelDimension]] = None
) -> List[int]:
    """
    Get the maximum height and width across all images in a batch.
    )
    return output_size


def prepare_metadata(repo_path, class_info_file):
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


class OneFormerImageProcessor(BaseImageProcessor):
    r"""
    Constructs a OneFormer image processor. The image processor can be used to prepare image(s), task input(s) and
    optional text inputs and targets for the model.

    This image processor inherits from [`BaseImageProcessor`] which contains most of the main methods. Users should
    refer to this superclass for more information regarding those methods.

    Args:
        do_resize (`bool`, *optional*, defaults to `True`):
            Whether to resize the input to a certain `size`.
        size (`int`, *optional*, defaults to 800):
            Resize the input to the given size. Only has an effect if `do_resize` is set to `True`. If size is a
            sequence like `(width, height)`, output size will be matched to this. If size is an int, smaller edge of
            the image will be matched to this number. i.e, if `height > width`, then image will be rescaled to `(size *
            height / width, size)`.
        resample (`int`, *optional*, defaults to `Resampling.BILINEAR`):
            An optional resampling filter. This can be one of `PIL.Image.Resampling.NEAREST`,
            `PIL.Image.Resampling.BOX`, `PIL.Image.Resampling.BILINEAR`, `PIL.Image.Resampling.HAMMING`,
            `PIL.Image.Resampling.BICUBIC` or `PIL.Image.Resampling.LANCZOS`. Only has an effect if `do_resize` is set
            to `True`.
        do_rescale (`bool`, *optional*, defaults to `True`):
            Whether to rescale the input to a certain `scale`.
        rescale_factor (`float`, *optional*, defaults to `1/ 255`):
            Rescale the input by the given factor. Only has an effect if `do_rescale` is set to `True`.
        do_normalize (`bool`, *optional*, defaults to `True`):
            Whether or not to normalize the input with mean and standard deviation.
        image_mean (`int`, *optional*, defaults to `[0.485, 0.456, 0.406]`):
            The sequence of means for each channel, to be used when normalizing images. Defaults to the ImageNet mean.
        image_std (`int`, *optional*, defaults to `[0.229, 0.224, 0.225]`):
            The sequence of standard deviations for each channel, to be used when normalizing images. Defaults to the
            ImageNet std.
        ignore_index (`int`, *optional*):
            Label to be assigned to background pixels in segmentation maps. If provided, segmentation map pixels
            denoted with 0 (background) will be replaced with `ignore_index`.
        do_reduce_labels (`bool`, *optional*, defaults to `False`):
            Whether or not to decrement all label values of segmentation maps by 1. Usually used for datasets where 0
            is used for background, and background itself is not included in all classes of a dataset (e.g. ADE20k).
            The background label will be replaced by `ignore_index`.
        repo_path (`str`, defaults to `shi-labs/oneformer_demo`, *optional*, defaults to `"shi-labs/oneformer_demo"`):
            Dataset repository on huggingface hub containing the JSON file with class information for the dataset.
        class_info_file (`str`, *optional*):
            JSON file containing class information for the dataset. It is stored inside on the `repo_path` dataset
            repository.
        num_text (`int`, *optional*):
            Number of text entries in the text input list.
    """

    model_input_names = ["pixel_values", "pixel_mask", "task_inputs"]

    def __init__(
        self,
        do_resize: bool = True,
        size: Dict[str, int] = None,
        resample: PILImageResampling = PILImageResampling.BILINEAR,
        do_rescale: bool = True,
        rescale_factor: float = 1 / 255,
        do_normalize: bool = True,
        image_mean: Union[float, List[float]] = None,
        image_std: Union[float, List[float]] = None,
        ignore_index: Optional[int] = None,
        do_reduce_labels: bool = False,
        repo_path: str = "shi-labs/oneformer_demo",
        class_info_file: str = None,
        num_text: Optional[int] = None,
        **kwargs,
    ):
        if "max_size" in kwargs:
            self._max_size = kwargs.pop("max_size")
        else:
            self._max_size = 1333

        size = size if size is not None else {"shortest_edge": 800, "longest_edge": self._max_size}
        size = get_size_dict(size, max_size=self._max_size, default_to_square=False)

        if "reduce_labels" in kwargs:
            warnings.warn(
                "The `reduce_labels` argument is deprecated and will be removed in v4.27. "
                "Please use `do_reduce_labels` instead.",
                FutureWarning,
            )
            do_reduce_labels = kwargs.pop("reduce_labels")

        super().__init__(**kwargs)
        self.do_resize = do_resize
        self.size = size
        self.resample = resample
        self.do_rescale = do_rescale
        self.rescale_factor = rescale_factor
        self.do_normalize = do_normalize
        self.image_mean = image_mean if image_mean is not None else IMAGENET_DEFAULT_MEAN
        self.image_std = image_std if image_std is not None else IMAGENET_DEFAULT_STD
        self.ignore_index = ignore_index
        self.do_reduce_labels = do_reduce_labels
        self.class_info_file = class_info_file
        self.repo_path = repo_path
        self.metadata = prepare_metadata(repo_path, class_info_file)
        self.num_text = num_text

    def resize(
        self,
        image: np.ndarray,
        size: Dict[str, int],
        resample: PILImageResampling = PILImageResampling.BILINEAR,
        data_format=None,
        input_data_format: Optional[Union[str, ChannelDimension]] = None,
        **kwargs,
    ) -> np.ndarray:
        """
        Resize the image to the given size. Size can be min_size (scalar) or `(height, width)` tuple. If size is an
        int, smaller edge of the image will be matched to this number.
        """
        if "max_size" in kwargs:
            warnings.warn(
                "The `max_size` parameter is deprecated and will be removed in v4.27. "
                "Please specify in `size['longest_edge'] instead`.",
                FutureWarning,
            )
            max_size = kwargs.pop("max_size")
        else:
            max_size = None
        size = get_size_dict(size, max_size=max_size, default_to_square=False)
        if "shortest_edge" in size and "longest_edge" in size:
            size, max_size = size["shortest_edge"], size["longest_edge"]
        elif "height" in size and "width" in size:
            size = (size["height"], size["width"])
            max_size = None
        else:
            raise ValueError(
                "Size must contain 'height' and 'width' keys or 'shortest_edge' and 'longest_edge' keys. Got"
                f" {size.keys()}."
            )
        size = get_oneformer_resize_output_image_size(
            image=image, size=size, max_size=max_size, default_to_square=False, input_data_format=input_data_format
        )
        image = resize(
            image, size=size, resample=resample, data_format=data_format, input_data_format=input_data_format
        )
        return image

    # Copied from transformers.models.detr.image_processing_detr.DetrImageProcessor.rescale
    def rescale(
        self,
        image: np.ndarray,
        rescale_factor: float,
        data_format: Optional[Union[str, ChannelDimension]] = None,
        input_data_format: Optional[Union[str, ChannelDimension]] = None,
    ) -> np.ndarray:
        """
        Rescale the image by the given factor. image = image * rescale_factor.

        Args:
            image (`np.ndarray`):
                Image to rescale.
            rescale_factor (`float`):
                The value to use for rescaling.
            data_format (`str` or `ChannelDimension`, *optional*):
                The channel dimension format for the output image. If unset, the channel dimension format of the input
                image is used. Can be one of:
                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
            input_data_format (`str` or `ChannelDimension`, *optional*):
                The channel dimension format for the input image. If unset, is inferred from the input image. Can be
                one of:
                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
        """
        return rescale(image, rescale_factor, data_format=data_format, input_data_format=input_data_format)

    # Copied from transformers.models.maskformer.image_processing_maskformer.MaskFormerImageProcessor.convert_segmentation_map_to_binary_masks
    def convert_segmentation_map_to_binary_masks(
        self,
        segmentation_map: "np.ndarray",
        instance_id_to_semantic_id: Optional[Dict[int, int]] = None,
        ignore_index: Optional[int] = None,
        reduce_labels: bool = False,
    ):
        reduce_labels = reduce_labels if reduce_labels is not None else self.reduce_labels
        ignore_index = ignore_index if ignore_index is not None else self.ignore_index
        return convert_segmentation_map_to_binary_masks(
            segmentation_map=segmentation_map,
            instance_id_to_semantic_id=instance_id_to_semantic_id,
            ignore_index=ignore_index,
            reduce_labels=reduce_labels,
        )

    def __call__(self, images, task_inputs=None, segmentation_maps=None, **kwargs) -> BatchFeature:
        return self.preprocess(images, task_inputs=task_inputs, segmentation_maps=segmentation_maps, **kwargs)

    def _preprocess(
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
        input_data_format: Optional[Union[str, ChannelDimension]] = None,
    ):
        if do_resize:
            image = self.resize(image, size=size, resample=resample, input_data_format=input_data_format)
        if do_rescale:
            image = self.rescale(image, rescale_factor=rescale_factor, input_data_format=input_data_format)
        if do_normalize:
            image = self.normalize(image, mean=image_mean, std=image_std, input_data_format=input_data_format)
        return image

    def _preprocess_image(

~~~

**Result 3**

~~~
exit code 0, 0.2s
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


import json
import unittest

import numpy as np
from huggingface_hub import hf_hub_download

from transformers.testing_utils import require_torch, require_vision
from transformers.utils import is_torch_available, is_vision_available

from ...test_image_processing_common import ImageProcessingTestMixin, prepare_image_inputs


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

    def expected_output_image_shape(self, images):
        height, width = self.get_expected_values(images, batched=True)
        return self.num_channels, height, width

    def prepare_image_inputs(self, equal_resolution=False, numpify=False, torchify=False):
        return prepare_image_inputs(
            batch_size=self.batch_size,
            num_channels=self.num_channels,
...[9831 characters omitted]...
rue,
        do_normalize=True,
        image_mean=[0.5, 0.5, 0.5],
        image_std=[0.5, 0.5, 0.5],
        num_labels=10,
        reduce_labels=False,
        ignore_index=255,
        max_seq_length=77,
        task_seq_length=77,
        model_repo="shi-labs/oneformer_ade20k_swin_tiny",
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
        self.max_seq_length = max_seq_length
        self.task_seq_length = task_seq_length
        self.class_info_file = class_info_file
        self.metadata = prepare_metadata(class_info_file)
        self.num_text = num_text
        self.model_repo = model_repo

        # for the post_process_functions
        self.batch_size = 2
        self.num_queries = 10
        self.num_classes = 10
        self.height = 3
        self.width = 4
        self.num_labels = num_labels
        self.reduce_labels = reduce_labels
        self.ignore_index = ignore_index

    def prepare_processor_dict(self):
        image_processor_dict = {
            "do_resize": self.do_resize,
            "size": self.size,
            "do_normalize": self.do_normalize,
            "image_mean": self.image_mean,
            "image_std": self.image_std,
            "num_labels": self.num_labels,
            "reduce_labels": self.reduce_labels,
            "ignore_index": self.ignore_index,
            "class_info_file": self.class_info_file,
            "metadata": self.metadata,
            "num_text": self.num_text,
        }

        image_processor = OneFormerImageProcessor(**image_processor_dict)
        tokenizer = CLIPTokenizer.from_pretrained(self.model_repo)

        return {
            "image_processor": image_processor,
            "tokenizer": tokenizer,
            "max_seq_length": self.max_seq_length,
            "task_seq_length": self.task_seq_length,
        }

    def get_expected_values(self, image_inputs, batched=False):
        """
        This function computes the expected height and width when providing images to OneFormerProcessor,
        assuming do_resize is set to True with a scalar size. It also provides the expected sequence length
        for the task_inputs and text_list_input.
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
                expected_height, expected_width, expected_sequence_length = self.get_expected_values([image])
                expected_values.append((expected_height, expected_width, expected_sequence_length))
            expected_height = max(expected_values, key=lambda item: item[0])[0]
            expected_width = max(expected_values, key=lambda item: item[1])[1]

        expected_sequence_length = self.max_seq_length

        return expected_height, expected_width, expected_sequence_length

    def get_fake_oneformer_outputs(self):
        return OneFormerForUniversalSegmentationOutput(
            # +1 for null class
            class_queries_logits=torch.randn((self.batch_size, self.num_queries, self.num_classes + 1)),
            masks_queries_logits=torch.randn((self.batch_size, self.num_queries, self.height, self.width)),
        )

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
class OneFormerProcessingTest(unittest.TestCase):
    processing_class = OneFormerProcessor if (is_vision_available() and is_torch_available()) else None
    # only for test_feat_extracttion_common.test_feat_extract_to_json_string
    feature_extraction_class = processing_class

    def setUp(self):
        self.processing_tester = OneFormerProcessorTester(self)

    @property
    def processor_dict(self):
        return self.processing_tester.prepare_processor_dict()

    def test_feat_extract_properties(self):
        processor = self.processing_class(**self.processor_dict)
        self.assertTrue(hasattr(processor, "image_processor"))
        self.assertTrue(hasattr(processor, "tokenizer"))
        self.assertTrue(hasattr(processor, "max_seq_length"))
        self.assertTrue(hasattr(processor, "task_seq_length"))

    def test_batch_feature(self):
        pass

    def test_call_pil(self):
        # Initialize processor
        processor = self.processing_class(**self.processor_dict)
        # create random PIL images
        image_inputs = self.processing_tester.prepare_image_inputs(equal_resolution=False)
        for image in image_inputs:
            self.assertIsInstance(image, Image.Image)

        # Test not batched input
        encoded_images = processor(image_inputs[0], ["semantic"], return_tensors="pt").pixel_values

        expected_height, expected_width, expected_sequence_length = self.processing_tester.get_expected_values(
            image_inputs
        )

        self.assertEqual(
            encoded_images.shape,
            (1, self.processing_tester.num_channels, expected_height, expected_width),
        )

        tokenized_task_inputs = processor(image_inputs[0], ["semantic"], return_tensors="pt").task_inputs

        self.assertEqual(
            tokenized_task_inputs.shape,
            (1, expected_sequence_length),
        )

        # Test batched
        expected_height, expected_width, expected_sequence_length = self.processing_tester.get_expected_values(
            image_inputs, batched=True
        )

        encoded_images = processor(image_inputs, ["semantic"] * len(image_inputs), return_tensors="pt").pixel_values
        self.assertEqual(
            encoded_images.shape,
            (
                self.processing_tester.batch_size,
                self.processing_tester.num_channels,
                expected_height,
                expected_width,
            ),
        )

        tokenized_task_inputs = processor(
            image_inputs, ["semantic"] * len(image_inputs), return_tensors="pt"
        ).task_inputs

        self.assertEqual(
            tokenized_task_inputs.shape,
            (self.processing_tester.batch_size, expected_sequence_length),
        )

    def test_call_numpy(self):
        # Initialize processor
        processor = self.processing_class(**self.processor_dict)
        # create random numpy tensors
        image_inputs = self.processing_tester.prepare_image_inputs(equal_resolution=False, numpify=True)
        for image in image_inputs:
            self.assertIsInstance(image, np.ndarray)

        # Test not batched input
        encoded_images = processor(image_inputs[0], ["semantic"], return_tensors="pt").pixel_values

        expected_height, expected_width, expected_sequence_length = self.processing_tester.get_expected_values(
            image_inputs
        )

        self.assertEqual(
            encoded_images.shape,
            (1, self.processing_tester.num_channels, expected_height, expected_width),
        )

        tokenized_task_inputs = processor(image_inputs[0], ["semantic"], return_tensors="pt").task_inputs

        self.assertEqual(
            tokenized_task_inputs.shape,
            (1, expected_sequence_length),
        )

        # Test batched
        expected_height, expected_width, expected_sequence_length = self.processing_tester.get_expected_values(
            image_inputs, batched=True
        )

        encoded_images = processor(image_inputs, ["semantic"] * len(image_inputs), return_tensors="pt").pixel_values
        self.assertEqual(
            encoded_images.shape,
            (
                self.processing_tester.batch_size,
                self.processing_tester.num_channels,
                expected_height,
                expected_width,
            ),
        )

        tokenized_task_inputs = processor(
            image_inputs, ["semantic"] * len(image_inputs), return_tensors="pt"
        ).task_inputs

        self.assertEqual(
            tokenized_task_inputs.shape,
            (self.processing_tester.batch_size, expected_sequence_length),
        )

    def test_call_pytorch(self):
        # Initialize processor
        processor = self.processing_class(**self.processor_dict)
        # create random PyTorch tensors
        image_inputs = self.processing_tester.prepare_image_inputs(equal_resolution=False, torchify=True)
        for image in image_inputs:
            self.assertIsInstance(image, torch.Tensor)

        # Test not batched input
        encoded_images = processor(image_inputs[0], ["semantic"], return_tensors="pt").pixel_values

        expected_height, expected_width, expected_sequence_length = self.processing_tester.get_expected_values(
            image_inputs
        )

~~~

#### 4. bash

~~~
grep -n "def from_dict" -A22 src/transformers/models/{detr,maskformer,mask2former}/image_processing_*.py; grep -n "def from_dict" -A45 src/transformers/image_processing_utils.py; grep -rln "hf_hub_download" src/transformers/models | grep -v convert; cat src/transformers/models/oneformer/processing_oneformer.py | sed -n 25,75p; sed -n 195,250p src/transformers/models/oneformer/convert_to_hf_oneformer.py
~~~

**Result 4**

~~~
exit code 0, 0.3s
src/transformers/models/detr/image_processing_detr.py:821:    def from_dict(cls, image_processor_dict: Dict[str, Any], **kwargs):
src/transformers/models/detr/image_processing_detr.py-822-        """
src/transformers/models/detr/image_processing_detr.py-823-        Overrides the `from_dict` method from the base class to make sure parameters are updated if image processor is
src/transformers/models/detr/image_processing_detr.py-824-        created using from_dict and kwargs e.g. `DetrImageProcessor.from_pretrained(checkpoint, size=600,
src/transformers/models/detr/image_processing_detr.py-825-        max_size=800)`
src/transformers/models/detr/image_processing_detr.py-826-        """
src/transformers/models/detr/image_processing_detr.py-827-        image_processor_dict = image_processor_dict.copy()
src/transformers/models/detr/image_processing_detr.py-828-        if "max_size" in kwargs:
src/transformers/models/detr/image_processing_detr.py-829-            image_processor_dict["max_size"] = kwargs.pop("max_size")
src/transformers/models/detr/image_processing_detr.py-830-        if "pad_and_return_pixel_mask" in kwargs:
src/transformers/models/detr/image_processing_detr.py-831-            image_processor_dict["pad_and_return_pixel_mask"] = kwargs.pop("pad_and_return_pixel_mask")
src/transformers/models/detr/image_processing_detr.py-832-        return super().from_dict(image_processor_dict, **kwargs)
src/transformers/models/detr/image_processing_detr.py-833-
src/transformers/models/detr/image_processing_detr.py-834-    def prepare_annotation(
src/transformers/models/detr/image_processing_detr.py-835-        self,
src/transformers/models/detr/image_processing_detr.py-836-        image: np.ndarray,
src/transformers/models/detr/image_processing_detr.py-837-        target: Dict,
src/transformers/models/detr/image_processing_detr.py-838-        format: Optional[AnnotationFormat] = None,
src/transformers/models/detr/image_processing_detr.py-839-        return_segmentation_masks: bool = None,
src/transformers/models/detr/image_processing_detr.py-840-        masks_path: Optional[Union[str, pathlib.Path]] = None,
src/transformers/models/detr/image_processing_detr.py-841-        input_data_format: Optional[Union[str, ChannelDimension]] = None,
src/transformers/models/detr/image_processing_detr.py-842-    ) -> Dict:
src/transformers/models/detr/image_processing_detr.py-843-        """
--
src/transformers/models/maskformer/image_processing_maskformer.py:452:    def from_dict(cls, image_processor_dict: Dict[str, Any], **kwargs):
src/transformers/models/maskformer/image_processing_maskformer.py-453-        """
src/transformers/models/maskformer/image_processing_maskformer.py-454-        Overrides the `from_dict` method from the base class to make sure parameters are updated if image processor is
src/transformers/models/maskformer/image_processing_maskformer.py-455-        created using from_dict and kwargs e.g. `MaskFormerImageProcessor.from_pretrained(checkpoint, max_size=800)`
src/transformers/models/maskformer/image_processing_maskformer.py-456-        """
src/transformers/models/maskformer/image_processing_maskformer.py-457-        image_processor_dict = image_processor_dict.copy()
src/transformers/models/maskformer/image_processing_maskformer.py-458-        if "max_size" in kwargs:
src/transformers/models/maskformer/image_processing_maskformer.py-459-            image_processor_dict["max_size"] = kwargs.pop("max_size")
src/transformers/models/maskformer/image_processing_maskformer.py-460-        if "size_divisibility" in kwargs:
src/transformers/models/maskformer/image_processing_maskformer.py-461-            image_processor_dict["size_divisibility"] = kwargs.pop("size_divisibility")
src/transformers/models/maskformer/image_processing_maskformer.py-462-        return super().from_dict(image_processor_dict, **kwargs)
src/transformers/models/maskformer/image_processing_maskformer.py-463-
src/transformers/models/maskformer/image_processing_maskformer.py-464-    def resize(
src/transformers/models/maskformer/image_processing_maskformer.py-465-        self,
src/transformers/models/maskformer/image_processing_maskformer.py-466-        image: np.ndarray,
src/transformers/models/maskformer/image_processing_maskformer.py-467-        size: Dict[str, int],
src/transformers/models/maskformer/image_processing_maskformer.py-468-        size_divisor: int = 0,
src/transformers/models/maskformer/image_processing_maskformer.py-469-        resample: PILImageResampling = PILImageResampling.BILINEAR,
src/transformers/models/maskformer/image_processing_maskformer.py-470-        data_format=None,
src/transformers/models/maskformer/image_processing_maskformer.py-471-        input_data_format: Optional[Union[str, ChannelDimension]] = None,
src/transformers/models/maskformer/image_processing_maskformer.py-472-        **kwargs,
src/transformers/models/maskformer/image_processing_maskformer.py-473-    ) -> np.ndarray:
src/transformers/models/maskformer/image_processing_maskformer.py-474-        """
--
src/transformers/models/mask2former/image_processing_mask2former.py:443:    def from_dict(cls, image_processor_dict: Dict[str, Any], **kwargs):
src/transformers/models/mask2former/image_processing_mask2former.py-444-        """
src/transformers/models/mask2former/image_processing_mask2former.py-445-        Overrides the `from_dict` method from the base class to make sure parameters are updated if image processor is
src/transformers/models/mask2former/image_processing_mask2former.py-446-        created using from_dict and kwargs e.g. `Mask2FormerImageProcessor.from_pretrained(checkpoint, max_size=800)`
src/transformers/models/mask2former/image_processing_mask2former.py-447-        """
src/transformers/models/mask2former/image_processing_mask2former.py-448-        image_processor_dict = image_processor_dict.copy()
src/transformers/models/mask2former/image_processing_mask2former.py-449-        if "max_size" in kwargs:
src/transformers/models/mask2former/image_processing_mask2former.py-450-            image_processor_dict["max_size"] = kwargs.pop("max_size")
src/transformers/models/mask2former/image_processing_mask2former.py-451-        if "size_divisibility" in kwargs:
src/transformers/models/mask2former/image_processing_mask2former.py-452-            image_processor_dict["size_divisibility"] = kwargs.pop("size_divisibility")
src/transformers/models/mask2former/image_processing_mask2former.py-453-        return super().from_dict(image_processor_dict, **kwargs)
src/transformers/models/mask2former/image_processing_mask2former.py-454-
src/transformers/models/mask2former/image_processing_mask2former.py-455-    # Copied from transformers.models.maskformer.image_processing_maskformer.MaskFormerImageProcessor.resize with get_maskformer_resize_output_image_size->get_mask2former_resize_output_image_size
src/transformers/models/mask2former/image_processing_mask2former.py-456-    def resize(
src/transformers/models/mask2former/image_processing_mask2former.py-457-        self,
src/transformers/models/mask2former/image_processing_mask2former.py-458-        image: np.ndarray,
src/transformers/models/mask2former/image_processing_mask2former.py-459-        size: Dict[str, int],
src/transformers/models/mask2former/image_processing_mask2former.py-460-        size_divisor: int = 0,
src/transformers/models/mask2former/image_processing_mask2former.py-461-        resample: PILImageResampling = PILImageResampling.BILINEAR,
src/transformers/models/mask2former/image_processing_mask2former.py-462-        data_format=None,
src/transformers/models/mask2former/image_processing_mask2former.py-463-        input_data_format: Optional[Union[str, ChannelDimension]] = None,
src/transformers/models/mask2former/image_processing_mask2former.py-464-        **kwargs,
src/transformers/models/mask2former/image_processing_mask2former.py-465-    ) -> np.ndarray:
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
src/transformers/models/videomae/modeling_videomae.py
src/transformers/models/realm/retrieval_realm.py
src/transformers/models/patchtst/modeling_patchtst.py
src/transformers/models/informer/modeling_informer.py
src/transformers/models/vivit/modeling_vivit.py
src/transformers/models/timesformer/modeling_timesformer.py
src/transformers/models/autoformer/modeling_autoformer.py
src/transformers/models/git/modeling_git.py
src/transformers/models/pix2struct/image_processing_pix2struct.py
src/transformers/models/oneformer/image_processing_oneformer.py
src/transformers/models/vitmatte/modeling_vitmatte.py
src/transformers/models/table_transformer/modeling_table_transformer.py
src/transformers/models/x_clip/modeling_x_clip.py
src/transformers/models/time_series_transformer/modeling_time_series_transformer.py
src/transformers/models/upernet/modeling_upernet.py
if is_torch_available():
    import torch


class OneFormerProcessor(ProcessorMixin):
    r"""
    Constructs an OneFormer processor which wraps [`OneFormerImageProcessor`] and
    [`CLIPTokenizer`]/[`CLIPTokenizerFast`] into a single processor that inherits both the image processor and
    tokenizer functionalities.

    Args:
        image_processor ([`OneFormerImageProcessor`]):
            The image processor is a required input.
        tokenizer ([`CLIPTokenizer`, `CLIPTokenizerFast`]):
            The tokenizer is a required input.
        max_seq_len (`int`, *optional*, defaults to 77)):
            Sequence length for input text list.
        task_seq_len (`int`, *optional*, defaults to 77):
            Sequence length for input task token.
    """

    attributes = ["image_processor", "tokenizer"]
    image_processor_class = "OneFormerImageProcessor"
    tokenizer_class = ("CLIPTokenizer", "CLIPTokenizerFast")

    def __init__(
        self, image_processor=None, tokenizer=None, max_seq_length: int = 77, task_seq_length: int = 77, **kwargs
    ):
        if image_processor is None:
            raise ValueError("You need to specify an `image_processor`.")
        if tokenizer is None:
            raise ValueError("You need to specify a `tokenizer`.")

        self.max_seq_length = max_seq_length
        self.task_seq_length = task_seq_length

        super().__init__(image_processor, tokenizer)

    def _preprocess_text(self, text_list=None, max_length=77):
        if text_list is None:
            raise ValueError("tokens cannot be None.")

        tokens = self.tokenizer(text_list, padding="max_length", max_length=max_length, truncation=True)

        attention_masks, input_ids = tokens["attention_mask"], tokens["input_ids"]

        token_inputs = []
        for attn_mask, input_id in zip(attention_masks, input_ids):
            token = torch.tensor(attn_mask) * torch.tensor(input_id)
            token_inputs.append(token.unsqueeze(0))

            enforce_input_proj=model.ONE_FORMER.ENFORCE_INPUT_PROJ,
            query_dec_layers=model.ONE_FORMER.CLASS_DEC_LAYERS,
            common_stride=model.SEM_SEG_HEAD.COMMON_STRIDE,
            id2label=id2label,
            label2id=label2id,
        )

        return config


class OriginalOneFormerConfigToProcessorConverter:
    def __call__(self, original_config: object, model_repo: str) -> OneFormerProcessor:
        model = original_config.MODEL
        model_input = original_config.INPUT
        dataset_catalog = MetadataCatalog.get(original_config.DATASETS.TEST_PANOPTIC[0])

        if "ade20k" in model_repo:
            class_info_file = "ade20k_panoptic.json"
        elif "coco" in model_repo:
            class_info_file = "coco_panoptic.json"
        elif "cityscapes" in model_repo:
            class_info_file = "cityscapes_panoptic.json"
        else:
            raise ValueError("Invalid Dataset!")

        image_processor = OneFormerImageProcessor(
            image_mean=(torch.tensor(model.PIXEL_MEAN) / 255).tolist(),
            image_std=(torch.tensor(model.PIXEL_STD) / 255).tolist(),
            size=model_input.MIN_SIZE_TEST,
            max_size=model_input.MAX_SIZE_TEST,
            num_labels=model.SEM_SEG_HEAD.NUM_CLASSES,
            ignore_index=dataset_catalog.ignore_label,
            class_info_file=class_info_file,
        )

        tokenizer = CLIPTokenizer.from_pretrained(model_repo)

        return OneFormerProcessor(
            image_processor=image_processor,
            tokenizer=tokenizer,
            task_seq_length=original_config.INPUT.TASK_SEQ_LEN,
            max_seq_length=original_config.INPUT.MAX_SEQ_LEN,
        )


class OriginalOneFormerCheckpointToOursConverter:
    def __init__(self, original_model: nn.Module, config: OneFormerConfig):
        self.original_model = original_model
        self.config = config

    def pop_all(self, renamed_keys: List[Tuple[str, str]], dst_state_dict: StateDict, src_state_dict: StateDict):
        for src_key, dst_key in renamed_keys:
            dst_state_dict[dst_key] = src_state_dict.pop(src_key)

    # Swin Backbone
    def replace_swin_backbone(self, dst_state_dict: StateDict, src_state_dict: StateDict, config: OneFormerConfig):

~~~

#### 5. bash

~~~
env | grep -i "HF_\|offline\|TRANSFORMERS"; find / -path /proc -prune -o -iname "*oneformer*" -print 2>/dev/null | grep -v "^/testbed" | head -20; python -m pytest tests/models/oneformer/test_image_processing_oneformer.py tests/models/oneformer/test_processor_oneformer.py -q 2>&1 | tail -40; sed -n 178,345p tests/models/oneformer/test_image_processing_oneformer.py
~~~

#### 6. bash

~~~
cat docs/source/en/model_doc/oneformer.md | sed -n 30,80p; git log --oneline -8 -- src/transformers/models/oneformer/image_processing_oneformer.py tests/models/oneformer; python - <<'E'
from transformers import OneFormerImageProcessor as P
for kw in ({}, {"class_info_file":"ade20k_panoptic.json"}):
    try: print(P(**kw))
    except Exception as e: print(type(e), str(e)[:300])
E
~~~

**Result 5**

~~~
exit code 0, 12.0s
HF_HUB_ENABLE_HF_TRANSFER=1
/usr/local/lib/python3.10/site-packages/huggingface_hub/file_download.py:1661: LocalEntryNotFoundError
=============================== warnings summary ===============================
../usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1294
  /usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1294: PytestConfigWarning: Unknown config option: doctest_glob

    self._warn_or_fail_if_strict(f"Unknown config option: {key}\n")

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_binary_mask_to_rle
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_call_numpy
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_call_numpy_4_channels
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_call_pil
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_call_pytorch
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_call_with_segmentation_maps
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_cast_dtype_device
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_image_proc_properties
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_image_processor_from_and_save_pretrained
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_image_processor_to_json_file
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_image_processor_to_json_string
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_init_without_params
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_post_process_instance_segmentation
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_post_process_panoptic_segmentation
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessingTest::test_post_process_semantic_segmentation
FAILED tests/models/oneformer/test_processor_oneformer.py::OneFormerProcessingTest::test_batch_feature
FAILED tests/models/oneformer/test_processor_oneformer.py::OneFormerProcessingTest::test_binary_mask_to_rle
FAILED tests/models/oneformer/test_processor_oneformer.py::OneFormerProcessingTest::test_call_numpy
FAILED tests/models/oneformer/test_processor_oneformer.py::OneFormerProcessingTest::test_call_pil
FAILED tests/models/oneformer/test_processor_oneformer.py::OneFormerProcessingTest::test_call_pytorch
FAILED tests/models/oneformer/test_processor_oneformer.py::OneFormerProcessingTest::test_call_with_segmentation_maps
FAILED tests/models/oneformer/test_processor_oneformer.py::OneFormerProcessingTest::test_feat_extract_from_and_save_pretrained
FAILED tests/models/oneformer/test_processor_oneformer.py::OneFormerProcessingTest::test_feat_extract_properties
FAILED tests/models/oneformer/test_processor_oneformer.py::OneFormerProcessingTest::test_init_without_params
FAILED tests/models/oneformer/test_processor_oneformer.py::OneFormerProcessingTest::test_integration_instance_segmentation
FAILED tests/models/oneformer/test_processor_oneformer.py::OneFormerProcessingTest::test_integration_panoptic_segmentation
FAILED tests/models/oneformer/test_processor_oneformer.py::OneFormerProcessingTest::test_integration_semantic_segmentation
FAILED tests/models/oneformer/test_processor_oneformer.py::OneFormerProcessingTest::test_post_process_instance_segmentation
FAILED tests/models/oneformer/test_processor_oneformer.py::OneFormerProcessingTest::test_post_process_panoptic_segmentation
FAILED tests/models/oneformer/test_processor_oneformer.py::OneFormerProcessingTest::test_post_process_semantic_segmentation
30 failed, 1 warning in 8.53s
    def setUp(self):
        self.image_processor_tester = OneFormerImageProcessorTester(self)

    @property
    def image_processor_dict(self):
        return self.image_processor_tester.prepare_image_processor_dict()

    def test_image_proc_properties(self):
        image_processor = self.image_processing_class(**self.image_processor_dict)
        self.assertTrue(hasattr(image_processor, "image_mean"))
        self.assertTrue(hasattr(image_processor, "image_std"))
        self.assertTrue(hasattr(image_processor, "do_normalize"))
        self.assertTrue(hasattr(image_processor, "do_resize"))
        self.assertTrue(hasattr(image_processor, "size"))
        self.assertTrue(hasattr(image_processor, "ignore_index"))
        self.assertTrue(hasattr(image_processor, "class_info_file"))
        self.assertTrue(hasattr(image_processor, "num_text"))
        self.assertTrue(hasattr(image_processor, "repo_path"))
        self.assertTrue(hasattr(image_processor, "metadata"))
        self.assertTrue(hasattr(image_processor, "do_reduce_labels"))

    def comm_get_image_processor_inputs(
        self, with_segmentation_maps=False, is_instance_map=False, segmentation_type="np"
    ):
        image_processor = self.image_processing_class(**self.image_processor_dict)
        # prepare image and target
        num_labels = self.image_processor_tester.num_labels
        annotations = None
        instance_id_to_semantic_id = None
        image_inputs = self.image_processor_tester.prepare_image_inputs(equal_resolution=False)
        if with_segmentation_maps:
            high = num_labels
            if is_instance_map:
                labels_expanded = list(range(num_labels)) * 2
                instance_id_to_semantic_id = dict(enumerate(labels_expanded))
            annotations = [
                np.random.randint(0, high * 2, (img.size[1], img.size[0])).astype(np.uint8) for img in image_inputs
            ]
            if segmentation_type == "pil":
                annotations = [Image.fromarray(annotation) for annotation in annotations]

        inputs = image_processor(
            image_inputs,
            ["semantic"] * len(image_inputs),
            annotations,
            return_tensors="pt",
            instance_id_to_semantic_id=instance_id_to_semantic_id,
            pad_and_return_pixel_mask=True,
        )

        return inputs

    def test_init_without_params(self):
        pass

    def test_call_with_segmentation_maps(self):
        def common(is_instance_map=False, segmentation_type=None):
            inputs = self.comm_get_image_processor_inputs(
                with_segmentation_maps=True, is_instance_map=is_instance_map, segmentation_type=segmentation_type
            )

            mask_labels = inputs["mask_labels"]
            class_labels = inputs["class_labels"]
            pixel_values = inputs["pixel_values"]
            text_inputs = inputs["text_inputs"]

            # check the batch_size
            for mask_label, class_label, text_input in zip(mask_labels, class_labels, text_inputs):
                self.assertEqual(mask_label.shape[0], class_label.shape[0])
                # this ensure padding has happened
                self.assertEqual(mask_label.shape[1:], pixel_values.shape[2:])
                self.assertEqual(len(text_input), self.image_processor_tester.num_text)

        common()
        common(is_instance_map=True)
        common(is_instance_map=False, segmentation_type="pil")
        common(is_instance_map=True, segmentation_type="pil")

    def test_binary_mask_to_rle(self):
        fake_binary_mask = np.zeros((20, 50))
        fake_binary_mask[0, 20:] = 1
        fake_binary_mask[1, :15] = 1
        fake_binary_mask[5, :10] = 1

        rle = binary_mask_to_rle(fake_binary_mask)
        self.assertEqual(len(rle), 4)
        self.assertEqual(rle[0], 21)
        self.assertEqual(rle[1], 45)

    def test_post_process_semantic_segmentation(self):
        fature_extractor = self.image_processing_class(
            num_labels=self.image_processor_tester.num_classes,
            max_seq_length=77,
            task_seq_length=77,
            class_info_file="ade20k_panoptic.json",
            num_text=self.image_processor_tester.num_text,
            repo_path="shi-labs/oneformer_demo",
        )
        outputs = self.image_processor_tester.get_fake_oneformer_outputs()

        segmentation = fature_extractor.post_process_semantic_segmentation(outputs)

        self.assertEqual(len(segmentation), self.image_processor_tester.batch_size)
        self.assertEqual(
            segmentation[0].shape,
            (
                self.image_processor_tester.height,
                self.image_processor_tester.width,
            ),
        )

        target_sizes = [(1, 4) for i in range(self.image_processor_tester.batch_size)]
        segmentation = fature_extractor.post_process_semantic_segmentation(outputs, target_sizes=target_sizes)

        self.assertEqual(segmentation[0].shape, target_sizes[0])

    def test_post_process_instance_segmentation(self):
        image_processor = self.image_processing_class(
            num_labels=self.image_processor_tester.num_classes,
            max_seq_length=77,
            task_seq_length=77,
            class_info_file="ade20k_panoptic.json",
            num_text=self.image_processor_tester.num_text,
            repo_path="shi-labs/oneformer_demo",
        )
        outputs = self.image_processor_tester.get_fake_oneformer_outputs()
        segmentation = image_processor.post_process_instance_segmentation(outputs, threshold=0)

        self.assertTrue(len(segmentation) == self.image_processor_tester.batch_size)
        for el in segmentation:
            self.assertTrue("segmentation" in el)
            self.assertTrue("segments_info" in el)
            self.assertEqual(type(el["segments_info"]), list)
            self.assertEqual(
                el["segmentation"].shape, (self.image_processor_tester.height, self.image_processor_tester.width)
            )

    def test_post_process_panoptic_segmentation(self):
        image_processor = self.image_processing_class(
            num_labels=self.image_processor_tester.num_classes,
            max_seq_length=77,
            task_seq_length=77,
            class_info_file="ade20k_panoptic.json",
            num_text=self.image_processor_tester.num_text,
            repo_path="shi-labs/oneformer_demo",
        )
        outputs = self.image_processor_tester.get_fake_oneformer_outputs()
        segmentation = image_processor.post_process_panoptic_segmentation(outputs, threshold=0)

        self.assertTrue(len(segmentation) == self.image_processor_tester.batch_size)
        for el in segmentation:
            self.assertTrue("segmentation" in el)
            self.assertTrue("segments_info" in el)
            self.assertEqual(type(el["segments_info"]), list)
            self.assertEqual(
                el["segmentation"].shape, (self.image_processor_tester.height, self.image_processor_tester.width)
            )

~~~

**Result 6**

~~~
exit code 0, 4.8s

<img width="600" src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/transformers/model_doc/oneformer_architecture.png"/>

This model was contributed by [Jitesh Jain](https://huggingface.co/praeclarumjj3). The original code can be found [here](https://github.com/SHI-Labs/OneFormer).

## Usage tips

-  OneFormer requires two inputs during inference: *image* and *task token*.
- During training, OneFormer only uses panoptic annotations.
- If you want to train the model in a distributed environment across multiple nodes, then one should update the
  `get_num_masks` function inside in the `OneFormerLoss` class of `modeling_oneformer.py`. When training on multiple nodes, this should be
  set to the average number of target masks across all nodes, as can be seen in the original implementation [here](https://github.com/SHI-Labs/OneFormer/blob/33ebb56ed34f970a30ae103e786c0cb64c653d9a/oneformer/modeling/criterion.py#L287).
- One can use [`OneFormerProcessor`] to prepare input images and task inputs for the model and optional targets for the model. [`OneformerProcessor`] wraps [`OneFormerImageProcessor`] and [`CLIPTokenizer`] into a single instance to both prepare the images and encode the task inputs.
- To get the final segmentation, depending on the task, you can call [`~OneFormerProcessor.post_process_semantic_segmentation`] or [`~OneFormerImageProcessor.post_process_instance_segmentation`] or [`~OneFormerImageProcessor.post_process_panoptic_segmentation`]. All three tasks can be solved using [`OneFormerForUniversalSegmentation`] output, panoptic segmentation accepts an optional `label_ids_to_fuse` argument to fuse instances of the target object/s (e.g. sky) together.

## Resources

A list of official Hugging Face and community (indicated by 🌎) resources to help you get started with OneFormer.

- Demo notebooks regarding inference + fine-tuning on custom data can be found [here](https://github.com/NielsRogge/Transformers-Tutorials/tree/master/OneFormer).

If you're interested in submitting a resource to be included here, please feel free to open a Pull Request and we will review it.
The resource should ideally demonstrate something new instead of duplicating an existing resource.

## OneFormer specific outputs

[[autodoc]] models.oneformer.modeling_oneformer.OneFormerModelOutput

[[autodoc]] models.oneformer.modeling_oneformer.OneFormerForUniversalSegmentationOutput

## OneFormerConfig

[[autodoc]] OneFormerConfig

## OneFormerImageProcessor

[[autodoc]] OneFormerImageProcessor
    - preprocess
    - encode_inputs
    - post_process_semantic_segmentation
    - post_process_instance_segmentation
    - post_process_panoptic_segmentation

## OneFormerProcessor

[[autodoc]] OneFormerProcessor

## OneFormerModel

[[autodoc]] OneFormerModel
    - forward
307cf3a2a Fix oneformer instance segmentation RuntimeError (#27725)
651408a07 [`Styling`] stylify using ruff (#27144)
21a2fbaf4 Fix docstring in get_oneformer_resize_output_image_size func (#27207)
50378cbf6 device agnostic models testing (#27146)
03af4c42a Docstring check (#26052)
1b2381c46 ImageProcessor - check if input pixel values between 0-255 (#25688)
6bca43bb9 Input data format (#25464)
41d56ea6d Refactor image processor testers (#25450)
<class 'AttributeError'> 'NoneType' object has no attribute 'split'
<class 'huggingface_hub.errors.LocalEntryNotFoundError'> An error happened while trying to locate the file on the Hub and we cannot find the requested files in the local cache. Please check your connection and try again or make sure your Internet connection is on.

~~~

**Solver note**

~~~
The cause is in prepare_metadata, which always calls hf_hub_download. The existing tests' setUp also hits the Hub, so I'm adding new network-free tests first.


~~~

#### 7. bash

~~~
sed -n 1205,1225p src/transformers/models/oneformer/image_processing_oneformer.py; grep -n "from_dict\|get_image_processor_dict" src/transformers/models/auto/image_processing_auto.py; sed -n 15,42p tests/models/oneformer/test_processor_oneformer.py; tail -30 tests/models/oneformer/test_processor_oneformer.py; sed -n 28,70p tests/models/clip/test_tokenization_clip.py; tail -5 tests/models/oneformer/test_image_processing_oneformer.py; sed -n 160,180p tests/models/oneformer/test_image_processing_oneformer.py
~~~

**Result 7**

~~~
exit code 0, 0.4s
                labels_per_image = labels_per_image[keep]
                mask_pred = mask_pred[keep]

            if mask_pred.shape[0] <= 0:
                height, width = target_sizes[i] if target_sizes is not None else mask_pred.shape[1:]
                segmentation = torch.zeros((height, width)) - 1
                results.append({"segmentation": segmentation, "segments_info": []})
                continue

            if "ade20k" in self.class_info_file and not is_demo and "instance" in task_type:
                for i in range(labels_per_image.shape[0]):
                    labels_per_image[i] = self.metadata["thing_ids"].index(labels_per_image[i].item())

            # Get segmentation map and segment information of batch item
            target_size = target_sizes[i] if target_sizes is not None else None
            segmentation, segments = compute_segments(
                mask_pred,
                scores_per_image,
                labels_per_image,
                mask_threshold,
                overlap_mask_area_threshold,
355:        config_dict, _ = ImageProcessingMixin.get_image_processor_dict(pretrained_model_name_or_path, **kwargs)
408:            return image_processor_class.from_dict(config_dict, **kwargs)
410:            return image_processor_class.from_dict(config_dict, **kwargs)
414:            return image_processor_class.from_dict(config_dict, **kwargs)


import json
import os
import tempfile
import unittest

import numpy as np
from datasets import load_dataset
from huggingface_hub import hf_hub_download

from transformers.testing_utils import check_json_file_has_correct_format, require_torch, require_vision
from transformers.utils import is_torch_available, is_vision_available

from ...test_image_processing_common import prepare_image_inputs


if is_torch_available():
    import torch

    if is_vision_available():
        from transformers import CLIPTokenizer, OneFormerImageProcessor, OneFormerProcessor
        from transformers.models.oneformer.image_processing_oneformer import binary_mask_to_rle
        from transformers.models.oneformer.modeling_oneformer import OneFormerForUniversalSegmentationOutput

if is_vision_available():
    from PIL import Image

            self.assertTrue("segmentation" in el)
            self.assertTrue("segments_info" in el)
            self.assertEqual(type(el["segments_info"]), list)
            self.assertEqual(el["segmentation"].shape, (self.processing_tester.height, self.processing_tester.width))

    def test_post_process_panoptic_segmentation(self):
        image_processor = OneFormerImageProcessor(
            reduce_labels=True,
            ignore_index=0,
            size=(512, 512),
            class_info_file="ade20k_panoptic.json",
            num_text=self.processing_tester.num_text,
        )
        tokenizer = CLIPTokenizer.from_pretrained("shi-labs/oneformer_ade20k_swin_tiny")
        processor = OneFormerProcessor(
            image_processor=image_processor,
            tokenizer=tokenizer,
            max_seq_length=77,
            task_seq_length=77,
        )

        outputs = self.processing_tester.get_fake_oneformer_outputs()
        segmentation = processor.post_process_panoptic_segmentation(outputs, threshold=0)

        self.assertTrue(len(segmentation) == self.processing_tester.batch_size)
        for el in segmentation:
            self.assertTrue("segmentation" in el)
            self.assertTrue("segments_info" in el)
            self.assertEqual(type(el["segments_info"]), list)
            self.assertEqual(el["segmentation"].shape, (self.processing_tester.height, self.processing_tester.width))
@require_tokenizers
class CLIPTokenizationTest(TokenizerTesterMixin, unittest.TestCase):
    tokenizer_class = CLIPTokenizer
    rust_tokenizer_class = CLIPTokenizerFast
    test_rust_tokenizer = True
    from_pretrained_kwargs = {}
    test_seq2seq = False

    def setUp(self):
        super().setUp()

        vocab = ["l", "o", "w", "e", "r", "s", "t", "i", "d", "n", "lo", "l</w>", "w</w>", "r</w>", "t</w>", "low</w>", "er</w>", "lowest</w>", "newer</w>", "wider", "<unk>", "<|startoftext|>", "<|endoftext|>"]  # fmt: skip
        vocab_tokens = dict(zip(vocab, range(len(vocab))))
        merges = ["#version: 0.2", "l o", "lo w</w>", "e r</w>"]
        self.special_tokens_map = {"unk_token": "<unk>"}

        self.vocab_file = os.path.join(self.tmpdirname, VOCAB_FILES_NAMES["vocab_file"])
        self.merges_file = os.path.join(self.tmpdirname, VOCAB_FILES_NAMES["merges_file"])
        with open(self.vocab_file, "w", encoding="utf-8") as fp:
            fp.write(json.dumps(vocab_tokens) + "\n")
        with open(self.merges_file, "w", encoding="utf-8") as fp:
            fp.write("\n".join(merges))

    def get_tokenizer(self, **kwargs):
        kwargs.update(self.special_tokens_map)
        return CLIPTokenizer.from_pretrained(self.tmpdirname, **kwargs)

    def get_rust_tokenizer(self, **kwargs):
        kwargs.update(self.special_tokens_map)
        return CLIPTokenizerFast.from_pretrained(self.tmpdirname, **kwargs)

    def get_input_output_texts(self, tokenizer):
        input_text = "lower newer"
        output_text = "lower newer"
        return input_text, output_text

    def test_full_tokenizer(self):
        tokenizer = CLIPTokenizer(self.vocab_file, self.merges_file, **self.special_tokens_map)
        text = "lower newer"
        bpe_tokens = ["lo", "w", "er</w>", "n", "e", "w", "er</w>"]
        tokens = tokenizer.tokenize(text)
        self.assertListEqual(tokens, bpe_tokens)

            self.assertTrue("segments_info" in el)
            self.assertEqual(type(el["segments_info"]), list)
            self.assertEqual(
                el["segmentation"].shape, (self.image_processor_tester.height, self.image_processor_tester.width)
            )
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
class OneFormerImageProcessingTest(ImageProcessingTestMixin, unittest.TestCase):
    image_processing_class = OneFormerImageProcessor if (is_vision_available() and is_torch_available()) else None
    # only for test_image_processing_common.test_image_proc_to_json_string
    image_processing_class = image_processing_class

    def setUp(self):
        self.image_processor_tester = OneFormerImageProcessorTester(self)


~~~

#### 8. bash

~~~
grep -c "" tests/models/oneformer/test_image_processing_oneformer.py tests/models/oneformer/test_processor_oneformer.py; grep -n "test_post_process_panoptic_segmentation" -A28 tests/models/oneformer/test_image_processing_oneformer.py | tail -14
~~~

**Result 8**

~~~
exit code 0, 0.2s
tests/models/oneformer/test_image_processing_oneformer.py:334
tests/models/oneformer/test_processor_oneformer.py:795
321-            num_text=self.image_processor_tester.num_text,
322-            repo_path="shi-labs/oneformer_demo",
323-        )
324-        outputs = self.image_processor_tester.get_fake_oneformer_outputs()
325-        segmentation = image_processor.post_process_panoptic_segmentation(outputs, threshold=0)
326-
327-        self.assertTrue(len(segmentation) == self.image_processor_tester.batch_size)
328-        for el in segmentation:
329-            self.assertTrue("segmentation" in el)
330-            self.assertTrue("segments_info" in el)
331-            self.assertEqual(type(el["segments_info"]), list)
332-            self.assertEqual(
333-                el["segmentation"].shape, (self.image_processor_tester.height, self.image_processor_tester.width)
334-            )

~~~

#### 9. edit

~~~
{
 "path": "tests/models/oneformer/test_image_processing_oneformer.py",
 "old": "import json\nimport unittest\n\nimport numpy as np",
 "new": "import json\nimport os\nimport tempfile\nimport unittest\nfrom unittest.mock import patch\n\nimport numpy as np"
}
~~~

**Result 9**

~~~
Edited tests/models/oneformer/test_image_processing_oneformer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "tests/models/oneformer/test_image_processing_oneformer.py",
 "old": "@require_torch\n@require_vision\nclass OneFormerImageProcessingTest(",
 "new": "@require_torch\n@require_vision\nclass OneFormerImageProcessorClassInfoTest(unittest.TestCase):\n    \"\"\"Loading of the class information file. None of these tests need access to the Hub.\"\"\"\n\n    class_info = {\n        \"0\": {\"isthing\": 0, \"name\": \"foo\"},\n        \"1\": {\"isthing\": 1, \"name\": \"bar\"},\n        \"2\": {\"isthing\": 1, \"name\": \"baz\"},\n    }\n    metadata = {\"0\": \"foo\", \"1\": \"bar\", \"2\": \"baz\", \"thing_ids\": [1, 2], \"class_names\": [\"foo\", \"bar\", \"baz\"]}\n\n    def setUp(self):\n        tmpdir = tempfile.TemporaryDirectory()\n        self.addCleanup(tmpdir.cleanup)\n        self.tmpdirname = tmpdir.name\n        self.class_info_path = os.path.join(self.tmpdirname, \"class_info.json\")\n        with open(self.class_info_path, \"w\") as f:\n            json.dump(self.class_info, f)\n\n        patcher = patch(\"transformers.models.oneformer.image_processing_oneformer.hf_hub_download\")\n        self.mock_download = patcher.start()\n        self.mock_download.side_effect = OSError(\"Tried to reach the Hub\")\n        self.addCleanup(patcher.stop)\n\n    def test_local_repo_path(self):\n        image_processor = OneFormerImageProcessor(repo_path=self.tmpdirname, class_info_file=\"class_info.json\")\n        self.assertEqual(image_processor.metadata, self.metadata)\n        self.mock_download.assert_not_called()\n\n    def test_local_class_info_file(self):\n        for kwargs in ({}, {\"repo_path\": None}, {\"repo_path\": self.tmpdirname}):\n            with self.subTest(**kwargs):\n                image_processor = OneFormerImageProcessor(class_info_file=self.class_info_path, **kwargs)\n                self.assertEqual(image_processor.metadata, self.metadata)\n        self.mock_download.assert_not_called()\n\n    def test_relative_local_class_info_file(self):\n        self.addCleanup(os.chdir, os.getcwd())\n        os.chdir(self.tmpdirname)\n        for kwargs in ({}, {\"repo_path\": None}):\n            with self.subTest(**kwargs):\n                image_processor = OneFormerImageProcessor(class_info_file=\"class_info.json\", **kwargs)\n                self.assertEqual(image_processor.metadata, self.metadata)\n        self.mock_download.assert_not_called()\n\n    def test_save_and_from_pretrained(self):\n        image_processor = OneFormerImageProcessor(repo_path=self.tmpdirname, class_info_file=\"class_info.json\")\n        image_processor.save_pretrained(self.tmpdirname)\n        for auto_class in (OneFormerImageProcessor, AutoImageProcessor):\n            reloaded = auto_class.from_pretrained(self.tmpdirname)\n            self.assertEqual(reloaded.to_dict(), image_processor.to_dict())\n        self.mock_download.assert_not_called()\n\n    def test_from_pretrained_kwargs(self):\n        # A checkpoint that points to the Hub can be loaded with a local class info file instead\n        config = {\"image_processor_type\": \"OneFormerImageProcessor\", \"class_info_file\": \"ade20k_panoptic.json\"}\n        with open(os.path.join(self.tmpdirname, \"preprocessor_config.json\"), \"w\") as f:\n            json.dump(config, f)\n\n        for kwargs in (\n            {\"class_info_file\": self.class_info_path},\n            {\"class_info_file\": \"class_info.json\", \"repo_path\": self.tmpdirname},\n        ):\n            for auto_class in (OneFormerImageProcessor, AutoImageProcessor):\n                with self.subTest(auto_class=auto_class.__name__, **kwargs):\n                    image_processor = auto_class.from_pretrained(self.tmpdirname, **kwargs)\n                    self.assertEqual(image_processor.metadata, self.metadata)\n                    self.assertEqual(image_processor.class_info_file, kwargs[\"class_info_file\"])\n        self.mock_download.assert_not_called()\n\n    def test_download_from_hub(self):\n        self.mock_download.side_effect = None\n        self.mock_download.return_value = self.class_info_path\n\n        image_processor = OneFormerImageProcessor(class_info_file=\"ade20k_panoptic.json\")\n        self.assertEqual(image_processor.metadata, self.metadata)\n        self.mock_download.assert_called_once_with(\n            \"shi-labs/oneformer_demo\", \"ade20k_panoptic.json\", repo_type=\"dataset\"\n        )\n\n    def test_missing_class_info_file(self):\n        with self.assertRaises(ValueError):\n            OneFormerImageProcessor(repo_path=None, class_info_file=\"does_not_exist.json\")\n        with self.assertRaises(ValueError):\n            OneFormerImageProcessor()\n        self.mock_download.assert_not_called()\n\n\n@require_torch\n@require_vision\nclass OneFormerImageProcessingTest("
}
~~~

**Result 10**

~~~
Edited tests/models/oneformer/test_image_processing_oneformer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "tests/models/oneformer/test_image_processing_oneformer.py",
 "old": "        from transformers import OneFormerImageProcessor\n",
 "new": "        from transformers import AutoImageProcessor, OneFormerImageProcessor\n"
}
~~~

**Result 11**

~~~
Edited tests/models/oneformer/test_image_processing_oneformer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "tests/models/oneformer/test_processor_oneformer.py",
 "old": "@require_torch\n@require_vision\nclass OneFormerProcessingTest(",
 "new": "@require_torch\n@require_vision\nclass OneFormerProcessorLocalFilesTest(unittest.TestCase):\n    def test_from_pretrained_local_class_info(self):\n        class_info = {\"0\": {\"isthing\": 0, \"name\": \"foo\"}, \"1\": {\"isthing\": 1, \"name\": \"bar\"}}\n        metadata = {\"0\": \"foo\", \"1\": \"bar\", \"thing_ids\": [1], \"class_names\": [\"foo\", \"bar\"]}\n        vocab = [\"l\", \"o\", \"w</w>\", \"lo\", \"low</w>\", \"<unk>\", \"<|startoftext|>\", \"<|endoftext|>\"]\n\n        with tempfile.TemporaryDirectory() as config_path:\n            files = {\n                \"class_info.json\": json.dumps(class_info),\n                \"vocab.json\": json.dumps({token: i for i, token in enumerate(vocab)}),\n                \"merges.txt\": \"#version: 0.2\\nl o\\nlo w</w>\",\n                \"tokenizer_config.json\": json.dumps({\"tokenizer_class\": \"CLIPTokenizer\", \"unk_token\": \"<unk>\"}),\n                \"preprocessor_config.json\": json.dumps(\n                    {\n                        \"image_processor_type\": \"OneFormerImageProcessor\",\n                        \"repo_path\": config_path,\n                        \"class_info_file\": \"class_info.json\",\n                    }\n                ),\n            }\n            for name, content in files.items():\n                with open(os.path.join(config_path, name), \"w\") as f:\n                    f.write(content)\n\n            processor = OneFormerProcessor.from_pretrained(config_path, ignore_mismatched_sizes=True)\n\n        self.assertEqual(processor.image_processor.metadata, metadata)\n\n\n@require_torch\n@require_vision\nclass OneFormerProcessingTest("
}
~~~

**Result 12**

~~~
Edited tests/models/oneformer/test_processor_oneformer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
python -m pytest tests/models/oneformer -q -k "ClassInfoTest or LocalFilesTest" 2>&1 | grep -E "^E  |FAILED|passed|failed"
~~~

**Result 13**

~~~
exit code 0, 7.1s
E               OSError: Tried to reach the Hub
E               OSError: Tried to reach the Hub
E               OSError: Tried to reach the Hub
E               OSError: Tried to reach the Hub
E               OSError: Tried to reach the Hub
E               OSError: Tried to reach the Hub
E           huggingface_hub.errors.HFValidationError: Repo id must be in the form 'repo_name' or 'namespace/repo_name': '/tmp/tmpordp6d8u'. Use `repo_type` argument if needed.
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessorClassInfoTest::test_from_pretrained_kwargs
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessorClassInfoTest::test_local_class_info_file
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessorClassInfoTest::test_local_repo_path
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessorClassInfoTest::test_missing_class_info_file
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessorClassInfoTest::test_relative_local_class_info_file
FAILED tests/models/oneformer/test_image_processing_oneformer.py::OneFormerImageProcessorClassInfoTest::test_save_and_from_pretrained
FAILED tests/models/oneformer/test_processor_oneformer.py::OneFormerProcessorLocalFilesTest::test_from_pretrained_local_class_info
7 failed, 1 passed, 140 deselected, 2 warnings in 4.08s

~~~

**Assistant**

~~~
The new tests fail for the issue's reason, and the Hub download case already passes. Now the fix.
~~~

#### 14. edit

~~~
{
 "path": "src/transformers/models/oneformer/image_processing_oneformer.py",
 "old": "def prepare_metadata(repo_path, class_info_file):\n    with open(hf_hub_download(repo_path, class_info_file, repo_type=\"dataset\"), \"r\") as f:\n        class_info = json.load(f)\n    metadata = {}",
 "new": "def load_class_info(repo_path: Optional[str], class_info_file: str) -> Dict[str, Dict]:\n    \"\"\"\n    Load the class information from a local file if there is one, and from the dataset repository `repo_path` on the\n    Hugging Face Hub otherwise.\n    \"\"\"\n    if class_info_file is None:\n        raise ValueError(\"You need to specify a `class_info_file`.\")\n\n    # `class_info_file` is either relative to `repo_path` or a path of its own\n    local_files = [os.path.join(repo_path or \"\", class_info_file), class_info_file]\n    resolved_file = next((file for file in local_files if os.path.isfile(file)), None)\n    if resolved_file is None:\n        if repo_path is None:\n            raise ValueError(\n                f\"Could not find {class_info_file} locally. `repo_path` must be specified to load it from the Hub.\"\n            )\n        resolved_file = hf_hub_download(repo_path, class_info_file, repo_type=\"dataset\")\n\n    with open(resolved_file, \"r\") as f:\n        return json.load(f)\n\n\ndef prepare_metadata(class_info: Dict[str, Dict]) -> Dict[str, Any]:\n    metadata = {}"
}
~~~

**Result 14**

~~~
Edited src/transformers/models/oneformer/image_processing_oneformer.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "src/transformers/models/oneformer/image_processing_oneformer.py",
 "old": "import json\nimport warnings",
 "new": "import json\nimport os\nimport warnings"
}
~~~

**Result 15**

~~~
Edited src/transformers/models/oneformer/image_processing_oneformer.py (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "src/transformers/models/oneformer/image_processing_oneformer.py",
 "old": "        repo_path (`str`, defaults to `shi-labs/oneformer_demo`, *optional*, defaults to `\"shi-labs/oneformer_demo\"`):\n            Dataset repository on huggingface hub containing the JSON file with class information for the dataset.\n        class_info_file (`str`, *optional*):\n            JSON file containing class information for the dataset. It is stored inside on the `repo_path` dataset\n            repository.",
 "new": "        repo_path (`str`, *optional*, defaults to `\"shi-labs/oneformer_demo\"`):\n            Path to a local directory or dataset repository on the Hugging Face Hub containing the JSON file with class\n            information for the dataset. Can be `None` if `class_info_file` is the path to a local file.\n        class_info_file (`str`, *optional*):\n            JSON file containing class information for the dataset. Either the name of a file inside `repo_path` or the\n            path to a local file. The file is only downloaded from the Hub if it is not found locally."
}
~~~

**Result 16**

~~~
Edited src/transformers/models/oneformer/image_processing_oneformer.py (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "src/transformers/models/oneformer/image_processing_oneformer.py",
 "old": "        repo_path: str = \"shi-labs/oneformer_demo\",",
 "new": "        repo_path: Optional[str] = \"shi-labs/oneformer_demo\","
}
~~~

**Result 17**

~~~
Edited src/transformers/models/oneformer/image_processing_oneformer.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "src/transformers/models/oneformer/image_processing_oneformer.py",
 "old": "        self.metadata = prepare_metadata(repo_path, class_info_file)\n        self.num_text = num_text\n",
 "new": "        self.metadata = prepare_metadata(load_class_info(repo_path, class_info_file))\n        self.num_text = num_text\n\n    @classmethod\n    def from_dict(cls, image_processor_dict: Dict[str, Any], **kwargs):\n        \"\"\"\n        Overrides the `from_dict` method from the base class to make sure the metadata is loaded from the right file if\n        image processor is created using from_dict and kwargs e.g. `OneFormerImageProcessor.from_pretrained(checkpoint,\n        class_info_file=\"path/to/class_info.json\")`\n        \"\"\"\n        image_processor_dict = image_processor_dict.copy()\n        for key in (\"repo_path\", \"class_info_file\"):\n            if key in kwargs:\n                image_processor_dict[key] = kwargs.pop(key)\n        return super().from_dict(image_processor_dict, **kwargs)\n"
}
~~~

**Result 18**

~~~
Edited src/transformers/models/oneformer/image_processing_oneformer.py (1 replacement(s)).
~~~

#### 19. bash

~~~
{
 "command": "python -m pytest tests/models/oneformer -q -k \"ClassInfoTest or LocalFilesTest\" 2>&1 | grep -E \"^E  |FAILED|passed|failed\"\nruff check src/transformers/models/oneformer tests/models/oneformer; ruff format --check src/transformers/models/oneformer tests/models/oneformer\npython utils/check_docstrings.py; python utils/check_copies.py | tail -5\n# run existing tests with a local stand-in for the Hub file\ncat > /tmp/run.py <<'E'\nimport json,sys,huggingface_hub,pytest\njson.dump({str(i):{\"isthing\":int(i%2),\"name\":f\"c{i}\"} for i in range(150)},open(\"/tmp/ci.json\",\"w\"))\nhuggingface_hub.hf_hub_download=lambda *a,**k:\"/tmp/ci.json\"\nsys.exit(pytest.main([\"-q\",\"tests/models/oneformer/test_image_processing_oneformer.py\"]))\nE\nPYTHONPATH=. python /tmp/run.py 2>&1 | grep -E \"^E  |FAILED|passed|failed\"; git status --short",
 "timeout_s": 600
}
~~~

**Result 19**

~~~
exit code 0, 247.7s
8 passed, 140 deselected, 2 warnings in 4.30s
10 files left unchanged
/testbed/src/transformers/deepspeed.py:23: FutureWarning: transformers.deepspeed module is deprecated and will be removed in a future version. Please import deepspeed modules directly from transformers.integrations
  warnings.warn(
Traceback (most recent call last):
  File "/testbed/src/transformers/utils/import_utils.py", line 1363, in _get_module
    return importlib.import_module("." + module_name, self.__name__)
  File "/usr/local/lib/python3.10/importlib/__init__.py", line 126, in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
  File "<frozen importlib._bootstrap>", line 1050, in _gcd_import
  File "<frozen importlib._bootstrap>", line 1027, in _find_and_load
  File "<frozen importlib._bootstrap>", line 1006, in _find_and_load_unlocked
  File "<frozen importlib._bootstrap>", line 688, in _load_unlocked
  File "<frozen importlib._bootstrap_external>", line 883, in exec_module
  File "<frozen importlib._bootstrap>", line 241, in _call_with_frames_removed
  File "/testbed/src/transformers/models/siglip/tokenization_siglip.py", line 24, in <module>
    import sentencepiece as spm
ModuleNotFoundError: No module named 'sentencepiece'

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "/testbed/utils/check_docstrings.py", line 1235, in <module>
    check_docstrings(overwrite=args.fix_and_overwrite)
  File "/testbed/utils/check_docstrings.py", line 1182, in check_docstrings
    obj = getattr(transformers, name)
  File "/testbed/src/transformers/utils/import_utils.py", line 1354, in __getattr__
    value = getattr(module, name)
  File "/testbed/src/transformers/utils/import_utils.py", line 1353, in __getattr__
    module = self._get_module(self._class_to_module[name])
  File "/testbed/src/transformers/utils/import_utils.py", line 1365, in _get_module
    raise RuntimeError(
RuntimeError: Failed to import transformers.models.siglip.tokenization_siglip because of the following error (look up to see its traceback):
No module named 'sentencepiece'
22 passed, 2 warnings in 2.81s
 M src/transformers/models/oneformer/image_processing_oneformer.py
 M tests/models/oneformer/test_image_processing_oneformer.py
 M tests/models/oneformer/test_processor_oneformer.py

~~~

**Assistant**

~~~
`OneFormerImageProcessor` now uses a local class info file when it finds one, and only downloads from the Hub when it doesn't. The issue's call, `OneFormerProcessor.from_pretrained(config_path, ignore_mismatched_sizes=True)`, loads without the Hub when `preprocessor_config.json` in that folder points to a local file.

**What changed** (all in `src/transformers/models/oneformer/image_processing_oneformer.py`):
- **Local lookup:** `repo_path` can be a local folder, and `class_info_file` can be a full or relative path. The processor looks for the file inside `repo_path`, then as a path of its own, then on the Hub as before.
- **Overrides:** `repo_path` and `class_info_file` passed to `from_pretrained(...)` now take effect before the file is loaded. Previously the checkpoint's original file was downloaded first.
- **Clearer errors:** you now get a `ValueError` if `class_info_file` is missing, or if `repo_path=None` and the file isn't found locally.
- **Docs:** the docstring describes the local options.

**Things to know:**
- If the config in your folder still has the default `repo_path` (`shi-labs/oneformer_demo`), a class info file sitting next to it is not picked up automatically. Edit `repo_path` in the config, or pass `repo_path=config_path`.
- A file in the working directory with the same name as `class_info_file` is now used instead of the Hub copy.
- The internal helper `prepare_metadata` now takes the loaded class info instead of `(repo_path, class_info_file)`. Nothing else in the repo used the old form.

**Testing:** I added 8 tests that don't need the Hub. Seven failed before the fix, and all 8 pass now. The existing image processor tests need a Hub download, so I ran them with a made-up class info file in its place, and they pass. The existing processor tests also need a tokenizer from the Hub, so I couldn't run them against the fix here. `utils/check_docstrings.py` couldn't run either, because `sentencepiece` isn't installed.
~~~

Session completed.
