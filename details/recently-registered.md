# Recently registered: details

[← Back to the list](../README.md)

## Keevash, The existence of designs II: a counterexample to the symmetric octahedral decomposition lemma (Lemma 5.4, oct:lattice)

Palomar: [PALOMAR-2026-11-29-000097](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-29-000097&version=1) (version 1) · code: [jtraverso/keevash-designs-ii-oct-lattice-counterexample @ 8e766a1](https://github.com/jtraverso/keevash-designs-ii-oct-lattice-counterexample/tree/8e766a19c1bb9a79a2d42d31058e9b6ec72b56ed) · [archived copy](https://github.com/PalomarArchive/jtraverso--keevash-designs-ii-oct-lattice-counterexample--5428e4f406d9/tree/palomar/PALOMAR-2026-11-29-000097-v1/8e766a19c1bb9a79a2d42d31058e9b6ec72b56ed)

**What is proved.** A Lean 4 / Mathlib proof that Lemma 5.4 (label oct:lattice) of P. Keevash, "The existence of designs II" (arXiv:1802.05900v1), is false as stated. The lemma says: if Φ is an (ω,s)-extendable Σ-adapted R-complex, B ⊆ R with |B| = r, s = 3r², n = |V(Φ)| > n₀(r,G) and ω > n^(−1/2), H is a symmetric subgroup of G^(Σ^B) for a finite abelian group G, and J ∈ H^(Φ_B) is symmetric and null, then J = ∂Ψ = Σ_{ψ*} χ(Ψ_{ψ*},ψ*) for some Ψ ∈ H^(O^B(Φ)), where χ(v,ψ*)_{ψ*ψτ} = s(ψ)·vτ for ψ ∈ O^B_B, τ ∈ Σ^B_B. The Lean theorem DesignsII.oct_lattice_sym_false states: for every n₀ there is n ≥ n₀ such that, for R = B = Fin 2 (r = 2, s = 12), Σ = Sym(Fin 2), G = ZMod 2, H = the diagonal subgroup of G^Σ and Φ = the complete [2]-complex on Fin n (all injective labelled maps), Φ is Σ-adapted, (2^(−24),12)-extendable (Definition 2.9 of the paper, as in the dependency), |V(Φ)| = n, n^(−1/2) < 2^(−24), H is symmetric, and the conclusion of the lemma (with B = R) fails: there is a symmetric null J ∈ H^(Φ_R) that is not ∂Ψ for any Ψ ∈ H^(O^R(Φ)). The vector J is the constant 1 on the six ordered pairs of distinct vertices among 0, 1, 2 (a triangle); the linear functional ℓ(K) = Σ_{a<b} (K_{(a,b)})_{id} ∈ ZMod 2 vanishes on χ(v,ψ*) for every v ∈ H and every Φ-embedding ψ* of O^R (a 4-cycle, whose four edges are each counted once), while ℓ(J) = 3 = 1. Remarks that are not part of the formal statement: the same functional, read modulo 2, shows that the lemma also fails for G = ℤ with H = ℤ·(1,−1) (J the circulation of a triangle), which is outside the paper's finiteness assumption on G but torsion-free like the group ℤ^D for which the paper invokes the lemma (in the proof of Lemma lattice:null of Section 5.2, with H spanned by the type vectors of a vector system). Theorem 3.1 of the paper assumes that its vector system is elementary; neither example is of that form (ℤ/2 is not ℤ^D, and ℤ·(1,−1) is spanned by the two type vectors ±(1,−1), which an elementary system cannot both have). This entry makes no claim about Lemma lattice:null, Theorem 3.1 or the headline theorems. Mathlib does not contain this result.

**Sources.**

* Peter Keevash, *The existence of designs II*, arXiv:1802.05900v1 (the only version): Section 5.1, Definitions 5.1 (null) and 5.2 (symmetric characteristic vectors), Lemma 5.4 (oct:lattice); Definitions 2.9 (extendability), 2.14 (adapted), 2.29 (the action on G^(Σ^B)) and 2.33 (symmetric). [free full text](https://arxiv.org/pdf/1802.05900) (arXiv)

## The Hilton–Hind theorem: the total colouring conjecture for graphs with Δ ≥ (3/4)|V|

Palomar: [PALOMAR-2026-11-29-000113](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-29-000113&version=1) (version 1) · code: [jtraverso/hilton-hind-total-colouring @ 153c486](https://github.com/jtraverso/hilton-hind-total-colouring/tree/153c4865f534bff22ad748a789f3b7d9db657648) · [archived copy](https://github.com/PalomarArchive/jtraverso--hilton-hind-total-colouring--c0b44b20f080/tree/palomar/PALOMAR-2026-11-29-000113-v1/153c4865f534bff22ad748a789f3b7d9db657648)

**What is proved.** A Lean 4 / Mathlib proof of the theorem of A. J. W. Hilton and H. R. Hind (1993): every finite simple graph G with 4Δ(G) ≥ 3|V(G)| has a total colouring with Δ(G) + 2 colours, i.e. a map on V ⊕ E(G) giving different colours to adjacent vertices, to distinct edges with a common endpoint, and to incident vertex–edge pairs (HiltonHind.hilton_hind, with the predicate TCCHigh.IsTotalColoring of the registered entry PALOMAR-2026-11-26-000023). The proof follows the structure of the paper: graphs with |V| ≤ Δ + 4 are covered by the registered entry (the Yap–Wang–Zhang theorem); a graph of even order receives an isolated vertex; in odd order the vertices of degree < Δ are first joined into a clique without changing Δ; a Hajnal–Szemerédi equitable colouring with Δ + 2 colours (registered entry PALOMAR-2026-10-13-000007) gives colour classes of one or two vertices; for each two-vertex class {x, y} a matching of the current graph minus {x, y} covering all but one vertex is chosen, and its edges with an endpoint of large degree are removed (Theorem 3.1); the colour sets of these matchings form a total set-colouring with multiplicities, which is extended edge by edge using fans and Kempe exchanges (the role of Lemma 2.4 and of the final argument of Section 3), and choosing one colour per edge gives the total colouring. Mathlib does not contain this result.

**Sources.**

* A. J. W. Hilton, H. R. Hind, *The total chromatic number of graphs having large maximum degree*, Discrete Mathematics 117 (1993) 127–140: Theorem 3.1 (odd order), Theorem 4.1 and the remark after it (even order), Lemmas 2.3 and 2.4. [doi:10.1016/0012-365X(93)90329-R](https://doi.org/10.1016/0012-365X(93)90329-R) · [free full text](https://doi.org/10.1016/0012-365x(93)90329-r)

## Linear arboricity of complete graphs, complete bipartite graphs and forests (Akiyama–Exoo–Harary 1980)

Palomar: [PALOMAR-2026-11-29-000141](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-29-000141&version=2) (version 2) · code: [jtraverso/linear-arboricity-dense @ 54c9a91](https://github.com/jtraverso/linear-arboricity-dense/tree/54c9a911693e1de41caf5ab8ec8fff21b8eef566) · [archived copy](https://github.com/PalomarArchive/jtraverso--linear-arboricity-dense--a725f34d10bf/tree/palomar/PALOMAR-2026-11-29-000141-v1/54c9a911693e1de41caf5ab8ec8fff21b8eef566)

**What is proved.** A Lean 4 / Mathlib formalization of Section 2 of Akiyama–Exoo–Harary, Covering and packing in graphs III (Math. Slovaca 1980), with the dense cases of the Linear Arboricity Conjecture la(G) ≤ ⌈(Δ+1)/2⌉ that follow. A linear forest is an acyclic graph of maximum degree at most two (LinArb.IsLinearForest); la(G) (LinArb.linearArboricity) is the least k such that G is the edge-disjoint union of k linear forests. Proved: la(K_n) = ⌈n/2⌉ for n ≥ 2 (Theorem 4, from Walecki's decomposition of K_{2r} into r Hamiltonian paths, imported from PALOMAR-2026-11-08-000007); la(K_{m,n}) = ⌈(m + δ_{mn})/2⌉ for m ≥ n ≥ 1 (Theorem 5, by the zig-zag Hamiltonian cycles of K_{m,m} on ZMod m); la(F) = ⌈Δ(F)/2⌉ for every finite forest F (Theorem 3, stated there for trees; proved by leaf induction); Δ ≤ 2 la(G) for every finite graph; the conjecture for graphs on n vertices with Δ ≥ 2⌈n/2⌉ − 2; and, for bipartite graphs whose two sides have at most Δ vertices, la(G) ≤ ⌈(Δ+1)/2⌉, with la(G) = ⌈Δ/2⌉ when one side has fewer than Δ vertices. Version 2 adds the conjecture with equality for dense even-regular graphs: for every ε > 0 and n large, a D-regular graph with D ≥ (1/2 + ε)n and D even has la(G) = D/2 + 1 (LinArb.linearArboricity_of_dense_even_regular), from the Hamilton decompositions of dense regular graphs of jtraverso/dense-hamilton-decompositions (one edge is removed from each Hamilton cycle, the removed edges being chosen greedily to form one more linear forest). Version 2 also measures degrees in IsLinearForest by Set.encard and defines linearArboricity only for finite vertex types, so that both definitions mean what they say on infinite types too. Eight statements; three definitions.

**Sources.**

* Jin Akiyama, Geoffrey Exoo, Frank Harary, *Covering and packing in graphs III: Cyclic and acyclic invariants*, Mathematica Slovaca 30 (1980), no. 4, 405–417; http://dml.cz/dmlcz/136252.

<details><summary>Background references</summary>

* Jin Akiyama, Geoffrey Exoo, Frank Harary, *Covering and packing in graphs IV: Linear arboricity*, Networks 11 (1981), 69–72. [doi:10.1002/net.3230110108](https://doi.org/10.1002/net.3230110108)

</details>

## The crossing lemma for good drawings (Ajtai–Chvátal–Newborn–Szemerédi, Leighton)

Palomar: [PALOMAR-2026-11-30-000006](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-30-000006&version=1) (version 1) · code: [jtraverso/crossing-lemma @ 66d15be](https://github.com/jtraverso/crossing-lemma/tree/66d15be51a9994a3e74fb55dab67e0b546bfa521) · [archived copy](https://github.com/PalomarArchive/jtraverso--crossing-lemma--4555f20b0e79/tree/palomar/PALOMAR-2026-11-30-000006-v1/66d15be51a9994a3e74fb55dab67e0b546bfa521)

**What is proved.** A Lean 4 / Mathlib proof of the crossing lemma: a good drawing of a finite simple graph with n vertices and e ≥ 4n edges has at least e³/(64 n²) crossings (CrossingLemma.crossing_lemma, stated as e³ ≤ 64 n² |X| for a drawing with crossing set X), together with the linear bound e ≤ 3n + |X| (CrossingLemma.card_edgeFinset_le) and, as a sanity check on the definitions, that a graph has a good drawing without crossings exactly when it is planar (CrossingLemma.isPlanar_iff_nonempty_goodDrawing). Drawings are combinatorial: a drawing of G is a set X of crossings with, for every dart, the ordered list of crossings along its edge (reversed for the reverse dart); its planarization replaces every crossing by a vertex; a good drawing is one in which every crossing lies on exactly two edges without a common endpoint, two edges cross at most once, and the planarization is planar. Planarity is the rotation-system definition of the registered entries PALOMAR-2026-10-15-000005 and PALOMAR-2026-10-15-000018 (a rotation system of genus zero), copied verbatim. The correspondence of these notions with drawings and embeddings in the plane (the Heffter–Edmonds–Ringel rotation principle, and the fact that a drawing with the minimum number of crossings is good) is classical and not formalized; the bounds are therefore statements about all combinatorial good drawings, and so about the crossing number defined as the least |X| over them. Mathlib does not contain these results.

**Sources.**

* M. Ajtai, V. Chvátal, M. M. Newborn, E. Szemerédi, *Crossing-free subgraphs*, Theory and Practice of Combinatorics, North-Holland Mathematics Studies 60 (1982) 9–12. [doi:10.1016/S0304-0208(08)73484-4](https://doi.org/10.1016/S0304-0208(08)73484-4)
* M. Aigner, G. M. Ziegler, *Proofs from THE BOOK*, Springer; chapter on the crossing number (the probabilistic proof attributed to Chazelle, Sharir and Welzl).

<details><summary>Background references</summary>

* F. T. Leighton, *Complexity Issues in VLSI*, MIT Press, 1983.

</details>

## The Frankl–Wilson theorems: modular restricted intersections and the chromatic number of ℝⁿ

Palomar: [PALOMAR-2026-11-30-000019](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-30-000019&version=1) (version 1) · code: [jtraverso/frankl-wilson @ 8d65d66](https://github.com/jtraverso/frankl-wilson/tree/8d65d661f0fb4e3839c3969e821aae8e6c66ca71) · [archived copy](https://github.com/PalomarArchive/jtraverso--frankl-wilson--37d425c71361/tree/palomar/PALOMAR-2026-11-30-000019-v1/8d65d661f0fb4e3839c3969e821aae8e6c66ca71)

**What is proved.** A Lean 4 / Mathlib formalization of two results of Frankl and Wilson (1981). The modular restricted-intersection theorem in its non-uniform form (FranklWilson.card_le_sum_choose_modular): if p is prime, L is a set of s residues mod p, every member of a family F of subsets of an n-element set has size not in L mod p and any two distinct members meet in a number of points lying in L mod p, then |F| ≤ ∑_{i ≤ s} C(n, i). The geometric consequence (FranklWilson.chromatic_bound): for every prime p, a colouring of ℝ^{4p−1} (EuclideanSpace ℝ (Fin (4p−1))) that gives different colours to points at distance 1 uses at least C(4p−1, 2p−1) / ∑_{i<p} C(4p−1, i) colours, stated as C(4p−1, 2p−1) ≤ m · ∑_{i<p} C(4p−1, i) for a colouring with m colours; this ratio grows exponentially in p. The case p = 2 gives at least 5 colours for ℝ⁷ (FranklWilson.five_le_of_seven). Mathlib does not contain these results.

**Sources.**

* P. Frankl, R. M. Wilson, *Intersection theorems with geometric consequences*, Combinatorica 1 (1981), no. 4, 357–368. [doi:10.1007/BF02579457](https://doi.org/10.1007/BF02579457)

## Hamilton decompositions of dense regular graphs (Kühn–Osthus)

Palomar: [PALOMAR-2026-11-30-000040](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-30-000040&version=1) (version 1) · code: [jtraverso/dense-hamilton-decompositions @ 7243fec](https://github.com/jtraverso/dense-hamilton-decompositions/tree/7243fec7887727e79d09ef3c87530e99556430e1) · [archived copy](https://github.com/PalomarArchive/jtraverso--dense-hamilton-decompositions--edb6d9068083/tree/palomar/PALOMAR-2026-11-30-000040-v1/7243fec7887727e79d09ef3c87530e99556430e1)

**What is proved.** A Lean 4 / Mathlib proof of the Hamilton decomposition conjecture of Nash-Williams above (1/2 + ε)n (Kühn–Osthus, JCTB 2014, Theorem 1.2): for every ε > 0 there is N such that every D-regular simple graph G on n ≥ N vertices with D ≥ (1/2 + ε)n decomposes into D/2 Hamilton cycles if D is even, and has a perfect matching M such that G − M decomposes into (D−1)/2 Hamilton cycles if D is odd (DenseHamDecomp.hamilton_decomposition_of_dense). A Hamilton decomposition into k cycles (HamiltonDecomposition G k) is a family of k subgraphs of G, each 2-regular and with a spanning cycle, such that every edge of G lies in exactly one of them; this definition and HasSpanningCycle are those of the registered entry PALOMAR-2026-11-22-000032, repeated verbatim in the Challenge. The proof shows that graphs of minimum degree (1/2 + ε)n are robust expanders and applies the Hamilton decomposition theorem for even-regular robust expanders proved in that entry, after removing a perfect matching when D is odd. N is not computed. Mathlib does not contain this result.

**Sources.**

* D. Kühn, D. Osthus, *Hamilton decompositions of regular expanders: applications*, Journal of Combinatorial Theory, Series B 104 (2014) 1–27, Theorem 1.2. [doi:10.1016/j.jctb.2013.10.006](https://doi.org/10.1016/j.jctb.2013.10.006) · [free full text](https://doi.org/10.1016/j.jctb.2013.10.006)

<details><summary>Background references</summary>

* B. Csaba, D. Kühn, A. Lo, D. Osthus, A. Treglown, *Proof of the 1-factorization and Hamilton decomposition conjectures*, Memoirs of the American Mathematical Society 244 (2016), no. 1154; Theorem 1.3.4 and Proposition 1.3.6. [doi:10.1090/memo/1154](https://doi.org/10.1090/memo/1154) · [free full text](https://www.ams.org/memo/1154/memo1154.pdf)

</details>

## Linear arboricity of complete graphs, complete bipartite graphs and forests (Akiyama–Exoo–Harary 1980)

Palomar: [PALOMAR-2026-11-29-000141](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-29-000141&version=2) (version 2) · code: [jtraverso/linear-arboricity-dense @ 54c9a91](https://github.com/jtraverso/linear-arboricity-dense/tree/54c9a911693e1de41caf5ab8ec8fff21b8eef566) · [archived copy](https://github.com/PalomarArchive/jtraverso--linear-arboricity-dense--a725f34d10bf/tree/palomar/PALOMAR-2026-11-29-000141-v1/54c9a911693e1de41caf5ab8ec8fff21b8eef566)

**What is proved.** A Lean 4 / Mathlib formalization of Section 2 of Akiyama–Exoo–Harary, Covering and packing in graphs III (Math. Slovaca 1980), with the dense cases of the Linear Arboricity Conjecture la(G) ≤ ⌈(Δ+1)/2⌉ that follow. A linear forest is an acyclic graph of maximum degree at most two (LinArb.IsLinearForest); la(G) (LinArb.linearArboricity) is the least k such that G is the edge-disjoint union of k linear forests. Proved: la(K_n) = ⌈n/2⌉ for n ≥ 2 (Theorem 4, from Walecki's decomposition of K_{2r} into r Hamiltonian paths, imported from PALOMAR-2026-11-08-000007); la(K_{m,n}) = ⌈(m + δ_{mn})/2⌉ for m ≥ n ≥ 1 (Theorem 5, by the zig-zag Hamiltonian cycles of K_{m,m} on ZMod m); la(F) = ⌈Δ(F)/2⌉ for every finite forest F (Theorem 3, stated there for trees; proved by leaf induction); Δ ≤ 2 la(G) for every finite graph; the conjecture for graphs on n vertices with Δ ≥ 2⌈n/2⌉ − 2; and, for bipartite graphs whose two sides have at most Δ vertices, la(G) ≤ ⌈(Δ+1)/2⌉, with la(G) = ⌈Δ/2⌉ when one side has fewer than Δ vertices. Version 2 adds the conjecture with equality for dense even-regular graphs: for every ε > 0 and n large, a D-regular graph with D ≥ (1/2 + ε)n and D even has la(G) = D/2 + 1 (LinArb.linearArboricity_of_dense_even_regular), from the Hamilton decompositions of dense regular graphs of jtraverso/dense-hamilton-decompositions (one edge is removed from each Hamilton cycle, the removed edges being chosen greedily to form one more linear forest). Version 2 also measures degrees in IsLinearForest by Set.encard and defines linearArboricity only for finite vertex types, so that both definitions mean what they say on infinite types too. Eight statements; three definitions.

**Sources.**

* Jin Akiyama, Geoffrey Exoo, Frank Harary, *Covering and packing in graphs III: Cyclic and acyclic invariants*, Mathematica Slovaca 30 (1980), no. 4, 405–417; http://dml.cz/dmlcz/136252.

<details><summary>Background references</summary>

* Jin Akiyama, Geoffrey Exoo, Frank Harary, *Covering and packing in graphs IV: Linear arboricity*, Networks 11 (1981), 69–72. [doi:10.1002/net.3230110108](https://doi.org/10.1002/net.3230110108)

</details>

## The Johansson–Molloy theorem: list colouring triangle-free graphs with (1 + ε) Δ / ln Δ colours

Palomar: [PALOMAR-2026-12-03-000027](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-03-000027&version=1) (version 1) · code: [jtraverso/johansson-molloy-list-colouring @ 493322d](https://github.com/jtraverso/johansson-molloy-list-colouring/tree/493322d1003bc30854e23e846bff7eeb7ddc05ac) · [archived copy](https://github.com/PalomarArchive/jtraverso--johansson-molloy-list-colouring--fefc6addb47f/tree/palomar/PALOMAR-2026-12-03-000027-v1/493322d1003bc30854e23e846bff7eeb7ddc05ac)

**What is proved.** A Lean 4 / Mathlib proof of Molloy's theorem (The list chromatic number of graphs with small clique number, JCTB 2019, Theorem 1) for list colouring: for every ε > 0 there is Δ₀ such that for every Δ ≥ Δ₀, every finite triangle-free graph whose degrees are all at most Δ can be properly coloured from any lists of at least (1 + ε) Δ / ln Δ colours (list_colouring), with the explicit threshold Δ ≥ (1000/a²)^(1/a), a = ε/(4(1+ε)), for 0 < ε ≤ 1 (list_colouring_explicit); consequences for G.Colorable and G.chromaticNumber (colorable, chromaticNumber_le). The proof follows Bernshteyn's Local Lemma version of Molloy's argument (The Johansson–Molloy theorem for DP-coloring, Section 3, list-colouring case): a uniformly random proper partial colouring analysed with a lopsided Local Lemma on a finite uniform sample space (proved here, no independence needed), the conditional independence of the colours on a neighbourhood given the rest (triangle-freeness), Molloy's coupon-collector lemma (convexity, a negative-correlation Chernoff lower tail proved by exposing one coordinate at a time, and a degree tail from E[2^D · 1(c survives)] = 1), and the finishing Local Lemma step with colour degrees at most ℓ/16. Finite product spaces come from the registered EGJ entry (PALOMAR-2026-10-17-000004) through a pinned lake dependency.

**Sources.**

* Michael Molloy, *The list chromatic number of graphs with small clique number*, Journal of Combinatorial Theory, Series B 134 (2019) 264–284; Theorem 1. [free full text](https://arxiv.org/pdf/1701.09133) (arXiv)
* Anton Bernshteyn, *The Johansson–Molloy theorem for DP-coloring*, Random Structures & Algorithms 54 (2019) 653–664; Section 3 (Lemmas 3.1–3.6, appendix), list-colouring case. [free full text](https://arxiv.org/pdf/1708.03843) (arXiv)

## Hamilton cycles in dense vertex-transitive graphs (Christofides–Hladký–Máthé 2014)

Palomar: [PALOMAR-2026-12-03-000045](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-03-000045&version=1) (version 1) · code: [jtraverso/dense-vertex-transitive-hamiltonicity @ ec4ba5d](https://github.com/jtraverso/dense-vertex-transitive-hamiltonicity/tree/ec4ba5d3c380d73889c17dfc35a397427718756b) · [archived copy](https://github.com/PalomarArchive/jtraverso--dense-vertex-transitive-hamiltonicity--107d01b984fd/tree/palomar/PALOMAR-2026-12-03-000045-v1/ec4ba5d3c380d73889c17dfc35a397427718756b)

**What is proved.** A Lean 4 / Mathlib formalization of the existence statement of Theorem 2 of Christofides, Hladký and Máthé, Hamilton cycles in dense vertex-transitive graphs (J. Combin. Theory Ser. B 109 (2014) 34–72): for every real α > 0 there is N ≥ 3 such that every connected vertex-transitive finite simple graph on n ≥ N vertices with minimum degree at least αn is Hamiltonian (DenseLovaszEngine.chm_dense_mathlib); as a corollary such graphs have a Hamilton path (DenseLovaszEngine.lovasz_dense_mathlib), the dense case of Lovász's question on Hamilton paths in vertex-transitive graphs. Vertex-transitivity is stated with explicit automorphisms (DenseLovasz.GlobalIslands.IsAut, DenseLovasz.GlobalIslands.Transitive); Hamiltonicity is Mathlib's SimpleGraph.IsHamiltonian and Walk.IsHamiltonian. The proof follows CHM's island and shrinking-intersection ideas (Theorem 8, Lemmas 9–12) with a fixed global cut budget: an automorphism-invariant partition into blocks that are linearly iron-connected; each block is either a robust expander or, via an invariant maximum cut, a balanced near-bipartite graph; spanning path systems inside the blocks come from the undirected and directed spanning-linkage theorems of PALOMAR-2026-11-22-000032 (imported as a pinned dependency, the bipartite case through a perfect-matching contraction), and are spliced along an Euler circuit of the block quotient using disjoint external edges. The polynomial-time algorithm of CHM is not formalized. Two statements; two definitions.

**Sources.**

* Demetres Christofides, Jan Hladký, András Máthé, *Hamilton cycles in dense vertex-transitive graphs*, Journal of Combinatorial Theory, Series B 109 (2014), 34–72; arXiv:1008.2193. [doi:10.1016/j.jctb.2014.05.001](https://doi.org/10.1016/j.jctb.2014.05.001) · [free full text](https://arxiv.org/pdf/1008.2193) (arXiv)

## Kostochka–Yancey: Ore's conjecture is almost true (edges of k-critical graphs, all k ≥ 4)

Palomar: [PALOMAR-2026-12-03-000046](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-03-000046&version=1) (version 1) · code: [jtraverso/kostochka-yancey-k-critical @ 1772998](https://github.com/jtraverso/kostochka-yancey-k-critical/tree/1772998defc1045f71670f17066c4ce052aba809) · [archived copy](https://github.com/PalomarArchive/jtraverso--kostochka-yancey-k-critical--fdfec8932a35/tree/palomar/PALOMAR-2026-12-03-000046-v1/1772998defc1045f71670f17066c4ce052aba809)

**What is proved.** A Lean 4 / Mathlib proof of Theorem 3 of A. V. Kostochka and M. Yancey, "Ore's conjecture is almost true" (J. Combin. Theory Ser. B 109 (2014)): for every k ≥ 4, every k-critical graph G on n vertices has at least ⌈((k+1)(k-2)n - k(k-3)) / (2(k-1))⌉ edges (KYGeneralThm.kostochka_yancey; integer form kostochka_yancey_int). A graph is k-critical if it is not (k-1)-colourable but every proper subgraph (G.Subgraph different from ⊤) is (k-1)-colourable (KYGeneralThm.IsCritical). Also proved: the existence part of Theorem 5 (a graph all of whose nonempty vertex sets W satisfy (k-2)(k+1)|W| - 2(k-1)e(G[W]) > k(k-3) is (k-1)-colourable, KYGeneralThm.colorable_of_sparse) and the sharpness of the bound for n = k (K_k is k-critical and attains it, isCritical_top and top_attains). The proof follows the potential method of the paper: a minimal counterexample in the order "fewer edges, or as many edges and more pairs of vertices with equal closed neighbourhoods"; the graph Y(G,R,φ) and Claims 14, 15 and 17 (with Lemma 16); Claims 18, 20, 21; kernel-perfect orientations, Hall's theorem, Lemma 10 and Corollary 11; the cases k = 5 (Claims 24–29) and k ≥ 6 (Claims 30–36, discharging with rational charges). The case k = 4 is imported from the registered formalization of Kostochka–Yancey's "Ore's conjecture for k = 4" (PALOMAR-2026-10-13-000005, pinned lake dependency).

**Sources.**

* Alexandr V. Kostochka, Matthew Yancey, *Ore's conjecture is almost true*, J. Combin. Theory Ser. B 109 (2014) 73–101: Theorem 3, Theorem 5 (existence of the colouring), Sections 2–4 (Lemmas 8–10, Corollary 11, Claims 12–36), the case n = k of Theorem 37. [free full text](https://arxiv.org/pdf/1209.1050) (arXiv)

## Ivančo's theorem on light edges of graphs on orientable surfaces

Palomar: [PALOMAR-2026-12-03-000047](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-03-000047&version=1) (version 1) · code: [jtraverso/ivanco-light-edges @ 37d2a5c](https://github.com/jtraverso/ivanco-light-edges/tree/37d2a5c89e727af713c2d22b5c93fe36c859bc3a) · [archived copy](https://github.com/PalomarArchive/jtraverso--ivanco-light-edges--1203be63a325/tree/palomar/PALOMAR-2026-12-03-000047-v1/37d2a5c89e727af713c2d22b5c93fe36c859bc3a)

**What is proved.** A Lean 4 / Mathlib formalization of J. Ivančo's extension of Kotzig's light edge theorem to orientable surfaces, for finite simple graphs with combinatorial embeddings (rotation systems, as in the registered entries Kuratowski's theorem and Kotzig's theorem on light edges). The weight of an edge uv is deg u + deg v, and G embeds in the orientable surface of genus g when some rotation system has Euler defect at most 2g. A graph of minimum degree at least three that embeds in the orientable surface of genus g has an edge of weight at most max(2g + 13, 4g + 7), i.e. at most 2g + 13 for g ≤ 3 and at most 4g + 7 for g ≥ 3 (ivanco, ivanco_of_le_three, ivanco_of_three_le); if moreover it is triangle-free, it has an edge of weight at most 8 for g = 0 and at most 4g + 5 for g ≥ 1 (ivanco_triangleFree_planar, ivanco_triangleFree). Five statements. The case g = 0 of the first is Kotzig's theorem, imported from PALOMAR-2026-11-01-000023; the cases g ≥ 1 are proved by a new discharging argument on the rotation system.

**Sources.**

* Jaroslav Ivančo, *The weight of a graph*, Fourth Czechoslovakian Symposium on Combinatorics, Graphs and Complexity (Prachatice, 1990), Ann. Discrete Math. 51, North-Holland, Amsterdam, 1992, 113–116 (MR 1206252).

<details><summary>Background references</summary>

* Stanislav Jendroľ, Milan Tuhárský, *A Kotzig type theorem for non-orientable surfaces*, Math. Slovaca 56 (2006), no. 3, 245–253 (DML-CZ 130967): Theorems 1 and 3 (Ivančo's results), Section 6.

</details>

## Exact spanning path and cycle partitions in dense vertex-transitive graphs

Palomar: [PALOMAR-2026-12-03-000114](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-03-000114&version=1) (version 1) · code: [jtraverso/exact-spanning-partitions @ 8fc12cf](https://github.com/jtraverso/exact-spanning-partitions/tree/8fc12cf68eef164fbc8e6c527d8c42c9d50b51e5) · [archived copy](https://github.com/PalomarArchive/jtraverso--exact-spanning-partitions--0b4ee567bd11/tree/palomar/PALOMAR-2026-12-03-000114-v1/8fc12cf68eef164fbc8e6c527d8c42c9d50b51e5)

**What is proved.** In a connected vertex-transitive graph of degree at least αn, a block partition chosen before the faults and requests supports a spanning partition into paths and cycles of prescribed orders with prescribed path endpoints. Orders of at least the ceiling of Cα⁻⁶ suffice under a combined fault budget of cα³n, for absolute positive constants and 0 < α ≤ 1/2. In bipartite hosts the requests obey parity and balance conditions. The same partition supports rooted spanning subdivisions. Further declarations cover marked cycles, Hamiltonicity and obstructions.

**Sources.**

* Juan Pablo Traverso Gianini, *Exact spanning path and cycle partitions in dense vertex-transitive graphs*, Theorems 2.1 and 2.2, Proposition 2.3, Corollaries 2.4–2.8 and Observation 8.1. [doi:10.5281/zenodo.24787861](https://doi.org/10.5281/zenodo.24787861) · [free full text](https://doi.org/10.5281/zenodo.24787861) (Zenodo)

## The asymptotically sharp quarter threshold for the Overfull Conjecture

Palomar: [PALOMAR-2026-12-03-000115](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-03-000115&version=1) (version 1) · code: [jtraverso/overfull-criteria @ 973f29e](https://github.com/jtraverso/overfull-criteria/tree/973f29ef2af749d5231213466b90f2a05a8f749f) · [archived copy](https://github.com/PalomarArchive/jtraverso--overfull-criteria--2e39e1179caf/tree/palomar/PALOMAR-2026-12-03-000115-v1/973f29ef2af749d5231213466b90f2a05a8f749f)

**What is proved.** Lean formalization of Chen and Shan's edge-coloring theorem at maximum degree at least (1/4 + δ)n for sufficiently large simple graphs, together with an explicit family of counterexamples having no overfull subgraph and maximum-degree ratio tending to 1/4 from below.

**Sources.**

* Guantao Chen, Songling Shan, *An Asymptotically Sharp Form of the Overfull Conjecture*, Theorem 1.1, Proposition 6.1, and Corollary 6.2. [free full text](https://arxiv.org/pdf/2611.32763) (arXiv)

## Clique decompositions of multipartite graphs and completion of mutually orthogonal Latin squares

Palomar: [PALOMAR-2026-12-04-000008](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-04-000008&version=1) (version 1) · code: [jtraverso/multipartite-clique-decompositions @ 9151e9d](https://github.com/jtraverso/multipartite-clique-decompositions/tree/9151e9d6aedda016cecd0919cba8ca103e4c724e) · [archived copy](https://github.com/PalomarArchive/jtraverso--multipartite-clique-decompositions--adb84ce28569/tree/palomar/PALOMAR-2026-12-04-000008-v1/9151e9d6aedda016cecd0919cba8ca103e4c724e)

**What is proved.** A Lean 4 / Mathlib formalization, for every r ≥ 3, of the main results of Barber, Kühn, Lo, Osthus and Taylor, "Clique decompositions of multipartite graphs and completion of Latin squares" (J. Combin. Theory Ser. A 151 (2017), arXiv:1603.01043), with one restriction: Theorem 1.1 and Corollary 1.6 are proved under the extra density hypothesis 1 − 1/(16 r) ≤ δ (the article's optimal range reaches down to 1 − 1/(r+1)). Proved: (1) Proposition 3.1 for every r ≥ 3 (proposition_3_1: for t ≥ 1 and n = (r − 1)(r + 1)t a K_r-divisible r-partite graph with parts of size n and all partite degrees (1 − 1/(r+1))n − 1 with no K_r-decomposition and no fractional one; hence the fractional and exact thresholds are at least 1 − 1/(r+1) and the η-approximate threshold is at least 1 − 1/(r+1) − η for 0 < η ≤ 1). (2) Theorem 1.1 (theorem_1_1): for r ≥ 3, 1 − 1/(16 r) ≤ δ and ε > 0 there is η > 0 such that, if δ is above the η-approximate K_r-decomposition threshold, every large K_r-divisible r-partite graph with parts of size n and minimum partite degree at least (δ + ε)n has a K_r-decomposition. (3) Theorem 1.5 in threshold form (approxThresholdLE_of_fracThresholdLE): for r ≥ 3, if δ is above the fractional K_r-decomposition threshold then δ is above the η-approximate threshold for every η > 0; the proof is regularity-free (fractional decompositions of balanced samples of a fixed size, averaged over all samples and rounded by a weighted nibble). (4) Corollary 1.6 (corollary_1_6) for r ≥ 3 and 1 − 1/(16 r) ≤ δ: if δ is above the fractional threshold, then for every ε > 0 every large K_r-divisible r-partite graph with minimum partite degree at least (δ + ε)n has a K_r-decomposition; for r = 3 with no restriction on δ (corollary_1_6_three). (5) Theorem 1.2 (ii) with an ε margin (theorem_1_2_ii): for r ≥ 3 and every ε > 0, every large K_r-divisible r-partite graph with parts of size n and minimum partite degree at least (1 − 1/(10⁶ r³) + ε)n has a K_r-decomposition, from Montgomery's fractional bound (fracThresholdLE_montgomery, through the registered entry). (6) Theorem 1.4 (theorem_1_4): for k ≥ 1 and every ε > 0, for all large n every sequence of k mutually orthogonal partial Latin squares of order n in which every row and column has at most (9/(10⁷ (k+2)³) − ε)n non-empty cells and every coloured symbol is used at most that many times extends to k mutually orthogonal Latin squares; also the Section 3.2 reduction and Corollary 3.2 conditional on Corollary 1.6 (molsCompletable_of_cor16, corollary_3_2, corollary_3_2_full, theorem_1_4_of_cor16, and the forms from approximate decompositions), and for r = 3 completion above the fractional threshold and with usage below 0.231 + 1/20000. Not covered: Theorem 1.1 and Corollary 1.6 in the range 1 − 1/(r+1) ≤ δ < 1 − 1/(16 r) for r ≥ 4 (they need the multipartite Hajnal–Szemerédi theorem, Theorem 6.2), Theorem 1.2 (ii) exactly at 1 − 1/(10⁶ r³) without the ε margin, Theorem 1.2 (i), and Conjecture 1.3.

**Sources.**

* Ben Barber, Daniela Kühn, Allan Lo, Deryk Osthus, Amelia Taylor, *Clique decompositions of multipartite graphs and completion of Latin squares*, J. Combin. Theory Ser. A 151 (2017) 146–201; arXiv:1603.01043v2. Theorem 1.1 (Sections 5–11), Theorem 1.2 (ii), Theorem 1.4, Theorem 1.5, Proposition 3.1, Corollary 1.6, Section 3.2 (Corollary 3.2). [doi:10.1016/j.jcta.2017.04.005](https://doi.org/10.1016/j.jcta.2017.04.005) · [free full text](https://arxiv.org/pdf/1603.01043) (arXiv)

## Norin–Sun triangle-independent sets and cuts

Palomar: [PALOMAR-2026-12-04-000042](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-04-000042&version=1) (version 1) · code: [jtraverso/tuza-norin-sun-palomar @ 5d833fa](https://github.com/jtraverso/tuza-norin-sun-palomar/tree/5d833fa6ce86fdfe27b98da9b041190994d25d37) · [archived copy](https://github.com/PalomarArchive/jtraverso--tuza-norin-sun-palomar--d607e41e5384/tree/palomar/PALOMAR-2026-12-04-000042-v1/5d833fa6ce86fdfe27b98da9b041190994d25d37)

[← Back to the list](../README.md)
