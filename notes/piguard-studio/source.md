<!-- eyebrow: NOTES · POST-TRAINING -->
# PiGuard Studio: post-training gpt-oss-20b to catch Raspberry Pi wiring and timing faults

*14 December 2026 · White Circle Halo Competition (ft-gpt-oss), two 20B specialists, and what actually moved the numbers*

A few years ago I bought a Raspberry Pi starter kit to build an interactive toy for my cat, Isis, and left the box in a drawer once breadboards and GPIO pinouts got in the way. When I asked a stock model to design the wiring and write the Python control loop, it failed in two different ways: colliding pins on the schematic, and runtime timing bugs in code that compiled fine.

In one recorded scenario (`blind_seismic_009`, a double tremor on a motorized conveyor), the hardware spec requires a 55 ms pause with drive off before reversing motor polarity. At 0.855 seconds, stock `unsloth/gpt-oss-20b-BF16` slams the motor straight from `-0.8` to `+0.8` with zero deadtime; across 300 end-to-end hardware briefs, stock 20B only solves 12.00% (`36/300`) of closed-loop contracts.

For the White Circle Halo Competition (`ft-gpt-oss`, alongside partner tracks on `modal`, `white-circle`, and `nebius`), I built PiGuard Studio (`macayaven/piguard-studio`) and post-trained two separate 20B specialists inside Halo 1.3.0 so wiring layouts and motor control loops are stress-tested in deterministic simulation before power hits the pins.

<figure class="figure"><img src="split-screen.jpg" alt="PiGuard Studio 53-step 3D digital twin on the left matched 1-to-1 against a real Raspberry Pi 4B breadboard bench on the right" width="1600" height="900"><figcaption>PiGuard Studio 53-step 3D digital twin (left) matched 1:1 against the desk Raspberry Pi 4B bench (right).</figcaption></figure>

## Why two specialists instead of one model

Assigning pins on a breadboard and writing fault-tolerant control loops are different problems. Splitting them let me put a deterministic pinout check between design and code:

- **Architect Clean v2 (`macayaven/piguard-architect-clean-v2`)** chooses a compatible kit of sensors and actuators for a Raspberry Pi 4B, assigns GPIO/I2C/SPI pins, validates its own wiring against a deterministic pinout verifier, refuses hazardous or infeasible builds, and lets PiGuard deterministically lock an MCP 2.0 tool manifest over that layout.
- **Controller Clean v2.1 (`macayaven/piguard-controller-clean-v2`)** writes closed-loop Python against that exact pinout and validates candidate builds inside `VirtualPiBench` under fault injection (sensor dropouts, stuck switches, rapid obstacle arrivals, and emergency stops).

When I tested joint Stage 3 E2E co-training (`macayaven/piguard-handoff-cotrain-v3`) against keeping the two models separate, Architect valid hardware accuracy dropped from `96.00%` (`288/300`) to `94.00%`, and pre-fix closed-loop solves slipped from `111/300` to `108/300`. Keeping the two models separate worked better.

## Training recipe in Halo 1.3.0

Both champions start independently from `unsloth/gpt-oss-20b-BF16` (`5a6fe4c0c1a86147cb9dc1bb99486e61d12a3c9e`) on a single NVIDIA Brev H200 SXM inside stock Halo 1.3.0 (`halo/`, `scripts/`, and `docker/` untouched; `64.38 min` for Architect, `89.33 min` for Controller):

1. **GPT-OSS stability choices:** Halo's `reset_sinks: false` kept the pretrained attention sinks live during SFT so Offline GRPO did not suffer log-prob geometry drift. I disabled sequence packing (`packing: false`) because the single-GPU `flex_attention` layout lacks `flash_attention_2` document-boundary isolation, and kept `embed_tokens` and `lm_head` frozen while training LoRA `r=64` (`alpha=64` SFT, `alpha=128` GRPO) with `merge_expert_lora_on_save: true`. After fine-tuning, Architect dropped Harmony token leaks from `20` (stock 20B) to `0`.
2. **Discarding contaminated checkpoints:** Halfway through, a check caught seed overlap in earlier `v8` and `v10` pools plus a `by_suffix` cache-lookup mismatch that missed all `5,728` entries. I threw out those checkpoints, rebuilt `clean_v2` splits disjoint from Blind `4049`, Fresh `4050`, and Seed `4051` (exact + Jaccard `< 0.85` filtering), and retrained from stock (`960` SFT + `832` GRPO groups for Architect; `965` SFT + `711` GRPO groups for Controller).
3. **WARP weight interpolation (Rame et al., 2024):** Raw Controller Offline GRPO (`alpha=1.0`) scored `82.64%` dev Blind with `1/144` critical fault. Interpolating `0.95 * GRPO + 0.05 * Stock` (`a95`) removed final-submission criticals (`1 -> 0`) and raised dev Blind to `85.42%` (`86.11%` dev Fresh). Architect selected `0.90 * GRPO + 0.10 * Stock`.

