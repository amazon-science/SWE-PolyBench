# huggingface__transformers-12981

Local evaluation result: resolved.

Submitted patch SHA-256: `ed728383c5c2372252ee759298e16c7365d35b3b6884c312d6eedca53c7be48c`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -rn "resume_from_checkpoint" --include=*.py src tests | grep -v "^src/transformers/trainer.py" ; grep -n "resume_from_checkpoint" src/transformers/trainer.py; grep -rn "resume_from_checkpoint" examples templates docs --include=* -l | head -60
~~~

**Result 1**

~~~
exit code 0, 0.7s
75b8990d fix typo in example/text-classification README (#12974)
c1a65385 Place BigBirdTokenizer in sentencepiece-only objects (#12975)
b5995bad Fix typo in example of DPRReader (#12954)
src/transformers/integrations.py:140:        trainer.train(resume_from_checkpoint=checkpoint, trial=trial)
src/transformers/integrations.py:173:        local_trainer.train(resume_from_checkpoint=checkpoint, trial=trial)
src/transformers/training_args.py:333:        resume_from_checkpoint (:obj:`str`, `optional`):
src/transformers/training_args.py:611:    resume_from_checkpoint: Optional[str] = field(
src/transformers/deepspeed.py:283:def deepspeed_init(trainer, num_training_steps, resume_from_checkpoint=None):
src/transformers/deepspeed.py:287:    If ``resume_from_checkpoint`` was passed then an attempt to resume from a previously saved checkpoint will be made.
src/transformers/deepspeed.py:292:        resume_from_checkpoint: path to a checkpoint if to resume from after normal DeepSpeedEngine load
src/transformers/deepspeed.py:378:    if resume_from_checkpoint is not None:
src/transformers/deepspeed.py:386:        deepspeed_checkpoint_dirs = sorted(glob.glob(f"{resume_from_checkpoint}/global_step*"))
src/transformers/deepspeed.py:389:            logger.info(f"Attempting to resume from {resume_from_checkpoint}")
src/transformers/deepspeed.py:392:                resume_from_checkpoint, load_optimizer_states=True, load_lr_scheduler_states=True
src/transformers/deepspeed.py:395:                raise ValueError(f"[deepspeed] failed to resume from checkpoint {resume_from_checkpoint}")
src/transformers/deepspeed.py:397:            logger.info(f"{resume_from_checkpoint} doesn't have deepspeed checkpoints, doing nothing")
tests/test_trainer.py:733:            trainer.train(resume_from_checkpoint=checkpoint)
tests/test_trainer.py:746:            trainer.train(resume_from_checkpoint=checkpoint)
tests/test_trainer.py:767:            trainer.train(resume_from_checkpoint=checkpoint)
tests/test_trainer.py:780:            trainer.train(resume_from_checkpoint=checkpoint)
tests/test_trainer.py:792:            trainer.train(resume_from_checkpoint=f"{checkpoint}-bogus")
tests/test_trainer.py:799:            trainer.train(resume_from_checkpoint=True)
tests/test_trainer.py:824:        trainer.train(resume_from_checkpoint=os.path.join(tmp_dir, "checkpoint-15"))
tests/test_trainer.py:861:            trainer.train(resume_from_checkpoint=checkpoint)
tests/test_trainer.py:899:            trainer.train(resume_from_checkpoint=checkpoint)
tests/sagemaker/scripts/pytorch/run_glue_model_parallelism.py:461:        train_result = trainer.train(resume_from_checkpoint=checkpoint)
tests/deepspeed/test_deepspeed.py:521:                trainer.train(resume_from_checkpoint=True)
tests/deepspeed/test_deepspeed.py:530:                trainer.train(resume_from_checkpoint=f"{checkpoint}-bogus")
tests/deepspeed/test_deepspeed.py:560:            trainer.train(resume_from_checkpoint=checkpoint)
tests/deepspeed/test_deepspeed.py:573:            trainer.train(resume_from_checkpoint=checkpoint)
986:        resume_from_checkpoint: Optional[Union[str, bool]] = None,
995:            resume_from_checkpoint (:obj:`str` or :obj:`bool`, `optional`):
1022:            resume_from_checkpoint = kwargs.pop("model_path")
1024:                "`model_path` is deprecated and will be removed in a future version. Use `resume_from_checkpoint` "
1044:        if isinstance(resume_from_checkpoint, bool) and resume_from_checkpoint:
1045:            resume_from_checkpoint = get_last_checkpoint(args.output_dir)
1046:            if resume_from_checkpoint is None:
1049:        if resume_from_checkpoint is not None:
1050:            if not os.path.isfile(os.path.join(resume_from_checkpoint, WEIGHTS_NAME)):
1051:                raise ValueError(f"Can't find a valid checkpoint at {resume_from_checkpoint}")
1053:            logger.info(f"Loading model from {resume_from_checkpoint}).")
1055:            if os.path.isfile(os.path.join(resume_from_checkpoint, CONFIG_NAME)):
1056:                config = PretrainedConfig.from_json_file(os.path.join(resume_from_checkpoint, CONFIG_NAME))
1070:                state_dict = torch.load(os.path.join(resume_from_checkpoint, WEIGHTS_NAME), map_location="cpu")
1130:                self, num_training_steps=max_steps, resume_from_checkpoint=resume_from_checkpoint
1153:        self._load_optimizer_and_scheduler(resume_from_checkpoint)
1179:        if resume_from_checkpoint is not None and os.path.isfile(
1180:            os.path.join(resume_from_checkpoint, "trainer_state.json")
1182:            self.state = TrainerState.load_from_json(os.path.join(resume_from_checkpoint, "trainer_state.json"))
1262:                        self._load_rng_state(resume_from_checkpoint)
2146:            # XXX: eval doesn't have `resume_from_checkpoint` arg but we should be able to do eval
2148:            deepspeed_engine, _, _ = deepspeed_init(self, num_training_steps=0, resume_from_checkpoint=None)
2559:            # XXX: eval doesn't have `resume_from_checkpoint` arg but we should be able to do eval
2561:            deepspeed_engine, _, _ = deepspeed_init(self, num_training_steps=0, resume_from_checkpoint=None)
examples/research_projects/wav2vec2/run_common_voice.py
examples/research_projects/seq2seq-distillation/_test_seq2seq_examples_multi_gpu.py
examples/research_projects/seq2seq-distillation/_test_seq2seq_examples.py
examples/research_projects/seq2seq-distillation/finetune.py
examples/research_projects/mlm_wwm/run_mlm_wwm.py
examples/tensorflow/text-classification/run_glue.py
examples/tensorflow/summarization/run_summarization.py
examples/tensorflow/translation/run_translation.py
examples/pytorch/README.md
examples/pytorch/multiple-choice/run_swag.py
examples/pytorch/text-classification/run_xnli.py
examples/pytorch/text-classification/run_glue.py
examples/pytorch/language-modeling/run_clm.py
examples/pytorch/language-modeling/run_mlm.py
examples/pytorch/language-modeling/run_plm.py
examples/pytorch/token-classification/run_ner.py
examples/pytorch/question-answering/run_qa_beam_search.py
examples/pytorch/question-answering/run_qa.py
examples/pytorch/summarization/run_summarization.py
examples/pytorch/translation/run_translation.py
templates/adding_a_new_example_script/{{cookiecutter.directory_name}}/run_{{cookiecutter.example_shortcut}}.py

~~~

#### 2. bash

~~~
cd /testbed; grep -n "def train(" -A110 src/transformers/trainer.py; grep -n "def test.*resume\|def test.*checkpoint\|def test_can_resume" -A45 tests/test_trainer.py | head -330
~~~

**Result 2**

~~~
exit code 0, 0.3s
984:    def train(
985-        self,
986-        resume_from_checkpoint: Optional[Union[str, bool]] = None,
987-        trial: Union["optuna.Trial", Dict[str, Any]] = None,
988-        ignore_keys_for_eval: Optional[List[str]] = None,
989-        **kwargs,
990-    ):
991-        """
992-        Main training entry point.
993-
994-        Args:
995-            resume_from_checkpoint (:obj:`str` or :obj:`bool`, `optional`):
996-                If a :obj:`str`, local path to a saved checkpoint as saved by a previous instance of
997-                :class:`~transformers.Trainer`. If a :obj:`bool` and equals `True`, load the last checkpoint in
998-                `args.output_dir` as saved by a previous instance of :class:`~transformers.Trainer`. If present,
999-                training will resume from the model/optimizer/scheduler states loaded here.
1000-            trial (:obj:`optuna.Trial` or :obj:`Dict[str, Any]`, `optional`):
1001-                The trial run or the hyperparameter dictionary for hyperparameter search.
1002-            ignore_keys_for_eval (:obj:`List[str]`, `optional`)
1003-                A list of keys in the output of your model (if it is a dictionary) that should be ignored when
1004-                gathering predictions for evaluation during the training.
1005-            kwargs:
1006-                Additional keyword arguments used to hide deprecated arguments
1007-        """
1008-
1009-        # memory metrics - must set up as early as possible
1010-        self._memory_tracker.start()
1011-
1012-        args = self.args
1013-
1014-        self.is_in_train = True
1015-
1016-        # do_train is not a reliable argument, as it might not be set and .train() still called, so
1017-        # the following is a workaround:
1018-        if args.fp16_full_eval and not args.do_train:
1019-            self.model = self.model.to(args.device)
1020-
1021-        if "model_path" in kwargs:
1022-            resume_from_checkpoint = kwargs.pop("model_path")
1023-            warnings.warn(
1024-                "`model_path` is deprecated and will be removed in a future version. Use `resume_from_checkpoint` "
1025-                "instead.",
1026-                FutureWarning,
1027-            )
1028-        if len(kwargs) > 0:
1029-            raise TypeError(f"train() received got unexpected keyword arguments: {', '.join(list(kwargs.keys()))}.")
1030-        # This might change the seed so needs to run first.
1031-        self._hp_search_setup(trial)
1032-
1033-        # Model re-init
1034-        model_reloaded = False
1035-        if self.model_init is not None:
1036-            # Seed must be set before instantiating the model when using model_init.
1037-            set_seed(args.seed)
1038-            self.model = self.call_model_init(trial)
1039-            model_reloaded = True
1040-            # Reinitializes optimizer and scheduler
1041-            self.optimizer, self.lr_scheduler = None, None
1042-
1043-        # Load potential model checkpoint
1044-        if isinstance(resume_from_checkpoint, bool) and resume_from_checkpoint:
1045-            resume_from_checkpoint = get_last_checkpoint(args.output_dir)
1046-            if resume_from_checkpoint is None:
1047-                raise ValueError(f"No valid checkpoint found in output directory ({args.output_dir})")
1048-
1049-        if resume_from_checkpoint is not None:
1050-            if not os.path.isfile(os.path.join(resume_from_checkpoint, WEIGHTS_NAME)):
1051-                raise ValueError(f"Can't find a valid checkpoint at {resume_from_checkpoint}")
1052-
1053-            logger.info(f"Loading model from {resume_from_checkpoint}).")
1054-
1055-            if os.path.isfile(os.path.join(resume_from_checkpoint, CONFIG_NAME)):
1056-                config = PretrainedConfig.from_json_file(os.path.join(resume_from_checkpoint, CONFIG_NAME))
1057-                checkpoint_version = config.transformers_version
1058-                if checkpoint_version is not None and checkpoint_version != __version__:
1059-                    logger.warn(
1060-                        f"You are resuming training from a checkpoint trained with {checkpoint_version} of "
1061-                        f"Transformers but your current version is {__version__}. This is not recommended and could "
1062-                        "yield to errors or unwanted behaviors."
1063-                    )
1064-
1065-            if args.deepspeed:
1066-                # will be resumed in deepspeed_init
1067-                pass
1068-            else:
1069-                # We load the model state dict on the CPU to avoid an OOM error.
1070-                state_dict = torch.load(os.path.join(resume_from_checkpoint, WEIGHTS_NAME), map_location="cpu")
1071-                # If the model is on the GPU, it still works!
1072-                self._load_state_dict_in_model(state_dict)
1073-
1074-                # release memory
1075-                del state_dict
1076-
1077-        # If model was re-initialized, put it on the right device and update self.model_wrapped
1078-        if model_reloaded:
1079-            if self.place_model_on_device:
1080-                self.model = self.model.to(args.device)
1081-            self.model_wrapped = self.model
1082-
1083-        # Keeping track whether we can can len() on the dataset or not
1084-        train_dataset_is_sized = isinstance(self.train_dataset, collections.abc.Sized)
1085-
1086-        # Data loader and number of training steps
1087-        train_dataloader = self.get_train_dataloader()
1088-
1089-        # Setting up training control variables:
1090-        # number of training epochs: num_train_epochs
1091-        # number of training steps per epoch: num_update_steps_per_epoch
1092-        # total number of training steps to execute: max_steps
1093-        total_train_batch_size = args.train_batch_size * args.gradient_accumulation_steps * args.world_size
1094-        if train_dataset_is_sized:
690
...[1375 characters omitted]...
esume_training(self):
717-        # This test will fail for more than 2 GPUs since the batch size will get bigger and with the number of
718-        # save_steps, the checkpoint will resume training at epoch 2 or more (so the data seen by the model
719-        # won't be the same since the training dataloader is shuffled).
720-
721-        with tempfile.TemporaryDirectory() as tmpdir:
722-            kwargs = dict(output_dir=tmpdir, train_len=128, save_steps=5, learning_rate=0.1)
723-            trainer = get_regression_trainer(**kwargs)
724-            trainer.train()
725-            (a, b) = trainer.model.a.item(), trainer.model.b.item()
726-            state = dataclasses.asdict(trainer.state)
727-
728-            checkpoint = os.path.join(tmpdir, "checkpoint-5")
729-
730-            # Reinitialize trainer
731-            trainer = get_regression_trainer(**kwargs)
732-
733-            trainer.train(resume_from_checkpoint=checkpoint)
734-            (a1, b1) = trainer.model.a.item(), trainer.model.b.item()
735-            state1 = dataclasses.asdict(trainer.state)
736-            self.assertEqual(a, a1)
737-            self.assertEqual(b, b1)
738-            self.check_trainer_state_are_the_same(state, state1)
739-
740-            # Now check with a later checkpoint that it also works when we span over one epoch
741-            checkpoint = os.path.join(tmpdir, "checkpoint-15")
742-
743-            # Reinitialize trainer and load model
744-            trainer = get_regression_trainer(**kwargs)
745-
746-            trainer.train(resume_from_checkpoint=checkpoint)
747-            (a1, b1) = trainer.model.a.item(), trainer.model.b.item()
748-            state1 = dataclasses.asdict(trainer.state)
749-            self.assertEqual(a, a1)
750-            self.assertEqual(b, b1)
751-            self.check_trainer_state_are_the_same(state, state1)
752-
753-        # With a regular model that is not a PreTrainedModel
754-        with tempfile.TemporaryDirectory() as tmpdir:
755-            kwargs = dict(output_dir=tmpdir, train_len=128, save_steps=5, learning_rate=0.1, pretrained=False)
756-
757-            trainer = get_regression_trainer(**kwargs)
758-            trainer.train()
759-            (a, b) = trainer.model.a.item(), trainer.model.b.item()
760-            state = dataclasses.asdict(trainer.state)
761-
--
803:    def test_resume_training_with_randomness(self):
804-        # This test will fail flakily for more than 1 GPUs since the result will be slightly more different
805-        # TODO: investigate why it fails for 2 GPUs?
806-
807-        if torch.cuda.is_available():
808-            torch.backends.cudnn.deterministic = True
809-        train_dataset = RegressionDataset(length=128)
810-        eval_dataset = RegressionDataset()
811-
812-        config = RegressionModelConfig(a=0, b=2)
813-        model = RegressionRandomPreTrainedModel(config)
814-
815-        tmp_dir = self.get_auto_remove_tmp_dir()
816-        args = RegressionTrainingArguments(tmp_dir, save_steps=5, learning_rate=0.1)
817-        trainer = Trainer(model, args, train_dataset=train_dataset, eval_dataset=eval_dataset)
818-
819-        trainer.train()
820-        (a, b) = trainer.model.a.item(), trainer.model.b.item()
821-
822-        model = RegressionRandomPreTrainedModel(config)
823-        trainer = Trainer(model, args, train_dataset=train_dataset, eval_dataset=eval_dataset)
824-        trainer.train(resume_from_checkpoint=os.path.join(tmp_dir, "checkpoint-15"))
825-        (a1, b1) = trainer.model.a.item(), trainer.model.b.item()
826-
827-        self.assertAlmostEqual(a, a1, delta=1e-8)
828-        self.assertAlmostEqual(b, b1, delta=1e-8)
829-
830-    @require_torch_up_to_2_gpus
831:    def test_resume_training_with_gradient_accumulation(self):
832-        # This test will fail for more than 2 GPUs since the batch size will get bigger and with the number of
833-        # save_steps, the checkpoint will resume training at epoch 2 or more (so the data seen by the model
834-        # won't be the same since the training dataloader is shuffled).
835-
836-        with tempfile.TemporaryDirectory() as tmpdir:
837-            trainer = get_regression_trainer(
838-                output_dir=tmpdir,
839-                train_len=128,
840-                gradient_accumulation_steps=2,
841-                per_device_train_batch_size=4,
842-                save_steps=5,
843-                learning_rate=0.1,
844-            )
845-            trainer.train()
846-            (a, b) = trainer.model.a.item(), trainer.model.b.item()
847-            state = dataclasses.asdict(trainer.state)
848-
849-            checkpoint = os.path.join(tmpdir, "checkpoint-5")
850-
851-            # Reinitialize trainer
852-            trainer = get_regression_trainer(
853-                output_dir=tmpdir,
854-                train_len=128,
855-                gradient_accumulation_steps=2,
856-                per_device_train_batch_size=4,
857-                save_steps=5,
858-                learning_rate=0.1,
859-            )
860-
861-            trainer.train(resume_from_checkpoint=checkpoint)
862-            (a1, b1) = trainer.model.a.item(), trainer.model.b.item()
863-            state1 = dataclasses.asdict(trainer.state)
864-            self.assertEqual(a, a1)
865-            self.assertEqual(b, b1)
866-            self.check_trainer_state_are_the_same(state, state1)
867-
868-    @require_torch_up_to_2_gpus
869:    def test_resume_training_with_frozen_params(self):
870-        # This test will fail for more than 2 GPUs since the batch size will get bigger and with the number of
871-        # save_steps, the checkpoint will resume training at epoch 2 or more (so the data seen by the model
872-        # won't be the same since the training dataloader is shuffled).
873-
874-        with tempfile.TemporaryDirectory() as tmpdir:
875-            trainer = get_regression_trainer(
876-                output_dir=tmpdir,
877-                train_len=128,
878-                per_device_train_batch_size=4,
879-                save_steps=5,
880-                learning_rate=0.1,
881-            )
882-            trainer.model.a.requires_grad_(False)
883-            trainer.train()
884-            (a, b) = trainer.model.a.item(), trainer.model.b.item()
885-            state = dataclasses.asdict(trainer.state)
886-
887-            checkpoint = os.path.join(tmpdir, "checkpoint-5")
888-
889-            # Reinitialize trainer
890-            trainer = get_regression_trainer(
891-                output_dir=tmpdir,
892-                train_len=128,
893-                per_device_train_batch_size=4,
894-                save_steps=5,
895-                learning_rate=0.1,
896-            )
897-            trainer.model.a.requires_grad_(False)
898-
899-            trainer.train(resume_from_checkpoint=checkpoint)
900-
901-            self.assertFalse(trainer.model.a.requires_grad)
902-            (a1, b1) = trainer.model.a.item(), trainer.model.b.item()
903-            state1 = dataclasses.asdict(trainer.state)
904-            self.assertEqual(a, a1)
905-            self.assertEqual(b, b1)
906-            self.check_trainer_state_are_the_same(state, state1)
907-
908-    def test_load_best_model_at_end(self):
909-        total = int(self.n_epochs * 64 / self.batch_size)
910-        with tempfile.TemporaryDirectory() as tmpdir:
911-            trainer = get_regression_trainer(
912-                a=1.5,
913-                b=2.5,
914-                output_dir=tmpdir,
--
1140:    def test_checkpoint_rotation(self):
1141-        with tempfile.TemporaryDirectory() as tmp_dir:
1142-            # Without best model at end
1143-            trainer = get_regression_trainer(output_dir=tmp_dir, save_total_limit=2)
1144-            self.check_checkpoint_deletion(trainer, tmp_dir, [20, 25])
1145-
1146-            # With best model at end
1147-            trainer = get_regression_trainer(
1148-                output_dir=tmp_dir, evaluation_strategy="steps", load_best_model_at_end=True, save_total_limit=2
1149-            )
1150-            trainer.state.best_model_checkpoint = os.path.join(tmp_dir, "checkpoint-5")
1151-            self.check_checkpoint_deletion(trainer, tmp_dir, [5, 25])
1152-
1153-            # Edge case: we don't always honor save_total_limit=1 if load_best_model_at_end=True to be able to resume
1154-            # from checkpoint
1155-            trainer = get_regression_trainer(
1156-                output_dir=tmp_dir, evaluation_strategy="steps", load_best_model_at_end=True, save_total_limit=1
1157-            )
1158-            trainer.state.best_model_checkpoint = os.path.join(tmp_dir, "checkpoint-25")
1159-            self.check_checkpoint_deletion(trainer, tmp_dir, [25])
1160-
1161-            trainer.state.best_model_checkpoint = os.path.join(tmp_dir, "checkpoint-5")
1162-            self.check_checkpoint_deletion(trainer, tmp_dir, [5, 25])
1163-
1164-    def check_mem_metrics(self, trainer, check_func):
1165-        metrics = trainer.train().metrics
1166-        check_func("init_mem_cpu_alloc_delta", metrics)
1167-        check_func("train_mem_cpu_alloc_delta", metrics)
1168-        if torch.cuda.device_count() > 0:
1169-            check_func("init_mem_gpu_alloc_delta", metrics)
1170-            check_func("train_mem_gpu_alloc_delta", metrics)
1171-
1172-        metrics = trainer.evaluate()
1173-        check_func("eval_mem_cpu_alloc_delta", metrics)
1174-        if torch.cuda.device_count() > 0:
1175-            check_func("eval_mem_gpu_alloc_delta", metrics)
1176-
1177-        metrics = trainer.predict(RegressionDataset()).metrics
1178-        check_func("test_mem_cpu_alloc_delta", metrics)
1179-        if torch.cuda.device_count() > 0:
1180-            check_func("test_mem_gpu_alloc_delta", metrics)
1181-
1182-    def test_mem_metrics(self):
1183-
1184-        # with mem metrics enabled
1185-        trainer = get_regression_trainer(skip_memory_metrics=False)

~~~

**Assistant**

~~~
The crash is where `False` passes the `is not None` check. Next I'll add the tests, including one for the deprecated `model_path` alias, which feeds the same variable.
~~~

#### 3. view

~~~
{
 "path": "/testbed/tests/test_trainer.py",
 "start": 774,
 "end": 804
}
~~~

**Result 3**

~~~
/testbed/tests/test_trainer.py, lines 774-804 of 1433
774	            # Now check with a later checkpoint that it also works when we span over one epoch
775	            checkpoint = os.path.join(tmpdir, "checkpoint-15")
776
777	            # Reinitialize trainer and load model
778	            trainer = get_regression_trainer(**kwargs)
779
780	            trainer.train(resume_from_checkpoint=checkpoint)
781	            (a1, b1) = trainer.model.a.item(), trainer.model.b.item()
782	            state1 = dataclasses.asdict(trainer.state)
783	            self.assertEqual(a, a1)
784	            self.assertEqual(b, b1)
785	            self.check_trainer_state_are_the_same(state, state1)
786
787	        # Now check failures
788
789	        # 1. fail to find a bogus checkpoint
790	        trainer = get_regression_trainer()
791	        with self.assertRaises(Exception) as context:
792	            trainer.train(resume_from_checkpoint=f"{checkpoint}-bogus")
793	        self.assertTrue("Can't find a valid checkpoint at" in str(context.exception))
794
795	        # 2. fail to find any checkpoint - due a fresh output_dir
796	        output_dir2 = self.get_auto_remove_tmp_dir()
797	        trainer = get_regression_trainer(output_dir=output_dir2)
798	        with self.assertRaises(Exception) as context:
799	            trainer.train(resume_from_checkpoint=True)
800	        self.assertTrue("No valid checkpoint found in output directory" in str(context.exception))
801
802	    @require_torch_non_multi_gpu
803	    def test_resume_training_with_randomness(self):
804	        # This test will fail flakily for more than 1 GPUs since the result will be slightly more different
~~~

#### 4. bash

~~~
cd /testbed; grep -rn "model_path=" tests/test_trainer*.py tests/deepspeed src/transformers/trainer*.py | head; grep -n "def _load_rng_state\|def _load_optimizer_and_scheduler" -A8 src/transformers/trainer.py; python -c 'import transformers; print(transformers.__file__)'
~~~

#### 5. edit

~~~
{
 "path": "/testbed/tests/test_trainer.py",
 "old": "    def test_resume_training_with_randomness(self):",
 "new": "    def test_training_with_resume_from_checkpoint_false(self):\n        # Falsy values mean \"do not resume\", even when `output_dir` contains checkpoints.\n        with tempfile.TemporaryDirectory() as tmpdir:\n            kwargs = dict(output_dir=tmpdir, train_len=128, save_steps=5, learning_rate=0.1)\n            trainer = get_regression_trainer(**kwargs)\n            trainer.train()\n            (a, b) = trainer.model.a.item(), trainer.model.b.item()\n            state = dataclasses.asdict(trainer.state)\n            self.assertTrue(os.path.isdir(os.path.join(tmpdir, \"checkpoint-5\")))\n\n            # `model_path` is the deprecated name of `resume_from_checkpoint`\n            for train_kwargs in [\n                {\"resume_from_checkpoint\": False},\n                {\"resume_from_checkpoint\": None},\n                {\"resume_from_checkpoint\": \"\"},\n                {\"model_path\": False},\n            ]:\n                with self.subTest(**train_kwargs):\n                    trainer = get_regression_trainer(**kwargs)\n                    with patch.object(trainer, \"_load_state_dict_in_model\") as load_mock:\n                        trainer.train(**train_kwargs)\n                    load_mock.assert_not_called()\n                    self.assertEqual(a, trainer.model.a.item())\n                    self.assertEqual(b, trainer.model.b.item())\n                    self.check_trainer_state_are_the_same(state, dataclasses.asdict(trainer.state))\n\n    def test_resume_training_with_randomness(self):"
}
~~~

#### 6. bash

~~~
cd /testbed; grep -n "^import\|^from" tests/test_trainer.py
~~~

**Result 4**

~~~
exit code 0, 9.6s
1446:    def _load_rng_state(self, checkpoint):
1447-        # Load RNG states from `checkpoint`
1448-        if checkpoint is None:
1449-            return
1450-
1451-        local_rank = xm.get_local_ordinal() if is_torch_tpu_available() else self.args.local_rank
1452-        if local_rank != -1:
1453-            rng_file = os.path.join(checkpoint, f"rng_state_{local_rank}.pth")
1454-            if not os.path.isfile(os.path.join(checkpoint, rng_file)):
--
1589:    def _load_optimizer_and_scheduler(self, checkpoint):
1590-        """If optimizer and scheduler states exist, load them."""
1591-        if checkpoint is None:
1592-            return
1593-
1594-        if self.deepspeed:
1595-            # deepspeed loads optimizer/lr_scheduler together with the model in deepspeed_init
1596-            return
1597-
/testbed/src/transformers/__init__.py

~~~

**Result 5**

~~~
Edited /testbed/tests/test_trainer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 6**

~~~
exit code 0, 0.3s
16:import dataclasses
17:import gc
18:import os
19:import random
20:import re
21:import tempfile
22:import unittest
23:from pathlib import Path
25:import numpy as np
27:from huggingface_hub import HfApi
28:from requests.exceptions import HTTPError
29:from transformers import (
37:from transformers.file_utils import WEIGHTS_NAME
38:from transformers.testing_utils import (
59:from transformers.trainer_utils import PREFIX_CHECKPOINT_DIR
60:from transformers.utils.hp_naming import TrialShortNamer

~~~

**Assistant**

~~~
My insertion took over the `@require_torch_non_multi_gpu` decorator from the randomness test, and `patch` isn't imported. I'll fix both, then run the test before changing the source.
~~~

#### 7. edit

~~~
{
 "path": "/testbed/tests/test_trainer.py",
 "old": "    @require_torch_non_multi_gpu\n    def test_training_with_resume_from_checkpoint_false(self):",
 "new": "    def test_training_with_resume_from_checkpoint_false(self):"
}
~~~

**Result 7**

~~~
Edited /testbed/tests/test_trainer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "/testbed/tests/test_trainer.py",
 "old": "    def test_resume_training_with_randomness(self):",
 "new": "    @require_torch_non_multi_gpu\n    def test_resume_training_with_randomness(self):"
}
~~~

**Result 8**

~~~
Edited /testbed/tests/test_trainer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "/testbed/tests/test_trainer.py",
 "old": "from pathlib import Path\n",
 "new": "from pathlib import Path\nfrom unittest.mock import patch\n"
}
~~~

**Result 9**

~~~
Edited /testbed/tests/test_trainer.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/test_trainer.py -q -k \"checkpoint_false\" 2>&1 | tail -40",
 "timeout_s": 600
}
~~~

**Result 10**

~~~
exit code 0, 18.7s
  Gradient Accumulation steps = 1
  Total optimization steps = 48

  0%|          | 0/48 [00:00<?, ?it/s]
  2%|▏         | 1/48 [00:00<00:04,  9.69it/s]Saving model checkpoint to /tmp/tmpe0_cu1p_/checkpoint-5
Configuration saved in /tmp/tmpe0_cu1p_/checkpoint-5/config.json
Model weights saved in /tmp/tmpe0_cu1p_/checkpoint-5/pytorch_model.bin
Saving model checkpoint to /tmp/tmpe0_cu1p_/checkpoint-10
Configuration saved in /tmp/tmpe0_cu1p_/checkpoint-10/config.json
Model weights saved in /tmp/tmpe0_cu1p_/checkpoint-10/pytorch_model.bin
Saving model checkpoint to /tmp/tmpe0_cu1p_/checkpoint-15
Configuration saved in /tmp/tmpe0_cu1p_/checkpoint-15/config.json
Model weights saved in /tmp/tmpe0_cu1p_/checkpoint-15/pytorch_model.bin
Saving model checkpoint to /tmp/tmpe0_cu1p_/checkpoint-20
Configuration saved in /tmp/tmpe0_cu1p_/checkpoint-20/config.json
Model weights saved in /tmp/tmpe0_cu1p_/checkpoint-20/pytorch_model.bin
Saving model checkpoint to /tmp/tmpe0_cu1p_/checkpoint-25
Configuration saved in /tmp/tmpe0_cu1p_/checkpoint-25/config.json
Model weights saved in /tmp/tmpe0_cu1p_/checkpoint-25/pytorch_model.bin
Saving model checkpoint to /tmp/tmpe0_cu1p_/checkpoint-30
Configuration saved in /tmp/tmpe0_cu1p_/checkpoint-30/config.json
Model weights saved in /tmp/tmpe0_cu1p_/checkpoint-30/pytorch_model.bin
Saving model checkpoint to /tmp/tmpe0_cu1p_/checkpoint-35
Configuration saved in /tmp/tmpe0_cu1p_/checkpoint-35/config.json
Model weights saved in /tmp/tmpe0_cu1p_/checkpoint-35/pytorch_model.bin
Saving model checkpoint to /tmp/tmpe0_cu1p_/checkpoint-40
Configuration saved in /tmp/tmpe0_cu1p_/checkpoint-40/config.json
Model weights saved in /tmp/tmpe0_cu1p_/checkpoint-40/pytorch_model.bin
Saving model checkpoint to /tmp/tmpe0_cu1p_/checkpoint-45
Configuration saved in /tmp/tmpe0_cu1p_/checkpoint-45/config.json
Model weights saved in /tmp/tmpe0_cu1p_/checkpoint-45/pytorch_model.bin


Training completed. Do not forget to share your model on huggingface.co/models =)





100%|██████████| 48/48 [00:00<00:00,  9.69it/s]
100%|██████████| 48/48 [00:00<00:00, 264.39it/s]
PyTorch: setting up devices
The default value for the training argument `--report_to` will change in v5 (from all installed integrations to none). In v5, you will need to use `--report_to all` to get the same behavior as now. You should start updating your code and make this info disappear :-).
=========================== short test summary info ============================
FAILED tests/test_trainer.py::TrainerIntegrationTest::test_training_with_resume_from_checkpoint_false
1 failed, 40 deselected in 4.73s

~~~

**Assistant**

~~~
The test fails before the fix. I'll normalise the value right after the `model_path` alias is resolved, so one rule covers both names and everything that uses the value later, DeepSpeed included.
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/test_trainer.py -q -k \"checkpoint_false\" 2>&1 | grep -aE \"^E  |Error\" | head",
 "timeout_s": 600
}
~~~

**Result 11**

~~~
exit code 0, 11.3s
E       TypeError: expected str, bytes or os.PathLike object, not bool
/usr/local/lib/python3.8/posixpath.py:76: TypeError

~~~

#### 12. edit

~~~
{
 "path": "/testbed/src/transformers/trainer.py",
 "old": "{', '.join(list(kwargs.keys()))}.\")\n        # This might change the seed",
 "new": "{', '.join(list(kwargs.keys()))}.\")\n\n        # `False` (or an empty path) means the same as `None`: do not resume from a checkpoint.\n        if not resume_from_checkpoint:\n            resume_from_checkpoint = None\n\n        # This might change the seed"
}
~~~

**Result 12**

~~~
Edited /testbed/src/transformers/trainer.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/transformers/trainer.py",
 "old": "                `args.output_dir` as saved by a previous instance of :class:`~transformers.Trainer`. If present,\n                training will resume from the model/optimizer/scheduler states loaded here.\n            trial",
 "new": "                `args.output_dir` as saved by a previous instance of :class:`~transformers.Trainer`. If present,\n                training will resume from the model/optimizer/scheduler states loaded here. If `False` or not set,\n                training starts without loading a checkpoint.\n            trial"
}
~~~

**Result 13**

~~~
Edited /testbed/src/transformers/trainer.py (1 replacement(s)).
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/test_trainer.py tests/test_trainer_callback.py -q 2>&1 | tail -15; git diff; black --check -l 119 src/transformers/trainer.py tests/test_trainer.py; flake8 src/transformers/trainer.py tests/test_trainer.py",
 "timeout_s": 1200
}
~~~

