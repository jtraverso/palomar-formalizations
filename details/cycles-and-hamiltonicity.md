# Cycles and Hamiltonicity: details

[← Back to the list](../README.md)

## Robust expanders: spanning structures and Hamilton decompositions

Palomar: [PALOMAR-2026-11-22-000032](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-22-000032&version=2) (version 2) · code: [jtraverso/overfull-criteria @ 6a0889e](https://github.com/jtraverso/overfull-criteria/tree/6a0889ebb68dbdc519b629453f0cf203b83d65be) · [archived copy](https://github.com/PalomarArchive/jtraverso--overfull-criteria--2e39e1179caf/tree/6a0889ebb68dbdc519b629453f0cf203b83d65be)

**What is proved.** Seven Lean results on robust expansion. Fixed-cardinality sampling preserves robust out-expansion with an explicit expansion parameter and failure bound. Sufficiently large robust outexpanders of linear minimum semidegree have a Hamilton cycle. Robust graphs of linear minimum degree admit spanning vertex-disjoint paths between prescribed pairs. Almost regular robust graphs admit edge-disjoint realizations of small layouts with a robust remainder. The final three results prove approximate and exact Hamilton decompositions for regular digraphs and exact Hamilton decompositions for even-regular graphs.

**Sources.**

* Allan Lo, Viresh Patel, *Hamilton cycles in sparse robustly expanding digraphs*, Theorem 1.3, the Hamilton cycle conclusion at an eventual threshold for fixed parameters and linear minimum semidegree. [free full text](https://arxiv.org/pdf/1507.04472) (arXiv)
* Yuping Gao, Songling Shan, *Linear arboricity of robust expanders*, Lemma 2.8 and Theorem 2.12. [free full text](https://arxiv.org/pdf/2405.18494) (arXiv)
* António Girão, Bertille Granet, Daniela Kühn, Allan Lo, Deryk Osthus, *Path decompositions of tournaments*, Lemmas 7.3 and 14.3. [free full text](https://arxiv.org/pdf/2010.14158) (arXiv)
* Guantao Chen, Jessica McDonald, Songling Shan, *Towards the Overfull Conjecture II*, Lemmas 3.14 and 3.15 and Theorem 5.5. [free full text](https://arxiv.org/pdf/2607.02270) (arXiv)
* Deryk Osthus, Katherine Staden, *Approximate Hamilton decompositions of robustly expanding regular digraphs*, Theorem 1.1, existence conclusion. [free full text](https://arxiv.org/pdf/1206.2810) (arXiv)
* Daniela Kühn, Deryk Osthus, *Hamilton decompositions of regular expanders: a proof of Kelly's conjecture for large tournaments*, Theorem 1.2, existence of directed Hamilton decompositions. [free full text](https://arxiv.org/pdf/1202.6219) (arXiv)
* Daniela Kühn, Deryk Osthus, *Hamilton decompositions of regular expanders: applications*, Theorem 1.2, equivalently CMS Theorem 5.5 in the even-degree case. [free full text](https://arxiv.org/pdf/1203.0659) (arXiv)

## Chvátal's and Pósa's degree conditions for Hamiltonian cycles

Palomar: [PALOMAR-2026-10-18-000001](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-18-000001&version=1) (version 1) · code: [jtraverso/chvatal-posa-hamiltonian @ 6be0ebd](https://github.com/jtraverso/chvatal-posa-hamiltonian/tree/6be0ebda7b457b85ad400f6d7f92ad156d6e7712) · [archived copy](https://github.com/PalomarArchive/jtraverso--chvatal-posa-hamiltonian--3158a08a16e2/tree/palomar/PALOMAR-2026-10-18-000001-v1/6be0ebda7b457b85ad400f6d7f92ad156d6e7712)

**What is proved.** A Lean 4 / Mathlib formalization of two classical degree-sequence conditions for Hamiltonicity of a finite simple graph on n ≥ 3 vertices with degrees d₁ ≤ ⋯ ≤ dₙ. Chvátal's theorem (1972): if for every i < n/2, dᵢ ≤ i implies d_{n−i} ≥ n − i, then the graph is Hamiltonian (stated without sorting: if at least i vertices have degree at most i, then at least i + 1 vertices have degree at least n − i). Pósa's theorem (1962): if for every k with 1 ≤ k < (n − 1)/2 fewer than k vertices have degree at most k, and, for odd n, at most (n − 1)/2 vertices have degree at most (n − 1)/2, then the graph is Hamiltonian. Mathlib has Hamiltonian cycles but neither theorem.

**Sources.**

* V. Chvátal, *On Hamilton's ideals*, Journal of Combinatorial Theory, Series B 12 (1972), 163–168. [doi:10.1016/0095-8956(72)90020-2](https://doi.org/10.1016/0095-8956(72)90020-2) · [free full text](https://www.sciencedirect.com/science/article/pii/0095895672900202/pdf)
* L. Pósa, *A theorem concerning Hamilton lines*, Magyar Tudományos Akadémia Matematikai Kutató Intézetének Közleményei 7 (1962), 225–226.

<details><summary>Background references</summary>

* J. A. Bondy, V. Chvátal, *A method in graph theory*, Discrete Mathematics 15 (1976), 111–135. [doi:10.1016/0012-365X(76)90078-9](https://doi.org/10.1016/0012-365X(76)90078-9) · [free full text](https://doi.org/10.1016/0012-365x(76)90078-9)

</details>

## Dirac's theorem: k vertices of a k-connected graph lie on a common cycle

Palomar: [PALOMAR-2026-10-18-000011](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-18-000011&version=1) (version 1) · code: [jtraverso/dirac-common-cycle @ 3c9e996](https://github.com/jtraverso/dirac-common-cycle/tree/3c9e9966662cb99c0e4f11d771011bc904dc627f) · [archived copy](https://github.com/PalomarArchive/jtraverso--dirac-common-cycle--7eeee5978914/tree/palomar/PALOMAR-2026-10-18-000011-v1/3c9e9966662cb99c0e4f11d771011bc904dc627f)

**What is proved.** A Lean 4 / Mathlib formalization of Dirac's 1960 theorem: in a k-connected finite simple graph with k ≥ 2 (more than k vertices, and connected after deleting any set of fewer than k vertices), any set of at most k vertices lies on a common cycle. In particular, in a 2-connected finite graph any two vertices lie on a common cycle. Cycles are Mathlib's `SimpleGraph.Walk.IsCycle`. Mathlib does not have this theorem.

**Sources.**

* G. A. Dirac, *In abstrakten Graphen vorhandene vollständige 4-Graphen und ihre Unterteilungen*, Mathematische Nachrichten 22 (1960), 61–85. [doi:10.1002/mana.19600220107](https://doi.org/10.1002/mana.19600220107)

## The Erdős–Pósa theorem for cycles

Palomar: [PALOMAR-2026-10-20-000003](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-20-000003&version=1) (version 1) · code: [jtraverso/erdos-posa-cycles @ 67bfea6](https://github.com/jtraverso/erdos-posa-cycles/tree/67bfea6b3893ffdf57e76cd83c9c3538647bdec8) · [archived copy](https://github.com/PalomarArchive/jtraverso--erdos-posa-cycles--495ed139acca/tree/palomar/PALOMAR-2026-10-20-000003-v1/67bfea6b3893ffdf57e76cd83c9c3538647bdec8)

**What is proved.** A Lean 4 / Mathlib formalization of the Erdős–Pósa theorem: for every k, every finite simple graph either contains k vertex-disjoint cycles or has a set of at most c (k + 1)(log₂(k + 1) + 1) vertices meeting every cycle, for a fixed constant c (the proof gives c = 65); together with the qualitative Erdős–Pósa property and the easy converse that a feedback vertex set of size s rules out s + 1 disjoint cycles. Mathlib has acyclic graphs but not this theorem.

**Sources.**

* P. Erdős, L. Pósa, *On independent circuits contained in a graph*, Canadian Journal of Mathematics 17 (1965), 347–352. [doi:10.4153/CJM-1965-035-8](https://doi.org/10.4153/CJM-1965-035-8) · [free full text](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/00E165DD4E460BE00867629661177985/S0008414X00039316a.pdf/div-class-title-on-independent-circuits-contained-in-a-graph-div.pdf)

<details><summary>Background references</summary>

* M. Simonovits, *A new proof and generalizations of a theorem of Erdős and Pósa on graphs without k+1 independent circuits*, Acta Mathematica Academiae Scientiarum Hungaricae 18 (1967), 191–206. [doi:10.1007/BF02020974](https://doi.org/10.1007/BF02020974)
* Reinhard Diestel, *Graph Theory (5th edition)*, Graduate Texts in Mathematics 173, Springer (2017), Section 2.3. [doi:10.1007/978-3-662-53622-3](https://doi.org/10.1007/978-3-662-53622-3)

</details>

## The Corrádi–Hajnal theorem on vertex-disjoint cycles

Palomar: [PALOMAR-2026-10-29-000007](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-29-000007&version=1) (version 1) · code: [jtraverso/corradi-hajnal @ 2b85adc](https://github.com/jtraverso/corradi-hajnal/tree/2b85adcc37a9a057fb0cb72bc08774027f9ea077) · [archived copy](https://github.com/PalomarArchive/jtraverso--corradi-hajnal--20f84b4c2e6d/tree/palomar/PALOMAR-2026-10-29-000007-v1/2b85adcc37a9a057fb0cb72bc08774027f9ea077)

**What is proved.** A Lean 4 / Mathlib formalization of the Corrádi–Hajnal theorem (1963): every finite simple graph on at least 3k vertices with minimum degree at least 2k contains k vertex-disjoint cycles. Cycles are closed walks that are cycles in Mathlib's sense; the theorem is also stated with the definition of disjoint cycles of the registered Erdős–Pósa entry (k pairwise disjoint vertex sets, each inducing a subgraph that is not acyclic). Both hypotheses are shown to be needed: for k ≥ 2 the complete graph on 3k − 1 vertices has minimum degree 3k − 2 ≥ 2k and no k disjoint cycles, and for m ≥ 2k the complete bipartite graph K_{2k−1, m} has at least 3k vertices and minimum degree 2k − 1 and no k disjoint cycles. Mathlib has cycles and minimum degree but not this theorem.

**Sources.**

* K. Corrádi, A. Hajnal, *On the maximal number of independent circuits in a graph*, Acta Mathematica Academiae Scientiarum Hungaricae 14 (1963), 423–439. [doi:10.1007/BF01895727](https://doi.org/10.1007/BF01895727)

## Tutte's theorem: every 4-connected planar graph is Hamiltonian (via Tutte paths)

Palomar: [PALOMAR-2026-12-19-000049](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-19-000049&version=1) (version 1) · code: [jtraverso/tutte-hamiltonian @ 1204f57](https://github.com/jtraverso/tutte-hamiltonian/tree/1204f577b8e13486b793266fe852eab1656f7c2c) · [archived copy](https://github.com/PalomarArchive/jtraverso--tutte-hamiltonian--4e6f088760a7/tree/palomar/PALOMAR-2026-12-19-000049-v1/1204f577b8e13486b793266fe852eab1656f7c2c)

**What is proved.** A Lean 4 / Mathlib proof, for finite simple graphs, of: (1) TutteHamiltonian.tutte_hamiltonian: for every vertex type V with [Fintype V] and [DecidableEq V] and every G : SimpleGraph V, if G is planar (IsPlanar G) and 4-connected (Hamiltonicity.IsKConnected G 4, which requires more than 4 vertices) then G is Hamiltonian (Mathlib's SimpleGraph.IsHamiltonian). (2) TutteHamiltonian.tutte_path_face (Tutte paths with both ends on a face): let V be finite, G : SimpleGraph V with G.Preconnected (any two vertices are joined by a walk; isolated vertices are therefore only possible when V has at most one vertex), M a plane map of G, o a dart of G and C the face of M through o; let x and y be vertices of C (x, y ∈ FaceApex.faceVerts M o) with x ≠ y, and e an edge of C (e ∈ faceEdges M o); if some path of G from x to y contains the edge e, then some path P of G from x to y contains e and is C-Tutte: for every connected component K of the subgraph of G induced on the vertices not on P (a nontrivial P-bridge), the set of vertices of P adjacent to a vertex of K has at most 3 elements, and at most 2 elements whenever some edge of C has an end in K (IsTutteSet G (faceEdges M o) {v | v ∈ P.support}). Trivial bridges (edges not on P with both ends on P) have two attachments and are not mentioned by the definition. (3) Sanity checks: the octahedron K_{2,2,2} on Fin 6 (i ~ j iff i mod 3 ≠ j mod 3) is planar and 4-connected (octahedron_planar_and_fourConnected) and Hamiltonian (octahedron_isHamiltonian); the Herschel graph on Fin 11 (18 listed edges, bipartite with parts {0,…,4} and {5,…,10}) is not 4-connected (herschel_not_isKConnected, it has a vertex of degree 3) and not Hamiltonian (herschel_not_isHamiltonian, a bipartite graph with an odd number of vertices). Definitions: planarity (a rotation system of the darts whose hypermap with the dart reversal has Euler defect 0, i.e. genus 0 in every component), the face permutation d ↦ rot (d.symm), the darts FaceApex.F M o and vertices FaceApex.faceVerts M o of the face through o are those of the registered entry PALOMAR-2026-10-13-000005 (jtraverso/grotzsch-ore, imported; repeated in the Challenge with the same names and code, some docstrings abridged); k-connectivity (k < |V| and G stays connected after deleting any vertex set of fewer than k vertices) is that of PALOMAR-2026-10-15-000020 (jtraverso/menger-hamiltonian, imported, repeated verbatim); faceEdges (the edges of the darts of the face), bridges, attachments, BridgeMeets and IsTutteSet are defined in this repository. The correspondence of plane maps with embeddings in the sphere (Heffter–Edmonds–Ringel) is classical and not formalized. NOT formalized: the Tutte-path theorem with an arbitrary second end y (Thomassen 1983 with the Chiba–Nishizeki correction, Sanders 1997); only the case with both ends on the face C is proved, which is all that Tutte's theorem needs. Mathlib does not contain these results.

**Sources.**

* W. T. Tutte, *A theorem on planar graphs*, Transactions of the American Mathematical Society 82 (1956) 99–116. [doi:10.1090/S0002-9947-1956-0081471-8](https://doi.org/10.1090/S0002-9947-1956-0081471-8) · [free full text](https://www.ams.org/tran/1956-082-01/S0002-9947-1956-0081471-8/S0002-9947-1956-0081471-8.pdf)
* K. Ozeki, *A shorter proof of Thomassen's theorem on Tutte paths in plane graphs*, SUT Journal of Mathematics 50 (2014); Theorem 2, statements (I) and (II), Claims 1–3. [doi:10.55937/sut/1424794984](https://doi.org/10.55937/sut/1424794984) · [free full text](https://projecteuclid.org/journals/sut-journal-of-mathematics/volume-50/issue-2/A-shorter-proof-of-Thomassens-theorem-on-Tutte-paths-in/10.55937/sut/1424794984.pdf)

<details><summary>Background references</summary>

* C. Thomassen, *A theorem on paths in planar graphs*, Journal of Graph Theory 7 (1983) 169–176. [doi:10.1002/jgt.3190070205](https://doi.org/10.1002/jgt.3190070205)
* N. Chiba, T. Nishizeki, *A theorem on paths in planar graphs*, Journal of Graph Theory 10 (1986) 449–450. [doi:10.1002/jgt.3190100404](https://doi.org/10.1002/jgt.3190100404)

</details>

## Hamilton cycles in dense vertex-transitive graphs (Christofides–Hladký–Máthé 2014)

Palomar: [PALOMAR-2026-12-03-000045](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-03-000045&version=1) (version 1) · code: [jtraverso/dense-vertex-transitive-hamiltonicity @ ec4ba5d](https://github.com/jtraverso/dense-vertex-transitive-hamiltonicity/tree/ec4ba5d3c380d73889c17dfc35a397427718756b) · [archived copy](https://github.com/PalomarArchive/jtraverso--dense-vertex-transitive-hamiltonicity--107d01b984fd/tree/palomar/PALOMAR-2026-12-03-000045-v1/ec4ba5d3c380d73889c17dfc35a397427718756b)

**What is proved.** A Lean 4 / Mathlib formalization of the existence statement of Theorem 2 of Christofides, Hladký and Máthé, Hamilton cycles in dense vertex-transitive graphs (J. Combin. Theory Ser. B 109 (2014) 34–72): for every real α > 0 there is N ≥ 3 such that every connected vertex-transitive finite simple graph on n ≥ N vertices with minimum degree at least αn is Hamiltonian (DenseLovaszEngine.chm_dense_mathlib); as a corollary such graphs have a Hamilton path (DenseLovaszEngine.lovasz_dense_mathlib), the dense case of Lovász's question on Hamilton paths in vertex-transitive graphs. Vertex-transitivity is stated with explicit automorphisms (DenseLovasz.GlobalIslands.IsAut, DenseLovasz.GlobalIslands.Transitive); Hamiltonicity is Mathlib's SimpleGraph.IsHamiltonian and Walk.IsHamiltonian. The proof follows CHM's island and shrinking-intersection ideas (Theorem 8, Lemmas 9–12) with a fixed global cut budget: an automorphism-invariant partition into blocks that are linearly iron-connected; each block is either a robust expander or, via an invariant maximum cut, a balanced near-bipartite graph; spanning path systems inside the blocks come from the undirected and directed spanning-linkage theorems of PALOMAR-2026-11-22-000032 (imported as a pinned dependency, the bipartite case through a perfect-matching contraction), and are spliced along an Euler circuit of the block quotient using disjoint external edges. The polynomial-time algorithm of CHM is not formalized. Two statements; two definitions.

**Sources.**

* Demetres Christofides, Jan Hladký, András Máthé, *Hamilton cycles in dense vertex-transitive graphs*, Journal of Combinatorial Theory, Series B 109 (2014), 34–72; arXiv:1008.2193. [doi:10.1016/j.jctb.2014.05.001](https://doi.org/10.1016/j.jctb.2014.05.001) · [free full text](https://arxiv.org/pdf/1008.2193) (arXiv)

## Hamilton decompositions of dense regular graphs (Kühn–Osthus)

Palomar: [PALOMAR-2026-11-30-000040](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-30-000040&version=1) (version 1) · code: [jtraverso/dense-hamilton-decompositions @ 7243fec](https://github.com/jtraverso/dense-hamilton-decompositions/tree/7243fec7887727e79d09ef3c87530e99556430e1) · [archived copy](https://github.com/PalomarArchive/jtraverso--dense-hamilton-decompositions--edb6d9068083/tree/palomar/PALOMAR-2026-11-30-000040-v1/7243fec7887727e79d09ef3c87530e99556430e1)

**What is proved.** A Lean 4 / Mathlib proof of the Hamilton decomposition conjecture of Nash-Williams above (1/2 + ε)n (Kühn–Osthus, JCTB 2014, Theorem 1.2): for every ε > 0 there is N such that every D-regular simple graph G on n ≥ N vertices with D ≥ (1/2 + ε)n decomposes into D/2 Hamilton cycles if D is even, and has a perfect matching M such that G − M decomposes into (D−1)/2 Hamilton cycles if D is odd (DenseHamDecomp.hamilton_decomposition_of_dense). A Hamilton decomposition into k cycles (HamiltonDecomposition G k) is a family of k subgraphs of G, each 2-regular and with a spanning cycle, such that every edge of G lies in exactly one of them; this definition and HasSpanningCycle are those of the registered entry PALOMAR-2026-11-22-000032, repeated verbatim in the Challenge. The proof shows that graphs of minimum degree (1/2 + ε)n are robust expanders and applies the Hamilton decomposition theorem for even-regular robust expanders proved in that entry, after removing a perfect matching when D is odd. N is not computed. Mathlib does not contain this result.

**Sources.**

* D. Kühn, D. Osthus, *Hamilton decompositions of regular expanders: applications*, Journal of Combinatorial Theory, Series B 104 (2014) 1–27, Theorem 1.2. [doi:10.1016/j.jctb.2013.10.006](https://doi.org/10.1016/j.jctb.2013.10.006) · [free full text](https://doi.org/10.1016/j.jctb.2013.10.006)

<details><summary>Background references</summary>

* B. Csaba, D. Kühn, A. Lo, D. Osthus, A. Treglown, *Proof of the 1-factorization and Hamilton decomposition conjectures*, Memoirs of the American Mathematical Society 244 (2016), no. 1154; Theorem 1.3.4 and Proposition 1.3.6. [doi:10.1090/memo/1154](https://doi.org/10.1090/memo/1154) · [free full text](https://www.ams.org/memo/1154/memo1154.pdf)

</details>

## The robust component structure of dense regular graphs in Lean

Palomar: [PALOMAR-2026-12-05-000049](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-05-000049&version=1) (version 1) · code: [jtraverso/overfull-criteria @ ab75721](https://github.com/jtraverso/overfull-criteria/tree/ab7572196888c84d1c37a15c0b33438d29f645af) · [archived copy](https://github.com/PalomarArchive/jtraverso--overfull-criteria--2e39e1179caf/tree/palomar/PALOMAR-2026-12-05-000049-v1/ab7572196888c84d1c37a15c0b33438d29f645af)

**What is proved.** A formalization of Theorem 3.1 of Kühn, Lo, Osthus, and Staden. For each fixed positive density and all sufficiently large orders, a simple regular graph whose degree is at least that density times its order admits a partition into ordinary and bipartite robust expander components. The partition satisfies conditions D1–D7, including a bound on the number of components and control of how many neighbors vertices have inside their own component. Lean proves the refinement, both partition adjustments, and a common order threshold.

**Sources.**

* Daniela Kühn, Allan Lo, Deryk Osthus, Katherine Staden, *The robust component structure of dense regular graphs and applications*, Theorem 3.1 and its proof in Section 4. [free full text](https://arxiv.org/pdf/1401.0424) (arXiv)

## Hamilton decompositions of regular graphs close to two cliques (Csaba–Kühn–Lo–Osthus–Treglown, Theorem 1.3.3)

Palomar: [PALOMAR-2026-12-09-000030](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-09-000030&version=1) (version 1) · code: [jtraverso/cklot-two-cliques-hamilton-decompositions @ 9abc84c](https://github.com/jtraverso/cklot-two-cliques-hamilton-decompositions/tree/9abc84c7fce098c398060c31f78fbce84df19392) · [archived copy](https://github.com/PalomarArchive/jtraverso--cklot-two-cliques-hamilton-decompositions--3b5df3ab626c/tree/palomar/PALOMAR-2026-12-09-000030-v1/9abc84c7fce098c398060c31f78fbce84df19392)

**What is proved.** A Lean 4 / Mathlib proof of Theorem 1.3.3 of Csaba–Kühn–Lo–Osthus–Treglown, Proof of the 1-factorization and Hamilton decomposition conjectures (Memoirs AMS 244, 2016; arXiv:1401.4159), the two-cliques case of their proof (CKLOT.theorem133 : CKLOT.Theorem133). The statement says that there exist a real ε_ex > 0 and a natural number n₀ such that for every finite type V with n = |V| ≥ n₀, every D-regular simple graph G on V with D ≥ n − 2⌊n/4⌋ − 1 (natural-number subtraction) that is ε_ex-close to the union of two disjoint copies of K_{n/2} has a decomposition into ⌊min(D, F)/2⌋ Hamilton cycles and D − 2⌊min(D, F)/2⌋ perfect matchings, where F is the size of a minimum cut of G. ε_ex-close means there is a set A with |A| = ⌊n/2⌋ and e(A, V ∖ A) ≤ ε_ex·n² (IsCloseTwoCliques, counted with the ordered pairs `pairs G A Aᶜ`). F is given as a hypothesis IsMinCut G F: some nonempty proper S has e(S, V ∖ S) = F, and every such S has e(S, V ∖ S) ≥ F. A decomposition (HamMatchDecomp G h p) consists of h lists, each without repetitions, through every vertex and of length at least 3, and p fixed-point-free involutions V → V. Two vertices are adjacent in G exactly when they are cyclically consecutive in one of the lists (CycAdj) or matched by one of the involutions, and no edge is used twice. ε_ex and n₀ are not computed. The proof fixes explicit auxiliary constants (ε₀ ≤ 10⁻¹⁴ and the others of §2.10, listed in P4dSteps.lean), but ε_ex itself comes from an existence statement. The memoir's text says "for every ε_ex > 0". Its proof takes ε_ex small in the hierarchy of constants, and closeness is monotone in ε. So the formal "there is ε_ex > 0" equals "for every sufficiently small ε_ex", the form in which the theorem is used, and large ε_ex is not covered. The library also proves Lemma 1.3.2 (trichotomy) and Theorem 1.3.9. These are not part of the audited statement. Mathlib does not contain these results.

**Sources.**

* B. Csaba, D. Kühn, A. Lo, D. Osthus, A. Treglown, *Proof of the 1-factorization and Hamilton decomposition conjectures*, Theorem 1.3.3 (Memoirs of the American Mathematical Society 244 (2016), no. 1154; arXiv:1401.4159; proof in §2.10, using Chapters 2, 3 and 5). [doi:10.1090/memo/1154](https://doi.org/10.1090/memo/1154) · [free full text](https://arxiv.org/pdf/1401.4159) (arXiv)

## Edge-disjoint Hamilton cycles in near-bipartite graphs (Csaba–Kühn–Lo–Osthus–Treglown, Theorem 1.3.8)

Palomar: [PALOMAR-2026-12-11-000031](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-11-000031&version=1) (version 1) · code: [jtraverso/cklot-bipartite-hamilton-decompositions @ ae036c3](https://github.com/jtraverso/cklot-bipartite-hamilton-decompositions/tree/ae036c39ad1f9825050147a7bde329a4d89f5fca) · [archived copy](https://github.com/PalomarArchive/jtraverso--cklot-bipartite-hamilton-decompositions--3319fe1f652d/tree/palomar/PALOMAR-2026-12-11-000031-v1/ae036c39ad1f9825050147a7bde329a4d89f5fca)

**What is proved.** A Lean 4 / Mathlib proof of Theorem 1.3.8 of Csaba–Kühn–Lo–Osthus–Treglown, Proof of the 1-factorization and Hamilton decomposition conjectures (Memoirs AMS 244, 2016; arXiv:1401.4159), the near-bipartite case of their Hamilton cycle results (CKLOT.theorem138 : CKLOT.Theorem138). The statement says: for every real α > 0 there exist a real ε_ex > 0 and a natural number n₀ such that the following holds for every finite type V with n = |V| ≥ n₀, every simple graph F on V and every natural number D. Suppose F is ε_ex-bipartite, every vertex of F has degree at least (1/2 − ε_ex)·n, and F has a spanning subgraph G (G ≤ F) that is D-regular with n/100 ≤ D ≤ (1/2 − α)·n and D even. Then F contains D/2 edge-disjoint Hamilton cycles (integer division; D/2 is exact because D is even). ε_ex-bipartite means there is a set A with |A| = ⌊n/2⌋ such that e(A) ≤ ε_ex·n² and e(V ∖ A) ≤ ε_ex·n² (IsEpsBipartite, written with ordered pairs as #(pairs F A A) ≤ 2ε_ex·n² and #(pairs F Aᶜ Aᶜ) ≤ 2ε_ex·n²). The Hamilton cycles are given as D/2 lists T s, each without repetitions and containing every vertex, with relations E s on V such that cyclically consecutive entries of T s are E s-related (CycChain). Each E s is symmetric and contained in the adjacency of F, and E s and E t share no pair for s ≠ t. Whenever the hypotheses hold with n ≥ 1, D is even and at least n/100 > 0, so D ≥ 2 and (1/2 − α)·n ≥ 2. Then n ≥ 5, and the lists are genuine Hamilton cycles. For n = 0 the conclusion is trivial. For α ≥ 1/2 the hypotheses force n = 0, so the statement is vacuous there. The quantifier order is the memoir's ("for each α > 0 there are ε_ex > 0 and n₀ ∈ ℕ"). In the proof ε_ex is an explicit function of α (BipTheorem138Final.lean): α₀ = min(α, 1/8), ε = 1/10240, p = α₀/1000, η = ε²α₀/16, K = 2⌈384/(ε²p)⌉ + 2, ε₄ = η/(1000K), ε₃ = ε₄/(16000K²), ε₂ = 2ε₃²/9, θ = (p³ε/32768)³, ε₀ = ηθp/(10⁶K²), β = ε₀ε₂²ε₄²/(10⁸K⁶), ε_ex = (β/32)². n₀ is obtained from an existence statement and is not computed. Mathlib does not contain this result.

**Sources.**

* B. Csaba, D. Kühn, A. Lo, D. Osthus, A. Treglown, *Proof of the 1-factorization and Hamilton decomposition conjectures*, Theorem 1.3.8 (Memoirs of the American Mathematical Society 244 (2016), no. 1154; arXiv:1401.4159; proof in §4.6, using §§4.2–4.3, §4.6 and §5.5). [doi:10.1090/memo/1154](https://doi.org/10.1090/memo/1154) · [free full text](https://arxiv.org/pdf/1401.4159) (arXiv)

## Bipartite robust decomposition through fixed special path systems

Palomar: [PALOMAR-2026-12-19-000079](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-19-000079&version=1) (version 1) · code: [jtraverso/overfull-criteria @ 7d7c288](https://github.com/jtraverso/overfull-criteria/tree/7d7c28872a1f7e5fdc32cf93e39a5d27c51237c4) · [archived copy](https://github.com/PalomarArchive/jtraverso--overfull-criteria--2e39e1179caf/tree/palomar/PALOMAR-2026-12-19-000079-v1/7d7c28872a1f7e5fdc32cf93e39a5d27c51237c4)

**What is proved.** A Lean formalization of the two main theorems of Chen, McDonald, and Shan. Theorem 1.3 proves the overfull criterion for sufficiently large robust expanders with linear maximum degree, weak Vizing adjacency, and few vertices of large degree deficit. Theorem 1.4 gives the criterion for sufficiently large simple graphs whose maximum degree is at least (1 + epsilon) times half the order, for every fixed positive epsilon. The proof includes the reduction to critical graphs, the two stopping routes, and the coloring of the canonical completion.

**Sources.**

* Guantao Chen, Jessica McDonald, Songling Shan, *Towards the Overfull Conjecture II*, Theorems 1.3 and 1.4 of v1, with the reduction and proof in Sections 2–5. [free full text](https://arxiv.org/pdf/2607.02270) (arXiv)
* Yan Cao, Guantao Chen, *On the average degree of edge chromatic critical graphs II*, The asymptotic average-degree estimate used as Lemma 2.4 of Chen–McDonald–Shan. [doi:10.1016/j.jctb.2020.07.007](https://doi.org/10.1016/j.jctb.2020.07.007) · [free full text](https://doi.org/10.1016/j.jctb.2020.07.007)
* Daniela Kühn, Deryk Osthus, *Hamilton decompositions of regular expanders: applications*, Theorem 1.2, existence of undirected Hamilton decompositions at even degree. [free full text](https://arxiv.org/pdf/1203.0659) (arXiv)

## The 1-factorization and Hamilton decomposition conjectures for large graphs (Csaba–Kühn–Lo–Osthus–Treglown)

Palomar: [PALOMAR-2026-12-19-000303](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-19-000303&version=1) (version 1) · code: [jtraverso/cklot-hamilton-decomposition-conjectures @ dd2b44a](https://github.com/jtraverso/cklot-hamilton-decomposition-conjectures/tree/dd2b44a8c73e0630a201a53a0d7fc31cb0ac72f5) · [archived copy](https://github.com/PalomarArchive/jtraverso--cklot-hamilton-decomposition-conjectures--36cf3d2c95eb/tree/palomar/PALOMAR-2026-12-19-000303-v1/dd2b44a8c73e0630a201a53a0d7fc31cb0ac72f5)

**What is proved.** A Lean 4 / Mathlib proof of Theorems 1.1.1 and 1.1.3 of Csaba, Kühn, Lo, Osthus and Treglown, Proof of the 1-factorization and Hamilton decomposition conjectures (Memoirs AMS 244, 2016; arXiv:1401.4159), with three of the results from which they are derived. Graphs are finite and simple, and n is the number of vertices. (1) CKLOT.theorem111 (Theorem 1.1.1). There is n₀ such that for every even n ≥ n₀ and every D ≥ 2⌈n/4⌉ − 1, every D-regular graph on n vertices has a 1-factorization: its edge set is the disjoint union of D perfect matchings. In Lean a perfect matching is a fixed-point-free involution of the vertex set, ⌈n/4⌉ is (n + 3)/4 with integer division, and the D matchings give pairwise different partners to every vertex. (2) CKLOT.theorem113 (Theorem 1.1.3). There is n₀ such that for every n ≥ n₀ and every D ≥ ⌊n/2⌋, every D-regular graph on n vertices is the edge-disjoint union of ⌊D/2⌋ Hamilton cycles and D mod 2 perfect matchings, so of Hamilton cycles and at most one perfect matching. (3) CKLOT.theorem135 (Theorem 1.3.5). There are ε_ex > 0 and n₀ such that for every n ≥ n₀ and every even D ≥ (1/2 − ε_ex)n, every D-regular ε_ex-bipartite graph on n vertices has a decomposition into D/2 Hamilton cycles. Here G is ε-bipartite if some vertex set A with |A| = ⌊n/2⌋ has e(A) ≤ εn² and e(V ∖ A) ≤ εn². (4) CKLOT.prop_1_3_6 (Proposition 1.3.6). For every even n, including n = 0, and every D ≥ 2⌈n/4⌉ − 1 (natural-number subtraction, which matters only for n = 0), every D-regular graph on n vertices has a perfect matching. (5) CKLOT.exists_hamilton_cycles_two_cliques (Theorem 1.3.9). For every η > 0 there are ε_ex > 0 and n₀ such that every graph G on n ≥ n₀ vertices with minimum degree at least n/2 that is ε_ex-close to the union of two disjoint copies of K_{n/2} contains N edge-disjoint Hamilton cycles for some natural number N ≥ (1/4 − η)n. Here G is ε-close to two copies of K_{n/2} if some A with |A| = ⌊n/2⌋ has e(A, V ∖ A) ≤ εn². The cycles are lists without repetitions through every vertex whose cyclically consecutive entries are related by symmetric, pairwise disjoint relations contained in G; for n ≥ 3 these are edge-disjoint Hamilton cycles of G. For η ≥ 1/4 the statement is trivial. The numbers n₀ and ε_ex are existential and not computed, so nothing is claimed for any particular order except in (4). Theorem 1.1.4 and Corollary 1.1.5 of the memoir are not formalized.

**Sources.**

* Béla Csaba, Daniela Kühn, Allan Lo, Deryk Osthus, Andrew Treglown, *Proof of the 1-factorization and Hamilton decomposition conjectures*, Theorems 1.1.1, 1.1.3, 1.3.5 and 1.3.9 and Proposition 1.3.6 (Memoirs of the American Mathematical Society 244 (2016), no. 1154; arXiv:1401.4159). [doi:10.1090/memo/1154](https://doi.org/10.1090/memo/1154) · [free full text](https://arxiv.org/pdf/1401.4159) (arXiv)

<details><summary>Background references</summary>

* Daniela Kühn, Deryk Osthus, *Hamilton decompositions of regular expanders: Applications*, Theorem 1.2; Journal of Combinatorial Theory, Series B 104 (2014) 1–27. [doi:10.1016/j.jctb.2013.10.006](https://doi.org/10.1016/j.jctb.2013.10.006) · [free full text](https://doi.org/10.1016/j.jctb.2013.10.006)

</details>

## Optimal packings of Hamilton cycles in graphs of high minimum degree (Kühn–Lapinskas–Osthus; Csaba–Kühn–Lo–Osthus–Treglown)

Palomar: [PALOMAR-2027-01-01-000210](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-01-000210&version=1) (version 1) · code: [jtraverso/klo-hamilton-packings @ 856a0ae](https://github.com/jtraverso/klo-hamilton-packings/tree/856a0ae99430bfaf0cf733dd69612bc0d45b069b) · [archived copy](https://github.com/PalomarArchive/jtraverso--klo-hamilton-packings--670aa2078c1c/tree/palomar/PALOMAR-2027-01-01-000210-v1/856a0ae99430bfaf0cf733dd69612bc0d45b069b)

**What is proved.** A Lean 4 / Mathlib proof of Theorems 3 and 5 of Kühn, Lapinskas and Osthus, Optimal packings of Hamilton cycles in graphs of high minimum degree (2013; arXiv:1211.3263), and of Theorems 1.1.4 and 1.3.7 and Corollary 1.1.5 of Csaba, Kühn, Lo, Osthus and Treglown, Proof of the 1-factorization and Hamilton decomposition conjectures (Memoirs AMS 244, 2016; arXiv:1401.4159). Graphs are finite and simple, n is the number of vertices and δ(G) the minimum degree. reg_even(G) is the largest degree of an even-regular spanning subgraph of G (KLO.regEven), and reg_even(n, δ) is the minimum of reg_even(G) over the graphs G on n vertices with δ(G) = δ (KLO.regEvenMin). KLO.HasHamiltonPacking G k says that G contains k pairwise edge-disjoint Hamilton cycles, in the sense of Mathlib's IsHamiltonianCycle. (1) KLO.klo_theorem_3 (Theorem 3 of Kühn–Lapinskas–Osthus). For every ε > 0 there is n₀ such that every graph G on n ≥ n₀ vertices with δ(G) ≥ (1/2 + ε)n contains reg_even(n, δ(G))/2 edge-disjoint Hamilton cycles. (2) KLO.klo_theorem_5 (Theorem 5 of Kühn–Lapinskas–Osthus). For every η > 0 there are ε > 0 and n₀ such that every graph G on n ≥ n₀ vertices with (1/2 − ε)n ≤ δ(G) ≤ (1/2 + ε)n satisfies one of: (i) some A with |A| = ⌊n/2⌋ has e(A) ≤ ηn²; (ii) some A with |A| = ⌊n/2⌋ has e(A, V ∖ A) ≤ ηn²; (iii) for some natural number k ≥ max{reg_even(n, δ(G))/2, n/8} + εn, G contains k edge-disjoint Hamilton cycles. (3) KLO.cklot_theorem_1_3_7 (Theorem 1.3.7 of the memoir). For every ε > 0 there is n₀ such that every graph G on n ≥ n₀ vertices with δ(G) ≥ n/2 satisfies (i) or (ii) with ε in place of η, or contains reg_even(n, δ(G))/2 edge-disjoint Hamilton cycles. (4) KLO.cklot_theorem_1_1_4 (Theorem 1.1.4 of the memoir). There is n₀ such that every graph G on n ≥ n₀ vertices with δ(G) ≥ n/2 contains reg_even(n, δ(G))/2 edge-disjoint Hamilton cycles. (5) KLO.cklot_corollary_1_1_5 (Corollary 1.1.5 of the memoir). There is n₀ such that every graph G on n ≥ n₀ vertices with δ(G) ≥ n/2 contains k edge-disjoint Hamilton cycles for some natural number k ≥ (n − 2)/8. The numbers n₀ and ε are existential and not computed, so nothing is claimed for any particular order.

**Sources.**

* Daniela Kühn, John Lapinskas, Deryk Osthus, *Optimal packings of Hamilton cycles in graphs of high minimum degree*, Theorems 3 and 5 (Combinatorics, Probability and Computing 22 (2013), no. 3, 394–416); numbering of arXiv:1211.3263v1. [doi:10.1017/S0963548312000569](https://doi.org/10.1017/S0963548312000569) · [free full text](https://arxiv.org/pdf/1211.3263) (arXiv)
* Béla Csaba, Daniela Kühn, Allan Lo, Deryk Osthus, Andrew Treglown, *Proof of the 1-factorization and Hamilton decomposition conjectures*, Theorems 1.1.4 and 1.3.7 and Corollary 1.1.5 (Memoirs of the American Mathematical Society 244 (2016), no. 1154; arXiv:1401.4159). [doi:10.1090/memo/1154](https://doi.org/10.1090/memo/1154) · [free full text](https://arxiv.org/pdf/1401.4159) (arXiv)

[← Back to the list](../README.md)