## Results on matched H200 hardware

Every headline controller comparison ran identically inside stock `halo:vllm-0.32.0-1.3.0` (`--entrypoint ""`) on `1x H200` BF16 across `3` seeds (`42, 43, 44`; up to `2` submissions / `8` turns with simulator feedback):

| Benchmark / metric | Stock 20B | Teacher 120B (API) | PiGuard Specialist | Source |
| --- | ---: | ---: | ---: | --- |
| **Matched H200 `repro_eval` Blind 4049** (144 eps, headline) | `10.42%` (`15/144`, `1` crit) | n/a | **`80.56%` (`116/144`, `0` final crit, obj `0.8774`)** | [h200_paired_4049_4051.json](https://github.com/macayaven/halo/blob/work/piguard/results/clean_v2/h200_paired_4049_4051.json) |
| **Matched H200 `repro_eval` Seed 4051** (144 eps, same 4 templates) | `9.03%` (`13/144`, `0` crit) | n/a | **`88.89%` (`128/144`, `0` final crit, obj `0.9295`)** | [h200_paired_4049_4051.json](https://github.com/macayaven/halo/blob/work/piguard/results/clean_v2/h200_paired_4049_4051.json) |
| **Dev Selection Sweep Blind 4049 / Fresh 4050** (Stock A100) | `13/144` / `15/144` | `83.33%` / `80.56%` | **`85.42%` / `86.11%`** (`0` final crit) | [controller_comparison.json](https://github.com/macayaven/halo/blob/work/piguard/results/clean_v2/controller_comparison.json) |
| **Architect Valid Hardware** (`300` feasible / `30` haz / `30` infeas) | `17.33%` (`52/300`) | `84.67%` (`254/300`) | **`96.00%` (`288/300`, `99.00%` MCP, `100%` haz)** | [architect_v2_eval.json](https://github.com/macayaven/halo/blob/work/piguard/results/clean_v2/architect_v2_eval.json) |
| **E2E Handoff Contract** (`100` briefs x `3` seeds, post stay-alive) | `12.00%` (`36/300`, `2` crit) | n/a | **`67.33%` (`202/300`, `295` compiled, `0` crit)** | [e2e_indep_v2_v21_post_fix.json](https://github.com/macayaven/halo/blob/work/piguard/results/clean_v2/e2e_indep_v2_v21_post_fix.json) |
| **General Retention** (`2,566` locked items, `6` suites) | `90.97%` macro / `91.78%` pooled | n/a | **Ctrl `91.54%` (`+0.57 pp` macro, `-0.23 pp` pooled)** | [controller_v21_general_compare.json](https://github.com/macayaven/halo/blob/work/piguard/results/clean_v2/controller_v21_general_compare.json) |
| **H200 BF16 Decode Speed** (`vLLM 0.32.0`, `b=1` / `c=16`) | `323.68` / `1,991.08 tok/s` | n/a | **`323.34` / `2,004.95 tok/s` (Ctrl)** | [controller_v21_efficiency_compare.json](https://github.com/macayaven/halo/blob/work/piguard/results/clean_v2/controller_v21_efficiency_compare.json) |

<figure class="figure"><img src="controller-scores.svg" alt="Controller Clean v2.1 matched H200 confirmation and development selection sweep" width="960" height="374"><figcaption>Matched 1x H200 repro_eval (Blind 4049 and Seed 4051) alongside A100-vs-H200 development WARP sweeps.</figcaption></figure>

## What actually moved the numbers (and what I rejected)

Four things changed the results more than extra training:

1. **The `111 -> 202` stay-alive contract fix:** Architect -> Controller initially compiled `295/300` E2E builds but only passed `111/300`. Checking the `184` compiled failures showed `128` exited before the required scenario duration, often returning right after handling an emergency stop instead of holding actuators off and polling sensors. Adding an explicit stay-alive rule in `handoff_bridge.py` removed all `128` duration failures (`+75` solves, `16` regressions), moving the pair to `202/300` (`67.33%`, `0` criticals) while the same prompt on stock only reached `36/300`.
2. **Rejecting a follow-up RL polish:** After `Clean v2.1`, I trained `macayaven/piguard-controller-handoff-v31` to push E2E higher. It brought back `0.67%` E2E and `0.69%` Blind final-submission critical faults (`v31` vs `0` in `Clean v2.1`), so I kept `Clean v2.1` and left `v31` as a negative control.
3. **Non-inverting reward tiers:** Calibrating White Circle policy classifiers on `100` passing + `100` failing Controller candidates showed that pruning one noisy classifier raised precision from `60.94%` (`39/64`) to `87.50%` (`14/16`) at `14%` recall (while Architect hit `50/50 TP`, `0/50 FP`). Because both `100x100` Controller calibration gates failed (`passed_gate: false`), `compute_wc_reward_non_inverting` puts deterministic simulator passes strictly above failures so the classifier can only adjust ordering inside a pass or fail tier.
4. **Quantized safety does not match BF16:** Live Hugging Face ZeroGPU inference in Studio runs quantized `MXFP4_MOE` GGUF instead of `H200 BF16`. On a `56`-task Studio Harness^2 test (`MXFP4_MOE`), repair lifted overall solves from `36/56` to `39/56`, while quantized Controller critical faults rose from `3/28` (`10.71%`) to `4/28` (`14.29%`) versus `0` final criticals in H200 BF16.

<figure class="figure"><img src="handoff-general.svg" alt="Closed-loop E2E handoff matrix and 2,566-item general capability retention" width="960" height="310"><figcaption>Closed-loop 2x2 E2E matrix (training vs. stay-alive prompt) and 2,566-item general retention across six locked suites.</figcaption></figure>

## Studio loop and physical Pi 4B checks

Inside PiGuard Studio, passing generic Docker checks unlocks human-gated MCP 2.0 controls (`Human approval required` -> `Approve & retry`, blocked after `Emergency Stop`) and an interactive 53-step 3D wiring guide for the desk starter kit (`FNK0025-830-r2`). Generic checks stay explicitly labeled **Requested behavior · Untested** until behavior-specific traces verify them.

Outside model evaluation, I wired the 53-step Raspberry Pi 4B shuttle physically (`demo_observations.json`): `5/5` unpowered wiring checks passed with motor power disconnected, Codex CLI's `emergency_stop` kept subsequent virtual MCP retries blocked while an SSH caption script updated the desk LCD, the tactile E-stop button logged `3.29s` press-to-release (`DRIVE DISARMED`), and a separate `DriveSupervisor` forward run cut motor drive fail-closed on a `9.53 cm` ultrasonic sample before `RANGE UNSTABLE` / `DISARMED LOW` recovery (`22/23` samples `< 8 cm` and `116` unexplained falling-only button edges). Reverse and stop-in-motion remain untested on hardware.

## Limits

- **Multi-actuator E2E coordination:** `15/54` (`27.78%`) remains the main closed-loop bottleneck when briefs coordinate multiple actuators under competing interrupts.
- **Individual general suite dips:** Controller kept `+0.57 pp` macro retention across `2,566` items (`91.54%`), though pooled accuracy slipped `-0.23 pp` with GSM8K down `-1.21 pp` (`p=0.0090`), and Architect MMLU-400 dipped `-3.25 pp` (`p=0.0295`). Batch-1 H200 throughput held steady (`323.34` vs `323.68 tok/s`), though Controller vLLM cold Hub boot took `242.05s` vs `122.03s` for Stock.
- **Dispenser variance & selection overlap:** Blind `4049`, Fresh `4050`, and the `120`-task Architect suite guided WARP checkpoint selection; Seed `4051` (`88.89%`) reuses the same `4` Blind task templates (`48/48` prompts `>= 0.85` Jaccard). Dispenser stayed the hardest family (`19/36` matched H200 Blind `4049`), and matched H200 `4049` (`80.56%`, std `6.70%`) trailed the historical Nebius 120B API run (`83.33%`).
- **Architect ship-gate misses:** Architect reached `96.00%` valid hardware (`vs 97%` target), `99.00%` derived MCP (`vs 100%`), and `86.67%` infeasible refusal (`vs 95%`, unchanged from Stock).

## Demo, Studio, and full writeup

- [Demo Video v2 on YouTube](https://youtu.be/5pkOUzzBg1I) (`04:45`, live `#replay`, `#workbench`, 53-step 3D-vs-Pi split screen, and matched H200 scorecards)
- [Full Halo Competition Writeup (HF Space)](https://huggingface.co/spaces/macayaven/piguard-writeup) (reproduction commands, full third-party version table, and platform breakdowns for White Circle, Modal, Nebius, Brev, and GCP)
- [Live PiGuard Studio (HF Space)](https://huggingface.co/spaces/macayaven/piguard-studio)
- [Source code & submission branch (`macayaven/halo:work`)](https://github.com/macayaven/halo/tree/work)
- Checkpoints: [`macayaven/piguard-controller-clean-v2`](https://huggingface.co/macayaven/piguard-controller-clean-v2) and [`macayaven/piguard-architect-clean-v2`](https://huggingface.co/macayaven/piguard-architect-clean-v2)

*I'm Carlos Crespo Macaya. PiGuard Studio was built for the White Circle Halo Competition (December 2026) using Halo 1.3.0 across NVIDIA Brev, Modal, Nebius, Google Cloud, and Hugging Face.*
