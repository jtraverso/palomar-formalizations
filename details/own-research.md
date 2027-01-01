# My own research: details

[← Back to the list](../README.md)

## Affine profile reduction for fractional triangle packings in split graphs

Palomar: [PALOMAR-2026-10-28-000028](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-28-000028&version=2) (version 2) · code: [jtraverso/erdos81-fractional-split-profiles @ f8690bc](https://github.com/jtraverso/erdos81-fractional-split-profiles/tree/f8690bcba57bddc5deefd8626f5b07e0d63e6086) · [archived copy](https://github.com/PalomarArchive/jtraverso--erdos81-fractional-split-profiles--2f8b880d7704/tree/palomar/PALOMAR-2026-10-28-000028-v2/f8690bcba57bddc5deefd8626f5b07e0d63e6086)

**What is proved.** A Lean 4 / Mathlib formalization of the main result of the author's preprint "Affine Profile Reduction for Fractional Triangle Packings in Split Graphs" (Erdős #81 series, Paper I): for every finite split graph G on n vertices, |E(G)| − 2ν₃*(G) ≤ n²/6 + n/2, where ν₃* is the fractional triangle packing number (the maximum total weight of a nonnegative weighting of the triangles with load at most one on every edge). It is stated both for the paper's finite split model (clique Fin p, independent vertices, neighbourhoods) and for every split graph in Mathlib's SimpleGraph, with the definitions of split graphs and fractional triangle packings of two registered entries; the weaker bound n²/6 + n of the first edition is also included. The proof reduces the fractional packing problem to neighbourhood profiles and a three-variable linear program, using finite LP duality. Version 2 states the finite LP duality used in the series as results of its own, over ℝ (Farkas' lemma in inequality form and covering/packing strong duality, from this proof) and over ℚ (Farkas' lemma by Fourier–Motzkin elimination and strong duality for the rational packing LP, from the author's Paper V).

**Sources.**

