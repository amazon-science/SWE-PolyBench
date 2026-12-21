# Sapient Slingshot

## Overview

Sapient Slingshot is an autonomous software-engineering agent running on
GPT 5.6-sol. The agent works directly in the repository with writeTool, readTool, editFileTool, runTerminalCommandImplementation, findFilesConfig, grepToolConfig and getWorkspaceFilesListConfig

## SWE-PolyBench Verified Result

**203/382 resolved (53.14%)**

### Resolve Rate by Language

| Language | Resolved | Total | Resolve Rate |
| --- | ---: | ---: | ---: |
| Java | 35 | 69 | 50.7% |
| JavaScript | 49 | 100 | 49.0% |
| Python | 62 | 113 | 54.9% |
| TypeScript | 57 | 100 | 57.0% |


### Resolve Rate by Complexity

| Complexity | Resolved | Total | Resolve Rate |
| --- | ---: | ---: | ---: |
| Complexity 0 | 85 | 132 | 64.4% |
| Easy | 110 | 207 | 53.1% |
| Moderate | 8 | 41 | 19.5% |
| Hard | 0 | 2 | 0.0% |


### File Retrieval Metrics by Language

| Language | Recall | Precision | F1 |
| --- | ---: | ---: | ---: |
| Java | 0.70 | 0.86 | 0.74 |
| JavaScript | 0.65 | 0.85 | 0.70 |
| Python | 0.79 | 0.87 | 0.81 |
| TypeScript | 0.65 | 0.92 | 0.71 |


### File Retrieval Metrics Overall

| Metric | Score |
| --- | ---: |
| Recall | 0.70 |
| Precision | 0.87 |
| F1 | 0.74 |

### Node Retrieval Metrics by Language

| Language | Recall | Precision | F1 |
| --- | ---: | ---: | ---: |
| Java | 0.55 | 0.75 | 0.57 |
| JavaScript | 0.61 | 0.73 | 0.64 |
| Python | 0.64 | 0.80 | 0.67 |
| TypeScript | 0.53 | 0.64 | 0.54 |


### Node Retrieval Metrics Overall

| Metric | Score |
| --- | ---: |
| Recall | 0.59 |
| Precision | 0.74 |
| F1 | 0.61 |


### Validation

| Validation Check | Count |
| --- | ---: |
| Result files found | 382 |
| Result files included | 382 |
| Metrics files found | 381 |
| Metrics files included | 351 |
| Result instances without matching annotations | 0 |
| Metrics instances without matching annotations | 0 |
| Invalid/incomplete metrics files | 30 |

### First Invalid/Incomplete Metrics Files

| File | Validation Error |
| --- | --- |
| `mui__material-ui-17829_metrics.json` | Invalid `node_retrieval_metrics.recall` |
| `tailwindlabs__tailwindcss-550_metrics.json` | Invalid `node_retrieval_metrics.recall` |
| `mui__material-ui-23701_metrics.json` | Invalid `node_retrieval_metrics.recall` |
| `mui__material-ui-26061_metrics.json` | Invalid `node_retrieval_metrics.recall` |
| `mui__material-ui-20232_metrics.json` | Invalid `node_retrieval_metrics.recall` |
| `mui__material-ui-23229_metrics.json` | Invalid `node_retrieval_metrics.recall` |
| `sveltejs__svelte-3305_metrics.json` | Invalid `node_retrieval_metrics.recall` |
| `mui__material-ui-20657_metrics.json` | Invalid `node_retrieval_metrics.recall` |
| `mui__material-ui-28813_metrics.json` | Invalid `node_retrieval_metrics.recall` |
| `mui__material-ui-19257_metrics.json` | Invalid `node_retrieval_metrics.recall` |


## Evaluation Configuration

| Setting | Value |
| --- | --- |
| Model | `gpt-5.6-sol` |
| Inference | One final submitted patch per instance |
| Agent architecture | Single-agent free workflow |
| Dataset | SWE-PolyBench Verified, 382 instances |
| Languages | Java, JavaScript, Python, and TypeScript |

## Submitted Artifacts

| Artifact | Description |
| --- | --- |
| `all_preds.jsonl` | Final 382 predictions |
| `logs/` | Per-instance evaluation result and retrieval metrics |
| `trajs/` | Per-instance operational trajectories |
| `metadata.yaml` | Leaderboard metadata |
| `slingshot-logo.png` | Leaderboard logo |
