# SWE-transformers-22158 Trajectory

---

**Exported:** 2026-12-11T06:21:08.315Z

---

## SWE Benchmark Metadata

- **instanceId:** huggingface__transformers-22158
- **repo:** huggingface/transformers
- **baseCommit:** 3b22bfbc6afbf7aa65ce0f255e3c75a0dd7524d3
- **taskIndex:** 0
- **status:** completed

---

## Execution Metrics
| Metric | Value |
|---|---:|
| Prompt tokens | 0 |
| Completion tokens | 0 |
| Total tokens | 659267 |
| Credits consumed | 0.371992 |
| Total execution time | 2m 35s |

---

## Complete Raw Conversation

# Chat Session Export

**Exported:** 2026-12-11T06:21:08.307Z

## 👤 **User**

The current working directory is already provisioned by the benchmark host at exactly the task base commit, with one reachable commit and no Git remotes. Work only in this isolated local source tree.

Do not add Git remotes, clone, fetch, or pull. Do not access GitHub, GitHub APIs, upstream pull requests, commits, patches, or issue solutions. Do not use curl/wget or web-search tools. The benchmark runtime blocks outbound tools and commands.

Do not read or update agent memory or consult Git commit history. Use git status and git diff only for the current working tree.

Fix the issue using only the problem statement and the isolated local source tree. Generate huggingface__transformers-22158.patch from the git diff,verify that git diff huggingface__transformers-22158.patch contains only implementation or production files and no test files or test artifacts and then place it at this exact path: /Users/mandixit5/Documents/running-swe-polybench6/swe-results/huggingface__transformers-22158.patch.

Repository: huggingface/transformers
Base Commit: 3b22bfbc6afbf7aa65ce0f255e3c75a0dd7524d3
Problem: OneFormerProcessor、MaskFormerImageProcessor will cause errors if segmentation_maps only have elements 0 and 1
### System Info

transformers-4.26.0  do not have this bug
but transformers-4.27.0.dev0 has.

### Who can help?

_No response_

### Information

- [ ] The official example scripts
- [X] My own modified scripts

### Tasks

- [ ] An officially supported task in the `examples` folder (such as GLUE/SQuAD, ...)
- [X] My own task or dataset (give details below)

### Reproduction

```python
from transformers import OneFormerProcessor, OneFormerForUniversalSegmentation, OneFormerImageProcessor, OneFormerConfig
from transformers import Mask2FormerImageProcessor, Mask2FormerForUniversalSegmentation
from PIL import Image
import requests
import torch
import numpy as np
import matplotlib

processor = OneFormerProcessor.from_pretrained("shi-labs/oneformer_ade20k_swin_tiny",num_text=134,do_reduce_labels=True,)

image_np=np.random.randint(0,255,(3,512,512))

#segmentation_maps only have elements 0 and 1
segmentation_maps = torch.randint(0, 2, (image_np.shape[1], image_np.shape[2]), dtype=torch.long)

inst2class={1: 4}

raw_inputs=processor.image_processor([image_np],
                   task_inputs=["panoptic"],
                   segmentation_maps=[segmentation_maps],
                   return_tensors="pt",
                   instance_id_to_semantic_id=inst2class,
                   do_reduce_labels=True,
                   ignore_index=None)

```
#ERROR
```
E:\condaenv\yaogan\lib\site-packages\transformers\models\oneformer\image_processing_oneformer.py:419: FutureWarning: The `reduce_labels` argument is deprecated and will be removed in v4.27. Please use `do_reduce_labels` instead.
  warnings.warn(
Traceback (most recent call last):
  File "E:\condaenv\yaogan\lib\site-packages\IPython\core\interactiveshell.py", line 3460, in run_code
    exec(code_obj, self.user_global_ns, self.user_ns)
  File "", line 23, in 
    raw_inputs=processor.image_processor([image_np],
  File "E:\condaenv\yaogan\lib\site-packages\transformers\models\oneformer\image_processing_oneformer.py", line 524, in __call__
    return self.preprocess(images, task_inputs=task_inputs, segmentation_maps=segmentation_maps, **kwargs)
  File "E:\condaenv\yaogan\lib\site-packages\transformers\models\oneformer\image_processing_oneformer.py", line 708, in preprocess
    encoded_inputs = self.encode_inputs(
  File "E:\condaenv\yaogan\lib\site-packages\transformers\models\oneformer\image_processing_oneformer.py", line 962, in encode_inputs
    masks, classes = self.convert_segmentation_map_to_binary_masks(
  File "E:\condaenv\yaogan\lib\site-packages\transformers\models\oneformer\image_processing_oneformer.py", line 516, in convert_segmentation_map_to_binary_masks
    return convert_segmentation_map_to_binary_masks(
  File "E:\condaenv\yaogan\lib\site-packages\transformers\models\oneformer\image_processing_oneformer.py", line 288, in convert_segmentation_map_to_binary_masks
    class_id = instance_id_to_semantic_id[label + 1 if reduce_labels else label]
KeyError: 255
```
This bug is caused by a **resize** function of OneFormerProcessor, which convert segmentation_maps to PIL.Image and then convert to np.ndarray. After **resize**, segmentation_maps have elements 0 and 255, so the bug arise. 

### Expected behavior

fix this bug before release 4.27.0 as stable version
transformers-4.26.0  do not have this bug

---

## 🤖 **Slingshot**

*11/12/2026, 11:48:34*

## Agent Execution Steps

1. **Tool call: register_tools**
Input:
```json
{
  "tool_names": [
    "get_workspace_files_list",
    "grep",
    "read_file",
    "edit_file",
    "run_terminal_command"
  ],
  "toolPurpose": "- I want to inspect the isolated task checkout, locate the affected image-processing implementation, apply the production-code fix, run focused verification, and generate the required patch artifact."
}
```
Output:
```
Tools [get_workspace_files_list, grep, read_file, edit_file, run_terminal_command] are now registered and immediately available for usage.
```

2. **Tool call: get_workspace_files_list**
Input:
```json
{
  "folderPaths": [
    "/"
  ],
  "maxTokens": 6000,
  "toolPurpose": "- I want to inspect the repository structure at the explicitly specified isolated task checkout `/` and identify the relevant source and configuration files."
}
```
Output:
```
No file found or no workspace opened.
```

3. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk ls -la",
      "cwd": "/",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git status --short",
      "cwd": "/",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to list the explicitly scoped task checkout `/` and confirm its current working-tree state without accessing Git history."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 2
Number of Successful Commands: 1
Number of Failed Commands: 1
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk ls -la'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
[rtk] /!\ No hook installed  run `rtk init -g` for automatic token savings
755  .agent/
755  .slingshot/
755  .vscode/
755  huggingface__transformers-22158/
755  huggingface__transformers-22458/
755  run1/
755  swe-results/
755  trajs/
644  .DS_Store  8.0K
644  .env  2.7K
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 2 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git status --short'
Status: ERROR
─────────────────────────────────────────────────────────────────────────
Output:
Command failed with exit code 128.

--- Full Output ---
[rtk] /!\ No hook installed  run `rtk init -g` for automatic token savings
fatal: not a git repository (or any of the parent directories): .git
__CMD_FINISHED__ 128
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

4. **Tool call: grep**
Input:
```json
{
  "pattern": "def resize",
  "searchPath": "/huggingface__transformers-22158/src/transformers/models/oneformer",
  "glob": [
    "*.py"
  ],
  "context": 4,
  "outputMode": "matches",
  "headLimit": 100,
  "toolPurpose": "- I need to locate resize logic in the OneFormer production implementation within the isolated task checkout `/huggingface__transformers-22158`."
}
```
Output:
```
{"success":true,"mode":"content","numFiles":1,"numLines":1,"pagination":{"offset":0,"limit":100,"returned":1,"total":1,"hasMore":false},"matches":[{"file":"image_processing_oneformer.py","line":442,"content":"def resize(","contextBefore":[{"line":438,"content":"self.repo_path = repo_path"},{"line":439,"content":"self.metadata = prepare_metadata(repo_path, class_info_file)"},{"line":440,"content":"self.num_text = num_text"},{"line":441,"content":""}],"contextAfter":[{"line":443,"content":"self,"},{"line":444,"content":"image: np.ndarray,"},{"line":445,"content":"size: Dict[str, int],"},{"line":446,"content":"resample: PILImageResampling = PILImageResampling.BILINEAR,"}],"matches":["def resize"]}]}
```

5. **Tool call: grep**
Input:
```json
{
  "pattern": "def resize",
  "searchPath": "/huggingface__transformers-22158/src/transformers/models/maskformer",
  "glob": [
    "*.py"
  ],
  "context": 4,
  "outputMode": "matches",
  "headLimit": 100,
  "toolPurpose": "- I need to locate resize logic in the MaskFormer production implementation within the isolated task checkout `/huggingface__transformers-22158`."
}
```
Output:
```
{"success":true,"mode":"content","numFiles":1,"numLines":1,"pagination":{"offset":0,"limit":100,"returned":1,"total":1,"hasMore":false},"matches":[{"file":"image_processing_maskformer.py","line":484,"content":"def resize(","contextBefore":[{"line":480,"content":"FutureWarning,"},{"line":481,"content":")"},{"line":482,"content":"return self.do_reduce_labels"},{"line":483,"content":""}],"contextAfter":[{"line":485,"content":"self,"},{"line":486,"content":"image: np.ndarray,"},{"line":487,"content":"size: Dict[str, int],"},{"line":488,"content":"size_divisor: int = 0,"}],"matches":["def resize"]}]}
```

6. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git status --short",
      "cwd": "/huggingface__transformers-22158",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to confirm the current working-tree state of only the isolated task checkout `/huggingface__transformers-22158` without consulting Git history."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 1
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git status --short'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

