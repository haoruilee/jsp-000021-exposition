# Verified Sources Registry — JSP-000021 (Schanuel's Conjecture)

All checks recorded below were executed on **2026-12-25** between `01:20:23Z` and `01:24:00Z`. No CAPTCHA or anti-bot challenge was bypassed; blocked URLs are recorded honestly.

## 1. Pinned Repository Snapshots

| Repository | Full Commit SHA | Commit / Merge Date (UTC) | Commit Summary |
| --- | --- | --- | --- |
| `openai/math` | `0a7d702ba75db81ba09de7600adeefcd637588c1` | `2026-12-12T17:28:30Z` | Merge PR #8 (`openai/codex/update-12-12`): December 12 manuscripts & Lean formalizations |
| `leanprover-community/mathlib4` *(pinned by `openai/math/lean/lake-manifest.json`)* | `d13f23b723b8a846827a245b89c10fc7d3f11612` | *(pin verified via `lake-manifest.json`)* | Lean toolchain `leanprover/lean4:v4.34.1` |
| `google-deepmind/formal-conjectures` *(Sutherland comparison pin)* | `dafc97c41c5b3807281840878d096534769e7876` | *(used by Sutherland's `schanuel/` & `bridges/`)* | `FormalConjectures/Wikipedia/Schanuel.lean` blob SHA `39f41d673976502022d2a68538119bd900796b85` |
| `google-deepmind/formal-conjectures` *(`main` at fetch time)* | `5f2098d5aa4410777edbbc2d49b5b8671eec7835` | `2026-12-23T21:23:27Z` | `Schanuel.lean` byte-identical to `dafc97c4` (same blob SHA `39f41d673976502022d2a68538119bd900796b85`) |
| `TheJustinSunPrize/awards` *(`main` at fetch time)* | `f6ef7124a8569d2549c2614c6cf64e8da9b32d5e` | `2026-11-25T08:37:13Z` | Move JSP-000007 Lean formalization to award register (#5639) |
| `TheJustinSunPrize/awards` *(renumbering commit)* | `c06d67a66a8b` | `2026-10-25T04:03:27Z` | `docs: update MathDB pilot, renumber catalog and simplify eligibility (#5135)` |

*(Other `openai/math` manifest pins checked: `aesop` `355695d523e41d0554926416cba2a2b3544fbbc9`, `Qq` `6a489d9af5d0c47e5b259e2e8bcdfc1811b5a259`, `batteries` `f2effa3d803fda822b1f97b806c47cf2adfbcbc2`.)*

---

## 2. Fetched Primary Files & HTTP Status

### 2.1 `openai/math` (pinned at `0a7d702ba75db81ba09de7600adeefcd637588c1`)

| Path / URL | Method / Status | Notes |
| --- | --- | --- |
| `https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/docs/382.md` | HEAD `200`; content fetched via GitHub API | Family 382 scope & Comparator links (7,353 bytes) |
| `https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/ComparatorChallenges/Schanuel.lean` | HEAD `200`; raw fetched | Apache-2.0 header from Formal Conjectures (`This file was modified.`) |
| `https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/Transcendence/Schanuel.lean` | HEAD `200`; content fetched via GitHub API *(one raw request returned transient `503 Backend.max_conn reached`)* | 17 lines (491 bytes); theorem `schanuel` at line 12 |
| `lean/OAI/NumberTheory/Transcendence/Schanuel/Statement.lean` | GitHub API `200` | 22 lines (699 bytes) |
| `lean/OAI/NumberTheory/Transcendence/Schanuel/Counterexample.lean` | GitHub API `200` | 72 lines (3,026 bytes) |
| `lean/OAI/NumberTheory/Transcendence/Schanuel/Reduction.lean` | GitHub API `200` | 228 lines (10,123 bytes) |
| `lean/OAI/NumberTheory/Transcendence/Schanuel/Discrepancy.lean` | GitHub API `200` | 92 lines (4,356 bytes) |
| `lean/OAI/NumberTheory/Transcendence/Schanuel/Proof.lean` | GitHub API `200` | 742 lines (29,920 bytes), 94 top-level `theorem` declarations |
| `lean/OAI/NumberTheory/Transcendence/Schanuel/StateLimit.lean` | GitHub API `200` | 8,841 bytes (fetched, not quoted line-by-line) |
| `lean/OAI/NumberTheory/Transcendence/Exponential/Headline.lean` | GitHub API `200` | Defines `EAndPi`, `ExpAndPi`, `SumAndProduct`, `ExpExp`, `ExpExpProduct`, `LogAI.{u}`, `PiAndPrimeLogs`, `TauAndLogs`, `ExpLogAI.{u}` |
| `https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/Transcendence/Exponential/EulerPi.lean` | HEAD `200`; GitHub API `200` | 30 lines (1,062 bytes); `algebraicIndependent_e_pi` at line 18 |
| `https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/Transcendence/Exponential/Powers.lean` | HEAD `200`; GitHub API `200` | 28 lines (969 bytes); `exp_exp_transcendental` at line 21 |
| `https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/Transcendence/Exponential/FourExponentials.lean` | HEAD `200`; GitHub API `200` | 71 lines (3,228 bytes); `four_exponentials_conjecture` at line 31, `two_pow_three_pow_transcendental` at line 37 |
| `https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/Transcendence/MixedTate/NumericalPeriods.lean` | HEAD `200`; GitHub API `200` | 27 lines (1,064 bytes) |
| `lean/OAI/NumberTheory/Transcendence/Proofs/ExponentialAndLogarithmIndependence.lean` | GitHub API `200` | 172 lines (10,426 bytes) |
| `lean/lean-toolchain`, `lean/lake-manifest.json`, `lean/formalization.yaml` | `200` (`formalization.yaml` HEAD only) | `leanprover/lean4:v4.34.1`, Mathlib `d13f23b7` |
| `https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/Schanuels-conjecture-December-11-2026/paper.pdf` | HEAD `200` | 517,870 bytes |
| `https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/Schanuels-conjecture-December-11-2026/build/main.tex` | HEAD `200`; raw fetched | 1,877 lines (93,923 bytes); `\date{December 9, 2026}` |
| `preprints/Schanuels-conjecture-December-11-2026/README.md`, `README.md`, `history.md`, `LICENSE` | GitHub API / raw `200` | Apache-2.0; AI generation disclosure; family 382 listing |
| `docs/` (repo root) | GitHub API `404` | Confirmed `382.md` lives at `lean/docs/382.md`, not root `docs/382.md` |

### 2.2 Andrew Sutherland (MIT) Verification & Bridges

| URL | Status | Notes |
| --- | --- | --- |
| `https://math.mit.edu/~drew/schanuel/` | GET `200` | 62,181 bytes; updated `2026-12-19 20:13 UTC` |
| `https://math.mit.edu/~drew/schanuel/logs/timeline.txt` | GET `200` | 145 lines (`2026-12-12T19:25:44Z` – `2026-12-13T23:07:15Z`) |
| `https://math.mit.edu/~drew/schanuel/logs/env.txt` | GET `200` | 9 lines (AWS `aws-spot-14`, 192 vCPU, AMD EPYC 9R14, Lean `v4.34.1` & `v4.36.0`) |
| `https://math.mit.edu/~drew/schanuel/logs/axioms.log` | GET `200` | 40 lines; 14/14 theorems = `[propext, Classical.choice, Quot.sound]` |
| `https://math.mit.edu/~drew/schanuel/logs/scan.txt` | GET `200` | 24 lines; 5,993 files, 1,410,020 lines; `0` sorry/axiom, `29` lexical `\badmit\b` |
| `https://math.mit.edu/~drew/schanuel/logs/mathlib-identity.txt` | GET `200` | 8 `SAME` package directories |
| `https://math.mit.edu/~drew/schanuel/logs/fresh-lean4lean.log` | GET `200` | 171 lines; 1,060,487 declarations, exit `0`, 1:05:33 |
| `https://math.mit.edu/~drew/schanuel/logs/fresh-leanchecker.log` | GET `200` | 27 lines; signal 9 OOM (~378 GB RSS), 24:35:58, exit `137` |
| `https://math.mit.edu/~drew/schanuel/logs/Schanuel.comparator.json` | GET `200` | Comparator external kernels list |
| `https://math.mit.edu/~drew/schanuel/logs/Schanuel.targets.txt` | GET `200` | Export target names |
| `https://math.mit.edu/~drew/schanuel/logs/Schanuel.lean` | GET `200` | Challenge file copy as checked |
| `https://math.mit.edu/~drew/schanuel/logs/Schanuel.judge.log` | GET `200` | Tail verified: `exit=0 2026-12-12T21:45:13Z` |
| `https://math.mit.edu/~drew/schanuel/logs/inputs.sha256`, `build.log`, `challenge-files.sha256` | HEAD `200` | Link availability verified |
| `https://math.mit.edu/~drew/bridges/index.html` | GET `200` | 19,465 bytes; updated `2026-12-19 23:41 UTC` (matches local cached copy) |
| `https://math.mit.edu/~drew/bridges/SchanuelDiscrepancyBridge.lean` & `.log` | GET `200` | 261 lines; log has 20 `depends on axioms` entries |
| `https://math.mit.edu/~drew/bridges/FourExponentialsBridge.lean` & `.log` | GET `200` | 96 lines |
| `https://math.mit.edu/~drew/bridges/EPiBridge.lean` & `.log` | GET `200` | 67 lines |
| `https://math.mit.edu/~drew/bridges/CrossCheck.lean` & `.log` | GET `200` | 105 lines; log ends `exit=0 2026-12-17T04:40:02Z` |
| `https://math.mit.edu/~drew/bridges/bridges.sha256` | HEAD `200` | Link availability verified |

### 2.3 `google-deepmind/formal-conjectures`

| URL | Status | Notes |
| --- | --- | --- |
| `https://github.com/google-deepmind/formal-conjectures/blob/dafc97c41c5b3807281840878d096534769e7876/FormalConjectures/Wikipedia/Schanuel.lean` | HEAD `200`; API `200` | 84 lines; blob `39f41d673976502022d2a68538119bd900796b85`; identical on `main` |
| `FormalConjectures/Wikipedia/Irrational.lean` (`dafc97c4`) | raw `200` | Verified lines 42, 50, 58, 66, 74, 82, 90 |
| `FormalConjectures/Wikipedia/Transcendental.lean` (`dafc97c4`) | raw `200` | Verified lines 36, 43, 50, 57, 64, 71, 78, 85, 92, 105, 112, 119, 126 |
| `FormalConjectures/Wikipedia/Exponentials.lean` (`dafc97c4`) | raw `200` | Verified lines 38, 48 |
| `FormalConjectures/Wikipedia/ColossallyAbundantNumber.lean` (`dafc97c4`) | raw `200` | Verified line 181 |
| `https://github.com/google-deepmind/formal-conjectures/pull/11728` | API `200` / HEAD `200` | **Open (unmerged)**; author `vuhung16au`; opened `2026-12-24T05:40:20Z`; head `ac244ee3093a29c6a106158f8debddc249b53d36`, base `5f2098d5aa4410777edbbc2d49b5b8671eec7835` |

### 2.4 `TheJustinSunPrize/awards` & MathDB

| URL | Status | Notes |
| --- | --- | --- |
| `https://github.com/TheJustinSunPrize/awards/blob/f6ef7124a8569d2549c2614c6cf64e8da9b32d5e/docs/award-process-mathdb.md` | HEAD `200`; raw `200` | 248 lines; rules version `mathdb` |
| `https://github.com/TheJustinSunPrize/awards/blob/f6ef7124a8569d2549c2614c6cf64e8da9b32d5e/problems/mathdb-pilot.md` | HEAD `200`; raw `200` | Line 32: `JSP-000021` mapped to `MathDB #316100`; Solution/Lean/Exposition claim columns blank |
| `https://github.com/TheJustinSunPrize/awards/blob/f6ef7124a8569d2549c2614c6cf64e8da9b32d5e/problems/catalog-0001-0100.md` | HEAD `200`; raw `200` | `JSP-000021`: *Schanuel conjecture*, Open, Lean proof: No, `Mapping status: Statement match checked` |
| `https://github.com/TheJustinSunPrize/awards/pull/3471` | API `200` | **Unrelated (pre-renumbering):** closed unmerged PR from `2026-09-22` titled `JSP-000021: register Lean formalization` about **Erdős Problem #21** (prior to `2026-10-25` renumbering commit `c06d67a66a8b`) |
| `https://mathdb.com/p/316100/schanuel-s-conjecture` | GET `403` | **Blocked by Cloudflare challenge** (`cf-mitigated: challenge`, `server: cloudflare`, `cf-ray: a6f40670ef9ffb84-LAX`); not bypassed |

---

## 3. Indirectly Cited Sources

Classical papers and the companion OpenAI preprint listed in Section 8 of [EXPOSITION.md](EXPOSITION.md) (*Classical and Companion Literature*) were taken from the bibliography of `openai/math` `preprints/Schanuels-conjecture-December-11-2026/build/main.tex` and were **not** independently downloaded or verified in full text during this pass.
