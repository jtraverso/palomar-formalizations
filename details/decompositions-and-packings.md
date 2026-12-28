# Decompositions and packings: details

[← Back to the list](../README.md)

## Dross's theorem on fractional triangle decompositions

Palomar: [PALOMAR-2026-10-15-000008](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-15-000008&version=1) (version 1) · code: [jtraverso/dross-fractional-triangle-decomposition @ 7720b7b](https://github.com/jtraverso/dross-fractional-triangle-decomposition/tree/7720b7b591e606d5a56f1d935d8be650dcbf6c6f) · [archived copy](https://github.com/PalomarArchive/jtraverso--dross-fractional-triangle-decomposition--f57504b1525c/tree/palomar/PALOMAR-2026-10-15-000008-v1/7720b7b591e606d5a56f1d935d8be650dcbf6c6f)

**What is proved.** A Lean 4 / Mathlib formalization of Dross's theorem: every finite graph on n vertices with minimum degree at least 9n/10 has a fractional triangle decomposition, i.e. nonnegative real weights on its triangles such that every edge lies in triangles of total weight exactly one. The threshold 9/10 is the exact one of the paper. The proof follows the max-flow/min-cut approach: the existence of the weights is reduced to a flow problem, a finite max-flow/min-cut theorem (included) is applied, and every cut is bounded below by counting triangles and K4s, with a peeling reduction for heavy triangles.

**Sources.**

* François Dross, *Fractional Triangle Decompositions in Graphs with Large Minimum Degree*, SIAM Journal on Discrete Mathematics 30 (2016), no. 1, 36–42. [doi:10.1137/15M1014310](https://doi.org/10.1137/15M1014310) · [free full text](https://hal-lirmm.ccsd.cnrs.fr/lirmm-01336680v1/document)

## Near-regular hypergraph matchings and the asymptotic triangle-packing gap

Palomar: [PALOMAR-2026-10-15-000011](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-15-000011&version=2) (version 2) · code: [jtraverso/asymptotic-triangle-packing @ 760e503](https://github.com/jtraverso/asymptotic-triangle-packing/tree/760e503972aad8ca9da7904ce72e5cce405f5991) · [archived copy](https://github.com/PalomarArchive/jtraverso--asymptotic-triangle-packing--a2c3300bc8ff/tree/palomar/PALOMAR-2026-10-15-000011-v2/760e503972aad8ca9da7904ce72e5cce405f5991)

**What is proved.** A Lean 4 / Mathlib formalization of four results. (1) A finite nibble theorem: r-uniform hypergraphs whose degrees are at most (1+μ)d everywhere and at least (1−μ)d outside an exceptional set of at most η|V| vertices, with codegrees at most μd, have matchings with at least (1−β)|V|/r edges. (2) The fractional–integral triangle-packing gap is o(n²) uniformly over finite graphs: every large graph has an edge-disjoint triangle family P such that every fractional triangle packing has weight at most |P| + εn² (the triangle case of Haxell–Rödl). (3) The cover form: a fractional triangle cover of weight at most |P| + εn² exists. (4) Version 2, the transfer form used in decomposition theory: every large graph on n vertices that has a fractional triangle decomposition has an edge-disjoint triangle family covering all but at most ηn² edges; it follows from (2), since a fractional decomposition is a fractional packing of weight e(G)/3 and a packing P covers exactly 3|P| edges. The proof of (1)–(3) combines a nibble with second-moment and Freedman-type concentration, a low-degree core reduction, Mathlib's Szemerédi regularity lemma with a cluster linear program rounded by explicit designs, and LP duality.

**Sources.**

* P. E. Haxell, V. Rödl, *Integer and fractional packings in dense graphs*, Combinatorica 21 (2001), no. 1, 13–38. [doi:10.1007/s004930170003](https://doi.org/10.1007/s004930170003)

<details><summary>Background references</summary>

* Raphael Yuster, *Integer and fractional packing of families of graphs*, Random Structures & Algorithms 26 (2005), no. 1–2, 110–118. [doi:10.1002/rsa.20048](https://doi.org/10.1002/rsa.20048) · [free full text](https://arxiv.org/pdf/math/0305350)
* P. Frankl, V. Rödl, *Near perfect coverings in graphs and hypergraphs*, European Journal of Combinatorics 6 (1985), no. 4, 317–326. [doi:10.1016/S0195-6698(85)80045-7](https://doi.org/10.1016/S0195-6698(85)80045-7) · [free full text](https://doi.org/10.1016/s0195-6698(85)80045-7)
* Nicholas Pippenger, Joel Spencer, *Asymptotic behavior of the chromatic index for hypergraphs*, Journal of Combinatorial Theory, Series A 51 (1989), no. 1, 24–42. [doi:10.1016/0097-3165(89)90074-5](https://doi.org/10.1016/0097-3165(89)90074-5) · [free full text](https://doi.org/10.1016/0097-3165(89)90074-5)
* Juan Pablo Traverso Gianini, *Linear-Error Clique Partitions of Split Graphs via Structured Triangle Packing (Paper III of the preprint series)*, GitHub repository jtraverso/erdos-81-chordal-clique-partitions, preprints/PAPER_III.
* Ben Barber, Daniela Kühn, Allan Lo, Deryk Osthus, Amelia Taylor, *Clique decompositions of multipartite graphs and completion of Latin squares*, Journal of Combinatorial Theory, Series A 151 (2017), 146–201; arXiv:1603.01043. [doi:10.1016/j.jcta.2017.04.005](https://doi.org/10.1016/j.jcta.2017.04.005) · [free full text](https://arxiv.org/pdf/1603.01043) (arXiv)

</details>

## The Nash-Williams–Tutte tree packing theorem and Nash-Williams' arboricity theorem

Palomar: [PALOMAR-2026-10-17-000008](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-17-000008&version=1) (version 1) · code: [jtraverso/nash-williams-trees @ 101e488](https://github.com/jtraverso/nash-williams-trees/tree/101e48847a929dd8102521f57723e2137989ce2e) · [archived copy](https://github.com/PalomarArchive/jtraverso--nash-williams-trees--9280327cd578/tree/palomar/PALOMAR-2026-10-17-000008-v1/101e48847a929dd8102521f57723e2137989ce2e)

**What is proved.** A Lean 4 / Mathlib formalization of three classical results on edge-disjoint trees and forests in finite simple graphs, none of which is in Mathlib. (1) The Nash-Williams–Tutte tree packing theorem: a graph has k edge-disjoint spanning trees if and only if every partition of its vertices into m parts has at least k(m − 1) edges between different parts. (2) Nash-Williams' arboricity theorem: the edges can be covered by k forests if and only if every nonempty vertex set S spans at most k(|S| − 1) edges. (3) The corollary that every 2k-edge-connected graph has k edge-disjoint spanning trees. Mathlib has no matroid union theorem and no graphic matroid; the proofs are direct edge-exchange arguments.

**Sources.**

* C. St. J. A. Nash-Williams, *Edge-Disjoint Spanning Trees of Finite Graphs*, Journal of the London Mathematical Society s1-36 (1961), 445–450. [doi:10.1112/jlms/s1-36.1.445](https://doi.org/10.1112/jlms/s1-36.1.445)
* W. T. Tutte, *On the Problem of Decomposing a Graph into n Connected Factors*, Journal of the London Mathematical Society s1-36 (1961), 221–230. [doi:10.1112/jlms/s1-36.1.221](https://doi.org/10.1112/jlms/s1-36.1.221)
* C. St. J. A. Nash-Williams, *Decomposition of Finite Graphs Into Forests*, Journal of the London Mathematical Society s1-39 (1964), 12. [doi:10.1112/jlms/s1-39.1.12](https://doi.org/10.1112/jlms/s1-39.1.12)

<details><summary>Background references</summary>

* B. Chen, M. Matsumoto, J. Wang, Z. Zhang, J. Zhang, *A short proof of Nash-Williams' theorem for the arboricity of a graph*, Graphs and Combinatorics 10 (1994), 27–28. [doi:10.1007/BF01202467](https://doi.org/10.1007/BF01202467)
* Reinhard Diestel, *Graph Theory*, Graduate Texts in Mathematics 173, 5th edition, Springer (2017), Section 2.4 (Theorem 2.4.1 and its proof). [doi:10.1007/978-3-662-53622-3](https://doi.org/10.1007/978-3-662-53622-3)

</details>

## Fractional triangle decompositions of dense tripartite graphs

Palomar: [PALOMAR-2026-10-30-000008](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-30-000008&version=1) (version 1) · code: [jtraverso/fractional-triangle-decompositions-tripartite @ d233113](https://github.com/jtraverso/fractional-triangle-decompositions-tripartite/tree/d2331132eac8b9c9c1891ba14162745d567ebfdb) · [archived copy](https://github.com/PalomarArchive/jtraverso--fractional-triangle-decompositions-tripartite--1b438fcdd323/tree/palomar/PALOMAR-2026-10-30-000008-v1/d2331132eac8b9c9c1891ba14162745d567ebfdb)

**What is proved.** A Lean 4 / Mathlib formalization of the main results of Allsop, Bowtell, Lesgourgues and Petrova, "Improved bounds on completion of partial Latin squares" (arXiv:2609.37877, 2026): there is η > 0 (here η = 1/20000) such that every K₃-divisible spanning subgraph of K_{n,n,n} with minimum partite degree at least (0.769 − η)n has a fractional triangle decomposition (Theorem 1.3). Also formalized: the Farkas characterization (Lemma 2.1); the reduction to triangle-covered, balanced, untied and nonzero edge weightings (Proposition 3.1, Corollary 3.5), with Lemma 3.4 proved through an integral maximum flow; the non-uniform proportional discharging (Definition 4.1) and its two estimates (Propositions 4.2 and 4.3); and the numerical inequality g_d ≥ 1 for the article's piecewise-linear f (Proposition 4.4). The two-variable inequalities of Proposition 4.4, which the article settles by numerical minimisation, are proved exactly by Bernstein certificates checked in Lean. Not formalized: the article's Corollary 1.4 (completion of partial Latin squares), which also needs the fractional-to-exact transfer of Barber, Kühn, Lo, Osthus and Taylor for tripartite graphs.

**Sources.**

* Jack Allsop, Candida Bowtell, Thomas Lesgourgues, Kalina Petrova, *Improved bounds on completion of partial Latin squares*, arXiv:2609.37877v1 (30 September 2026), Theorem 1.3, Lemma 2.1, Proposition 3.1, Corollary 3.5, Definition 4.1, Propositions 4.2, 4.3 and 4.4, and Appendix A. [free full text](https://arxiv.org/pdf/2609.37877) (arXiv)

## Fractional clique decompositions of dense partite graphs

Palomar: [PALOMAR-2026-11-03-000019](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-03-000019&version=1) (version 1) · code: [jtraverso/montgomery-fractional-clique-decompositions @ c638d93](https://github.com/jtraverso/montgomery-fractional-clique-decompositions/tree/c638d93a5dd3fc3758c1c09c44672e2c3d6e3ba9) · [archived copy](https://github.com/PalomarArchive/jtraverso--montgomery-fractional-clique-decompositions--db620b60fa20/tree/palomar/PALOMAR-2026-11-03-000019-v1/c638d93a5dd3fc3758c1c09c44672e2c3d6e3ba9)

**What is proved.** A Lean 4 / Mathlib formalization of the main theorem of R. Montgomery, "Fractional clique decompositions of dense partite graphs" (arXiv:1603.01039; Combin. Probab. Comput. 26 (2017)): for r ≥ 3, every balanced K_r-divisible r-partite graph with parts of size n in which every vertex has at least (1 − 1/(10⁶r³))n neighbours in every other part has a fractional K_r-decomposition (Theorem 1.1); and its non-partite consequence: every graph on n vertices with minimum degree at least (1 − 1/(10⁶r³))n has a fractional K_r-decomposition. The whole proof is formalized: clique counts (Proposition 3.2, Lemma 3.3), the two gadgets (Lemmas 4.2, 4.3), the splitting lemma (Lemma 4.4), the moving lemmas (Lemmas 5.2, 5.3, 5.6) and the final averaging. Not formalized: Theorem 1.2 (integral decompositions), which also needs the fractional-to-exact transfer of Barber, Kühn, Lo, Osthus and Taylor.

**Sources.**

* Richard Montgomery, *Fractional clique decompositions of dense partite graphs*, arXiv:1603.01039v1 (3 March 2016), Theorem 1.1, the non-partite consequence in the introduction, Proposition 3.2, Lemmas 3.3, 4.2, 4.3, 4.4, 5.2, 5.3 and 5.6. [free full text](https://arxiv.org/pdf/1603.01039) (arXiv)

## Triangle decompositions of dense tripartite graphs and completion of partial Latin squares

Palomar: [PALOMAR-2026-11-01-000005](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-01-000005&version=3) (version 3) · code: [jtraverso/triangle-decompositions-tripartite @ fd5c713](https://github.com/jtraverso/triangle-decompositions-tripartite/tree/fd5c713e00cc03454878cdfc3acd8a7c9b0c19de) · [archived copy](https://github.com/PalomarArchive/jtraverso--triangle-decompositions-tripartite--9560d1b43409/tree/palomar/PALOMAR-2026-11-01-000005-v3/fd5c713e00cc03454878cdfc3acd8a7c9b0c19de)

**What is proved.** A Lean 4 / Mathlib formalization of Corollary 1.6 for r = 3 of Barber, Kühn, Lo, Osthus and Taylor, "Clique decompositions of multipartite graphs and completion of Latin squares" (J. Combin. Theory Ser. A 151 (2017), arXiv:1603.01043): fractional triangle decompositions above a threshold give triangle decompositions above the same threshold. Precisely: if δ ≥ 3/4 and, for every ε > 0, every K₃-divisible tripartite graph with three parts of size n ≥ n₀(ε) and minimum partite degree at least (δ + ε)n has a fractional triangle decomposition, then for every ε > 0 there is n₀ such that every K₃-divisible tripartite graph with parts of size n ≥ n₀ and minimum partite degree at least (δ + ε)n has a triangle decomposition (BKLOT2017.corollary_1_6). The hypothesis δ ≥ 3/4 is an extra assumption of the Lean statement: the article does not need it because the fractional threshold is known to be at least 3/4, which is not formalized here. Combined with the fractional bound of Allsop, Bowtell, Lesgourgues and Petrova (pinned entry PALOMAR-2026-10-30-000008), this gives the unconditional statement with threshold 0.769 − 1/20000 (BKLOT2017.corollary_1_6_ablp). The proof follows the iterative absorption of the article (absorbers, vortex of partitions with random reserves, cover-down, balancing graph, assembly) but replaces the regularity-based Section 8 by a route through the fractional threshold and the Haxell–Rödl transfer. Version 2 adds Theorem 1.4 and Corollary 3.2 for r = 3, the completion of partial Latin squares: for every ε > 0 and all large n, every partial Latin square of order n in which every row, every column and every symbol is used at most (1 − δ − ε)n times extends to a Latin square, above the fractional threshold δ ≥ 3/4 (BKLOT2017.theorem_1_4, from Cor16 δ by BKLOT2017.corollary_3_2) and unconditionally with 1 − δ = 0.231 + 1/20000 (BKLOT2017.theorem_1_4_ablp).

**Sources.**

* Ben Barber, Daniela Kühn, Allan Lo, Deryk Osthus, Amelia Taylor, *Clique decompositions of multipartite graphs and completion of Latin squares*, J. Combin. Theory Ser. A 151 (2017) 146–201; arXiv:1603.01043v2. Corollary 1.6 for r = 3, proved through Theorem 1.1 and Sections 5–11 (Lemmas 6.6, 7.2, 8.1, 9.1, 10.1, 11.1, 11.2, Corollaries 7.5 and 9.4) specialised to triangles. [doi:10.1016/j.jcta.2017.04.005](https://doi.org/10.1016/j.jcta.2017.04.005) · [free full text](https://arxiv.org/pdf/1603.01043) (arXiv)

<details><summary>Background references</summary>

* Jack Allsop, Candida Bowtell, Thomas Lesgourgues, Kalina Petrova, *Improved bounds on completion of partial Latin squares*, arXiv:2609.37877v1 (30 September 2026), Theorem 1.3. [free full text](https://arxiv.org/pdf/2609.37877) (arXiv)

</details>

## Triangle decompositions of typical graphs of fixed density (Keevash, Counting designs, Theorem 2.1, weaker form)

Palomar: [PALOMAR-2026-11-06-000011](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-06-000011&version=1) (version 1) · code: [jtraverso/keevash-typical-triangle-decompositions @ 6eb072d](https://github.com/jtraverso/keevash-typical-triangle-decompositions/tree/6eb072d132ff300374286b314a4ae7ef6512a8b4) · [archived copy](https://github.com/PalomarArchive/jtraverso--keevash-typical-triangle-decompositions--6ac21d20076b/tree/palomar/PALOMAR-2026-11-06-000011-v1/6eb072d132ff300374286b314a4ae7ef6512a8b4)

**What is proved.** A Lean 4 / Mathlib formalization of a weaker, fixed-density form of Theorem 2.1 of P. Keevash, Counting designs (J. Eur. Math. Soc. 20, 2018). density G is |E(G)| / C(n, 2); IsTypical G c h says that every nonempty set S of at most h vertices has (1 ± |S| c) d(G)^|S| n common neighbours; Tridivisible G says that every degree is even and 3 divides |E(G)|; IsTriangleDecomposition G D says that D is a family of triangles of G and every edge lies in exactly one of them. typical_triangle_decomposition: there is h such that for every d0 > 0 there are c0 > 0 and n0 such that every (c0, h)-typical tridivisible graph on n ≥ n0 vertices with density at least d0 has a triangle decomposition. This is weaker than the article in two ways: the density is bounded below by a fixed constant (the article allows d(G) > n^(-10^-7) with c < c0 d(G)^(10^6)), and the typicality is (c, h)-typicality for an absolute, not explicit, h (the article assumes c-typicality, which concerns only degrees and pairs). One statement.

**Sources.**

* Peter Keevash, *Counting designs*, Journal of the European Mathematical Society 20 (2018), 903–927; Theorem 2.1 (numbering of arXiv:1504.02909). [doi:10.4171/JEMS/779](https://doi.org/10.4171/JEMS/779) · [free full text](https://arxiv.org/pdf/1504.02909) (arXiv)

## Baranyai's theorem

Palomar: [PALOMAR-2026-11-06-000003](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-06-000003&version=1) (version 1) · code: [jtraverso/baranyai-theorem @ 0ff6d6f](https://github.com/jtraverso/baranyai-theorem/tree/0ff6d6f4005b0b68114e0b99e6d342742918b629) · [archived copy](https://github.com/PalomarArchive/jtraverso--baranyai-theorem--0fb5997ac7ea/tree/palomar/PALOMAR-2026-11-06-000003-v1/0ff6d6f4005b0b68114e0b99e6d342742918b629)

**What is proved.** A Lean 4 / Mathlib formalization of Baranyai's theorem: if k divides n, the k-subsets of an n-set can be partitioned into (n−1 choose k−1) parallel classes, each a partition of the set into n/k blocks of size k (a 1-factorization of the complete k-uniform hypergraph); and of Baranyai's rounding lemma: every real matrix can be rounded entrywise to floors or ceilings so that all row sums, column sums and the total are also rounded. The proof includes the integral max-flow theorem for integer capacities. Mathlib has neither result.

**Sources.**

* Zsolt Baranyai, *On the factorization of the complete uniform hypergraph*, Infinite and Finite Sets (Proc. Colloq. Keszthely, 1973), Colloq. Math. Soc. János Bolyai 10, North-Holland (1975), 91–108.

<details><summary>Background references</summary>

* J. H. van Lint, R. M. Wilson, *A Course in Combinatorics (2nd edition)*, Cambridge University Press (2001), Chapter 38. [doi:10.1017/CBO9780511987045](https://doi.org/10.1017/CBO9780511987045)
* L. R. Ford, D. R. Fulkerson, *Maximal flow through a network*, Canadian Journal of Mathematics 8 (1956), 399–404. [doi:10.4153/CJM-1956-045-5](https://doi.org/10.4153/CJM-1956-045-5) · [free full text](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/5D6E55D3B06C4F7B1043BC1D82D40764/S0008414X00036890a.pdf/div-class-title-maximal-flow-through-a-network-div.pdf)

</details>

## Triangle decompositions of two-dimensional simplicial complexes

Palomar: [PALOMAR-2026-11-28-000014](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-28-000014&version=2) (version 2) · code: [jtraverso/dlp-triangle-decompositions-lean @ 73bdcd7](https://github.com/jtraverso/dlp-triangle-decompositions-lean/tree/73bdcd7dd36c02062a86f8d7e1f771c8e376b34c) · [archived copy](https://github.com/PalomarArchive/jtraverso--dlp-triangle-decompositions-lean--35ce12a5d15d/tree/palomar/PALOMAR-2026-11-28-000014-v1/73bdcd7dd36c02062a86f8d7e1f771c8e376b34c)

**What is proved.** A Lean formalization of the fractional region, the fractional and integral Steiner triple system consequences, and the extremal constructions of Delcourt, Lesgourgues and Postle. The expanded interface also covers dual edge weights, density conventions, the fractional threshold lower bound, the preliminary density region, and the two-weight obstruction.

**Sources.**

* Michelle Delcourt, Thomas Lesgourgues, Luke Postle, *Triangle decompositions of two-dimensional simplicial complexes*, arXiv:2611.28360v1, Theorem 1.4, Corollaries 1.5 and 1.6, Propositions 1.7, 4.1 and 4.2, plus statements and consequences from Sections 1–4. [doi:10.48550/arXiv.2611.28360](https://doi.org/10.48550/arXiv.2611.28360) · [free full text](https://arxiv.org/pdf/2611.28360) (arXiv)
* Hyunwoo Lee, *Towards a high-dimensional Dirac's theorem*, arXiv:2310.15909v2, homogeneous case of the cover-down and absorption argument. [doi:10.48550/arXiv.2310.15909](https://doi.org/10.48550/arXiv.2310.15909) · [free full text](https://arxiv.org/pdf/2310.15909) (arXiv)
* Bela Bollobas, Vladimir Nikiforov, *Books in graphs*, Corollary 2, the book bound due to Edwards. [doi:10.48550/arXiv.math/0405080](https://doi.org/10.48550/arXiv.math/0405080) · [free full text](https://www.sciencedirect.com/science/article/pii/S019566980400037X/pdf)

## Linear arboricity of complete graphs, complete bipartite graphs and forests (Akiyama–Exoo–Harary 1980)

Palomar: [PALOMAR-2026-11-29-000141](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-29-000141&version=2) (version 2) · code: [jtraverso/linear-arboricity-dense @ 54c9a91](https://github.com/jtraverso/linear-arboricity-dense/tree/54c9a911693e1de41caf5ab8ec8fff21b8eef566) · [archived copy](https://github.com/PalomarArchive/jtraverso--linear-arboricity-dense--a725f34d10bf/tree/palomar/PALOMAR-2026-11-29-000141-v1/54c9a911693e1de41caf5ab8ec8fff21b8eef566)

**What is proved.** A Lean 4 / Mathlib formalization of Section 2 of Akiyama–Exoo–Harary, Covering and packing in graphs III (Math. Slovaca 1980), with the dense cases of the Linear Arboricity Conjecture la(G) ≤ ⌈(Δ+1)/2⌉ that follow. A linear forest is an acyclic graph of maximum degree at most two (LinArb.IsLinearForest); la(G) (LinArb.linearArboricity) is the least k such that G is the edge-disjoint union of k linear forests. Proved: la(K_n) = ⌈n/2⌉ for n ≥ 2 (Theorem 4, from Walecki's decomposition of K_{2r} into r Hamiltonian paths, imported from PALOMAR-2026-11-08-000007); la(K_{m,n}) = ⌈(m + δ_{mn})/2⌉ for m ≥ n ≥ 1 (Theorem 5, by the zig-zag Hamiltonian cycles of K_{m,m} on ZMod m); la(F) = ⌈Δ(F)/2⌉ for every finite forest F (Theorem 3, stated there for trees; proved by leaf induction); Δ ≤ 2 la(G) for every finite graph; the conjecture for graphs on n vertices with Δ ≥ 2⌈n/2⌉ − 2; and, for bipartite graphs whose two sides have at most Δ vertices, la(G) ≤ ⌈(Δ+1)/2⌉, with la(G) = ⌈Δ/2⌉ when one side has fewer than Δ vertices. Version 2 adds the conjecture with equality for dense even-regular graphs: for every ε > 0 and n large, a D-regular graph with D ≥ (1/2 + ε)n and D even has la(G) = D/2 + 1 (LinArb.linearArboricity_of_dense_even_regular), from the Hamilton decompositions of dense regular graphs of jtraverso/dense-hamilton-decompositions (one edge is removed from each Hamilton cycle, the removed edges being chosen greedily to form one more linear forest). Version 2 also measures degrees in IsLinearForest by Set.encard and defines linearArboricity only for finite vertex types, so that both definitions mean what they say on infinite types too. Eight statements; three definitions.

**Sources.**

* Jin Akiyama, Geoffrey Exoo, Frank Harary, *Covering and packing in graphs III: Cyclic and acyclic invariants*, Mathematica Slovaca 30 (1980), no. 4, 405–417; http://dml.cz/dmlcz/136252.

<details><summary>Background references</summary>

* Jin Akiyama, Geoffrey Exoo, Frank Harary, *Covering and packing in graphs IV: Linear arboricity*, Networks 11 (1981), 69–72. [doi:10.1002/net.3230110108](https://doi.org/10.1002/net.3230110108)

</details>

## Lovász (1968): every graph decomposes into at most ⌊n/2⌋ paths and cycles

Palomar: [PALOMAR-2026-12-19-000316](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-19-000316&version=1) (version 1) · code: [jtraverso/lovasz-paths-cycles @ b406f19](https://github.com/jtraverso/lovasz-paths-cycles/tree/b406f19b01ca052abcf431554708108dc4c2e81d) · [archived copy](https://github.com/PalomarArchive/jtraverso--lovasz-paths-cycles--b90ea69eb074/tree/palomar/PALOMAR-2026-12-19-000316-v1/b406f19b01ca052abcf431554708108dc4c2e81d)

**What is proved.** Lovász's theorem on covering graphs by paths and cycles, for finite simple graphs G : SimpleGraph V with [Fintype V] (V in any universe, n = Fintype.card V, n = 0 allowed), and its sharpness. The statements use one definition made here, LovaszPC.IsPathCycleDecomposition G paths cycles (Mathlib only): paths is a list of walks (u, v, p : G.Walk u v) with p.IsPath and p.length ≠ 0, cycles a list of closed walks (u, c : G.Walk u u) with c.IsCycle, the concatenated list of their edges has no duplicates, and an edge e lies in G.edgeSet exactly when it lies in that list; so every edge of G is traversed exactly once by exactly one walk. "/ 2" is natural division, i.e. ⌊·/2⌋. (1) LovaszPC.lovasz_paths_cycles: every G has such a decomposition with paths.length + cycles.length ≤ n / 2. (2) LovaszPC.lovasz_paths_cycles_nonIsolated: assuming [DecidableRel G.Adj], the same with the bound m / 2, m = #{v | 0 < G.degree v} the number of non-isolated vertices. (3) LovaszPC.lovasz_odd_degree_paths: assuming [DecidableRel G.Adj] and that G.degree v is odd for every vertex v (in particular no isolated vertices), G has such a decomposition with cycles = [] and at most n / 2 paths. (4) LovaszPC.complete_graph_card_le: for every n : ℕ (including 0 and 1), every such decomposition of the complete graph ⊤ : SimpleGraph (Fin n) has paths.length + cycles.length ≥ n / 2, so the bound in (1) is attained for every n. Proof of (1)-(2) by induction on the number of vertices of positive even degree, built on the registered entry PALOMAR-2026-12-05-000070 (lake dependency, nothing copied): its lovasz_indep_even gives the case where these vertices are pairwise non-adjacent, and its universal_star_absorb_paths_cycles absorbs, at a vertex a of positive even degree, the star of edges from a to its neighbours of positive even degree, after the cycles of the inductive decomposition are set aside. (3) is that entry's lovasz_at_most_single_even. (4) counts edges: a simple path has at most n − 1 edges, a simple cycle at most n, and K_n has n(n − 1)/2.

**Sources.**

* László Lovász, *On covering of graphs*, Theory of Graphs (Proc. Colloq. Tihany, 1966), P. Erdős and G. Katona (eds.), Academic Press, New York, 1968, pp. 231–236. Main theorem (paths and cycles) and its corollary for graphs whose vertices all have odd degree.

<details><summary>Background references</summary>

* António Girão, Bertille Granet, Daniela Kühn, Deryk Osthus, *Path and cycle decompositions of dense graphs*, Section 1.1, Theorem 1.1 (statement of Lovász's theorem) and the remarks on Gallai's conjecture. [free full text](https://arxiv.org/pdf/1911.05501) (arXiv)

</details>

## Clique decompositions of multipartite graphs and completion of mutually orthogonal Latin squares

Palomar: [PALOMAR-2026-12-04-000008](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-04-000008&version=1) (version 1) · code: [jtraverso/multipartite-clique-decompositions @ 9151e9d](https://github.com/jtraverso/multipartite-clique-decompositions/tree/9151e9d6aedda016cecd0919cba8ca103e4c724e) · [archived copy](https://github.com/PalomarArchive/jtraverso--multipartite-clique-decompositions--adb84ce28569/tree/palomar/PALOMAR-2026-12-04-000008-v1/9151e9d6aedda016cecd0919cba8ca103e4c724e)

**What is proved.** A Lean 4 / Mathlib formalization, for every r ≥ 3, of the main results of Barber, Kühn, Lo, Osthus and Taylor, "Clique decompositions of multipartite graphs and completion of Latin squares" (J. Combin. Theory Ser. A 151 (2017), arXiv:1603.01043), with one restriction: Theorem 1.1 and Corollary 1.6 are proved under the extra density hypothesis 1 − 1/(16 r) ≤ δ (the article's optimal range reaches down to 1 − 1/(r+1)). Proved: (1) Proposition 3.1 for every r ≥ 3 (proposition_3_1: for t ≥ 1 and n = (r − 1)(r + 1)t a K_r-divisible r-partite graph with parts of size n and all partite degrees (1 − 1/(r+1))n − 1 with no K_r-decomposition and no fractional one; hence the fractional and exact thresholds are at least 1 − 1/(r+1) and the η-approximate threshold is at least 1 − 1/(r+1) − η for 0 < η ≤ 1). (2) Theorem 1.1 (theorem_1_1): for r ≥ 3, 1 − 1/(16 r) ≤ δ and ε > 0 there is η > 0 such that, if δ is above the η-approximate K_r-decomposition threshold, every large K_r-divisible r-partite graph with parts of size n and minimum partite degree at least (δ + ε)n has a K_r-decomposition. (3) Theorem 1.5 in threshold form (approxThresholdLE_of_fracThresholdLE): for r ≥ 3, if δ is above the fractional K_r-decomposition threshold then δ is above the η-approximate threshold for every η > 0; the proof is regularity-free (fractional decompositions of balanced samples of a fixed size, averaged over all samples and rounded by a weighted nibble). (4) Corollary 1.6 (corollary_1_6) for r ≥ 3 and 1 − 1/(16 r) ≤ δ: if δ is above the fractional threshold, then for every ε > 0 every large K_r-divisible r-partite graph with minimum partite degree at least (δ + ε)n has a K_r-decomposition; for r = 3 with no restriction on δ (corollary_1_6_three). (5) Theorem 1.2 (ii) with an ε margin (theorem_1_2_ii): for r ≥ 3 and every ε > 0, every large K_r-divisible r-partite graph with parts of size n and minimum partite degree at least (1 − 1/(10⁶ r³) + ε)n has a K_r-decomposition, from Montgomery's fractional bound (fracThresholdLE_montgomery, through the registered entry). (6) Theorem 1.4 (theorem_1_4): for k ≥ 1 and every ε > 0, for all large n every sequence of k mutually orthogonal partial Latin squares of order n in which every row and column has at most (9/(10⁷ (k+2)³) − ε)n non-empty cells and every coloured symbol is used at most that many times extends to k mutually orthogonal Latin squares; also the Section 3.2 reduction and Corollary 3.2 conditional on Corollary 1.6 (molsCompletable_of_cor16, corollary_3_2, corollary_3_2_full, theorem_1_4_of_cor16, and the forms from approximate decompositions), and for r = 3 completion above the fractional threshold and with usage below 0.231 + 1/20000. Not covered: Theorem 1.1 and Corollary 1.6 in the range 1 − 1/(r+1) ≤ δ < 1 − 1/(16 r) for r ≥ 4 (they need the multipartite Hajnal–Szemerédi theorem, Theorem 6.2), Theorem 1.2 (ii) exactly at 1 − 1/(10⁶ r³) without the ε margin, Theorem 1.2 (i), and Conjecture 1.3.

**Sources.**

* Ben Barber, Daniela Kühn, Allan Lo, Deryk Osthus, Amelia Taylor, *Clique decompositions of multipartite graphs and completion of Latin squares*, J. Combin. Theory Ser. A 151 (2017) 146–201; arXiv:1603.01043v2. Theorem 1.1 (Sections 5–11), Theorem 1.2 (ii), Theorem 1.4, Theorem 1.5, Proposition 3.1, Corollary 1.6, Section 3.2 (Corollary 3.2). [doi:10.1016/j.jcta.2017.04.005](https://doi.org/10.1016/j.jcta.2017.04.005) · [free full text](https://arxiv.org/pdf/1603.01043) (arXiv)

[← Back to the list](../README.md)
