# Schanuel's Conjecture (JSP-000021): Classical Context, Proof Architecture, and Lean 4 Verification

> **Track:** The Justin Sun Prize — MathDB Pilot **Exposition** track (20% share; see [award-process-mathdb.md](https://github.com/TheJustinSunPrize/awards/blob/f6ef7124a8569d2549c2614c6cf64e8da9b32d5e/docs/award-process-mathdb.md))
>
> **Problem ID:** `JSP-000021` · [MathDB #316100](https://mathdb.com/p/316100/schanuel-s-conjecture) *(mapping checked in catalog; direct HTTP fetch of `mathdb.com` returned a Cloudflare HTTP 403 challenge — see [SOURCES.md](SOURCES.md))*
>
> **Primary Formalization & Preprint:** [`openai/math`](https://github.com/openai/math/tree/0a7d702ba75db81ba09de7600adeefcd637588c1) pinned at commit `0a7d702ba75db81ba09de7600adeefcd637588c1` (merged `2026-12-12T17:28:30Z`, Lean `v4.34.1`, Mathlib `d13f23b723b8a846827a245b89c10fc7d3f11612`)
>
> **Independent Mechanical Verification:** Andrew Sutherland (MIT), [Schanuel verification page](https://math.mit.edu/~drew/schanuel/) (updated `2026-12-19T20:13Z`) and [Formal Conjectures bridges](https://math.mit.edu/~drew/bridges/index.html) (updated `2026-12-19T23:41Z`)
>
> **Status & Disclosure:** This exposition surveys an AI-generated mathematical manuscript and Lean 4 formalization (`openai/math`, authored by an unreleased internal OpenAI model) together with independent mechanical verification run by Andrew Sutherland with Claude Code (and bridge proof surveys with Astra). **Human mathematical peer review of the manuscript is pending.** This exposition itself was drafted with AI assistance (Antigravity) from the pinned primary sources and verified logs listed in [SOURCES.md](SOURCES.md); it requires human editorial review before submission. Under the MathDB pilot rules, **Exposition** requires committee selection, and any Exposition announcement or payment waits for complete Lean verification (or explicit MathDB adoption of external verification records).

---

## 1. Executive Summary

Proposed by Stephen Schanuel in the 1960s and recorded in Serge Lang's *Introduction to Transcendental Numbers* (1966), **Schanuel's conjecture** asserts that for any $n$ complex numbers $z_1, \dots, z_n$ that are linearly independent over $\mathbb{Q}$, the field
$$\mathbb{Q}\bigl(z_1, \dots, z_n, e^{z_1}, \dots, e^{z_n}\bigr)$$
has transcendence degree at least $n$ over $\mathbb{Q}$. It sits at the center of transcendental number theory because it unifies classical pillars — Hermite–Lindemann, Lindemann–Weierstrass, and Gelfond–Schneider — with longstanding open problems such as the algebraic independence of $e$ and $\pi$, the transcendence of $e + \pi$, $e\pi$, $e^e$, and $\pi^\pi$, the algebraic independence of logarithms of algebraic numbers, the four exponentials conjecture, and (via Macintyre–Wilkie and Berarducci–Gallinaro) the decidability of the real exponential field $(\mathbb{R}, <, +, \cdot, \exp)$.

In December 2026, OpenAI released `openai/math` family 382 (merged at commit `0a7d702ba75db81ba09de7600adeefcd637588c1`), containing a LaTeX manuscript (`preprints/Schanuels-conjecture-December-11-2026/paper.pdf`, source `build/main.tex` dated December 9, 2026) and a Lean 4 formalization proving the full **complex** Schanuel conjecture (`OAI.NumberTheory.Transcendence.schanuel`), its stronger **differential discrepancy theorem** (`Schanuel.finrank_span_discrepancy` and `Schanuel.exists_derivation_discrepancy_eq`), the $p$-adic analogue on the disk of convergence, the algebraic independence of $e$ and $\pi$, the transcendence of $e^e$ and $2^e$, the ordinary and strong four exponentials conjectures, and the algebraic independence of rationally independent complex logarithms of algebraic numbers.

Rather than following classical Baker-type auxiliary-function constructions directly, the proof treats each argument $z_j$ as the path integral $\int_1^{e^{z_j}} du/u$, reduces Schanuel's conjecture to differential independence of the Kähler discrepancy forms $w(z_j) = dz_j - d(e^{z_j})/e^{z_j} \in \Omega^1_{\mathbb{C}/\mathbb{Q}}$, handles the algebraic-endpoint case via Galois action on $2$-adic relative homology and a fixed-line test, and handles moving (transcendental) endpoints by combining a Rosenlicht-style residue argument on the affine group $M = \mathbb{G}_m \ltimes \mathbb{G}_a^s$ with arithmetic tensor-geometry estimates (fine/coarse analytic sheets, arithmetic orbit bounds, and mean truncated jet-order bounds for transverse filtrations).

Between December 12 and December 19, 2026, Andrew Sutherland (MIT) independently built all 5,993 solution modules (1,410,020 lines of Lean on top of pristine Mathlib `d13f23b7`) with zero network access, audited all 14 headline theorems across 9 Comparator challenges (`propext`, `Classical.choice`, `Quot.sound` only), ran `lake comparator` (v4.36.0) with four independent/external checkers (`leanchecker-paranoid`, `nanoda`, `con-leche`, `con-ron`) plus Lean's default kernel (all exit 0), and completed a fresh whole-closure replay with `lean4lean` (v4.34, 1,060,487 declarations, exit 0 in 1 h 5 min 33 s). One supplementary single-process `leanchecker --fresh` replay ran out of memory (384 GB) after 24 h 35 min 58 s (exit 137, no declaration rejected). Separate short Lean bridge files by Sutherland verify that OpenAI's checked theorems imply 20 open declarations in `google-deepmind/formal-conjectures` (commit `dafc97c4`) within the Schanuel/exponentials cluster (19 from `SchanuelDiscrepancies`, including the overlapping `TranscendentalExpExp`, plus 1 from `FourExponentials`), alongside 4 overlapping derivations from `AlgebraicIndependenceEPi`.

**Key distinction:** Mechanical verification establishes that the Lean kernel(s) accept formal proofs of the exact Lean statements in OpenAI's `ComparatorChallenges/*.lean` files using only Lean's three standard axioms. It does **not** constitute peer review of the LaTeX manuscript, does **not** automatically verify unformalized claims listed in Section 7, and does **not** substitute for MathDB review, committee selection, or prize-team adjudication under JSP rules.

---

## 2. Classical Statement and Unifying Power

### 2.1 Equivalent Formulations

**Conjecture (Schanuel, 1960s).** Let $z_1, \dots, z_n \in \mathbb{C}$ be linearly independent over $\mathbb{Q}$. Then
$$\operatorname{trdeg}_{\mathbb{Q}}\mathbb{Q}\bigl(z_1, \dots, z_n, e^{z_1}, \dots, e^{z_n}\bigr) \;\ge\; n.$$

An equivalent formulation stated in OpenAI's manuscript (Theorem 1.1, `\label{sc}`) removes the independence hypothesis by replacing $n$ with the rational rank $\operatorname{rk}_{\mathbb{Q}} z = \dim_{\mathbb{Q}} \operatorname{span}_{\mathbb{Q}}\{z_1, \dots, z_n\}$:
$$\operatorname{trdeg}_{\mathbb{Q}}\mathbb{Q}\bigl(z_1, \dots, z_n, e^{z_1}, \dots, e^{z_n}\bigr) \;\ge\; \operatorname{rk}_{\mathbb{Q}} z \qquad \forall\, z = (z_1, \dots, z_n) \in \mathbb{C}^n.$$
The two forms are equivalent: restricting to a $\mathbb{Q}$-basis among $z_1, \dots, z_n$ can only shrink the generated field while keeping $\operatorname{rk}_{\mathbb{Q}} z$ equal to the basis size.

The empty tuple ($n = 0$) holds trivially ($0 \le 0$). The case $n = 1$ already recovers the **Hermite–Lindemann theorem** (formalized in `FormalConjectures/Wikipedia/Schanuel.lean` as `Schanuel.schanuel_n_one_iff_hermite_lindemann`): for any $z \in \mathbb{C}$,
$$\operatorname{trdeg}_{\mathbb{Q}}\mathbb{Q}(z, e^z) \ge 1 \iff z \notin \overline{\mathbb{Q}} \;\lor\; e^z \notin \overline{\mathbb{Q}}.$$
Thus if $z \in \overline{\mathbb{Q}} \setminus \{0\}$, then $e^z$ is transcendental; conversely, if $w \in \overline{\mathbb{Q}} \setminus \{0, 1\}$, then any branch of $\log w$ is nonzero and hence transcendental.

### 2.2 Classical Pillars Unified by Schanuel's Conjecture

| Result | Choice of $z_1, \dots, z_n$ | Why $z$ is $\mathbb{Q}$-linearly independent | Deduction from Schanuel |
| --- | --- | --- | --- |
| **Hermite–Lindemann** (1882) | $(\alpha)$, $\alpha \in \overline{\mathbb{Q}}^\times$ | $\alpha \neq 0$ | $\operatorname{trdeg}_{\mathbb{Q}} \mathbb{Q}(\alpha, e^\alpha) \ge 1$ and $\alpha \in \overline{\mathbb{Q}} \implies e^\alpha$ transcendental |
| **Lindemann–Weierstrass** (1882) | $(\alpha_1, \dots, \alpha_n)$, $\alpha_j \in \overline{\mathbb{Q}}$ | Assumed | $\operatorname{trdeg}_{\mathbb{Q}} \mathbb{Q}(\alpha_1, \dots, \alpha_n, e^{\alpha_1}, \dots, e^{\alpha_n}) = \operatorname{trdeg}_{\mathbb{Q}} \mathbb{Q}(e^{\alpha_1}, \dots, e^{\alpha_n}) \ge n \implies e^{\alpha_1}, \dots, e^{\alpha_n}$ algebraically independent over $\mathbb{Q}$ (and $\overline{\mathbb{Q}}$) |
| **Gelfond–Schneider** (1934) | $(\ell, \beta\ell)$, where $e^\ell = \alpha \in \overline{\mathbb{Q}} \setminus \{0,1\}$, $\beta \in \overline{\mathbb{Q}} \setminus \mathbb{Q}$ | $\ell \neq 0$ and $\beta \notin \mathbb{Q}$ | $\mathbb{Q}(\ell, \beta\ell, \alpha, \alpha^\beta) \subseteq \mathbb{Q}(\alpha, \beta, \ell, \alpha^\beta)$ has $\operatorname{trdeg}_{\mathbb{Q}} \ge 2$ while $\alpha, \beta \in \overline{\mathbb{Q}}$, so $\ell$ and $\alpha^\beta$ are algebraically independent; in particular $\alpha^\beta$ is transcendental |
| **Algebraic independence of $e$ and $\pi$** | $(1, i\pi)$ | $1 \in \mathbb{R}^\times$, $i\pi \in i\mathbb{R}^\times$ | Exponentials are $(e, -1)$; $\operatorname{trdeg}_{\mathbb{Q}} \mathbb{Q}(1, i\pi, e, -1) = \operatorname{trdeg}_{\mathbb{Q}} \mathbb{Q}(i, e, \pi) = \operatorname{trdeg}_{\mathbb{Q}} \mathbb{Q}(e, \pi) \ge 2$ |
| **Five constants $e, \pi, \log\pi, e^\pi, \pi^e$** (`main.tex` Cor. 1.2) | $(1, i\pi, \pi, \log\pi, e\log\pi)$ | First step gives $e, \pi$ alg. indep., so $\log\pi \notin \mathbb{Q}$ (else $\pi^b = e^a$); then $(1, i\pi, \log\pi)$ gives $\log\pi$ transcendental over $\mathbb{Q}(e, \pi)$. Hence $i\pi$ separates by $\operatorname{Im}$, and $1, \pi, \log\pi, e\log\pi$ are distinct monomials in alg. indep. $e, \pi, \log\pi$ | Exponentials are $(e, -1, e^\pi, \pi, \pi^e)$; adjoining $i$ leaves transcendence degree unchanged, so all five are algebraically independent over $\mathbb{Q}$ |
| **$e$ and $e^e$** (`main.tex`, after Cor. 1.2) | $(1, e)$ | $e$ is transcendental, hence irrational | Exponentials are $(e, e^e)$; $\operatorname{trdeg}_{\mathbb{Q}} \mathbb{Q}(e, e^e) \ge 2$ |
| **$\pi, \log 2, 2^\pi$** (`main.tex`, after Cor. 1.2) | $(i\pi, \log 2, \pi\log 2)$ | $\operatorname{Im}$ isolates $i\pi$; dividing a $\mathbb{Q}$-relation of $\log 2, \pi\log 2$ by $\log 2$ contradicts $\pi \notin \mathbb{Q}$ | Exponentials are $(-1, 2, 2^\pi)$; $\operatorname{trdeg}_{\mathbb{Q}} \mathbb{Q}(\pi, \log 2, 2^\pi) \ge 3$ |

*(Note: Nesterenko proved the algebraic independence of $\pi$ and $e^\pi$ unconditionally in 1996, and the algebraic independence of $e$ and $\pi$ had remained one of the flagship open predictions of Gel'fond and Waldschmidt.)*

Two further structural consequences highlighted in OpenAI's manuscript (Section 1, prose corollaries) illustrate the reach of Schanuel's conjecture:

1. **Logarithms of algebraic numbers and four exponentials** (`main.tex` Cor. 1.3): If $e^{\ell_1}, \dots, e^{\ell_m} \in \overline{\mathbb{Q}}^\times$ and $\ell_1, \dots, \ell_m$ are $\mathbb{Q}$-linearly independent, then Schanuel forces $\ell_1, \dots, \ell_m$ to be algebraically independent over $\mathbb{Q}$ (and over $\overline{\mathbb{Q}}$). Applying this to $i\pi$ and the real logarithms of distinct primes yields algebraic independence of $\pi$ and $\{\log p : p \text{ prime}\}$. For any $2 \times 2$ rank-one matrix $(x_i y_j)_{1 \le i,j \le 2}$ whose four entries all lie in the $\mathbb{Q}$- (respectively $\overline{\mathbb{Q}}$-) span of $1$ and logarithms of algebraic numbers, expressing $x_i y_j$ as affine forms $L_{ij}$ in a $\mathbb{Q}$-basis of those logarithms converts $\det(x_i y_j) = 0$ into the polynomial identity $L_{11}L_{22} = L_{12}L_{21}$. Unique factorization forces $L_{11}$ to divide $L_{12}$ or $L_{21}$ (or all $L_{ij}$ to be constant), giving $x_2/x_1$ or $y_2/y_1$ in the coefficient field and contradicting independence. This yields both the ordinary and strong four exponentials conjectures.
2. **Iterated exponential/logarithmic closures and decidability of $\mathbb{R}_{\exp}$** (`main.tex` Section 1 & Cor. 1.4): Combining Schanuel with Cheng et al. (2009) implies that the minimal algebraically closed subfields $E, L \subset \mathbb{C}$ containing $\overline{\mathbb{Q}}$ and closed under $\exp$ (respectively $\log$) are linearly disjoint over $\overline{\mathbb{Q}}$ (so $E \cap L = \overline{\mathbb{Q}}$, $\pi \notin E$, $e \notin L$). Combining real Schanuel with Macintyre–Wilkie (1996) and Berarducci–Gallinaro (2026) yields decidability and a recursively enumerable complete axiomatization of $\operatorname{Th}(\mathbb{R}, <, +, \cdot, \exp)$. *(Neither of these two corollaries is listed as a Comparator challenge in `lean/docs/382.md`; see Section 7.)*

### 2.3 Why Differential Independence Implies Schanuel's Conjecture

The entry point of OpenAI's proof is a strictly stronger statement in Kähler differentials $\Omega^1_{\mathbb{C}/\mathbb{Q}}$. Define the **exponential discrepancy**
$$w(z) \;=\; dz - \frac{d(e^z)}{e^z} \;\in\; \Omega^1_{\mathbb{C}/\mathbb{Q}}.$$
Analytically, $w(z)$ vanishes because of the chain rule; algebraically, a field derivation $\delta : \mathbb{C} \to \mathbb{C}$ over $\mathbb{Q}$ need not be continuous and need not satisfy $\delta(e^z) = e^z \delta(z)$. Since $e^{z+z'} = e^z e^{z'}$ and $d$ satisfies the Leibniz rule, $w : \mathbb{C} \to \Omega^1_{\mathbb{C}/\mathbb{Q}}$ is additive and hence $\mathbb{Q}$-linear:
$$w(z + z') = dz + dz' - \frac{e^{z'} d(e^z) + e^z d(e^{z'})}{e^z e^{z'}} = w(z) + w(z').$$

**Theorem (Differential independence / `main.tex` Theorem 1.5, `Schanuel/Discrepancy.lean`).**
1. For every finite tuple $z = (z_1, \dots, z_n) \in \mathbb{C}^n$,
   $$\dim_{\mathbb{C}}\operatorname{span}_{\mathbb{C}}\{w(z_1), \dots, w(z_n)\} \;=\; \operatorname{rk}_{\mathbb{Q}} z.$$
2. Equivalently, for every additive map $f : \mathbb{C} \to \mathbb{C}$, there exists a $\mathbb{Q}$-derivation $\delta : \mathbb{C} \to \mathbb{C}$ such that
   $$\delta(z) - \frac{\delta(e^z)}{e^z} \;=\; f(z) \qquad \forall\, z \in \mathbb{C}.$$

**Deduction of Schanuel's conjecture:** Let $K = \mathbb{Q}(z_1, \dots, z_n, e^{z_1}, \dots, e^{z_n})$. In $\Omega^1_{\mathbb{C}/\mathbb{Q}}$, the $\mathbb{C}$-span of $dK$ has dimension $\operatorname{trdeg}_{\mathbb{Q}} K$ (by separability in characteristic zero, the differentials of a transcendence basis of $K$ span and remain linearly independent upon extending the basis to $\mathbb{C}$). Every $w(z_j) = dz_j - (e^{z_j})^{-1} d(e^{z_j})$ lies in this span, so
$$\operatorname{trdeg}_{\mathbb{Q}} K \;=\; \dim_{\mathbb{C}}\operatorname{span}_{\mathbb{C}}(dK) \;\ge\; \dim_{\mathbb{C}}\operatorname{span}_{\mathbb{C}}\{w(z_1), \dots, w(z_n)\} \;=\; \operatorname{rk}_{\mathbb{Q}} z.$$
As a bonus, when equality holds in Schanuel's bound, the locus $V$ of $(z, e^z)$ over $\overline{\mathbb{Q}}$ in $\mathbb{C}^n \times (\mathbb{C}^\times)^n$ meets the exponential graph cleanly and transversely at $(z, e^z)$, making $(z, e^z)$ an isolated point of that intersection (`main.tex`, Section 1.1).

*(Note: Ax's 1971 differential theorem concerns derivations satisfying $\delta y = y \delta z$, i.e., annihilating $w(z)$; here the proof works directly in the absolute field $\mathbb{C}$ and proves full surjectivity onto arbitrary prescribed discrepancies $f$.)*

---

## 3. Architecture of OpenAI's December 2026 Proof

OpenAI's manuscript (`preprints/Schanuels-conjecture-December-11-2026/build/main.tex`, edition note December 9, 2026; preprint directory dated December 11, 2026; merged in `openai/math` on December 12, 2026) is part of **family 382** (*Arithmetic tensor geometry, periods and transcendence*), which relies on the companion manuscript *Monodromy and algebraic relations among periods* (`Est` in the bibliography) and earlier work on Euclidean tensor geometry (November 24, 2026).

### 3.1 Conceptual Six-Stage Flow (`main.tex` ↔ Lean Modules)

1. **Minimal counterexample and affine group reduction (`main.tex` §2; `Schanuel/Counterexample.lean`, `Schanuel/Reduction.lean`).**
   Put $\theta = 2\pi i$ (note $w(\theta) = d\theta$ since $e^\theta = 1$). If differential independence fails, adjoining $\theta$ cannot decrease the deficit $\operatorname{rk}_{\mathbb{Q}} - \operatorname{rk}_{\mathbb{C}} w$. Choose a shortest counterexample $\theta, z_1, \dots, z_s$ that is $\mathbb{Q}$-linearly independent while $d\theta, w(z_1), \dots, w(z_s)$ are $\mathbb{C}$-linearly dependent. Writing $y_i = e^{z_i}$ (none equals $1$, else $z_i \in \mathbb{Z}\theta$), consider the affine group
   $$M = \mathbb{G}_m \ltimes \mathbb{G}_a^s, \qquad (a, b)(a', b') = (aa',\, b + ab').$$
   Let $W$ be a smooth affine open in the $\overline{\mathbb{Q}}$-locus of $x = (\theta, z, y)$ with coordinates $(t, z, y)$ where $t, y_i, y_i - 1$ are invertible. Near $x$, define the comparison map and its left logarithmic differential:
   $$\Phi = \left(\frac{t}{\theta},\; \frac{z - \log y}{\theta}\right) : (W, x) \longrightarrow (M_{\mathbb{C}}, 1), \qquad \omega = \Phi^{-1} d\Phi = \left(\frac{dt}{t},\; \frac{dz - dy/y}{t}\right).$$
   By minimality, the constant-rank image $A_x = \omega_x(T_x W) \subset \operatorname{Lie} M_{\mathbb{C}}$ is proper (in fact codimension $1$) and contains **no nonzero rational translation** $(0, m)$ with $m \in \mathbb{Q}^s \setminus \{0\}$ (projecting by $s-1$ independent integral rows annihilating $m$ gives a shorter tuple of full rank).
   In Lean, `Schanuel/Reduction.lean` sets up this exact configuration as `Schanuel.Counterexample` (with index type `Option ι`, where `none` represents $(1, 2\pi i)$) and proves `Ax.disc_complex` and `Conjecture.of_noCounterexample` by strong induction on `Module.finrank ℚ V` assuming `Exponential.LogAI.{0}` and `NoCounterexample`.

2. **Algebraic-endpoint exclusion via $2$-adic Kummer monodromy (`main.tex` §3; `Proofs/ExponentialAndLogarithmIndependence.lean`, `Exponential/Headline.lean`).**
   If all endpoints $y_i = e^{z_i}$ are algebraic, Proposition 3.2 (`\label{constant}` of `main.tex`) shows $\theta, z_1, \dots, z_s$ are algebraically independent over $\mathbb{Q}$ — eliminating the minimal counterexample (including $s = 0$, i.e., transcendence of $\pi$). Each $z_i$ is viewed as a period of the relative homology $V_i = H_1(\mathbb{G}_m, \{1, y_i\}; \mathbb{Q})$ sitting in
   $$0 \longrightarrow \mathbb{Q}(1) \longrightarrow V_i \xrightarrow{\;\partial\;} \mathbb{Q}(0) \longrightarrow 0,$$
   with comparison matrix $c_i = \begin{pmatrix} \theta & \ell_i \\ 0 & 1 \end{pmatrix}$ and connection $A_i = \begin{pmatrix} 0 & -dy_i/y_i \\ 0 & 0 \end{pmatrix}$. In $2$-adic relative homology, the Galois group acts via the dyadic cyclotomic character $a = \chi$ on the loop and Kummer cocycles $b_i(g)$ defined by $g\rho_{i,j}/\rho_{i,j} = \zeta_j^{b_i(g)}$ on $2^j$-th roots $\rho_{i,j} = \exp(\ell_i / 2^j)$. Lemma 3.1 (`\label{density}`) proves that the Zariski closure of the arithmetic image $\Gamma$ over $\mathbb{Q}_2$ is the rational group
   $$H = \{(a, b) \in M : \lambda b = r_\lambda(a - 1) \text{ for all } \lambda \in L\},$$
   where $L = \{\lambda \in \mathbb{Z}^s : y^\lambda \text{ is a root of unity in } K\}$ and $r_\lambda = \lambda \ell/\theta \in \mathbb{Q}$. When all $y_i$ are algebraic and $\theta, z_1, \dots, z_s$ are $\mathbb{Q}$-linearly independent, $L = \{0\}$ so $H = M$; Galois translates of evaluation $e_0$ at $1$ span the dual of degree-$\le d$ polynomials $A_d$ over $\mathbb{Q}_2$ (even after finite field extensions), and the *fixed line test* (`Est`, Cor. 7.2) forbids any nonzero polynomial relation.
   In Lean, `Exponential.LogAI.assembled` is built inside `Proofs/ExponentialAndLogarithmIndependence.lean` via the `Exponential/{Displacement,Probe,Braid,Readout,Instructions,Lift,Kummer}` and `Tensor/Dual` chain, feeding both `ComplexLogarithms` (`MixedTate/NumericalPeriods.lean`) and `Schanuel/Proof.lean` (plus `Schanuel/Discrepancy.lean`).

3. **Fine/coarse analytic sheets and placing the branch inside $H$ (`main.tex` §4; `Schanuel/{Calibration,Circuit,Presentation,TensorHeight,ThermalPrice,Leakage,EllipticReturn,PathTransport,Orbit,Places,Disk,GHZ,...}`).**
   Now assume some endpoint, say $y_1$, is transcendental. From `Est` (§4.1–4.2, Lemmas 4.1–4.2, Theorem 6.1), at a sequence of scales $k \to \infty$ one obtains smooth geometrically integral covers $Z/E$ (with $[E:\mathbb{Q}] = k^{o(1)}$) carrying two analytic sheets mapping to $W$ (a *fine sheet* $S$ with $\sup_{p \in S}\|p - x\| = o(e^{-Ck})$ for every fixed $C > 0$, and a *coarse sheet* supplying small-height conjugate points with controlled packet masses, both sharing the same local marking). Three inputs work together:
   - **Gap on the fine sheet:** bounded-degree polynomials over a fixed number field with subpower logarithmic height either vanish identically on $S$ or have modulus $\ge \exp(-k^\gamma)$ ($0 < \gamma < 1$).
   - **Returns on a sheet:** a single closed point on a degree-$D$ cover has conjugates landing on every lift of the chosen sheet, with packet mass $\delta$ and height $h$ satisfying $(1 + h + \log k)/\delta \le D k^{\alpha_0}$ on the fine sheet ($0 < \alpha_0 < 1$) and $1 + h \le k^{o(1)}$, $1/\delta \le D k^{o(1)}$ on the coarse sheet.
   - **Actual orbit estimate:** for $A_d^\vee$ and $e_0$, $S_2 = \langle \Gamma e_0 \rangle_{\mathbb{Q}_2}$ admits a rational basis of subpower height and bounded $2$-adic saturation index $[S_2 \cap (\Lambda \otimes \mathbb{Z}_2) : \langle \Gamma e_0 \rangle_{\mathbb{Z}_2}] \le k^{o(1)}$.
   Taking $I_d = \{p \in A_d : p|_H = 0\}$ and $Q_d = A_d / I_d$, the small orbit basis in degree $1$ gives equations $\lambda b - r_\lambda(a - 1)$ of subpower height. On $S$, $\lambda z - r_\lambda t = \lambda(z - \log y) + r_\lambda(\theta - t) = o(e^{-Ck}) < \exp(-k^\gamma)$, so the gap forces exact vanishing: $\Phi_p(S, p) \subseteq (H_{\mathbb{C}}, 1)$! Moreover, each defining equation spans a Tate substructure of type $(1, 1)$, so $Q_d$ inherits a mixed Hodge structure throughout $S$.

4. **Uniform jet-order bounds on $H \cap Y_p$ (`main.tex` §5; `Schanuel/JetBound/*`, `Schanuel/MovingFlags/*`, `Schanuel/Interpolation/*`).**
   Put $Y_p = \Phi_p(W, p)$, where $\Phi_p(w) = \Phi(p)^{-1}\Phi(w)$. We need the *reverse* inclusion $(H_{\mathbb{C}}, 1) \subseteq Y_p$. Lemma 5.1 (`\label{contact}`) uses regular Taylor expansions in étale coordinates and Noetherian stabilization to prove:
   - If $(H, 1) \not\subseteq Y_p$, then for all $j \ge 1$, $\dim_{\mathbb{C}} \mathcal{O}/(J_H + J_Y + \mathfrak{m}^j) \le C_1 j^{h-1}$ where $h = \dim H$ and $C_1$ is independent of $p, H, j$.
   - The set of $p \in W(\mathbb{C})$ admitting such a subgroup $H$ and $v \in T_p W$ with $(H, 1) \subseteq Y_p$, $\omega_p(v) \in \operatorname{Lie} H$, and $dy_1(v) \neq 0$ is **constructible over $\overline{\mathbb{Q}}$**.
   To realize vanishing on $H \cap Y_p$ via an algebraic *transverse* filtration defined over $W$ before picking $H$, the proof embeds $A_d$ into $U = A_d \oplus A_d^{\mathcal{T}}$ ($\mathcal{T}$ = monomials of degree $< n$ in étale coordinates) and defines $F^j(p)$ by the jet condition $P \circ \Phi_p + \sum_{T \in \mathcal{T}} T(P_T \circ \Phi_p) \in \mathfrak{m}_p^j$. Intersecting with $B_1 = A_d \oplus I_d^{\mathcal{T}}$ and projecting modulo $B_0 = I_d \oplus I_d^{\mathcal{T}}$ recovers $(F'_p)^j = \ker(Q_{d,\mathbb{C}} \to \mathcal{O}/(J_H + J_Y + \mathfrak{m}^j))$ (Lemma 5.2, `\label{slice}`).

5. **Arithmetic upper bound on mean jet order and contradiction (`main.tex` §§6–7; `Schanuel/VolumeComparison/*`, `Schanuel/PhaseTest/*`, `Schanuel/DigitPhase/*`, `Schanuel/Specialization/*`, `Schanuel/ArithmeticPlane/*`, `Schanuel/Proof.lean`).**
   With $q = \dim Q_d = \binom{d+h}{h}$ and $h(F'_p) = \sum_{j=1}^n \dim(F'_p)^j$, the mean truncated vanishing order is $h(F'_p)/q$.
   - **If $(H, 1) \not\subseteq Y_p$** and $n = Ld$ (fixed integer $L \ge 1$), Lemma 5.1 forces
     $$\frac{h(F'_p)}{q} \;\ge\; Ld - \frac{C_1 \sum_{j=1}^{Ld} j^{h-1}}{\binom{d+h}{h}} \;\ge\; Ld - C_1 h!\, L^h.$$
   - **Arithmetic upper bound (Proposition 6.1, `\label{mean}`):** Using `Est` Proposition 7.1 (mean order bound for transverse filtrations), Theorem 5.5 (comparison of transverse filtrations), and Theorem 5.2 (flag states), together with Galois-conjugate packets on the fine sheet realizing translates $e_i = e_0 \rho(g_i)$ modulo $2^m$ ($m = \lfloor \epsilon \log_2 k \rfloor$, Figure 1 of `main.tex`), one obtains $\eta_0 = \eta_0(\beta_+) > 0$ independent of $d, n$ such that eventually across the fine sheets,
     $$\frac{h(F'_p)}{q} \;\le\; \frac{3 - \eta_0}{2\eta_0} \cdot 2d.$$
   Choosing $L > (3 - \eta_0)/\eta_0$, fixing $d$ large enough to beat $C_1 h! L^h$ for all $1 \le h \le s + 1$, and taking $k$ sufficiently large produces a contradiction — forcing $(H, 1) \subseteq Y_p$. Since $S$ is a graph over a polydisk containing $y_1$, there exists $v \in T_p S$ with $\omega_p(v) \in \operatorname{Lie} H$ and $dy_1(v) \neq 0$. By constructibility (Lemma 5.1), the Zariski closure of these $p$ contains $x$ and hence equals $W$, so $x$ itself belongs to the constructible set (Proposition 2.1, `\label{germ}`).

6. **Residue argument closing the contradiction (`main.tex` §2; `Schanuel/Ax/Residue.lean`, `Schanuel/Ax/Tangents.lean`).**
   Take a connected local inverse image $B \subset W$ of $H$ under $\Phi$ near $x$, and let $G$ be the complex Zariski closure of the graph of $\Phi|_B$ in $W_{\mathbb{C}} \times H$ (writing $u = (a, b)$ on $H$). On $G$, $t = \theta a$, and the rational differential
   $$dF = \frac{dz - dy/y}{\theta} - db$$
   is algebraic (independent of logarithm branches) and vanishes along the graph. By constancy on the Grassmannian (adapting Blázquez-Sanz–Casale–Freitag–Nagloo), the image of $dF$ on the maximal-rank locus of $G_{\mathrm{sm}}$ is a constant subspace $D \subset \mathbb{C}^s$. Since $dy_1(v) \neq 0$, $y_1$ is nonconstant on $G$, so on a normal projective model of $G$ there is a prime divisor $E$ with $\operatorname{ord}_E y_1 \neq 0$. Writing $y_i = \xi^{m_i} h_i$ along a transverse disk, the exact meromorphic derivatives $dz_i, db_i$ have zero residue, so the residue of $-\theta\, dF$ at $E$ is the nonzero integer vector $m = (m_i) \in D \cap \mathbb{Z}^s$. Using $(0, dF) = \operatorname{Ad}(u)(\omega - u^{-1}du)$ and $\operatorname{Ad}(a, b)(0, m) = (0, am)$ with $\operatorname{Lie} H \subset A_p$, one gets $(0, m) \in A_p$ on a dense open subset of the graph, hence $(0, m) \in A_x$ in the limit — contradicting the exclusion of nonzero rational translations!

### 3.2 Lean Module Architecture (`openai/math`, commit `0a7d702ba75db81ba09de7600adeefcd637588c1`)

A subtle and important architectural fact visible directly in the Lean source is the relationship between `Schanuel.lean`, `Schanuel/Discrepancy.lean`, and the exponential modules:

- `Schanuel.lean` (17 lines) is a thin public wrapper calling `Schanuel.Conjecture.holds n z hz` from `Schanuel/Proof.lean` (742 lines, 94 top-level `theorem` declarations assembling ~70 subdirectories under `OAI/NumberTheory/Transcendence/Schanuel/`).
- `Schanuel/Proof.lean` concludes with `NoCounterexample.holds` (from `PolynomialGap.Sheets`, `Orbit.SheetOrbits`, `Places.PacketBound`, and `ArithmeticPlane.NoApproxData`), and then applies `Conjecture.of_noCounterexample` (from `Schanuel/Reduction.lean`) to `Exponential.LogAI.assembled.{0}` and `NoCounterexample.holds`.
- `Schanuel/Discrepancy.lean` (92 lines) directly invokes `Ax.disc_complex Exponential.LogAI.assembled NoCounterexample.holds z hz` to prove both `finrank_span_discrepancy` and `exists_derivation_discrepancy_eq`.
- Crucially, the companion exponential challenges — `EulerPi.lean` (804 modules, 224,362 lines), `Powers.lean` (807 modules, 225,082 lines), `FourExponentials.lean` (4,807 modules, 1,161,974 lines), and `MixedTate/NumericalPeriods.lean` (857 modules, 241,185 lines) — do **not** pull in the full 5,984-module `Schanuel/Proof.lean` closure; they are proved from the `Proofs/*`, `Exponential/*`, and `MixedTate/*` layers, and `Schanuel/Proof.lean` itself imports `PadicLogarithms.Theorems`, `Proofs.CurvePeriodFoundations`, `Proofs.ExponentialAndLogarithmIndependence`, `Proofs.ExponentialPi`, `Proofs.JointPeriods`, and `Proofs.PeriodComparisonEstimates`.

```mermaid
flowchart TD
  subgraph Inputs["Arithmetic Tensor Geometry & Period Foundations"]
    ATG["Arith / Tensor / Curves / MixedTate\n(incl. Curves.ProGalois, Curves.Cover.RET,\nArith.TransferLaws, Tensor.RobustPrice)"]
    LogAI["Proofs/ExponentialAndLogarithmIndependence.lean\nExponential.LogAI.assembled.{u}"]
    ExpPi["Proofs/EulerPi.lean & Proofs/ExponentialPowers.lean\nProofs/JointPeriods.lean & MixedTate/FourSpec.lean"]
  end

  subgraph ExpModules["Smaller Exponential Challenge Closures"]
    EPi["Exponential/EulerPi.lean\n(804 modules, 224,362 lines)\nalgebraicIndependent_e_pi\nalgebraicIndependent_exp_pi\nalgebraicIndependent_e_add_pi_e_mul_pi"]
    Pow["Exponential/Powers.lean\n(807 modules, 225,082 lines)\nexp_exp_transcendental\ntranscendental_two_pow_e\ntranscendental_e_pow_e_mul_two_pow_e"]
    FourE["Exponential/FourExponentials.lean\n(4,807 modules, 1,161,974 lines)\nfour_exponentials_conjecture\ntwo_pow_three_pow_transcendental\nfour_exponentials_logarithm"]
    CLog["MixedTate/NumericalPeriods.lean\n(857 modules, 241,185 lines)\nalgebraicIndependent_logarithms.{u}\nalgebraicIndependent_pi_primeLogs"]
  end

  subgraph SchanuelCore["Schanuel Core (5,984 modules, ~1.41M lines)"]
    Est["Schanuel/Proof.lean (94 theorems)\nTensorPrice, Calibration, EllipticReturn,\nPathTransport, Orbit, JetBound, VolumeComparison,\nPhaseTest, DigitPhase, Specialization, ArithmeticPlane"]
    NoCE["Schanuel.NoCounterexample.holds"]
    Red["Schanuel/Reduction.lean\nAx.disc_complex & Conjecture.of_noCounterexample"]
    Sch["Schanuel.lean\nOAI.NumberTheory.Transcendence.schanuel"]
    Disc["Schanuel/Discrepancy.lean\nfinrank_span_discrepancy\nexists_derivation_discrepancy_eq"]
  end

  subgraph Bridges["Andrew Sutherland Bridges -> Formal Conjectures (dafc97c4)"]
    BrDisc["SchanuelDiscrepancyBridge.lean\n19 FC theorems + piTower_transcendental"]
    BrFour["FourExponentialsBridge.lean\nalaoglu_erdos_prime_powers_rational_conjecture"]
    BrEPi["EPiBridge.lean\n4 overlapping FC theorems (e+pi, e*pi)"]
  end

  ATG --> LogAI
  ATG --> ExpPi
  ATG --> Est
  LogAI --> CLog
  LogAI --> NoCE
  LogAI --> Red
  ExpPi --> EPi
  ExpPi --> Pow
  ExpPi --> FourE
  Est --> NoCE
  NoCE --> Red
  Red --> Sch
  Red --> Disc
  Disc --> BrDisc
  FourE --> BrFour
  EPi --> BrEPi
```

---

## 4. Exact Lean Statement Comparison: `openai/math` vs. `FormalConjectures`

### 4.1 Side-by-Side Comparison of Schanuel's Conjecture

`openai/math`'s challenge file `lean/ComparatorChallenges/Schanuel.lean` explicitly carries the Apache-2.0 copyright header of *The Formal Conjectures Authors* (`Copyright 2025`) with the line `This file was modified.`

| Aspect | `FormalConjectures/Wikipedia/Schanuel.lean` (`dafc97c4` & `main` `5f2098d5`) | `openai/math` `lean/ComparatorChallenges/Schanuel.lean` (`0a7d702b`) | `openai/math` solution `lean/OAI/NumberTheory/Transcendence/Schanuel.lean` (`0a7d702b`) |
| --- | --- | --- | --- |
| Full theorem name | `Schanuel.schanuel_conjecture` | `OAI.NumberTheory.Transcendence.schanuel` | `OAI.NumberTheory.Transcendence.schanuel` |
| Import | `public import FormalConjecturesUtil` | `public import Mathlib` | `public import Mathlib` (+ `import ...Schanuel.Proof`) |
| Statement text | `(n : ℕ) (z : Fin n → ℂ) (h : LinearIndependent ℚ z) : n ≤ Algebra.trdeg ℚ (adjoin ℚ (Set.range z ∪ Set.range (cexp ∘ z)))` | Identical statement text (`open scoped Real Complex`, `open IntermediateField`) | `(n : ℕ) (z : Fin n → ℂ) (hz : LinearIndependent ℚ z) : (n : Cardinal) ≤ Algebra.trdeg ℚ (IntermediateField.adjoin ℚ (Set.range z ∪ Set.range (Complex.exp ∘ z)))` |
| Universe level | Monomorphic (`ℂ : Type 0`, `Cardinal.{0}`) | Monomorphic (`ℂ : Type 0`, `Cardinal.{0}`) | Monomorphic (`ℂ : Type 0`, `Cardinal.{0}`) |
| Elaboration differences | `cexp`, `adjoin`, `n` coercion via `open scoped Complex` & `open IntermediateField` | Same as FC; `con-leche` / `con-ron` compare challenge export to solution export | Explicit `Cardinal` coercion, `IntermediateField.adjoin`, `Complex.exp`, binder `hz` (definitionally irrelevant) |
| Pinned Lean / Mathlib | Formal Conjectures' own pin (not built against `openai/math`'s pin by Sutherland) | Lean `v4.34.1`, Mathlib `d13f23b723b8a846827a245b89c10fc7d3f11612` | Same (`v4.34.1`, Mathlib `d13f23b7`) |

*(Note: `FormalConjectures/Wikipedia/Schanuel.lean` is byte-identical between `dafc97c41c5b3807281840878d096534769e7876` and `main` `5f2098d5aa4410777edbbc2d49b5b8671eec7835`, Git blob SHA `39f41d673976502022d2a68538119bd900796b85`.)*

### 4.2 Universe, Typeclass, and Scope Details Across Related Challenges

- **`SchanuelDiscrepancies.lean`**: Quantifies `ι : Type` (universe `0`) rather than `Type u`, defines `discrepancy (z : ℂ) : Ω[ℂ⁄ℚ] := D ℚ ℂ z - (Complex.exp z)⁻¹ • D ℚ ℂ (Complex.exp z)`, and proves both `finrank_span_discrepancy` and `exists_derivation_discrepancy_eq`. For finite sets of complex numbers, `Type 0` covers the full classical theorem without loss of generality (any finite tuple reindexes to `Fin n : Type 0`).
- **`ComplexLogarithms.lean`**: Explicitly uses **universe polymorphism** (`algebraicIndependent_logarithms.{u}` for any `ι : Type u`), and notably carries `attribute [-instance] instCommCStarAlgebraComplex` to match the complex normed-field instance used in the solution! Any external downstream consumer importing `ComplexLogarithms` must account for that local instance override if typeclass diamonds arise (Sutherland's `con-leche`/`con-ron`/`lake comparator` checks passed on the exported declarations directly).
- **`AlgebraicIndependenceEPi.lean`, `TranscendentalExpExp.lean`, `FourExponentials.lean`**: Match the exact statement text of `FormalConjectures/Wikipedia/Irrational.lean`, `Transcendental.lean`, and `Exponentials.lean` (at `dafc97c4`) by Sutherland's source-text comparison.
- **No cross-repo compilation check**: As Sutherland notes explicitly on both `schanuel/` and `bridges/`, he compared source text between `openai/math` and `FormalConjectures` (`dafc97c4`) and compiled the copied statements against `openai/math`'s Mathlib (`d13f23b7`), **not** directly against `FormalConjectures`'s own pinned Mathlib.

---

## 5. Worked Consequences: `FC#11728` and Sutherland's Bridge Theorems

### 5.1 The Five Theorems in `FormalConjectures` PR `#11728`

Open pull request [`google-deepmind/formal-conjectures#11728`](https://github.com/google-deepmind/formal-conjectures/pull/11728) (opened by `vuhung16au` on `2026-12-24T05:40:20Z`; **open / unmerged** as of `2026-12-25T01:20Z`) proposes marking five declarations `research solved` pointing to `openai/math` at `0a7d702ba75db81ba09de7600adeefcd637588c1`:

| Formal Conjectures declaration | `openai/math` source file & line | Mathematical statement |
| --- | --- | --- |
| `Schanuel.schanuel_conjecture` | `Transcendence/Schanuel.lean#L12` | Complex Schanuel conjecture for `z : Fin n → ℂ` |
| `Irrational.algebraicIndependent_e_pi` | `Exponential/EulerPi.lean#L18` | `AlgebraicIndependent ℚ ![exp 1, π]` |
| `Transcendental.exp_exp_transcendental` | `Exponential/Powers.lean#L21` | `Transcendental ℚ (exp (exp 1))` ($e^e$ is transcendental) |
| `Exponentials.four_exponentials_conjecture` | `Exponential/FourExponentials.lean#L31` | Four exponentials conjecture over `ℚ` |
| `Exponentials.two_pow_three_pow_transcendental` | `Exponential/FourExponentials.lean#L37` | For irrational $t \in \mathbb{R}$, at least one of $2^t, 3^t$ is transcendental |

*(Additional checked `openai/math` challenge theorems not in `FC#11728`: `SchanuelDiscrepancies` (2 theorems), `AlgebraicIndependenceExpPi` (2 theorems: `e^β` and `π` for nonzero `β ∈ ℚ̄`, and `e+π` and `eπ` algebraically independent over `ℚ̄`), `ExponentialPowers` (2 theorems: `2^e` and `(e^e)^m (2^e)^n`), `ComplexFourExponentials` (1 strong logarithmic theorem), and `ComplexLogarithms` (2 theorems: arbitrary rationally independent logarithms of algebraic numbers, and joint algebraic independence of `π` and all prime logs).)*

### 5.2 Worked Bridge Proofs from `SchanuelDiscrepancies` (`SchanuelDiscrepancyBridge.lean`)

One of the most striking demonstrations in Sutherland's bridges page (adapted from the `oai-further-20261216` survey made with Astra) is how effortlessly **a single theorem** — `exists_derivation_discrepancy_eq` — yields 19 open `FormalConjectures` declarations using only **two** additive maps $f : \mathbb{C} \to \mathbb{C}$ (and using the elementary fact that every $\mathbb{Q}$-derivation $\delta$ vanishes on $\overline{\mathbb{Q}}$ by differentiating the separable minimal polynomial):

1. **Choose $f(z) = (\operatorname{Im} z)\, i$ (`imag`):**
   - On $z = i\pi$, $e^{i\pi} = -1$ gives $\delta(i\pi) - 0 = i\pi$, hence $\delta(\pi) = \pi$ (since $\delta(i) = 0$).
   - On any $x \in \mathbb{R}$, $f(x) = 0$, giving the chain rule $\delta(e^x) = \delta(x)\, e^x$.
   - Consequences immediately read off:
     - $\delta(e) = \delta(1)\, e = 0$ and $\delta(\log\pi) = \delta(\pi)/\pi = 1$.
     - $\delta(e + \pi) = \pi \neq 0 \implies$ **$e + \pi$ is transcendental** (and irrational).
     - $\delta(e\pi) = e\,\delta(\pi) + \pi\,\delta(e) = e\pi \neq 0 \implies$ **$e\pi$ is transcendental** (and irrational).
     - Call $x > 0$ *moving* (`Moves δ x`) if $\delta(x) \in \mathbb{R}_{>0}$. Moving numbers are transcendental and closed under multiplication (Leibniz rule) and $\exp$ ($\delta(e^x) = \delta(x) e^x$). Since $\pi$ and $\log\pi$ are moving:
       - $\exp(\pi^2)$ is moving $\implies$ **$\exp(\pi^2)$ is transcendental**.
       - For any positive $x$ with $\delta(x) = 0$ (such as $x = e$ or $x = \sqrt{2}$), $\pi^x = \exp(x\log\pi)$ has $\delta(x\log\pi) = x > 0$, so **$\pi^e$ and $\pi^{\sqrt{2}}$ are transcendental** (and $\pi^e$ is irrational).
       - Defining the right-associated tower `piTower 0 = π`, `piTower (n+1) = π ^ piTower n = exp(log(π) · piTower n)`, induction immediately shows **every finite tower of $\pi$'s is moving and hence transcendental**: in particular $\pi^\pi$, $\pi^{\pi^\pi}$, and $\pi^{\pi^{\pi^\pi}}$ are transcendental, $\pi^{\pi^{\pi^\pi}} \notin \mathbb{Z}$, and $\pi^\pi$ is irrational.
     - Since $\delta(\log\pi) = 1 \neq 0$, **$\log\pi$ is transcendental** (and irrational).

2. **Choose $f(z) = \operatorname{Re} z$ (`realPart`):**
   - For all $x \in \mathbb{R}$, $\delta(x) - \delta(e^x)/e^x = x$.
   - At $x = 1$: $0 - \delta(e)/e = 1 \implies \delta(e) = -e$.
   - At $x = e$: $-e - \delta(e^e)/e^e = e \implies \delta(e^e) = -2e \cdot e^e \neq 0 \implies$ **$e^e$ is transcendental** (and irrational; matches `TranscendentalExpExp`).
   - At $z = ie$: $\operatorname{Re}(ie) = 0$ gives $i\delta(e) - \frac{\delta(\cos e) + i\delta(\sin e)}{e^{ie}} = 0$. If $\sin e \in \overline{\mathbb{Q}}$, then $\cos^2 e = 1 - \sin^2 e$ implies $\cos e \in \overline{\mathbb{Q}}$, killing both derivatives and forcing $-ie = 0$, contradiction! Hence **$\sin e$ is transcendental**.
   - At $x = \log 2$: $\delta(\log 2) - \delta(2)/2 = \log 2 \implies \delta(\log 2) = \log 2$. At $x = \log\log 2$: if $\log\log 2 \in \overline{\mathbb{Q}}$, then $0 - (\log 2)/(\log 2) = \log\log 2$, i.e., $\log\log 2 = -1$, contradicting $\log 2 > \tfrac{1}{2} > e^{-1}$. Hence **$\log\log 2$ is transcendental**.

All 19 `FormalConjectures` conclusions proved in `SchanuelDiscrepancyBridge.lean` (13 in `Wikipedia/Transcendental.lean` and 6 in `Wikipedia/Irrational.lean`) plus `piTower_transcendental` compile with only `[propext, Classical.choice, Quot.sound]`. Note that `EPiBridge.lean` independently derives 4 of those same declarations ($e + \pi$ and $e\pi$ transcendental and irrational) directly from `AlgebraicIndependent ℚ ![e, π]`.

### 5.3 Worked Bridge Proof from `FourExponentials` (`FourExponentialsBridge.lean`)

`FourExponentialsBridge.lean` proves `ColossallyAbundantNumber.alaoglu_erdos_prime_powers_rational_conjecture`: if $p \neq q$ are primes and $x \in \mathbb{R}$ satisfies $p^x, q^x \in \mathbb{Q}$, then $x \in \mathbb{Z}$.
- If $x = a \in \mathbb{Q}$ and $p^a = b \in \mathbb{Q}$, taking $p$-adic valuations of $p^{a_{\mathrm{num}}} = b^{a_{\mathrm{den}}}$ gives $a = v_p(b) \in \mathbb{Z}$.
- If $x \notin \mathbb{Q}$, then $(x, 1)$ is $\mathbb{Q}$-linearly independent, and $(\log p, \log q)$ is $\mathbb{Q}$-linearly independent (if $a \log q = \log p$ with $a \in \mathbb{Q}$, then $q^a = p$, contradicting $v_q(p) = 0$). Applying `four_exponentials_conjecture` forces one of $e^{x\log p} = p^x$, $e^{\log p} = p$, $e^{x\log q} = q^x$, $e^{\log q} = q$ to be transcendental — contradiction!

*(Note: Sutherland's `bridges/index.html` lists 29 `FormalConjectures` declarations across four OpenAI challenges; the remaining 9 come from `ClassicalABC` (8) and `HoffmanBasis` (1), outside the Schanuel/exponential theorems covered here.)*

---

## 6. Independent Mechanical Verification Summary

Andrew Sutherland (MIT) ran independent sandboxed verification (no network during build/proof execution) on a 192-core AWS `amd64` instance (AMD EPYC 9R14, 369 GiB RAM reported by `env.txt`, Lean `v4.34.1` for build and `v4.36.0` for `lake comparator` and bundled external checkers). Source: `https://github.com/openai/math @ 0a7d702ba75db81ba09de7600adeefcd637588c1`.

### 6.1 Whole-Build and Replay Checks

| Check | Result | Recorded Metric / Evidence |
| --- | --- | --- |
| Sandboxed build (no network, Lean `v4.34.1`) | **Pass** | 4,891 s (192 threads); 5,993 modules, 1,410,020 lines; 0 errors, 0 panics; source tree unchanged (`build.log`) |
| Challenge files compiled against pristine Mathlib | **Pass** | 9 challenge files, 14 `sorry` warnings, 0 errors (`challenge-files.sha256`) |
| Mathlib & dependency identity | **Pass** | All 8 package directories (`mathlib`, `LeanSearchClient`, `Qq`, `aesop`, `batteries`, `importGraph`, `plausible`, `proofwidgets`) `SAME` (`mathlib-identity.txt`) |
| Source scan of 5,993 modules | Info | `0` `axiom`, `0` `sorry`, `0` `native_decide`, `0` `unsafe`, `0` `implemented_by`, `0` `@[extern`, `0` `#eval`, `0` `run_cmd`, `0` `run_tac`, `0` `ofReduceBool`, `0` `debug.skipKernelTC`, `0` `IO`; `29` lexical `\badmit\b`, `6` `initialize`, `16` `opaque`, `27` `decide +kernel`, `517` `set_option` (`scan.txt`) |
| `#print axioms` on all 14 theorems | **Pass** | 14/14 depend on **exactly** `[propext, Classical.choice, Quot.sound]` (`axioms.log`) |
| Whole-closure replay with `lean4lean --fresh` (v4.34) | **Pass** | Exit 0, 1 h 5 min 33 s; 1,060,487 declarations checked; max RSS ~18.8 GB (`fresh-lean4lean.log`) |
| Supplementary whole-closure replay `leanchecker --fresh` (v4.34.1) | **Did not complete** | Killed by signal 9 (OOM, ~378 GB RSS on 384 GB machine) after 24 h 35 min 58 s (exit 137); **no declaration rejected** (`fresh-leanchecker.log`) |

*(Note on `scan.txt`'s `29` `\badmit\b` lexical matches: this regex scan counts occurrences across all 5,993 files without distinguishing comments or identifiers from tactic invocations. In Lean 4, the `admit` tactic introduces `sorryAx`; because `#print axioms` reports strictly `[propext, Classical.choice, Quot.sound]` for all 14 challenge theorems and `con-leche`/`con-ron`/`nanoda`/`leanchecker`/`lean4lean` accept every theorem export, none of those 29 lexical matches enters any checked theorem's axiom closure. However, we did not download the 5,993 source files to classify each lexical match line-by-line.)*

### 6.2 Per-Challenge Export & Multi-Kernel Results (All 9 Challenges Pass)

Every one of the 9 family-382 exponential challenges passed: `con-leche --olean --compare`, `con-leche --compare` (export), `con-ron --compare` (export), `con-leche` (bundled v4.36.0), `con-ron` (bundled), `nanoda` (bundled — even though OpenAI's config sets `"enable_nanoda": false`), Lean v4.36.0 default kernel (`leanchecker --from-export`), Lean paranoid kernel (`leanchecker-paranoid --from-export`), and `lake comparator` (v4.36.0 judge: exit 0). Bundled v4.36.0 `lean4lean` could not parse v4.34 exports (`"unknown constant"`); the per-module/fresh `lean4lean` v4.34 replay covered it instead.

| Challenge | Modules / Lines | Theorems | Uncompressed solution export SHA-256 (first 16 hex) | `lake comparator` time |
| --- | --- | --- | --- | --- |
| `Schanuel` | 5,984 / 1,409,397 | 1 | `b79c97f7d5e97179...` (2,065 MB) | 32 min 48 s |
| `SchanuelDiscrepancies` | 5,984 / 1,409,472 | 2 | `20719a7cfe5f267d...` (2,066 MB) | 32 min 27 s |
| `AlgebraicIndependenceEPi` | 804 / 224,362 | 1 | `7be9bb2255711692...` (1,533 MB) | 24 min 49 s |
| `AlgebraicIndependenceExpPi` | 804 / 224,362 | 2 | `24e306dde40d42d1...` (1,533 MB) | 25 min 55 s |
| `TranscendentalExpExp` | 807 / 225,082 | 1 | `371df56a57f6de76...` (1,533 MB) | 25 min 53 s |
| `ExponentialPowers` | 807 / 225,082 | 2 | `d8e2fd36bc8c5c7c...` (1,533 MB) | 25 min 42 s |
| `FourExponentials` | 4,807 / 1,161,974 | 2 | `c6f576896a96c802...` (1,426 MB) | 23 min 1 s |
| `ComplexFourExponentials` | 4,807 / 1,161,974 | 1 | `65319b4433bfc6c1...` (1,426 MB) | 23 min 59 s |
| `ComplexLogarithms` | 857 / 241,185 | 2 | `2a0d61e55e74b4db...` (1,426 MB) | 23 min 58 s |

---

## 7. Honest Limitations, Caveats, and Open Questions

1. **Human mathematical peer review is pending.** Mechanical verification guarantees kernel soundness relative to Lean's trusted computing base (`v4.34.1`/`v4.36.0` + external checkers `con-leche`, `con-ron`, `nanoda`, `lean4lean`) and exact statement correspondence with `ComparatorChallenges/*.lean`. It does **not** certify that the 1,877-line LaTeX manuscript is free of gaps, typos, or mismatches relative to the Lean proof.
2. **Scope boundary in `lean/docs/382.md`.** OpenAI explicitly documents that the Comparator statements do **not** formalize:
   - the general tensor bounds, adelic comparison of Hodge filtrations, monodromy theorem for period relations, or Mumford–Tate conjecture for abelian varieties;
   - **decidability of the real exponential field** (`main.tex` Cor. 1.4, via Macintyre–Wilkie and Berarducci–Gallinaro);
   - Gross's leading-term formula or the $p$-adic exponential graph's local dimension formula;
   - standalone Comparator targets for the five-constant corollary (`main.tex` Cor. 1.2: $e, \pi, \log\pi, e^\pi, \pi^e$) or the Cheng et al. linear disjointness of $E$ and $L$.
3. **Verification runner caveats.**
   - Single-process `leanchecker --fresh` (v4.34.1) hit OOM on 384 GB after 24 h 35 min 58 s; per-export `leanchecker --from-export` and `leanchecker-paranoid --from-export` (v4.36.0) plus `lean4lean --fresh` (v4.34) all passed.
   - `FormalConjectures` bridges were compiled against `openai/math`'s Mathlib (`d13f23b7`), not `FormalConjectures`'s own pinned Mathlib, and `FC#11728` remains open/unmerged.
   - The `lean/ComparatorChallenges/ComplexLogarithms.lean` file removes `instCommCStarAlgebraComplex` to match the solution's normed-field instance.
4. **Proof complexity and maintainability.** At 1,409,397 lines across 5,984 modules, the `Schanuel` Lean proof is extraordinarily large and tightly coupled to `openai/math`'s internal formalization of arithmetic tensor geometry and period estimates. Extracting a self-contained, human-readable, Mathlib-upstreamable proof — and checking whether a much shorter proof exists once the core estimates are isolated — remains an open challenge.
5. **Mathematical horizons beyond Schanuel's conjecture.** Even accepting complex and disk $p$-adic Schanuel conjectures:
   - **Effective / quantitative bounds:** `Schanuel.lean` yields qualitative transcendence degree bounds, not explicit irrationality or algebraic-independence measures for arbitrary tuples $(z_1, \dots, z_n, e^{z_1}, \dots, e^{z_n})$.
   - **Generalizations:** Elliptic, abelian, and semiabelian Schanuel conjectures (and the full André–Grothendieck period conjecture beyond the cases formalized in family 382) are not implied by `OAI.NumberTheory.Transcendence.schanuel`.
   - **Unverified manuscript dates:** Note the three distinct dates in `openai/math`: `\date{December 9, 2026}` in `build/main.tex`, directory name `Schanuels-conjecture-December-11-2026`, and PR #8 merge timestamp `2026-12-12T17:28:30Z`.
6. **JSP / MathDB governance & catalog caveat.**
   - `TheJustinSunPrize/awards` `problems/mathdb-pilot.md` (at commit `f6ef7124a856`) lists `JSP-000021` with empty Solution, Lean, and Exposition claim status columns.
   - Closed unmerged PR `#3471` (`2026-09-22`, titled `JSP-000021: register Lean formalization`) predated the catalog renumbering on `2026-10-25` (commit `c06d67a66a8b`, PR `#5135`) and actually concerned **Erdős Problem #21**, not Schanuel's conjecture.
   - Direct automated retrieval of `https://mathdb.com/p/316100/schanuel-s-conjecture` returned HTTP `403` (`cf-mitigated: challenge`, Cloudflare anti-bot gate), so MathDB page contents were not re-read in this pass beyond the JSP catalog mapping note (`Statement match checked`).
   - Under `docs/award-process-mathdb.md`, the 20% Exposition track has **no** automatic post-2026-01-01 cutoff (unlike Solution 50% and Lean 30%), requires **committee selection** identifying the first contributor whose exposition satisfies the committee, and **waits for complete Lean verification** (or explicit MathDB adoption of external verification records) before announcement or payment. This exposition makes **no** claim to authorship of `openai/math`'s solution or Lean proof.

---

## 8. Verified Bibliography

### Primary Digital, Formalization, and Verification Sources

1. **OpenAI** (`openai/math`, commit `0a7d702ba75db81ba09de7600adeefcd637588c1`, merged `2026-12-12T17:28:30Z`, PR #8, Apache-2.0):
   - *Schanuel's conjecture* (preprint PDF & LaTeX source, `\date{December 9, 2026}`, directory `December-11-2026`): `preprints/Schanuels-conjecture-December-11-2026/paper.pdf` and `build/main.tex`.
   - Scope doc: `lean/docs/382.md`.
   - Toolchain & Mathlib pin: `lean/lean-toolchain` (`leanprover/lean4:v4.34.1`), `lean/lake-manifest.json` (`mathlib` `d13f23b723b8a846827a245b89c10fc7d3f11612`).
   - Challenge & solution modules: `lean/ComparatorChallenges/Schanuel.lean`, `lean/OAI/NumberTheory/Transcendence/Schanuel.lean`, `Schanuel/Statement.lean`, `Schanuel/Counterexample.lean`, `Schanuel/Reduction.lean`, `Schanuel/Discrepancy.lean`, `Schanuel/Proof.lean`, `Exponential/Headline.lean`, `Exponential/EulerPi.lean`, `Exponential/Powers.lean`, `Exponential/FourExponentials.lean`, `MixedTate/NumericalPeriods.lean`, `Proofs/ExponentialAndLogarithmIndependence.lean`.
   - Release context: `README.md`, `history.md`.
2. **Andrew Sutherland (MIT)** (verification run `2026-12-12` to `2026-12-13`; pages updated `2026-12-19`):
   - *Schanuel's conjecture: verification status*, `https://math.mit.edu/~drew/schanuel/` (with `logs/timeline.txt`, `logs/env.txt`, `logs/axioms.log`, `logs/scan.txt`, `logs/mathlib-identity.txt`, `logs/fresh-lean4lean.log`, `logs/fresh-leanchecker.log`, `logs/Schanuel.comparator.json`, `logs/Schanuel.targets.txt`).
   - *Bridges to Formal Conjectures statements*, `https://math.mit.edu/~drew/bridges/index.html` (`SchanuelDiscrepancyBridge.lean`, `FourExponentialsBridge.lean`, `EPiBridge.lean`, `CrossCheck.lean`, and corresponding `.log` files).
3. **Google DeepMind `formal-conjectures`**:
   - `FormalConjectures/Wikipedia/Schanuel.lean` (pinned commit `dafc97c41c5b3807281840878d096534769e7876`; identical on `main` `5f2098d5aa4410777edbbc2d49b5b8671eec7835`).
   - `FormalConjectures/Wikipedia/{Irrational,Transcendental,Exponentials,ColossallyAbundantNumber}.lean` at `dafc97c41c5b3807281840878d096534769e7876`.
   - Open PR `#11728`: `https://github.com/google-deepmind/formal-conjectures/pull/11728` (`vuhung16au`, `2026-12-24T05:40:20Z`).
4. **The Justin Sun Prize (`TheJustinSunPrize/awards`, commit `f6ef7124a8569d2549c2614c6cf64e8da9b32d5e`, `2026-11-25`)**:
   - `docs/award-process-mathdb.md`
   - `problems/mathdb-pilot.md`
   - `problems/catalog-0001-0100.md#JSP-000021` (linking `https://mathdb.com/p/316100/schanuel-s-conjecture`).

### Classical and Companion Literature *(cited as referenced in `openai/math` `build/main.tex`; not independently fetched in full text)*

- **J. Ax**, *On Schanuel's conjectures*, Ann. of Math. (2) **93** (1971), 252–268.
- **B. Bakker and J. Tsimerman**, *Functional transcendence of periods and the geometric André–Grothendieck period conjecture*, Forum Math. Sigma **13** (2025), e97, 1–24.
- **A. Berarducci and F. Gallinaro**, *On the elementary theory of the real exponential field*, `arXiv:2603.08365v3` (2026).
- **C. Bertolin**, *Périodes de 1-motifs et transcendance*, J. Number Theory **97** (2002), 204–221.
- **D. Blázquez-Sanz, G. Casale, J. Freitag, and J. Nagloo**, *A differential approach to Ax–Schanuel, I*, Ann. of Math. (2), to appear (`arXiv:2102.03384v5`).
- **C. Cheng, B. Dietel, M. Herblot, J. Huang, H. Krieger, D. Marques, J. Mason, M. Mereb, and S. R. Wilson**, *Some consequences of Schanuel's conjecture*, J. Number Theory **129** (2009), 1464–1467.
- **P. Deligne**, *Théorie de Hodge II*, Publ. Math. IHÉS **40** (1971), 5–57; *Théorie de Hodge III*, Publ. Math. IHÉS **44** (1974), 5–77.
- **P. Jossen**, *On the Mumford–Tate conjecture for 1-motives*, Invent. Math. **195** (2014), 393–439.
- **J. Kirby**, *Exponential algebraicity in exponential fields*, Bull. Lond. Math. Soc. **42** (2010), 879–890.
- **S. Lang**, *Introduction to Transcendental Numbers*, Addison-Wesley, Reading, MA, 1966.
- **A. Macintyre and A. J. Wilkie**, *On the decidability of the real exponential field*, in *Kreiseliana* (1996), 441–467.
- **Yu. V. Nesterenko**, *Modular functions and transcendence questions*, Sb. Math. **187** (1996), no. 9, 1319–1348.
- **OpenAI**, *Monodromy and algebraic relations among periods*, `preprints/Monodromy-and-algebraic-relations-among-periods-December-11-2026/paper.pdf` (2026).
- **M. Rosenlicht**, *On Liouville's theory of elementary functions*, Pacific J. Math. **65** (1976), 485–492.
- **D. Roy**, *Points whose coordinates are logarithms of algebraic numbers on algebraic varieties*, Acta Math. **175** (1995), 49–73.
- **M. Waldschmidt**, *Open Diophantine problems*, Mosc. Math. J. **4** (2004), 245–305.
- **A. J. Wilkie**, *Model completeness results for expansions of the ordered field of real numbers by restricted Pfaffian functions and the exponential function*, J. Amer. Math. Soc. **9** (1996), 1051–1094.
