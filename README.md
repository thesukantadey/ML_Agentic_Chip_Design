# ML / Agentic Chip Design
A living index of recent work on machine learning and AI agents for chip design: analog and mixed-signal circuits, layout, physical design, EDA tool construction, and verification.
Papers, benchmarks, and code live here so the set can grow in one place. Dates below are arXiv dates.
## Featured
### 1. Long-Horizon Analog Design Bench
**Agentic analog design · Benchmark**  
September 2026, revised December 2026 · [arXiv:2609.33356](https://arxiv.org/abs/2609.33356)
Fifty transistor-level analog and mixed-signal tasks from 17 chip designers. Agents use an open-source simulator. A separate verifier scores the circuit against electrical specifications. The main evaluation covers 27 agent configurations and 4,050 two-hour attempts, with full-specification pass rates from 5.3% to 98.7%. Most failures are electrical, not illegal netlists. Longer budgets and higher reasoning effort help. A task-matched reference topology helps more than a general skill document.
**Why it belongs:** the public test of whether coding agents can close hours-long analog design, not only write RTL.
[Paper](https://arxiv.org/abs/2609.33356) · [PDF](https://arxiv.org/pdf/2609.33356) · [Site](https://analog-design-bench.tokenzhang.com/) · [Code](https://github.com/Arcadia-1/analog-design-bench)
### 2. LLM Agents Can Beat Commercial EDA Tool from Scratch
**Agentic EDA · Physical design**  
21 December 2026 · [arXiv:2612.35488](https://arxiv.org/abs/2612.35488)
Asks whether an LLM agent can write placement and routing algorithms from scratch, using only PPA and verification feedback, without starting from OpenROAD or a commercial engine. On seven RISC-V designs at 45 nm and 7 nm, the paper reports tools that beat both baselines on five PPA metrics with zero DRC and DRV violations. The same line of work covers a shared tool scaffold transferred to an unseen design, a post-placement timing optimizer compared with the ISPD 2026 human winner, and face-to-face 3D layouts.
**Why it belongs:** evidence that agents can author EDA algorithms, not only call existing tools.
Ming Chen, Chengrui Gao, Rong-Xi Tan, Peng Xie, and coauthors.
[Paper](https://arxiv.org/abs/2612.35488) · [HTML](https://arxiv.org/html/2612.35488) · [PDF](https://arxiv.org/pdf/2612.35488)
### 3. BeyondDRC: Stress-Testing LLM Agents Against Human Experts in Analog IC Layout
**Analog layout · Reliability**  
21 December 2026 · [arXiv:2612.35410](https://arxiv.org/abs/2612.35410)
Thirty SkyWater SKY130A circuits anchored by 248 hours of full-custom human layouts. Passing DRC, LVS, extraction, and post-layout SPICE is treated as the starting point. Stress-Win% then compares via redundancy, electromigration, resistive substrate coupling, process gradient, and well proximity. Frontier models pass basic verification on most circuits. Under the held-out stress tests, 94.5% of those passing layouts still trail the human reference on at least one test. Human experts lead the strongest agent by 15.0 percentage points on Stress-Win%.
**Why it belongs:** separates a clean design-rule deck from a layout a designer would sign off.
Xintian Li, Zhishuai Zhang, and Lu Jie.
[Paper](https://arxiv.org/abs/2612.35410) · [PDF](https://arxiv.org/pdf/2612.35410) · [Code](https://github.com/LiixTT/BeyondDRC)
## Closest follow-ons
### 4. MetaEDA-Bench: Can AI Agents Build the Tools That Design Chips?
**Agentic EDA · Digital design**  
December 2026 · [arXiv:2612.35130](https://arxiv.org/abs/2612.35130)
MetaEDA is the task of building circuit-specific EDA tools. The benchmark uses the same 15 open-source circuits in 90 standalone tasks and 15 end-to-end tasks, covering RTL, gate-level netlists, placement, clock-tree synthesis, detailed routing, and DRC repair.
**Why it belongs:** the tool-building question next to paper 2.
[Paper](https://arxiv.org/abs/2612.35130) · [Site](https://metaeda-bench.com/)
### 5. AnalogLayoutWorld
**Analog layout · Benchmark**  
November 2026 · [arXiv:2611.16991](https://arxiv.org/abs/2611.16991)
Forty expert-reviewed SKY130 tasks. Agents turn fixed transistor-level netlists into layouts with their own harness and an open toolchain (gdsfactory, KLayout, Magic, Netgen, ngspice). Scoring covers DRC/LVS, parasitic extraction, post-layout electrical behavior, compactness, and engineering quality.
**Why it belongs:** open netlist-to-layout evaluation next to BeyondDRC.
[Paper](https://arxiv.org/abs/2611.16991) · [Code](https://github.com/Nova-Silicon/AnalogLayoutWorld) · [Protocol](https://github.com/Nova-Silicon/AnalogLayoutWorld/blob/main/docs/protocol.md)
### 6. AMS-LayoutBench
**Analog layout · Mismatch**  
15 December 2026 · [arXiv:2612.24915](https://arxiv.org/abs/2612.24915)
Eighteen fixed analog and mixed-signal SKY130 netlists. Scores design-rule violations at individual locations and connectivity on the extracted circuit graph, and checks behavior under device mismatch. Partial layout repairs get partial credit.
**Why it belongs:** a different layout score from BeyondDRC's reliability stress tests.
[Paper](https://arxiv.org/abs/2612.24915)
### 7. EDATracer: An Agentic Framework for Large-Scale EDA Artifact Analysis
**Agentic EDA · Design data**  
August 2026 · [arXiv:2608.04032](https://arxiv.org/abs/2608.04032)
Agents need to read the pile a flow actually emits: source, scripts, logs, netlists, and reports. EDATracer is a framework for that analysis, aimed at debugging and design-flow understanding across artifact types.
**Why it belongs:** the reading side of agentic EDA, including extraction, LVS, DRC, and signoff reports.
[Paper](https://arxiv.org/abs/2608.04032)
### 8. Can AI Agents Really Complete RTL-to-GDS?
**Agentic EDA · RTL-to-GDS**  
July 2026 · [arXiv:2607.17528](https://arxiv.org/abs/2607.17528)
Evaluates general-purpose coding agents on a PicoRV32 RTL-to-GDS flow with commercial tools: synthesis, physical implementation, and ECO. The companion site is FluxBench.
**Why it belongs:** a full commercial-tool flow, rather than RTL generation alone.
[Paper](https://arxiv.org/abs/2607.17528) · [FluxBench](https://fluxbench.net/)
### 9. RFChipAgent: Multi-Agentic AI Flow for Analog/RF Chip Design
**Analog / RF · Multi-agent**  
October 2026 · [arXiv:2610.10858](https://arxiv.org/abs/2610.10858)
A multi-agent flow for analog/RF design in which agents share the path from topology through schematic and testbench work, with the simulator in the loop.
**Why it belongs:** the RF counterpart to the analog-design benchmark.
Awani Khodkumbhe, Yunfei Feng, Raj Rangarajan, Kevin Wang, and Kamal Sahota.
[Paper](https://arxiv.org/abs/2610.10858)
### 10. Retrieve, Schedule, Reflect: LLM Agents for Chip QoR Optimization
**Physical design · QoR**  
March 2026 · [arXiv:2603.13767](https://arxiv.org/abs/2603.13767)
An agent that schedules timing, power, and area optimizations by calling EDA tools directly. Retrieval supplies expert flow knowledge. Reflection uses the Pareto result of each run.
**Why it belongs:** autonomous ECO-style iteration on an existing flow.
[Paper](https://arxiv.org/abs/2603.13767) · [Code](https://github.com/YiKangOY/LLM-PO)
## Also tracking
| Date | Work | What it adds |
| --- | --- | --- |
| 2026-12-15 | [AnalogTriage](https://arxiv.org/abs/2612.23942) | Repair routing for natural-language analog generation. [Code](https://github.com/jellyfish-caption/AnalogTriage). AAAI 2027. |
| 2026-12-13 | [SILICONBENCH-V1.0](https://arxiv.org/abs/2612.20526) | 94 repository-level tasks from 30 open SystemVerilog repos, front to back. |
| 2026-12-09 | [Graph-grounded analog testbench agent](https://arxiv.org/abs/2612.14480) | Self-evolving analog testbench generation on a circuit graph. AAAI 2027. |
| 2026-12-01 | [VeriPower](https://arxiv.org/abs/2612.01084) | Spiral design-and-check plugin for coding agents on the chip front end. |
| 2026-11-25 | [IC-Atlas](https://arxiv.org/abs/2612.04375) | 24 digital and 9 analog tasks from specification to physical layout. |
| 2026-12-21 | [NetPilot](https://arxiv.org/abs/2612.35246) | Tool-using agent for gate-level netlist analysis and edits. |
## Scope of this index
Kept in view: agentic EDA, analog and mixed-signal design, physical design, layout, and verification or signoff.
Out of the first cut: device modeling, pure RTL-generation leaderboards, and technology-CAD papers that do not evaluate an agent or a design benchmark.

