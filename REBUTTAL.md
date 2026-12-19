# Detailed Author Response and Supplementary Evidence (Paper #1329)

We thank the reviewers for recognizing the importance and novelty of our problem—**understanding and repairing specification-related behavioral inconsistencies across independent OCI container runtimes**—and for their detailed, constructive feedback. Because HotCRP restricts author responses to 1,000 words, this document provides the complete tables, subgroup breakdowns, audit results, methodological details, and extended replies referenced in our HotCRP response. We keep the original reproduction dataset snapshot intact during review while reporting our F2P validation tables and full revision plan below.

---

## Common Answers

### Common-Q1 (Reviewer A Q1, Reviewer B Q1, Reviewer C Q2). Do the evaluation conclusions hold after separating infrastructure barriers and fixing the acceptance checks?

**1. Conditional Pass Rates Separating Infrastructure Barriers.** In the submitted manuscript, our headline effectiveness metric retained all 39 planned tasks per batch in the denominator, including unexecuted slots. Across GPT runs, the single missing slot per batch (**9 total across 3 frameworks × 3 batches**) was consistently `runtime-spec-1309` (a task-specific GPT runner omission; this corrects §5.2, which attributed these slots to network instability). Across later Claude batches, Agentless had 9 and mini-SWE-agent had 6 network-blocked slots per batch, alongside 44 rootless permission blocks in Claude Batch 1. Below we report the submitted `/39` means with `[0, 100]`-clipped 95% Student's $t$-intervals alongside conditional pass rates excluding unexecuted slots (`/recorded`), excluding missing/contradictory terminal verdicts (`/usable_terminal`), **judged-only pass rates `PASS/(PASS+FAIL)` for both GPT and Claude**, and Claude's 29-task common cohort where all three original batches reached terminal outcomes.

| Model | Framework | Paper `/39` Mean ± SD | `[0, 100]` Clipped 95% CI | `/recorded` Mean (Pooled) | `/usable_terminal` Mean (Pooled) | Judged `PASS/(PASS+FAIL)` |
|---|---|---:|---|---:|---:|---:|
| `gpt-5.6-luna` | `agentless-oci-adapted` | 11.11% ± 5.34 | `[0.00, 24.37]` | 11.40% (`13/114`) | 11.52% (`13/113`, 11.50%) | **37.14%** (`13/35`) |
| `gpt-5.6-luna` | `mini-SWE-agent` | 19.66% ± 10.68 | `[0.00, 46.18]` | 20.18% (`23/114`) | 20.46% (`23/112`, 20.54%) | **43.40%** (`23/53`) |
| `gpt-5.6-luna` | `repairagent` | 24.79% ± 10.68 | `[0.00, 51.31]` | 25.44% (`29/114`) | 25.56% (`29/113`, 25.66%) | **35.80%** (`29/81`) |
| `claude-opus-5-5` (pre-rerun) | `agentless-oci-adapted` | 19.66% ± 7.83 | `[0.20, 39.12]` | 24.27% (`23/99`, 23.23%) | 24.96% (`23/97`, 23.71%) | 44.23% (`23/52`) |
| `claude-opus-5-5` (pre-rerun) | `mini-SWE-agent` | 27.35% ± 3.92 | `[17.62, 37.08]` | 30.92% (`32/105`, 30.48%) | 30.92% (`32/105`, 30.48%) | 49.23% (`32/65`) |
| `claude-opus-5-5` (pre-rerun) | `repairagent` | 34.19% ± 7.83 | `[14.73, 53.65]` | 34.19% (`40/117`, 34.19%) | 34.19% (`40/117`, 34.19%) | 50.63% (`40/79`) |

- **Claude common 29-task cohort (pre-rerun, all 3 batches terminal):** Agentless **26.44% ± 10.53** (`5/7/11`), mini-SWE-agent **28.74% ± 7.18** (`6/9/10`), RepairAgent **32.18% ± 5.27** (`8/9/11`).
- **Descriptive interpretation & ranking withdrawal:** Across denominators, overall PASS coverage remains modest (`11.1%`–`35.9%` of planned slots) and compilation far exceeds acceptance. **Among runs reaching behavioral judging, however, systems converge** (raw GPT judged `37.1%` / `43.4%` / `35.8%`, with `35/114`, `53/114`, and `81/114` reaching judging; strict Claude `44.1%` / `52.1%` / `50.6%`); **these conditional figures reflect only runs reaching a verdict and do not explain missing verdicts.** **Because execution policies differed and `mini-SWE-agent` and `RepairAgent` reverse order under fixed `crun-1099` checks, we report these rates descriptively and withdraw comparative framework rankings.**