**Result 14**

~~~
exit code 0, 40.0s
........s......s...........s..ss....ss.diff --git a/src/transformers/trainer.py b/src/transformers/trainer.py
index a2c56f8a..e96ea6a1 100755
--- a/src/transformers/trainer.py
+++ b/src/transformers/trainer.py
@@ -996,7 +996,8 @@ class Trainer:
                 If a :obj:`str`, local path to a saved checkpoint as saved by a previous instance of
                 :class:`~transformers.Trainer`. If a :obj:`bool` and equals `True`, load the last checkpoint in
                 `args.output_dir` as saved by a previous instance of :class:`~transformers.Trainer`. If present,
-                training will resume from the model/optimizer/scheduler states loaded here.
+                training will resume from the model/optimizer/scheduler states loaded here. If `False` or not set,
+                training starts without loading a checkpoint.
             trial (:obj:`optuna.Trial` or :obj:`Dict[str, Any]`, `optional`):
                 The trial run or the hyperparameter dictionary for hyperparameter search.
             ignore_keys_for_eval (:obj:`List[str]`, `optional`)
@@ -1027,6 +1028,11 @@ class Trainer:
             )
         if len(kwargs) > 0:
             raise TypeError(f"train() received got unexpected keyword arguments: {', '.join(list(kwargs.keys()))}.")
