<div align="center">

# ML / Agentic Chip Design

A curated list of ML and agentic chip design papers from 2020 onwards, grouped by domain and then by year.
Maintained by [Sukanta Dey](https://github.com/thesukantadey).

<br>

[![Maintained by Sukanta Dey](https://img.shields.io/badge/Maintained_by-Sukanta_Dey-0f766e?style=for-the-badge)](https://github.com/thesukantadey)

[Featured](#featured) · [Recent](#recent) · [Open problems](#open-problems) · [Surveys](#surveys-and-domain-models) · [RTL](#rtl-generation) · [Verification](#verification-testbench-and-debug) · [Analog circuits](#analog-and-mixed-signal-circuits) · [Analog layout](#analog-and-custom-layout) · [Placement and timing](#placement-routing-timing-and-qor) · [Cells and datapath](#standard-cell-layout-and-datapath) · [Power grid](#power-grid-and-reliability) · [Full flow](#full-flow-agents-and-design-data)

</div>

---

Each paper is listed once, under its main domain. Years follow the arXiv or proceedings date. Two papers accepted to AAAI 2027 were posted in December 2026, so they sit in 2026 with that venue noted. This index has no paper dated 2027.

## Featured

The three papers this index opened with. They are also in the domain tables below.

| Paper | Domain | Link |
| --- | --- | --- |
| Long-Horizon Analog Design Bench | [Analog and mixed-signal circuits](#analog-and-mixed-signal-circuits), 2026 | [arXiv:2609.33356](https://arxiv.org/abs/2609.33356) · [Site](https://analog-design-bench.tokenzhang.com/) · [Code](https://github.com/Arcadia-1/analog-design-bench) |
| LLM Agents Can Beat Commercial EDA Tool from Scratch | [Placement, routing, timing, and QoR](#placement-routing-timing-and-qor), 2026 | [arXiv:2612.35488](https://arxiv.org/abs/2612.35488) |
| BeyondDRC: Stress-Testing LLM Agents Against Human Experts in Analog IC Layout | [Analog and custom layout](#analog-and-custom-layout), 2026 | [arXiv:2612.35410](https://arxiv.org/abs/2612.35410) · [Code](https://github.com/LiixTT/BeyondDRC) |
| Razavi-Bench: Tracking AI Progress in Analog Circuit Reasoning | [Analog and mixed-signal circuits](#analog-and-mixed-signal-circuits), 2026 | [arXiv:2611.20935](https://arxiv.org/abs/2611.20935) · [Site](https://razavi-bench.tokenzhang.com/) |

## Recent

The closest follow-ons and the later 2026 additions. Same papers as in the domain tables.

| Paper | Domain | Link |
| --- | --- | --- |
| MetaEDA-Bench | [Full-flow agents and design data](#full-flow-agents-and-design-data), 2026 | [arXiv:2612.35130](https://arxiv.org/abs/2612.35130) · [Site](https://metaeda-bench.com/) |
| AnalogLayoutWorld | [Analog and custom layout](#analog-and-custom-layout), 2026 | [arXiv:2611.16991](https://arxiv.org/abs/2611.16991) · [Code](https://github.com/Nova-Silicon/AnalogLayoutWorld) |
| AMS-LayoutBench | [Analog and custom layout](#analog-and-custom-layout), 2026 | [arXiv:2612.24915](https://arxiv.org/abs/2612.24915) |
| EDATracer | [Full-flow agents and design data](#full-flow-agents-and-design-data), 2026 | [arXiv:2608.04032](https://arxiv.org/abs/2608.04032) |
| Can AI Agents Really Complete RTL-to-GDS? | [Full-flow agents and design data](#full-flow-agents-and-design-data), 2026 | [arXiv:2607.17528](https://arxiv.org/abs/2607.17528) · [FluxBench](https://fluxbench.net/) |
| RFChipAgent | [Analog and mixed-signal circuits](#analog-and-mixed-signal-circuits), 2026 | [arXiv:2610.10858](https://arxiv.org/abs/2610.10858) |
| Retrieve, Schedule, Reflect | [Placement, routing, timing, and QoR](#placement-routing-timing-and-qor), 2026 | [arXiv:2603.13767](https://arxiv.org/abs/2603.13767) · [Code](https://github.com/YiKangOY/LLM-PO) |
| NetPilot | [Verification, testbench, and debug](#verification-testbench-and-debug), 2026 | [arXiv:2612.35246](https://arxiv.org/abs/2612.35246) |
| AnalogTriage (AAAI 2027) | [Analog and mixed-signal circuits](#analog-and-mixed-signal-circuits), 2026 | [arXiv:2612.23942](https://arxiv.org/abs/2612.23942) |
| SILICONBENCH-V1.0 | [Full-flow agents and design data](#full-flow-agents-and-design-data), 2026 | [arXiv:2612.20526](https://arxiv.org/abs/2612.20526) |
| Graph-grounded analog testbench agent (AAAI 2027) | [Verification, testbench, and debug](#verification-testbench-and-debug), 2026 | [arXiv:2612.14480](https://arxiv.org/abs/2612.14480) |
| VeriPower | [Verification, testbench, and debug](#verification-testbench-and-debug), 2026 | [arXiv:2612.01084](https://arxiv.org/abs/2612.01084) |
| IC-Atlas | [Full-flow agents and design data](#full-flow-agents-and-design-data), 2026 | [arXiv:2612.04375](https://arxiv.org/abs/2612.04375) |

## Open problems

Legal Verilog, a DRC-clean layout, and a netlist that simulates once are now common results. The open problems are the ones the 2024–2026 benchmarks still fail.

**Electrical closure for analog design.** On Analog Design Bench, full-specification pass rates run from 5.3% to 98.7%. Most failures are electrical. A matching reference topology helps. A generic skill document does little. The open problem is finishing a hours-long sizing loop against the spec.

**Analog layout a human would sign.** BeyondDRC finds frontier agents passing basic verification, then losing to expert layouts on at least one stress test for 94.5% of those passing layouts. Via redundancy is almost always missing. AMS-LayoutBench and AnalogLayoutWorld point at the same hole: mismatch, connectivity, and layout quality past a binary DRC score.

**EDA tools written by agents, beyond a few designs.** One 2026 result reports agent-written placement and routing beating OpenROAD and a commercial flow on seven RISC-V designs. MetaEDA-Bench still treats building RTL, placement, clock-tree, routing, and DRC-repair tools as an unsolved evaluation. Transfer across blocks and PDKs is open.

**RTL-to-GDS that survives signoff.** FluxBench, SILICONBENCH, and IC-Atlas ask whether an agent can finish synthesis, placement, routing, and ECO, then meet coupled constraints. Scheduling an existing QoR loop, as in Retrieve, Schedule, Reflect, leaves ownership of signoff open.

**Verification that is safe to trust.** Assertion generation, mutation testing, and testbench repair are active. The open problem is a checker that catches real failures and does not reject correct RTL.

**Predictors wired into the agent.** Power-grid and CircuitNet models already predict electromigration, IR drop, congestion, and timing. Layout agents still do not use that class of model to choose the next edit. Reliability failures in BeyondDRC are the same effects those models were built to see.

**Evidence the flow already wrote down.** EDATracer exists because scripts, logs, netlists, extraction, LVS, and signoff reports are still hard for an agent to use.

**A shared definition of done.** The new benchmarks are small, mostly one open PDK, and they do not yet share one closure metric across analog, digital, and signoff.

## Surveys and domain models

| Year | Venue | Paper | Link |
| --- | --- | --- | --- |
| 2021 | Integration | Machine Learning Techniques in Analog/RF Integrated Circuit Design, Synthesis, Layout, and Test | [Elsevier](https://doi.org/10.1016/j.vlsi.2020.11.006) |
| 2023 | arXiv | LLM4EDA: Emerging Progress in Large Language Models for Electronic Design Automation | [2401.12224](https://arxiv.org/abs/2401.12224) |
| 2023 | arXiv | ChipNeMo: Domain-Adapted LLMs for Chip Design | [2311.00176](https://arxiv.org/abs/2311.00176) |
| 2025 | arXiv | A Survey of Research in Large Language Models for Electronic Design Automation | [2501.09655](https://arxiv.org/abs/2501.09655) |
| 2025 | arXiv | A Survey of Circuit Foundation Model: Foundation AI Models for VLSI Circuit Design and EDA | [2504.03711](https://arxiv.org/abs/2504.03711) |

## RTL generation

| Year | Venue | Paper | Link |
| --- | --- | --- | --- |
| 2023 | arXiv | RTLLM: An Open-Source Benchmark for Design RTL Generation | [2308.05345](https://arxiv.org/abs/2308.05345) |
| 2023 | arXiv | VerilogEval: Evaluating Large Language Models for Verilog Code Generation | [2309.07544](https://arxiv.org/abs/2309.07544) |
| 2023 | arXiv | AutoChip: Automating HDL Generation Using LLM Feedback | [2311.04887](https://arxiv.org/abs/2311.04887) |
| 2023 | arXiv | RTLCoder: Outperforming GPT-3.5 in Design RTL Generation | [2312.08617](https://arxiv.org/abs/2312.08617) |
| 2024 | arXiv | BetterV: Controlled Verilog Generation with Discriminative Guidance | [2402.03375](https://arxiv.org/abs/2402.03375) |
| 2024 | arXiv | CodeV: Empowering LLMs with HDL Generation through Multi-Level Summarization | [2407.10424](https://arxiv.org/abs/2407.10424) |
| 2024 | arXiv | Revisiting VerilogEval: A Year of Improvements in LLMs for Hardware Code Generation | [2408.11053](https://arxiv.org/abs/2408.11053) |
| 2024 | arXiv, AAAI 2025 | VerilogCoder: Autonomous Verilog Coding Agents with Graph-based Planning and AST Waveform Tracing | [arXiv](https://arxiv.org/abs/2408.08927) · [OpenReview](https://openreview.net/forum?id=tEj3nN9Npj) |
| 2024 | arXiv | CraftRTL: High-quality Synthetic Data for Verilog, with Correct-by-Construction Repair | [2409.12993](https://arxiv.org/abs/2409.12993) |
| 2024 | arXiv, ICLAD 2025 | HiVeGen: Hierarchical LLM-based Verilog Generation for Scalable Chip Design | [arXiv](https://arxiv.org/abs/2412.05393) · [IEEE](https://doi.org/10.1109/iclad65226.2025.00031) |
| 2024 | IEEE LAD | MG-Verilog: Multi-grained Dataset Towards Enhanced LLM-assisted Verilog Generation | [IEEE](https://doi.org/10.1109/lad62341.2024.10691738) |
| 2024 | IEEE LAD | A Multi-Expert Large Language Model Architecture for Verilog Code Generation | [IEEE](https://doi.org/10.1109/lad62341.2024.10691683) |
| 2024 | ACM/IEEE MLCAD | PyHDL-Eval: An LLM Evaluation Framework for Hardware Design Using Python-Embedded DSLs | [IEEE/ACM](https://doi.org/10.1109/mlcad62225.2024.10740201) |
| 2024 | ACM/IEEE MLCAD | Rome was Not Built in a Single Step: Hierarchical Prompting for LLM-based Chip Design | [IEEE/ACM](https://doi.org/10.1109/mlcad62225.2024.10740247) |
| 2024 | ACM TODAES | VeriGen: A Large Language Model for Verilog Code Generation | [ACM](https://doi.org/10.1145/3643681) |
| 2025 | arXiv | DeepRTL: Bridging Verilog Understanding and Generation with a Unified Representation Model | [2502.15832](https://arxiv.org/abs/2502.15832) |
| 2025 | arXiv | QiMeng-CodeV-R1: Reasoning-Enhanced Verilog Generation | [2505.24183](https://arxiv.org/abs/2505.24183) |
| 2025 | ACM/IEEE DAC | PyraNet: A Multi-Layered Hierarchical Dataset for Verilog | [IEEE/ACM](https://doi.org/10.1109/dac63849.2025.11133406) |
| 2025 | DATE | HaVen: Hallucination-Mitigated LLM for Verilog Code Generation Aligned with HDL Engineers | [IEEE](https://doi.org/10.23919/date64628.2025.10993072) |
| 2025 | DATE | Improving LLM-Based Verilog Code Generation with Data Augmentation and RL | [IEEE](https://doi.org/10.23919/date64628.2025.10992897) |

## Verification, testbench, and debug

| Year | Venue | Paper | Link |
| --- | --- | --- | --- |
| 2024 | arXiv | AssertLLM: Generating Hardware Verification Assertions from Design Specifications | [2402.00386](https://arxiv.org/abs/2402.00386) |
| 2024 | arXiv | AutoBench: Automatic Testbench Generation and Evaluation Using LLMs for HDL Design | [2407.03891](https://arxiv.org/abs/2407.03891) |
| 2024 | arXiv | CorrectBench: Automatic Testbench Generation with Functional Self-Correction | [2411.08510](https://arxiv.org/abs/2411.08510) |
| 2024 | ACM/IEEE DAC | RTLFixer: Automatically Fixing RTL Syntax Errors with Large Language Models | [ACM](https://doi.org/10.1145/3649329.3657353) |
| 2024 | ACM/IEEE MLCAD | LLM Based Physical Verification Runset Generator | [IEEE/ACM](https://doi.org/10.1109/mlcad62225.2024.10740218) |
| 2025 | IEEE ICLAD | VeriDebug: A Unified LLM for Verilog Debugging via Contrastive Embedding and Guided Correction | [IEEE](https://doi.org/10.1109/iclad65226.2025.00026) |
| 2025 | ACM/IEEE DAC | Location is Key: Leveraging LLM for Functional Bug Localization in Verilog Design | [IEEE/ACM](https://doi.org/10.1109/dac63849.2025.11133280) |
| 2025 | ACM/IEEE MLCAD | LLM-assisted Path Exploration for RTL Verification | [IEEE/ACM](https://doi.org/10.1109/mlcad65511.2025.11189172) |
| 2025 | ACM/IEEE MLCAD | Firefly: Shedding Light on Verification Gaps using LLM-Powered Mutation Testing | [IEEE/ACM](https://doi.org/10.1109/mlcad65511.2025.11189125) |
| 2025 | ACM/IEEE MLCAD | LASSO: LLM-Aided Security Property Generation for Assertion-based SoC Verification | [IEEE/ACM](https://doi.org/10.1109/mlcad65511.2025.11189178) |
| 2025 | ACM/IEEE MLCAD | Hybrid-NL2SVA: Integrating RAG and Finetuning for LLM-based NL2SVA | [IEEE/ACM](https://doi.org/10.1109/mlcad65511.2025.11189208) |
| 2026 | ASP-DAC | AutoVeriFix: Automatically Correcting Errors in LLM-Generated Verilog Code | [IEEE](https://doi.org/10.1109/asp-dac66049.2026.11420300) |
| 2026 | arXiv | VeriPower: A Spiral Approach to Agentic Chip Design and Verification | [2612.01084](https://arxiv.org/abs/2612.01084) |
| 2026 | arXiv | NetPilot: A Tool-Augmented LLM Agent for Gate-Level Netlist Analysis and Transformation | [2612.35246](https://arxiv.org/abs/2612.35246) |
| 2026 | arXiv, AAAI 2027 | Graph-grounded LLM Agent for Self-evolving Analog Testbench Generation | [2612.14480](https://arxiv.org/abs/2612.14480) |

## Analog and mixed-signal circuits

Topology, sizing, schematic generation, and circuit-level agents. Layout papers are in the next section.

| Year | Venue | Paper | Link |
| --- | --- | --- | --- |
| 2020 | IEEE ISCAS | Deep Reinforcement Learning for Analog Circuit Sizing | [IEEE](https://doi.org/10.1109/iscas45731.2020.9181149) |
| 2020 | ACM/IEEE MLCAD | CALT: Classification with Adaptive Labeling Thresholds for Analog Circuit Sizing | [ACM](https://doi.org/10.1145/3380446.3430633) |
| 2020 | arXiv | Trust-Region Method with Deep Reinforcement Learning in Analog Design Space Exploration | [2009.13772](https://arxiv.org/abs/2009.13772) |
| 2020 | arXiv | Analog Circuit Design with Dyna-Style Reinforcement Learning | [2011.07665](https://arxiv.org/abs/2011.07665) |
| 2021 | ACM/IEEE MLCAD | A Circuit Attention Network for Robust Analog Transistor Sizing | [IEEE](https://doi.org/10.1109/mlcad52597.2021.9531156) |
| 2021 | arXiv | DNN-Opt: An RL Inspired Optimization for Analog Circuit Sizing using Deep Neural Networks | [2110.00211](https://arxiv.org/abs/2110.00211) |
| 2022 | ACM/IEEE MLCAD | Deep Reinforcement Learning for Analog Circuit Sizing with an Electrical Design Space and Sparse Rewards | [IEEE](https://doi.org/10.1109/mlcad55463.2022.9900083) |
| 2022 | arXiv | Domain Knowledge-Based Automated Analog Circuit Design with Deep Reinforcement Learning | [2202.13185](https://arxiv.org/abs/2202.13185) |
| 2022 | arXiv | Pretraining Graph Neural Networks for Few-shot Analog Circuit Modeling and Design | [2203.15913](https://arxiv.org/abs/2203.15913) |
| 2024 | arXiv | AnalogCoder: Analog Circuit Design via Training-Free Code Generation | [2405.14918](https://arxiv.org/abs/2405.14918) |
| 2024 | arXiv | LaMAGIC: Language-Model-based Topology Generation for Analog Integrated Circuits | [2407.18269](https://arxiv.org/abs/2407.18269) |
| 2025 | arXiv | AnalogGenie: A Generative Engine for Automatic Discovery of Analog Circuit Topologies | [2503.00205](https://arxiv.org/abs/2503.00205) |
| 2025 | arXiv | AnalogCoder-Pro: Unifying Analog Circuit Generation and Optimization via Multi-modal LLMs | [2508.02518](https://arxiv.org/abs/2508.02518) |
| 2025 | IEEE AICAS | Circuit-Agent: An LLM Agent Framework for Analog and Mixed-Signal Design Automation | [IEEE](https://doi.org/10.1109/aicas64808.2025.11173131) |
| 2025 | IEEE ISEDA | LLMACD: An LLM-Based Analog Circuit Designer Driven by Behavior Parameters | [IEEE](https://doi.org/10.1109/iseda65950.2025.11101244) |
| 2025 | IEEE NEWCAS | LLM-Based AI Agent for Sizing of Analog and Mixed Signal Circuit | [IEEE](https://doi.org/10.1109/newcas64648.2025.11107079) |
| 2026 | arXiv | Long-Horizon Analog Design Bench | [2609.33356](https://arxiv.org/abs/2609.33356) · [Site](https://analog-design-bench.tokenzhang.com/) · [Code](https://github.com/Arcadia-1/analog-design-bench) |
| 2026 | IEEE TCAS-I | EEsizer: LLM-Based AI Agent for Sizing of Analog and Mixed Signal Circuit | [IEEE](https://doi.org/10.1109/tcsi.2025.3646359) |
| 2026 | IEEE ISCAS | EEschematic: Multimodal-LLM Agent for Schematic Generation of Analog Circuits | [IEEE](https://doi.org/10.1109/iscas66217.2026.11562002) |
| 2026 | arXiv | RFChipAgent: Multi-Agentic AI Flow for Analog/RF Chip Design | [2610.10858](https://arxiv.org/abs/2610.10858) |
| 2026 | arXiv | Razavi-Bench: Tracking AI Progress in Analog Circuit Reasoning | [2611.20935](https://arxiv.org/abs/2611.20935) · [Site](https://razavi-bench.tokenzhang.com/) |
| 2026 | arXiv, AAAI 2027 | AnalogTriage: Repair-Routing Orchestration for Analog Circuit Generation | [2612.23942](https://arxiv.org/abs/2612.23942) · [Code](https://github.com/jellyfish-caption/AnalogTriage) |

## Analog and custom layout

| Year | Venue | Paper | Link |
| --- | --- | --- | --- |
| 2020 | IEEE/ACM ICCAD | The ALIGN Open-Source Analog Layout Generator | [ACM](https://doi.org/10.1145/3400302.3415784) |
| 2021 | IEEE Design & Test | MAGICAL: An Open-Source Fully Automated Analog IC Layout System from Netlist to GDSII | [IEEE](https://doi.org/10.1109/mdat.2020.3024153) |
| 2023 | ACM ISPD | The ALIGN Automated Analog Layout Engine | [ACM](https://doi.org/10.1145/3569052.3578916) |
| 2023 | IEEE TCAS-II | Tutorial and Perspectives on MAGICAL | [IEEE](https://doi.org/10.1109/tcsii.2022.3172869) |
| 2024 | arXiv | LayoutCopilot: An LLM-powered Multi-agent Framework for Interactive Analog Layout Design | [2406.18873](https://arxiv.org/abs/2406.18873) |
| 2026 | arXiv | BeyondDRC: Stress-Testing LLM Agents Against Human Experts in Analog IC Layout | [2612.35410](https://arxiv.org/abs/2612.35410) · [Code](https://github.com/LiixTT/BeyondDRC) |
| 2026 | arXiv | AnalogLayoutWorld: An Open Benchmark for Agentic Analog Layout Design | [2611.16991](https://arxiv.org/abs/2611.16991) · [Code](https://github.com/Nova-Silicon/AnalogLayoutWorld) |
| 2026 | arXiv | AMS-LayoutBench: Graded Physical Verification and Mismatch-Aware Evaluation of LLM Agents | [2612.24915](https://arxiv.org/abs/2612.24915) |

## Placement, routing, timing, and QoR

| Year | Venue | Paper | Link |
| --- | --- | --- | --- |
| 2020 | ACM ISPD | Placement Optimization with Deep Reinforcement Learning | [ACM](https://doi.org/10.1145/3372780.3378174) |
| 2020 | IEEE/ACM ICCAD | VLSI Placement Parameter Optimization using Deep Reinforcement Learning | [ACM](https://doi.org/10.1145/3400302.3415690) |
| 2021 | Nature | A Graph Placement Methodology for Fast Chip Design | [Nature](https://doi.org/10.1038/s41586-021-03544-w) |
| 2021 | ACM ISPD | Reinforcement Learning for Placement Optimization | [ACM](https://doi.org/10.1145/3439706.3446883) |
| 2022 | NeurIPS | MaskPlace: Fast Chip Placement via Reinforced Visual Representation Learning | [NeurIPS](https://doi.org/10.52202/068431-1744) · [arXiv](https://arxiv.org/abs/2211.13382) |
| 2022 | Science China / IEEE TCAD | CircuitNet: An Open-Source Dataset for Machine Learning in EDA | [arXiv](https://arxiv.org/abs/2208.01040) · [TCAD](https://doi.org/10.1109/tcad.2023.3287970) |
| 2023 | arXiv | ChiPFormer: Transferable Chip Placement via Offline Decision Transformer | [2306.14744](https://arxiv.org/abs/2306.14744) |
| 2023 | arXiv | Macro Placement by Wire-Mask-Guided Black-Box Optimization | [2306.16844](https://arxiv.org/abs/2306.16844) |
| 2023 | arXiv | The False Dawn: Reevaluating Google's Reinforcement Learning for Chip Macro Placement | [2306.09633](https://arxiv.org/abs/2306.09633) |
| 2023 | DATE | DeepTH: Chip Placement with Deep Reinforcement Learning Using a Three-Head Policy Network | [IEEE](https://doi.org/10.23919/date56975.2023.10137100) |
| 2023 | DATE | DTOC: Integrating Deep-Learning Driven Timing Optimization into a Commercial EDA Tool | [IEEE](https://doi.org/10.23919/date56975.2023.10137234) |
| 2023 | IEEE/ACM ICCAD | Accelerating Routability and Timing Optimization with CircuitNet | [IEEE](https://doi.org/10.1109/iccad57390.2023.10323938) |
| 2026 | arXiv | Retrieve, Schedule, Reflect: LLM Agents for Chip QoR Optimization | [2603.13767](https://arxiv.org/abs/2603.13767) · [Code](https://github.com/YiKangOY/LLM-PO) |
| 2026 | arXiv | LLM Agents Can Beat Commercial EDA Tool from Scratch | [2612.35488](https://arxiv.org/abs/2612.35488) |

## Standard-cell layout and datapath

| Year | Venue | Paper | Link |
| --- | --- | --- | --- |
| 2021 | ACM/IEEE DAC | PrefixRL: Optimization of Parallel Prefix Circuits using Deep Reinforcement Learning | [IEEE](https://doi.org/10.1109/dac18074.2021.9586094) · [arXiv](https://arxiv.org/abs/2205.07000) |
| 2021 | ACM/IEEE DAC | NVCell: Standard Cell Layout in Advanced Technology Nodes with Reinforcement Learning | [IEEE](https://doi.org/10.1109/dac18074.2021.9586188) · [arXiv](https://arxiv.org/abs/2107.07044) |
| 2023 | ACM ISPD | NVCell 2 | [ACM](https://doi.org/10.1145/3569052.3578920) |

## Power grid and reliability

Sukanta Dey's ML-for-EDA papers. 

| Year | Venue | Paper | Link |
| --- | --- | --- | --- |
| 2020 | DATE | PowerPlanningDL: Reliability-Aware Framework for On-Chip Power Grid Design using Deep Learning | [IEEE](https://doi.org/10.23919/date48585.2020.9116536) |
| 2020 | ACM TODAES | Machine Learning Approach for Fast Electromigration Aware Aging Prediction in Incremental Design of Large Scale On-chip Power Grid Network | [ACM](https://doi.org/10.1145/3399677) |
| 2021 | IEEE ISVLSI | Machine Learning for VLSI CAD: A Case Study in On-Chip Power Grid Design | [IEEE](https://doi.org/10.1109/isvlsi51109.2021.00075) |
| 2021 | Ph.D. Thesis | Design Methodology for On-Chip Power Grid Interconnect: AI/ML Perspective | [Scholar](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=3ZJX3IsAAAAJ&citation_for_view=3ZJX3IsAAAAJ:anDooRL1HQEC) |

## Full-flow agents and design data

| Year | Venue | Paper | Link |
| --- | --- | --- | --- |
| 2023 | arXiv | ChatEDA: A Large Language Model Powered Autonomous Agent for EDA | [2308.10204](https://arxiv.org/abs/2308.10204) |
| 2026 | arXiv | Can AI Agents Really Complete RTL-to-GDS? | [2607.17528](https://arxiv.org/abs/2607.17528) · [FluxBench](https://fluxbench.net/) |
| 2026 | arXiv | EDATracer: An Agentic Framework for Large-Scale EDA Artifact Analysis | [2608.04032](https://arxiv.org/abs/2608.04032) |
| 2026 | arXiv | IC-Atlas: Benchmarking AI Agents for Chip Design from Specifications to Physical Layout | [2612.04375](https://arxiv.org/abs/2612.04375) |
| 2026 | arXiv | SILICONBENCH-V1.0: Benchmarking Agents on Full-Stack Front-to-Back Silicon Engineering | [2612.20526](https://arxiv.org/abs/2612.20526) |
| 2026 | arXiv | MetaEDA-Bench: Can AI Agents Build the Tools That Design Chips? | [2612.35130](https://arxiv.org/abs/2612.35130) · [Site](https://metaeda-bench.com/) |

## How to cite

Cite this page if you use the reading list. Cite the individual papers for any result you rely on.

```bibtex
@misc{dey2026mlagentic,
  author       = {Sukanta Dey},
  title        = {{ML / Agentic Chip Design}: A Curated List of {ML} and Agentic Chip Design Papers from 2020 Onwards},
  year         = {2026},
  howpublished = {\url{https://thesukantadey.github.io/ML_Agentic_Chip_Design/}},
  note         = {GitHub: \url{https://github.com/thesukantadey/ML_Agentic_Chip_Design}}
}
```
PDF: [dey2026-ml-agentic-chip-design.pdf](https://github.com/thesukantadey/ML_Agentic_Chip_Design/blob/main/dey2026-ml-agentic-chip-design.pdf)



---

<div align="center">

  

**This page is maintained by [Sukanta Dey](https://github.com/thesukantadey).**

[Google Scholar](https://scholar.google.com/citations?user=3ZJX3IsAAAAJ&hl=en)

</div>