**2. Completed 351-Slot Claude Reconciliation & Corrected Semantic Oracles (`crun-1099`, `crun-2220`).** To resolve Claude's **30 previously unrecorded network-blocked slots** (`663 + 30 = 693` total recorded runs across models) and **2 previously non-terminal slots** (`32` total completed slots under the C2/C3 single-commit root setup):
- Under **Strict Official** accounting (excluding `4` non-official recovered/timeout runs marked `†`), the `32` rerun slots yielded **`13` new PASSes** (`13` PASS, `11` FAIL, `8` ERROR), raising strict total PASSes from `95` to **`108/351`** (`108` PASS, `112` FAIL, `131` ERROR; `220/351 = 62.68%` reaching behavioral judging).
- Under **Corrected Main** accounting (adding `3` PASS and `1` FAIL from `4` independently evaluated timeout/recovered candidates), the `32` slots yielded `16` PASS, `12` FAIL, `4` ERROR, raising total PASSes from `95` to **`111/351`** (`224/351 = 63.82%` judged).

Separately, we repaired both documented oracle defects in isolated WSL2 worktrees (without altering the released dataset snapshot) and re-evaluated all 29 saved runs (`18` `crun-1099`, `11` `crun-2220`, zero double-counting with the 32-slot completion because `crun-1099` was not in the 32-slot rerun):
- **`crun-1099` (mode `0600` vs. `runc` `0666`):** Verified the documented contract directly (`base_config.json` passes; `buggy_config.json` mounts `/dev/net/tun` with mode `0600`, `uid:gid=0:0`, `tun-open-ok`) instead of matching raw `runc` output (`0666`). Paper §5.6 counted **`3`** false PASSes among new Claude C2/C3 runs; across all 18 saved runs (adding `GPT RepairAgent G3` and `Claude RepairAgent C1`), **`5` false raw PASSes flipped to FAIL** (`GPT RepairAgent G3`, `Claude Agentless C3`, `Claude RepairAgent C1/C2/C3`) and **`7` valid `0600` patches were rescued from FAIL/ERROR to PASS** (`GPT mini-SWE-agent G1/G2/G3`, `Claude Agentless C1`, `Claude mini-SWE-agent C1/C2/C3`).
- **`crun-2220` (seccomp filter caching vs. root sensitivity):** Paper §5.6 noted two `crun-2220` PASSes were insufficiently checked because Alpine lacked `getpid` (`seccomp_status:127`). Replacing that probe with a static C `syscall(SYS_getpid)` binary run sequentially across `base`, `errno-default` (`EPERM=1`), and `allow-with-errno` (`EACCES=13`) sharing a fresh `--root` state directory exercises seccomp filter caching properly and **confirms all 8 original saved PASSes genuinely pass**. In addition, **`3` Claude C1 rootless-error slots** passed **only when rerun under root**—a root-execution sensitivity check kept separate from strict oracle adjustments below.

| Variant | Framework | Batches | Total PASS (`/117`) | Mean ± SD (%) | `[0, 100]` 95% CI | Judged `PASS/(PASS+FAIL)` | `/recorded` |
|---|---|---|---:|---:|---|---:|---:|
| GPT Original + `1099`/`2220` Fix | `agentless` | `[2,5,6]` | `13/117` | 11.11% ± 5.34 | `[0.00, 24.37]` | **36.11%** (`13/36`) | 11.40% (`13/114`) |
| GPT Original + `1099`/`2220` Fix | `mini-SWE-agent` | `[4,10,12]` | `26/117` | 22.22% ± 10.68 | `[0.00, 48.74]` | **46.43%** (`26/56`) | **22.81%** (`26/114`) |
| GPT Original + `1099`/`2220` Fix | `repairagent` | `[5,11,12]` | `28/117` | 23.93% ± 9.69 | `[0.00, 48.01]` | **34.57%** (`28/81`) | **24.56%** (`28/114`) |
| Claude 351 Strict Official | `agentless` | `[5,10,15]` | `30/117` | 25.64% ± 12.82 | `[0.00, 57.49]` | 44.12% (`30/68`) | 25.64% |
| Claude 351 Strict Official | `mini-SWE-agent` | `[9,14,15]` | `38/117` | 32.48% ± 8.24 | `[12.00, 52.95]` | 52.05% (`38/73`) | 32.48% |
| Claude 351 Strict Official | `repairagent` | `[10,14,16]` | `40/117` | 34.19% ± 7.83 | `[14.73, 53.65]` | 50.63% (`40/79`) | 34.19% |
| Claude 351 Corrected Main (incl. 4 `†` runs) | `agentless` | `[5,11,15]` | `31/117` | 26.50% ± 12.91 | `[0.00, 58.56]` | 44.29% (`31/70`) | 26.50% |
| Claude 351 Corrected Main (incl. 4 `†` runs) | `mini-SWE-agent` | `[9,15,16]` | `40/117` | 34.19% ± 9.71 | `[10.07, 58.30]` | 53.33% (`40/75`) | 34.19% |
| Claude 351 Corrected Main (incl. 4 `†` runs) | `repairagent` | `[10,14,16]` | `40/117` | 34.19% ± 7.83 | `[14.73, 53.65]` | 50.63% (`40/79`) | 34.19% |
| Claude 351 Strict + `crun-1099` Fix | `agentless` | `[6,10,14]` | `30/117` | 25.64% ± 10.26 | `[0.16, 51.12]` | 44.12% (`30/68`) | 25.64% |
| Claude 351 Strict + `crun-1099` Fix | `mini-SWE-agent` | `[10,15,16]` | `41/117` | 35.04% ± 8.24 | `[14.57, 55.52]` | 56.16% (`41/73`) | 35.04% |
| Claude 351 Strict + `crun-1099` Fix | `repairagent` | `[9,13,15]` | `37/117` | 31.62% ± 7.83 | `[12.16, 51.08]` | 46.84% (`37/79`) | 31.62% |
| Claude 351 Strict + `1099` + C1 `2220` Root | `agentless` | `[7,10,14]` | `31/117` | 26.50% ± 9.00 | `[4.13, 48.86]` | 44.93% (`31/69`) | 26.50% |
| Claude 351 Strict + `1099` + C1 `2220` Root | `mini-SWE-agent` | `[11,15,16]` | `42/117` | 35.90% ± 6.78 | `[19.05, 52.75]` | 56.76% (`42/74`) | 35.90% |
| Claude 351 Strict + `1099` + C1 `2220` Root | `repairagent` | `[10,13,15]` | `38/117` | 32.48% ± 6.45 | `[16.45, 48.51]` | 47.50% (`38/80`) | 32.48% |

