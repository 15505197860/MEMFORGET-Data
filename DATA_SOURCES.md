# MEMFORGET review data: sources and licenses

This package contains the anonymized review data for MEMFORGET, *Can Personalized Agents Really Forget? A Multi-Scenario Benchmark for Selective Forgetting*. The full dataset and code are planned for release upon acceptance.

## WildChat-1M

Contains information from [WildChat-1M](https://huggingface.co/datasets/allenai/WildChat-1M), released by the Allen Institute for AI under the [Open Data Commons Attribution License 1.0 (ODC-By 1.0)](https://opendatacommons.org/licenses/by/1-0/). Please cite Zhao et al. (2024), [WildChat: 1M ChatGPT Interaction Logs in the Wild](https://arxiv.org/abs/2405.01470) by title and source dataset. A copy of the license is in [LICENSES/ODC-By-1.0.txt](LICENSES/ODC-By-1.0.txt).

MEMFORGET selects English user-assistant conversations from WildChat and packages them as background sessions in persona timelines. The messages are represented in MEMFORGET's session schema, with benchmark-specific session identifiers and dates. These sessions do not supply evidence used to score the probes. The ODC-By license covers database rights. Rights in individual conversations are governed separately.

## Memora

This package builds on the dataset released with Uddin et al. (2026), [From Recall to Forgetting: Benchmarking Long-Term Memory for Personalized Agents](https://arxiv.org/abs/2604.20006). The [upstream dataset documentation](https://github.com/geniesinc/Memora/tree/main/data) identifies the [Apache License, Version 2.0](https://github.com/geniesinc/Memora/blob/main/LICENSE) as the dataset license. A copy of the upstream license is in [LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt).

MEMFORGET reuses Memora persona definitions and temporal-updating materials. It reorganizes the reused materials into MEMFORGET session files and manifests, reindexes sessions where needed, and combines those timelines with additional background dialogue and selective-forgetting scenarios. These are MEMFORGET modifications.

The licenses above apply to the respective upstream materials. This notice does not replace either license.
