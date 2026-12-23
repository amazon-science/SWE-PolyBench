# HMigBot · Claude Opus 5.6

**HMigBot resolved 295 of 382 tasks (77.23%) in our local evaluation on SWE-PolyBench Verified.**

| Language | Resolved | Rate |
|---|---:|---:|
| Java | 50/69 | 72.46% |
| JavaScript | 70/100 | 70.00% |
| TypeScript | 78/100 | 78.00% |
| Python | 97/113 | 85.84% |
| **Total** | **295/382** | **77.23%** |

| Task category | Resolved | Rate |
|---|---:|---:|
| Bug fix | 233/299 | 77.93% |
| Feature | 54/70 | 77.14% |
| Refactoring | 8/13 | 61.54% |

Mean file retrieval recall was 0.882, precision 0.776 and F1 0.773. We computed file metrics from the frozen predictions after grading. We did not compute node retrieval metrics.

## How HMigBot works

HMigBot uses a single agent. It looks for earlier changes to related code, writes tests for the issue and checks that the proposed fix preserves existing behavior. Only the implementation patch goes to the evaluator.

1. **Read the issue and trace the affected behavior.** The agent follows the code and looks at tests for related features. It can use path and content searches in Git history up to the task's base commit.
2. **Design tests before editing the implementation.** The agent starts with the reported example and looks for related inputs, defaults and behavior that should stay unchanged. It runs the tests and checks failures against the issue and the project's conventions.
3. **Edit and verify.** The same agent revises the implementation and runs local checks. The harness saves test changes separately and excludes them from the submitted patch.

The prompt requests this order. In 381 of 382 trajectories, the first successful edit to a retained test file preceded the first successful edit to a submitted file. We counted acknowledged edit and create operations on paths present in the final diffs. This measure does not establish a failing test before every fix.

## Execution and isolation

All tasks used the same frozen harness and `claude-opus-5-6` at high effort. Claude Code ran in non-interactive mode with its built-in tools disabled. HMigBot exposed four tools to the model, `bash`, `view`, `edit` and `create`. Median elapsed time for the final workspaces was 298 seconds.

- The model received the issue, repository name, working directory and language. The harness withheld benchmark IDs, hints, reference patches, evaluation tests and scoring output. The agent worked in the repository at `/testbed` or `/app`.
- Each workspace ran in a network-disabled container. The harness verified that HEAD matched the base commit, removed remotes and checked for later commits and unreachable objects. It masked package download caches and removed later copies of the same project found in 16 final workspaces. [Isolation records](isolation_audit.json) include the two interrupted workspaces as well.
- The model service used two subscription accounts. Fifteen tasks resumed the same conversation after a usage limit. Two more tasks, `trinodb__trino-3603` and `microsoft__vscode-122991`, had unfinished work when service was interrupted. The runner discarded those workspaces before grading and started fresh. In both restarts an initial connection failed before any model response. The trajectories include those interruptions. The runner used service status to decide retries.
- Generation and grading could overlap on different tasks. Grading took place in separate containers. No grade was returned to the solver. No prediction was selected or regenerated based on its score.
- During development, we tried earlier approaches on Verified tasks. We compared tests-first and direct solving with Opus 5.5 on 46 separate tasks outside Verified. All submitted patches come from the same frozen configuration.

## Evaluation environment

We used the [SWE-PolyBench evaluator](https://github.com/amazon-science/SWE-PolyBench/tree/1963184d8b6cc7120f195555c642b754a3d30840) with prebuilt x86-64 images on an Arm Mac. We allowed three hours for Java and one hour for other languages to accommodate emulation and dependency downloads. Where required, we used verified dependency caches and a CPU-compatible build of `hnswlib` 0.7.0. We kept the submitted patches, evaluation tests, test commands and scoring rules unchanged.

The evaluator requires all target tests to pass and no listed regression test to fail. Five passing tasks had missing regression names in the evaluator output.

## Reference similarity

After freezing the predictions, we compared changed lines outside test files using Python's `difflib.SequenceMatcher` with `autojunk=False`. We retained addition and deletion markers, removed whitespace and skipped blank lines and comment-only lines. Of 295 resolved patches, 52 (17.6%) scored at least 0.8, 37 at least 0.9 and 30 matched exactly under this normalization. These are public repositories. Training exposure is possible, and textual similarity alone cannot establish its cause.

## Artifacts

- [Predictions](all_preds.jsonl) contain the 382 submitted patches.
- [Evaluation files](logs/) contain a result and file retrieval metrics for each task.
- [Trajectories](trajs/) contain one chronological record per task, including tool inputs, captured results and recorded solver comments. Each record identifies the submitted patch by SHA-256. We omit transport metadata, opaque signatures, empty blocks and duplicate progress events. We redact personal details, credentials, machine-specific paths and terminal control codes from the traces. We normalize display whitespace in output. Commands with sensitive whitespace are marked as JSON strings.
- [Run statistics](stats.json) summarize timing and patch similarity.
- [Metadata](metadata.yaml) identifies the HMigBot leaderboard entry.