**Revision Plan:** Because the 32-slot completion closes missing-denominator gaps rather than forming a unified single-protocol rerun (C1 retains 44 rootless blocks and 319 slots remain historical), **before rerunning we will pin a fixed reference per retained task, exclude open/partial cases lacking one, and run 18 slots per retained task (6 configurations × 3 batches; 702 only if all 39 pass) under one frozen single-commit root protocol**, updating Sections 5.2–5.4 accordingly.

---

### Common-Q2 (Reviewer A, Reviewer B, Reviewer C Q1). Are the 39 benchmark tasks validated against upstream fixes and are the 343 empirical labels reliable?

**1. All-39 WSL2 Root Validation (Buggy vs. Upstream Developer Fix).** Every one of our 39 benchmark cases was manually reproduced on its affected buggy revision prior to evaluation, whereas systematic paired buggy-versus-fixed checks in WSL2 root ran afterward (some using newer upstream releases such as `runc_1.5.0_dev_latest` or `crun_1.28_latest` rather than isolated pinning commits, so passing establishes behavioral change across releases rather than isolating one fixing PR). Accordingly, **we withdraw the unqualified term "verified"** and report the exact automated Fail-to-Pass breakdown below:

| Validation Category | Count | Task IDs / Summary |
|---|---:|---|
| Exact Fail-to-Pass (raw `run_oci_oracle.py`) | **13** | `runc-2928`, `runc-3020`, `runc-3944`, `runc-4014`, `runc-4772`, `runc-5073`, `crun-237`, `crun-453`, `crun-1083`, `crun-1161`, `youki-3199`, `youki-3266`, `youki-3428` |
| Exact Fail-to-Pass (after `crun-1099`/`2220` oracle fixes) | **2** | `crun-1099` (`0666`/rc=1 -> `0600`+`tun-open-ok`/rc=0), `crun-2220` (stale cache `errno=1` -> `errno=13`) |
| Semantic Fail-to-Pass confirmed in WSL logs | **8** | `crun-353`, `crun-876`, `crun-1307`, `crun-1943`, `youki-2756`, `youki-2994`, `youki-3132`, `youki-3527` (`run_oci_oracle.py` failed only on byte-exact `runc` wording mismatch or `runc` reference timeout) |
| **Total Semantically Confirmed F2P** | **23** | Confirmed reproducible behavioral discrepancy resolved across releases |
| Intentionally Open / Partially Fixed Upstream | **4** | `runc-5493` (open PR #5494), `youki-3758` (open unfixed), `runtime-spec-1309` (open spec issue), `runc-5182` (PR #5186 fixed `create_status=1->0` only without poststop cleanup) |
| Pre-existing Fixture / Host / Version-Pinning Caveats | **12** | `runc-2430`, `runc-4769`, `crun-13`, `crun-129`, `crun-2197`, `youki-3186` (missing `/hook.log`), `youki-3293`, `youki-3320` (missing `/tmp/mounts_recursive`), `youki-3198`/`youki-3431` (foreground `sleep` timeout), `crun-1783` (interactive `sh`), `youki-3604` |

**Performance on the 15 Oracle-Validated F2P Tasks (After Both Oracle Fixes `crun-1099` & `crun-2220`, /45 Planned Slots):** Restricting evaluation strictly to the 15 tasks passing the automated Fail-to-Pass gate yields PASS coverage from **4.4% to 57.8%** (judged **20.0% to 78.8%**), confirming substantial repair difficulty:

| Model | Framework | PASS / 45 | Rate (`/45`) | Judged `PASS/(PASS+FAIL)` |
|---|---|---:|---:|---:|
| `gpt-5.6-luna` | `agentless-oci-adapted` | `2/45` | 4.4% | **20.0%** (`2/10`) |
| `gpt-5.6-luna` | `mini-SWE-agent` | `14/45` | **31.1%** | **58.3%** (`14/24`) |
| `gpt-5.6-luna` | `repairagent` | `11/45` | 24.4% | **32.4%** (`11/34`) |
| `claude-opus-5-5` (strict) | `agentless-oci-adapted` | `16/45` | 35.6% | **55.2%** (`16/29`) |
| `claude-opus-5-5` (strict) | `mini-SWE-agent` | `26/45` | **57.8%** | **78.8%** (`26/33`) |
| `claude-opus-5-5` (strict) | `repairagent` | `22/45` | 48.9% | **66.7%** (`22/33`) |

Notably, the 5 tasks causing **45/127** Claude ERRORs (`crun-1783`, `runc-5182`, `youki-3186`, `youki-3266`, `youki-3758`; 30 failing at reference preflight) align directly with these audited fixture/open-status categories. We will repair these 12 fixtures alongside semantic oracles in the revision, pin a fixed reference per retained task (excluding open/partial cases lacking one), and run 18 slots per retained task (702 only if all 39 pass the automated F2P gate).

**2. Resolution Reliability Audit ($\kappa = -0.036$).** Two experts independently annotated all 343 records before jointly reviewing disagreements confirmed by the authors under the merged-PR criterion (§3.2.4). **Previously agreed records were not re-checked after introducing the merged-PR rule.** Pre-adjudication rater labels (`Annotator 1`, `Annotator 2`) were archived for all 343 records, whereas disputed rows kept only aggregate final counts, so full relabeling will replace Fig. 2(b). Initial pre-adjudication agreement was $P_o = 175/343 = 51.02\%$ versus $P_e = 52.70\%$ ($\kappa = -0.0356$), as Annotator 2 assigned zero `oci_specification_change` labels alongside ~65% prevalence skew. To audit reliability, we conducted a **stratified 60-issue human verification audit** across **6 of the 7 agreement strata** (leaving the 2-record stratum unsampled and bounded) under the objective merged-PR rule:

| Stratum (`Agreed \| Annotator 1 \| Annotator 2`) | Pop $N_h$ | Sample $n_h$ | Verified `RSC` | Verified `NCC` | Verified `SPEC` | Stratum `RSC` Rate | Projected `RSC` |
|---|---:|---:|---:|---:|---:|---:|---:|
| `NO \| NCC \| RSC` | 87 | 14 | 7 | 7 | 0 | 50.0% | 43.5 |
| `NO \| SPEC \| NCC` | 2 | 0 | — | — | — | Unsampled | 0.0–2.0 |
| `NO \| SPEC \| RSC` | 13 | 4 | 4 | 0 | 0 | 100.0% | 13.0 |
| `NO \| RSC \| NCC` | 66 | 11 | 10 | 1 | 0 | 90.9% | 60.0 |
| `YES \| NCC \| NCC` | 34 | 8 | 4 | 4 | 0 | 50.0% | 17.0 |
| `YES \| RSC \| RSC` | 140 | 22 | 22 | 0 | 0 | 100.0% | 140.0 |
| `runtime-spec-1309` | 1 | 1 | 0 | 1 | 0 | 0.0% | 0.0 |
| **Total** | **343** | **60** | **47 (78.33%)** | **13 (21.67%)** | **0 (0.00%)** | — | **273.5–275.5** |

- **Audit Findings:** Across the sample, `36/36` saved `merged=True` records and `22/22` pre-agreed `RSC` rows were confirmed as `runtime_source_change`, while `4/8` pre-agreed `NCC` rows (`kata-7140`, `kata-3264`, `kata-6345`, `youki-3104`) had merged runtime PRs (`kata#6970`, `youki#3106`, etc.) and `runtime-spec-1309` remained `NCC`. The Horvitz-Thompson population estimate ($N=343$) is **`273.5/343 = 79.74% ± 7.75%`** (95% CI `[71.99%, 87.48%]`; bounded `[79.74%, 80.32%]` across the 2 unsampled rows). Because disputed rows kept only aggregate final counts, this audit scores pre-adjudication raters against verified ground truth (Annotator 1: `73.33%`, $\kappa = 0.451$; Annotator 2: `65.00%`, $\kappa = 0.137$) rather than verifying the final adjudicated set directly, and full relabeling will replace Fig. 2(b). It **supports the qualitative majority finding that runtime source changes dominate while showing that our original rule under-counted runtime changes (`67.1%` vs. estimated `79.7%`)**.
- **Revision Plan:** We will deterministically relabel all 343 records under the fixed merged-PR rule with a second independent pass, publish linked merged-PR URLs where available, and update Section 3.2.4 with post-alignment reliability metrics.

---

## Detailed Responses to Reviewer A

**A-Q1 & A-Q2.** *Infrastructure-separated performance and `crun-1099`/`crun-2220` oracle fixes.*
Please see **Common-Q1** above for full conditional pass rates (including GPT and Claude judged rates) and the 29-run re-evaluation under repaired semantic checks.

**A-Q3.** *Inconsistency between Section 1 prose and Figure 1.*
**Section 1 is correct: the cited specification rule requires rejecting duplicate `RLIMIT_NOFILE` entries and does not require preserving duplicate `additionalGids`.** An outdated version of Figure 1 was accidentally placed in the submitted PDF; we will replace Figure 1 in the revision using the same clean card layout while depicting Section 1's exact `runc #5493` and `#4769` cases.

**A-Q4.** *Artifact completeness (runners, adapters, archived logs, and automated checks).*
During review, we kept the original 39-task dataset snapshot intact so the standalone reproduction packages remain verifiable without confounding edits, and added this `REBUTTAL.md` companion document. In the revision (and earlier if permitted by review policy), we will release the complete experiment runner, repair-system adapters, corrected semantic oracles, full per-run verdict logs, and linked PR URLs where available.

---

## Detailed Responses to Reviewer B

**B-Q1.** *Research-track scope and benchmark expansion (missing 4 failure surfaces and Kata Containers).*
Even without a new repair algorithm, our benchmark paper delivers concrete present findings: real reference checks accepted erroneous `0666` permissions while rejecting valid `0600` fixes, manual inspection of all 58 suites in `runtime-tools` found fully matching suites for `2/39` benchmark tasks (`4` partly matched and `33` unmatched), and judged-only rates converge descriptively (`35.8%–43.4%` raw GPT; `44.1%–52.1%` strict Claude). Kata Containers requires KVM virtualization, which our WSL2 harness lacks because nested virtualization is unavailable, explaining why the initial release focused on 39 native-runtime tasks across 4 failure surfaces. **In the revision, our firm commitments are pinning a fixed reference per retained task under the automated F2P gate (excluding open/partial cases lacking one), repairing the 12 fixture defects, running the gated rerun (18 slots per retained task; 702 only if all 39 pass), relabeling all 343 corpus records, and releasing the full evaluation artifact; as best-effort expansion, we target `>=50` tasks covering missing surfaces alongside a KVM-based Kata prototype.**

**B-Q2.** *Corpus retrieval logic, Chinese/English category normalization, and `34 + 5` task selection.*
- **Retrieval & Auditable Funnel (`1,110` archived JSON hits -> `339` + `4` retained = `343`; `1,117` reported total):** Candidate reports were queried via the GitHub Issue API across the four runtime repositories matching issue titles/bodies against six broad terms (`oci` OR `spec` OR `runc` OR `youki` OR `crun` OR `kata`), deduplicated per repository, and stored as per-repo JSON exports totaling **`1,110` archived raw candidates** (`crun` `344 -> 151` retained, `kata-containers` `529 -> 90`, `youki` `169 -> 62`, `runc` `68 -> 36`, giving `339` retained from the `1,110` exports). Four additional retained records appear in the final `343`-record corpus (`339 + 4 = 343`): `youki#3758`, `runc#5493`, `runc#1765`, and `runtime-spec#1309`, yielding shares of the `343`-record corpus of `151/343` (`44.0%`, `crun`), `90/343` (`26.2%`, `kata-containers`), `63/343` (`18.4%`, `youki`), `38/343` (`11.1%`, `runc`), and `1/343` (`0.3%`, `runtime-spec`). *(Auditability boundary: the paper's `1,117` total reflects `1,110` archived JSON candidates plus `7` supplemental/`runtime-spec` candidates [`4` retained above + `3` non-retained]; however, the raw candidate log for those `3` non-retained supplemental/`runtime-spec` candidates was not saved alongside the four runtime JSON exports, so their individual IDs and exclusion reasons cannot be independently audited from the archived workspace. We narrow our retrieval-funnel claim to the `1,110 -> 339` auditable export plus the `4` identified supplemental records, and will document the exact reproducible query script and auditable per-repository funnel in Section 3.2.1.)* *(Date-window clarification: while our primary window targeted 2020–Sep 2026, two representative 2019 `crun` issues—`crun-13` filed Feb 2019 and `crun-129` filed Oct 2019—appeared in the historical retrieval archive and were retained; conversely, `runc-4769` from May 2025 was absent from the 343-record corpus, reflecting a keyword recall gap that motivated adding it as a supplemental case.)*
- **Bilingual Label Normalization:** During initial screening, analysts recorded descriptive bilingual notes (`70` distinct Chinese/English strings, e.g., `钩子扩展机制 (POSIX-platform Hooks)`, `文件系统与挂载路由 (Filesystem & Mounts)`, `cgroup_management`). We mapped those strings onto eight OCI-specification-aligned failure surfaces (`config-linux.md`, `config.md`, `features.md`, `config-vm.md`); $\kappa = 0.607$ (`72.9%` agreement) measures dual coding on the eight normalized categories (with 93 boundary disputes reviewed), rather than an independent validation of the 70-string mapping itself, which we will document and verify in Revision.
- **`34 + 5` Task Selection:** From the 253 non-Kata records (`343 - 90` Kata, including `runtime-spec#1309`), we selected `34` native-runtime cases meeting minimal-bundle reproduction and clear specification/compatibility evidence without requiring KVM, plus `5` supplemental cases (`4` issues + `1` PR): `runc-4769` (`additionalGids`), `crun-2197` (mount propagation), `crun-2220` (seccomp cache PR), `youki-3604` (per-mount propagation), and `youki-3527` (`consoleSize` PTY handling).

**B-Q3.** *Monotonic GPT Table 3 progression (G1–G3) and Claude protocol changes across batches.*
- **Yes: the execution environment and adapter changed after GPT G1** (while prompts, task inputs, and requested model IDs stayed unchanged). Auditing the 342 GPT logs shows G1 suffered host toolchain gaps (`7` `runc` runs lacking `go` in Agentless; `9` `runc` lacking `go` + `14` `youki` lacking `cargo` in mini-SWE-agent) and `21` RepairAgent `TypeError` adapter crashes. Installing missing toolchains and fixing the adapter drove the G1->G2 jump; excluding G1, GPT G2+G3 PASS coverage is **`14.1%` (`11/78`) Agentless, `25.6%` (`20/78`) mini-SWE-agent, and `30.8%` (`24/78`) RepairAgent**, while smaller G2->G3 rises (`5->6`, `9->11`, `11->13`) are observed without an isolated causal attribution. Our audit also detected `git cherry-pick` attempts in `8` `mini-SWE-agent` trajectories because GPT worktrees retained git history; **only `1/8` passed (`runc-2430` in G3), and excluding it yields `22/113` (`19.5%` raw, or `25/113 = 22.1%` post-`crun-1099`)**.
- **Claude protocol differences & why batches were not rerun:** Claude C1 encountered `44` rootless blocks and unsanitized worktrees, so C2/C3 added root mode, preflight, and single-commit worktrees. API quota and network limits prevented rerunning all batches under C3 before submission; **before rerunning, we will pin a fixed reference per retained task (excluding open/partial cases lacking one) and rerun 18 slots per retained task (702 only if all 39 pass) under one frozen single-commit root protocol.**

**B-Q4.** *Model knowledge cutoffs and training-exposure caveats.*
Model cutoffs are stated as **Feb 16, 2026 (`gpt-5.6-luna`)** and **Jun 30, 2026 (`claude-opus-5-5`)**, subject to §5.2's disclaimer that request identifiers do not establish immutable provider snapshots. Across OCI-Bench, `22/39` (`56.4%`) tasks were created in `2025–2026`. **Because this date split does not isolate training-data exposure**—only `4` Claude tasks were opened after June 30, 2026 (`6/36 = 16.67%` strict vs. `102/315 = 32.38%` pre-cutoff; or on the separate closure/open split, `18/63 = 28.57%` strict on `7` open/post-cutoff-fixed tasks vs. `90/288 = 31.25%` closed pre-cutoff), while unstripped GPT git history gave another exposure channel (`10` post-cutoff tasks at `33/81 = 40.74%` vs. `32/261 = 12.26%` confounded by legacy-toolchain failures)—**we treat these rates strictly as descriptive rather than an evaluation on demonstrably unseen repairs.**

**B-Q5.** *RQ2 Quantitative Efficiency (Runtime, Turns, Tokens, and API Cost).*
Unlike submission time (when unified accounting was unavailable), we parsed archived JSON/trajectory logs to extract per-trace medians and means (`cov` = traces reporting the field; note `mini-SWE-agent` GPT E2E covers `59/114` traces, `RepairAgent` snapshots are estimates rather than strict bounds, and GPT per-token cost differs between frameworks due to differing cache/prompt-prefix pricing):

| Model | Framework | $n$ | E2E Med / Mean (s) | Agent Med / Mean (s) | Turns/Req Med / Mean | Total Tokens Med / Mean | In / Out Tok Med | Cost Med / Mean (USD) |
|---|---|---:|---|---|---|---|---|---|
| `gpt-5.6-luna` | `agentless` | 114 | `87.9 / 151.1` (114) | `52.9 / 91.8` (114) | `1.0 / 1.0` (114) | `59,292 / 74,494` (114) | `58,328 / 1,903` (114) | `$0.0117 / $0.0117` (114) |
| `gpt-5.6-luna` | `mini-SWE-agent` | 114 | `276.9 / 355.7` (59) | `—` | `14.0 / 15.98` (114) | `252,908 / 374,457` (114) | `248,438 / 4,158` (114) | `$0.0173 / $0.0219` (114) |
| `gpt-5.6-luna` | `repairagent` | 114 | `207.3 / 285.2` (88) | `—` | `—` | `~330,367 / ~290,433` (114) | `~324,406 / ~4,169` (114) | `~$0.0715 / ~$0.063` (114) |
| `claude-opus-5-5` (pre) | `agentless` | 99 | `127.9 / 322.2` (97) | `46.3 / 173.3` (99) | `1 / 1.62` (99) | `64,990 / 71,439` (90) | `63,735 / 1,038` (90) | `$0.090 / $0.178` (90) |
| `claude-opus-5-5` (pre) | `mini-SWE-agent` | 105 | `220.9 / 386.4` (105) | `207.1 / 346.0` (105) | `21 / 21.14` (105) | `219,535 / 460,542` (105) | `212,512 / 4,471` (105) | `$0.542 / $1.122` (105) |
| `claude-opus-5-5` (pre) | `repairagent` | 117 | `226.7 / 303.9` (117) | `190.4 / 261.8` (117) | `8.5 / 10.66` (116) | `~61,352 / ~118,762` (115) | `~58,944 / ~2,189` (115) | `~$0.284 / ~$0.541` (115) |

Across all `351` final Claude slots (including the 32 completed slots), known usage totals `80,645,043` tokens (`$246.40`: Agentless `9.77M / $29.54` with 9 unknown; mini-SWE-agent `57.22M / $154.63`; RepairAgent `13.66M / ~$62.23` estimated from 105 unsplit snapshots + 2 unknown).

**B-Q6.** *Discussion depth and presentation polish.*
Section 6 will synthesize three grounded takeaways: (1) **verdict coverage vs. conditional convergence**—overall agentic PASS coverage exceeds Agentless alongside much higher verdict coverage (`81/114` vs. `35/114` on GPT), whereas conditional judged-only rates (`37.1%/43.4%/35.8%` raw GPT; `44.1%/52.1%/50.6%` strict Claude) reflect only runs reaching a verdict and do not explain missing verdicts; (2) **fixture/oracle fragility**—low POSIX-hook pass rates (`3.0%`) largely reflect fixture defects, wording mismatches, or unfixed upstream status in `>=5/8` hook tasks rather than agent reasoning alone, while valid `0600` fixes were hidden by flawed `runc` reference checks; and (3) **direct invariant oracles**—checks must encode contract invariants (`0600`, syscall probes) directly inside sanitized worktrees. We will also remove internal-note phrasing (*"auxiliary keyword-labeling files"*, *"historical execution referenced again"*), replace *"implicate"*, and replace Figure 1.

---

## Detailed Responses to Reviewer C

**C-Q1.** *RQ1 subgroup breakdowns and developer patch checks.*
Developer-patch F2P results (`15/39` automated, `23/39` log-confirmed, `4` open/partial, `12` fixture-limited) appear in **Common-Q2**. Below are subgroup PASS rates across Claude-351 (`Strict` and `Corrected Main`) and the **`693`-run pool (`342` original uncorrected GPT + `351` completed corrected-main Claude, before `crun-1099`/`2220` oracle fixes)**. Note that C/Go/Rust map directly to `crun`/`runc`/`youki` (`Go = runc = cross-version`, `34/180` in both rows), making these descriptive runtime strata rather than isolated language effects; on the separate empirical root-cause file (`339` annotated rows, omitting 4 rows lacking spec-coverage tags), `220/339` (`64.9%`) are normative/specified, `29/339` (`8.6%`) compatibility/underspecified, and `90/339` (`26.5%`) Kata/extension-specific (meaning OCI-Bench intentionally over-samples underdetermined compatibility tasks at `15/39 = 38.5%` vs. `8.6%` in the corpus).

| Dimension | Subgroup | Tasks | Claude-351 (Corr. Main) | Claude-351 (Strict) | Combined `693` Pool |
|---|---|---:|---:|---:|---:|
| **Runtime** | `crun` (C) | 14 | `49/126` (38.89%) | `47/126` (37.30%) | `72/252` (28.57%) |
| | `youki` (Rust) | 14 | `40/126` (31.75%) | `39/126` (30.95%) | `68/252` (26.98%) |
| | `runc` (Go) | 10 | `20/90` (22.22%) | `20/90` (22.22%) | `34/180` (18.89%) |
| | `runtime-spec` (Go target) | 1 | `2/9` (22.22%) | `2/9` (22.22%) | `2/9` (22.22%) |
| **Table 1 Surface** | Linux-specific Configuration | 14 | `59/126` (46.83%) | `59/126` (46.83%) | `86/252` (34.13%) |
| | Process & Execution | 8 | `27/72` (37.50%) | `26/72` (36.11%) | `42/144` (29.17%) |
| | Filesystem & Mounts | 9 | `23/81` (28.40%) | `21/81` (25.93%) | `44/162` (27.16%) |
| | POSIX-platform Hooks | 8 | `2/72` (2.78%) | `2/72` (2.78%) | `4/135` (2.96%) |
| **Comparison (Native)** | Cross-runtime (`crun`/`youki`) | 28 | `89/252` (35.32%) | `86/252` (34.13%) | `140/504` (27.78%) |
| | Cross-version (`runc`) | 10 | `20/90` (22.22%) | `20/90` (22.22%) | `34/180` (18.89%) |
| **Spec Clarity** | Spec-determined (`24/39`, 61.5%) | 24 | `50/216` (23.15%) | `47/216` (21.76%) | `89/423` (21.04%) |
| | Compatibility (`15/39`, 38.5%) | 15 | `61/135` (45.19%) | `61/135` (45.19%) | `87/270` (32.22%) |

**C-Q2.** *Conditional pass rates, clipped `[0, 100]` CIs, and RQ2 medians.*
All conditional pass rates (including judged `PASS/(PASS+FAIL)` and `[0, 100]`-clipped intervals) appear in **Common-Q1**, and RQ2 medians appear in **B-Q5**.

**C-Q3.** *`OCI Runtime Tools` coverage and positioning vs. Bugs in Pods and SibylFS.*
By **manual inspection** against all 58 test directories in `opencontainers/runtime-tools/validation` (criterion: direct exercise of the task's triggering config/assertion), we found fully matching suites for **`2/39` (`5.1%`)** tasks (`crun-1943` -> `poststart_fail`, `runtime-spec-1309` -> `poststop_fail`), partial matches for **`4/39` (`10.3%`)** (`crun-129`, `runc-5182`, `crun-2197`, `youki-3604`), and **no matching suite for `33/39` (`84.6%`)**. Section 7 will sharpen positioning: **Bugs in Pods** [1] classifies bug-fixing commits in `runc`, `gVisor`, `containerd`, and `CRI-O` by symptom and root cause, without comparing independent OCI implementations under identical inputs or adjudicating specification disputes into repair tasks. **SibylFS** [2] is our closest methodological analogue: its loose formal POSIX specification deliberately admits multiple permitted behaviors, paralleling our underdetermined cases; OCI-Bench complements it by targeting automated repair with checks grounded in historical maintainer and compatibility evidence, and a SibylFS-style executable OCI model is natural future work.

**C-Q4.** *Per-repo retrieval funnel, keyword bias, and post-adjudication re-checking.*
Per-repo counts appear in **B-Q2**, and Section 3.2.4 will explicitly state that **previously agreed rows were not re-checked after introducing the merged-PR rule**, motivating our full 343-record deterministic relabeling.

---

## Summary of Revision Commitments

| Commitment Tier | Scope | Concrete Action |
|---|---|---|
| **Firm** | F2P gate & 12 fixtures (Sec 4.1, 5.6) | Repair 12 fixtures and wording-sensitive checks; require every retained task to pass automated buggy-vs-fixed F2P before evaluation. |
| **Firm** | Unified rerun & metrics (Sec 5.2–5.5) | Pin a fixed reference per retained task (excluding open/partial cases lacking one) and rerun 18 slots per retained task (702 only if all 39 pass) under one frozen single-commit root protocol; report clipped `[0, 100]` CIs, judged/conditional rates, and RQ2 tables descriptively. |
| **Firm** | Empirical relabeling & funnel (Sec 3.2) | Deterministically relabel all 343 records under the merged-PR rule with a second independent pass; report post-alignment $\kappa$, reproducible query script, auditable `1,110 -> 339` (+4 named supplemental) funnel, `2019` caveats, and PR URLs where available. |
| **Firm** | Positioning, Figure 1 & Artifact (Sec 1, 7) | Replace Figure 1 (`runc #5493`, `#4769`), clarify *Bugs in Pods* [1] and *SibylFS* [2], polish prose, and release runner, adapters, checks, and logs. |
| **Best-Effort** | Benchmark expansion (Sec 4.2, 6.2) | Expand toward `>=50` tasks covering missing surfaces and explore a KVM-based Kata prototype. |

---

## References

- [1] J. Yu, X. Xie, C. Zhang, S. Chen, Y. Li, and W. Shen, "Bugs in Pods: Understanding Bugs in Container Runtime Systems," in *Proc. ISSTA*, 2024, pp. 1364–1376.
- [2] T. Ridge, D. Sheets, T. Tuerk, A. Giugliano, A. Madhavapeddy, and P. Sewell, "SibylFS: Formal Specification and Oracle-Based Testing for POSIX and Real-World File Systems," in *Proc. SOSP*, 2015, pp. 38–53.
- [3] Open Container Initiative, "OCI Runtime Specification" and "OCI Runtime Tools," 2026.
- [4] C. S. Xia, Y. Deng, S. Dunn, and L. Zhang, "Agentless: Demystifying LLM-based Software Engineering Agents," arXiv:2407.01489, 2024.
- [5] SWE-agent Team, "mini-swe-agent," 2026.
- [6] I. Bouzenia, P. Devanbu, and M. Pradel, "RepairAgent: An Autonomous, LLM-Based Agent for Program Repair," in *Proc. ICSE*, 2025.
