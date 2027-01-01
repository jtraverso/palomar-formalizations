# Designs, set systems and discrepancy: details

[← Back to the list](../README.md)

## Kirkman's theorem on Steiner triple systems

Palomar: [PALOMAR-2026-10-28-000003](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-28-000003&version=1) (version 1) · code: [jtraverso/kirkman-steiner-triple-systems @ 1855141](https://github.com/jtraverso/kirkman-steiner-triple-systems/tree/18551414d822f7fa4fb7535dc43733c4b316c3a8) · [archived copy](https://github.com/PalomarArchive/jtraverso--kirkman-steiner-triple-systems--37adc3898c80/tree/palomar/PALOMAR-2026-10-28-000003-v1/18551414d822f7fa4fb7535dc43733c4b316c3a8)

**What is proved.** A Lean 4 / Mathlib formalization of Kirkman's 1847 theorem: for v ≥ 1, a Steiner triple system on v points (a family of 3-subsets covering every pair of distinct points exactly once) exists if and only if v ≡ 1 or 3 (mod 6). Sufficiency is proved by Bose's and Skolem's constructions from Steiner quasigroups. Mathlib does not contain Steiner triple systems.

**Sources.**

* T. P. Kirkman, *On a problem in combinations*, Cambridge and Dublin Mathematical Journal 2 (1847), 191–204.

<details><summary>Background references</summary>

* R. C. Bose, *On the construction of balanced incomplete block designs*, Annals of Eugenics 9 (1939), 353–399. [doi:10.1111/j.1469-1809.1939.tb02219.x](https://doi.org/10.1111/j.1469-1809.1939.tb02219.x)
* Th. Skolem, *Some remarks on the triple systems of Steiner*, Mathematica Scandinavica 6 (1958), 273–280. [doi:10.7146/math.scand.a-10551](https://doi.org/10.7146/math.scand.a-10551) · [free full text](https://www.mscand.dk/article/download/10551/8572)

</details>

## Counting Steiner triple systems: Wilson (1974) and Linial–Luria (2013)

Palomar: [PALOMAR-2026-10-22-000017](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-22-000017&version=2) (version 2) · code: [jtraverso/counting-steiner-triple-systems @ 52fda83](https://github.com/jtraverso/counting-steiner-triple-systems/tree/52fda83038df7442c576e17edffba591db703cb8) · [archived copy](https://github.com/PalomarArchive/jtraverso--counting-steiner-triple-systems--25dd3ac3d9ea/tree/palomar/PALOMAR-2026-10-22-000017-v1/52fda83038df7442c576e17edffba591db703cb8)

**What is proved.** A complete Lean 4 / Mathlib formalization of R. M. Wilson's "Nonisomorphic Steiner triple systems" (inequality (2.1), Theorems 1–4, Lemmas 3–5, including the exact numbers of Latin squares of orders 6, 7 and 8 and the bounds N(19) ≥ 2450, N(21) ≥ 2160980, N(25) ≥ 163929929318400) and of N. Linial and Z. Luria's "An upper bound on the number of Steiner triple systems" (Theorems 1.1 and 1.2 with explicit error terms). Version 2 adds a proof of the van der Waerden permanent theorem (Egorychev, Falikman), following Gurvits's proof as simplified by Laurent and Schrijver. The parts of Wilson's Theorems 2 and 3 that rely on it are stated both as implications from the hypothesis vdWPC, as in the paper, and unconditionally (theorem2_full, theorem3_full). Finite computations are kernel-checked certificates (no native_decide). Mathlib does not contain these results.

**Sources.**

* R. M. Wilson, *Nonisomorphic Steiner triple systems*, Mathematische Zeitschrift 135 (1974), 303–313. [doi:10.1007/BF01215371](https://doi.org/10.1007/BF01215371)
* N. Linial, Z. Luria, *An upper bound on the number of Steiner triple systems*, Random Structures & Algorithms 43 (2013), 399–406. [doi:10.1002/rsa.20487](https://doi.org/10.1002/rsa.20487)
* M. Laurent, A. Schrijver, *On Leonid Gurvits's proof for permanents*, The American Mathematical Monthly 117 (2010), 903–911. [doi:10.4169/000298910X523380](https://doi.org/10.4169/000298910X523380) · [free full text](https://www.tandfonline.com/doi/abs/10.4169/000298910X523380)

<details><summary>Background references</summary>

* J. Doyen, R. M. Wilson, *Embeddings of Steiner triple systems*, Discrete Mathematics 5 (1973), 229–239. [doi:10.1016/0012-365X(73)90139-8](https://doi.org/10.1016/0012-365X(73)90139-8) · [free full text](https://doi.org/10.1016/0012-365x(73)90139-8)
* M. B. Wells, *The number of latin squares of order eight*, Journal of Combinatorial Theory 3 (1967), 98–99. [doi:10.1016/S0021-9800(67)80021-8](https://doi.org/10.1016/S0021-9800(67)80021-8) · [free full text](https://www.sciencedirect.com/science/article/pii/S0021980067800218/pdf)
* L. Gurvits, *Van der Waerden/Schrijver-Valiant like conjectures and stable (aka hyperbolic) homogeneous polynomials: one theorem for all*, The Electronic Journal of Combinatorics 15 (2008), R66. [doi:10.37236/790](https://doi.org/10.37236/790) · [free full text](https://www.combinatorics.org/ojs/index.php/eljc/article/download/v15i1r66/pdf)
* G. P. Egorychev, *The solution of van der Waerden's problem for permanents*, Advances in Mathematics 42 (1981), 299–305. [doi:10.1016/0001-8708(81)90044-X](https://doi.org/10.1016/0001-8708(81)90044-X) · [free full text](https://www.sciencedirect.com/science/article/pii/000187088190044X/pdf)
* D. I. Falikman, *Proof of the van der Waerden conjecture regarding the permanent of a doubly stochastic matrix*, Mathematical Notes of the Academy of Sciences of the USSR 29 (1981), 475–479. [doi:10.1007/BF01163285](https://doi.org/10.1007/BF01163285)

</details>

## Keevash, Counting designs, Theorem 2.1: triangle decompositions of typical graphs

Palomar: [PALOMAR-2026-11-14-000022](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-14-000022&version=2) (version 2) · code: [jtraverso/keevash-triangle-decompositions @ 274272d](https://github.com/jtraverso/keevash-triangle-decompositions/tree/274272da83ddb513437e4394bb79995c215954ee) · [archived copy](https://github.com/PalomarArchive/jtraverso--keevash-triangle-decompositions--8091ac93e742/tree/palomar/PALOMAR-2026-11-14-000022-v2/274272da83ddb513437e4394bb79995c215954ee)

**What is proved.** A Lean 4 / Mathlib formalization of Theorem 2.1 of P. Keevash, "Counting designs" (arXiv:1504.02909): there are c₀ > 0 and n₀ such that every graph G on n ≥ n₀ vertices with all degrees even and 3 | e(G) that is (c,h)-typical, with density d(G) > n^(-10^-7) and c ≤ c₀·d(G)^(10^6), has a triangle decomposition; h = 2 (the paper's c-typical case, KeevashTri.theorem_2_1_ctyp, new in v2) and h = 16 (KeevashTri.theorem_2_1, v1). (c,h)-typical means |⋂_{x∈S} G(x)| = (1 ± |S|c)·d(G)^|S|·n for every vertex set S with |S| ≤ h; for h = 2 this is degrees (1 ± c)·d(G)·n and pair codegrees (1 ± 2c)·d(G)²·n (the paper asks (1 ± c) for pairs, so the hypothesis here is slightly weaker). The density and typicality thresholds are the paper's (n^(-10^-7) and c₀·d^(10^6)); c₀ and n₀ are not explicit. Quantitative internals of the c-typical proof: c_e = max(c, n^(-1/10)), goodness parameter c' = c_e^(1/4), at most η = 16c'^2·n + 4/(c'^2·d^16) bad one-vertex extensions of a c'-good set of at most 15 vertices. The proof follows the paper's strategy (random algebraic template over F₂^a, Nibble, Cover, Hole, Completion), with every random greedy algorithm of the Completion replaced by a deterministic potential (pessimistic-estimator) argument. Earlier registered entries are imported as lake dependencies: the hypergraph matching nibble of Ehard–Glock–Joos (PALOMAR-2026-10-17-000004) and the Steiner triple system material of PALOMAR-2026-10-22-000017 v2. Mathlib does not contain this result.

**Sources.**

* Peter Keevash, *Counting designs*, arXiv:1504.02909v1; J. Eur. Math. Soc. 20 (2018), 903–927: Theorem 2.1, Sections 2–4 (Setup 2.2–2.3, Lemmas 2.4–2.10, 3.1–3.2, 4.1–4.3). [free full text](https://arxiv.org/pdf/1504.02909) (arXiv)

## Keevash, The existence of designs II, Lemma 3.8 (ext*): extensions in the random algebraic template

Palomar: [PALOMAR-2026-11-17-000009](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-17-000009&version=1) (version 1) · code: [jtraverso/keevash-designs-ii-extension-lemma @ 0338614](https://github.com/jtraverso/keevash-designs-ii-extension-lemma/tree/033861405884cecb052530b636e2f76e51aa21f5) · [archived copy](https://github.com/PalomarArchive/jtraverso--keevash-designs-ii-extension-lemma--34b2df4b4733/tree/palomar/PALOMAR-2026-11-17-000009-v1/033861405884cecb052530b636e2f76e51aa21f5)

**What is proved.** A Lean 4 / Mathlib formalization of Lemma 3.8 (Lemma ext*) of P. Keevash, "The existence of designs II" (arXiv:1802.05900): in the random algebraic template M* built from independent uniform injections f_j : [n] → F_{p^a}-like field K (j < z), random colours T_e and orders π_e of the r-sets, random A_φ and activations, the number of configurations of an extension all of whose atoms γ(ψ) lie below ∂^γ M* is at least an explicit expectation-type lower bound minus 2εN^v, except with an explicit failure probability (a with-high-probability statement in the regime described below). The statement DesignsII.TParams.lemma_3_8 is fully quantitative, an explicit finite-N bound: the lower bound is |C|·(z+1−kd)_m·(a^m − m²·K_c·(n^(q−r))^(m−2))·p^m − 2εN^v (K_c occurs once, also for m = 2) with a = ω|V(Φ)|^(q−r) − (q−r)·s·n^(q−r−1), K_c = q^(r+1) n^(q−r−1) q^r n^(q−r) (1+C(q,r)) and p = (2N^(q−r))^(-1) z^(-C(q,r)) ((q−r)!/q!)^C(q,r) |𝒜|^(-1) k_min/N_act, and the failure probability is at most C(z,kd)·p_deg^kd + 2exp(−ε²N/(2c₁)) + 2exp(−ε²N/(2c₂)) with explicit constants c₁ = c₁(z,q,r,m,Δ) and c₂ = c₂(z,q,r,m,Δ,Smax), where Smax bounds the sizes of the non-colour coordinates (|𝒜|, N_act, ...) (p_deg = |F|^s N^(s−1) (N−s)!/N! bounds the probability that a colour is degenerate at the s fixed vertices). The bound holds for all permitted parameters. Asymptotic remarks (the Lean theorem itself is a finite-N inequality): every term of the failure probability tends to 0 as N → ∞ when s ≥ 1, 1 ≤ kd ≤ z and z, q, r, m, Δ, Smax, |F|, s, kd and ε > 0 are fixed (it does not for kd = 0 or s = 0). No claim is made that the lower bound is positive: for m ≥ 1 it is ≤ 0 for instance if m > z+1−kd, k_min = 0 or a ≤ 0, and for any m if 2εN^v exceeds the main term (for m = 0, the empty configuration, the main term is |C|). When q > r and m ≥ 2 the correction is at most a constant times n^((q−r)m−1), hence o(a^m) if moreover a ≥ c·n^(q−r) for a fixed c > 0; when q = r or m = 1 it need not be of lower order. The hypotheses are those of the paper: Φ is a Σ-adapted [q]-complex, (Φ, γ[G]) is (ω,h)-extendable (Definition 2.9), the copies used are Φ-embeddings of A = Σ^≤ and those with γ(φ) ≤_γ G are activated with threshold ≥ k_min. The proof follows the paper (Lemma e|E for the conditional probabilities given the fixed vertices, a two-stage Lipschitz concentration for the covering count, the template decomposition of Designs I Lemma 3.3), with the corrections recorded under fidelity. Mathlib does not contain this result.

**Sources.**

* Peter Keevash, *The existence of designs II*, arXiv:1802.05900v1: Section 2 (Definitions 2.1–2.9, 2.11–2.12, 2.17–2.23, Lemma 2.21), Section 3.2 (Definition 3.2, the template), Section 3.3 (local events, Lemma 3.6 e|E, Lemma 3.8 ext*). [free full text](https://arxiv.org/pdf/1802.05900) (arXiv)

<details><summary>Background references</summary>

* Peter Keevash, *The existence of designs*, Section 3 (the template, Lemma 3.3), Lemmas 2.11 (lip3), 3.6 and 3.8. [free full text](https://arxiv.org/pdf/1401.3665) (arXiv)

</details>

## Keevash, The existence of designs II: Lemma e|E (two-sided) and the thinning probability of the nibble

Palomar: [PALOMAR-2026-11-18-000002](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-18-000002&version=1) (version 1) · code: [jtraverso/keevash-designs-ii-thinning @ 0e5be71](https://github.com/jtraverso/keevash-designs-ii-thinning/tree/0e5be71f8ffb34ad3edd4fc170cb5d7441738bd7) · [archived copy](https://github.com/PalomarArchive/jtraverso--keevash-designs-ii-thinning--accce215e339/tree/palomar/PALOMAR-2026-11-18-000002-v1/0e5be71f8ffb34ad3edd4fc170cb5d7441738bd7)

**What is proved.** A Lean 4 / Mathlib formalization of two probabilistic estimates in the random algebraic template of P. Keevash, "The existence of designs II" (arXiv:1802.05900), as explicit finite-N inequalities. (1) DesignsII.TParams.lemma_e_E (Lemma 3.6 e|E with Remark 3.7(i), two-sided): in the template space conditioned on the values of the colours at a set U of fixed vertices, a copy φ meeting U in at most r−1 vertices, whose revealed values are F-linearly independent, passes the tests of colour j with probability between (1−δ)ρ₀(k) and ρ₀(k)/(1−δ), where δ = (q²+q|U|)/N < 1 and ρ₀(k) = N^(r−q) z^(−C(q,r)) ((q−r)!/q!)^C(q,r) |𝒜|^(−1) k/N_act. (2) DesignsII.TParams.thinning_probability (the computation of P(φ ∈ Φ') in the proof of Lemma 3.9 nibble): for families C_i (i < m) of copies of pairwise distinct colours, with covering masses μ_i = ∑_{x∈C_i} P(x passes) ≤ 1, thinning parameters q_i ∈ [0,1] with μ_i q_i = t for all i, and independent thinning coins whose event for the covering pattern w has probability ∏_i (1 − w_i q_i), the probability that the realised covering pattern's coin succeeds is (1−t)^m up to 2^m((∑_i μ_i)² + (m+1)·errMax), where errMax is an explicit maximum, over subsets of the families, of second-order terms (pairs of copies within a family and copies of different families sharing an edge). Both statements are finite-N inequalities valid for all permitted parameters; no asymptotic claim is part of the statements. Mathlib does not contain these results.

**Sources.**

* Peter Keevash, *The existence of designs II*, arXiv:1802.05900v1: Section 3.3 (Lemma 3.6 e|E, Remark 3.7(i)) and the proof of Lemma 3.9 (nibble), the computation of P(φ ∈ Φ' | E^{e'} ∩ C). [free full text](https://arxiv.org/pdf/1802.05900) (arXiv)

## Keevash, The existence of designs II: Lemma kahn+ with equal weights, and the nibble matching for [0,1]-valued tests

Palomar: [PALOMAR-2026-11-19-000022](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-19-000022&version=1) (version 1) · code: [jtraverso/keevash-designs-ii-kahn @ e27207e](https://github.com/jtraverso/keevash-designs-ii-kahn/tree/e27207ee346c481e0cbfc9c236b941c64a8647e8) · [archived copy](https://github.com/PalomarArchive/jtraverso--keevash-designs-ii-kahn--21ba90c2a1ee/tree/palomar/PALOMAR-2026-11-19-000022-v1/e27207ee346c481e0cbfc9c236b941c64a8647e8)

**What is proved.** A Lean 4 / Mathlib formalization of the equal-weight case of Lemma kahn+ of P. Keevash, "The existence of designs II" (arXiv:1802.05900), deduced from the theorem of Ehard, Glock and Joos on pseudorandom hypergraph matchings, and of the form in which it is applied in the proof of Lemma 3.9 (nibble). (1) DesignsII.kahn_plus_equal_weights: for 0 < δ < 1 and k ≥ 2 there is Δ₀ such that, for every real Δ ≥ Δ₀, every finite hypergraph H whose edges have at most k vertices, whose degrees are at most Δ and whose codegrees of distinct vertices are at most Δ^(1−δ), with |H| ≤ exp(Δ^((δ/(50k²))²)), and every family of at most exp(Δ^((δ/(50k²))²)) nonnegative test functions p_j on V(H), there is a matching M ⊆ H such that for every j satisfying the spread condition (every edge sum ∑_{v∈e} p_j(v), multiplied by Δ^(1+δ), is at most the total ∑_{e∈H} ∑_{v∈e} p_j(v)), the covered mass ∑_{v∈⋃M} p_j(v) differs from ∑_{e∈H} ∑_{v∈e} p_j(v)/Δ by at most Δ^(−δ/(50k²)) times the latter. (2) DesignsII.nibble_matching_tests: under the same hypotheses, for every η with 0 ≤ η < 1 and test functions with values in [0,1], the matching can be chosen so that for every j whose support (the vertices with p_j(v) ≠ 0) has degrees at least (1−η)Δ, the mass of p_j on the vertices not covered by M is at most max((η + Δ^(−δ/(50k²)))·∑_v p_j(v), k·Δ^δ/(1−η)). Both statements quantify over all Δ ≥ Δ₀ with Δ₀ depending only on δ and k; Δ₀ is not made explicit. Mathlib does not contain these results.

**Sources.**

* Peter Keevash, *The existence of designs II*, arXiv:1802.05900v1: Section 3.1, Lemma kahn+ (stated there without proof, attributed to Kahn), and its application with uniform weights in the proof of Lemma 3.9 (nibble). [free full text](https://arxiv.org/pdf/1802.05900) (arXiv)

<details><summary>Background references</summary>

* Stefan Ehard, Stefan Glock, Felix Joos, *Pseudorandom hypergraph matchings*, Combinatorics, Probability and Computing 29 (2020), 868–885; arXiv:1907.09946: Theorem 1.2. [doi:10.1017/S0963548320000280](https://doi.org/10.1017/S0963548320000280) · [free full text](https://arxiv.org/pdf/1907.09946) (arXiv)

</details>

## Keevash, The existence of designs II: Lemma dom (Freedman's inequality) for independent uniform permutations

Palomar: [PALOMAR-2026-11-25-000007](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-25-000007&version=1) (version 1) · code: [jtraverso/keevash-designs-ii-concentration @ a5d3dbf](https://github.com/jtraverso/keevash-designs-ii-concentration/tree/a5d3dbf29551287854557e3e2d6828b5d815cec3) · [archived copy](https://github.com/PalomarArchive/jtraverso--keevash-designs-ii-concentration--f0cdf5a5ed39/tree/palomar/PALOMAR-2026-11-25-000007-v1/a5d3dbf29551287854557e3e2d6828b5d815cec3)

**What is proved.** A Lean 4 / Mathlib formalization of the domination inequality (Lemma dom of P. Keevash, "The existence of designs II", arXiv:1802.05900, recalled there from "The existence of designs", Lemma 2.4; a form of Freedman's inequality) for random variables on a finite product of independent uniformly random permutations. All statements are exact finite inequalities on the space of all tuples (ω_c)_{c∈ι} of permutations ω_c of [a_c], ι finite, with the uniform measure. (1) DesignsII.freedman_perm: let F be a real function of the tuple, b_c ≥ 0 with b_c ≤ C (C > 0) such that changing the coordinate c changes F by at most b_c, and m_c such that for each c either b_c ≤ m_c, or F depends on ω_c only through an event E_c ⊆ Perm([a_c]) and 2·P(E_c)·b_c ≤ m_c; if ∑_c m_c > 0, then for every λ > 0, P(F − E F ≥ λ) ≤ exp(−λ²/(2C(λ + ∑_c m_c))). (2) DesignsII.count_tail_perm: for a counting variable X = #{β ∈ D : Ev_β}, if each event Ev_β (β ∈ D) is unaffected by the coordinates c with β ∉ Inf_c, |D ∩ Inf_c| ≤ C for every c, and for each c either |D ∩ Inf_c| ≤ m_c or the events Ev_β (β ∈ D ∩ Inf_c) depend on ω_c only through an event E_c with 2·P(E_c)·|D ∩ Inf_c| ≤ m_c, then, if ∑_c m_c > 0, for every λ > 0, P(|X − E X| ≥ λ) ≤ 2·exp(−λ²/(2C(λ + ∑_c m_c))). The point of these variance-sensitive bounds, as opposed to the bounded-differences inequality (Lemma lip3 of the paper, which gives P(|X − E X| > t) ≤ 2exp(−t²/(2B)) with B = ∑_c a_c b_c²), is that a coordinate whose change can move X by a large amount b_c, but only with small probability, contributes 2·P(E_c)·b_c instead of a_c·b_c² to the variance proxy; in the nibble of the paper (Lemma 3.9) the degree of an atom is a count of copies whose activation coordinates have exactly this form, and the bounded-differences bound is too weak there when q − r ≥ 2. Mathlib does not contain these results.

**Sources.**

* Peter Keevash, *The existence of designs II*, arXiv:1802.05900v1: Section 2 (Probabilistic methods), Definition of (C,μ)-dominated variables and Lemma dom (recalled from 'The existence of designs', Lemma 2.4); used in the proof of Lemma 3.9 (nibble). [free full text](https://arxiv.org/pdf/1802.05900) (arXiv)

<details><summary>Background references</summary>

* David A. Freedman, *On tail probabilities for martingales*, The Annals of Probability 3 (1975), 100–118. [doi:10.1214/aop/1176996452](https://doi.org/10.1214/aop/1176996452) · [free full text](https://projecteuclid.org/journals/annals-of-probability/volume-3/issue-1/On-Tail-Probabilities-for-Martingales/10.1214/aop/1176996452.pdf)

</details>

## The Hilton–Milner theorem

Palomar: [PALOMAR-2026-10-28-000001](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-28-000001&version=1) (version 1) · code: [jtraverso/hilton-milner @ 6059a0d](https://github.com/jtraverso/hilton-milner/tree/6059a0d6f13378b9a92fba297f2d774598ee0f7d) · [archived copy](https://github.com/PalomarArchive/jtraverso--hilton-milner--c43d1f8a75cc/tree/palomar/PALOMAR-2026-10-28-000001-v1/6059a0d6f13378b9a92fba297f2d774598ee0f7d)

**What is proved.** A Lean 4 / Mathlib formalization of the Hilton–Milner theorem: for k ≥ 2 and n > 2k, a nontrivial intersecting family of k-subsets of an n-set (no element lies in all members) has at most C(n−1, k−1) − C(n−k−1, k−1) + 1 members, and this bound is attained. Intersecting is Mathlib's Set.Intersecting. Mathlib contains the Erdős–Ko–Rado theorem but not this result.

**Sources.**

* A. J. W. Hilton, E. C. Milner, *Some intersection theorems for systems of finite sets*, The Quarterly Journal of Mathematics 18 (1967), 369–384. [doi:10.1093/qmath/18.1.369](https://doi.org/10.1093/qmath/18.1.369)

<details><summary>Background references</summary>

* P. Frankl, Z. Füredi, *Non-trivial intersecting families*, Journal of Combinatorial Theory, Series A 41 (1986), 150–153. [doi:10.1016/0097-3165(86)90121-4](https://doi.org/10.1016/0097-3165(86)90121-4) · [free full text](https://doi.org/10.1016/0097-3165(86)90121-4)

</details>

## Ray-Chaudhuri–Wilson: uniform families with restricted intersections

Palomar: [PALOMAR-2026-10-28-000012](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-28-000012&version=1) (version 1) · code: [jtraverso/restricted-intersections @ ebb9080](https://github.com/jtraverso/restricted-intersections/tree/ebb90800eda4ec83cc18c6da2135b8718757f6e2) · [archived copy](https://github.com/PalomarArchive/jtraverso--restricted-intersections--ad53241811dd/tree/palomar/PALOMAR-2026-10-28-000012-v1/ebb90800eda4ec83cc18c6da2135b8718757f6e2)

**What is proved.** Formalizes Theorem 3 of On t-designs (1975): a k-uniform family of subsets of an n-element ground set whose distinct-pair intersection sizes lie in L ⊆ {0,...,k−1} has at most binomial(n,|L|) members. Includes the actual-intersection-spectrum formulation, the uniform one-intersection bound, and equality examples consisting of all s-subsets.

**Sources.**

* Dijen K. Ray-Chaudhuri, Richard M. Wilson, *On t-designs*, Osaka Journal of Mathematics 12(3) (1975), 737–744, Theorem 3. [doi:10.18910/7296](https://doi.org/10.18910/7296) · [free full text](https://ir.library.osaka-u.ac.jp/repo/ouka/all/7296/ojm12_03_15.pdf)

## The Beck–Fiala integer-making theorem

Palomar: [PALOMAR-2026-10-15-000009](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-15-000009&version=1) (version 1) · code: [jtraverso/beck-fiala @ 52f1a12](https://github.com/jtraverso/beck-fiala/tree/52f1a12a140b0589ac39619dfd07807d98fdbaf5) · [archived copy](https://github.com/PalomarArchive/jtraverso--beck-fiala--f2fa29dec96f/tree/palomar/PALOMAR-2026-10-15-000009-v1/52f1a12a140b0589ac39619dfd07807d98fdbaf5)

**What is proved.** A Lean 4 / Mathlib formalization of the Beck–Fiala integer-making theorem in its rational unit-cube form: if A is a 0/1 matrix in which every column has at most t ≥ 1 ones and x ∈ [0,1]^N has rational coordinates, then x can be rounded to y ∈ {0,1}^N with |∑ᵢ A j i (y i − x i)| < t for every row j; moreover the rounding can keep every coordinate of x that is already 0 or 1. The proof is the floating-coordinates argument: while some coordinates are strictly between 0 and 1, the rows with more than t floating coordinates are fewer than the floating coordinates, so a nonzero direction keeps their sums fixed, and moving along it makes a coordinate integral; induction on the number of floating coordinates.

**Sources.**

* József Beck, Tibor Fiala, *“Integer-making” theorems*, Discrete Applied Mathematics 3 (1981), no. 1, 1–8. [doi:10.1016/0166-218X(81)90022-6](https://doi.org/10.1016/0166-218X(81)90022-6) · [free full text](https://doi.org/10.1016/0166-218x(81)90022-6)

## Bicolouring Steiner triple systems (Colbourn–Dinitz–Rosa product, Dinitz–Stinson conditions)

Palomar: [PALOMAR-2026-11-04-000014](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-04-000014&version=1) (version 1) · code: [jtraverso/cdr-bicolouring-sts @ a768a98](https://github.com/jtraverso/cdr-bicolouring-sts/tree/a768a98a648e94ad38d0d84501867c999927c546) · [archived copy](https://github.com/PalomarArchive/jtraverso--cdr-bicolouring-sts--063de2d8ca97/tree/palomar/PALOMAR-2026-11-04-000014-v1/a768a98a648e94ad38d0d84501867c999927c546)

**What is proved.** A Lean 4 / Mathlib formalization of the product theorem of Colbourn, Dinitz and Rosa for bicoloured Steiner triple systems and of the necessary conditions of Dinitz and Stinson. A bicolouring of an STS colours the points so that every block receives exactly two colours. bicolourable3_mul (CDR 1999, Theorem 2.4): if there is an (a, b, c)-bicolourable STS(u) with c = max(a, b, c) and c ≤ a + b, and an (x, y, z)-bicolourable STS(v), then there is an (ax + by + cz, ay + bz + cx, az + bx + cy)-bicolourable STS(uv). Dinitz–Stinson Proposition 1.2: for a bicoloured STS on v points with colour classes of sizes c_k, 3 Σ c_k (c_k − 1) = v (v − 1) (IsSTS.three_mul_sum); no two distinct colour classes have size 2 (not_two_classes_of_size_two); and with three colour classes at most one class size is odd (Bicolourable3.not_two_odd). Four statements. The proof of Theorem 2.4 includes Lemma 2.3 of the article (forbidden latin squares exist when max(a, b, c) ≤ n/2), Ryser's theorem on completing latin arrays, and de Werra's equalized edge colourings of bipartite graphs.

**Sources.**

* Charles J. Colbourn, Jeffrey H. Dinitz, Alexander Rosa, *Bicoloring Steiner Triple Systems*, Electronic Journal of Combinatorics 6 (1999), #R25: Theorem 2.4, Lemma 2.3, Proposition 1.4. [doi:10.37236/1457](https://doi.org/10.37236/1457) · [free full text](https://www.combinatorics.org/ojs/index.php/eljc/article/download/v6i1r25/pdf)
* Jeffrey H. Dinitz, Douglas R. Stinson, *A Singular Direct Product for Bicolorable Steiner Triple Systems*, Author's copy, https://site.uvm.edu/jdinitz/files/2021/04/bicolor2.pdf: Proposition 1.2.
* H. J. Ryser, *A combinatorial theorem with an application to latin rectangles*, Proceedings of the American Mathematical Society 2 (1951), 550–552.
* D. de Werra, *Balanced schedules*, INFOR 9 (1971); the form used by Colbourn–Dinitz–Rosa.

## The Frankl–Wilson theorems: modular restricted intersections and the chromatic number of ℝⁿ

Palomar: [PALOMAR-2026-11-30-000019](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-30-000019&version=1) (version 1) · code: [jtraverso/frankl-wilson @ 8d65d66](https://github.com/jtraverso/frankl-wilson/tree/8d65d661f0fb4e3839c3969e821aae8e6c66ca71) · [archived copy](https://github.com/PalomarArchive/jtraverso--frankl-wilson--37d425c71361/tree/palomar/PALOMAR-2026-11-30-000019-v1/8d65d661f0fb4e3839c3969e821aae8e6c66ca71)

**What is proved.** A Lean 4 / Mathlib formalization of two results of Frankl and Wilson (1981). The modular restricted-intersection theorem in its non-uniform form (FranklWilson.card_le_sum_choose_modular): if p is prime, L is a set of s residues mod p, every member of a family F of subsets of an n-element set has size not in L mod p and any two distinct members meet in a number of points lying in L mod p, then |F| ≤ ∑_{i ≤ s} C(n, i). The geometric consequence (FranklWilson.chromatic_bound): for every prime p, a colouring of ℝ^{4p−1} (EuclideanSpace ℝ (Fin (4p−1))) that gives different colours to points at distance 1 uses at least C(4p−1, 2p−1) / ∑_{i<p} C(4p−1, i) colours, stated as C(4p−1, 2p−1) ≤ m · ∑_{i<p} C(4p−1, i) for a colouring with m colours; this ratio grows exponentially in p. The case p = 2 gives at least 5 colours for ℝ⁷ (FranklWilson.five_le_of_seven). Mathlib does not contain these results.

**Sources.**

* P. Frankl, R. M. Wilson, *Intersection theorems with geometric consequences*, Combinatorica 1 (1981), no. 4, 357–368. [doi:10.1007/BF02579457](https://doi.org/10.1007/BF02579457)

## Keevash, The existence of designs II: a counterexample to the symmetric octahedral decomposition lemma (Lemma 5.4, oct:lattice)

Palomar: [PALOMAR-2026-11-29-000097](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-29-000097&version=1) (version 1) · code: [jtraverso/keevash-designs-ii-oct-lattice-counterexample @ 8e766a1](https://github.com/jtraverso/keevash-designs-ii-oct-lattice-counterexample/tree/8e766a19c1bb9a79a2d42d31058e9b6ec72b56ed) · [archived copy](https://github.com/PalomarArchive/jtraverso--keevash-designs-ii-oct-lattice-counterexample--5428e4f406d9/tree/palomar/PALOMAR-2026-11-29-000097-v1/8e766a19c1bb9a79a2d42d31058e9b6ec72b56ed)

**What is proved.** A Lean 4 / Mathlib proof that Lemma 5.4 (label oct:lattice) of P. Keevash, "The existence of designs II" (arXiv:1802.05900v1), is false as stated. The lemma says: if Φ is an (ω,s)-extendable Σ-adapted R-complex, B ⊆ R with |B| = r, s = 3r², n = |V(Φ)| > n₀(r,G) and ω > n^(−1/2), H is a symmetric subgroup of G^(Σ^B) for a finite abelian group G, and J ∈ H^(Φ_B) is symmetric and null, then J = ∂Ψ = Σ_{ψ*} χ(Ψ_{ψ*},ψ*) for some Ψ ∈ H^(O^B(Φ)), where χ(v,ψ*)_{ψ*ψτ} = s(ψ)·vτ for ψ ∈ O^B_B, τ ∈ Σ^B_B. The Lean theorem DesignsII.oct_lattice_sym_false states: for every n₀ there is n ≥ n₀ such that, for R = B = Fin 2 (r = 2, s = 12), Σ = Sym(Fin 2), G = ZMod 2, H = the diagonal subgroup of G^Σ and Φ = the complete [2]-complex on Fin n (all injective labelled maps), Φ is Σ-adapted, (2^(−24),12)-extendable (Definition 2.9 of the paper, as in the dependency), |V(Φ)| = n, n^(−1/2) < 2^(−24), H is symmetric, and the conclusion of the lemma (with B = R) fails: there is a symmetric null J ∈ H^(Φ_R) that is not ∂Ψ for any Ψ ∈ H^(O^R(Φ)). The vector J is the constant 1 on the six ordered pairs of distinct vertices among 0, 1, 2 (a triangle); the linear functional ℓ(K) = Σ_{a<b} (K_{(a,b)})_{id} ∈ ZMod 2 vanishes on χ(v,ψ*) for every v ∈ H and every Φ-embedding ψ* of O^R (a 4-cycle, whose four edges are each counted once), while ℓ(J) = 3 = 1. Remarks that are not part of the formal statement: the same functional, read modulo 2, shows that the lemma also fails for G = ℤ with H = ℤ·(1,−1) (J the circulation of a triangle), which is outside the paper's finiteness assumption on G but torsion-free like the group ℤ^D for which the paper invokes the lemma (in the proof of Lemma lattice:null of Section 5.2, with H spanned by the type vectors of a vector system). Theorem 3.1 of the paper assumes that its vector system is elementary; neither example is of that form (ℤ/2 is not ℤ^D, and ℤ·(1,−1) is spanned by the two type vectors ±(1,−1), which an elementary system cannot both have). This entry makes no claim about Lemma lattice:null, Theorem 3.1 or the headline theorems. Mathlib does not contain this result.

**Sources.**

* Peter Keevash, *The existence of designs II*, arXiv:1802.05900v1 (the only version): Section 5.1, Definitions 5.1 (null) and 5.2 (symmetric characteristic vectors), Lemma 5.4 (oct:lattice); Definitions 2.9 (extendability), 2.14 (adapted), 2.29 (the action on G^(Σ^B)) and 2.33 (symmetric). [free full text](https://arxiv.org/pdf/1802.05900) (arXiv)

## High-girth Steiner triple systems (Kwan–Sah–Sawhney–Simkin)

Palomar: [PALOMAR-2027-01-01-000211](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-01-000211&version=1) (version 1) · code: [jtraverso/high-girth-steiner-triple-systems @ 0d1a1ed](https://github.com/jtraverso/high-girth-steiner-triple-systems/tree/0d1a1ed184181596a6aea40b5c3315ad3afa2d79) · [archived copy](https://github.com/PalomarArchive/jtraverso--high-girth-steiner-triple-systems--2784ad3efaca/tree/palomar/PALOMAR-2027-01-01-000211-v1/0d1a1ed184181596a6aea40b5c3315ad3afa2d79)

**What is proved.** A Lean 4 / Mathlib proof of Theorem 1.1 of Kwan, Sah, Sawhney and Simkin, High-girth Steiner triple systems (Annals of Mathematics 200, 2024; arXiv:2201.04554). KSSS.theorem_1_1: for every natural number g there is a natural number N₀ such that for every N ≥ N₀ with N ≡ 1 or 3 (mod 6) there is a Steiner triple system on N vertices which contains no (j, j − 2)-configuration for any j with 4 ≤ j ≤ g. A Steiner triple system is a set of 3-element subsets of the vertex set such that every 2-element subset is contained in exactly one of them. A (j, j − 2)-configuration is a set of j − 2 distinct triples of the system which together span at most j vertices. The number N₀ is existential and not computed, so nothing is claimed for any particular N. Theorem 1.3 of the paper (a lower bound for the number of such systems) is not claimed.

**Sources.**

* Matthew Kwan, Ashwin Sah, Mehtaab Sawhney, Michael Simkin, *High-girth Steiner triple systems*, Theorem 1.1 (Annals of Mathematics 200 (2024), no. 3, 1059–1156); numbering of arXiv:2201.04554v4. [doi:10.4007/annals.2024.200.3.4](https://doi.org/10.4007/annals.2024.200.3.4) · [free full text](https://arxiv.org/pdf/2201.04554) (arXiv)

[← Back to the list](../README.md)