+
+        # `False` (or an empty path) means the same as `None`: do not resume from a checkpoint.
+        if not resume_from_checkpoint:
+            resume_from_checkpoint = None
+
         # This might change the seed so needs to run first.
         self._hp_search_setup(trial)

diff --git a/tests/test_trainer.py b/tests/test_trainer.py
index c94b6175..d7520dc7 100644
--- a/tests/test_trainer.py
+++ b/tests/test_trainer.py
@@ -21,6 +21,7 @@ import re
 import tempfile
 import unittest
 from pathlib import Path
+from unittest.mock import patch

 import numpy as np

@@ -799,6 +800,32 @@ class TrainerIntegrationTest(TestCasePlus, TrainerIntegrationCommon):
             trainer.train(resume_from_checkpoint=True)
         self.assertTrue("No valid checkpoint found in output directory" in str(context.exception))

+    def test_training_with_resume_from_checkpoint_false(self):
+        # Falsy values mean "do not resume", even when `output_dir` contains checkpoints.
+        with tempfile.TemporaryDirectory() as tmpdir:
+            kwargs = dict(output_dir=tmpdir, train_len=128, save_steps=5, learning_rate=0.1)
+            trainer = get_regression_trainer(**kwargs)
+            trainer.train()
+            (a, b) = trainer.model.a.item(), trainer.model.b.item()
+            state = dataclasses.asdict(trainer.state)
+            self.assertTrue(os.path.isdir(os.path.join(tmpdir, "checkpoint-5")))
+
+            # `model_path` is the deprecated name of `resume_from_checkpoint`
+            for train_kwargs in [
+                {"resume_from_checkpoint": False},
+                {"resume_from_checkpoint": None},
+                {"resume_from_checkpoint": ""},
+                {"model_path": False},
+            ]:
+                with self.subTest(**train_kwargs):
+                    trainer = get_regression_trainer(**kwargs)
+                    with patch.object(trainer, "_load_state_dict_in_model") as load_mock:
+                        trainer.train(**train_kwargs)
+                    load_mock.assert_not_called()
+                    self.assertEqual(a, trainer.model.a.item())
+                    self.assertEqual(b, trainer.model.b.item())
+                    self.check_trainer_state_are_the_same(state, dataclasses.asdict(trainer.state))
+
     @require_torch_non_multi_gpu
     def test_resume_training_with_randomness(self):
         # This test will fail flakily for more than 1 GPUs since the result will be slightly more different