7. **Tool call: read_file**
Input:
```json
{
  "fileNames": [
    {
      "fileName": "/huggingface__transformers-22158/src/transformers/models/oneformer/image_processing_oneformer.py",
      "startLine": 1
    },
    {
      "fileName": "/huggingface__transformers-22158/src/transformers/models/maskformer/image_processing_maskformer.py",
      "startLine": 1
    }
  ],
  "toolPurpose": "- I want to read both affected production image processors from the isolated task checkout to understand their resize paths and implement a consistent fix."
}
```
Output:
```
{"results":[{"status":"success","message":"\nFile successfully read, file name image_processing_oneformer.py with file path: enc_file_88jgkl/Documents/running-swe-polybench6/huggingface__transformers-22158/src/transformers/models/oneformer/image_processing_oneformer.py\n\n**File Read Information:**\n- Lines read: 1 to 1265 (1265 lines)\n- Total lines in file: 1265\n- Remaining lines: 0\n\nContent:\n# coding=utf-8\n# Copyright 2022 SHI Labs and The HuggingFace Inc. team. All rights reserved.\n#\n# Licensed under the Apache License, Version 2.0 (the \"License\");\n# you may not use this file except in compliance with the License.\n# You may obtain a copy of the License at\n#\n#     http://www.apache.org/licenses/LICENSE-2.0\n#\n# Unless required by applicable law or agreed to in writing, software\n# distributed under the License is distributed on an \"AS IS\" BASIS,\n# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n# See the License for the specific language governing permissions and\n# limitations under the License.\n\"\"\"Image processor class for OneFormer.\"\"\"\n\nimport json\nimport warnings\nfrom typing import Any, Dict, Iterable, List, Optional, Set, Tuple, Union\n\nimport numpy as np\nfrom huggingface_hub import hf_hub_download\n\nfrom ...image_processing_utils import BaseImageProcessor, BatchFeature, get_size_dict\nfrom ...image_transforms import (\n    PaddingMode,\n    get_resize_output_image_size,\n    normalize,\n    pad,\n    rescale,\n    resize,\n    to_channel_dimension_format,\n    to_numpy_array,\n)\nfrom ...image_utils import (\n    ChannelDimension,\n    ImageInput,\n    PILImageResampling,\n    get_image_size,\n    infer_channel_dimension_format,\n    make_list_of_images,\n    valid_images,\n)\nfrom ...utils import (\n    IMAGENET_DEFAULT_MEAN,\n    IMAGENET_DEFAULT_STD,\n    TensorType,\n    is_torch_available,\n    is_torch_tensor,\n    logging,\n)\n\n\nlogger = logging.get_logger(__name__)\n\n\nif is_torch_available():\n    import torch\n    from torch import nn\n\n    from ...pytorch_utils import torch_int_div\n\n\n# Copied from transformers.models.detr.image_processing_detr.max_across_indices\ndef max_across_indices(values: Iterable[Any]) -> List[Any]:\n    \"\"\"\n    Return the maximum value across all indices of an iterable of values.\n    \"\"\"\n    return [max(values_i) for values_i in zip(*values)]\n\n\n# Copied from transformers.models.detr.image_processing_detr.get_max_height_width\ndef get_max_height_width(images: List[np.ndarray]) -> List[int]:\n    \"\"\"\n    Get the maximum height and width across all images in a batch.\n    \"\"\"\n    input_channel_dimension = infer_channel_dimension_format(images[0])\n\n    if input_channel_dimension == ChannelDimension.FIRST:\n        _, max_height, max_width = max_across_indices([img.shape for img in images])\n    elif input_channel_dimension == ChannelDimension.LAST:\n        max_height, max_width, _ = max_across_indices([img.shape for img in images])\n    else:\n        raise ValueError(f\"Invalid channel dimension format: {input_channel_dimension}\")\n    return (max_height, max_width)\n\n\n# Copied from transformers.models.detr.image_processing_detr.make_pixel_mask\ndef make_pixel_mask(image: np.ndarray, output_size: Tuple[int, int]) -> np.ndarray:\n    \"\"\"\n    Make a pixel mask for the image, where 1 indicates a valid pixel and 0 indicates padding.\n\n    Args:\n        image (`np.ndarray`):\n            Image to make the pixel mask for.\n        output_size (`Tuple[int, int]`):\n            Output size of the mask.\n    \"\"\"\n    input_height, input_width = get_image_size(image)\n    mask = np.zeros(output_size, dtype=np.int64)\n    mask[:input_height, :input_width] = 1\n    return mask\n\n\n# Copied from transformers.models.detr.image_processing_detr.binary_mask_to_rle\ndef binary_mask_to_rle(mask):\n    \"\"\"\n    Converts given binary mask of shape `(height, width)` to the run-length encoding (RLE) format.\n\n    Args:\n        mask (`torch.Tensor` or `numpy.array`):\n            A binary mask tensor of shape `(height, width)` where 0 denotes background and 1 denotes the target\n            segment_id or class_id.\n    Returns:\n        `List`: Run-length encoded list of the binary mask. Refer to COCO API for more information about the RLE\n        format.\n    \"\"\"\n    if is_torch_tensor(mask):\n        mask = mask.numpy()\n\n    pixels = mask.flatten()\n    pixels = np.concatenate([[0], pixels, [0]])\n    runs = np.where(pixels[1:] != pixels[:-1])[0] + 1\n    runs[1::2] -= runs[::2]\n    return list(runs)\n\n\n# Copied from transformers.models.detr.image_processing_detr.convert_segmentation_to_rle\ndef convert_segmentation_to_rle(segmentation):\n    \"\"\"\n    Converts given segmentation map of shape `(height, width)` to the run-length encoding (RLE) format.\n\n    Args:\n        segmentation (`torch.Tensor` or `numpy.array`):\n            A segmentation map of shape `(height, width)` where each value denotes a segment or class id.\n    Returns:\n        `List[List]`: A list of lists, where each list is the run-length encoding of a segment / class id.\n    \"\"\"\n    segment_ids = torch.unique(segmentation)\n\n    run_length_encodings = []\n    for idx in segment_ids:\n        mask = torch.where(segmentation == idx, 1, 0)\n        rle = binary_mask_to_rle(mask)\n        run_length_encodings.append(rle)\n\n    return run_length_encodings\n\n\n# Copied from transformers.models.detr.image_processing_detr.remove_low_and_no_objects\ndef remove_low_and_no_objects(masks, scores, labels, object_mask_threshold, num_labels):\n    \"\"\"\n    Binarize the given masks using `object_mask_threshold`, it returns the associated values of `masks`, `scores` and\n    `labels`.\n\n    Args:\n        masks (`torch.Tensor`):\n            A tensor of shape `(num_queries, height, width)`.\n        scores (`torch.Tensor`):\n            A tensor of shape `(num_queries)`.\n        labels (`torch.Tensor`):\n            A tensor of shape `(num_queries)`.\n        object_mask_threshold (`float`):\n            A number between 0 and 1 used to binarize the masks.\n    Raises:\n        `ValueError`: Raised when the first dimension doesn't match in all input tensors.\n    Returns:\n        `Tuple[`torch.Tensor`, `torch.Tensor`, `torch.Tensor`]`: The `masks`, `scores` and `labels` without the region\n         object_mask_threshold)\n\n    return masks[to_keep], scores[to_keep], labels[to_keep]\n\n\n# Copied from transformers.models.detr.image_processing_detr.check_segment_validity\ndef check_segment_validity(mask_labels, mask_probs, k, mask_threshold=0.5, overlap_mask_area_threshold=0.8):\n    # Get the mask associated with the k class\n    mask_k = mask_labels == k\n    mask_k_area = mask_k.sum()\n\n    # Compute the area of all the stuff in query k\n    original_area = (mask_probs[k] >= mask_threshold).sum()\n    mask_exists = mask_k_area > 0 and original_area > 0\n\n    # Eliminate disconnected tiny segments\n    if mask_exists:\n        area_ratio = mask_k_area / original_area\n        if not area_ratio.item() > overlap_mask_area_threshold:\n            mask_exists = False\n\n    return mask_exists, mask_k\n\n\n# Copied from transformers.models.detr.image_processing_detr.compute_segments\ndef compute_segments(\n    mask_probs,\n    pred_scores,\n    pred_labels,\n    mask_threshold: float = 0.5,\n    overlap_mask_area_threshold: float = 0.8,\n    label_ids_to_fuse: Optional[Set[int]] = None,\n    target_size: Tuple[int, int] = None,\n):\n    height = mask_probs.shape[1] if target_size is None else target_size[0]\n    width = mask_probs.shape[2] if target_size is None else target_size[1]\n\n    segmentation = torch.zeros((height, width), dtype=torch.int32, device=mask_probs.device)\n    segments: List[Dict] = []\n\n    if target_size is not None:\n        mask_probs = nn.functional.interpolate(\n            mask_probs.unsqueeze(0), size=target_size, mode=\"bilinear\", align_corners=False\n        )[0]\n\n    current_segment_id = 0\n\n    # Weigh each mask by its prediction score\n    mask_probs *= pred_scores.view(-1, 1, 1)\n    mask_labels = mask_probs.argmax(0)  # [height, width]\n\n    # Keep track of instances of each class\n    stuff_memory_list: Dict[str, int] = {}\n    for k in range(pred_labels.shape[0]):\n        pred_class = pred_labels[k].item()\n        should_fuse = pred_class in label_ids_to_fuse\n\n        # Check if mask exists and large enough to be a segment\n        mask_exists, mask_k = check_segment_validity(\n            mask_labels, mask_probs, k, mask_threshold, overlap_mask_area_threshold\n        )\n\n        if mask_exists:\n            if pred_class in stuff_memory_list:\n                current_segment_id = stuff_memory_list[pred_class]\n            else:\n                current_segment_id += 1\n\n            # Add current object segment to final segmentation map\n            segmentation[mask_k] = current_segment_id\n            segment_score = round(pred_scores[k].item(), 6)\n            segments.append(\n                {\n                    \"id\": current_segment_id,\n                    \"label_id\": pred_class,\n                    \"was_fused\": should_fuse,\n                    \"score\": segment_score,\n                }\n            )\n            if should_fuse:\n                stuff_memory_list[pred_class] = current_segment_id\n\n    return segmentation, segments\n\n\n# Copied from transformers.models.maskformer.image_processing_maskformer.convert_segmentation_map_to_binary_masks\ndef convert_segmentation_map_to_binary_masks(\n    segmentation_map: \"np.ndarray\",\n    instance_id_to_semantic_id: Optional[Dict[int, int]] = None,\n    ignore_index: Optional[int] = None,\n    reduce_labels: bool = False,\n):\n    if reduce_labels and ignore_index is None:\n        raise ValueError(\"If `reduce_labels` is True, `ignore_index` must be provided.\")\n\n    if reduce_labels:\n        segmentation_map = np.where(segmentation_map == 0, ignore_index, segmentation_map - 1)\n\n    # Get unique ids (class or instance ids based on input)\n    all_labels = np.unique(segmentation_map)\n\n    # Drop background label if applicable\n    if ignore_index is not None:\n        all_labels = all_labels[all_labels != ignore_index]\n\n    # Generate a binary mask for each object instance\n    binary_masks = [(segmentation_map == i) for i in all_labels]\n    binary_masks = np.stack(binary_masks, axis=0)  # (num_labels, height, width)\n\n    # Convert instance ids to class ids\n    if instance_id_to_semantic_id is not None:\n        labels = np.zeros(all_labels.shape[0])\n\n        for label in all_labels:\n            class_id = instance_id_to_semantic_id[label + 1 if reduce_labels else label]\n            labels[all_labels == label] = class_id - 1 if reduce_labels else class_id\n    else:\n        labels = all_labels\n\n    return binary_masks.astype(np.float32), labels.astype(np.int64)\n\n\ndef get_oneformer_resize_output_image_size(\n    image: np.ndarray,\n    size: Union[int, Tuple[int, int], List[int], Tuple[int]],\n    max_size: Optional[int] = None,\n    default_to_square: bool = True,\n) -> tuple:\n    \"\"\"\n    Computes the output size given the desired size.\n\n    Args:\n        input_image (`np.ndarray`):\n            The input image.\n        size (`int`, `Tuple[int, int]`, `List[int]`, `Tuple[int]`):\n            The size of the output image.\n        default_to_square (`bool`, *optional*, defaults to `True`):\n            Whether to default to square if no size is provided.\n        max_size (`int`, *optional*):\n            The maximum size of the output image.\n\n    Returns:\n        `Tuple[int, int]`: The output size.\n    \"\"\"\n    output_size = get_resize_output_image_size(\n        input_image=image, size=size, default_to_square=default_to_square, max_size=max_size\n    )\n    return output_size\n\n\ndef prepare_metadata(repo_path, class_info_file):\n    with open(hf_hub_download(repo_path, class_info_file, repo_type=\"dataset\"), \"r\") as f:\n        class_info = json.load(f)\n    metadata = {}\n    class_names = []\n    thing_ids = []\n    for key, info in class_info.items():\n        metadata[key] = info[\"name\"]\n        class_names.append(info[\"name\"])\n        if info[\"isthing\"]:\n            thing_ids.append(int(key))\n    metadata[\"thing_ids\"] = thing_ids\n    metadata[\"class_names\"] = class_names\n    return metadata\n\n\nclass OneFormerImageProcessor(BaseImageProcessor):\n    r\"\"\"\n    Constructs a OneFormer image processor. The image processor can be used to prepare image(s), task input(s) and\n    optional text inputs and targets for the model.\n\n    This image processor inherits from [`BaseImageProcessor`] which contains most of the main methods. Users should\n    refer to this superclass for more information regarding those methods.\n\n    Args:\n        do_resize (`bool`, *optional*, defaults to `True`):\n            Whether to resize the input to a certain `size`.\n        size (`int`, *optional*, defaults to 800):\n            Resize the input to the given size. Only has an effect if `do_resize` is set to `True`. If size is a\n            sequence like `(width, height)`, output size will be matched to this. If size is an int, smaller edge of\n            the image will be matched to this number. i.e, if `height > width`, then image will be rescaled to `(size *\n            height / width, size)`.\n        max_size (`int`, *optional*, defaults to 1333):\n            The largest size an image dimension can have (otherwise it's capped). Only has an effect if `do_resize` is\n            set to `True`.\n        resample (`int`, *optional*, defaults to `PIL.Image.Resampling.BILINEAR`):\n            An optional resampling filter. This can be one of `PIL.Image.Resampling.NEAREST`,\n            `PIL.Image.Resampling.BOX`, `PIL.Image.Resampling.BILINEAR`, `PIL.Image.Resampling.HAMMING`,\n            `PIL.Image.Resampling.BICUBIC` or `PIL.Image.Resampling.LANCZOS`. Only has an effect if `do_resize` is set\n            to `True`.\n        do_rescale (`bool`, *optional*, defaults to `True`):\n            Whether to rescale the input to a certain `scale`.\n        rescale_factor (`float`, *optional*, defaults to 1/ 255):\n            Rescale the input by the given factor. Only has an effect if `do_rescale` is set to `True`.\n        do_normalize (`bool`, *optional*, defaults to `True`):\n            Whether or not to normalize the input with mean and standard deviation.\n        image_mean (`int`, *optional*, defaults to `[0.485, 0.456, 0.406]`):\n            The sequence of means for each channel, to be used when normalizing images. Defaults to the ImageNet mean.\n        image_std (`int`, *optional*, defaults to `[0.229, 0.224, 0.225]`):\n            The sequence of standard deviations for each channel, to be used when normalizing images. Defaults to the\n            ImageNet std.\n        ignore_index (`int`, *optional*):\n            Label to be assigned to background pixels in segmentation maps. If provided, segmentation map pixels\n            denoted with 0 (background) will be replaced with `ignore_index`.\n        do_reduce_labels (`bool`, *optional*, defaults to `False`):\n            Whether or not to decrement all label values of segmentation maps by 1. Usually used for datasets where 0\n            is used for background, and background itself is not included in all classes of a dataset (e.g. ADE20k).\n            The background label will be replaced by `ignore_index`.\n        repo_path (`str`, defaults to `shi-labs/oneformer_demo`):\n            Dataset repository on huggingface hub containing the JSON file with class information for the dataset.\n        class_info_file (`str`):\n            JSON file containing class information for the dataset. It is stored inside on the `repo_path` dataset\n            repository.\n        num_text (`int`, *optional*):\n            Number of text entries in the text input list.\n    \"\"\"\n\n    model_input_names = [\"pixel_values\", \"pixel_mask\", \"task_inputs\"]\n\n    def __init__(\n        self,\n        do_resize: bool = True,\n        size: Dict[str, int] = None,\n        resample: PILImageResampling = PILImageResampling.BILINEAR,\n        do_rescale: bool = True,\n        rescale_factor: float = 1 / 255,\n        do_normalize: bool = True,\n        image_mean: Union[float, List[float]] = None,\n        image_std: Union[float, List[float]] = None,\n        ignore_index: Optional[int] = None,\n        do_reduce_labels: bool = False,\n        repo_path: str = \"shi-labs/oneformer_demo\",\n        class_info_file: str = None,\n        num_text: Optional[int] = None,\n        **kwargs,\n    ):\n        if \"max_size\" in kwargs:\n            self._max_size = kwargs.pop(\"max_size\")\n        else:\n            self._max_size = 1333\n\n        size = size if size is not None else {\"shortest_edge\": 800, \"longest_edge\": self._max_size}\n        size = get_size_dict(size, max_size=self._max_size, default_to_square=False)\n\n        if \"reduce_labels\" in kwargs:\n            warnings.warn(\n                \"The `reduce_labels` argument is deprecated and will be removed in v4.27. \"\n                \"Please use `do_reduce_labels` instead.\",\n                FutureWarning,\n            )\n            do_reduce_labels = kwargs.pop(\"reduce_labels\")\n\n        super().__init__(**kwargs)\n        self.do_resize = do_resize\n        self.size = size\n        self.resample = resample\n        self.do_rescale = do_rescale\n        self.rescale_factor = rescale_factor\n        self.do_normalize = do_normalize\n        self.image_mean = image_mean if image_mean is not None else IMAGENET_DEFAULT_MEAN\n        self.image_std = image_std if image_std is not None else IMAGENET_DEFAULT_STD\n        self.ignore_index = ignore_index\n        self.do_reduce_labels = do_reduce_labels\n        self.class_info_file = class_info_file\n        self.repo_path = repo_path\n        self.metadata = prepare_metadata(repo_path, class_info_file)\n        self.num_text = num_text\n\n    def resize(\n        self,\n        image: np.ndarray,\n        size: Dict[str, int],\n        resample: PILImageResampling = PILImageResampling.BILINEAR,\n        data_format=None,\n        **kwargs,\n    ) -> np.ndarray:\n        \"\"\"\n        Resize the image to the given size. Size can be min_size (scalar) or `(height, width)` tuple. If size is an\n        int, smaller edge of the image will be matched to this number.\n        \"\"\"\n        if \"max_size\" in kwargs:\n            warnings.warn(\n                \"The `max_size` parameter is deprecated and will be removed in v4.27. \"\n                \"Please specify in `size['longest_edge'] instead`.\",\n                FutureWarning,\n            )\n            max_size = kwargs.pop(\"max_size\")\n        else:\n            max_size = None\n        size = get_size_dict(size, max_size=max_size, default_to_square=False)\n        if \"shortest_edge\" in size and \"longest_edge\" in size:\n            size, max_size = size[\"shortest_edge\"], size[\"longest_edge\"]\n        elif \"height\" in size and \"width\" in size:\n            size = (size[\"height\"], size[\"width\"])\n            max_size = None\n        else:\n            raise ValueError(\n                \"Size must contain 'height' and 'width' keys or 'shortest_edge' and 'longest_edge' keys. Got\"\n                f\" {size.keys()}.\"\n            )\n        size = get_oneformer_resize_output_image_size(\n            image=image,\n            size=size,\n            max_size=max_size,\n            default_to_square=False,\n        )\n        image = resize(image, size=size, resample=resample, data_format=data_format)\n        return image\n\n    # Copied from transformers.models.maskformer.image_processing_maskformer.MaskFormerImageProcessor.rescale\n    def rescale(\n        self, image: np.ndarray, rescale_factor: float, data_format: Optional[ChannelDimension] = None\n    ) -> np.ndarray:\n        \"\"\"\n        Rescale the image by the given factor.\n        \"\"\"\n        return rescale(image, rescale_factor, data_format=data_format)\n\n    # Copied from transformers.models.detr.image_processing_detr.DetrImageProcessor.normalize\n    def normalize(\n        self,\n        image: np.ndarray,\n        mean: Union[float, Iterable[float]],\n        std: Union[float, Iterable[float]],\n        data_format: Optional[ChannelDimension] = None,\n    ) -> np.ndarray:\n        \"\"\"\n        Normalize the image with the given mean and standard deviation.\n        \"\"\"\n        return normalize(image, mean=mean, std=std, data_format=data_format)\n\n    # Copied from transformers.models.maskformer.image_processing_maskformer.MaskFormerImageProcessor.convert_segmentation_map_to_binary_masks\n    def convert_segmentation_map_to_binary_masks(\n        self,\n        segmentation_map: \"np.ndarray\",\n        instance_id_to_semantic_id: Optional[Dict[int, int]] = None,\n        ignore_index: Optional[int] = None,\n        reduce_labels: bool = False,\n        **kwargs,\n    ):\n        reduce_labels = reduce_labels if reduce_labels is not None else self.reduce_labels\n        ignore_index = ignore_index if ignore_index is not None else self.ignore_index\n        return convert_segmentation_map_to_binary_masks(\n            segmentation_map=segmentation_map,\n            instance_id_to_semantic_id=instance_id_to_semantic_id,\n            ignore_index=ignore_index,\n            reduce_labels=reduce_labels,\n        )\n\n    def __call__(self, images, task_inputs=None, segmentation_maps=None, **kwargs) -> BatchFeature:\n        return self.preprocess(images, task_inputs=task_inputs, segmentation_maps=segmentation_maps, **kwargs)\n\n    def _preprocess(\n        self,\n        image: ImageInput,\n        do_resize: bool = None,\n        size: Dict[str, int] = None,\n        resample: PILImageResampling = None,\n        do_rescale: bool = None,\n        rescale_factor: float = None,\n        do_normalize: bool = None,\n        image_mean: Optional[Union[float, List[float]]] = None,\n        image_std: Optional[Union[float, List[float]]] = None,\n    ):\n        if do_resize:\n            image = self.resize(image, size=size, resample=resample)\n        if do_rescale:\n            image = self.rescale(image, rescale_factor=rescale_factor)\n        if do_normalize:\n            image = self.normalize(image, mean=image_mean, std=image_std)\n        return image\n\n    def _preprocess_image(\n        self,\n        image: ImageInput,\n        do_resize: bool = None,\n        size: Dict[str, int] = None,\n        resample: PILImageResampling = None,\n        do_rescale: bool = None,\n        rescale_factor: float = None,\n        do_normalize: bool = None,\n        image_mean: Optional[Union[float, List[float]]] = None,\n        image_std: Optional[Union[float, List[float]]] = None,\n        data_format: Optional[Union[str, ChannelDimension]] = None,\n    ) -> np.ndarray:\n        \"\"\"Preprocesses a single image.\"\"\"\n        # All transformations expect numpy arrays.\n        image = to_numpy_array(image)\n        image = self._preprocess(\n            image=image,\n            do_resize=do_resize,\n            size=size,\n            resample=resample,\n            do_rescale=do_rescale,\n            rescale_factor=rescale_factor,\n            do_normalize=do_normalize,\n            image_mean=image_mean,\n            image_std=image_std,\n        )\n        if data_format is not None:\n            image = to_channel_dimension_format(image, data_format)\n        return image\n\n    def _preprocess_mask(\n        self,\n        segmentation_map: ImageInput,\n        do_resize: bool = None,\n        size: Dict[str, int] = None,\n    ) -> np.ndarray:\n        \"\"\"Preprocesses a single mask.\"\"\"\n        segmentation_map = to_numpy_array(segmentation_map)\n        # Add channel dimension if missing - needed for certain transformations\n        added_channel_dim = False\n        if segmentation_map.ndim == 2:\n            added_channel_dim = True\n            segmentation_map = segmentation_map[None, ...]\n        # TODO: (Amy)\n        # Remork segmentation map processing to include reducing labels and resizing which doesn't\n        # drop segment IDs > 255.\n        segmentation_map = self._preprocess(\n            image=segmentation_map,\n            do_resize=do_resize,\n            resample=PILImageResampling.NEAREST,\n            size=size,\n            do_rescale=False,\n            do_normalize=False,\n        )\n        # Remove extra channel dimension if added for processing\n        if added_channel_dim:\n            segmentation_map = segmentation_map.squeeze(0)\n        return segmentation_map\n\n    def preprocess(\n        self,\n        images: ImageInput,\n        task_inputs: Optional[List[str]] = None,\n        segmentation_maps: Optional[ImageInput] = None,\n        instance_id_to_semantic_id: Optional[Dict[int, int]] = None,\n        do_resize: Optional[bool] = None,\n        size: Optional[Dict[str, int]] = None,\n        resample: PILImageResampling = None,\n        do_rescale: Optional[bool] = None,\n        rescale_factor: Optional[float] = None,\n        do_normalize: Optional[bool] = None,\n        image_mean: Optional[Union[float, List[float]]] = None,\n        image_std: Optional[Union[float, List[float]]] = None,\n        ignore_index: Optional[int] = None,\n        do_reduce_labels: Optional[bool] = None,\n        return_tensors: Optional[Union[str, TensorType]] = None,\n        data_format: Union[str, ChannelDimension] = ChannelDimension.FIRST,\n        **kwargs,\n    ) -> BatchFeature:\n        if \"pad_and_return_pixel_mask\" in kwargs:\n            warnings.warn(\n                \"The `pad_and_return_pixel_mask` argument is deprecated and will be removed in v4.27\",\n                FutureWarning,\n            )\n        if \"reduce_labels\" in kwargs:\n            warnings.warn(\n                \"The `reduce_labels` argument is deprecated and will be removed in a v4.27. Please use\"\n                \" `do_reduce_labels` instead.\",\n                FutureWarning,\n            )\n            if do_reduce_labels is not None:\n                raise ValueError(\n                    \"You cannot use both `reduce_labels` and `do_reduce_labels` arguments. Please use\"\n                    \" `do_reduce_labels` instead.\"\n                )\n            do_reduce_labels = kwargs.pop(\"reduce_labels\")\n\n        if task_inputs is None:\n            # Default value\n            task_inputs = [\"panoptic\"]\n\n        do_resize = do_resize if do_resize is not None else self.do_resize\n        size = size if size is not None else self.size\n        size = get_size_dict(size, default_to_square=False, max_size=self._max_size)\n        resample = resample if resample is not None else self.resample\n        do_rescale = do_rescale if do_rescale is not None else self.do_rescale\n        rescale_factor = rescale_factor if rescale_factor is not None else self.rescale_factor\n        do_normalize = do_normalize if do_normalize is not None else self.do_normalize\n        image_mean = image_mean if image_mean is not None else self.image_mean\n        image_std = image_std if image_std is not None else self.image_std\n        ignore_index = ignore_index if ignore_index is not None else self.ignore_index\n        do_reduce_labels = do_reduce_labels if do_reduce_labels is not None else self.do_reduce_labels\n\n        if do_resize is not None and size is None:\n            raise ValueError(\"If `do_resize` is True, `size` must be provided.\")\n\n        if do_rescale is not None and rescale_factor is None:\n            raise ValueError(\"If `do_rescale` is True, `rescale_factor` must be provided.\")\n\n        if do_normalize is not None and (image_mean is None or image_std is None):\n            raise ValueError(\"If `do_normalize` is True, `image_mean` and `image_std` must be provided.\")\n\n        if not valid_images(images):\n            raise ValueError(\n                \"Invalid image type. Must be of type PIL.Image.Image, numpy.ndarray, \"\n                \"torch.Tensor, tf.Tensor or jax.ndarray.\"\n            )\n\n        if segmentation_maps is not None and not valid_images(segmentation_maps):\n            raise ValueError(\n                \"Invalid segmentation map type. Must be of type PIL.Image.Image, numpy.ndarray, \"\n                \"torch.Tensor, tf.Tensor or jax.ndarray.\"\n            )\n\n        images = make_list_of_images(images)\n        if segmentation_maps is not None:\n            segmentation_maps = make_list_of_images(segmentation_maps, expected_ndims=2)\n\n        if segmentation_maps is not None and len(images) != len(segmentation_maps):\n            raise ValueError(\"Images and segmentation maps must have the same length.\")\n\n        images = [\n            self._preprocess_image(\n                image,\n                do_resize=do_resize,\n                size=size,\n                resample=resample,\n                do_rescale=do_rescale,\n                rescale_factor=rescale_factor,\n                do_normalize=do_normalize,\n                image_mean=image_mean,\n                image_std=image_std,\n                data_format=data_format,\n            )\n            for image in images\n        ]\n\n        if segmentation_maps is not None:\n            segmentation_maps = [\n                self._preprocess_mask(segmentation_map, do_resize, size) for segmentation_map in segmentation_maps\n            ]\n        encoded_inputs = self.encode_inputs(\n            images,\n            task_inputs,\n            segmentation_maps,\n            instance_id_to_semantic_id,\n            ignore_index,\n            do_reduce_labels,\n            return_tensors,\n        )\n        return encoded_inputs\n\n    # Copied from transformers.models.detr.image_processing_detr.DetrImageProcessor._pad_image\n    def _pad_image(\n        self,\n        image: np.ndarray,\n        output_size: Tuple[int, int],\n        constant_values: Union[float, Iterable[float]] = 0,\n        data_format: Optional[ChannelDimension] = None,\n    ) -> np.ndarray:\n        \"\"\"\n        Pad an image with zeros to the given size.\n        \"\"\"\n        input_height, input_width = get_image_size(image)\n        output_height, output_width = output_size\n\n        pad_bottom = output_height - input_height\n        pad_right = output_width - input_width\n        padding = ((0, pad_bottom), (0, pad_right))\n        padded_image = pad(\n            image, padding, mode=PaddingMode.CONSTANT, constant_values=constant_values, data_format=data_format\n        )\n        return padded_image\n\n    # Copied from transformers.models.detr.image_processing_detr.DetrImageProcessor.pad\n    def pad(\n        self,\n        images: List[np.ndarray],\n        constant_values: Union[float, Iterable[float]] = 0,\n        return_pixel_mask: bool = True,\n        return_tensors: Optional[Union[str, TensorType]] = None,\n        data_format: Optional[ChannelDimension] = None,\n    ) -> np.ndarray:\n        \"\"\"\n        Pads a batch of images to the bottom and right of the image with zeros to the size of largest height and width\n        in the batch and optionally returns their corresponding pixel mask.\n\n        Args:\n            image (`np.ndarray`):\n                Image to pad.\n            constant_values (`float` or `Iterable[float]`, *optional*):\n                The value to use for the padding if `mode` is `\"constant\"`.\n            return_pixel_mask (`bool`, *optional*, defaults to `True`):\n                Whether to return a pixel mask.\n            input_channel_dimension (`ChannelDimension`, *optional*):\n                The channel dimension format of the image. If not provided, it will be inferred from the input image.\n            data_format (`str` or `ChannelDimension`, *optional*):\n                The channel dimension format of the image. If not provided, it will be the same as the input image.\n        \"\"\"\n        pad_size = get_max_height_width(images)\n\n        padded_images = [\n            self._pad_image(image, pad_size, constant_values=constant_values, data_format=data_format)\n            for image in images\n        ]\n        data = {\"pixel_values\": padded_images}\n\n        if return_pixel_mask:\n            masks = [make_pixel_mask(image=image, output_size=pad_size) for image in images]\n            data[\"pixel_mask\"] = masks\n\n        return BatchFeature(data=data, tensor_type=return_tensors)\n\n    def get_semantic_annotations(self, label, num_class_obj):\n        annotation_classes = label[\"classes\"]\n        annotation_masks = label[\"masks\"]\n\n        texts = [\"a semantic photo\"] * self.num_text\n        classes = []\n        masks = []\n\n        for idx in range(len(annotation_classes)):\n            class_id = annotation_classes[idx]\n            mask = annotation_masks[idx]\n            if not np.all(mask is False):\n                if class_id not in classes:\n                    cls_name = self.metadata[str(class_id)]\n                    classes.append(class_id)\n                    masks.append(mask)\n                    num_class_obj[cls_name] += 1\n                else:\n                    idx = classes.index(class_id)\n                    masks[idx] += mask\n                    masks[idx] = np.clip(masks[idx], 0, 1)\n\n        num = 0\n        for i, cls_name in enumerate(self.metadata[\"class_names\"]):\n            if num_class_obj[cls_name] > 0:\n                for _ in range(num_class_obj[cls_name]):\n                    if num >= len(texts):\n                        break\n                    texts[num] = f\"a photo with a {cls_name}\"\n                    num += 1\n\n        classes = np.array(classes)\n        masks = np.array(masks)\n        return classes, masks, texts\n\n    def get_instance_annotations(self, label, num_class_obj):\n        annotation_classes = label[\"classes\"]\n        annotation_masks = label[\"masks\"]\n\n        texts = [\"an instance photo\"] * self.num_text\n        classes = []\n        masks = []\n\n        for idx in range(len(annotation_classes)):\n            class_id = annotation_classes[idx]\n            mask = annotation_masks[idx]\n\n            if class_id in self.metadata[\"thing_ids\"]:\n                if not np.all(mask is False):\n                    cls_name = self.metadata[str(class_id)]\n                    classes.append(class_id)\n                    masks.append(mask)\n                    num_class_obj[cls_name] += 1\n\n        num = 0\n        for i, cls_name in enumerate(self.metadata[\"class_names\"]):\n            if num_class_obj[cls_name] > 0:\n                for _ in range(num_class_obj[cls_name]):\n                    if num >= len(texts):\n                        break\n                    texts[num] = f\"a photo with a {cls_name}\"\n                    num += 1\n\n        classes = np.array(classes)\n        masks = np.array(masks)\n        return classes, masks, texts\n\n    def get_panoptic_annotations(self, label, num_class_obj):\n        annotation_classes = label[\"classes\"]\n        annotation_masks = label[\"masks\"]\n\n        texts = [\"an panoptic photo\"] * self.num_text\n        classes = []\n        masks = []\n\n        for idx in range(len(annotation_classes)):\n            class_id = annotation_classes[idx]\n            mask = annotation_masks[idx].data\n            if not np.all(mask is False):\n                cls_name = self.metadata[str(class_id)]\n                classes.append(class_id)\n                masks.append(mask)\n                num_class_obj[cls_name] += 1\n\n        num = 0\n        for i, cls_name in enumerate(self.metadata[\"class_names\"]):\n            if num_class_obj[cls_name] > 0:\n                for _ in range(num_class_obj[cls_name]):\n                    if num >= len(texts):\n                        break\n                    texts[num] = f\"a photo with a {cls_name}\"\n                    num += 1\n\n        classes = np.array(classes)\n        masks = np.array(masks)\n        return classes, masks, texts\n\n    def encode_inputs(\n        self,\n        pixel_values_list: List[ImageInput],\n        task_inputs: List[str],\n        segmentation_maps: ImageInput = None,\n        instance_id_to_semantic_id: Optional[Union[List[Dict[int, int]], Dict[int, int]]] = None,\n        ignore_index: Optional[int] = None,\n        reduce_labels: bool = False,\n        return_tensors: Optional[Union[str, TensorType]] = None,\n        **kwargs,\n    ):\n        \"\"\"\n        Pad images up to the largest image in a batch and create a corresponding `pixel_mask`.\n\n        OneFormer addresses semantic segmentation with a mask classification paradigm, thus input segmentation maps\n        will be converted to lists of binary masks and their respective labels. Let's see an example, assuming\n        `segmentation_maps = [[2,6,7,9]]`, the output will contain `mask_labels =\n        [[1,0,0,0],[0,1,0,0],[0,0,1,0],[0,0,0,1]]` (four binary masks) and `class_labels = [2,6,7,9]`, the labels for\n        each mask.\n\n        Args:\n            pixel_values_list (`List[ImageInput]`):\n                List of images (pixel values) to be padded. Each image should be a tensor of shape `(channels, height,\n                width)`.\n\n            task_inputs (`List[str]`):\n                List of task values.\n\n            segmentation_maps (`ImageInput`, *optional*):\n                The corresponding semantic segmentation maps with the pixel-wise annotations.\n\n             (`bool`, *optional*, defaults to `True`):\n                Whether or not to pad images up to the largest image in a batch and create a pixel mask.\n\n                If left to the default, will return a pixel mask that is:\n\n                - 1 for pixels that are real (i.e. **not masked**),\n                - 0 for pixels that are padding (i.e. **masked**).\n\n            instance_id_to_semantic_id (`List[Dict[int, int]]` or `Dict[int, int]`, *optional*):\n                A mapping between object instance ids and class ids. If passed, `segmentation_maps` is treated as an\n                instance segmentation map where each pixel represents an instance id. Can be provided as a single\n                dictionary with a global/dataset-level mapping or as a list of dictionaries (one per image), to map\n                instance ids in each image separately.\n\n            return_tensors (`str` or [`~file_utils.TensorType`], *optional*):\n                If set, will return tensors instead of NumPy arrays. If set to `'pt'`, return PyTorch `torch.Tensor`\n                objects.\n\n        Returns:\n            [`BatchFeature`]: A [`BatchFeature`] with the following fields:\n\n            - **pixel_values** -- Pixel values to be fed to a model.\n            - **pixel_mask** -- Pixel mask to be fed to a model (when `=True` or if `pixel_mask` is in\n              `self.model_input_names`).\n            - **mask_labels** -- Optional list of mask labels of shape `(labels, height, width)` to be fed to a model\n              (when `annotations` are provided).\n            - **class_labels** -- Optional list of class labels of shape `(labels)` to be fed to a model (when\n              `annotations` are provided). They identify the labels of `mask_labels`, e.g. the label of\n              `mask_labels[i][j]` if `class_labels[i][j]`.\n            - **text_inputs** -- Optional list of text string entries to be fed to a model (when `annotations` are\n              provided). They identify the binary masks present in the image.\n        \"\"\"\n        if \"pad_and_return_pixel_mask\" in kwargs:\n            warnings.warn(\n                \"The `pad_and_return_pixel_mask` argument has no effect and will be removed in v4.27\", FutureWarning\n            )\n\n        ignore_index = self.ignore_index if ignore_index is None else ignore_index\n        reduce_labels = self.do_reduce_labels if reduce_labels is None else reduce_labels\n        pixel_values_list = [to_numpy_array(pixel_values) for pixel_values in pixel_values_list]\n        pad_size = get_max_height_width(pixel_values_list)\n        encoded_inputs = self.pad(pixel_values_list, return_tensors=return_tensors)\n\n        annotations = None\n        if segmentation_maps is not None:\n            segmentation_maps = map(np.array, segmentation_maps)\n            annotations = []\n            for idx, segmentation_map in enumerate(segmentation_maps):\n                # Use instance2class_id mapping per image\n                if isinstance(instance_id_to_semantic_id, list):\n                    instance_id = instance_id_to_semantic_id[idx]\n                else:\n                    instance_id = instance_id_to_semantic_id\n                # Use instance2class_id mapping per image\n                masks, classes = self.convert_segmentation_map_to_binary_masks(\n                    segmentation_map, instance_id, ignore_index=ignore_index, reduce_labels=reduce_labels\n                )\n                annotations.append({\"masks\": masks, \"classes\": classes})\n\n        if annotations is not None:\n            mask_labels = []\n            class_labels = []\n            text_inputs = []\n\n            num_class_obj = {}\n            for cls_name in self.metadata[\"class_names\"]:\n                num_class_obj[cls_name] = 0\n\n            for i, label in enumerate(annotations):\n                task = task_inputs[i]\n                if task == \"semantic\":\n                    classes, masks, texts = self.get_semantic_annotations(label, num_class_obj)\n                elif task == \"instance\":\n                    classes, masks, texts = self.get_instance_annotations(label, num_class_obj)\n                elif task == \"panoptic\":\n                    classes, masks, texts = self.get_panoptic_annotations(label, num_class_obj)\n                else:\n                    raise ValueError(f\"{task} was not expected, expected `semantic`, `instance` or `panoptic`\")\n\n                # we cannot batch them since they don't share a common class size\n                masks = [mask[None, ...] for mask in masks]\n                masks = [\n                    self._pad_image(image=mask, output_size=pad_size, constant_values=ignore_index) for mask in masks\n                ]\n                masks = np.concatenate(masks, axis=0)\n                mask_labels.append(torch.from_numpy(masks))\n                class_labels.append(torch.from_numpy(classes).long())\n                text_inputs.append(texts)\n\n            encoded_inputs[\"mask_labels\"] = mask_labels\n            encoded_inputs[\"class_labels\"] = class_labels\n            encoded_inputs[\"text_inputs\"] = text_inputs\n\n        # This needs to be tokenized before sending to the model.\n        encoded_inputs[\"task_inputs\"] = [f\"the task is {task_input}\" for task_input in task_inputs]\n\n        return encoded_inputs\n\n    # Copied from transformers.models.maskformer.image_processing_maskformer.MaskFormerImageProcessor.post_process_semantic_segmentation\n    def post_process_semantic_segmentation(\n        self, outputs, target_sizes: Optional[List[Tuple[int, int]]] = None\n    ) -> \"torch.Tensor\":\n        \"\"\"\n        Converts the output of [`MaskFormerForInstanceSegmentation`] into semantic segmentation maps. Only supports\n        PyTorch.\n\n        Args:\n            outputs ([`MaskFormerForInstanceSegmentation`]):\n                Raw outputs of the model.\n            target_sizes (`List[Tuple[int, int]]`, *optional*):\n                List of length (batch_size), where each list item (`Tuple[int, int]]`) corresponds to the requested\n                final size (height, width) of each prediction. If left to None, predictions will not be resized.\n        Returns:\n            `List[torch.Tensor]`:\n                A list of length `batch_size`, where each item is a semantic segmentation map of shape (height, width)\n                corresponding to the target_sizes entry (if `target_sizes` is specified). Each entry of each\n                `torch.Tensor` correspond to a semantic class id.\n        \"\"\"\n        class_queries_logits = outputs.class_queries_logits  # [batch_size, num_queries, num_classes+1]\n        masks_queries_logits = outputs.masks_queries_logits  # [batch_size, num_queries, height, width]\n\n        # Remove the null class `[..., :-1]`\n        masks_classes = class_queries_logits.softmax(dim=-1)[..., :-1]\n        masks_probs = masks_queries_logits.sigmoid()  # [batch_size, num_queries, height, width]\n\n        # Semantic segmentation logits of shape (batch_size, num_classes, height, width)\n        segmentation = torch.einsum(\"bqc, bqhw -> bchw\", masks_classes, masks_probs)\n        batch_size = class_queries_logits.shape[0]\n\n        # Resize logits and compute semantic segmentation maps\n        if target_sizes is not None:\n            if batch_size != len(target_sizes):\n                raise ValueError(\n                    \"Make sure that you pass in as many target sizes as the batch dimension of the logits\"\n                )\n\n            semantic_segmentation = []\n            for idx in range(batch_size):\n                resized_logits = torch.nn.functional.interpolate(\n                    segmentation[idx].unsqueeze(dim=0), size=target_sizes[idx], mode=\"bilinear\", align_corners=False\n                )\n                semantic_map = resized_logits[0].argmax(dim=0)\n                semantic_segmentation.append(semantic_map)\n        else:\n            semantic_segmentation = segmentation.argmax(dim=1)\n            semantic_segmentation = [semantic_segmentation[i] for i in range(semantic_segmentation.shape[0])]\n\n        return semantic_segmentation\n\n    def post_process_instance_segmentation(\n        self,\n        outputs,\n        task_type: str = \"instance\",\n        is_demo: bool = True,\n        threshold: float = 0.5,\n        mask_threshold: float = 0.5,\n        overlap_mask_area_threshold: float = 0.8,\n        target_sizes: Optional[List[Tuple[int, int]]] = None,\n        return_coco_annotation: Optional[bool] = False,\n    ):\n        \"\"\"\n        Converts the output of [`OneFormerForUniversalSegmentationOutput`] into image instance segmentation\n        predictions. Only supports PyTorch.\n\n        Args:\n            outputs ([`OneFormerForUniversalSegmentationOutput`]):\n                The outputs from [`OneFormerForUniversalSegmentationOutput`].\n            task_type (`str`, *optional)*, defaults to \"instance\"):\n                The post processing depends on the task token input. If the `task_type` is \"panoptic\", we need to\n                ignore the stuff predictions.\n            is_demo (`bool`, *optional)*, defaults to `True`):\n                Whether the model is in demo mode. If true, use threshold to predict final masks.\n            threshold (`float`, *optional*, defaults to 0.5):\n                The probability score threshold to keep predicted instance masks.\n            mask_threshold (`float`, *optional*, defaults to 0.5):\n                Threshold to use when turning the predicted masks into binary values.\n            overlap_mask_area_threshold (`float`, *optional*, defaults to 0.8):\n                The overlap mask area threshold to merge or discard small disconnected parts within each binary\n                instance mask.\n            target_sizes (`List[Tuple]`, *optional*):\n                List of length (batch_size), where each list item (`Tuple[int, int]]`) corresponds to the requested\n                final size (height, width) of each prediction in batch. If left to None, predictions will not be\n                resized.\n            return_coco_annotation (`bool`, *optional)*, defaults to `False`):\n                Whether to return predictions in COCO format.\n\n        Returns:\n            `List[Dict]`: A list of dictionaries, one per image, each dictionary containing two keys:\n            - **segmentation** -- a tensor of shape `(height, width)` where each pixel represents a `segment_id`, set\n              to `None` if no mask if found above `threshold`. If `target_sizes` is specified, segmentation is resized\n              to the corresponding `target_sizes` entry.\n            - **segments_info** -- A dictionary that contains additional information on each segment.\n                - **id** -- an integer representing the `segment_id`.\n                - **label_id** -- An integer representing the label / semantic class id corresponding to `segment_id`.\n                - **was_fused** -- a boolean, `True` if `label_id` was in `label_ids_to_fuse`, `False` otherwise.\n                  Multiple instances of the same class / label were fused and assigned a single `segment_id`.\n                - **score** -- Prediction score of segment with `segment_id`.\n        \"\"\"\n        class_queries_logits = outputs.class_queries_logits  # [batch_size, num_queries, num_classes+1]\n        masks_queries_logits = outputs.masks_queries_logits  # [batch_size, num_queries, height, width]\n\n        batch_size = class_queries_logits.shape[0]\n        num_queries = class_queries_logits.shape[1]\n        num_classes = class_queries_logits.shape[-1] - 1\n\n        # Loop over items in batch size\n        results: List[Dict[str, torch.Tensor]] = []\n\n        for i in range(batch_size):\n            # [Q, K]\n            scores = torch.nn.functional.softmax(class_queries_logits[i], dim=-1)[:, :-1]\n            labels = torch.arange(num_classes).unsqueeze(0).repeat(num_queries, 1).flatten(0, 1)\n\n            # scores_per_image, topk_indices = scores.flatten(0, 1).topk(self.num_queries, sorted=False)\n            scores_per_image, topk_indices = scores.flatten(0, 1).topk(num_queries, sorted=False)\n            labels_per_image = labels[topk_indices]\n\n            topk_indices = torch_int_div(topk_indices, num_classes)\n            # mask_pred = mask_pred.unsqueeze(1).repeat(1, self.sem_seg_head.num_classes, 1).flatten(0, 1)\n            mask_pred = masks_queries_logits[i][topk_indices]\n\n            # Only consider scores with confidence over [threshold] for demo\n            if is_demo:\n                keep = scores_per_image > threshold\n                scores_per_image = scores_per_image[keep]\n                labels_per_image = labels_per_image[keep]\n                mask_pred = mask_pred[keep]\n\n            # if this is panoptic segmentation, we only keep the \"thing\" classes\n            if task_type == \"panoptic\":\n                keep = torch.zeros_like(scores_per_image).bool()\n                for i, lab in enumerate(labels_per_image):\n                    keep[i] = lab in self.metadata[\"thing_ids\"]\n\n                scores_per_image = scores_per_image[keep]\n                labels_per_image = labels_per_image[keep]\n                mask_pred = mask_pred[keep]\n\n            if mask_pred.shape[0]  List[Dict]:\n        \"\"\"\n        Converts the output of [`MaskFormerForInstanceSegmentationOutput`] into image panoptic segmentation\n        predictions. Only supports PyTorch.\n\n        Args:\n            outputs ([`MaskFormerForInstanceSegmentationOutput`]):\n                The outputs from [`MaskFormerForInstanceSegmentation`].\n            threshold (`float`, *optional*, defaults to 0.5):\n                The probability score threshold to keep predicted instance masks.\n            mask_threshold (`float`, *optional*, defaults to 0.5):\n                Threshold to use when turning the predicted masks into binary values.\n            overlap_mask_area_threshold (`float`, *optional*, defaults to 0.8):\n                The overlap mask area threshold to merge or discard small disconnected parts within each binary\n                instance mask.\n            label_ids_to_fuse (`Set[int]`, *optional*):\n                The labels in this state will have all their instances be fused together. For instance we could say\n                there can only be one sky in an image, but several persons, so the label ID for sky would be in that\n                set, but not the one for person.\n            target_sizes (`List[Tuple]`, *optional*):\n                List of length (batch_size), where each list item (`Tuple[int, int]]`) corresponds to the requested\n                final size (height, width) of each prediction in batch. If left to None, predictions will not be\n                resized.\n\n        Returns:\n            `List[Dict]`: A list of dictionaries, one per image, each dictionary containing two keys:\n            - **segmentation** -- a tensor of shape `(height, width)` where each pixel represents a `segment_id`, set\n              to `None` if no mask if found above `threshold`. If `target_sizes` is specified, segmentation is resized\n              to the corresponding `target_sizes` entry.\n            - **segments_info** -- A dictionary that contains additional information on each segment.\n                - **id** -- an integer representing the `segment_id`.\n                - **label_id** -- An integer representing the label / semantic class id corresponding to `segment_id`.\n                - **was_fused** -- a boolean, `True` if `label_id` was in `label_ids_to_fuse`, `False` otherwise.\n                  Multiple instances of the same class / label were fused and assigned a single `segment_id`.\n                - **score** -- Prediction score of segment with `segment_id`.\n        \"\"\"\n\n        if label_ids_to_fuse is None:\n            logger.warning(\"`label_ids_to_fuse` unset. No instance will be fused.\")\n            label_ids_to_fuse = set()\n\n        class_queries_logits = outputs.class_queries_logits  # [batch_size, num_queries, num_classes+1]\n        masks_queries_logits = outputs.masks_queries_logits  # [batch_size, num_queries, height, width]\n\n        batch_size = class_queries_logits.shape[0]\n        num_labels = class_queries_logits.shape[-1] - 1\n\n        mask_probs = masks_queries_logits.sigmoid()  # [batch_size, num_queries, height, width]\n\n        # Predicted label and score of each query (batch_size, num_queries)\n        pred_scores, pred_labels = nn.functional.softmax(class_queries_logits, dim=-1).max(-1)\n\n        # Loop over items in batch size\n        results: List[Dict[str, TensorType]] = []\n\n        for i in range(batch_size):\n            mask_probs_item, pred_scores_item, pred_labels_item = remove_low_and_no_objects(\n                mask_probs[i], pred_scores[i], pred_labels[i], threshold, num_labels\n            )\n\n            # No mask found\n            if mask_probs_item.shape[0]  List[Any]:\n    \"\"\"\n    Return the maximum value across all indices of an iterable of values.\n    \"\"\"\n    return [max(values_i) for values_i in zip(*values)]\n\n\n# Copied from transformers.models.detr.image_processing_detr.get_max_height_width\ndef get_max_height_width(images: List[np.ndarray]) -> List[int]:\n    \"\"\"\n    Get the maximum height and width across all images in a batch.\n    \"\"\"\n    input_channel_dimension = infer_channel_dimension_format(images[0])\n\n    if input_channel_dimension == ChannelDimension.FIRST:\n        _, max_height, max_width = max_across_indices([img.shape for img in images])\n    elif input_channel_dimension == ChannelDimension.LAST:\n        max_height, max_width, _ = max_across_indices([img.shape for img in images])\n    else:\n        raise ValueError(f\"Invalid channel dimension format: {input_channel_dimension}\")\n    return (max_height, max_width)\n\n\n# Copied from transformers.models.detr.image_processing_detr.make_pixel_mask\ndef make_pixel_mask(image: np.ndarray, output_size: Tuple[int, int]) -> np.ndarray:\n    \"\"\"\n    Make a pixel mask for the image, where 1 indicates a valid pixel and 0 indicates padding.\n\n    Args:\n        image (`np.ndarray`):\n            Image to make the pixel mask for.\n        output_size (`Tuple[int, int]`):\n            Output size of the mask.\n    \"\"\"\n    input_height, input_width = get_image_size(image)\n    mask = np.zeros(output_size, dtype=np.int64)\n    mask[:input_height, :input_width] = 1\n    return mask\n\n\n# Copied from transformers.models.detr.image_processing_detr.binary_mask_to_rle\ndef binary_mask_to_rle(mask):\n    \"\"\"\n    Converts given binary mask of shape `(height, width)` to the run-length encoding (RLE) format.\n\n    Args:\n        mask (`torch.Tensor` or `numpy.array`):\n            A binary mask tensor of shape `(height, width)` where 0 denotes background and 1 denotes the target\n            segment_id or class_id.\n    Returns:\n        `List`: Run-length encoded list of the binary mask. Refer to COCO API for more information about the RLE\n        format.\n    \"\"\"\n    if is_torch_tensor(mask):\n        mask = mask.numpy()\n\n    pixels = mask.flatten()\n    pixels = np.concatenate([[0], pixels, [0]])\n    runs = np.where(pixels[1:] != pixels[:-1])[0] + 1\n    runs[1::2] -= runs[::2]\n    return list(runs)\n\n\n# Copied from transformers.models.detr.image_processing_detr.convert_segmentation_to_rle\ndef convert_segmentation_to_rle(segmentation):\n    \"\"\"\n    Converts given segmentation map of shape `(height, width)` to the run-length encoding (RLE) format.\n\n    Args:\n        segmentation (`torch.Tensor` or `numpy.array`):\n            A segmentation map of shape `(height, width)` where each value denotes a segment or class id.\n    Returns:\n        `List[List]`: A list of lists, where each list is the run-length encoding of a segment / class id.\n    \"\"\"\n    segment_ids = torch.unique(segmentation)\n\n    run_length_encodings = []\n    for idx in segment_ids:\n        mask = torch.where(segmentation == idx, 1, 0)\n        rle = binary_mask_to_rle(mask)\n        run_length_encodings.append(rle)\n\n    return run_length_encodings\n\n\n# Copied from transformers.models.detr.image_processing_detr.remove_low_and_no_objects\ndef remove_low_and_no_objects(masks, scores, labels, object_mask_threshold, num_labels):\n    \"\"\"\n    Binarize the given masks using `object_mask_threshold`, it returns the associated values of `masks`, `scores` and\n    `labels`.\n\n    Args:\n        masks (`torch.Tensor`):\n            A tensor of shape `(num_queries, height, width)`.\n        scores (`torch.Tensor`):\n            A tensor of shape `(num_queries)`.\n        labels (`torch.Tensor`):\n            A tensor of shape `(num_queries)`.\n        object_mask_threshold (`float`):\n            A number between 0 and 1 used to binarize the masks.\n    Raises:\n        `ValueError`: Raised when the first dimension doesn't match in all input tensors.\n    Returns:\n        `Tuple[`torch.Tensor`, `torch.Tensor`, `torch.Tensor`]`: The `masks`, `scores` and `labels` without the region\n         object_mask_threshold)\n\n    return masks[to_keep], scores[to_keep], labels[to_keep]\n\n\n# Copied from transformers.models.detr.image_processing_detr.check_segment_validity\ndef check_segment_validity(mask_labels, mask_probs, k, mask_threshold=0.5, overlap_mask_area_threshold=0.8):\n    # Get the mask associated with the k class\n    mask_k = mask_labels == k\n    mask_k_area = mask_k.sum()\n\n    # Compute the area of all the stuff in query k\n    original_area = (mask_probs[k] >= mask_threshold).sum()\n    mask_exists = mask_k_area > 0 and original_area > 0\n\n    # Eliminate disconnected tiny segments\n    if mask_exists:\n        area_ratio = mask_k_area / original_area\n        if not area_ratio.item() > overlap_mask_area_threshold:\n            mask_exists = False\n\n    return mask_exists, mask_k\n\n\n# Copied from transformers.models.detr.image_processing_detr.compute_segments\ndef compute_segments(\n    mask_probs,\n    pred_scores,\n    pred_labels,\n    mask_threshold: float = 0.5,\n    overlap_mask_area_threshold: float = 0.8,\n    label_ids_to_fuse: Optional[Set[int]] = None,\n    target_size: Tuple[int, int] = None,\n):\n    height = mask_probs.shape[1] if target_size is None else target_size[0]\n    width = mask_probs.shape[2] if target_size is None else target_size[1]\n\n    segmentation = torch.zeros((height, width), dtype=torch.int32, device=mask_probs.device)\n    segments: List[Dict] = []\n\n    if target_size is not None:\n        mask_probs = nn.functional.interpolate(\n            mask_probs.unsqueeze(0), size=target_size, mode=\"bilinear\", align_corners=False\n        )[0]\n\n    current_segment_id = 0\n\n    # Weigh each mask by its prediction score\n    mask_probs *= pred_scores.view(-1, 1, 1)\n    mask_labels = mask_probs.argmax(0)  # [height, width]\n\n    # Keep track of instances of each class\n    stuff_memory_list: Dict[str, int] = {}\n    for k in range(pred_labels.shape[0]):\n        pred_class = pred_labels[k].item()\n        should_fuse = pred_class in label_ids_to_fuse\n\n        # Check if mask exists and large enough to be a segment\n        mask_exists, mask_k = check_segment_validity(\n            mask_labels, mask_probs, k, mask_threshold, overlap_mask_area_threshold\n        )\n\n        if mask_exists:\n            if pred_class in stuff_memory_list:\n                current_segment_id = stuff_memory_list[pred_class]\n            else:\n                current_segment_id += 1\n\n            # Add current object segment to final segmentation map\n            segmentation[mask_k] = current_segment_id\n            segment_score = round(pred_scores[k].item(), 6)\n            segments.append(\n                {\n                    \"id\": current_segment_id,\n                    \"label_id\": pred_class,\n                    \"was_fused\": should_fuse,\n                    \"score\": segment_score,\n                }\n            )\n            if should_fuse:\n                stuff_memory_list[pred_class] = current_segment_id\n\n    return segmentation, segments\n\n\n# TODO: (Amy) Move to image_transforms\ndef convert_segmentation_map_to_binary_masks(\n    segmentation_map: \"np.ndarray\",\n    instance_id_to_semantic_id: Optional[Dict[int, int]] = None,\n    ignore_index: Optional[int] = None,\n    reduce_labels: bool = False,\n):\n    if reduce_labels and ignore_index is None:\n        raise ValueError(\"If `reduce_labels` is True, `ignore_index` must be provided.\")\n\n    if reduce_labels:\n        segmentation_map = np.where(segmentation_map == 0, ignore_index, segmentation_map - 1)\n\n    # Get unique ids (class or instance ids based on input)\n    all_labels = np.unique(segmentation_map)\n\n    # Drop background label if applicable\n    if ignore_index is not None:\n        all_labels = all_labels[all_labels != ignore_index]\n\n    # Generate a binary mask for each object instance\n    binary_masks = [(segmentation_map == i) for i in all_labels]\n    binary_masks = np.stack(binary_masks, axis=0)  # (num_labels, height, width)\n\n    # Convert instance ids to class ids\n    if instance_id_to_semantic_id is not None:\n        labels = np.zeros(all_labels.shape[0])\n\n        for label in all_labels:\n            class_id = instance_id_to_semantic_id[label + 1 if reduce_labels else label]\n            labels[all_labels == label] = class_id - 1 if reduce_labels else class_id\n    else:\n        labels = all_labels\n\n    return binary_masks.astype(np.float32), labels.astype(np.int64)\n\n\ndef get_maskformer_resize_output_image_size(\n    image: np.ndarray,\n    size: Union[int, Tuple[int, int], List[int], Tuple[int]],\n    max_size: Optional[int] = None,\n    size_divisor: int = 0,\n    default_to_square: bool = True,\n) -> tuple:\n    \"\"\"\n    Computes the output size given the desired size.\n\n    Args:\n        input_image (`np.ndarray`):\n            The input image.\n        size (`int`, `Tuple[int, int]`, `List[int]`, `Tuple[int]`):\n            The size of the output image.\n        default_to_square (`bool`, *optional*, defaults to `True`):\n            Whether to default to square if no size is provided.\n        max_size (`int`, *optional*):\n            The maximum size of the output image.\n        size_divisible (`int`, *optional*, defaults to `0`):\n            If size_divisible is given, the output image size will be divisible by the number.\n\n    Returns:\n        `Tuple[int, int]`: The output size.\n    \"\"\"\n    output_size = get_resize_output_image_size(\n        input_image=image, size=size, default_to_square=default_to_square, max_size=max_size\n    )\n\n    if size_divisor > 0:\n        height, width = output_size\n        height = int(math.ceil(height / size_divisor) * size_divisor)\n        width = int(math.ceil(width / size_divisor) * size_divisor)\n        output_size = (height, width)\n\n    return output_size\n\n\nclass MaskFormerImageProcessor(BaseImageProcessor):\n    r\"\"\"\n    Constructs a MaskFormer image processor. The image processor can be used to prepare image(s) and optional targets\n    for the model.\n\n    This image processor inherits from [`BaseImageProcessor`] which contains most of the main methods. Users should\n    refer to this superclass for more information regarding those methods.\n\n    Args:\n        do_resize (`bool`, *optional*, defaults to `True`):\n            Whether to resize the input to a certain `size`.\n        size (`int`, *optional*, defaults to 800):\n            Resize the input to the given size. Only has an effect if `do_resize` is set to `True`. If size is a\n            sequence like `(width, height)`, output size will be matched to this. If size is an int, smaller edge of\n            the image will be matched to this number. i.e, if `height > width`, then image will be rescaled to `(size *\n            height / width, size)`.\n        max_size (`int`, *optional*, defaults to 1333):\n            The largest size an image dimension can have (otherwise it's capped). Only has an effect if `do_resize` is\n            set to `True`.\n        resample (`int`, *optional*, defaults to `PIL.Image.Resampling.BILINEAR`):\n            An optional resampling filter. This can be one of `PIL.Image.Resampling.NEAREST`,\n            `PIL.Image.Resampling.BOX`, `PIL.Image.Resampling.BILINEAR`, `PIL.Image.Resampling.HAMMING`,\n            `PIL.Image.Resampling.BICUBIC` or `PIL.Image.Resampling.LANCZOS`. Only has an effect if `do_resize` is set\n            to `True`.\n        size_divisor (`int`, *optional*, defaults to 32):\n            Some backbones need images divisible by a certain number. If not passed, it defaults to the value used in\n            Swin Transformer.\n        do_rescale (`bool`, *optional*, defaults to `True`):\n            Whether to rescale the input to a certain `scale`.\n        rescale_factor (`float`, *optional*, defaults to 1/ 255):\n            Rescale the input by the given factor. Only has an effect if `do_rescale` is set to `True`.\n        do_normalize (`bool`, *optional*, defaults to `True`):\n            Whether or not to normalize the input with mean and standard deviation.\n        image_mean (`int`, *optional*, defaults to `[0.485, 0.456, 0.406]`):\n            The sequence of means for each channel, to be used when normalizing images. Defaults to the ImageNet mean.\n        image_std (`int`, *optional*, defaults to `[0.229, 0.224, 0.225]`):\n            The sequence of standard deviations for each channel, to be used when normalizing images. Defaults to the\n            ImageNet std.\n        ignore_index (`int`, *optional*):\n            Label to be assigned to background pixels in segmentation maps. If provided, segmentation map pixels\n            denoted with 0 (background) will be replaced with `ignore_index`.\n        do_reduce_labels (`bool`, *optional*, defaults to `False`):\n            Whether or not to decrement all label values of segmentation maps by 1. Usually used for datasets where 0\n            is used for background, and background itself is not included in all classes of a dataset (e.g. ADE20k).\n            The background label will be replaced by `ignore_index`.\n\n    \"\"\"\n\n    model_input_names = [\"pixel_values\", \"pixel_mask\"]\n\n    def __init__(\n        self,\n        do_resize: bool = True,\n        size: Dict[str, int] = None,\n        size_divisor: int = 32,\n        resample: PILImageResampling = PILImageResampling.BILINEAR,\n        do_rescale: bool = True,\n        rescale_factor: float = 1 / 255,\n        do_normalize: bool = True,\n        image_mean: Union[float, List[float]] = None,\n        image_std: Union[float, List[float]] = None,\n        ignore_index: Optional[int] = None,\n        do_reduce_labels: bool = False,\n        **kwargs,\n    ):\n        if \"size_divisibility\" in kwargs:\n            warnings.warn(\n                \"The `size_divisibility` argument is deprecated and will be removed in v4.27. Please use \"\n                \"`size_divisor` instead.\",\n                FutureWarning,\n            )\n            size_divisor = kwargs.pop(\"size_divisibility\")\n        if \"max_size\" in kwargs:\n            warnings.warn(\n                \"The `max_size` argument is deprecated and will be removed in v4.27. Please use size['longest_edge']\"\n                \" instead.\",\n                FutureWarning,\n            )\n            # We make max_size a private attribute so we can pass it as a default value in the preprocess method whilst\n            # `size` can still be pass in as an int\n            self._max_size = kwargs.pop(\"max_size\")\n        else:\n            self._max_size = 1333\n        if \"reduce_labels\" in kwargs:\n            warnings.warn(\n                \"The `reduce_labels` argument is deprecated and will be removed in v4.27. Please use \"\n                \"`do_reduce_labels` instead.\",\n                FutureWarning,\n            )\n            do_reduce_labels = kwargs.pop(\"reduce_labels\")\n\n        size = size if size is not None else {\"shortest_edge\": 800, \"longest_edge\": self._max_size}\n        size = get_size_dict(size, max_size=self._max_size, default_to_square=False)\n\n        super().__init__(**kwargs)\n        self.do_resize = do_resize\n        self.size = size\n        self.resample = resample\n        self.size_divisor = size_divisor\n        self.do_rescale = do_rescale\n        self.rescale_factor = rescale_factor\n        self.do_normalize = do_normalize\n        self.image_mean = image_mean if image_mean is not None else IMAGENET_DEFAULT_MEAN\n        self.image_std = image_std if image_std is not None else IMAGENET_DEFAULT_STD\n        self.ignore_index = ignore_index\n        self.do_reduce_labels = do_reduce_labels\n\n    @classmethod\n    def from_dict(cls, image_processor_dict: Dict[str, Any], **kwargs):\n        \"\"\"\n        Overrides the `from_dict` method from the base class to make sure parameters are updated if image processor is\n        created using from_dict and kwargs e.g. `MaskFormerImageProcessor.from_pretrained(checkpoint, max_size=800)`\n        \"\"\"\n        image_processor_dict = image_processor_dict.copy()\n        if \"max_size\" in kwargs:\n            image_processor_dict[\"max_size\"] = kwargs.pop(\"max_size\")\n        if \"size_divisibility\" in kwargs:\n            image_processor_dict[\"size_divisibility\"] = kwargs.pop(\"size_divisibility\")\n        return super().from_dict(image_processor_dict, **kwargs)\n\n    @property\n    def size_divisibility(self):\n        warnings.warn(\n            \"The `size_divisibility` property is deprecated and will be removed in v4.27. Please use \"\n            \"`size_divisor` instead.\",\n            FutureWarning,\n        )\n        return self.size_divisor\n\n    @property\n    def max_size(self):\n        warnings.warn(\n            \"The `max_size` property is deprecated and will be removed in v4.27. Please use size['longest_edge']\"\n            \" instead.\",\n            FutureWarning,\n        )\n        return self.size[\"longest_edge\"]\n\n    @property\n    def reduce_labels(self):\n        warnings.warn(\n            \"The `reduce_labels` property is deprecated and will be removed in v4.27. Please use \"\n            \"`do_reduce_labels` instead.\",\n            FutureWarning,\n        )\n        return self.do_reduce_labels\n\n    def resize(\n        self,\n        image: np.ndarray,\n        size: Dict[str, int],\n        size_divisor: int = 0,\n        resample: PILImageResampling = PILImageResampling.BILINEAR,\n        data_format=None,\n        **kwargs,\n    ) -> np.ndarray:\n        \"\"\"\n        Resize the image to the given size. Size can be min_size (scalar) or `(height, width)` tuple. If size is an\n        int, smaller edge of the image will be matched to this number.\n        \"\"\"\n        if \"max_size\" in kwargs:\n            warnings.warn(\n                \"The `max_size` parameter is deprecated and will be removed in v4.27. \"\n                \"Please specify in `size['longest_edge'] instead`.\",\n                FutureWarning,\n            )\n            max_size = kwargs.pop(\"max_size\")\n        else:\n            max_size = None\n        size = get_size_dict(size, max_size=max_size, default_to_square=False)\n        if \"shortest_edge\" in size and \"longest_edge\" in size:\n            size, max_size = size[\"shortest_edge\"], size[\"longest_edge\"]\n        elif \"height\" in size and \"width\" in size:\n            size = (size[\"height\"], size[\"width\"])\n            max_size = None\n        else:\n            raise ValueError(\n                \"Size must contain 'height' and 'width' keys or 'shortest_edge' and 'longest_edge' keys. Got\"\n                f\" {size.keys()}.\"\n            )\n        size = get_maskformer_resize_output_image_size(\n            image=image,\n            size=size,\n            max_size=max_size,\n            size_divisor=size_divisor,\n            default_to_square=False,\n        )\n        image = resize(image, size=size, resample=resample, data_format=data_format)\n        return image\n\n    def rescale(\n        self, image: np.ndarray, rescale_factor: float, data_format: Optional[ChannelDimension] = None\n    ) -> np.ndarray:\n        \"\"\"\n        Rescale the image by the given factor.\n        \"\"\"\n        return rescale(image, rescale_factor, data_format=data_format)\n\n    def normalize(\n        self,\n        image: np.ndarray,\n        mean: Union[float, Iterable[float]],\n        std: Union[float, Iterable[float]],\n        data_format: Optional[ChannelDimension] = None,\n    ) -> np.ndarray:\n        \"\"\"\n        Normalize the image with the given mean and standard deviation.\n        \"\"\"\n        return normalize(image, mean=mean, std=std, data_format=data_format)\n\n    def convert_segmentation_map_to_binary_masks(\n        self,\n        segmentation_map: \"np.ndarray\",\n        instance_id_to_semantic_id: Optional[Dict[int, int]] = None,\n        ignore_index: Optional[int] = None,\n        reduce_labels: bool = False,\n        **kwargs,\n    ):\n        reduce_labels = reduce_labels if reduce_labels is not None else self.reduce_labels\n        ignore_index = ignore_index if ignore_index is not None else self.ignore_index\n        return convert_segmentation_map_to_binary_masks(\n            segmentation_map=segmentation_map,\n            instance_id_to_semantic_id=instance_id_to_semantic_id,\n            ignore_index=ignore_index,\n            reduce_labels=reduce_labels,\n        )\n\n    def __call__(self, images, segmentation_maps=None, **kwargs) -> BatchFeature:\n        return self.preprocess(images, segmentation_maps=segmentation_maps, **kwargs)\n\n    def _preprocess(\n        self,\n        image: ImageInput,\n        do_resize: bool = None,\n        size: Dict[str, int] = None,\n        size_divisor: int = None,\n        resample: PILImageResampling = None,\n        do_rescale: bool = None,\n        rescale_factor: float = None,\n        do_normalize: bool = None,\n        image_mean: Optional[Union[float, List[float]]] = None,\n        image_std: Optional[Union[float, List[float]]] = None,\n    ):\n        if do_resize:\n            image = self.resize(image, size=size, size_divisor=size_divisor, resample=resample)\n        if do_rescale:\n            image = self.rescale(image, rescale_factor=rescale_factor)\n        if do_normalize:\n            image = self.normalize(image, mean=image_mean, std=image_std)\n        return image\n\n    def _preprocess_image(\n        self,\n        image: ImageInput,\n        do_resize: bool = None,\n        size: Dict[str, int] = None,\n        size_divisor: int = None,\n        resample: PILImageResampling = None,\n        do_rescale: bool = None,\n        rescale_factor: float = None,\n        do_normalize: bool = None,\n        image_mean: Optional[Union[float, List[float]]] = None,\n        image_std: Optional[Union[float, List[float]]] = None,\n        data_format: Optional[Union[str, ChannelDimension]] = None,\n    ) -> np.ndarray:\n        \"\"\"Preprocesses a single image.\"\"\"\n        # All transformations expect numpy arrays.\n        image = to_numpy_array(image)\n        image = self._preprocess(\n            image=image,\n            do_resize=do_resize,\n            size=size,\n            size_divisor=size_divisor,\n            resample=resample,\n            do_rescale=do_rescale,\n            rescale_factor=rescale_factor,\n            do_normalize=do_normalize,\n            image_mean=image_mean,\n            image_std=image_std,\n        )\n        if data_format is not None:\n            image = to_channel_dimension_format(image, data_format)\n        return image\n\n    def _preprocess_mask(\n        self,\n        segmentation_map: ImageInput,\n        do_resize: bool = None,\n        size: Dict[str, int] = None,\n        size_divisor: int = 0,\n    ) -> np.ndarray:\n        \"\"\"Preprocesses a single mask.\"\"\"\n        segmentation_map = to_numpy_array(segmentation_map)\n        # Add channel dimension if missing - needed for certain transformations\n        added_channel_dim = False\n        if segmentation_map.ndim == 2:\n            added_channel_dim = True\n            segmentation_map = segmentation_map[None, ...]\n        # TODO: (Amy)\n        # Remork segmentation map processing to include reducing labels and resizing which doesn't\n        # drop segment IDs > 255.\n        segmentation_map = self._preprocess(\n            image=segmentation_map,\n            do_resize=do_resize,\n            resample=PILImageResampling.NEAREST,\n            size=size,\n            size_divisor=size_divisor,\n            do_rescale=False,\n            do_normalize=False,\n        )\n        # Remove extra channel dimension if added for processing\n        if added_channel_dim:\n            segmentation_map = segmentation_map.squeeze(0)\n        return segmentation_map\n\n    def preprocess(\n        self,\n        images: ImageInput,\n        segmentation_maps: Optional[ImageInput] = None,\n        instance_id_to_semantic_id: Optional[Dict[int, int]] = None,\n        do_resize: Optional[bool] = None,\n        size: Optional[Dict[str, int]] = None,\n        size_divisor: Optional[int] = None,\n        resample: PILImageResampling = None,\n        do_rescale: Optional[bool] = None,\n        rescale_factor: Optional[float] = None,\n        do_normalize: Optional[bool] = None,\n        image_mean: Optional[Union[float, List[float]]] = None,\n        image_std: Optional[Union[float, List[float]]] = None,\n        ignore_index: Optional[int] = None,\n        do_reduce_labels: Optional[bool] = None,\n        return_tensors: Optional[Union[str, TensorType]] = None,\n        data_format: Union[str, ChannelDimension] = ChannelDimension.FIRST,\n        **kwargs,\n    ) -> BatchFeature:\n        if \"pad_and_return_pixel_mask\" in kwargs:\n            warnings.warn(\n                \"The `pad_and_return_pixel_mask` argument is deprecated and will be removed in v4.27\",\n                FutureWarning,\n            )\n        if \"reduce_labels\" in kwargs:\n            warnings.warn(\n                \"The `reduce_labels` argument is deprecated and will be removed in v4.27. Please use\"\n                \" `do_reduce_labels` instead.\",\n                FutureWarning,\n            )\n            if do_reduce_labels is not None:\n                raise ValueError(\n                    \"Cannot use both `reduce_labels` and `do_reduce_labels`. Please use `do_reduce_labels` instead.\"\n                )\n\n        do_resize = do_resize if do_resize is not None else self.do_resize\n        size = size if size is not None else self.size\n        size = get_size_dict(size, default_to_square=False, max_size=self._max_size)\n        size_divisor = size_divisor if size_divisor is not None else self.size_divisor\n        resample = resample if resample is not None else self.resample\n        do_rescale = do_rescale if do_rescale is not None else self.do_rescale\n        rescale_factor = rescale_factor if rescale_factor is not None else self.rescale_factor\n        do_normalize = do_normalize if do_normalize is not None else self.do_normalize\n        image_mean = image_mean if image_mean is not None else self.image_mean\n        image_std = image_std if image_std is not None else self.image_std\n        ignore_index = ignore_index if ignore_index is not None else self.ignore_index\n        do_reduce_labels = do_reduce_labels if do_reduce_labels is not None else self.do_reduce_labels\n\n        if do_resize is not None and size is None or size_divisor is None:\n            raise ValueError(\"If `do_resize` is True, `size` and `size_divisor` must be provided.\")\n\n        if do_rescale is not None and rescale_factor is None:\n            raise ValueError(\"If `do_rescale` is True, `rescale_factor` must be provided.\")\n\n        if do_normalize is not None and (image_mean is None or image_std is None):\n            raise ValueError(\"If `do_normalize` is True, `image_mean` and `image_std` must be provided.\")\n\n        if not valid_images(images):\n            raise ValueError(\n                \"Invalid image type. Must be of type PIL.Image.Image, numpy.ndarray, \"\n                \"torch.Tensor, tf.Tensor or jax.ndarray.\"\n            )\n\n        if segmentation_maps is not None and not valid_images(segmentation_maps):\n            raise ValueError(\n                \"Invalid segmentation map type. Must be of type PIL.Image.Image, numpy.ndarray, \"\n                \"torch.Tensor, tf.Tensor or jax.ndarray.\"\n            )\n\n        images = make_list_of_images(images)\n        if segmentation_maps is not None:\n            segmentation_maps = make_list_of_images(segmentation_maps, expected_ndims=2)\n\n        if segmentation_maps is not None and len(images) != len(segmentation_maps):\n            raise ValueError(\"Images and segmentation maps must have the same length.\")\n\n        images = [\n            self._preprocess_image(\n                image,\n                do_resize=do_resize,\n                size=size,\n                size_divisor=size_divisor,\n                resample=resample,\n                do_rescale=do_rescale,\n                rescale_factor=rescale_factor,\n                do_normalize=do_normalize,\n                image_mean=image_mean,\n                image_std=image_std,\n                data_format=data_format,\n            )\n            for image in images\n        ]\n\n        if segmentation_maps is not None:\n            segmentation_maps = [\n                self._preprocess_mask(segmentation_map, do_resize, size, size_divisor)\n                for segmentation_map in segmentation_maps\n            ]\n        encoded_inputs = self.encode_inputs(\n            images, segmentation_maps, instance_id_to_semantic_id, ignore_index, do_reduce_labels, return_tensors\n        )\n        return encoded_inputs\n\n    # Copied from transformers.models.detr.image_processing_detr.DetrImageProcessor._pad_image\n    def _pad_image(\n        self,\n        image: np.ndarray,\n        output_size: Tuple[int, int],\n        constant_values: Union[float, Iterable[float]] = 0,\n        data_format: Optional[ChannelDimension] = None,\n    ) -> np.ndarray:\n        \"\"\"\n        Pad an image with zeros to the given size.\n        \"\"\"\n        input_height, input_width = get_image_size(image)\n        output_height, output_width = output_size\n\n        pad_bottom = output_height - input_height\n        pad_right = output_width - input_width\n        padding = ((0, pad_bottom), (0, pad_right))\n        padded_image = pad(\n            image, padding, mode=PaddingMode.CONSTANT, constant_values=constant_values, data_format=data_format\n        )\n        return padded_image\n\n    # Copied from transformers.models.detr.image_processing_detr.DetrImageProcessor.pad\n    def pad(\n        self,\n        images: List[np.ndarray],\n        constant_values: Union[float, Iterable[float]] = 0,\n        return_pixel_mask: bool = True,\n        return_tensors: Optional[Union[str, TensorType]] = None,\n        data_format: Optional[ChannelDimension] = None,\n    ) -> np.ndarray:\n        \"\"\"\n        Pads a batch of images to the bottom and right of the image with zeros to the size of largest height and width\n        in the batch and optionally returns their corresponding pixel mask.\n\n        Args:\n            image (`np.ndarray`):\n                Image to pad.\n            constant_values (`float` or `Iterable[float]`, *optional*):\n                The value to use for the padding if `mode` is `\"constant\"`.\n            return_pixel_mask (`bool`, *optional*, defaults to `True`):\n                Whether to return a pixel mask.\n            input_channel_dimension (`ChannelDimension`, *optional*):\n                The channel dimension format of the image. If not provided, it will be inferred from the input image.\n            data_format (`str` or `ChannelDimension`, *optional*):\n                The channel dimension format of the image. If not provided, it will be the same as the input image.\n        \"\"\"\n        pad_size = get_max_height_width(images)\n\n        padded_images = [\n            self._pad_image(image, pad_size, constant_values=constant_values, data_format=data_format)\n            for image in images\n        ]\n        data = {\"pixel_values\": padded_images}\n\n        if return_pixel_mask:\n            masks = [make_pixel_mask(image=image, output_size=pad_size) for image in images]\n            data[\"pixel_mask\"] = masks\n\n        return BatchFeature(data=data, tensor_type=return_tensors)\n\n    def encode_inputs(\n        self,\n        pixel_values_list: List[ImageInput],\n        segmentation_maps: ImageInput = None,\n        instance_id_to_semantic_id: Optional[Union[List[Dict[int, int]], Dict[int, int]]] = None,\n        ignore_index: Optional[int] = None,\n        reduce_labels: bool = False,\n        return_tensors: Optional[Union[str, TensorType]] = None,\n        **kwargs,\n    ):\n        \"\"\"\n        Pad images up to the largest image in a batch and create a corresponding `pixel_mask`.\n\n        MaskFormer addresses semantic segmentation with a mask classification paradigm, thus input segmentation maps\n        will be converted to lists of binary masks and their respective labels. Let's see an example, assuming\n        `segmentation_maps = [[2,6,7,9]]`, the output will contain `mask_labels =\n        [[1,0,0,0],[0,1,0,0],[0,0,1,0],[0,0,0,1]]` (four binary masks) and `class_labels = [2,6,7,9]`, the labels for\n        each mask.\n\n        Args:\n            pixel_values_list (`List[ImageInput]`):\n                List of images (pixel values) to be padded. Each image should be a tensor of shape `(channels, height,\n                width)`.\n\n            segmentation_maps (`ImageInput`, *optional*):\n                The corresponding semantic segmentation maps with the pixel-wise annotations.\n\n             (`bool`, *optional*, defaults to `True`):\n                Whether or not to pad images up to the largest image in a batch and create a pixel mask.\n\n                If left to the default, will return a pixel mask that is:\n\n                - 1 for pixels that are real (i.e. **not masked**),\n                - 0 for pixels that are padding (i.e. **masked**).\n\n            instance_id_to_semantic_id (`List[Dict[int, int]]` or `Dict[int, int]`, *optional*):\n                A mapping between object instance ids and class ids. If passed, `segmentation_maps` is treated as an\n                instance segmentation map where each pixel represents an instance id. Can be provided as a single\n                dictionary with a global/dataset-level mapping or as a list of dictionaries (one per image), to map\n                instance ids in each image separately.\n\n            return_tensors (`str` or [`~file_utils.TensorType`], *optional*):\n                If set, will return tensors instead of NumPy arrays. If set to `'pt'`, return PyTorch `torch.Tensor`\n                objects.\n\n        Returns:\n            [`BatchFeature`]: A [`BatchFeature`] with the following fields:\n\n            - **pixel_values** -- Pixel values to be fed to a model.\n            - **pixel_mask** -- Pixel mask to be fed to a model (when `=True` or if `pixel_mask` is in\n              `self.model_input_names`).\n            - **mask_labels** -- Optional list of mask labels of shape `(labels, height, width)` to be fed to a model\n              (when `annotations` are provided).\n            - **class_labels** -- Optional list of class labels of shape `(labels)` to be fed to a model (when\n              `annotations` are provided). They identify the labels of `mask_labels`, e.g. the label of\n              `mask_labels[i][j]` if `class_labels[i][j]`.\n        \"\"\"\n        if \"pad_and_return_pixel_mask\" in kwargs:\n            warnings.warn(\n                \"The `pad_and_return_pixel_mask` argument has no effect and will be removed in v4.27\", FutureWarning\n            )\n        ignore_index = self.ignore_index if ignore_index is None else ignore_index\n        reduce_labels = self.do_reduce_labels if reduce_labels is None else reduce_labels\n\n        pixel_values_list = [to_numpy_array(pixel_values) for pixel_values in pixel_values_list]\n        encoded_inputs = self.pad(pixel_values_list, return_tensors=return_tensors)\n\n        if segmentation_maps is not None:\n            mask_labels = []\n            class_labels = []\n            pad_size = get_max_height_width(pixel_values_list)\n            # Convert to list of binary masks and labels\n            for idx, segmentation_map in enumerate(segmentation_maps):\n                segmentation_map = to_numpy_array(segmentation_map)\n                if isinstance(instance_id_to_semantic_id, list):\n                    instance_id = instance_id_to_semantic_id[idx]\n                else:\n                    instance_id = instance_id_to_semantic_id\n                # Use instance2class_id mapping per image\n                masks, classes = self.convert_segmentation_map_to_binary_masks(\n                    segmentation_map, instance_id, ignore_index=ignore_index, reduce_labels=reduce_labels\n                )\n                # We add an axis to make them compatible with the transformations library\n                # this will be removed in the future\n                masks = [mask[None, ...] for mask in masks]\n                masks = [\n                    self._pad_image(image=mask, output_size=pad_size, constant_values=ignore_index) for mask in masks\n                ]\n                masks = np.concatenate(masks, axis=0)\n                mask_labels.append(torch.from_numpy(masks))\n                class_labels.append(torch.from_numpy(classes))\n\n            # we cannot batch them since they don't share a common class size\n            encoded_inputs[\"mask_labels\"] = mask_labels\n            encoded_inputs[\"class_labels\"] = class_labels\n\n        return encoded_inputs\n\n    def post_process_segmentation(\n        self, outputs: \"MaskFormerForInstanceSegmentationOutput\", target_size: Tuple[int, int] = None\n    ) -> \"torch.Tensor\":\n        \"\"\"\n        Converts the output of [`MaskFormerForInstanceSegmentationOutput`] into image segmentation predictions. Only\n        supports PyTorch.\n\n        Args:\n            outputs ([`MaskFormerForInstanceSegmentationOutput`]):\n                The outputs from [`MaskFormerForInstanceSegmentation`].\n\n            target_size (`Tuple[int, int]`, *optional*):\n                If set, the `masks_queries_logits` will be resized to `target_size`.\n\n        Returns:\n            `torch.Tensor`:\n                A tensor of shape (`batch_size, num_class_labels, height, width`).\n        \"\"\"\n        logger.warning(\n            \"`post_process_segmentation` is deprecated and will be removed in v5 of Transformers, please use\"\n            \" `post_process_instance_segmentation`\",\n            FutureWarning,\n        )\n\n        # class_queries_logits has shape [BATCH, QUERIES, CLASSES + 1]\n        class_queries_logits = outputs.class_queries_logits\n        # masks_queries_logits has shape [BATCH, QUERIES, HEIGHT, WIDTH]\n        masks_queries_logits = outputs.masks_queries_logits\n        if target_size is not None:\n            masks_queries_logits = torch.nn.functional.interpolate(\n                masks_queries_logits,\n                size=target_size,\n                mode=\"bilinear\",\n                align_corners=False,\n            )\n        # remove the null class `[..., :-1]`\n        masks_classes = class_queries_logits.softmax(dim=-1)[..., :-1]\n        # mask probs has shape [BATCH, QUERIES, HEIGHT, WIDTH]\n        masks_probs = masks_queries_logits.sigmoid()\n        # now we want to sum over the queries,\n        # $ out_{c,h,w} =  \\sum_q p_{q,c} * m_{q,h,w} $\n        # where $ softmax(p) \\in R^{q, c} $ is the mask classes\n        # and $ sigmoid(m) \\in R^{q, h, w}$ is the mask probabilities\n        # b(atch)q(uery)c(lasses), b(atch)q(uery)h(eight)w(idth)\n        segmentation = torch.einsum(\"bqc, bqhw -> bchw\", masks_classes, masks_probs)\n\n        return segmentation\n\n    def post_process_semantic_segmentation(\n        self, outputs, target_sizes: Optional[List[Tuple[int, int]]] = None\n    ) -> \"torch.Tensor\":\n        \"\"\"\n        Converts the output of [`MaskFormerForInstanceSegmentation`] into semantic segmentation maps. Only supports\n        PyTorch.\n\n        Args:\n            outputs ([`MaskFormerForInstanceSegmentation`]):\n                Raw outputs of the model.\n            target_sizes (`List[Tuple[int, int]]`, *optional*):\n                List of length (batch_size), where each list item (`Tuple[int, int]]`) corresponds to the requested\n                final size (height, width) of each prediction. If left to None, predictions will not be resized.\n        Returns:\n            `List[torch.Tensor]`:\n                A list of length `batch_size`, where each item is a semantic segmentation map of shape (height, width)\n                corresponding to the target_sizes entry (if `target_sizes` is specified). Each entry of each\n                `torch.Tensor` correspond to a semantic class id.\n        \"\"\"\n        class_queries_logits = outputs.class_queries_logits  # [batch_size, num_queries, num_classes+1]\n        masks_queries_logits = outputs.masks_queries_logits  # [batch_size, num_queries, height, width]\n\n        # Remove the null class `[..., :-1]`\n        masks_classes = class_queries_logits.softmax(dim=-1)[..., :-1]\n        masks_probs = masks_queries_logits.sigmoid()  # [batch_size, num_queries, height, width]\n\n        # Semantic segmentation logits of shape (batch_size, num_classes, height, width)\n        segmentation = torch.einsum(\"bqc, bqhw -> bchw\", masks_classes, masks_probs)\n        batch_size = class_queries_logits.shape[0]\n\n        # Resize logits and compute semantic segmentation maps\n        if target_sizes is not None:\n            if batch_size != len(target_sizes):\n                raise ValueError(\n                    \"Make sure that you pass in as many target sizes as the batch dimension of the logits\"\n                )\n\n            semantic_segmentation = []\n            for idx in range(batch_size):\n                resized_logits = torch.nn.functional.interpolate(\n                    segmentation[idx].unsqueeze(dim=0), size=target_sizes[idx], mode=\"bilinear\", align_corners=False\n                )\n                semantic_map = resized_logits[0].argmax(dim=0)\n                semantic_segmentation.append(semantic_map)\n        else:\n            semantic_segmentation = segmentation.argmax(dim=1)\n            semantic_segmentation = [semantic_segmentation[i] for i in range(semantic_segmentation.shape[0])]\n\n        return semantic_segmentation\n\n    def post_process_instance_segmentation(\n        self,\n        outputs,\n        threshold: float = 0.5,\n        mask_threshold: float = 0.5,\n        overlap_mask_area_threshold: float = 0.8,\n        target_sizes: Optional[List[Tuple[int, int]]] = None,\n        return_coco_annotation: Optional[bool] = False,\n        return_binary_maps: Optional[bool] = False,\n    ) -> List[Dict]:\n        \"\"\"\n        Converts the output of [`MaskFormerForInstanceSegmentationOutput`] into instance segmentation predictions. Only\n        supports PyTorch.\n\n        Args:\n            outputs ([`MaskFormerForInstanceSegmentation`]):\n                Raw outputs of the model.\n            threshold (`float`, *optional*, defaults to 0.5):\n                The probability score threshold to keep predicted instance masks.\n            mask_threshold (`float`, *optional*, defaults to 0.5):\n                Threshold to use when turning the predicted masks into binary values.\n            overlap_mask_area_threshold (`float`, *optional*, defaults to 0.8):\n                The overlap mask area threshold to merge or discard small disconnected parts within each binary\n                instance mask.\n            target_sizes (`List[Tuple]`, *optional*):\n                List of length (batch_size), where each list item (`Tuple[int, int]]`) corresponds to the requested\n                final size (height, width) of each prediction. If left to None, predictions will not be resized.\n            return_coco_annotation (`bool`, *optional*, defaults to `False`):\n                If set to `True`, segmentation maps are returned in COCO run-length encoding (RLE) format.\n            return_binary_maps (`bool`, *optional*, defaults to `False`):\n                If set to `True`, segmentation maps are returned as a concatenated tensor of binary segmentation maps\n                (one per detected instance).\n        Returns:\n            `List[Dict]`: A list of dictionaries, one per image, each dictionary containing two keys:\n            - **segmentation** -- A tensor of shape `(height, width)` where each pixel represents a `segment_id` or\n              `List[List]` run-length encoding (RLE) of the segmentation map if return_coco_annotation is set to\n              `True`. Set to `None` if no mask if found above `threshold`.\n            - **segments_info** -- A dictionary that contains additional information on each segment.\n                - **id** -- An integer representing the `segment_id`.\n                - **label_id** -- An integer representing the label / semantic class id corresponding to `segment_id`.\n                - **score** -- Prediction score of segment with `segment_id`.\n        \"\"\"\n        if return_coco_annotation and return_binary_maps:\n            raise ValueError(\"return_coco_annotation and return_binary_maps can not be both set to True.\")\n\n        # [batch_size, num_queries, num_classes+1]\n        class_queries_logits = outputs.class_queries_logits\n        # [batch_size, num_queries, height, width]\n        masks_queries_logits = outputs.masks_queries_logits\n\n        device = masks_queries_logits.device\n        num_classes = class_queries_logits.shape[-1] - 1\n        num_queries = class_queries_logits.shape[-2]\n\n        # Loop over items in batch size\n        results: List[Dict[str, TensorType]] = []\n\n        for i in range(class_queries_logits.shape[0]):\n            mask_pred = masks_queries_logits[i]\n            mask_cls = class_queries_logits[i]\n\n            scores = torch.nn.functional.softmax(mask_cls, dim=-1)[:, :-1]\n            labels = torch.arange(num_classes, device=device).unsqueeze(0).repeat(num_queries, 1).flatten(0, 1)\n\n            scores_per_image, topk_indices = scores.flatten(0, 1).topk(num_queries, sorted=False)\n            labels_per_image = labels[topk_indices]\n\n            topk_indices = torch_int_div(topk_indices, num_classes)\n            mask_pred = mask_pred[topk_indices]\n            pred_masks = (mask_pred > 0).float()\n\n            # Calculate average mask prob\n            mask_scores_per_image = (mask_pred.sigmoid().flatten(1) * pred_masks.flatten(1)).sum(1) / (\n                pred_masks.flatten(1).sum(1) + 1e-6\n            )\n            pred_scores = scores_per_image * mask_scores_per_image\n            pred_classes = labels_per_image\n\n            segmentation = torch.zeros(masks_queries_logits.shape[2:]) - 1\n            if target_sizes is not None:\n                segmentation = torch.zeros(target_sizes[i]) - 1\n                pred_masks = torch.nn.functional.interpolate(\n                    pred_masks.unsqueeze(0), size=target_sizes[i], mode=\"nearest\"\n                )[0]\n\n            instance_maps, segments = [], []\n            current_segment_id = 0\n            for j in range(num_queries):\n                score = pred_scores[j].item()\n\n                if not torch.all(pred_masks[j] == 0) and score >= threshold:\n                    segmentation[pred_masks[j] == 1] = current_segment_id\n                    segments.append(\n                        {\n                            \"id\": current_segment_id,\n                            \"label_id\": pred_classes[j].item(),\n                            \"was_fused\": False,\n                            \"score\": round(score, 6),\n                        }\n                    )\n                    current_segment_id += 1\n                    instance_maps.append(pred_masks[j])\n                    # Return segmentation map in run-length encoding (RLE) format\n                    if return_coco_annotation:\n                        segmentation = convert_segmentation_to_rle(segmentation)\n\n            # Return a concatenated tensor of binary instance maps\n            if return_binary_maps and len(instance_maps) != 0:\n                segmentation = torch.stack(instance_maps, dim=0)\n\n            results.append({\"segmentation\": segmentation, \"segments_info\": segments})\n        return results\n\n    def post_process_panoptic_segmentation(\n        self,\n        outputs,\n        threshold: float = 0.5,\n        mask_threshold: float = 0.5,\n        overlap_mask_area_threshold: float = 0.8,\n        label_ids_to_fuse: Optional[Set[int]] = None,\n        target_sizes: Optional[List[Tuple[int, int]]] = None,\n    ) -> List[Dict]:\n        \"\"\"\n        Converts the output of [`MaskFormerForInstanceSegmentationOutput`] into image panoptic segmentation\n        predictions. Only supports PyTorch.\n\n        Args:\n            outputs ([`MaskFormerForInstanceSegmentationOutput`]):\n                The outputs from [`MaskFormerForInstanceSegmentation`].\n            threshold (`float`, *optional*, defaults to 0.5):\n                The probability score threshold to keep predicted instance masks.\n            mask_threshold (`float`, *optional*, defaults to 0.5):\n                Threshold to use when turning the predicted masks into binary values.\n            overlap_mask_area_threshold (`float`, *optional*, defaults to 0.8):\n                The overlap mask area threshold to merge or discard small disconnected parts within each binary\n                instance mask.\n            label_ids_to_fuse (`Set[int]`, *optional*):\n                The labels in this state will have all their instances be fused together. For instance we could say\n                there can only be one sky in an image, but several persons, so the label ID for sky would be in that\n                set, but not the one for person.\n            target_sizes (`List[Tuple]`, *optional*):\n                List of length (batch_size), where each list item (`Tuple[int, int]]`) corresponds to the requested\n                final size (height, width) of each prediction in batch. If left to None, predictions will not be\n                resized.\n\n        Returns:\n            `List[Dict]`: A list of dictionaries, one per image, each dictionary containing two keys:\n            - **segmentation** -- a tensor of shape `(height, width)` where each pixel represents a `segment_id`, set\n              to `None` if no mask if found above `threshold`. If `target_sizes` is specified, segmentation is resized\n              to the corresponding `target_sizes` entry.\n            - **segments_info** -- A dictionary that contains additional information on each segment.\n                - **id** -- an integer representing the `segment_id`.\n                - **label_id** -- An integer representing the label / semantic class id corresponding to `segment_id`.\n                - **was_fused** -- a boolean, `True` if `label_id` was in `label_ids_to_fuse`, `False` otherwise.\n                  Multiple instances of the same class / label were fused and assigned a single `segment_id`.\n                - **score** -- Prediction score of segment with `segment_id`.\n        \"\"\"\n\n        if label_ids_to_fuse is None:\n            logger.warning(\"`label_ids_to_fuse` unset. No instance will be fused.\")\n            label_ids_to_fuse = set()\n\n        class_queries_logits = outputs.class_queries_logits  # [batch_size, num_queries, num_classes+1]\n        masks_queries_logits = outputs.masks_queries_logits  # [batch_size, num_queries, height, width]\n\n        batch_size = class_queries_logits.shape[0]\n        num_labels = class_queries_logits.shape[-1] - 1\n\n        mask_probs = masks_queries_logits.sigmoid()  # [batch_size, num_queries, height, width]\n\n        # Predicted label and score of each query (batch_size, num_queries)\n        pred_scores, pred_labels = nn.functional.softmax(class_queries_logits, dim=-1).max(-1)\n\n        # Loop over items in batch size\n        results: List[Dict[str, TensorType]] = []\n\n        for i in range(batch_size):\n            mask_probs_item, pred_scores_item, pred_labels_item = remove_low_and_no_objects(\n                mask_probs[i], pred_scores[i], pred_labels[i], threshold, num_labels\n            )\n\n            # No mask found\n            if mask_probs_item.shape[0]  np.ndarray:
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
        if np.all(0  tuple:
    """
    Find the target (height, width) dimension of the output image after resizing given the input image and the desired
    size.

    Args:
        input_image (`np.ndarray`):
            The image to resize.
        size (`int` or `Tuple[int, int]` or List[int] or Tuple[int]):
            The size to use for resizing the image. If `size` is a sequence like (h, w), output size will be matched to
            this.

            If `size` is an int and `default_to_square` is `True`, then image will be resized to (size, size). If
            `size` is an int and `default_to_square` is `False`, then smaller edge of the image will be matched to this
            number. i.e, if height > width, then image will be rescaled to (size * height / width, size).
        default_to_square (`bool`, *optional*, defaults to `True`):
            How to convert `size` when it is a single int. If set to `True`, the `size` will be converted to a square
            (`size`,`size`). If set to `False`, will replicate
            [`torchvision.transforms.Resize`](https://pytorch.org/vision/stable/transforms.html#torchvision.transforms.Resize)
            with support for resizing only the smallest edge and providing an optional `max_size`.
        max_size (`int`, *optional*):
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
    short, long = (width, height) if width  max_size:
            new_short, new_long = int(max_size * new_short / new_long), max_size

    return (new_long, new_short) if width  np.ndarray:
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
    if top >= 0 and bottom = 0 and right  "torch.Tensor":
    center_x, center_y, width, height = bboxes_center.unbind(-1)
    bbox_corners = torch.stack(
        # top left x, top left y, bottom right x, bottom right y
        [(center_x - 0.5 * width), (center_y - 0.5 * height), (center_x + 0.5 * width), (center_y + 0.5 * height)],
        dim=-1,
    )
    return bbox_corners

def _center_to_corners_format_numpy(bboxes_center: np.ndarray) -> np.ndarray:
    center_x, center_y, width, height = bboxes_center.T
    bboxes_corners = np.stack(
        # top left x, top left y, bottom right x, bottom right y
        [center_x - 0.5 * width, center_y - 0.5 * height, center_x + 0.5 * width, center_y + 0.5 * height],
        axis=-1,
    )
    return bboxes_corners

def _center_to_corners_format_tf(bboxes_center: "tf.Tensor") -> "tf.Tensor":
    center_x, center_y, width, height = tf.unstack(bboxes_center, axis=-1)
    bboxes_corners = tf.stack(
        # top left x, top left y, bottom right x, bottom right y
        [center_x - 0.5 * width, center_y - 0.5 * height, center_x + 0.5 * width, center_y + 0.5 * height],
        axis=-1,
    )
    return bboxes_corners

# 2 functions below inspired by https://github.com/facebookresearch/detr/blob/master/util/box_ops.py
def center_to_corners_format(bboxes_center: TensorType) -> TensorType:
    """
    Converts bounding boxes from center format to corners format.

    center format: contains the coordinate for the center of the box and its width, height dimensions
        (center_x, center_y, width, height)
    corners format: contains the coodinates for the top-left and bottom-right corners of the box
        (top_left_x, top_left_y, bottom_right_x, bottom_right_y)
    """
    # Function is used during model forward pass, so we use the input framework if possible, without
    # converting to numpy
    if is_torch_tensor(bboxes_center):
        return _center_to_corners_format_torch(bboxes_center)
    elif isinstance(bboxes_center, np.ndarray):
        return _center_to_corners_format_numpy(bboxes_center)
    elif is_tf_tensor(bboxes_center):
        return _center_to_corners_format_tf(bboxes_center)

    raise ValueError(f"Unsupported input type {type(bboxes_center)}")

def _corners_to_center_format_torch(bboxes_corners: "torch.Tensor") -> "torch.Tensor":
    top_left_x, top_left_y, bottom_right_x, bottom_right_y = bboxes_corners.unbind(-1)
    b = [
        (top_left_x + bottom_right_x) / 2,  # center x
        (top_left_y + bottom_right_y) / 2,  # center y
        (bottom_right_x - top_left_x),  # width
        (bottom_right_y - top_left_y),  # height
    ]
    return torch.stack(b, dim=-1)

def _corners_to_center_format_numpy(bboxes_corners: np.ndarray) -> np.ndarray:
    top_left_x, top_left_y, bottom_right_x, bottom_right_y = bboxes_corners.T
    bboxes_center = np.stack(
        [
            (top_left_x + bottom_right_x) / 2,  # center x
            (top_left_y + bottom_right_y) / 2,  # center y
            (bottom_right_x - top_left_x),  # width
            (bottom_right_y - top_left_y),  # height
        ],
        axis=-1,
    )
    return bboxes_center

def _corners_to_center_format_tf(bboxes_corners: "tf.Tensor") -> "tf.Tensor":
    top_left_x, top_left_y, bottom_right_x, bottom_right_y = tf.unstack(bboxes_corners, axis=-1)
    bboxes_center = tf.stack(
        [
            (top_left_x + bottom_right_x) / 2,  # center x
            (top_left_y + bottom_right_y) / 2,  # center y
            (bottom_right_x - top_left_x),  # width
            (bottom_right_y - top_left_y),  # height
        ],
        axis=-1,
    )
    return bboxes_center

def corners_to_center_format(bboxes_corners: TensorType) -> TensorType:
    """
    Converts bounding boxes from corners format to center format.

    corners format: contains the coodinates for the top-left and bottom-right corners of the box
        (top_left_x, top_left_y, bottom_right_x, bottom_right_y)
    center format: contains the coordinate for the center of the box and its the width, height dimensions
        (center_x, center_y, width, height)
    """
    # Inverse function accepts different input types so implemented here too
    if is_torch_tensor(bboxes_corners):
        return _corners_to_center_format_torch(bboxes_corners)
    elif isinstance(bboxes_corners, np.ndarray):
        return _corners_to_center_format_numpy(bboxes_corners)
    elif is_tf_tensor(bboxes_corners):
        return _corners_to_center_format_tf(bboxes_corners)

    raise ValueError(f"Unsupported input type {type(bboxes_corners)}")

# 2 functions below copied from https://github.com/cocodataset/panopticapi/blob/master/panopticapi/utils.py
# Copyright (c) 2018, Alexander Kirillov
# All rights reserved.
def rgb_to_id(color):
    """
    Converts RGB color to unique ID.
    """
    if isinstance(color, np.ndarray) and len(color.shape) == 3:
        if color.dtype == np.uint8:
            color = color.astype(np.int32)
        return color[:, :, 0] + 256 * color[:, :, 1] + 256 * 256 * color[:, :, 2]
    return int(color[0] + 256 * color[1] + 256 * 256 * color[2])

def id_to_rgb(id_map):
    """
    Converts unique ID to RGB color.
    """
    if isinstance(id_map, np.ndarray):
        id_map_copy = id_map.copy()
        rgb_shape = tuple(list(id_map.shape) + [3])
        rgb_map = np.zeros(rgb_shape, dtype=np.uint8)
        for i in range(3):
            rgb_map[..., i] = id_map_copy % 256
            id_map_copy //= 256
        return rgb_map
    color = []
    for _ in range(3):
        color.append(id_map % 256)
        id_map //= 256
    return color

class PaddingMode(ExplicitEnum):
    """
    Enum class for the different padding modes to use when padding images.
    """

    CONSTANT = "constant"
    REFLECT = "reflect"
    REPLICATE = "replicate"
    SYMMETRIC = "symmetric"

def pad(
    image: np.ndarray,
    padding: Union[int, Tuple[int, int], Iterable[Tuple[int, int]]],
    mode: PaddingMode = PaddingMode.CONSTANT,
    constant_values: Union[float, Iterable[float]] = 0.0,
    data_format: Optional[Union[str, ChannelDimension]] = None,
    input_data_format: Optional[Union[str, ChannelDimension]] = None,
) -> np.ndarray:
    """
    Pads the `image` with the specified (height, width) `padding` and `mode`.

    Args:
        image (`np.ndarray`):
            The image to pad.
        padding (`int` or `Tuple[int, int]` or `Iterable[Tuple[int, int]]`):
            Padding to apply to the edges of the height, width axes. Can be one of three formats:
            - `((before_height, after_height), (before_width, after_width))` unique pad widths for each axis.
            - `((before, after),)` yields same before and after pad for height and width.
            - `(pad,)` or int is a shortcut for before = after = pad width for all axes.
        mode (`PaddingMode`):
            The padding mode to use. Can be one of:
                - `"constant"`: pads with a constant value.
                - `"reflect"`: pads with the reflection of the vector mirrored on the first and last values of the
                  vector along each axis.
                - `"replicate"`: pads with the replication of the last value on the edge of the array along each axis.
                - `"symmetric"`: pads with the reflection of the vector mirrored along the edge of the array.
        constant_values (`float` or `Iterable[float]`, *optional*):
            The value to use for the padding if `mode` is `"constant"`.
        data_format (`str` or `ChannelDimension`, *optional*):
            The channel dimension format for the output image. Can be one of:
                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
            If unset, will use same as the input image.
        input_data_format (`str` or `ChannelDimension`, *optional*):
            The channel dimension format for the input image. Can be one of:
                - `"channels_first"` or `ChannelDimension.FIRST`: image in (num_channels, height, width) format.
                - `"channels_last"` or `ChannelDimension.LAST`: image in (height, width, num_channels) format.
            If unset, will use the inferred format of the input image.

    Returns:
        `np.ndarray`: The padded image.

    """
    if input_data_format is None:
        input_data_format = infer_channel_dimension_format(image)

    def _expand_for_data_format(values):
        """
        Convert values to be in the format expected by np.pad based on the data format.
        """
        if isinstance(values, (int, float)):
            values = ((values, values), (values, values))
        elif isinstance(values, tuple) and len(values) == 1:
            values = ((values[0], values[0]), (values[0], values[0]))
        elif isinstance(values, tuple) and len(values) == 2 and isinstance(values[0], int):
            values = (values, values)
        elif isinstance(values, tuple) and len(values) == 2 and isinstance(values[0], tuple):
            values = values
        else:
            raise ValueError(f"Unsupported format: {values}")

        # add 0 for channel dimension
        values = ((0, 0), *values) if input_data_format == ChannelDimension.FIRST else (*values, (0, 0))

        # Add additional padding if there's a batch dimension
        values = (0, *values) if image.ndim == 4 else values
        return values

    padding = _expand_for_data_format(padding)

    if mode == PaddingMode.CONSTANT:
        constant_values = _expand_for_data_format(constant_values)
        image = np.pad(image, padding, mode="constant", constant_values=constant_values)
    elif mode == PaddingMode.REFLECT:
        image = np.pad(image, padding, mode="reflect")
    elif mode == PaddingMode.REPLICATE:
        image = np.pad(image, padding, mode="edge")
    elif mode == PaddingMode.SYMMETRIC:
        image = np.pad(image, padding, mode="symmetric")
    else:
        raise ValueError(f"Invalid padding mode: {mode}")

    image = to_channel_dimension_format(image, data_format) if data_format is not None else image
    return image

# TODO (Amy): Accept 1/3/4 channel numpy array as input and return np.array as default
def convert_to_rgb(image: ImageInput) -> ImageInput:
    """
    Converts an image to RGB format. Only converts if the image is of type PIL.Image.Image, otherwise returns the image
    as is.

    Args:
        image (Image):
            The image to convert.
    """
    requires_backends(convert_to_rgb, ["vision"])

    if not isinstance(image, PIL.Image.Image):
        return image

    image = image.convert("RGB")
    return image

```

10. **Tool call: grep**
Input:
```json
{
  "pattern": "_preprocess_mask|segmentation_map.*resize|do_rescale=False",
  "searchPath": "/huggingface__transformers-22158/src/transformers/models",
  "glob": [
    "**/image_processing_*.py"
  ],
  "context": 5,
  "outputMode": "grouped",
  "headLimit": 300,
  "toolPurpose": "- I need to find established segmentation-map resizing patterns in other production image processors within the isolated task checkout so the fix follows repository conventions."
}
```
Output:
```
{"success":true,"mode":"content","numFiles":5,"numLines":13,"pagination":{"offset":0,"limit":300,"returned":13,"total":13,"hasMore":false},"matchesByFile":{"oneformer/image_processing_oneformer.py":[{"file":"oneformer/image_processing_oneformer.py","line":577,"content":"def _preprocess_mask(","contextBefore":[{"line":572,"content":")"},{"line":573,"content":"if data_format is not None:"},{"line":574,"content":"image = to_channel_dimension_format(image, data_format)"},{"line":575,"content":"return image"},{"line":576,"content":""}],"contextAfter":[{"line":578,"content":"self,"},{"line":579,"content":"segmentation_map: ImageInput,"},{"line":580,"content":"do_resize: bool = None,"},{"line":581,"content":"size: Dict[str, int] = None,"},{"line":582,"content":") -> np.ndarray:"}],"matches":["_preprocess_mask"]},{"file":"oneformer/image_processing_oneformer.py","line":598,"content":"do_rescale=False,","contextBefore":[{"line":593,"content":"segmentation_map = self._preprocess("},{"line":594,"content":"image=segmentation_map,"},{"line":595,"content":"do_resize=do_resize,"},{"line":596,"content":"resample=PILImageResampling.NEAREST,"},{"line":597,"content":"size=size,"}],"contextAfter":[{"line":599,"content":"do_normalize=False,"},{"line":600,"content":")"},{"line":601,"content":"# Remove extra channel dimension if added for processing"},{"line":602,"content":"if added_channel_dim:"},{"line":603,"content":"segmentation_map = segmentation_map.squeeze(0)"}],"matches":["do_rescale=False"]},{"file":"oneformer/image_processing_oneformer.py","line":706,"content":"self._preprocess_mask(segmentation_map, do_resize, size) for segmentation_map in segmentation_maps","contextBefore":[{"line":701,"content":"for image in images"},{"line":702,"content":"]"},{"line":703,"content":""},{"line":704,"content":"if segmentation_maps is not None:"},{"line":705,"content":"segmentation_maps = ["}],"contextAfter":[{"line":707,"content":"]"},{"line":708,"content":"encoded_inputs = self.encode_inputs("},{"line":709,"content":"images,"},{"line":710,"content":"task_inputs,"},{"line":711,"content":"segmentation_maps,"}],"matches":["_preprocess_mask","segmentation_map, do_resize"]}],"mask2former/image_processing_mask2former.py":[{"file":"mask2former/image_processing_mask2former.py","line":600,"content":"def _preprocess_mask(","contextBefore":[{"line":595,"content":")"},{"line":596,"content":"if data_format is not None:"},{"line":597,"content":"image = to_channel_dimension_format(image, data_format)"},{"line":598,"content":"return image"},{"line":599,"content":""}],"contextAfter":[{"line":601,"content":"self,"},{"line":602,"content":"segmentation_map: ImageInput,"},{"line":603,"content":"do_resize: bool = None,"},{"line":604,"content":"size: Dict[str, int] = None,"},{"line":605,"content":"size_divisor: int = 0,"}],"matches":["_preprocess_mask"]},{"file":"mask2former/image_processing_mask2former.py","line":623,"content":"do_rescale=False,","contextBefore":[{"line":618,"content":"image=segmentation_map,"},{"line":619,"content":"do_resize=do_resize,"},{"line":620,"content":"resample=PILImageResampling.NEAREST,"},{"line":621,"content":"size=size,"},{"line":622,"content":"size_divisor=size_divisor,"}],"contextAfter":[{"line":624,"content":"do_normalize=False,"},{"line":625,"content":")"},{"line":626,"content":"# Remove extra channel dimension if added for processing"},{"line":627,"content":"if added_channel_dim:"},{"line":628,"content":"segmentation_map = segmentation_map.squeeze(0)"}],"matches":["do_rescale=False"]},{"file":"mask2former/image_processing_mask2former.py","line":717,"content":"self._preprocess_mask(segmentation_map, do_resize, size, size_divisor)","contextBefore":[{"line":712,"content":"for image in images"},{"line":713,"content":"]"},{"line":714,"content":""},{"line":715,"content":"if segmentation_maps is not None:"},{"line":716,"content":"segmentation_maps = ["}],"contextAfter":[{"line":718,"content":"for segmentation_map in segmentation_maps"},{"line":719,"content":"]"},{"line":720,"content":"encoded_inputs = self.encode_inputs("},{"line":721,"content":"images, segmentation_maps, instance_id_to_semantic_id, ignore_index, reduce_labels, return_tensors"},{"line":722,"content":")"}],"matches":["_preprocess_mask","segmentation_map, do_resize"]}],"segformer/image_processing_segformer.py":[{"file":"segformer/image_processing_segformer.py","line":278,"content":"def _preprocess_mask(","contextBefore":[{"line":273,"content":")"},{"line":274,"content":"if data_format is not None:"},{"line":275,"content":"image = to_channel_dimension_format(image, data_format)"},{"line":276,"content":"return image"},{"line":277,"content":""}],"contextAfter":[{"line":279,"content":"self,"},{"line":280,"content":"segmentation_map: ImageInput,"},{"line":281,"content":"do_reduce_labels: bool = None,"},{"line":282,"content":"do_resize: bool = None,"},{"line":283,"content":"size: Dict[str, int] = None,"}],"matches":["_preprocess_mask"]},{"file":"segformer/image_processing_segformer.py","line":299,"content":"do_rescale=False,","contextBefore":[{"line":294,"content":"image=segmentation_map,"},{"line":295,"content":"do_reduce_labels=do_reduce_labels,"},{"line":296,"content":"do_resize=do_resize,"},{"line":297,"content":"resample=PILImageResampling.NEAREST,"},{"line":298,"content":"size=size,"}],"contextAfter":[{"line":300,"content":"do_normalize=False,"},{"line":301,"content":")"},{"line":302,"content":"# Remove extra channel dimension if added for processing"},{"line":303,"content":"if added_channel_dim:"},{"line":304,"content":"segmentation_map = segmentation_map.squeeze(0)"}],"matches":["do_rescale=False"]},{"file":"segformer/image_processing_segformer.py","line":430,"content":"self._preprocess_mask(","contextBefore":[{"line":425,"content":""},{"line":426,"content":"data = {\"pixel_values\": images}"},{"line":427,"content":""},{"line":428,"content":"if segmentation_maps is not None:"},{"line":429,"content":"segmentation_maps = ["}],"contextAfter":[{"line":431,"content":"segmentation_map=segmentation_map,"},{"line":432,"content":"do_reduce_labels=do_reduce_labels,"},{"line":433,"content":"do_resize=do_resize,"},{"line":434,"content":"size=size,"},{"line":435,"content":")"}],"matches":["_preprocess_mask"]}],"beit/image_processing_beit.py":[{"file":"beit/image_processing_beit.py","line":348,"content":"do_rescale=False,","contextBefore":[{"line":343,"content":"resample=resample,"},{"line":344,"content":"size=size,"},{"line":345,"content":"do_center_crop=do_center_crop,"},{"line":346,"content":"crop_size=crop_size,"},{"line":347,"content":"do_normalize=False,"}],"contextAfter":[{"line":349,"content":")"},{"line":350,"content":"# Remove extra axis if added"},{"line":351,"content":"if added_dimension:"},{"line":352,"content":"segmentation_map = np.squeeze(segmentation_map, axis=0)"},{"line":353,"content":"segmentation_map = segmentation_map.astype(np.int64)"}],"matches":["do_rescale=False"]}],"maskformer/image_processing_maskformer.py":[{"file":"maskformer/image_processing_maskformer.py","line":621,"content":"def _preprocess_mask(","contextBefore":[{"line":616,"content":")"},{"line":617,"content":"if data_format is not None:"},{"line":618,"content":"image = to_channel_dimension_format(image, data_format)"},{"line":619,"content":"return image"},{"line":620,"content":""}],"contextAfter":[{"line":622,"content":"self,"},{"line":623,"content":"segmentation_map: ImageInput,"},{"line":624,"content":"do_resize: bool = None,"},{"line":625,"content":"size: Dict[str, int] = None,"},{"line":626,"content":"size_divisor: int = 0,"}],"matches":["_preprocess_mask"]},{"file":"maskformer/image_processing_maskformer.py","line":644,"content":"do_rescale=False,","contextBefore":[{"line":639,"content":"image=segmentation_map,"},{"line":640,"content":"do_resize=do_resize,"},{"line":641,"content":"resample=PILImageResampling.NEAREST,"},{"line":642,"content":"size=size,"},{"line":643,"content":"size_divisor=size_divisor,"}],"contextAfter":[{"line":645,"content":"do_normalize=False,"},{"line":646,"content":")"},{"line":647,"content":"# Remove extra channel dimension if added for processing"},{"line":648,"content":"if added_channel_dim:"},{"line":649,"content":"segmentation_map = segmentation_map.squeeze(0)"}],"matches":["do_rescale=False"]},{"file":"maskformer/image_processing_maskformer.py","line":748,"content":"self._preprocess_mask(segmentation_map, do_resize, size, size_divisor)","contextBefore":[{"line":743,"content":"for image in images"},{"line":744,"content":"]"},{"line":745,"content":""},{"line":746,"content":"if segmentation_maps is not None:"},{"line":747,"content":"segmentation_maps = ["}],"contextAfter":[{"line":749,"content":"for segmentation_map in segmentation_maps"},{"line":750,"content":"]"},{"line":751,"content":"encoded_inputs = self.encode_inputs("},{"line":752,"content":"images, segmentation_maps, instance_id_to_semantic_id, ignore_index, do_reduce_labels, return_tensors"},{"line":753,"content":")"}],"matches":["_preprocess_mask","segmentation_map, do_resize"]}]}}
```

11. **Tool call: grep**
Input:
```json
{
  "pattern": "to_pil_image",
  "searchPath": "/huggingface__transformers-22158/tests",
  "glob": [
    "**/*.py"
  ],
  "context": 4,
  "outputMode": "grouped",
  "headLimit": 200,
  "toolPurpose": "- I need to inspect existing tests that define shared `to_pil_image` behavior in the isolated task checkout before changing its automatic rescaling logic."
}
```
Output:
```
{"success":true,"mode":"content","numFiles":2,"numLines":27,"pagination":{"offset":0,"limit":200,"returned":27,"total":27,"hasMore":false},"matchesByFile":{"test_image_transforms.py":[{"file":"test_image_transforms.py","line":49,"content":"to_pil_image,","contextBefore":[{"line":45,"content":"pad,"},{"line":46,"content":"resize,"},{"line":47,"content":"rgb_to_id,"},{"line":48,"content":"to_channel_dimension_format,"}],"contextAfter":[{"line":50,"content":")"},{"line":51,"content":""},{"line":52,"content":""},{"line":53,"content":"def get_random_image(height, width, num_channels=3, channels_first=True):"}],"matches":["to_pil_image"]},{"file":"test_image_transforms.py","line":72,"content":"def test_to_pil_image(self, name, image_shape, dtype):","contextBefore":[{"line":68,"content":"(\"numpy_uint_channels_first\", (3, 4, 5), np.uint8),"},{"line":69,"content":"]"},{"line":70,"content":")"},{"line":71,"content":"@require_vision"}],"contextAfter":[{"line":73,"content":"image = np.random.randint(0, 256, image_shape).astype(dtype)"}],"matches":["to_pil_image"]},{"file":"test_image_transforms.py","line":74,"content":"pil_image = to_pil_image(image)","contextBefore":[{"line":73,"content":"image = np.random.randint(0, 256, image_shape).astype(dtype)"}],"contextAfter":[{"line":75,"content":"self.assertIsInstance(pil_image, PIL.Image.Image)"},{"line":76,"content":"self.assertEqual(pil_image.size, (5, 4))"},{"line":77,"content":""},{"line":78,"content":"# make sure image is correctly rescaled"}],"matches":["to_pil_image"]},{"file":"test_image_transforms.py","line":90,"content":"def test_to_pil_image_from_float(self, name, image_shape, dtype):","contextBefore":[{"line":86,"content":"(\"numpy_float_channels_last\", (4, 5, 3), np.float64),"},{"line":87,"content":"]"},{"line":88,"content":")"},{"line":89,"content":"@require_vision"}],"contextAfter":[{"line":91,"content":"image = np.random.rand(*image_shape).astype(dtype)"}],"matches":["to_pil_image"]},{"file":"test_image_transforms.py","line":92,"content":"pil_image = to_pil_image(image)","contextBefore":[{"line":91,"content":"image = np.random.rand(*image_shape).astype(dtype)"}],"contextAfter":[{"line":93,"content":"self.assertIsInstance(pil_image, PIL.Image.Image)"},{"line":94,"content":"self.assertEqual(pil_image.size, (5, 4))"},{"line":95,"content":""},{"line":96,"content":"# make sure image is correctly rescaled"}],"matches":["to_pil_image"]},{"file":"test_image_transforms.py","line":102,"content":"to_pil_image(image)","contextBefore":[{"line":98,"content":""},{"line":99,"content":"# Make sure that an exception is raised if image is not in [0, 1]"},{"line":100,"content":"image = np.random.randn(*image_shape).astype(dtype)"},{"line":101,"content":"with self.assertRaises(ValueError):"}],"contextAfter":[{"line":103,"content":""},{"line":104,"content":"@require_tf"}],"matches":["to_pil_image"]},{"file":"test_image_transforms.py","line":105,"content":"def test_to_pil_image_from_tensorflow(self):","contextBefore":[{"line":103,"content":""},{"line":104,"content":"@require_tf"}],"contextAfter":[{"line":106,"content":"# channels_first"},{"line":107,"content":"image = tf.random.uniform((3, 4, 5))"}],"matches":["to_pil_image"]},{"file":"test_image_transforms.py","line":108,"content":"pil_image = to_pil_image(image)","contextBefore":[{"line":106,"content":"# channels_first"},{"line":107,"content":"image = tf.random.uniform((3, 4, 5))"}],"contextAfter":[{"line":109,"content":"self.assertIsInstance(pil_image, PIL.Image.Image)"},{"line":110,"content":"self.assertEqual(pil_image.size, (5, 4))"},{"line":111,"content":""},{"line":112,"content":"# channels_last"}],"matches":["to_pil_image"]},{"file":"test_image_transforms.py","line":114,"content":"pil_image = to_pil_image(image)","contextBefore":[{"line":110,"content":"self.assertEqual(pil_image.size, (5, 4))"},{"line":111,"content":""},{"line":112,"content":"# channels_last"},{"line":113,"content":"image = tf.random.uniform((4, 5, 3))"}],"contextAfter":[{"line":115,"content":"self.assertIsInstance(pil_image, PIL.Image.Image)"},{"line":116,"content":"self.assertEqual(pil_image.size, (5, 4))"},{"line":117,"content":""},{"line":118,"content":"@require_torch"}],"matches":["to_pil_image"]},{"file":"test_image_transforms.py","line":119,"content":"def test_to_pil_image_from_torch(self):","contextBefore":[{"line":115,"content":"self.assertIsInstance(pil_image, PIL.Image.Image)"},{"line":116,"content":"self.assertEqual(pil_image.size, (5, 4))"},{"line":117,"content":""},{"line":118,"content":"@require_torch"}],"contextAfter":[{"line":120,"content":"# channels first"},{"line":121,"content":"image = torch.rand((3, 4, 5))"}],"matches":["to_pil_image"]},{"file":"test_image_transforms.py","line":122,"content":"pil_image = to_pil_image(image)","contextBefore":[{"line":120,"content":"# channels first"},{"line":121,"content":"image = torch.rand((3, 4, 5))"}],"contextAfter":[{"line":123,"content":"self.assertIsInstance(pil_image, PIL.Image.Image)"},{"line":124,"content":"self.assertEqual(pil_image.size, (5, 4))"},{"line":125,"content":""},{"line":126,"content":"# channels last"}],"matches":["to_pil_image"]},{"file":"test_image_transforms.py","line":128,"content":"pil_image = to_pil_image(image)","contextBefore":[{"line":124,"content":"self.assertEqual(pil_image.size, (5, 4))"},{"line":125,"content":""},{"line":126,"content":"# channels last"},{"line":127,"content":"image = torch.rand((4, 5, 3))"}],"contextAfter":[{"line":129,"content":"self.assertIsInstance(pil_image, PIL.Image.Image)"},{"line":130,"content":"self.assertEqual(pil_image.size, (5, 4))"},{"line":131,"content":""},{"line":132,"content":"@require_flax"}],"matches":["to_pil_image"]},{"file":"test_image_transforms.py","line":133,"content":"def test_to_pil_image_from_jax(self):","contextBefore":[{"line":129,"content":"self.assertIsInstance(pil_image, PIL.Image.Image)"},{"line":130,"content":"self.assertEqual(pil_image.size, (5, 4))"},{"line":131,"content":""},{"line":132,"content":"@require_flax"}],"contextAfter":[{"line":134,"content":"key = jax.random.PRNGKey(0)"},{"line":135,"content":"# channel first"},{"line":136,"content":"image = jax.random.uniform(key, (3, 4, 5))"}],"matches":["to_pil_image"]},{"file":"test_image_transforms.py","line":137,"content":"pil_image = to_pil_image(image)","contextBefore":[{"line":134,"content":"key = jax.random.PRNGKey(0)"},{"line":135,"content":"# channel first"},{"line":136,"content":"image = jax.random.uniform(key, (3, 4, 5))"}],"contextAfter":[{"line":138,"content":"self.assertIsInstance(pil_image, PIL.Image.Image)"},{"line":139,"content":"self.assertEqual(pil_image.size, (5, 4))"},{"line":140,"content":""},{"line":141,"content":"# channel last"}],"matches":["to_pil_image"]},{"file":"test_image_transforms.py","line":143,"content":"pil_image = to_pil_image(image)","contextBefore":[{"line":139,"content":"self.assertEqual(pil_image.size, (5, 4))"},{"line":140,"content":""},{"line":141,"content":"# channel last"},{"line":142,"content":"image = jax.random.uniform(key, (4, 5, 3))"}],"contextAfter":[{"line":144,"content":"self.assertIsInstance(pil_image, PIL.Image.Image)"},{"line":145,"content":"self.assertEqual(pil_image.size, (5, 4))"},{"line":146,"content":""},{"line":147,"content":"def test_to_channel_dimension_format(self):"}],"matches":["to_pil_image"]}],"utils/test_image_utils.py":[{"file":"utils/test_image_utils.py","line":197,"content":"# On an image, `to_pil_image1` is a noop.","contextBefore":[{"line":193,"content":"def test_conversion_image_to_image(self):"},{"line":194,"content":"feature_extractor = ImageFeatureExtractionMixin()"},{"line":195,"content":"image = get_random_image(16, 32)"},{"line":196,"content":""}],"matches":["to_pil_image"]},{"file":"utils/test_image_utils.py","line":198,"content":"image1 = feature_extractor.to_pil_image(image)","contextAfter":[{"line":199,"content":"self.assertTrue(isinstance(image, PIL.Image.Image))"},{"line":200,"content":"self.assertTrue(np.array_equal(np.array(image), np.array(image1)))"},{"line":201,"content":""},{"line":202,"content":"def test_conversion_array_to_image(self):"}],"matches":["to_pil_image"]},{"file":"utils/test_image_utils.py","line":207,"content":"image1 = feature_extractor.to_pil_image(array)","contextBefore":[{"line":203,"content":"feature_extractor = ImageFeatureExtractionMixin()"},{"line":204,"content":"array = np.random.randint(0, 256, (16, 32, 3), dtype=np.uint8)"},{"line":205,"content":""},{"line":206,"content":"# By default, no rescale (for an array of ints)"}],"contextAfter":[{"line":208,"content":"self.assertTrue(isinstance(image1, PIL.Image.Image))"},{"line":209,"content":"self.assertTrue(np.array_equal(np.array(image1), array))"},{"line":210,"content":""},{"line":211,"content":"# If the array is channel-first, proper reordering of the channels is done."}],"matches":["to_pil_image"]},{"file":"utils/test_image_utils.py","line":212,"content":"image2 = feature_extractor.to_pil_image(array.transpose(2, 0, 1))","contextBefore":[{"line":208,"content":"self.assertTrue(isinstance(image1, PIL.Image.Image))"},{"line":209,"content":"self.assertTrue(np.array_equal(np.array(image1), array))"},{"line":210,"content":""},{"line":211,"content":"# If the array is channel-first, proper reordering of the channels is done."}],"contextAfter":[{"line":213,"content":"self.assertTrue(isinstance(image2, PIL.Image.Image))"},{"line":214,"content":"self.assertTrue(np.array_equal(np.array(image2), array))"},{"line":215,"content":""},{"line":216,"content":"# If the array has floating type, it's rescaled by default."}],"matches":["to_pil_image"]},{"file":"utils/test_image_utils.py","line":217,"content":"image3 = feature_extractor.to_pil_image(array.astype(np.float32) * (1 / 255.0))","contextBefore":[{"line":213,"content":"self.assertTrue(isinstance(image2, PIL.Image.Image))"},{"line":214,"content":"self.assertTrue(np.array_equal(np.array(image2), array))"},{"line":215,"content":""},{"line":216,"content":"# If the array has floating type, it's rescaled by default."}],"contextAfter":[{"line":218,"content":"self.assertTrue(isinstance(image3, PIL.Image.Image))"},{"line":219,"content":"self.assertTrue(np.array_equal(np.array(image3), array))"},{"line":220,"content":""},{"line":221,"content":"# You can override the default to rescale."}],"matches":["to_pil_image"]},{"file":"utils/test_image_utils.py","line":222,"content":"image4 = feature_extractor.to_pil_image(array.astype(np.float32), rescale=False)","contextBefore":[{"line":218,"content":"self.assertTrue(isinstance(image3, PIL.Image.Image))"},{"line":219,"content":"self.assertTrue(np.array_equal(np.array(image3), array))"},{"line":220,"content":""},{"line":221,"content":"# You can override the default to rescale."}],"contextAfter":[{"line":223,"content":"self.assertTrue(isinstance(image4, PIL.Image.Image))"},{"line":224,"content":"self.assertTrue(np.array_equal(np.array(image4), array))"},{"line":225,"content":""},{"line":226,"content":"# And with floats + channel first."}],"matches":["to_pil_image"]},{"file":"utils/test_image_utils.py","line":227,"content":"image5 = feature_extractor.to_pil_image(array.transpose(2, 0, 1).astype(np.float32) * (1 / 255.0))","contextBefore":[{"line":223,"content":"self.assertTrue(isinstance(image4, PIL.Image.Image))"},{"line":224,"content":"self.assertTrue(np.array_equal(np.array(image4), array))"},{"line":225,"content":""},{"line":226,"content":"# And with floats + channel first."}],"contextAfter":[{"line":228,"content":"self.assertTrue(isinstance(image5, PIL.Image.Image))"},{"line":229,"content":"self.assertTrue(np.array_equal(np.array(image5), array))"},{"line":230,"content":""},{"line":231,"content":"@require_torch"}],"matches":["to_pil_image"]},{"file":"utils/test_image_utils.py","line":238,"content":"image1 = feature_extractor.to_pil_image(tensor)","contextBefore":[{"line":234,"content":"tensor = torch.randint(0, 256, (16, 32, 3))"},{"line":235,"content":"array = tensor.numpy()"},{"line":236,"content":""},{"line":237,"content":"# By default, no rescale (for a tensor of ints)"}],"contextAfter":[{"line":239,"content":"self.assertTrue(isinstance(image1, PIL.Image.Image))"},{"line":240,"content":"self.assertTrue(np.array_equal(np.array(image1), array))"},{"line":241,"content":""},{"line":242,"content":"# If the tensor is channel-first, proper reordering of the channels is done."}],"matches":["to_pil_image"]},{"file":"utils/test_image_utils.py","line":243,"content":"image2 = feature_extractor.to_pil_image(tensor.permute(2, 0, 1))","contextBefore":[{"line":239,"content":"self.assertTrue(isinstance(image1, PIL.Image.Image))"},{"line":240,"content":"self.assertTrue(np.array_equal(np.array(image1), array))"},{"line":241,"content":""},{"line":242,"content":"# If the tensor is channel-first, proper reordering of the channels is done."}],"contextAfter":[{"line":244,"content":"self.assertTrue(isinstance(image2, PIL.Image.Image))"},{"line":245,"content":"self.assertTrue(np.array_equal(np.array(image2), array))"},{"line":246,"content":""},{"line":247,"content":"# If the tensor has floating type, it's rescaled by default."}],"matches":["to_pil_image"]},{"file":"utils/test_image_utils.py","line":248,"content":"image3 = feature_extractor.to_pil_image(tensor.float() / 255.0)","contextBefore":[{"line":244,"content":"self.assertTrue(isinstance(image2, PIL.Image.Image))"},{"line":245,"content":"self.assertTrue(np.array_equal(np.array(image2), array))"},{"line":246,"content":""},{"line":247,"content":"# If the tensor has floating type, it's rescaled by default."}],"contextAfter":[{"line":249,"content":"self.assertTrue(isinstance(image3, PIL.Image.Image))"},{"line":250,"content":"self.assertTrue(np.array_equal(np.array(image3), array))"},{"line":251,"content":""},{"line":252,"content":"# You can override the default to rescale."}],"matches":["to_pil_image"]},{"file":"utils/test_image_utils.py","line":253,"content":"image4 = feature_extractor.to_pil_image(tensor.float(), rescale=False)","contextBefore":[{"line":249,"content":"self.assertTrue(isinstance(image3, PIL.Image.Image))"},{"line":250,"content":"self.assertTrue(np.array_equal(np.array(image3), array))"},{"line":251,"content":""},{"line":252,"content":"# You can override the default to rescale."}],"contextAfter":[{"line":254,"content":"self.assertTrue(isinstance(image4, PIL.Image.Image))"},{"line":255,"content":"self.assertTrue(np.array_equal(np.array(image4), array))"},{"line":256,"content":""},{"line":257,"content":"# And with floats + channel first."}],"matches":["to_pil_image"]},{"file":"utils/test_image_utils.py","line":258,"content":"image5 = feature_extractor.to_pil_image(tensor.permute(2, 0, 1).float() * (1 / 255.0))","contextBefore":[{"line":254,"content":"self.assertTrue(isinstance(image4, PIL.Image.Image))"},{"line":255,"content":"self.assertTrue(np.array_equal(np.array(image4), array))"},{"line":256,"content":""},{"line":257,"content":"# And with floats + channel first."}],"contextAfter":[{"line":259,"content":"self.assertTrue(isinstance(image5, PIL.Image.Image))"},{"line":260,"content":"self.assertTrue(np.array_equal(np.array(image5), array))"},{"line":261,"content":""},{"line":262,"content":"def test_resize_image_and_array(self):"}],"matches":["to_pil_image"]}]}}
```

12. **Tool call: edit_file**
Input:
```json
{
  "operations": [
    {
      "filePath": "/huggingface__transformers-22158/src/transformers/image_transforms.py",
      "originalContent": "    # If there is a single channel, we squeeze it, as otherwise PIL can't handle it.\n    image = np.squeeze(image, axis=-1) if image.shape[-1] == 1 else image\n\n    # PIL.Image can only store uint8 values, so we rescale the image to be between 0 and 255 if needed.\n    if do_rescale is None:\n        if np.all(0 ", line 1, in 
ModuleNotFoundError: No module named 'transformers'
__CMD_FINISHED__ 1
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 2 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc 'python3 -m pytest tests/test_image_transforms.py -q'
Status: ERROR
─────────────────────────────────────────────────────────────────────────
Output:
Command failed with exit code 1.

--- Full Output ---
/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/urllib3/__init__.py:35: NotOpenSSLWarning: urllib3 v2 only supports OpenSSL 1.1.1+, currently the 'ssl' module is compiled with 'LibreSSL 2.8.3'. See: https://github.com/urllib3/urllib3/issues/3020
  warnings.warn(
Traceback (most recent call last):
  File "/Library/Developer/CommandLineTools/Library/Frameworks/Python3.framework/Versions/3.9/lib/python3.9/runpy.py", line 197, in _run_module_as_main
    return _run_code(code, main_globals, None,
  File "/Library/Developer/CommandLineTools/Library/Frameworks/Python3.framework/Versions/3.9/lib/python3.9/runpy.py", line 87, in _run_code
    exec(code, run_globals)
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/pytest/__main__.py", line 9, in 
    raise SystemExit(pytest.console_main())
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/_pytest/config/__init__.py", line 201, in console_main
    code = main()
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/_pytest/config/__init__.py", line 156, in main
    config = _prepareconfig(args, plugins)
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/_pytest/config/__init__.py", line 342, in _prepareconfig
    config = pluginmanager.hook.pytest_cmdline_parse(
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/pluggy/_hooks.py", line 512, in __call__
    return self._hookexec(self.name, self._hookimpls.copy(), kwargs, firstresult)
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/pluggy/_manager.py", line 120, in _hookexec
    return self._inner_hookexec(hook_name, methods, kwargs, firstresult)
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/pluggy/_callers.py", line 167, in _multicall
    raise exception
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/pluggy/_callers.py", line 139, in _multicall
    teardown.throw(exception)
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/_pytest/helpconfig.py", line 112, in pytest_cmdline_parse
    config = yield
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/pluggy/_callers.py", line 121, in _multicall
    res = hook_impl.function(*args)
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/_pytest/config/__init__.py", line 1146, in pytest_cmdline_parse
    self.parse(args)
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/_pytest/config/__init__.py", line 1527, in parse
    self._preparse(args, addopts=addopts)
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/_pytest/config/__init__.py", line 1431, in _preparse
    self.hook.pytest_load_initial_conftests(
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/pluggy/_hooks.py", line 512, in __call__
    return self._hookexec(self.name, self._hookimpls.copy(), kwargs, firstresult)
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/pluggy/_manager.py", line 120, in _hookexec
    return self._inner_hookexec(hook_name, methods, kwargs, firstresult)
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/pluggy/_callers.py", line 167, in _multicall
    raise exception
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/pluggy/_callers.py", line 139, in _multicall
    teardown.throw(exception)
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/_pytest/warnings.py", line 129, in pytest_load_initial_conftests
    return (yield)
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/pluggy/_callers.py", line 139, in _multicall
    teardown.throw(exception)
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/_pytest/capture.py", line 173, in pytest_load_initial_conftests
    yield
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/pluggy/_callers.py", line 121, in _multicall
    res = hook_impl.function(*args)
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/_pytest/config/__init__.py", line 1228, in pytest_load_initial_conftests
    self.pluginmanager._set_initial_conftests(
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/_pytest/config/__init__.py", line 583, in _set_initial_conftests
    self._try_load_conftest(
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/_pytest/config/__init__.py", line 621, in _try_load_conftest
    self._loadconftestmodules(
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/_pytest/config/__init__.py", line 661, in _loadconftestmodules
    mod = self._importconftest(
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/_pytest/config/__init__.py", line 737, in _importconftest
    self.consider_conftest(mod, registration_name=conftestpath_plugin_name)
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/_pytest/config/__init__.py", line 818, in consider_conftest
    self.register(conftestmodule, name=registration_name)
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/_pytest/config/__init__.py", line 503, in register
    plugin_name = super().register(plugin, name)
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/pluggy/_manager.py", line 169, in register
    hook._maybe_apply_history(hookimpl)
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/pluggy/_hooks.py", line 580, in _maybe_apply_history
    res = self._hookexec(self.name, [method], kwargs, False)
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/pluggy/_manager.py", line 120, in _hookexec
    return self._inner_hookexec(hook_name, methods, kwargs, firstresult)
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/pluggy/_callers.py", line 167, in _multicall
    raise exception
  File "/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/pluggy/_callers.py", line 121, in _multicall
    res = hook_impl.function(*args)
  File "/Users/mandixit5/Documents/running-swe-polybench6/huggingface__transformers-22158/conftest.py", line 48, in pytest_addoption
    from transformers.testing_utils import pytest_addoption_shared
  File "/Users/mandixit5/Documents/running-swe-polybench6/huggingface__transformers-22158/src/transformers/__init__.py", line 26, in 
    from . import dependency_versions_check
  File "/Users/mandixit5/Documents/running-swe-polybench6/huggingface__transformers-22158/src/transformers/dependency_versions_check.py", line 41, in 
    require_version_core(deps[pkg])
  File "/Users/mandixit5/Documents/running-swe-polybench6/huggingface__transformers-22158/src/transformers/utils/versions.py", line 123, in require_version_core
    return require_version(requirement, hint)
  File "/Users/mandixit5/Documents/running-swe-polybench6/huggingface__transformers-22158/src/transformers/utils/versions.py", line 117, in require_version
    _compare_versions(op, got_ver, want_ver, requirement, pkg, hint)
  File "/Users/mandixit5/Documents/running-swe-polybench6/huggingface__transformers-22158/src/transformers/utils/versions.py", line 50, in _compare_versions
    raise ImportError(
ImportError: tokenizers>=0.11.1,!=0.11.3,", line 1, in 
ModuleNotFoundError: No module named 'PIL'
__CMD_FINISHED__ 1
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

16. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "git --no-pager diff > /Users/mandixit5/Documents/running-swe-polybench6/swe-results/huggingface__transformers-22158.patch",
      "cwd": "/huggingface__transformers-22158",
      "profileName": "zsh",
      "readTerminalFullOutput": false,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to write the current isolated working-tree diff to the exact benchmark output path requested by the user."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 1
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc 'git --no-pager diff > /Users/mandixit5/Documents/running-swe-polybench6/swe-results/huggingface__transformers-22158.patch'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Output (last 1 lines, 18 chars) ---
__CMD_FINISHED__ 0
--- End of Output ---
═════════════════════════════════════════════════════════════════════════

```

17. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk grep \"^diff --git\" /Users/mandixit5/Documents/running-swe-polybench6/swe-results/huggingface__transformers-22158.patch",
      "cwd": "/huggingface__transformers-22158",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git apply --check --reverse /Users/mandixit5/Documents/running-swe-polybench6/swe-results/huggingface__transformers-22158.patch",
      "cwd": "/huggingface__transformers-22158",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git status --short",
      "cwd": "/huggingface__transformers-22158",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to verify the generated patch is valid, confirm its diff headers reference only the production implementation file and no tests or artifacts, and report the final isolated working-tree status."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 3
Number of Successful Commands: 3
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 3                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk grep "^diff --git" /Users/mandixit5/Documents/running-swe-polybench6/swe-results/huggingface__transformers-22158.patch'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
diff --git a/src/transformers/image_transforms.py b/src/transformers/image_transforms.py
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 2 of 3                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git apply --check --reverse /Users/mandixit5/Documents/running-swe-polybench6/swe-results/huggingface__transformers-22158.patch'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 3 of 3                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git status --short'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
M src/transformers/image_transforms.py__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

## Final Response

Implemented the fix in `src/transformers/image_transforms.py`.

### Fix
Automatic PIL conversion now rescales `[0, 1]` values only for floating-point images. Integer segmentation maps containing labels `0` and `1` retain those IDs instead of becoming `0` and `255`.

### Verification
- Python compilation passed.
- `git diff --check` passed.
- Generated patch validated with `git apply --check --reverse`.
- Patch contains only the production file:
  - `src/transformers/image_transforms.py`
- No test files or test artifacts are included.
- Full tests could not run because the environment has incompatible `tokenizers==0.22.2` and lacks Pillow for the system Python.

Patch written to:

`/Users/mandixit5/Documents/running-swe-polybench6/swe-results/huggingface__transformers-22158.patch`

---
