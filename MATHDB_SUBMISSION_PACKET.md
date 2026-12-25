# MathDB Exposition Submission Packet — JSP-000021 (Schanuel's Conjecture)

> **Preparation status:** Public repository [`haoruilee/jsp-000021-exposition`](https://github.com/haoruilee/jsp-000021-exposition) and immutable release [`v1.0.0`](https://github.com/haoruilee/jsp-000021-exposition/releases/tag/v1.0.0) (`immutable: true`, commit `227e70c55bca2979bcc356831c5d6196c376469d`, `2026-12-25T01:29:23Z`) are published. **No MathDB upload, submission receipt, GitHub PR, or issue has been submitted yet.** Complete human editorial sign-off and confirm pilot activation (`problems/mathdb-pilot.json` currently shows `rollout.status: "prepared"`, `effective_at: null`) before submitting in a browser.
>
> **Privacy reminder (per `docs/award-process-mathdb.md`):** Never post private identity documents, email addresses, or payment details on public MathDB pages or GitHub issues. Official prize-team mail comes from `@hejustinsun.com`; MathDB notifications should set Cc and Reply-To to `thejustinsunprize@hejustinsun.com`.

---

## Pre-Submission Checklist

- [ ] Human editorial review of [EXPOSITION.md](EXPOSITION.md) completed (accuracy, clarity, and AI-assistance disclosure).
- [ ] Optional: fetch `https://mathdb.com/p/316100/schanuel-s-conjecture` manually in a browser to re-confirm live statement text (automated HTTP fetch returned Cloudflare 403).
- [x] Publish an immutable GitHub release / tag containing `EXPOSITION.md`, `SOURCES.md`, `MATHDB_SUBMISSION_PACKET.md`, and `LICENSE` (`v1.0.0`, `immutable: true`).
- [x] Record the exact public URL, tag, full 40-character commit SHA, and UTC publication date below.
- [ ] Confirm MathDB pilot activation / intake route with organizers (`problems/mathdb-pilot.json` still records `rollout.status: "prepared"`, `effective_at: null`).
- [ ] Submit manually via `https://mathdb.com/p/316100/schanuel-s-conjecture` (Exposition / article contribution entry point) and notify the MathDB admin.
- [ ] Note: Exposition award eligibility requires committee selection, and announcement/payment wait for complete Lean verification (or explicit MathDB adoption of Andrew Sutherland's external verification record for `openai/math` commit `0a7d702ba75db81ba09de7600adeefcd637588c1`).

---

## English Submission Text (Ready to Paste)

**Problem:** `JSP-000021` · Schanuel's conjecture · MathDB `#316100` (`https://mathdb.com/p/316100/schanuel-s-conjecture`)
**Category:** Exposition (20% MathDB pilot track; rules version: `mathdb`)
**Submitting / Editorial Contributor:** `@haoruilee` *(no claim of authorship over the underlying proof or Lean formalization in `openai/math`)*
**Fixed Material URL:** `https://github.com/haoruilee/jsp-000021-exposition/blob/227e70c55bca2979bcc356831c5d6196c376469d/EXPOSITION.md` (Release [`v1.0.0`](https://github.com/haoruilee/jsp-000021-exposition/releases/tag/v1.0.0), `immutable: true`)
**Commit / Version & Date:** `v1.0.0` · `227e70c55bca2979bcc356831c5d6196c376469d` · `2026-12-25T01:29:23Z` · `EXPOSITION.md` SHA-256: `f296820c91cc66201903a0280ee412a10a4638286bc3c2e1bec18168d9da54f8`
**License:** Prose CC BY 4.0; quoted Lean snippets Apache-2.0 (see `LICENSE`)

**Title:** Schanuel's Conjecture (JSP-000021): Classical Context, Proof Architecture, and Lean 4 Verification

**Summary:**
This exposition provides a Lean-aligned, committee-ready technical overview of Schanuel's conjecture (`JSP-000021` / MathDB `#316100`), covering:

1. **Classical context and unifying power:** equivalent rank formulation, Hermite–Lindemann, Lindemann–Weierstrass, Gelfond–Schneider, algebraic independence of $e$ and $\pi$, the five-constant corollary ($e, \pi, \log\pi, e^\pi, \pi^e$), iterated exponential/logarithmic closures, and decidability of $(\mathbb{R}, <, +, \cdot, \exp)$.
2. **Proof architecture mapped to primary sources:** OpenAI's December 2026 release (`openai/math` commit `0a7d702ba75db81ba09de7600adeefcd637588c1`, merged `2026-12-12T17:28:30Z`, Lean `v4.34.1`, Mathlib `d13f23b723b8a846827a245b89c10fc7d3f11612`), connecting `preprints/Schanuels-conjecture-December-11-2026/build/main.tex` (`\date{December 9, 2026}`), `lean/docs/382.md`, and the actual Lean modules (`Schanuel.lean`, `Schanuel/{Statement,Counterexample,Reduction,Discrepancy,Proof}.lean`, `Exponential/{Headline,EulerPi,Powers,FourExponentials}.lean`, `MixedTate/NumericalPeriods.lean`, `Proofs/ExponentialAndLogarithmIndependence.lean`).
3. **Formal statement alignment & worked consequences:** exact comparison between `OAI.NumberTheory.Transcendence.schanuel` and `FormalConjectures/Wikipedia/Schanuel.lean` (`Schanuel.schanuel_conjecture`, blob `39f41d67...`), the 5 theorems in open PR `google-deepmind/formal-conjectures#11728`, and Sutherland's bridge proofs deriving 20 open `FormalConjectures` declarations from `SchanuelDiscrepancies` (19, incl. $e+\pi$, $e\pi$, $\exp(\pi^2)$, $e^e$, $\pi^e$, $\pi^{\sqrt{2}}$, $\pi^\pi$, towers of 3 and 4 $\pi$'s, $\log\pi$, $\log\log 2$, $\sin e$, and 6 irrationalities) and `FourExponentials` (1: Alaoglu–Erdős prime-powers rational conjecture), plus 4 overlapping `EPiBridge` derivations.
4. **Independent mechanical verification & honest caveats:** Andrew Sutherland's MIT verification (`https://math.mit.edu/~drew/schanuel/` and `https://math.mit.edu/~drew/bridges/index.html`, updated `2026-12-19`): 5,993 modules / 1,410,020 lines built offline in 4,891 s; 8 `SAME` pristine Mathlib/dependency directories; 14/14 `#print axioms` strictly `[propext, Classical.choice, Quot.sound]`; `con-leche`, `con-ron`, `nanoda`, `leanchecker` (default & paranoid), `lake comparator` (v4.36.0), and `lean4lean --fresh` (v4.34, 1,060,487 declarations) all exit `0`. Caveats disclosed transparently: single-process `leanchecker --fresh` (v4.34.1) hit OOM on 384 GB after 24 h 35 min 58 s (exit `137`, no declaration rejected); human mathematical peer review of the manuscript is pending; `lean/docs/382.md` lists unformalized paper claims (including decidability of the real exponential field); `scan.txt` shows 29 lexical `\badmit\b` matches outside the axiom closure of the 14 checked theorems; `FC#11728` is still open/unmerged; and `TheJustinSunPrize/awards#3471` (2026-09-22) predated catalog renumbering and concerned Erdős #21, not Schanuel's conjecture.

**Authorship & AI Disclosure:**
The underlying manuscript and Lean 4 formalization in `openai/math` were generated by an unreleased internal OpenAI model. Independent mechanical verification and bridge files were run by Andrew Sutherland (MIT) with Claude Code (and Astra). This exposition was drafted with AI assistance (Antigravity) from fetched primary sources and reviewed by `@haoruilee`.

**Note for MathDB Admin (Optional Short Message):**
> Hello MathDB team — I am submitting a reviewed Exposition article (conditional 20% MathDB pilot track; subject to committee selection) for **JSP-000021 (Schanuel's conjecture, MathDB #316100)** at `https://github.com/haoruilee/jsp-000021-exposition/releases/tag/v1.0.0` (commit `227e70c55bca2979bcc356831c5d6196c376469d`, published `2026-12-25T01:29:23Z`, `EXPOSITION.md` SHA-256 `f296820c91cc66201903a0280ee412a10a4638286bc3c2e1bec18168d9da54f8`). The article maps OpenAI's December 2026 Lean 4 proof (`openai/math` @ `0a7d702ba75db81ba09de7600adeefcd637588c1`) to the classical literature, `FormalConjectures`, and Andrew Sutherland's independent MIT verification (`https://math.mit.edu/~drew/schanuel/`, updated 2026-12-19), with full caveats and AI-assistance disclosure. Could you confirm receipt for Exposition content review and committee consideration, confirm whether the pilot intake is active (catalog `problems/mathdb-pilot.json` currently reads `prepared`), and note whether MathDB plans to independently verify or explicitly adopt Andrew Sutherland's external verification record for the Lean gate required before Exposition announcement/payment?

---

## 中文提交文本（可直接粘贴）

**题目：** `JSP-000021` · Schanuel 猜想 · MathDB `#316100`（`https://mathdb.com/p/316100/schanuel-s-conjecture`）
**类别：** 科普/解读赛道（Exposition，20% MathDB 试点份额；规则版本：`mathdb`）
**提交/审校贡献者：** `@haoruilee`（不主张对 `openai/math` 原始证明或 Lean 形式化享有著作权）
**固定版本链接：** [`EXPOSITION.md`（`v1.0.0`，`immutable: true`）](https://github.com/haoruilee/jsp-000021-exposition/blob/227e70c55bca2979bcc356831c5d6196c376469d/EXPOSITION.md)（SHA-256：`f296820c91cc66201903a0280ee412a10a4638286bc3c2e1bec18168d9da54f8`）
**版本标签、完整 SHA 与 UTC 日期：** `v1.0.0` · `227e70c55bca2979bcc356831c5d6196c376469d` · `2026-12-25T01:29:23Z`
**许可协议：** 正文 CC BY 4.0；引用的 Lean 代码片段保留 Apache-2.0（详见 `LICENSE`）

**标题：** Schanuel 猜想（JSP-000021）：经典背景、证明架构与 Lean 4 形式化验证解读

**内容摘要：**
本文面向 **The Justin Sun Prize × MathDB** 试点 20% Exposition 赛道，对 Schanuel 猜想（`JSP-000021` / MathDB `#316100`）提供与 Lean 4 源码严格对齐的技术解读，主要涵盖：

1. **经典陈述与统一意义：** 给出等价的有理秩形式，系统推导 Hermite–Lindemann、Lindemann–Weierstrass、Gelfond–Schneider、$e$ 与 $\pi$ 的代数独立性、五常数推论（$e, \pi, \log\pi, e^\pi, \pi^e$）、迭代指数/对数闭包以及实指数域 $(\mathbb{R}, <, +, \cdot, \exp)$ 可判定性等推论。
2. **证明架构与源码映射：** 按 `openai/math`（固定提交 `0a7d702ba75db81ba09de7600adeefcd637588c1`，合并时间 `2026-12-12T17:28:30Z`，Lean `v4.34.1`，Mathlib `d13f23b723b8a846827a245b89c10fc7d3f11612`）忠实梳理 `build/main.tex`（文稿日期 `December 9, 2026`）、`lean/docs/382.md` 与实际 Lean 模块（`Schanuel.lean`、`Schanuel/{Statement,Counterexample,Reduction,Discrepancy,Proof}.lean`、`Exponential/{Headline,EulerPi,Powers,FourExponentials}.lean`、`MixedTate/NumericalPeriods.lean`、`Proofs/ExponentialAndLogarithmIndependence.lean`）的依赖关系。
3. **形式化陈述比对与具体推论：** 精确比对 `OAI.NumberTheory.Transcendence.schanuel` 与 `FormalConjectures/Wikipedia/Schanuel.lean`（`Schanuel.schanuel_conjecture`，blob `39f41d67...`），列出未合并 PR `google-deepmind/formal-conjectures#11728` 中的 5 条定理，并详解 Andrew Sutherland 桥接文件从 `SchanuelDiscrepancies`（19 条，含 $e+\pi$、$e\pi$、$\exp(\pi^2)$、$e^e$、$\pi^e$、$\pi^{\sqrt{2}}$、$\pi^\pi$、三层与四层 $\pi$ 指数塔、$\log\pi$、$\log\log 2$、$\sin e$ 及 6 条无理性定理）和 `FourExponentials`（1 条：Alaoglu–Erdős 素数幂有理猜想）推导出的 20 条 `FormalConjectures` 声明（以及 `EPiBridge` 的 4 条重叠推导）。
4. **独立机械验证与局限披露：** 汇总 Andrew Sutherland（MIT）于 `2026-12-19` 更新的验证结果（离线构建 5,993 个模块 / 1,410,020 行耗时 4,891 秒；8 个 Mathlib 及依赖目录与原始拷贝完全一致；14/14 条定理 `#print axioms` 仅含 `[propext, Classical.choice, Quot.sound]`；`con-leche`、`con-ron`、`nanoda`、`leanchecker` 默认/偏执内核、`lake comparator` v4.36.0 及 `lean4lean --fresh` v4.34 全部 exit `0`），并坦诚标注全部边界条件：单进程 `leanchecker --fresh`（v4.34.1）在 384 GB 内存机器上运行 24 小时 35 分 58 秒后 OOM（exit `137`，未拒绝任何声明）；论文的人工同行评议尚在进行；`lean/docs/382.md` 列明实指数域可判定性等结果尚未在 Comparator 中形式化；`scan.txt` 含 29 处词法 `\badmit\b` 匹配（均不在 14 条定理的公理闭包内）；`FC#11728` 仍为 open 状态；`TheJustinSunPrize/awards#3471`（2026-09-22）系目录重编号前的 Erdős #21，与 Schanuel 猜想无关。

**著作权与 AI 辅助声明：**
底层数学文稿与 Lean 4 形式化由 OpenAI 未发布内部模型生成；独立机械验证与桥接文件由 Andrew Sutherland（MIT）配合 Claude Code（及 Astra）完成；本解读稿由 AI 辅助（Antigravity）基于已核验一手来源起草，提交前须经 `@haoruilee` 人工审校确认。

**致 MathDB 管理员短讯（可选）：**
> 您好，MathDB 团队！我拟提交 **JSP-000021（Schanuel 猜想，MathDB #316100）** 的 Exposition 解读文章（MathDB 试点 20% 条件性份额，须经委员会评选），固定版本地址为 `https://github.com/haoruilee/jsp-000021-exposition/releases/tag/v1.0.0`（commit `227e70c55bca2979bcc356831c5d6196c376469d`，发布时间 `2026-12-25T01:29:23Z`，`EXPOSITION.md` SHA-256 `f296820c91cc66201903a0280ee412a10a4638286bc3c2e1bec18168d9da54f8`）。文章严格对照 OpenAI 2026 年 12 月 Lean 4 源码（`openai/math` @ `0a7d702ba75db81ba09de7600adeefcd637588c1`）、`FormalConjectures` 与 Andrew Sutherland 的 MIT 独立验证记录（`https://math.mit.edu/~drew/schanuel/`，2026-12-19 更新），并完整披露了验证边界与 AI 辅助情况。请确认收件并安排内容审阅与委员会评议，确认试点提交通道是否已正式启用（目前 `problems/mathdb-pilot.json` 仍为 `prepared`），同时告知 MathDB 计划对 Lean 前置条件采取独立重验证，还是显式采纳 Andrew Sutherland 的外部验证记录。