All done! ✨ 🍰 ✨
2 files would be left unchanged.

~~~

**Assistant**

~~~
The pytest output stops without a summary line, so I can't count that run as a pass yet. I'll find out why.
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/test_trainer.py -v > /tmp/o.txt 2>&1; echo \"rc=$?\"; grep -aE \"PASSED|FAILED|SKIPPED|ERROR\" /tmp/o.txt | cut -c1-150; tail -c 1500 /tmp/o.txt",
 "timeout_s": 1200
}
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; python -m pytest tests/test_trainer_callback.py -q > /tmp/c.txt 2>&1; echo \"rc=$?\"; tail -3 /tmp/c.txt; free -m; nproc",
 "timeout_s": 600
}
~~~

**Result 15**

~~~
exit code 0, 38.7s
rc=1
tests/test_trainer.py::TrainerIntegrationPrerunTest::test_adafactor_lr_none PASSED [  2%]
tests/test_trainer.py::TrainerIntegrationPrerunTest::test_custom_optimizer PASSED [  4%]
tests/test_trainer.py::TrainerIntegrationPrerunTest::test_gradient_accumulation PASSED [  7%]
tests/test_trainer.py::TrainerIntegrationPrerunTest::test_model_init PASSED [  9%]
tests/test_trainer.py::TrainerIntegrationPrerunTest::test_reproducible_training PASSED [ 12%]
tests/test_trainer.py::TrainerIntegrationPrerunTest::test_trainer_with_datasets PASSED [ 14%]
tests/test_trainer.py::TrainerIntegrationTest::test_can_resume_training PASSED [ 17%]
tests/test_trainer.py::TrainerIntegrationTest::test_checkpoint_rotation PASSED [ 19%]
tests/test_trainer.py::TrainerIntegrationTest::test_data_is_not_parallelized_when_model_is_parallel SKIPPED [ 21%]
tests/test_trainer.py::TrainerIntegrationTest::test_dynamic_shapes PASSED [ 24%]
tests/test_trainer.py::TrainerIntegrationTest::test_early_stopping_callback PASSED [ 26%]
tests/test_trainer.py::TrainerIntegrationTest::test_evaluate PASSED      [ 29%]
tests/test_trainer.py::TrainerIntegrationTest::test_evaluation_iterable_dataset PASSED [ 31%]
tests/test_trainer.py::TrainerIntegrationTest::test_evaluation_with_keys_to_drop PASSED [ 34%]
tests/test_trainer.py::TrainerIntegrationTest::test_flos_extraction PASSED [ 36%]
tests/test_trainer.py::TrainerIntegrationTest::test_fp16_full_eval SKIPPED [ 39%]
tests/test_trainer.py::TrainerIntegrationTest::test_load_best_model_at_end PASSED [ 41%]
tests/test_trainer.py::TrainerIntegrationTest::test_log_level PASSED     [ 43%]
tests/test_trainer.py::TrainerIntegrationTest::test_mem_metrics PASSED   [ 46%]
tests/test_trainer.py::TrainerIntegrationTest::test_no_wd_param_group PASSED [ 48%]
tests/test_trainer.py::TrainerIntegrationTest::test_num_train_epochs_in_training PASSED [ 51%]
tests/test_trainer.py::TrainerIntegrationTest::test_number_of_steps_in_training PASSED [ 53%]
tests/test_trainer.py::TrainerIntegrationTest::test_predict PASSED       [ 56%]
tests/test_trainer.py::TrainerIntegrationTest::test_predict_iterable_dataset PASSED [ 58%]
tests/test_trainer.py::TrainerIntegrationTest::test_resume_training_with_frozen_params PASSED [ 60%]
tests/test_trainer.py::TrainerIntegrationTest::test_resume_training_with_gradient_accumulation PASSED [ 63%]
tests/test_trainer.py::TrainerIntegrationTest::test_resume_training_with_randomness PASSED [ 65%]
tests/test_trainer.py::TrainerIntegrationTest::test_run_seq2seq_double_train_wrap_once SKIPPED [ 68%]
tests/test_trainer.py::TrainerIntegrationTest::test_save_checkpoints PASSED [ 70%]
tests/test_trainer.py::TrainerIntegrationTest::test_train_and_eval_dataloaders PASSED [ 73%]
tests/test_trainer.py::TrainerIntegrationTest::test_trainer_eval_lm SKIPPED [ 75%]
tests/test_trainer.py::TrainerIntegrationTest::test_trainer_eval_mrpc SKIPPED [ 78%]
tests/test_trainer.py::TrainerIntegrationTest::test_trainer_works_with_dict PASSED [ 80%]
tests/test_trainer.py::TrainerIntegrationTest::test_training_arguments_are_left_untouched PASSED [ 82%]
tests/test_trainer.py::TrainerIntegrationTest::test_training_iterable_dataset PASSED [ 85%]
tests/test_trainer.py::TrainerIntegrationTest::test_training_with_resume_from_checkpoint_false PASSED [ 87%]
tests/test_trainer.py::TrainerIntegrationWithHubTester::test_push_to_hub SKIPPED [ 90%]
tests/test_trainer.py::TrainerIntegrationWithHubTester::test_push_to_hub_in_organization SKIPPED [ 92%]
tests/test_trainer.py::TrainerHyperParameterOptunaIntegrationTest::test_hyperparameter_search PASSED [ 95%]
nTest::test_resume_training_with_frozen_params PASSED [ 60%]
tests/test_trainer.py::TrainerIntegrationTest::test_resume_training_with_gradient_accumulation PASSED [ 63%]
tests/test_trainer.py::TrainerIntegrationTest::test_resume_training_with_randomness PASSED [ 65%]
tests/test_trainer.py::TrainerIntegrationTest::test_run_seq2seq_double_train_wrap_once SKIPPED [ 68%]
tests/test_trainer.py::TrainerIntegrationTest::test_save_checkpoints PASSED [ 70%]
tests/test_trainer.py::TrainerIntegrationTest::test_train_and_eval_dataloaders PASSED [ 73%]
tests/test_trainer.py::TrainerIntegrationTest::test_trainer_eval_lm SKIPPED [ 75%]
tests/test_trainer.py::TrainerIntegrationTest::test_trainer_eval_mrpc SKIPPED [ 78%]
tests/test_trainer.py::TrainerIntegrationTest::test_trainer_works_with_dict PASSED [ 80%]
tests/test_trainer.py::TrainerIntegrationTest::test_training_arguments_are_left_untouched PASSED [ 82%]
tests/test_trainer.py::TrainerIntegrationTest::test_training_iterable_dataset PASSED [ 85%]
tests/test_trainer.py::TrainerIntegrationTest::test_training_with_resume_from_checkpoint_false PASSED [ 87%]
tests/test_trainer.py::TrainerIntegrationWithHubTester::test_push_to_hub SKIPPED [ 90%]
tests/test_trainer.py::TrainerIntegrationWithHubTester::test_push_to_hub_in_organization SKIPPED [ 92%]
tests/test_trainer.py::TrainerHyperParameterOptunaIntegrationTest::test_hyperparameter_search PASSED [ 95%]
tests/test_trainer.py::TrainerHyperParameterRayIntegrationTest::test_hyperparameter_search
~~~