* Juan Pablo Traverso Gianini, *Affine Profile Reduction for Fractional Triangle Packings in Split Graphs*, Erdős #81 series, Paper I, preprint v1.4 (19 October 2026), Theorem 1.1 and its finite consequence; deposited in the series collection on Zenodo (series concept DOI 10.5281/zenodo.21273143) and in github.com/jtraverso/erdos-81-chordal-clique-partitions. [doi:10.5281/zenodo.23478825](https://doi.org/10.5281/zenodo.23478825) · [free full text](https://doi.org/10.5281/zenodo.23478825) (Zenodo)
* Juan Pablo Traverso Gianini, *Colorability and Realizability (Erdős #81 series, Paper V)*, Erdős #81 series, Paper V, preprint 1.0, in the 32-PDF series collection on Zenodo; Lean sources in github.com/jtraverso/erdos-81-chordal-clique-partitions. [doi:10.5281/zenodo.23479507](https://doi.org/10.5281/zenodo.23479507) · [free full text](https://doi.org/10.5281/zenodo.23479507) (Zenodo)

<details><summary>Background references</summary>

* Julius Farkas, *Theorie der einfachen Ungleichungen*, Journal für die reine und angewandte Mathematik 124 (1902), 1–27. [doi:10.1515/crll.1902.124.1](https://doi.org/10.1515/crll.1902.124.1)

</details>

## Complete-split extremizers for the fractional triangle-cover deficit on chordal graphs

Palomar: [PALOMAR-2026-10-29-000004](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-29-000004&version=1) (version 1) · code: [jtraverso/erdos81-complete-split-extremizers @ 7961c3a](https://github.com/jtraverso/erdos81-complete-split-extremizers/tree/7961c3aba6062b03de3df28f42d339c1aec145d8) · [archived copy](https://github.com/PalomarArchive/jtraverso--erdos81-complete-split-extremizers--398c83aea952/tree/palomar/PALOMAR-2026-10-29-000004-v1/7961c3aba6062b03de3df28f42d339c1aec145d8)

**What is proved.** A Lean 4 / Mathlib formalization of the main result of the author's preprint "Complete-Split Extremizers for a Fractional Triangle-Cover Functional on Chordal Graphs" (Erdős #81 series, Paper II). For a finite simple graph G let τ₃*(G) be its fractional triangle cover number (the least total weight of a nonnegative weighting of vertex pairs giving every triangle weight at least one on its edges) and Φ_τ(G) = |E(G)| − 2τ₃*(G). For every n ≥ 1, every chordal graph on n vertices satisfies Φ_τ(G) ≤ ⌊(2n + 1)²/24⌋, and equality is attained by a complete-split graph K_p ∨ K̄_q with p + q = n (Theorem 1.2). Chordality and fractional triangle covers use the definitions of two registered entries.

**Sources.**

* Juan Pablo Traverso Gianini, *Complete-Split Extremizers for a Fractional Triangle-Cover Functional on Chordal Graphs*, Erdős #81 series, Paper II, preprint v1.3 (19 October 2026), Theorem 1.2; deposited in the series collection on Zenodo (series concept DOI 10.5281/zenodo.21273143) and in github.com/jtraverso/erdos-81-chordal-clique-partitions. [doi:10.5281/zenodo.23478825](https://doi.org/10.5281/zenodo.23478825) · [free full text](https://doi.org/10.5281/zenodo.23478825) (Zenodo)

## Linear-error clique partitions of split graphs

Palomar: [PALOMAR-2026-10-29-000006](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-29-000006&version=1) (version 1) · code: [jtraverso/erdos81-split-clique-partitions @ a98dfa4](https://github.com/jtraverso/erdos81-split-clique-partitions/tree/a98dfa413428b3c532174575a39f89eb32b268b8) · [archived copy](https://github.com/PalomarArchive/jtraverso--erdos81-split-clique-partitions--91b4db9f18d8/tree/palomar/PALOMAR-2026-10-29-000006-v1/a98dfa413428b3c532174575a39f89eb32b268b8)

**What is proved.** A Lean 4 / Mathlib formalization of the main results of the author's preprint "Linear-Error Clique Partitions of Split Graphs via Structured Triangle Packing" (Erdős #81 series, Paper III): there is an absolute constant C such that every finite split graph G on n vertices satisfies |E(G)| − 2ν₃(G) ≤ n²/6 + C·n, where ν₃(G) is the maximum number of pairwise edge-disjoint triangles (Theorem 1.1); consequently G has a clique partition (a family of cliques covering every edge exactly once) with at most n²/6 + C·n cliques (Corollary 1.2). The quadratic coefficient 1/6 is the sharp one for split graphs. The constant C is existential and not explicit. Two ingredients of the proof, the asymptotic gap between fractional and integral triangle packings and exact triangle decompositions of dense triangle-divisible graphs, are taken from two registered formalizations (see related_formalizations).

**Sources.**

* Juan Pablo Traverso Gianini, *Linear-Error Clique Partitions of Split Graphs via Structured Triangle Packing*, Erdős #81 series, Paper III, preprint v1.6 (19 October 2026), Theorem 1.1 and Corollary 1.2; deposited in the series collection on Zenodo (series concept DOI 10.5281/zenodo.21273143) and in github.com/jtraverso/erdos-81-chordal-clique-partitions. [doi:10.5281/zenodo.23478825](https://doi.org/10.5281/zenodo.23478825) · [free full text](https://doi.org/10.5281/zenodo.23478825) (Zenodo)

## Clique partitions of chordal graphs: quantitative stability and sharp eventual bounds

Palomar: [PALOMAR-2026-11-01-000021](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-01-000021&version=2) (version 2) · code: [jtraverso/erdos81-chordal-quantitative-stability @ 39104cf](https://github.com/jtraverso/erdos81-chordal-quantitative-stability/tree/39104cffdbc26ee96eeb9091d9f75bfecf6d540e) · [archived copy](https://github.com/PalomarArchive/jtraverso--erdos81-chordal-quantitative-stability--77dfe98a72ff/tree/palomar/PALOMAR-2026-11-01-000021-v2/39104cffdbc26ee96eeb9091d9f75bfecf6d540e)

**What is proved.** A Lean 4 / Mathlib formalization of the chordal results of the author's preprint "Clique partitions with rooted simplicial defect: quantitative stability and sharp eventual bounds" (Erdős #81 series, Paper IV). With M(n) = ⌊n(n+1)/6⌋: there is b such that every chordal graph on n vertices has a clique partition into pieces of order at most four with at most M(n) + b pieces (Theorem A); for n large every chordal graph on n vertices has one with at most M(n) pieces, and some chordal graph on n vertices has one with exactly M(n) pieces that is optimal among all clique partitions (Theorem B, the bound asked in Erdős Problem #81 and its sharpness); 1/6 is the least quadratic coefficient (§6.3); the uniform mixed rounding of fractional triangle/K₄ packings (Theorem 3.1); integral stability with explicit constants and edit distance at most 16δ to a complete-split graph, for 0 ≤ δ ≤ γn² with γ = 10⁻¹⁶/4 (Theorem 6.1); same-root control of near-optimal partitions: one clique root satisfies all the conclusions of Theorem 6.1 and, for it, every partition with at most M(n) + τ pieces has at most τ + 48δ noncanonical pieces (Corollary 6.1a); the root-defect identity (6.7b); and the eventual classification of the extremal chordal graphs as complete-split graphs with a core of optimal size (Corollary 6.2). Version 2 adds the fixed-defect results for graphs of rooted simplicial defect at most s: the sharp eventual bound Q_s(n) = M(n + s) − C(s + 1, 2), attained by a partition optimal among all clique partitions (Theorem C); same-root stability with A_s = 2·10⁴¹·(s + 1)⁸ for 0 ≤ δ ≤ γn², edit distance at most A_s δ, at most τ + (1 + 7A_s)δ noncanonical pieces carrying at most 10τ + 10(1 + 7A_s)δ edges (Theorem C′); comparison with an optimal-size template at distance at most A_s δ + n√((1 + 4A_s)δ) and the equality case cp = c₄ = Q_s(n) (Corollary 6.3); the necessity of the square-root term (Proposition 6.3a); the bounds F₄(G) ≤ M(n − s) + ns (minus C(s + 1, 2) when 4s ≤ n) and their integral form up to εn² (Proposition 6.4); the sublinear-defect bound n²/6 + o(n²) and root stability (Theorem 6.5); the bound Q_s(n) for all s ≤ S once n ≥ T(P(S)), an explicit tower (Corollary 6.6); and the annex inequality: a chordal K_{d+2}-free graph has fractional triangle packing number at most ν₃ + (10 + d/2)n (G.1). 21 statements. The thresholds N and γ in Theorems B, C, C′ and Corollary 6.3 are existential; b, N, A_s and the tower are not claimed optimal.

**Sources.**

* Juan Pablo Traverso Gianini, *Clique partitions with rooted simplicial defect: quantitative stability and sharp eventual bounds*, Erdős #81 series, Paper IV, preprint v1.24.1: Theorems A, B, C, C′, 3.1, 6.1 and 6.5, Corollaries 6.1a, 6.2, 6.3 and 6.6, Propositions 6.3a and 6.4, identity (6.7b), the optimality of the quadratic coefficient (§6.3) and inequality (G.1) of the bounded-clique-gap annex. In the series collection on Zenodo (series concept DOI 10.5281/zenodo.21273143) and in github.com/jtraverso/erdos-81-chordal-clique-partitions (preprints/PAPER_IV). [doi:10.5281/zenodo.23479507](https://doi.org/10.5281/zenodo.23479507) · [free full text](https://doi.org/10.5281/zenodo.23479507) (Zenodo)

<details><summary>Background references</summary>

* Obinna Okechukwu, *Clique partitions and bounded simplicial defect*, arXiv:2609.20871v1 (15 September 2026), Theorem 1.1 and Corollary 1.2. [free full text](https://arxiv.org/pdf/2609.20871) (arXiv)
* Anonymous (repository credits: Morluto, N0zoM1z0), *Clique partitions of chordal graphs with linear error*, Preprint of 8 September 2026, manuscript/main.pdf at commit cbde8a0a0563372b23b1b39a44180d2c0fb02f44.
* Paul Erdős, Edward T. Ordman, Yechezkel Zalcstein, *Clique partitions of chordal graphs*, Combinatorics, Probability and Computing 2 (1993) 409–415. [doi:10.1017/S0963548300000808](https://doi.org/10.1017/S0963548300000808)

</details>

## Colorability and realizability defects in resource-dominated packing relaxations

Palomar: [PALOMAR-2026-11-01-000020](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-01-000020&version=1) (version 1) · code: [jtraverso/erdos81-colorability-realizability-defects @ 0c2f7df](https://github.com/jtraverso/erdos81-colorability-realizability-defects/tree/0c2f7dff52e5c578f39191c4905dd12248e7bb9a) · [archived copy](https://github.com/PalomarArchive/jtraverso--erdos81-colorability-realizability-defects--59ae4ccb591d/tree/palomar/PALOMAR-2026-11-01-000020-v1/0c2f7dff52e5c578f39191c4905dd12248e7bb9a)

**What is proved.** A Lean 4 / Mathlib formalization of the main results of the author's preprint "Colorability and Realizability Defects in Resource-Dominated Packing Relaxations" (Erdős #81 series, Paper V). For a conflict system (finite objects with a symmetric irreflexive conflict relation) and a multiset X of objects, the loss between fractional and integral packings is bounded by the colourability defect D_q of the conflict graph H[X] of the copies (Lemma 3.1, Corollary 3.2, Theorems 3.3, 3.4, 3.4w), and, more generally, by the cost of a realizability certificate whose classes are realized in a fixed target system (Theorems 4.2 and 4.4). Applications: host completion through list edge colouring of bipartite multigraphs (Theorem 5.2: Galvin and Borodin–Kostochka–Woodall; Corollary 5.3; Example 5.5, a quadratic separation on K_{r,r}), the vertex-copy inequalities ν₃*(G_{v→u}) + ν₃*(G_{u→v}) ≤ 2ν₃*(G), ν₃(G_{v→u}) + ν₃(G_{u→v}) ≤ 2ν₃(G) + oct(H[T₂]) and ≤ 3ν₃(G) for triangle packings (Theorems 6.1, 6.2, Corollary 6.2a) and mixed triangle/K₄ copy inequalities (Theorem 7.3). Eighteen statements in all.

**Sources.**

* Juan Pablo Traverso Gianini, *Colorability and Realizability Defects in Resource-Dominated Packing Relaxations*, Erdős #81 series, Paper V, preprint 1.0 (18 October 2026): Lemma 3.1, Corollary 3.2, Theorems 3.3, 3.4, 3.4w, 4.2, 4.4, 5.2, Corollary 5.3, Example 5.5, Theorems 6.1, 6.2, Corollary 6.2a and Theorem 7.3. In the series collection on Zenodo (series concept DOI 10.5281/zenodo.21273143) and in github.com/jtraverso/erdos-81-chordal-clique-partitions (preprints/PAPER_V/01_manuscript/PAPER_V_preprint_v1.0_en.pdf). [doi:10.5281/zenodo.23479507](https://doi.org/10.5281/zenodo.23479507) · [free full text](https://doi.org/10.5281/zenodo.23479507) (Zenodo)

<details><summary>Background references</summary>

* Fred Galvin, *The list chromatic index of a bipartite multigraph*, J. Combin. Theory Ser. B 63 (1995) 153–158. [doi:10.1006/jctb.1995.1011](https://doi.org/10.1006/jctb.1995.1011) · [free full text](https://doi.org/10.1006/jctb.1995.1011)
* O. V. Borodin, A. V. Kostochka, D. R. Woodall, *List edge and list total colourings of multigraphs*, J. Combin. Theory Ser. B 71 (1997) 184–204. [doi:10.1006/jctb.1997.1780](https://doi.org/10.1006/jctb.1997.1780) · [free full text](https://doi.org/10.1006/jctb.1997.1780)

</details>

## Optimal clique partitions under local perturbations

Palomar: [PALOMAR-2026-11-01-000006](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-01-000006&version=1) (version 1) · code: [jtraverso/erdos81-optimal-clique-partitions @ 719e39b](https://github.com/jtraverso/erdos81-optimal-clique-partitions/tree/719e39baf9d0e356a13f6bfe36b60b4ad5e910d6) · [archived copy](https://github.com/PalomarArchive/jtraverso--erdos81-optimal-clique-partitions--2ba058ab4ee3/tree/palomar/PALOMAR-2026-11-01-000006-v1/719e39baf9d0e356a13f6bfe36b60b4ad5e910d6)

**What is proved.** A Lean 4 / Mathlib formalization of the main results of the author's preprint "Optimal Clique Partitions under Local Perturbations" (Erdős #81 series, Paper VI). For a graph G on n vertices with a core P of size p = ⌊(n+1)/3⌋, h = Δ(G △ (K_P ∨ I_O)) and u, s, m the numbers of core, crossing and exterior edges: if p ≥ 18h + 1 then cp(G) = cp_{≤4}(G) = s − u − 2m = M(n) + C − A − 2m with M(n) = ⌊n(n+1)/6⌋ (Theorem A), and cp_{≤3}(G) − cp(G) = m (Theorem B); if p ≥ 63h, every assignment of the orders 4 or 5 to the exterior edges is realized by an optimal partition (Theorem C); for p ≥ 16 each assignment has at least p^{⌊p²/64⌋} optimal partitions and 2^m p^{⌊p²/64⌋} ≤ N(G) ≤ (n+1)^{5e(G)} (Theorem E). Also: the formula for other core sizes in an explicit window (Proposition 2.1), the intrinsic maximum over all cores (§8.1), the exact optimum with one exceptional vertex, cp = cp_{≤4} = cp*_= = s − u − 2m + D(a,b), ν₃ = ν₃* = u + min(a,b) and the restriction gap (Theorem D), and the complete-join variant cp(G) = M(n) − 2m (Theorem A.1). Twelve statements in all. The constants 18, 63, 16 and 24 are those of the paper; their optimality is not claimed.

**Sources.**

* Juan Pablo Traverso Gianini, *Optimal Clique Partitions under Local Perturbations*, Erdős #81 series, Paper VI, preprint 1.0: Theorems A, B, C, D, E and A.1, Proposition 2.1 and the intrinsic formula of §8.1. In the series collection on Zenodo (series concept DOI 10.5281/zenodo.21273143) and in github.com/jtraverso/erdos-81-chordal-clique-partitions (preprints/PAPER_VI/01_manuscript/PAPER_VI_preprint_v1.0_en.pdf). [doi:10.5281/zenodo.23479507](https://doi.org/10.5281/zenodo.23479507) · [free full text](https://doi.org/10.5281/zenodo.23479507) (Zenodo)

<details><summary>Background references</summary>

* Paul Erdős, Ralph J. Faudree, Edward T. Ordman, *Clique partitions and clique coverings*, Discrete Mathematics 72 (1988) 93–101. [doi:10.1016/0012-365X(88)90197-5](https://doi.org/10.1016/0012-365X(88)90197-5) · [free full text](https://doi.org/10.1016/0012-365x(88)90197-5)

</details>

## Two application notes of the Erdős #81 series: realizability transfer and exact chordal stability

Palomar: [PALOMAR-2026-11-01-000022](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-01-000022&version=1) (version 1) · code: [jtraverso/erdos81-series-notes @ 01be11e](https://github.com/jtraverso/erdos81-series-notes/tree/01be11e33fc4f416d5ef5df4d71aec936bc48023) · [archived copy](https://github.com/PalomarArchive/jtraverso--erdos81-series-notes--4dbca61df10f/tree/palomar/PALOMAR-2026-11-01-000022-v1/01be11e33fc4f416d5ef5df4d71aec936bc48023)

**What is proved.** A Lean 4 / Mathlib formalization of the two research notes of the author's Erdős #81 series, in one package. Note I, "From realizability certificates to the Erdős 81 bound": a realizability certificate of Paper V for an auxiliary conflict system whose target is the physical system of copies of K₃ and K₄ in G (conflict when they share an edge, gain C(|K|,2) − 1), with q ≥ 1 classes and budget q·e(G) + cost ≤ q·T + w(X), gives a clique partition of G into pieces of order at most four with at most T pieces (note_I_partition_of_certificate; no chordality); a physical packing with e(G) − g(P) ≤ T does the same (note_I_partition_of_paid_packing); with a certified fractional optimum w, the far branch (e(G) − w < n²/6 − ηn², every η > 0, large n, no chordality) and the near branch (chordal, n ≥ 4·10¹², η = 10⁻¹⁶) give partitions with at most M(n) = ⌊n(n+1)/6⌋ pieces (note_I_far_certificate, note_I_near_certificate); assembled through the transfer, every large chordal graph has such a partition (note_I_erdos81_eventual) and every chordal graph one with at most M(n) + b pieces for an absolute b (note_I_erdos81_all_orders). Note II, "Exact stability for nearly extremal chordal clique partitions": for n large, every chordal graph on n vertices with cp(G) ≤ M(n) and 2000 (M(n) − cp(G)) ≤ n has the root P = {v : n < 2 deg v}, which is a clique, with cp(G) = B(n,|P|) − A − 2m = cp_{≤4}(G), M − cp = (M − B) + A + 2m, edit distance to K_P ∨ I_O equal to A + m and at most M − cp, and (6|P| − 2n − 1)² ≤ 24(M − cp) + 25 (note_II_eventual_root_stability). Seven statements; the thresholds N and the constant b are existential.

**Sources.**

* Juan Pablo Traverso Gianini, *From realizability certificates to the Erdős 81 bound*, Erdős #81 series, research note I, version 1.0 (18 October 2026); formal companion v0.4 (the six public interfaces of §3). In github.com/jtraverso/erdos-81-chordal-clique-partitions (series_notes/NOTE_I_ERDOS81_TRANSFER). [doi:10.5281/zenodo.23458871](https://doi.org/10.5281/zenodo.23458871) · [free full text](https://doi.org/10.5281/zenodo.23458871) (Zenodo)
* Juan Pablo Traverso Gianini, *Exact stability for nearly extremal chordal clique partitions*, Erdős #81 series, research note II, version 1.0 (18 October 2026); formal companion v0.3 (public endpoint eventual_root_stability). In github.com/jtraverso/erdos-81-chordal-clique-partitions (series_notes/NOTE_II_CHORDAL_STABILITY). [doi:10.5281/zenodo.23458871](https://doi.org/10.5281/zenodo.23458871) · [free full text](https://doi.org/10.5281/zenodo.23458871) (Zenodo)

## The Nash–Williams triangle-decomposition theorem

Palomar: [PALOMAR-2026-10-21-000009](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-21-000009&version=1) (version 1) · code: [jtraverso/nash-williams-lean @ 2603197](https://github.com/jtraverso/nash-williams-lean/tree/2603197abdbf0a600ec663f6f046f70fbd209d4a) · [archived copy](https://github.com/PalomarArchive/jtraverso--nash-williams-lean--252fc7828395/tree/palomar/PALOMAR-2026-10-21-000009-v1/2603197abdbf0a600ec663f6f046f70fbd209d4a)

**What is proved.** A Lean 4 / Mathlib formalization of the Nash–Williams theorem for large graphs proved by Delcourt and Postle: there is N such that every finite simple graph on n ≥ N vertices that is triangle-divisible (3 divides the number of edges and every degree is even) and has minimum degree at least 3n/4 has a triangle decomposition; together with Delcourt–Postle's fractional threshold (every graph with 3n ≤ 4δ has a fractional triangle decomposition) and their fractional stability theorem (with an additional order threshold). The proof follows their extremal/non-extremal case division but does not assume their Theorem 13.16, whose proof is assigned to an unpublished manuscript: the extremal residuals are decomposed with typed absorption results developed in the same project, and the non-extremal case with a protected covering-round argument. The development has 1,070 modules.

**Sources.**

* Juan Pablo Traverso Gianini, *Triangle decompositions I: Formalizing the Nash–Williams theorem in Lean*, Preprint 1.0 (2026). [doi:10.5281/zenodo.23428173](https://doi.org/10.5281/zenodo.23428173) · [free full text](https://doi.org/10.5281/zenodo.23428173) (Zenodo)
* Juan Pablo Traverso Gianini, *Triangle decompositions II: Robust absorption for typed triangles*, Preprint 1.0 (2026). [doi:10.5281/zenodo.23502224](https://doi.org/10.5281/zenodo.23502224) · [free full text](https://doi.org/10.5281/zenodo.23502224) (Zenodo)
* Michelle Delcourt, Luke Postle, *A Proof of Nash-Williams' Conjecture*, arXiv:2606.11178 (2026), Theorems 1.4, 1.6 and 1.8. [doi:10.48550/arXiv.2606.11178](https://doi.org/10.48550/arXiv.2606.11178) · [free full text](https://arxiv.org/pdf/2606.11178) (arXiv)

<details><summary>Background references</summary>

* C. St. J. A. Nash-Williams, *An unsolved problem concerning decomposition of graphs into triangles*, Combinatorial Theory and its Applications III, North-Holland (1970), 1179–1183.

</details>

## Robust absorption for typed triangles (Triangle decompositions II)

Palomar: [PALOMAR-2026-10-23-000013](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-23-000013&version=1) (version 1) · code: [jtraverso/typed-triangle-absorption @ 673c6d4](https://github.com/jtraverso/typed-triangle-absorption/tree/673c6d4118b5679783bafa7606fd2c611161a254) · [archived copy](https://github.com/PalomarArchive/jtraverso--typed-triangle-absorption--055c1b37404f/tree/palomar/PALOMAR-2026-10-23-000013-v1/673c6d4118b5679783bafa7606fd2c611161a254)

**What is proved.** Typed triangle decomposition results from Paper II: a typical-host theorem under three-step links for four-label families; its nearly complete and balanced deductions with explicit type-weight hypotheses; a semidense two-label mixed-triangle theorem; a computer-assisted typical-host theorem for every admissible four-label family; and a terminal absorber obtained from a bounded signed certificate and explicit physical hinge supply. Divisibility includes global edge counts and local degree profiles. The typical-host hypotheses are retained; the result is not asserted for arbitrary divisible hosts. The repository contains the substantive proof development, including the finite family census and conserved-family constructions, with a small independent Mathlib-only Challenge.

**Sources.**

* Juan Pablo Traverso Gianini, *Triangle decompositions II: Robust absorption for typed triangles*, Preprint 1.0, 20 October 2026; Theorems A–D, balanced consequence of B and Lemma SC. [doi:10.5281/zenodo.23502224](https://doi.org/10.5281/zenodo.23502224) · [free full text](https://doi.org/10.5281/zenodo.23502224) (Zenodo)

<details><summary>Background references</summary>

* Peter Keevash, *The existence of designs II*, arXiv:1802.05900, Theorem 3.1. [doi:10.48550/arXiv.1802.05900](https://doi.org/10.48550/arXiv.1802.05900) · [free full text](https://arxiv.org/pdf/1802.05900) (arXiv)
* Michelle Delcourt, Luke Postle, *Refined Absorption: A New Proof of the Existence Conjecture*, arXiv:2402.17855. [doi:10.48550/arXiv.2402.17855](https://doi.org/10.48550/arXiv.2402.17855) · [free full text](https://arxiv.org/pdf/2402.17855) (arXiv)
* Michelle Delcourt, Luke Postle, *A Proof of Nash-Williams' Conjecture*, arXiv:2606.11178, partitioned residual applications. [doi:10.48550/arXiv.2606.11178](https://doi.org/10.48550/arXiv.2606.11178) · [free full text](https://arxiv.org/pdf/2606.11178) (arXiv)
* Ben Barber, Daniela Kühn, Allan Lo, Deryk Osthus, Amelia Taylor, *Clique decompositions of multipartite graphs and completion of Latin squares*, Journal of Combinatorial Theory, Series A 151 (2017). [doi:10.1016/j.jcta.2017.04.005](https://doi.org/10.1016/j.jcta.2017.04.005) · [free full text](https://www.sciencedirect.com/science/article/pii/S0097316517300432/pdf)

</details>

## Sharp bounds for typed triangle absorbers of doubled ears

Palomar: [PALOMAR-2026-11-26-000044](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-26-000044&version=1) (version 1) · code: [jtraverso/typed-triangle-absorption @ ecd2d48](https://github.com/jtraverso/typed-triangle-absorption/tree/ecd2d488ba136aec24691eeb71c2b4d3f21c7a95) · [archived copy](https://github.com/PalomarArchive/jtraverso--typed-triangle-absorption--055c1b37404f/tree/palomar/PALOMAR-2026-11-26-000044-v1/ecd2d488ba136aec24691eeb71c2b4d3f21c7a95)

**What is proved.** Sharp lower bounds and equality cases for mixed-triangle absorbers of doubled ears, with exact finite optima for two labelled paths and a subdivided claw.

**Sources.**

* Juan Pablo Traverso Gianini, *Sharp bounds for typed triangle absorbers of doubled ears*, Preprint 1.0, sections 2 to 4 and Appendix A.

## Triangle decompositions III: physical typed absorption and prescribed statistics

Palomar: [PALOMAR-2026-11-03-000012](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-03-000012&version=1) (version 1) · code: [jtraverso/physical-typed-absorption @ 9d36e80](https://github.com/jtraverso/physical-typed-absorption/tree/9d36e80d75d81d9eabbfacd370dc4394b54e3d52) · [archived copy](https://github.com/PalomarArchive/jtraverso--physical-typed-absorption--5ba06d9516d5/tree/palomar/PALOMAR-2026-11-03-000012-v1/9d36e80d75d81d9eabbfacd370dc4394b54e3d52)

**What is proved.** The Lean source supplement of Paper III of the Nash-Williams series (preprint 1.0), packaged with a Mathlib-only Challenge. Theorem T: for fixed labels I, allowed label multisets F and constants alpha > 0, C >= 1, h >= 6, every labelled graph of order at least n0 that has an exact diffuse fractional triangle seed of constant C (H1), whose edge indicator lies in the integer lattice spanned by its allowed triangles (H2), with at least alpha n common neighbours labelled k for every pair of distinct vertices and every label k completing an allowed type (H3), and at least alpha n^(i-4) physical hinges of some order 6 <= i <= h for every pair of allowed triangles on a common edge (H4), has an allowed triangle decomposition. Theorem T+: for every eta > 0 and q the decomposition can moreover be chosen so that every family of at most n^q triangle tests bounded by 1, and the Pasch count, are within eta n^2 of their values under the seed. Applications: Latin squares following a bounded stochastic profile with prescribed statistics and Pasch count (Theorem 8.1), the uniform and signed rank-one profiles with their intercalate counts (Corollaries 8.2 and 8.3), two Latin squares each of which separately approximates, up to eps m^2, the same prescribed statistics and the same eight coarse-block targets (their own values need not coincide), with intercalate counts near different targets (Theorem 8.4, m divisible by four), and the balanced complete five-partite graph with parts of size 3|A| and rainbow triangles (Corollary 8.5). Seven statements. All thresholds are existential; the explicit tower bound of Section 7 is not compared.

**Sources.**

* Juan Pablo Traverso Gianini, *Triangle decompositions III: Physical typed absorption and prescribed statistics*, Preprint 1.0, 1 November 2026; Theorems T, T+, 8.1, 8.4 and Corollaries 8.2, 8.3, 8.5. [doi:10.5281/zenodo.23867836](https://doi.org/10.5281/zenodo.23867836) · [free full text](https://doi.org/10.5281/zenodo.23867836) (Zenodo)

<details><summary>Background references</summary>

* Michelle Delcourt, Luke Postle, *A Proof of Nash-Williams' Conjecture*, arXiv:2606.11178v1, Section 13.2: Definition 13.14 and Theorem 13.16. [doi:10.48550/arXiv.2606.11178](https://doi.org/10.48550/arXiv.2606.11178) · [free full text](https://arxiv.org/pdf/2606.11178) (arXiv)
* Juan Pablo Traverso Gianini, *Triangle decompositions II: Robust absorption for typed triangles*, Preprint 1.0, 20 October 2026. [doi:10.5281/zenodo.23502224](https://doi.org/10.5281/zenodo.23502224) · [free full text](https://doi.org/10.5281/zenodo.23502224) (Zenodo)
* Stefan Ehard, Stefan Glock, Felix Joos, *Pseudorandom hypergraph matchings*, Combinatorics, Probability and Computing 29 (2020), Theorem 1.2. [doi:10.1017/S0963548320000280](https://doi.org/10.1017/S0963548320000280) · [free full text](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/AE0DE17C95900E7DD3F221E2C17FE203/S0963548320000280a.pdf/div-class-title-pseudorandom-hypergraph-matchings-div.pdf)

</details>

## Formalizing Delcourt–Postle’s refined absorption in Lean

Palomar: [PALOMAR-2026-10-29-000005](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-29-000005&version=1) (version 1) · code: [jtraverso/refined-absorption-lean @ 5bfe5c7](https://github.com/jtraverso/refined-absorption-lean/tree/5bfe5c7346a7b245581152dccebe363e22f072b6) · [archived copy](https://github.com/PalomarArchive/jtraverso--refined-absorption-lean--6accc6d51192/tree/palomar/PALOMAR-2026-10-29-000005-v1/5bfe5c7346a7b245581152dccebe363e22f072b6)

**What is proved.** One assembled Lean formalization of principal refined absorption results and their consequences. The selected results include refined omni-absorbers and refiners, labelled reserve matchings, dense compatible decompositions, an additive compatible-absorber interface retaining independence of the entire old ambient vertex set, and existence of simple designs for every fixed q > r ≥ 2 and index λ ≥ 1 at all sufficiently large admissible orders. The literal global embedding conclusion of the survey is refuted separately from a proved piecewise replacement. The research-note endpoints give completion avoiding an arbitrary forbidden partial Steiner system, sparse prescribed and finite embedded exact intersections, an initial polynomial intersection interval, and polynomial excess in partial parallel classes and Nash–Williams schedule rounds. Both external inputs are supplied by pinned proved theorems. The single comparison selects eighteen declarations from the existing aggregate proof root.

**Sources.**

* Juan Pablo Traverso Gianini, *Formalizing Delcourt–Postle’s refined absorption in Lean*, Research note, version 1.0.1 (2026); editorial update, unchanged proof sources. [doi:10.5281/zenodo.23715622](https://doi.org/10.5281/zenodo.23715622) · [free full text](https://doi.org/10.5281/zenodo.23715622) (Zenodo)
* Michelle Delcourt, Luke Postle, *Refined Absorption: A New Proof of the Existence Conjecture*, arXiv:2402.17855v1 (2024). [doi:10.48550/arXiv.2402.17855](https://doi.org/10.48550/arXiv.2402.17855) · [free full text](https://arxiv.org/pdf/2402.17855) (arXiv)
* Luke Postle, *Refined Absorption: A New Proof of the Existence Conjecture and Its Applications to Extremal and Probabilistic Design Theory*, ICM 2026, Volume 6, pp. 212–231; statement baseline arXiv:2510.19978v1. [doi:10.1137/25M1805977](https://doi.org/10.1137/25M1805977) · [free full text](https://arxiv.org/pdf/2510.19978) (arXiv)
* Stefan Ehard, Stefan Glock, Felix Joos, *Pseudorandom hypergraph matchings*. [doi:10.1017/S0963548320000280](https://doi.org/10.1017/S0963548320000280) · [free full text](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/AE0DE17C95900E7DD3F221E2C17FE203/S0963548320000280a.pdf/div-class-title-pseudorandom-hypergraph-matchings-div.pdf)
* Michelle Delcourt, Luke Postle, *A Proof of Nash-Williams' Conjecture*. [doi:10.48550/arXiv.2606.11178](https://doi.org/10.48550/arXiv.2606.11178) · [free full text](https://arxiv.org/pdf/2606.11178)

<details><summary>Background references</summary>

* Nicholas Pippenger, Joel Spencer, *Asymptotic behavior of the chromatic index for hypergraphs*. [doi:10.1016/0097-3165(89)90074-5](https://doi.org/10.1016/0097-3165(89)90074-5) · [free full text](https://doi.org/10.1016/0097-3165(89)90074-5)
* Juan Pablo Traverso Gianini, *Triangle decompositions I: Formalizing the Nash–Williams theorem in Lean*. [doi:10.5281/zenodo.23428173](https://doi.org/10.5281/zenodo.23428173) · [free full text](https://doi.org/10.5281/zenodo.23428173) (Zenodo)
* Juan Pablo Traverso Gianini, *Triangle decompositions II: Robust absorption for typed triangles*. [doi:10.5281/zenodo.23502224](https://doi.org/10.5281/zenodo.23502224) · [free full text](https://doi.org/10.5281/zenodo.23502224) (Zenodo)
* C. C. Lindner, A. Rosa, *Steiner triple systems having a prescribed number of triples in common*. [doi:10.4153/CJM-1975-122-4](https://doi.org/10.4153/CJM-1975-122-4) · [free full text](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/5B533F54045455CC7CE648B8E0B664F4/S0008414X00016473a.pdf/div-class-title-steiner-triple-systems-having-a-prescribed-number-of-triples-in-common-div.pdf)
* C. C. Lindner, A. Rosa, *Steiner triple systems having a prescribed number of triples in common (corrigendum)*, Canadian Journal of Mathematics 30 (1978), p. 896. [doi:10.4153/CJM-1978-077-9](https://doi.org/10.4153/CJM-1978-077-9) · [free full text](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/00B5A6BBCBA1BCAA72FAE07054AE5E15/S0008414X00028030a.pdf/div-class-title-steiner-triple-systems-having-a-prescribed-number-of-triples-in-common-corrigendum-div.pdf)
* Michelle Delcourt, Cicely (Cece) Henderson, Thomas Lesgourgues, Luke Postle, *Erdős meets Nash-Williams*, arXiv:2507.23624v1, Appendix B. [doi:10.48550/arXiv.2507.23624](https://doi.org/10.48550/arXiv.2507.23624) · [free full text](https://arxiv.org/pdf/2507.23624) (arXiv)

</details>

## The Colbourn–Dinitz–Rosa conjecture and the exact block-type spectrum

Palomar: [PALOMAR-2026-11-07-000002](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-07-000002&version=1) (version 1) · code: [jtraverso/cdr-palomar-kernel @ 5d1e6fe](https://github.com/jtraverso/cdr-palomar-kernel/tree/5d1e6fe301e5fc01c92f6145aa34fddfe9c2bd10) · [archived copy](https://github.com/PalomarArchive/jtraverso--cdr-palomar-kernel--853fb49173b4/tree/palomar/PALOMAR-2026-11-07-000002-v1/5d1e6fe301e5fc01c92f6145aa34fddfe9c2bd10)

**What is proved.** A Lean 4 formalization of two results on strictly 3-bicolored Steiner triple systems. For every positive triple of class sizes a,b,c, existence is equivalent to n=a+b+c being 1 or 3 modulo 6, the identity a²+b²+c²-ab-ac-bc=n, and the exclusion of two classes of size 2. For every sufficiently large admissible profile, the number of AAC blocks is characterized exactly by two explicit arithmetic tests. The first result settles the class-size conjecture posed by Colbourn, Dinitz and Rosa in 1999; the second applies the typed absorption theorems of Triangle decompositions III. Both statements are compared in one shared development.

**Sources.**

* Juan Pablo Traverso Gianini, *The CDR class-size characterization and exact block-type spectrum*.
* Juan Pablo Traverso Gianini, *A proof of the Colbourn–Dinitz–Rosa conjecture*, https://doi.org/10.5281/zenodo.23987256. [doi:10.5281/zenodo.23987256](https://doi.org/10.5281/zenodo.23987256) · [free full text](https://doi.org/10.5281/zenodo.23987256) (Zenodo)
* Juan Pablo Traverso Gianini, *The exact block-type spectrum in the Colbourn–Dinitz–Rosa problem*, https://doi.org/10.5281/zenodo.23987251. [doi:10.5281/zenodo.23987251](https://doi.org/10.5281/zenodo.23987251) · [free full text](https://doi.org/10.5281/zenodo.23987251) (Zenodo)
* Juan Pablo Traverso Gianini, *Triangle decompositions III: Physical typed absorption and prescribed statistics*. [doi:10.5281/zenodo.23867836](https://doi.org/10.5281/zenodo.23867836) · [free full text](https://doi.org/10.5281/zenodo.23867836) (Zenodo)
* Charles J. Colbourn, Jeffrey H. Dinitz, Alexander Rosa, *Bicoloring Steiner triple systems*. [doi:10.37236/1457](https://doi.org/10.37236/1457) · [free full text](https://www.combinatorics.org/ojs/index.php/eljc/article/download/v6i1r25/pdf)

## Prescribed block types and abundance in bicolored Steiner triple systems

Palomar: [PALOMAR-2026-11-16-000019](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-16-000019&version=1) (version 1) · code: [jtraverso/cdr-palomar-kernel @ dd0a659](https://github.com/jtraverso/cdr-palomar-kernel/tree/dd0a6595d5c45372ffadd19a35e3775e9b930f55) · [archived copy](https://github.com/PalomarArchive/jtraverso--cdr-palomar-kernel--853fb49173b4/tree/palomar/PALOMAR-2026-11-16-000019-v1/dd0a6595d5c45372ffadd19a35e3775e9b930f55)

**What is proved.** Four Lean results for bicolored Steiner triple systems. For each fixed number k >= 3 of color classes, sufficiently large compatible labelled profiles with positive class and type margins admit exact prescribed block-type counts while completing any sufficiently sparse allowed packing. Uniformly over such prescribed matrices, the logarithm of the number of realizations has optimal leading coefficient 1/6 in n squared times log n. For any fixed K, the same exact type matrix has K realizations with distinct Pasch counts. For every fixed k >= 4, all sufficiently large admissible orders admit a k-bicoloring. The final threshold is ineffective.

**Sources.**

* Juan Pablo Traverso Gianini, *Prescribed block types and abundance in bicolored Steiner triple systems*, https://doi.org/10.5281/zenodo.24201563. [doi:10.5281/zenodo.24201563](https://doi.org/10.5281/zenodo.24201563) · [free full text](https://doi.org/10.5281/zenodo.24201563) (Zenodo)

<details><summary>Background references</summary>

* Charles J. Colbourn, Jeffrey H. Dinitz, Alexander Rosa, *Bicoloring Steiner triple systems*. [doi:10.37236/1457](https://doi.org/10.37236/1457) · [free full text](https://www.combinatorics.org/ojs/index.php/eljc/article/download/v6i1r25/pdf)
* Juan Pablo Traverso Gianini, *Triangle decompositions III: Physical typed absorption and prescribed statistics*. [doi:10.5281/zenodo.23867836](https://doi.org/10.5281/zenodo.23867836) · [free full text](https://doi.org/10.5281/zenodo.23867836) (Zenodo)
* Juan Pablo Traverso Gianini, *The exact block-type spectrum in the Colbourn-Dinitz-Rosa problem*. [doi:10.5281/zenodo.23987251](https://doi.org/10.5281/zenodo.23987251) · [free full text](https://doi.org/10.5281/zenodo.23987251) (Zenodo)
* David Gale, *A theorem on flows in networks*, Pacific Journal of Mathematics 7 (1957), 1073-1082.
* William Duke, *Hyperbolic distribution problems and half-integral weight Maass forms*. [doi:10.1007/BF01393993](https://doi.org/10.1007/BF01393993)
* Richard M. Wilson, *Nonisomorphic Steiner triple systems*. [doi:10.1007/BF01215371](https://doi.org/10.1007/BF01215371)
* Nathan Linial, Zur Luria, *An upper bound on the number of Steiner triple systems*. [doi:10.1002/rsa.20487](https://doi.org/10.1002/rsa.20487)

</details>

## Nearly Quadratic Additive Gaps for Edge-Clique Partitions of Split Graphs

Palomar: [PALOMAR-2026-11-22-000012](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-22-000012&version=1) (version 1) · code: [jtraverso/split-clique-partition-gap @ ccb5444](https://github.com/jtraverso/split-clique-partition-gap/tree/ccb5444b2ecdff9de1d6221133633a25a224953d) · [archived copy](https://github.com/PalomarArchive/jtraverso--split-clique-partition-gap--6582873a5c40/tree/ccb5444b2ecdff9de1d6221133633a25a224953d)

**What is proved.** For all sufficiently large n there is an n-vertex split graph that stays connected after removing any set of fewer than ceiling(n/5) vertices. Its exact edge-clique partition number exceeds the fractional optimum by at least a positive constant times n^2 (log n)^(-5/2) times exp(-2 sqrt(log(24/7) log n)). The same lower bound holds with the fractional optimum restricted to cliques of order at most four. The construction combines a local triangle-packing obstruction, a signed weight estimate on affine blocks, and host assignments in a split graph.

**Sources.**

* Juan Pablo Traverso Gianini, *Nearly Quadratic Additive Gaps for Edge-Clique Partitions of Split Graphs*, https://github.com/jtraverso/split-clique-partition-gap/tree/45a332df5197146f0fb576fb5fdef77e4303a785/preprints/SPLITGAP.

## Stability of the Clique Partition Gap in Split Graphs

Palomar: [PALOMAR-2026-11-23-000028](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-23-000028&version=1) (version 1) · code: [jtraverso/split-clique-partition-gap-ii @ cf86a53](https://github.com/jtraverso/split-clique-partition-gap-ii/tree/cf86a53a6aa6e6db6b5e55c36381edbeb80ec200) · [archived copy](https://github.com/PalomarArchive/jtraverso--split-clique-partition-gap-ii--7ea79274f46e/tree/cf86a53a6aa6e6db6b5e55c36381edbeb80ec200)

**What is proved.** In a finite split graph whose host neighborhoods are independent in the residual core graph, a proper assignment missing L required pairs realizes the residual integral-fractional packing gap to within 2L. Deleting q crossing edges from a complete assignment changes the gap by at most 2q. For a split presentation with core size c and at least 2c hosts, the gap is at most twice the sum of endpoint omissions in excess of floor(c/2).

**Sources.**

* Juan Pablo Traverso Gianini, *Stability of the Clique Partition Gap in Split Graphs*, Split Gap II, preprint 1.0, Theorem 1, Corollary 5 and Corollary 8 (equation 10). [doi:10.5281/zenodo.24452724](https://doi.org/10.5281/zenodo.24452724) · [free full text](https://doi.org/10.5281/zenodo.24452724) (Zenodo)

<details><summary>Background references</summary>

* Juan Pablo Traverso Gianini, *Nearly Quadratic Additive Gaps for Edge-Clique Partitions of Split Graphs*, Split Gap I, Lemma 2.1. [doi:10.5281/zenodo.24408988](https://doi.org/10.5281/zenodo.24408988) · [free full text](https://doi.org/10.5281/zenodo.24408988) (Zenodo)

</details>

## Physical host recovery and gap preservation after random crossing-edge deletions

Palomar: [PALOMAR-2026-11-26-000005](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-26-000005&version=1) (version 1) · code: [jtraverso/split-clique-partition-gap @ 211344a](https://github.com/jtraverso/split-clique-partition-gap/tree/211344a482c4f94fc8b3101cf039f10827180b96/formalization/SplitGapIII) · [archived copy](https://github.com/PalomarArchive/jtraverso--split-clique-partition-gap--6582873a5c40/tree/palomar/PALOMAR-2026-11-26-000005-v1/211344a482c4f94fc8b3101cf039f10827180b96)

**What is proved.** At every sufficiently large order n, we construct a split graph with an integral–fractional clique-partition gap of order at least (pn)^(3/2). If p^2 n exceeds an explicit constant times log n, independent survival of crossing edges with probability p leaves, with probability at least 1 - 2 n^(-8), both a complete physical reassignment and the same gap. The accompanying bipartite lemma explicitly chooses each host from its own surviving list.

**Sources.**

* Juan Pablo Traverso Gianini, *Recovering Host-Triangle Decompositions after Random Deletions in Split Graphs*, Split Gap III, preprint 1.0, Sections 3–4 and 7 (bipartite recovery and fixed-probability background).

<details><summary>Background references</summary>

* Juan Pablo Traverso Gianini, *Stability of the Clique Partition Gap in Split Graphs*, Split Gap II, Theorem 1 (exact transfer when all requests are assigned). [doi:10.5281/zenodo.24452724](https://doi.org/10.5281/zenodo.24452724) · [free full text](https://doi.org/10.5281/zenodo.24452724) (Zenodo)

</details>

## Entropy and large deviations for Latin squares

Palomar: [PALOMAR-2026-11-17-000016](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-17-000016&version=1) (version 1) · code: [jtraverso/latinon-entropy-ldp-lean @ ec7025d](https://github.com/jtraverso/latinon-entropy-ldp-lean/tree/ec7025d0ecc2292292f3928183e9f03db420f379) · [archived copy](https://github.com/PalomarArchive/jtraverso--latinon-entropy-ldp-lean--62688703585a/tree/palomar/PALOMAR-2026-11-17-000016-v1/ec7025d0ecc2292292f3928183e9f03db420f379)

**What is proved.** A large deviation principle for uniform labeled Latin squares in the full ordered Latinon cut distance, at speed n squared with extended relative entropy as a good rate function. The space retains both row and column orders. For every finite family of strict order patterns and every finite-rate target, the development gives bilateral local logarithmic counts with binomial finite normalization and second-order constant -2. Neighborhood radii may depend on the target and are chosen before the order threshold. Empty compatible fibers have eventually empty finite neighborhoods. The proof includes a uniform lower counting theorem for bounded positive tristochastic profiles and a transportation correction with exact support, bounded entries and l1 cost at most 5/2 times the total margin defect. The entropy convention is Ent = -KL.

**Sources.**

* Juan Pablo Traverso Gianini, *Entropy and large deviations for Latin squares*, https://github.com/jtraverso/latinon-entropy-ldp/releases/tag/latinon-v1.0.

<details><summary>Background references</summary>

* Frederik Garbe, Robert Hancock, Jan Hladký, Maryam Sharifzadeh, *Limits of Latin squares*. [free full text](https://arxiv.org/pdf/2010.07854) (arXiv)
* Jaikumar Radhakrishnan, *An entropy proof of Bregman's theorem*. [doi:10.1006/jcta.1996.2727](https://doi.org/10.1006/jcta.1996.2727) · [free full text](https://www.sciencedirect.com/science/article/pii/S0097316596927272/pdf)
* Nathan Linial, Zur Luria, *An upper bound on the number of high-dimensional permutations*. [free full text](https://arxiv.org/pdf/1106.0649) (arXiv)
* Leonid Gurvits, *Van der Waerden/Schrijver-Valiant like conjectures and stable (aka hyperbolic) homogeneous polynomials: one theorem for all*. [doi:10.37236/790](https://doi.org/10.37236/790) · [free full text](https://www.combinatorics.org/ojs/index.php/eljc/article/download/v15i1r66/pdf)
* Richard Kenyon, Daniel Král', Charles Radin, Peter Winkler, *Permutations with fixed pattern densities*. [free full text](https://arxiv.org/pdf/1506.02340) (arXiv)

</details>

## The kernel and measure representations of Latinons agree

Palomar: [PALOMAR-2026-11-18-000001](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-18-000001&version=1) (version 1) · code: [jtraverso/latinon-ghhs-bridge-lean @ 7ebcc4b](https://github.com/jtraverso/latinon-ghhs-bridge-lean/tree/7ebcc4b46c78fc900e8d6a9f0881dbb918940fdb) · [archived copy](https://github.com/PalomarArchive/jtraverso--latinon-ghhs-bridge-lean--4d27af40ceb0/tree/palomar/PALOMAR-2026-11-18-000001-v1/7ebcc4b46c78fc900e8d6a9f0881dbb918940fdb)

**What is proved.** On the ground space [0,1], the Latinons of Garbe, Hancock, Hladky and Sharifzadeh, described by Markov kernels with a measure-preserving order map, and the Latinons of the Latinon preprint, described by measures on the unit cube with uniform two-dimensional marginals, are the same objects up to null sets. The correspondence preserves the cut distance, the pattern densities and the entropy, including the value minus infinity; the entropy comparison uses the conditional chain rule for relative entropy, also proved here. Consequently Conjecture 12.4 of Garbe et al., stated with their own definitions and with entropy taken as the negative of relative entropy, follows from the counting theorem of the Latinon preprint. Both the finite case and the case of supremum minus infinity are stated.

**Sources.**

* Juan Pablo Traverso Gianini, *The kernel and measure representations of Latinons agree: a Lean formalization*, https://github.com/jtraverso/latinon-entropy-ldp/releases/tag/ghhsbridge-v1.0.
* Juan Pablo Traverso Gianini, *Entropy and large deviations for Latin squares*, https://github.com/jtraverso/latinon-entropy-ldp/releases/tag/latinon-v1.0.
* Frederik Garbe, Robert Hancock, Jan Hladký, Maryam Sharifzadeh, *Limits of Latin squares*. [free full text](https://arxiv.org/pdf/2010.07854) (arXiv)

## Counting Steiner designs with prescribed color profiles

Palomar: [PALOMAR-2026-12-10-000027](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-10-000027&version=1) (version 1) · code: [jtraverso/latinon-entropy-ldp @ 65ffc16](https://github.com/jtraverso/latinon-entropy-ldp/tree/65ffc164ca23d2b76a2755912f81ec1acfaa9559) · [archived copy](https://github.com/PalomarArchive/jtraverso--latinon-entropy-ldp--69d67ffd1d6c/tree/palomar/PALOMAR-2026-12-10-000027-v1/65ffc164ca23d2b76a2755912f81ec1acfaa9559)

**What is proved.** Labeled Steiner designs S(2,q,n) (sets of q-cliques of K_n covering every pair exactly once) with a vertex coloring into a fixed finite nonempty color set C. Hypotheses and caps, all explicit in the Lean statements: block size q >= 3; every color class has at least rho*n vertices for a fixed rho > 0; the integer type histogram m has exact pair margins (it matches the colored clique counts on every pair); every quota satisfies m(t) >= kappa*B for a fixed kappa > 0, where B = C(n,2)/C(q,2) is the number of blocks; n is admissible, that is C(q,2) divides C(n,2) and q-1 divides n-1; n is sufficiently large. Under these hypotheses (Theorem 1.1) the fiber is nonempty and log of its size equals B*(log C(n-2,q-2) - (C(q,2)-1) - K), with K the relative entropy of m/B against the clique type frequencies, up to a lower error err*n^(2-z)*log n with z = 1/((4*C(q,2)-1)*(2q-1)+2) and an upper error err*n^(2-1/(C(q,2)-1)); the constant err depends on q, rho, kappa and C but not on n or on the coloring. The standalone upper bound holds with only q >= 3, the rho*n class sizes and pair-margin consistency, for every integer quota vector m, and also covers empty fibers. Its exponent uses the same expression K, written with Lean's total Real.log and division. For nonnegative quotas K is the relative entropy of m/B against the clique type frequencies, with 0 log 0 = 0. If some quota is negative, the fiber is empty, the bound is trivial, and K is only the totalized expression, not a relative entropy. The same holds for a positive quota on a type with no cliques. Corollary 10.1: for colorings whose class frequencies converge to p with all p(c) > 0 along admissible orders, the empirical type profile of a uniform design satisfies a large-deviation principle at speed B with rate the relative entropy to the multinomial type law of p, restricted to probability profiles with the same ordered pair margins: an upper bound for closed sets and every real threshold below the infimum of the rate, a lower bound for open sets with every epsilon > 0, and compact rate sublevel sets.

**Sources.**

* Juan Pablo Traverso Gianini, *Counting Steiner designs with prescribed color profiles*, https://github.com/jtraverso/latinon-entropy-ldp/releases/tag/steiner-profiles-v1.0. [doi:10.5281/zenodo.24501236](https://doi.org/10.5281/zenodo.24501236) · [free full text](https://doi.org/10.5281/zenodo.24501236) (Zenodo)

## Integral triangle decompositions and maximum-entropy enumeration in dense simplicial complexes

Palomar: [PALOMAR-2026-11-28-000103](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-28-000103&version=1) (version 1) · code: [jtraverso/dense-triangle-decompositions @ 36942fd](https://github.com/jtraverso/dense-triangle-decompositions/tree/36942fd1f3366864f66ad5a627b218ca8dfd3139) · [archived copy](https://github.com/PalomarArchive/jtraverso--dense-triangle-decompositions--fca070b97e45/tree/palomar/PALOMAR-2026-11-28-000103-v1/36942fd1f3366864f66ad5a627b218ca8dfd3139)

**What is proved.** Joint formalization of Theorem 1.1 of Paper A and the main uniform counting theorem of Paper B. The Challenge states both results for a graph with a prescribed family of faces.

**Sources.**

* Juan Pablo Traverso Gianini, *Integral triangle decompositions in dense simplicial complexes*, Preprint 1.0, Theorem 1.1.
* Juan Pablo Traverso Gianini, *Maximum-entropy enumeration of triangle decompositions in dense simplicial complexes*, Preprint 1.0, Theorem 1.1.

## The exact Steiner triple system codegree threshold and stability of the Lee obstruction

Palomar: [PALOMAR-2026-12-04-000080](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-04-000080&version=2) (version 2) · code: [jtraverso/dense-triangle-decompositions @ eb3ab75](https://github.com/jtraverso/dense-triangle-decompositions/tree/eb3ab75f85d5b535dede72be1bf3eb6a0365723e/palomar/rigidity) · [archived copy](https://github.com/PalomarArchive/jtraverso--dense-triangle-decompositions--fca070b97e45/tree/palomar/PALOMAR-2026-12-04-000080-v2/eb3ab75f85d5b535dede72be1bf3eb6a0365723e)

**What is proved.** Lean formalization of three complete-skeleton results of Paper C, each for every sufficiently large order n with n mod 6 in {1, 3} (an unspecified threshold N, existentially quantified). (1) Exact threshold: on the complete graph K_n, every three-uniform hypergraph with minimum pair codegree at least floor(3n/4) - 1 has a Steiner triple system, and some hypergraph with minimum pair codegree at least floor(3n/4) - 2 has none. (2) Face stability: if a Steiner-triple-system-free hypergraph has at most M missing completions per pair with 200 M <= 51 n, then some system-free hypergraph of minimum codegree at least floor(3n/4) - 2 is within symmetric-difference distance C(n,2)(4M+2-n)/3 + (4M-n)C(n-1,2) (natural-number truncated subtraction and division). (3) Maximal obstructions (version 2): under the same hypotheses, if the hypergraph is moreover inclusion-maximal among system-free hypergraphs on the same vertex set, then it is exactly the full Lee support of a four-coloring c with all class sizes at most M and Lee charge two on the complete edge set: its faces are exactly the triples whose colors in F_2^2 have nonzero sum.

**Sources.**

* Juan Pablo Traverso Gianini, *The exact Steiner triple system codegree threshold and stability of the Lee obstruction*, Preprint 1.0, Theorems 1.1 and 1.2 and Corollary 1.3. [doi:10.5281/zenodo.24788612](https://doi.org/10.5281/zenodo.24788612) · [free full text](https://doi.org/10.5281/zenodo.24788612) (Zenodo)
* Hyunwoo Lee, *Towards a high-dimensional Dirac's theorem*, Proposition 1.7, four-class construction. [doi:10.1137/24M1659509](https://doi.org/10.1137/24M1659509) · [free full text](https://arxiv.org/pdf/2310.15909)

<details><summary>Background references</summary>

* Michelle Delcourt, Thomas Lesgourgues, Luke Postle, *Triangle decompositions of two-dimensional simplicial complexes*, Corollary 1.6, asymptotic codegree bound. [doi:10.48550/arXiv.2611.28360](https://doi.org/10.48550/arXiv.2611.28360) · [free full text](https://arxiv.org/pdf/2611.28360)

</details>

## Exact spanning path and cycle partitions in dense vertex-transitive graphs

Palomar: [PALOMAR-2026-12-03-000114](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-03-000114&version=1) (version 1) · code: [jtraverso/exact-spanning-partitions @ 8fc12cf](https://github.com/jtraverso/exact-spanning-partitions/tree/8fc12cf68eef164fbc8e6c527d8c42c9d50b51e5) · [archived copy](https://github.com/PalomarArchive/jtraverso--exact-spanning-partitions--0b4ee567bd11/tree/palomar/PALOMAR-2026-12-03-000114-v1/8fc12cf68eef164fbc8e6c527d8c42c9d50b51e5)

**What is proved.** In a connected vertex-transitive graph of degree at least αn, a block partition chosen before the faults and requests supports a spanning partition into paths and cycles of prescribed orders with prescribed path endpoints. Orders of at least the ceiling of Cα⁻⁶ suffice under a combined fault budget of cα³n, for absolute positive constants and 0 < α ≤ 1/2. In bipartite hosts the requests obey parity and balance conditions. The same partition supports rooted spanning subdivisions. Further declarations cover marked cycles, Hamiltonicity and obstructions.

**Sources.**

* Juan Pablo Traverso Gianini, *Exact spanning path and cycle partitions in dense vertex-transitive graphs*, Theorems 2.1 and 2.2, Proposition 2.3, Corollaries 2.4–2.8 and Observation 8.1. [doi:10.5281/zenodo.24787861](https://doi.org/10.5281/zenodo.24787861) · [free full text](https://doi.org/10.5281/zenodo.24787861) (Zenodo)

## Tuza's conjecture for split graphs with a sufficiently large clique part

Palomar: [PALOMAR-2026-12-04-000062](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-04-000062&version=1) (version 1) · code: [jtraverso/tuza-norin-sun-palomar @ 5750fc5](https://github.com/jtraverso/tuza-norin-sun-palomar/tree/5750fc5303e03bace6719508802949acb113e406/tuza) · [archived copy](https://github.com/PalomarArchive/jtraverso--tuza-norin-sun-palomar--d607e41e5384/tree/palomar/PALOMAR-2026-12-04-000062-v1/5750fc5303e03bace6719508802949acb113e406)

**What is proved.** For any split graph with a specified sufficiently large clique part, the triangle covering number is at most twice the packing number. The Lean package proves the eventual residual cut implication and the reference bound of tower height 58.

**Sources.**

* Juan Pablo Traverso Gianini, *Tuza's conjecture for split graphs with a sufficiently large clique part*, Research draft v0.4, Theorems 1 and 1a and Appendix A.

## A Robust Norin–Sun Inequality for Marked Graphs

Palomar: [PALOMAR-2026-12-06-000056](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-06-000056&version=1) (version 1) · code: [jtraverso/norin-sun-robust @ 3e5381c](https://github.com/jtraverso/norin-sun-robust/tree/3e5381cf3bedc4072417ee0bc709609f28b880e9) · [archived copy](https://github.com/PalomarArchive/jtraverso--norin-sun-robust--d14479c6ced0/tree/palomar/PALOMAR-2026-12-06-000056-v1/3e5381cf3bedc4072417ee0bc709609f28b880e9)

**What is proved.** The quantitative cut inequality of Theorem 1 for sets of marked edges with conflicts.

**Sources.**

* Juan Pablo Traverso Gianini, *A Robust Norin–Sun Inequality for Marked Graphs*, Theorem 1. [doi:10.5281/zenodo.24883965](https://doi.org/10.5281/zenodo.24883965) · [free full text](https://doi.org/10.5281/zenodo.24883965) (Zenodo)

## Robust positive semidefinite completion: compatible reserves and attained duality

Palomar: [PALOMAR-2026-12-10-000054](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-10-000054&version=1) (version 1) · code: [jtraverso/lovasz-theta @ 54f32df](https://github.com/jtraverso/lovasz-theta/tree/54f32df8929f24c850c5f6b92bad048e86b07b05/palomar/paper-i-1.0) · [archived copy](https://github.com/PalomarArchive/jtraverso--lovasz-theta--8c936f7e6f5c/tree/palomar/PALOMAR-2026-12-10-000054-v1/54f32df8929f24c850c5f6b92bad048e86b07b05)

**What is proved.** Main theorems of Paper I (preprint 1.0.1), stated with Mathlib definitions only, over real matrices indexed by a finite type. (1) Theorem 1.1: if the feasible set {X PSD : <D_i, X> = b_i} of a real SDP with symmetric C and symmetric rows D_i (finitely many, possibly redundant) contains a positive definite matrix and its objective <C, X> is bounded above, then the dual minimum over {y : sum_i y_i D_i - C PSD} is attained and equals the primal supremum (index type nonempty); with a compact feasible set the supremum is also a maximum. (2) Theorem 9.1, triangle-free form: for a nonnegative edge-supported envelope W, one diagonal of total mass 2 sum_i (sum_j W_ij^2)^(1/2), fixed in advance, completes every symmetric request with |T_ij| <= W_ij + W_ji on the edges. (3) Theorem 10.1: on a nonempty vertex set and for B > 0, every unit edge request (symmetric, |T_ij| <= 1 on edges) has a PSD completion of trace exactly B iff sum_ij |Y_ij| <= B for every edge-supported Y with I + Y PSD. (4) Theorem 10.2: for a diagonal d with sum d > 0, every unit edge request has a PSD completion with diagonal d iff sum over ordered edges |S_ij| <= sum_i d_i S_ii for every PSD S supported on diagonal and edges. (5) Theorem 11.1: on forests, for every real B, a common diagonal of sum B exists iff every unit request has a completion of trace B. (6) Corollary 11.2: the same equivalence on graphs with a perfect elimination order (chordal graphs), for B > 0. (7) Proposition 11.4: on the complete split graph with k >= 1 clique hubs and m independent leaves, a common diagonal of sum B exists iff k(k-1) + 2k sqrt(m) <= B. (8) Theorem 11.5 on K_{2,m}: adaptive completion with trace B for all requests iff 2 sqrt(2 floor(m/2)) + 2 sqrt(2 ceil(m/2)) <= B (all m >= 0); common diagonal of sum B iff 4 sqrt(m) <= B (m >= 2). Parity, stated for all m >= 0 as a comparison of the two numerical expressions: 2 sqrt(2 floor(m/2)) + 2 sqrt(2 ceil(m/2)) < 4 sqrt(m) iff m is odd. Since the reserved formula is proved only for m >= 2, the strict gap between the actual adaptive and reserved budgets of K_{2,m} holds exactly for odd m >= 2 (that is, m >= 3).

**Sources.**

* Juan Pablo Traverso Gianini, *Robust positive semidefinite completion: compatible reserves and attained duality in Lean*, Paper I, Preprint 1.0.1 (December 8, 2026): Theorem 1.1, Theorem 9.1 (triangle-free form), Theorems 10.1 and 10.2, Theorem 11.1, Corollary 11.2, Proposition 11.4, Theorem 11.5. [doi:10.5281/zenodo.24973117](https://doi.org/10.5281/zenodo.24973117) · [free full text](https://doi.org/10.5281/zenodo.24973117) (Zenodo)

## Sparse positive semidefinite cones and matching polytopes: exact quadratic optimization

Palomar: [PALOMAR-2026-12-10-000051](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-10-000051&version=1) (version 1) · code: [jtraverso/lovasz-theta @ 004c8b8](https://github.com/jtraverso/lovasz-theta/tree/004c8b8d43a70e8b0f8d710a47a144626b53b986/palomar/paper-ii-1.0) · [archived copy](https://github.com/PalomarArchive/jtraverso--lovasz-theta--8c936f7e6f5c/tree/palomar/PALOMAR-2026-12-10-000051-v1/004c8b8d43a70e8b0f8d710a47a144626b53b986)

**What is proved.** Main results of Paper II (preprint 1.0), stated with Mathlib definitions only, for a finite simple graph G on a finite type V with edge vectors indexed by G.edgeSet. A feasible correction is a real symmetric A with I + A positive semidefinite and A_ij = 0 whenever i, j are not adjacent (so the diagonal vanishes). Q_2(G) is the set of edge vectors (A_ij^2) and Q_r(G) the set of edge vectors (|A_ij|^r) over feasible corrections; the matching polytope is the convex hull of the incidence vectors of the matchings of G. (1) Theorem 1.1: conv Q_2(G) equals the matching polytope iff G is triangle-free. (2) Lemma 2.1: real numbers a_i >= -1 with sum a_i = 0 and sum a_i^3 = 0 satisfy sum a_i^2 <= 2 min(n_+, n_-) (strictly positive and strictly negative counts), with equality iff every a_i is -1, 0 or 1. (3) Proposition 3.1: on a triangle-free graph, for an odd set S with |S| = 2k+1 the odd-set inequality is tight (sum over i, j in S of A_ij^2 = 2k) iff the principal block A[S] has eigenvalues in {-1, 0, 1} with k positive, k negative and one zero; a tight block satisfies A[S]^3 = A[S] and rank(I_S + A[S]) = k + 1. (4) Corollary 5.1: on a triangle-free graph, for every real weight w some matching incidence vector lies in Q_2(G) and maximizes sum_e w_e x_e over matchings and over Q_2(G); equation (5.2): the maximum of tr(A^2) is 2 nu(G), attained. (5) Theorem 5.2: for r > 0, conv Q_r(G) equals the matching polytope iff G is triangle-free (r >= 2) or has maximum degree at most one (0 < r < 2). (6) Theorem 5.3: Q_2(G) itself equals the matching polytope iff every edge has an endpoint of degree at most one (star forests). (7) Corollary 6.1: on a triangle-free graph with m edges, sum_{i,j} |A_ij| <= 2 sqrt(m nu(G)) for every feasible correction.

**Sources.**

* Juan Pablo Traverso Gianini, *Sparse positive semidefinite cones and matching polytopes: exact quadratic optimization*, Paper II, Preprint 1.0 (December 8, 2026): Theorem 1.1, Lemma 2.1, Proposition 3.1 and (3.4), Corollary 5.1 and (5.2), Theorem 5.2, Theorem 5.3, Corollary 6.1 (inequality 6.1). [doi:10.5281/zenodo.24988172](https://doi.org/10.5281/zenodo.24988172) · [free full text](https://doi.org/10.5281/zenodo.24988172) (Zenodo)

## Powered images of sparse positive semidefinite cones: convexity, block decompositions, and computational complexity

Palomar: [PALOMAR-2026-12-13-000018](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-13-000018&version=1) (version 1) · code: [jtraverso/psd-powered-images @ a4b5512](https://github.com/jtraverso/psd-powered-images/tree/a4b5512f4b55731ec05b8b7f3dda31c9183bbffe) · [archived copy](https://github.com/PalomarArchive/jtraverso--psd-powered-images--6d7b759a03de/tree/palomar/PALOMAR-2026-12-13-000018-v1/a4b5512f4b55731ec05b8b7f3dda31c9183bbffe)

**What is proved.** Main results of Paper III (preprint 1.0), stated with Mathlib definitions only, for a finite simple graph G on a finite type V with edge vectors indexed by G.edgeSet. A feasible correction is a real symmetric A with I + A positive semidefinite and A_ij = 0 whenever i, j are not adjacent (so the diagonal vanishes); Q_r(G) is the set of edge vectors (|A_ij|^r) over feasible corrections and H_r(G) its convex hull; the matching polytope is the convex hull of the incidence vectors of the matchings of G. (1) Theorem 3.1: for r > 0, H_r(G) is a polytope iff G is triangle-free (r >= 2) or every vertex has degree at most one (0 < r < 2); Corollary 3.2: H_r(G) is a polytope iff it equals the matching polytope. (2) Theorem 4.1: Q_r(G) is convex iff G is a forest (0 < r < 1), has no theta subgraph, equivalently (for nonempty V) is a cactus (r = 1), is a disjoint union of stars and triangles (1 < r <= 2), or has maximum degree at most one (r > 2). (3) Proposition 2.2 (lifted description of Q_2(K_3)) and Lemma 4.2 (Q_r(K_3) convex for 1 < r <= 2). (4) Theorem 5.2: for r >= 2, H_r(G) is the convex hull of the block assignment image U_r(G), for a block list of G (tree-like list of maximal nonseparable vertex sets). (5) Theorem 6.1: if every block is a triangle or triangle-free, H_2(G) is the projection of the system (6.1) (local matching polytopes, one 3 x 3 PSD block per triangle, coupling degree inequalities); Corollary 6.2: if every nonseparable vertex set has at most two vertices or is an induced cycle (cactus), the matching polytopes can be replaced by degree inequalities plus one odd-cycle inequality. (6) Identity (8.1): for r > 0 and any tree-like list of vertex sets covering every vertex and every edge (e.g. the blocks), Q_r(G) is the set of x with x_ij = (d_iB d_jB)^(r/2) z^B_ij, z^B in Q_r(G[B]), d >= 0 and sum_{B containing i} d_iB = 1. (7) Theorem 7.2, the reduction: for the complement of H plus k anchors with 0/1 weights, the optimum of sum over anchor edges of A_e^2 equals n iff H has a real orthogonal representation in R^k (attained and supremum forms). (8) Theorem 7.3, the combinatorial content of the two-prism reduction: the gadget value is |V(G)| - 3 = 12|E| for a properly 3-colourable source graph; Appendix A: orthonormal triples a, b, x in R^n with a_i orthogonal to b_i, b_i orthogonal to x_i and projection loss at most 5/43 give each x_i a unique a_j with squared overlap above 1/2; soundness: if every 3-colouring of a multigraph with |E| edges leaves at least delta |E| monochromatic edges (any real delta), every feasible correction has objective at most (1 - 5 delta/172) 12|E|; for delta = 172/2925 this is (1 - 1/585) 12|E|.

**Sources.**

* Juan Pablo Traverso Gianini, *Powered images of sparse positive semidefinite cones: convexity, block decompositions, and computational complexity*, Paper III, Preprint 1.0 (December 8, 2026): Proposition 2.2, Theorem 3.1, Corollary 3.2, Theorem 4.1, Lemma 4.2, Theorem 5.2, Theorem 6.1, Corollary 6.2, Theorem 7.2 (reduction), Theorem 7.3 (gadget completeness and soundness count), identity (8.1), Appendix A. [doi:10.5281/zenodo.24989840](https://doi.org/10.5281/zenodo.24989840) · [free full text](https://doi.org/10.5281/zenodo.24989840) (Zenodo)

## Block allocation for sparse semidefinite images: rational optimization and Poisson matching laws

Palomar: [PALOMAR-2026-12-19-000289](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-19-000289&version=1) (version 1) · code: [jtraverso/psd-block-allocation @ 7218a0c](https://github.com/jtraverso/psd-block-allocation/tree/7218a0c6cee61b4b67bac2534e3c2e27a2aede51) · [archived copy](https://github.com/PalomarArchive/jtraverso--psd-block-allocation--d6ae800017c8/tree/palomar/PALOMAR-2026-12-19-000289-v1/7218a0c6cee61b4b67bac2534e3c2e27a2aede51)

**What is proved.** Graph-level and algorithmic results of Paper IV (Preprint 1.0.1) of the PSD series, stated with Mathlib definitions and the definitions module PSDBlockAllocationSpec. G is a finite simple graph on a finite type V (possibly empty); edge vectors are indexed by G.edgeSet. A supported correlation of G is a PSD real matrix R with unit diagonal and R_uv = 0 for distinct non-adjacent u, v. A vector z is Poisson-admissible if some finite probability weight on the matchings M of G has edge marginals exactly z and E prod_{e in M} (1 + a_e) <= exp(sum_e z_e a_e) for every a >= 0. phi_G(w) is the supremum of sum_e w_e R_e^2 over supported correlations; G is universally rational if phi_G(w) is rational for every rational w. kappa_r(G) is the supremum of t in [0, 1] such that t (|R_e|^r)_e is Poisson-admissible for every supported correlation R; the threshold r*(G) in [0, infinity] is the infimum of the r >= 2 with kappa_r(G) = 1; blocks are the maximal vertex sets of size >= 2 without a separation of order <= 1. Compared statements: (Section 2) Theorem 2.2 on graphs for budgets alpha_{vb} >= 0 with sum_b alpha_{vb} <= 1; Example 2.4 (the admissible set of C_4 is not convex); Lemma 2.5 (compactness, thinning 0 <= y <= z, the retention factors of the powered image are exactly [0, kappa_r(G)]); Lemma 2.6 (every PSD matrix supported on G is a nonnegative diagonal plus PSD matrices supported on the blocks); Proposition 2.7 (G universally rational iff every block is); Theorem 2.8 (for exponents r_B >= 2 and factors 0 <= t_B <= 1 on the blocks, the vector t_B |R_e|^(r_B), B the block of e, is admissible for every supported correlation R iff t_B <= kappa_{r_B}(G[B]) for every block); Corollary 2.9 (for r >= 2, kappa_r(G) is the minimum over the blocks, and 1 without blocks); for 0 < r < 2 the path with two edges has kappa_r < 1. (Section 3) Lemma 3.1/C.1 (two-vector diagonal coupling maximum with joint support <= 2, any dimension >= 1); Proposition 3.2 for the book with m >= 0 leaves: formula (3.3) for all real a, b in R^m and real c (the optimum is the largest of the values of the pairs i < j of the m + 2 coordinates, and there are C(m+2, 2) such pairs), and, for rational a, b, c, one Turing machine, polynomial in the length of the binary word of (a, b, c), whose output is the word of the optimum and of the rational squares of the edge entries of one optimal supported correlation; Theorem 3.4: there is one function f on binary words, computed by one Turing machine (Mathlib's Turing.TM2ComputableInPolyTime, all stack alphabets finite) in time polynomial in the length of the input word, such that for every n, every graph G on Fin n and all rational edge weights w, if every block of G is a book or triangle-free then f maps the word of (G, w) to the word of (phi_G(w), Q), where Q is the rational n x n matrix of the squared entries of a supported correlation of G attaining phi_G(w), and otherwise f returns the empty word; the output words are nonempty and determine (phi_G(w), Q), the input word determines n, G and w, and its length is at most 12 (L + 6) n^2 + 6 n + 1 if all numerators and denominators have at most L >= 1 binary digits; Theorem 3.5 (for chordal G: universally rational iff rational optimal squares iff all blocks are books iff no K_4 and no induced gem; otherwise a {-1,0,1} weight vector with irrational optimum); Proposition 3.6 (house weights in {-1,0,1,2} with value 20 - 12 sqrt 2, not universally rational); K_n is not universally rational for n >= 4. (Section 4) Lemma 4.2 and Theorem 4.3 (matching number <= 2: compatible-pair bound; z >= 0 admissible iff feasible pair masses); Proposition 4.1 (books with >= 1 leaf: kappa_r = 1/3 for r >= 2; no leaves: 1 for r >= 0); Theorem 4.6 (kappa_2(C_4) = 7/8); Theorem 4.7 (kappa_r(C_4) = 2 / max_{theta in [0, 1/2]} D_{r/2}(theta) for r >= 2); Proposition B.1 (least full-retention exponent r_0 of C_4 exists, 2.457914286470267 < r_0 < 2.457914286470268); Proposition 4.8 (kappa_r(C_5) = 1 and kappa_r(K_{2,m}) = kappa_r(C_4) for m >= 2, r >= 2); Corollary 4.9 (triangle-free blocks with matching number <= 2); Corollary 4.10 (Chernoff tail for 0 <= c <= 1, delta >= 0). (Section 5) Proposition 5.1 (r*(G) finite iff G triangle-free; then r* = max(2, block thresholds)); Proposition 5.2 (kappa_r >= 1/2 for triangle-free G, r >= 2); Corollary 5.4 (kappa_r(K_{2s-1}) = 1/(2s-1) for s >= 2, kappa_r(K_4) = (3 - sqrt 3)/6, kappa_r(K_5) = 1/5, kappa_r(K_n) transcendental iff n even and n >= 6, all for r >= 0); Corollary 5.5 (blocks all cliques and an edge present: kappa_r(G) = kappa_r(K_q) for the largest block order q, r >= 2); Corollary 5.3 at r = 2 with the compact rational description after it (blocks books, pentagons or K_{2,m} with m >= 2, rational supported correlation Q: there are rational tables p, of a probability on "no block" or a block for each vertex, and w, of a probability on the matchings with at most two edges for each block, such that keeping the edges of the matching of B whose two endpoints chose B gives a law with marginals kappa_2(G[B]) Q_e^2, the Poisson product bound and, for every a >= 0 and degree k, E e_k(a on the kept edges) <= (sum_e z_e a_e)^k / k!; there are at most |E| blocks and (|E| + 1)^2 such matchings). (Appendix A) gem weights in {-1,0,1} with optimum H(lambda) at the nonnegative root of P, the gem is not universally rational, P has exactly one nonnegative root and H is irrational there.

**Sources.**

* Juan Pablo Traverso Gianini, *Block allocation for sparse semidefinite images: rational optimization and Poisson matching laws*, Paper IV, Preprint 1.0.1 (December 12, 2026): Theorem 2.2, Example 2.4, Lemmas 2.5 and 2.6, Proposition 2.7, Theorem 2.8, Corollary 2.9 and the remark on r < 2, Lemma 3.1, Proposition 3.2, Theorem 3.4, Theorem 3.5, Proposition 3.6, Table 1 (complete graphs), Proposition 4.1, Lemma 4.2, Theorem 4.3, Theorems 4.6 and 4.7, Proposition 4.8, Corollaries 4.9 and 4.10, Propositions 5.1 and 5.2, Corollary 5.3 at r = 2 and the paragraph after it, Corollaries 5.4 and 5.5, Proposition A.1, Corollary A.2, Proposition B.1, Lemma C.1. [doi:10.5281/zenodo.25058093](https://doi.org/10.5281/zenodo.25058093) · [free full text](https://doi.org/10.5281/zenodo.25058093) (Zenodo)

<details><summary>Background references</summary>

* OpenAI, *openai/math: Lean formalizations (modules OAI.Combinatorics.KMedianRecovery, OAI.Combinatorics.PerfectMatching, OAI.Computability.MatchingCount)*, commit d8a83e95f2784780115951f4e26343f0de305676, directory lean/OAI.

</details>

## Poisson bounds for marked matchings and the optimal retained mass

Palomar: [PALOMAR-2026-12-11-000022](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-11-000022&version=2) (version 2) · code: [jtraverso/poisson-matchings @ 22d24d9](https://github.com/jtraverso/poisson-matchings/tree/22d24d9d7cb1bf958e27960e29a49b83fd3ca444/formalization) · [archived copy](https://github.com/PalomarArchive/jtraverso--poisson-matchings--c88e5319e8aa/tree/palomar/PALOMAR-2026-12-11-000022-v2/22d24d9d7cb1bf958e27960e29a49b83fd3ca444)

**What is proved.** Formal companion to the preprint, restricted to the 32 declarations of its Appendix A table. Conventions: K_{2r} has vertex set Fin r × Fin 2 and edges are two-element vertex sets; a perfect matching is a partition into r edges; the uniform perfect matching is the row partition of a uniform permutation, and equipartition_pushforward_uniform proves that this law is uniform on unordered partitions into blocks of any size q ≥ 1; a law is a finite weighted sample space; the full Poisson comparison on H means E prod_{e in M∩H} (1+a_e) ≤ exp(sum_{e in H} p_e a_e) for every nonnegative activity vector a. Proved statements: (1) Lemma 2.1: if every compatible subfamily of H has at most s members, the sum over compatible j-subfamilies of prod a_e is at most C(s,j)(A/s)^j for nonnegative a with total A; and if every subfamily T of a compatible family K has inclusion mass 1/prod_{i<|T|} B_i, the transform at activity t on K is the profile polynomial sum_j C(|K|,j) t^j / prod_{i<j} B_i. Here 1/x is Lean's inverse, with 1/0 = 0: if some prefix product prod_{i<j} B_i vanishes, the hypothesis requires inclusion mass 0 for families of size j and the corresponding coefficient of the profile polynomial is 0 (example: a law choosing one of two disjoint edges with probability 1/2 each has B_0 = 2, B_1 = 0). When every prefix product is nonzero this is the reciprocal of the manuscript. (2) Theorem 2.2: for every r ≥ 2 the uniform perfect matching of K_{2r} satisfies the comparison on H with marginal 1/(2r-1) if and only if H contains no perfect matching. (3) Corollary 2.3 in product form: for r ≥ 2, on K_{2r} with one vertex removed, independent thinning of the surviving edges realizes any prescribed marginals 0 ≤ z_e ≤ 1/(2r-1) on H, with mass sum z_e and E prod(1+a_e) ≤ exp(sum z_e a_e); separately, any comparison with p ≥ 0 gives E exp(l sum v_e) ≤ exp(p (sum v_e)(e^l - 1)) for weights 0 ≤ v_e ≤ 1 and l ≥ 0. (4) Corollary 2.4: uniform partitions into r blocks of size q with q, r ≥ 2 satisfy the comparison with marginal 1/N_0 iff the disjoint rank is at most floor(N_0/(N_0-N_1)), N_i = C(q(r-i)-1, q-1); for transversals of one anchor class and h non-anchor classes, all of size n ≥ 1, the criterion is (s-1) n^h ≤ s (n-1)^h; the specialization to three classes (h = 2), n ≥ 2, is s ≤ floor(n/2). (5) For r ≥ 2, all perfect matchings have the same total edge weight iff p_uv = b_u + b_v for vertex potentials b. (6) Theorem 3.1 for every r ≥ 2 and r-1 ≤ m ≤ r: a law on partial matchings with common perfect-test means and the full comparison at its own marginals and mass m exists iff the scalar layer ray H_{r,m}(t) ≤ exp(m t/(2r-1)) for all t ≥ 0; the optimum theta_r exists, lies in the open interval (r-1, r) and is attained. On K8, for 3 ≤ m ≤ 4, the explicit adjacent-layer law (keep a uniform perfect matching with probability m-3, otherwise delete the edge at a uniform vertex) satisfies the comparison iff the quartic ray inequality holds, and a law with uniform marginals m/28 exists under the same condition. (7) Theorem 3.2, partly: theta_2 = 3 - sqrt 3, with strict inequality of the ray for t > 0 at every admissible m in [1,2]; for every r ≥ 3 and 0 ≤ d ≤ 1, feasibility of the layer profile at mass r-d forces r - d < r - (sqrt((r-1)(2r-1)) - 1)/(2r-3). Uniqueness of the positive contact and transcendence of theta_r and t_r are certified in Lean only at r = 3 and r = 4 (K6 and K8); the general r ≥ 3 argument of the manuscript is prose and is not formalized. (8) Corollary 3.3 for the optimum over all admissible laws (theta_r defined as a supremum): for every r ≥ 2, theta_r - (r-1) ≥ max(1/(6 sqrt r), 1/(32 r^(1/4))); for r ≥ 5, theta_r - (r-1) ≤ (4/3) sqrt((4 sqrt r + 1)/(r+1)); and theta_r - (r-1) = Theta(r^(-1/4)) as r → ∞. (9) K6 (r = 3): 2.26450688275115987982639766077860 < theta_3 < 2.26450688275115987982639766077861 and 0.56707828983602291775653076853799 < t_3 < 0.56707828983602291775653076853862; theta_3 is the greatest admissible mass and the threshold of the cubic ray on [2,3]; theta_3 and t_3 are transcendental; t_3 is the unique positive contact and satisfies the stationarity equation. (10) K8 (r = 4): every common test mean equals mass/7; every admissible law satisfies the quartic ray inequality; 3.256263243110 ≤ theta_4 < 3.256263243111 is the optimum, attained by a law with uniform marginals theta_4/28; the unique positive contact t_4 lies in [1.581109654113, 1.581109654177] and satisfies the tangency equation; theta_4 and t_4 are transcendental; the dyadic bisection brackets of width 10^-12 2^-n contain theta_4 and converge to it; at a positive stationary point no rational m > 3 has a contact. (11) Unequal means on K8: a law on matchings of K8 with every edge marginal p_e ≤ 1/7 that passes all perfect tests at the two activities t = 21/10 and t = 25/12 has expected size m < 3.460241. The exact capped optimum is not determined. (12) Lemma 5.1, for a uniform perfect matching of K_{2r} (any r), weights w_e in [0,1], X = sum_{e in M} w_e and mu = (sum_e w_e)/(2r-1): E exp(-sX) ≤ exp((mu/2)(e^(-2s) - 1)) for s ≥ 0; P(X ≤ q mu) ≤ exp(-(mu/2)(1 - q + q log q)) for 0 < q ≤ 1; and P(X ≤ 0) ≤ exp(-mu/2).

**Sources.**

* Juan Pablo Traverso Gianini, *Poisson bounds for marked matchings and the optimal retained mass*, Preprint 1.0 (2026-12-07): Lemma 2.1, Theorem 2.2, Corollaries 2.3 and 2.4, the vertex representation in Section 3, Theorems 3.1 and 3.2, Corollary 3.3, Section 3.2 (capped bound on K8), Section 4 and Theorem 4.1, Section 4.1 (iteration), Lemma 5.1; the declaration map is the table in Appendix A. [doi:10.5281/zenodo.24954502](https://doi.org/10.5281/zenodo.24954502) · [free full text](https://doi.org/10.5281/zenodo.24954502) (Zenodo)

<details><summary>Background references</summary>

* Vladimir Nikiforov, *An extension of Maclaurin's inequality*. [free full text](https://arxiv.org/pdf/math/0608199) (arXiv)
* James Haglund, Jeffrey B. Remmel, *Rook Theory for Perfect Matchings*. [doi:10.1006/aama.2001.0744](https://doi.org/10.1006/aama.2001.0744) · [free full text](https://doi.org/10.1006/aama.2001.0744)
* Richard Arratia, Peter Baxendale, *Bounded size bias coupling: a Gamma function bound, and universal Dickman-function behavior*. [doi:10.1007/s00440-014-0572-x](https://doi.org/10.1007/s00440-014-0572-x) · [free full text](https://link.springer.com/content/pdf/10.1007/s00440-014-0572-x.pdf)
* Bero Roos, *New inequalities for permanents and hafnians and some generalizations*, Corollary 2.1, inequality (42). [doi:10.1080/03081087.2024.2436061](https://doi.org/10.1080/03081087.2024.2436061) · [free full text](https://doi.org/10.1080/03081087.2024.2436061)
* Anna Ben-Hamou, Justin Salez, *Cutoff for nonbacktracking random walks on sparse random graphs*, Lemma 6.1. [free full text](https://arxiv.org/pdf/1504.02429) (arXiv)

</details>

## The exact factorial reserve for two marked blocks and an eight-vertex bank

Palomar: [PALOMAR-2026-12-24-000013](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-24-000013&version=1) (version 1) · code: [jtraverso/poisson-reserves-stability @ c9f0b04](https://github.com/jtraverso/poisson-reserves-stability/tree/c9f0b04ee2b53bb3cd59c0f6aff53e6395b7a51f) · [archived copy](https://github.com/PalomarArchive/jtraverso--poisson-reserves-stability--57c1670dcd89/tree/palomar/PALOMAR-2026-12-24-000013-v1/c9f0b04ee2b53bb3cd59c0f6aff53e6395b7a51f)

**What is proved.** For a finite real weight μ on outputs, the factorial reserve γ through rank r means that μ is a probability weight and, for every nonnegative activity w and degree j at most r, the coefficient J_j of the mean of the product of (1 + z w_e) over selected edges is at most Λ(w)^j/j! times the product of (1 − aγ) over 0 ≤ a < j. The intensity Λ uses the exact output marginals. For arbitrary real activities the coefficients above r vanish. Division by zero on Lean's reals is zero and natural subtraction truncates. Let γ* = 22425197419/365142833064. In items 2 and 3 all four types of edges, blocks, rows and bank vertices are finite with decidable equality in a common universe. There are two complete K₃,₂ blocks, a disjoint embedding of rows and private columns into a bank of eight vertices, and a nonempty type of bank states consisting of fixed-point-free involutions. The two laws are specified by the finite weights and output maps in the Challenge. (1) canonicalEdge_row_injective. For any complete physical incidence and any choice of injection state for every block, the two canonical edges of each fixed block have distinct rows. The map from its Boolean column labels to the rows of the two edges is injective. The lemma is polymorphic in the edge, block and row universes, with no typeclass hypotheses. (2) rescue27_exact_reserve. In the stated model, the rescue law has factorial reserve γ* through rank four for every time t in [0,1], in every universe. (3) redirection27_exact_reserve. In the same model, the redirection law has factorial reserve γ* through rank four for every intensity h in [0,1], in every universe. (4) twoBlockOptimalReserve_isGreatest. In Type 0 the greatest real γ for which both preceding reserve predicates hold with γ in place of γ* is γ*. Thus both lower bounds are attained as reserve guarantees, and no larger common constant works. The sharpness proof uses the rescue law at time zero. The predicates Rescue27 and Redirection27 take a numerator g and divide it by the two blocks, so the statement passes 2γ to each predicate.

**Sources.**

* Juan Pablo Traverso Gianini, *Poisson reserves for marked matchings in networks of K₃,₂ blocks*, Author's manuscript, December 20, 2026, revision 2 for private review. Section 2, Theorem 4.2 and Appendix B.

## The factorial reserve for marked networks with at least 48 blocks

Palomar: [PALOMAR-2027-01-01-000212](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-01-000212&version=1) (version 1) · code: [jtraverso/poisson-reserves-stability @ eb967ca](https://github.com/jtraverso/poisson-reserves-stability/tree/eb967ca0292b4018aec0855c6df877d728b6ef6e) · [archived copy](https://github.com/PalomarArchive/jtraverso--poisson-reserves-stability--57c1670dcd89/tree/palomar/PALOMAR-2027-01-01-000212-v1/eb967ca0292b4018aec0855c6df877d728b6ef6e)

**What is proved.** We compare coefficients of a random matching polynomial with the Poisson coefficients. For a finite output law μ, nonnegative edge loads w and intensity Λ, a factorial reserve γ through rank r means that μ is a probability weight and that the coefficient J_j of z^j in the mean of the product of (1+z w_e) over selected edges is at most Λ^j/j! times C_j(γ) = ∏_{0≤a<j}(1−aγ) for every j≤r. Coefficients above r vanish for arbitrary real loads. The intensity uses the exact output marginals. In the marked model all edge, block, row and bank types are finite with decidable equality in a common universe. The network has s≥1 complete K₃,₂ blocks and a physical vertex embedding into a bank with d+1 vertices, d odd and d≥5, and a nonempty type of bank states. Both parameters range over [0,1]. The laws are the finite weights and output maps in the Challenge. The library imports the uniform matching inclusion mass from the registered dependency. (1) canonicalEdge_row_injective. For any complete physical incidence, any family of block injection states and any fixed block, the two canonical edges have distinct rows. The row map on the Boolean labels of the two private columns is injective. (2) large_block_reserves. For every allowed network with 48 ≤ s and every allowed bank, both marked laws admit a factorial reserve of (18351/200000)/s through rank 2s at every time or intensity in [0,1]. The theorem holds in every universe.

**Sources.**

* Juan Pablo Traverso Gianini, *Poisson reserves for marked matchings in networks of K₃,₂ blocks*, Author's manuscript, December 20, 2026, revision 2 for private review. Sections 2 and 4, atlas range of Theorem 3.1, and Appendix B.

## The Lovász theta number of generalized Mycielski graphs

Palomar: [PALOMAR-2026-12-10-000019](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-10-000019&version=1) (version 1) · code: [jtraverso/generalized-mycielski-theta @ 0ac5418](https://github.com/jtraverso/generalized-mycielski-theta/tree/0ac5418264004c8cffe21752dff0206695460e2e/palomar/v1.0) · [archived copy](https://github.com/PalomarArchive/jtraverso--generalized-mycielski-theta--4532ea2404a9/tree/palomar/PALOMAR-2026-12-10-000019-v1/0ac5418264004c8cffe21752dff0206695460e2e)

**What is proved.** At each positive height the generalized Mycielski construction preserves both order and equality of complementary Lovász theta values on finite nonempty graphs.

**Sources.**

* Juan Pablo Traverso Gianini, *The Lovász theta number of generalized Mycielski graphs*, Theorem 1.1, complementary-theta order and equality for all positive heights. [doi:10.5281/zenodo.24749843](https://doi.org/10.5281/zenodo.24749843) · [free full text](https://doi.org/10.5281/zenodo.24749843) (Zenodo)

## Weighted edge recoloring and 1-factorization across a cut

Palomar: [PALOMAR-2026-12-10-000044](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-10-000044&version=1) (version 1) · code: [jtraverso/weighted-edge-recoloring @ d701f0e](https://github.com/jtraverso/weighted-edge-recoloring/tree/d701f0ea381c8f59750698bc3f4d95852dd45299) · [archived copy](https://github.com/PalomarArchive/jtraverso--weighted-edge-recoloring--5ba7ae77d3d4/tree/palomar/PALOMAR-2026-12-10-000044-v1/d701f0ea381c8f59750698bc3f4d95852dd45299)

**What is proved.** Lean formalization of Theorem 9 of the author's preprint "Weighted edge recoloring and 1-factorization across a cut" (Preprint 1.0). The comparison selects the hybrid factorization theorem alone. Theorem 9 (factorization_from_weighted_nibble): for every real δ with 0 < δ < 1 there is a threshold Δ₀ such that the following holds (WeightedPaper.Repair.WeightedNibbleAt in the Challenge gives the precise hypotheses). The host has sides A, B (finite types) and two kinds of edges. The precoloured edges form a finite type T with endpoint maps l, r into A ⊕ B and seed colours in a palette I; they are loopless (l e ≠ r e) and may lie inside A, inside B, or cross the cut. The remaining crossing edges are the uncoloured copies counted by cap : A → B → ℕ (cap(a,b) copies of ab, in addition to any edge of T joining a and b), and leftCap + rightCap + ordinaryCap ≤ cap pointwise. For an integer D ≥ |I|, every vertex has exactly D incident edges of T and copies counted by cap together, and for each colour i a vertex of A (resp. B) has exactly one seed edge of colour i if it lies outside the free set U i (resp. W i) and none otherwise. The exceptional sets are X ⊆ A and Y ⊆ B. Embeddings jA : A₀ ↪ A and jB : B₀ ↪ B (A₀ nonempty) cover all nonexceptional vertices (every x ∉ X is in the range of jA, every y ∉ Y in the range of jB). An ordinary graph R on A₀ × B₀ and ordinary copies E with endpoint maps a : E → A₀, b : E → B₀ satisfy, for all x, y: the number of copies e in E with a e = x and b e = y, plus one if R x y holds, is at most ordinaryCap(jA x, jB y). Weighted row reserves (WeightedPaper.RowReserves) hold on both sides, for leftCap from X towards B \ Y and for rightCap (transposed) from Y towards A \ X: a bound > 0, charges ≥ 0 on the exceptional vertices, weights with 0 ≤ weight(x,y) ≤ charge(x)·cap'(x,y) at every exceptional x and nonexceptional y (cap' the corresponding capacity), for each nonexceptional column a sum over the exceptional rows of at most the bound, and for every colour i and exceptional x ∈ U i ∩ X (resp. y ∈ W i ∩ Y) a row sum over the nonexceptional part W i \ Y (resp. U i \ X) of at least bound + (|I| - 1)·charge (natural subtraction). Condition (P): for every family P : I → Finset (A × B) such that each pair (x,y) lies in at most leftCap(x,y) + rightCap(x,y) of the P i, and such that for each colour i there are two injective matchings f : U i ∩ X ↪ W i \ Y and g : W i ∩ Y ↪ U i \ X with P i equal to the pairs of f together with the transposed pairs of g, there is a hybrid certificate (WeightedPaper.Repair.HybridCertificate) for the remaining free sets, i.e. the jA- and jB-preimages of U i minus the first coordinates of P i and of W i minus the second coordinates of P i. The certificate selects pairs (i, e) whose endpoints a e and b e lie in the remaining free sets for colour i, and requires Δ ≥ Δ₀, 0 ≤ η < 1, R d-regular with d > 0 and |A₀| = |B₀|, equal free-set sizes, nibble degrees at most Δ, codegrees at most Δ^(1-δ), at most exp(Δ^((δ/450)^2)) triples and tests, demands at least (1-η)Δ, a spectral bound 0 ≤ σ ≤ 1 on the normalized walk, missed degrees at most βd with β ≥ 0, a walk length h > 0 with σ^h ≤ 1/(2|A₀|), and the two budget inequalities 3·2h·(β + err_d/d) ≤ 1/2 and (2h+1)·6(2t + (2h-1)|I|ρ)/d + 2h·6·2h·ρ ≤ 4/27, where err_z = max((η + Δ^(-δ/450))z, 3Δ^δ/(1-η)), t = err_|I| and ρ = β + err_d/d. The conclusion is a proper D-edge-colouring of the whole host, i.e. of the edges of T together with the copies counted by cap (a 1-factorization), that extends the seed colouring through an injective renaming of I into D colours. The compared theorem has no hypotheses beyond those of WeightedNibbleAt listed above. The weighted Hall reserve argument follows the reserve method of the author's Overfull Criteria entry (PALOMAR-2026-11-08-000004). As an auxiliary corollary that is not part of the compared statement, the package also proves the sparse-grid growth estimates of Corollary 10 (WeightedPaper.Repair.Grid.sparse_grid_growth in GridGrowth: for every integer b > 0, b(2q-1) = Θ(√(b q²)) and ⌊√q⌋ = Θ((b q²)^(1/4)) as q → ∞), the explicit sparse-grid 1-factorization and the rectangle separation of Corollary 10.

**Sources.**

* Juan Pablo Traverso Gianini, *Weighted edge recoloring and 1-factorization across a cut*, Preprint 1.0, Theorem 9 (compared); Corollary 10 proved as an auxiliary corollary.

<details><summary>Background references</summary>

* Peter Keevash, *The existence of designs II*, Section 3.1, nibble estimate. [free full text](https://arxiv.org/pdf/1802.05900) (arXiv)

</details>

## A quadratic model with strict normal crossings for an explicit toric pencil

Palomar: [PALOMAR-2026-12-14-000001](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-14-000001&version=1) (version 1) · code: [jtraverso/e11-quadratic-central-fiber-palomar @ 61d6b2d](https://github.com/jtraverso/e11-quadratic-central-fiber-palomar/tree/61d6b2d02d544c2c0e393f5bab793e5cab6fef09) · [archived copy](https://github.com/PalomarArchive/jtraverso--e11-quadratic-central-fiber-palomar--66690d120a86/tree/palomar/PALOMAR-2026-12-14-000001-v1/61d6b2d02d544c2c0e393f5bab793e5cab6fef09)

**What is proved.** An explicit four-dimensional toric pencil has a smooth quadratic model covered by eleven open sectors. Their pairwise intersections are Cartesian, their two projections lie over the specified original face maps, and the triple transitions satisfy the projection and cocycle identities. On an affine cover of the target, the relative normalization has section rings identified over the base with the integral closures in the target rings' total fraction rings. The model covers the target, including the exceptional coefficient-zero locus. Its reduced central fiber has strict normal crossings, with local branches matched to global irreducible components. At the pointed original germ the completed local ring is that of the simultaneous sign quotient, and the original parameter maps to minus the quartic divided by the sparse coefficient.

**Sources.**

* Juan Pablo Traverso Gianini, *A Quadratic Model with Strict Normal Crossings for an Explicit Toric Pencil*, Existential form of Theorem 2.1 and Proposition 4.1 in 01_manuscript/note-en.pdf.

## Extending Two Precolored Stars in 4-Regular Bipartite Multigraphs

Palomar: [PALOMAR-2027-01-01-000172](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-01-000172&version=1) (version 1) · code: [jtraverso/two-precolored-stars-lean @ 528536f](https://github.com/jtraverso/two-precolored-stars-lean/tree/528536f4338d88be5468394401bcb981fd2f3142) · [archived copy](https://github.com/PalomarArchive/jtraverso--two-precolored-stars-lean--f0da307fbcb8/tree/palomar/PALOMAR-2027-01-01-000172-v1/528536f4338d88be5468394401bcb981fd2f3142)

**What is proved.** When deleting the centers of two adjacent stars joined by a single edge leaves a connected interior, at least two permutations of each parity extend. Exactly four extend if and only if a bridge separates the ports into mixed triples. Simple examples attain four, five, and six.

**Sources.**

* Juan Pablo Traverso Gianini, [Extending Two Precolored Stars in 4-Regular Bipartite Multigraphs](https://github.com/jtraverso/two-precolored-stars/blob/main/01_manuscript/stars-en.pdf), Preprint 1.0.

## Omni-stabilization of clique decompositions with optimal recourse

Palomar: [PALOMAR-2027-01-01-000178](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-01-000178&version=1) (version 1) · code: [jtraverso/omni-stabilization-lean @ e95585e](https://github.com/jtraverso/omni-stabilization-lean/tree/e95585e0e9b55c1eb592ce08c6d0ef7961c91e1f) · [archived copy](https://github.com/PalomarArchive/jtraverso--omni-stabilization-lean--95fe98248546/tree/palomar/PALOMAR-2027-01-01-000178-v1/e95585e0e9b55c1eb592ce08c6d0ef7961c91e1f)

**What is proved.** A single selector serves all divisible leftovers of a finite uniform reservoir. In the free model the reserve and catalog have linear size and bounded load. If d edges change, at most C d log₂(2 + |X|/d) cliques change for d positive. The constant depends only on the two uniformity parameters.

**Sources.**

* Juan Pablo Traverso Gianini, [Omni-stabilization of clique decompositions with optimal recourse](https://github.com/jtraverso/omni-stabilization/blob/main/01_manuscript/omni-en.pdf), Preprint 1.0.

## A One-Vertex Threshold for Rounding Clique Partitions of Split Graphs

Palomar: [PALOMAR-2027-01-01-000179](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-01-000179&version=1) (version 1) · code: [jtraverso/split-clique-rounding-lean @ 7b9fd8c](https://github.com/jtraverso/split-clique-rounding-lean/tree/7b9fd8c65d4f57ffc4d0961227470e747921ce67) · [archived copy](https://github.com/PalomarArchive/jtraverso--split-clique-rounding-lean--a2f106deec61/tree/palomar/PALOMAR-2027-01-01-000179-v1/7b9fd8c65d4f57ffc4d0961227470e747921ce67)

**What is proved.** For a sequence of connected split graphs, the cost of rounding within the optimal fractional support, divided by the edge count, tends to zero at the minimum block size R and to one half at R + 1. Here R²/n tends to one. The rounding problem still permits individual edges.

**Sources.**

* Juan Pablo Traverso Gianini, [A One-Vertex Threshold for Rounding Clique Partitions of Split Graphs](https://github.com/jtraverso/split-clique-rounding/blob/main/01_manuscript/support-en.pdf), Preprint 1.0.

[← Back to the list](../README.md)
