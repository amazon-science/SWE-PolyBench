# huggingface__transformers-30556

Local evaluation result: resolved.

Submitted patch SHA-256: `8214656ec02af467760e70c001b478f3dfb6280e458c18534a319260bfe0eac8`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -n "^class\|^def\|labels" src/transformers/data/data_collator.py | head -150; python -c 'import transformers; print(transformers.__file__)'; grep -rn "DataCollatorForSeq2Seq" --include=*.py src tests | head -30
~~~

#### 2. bash

~~~
cd /testbed; grep -n "class DataCollatorForSeq2Seq" src/transformers/data/data_collator.py | cut -d: -f1 | xargs -I{} sh -c 'sed -n "{},+115p" src/transformers/data/data_collator.py'; grep -n "def test\|^class\|^from\|^import" tests/trainer/test_data_collator.py
~~~

**Result 1**

~~~
exit code 0, 2.9s
a3aabc702 Include safetensors as part of `_load_best_model` (#30553)
9df8b301c Reenable SDPA's FA2 During Training with torch.compile (#30442)
87be06ca7 Fix repo. fetch/checkout in PR slow CI job (#30537)
38:class DataCollatorMixin:
52:def pad_without_fast_tokenizer_warning(tokenizer, *pad_args, **pad_kwargs):
74:def default_data_collator(features: List[InputDataClass], return_tensors="pt") -> Dict[str, Any]:
100:class DefaultDataCollator(DataCollatorMixin):
127:def torch_default_data_collator(features: List[InputDataClass]) -> Dict[str, Any]:
135:    # Special handling for labels.
141:        batch["labels"] = torch.tensor([f["label"] for f in features], dtype=dtype)
144:            batch["labels"] = torch.stack([f["label_ids"] for f in features])
147:            batch["labels"] = torch.tensor([f["label_ids"] for f in features], dtype=dtype)
163:def tf_default_data_collator(features: List[InputDataClass]) -> Dict[str, Any]:
171:    # Special handling for labels.
178:    elif "labels" in first and first["labels"] is not None:
179:        label_col_name = "labels"
191:        batch["labels"] = tf.convert_to_tensor([f[label_col_name] for f in features], dtype=dtype)
195:        if k not in ("label", "label_ids", "labels") and v is not None and not isinstance(v, str):
204:def numpy_default_data_collator(features: List[InputDataClass]) -> Dict[str, Any]:
210:    # Special handling for labels.
216:        batch["labels"] = np.array([f["label"] for f in features], dtype=dtype)
219:            batch["labels"] = np.stack([f["label_ids"] for f in features])
222:            batch["labels"] = np.array([f["label_ids"] for f in features], dtype=dtype)
237:class DataCollatorWithPadding:
280:            batch["labels"] = batch["label"]
283:            batch["labels"] = batch["label_ids"]
289:class DataCollatorForTokenClassification(DataCollatorMixin):
291:    Data collator that will dynamically pad the inputs received, as well as the labels.
313:            The id to use when padding the labels (-100 will be automatically ignore by PyTorch loss functions).
328:        label_name = "label" if "label" in features[0].keys() else "labels"
329:        labels = [feature[label_name] for feature in features] if label_name in features[0].keys() else None
331:        no_labels_features = [{k: v for k, v in feature.items() if k != label_name} for feature in features]
335:            no_labels_features,
342:        if labels is None:
355:                to_list(label) + [self.label_pad_token_id] * (sequence_length - len(label)) for label in labels
359:                [self.label_pad_token_id] * (sequence_length - len(label)) + to_list(label) for label in labels
368:        label_name = "label" if "label" in features[0].keys() else "labels"
369:        labels = [feature[label_name] for feature in features] if label_name in features[0].keys() else None
376:            # Conversion to tensors will fail if we have labels as they are not of the same length yet.
377:            return_tensors="tf" if labels is None else None,
380:        if labels is None:
386:            batch["labels"] = [
387:                list(label) + [self.label_pad_token_id] * (sequence_length - len(label)) for label in labels
390:            batch["labels"] = [
391:                [self.label_pad_token_id] * (sequence_length - len(label)) + list(label) for label in labels
398:        label_name = "label" if "label" in features[0].keys() else "labels"
399:        labels = [feature[label_name] for feature in features] if label_name in features[0].keys() else None
406:            # Conversion to tensors will fail if we have labels as they are not of the same length yet.
407:            return_tensors="np" if labels is None else None,
410:        if labels is None:
416:            batch["labels"] = [
417:                list(label) + [self.label_pad_token_id] * (sequence_length - len(label)) for label in labels
420:            batch["labels"] = [
421:                [self.label_pad_token_id] * (sequence_length - len(label)) + list(label) for label in labels
428:def _torch_collate_batch(examples, tokenizer, pad_to_multiple_of: Optional[int] = None):
464:def _tf_collate_batch(examples, tokenizer, pad_to_multiple_of: Optional[int] = None):
502:def _numpy_collate_batch(examples, tokenizer, pad_to_multiple_of: Optional[int] = None):
534:def tolist(x):
543:class DataCollatorForSeq2Seq:
545:    Data collator that will dynamically pad the inputs received, as well as the labels.
551:            The model that is being trained. If set and has the *prepare_decoder_input_ids_from_labels*, use it to
572:            The id to use when padding the labels (-100 will be automatically ignored by PyTorch loss functions).
588:        labels = [feature["labels"] for feature in features] if "labels" in features[0].keys() else None
589:        # We have to pad the labels before calling `tokenizer.pad` as this method won't pad them and needs them of the
591:        if labels is not None:
592:            max_label_length = max(len(l) for l in labels)
602:                remainder = [self.label_pad_token_id] * (max_label_length - len(feature["labels"]))
603:                if isinstance(feature["labels"], list):
604:                    feature["labels"] = (
605:                        feature["labels"] + remainder if padding_side == "right" else remainder + feature["labels"]
608:                    feature["labels"] = np.concatenate([feature["labels"], remainder]).astype(np.int64)
610:                    feature["labels"] = np.concatenate([remainder, feature["labels"]]).astype(np.int64)
623:            labels is not None
625:            and hasattr(self.model, "prepare_decoder_input_ids_from_labels")
627:            decoder_input_ids = self.model.prepare_decoder_input_ids_from_labels(labels=features["labels"])
634:class DataCollatorForLanguageModeling(DataCollatorMixin):
643:            Whether or not to use masked language modeling. If set to `False`, the labels are the same as the inputs
644:            with the padding tokens ignored (by setting them to -100). Otherwise, the labels are -100 for non-masked
690:        Prepare masked tokens inputs/labels for masked language modeling: 80% MASK, 10% random, 10% original.
700:        # Replace unmasked indices with -100 in the labels since we only compute loss on masked tokens
701:        labels = tf.where(masked_indices, inputs, -100)
715:        return inputs, labels
742:            batch["input_ids"], batch["labels"] = self.tf_mask_tokens(
749:            labels = batch["input_ids"]
752:                labels = tf.where(labels == self.tokenizer.pad_token_id, -100, labels)
754:                labels = tf.identity(labels)  # Makes a copy, just in case
755:            batch["labels"] = labels
772:            batch["input_ids"], batch["labels"] = self.torch_mask_tokens(
776:            labels = batch["input_ids"].clone()
778:                labels[labels == self.tokenizer.pad_token_id] = -100
779:            batch["labels"] = labels
784:        Prepare masked tokens inputs/labels for masked language modeling: 80% MASK, 10% random, 10% original.
788:        labels = inputs.clone()
790:        probability_matrix = torch.full(labels.shape, self.mlm_probability)
793:                self.tokenizer.get_special_tokens_mask(val, already_has_special_tokens=True) for val in labels.tolist()
801:        labels[~masked_indices] = -100  # We only compute loss on masked tokens
804:        indices_replaced = torch.bernoulli(torch.full(labels.shape, 0.8)).bool() & masked_indices
808:        indices_random = torch.bernoulli(torch.full(labels.shape, 0.5)).bool() & masked_indices & ~indices_replaced
809:        random_words = torch.randint(len(self.tokenizer), labels.shape, dtype=torch.long)
813:        return inputs, labels
829:            batch["input_ids"], batch["labels"] = self.numpy_mask_tokens(
833:            labels = np.copy(batch["input_ids"])
835:                labels[labels == self.tokenizer.pad_token_id] = -100
836:            batch["labels"] = labels
841:        Prepare masked tokens inputs/labels for masked language modeling: 80% MASK, 10% random, 10% original.
843:        labels = np.copy(inputs)
845:        probability_matrix = np.full(labels.shape, self.mlm_probability)
848:                self.tokenizer.get_special_tokens_mask(val, already_has_special_tokens=True) for val in labels.tolist()
857:        labels[~masked_indices] = -100  # We only compute loss on masked tokens
860:        indices_replaced = np.random.binomial(1, 0.8, size=labels.shape).astype(bool) & masked_indices
864:        # indices_random = torch.bernoulli(torch.full(labels.shape, 0.5)).bool() & masked_indices & ~indices_replaced
866:            np.random.binomial(1, 0.5, size=labels.shape).astype(bool) & masked_indices & ~indices_replaced
874:        return inputs, labels
878:class DataCollatorForWholeWordMask(DataCollatorForLanguageModeling):
902:        mask_labels = []
916:            mask_labels.append(self._whole_word_mask(ref_tokens))
917:        batch_mask = _torch_collate_batch(mask_labels, self.tokenizer, pad_to_multiple_of=self.pad_to_multiple_of)
918:        inputs, labels = self.torch_mask_tokens(batch_input, batch_mask)
919:        return {"input_ids": inputs, "labels": labels}
932:        mask_labels = []
946:            mask_labels.append(self._whole_word_mask(ref_tokens))
947:        batch_mask = _tf_collate_batch(mask_labels, self.tokenizer, pad_to_multiple_of=self.pad_to_multiple_of)
948:        inputs, labels = self.tf_mask_tokens(tf.cast(batch_input, tf.int64), batch_mask)
949:        return {"input_ids": inputs, "labels": labels}
960:        mask_labels = []
974:            mask_labels.append(self._whole_word_mask(ref_tokens))
975:        batch_mask = _numpy_collate_batch(mask_labels, self.tokenizer, pad_to_multiple_of=self.pad_to_multiple_of)
976:        inputs, labels = self.numpy_mask_tokens(batch_input, batch_mask)
977:        return {"input_ids": inputs, "labels": labels}
981:        Get 0/1 labels for masked tokens with whole word mask proxy
1023:        mask_labels = [1 if i in covered_indexes else 0 for i in range(len(input_tokens))]
1024:        return mask_labels
1026:    def torch_mask_tokens(self, inputs: Any, mask_labels: Any) -> Tuple[Any, Any]:
1028:        Prepare masked tokens inputs/labels for masked language modeling: 80% MASK, 10% random, 10% original. Set
1029:        'mask_labels' means we use whole word mask (wwm), we directly mask idxs according to it's ref.
1038:        labels = inputs.clone()
1041:        probability_matrix = mask_labels
1044:            self.tokenizer.get_special_tokens_mask(val, already_has_special_tokens=True) for val in labels.tolist()
1048:            padding_mask = labels.eq(self.tokenizer.pad_token_id)
1052:        labels[~masked_indices] = -100  # We only compute loss on masked tokens
1055:        indices_replaced = torch.bernoulli(torch.full(labels.shape, 0.8)).bool() & masked_indices
1059:        indices_random = torch.bernoulli(torch.full(labels.shape, 0.5)).bool() & masked_indices & ~indices_replaced
1060:        random_words = torch.randint(len(self.tokenizer), labels.shape, dtype=torch.long)
1064:        return inputs, labels
1066:    def tf_mask_tokens(self, inputs: Any, mask_labels: Any) -> Tuple[Any, Any]:
1068:        Prepare masked tokens inputs/labels for masked language modeling: 80% MASK, 10% random, 10% original. Set
1069:        'mask_labels' means we use whole word mask (wwm), we directly mask idxs according to it's ref.
1079:        labels = tf.identity(inputs)
1082:        masked_indices = tf.cast(mask_labels, tf.bool)
1085:            self.tokenizer.get_special_tokens_mask(val, already_has_special_tokens=True) for val in labels
1092:        # Replace unmasked indices with -100 in the labels since we only compute loss on masked tokens
1093:        labels = tf.where(masked_indices, inputs, -100)
1106:        return inputs, labels
/testbed/src/transformers/__init__.py
src/transformers/__init__.py:88:        "DataCollatorForSeq2Seq",
src/transformers/__init__.py:5066:        DataCollatorForSeq2Seq,
src/transformers/data/__init__.py:18:    DataCollatorForSeq2Seq,
src/transformers/data/data_collator.py:543:class DataCollatorForSeq2Seq:
tests/trainer/test_trainer_seq2seq.py:18:    DataCollatorForSeq2Seq,
tests/trainer/test_trainer_seq2seq.py:150:        data_collator = DataCollatorForSeq2Seq(tokenizer, model=model, return_tensors="pt", padding="longest")
tests/trainer/test_trainer_seq2seq.py:191:        data_collator = DataCollatorForSeq2Seq(tokenizer, model=model, return_tensors="pt", padding="longest")

~~~

**Result 2**

~~~
exit code 0, 0.2s
class DataCollatorForSeq2Seq:
    """
    Data collator that will dynamically pad the inputs received, as well as the labels.

    Args:
        tokenizer ([`PreTrainedTokenizer`] or [`PreTrainedTokenizerFast`]):
            The tokenizer used for encoding the data.
        model ([`PreTrainedModel`], *optional*):
            The model that is being trained. If set and has the *prepare_decoder_input_ids_from_labels*, use it to
            prepare the *decoder_input_ids*

            This is useful when using *label_smoothing* to avoid calculating loss twice.
        padding (`bool`, `str` or [`~utils.PaddingStrategy`], *optional*, defaults to `True`):
            Select a strategy to pad the returned sequences (according to the model's padding side and padding index)
            among:

            - `True` or `'longest'` (default): Pad to the longest sequence in the batch (or no padding if only a single
              sequence is provided).
            - `'max_length'`: Pad to a maximum length specified with the argument `max_length` or to the maximum
              acceptable input length for the model if that argument is not provided.
            - `False` or `'do_not_pad'`: No padding (i.e., can output a batch with sequences of different lengths).
        max_length (`int`, *optional*):
            Maximum length of the returned list and optionally padding length (see above).
        pad_to_multiple_of (`int`, *optional*):
            If set will pad the sequence to a multiple of the provided value.

            This is especially useful to enable the use of Tensor Cores on NVIDIA hardware with compute capability >=
            7.5 (Volta).
        label_pad_token_id (`int`, *optional*, defaults to -100):
            The id to use when padding the labels (-100 will be automatically ignored by PyTorch loss functions).
        return_tensors (`str`, *optional*, defaults to `"pt"`):
            The type of Tensor to return. Allowable values are "np", "pt" and "tf".
    """

    tokenizer: PreTrainedTokenizerBase
    model: Optional[Any] = None
    padding: Union[bool, str, PaddingStrategy] = True
    max_length: Optional[int] = None
    pad_to_multiple_of: Optional[int] = None
    label_pad_token_id: int = -100
    return_tensors: str = "pt"

    def __call__(self, features, return_tensors=None):
        if return_tensors is None:
            return_tensors = self.return_tensors
        labels = [feature["labels"] for feature in features] if "labels" in features[0].keys() else None
        # We have to pad the labels before calling `tokenizer.pad` as this method won't pad them and needs them of the
        # same length to return tensors.
        if labels is not None:
            max_label_length = max(len(l) for l in labels)
            if self.pad_to_multiple_of is not None:
                max_label_length = (
                    (max_label_length + self.pad_to_multiple_of - 1)
                    // self.pad_to_multiple_of
                    * self.pad_to_multiple_of
                )

            padding_side = self.tokenizer.padding_side
            for feature in features:
                remainder = [self.label_pad_token_id] * (max_label_length - len(feature["labels"]))
                if isinstance(feature["labels"], list):
                    feature["labels"] = (
                        feature["labels"] + remainder if padding_side == "right" else remainder + feature["labels"]
                    )
                elif padding_side == "right":
                    feature["labels"] = np.concatenate([feature["labels"], remainder]).astype(np.int64)
                else:
                    feature["labels"] = np.concatenate([remainder, feature["labels"]]).astype(np.int64)

        features = pad_without_fast_tokenizer_warning(
            self.tokenizer,
            features,
            padding=self.padding,
            max_length=self.max_length,
            pad_to_multiple_of=self.pad_to_multiple_of,
            return_tensors=return_tensors,
        )

        # prepare decoder_input_ids
        if (
            labels is not None
            and self.model is not None
            and hasattr(self.model, "prepare_decoder_input_ids_from_labels")
        ):
            decoder_input_ids = self.model.prepare_decoder_input_ids_from_labels(labels=features["labels"])
            features["decoder_input_ids"] = decoder_input_ids

        return features


@dataclass
class DataCollatorForLanguageModeling(DataCollatorMixin):
    """
    Data collator used for language modeling. Inputs are dynamically padded to the maximum length of a batch if they
    are not all of the same length.

    Args:
        tokenizer ([`PreTrainedTokenizer`] or [`PreTrainedTokenizerFast`]):
            The tokenizer used for encoding the data.
        mlm (`bool`, *optional*, defaults to `True`):
            Whether or not to use masked language modeling. If set to `False`, the labels are the same as the inputs
            with the padding tokens ignored (by setting them to -100). Otherwise, the labels are -100 for non-masked
            tokens and the value to predict for the masked token.
        mlm_probability (`float`, *optional*, defaults to 0.15):
            The probability with which to (randomly) mask tokens in the input, when `mlm` is set to `True`.
        pad_to_multiple_of (`int`, *optional*):
            If set will pad the sequence to a multiple of the provided value.
        return_tensors (`str`):
            The type of Tensor to return. Allowable values are "np", "pt" and "tf".

    <Tip>

    For best performance, this data collator should be used with a dataset having items that are dictionaries or
    BatchEncoding, with the `"special_tokens_mask"` key, as returned by a [`PreTrainedTokenizer`] or a
    [`PreTrainedTokenizerFast`] with the argument `return_special_tokens_mask=True`.

15:import os
16:import shutil
17:import tempfile
18:import unittest
20:import numpy as np
22:from transformers import (
34:from transformers.testing_utils import require_tf, require_torch
45:class DataCollatorIntegrationTest(unittest.TestCase):
57:    def test_default_with_dict(self):
86:    def test_default_classification_and_regression(self):
97:    def test_default_with_no_labels(self):
109:    def test_data_collator_with_padding(self):
126:    def test_data_collator_for_token_classification(self):
164:    def test_data_collator_for_token_classification_works_with_pt_tensors(self):
264:    def test_data_collator_for_language_modeling(self):
273:    def test_data_collator_for_whole_word_mask(self):
288:    def test_plm(self):
314:    def test_nsp(self):
336:    def test_sop(self):
364:class TFDataCollatorIntegrationTest(unittest.TestCase):
377:    def test_default_with_dict(self):
406:    def test_numpy_dtype_preservation(self):
414:    def test_default_classification_and_regression(self):
425:    def test_default_with_no_labels(self):
437:    def test_data_collator_with_padding(self):
454:    def test_data_collator_for_token_classification(self):
551:    def test_data_collator_for_language_modeling(self):
560:    def test_data_collator_for_whole_word_mask(self):
575:    def test_plm(self):
601:    def test_nsp(self):
623:    def test_sop(self):
650:class NumpyDataCollatorIntegrationTest(unittest.TestCase):
662:    def test_default_with_dict(self):
691:    def test_default_classification_and_regression(self):
702:    def test_default_with_no_labels(self):
714:    def test_data_collator_with_padding(self):
731:    def test_data_collator_for_token_classification(self):
828:    def test_data_collator_for_language_modeling(self):
837:    def test_data_collator_for_whole_word_mask(self):
852:    def test_plm(self):
878:    def test_nsp(self):
900:    def test_sop(self):

~~~

#### 3. bash

~~~
cd /testbed; F=src/transformers/tokenization_utils_base.py; grep -n "def _get_padding_truncation_strategies\|def pad(\|LARGE_INTEGER" $F; awk '/def _get_padding_truncation_strategies/{p=1} p{print NR": "$0} /return padding_strategy, truncation_strategy/{exit}' $F; awk '/    def pad\(/{p=1} p{print NR": "$0} /def create_token_type_ids/{exit}' $F | sed -n '55,260p'
~~~

**Result 3**

~~~
exit code 0, 0.2s
117:VERY_LARGE_INTEGER = int(1e30)  # This is used to set the max input length for a model with infinite size input
118:LARGE_INTEGER = int(1e20)  # This is used when we need something big but slightly smaller than VERY_LARGE_INTEGER
1498:            default to VERY_LARGE_INTEGER (`int(1e30)`).
1575:        self.model_max_length = model_max_length if model_max_length is not None else VERY_LARGE_INTEGER
2647:    def _get_padding_truncation_strategies(
2737:                if self.model_max_length > LARGE_INTEGER:
2750:                if self.model_max_length > LARGE_INTEGER:
3185:    def pad(
2647:     def _get_padding_truncation_strategies(
2648:         self, padding=False, truncation=None, max_length=None, pad_to_multiple_of=None, verbose=True, **kwargs
2649:     ):
2650:         """
2651:         Find the correct padding/truncation strategy with backward compatibility for old arguments (truncation_strategy
2652:         and pad_to_max_length) and behaviors.
2653:         """
2654:         old_truncation_strategy = kwargs.pop("truncation_strategy", "do_not_truncate")
2655:         old_pad_to_max_length = kwargs.pop("pad_to_max_length", False)
2656:
2657:         # Backward compatibility for previous behavior, maybe we should deprecate it:
2658:         # If you only set max_length, it activates truncation for max_length
2659:         if max_length is not None and padding is False and truncation is None:
2660:             if verbose:
2661:                 if not self.deprecation_warnings.get("Truncation-not-explicitly-activated", False):
2662:                     logger.warning(
2663:                         "Truncation was not explicitly activated but `max_length` is provided a specific value, please"
2664:                         " use `truncation=True` to explicitly truncate examples to max length. Defaulting to"
2665:                         " 'longest_first' truncation strategy. If you encode pairs of sequences (GLUE-style) with the"
2666:                         " tokenizer you can select this strategy more precisely by providing a specific strategy to"
2667:                         " `truncation`."
2668:                     )
2669:                 self.deprecation_warnings["Truncation-not-explicitly-activated"] = True
2670:             truncation = "longest_first"
2671:
2672:         # Get padding strategy
2673:         if padding is False and old_pad_to_max_length:
2674:             if verbose:
2675:                 warnings.warn(
2676:                     "The `pad_to_max_length` argument is deprecated and will be removed in a future version, "
2677:                     "use `padding=True` or `padding='longest'` to pad to the longest sequence in the batch, or "
2678:                     "use `padding='max_length'` to pad to a max length. In this case, you can give a specific "
2679:                     "length with `max_length` (e.g. `max_length=45`) or leave max_length to None to pad to the "
2680:                     "maximal input size of the model (e.g. 512 for Bert).",
2681:                     FutureWarning,
2682:                 )
2683:             if max_length is None:
2684:                 padding_strategy = PaddingStrategy.LONGEST
2685:             else:
2686:                 padding_strategy = PaddingStrategy.MAX_LENGTH
2687:         elif padding is not False:
2688:             if padding is True:
2689:                 if verbose:
2690:                     if max_length is not None and (
2691:                         truncation is None or truncation is False or truncation == "do_not_truncate"
2692:                     ):
2693:                         warnings.warn(
2694:                             "`max_length` is ignored when `padding`=`True` and there is no truncation strategy. "
2695:                             "To pad to max length, use `padding='max_length'`."
2696:                         )
2697:                     if old_pad_to_max_length is not False:
2698:                         warnings.warn("Though `pad_to_max_length` = `True`, it is ignored because `padding`=`True`.")
2699:                 padding_strategy = PaddingStrategy.LONGEST  # Default to pad to the longest sequence in the batch
2700:             elif not isinstance(padding, PaddingStrategy):
2701:                 padding_strategy = PaddingStrategy(padding)
2702:             elif isinstance(padding, PaddingStrategy):
2703:                 padding_strategy = padding
2704:         else:
2705:             padding_strategy = PaddingStrategy.DO_NOT_PAD
2706:
2707:         # Get truncation strategy
2708:         if truncation is None and old_truncation_strategy != "do_not_truncate":
2709:             if verbose:
2710:                 warnings.warn(
2711:                     "The `truncation_strategy` argument is deprecated and will be removed in a future version, use"
2712:                     " `truncation=True` to truncate examples to a max length. You can give a specific length with"
2713:                     " `max_length` (e.g. `max_length=45`) or leave max_length to None to truncate to the maximal input"
2714:                     " size of the model (e.g. 512 for Bert).  If you have pairs of inputs, you can give a specific"
2715:                     " truncation strategy selected among `truncation='only_first'` (will only truncate the first"
2716:                     " sentence in the pairs) `truncation='only_second'` (will only truncate the second sentence in the"
2717:                     " pairs) or `truncation='longest_first'` (will iteratively remove tokens from the longest sentence"
2718:                     " in the pairs).",
2719:                     FutureWarning,
2720:                 )
2721:             truncation_strategy = TruncationStrategy(old_truncation_strategy)
2722:         elif truncation is not False and truncation is not None:
2723:             if truncation is True:
2724:                 truncation_strategy = (
2725:                     TruncationStrategy.LONGEST_FIRS
...[575 characters omitted]...
 == PaddingStrategy.MAX_LENGTH:
2737:                 if self.model_max_length > LARGE_INTEGER:
2738:                     if verbose:
2739:                         if not self.deprecation_warnings.get("Asking-to-pad-to-max_length", False):
2740:                             logger.warning(
2741:                                 "Asking to pad to max_length but no maximum length is provided and the model has no"
2742:                                 " predefined maximum length. Default to no padding."
2743:                             )
2744:                         self.deprecation_warnings["Asking-to-pad-to-max_length"] = True
2745:                     padding_strategy = PaddingStrategy.DO_NOT_PAD
2746:                 else:
2747:                     max_length = self.model_max_length
2748:
2749:             if truncation_strategy != TruncationStrategy.DO_NOT_TRUNCATE:
2750:                 if self.model_max_length > LARGE_INTEGER:
2751:                     if verbose:
2752:                         if not self.deprecation_warnings.get("Asking-to-truncate-to-max_length", False):
2753:                             logger.warning(
2754:                                 "Asking to truncate to max_length but no maximum length is provided and the model has"
2755:                                 " no predefined maximum length. Default to no truncation."
2756:                             )
2757:                         self.deprecation_warnings["Asking-to-truncate-to-max_length"] = True
2758:                     truncation_strategy = TruncationStrategy.DO_NOT_TRUNCATE
2759:                 else:
2760:                     max_length = self.model_max_length
2761:
2762:         # Test if we have a padding token
2763:         if padding_strategy != PaddingStrategy.DO_NOT_PAD and (self.pad_token is None or self.pad_token_id < 0):
2764:             raise ValueError(
2765:                 "Asking to pad but the tokenizer does not have a padding token. "
2766:                 "Please select a token to use as `pad_token` `(tokenizer.pad_token = tokenizer.eos_token e.g.)` "
2767:                 "or add a new pad token via `tokenizer.add_special_tokens({'pad_token': '[PAD]'})`."
2768:             )
2769:
2770:         # Check that we will truncate to a multiple of pad_to_multiple_of if both are provided
2771:         if (
2772:             truncation_strategy != TruncationStrategy.DO_NOT_TRUNCATE
2773:             and padding_strategy != PaddingStrategy.DO_NOT_PAD
2774:             and pad_to_multiple_of is not None
2775:             and max_length is not None
2776:             and (max_length % pad_to_multiple_of != 0)
2777:         ):
2778:             raise ValueError(
2779:                 "Truncation and padding are both activated but "
2780:                 f"truncation length ({max_length}) is not a multiple of pad_to_multiple_of ({pad_to_multiple_of})."
2781:             )
2782:
2783:         return padding_strategy, truncation_strategy, max_length, kwargs
3239:                 Maximum length of the returned list and optionally padding length (see above).
3240:             pad_to_multiple_of (`int`, *optional*):
3241:                 If set will pad the sequence to a multiple of the provided value.
3242:
3243:                 This is especially useful to enable the use of Tensor Cores on NVIDIA hardware with compute capability
3244:                 `>= 7.5` (Volta).
3245:             return_attention_mask (`bool`, *optional*):
3246:                 Whether to return the attention mask. If left to the default, will return the attention mask according
3247:                 to the specific tokenizer's default, defined by the `return_outputs` attribute.
3248:
3249:                 [What are attention masks?](../glossary#attention-mask)
3250:             return_tensors (`str` or [`~utils.TensorType`], *optional*):
3251:                 If set, will return tensors instead of list of python integers. Acceptable values are:
3252:
3253:                 - `'tf'`: Return TensorFlow `tf.constant` objects.
3254:                 - `'pt'`: Return PyTorch `torch.Tensor` objects.
3255:                 - `'np'`: Return Numpy `np.ndarray` objects.
3256:             verbose (`bool`, *optional*, defaults to `True`):
3257:                 Whether or not to print more information and warnings.
3258:         """
3259:         if self.__class__.__name__.endswith("Fast"):
3260:             if not self.deprecation_warnings.get("Asking-to-pad-a-fast-tokenizer", False):
3261:                 logger.warning_advice(
3262:                     f"You're using a {self.__class__.__name__} tokenizer. Please note that with a fast tokenizer,"
3263:                     " using the `__call__` method is faster than using a method to encode the text followed by a call"
3264:                     " to the `pad` method to get a padded encoding."
3265:                 )
3266:                 self.deprecation_warnings["Asking-to-pad-a-fast-tokenizer"] = True
3267:
3268:         # If we have a list of dicts, let's convert it in a dict of lists
3269:         # We do this to allow using this method as a collate_fn function in PyTorch Dataloader
3270:         if isinstance(encoded_inputs, (list, tuple)) and isinstance(encoded_inputs[0], Mapping):
3271:             encoded_inputs = {key: [example[key] for example in encoded_inputs] for key in encoded_inputs[0].keys()}
3272:
3273:         # The model's main input name, usually `input_ids`, has be passed for padding
3274:         if self.model_input_names[0] not in encoded_inputs:
3275:             raise ValueError(
3276:                 "You should supply an encoding or a list of encodings to this method "
3277:                 f"that includes {self.model_input_names[0]}, but you provided {list(encoded_inputs.keys())}"
3278:             )
3279:
3280:         required_input = encoded_inputs[self.model_input_names[0]]
3281:
3282:         if required_input is None or (isinstance(required_input, Sized) and len(required_input) == 0):
3283:             if return_attention_mask:
3284:                 encoded_inputs["attention_mask"] = []
3285:             return encoded_inputs
3286:
3287:         # If we have PyTorch/TF/NumPy tensors/arrays as inputs, we cast them as python objects
3288:         # and rebuild them afterwards if no return_tensors is specified
3289:         # Note that we lose the specific device the tensor may be on for PyTorch
3290:
3291:         first_element = required_input[0]
3292:         if isinstance(first_element, (list, tuple)):
3293:             # first_element might be an empty list/tuple in some edge cases so we grab the first non empty element.
3294:             for item in required_input:
3295:                 if len(item) != 0:
3296:                     first_element = item[0]
3297:                     break
3298:         # At this state, if `first_element` is still a list/tuple, it's an empty one so there is nothing to do.
3299:         if not isinstance(first_element, (int, list, tuple)):
3300:             if is_tf_tensor(first_element):
3301:                 return_tensors = "tf" if return_tensors is None else return_tensors
3302:             elif is_torch_tensor(first_element):
3303:                 return_tensors = "pt" if return_tensors is None else return_tensors
3304:             elif isinstance(first_element, np.ndarray):
3305:                 return_tensors = "np" if return_tensors is None else return_tensors
3306:             else:
3307:                 raise ValueError(
3308:                     f"type of {first_element} unknown: {type(first_element)}. "
3309:                     "Should be one of a python, numpy, pytorch or tensorflow object."
3310:                 )
3311:
3312:             for key, value in encoded_inputs.items():
3313:                 encoded_inputs[key] = to_py_obj(value)
3314:
3315:         # Convert padding_strategy in PaddingStrategy
3316:         padding_strategy, _, max_length, _ = self._get_padding_truncation_strategies(
3317:             padding=padding, max_length=max_length, verbose=verbose
3318:         )
3319:
3320:         required_input = encoded_inputs[self.model_input_names[0]]
3321:         if required_input and not isinstance(required_input[0], (list, tuple)):
3322:             encoded_inputs = self._pad(
3323:                 encoded_inputs,
3324:                 max_length=max_length,
3325:                 padding_strategy=padding_strategy,
3326:                 pad_to_multiple_of=pad_to_multiple_of,
3327:                 return_attention_mask=return_attention_mask,
3328:             )
3329:             return BatchEncoding(encoded_inputs, tensor_type=return_tensors)
3330:
3331:         batch_size = len(required_input)
3332:         assert all(
3333:             len(v) == batch_size for v in encoded_inputs.values()
3334:         ), "Some items in the output dictionary have a different batch size than others."
3335:
3336:         if padding_strategy == PaddingStrategy.LONGEST:
3337:             max_length = max(len(inputs) for inputs in required_input)
3338:             padding_strategy = PaddingStrategy.MAX_LENGTH
3339:
3340:         batch_outputs = {}
3341:         for i in range(batch_size):
3342:             inputs = {k: v[i] for k, v in encoded_inputs.items()}
3343:             outputs = self._pad(
3344:                 inputs,
3345:                 max_length=max_length,
3346:                 padding_strategy=padding_strategy,
3347:                 pad_to_multiple_of=pad_to_multiple_of,
3348:                 return_attention_mask=return_attention_mask,
3349:             )
3350:
3351:             for key, value in outputs.items():
3352:                 if key not in batch_outputs:
3353:                     batch_outputs[key] = []
3354:                 batch_outputs[key].append(value)
3355:
3356:         return BatchEncoding(batch_outputs, tensor_type=return_tensors)
3357:
3358:     def create_token_type_ids_from_sequences(

~~~

#### 4. bash

~~~
cd /testbed; sed -n 15,265p tests/trainer/test_data_collator.py; sed -n 362,376p tests/trainer/test_data_collator.py; sed -n 440,480p tests/trainer/test_data_collator.py; sed -n 648,662p tests/trainer/test_data_collator.py; sed -n 728,750p tests/trainer/test_data_collator.py; sed -n 15,72p src/transformers/data/data_collator.py; grep -rn "DataCollatorForSeq2Seq(" --include=*.py --include=*.md examples docs/source/en -A8 | grep -n "padding\|max_len"; python -c "import tensorflow"
~~~

**Result 4**

~~~
exit code 1, 0.3s
import os
import shutil
import tempfile
import unittest

import numpy as np

from transformers import (
    BertTokenizer,
    DataCollatorForLanguageModeling,
    DataCollatorForPermutationLanguageModeling,
    DataCollatorForTokenClassification,
    DataCollatorForWholeWordMask,
    DataCollatorWithPadding,
    default_data_collator,
    is_tf_available,
    is_torch_available,
    set_seed,
)
from transformers.testing_utils import require_tf, require_torch


if is_torch_available():
    import torch

if is_tf_available():
    import tensorflow as tf


@require_torch
class DataCollatorIntegrationTest(unittest.TestCase):
    def setUp(self):
        self.tmpdirname = tempfile.mkdtemp()

        vocab_tokens = ["[UNK]", "[CLS]", "[SEP]", "[PAD]", "[MASK]"]
        self.vocab_file = os.path.join(self.tmpdirname, "vocab.txt")
        with open(self.vocab_file, "w", encoding="utf-8") as vocab_writer:
            vocab_writer.write("".join([x + "\n" for x in vocab_tokens]))

    def tearDown(self):
        shutil.rmtree(self.tmpdirname)

    def test_default_with_dict(self):
        features = [{"label": i, "inputs": [0, 1, 2, 3, 4, 5]} for i in range(8)]
        batch = default_data_collator(features)
        self.assertTrue(batch["labels"].equal(torch.tensor(list(range(8)))))
        self.assertEqual(batch["labels"].dtype, torch.long)
        self.assertEqual(batch["inputs"].shape, torch.Size([8, 6]))

        # With label_ids
        features = [{"label_ids": [0, 1, 2], "inputs": [0, 1, 2, 3, 4, 5]} for i in range(8)]
        batch = default_data_collator(features)
        self.assertTrue(batch["labels"].equal(torch.tensor([[0, 1, 2]] * 8)))
        self.assertEqual(batch["labels"].dtype, torch.long)
        self.assertEqual(batch["inputs"].shape, torch.Size([8, 6]))

        # Features can already be tensors
        features = [{"label": i, "inputs": np.random.randint(0, 10, [10])} for i in range(8)]
        batch = default_data_collator(features)
        self.assertTrue(batch["labels"].equal(torch.tensor(list(range(8)))))
        self.assertEqual(batch["labels"].dtype, torch.long)
        self.assertEqual(batch["inputs"].shape, torch.Size([8, 10]))

        # Labels can already be tensors
        features = [{"label": torch.tensor(i), "inputs": np.random.randint(0, 10, [10])} for i in range(8)]
        batch = default_data_collator(features)
        self.assertEqual(batch["labels"].dtype, torch.long)
        self.assertTrue(batch["labels"].equal(torch.tensor(list(range(8)))))
        self.assertEqual(batch["labels"].dtype, torch.long)
        self.assertEqual(batch["inputs"].shape, torch.Size([8, 10]))

    def test_default_classification_and_regression(self):
        data_collator = default_data_collator

        features = [{"input_ids": [0, 1, 2, 3, 4], "label": i} for i in range(4)]
        batch = data_collator(features)
        self.assertEqual(batch["labels"].dtype, torch.long)

        features = [{"input_ids": [0, 1, 2, 3, 4], "label": float(i)} for i in range(4)]
        batch = data_collator(features)
        self.assertEqual(batch["labels"].dtype, torch.float)

    def test_default_with_no_labels(self):
        features = [{"label": None, "inputs": [0, 1, 2, 3, 4, 5]} for i in range(8)]
        batch = default_data_collator(features)
        self.assertTrue("labels" not in batch)
        self.assertEqual(batch["inputs"].shape, torch.Size([8, 6]))

        # With label_ids
        features = [{"label_ids": None, "inputs": [0, 1, 2, 3, 4, 5]} for i in range(8)]
        batch = default_data_collator(features)
        self.assertTrue("labels" not in batch)
        self.assertEqual(batch["inputs"].shape, torch.Size([8, 6]))

    def test_data_collator_with_padding(self):
        tokenizer = BertTokenizer(self.vocab_file)
        features = [{"input_ids": [0, 1, 2]}, {"input_ids": [0, 1, 2, 3, 4, 5]}]

        data_collator = DataCollatorWithPadding(tokenizer)
        batch = data_collator(features)
        self.assertEqual(batch["input_ids"].shape, torch.Size([2, 6]))
        self.assertEqual(batch["input_ids"][0].tolist(), [0, 1, 2] + [tokenizer.pad_token_id] * 3)

        data_collator = DataCollatorWithPadding(tokenizer, padding="max_length", max_length=10)
        batch = data_collator(features)
        self.assertEqual(batch["input_ids"].shape, torch.Size([2, 10]))

        data_collator = DataCollatorWithPadding(tokenizer, pad_to_multiple_of=8)
        batch = data_collator(features)
        self.assertEqual(batch["input_ids"].shape, torch.Size([2, 8]))

    def test_data_collator_for_token_classification(self):
        tokenizer = BertTokenizer(self.vocab_file)
        features = [
            {"input_ids": [0, 1, 2], "labels": [0, 1, 2]},
            {"input_ids": [0, 1, 2, 3, 4, 5], "labels": [0, 1, 2, 3, 4, 5]},
        ]

        data_collator = DataCollatorForTokenClassification(tokenizer)
        batch = data_collator(features)
        self.assertEqual(batch["input_ids"].shape, torch.Size([2, 6]))
        self.assertEqual(batch["input_ids"][0].tolist(), [0, 1, 2] + [tokenizer.pad_token_id] * 3)
        self.assertEqual(batch["labels"].shape, torch.Size([2, 6]))
        self.assertEqual(batch["labels"][0].tolist(), [0, 1, 2] + [-100] * 3)

        data_collator = DataCollatorForTokenClassification(tokenizer, padding="max_length", max_length=10)
        batch = data_collator(features)
        self.assertEqual(batch["input_ids"].shape, torch.Size([2, 10]))
        self.assertEqual(batch["labels"].shape, torch.Size([2, 10]))

        data_collator = DataCollatorForTokenClassification(tokenizer, pad_to_multiple_of=8)
        batch = data_collator(features)
        self.assertEqual(batch["input_ids"].shape, torch.Size([2, 8]))
        self.assertEqual(batch["labels"].shape, torch.Size([2, 8]))

        data_collator = DataCollatorForTokenClassification(tokenizer, label_pad_token_id=-1)
        batch = data_collator(features)
        self.assertEqual(batch["input_ids"].shap
...[2400 characters omitted]...
ls")

        batch = data_collator(features)
        self.assertEqual(batch["input_ids"].shape, torch.Size([2, 6]))
        self.assertEqual(batch["input_ids"][0].tolist(), [0, 1, 2] + [tokenizer.pad_token_id] * 3)

    def _test_no_pad_and_pad(self, no_pad_features, pad_features):
        tokenizer = BertTokenizer(self.vocab_file)
        data_collator = DataCollatorForLanguageModeling(tokenizer, mlm=False)
        batch = data_collator(no_pad_features)
        self.assertEqual(batch["input_ids"].shape, torch.Size((2, 10)))
        self.assertEqual(batch["labels"].shape, torch.Size((2, 10)))

        batch = data_collator(pad_features)
        self.assertEqual(batch["input_ids"].shape, torch.Size((2, 10)))
        self.assertEqual(batch["labels"].shape, torch.Size((2, 10)))

        data_collator = DataCollatorForLanguageModeling(tokenizer, mlm=False, pad_to_multiple_of=8)
        batch = data_collator(no_pad_features)
        self.assertEqual(batch["input_ids"].shape, torch.Size((2, 16)))
        self.assertEqual(batch["labels"].shape, torch.Size((2, 16)))

        batch = data_collator(pad_features)
        self.assertEqual(batch["input_ids"].shape, torch.Size((2, 16)))
        self.assertEqual(batch["labels"].shape, torch.Size((2, 16)))

        tokenizer._pad_token = None
        data_collator = DataCollatorForLanguageModeling(tokenizer, mlm=False)
        with self.assertRaises(ValueError):
            # Expect error due to padding token missing
            data_collator(pad_features)

        set_seed(42)  # For reproducibility
        tokenizer = BertTokenizer(self.vocab_file)
        data_collator = DataCollatorForLanguageModeling(tokenizer)
        batch = data_collator(no_pad_features)
        self.assertEqual(batch["input_ids"].shape, torch.Size((2, 10)))
        self.assertEqual(batch["labels"].shape, torch.Size((2, 10)))

        masked_tokens = batch["input_ids"] == tokenizer.mask_token_id
        self.assertTrue(torch.any(masked_tokens))
        self.assertTrue(all(x == -100 for x in batch["labels"][~masked_tokens].tolist()))

        batch = data_collator(pad_features)
        self.assertEqual(batch["input_ids"].shape, torch.Size((2, 10)))
        self.assertEqual(batch["labels"].shape, torch.Size((2, 10)))

        masked_tokens = batch["input_ids"] == tokenizer.mask_token_id
        self.assertTrue(torch.any(masked_tokens))
        self.assertTrue(all(x == -100 for x in batch["labels"][~masked_tokens].tolist()))

        data_collator = DataCollatorForLanguageModeling(tokenizer, pad_to_multiple_of=8)
        batch = data_collator(no_pad_features)
        self.assertEqual(batch["input_ids"].shape, torch.Size((2, 16)))
        self.assertEqual(batch["labels"].shape, torch.Size((2, 16)))

        masked_tokens = batch["input_ids"] == tokenizer.mask_token_id
        self.assertTrue(torch.any(masked_tokens))
        self.assertTrue(all(x == -100 for x in batch["labels"][~masked_tokens].tolist()))

        batch = data_collator(pad_features)
        self.assertEqual(batch["input_ids"].shape, torch.Size((2, 16)))
        self.assertEqual(batch["labels"].shape, torch.Size((2, 16)))

        masked_tokens = batch["input_ids"] == tokenizer.mask_token_id
        self.assertTrue(torch.any(masked_tokens))
        self.assertTrue(all(x == -100 for x in batch["labels"][~masked_tokens].tolist()))

    def test_data_collator_for_language_modeling(self):
        no_pad_features = [{"input_ids": list(range(10))}, {"input_ids": list(range(10))}]

@require_tf
class TFDataCollatorIntegrationTest(unittest.TestCase):
    def setUp(self):
        super().setUp()
        self.tmpdirname = tempfile.mkdtemp()

        vocab_tokens = ["[UNK]", "[CLS]", "[SEP]", "[PAD]", "[MASK]"]
        self.vocab_file = os.path.join(self.tmpdirname, "vocab.txt")
        with open(self.vocab_file, "w", encoding="utf-8") as vocab_writer:
            vocab_writer.write("".join([x + "\n" for x in vocab_tokens]))

    def tearDown(self):
        shutil.rmtree(self.tmpdirname)


        data_collator = DataCollatorWithPadding(tokenizer, return_tensors="tf")
        batch = data_collator(features)
        self.assertEqual(batch["input_ids"].shape.as_list(), [2, 6])
        self.assertEqual(batch["input_ids"][0].numpy().tolist(), [0, 1, 2] + [tokenizer.pad_token_id] * 3)

        data_collator = DataCollatorWithPadding(tokenizer, padding="max_length", max_length=10, return_tensors="tf")
        batch = data_collator(features)
        self.assertEqual(batch["input_ids"].shape.as_list(), [2, 10])

        data_collator = DataCollatorWithPadding(tokenizer, pad_to_multiple_of=8, return_tensors="tf")
        batch = data_collator(features)
        self.assertEqual(batch["input_ids"].shape, [2, 8])

    def test_data_collator_for_token_classification(self):
        tokenizer = BertTokenizer(self.vocab_file)
        features = [
            {"input_ids": [0, 1, 2], "labels": [0, 1, 2]},
            {"input_ids": [0, 1, 2, 3, 4, 5], "labels": [0, 1, 2, 3, 4, 5]},
        ]

        data_collator = DataCollatorForTokenClassification(tokenizer, return_tensors="tf")
        batch = data_collator(features)
        self.assertEqual(batch["input_ids"].shape.as_list(), [2, 6])
        self.assertEqual(batch["input_ids"][0].numpy().tolist(), [0, 1, 2] + [tokenizer.pad_token_id] * 3)
        self.assertEqual(batch["labels"].shape.as_list(), [2, 6])
        self.assertEqual(batch["labels"][0].numpy().tolist(), [0, 1, 2] + [-100] * 3)

        data_collator = DataCollatorForTokenClassification(
            tokenizer, padding="max_length", max_length=10, return_tensors="tf"
        )
        batch = data_collator(features)
        self.assertEqual(batch["input_ids"].shape.as_list(), [2, 10])
        self.assertEqual(batch["labels"].shape.as_list(), [2, 10])

        data_collator = DataCollatorForTokenClassification(tokenizer, pad_to_multiple_of=8, return_tensors="tf")
        batch = data_collator(features)
        self.assertEqual(batch["input_ids"].shape.as_list(), [2, 8])
        self.assertEqual(batch["labels"].shape.as_list(), [2, 8])

        data_collator = DataCollatorForTokenClassification(tokenizer, label_pad_token_id=-1, return_tensors="tf")


class NumpyDataCollatorIntegrationTest(unittest.TestCase):
    def setUp(self):
        self.tmpdirname = tempfile.mkdtemp()

        vocab_tokens = ["[UNK]", "[CLS]", "[SEP]", "[PAD]", "[MASK]"]
        self.vocab_file = os.path.join(self.tmpdirname, "vocab.txt")
        with open(self.vocab_file, "w", encoding="utf-8") as vocab_writer:
            vocab_writer.write("".join([x + "\n" for x in vocab_tokens]))

    def tearDown(self):
        shutil.rmtree(self.tmpdirname)

    def test_default_with_dict(self):
        batch = data_collator(features)
        self.assertEqual(batch["input_ids"].shape, (2, 8))

    def test_data_collator_for_token_classification(self):
        tokenizer = BertTokenizer(self.vocab_file)
        features = [
            {"input_ids": [0, 1, 2], "labels": [0, 1, 2]},
            {"input_ids": [0, 1, 2, 3, 4, 5], "labels": [0, 1, 2, 3, 4, 5]},
        ]

        data_collator = DataCollatorForTokenClassification(tokenizer, return_tensors="np")
        batch = data_collator(features)
        self.assertEqual(batch["input_ids"].shape, (2, 6))
        self.assertEqual(batch["input_ids"][0].tolist(), [0, 1, 2] + [tokenizer.pad_token_id] * 3)
        self.assertEqual(batch["labels"].shape, (2, 6))
        self.assertEqual(batch["labels"][0].tolist(), [0, 1, 2] + [-100] * 3)

        data_collator = DataCollatorForTokenClassification(
            tokenizer, padding="max_length", max_length=10, return_tensors="np"
        )
        batch = data_collator(features)
        self.assertEqual(batch["input_ids"].shape, (2, 10))
        self.assertEqual(batch["labels"].shape, (2, 10))
import random
import warnings
from collections.abc import Mapping
from dataclasses import dataclass
from random import randint
from typing import Any, Callable, Dict, List, NewType, Optional, Tuple, Union

import numpy as np

from ..models.bert import BertTokenizer, BertTokenizerFast
from ..tokenization_utils_base import PreTrainedTokenizerBase
from ..utils import PaddingStrategy


InputDataClass = NewType("InputDataClass", Any)

"""
A DataCollator is a function that takes a list of samples from a Dataset and collate them into a batch, as a dictionary
of PyTorch/TensorFlow tensors or NumPy arrays.
"""
DataCollator = NewType("DataCollator", Callable[[List[InputDataClass]], Dict[str, Any]])


class DataCollatorMixin:
    def __call__(self, features, return_tensors=None):
        if return_tensors is None:
            return_tensors = self.return_tensors
        if return_tensors == "tf":
            return self.tf_call(features)
        elif return_tensors == "pt":
            return self.torch_call(features)
        elif return_tensors == "np":
            return self.numpy_call(features)
        else:
            raise ValueError(f"Framework '{return_tensors}' not recognized!")


def pad_without_fast_tokenizer_warning(tokenizer, *pad_args, **pad_kwargs):
    """
    Pads without triggering the warning about how using the pad function is sub-optimal when using a fast tokenizer.
    """

    # To avoid errors when using Feature extractors
    if not hasattr(tokenizer, "deprecation_warnings"):
        return tokenizer.pad(*pad_args, **pad_kwargs)

    # Save the state of the warning, then disable it
    warning_state = tokenizer.deprecation_warnings.get("Asking-to-pad-a-fast-tokenizer", False)
    tokenizer.deprecation_warnings["Asking-to-pad-a-fast-tokenizer"] = True

    try:
        padded = tokenizer.pad(*pad_args, **pad_kwargs)
    finally:
        # Restore the state of the warning.
        tokenizer.deprecation_warnings["Asking-to-pad-a-fast-tokenizer"] = warning_state

    return padded

Traceback (most recent call last):
  File "<string>", line 1, in <module>
ModuleNotFoundError: No module named 'tensorflow'

~~~

**Assistant**

~~~
Starting with the tests: the issue's example, each padding strategy, and the numpy and TF variants.
~~~

#### 5. edit

~~~
{
 "path": "tests/trainer/test_data_collator.py",
 "old": "    DataCollatorForPermutationLanguageModeling,\n    DataCollatorForTokenClassification,",
 "new": "    DataCollatorForPermutationLanguageModeling,\n    DataCollatorForSeq2Seq,\n    DataCollatorForTokenClassification,"
}
~~~

**Result 5**

~~~
Edited tests/trainer/test_data_collator.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "tests/trainer/test_data_collator.py",
 "old": "from transformers.testing_utils import require_tf, require_torch\n\n",
 "new": "from transformers.testing_utils import require_tf, require_torch\nfrom transformers.utils import PaddingStrategy\n\n"
}
~~~

**Result 6**

~~~
Edited tests/trainer/test_data_collator.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "tests/trainer/test_data_collator.py",
 "old": "@require_tf\nclass TFDataCollatorIntegrationTest(unittest.TestCase):",
 "new": "class DataCollatorForSeq2SeqTesterMixin:\n    \"\"\"Checks shared by all the frameworks, `return_tensors` is set by the framework specific test classes.\"\"\"\n\n    return_tensors = None\n\n    def setUp(self):\n        self.tmpdirname = tempfile.mkdtemp()\n\n        vocab_tokens = [\"[UNK]\", \"[CLS]\", \"[SEP]\", \"[PAD]\", \"[MASK]\"]\n        self.vocab_file = os.path.join(self.tmpdirname, \"vocab.txt\")\n        with open(self.vocab_file, \"w\", encoding=\"utf-8\") as vocab_writer:\n            vocab_writer.write(\"\".join([x + \"\\n\" for x in vocab_tokens]))\n\n    def tearDown(self):\n        shutil.rmtree(self.tmpdirname)\n\n    def _features(self, convert=list):\n        return [\n            {\"input_ids\": convert(range(3)), \"labels\": convert(range(3))},\n            {\"input_ids\": convert(range(6)), \"labels\": convert(range(6))},\n        ]\n\n    def _collate(self, features, tokenizer=None, **kwargs):\n        tokenizer = tokenizer if tokenizer is not None else BertTokenizer(self.vocab_file)\n        batch = DataCollatorForSeq2Seq(tokenizer, return_tensors=self.return_tensors, **kwargs)(features)\n        return {k: np.asarray(v) for k, v in batch.items()}\n\n    def _check_all_strategies(self, convert):\n        # The same features are used all along: collating must not modify them\n        features = self._features(convert)\n        for kwargs, length in [\n            ({}, 6),\n            ({\"padding\": True}, 6),\n            ({\"padding\": \"longest\"}, 6),\n            ({\"padding\": PaddingStrategy.LONGEST}, 6),\n            ({\"padding\": PaddingStrategy.LONGEST, \"max_length\": 10}, 6),\n            ({\"pad_to_multiple_of\": 8}, 8),\n            ({\"padding\": \"max_length\", \"max_length\": 10}, 10),\n            ({\"padding\": PaddingStrategy.MAX_LENGTH, \"max_length\": 10}, 10),\n            ({\"padding\": PaddingStrategy.MAX_LENGTH, \"max_length\": 10, \"pad_to_multiple_of\": 8}, 16),\n            ({\"padding\": PaddingStrategy.MAX_LENGTH, \"max_length\": 7}, 7),\n        ]:\n            with self.subTest(**kwargs):\n                batch = self._collate(features, **kwargs)\n                self.assertEqual(batch[\"input_ids\"].shape, (2, length))\n                self.assertEqual(batch[\"input_ids\"][0].tolist(), [0, 1, 2] + [3] * (length - 3))\n                self.assertEqual(batch[\"labels\"].shape, (2, length))\n                self.assertEqual(batch[\"labels\"][0].tolist(), [0, 1, 2] + [-100] * (length - 3))\n                self.assertEqual(batch[\"labels\"][1].tolist(), list(range(6)) + [-100] * (length - 6))\n\n        self.assertEqual([len(feature[\"labels\"]) for feature in features], [3, 6])\n\n    def test_lists(self):\n        self._check_all_strategies(list)\n\n    def test_arrays(self):\n        self._check_all_strategies(lambda x: np.array(list(x)))\n\n    def test_issue_example(self):\n        ids = [151644, 8948, 198, 2610, 525]\n        features = [{\"input_ids\": ids[:n], \"attention_mask\": [1] * n, \"labels\": [-100] * n} for n in (3, 4, 5)]\n        batch = self._collate(features, padding=PaddingStrategy.MAX_LENGTH, max_length=10)\n        self.assertEqual(batch[\"input_ids\"].shape, (3, 10))\n        self.assertEqual(batch[\"labels\"].shape, (3, 10))\n\n    def test_max_length_defaults_to_model_max_length(self):\n        tokenizer = BertTokenizer(self.vocab_file, model_max_length=12)\n        batch = self._collate(self._features(), tokenizer=tokenizer, padding=\"max_length\")\n        self.assertEqual(batch[\"input_ids\"].shape, (2, 12))\n        self.assertEqual(batch[\"labels\"].shape, (2, 12))\n\n    def test_labels_longer_than_max_length(self):\n        # Neither the inputs nor the labels are truncated by the collator\n        features = [{\"input_ids\": [0, 1], \"labels\": [0, 1, 2]}, {\"input_ids\": [0], \"labels\": list(range(6))}]\n        batch = self._collate(features, padding=\"max_length\", max_length=4)\n        self.assertEqual(batch[\"input_ids\"].shape, (2, 4))\n        self.assertEqual(batch[\"labels\"].shape, (2, 6))\n\n    def test_do_not_pad(self):\n        for padding in [False, \"do_not_pad\", PaddingStrategy.DO_NOT_PAD]:\n            for convert in [list, lambda x: np.array(list(x))]:\n                features = self._features(convert)\n                with self.assertRaises(ValueError):\n                    # Expect error due to unequal lengths\n                    self._collate(features, padding=padding)\n\n                batch = self._collate([features[0], features[0]], padding=padding, pad_to_multiple_of=8)\n                self.assertEqual(batch[\"input_ids\"].tolist(), [[0, 1, 2]] * 2)\n                self.assertEqual(batch[\"labels\"].tolist(), [[0, 1, 2]] * 2)\n\n        # Without tensors, sequences of different lengths can be returned\n        data_collator = DataCollatorForSeq2Seq(BertTokenizer(self.vocab_file), padding=False, return_tensors=None)\n        batch = data_collator(self._features())\n        self.assertEqual(batch[\"labels\"], [list(range(3)), list(range(6))])\n\n    def test_left_padding(self):\n        tokenizer = BertTokenizer(self.vocab_file, padding_side=\"left\")\n        for convert in [list, lambda x: np.array(list(x))]:\n            batch = self._collate(self._features(convert), tokenizer=tokenizer, padding=\"max_length\", max_length=8)\n            self.assertEqual(batch[\"input_ids\"][0].tolist(), [3] * 5 + [0, 1, 2])\n            self.assertEqual(batch[\"labels\"][0].tolist(), [-100] * 5 + [0, 1, 2])\n\n    def test_label_pad_token_id(self):\n        batch = self._collate(self._features(), padding=\"max_length\", max_length=8, label_pad_token_id=-1)\n        self.assertEqual(batch[\"labels\"][0].tolist(), [0, 1, 2] + [-1] * 5)\n\n    def test_no_labels(self):\n        features = [{\"input_ids\": [0, 1, 2]}, {\"input_ids\": [0, 1, 2, 3, 4, 5]}]\n        batch = self._collate(features, padding=\"max_length\", max_length=8)\n        self.assertEqual(batch[\"input_ids\"].shape, (2, 8))\n        self.assertNotIn(\"labels\", batch)\n\n    def test_decoder_input_ids(self):\n        class Model:\n            def prepare_decoder_input_ids_from_labels(self, labels):\n                return labels\n\n        batch = self._collate(self._features(), model=Model(), padding=\"max_length\", max_length=8)\n        self.assertEqual(batch[\"decoder_input_ids\"].shape, (2, 8))\n\n\n@require_torch\nclass DataCollatorForSeq2SeqTest(DataCollatorForSeq2SeqTesterMixin, unittest.TestCase):\n    return_tensors = \"pt\"\n\n    def test_tensors(self):\n        self._check_all_strategies(lambda x: torch.tensor(list(x)))\n\n\n@require_tf\nclass TFDataCollatorForSeq2SeqTest(DataCollatorForSeq2SeqTesterMixin, unittest.TestCase):\n    return_tensors = \"tf\"\n\n\nclass NumpyDataCollatorForSeq2SeqTest(DataCollatorForSeq2SeqTesterMixin, unittest.TestCase):\n    return_tensors = \"np\"\n\n\n@require_tf\nclass TFDataCollatorIntegrationTest(unittest.TestCase):"
}
~~~

**Result 7**

~~~
Edited tests/trainer/test_data_collator.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
cd /testbed; python -m pytest tests/trainer/test_data_collator.py -q -k Seq2Seq 2>&1 | tail -40
~~~

**Result 8**

~~~
exit code 0, 3.2s
E       - (2, 6)
E       ?     ^
E
E       + (2, 12)
E       ?     ^^

tests/trainer/test_data_collator.py:434: AssertionError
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
FAILED tests/trainer/test_data_collator.py::DataCollatorForSeq2SeqTest::test_arrays
FAILED tests/trainer/test_data_collator.py::DataCollatorForSeq2SeqTest::test_decoder_input_ids
FAILED tests/trainer/test_data_collator.py::DataCollatorForSeq2SeqTest::test_do_not_pad
FAILED tests/trainer/test_data_collator.py::DataCollatorForSeq2SeqTest::test_issue_example
FAILED tests/trainer/test_data_collator.py::DataCollatorForSeq2SeqTest::test_label_pad_token_id
FAILED tests/trainer/test_data_collator.py::DataCollatorForSeq2SeqTest::test_left_padding
FAILED tests/trainer/test_data_collator.py::DataCollatorForSeq2SeqTest::test_lists
FAILED tests/trainer/test_data_collator.py::DataCollatorForSeq2SeqTest::test_max_length_defaults_to_model_max_length
FAILED tests/trainer/test_data_collator.py::DataCollatorForSeq2SeqTest::test_tensors
FAILED tests/trainer/test_data_collator.py::NumpyDataCollatorForSeq2SeqTest::test_arrays
FAILED tests/trainer/test_data_collator.py::NumpyDataCollatorForSeq2SeqTest::test_decoder_input_ids
FAILED tests/trainer/test_data_collator.py::NumpyDataCollatorForSeq2SeqTest::test_do_not_pad
FAILED tests/trainer/test_data_collator.py::NumpyDataCollatorForSeq2SeqTest::test_issue_example
FAILED tests/trainer/test_data_collator.py::NumpyDataCollatorForSeq2SeqTest::test_label_pad_token_id
FAILED tests/trainer/test_data_collator.py::NumpyDataCollatorForSeq2SeqTest::test_left_padding
FAILED tests/trainer/test_data_collator.py::NumpyDataCollatorForSeq2SeqTest::test_lists
FAILED tests/trainer/test_data_collator.py::NumpyDataCollatorForSeq2SeqTest::test_max_length_defaults_to_model_max_length
17 failed, 4 passed, 10 skipped, 32 deselected, 3 warnings in 0.53s
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute

~~~

**Assistant**

~~~
The failures are for the issue's reason. Now the fix.
~~~

#### 9. edit

~~~
{
 "path": "src/transformers/data/data_collator.py",
 "old": "        # same length to return tensors.\n        if labels is not None:\n            max_label_length = max(len(l) for l in labels)\n            if self.pad_to_multiple_of is not None:\n                max_label_length = (\n                    (max_label_length + self.pad_to_multiple_of - 1)\n                    // self.pad_to_multiple_of\n                    * self.pad_to_multiple_of\n                )\n\n            padding_side = self.tokenizer.padding_side\n            for feature in features:\n                remainder = [self.label_pad_token_id] * (max_label_length - len(feature[\"labels\"]))\n                if isinstance(feature[\"labels\"], list):\n                    feature[\"labels\"] = (\n                        feature[\"labels\"] + remainder if padding_side == \"right\" else remainder + feature[\"labels\"]\n                    )\n                elif padding_side == \"right\":\n                    feature[\"labels\"] = np.concatenate([feature[\"labels\"], remainder]).astype(np.int64)\n                else:\n                    feature[\"labels\"] = np.concatenate([remainder, feature[\"labels\"]]).astype(np.int64)\n",
 "new": "        # same length to return tensors. The labels follow the same padding strategy as the inputs.\n        if labels is not None:\n            if self.padding is False or self.padding == PaddingStrategy.DO_NOT_PAD:\n                max_label_length = 0\n            else:\n                max_label_length = max(len(l) for l in labels)\n                if self.padding == PaddingStrategy.MAX_LENGTH:\n                    max_length = self.max_length\n                    if max_length is None:\n                        # Same default as `tokenizer.pad`, which ignores the placeholder used for \"no maximum length\"\n                        model_max_length = getattr(self.tokenizer, \"model_max_length\", None)\n                        if model_max_length is not None and model_max_length <= LARGE_INTEGER:\n                            max_length = model_max_length\n                    if max_length is not None:\n                        max_label_length = max(max_label_length, max_length)\n                if self.pad_to_multiple_of is not None:\n                    max_label_length = (\n                        (max_label_length + self.pad_to_multiple_of - 1)\n                        // self.pad_to_multiple_of\n                        * self.pad_to_multiple_of\n                    )\n\n            padding_side = self.tokenizer.padding_side\n            padded_labels = []\n            for label in labels:\n                remainder = [self.label_pad_token_id] * (max_label_length - len(label))\n                if isinstance(label, list):\n                    padded_labels.append(label + remainder if padding_side == \"right\" else remainder + label)\n                elif padding_side == \"right\":\n                    padded_labels.append(np.concatenate([label, remainder]).astype(np.int64))\n                else:\n                    padded_labels.append(np.concatenate([remainder, label]).astype(np.int64))\n\n            # Create new features instead of modifying the ones we were given\n            features = [{**feature, \"labels\": label} for feature, label in zip(features, padded_labels)]\n"
}
~~~

**Result 9**

~~~
Edited src/transformers/data/data_collator.py (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "src/transformers/data/data_collator.py",
 "old": "from ..tokenization_utils_base import PreTrainedTokenizerBase",
 "new": "from ..tokenization_utils_base import LARGE_INTEGER, PreTrainedTokenizerBase"
}
~~~

**Result 10**

~~~
Edited src/transformers/data/data_collator.py (1 replacement(s)).
~~~

#### 11. bash

~~~
cd /testbed; python -m pytest tests/trainer/test_data_collator.py tests/trainer/test_trainer_seq2seq.py -q 2>&1 | grep -v Warn | tail -30; ruff check src/transformers/data tests/trainer/test_data_collator.py; ruff format --check src/transformers/data tests/trainer/test_data_collator.py; git status --short
~~~

**Result 11**

~~~
exit code 0, 4.4s
                or not _raise_exceptions_for_connection_errors
            ):
                return resolved_file
>           raise EnvironmentError(
                f"We couldn't connect to '{HUGGINGFACE_CO_RESOLVE_ENDPOINT}' to load this file, couldn't find it in the"
                f" cached files and it looks like {path_or_repo_id} is not the path to a directory containing a file named"
                f" {full_filename}.\nCheckout your internet connection or see how to run the library in offline mode at"
                " 'https://huggingface.co/docs/transformers/installation#offline-mode'."
            ) from e
E           OSError: We couldn't connect to 'https://huggingface.co' to load this file, couldn't find it in the cached files and it looks like google-t5/t5-small is not the path to a directory containing a file named config.json.
E           Checkout your internet connection or see how to run the library in offline mode at 'https://huggingface.co/docs/transformers/installation#offline-mode'.

src/transformers/utils/hub.py:441: OSError
=============================== warnings summary ===============================
<frozen importlib._bootstrap>:241

<frozen importlib._bootstrap>:241

../usr/local/lib/python3.10/site-packages/_pytest/config/__init__.py:1373

    self._warn_or_fail_if_strict(f"Unknown config option: {key}\n")

tests/trainer/test_trainer_seq2seq.py::Seq2seqTrainerTester::test_bad_generation_config_fail_early
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/trainer/test_data_collator.py::NumpyDataCollatorForSeq2SeqTest::test_do_not_pad
FAILED tests/trainer/test_trainer_seq2seq.py::Seq2seqTrainerTester::test_bad_generation_config_fail_early
2 failed, 41 passed, 23 skipped, 4 warnings in 1.43s
14 files left unchanged
 M src/transformers/data/data_collator.py
 M tests/trainer/test_data_collator.py

~~~

#### 12. bash

~~~
cd /testbed; python -m pytest tests/trainer/test_data_collator.py -q -k "Numpy and do_not_pad" 2>&1 | grep -B30 "^E" | head -60; grep -n "def as_tensor" -B4 -A14 src/transformers/tokenization_utils_base.py; python -c "import numpy; print(numpy.__version__)"
~~~

**Result 12**

~~~
exit code 0, 4.5s
F                                                                        [100%]
=================================== FAILURES ===================================
_______________ NumpyDataCollatorForSeq2SeqTest.test_do_not_pad ________________

self = <tests.trainer.test_data_collator.NumpyDataCollatorForSeq2SeqTest testMethod=test_do_not_pad>

    def test_do_not_pad(self):
        for padding in [False, "do_not_pad", PaddingStrategy.DO_NOT_PAD]:
            for convert in [list, lambda x: np.array(list(x))]:
                features = self._features(convert)
>               with self.assertRaises(ValueError):
E               AssertionError: ValueError not raised
714-            import torch
715-
716-            is_tensor = torch.is_tensor
717-
718:            def as_tensor(value, dtype=None):
719-                if isinstance(value, list) and isinstance(value[0], np.ndarray):
720-                    return torch.tensor(np.array(value))
721-                return torch.tensor(value)
722-
723-        elif tensor_type == TensorType.JAX:
724-            if not is_flax_available():
725-                raise ImportError("Unable to convert output to JAX tensors format, JAX is not installed.")
726-            import jax.numpy as jnp  # noqa: F811
727-
728-            as_tensor = jnp.array
729-            is_tensor = is_jax_tensor
730-
731-        elif tensor_type == TensorType.MLX:
732-            if not is_mlx_available():
--
738-            def is_tensor(obj):
739-                return isinstance(obj, mx.array)
740-        else:
741-
742:            def as_tensor(value, dtype=None):
743-                if isinstance(value, (list, tuple)) and isinstance(value[0], (list, tuple, np.ndarray)):
744-                    value_lens = [len(val) for val in value]
745-                    if len(set(value_lens)) > 1 and dtype is None:
746-                        # we have a ragged list so handle explicitly
747-                        value = as_tensor([np.asarray(val) for val in value], dtype=object)
748-                return np.asarray(value, dtype=dtype)
749-
750-            is_tensor = is_numpy_array
751-
752-        # Do the tensor conversion in batch
753-        for key, value in self.items():
754-            try:
755-                if prepend_batch_axis:
756-                    value = [value]
2.1.2

~~~

**Solver note**

~~~
With `np`, BatchEncoding supports ragged batches as object arrays by design, so I'm correcting my wrong expectation in the test to match the documented behavior.


~~~

#### 13. edit

~~~
{
 "path": "tests/trainer/test_data_collator.py",
 "old": "                with self.assertRaises(ValueError):\n                    # Expect error due to unequal lengths\n                    self._collate(features, padding=padding)\n",
 "new": "                if self.return_tensors == \"np\":\n                    # Numpy supports sequences of different lengths, as an array of arrays\n                    batch = self._collate(features, padding=padding)\n                    self.assertEqual([len(x) for x in batch[\"input_ids\"]], [3, 6])\n                    self.assertEqual([len(x) for x in batch[\"labels\"]], [3, 6])\n                else:\n                    with self.assertRaises(ValueError):\n                        # Expect error due to unequal lengths\n                        self._collate(features, padding=padding)\n"
}
~~~

**Result 13**

~~~
Edited tests/trainer/test_data_collator.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. bash

~~~
cd /testbed; python -m pytest tests/trainer/test_data_collator.py -q 2>&1 | tail -4; ruff check src/transformers/data tests/trainer/test_data_collator.py; ruff format --check src/transformers/data tests/trainer/test_data_collator.py; git diff src
~~~

**Result 14**

~~~
exit code 0, 3.7s

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
42 passed, 21 skipped, 3 warnings in 0.24s
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute
14 files left unchanged
diff --git a/src/transformers/data/data_collator.py b/src/transformers/data/data_collator.py
index b81e1f175..556b95161 100644
--- a/src/transformers/data/data_collator.py
+++ b/src/transformers/data/data_collator.py
@@ -22,7 +22,7 @@ from typing import Any, Callable, Dict, List, NewType, Optional, Tuple, Union
 import numpy as np

 from ..models.bert import BertTokenizer, BertTokenizerFast
-from ..tokenization_utils_base import PreTrainedTokenizerBase
+from ..tokenization_utils_base import LARGE_INTEGER, PreTrainedTokenizerBase
 from ..utils import PaddingStrategy


@@ -587,27 +587,41 @@ class DataCollatorForSeq2Seq:
             return_tensors = self.return_tensors
         labels = [feature["labels"] for feature in features] if "labels" in features[0].keys() else None
         # We have to pad the labels before calling `tokenizer.pad` as this method won't pad them and needs them of the
-        # same length to return tensors.
+        # same length to return tensors. The labels follow the same padding strategy as the inputs.
         if labels is not None:
-            max_label_length = max(len(l) for l in labels)
-            if self.pad_to_multiple_of is not None:
-                max_label_length = (
-                    (max_label_length + self.pad_to_multiple_of - 1)
-                    // self.pad_to_multiple_of
-                    * self.pad_to_multiple_of
-                )
+            if self.padding is False or self.padding == PaddingStrategy.DO_NOT_PAD:
+                max_label_length = 0
+            else:
+                max_label_length = max(len(l) for l in labels)
+                if self.padding == PaddingStrategy.MAX_LENGTH:
+                    max_length = self.max_length
+                    if max_length is None:
+                        # Same default as `tokenizer.pad`, which ignores the placeholder used for "no maximum length"
+                        model_max_length = getattr(self.tokenizer, "model_max_length", None)
+                        if model_max_length is not None and model_max_length <= LARGE_INTEGER:
+                            max_length = model_max_length
+                    if max_length is not None:
+                        max_label_length = max(max_label_length, max_length)
+                if self.pad_to_multiple_of is not None:
+                    max_label_length = (
+                        (max_label_length + self.pad_to_multiple_of - 1)
+                        // self.pad_to_multiple_of
+                        * self.pad_to_multiple_of
+                    )

             padding_side = self.tokenizer.padding_side
-            for feature in features:
-                remainder = [self.label_pad_token_id] * (max_label_length - len(feature["labels"]))
-                if isinstance(feature["labels"], list):
-                    feature["labels"] = (
-                        feature["labels"] + remainder if padding_side == "right" else remainder + feature["labels"]
-                    )
+            padded_labels = []
+            for label in labels:
+                remainder = [self.label_pad_token_id] * (max_label_length - len(label))
+                if isinstance(label, list):
+                    padded_labels.append(label + remainder if padding_side == "right" else remainder + label)
                 elif padding_side == "right":
-                    feature["labels"] = np.concatenate([feature["labels"], remainder]).astype(np.int64)
+                    padded_labels.append(np.concatenate([label, remainder]).astype(np.int64))
                 else:
-                    feature["labels"] = np.concatenate([remainder, feature["labels"]]).astype(np.int64)
+                    padded_labels.append(np.concatenate([remainder, label]).astype(np.int64))
+
+            # Create new features instead of modifying the ones we were given
+            features = [{**feature, "labels": label} for feature, label in zip(features, padded_labels)]

         features = pad_without_fast_tokenizer_warning(
             self.tokenizer,

~~~

**Assistant**

~~~
`DataCollatorForSeq2Seq` now pads labels with the same strategy as the inputs, so the issue's example gives `(3, 10)` for both `input_ids` and `labels`. The fix is in `src/transformers/data/data_collator.py`.

**How labels are padded now**
- **`max_length`:** labels are padded to `max_length`. If that isn't set, they use the tokenizer's `model_max_length`, as `tokenizer.pad` does for inputs. Labels already longer than that aren't truncated; the batch is padded to the longest label, as before.
- **`longest` / `True`:** unchanged.
- **`False` / `do_not_pad`:** labels are no longer padded, as the docstring says.
- **`pad_to_multiple_of`:** still rounds the length up whenever padding is on.

**Behaviour changes to know about**
- Anyone using `padding=False` with labels of different lengths used to get padded labels. They will now get an error with PyTorch or TensorFlow tensors, or an uneven object array with NumPy.
- The collator no longer modifies the features you pass in. Previously it overwrote their `labels`, so collating the same features again with another setting could give wrong lengths.

**Tests**
I added tests for the issue's example, every strategy, list, array and tensor inputs, left padding, a custom label pad id, missing labels and `decoder_input_ids`. All of `tests/trainer/test_data_collator.py` passes, except that the TensorFlow tests are skipped because it isn't installed here.

In `tests/trainer/test_trainer_seq2seq.py`, `test_bad_generation_config_fail_early` fails because it needs to download `t5-small` and there is no network. That means I couldn't check the trainer end to end.
~~~

Session completed.