**Result 16**

~~~
exit code 0, 17.2s
rc=0
...                                                                      [100%]
3 passed in 4.88s
/usr/bin/bash: line 1: free: command not found
8

~~~

**Assistant**

~~~
All the other tests pass; the process dies inside the Ray hyperparameter-search test. I'll run that test on an untouched copy of HEAD to see whether my change causes it.
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; mkdir -p /tmp/base && git archive HEAD src tests setup.cfg conftest.py | tar -x -C /tmp/base; cd /tmp/base; PYTHONPATH=/tmp/base/src python -c 'import transformers; print(transformers.__file__)'; PYTHONPATH=/tmp/base/src python -m pytest tests/test_trainer.py -v -s -k Ray > /tmp/r.txt 2>&1; echo \"rc=$?\"; tail -c 1500 /tmp/r.txt; rm -rf /tmp/base; cd /testbed; git status --short",
 "timeout_s": 900
}
~~~

**Result 17**

~~~
exit code 0, 6.7s
fatal: pathspec 'conftest.py' did not match any files
/usr/bin/tar: This does not look like a tar archive
/usr/bin/tar: Exiting with failure status due to previous errors
/testbed/src/transformers/__init__.py
rc=4
============================= test session starts ==============================
platform linux -- Python 3.8.20, pytest-8.3.5, pluggy-1.5.0 -- /usr/local/bin/python
cachedir: .pytest_cache
rootdir: /tmp/base
plugins: xdist-3.6.1, timeout-2.4.0
collecting ... collected 0 items

============================ no tests ran in 0.02s =============================
ERROR: file or directory not found: tests/test_trainer.py

 M src/transformers/trainer.py
 M tests/test_trainer.py

~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; mkdir -p /tmp/base && git archive HEAD | tar -x -C /tmp/base; cd /tmp/base; export PYTHONPATH=/tmp/base/src; python -c 'import transformers; print(transformers.__file__)'; grep -c \"or an empty path\" src/transformers/trainer.py; python -m pytest tests/test_trainer.py -v -s -k Ray > /tmp/r.txt 2>&1; echo \"rc=$?\"; tail -c 1800 /tmp/r.txt; rm -rf /tmp/base; cd /testbed; git status --short",
 "timeout_s": 900
}
~~~

**Result 18**

~~~
exit code 0, 27.0s
/tmp/base/src/transformers/__init__.py
0
rc=1
g: Could not find TensorRT
============================= test session starts ==============================
platform linux -- Python 3.8.20, pytest-8.3.5, pluggy-1.5.0 -- /usr/local/bin/python
cachedir: .pytest_cache
rootdir: /tmp/base
configfile: pyproject.toml
plugins: xdist-3.6.1, timeout-2.4.0
collecting ... collected 40 items / 38 deselected / 2 selected

tests/test_trainer.py::TrainerHyperParameterRayIntegrationTest::test_hyperparameter_search No `resources_per_trial` arg was passed into `hyperparameter_search`. Setting it to a default value of 1 CPU for each trial.
2026-12-23 06:51:45,117	WARNING utils.py:593 -- Detecting docker specified CPUs. In previous versions of Ray, CPU detection in containers was incorrect. Please ensure that Ray has enough CPUs allocated. As a temporary workaround to revert to the prior behavior, set `RAY_USE_MULTIPROCESSING_CPU_COUNT=1` as an env var before starting Ray. Set the env var: `RAY_DISABLE_DOCKER_CPU_WARNING=1` to mute this warning.
2026-12-23 06:51:45,144	WARNING services.py:1826 -- WARNING: The object store is using /tmp instead of /dev/shm because /dev/shm has only 67108864 bytes available. This will harm performance! You may be able to free up space by deleting files in /dev/shm. If you are inside a Docker container, you can increase /dev/shm size by passing '--shm-size=0.73gb' to 'docker run' (or add it to the run_options list in a Ray cluster config). Make sure to set this to more than 30% of available RAM.
2026-12-23 06:51:46,886	INFO worker.py:1636 -- Started a local Ray instance.
[2026-12-23 06:51:47,504 E 1086 1086] core_worker.cc:193: Failed to register worker 01000000ffffffffffffffffffffffffffffffffffffffffffffffff to Raylet. IOError: [RayletClient] Unable to register worker with raylet. No such file or directory
 M src/transformers/trainer.py
 M tests/test_trainer.py

~~~

**Assistant**

~~~
`Trainer.train(resume_from_checkpoint=False)` no longer crashes: it now trains from the start, the same as passing `None`.

**The fix** is in `src/transformers/trainer.py`. `False` was getting past the `is not None` check and being used as a path. As the issue suggests, `train()` now turns any falsy value into `None`. I put this just after the deprecated `model_path` argument is read, not on the first line, so `model_path=False` works too. I also added a line to the docstring saying what `False` does.

**One side effect:** an empty string now also means "don't resume". Before, `""` was treated as a path to the current directory.

**Tests:** I added `test_training_with_resume_from_checkpoint_false` to `tests/test_trainer.py`. It checks `False`, `None`, `""` and `model_path=False` with checkpoints already in the output directory. In each case no checkpoint is loaded and the results match a normal run. The test failed with the issue's `TypeError` before the fix and passes now.

The other tests in `tests/test_trainer.py` and `tests/test_trainer_callback.py` pass or are skipped, except the two Ray hyperparameter-search tests, which I couldn't check. Ray can't start its worker in this container and kills the test process; the same thing happens on the original code. The DeepSpeed tests were not run.
~~~

Session completed.
