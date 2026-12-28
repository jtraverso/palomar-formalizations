# Planarity, minors and graph classes: details

[← Back to the list](../README.md)

## Kuratowski's theorem

Palomar: [PALOMAR-2026-10-15-000018](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-15-000018&version=1) (version 1) · code: [jtraverso/kuratowski @ 696ec89](https://github.com/jtraverso/kuratowski/tree/696ec897a9b91933037767d897670aa30ba3683a) · [archived copy](https://github.com/PalomarArchive/jtraverso--kuratowski--c5380f41889a/tree/palomar/PALOMAR-2026-10-15-000018-v1/696ec897a9b91933037767d897670aa30ba3683a)

**What is proved.** A Lean 4 / Mathlib formalization of Kuratowski's theorem: a finite graph is planar if and only if it contains no subdivision of K5 and no subdivision of K3,3. Planarity is the combinatorial notion (a rotation system of genus zero). The proof combines Wagner's minor characterization (from the author's planarity library) with three new lemmas: a subdivision of any finite graph H gives H as a minor; a K3,3 minor gives a K3,3 subdivision; a K5 minor gives a K5 or a K3,3 subdivision. The last two rest on joining up to four terminals inside a connected branch set to one centre or to two adjacent centres by internally disjoint paths.

**Sources.**

* Kazimierz Kuratowski, *Sur le problème des courbes gauches en Topologie*, Fundamenta Mathematicae 15 (1930), 271–283. [doi:10.4064/fm-15-1-271-283](https://doi.org/10.4064/fm-15-1-271-283) · [free full text](https://www.impan.pl/shop/publication/transaction/download/product/92829?download.pdf)

<details><summary>Background references</summary>

* Klaus Wagner, *Über eine Eigenschaft der ebenen Komplexe*, Mathematische Annalen 114 (1937), 570–590.

</details>

## Kotzig's theorem on light edges of planar graphs

Palomar: [PALOMAR-2026-11-01-000023](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-01-000023&version=2) (version 2) · code: [jtraverso/kotzig-light-edges @ ccf55b1](https://github.com/jtraverso/kotzig-light-edges/tree/ccf55b1b968743ee5952ef4c9d78c88520f86bc2) · [archived copy](https://github.com/PalomarArchive/jtraverso--kotzig-light-edges--9922bf0b4bf4/tree/palomar/PALOMAR-2026-11-01-000023-v2/ccf55b1b968743ee5952ef4c9d78c88520f86bc2)

**What is proved.** A Lean 4 / Mathlib formalization of Kotzig's theorem on light edges and its relatives, for finite simple graphs with the combinatorial planarity (genus-zero rotation systems) of the registered entry Kuratowski's theorem. The weight of an edge uv is deg u + deg v. A planar graph of minimum degree at least three has an edge of weight at most 13 (kotzig_borodin; the form without 3-connectivity conjectured by Erdős and proved by Borodin); a planar graph of minimum degree at least four has an edge of weight at most 11 (light_edge_minDegree_four); Kotzig's theorem (1955): a 3-connected planar graph has an edge of weight at most 13, and at most 11 if it has no vertex of degree three (kotzig); Wernicke's theorem (1904): a planar graph of minimum degree at least five has a vertex of degree five adjacent to a vertex of degree at most six (wernicke). Four statements. The proof is a discharging argument carried out directly on the rotation system, without triangulating.

**Sources.**

* Anton Kotzig, *Príspevok k teórii eulerovských polyédrov (Contribution to the theory of Eulerian polyhedra)*, Mat.-Fyz. Časopis Slovensk. Akad. Vied 5 (1955) 101–113 (in Slovak): the light edge theorem for 3-connected planar graphs.
* Daniel W. Cranston, Douglas B. West, *An introduction to the discharging method via graph coloring*, arXiv:1306.4434v2, Section 3.1 (light edges), Lemma 3.2 and its proof; published in Discrete Math. 340 (2017) 766–793, doi:10.1016/j.disc.2016.11.022. [free full text](https://arxiv.org/pdf/1306.4434) (arXiv)
* Oleg V. Borodin, *On the total coloring of planar graphs*, J. Reine Angew. Math. 394 (1989) 180–185: the light edge theorem for planar graphs of minimum degree at least three. [doi:10.1515/crll.1989.394.180](https://doi.org/10.1515/crll.1989.394.180)
* Paul Wernicke, *Über den kartographischen Vierfarbensatz*, Math. Ann. 58 (1904) 413–426: a planar graph of minimum degree five has a 5-vertex adjacent to a 5- or 6-vertex. [doi:10.1007/BF01444968](https://doi.org/10.1007/BF01444968) · [free full text](https://zenodo.org/record/1428228)

## Borodin's light triangles in planar graphs of minimum degree five

Palomar: [PALOMAR-2026-11-01-000024](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-01-000024&version=2) (version 2) · code: [jtraverso/borodin-light-triangles @ 5a2639b](https://github.com/jtraverso/borodin-light-triangles/tree/5a2639b3fc7d14491f1c79de46fa49cb38c64ddf) · [archived copy](https://github.com/PalomarArchive/jtraverso--borodin-light-triangles--5777cc51dc6e/tree/palomar/PALOMAR-2026-11-01-000024-v2/5a2639b3fc7d14491f1c79de46fa49cb38c64ddf)

**What is proved.** A Lean 4 / Mathlib formalization of Borodin's theorem on light triangles, for finite simple graphs with the combinatorial planarity (genus-zero rotation systems) of the registered entry Kuratowski's theorem. The weight of a triangle is the sum of the degrees of its vertices. Every plane map of a graph of minimum degree at least five has a face of length three of weight at most 17 (light_face), and hence a planar graph of minimum degree at least five has a triangle of weight at most 17 (light_triangle). Two statements. The proof is a discharging argument run on the rotation system, with face charges in place of an edge-maximal counterexample; the local analysis at 5-vertices (32768 configurations of neighbour degrees capped at eight and corner types) is checked by decide in the kernel.

**Sources.**

* Oleg V. Borodin, *Solution of problems of Kotzig and Grünbaum concerning the isolation of cycles in planar graphs*, Mat. Zametki 46 (1989), no. 5, 9–12 (Russian); translated in Math. Notes 46 (1989) 835–837: a plane graph of minimum degree five has a 3-face of weight at most 17. [doi:10.1007/BF01139613](https://doi.org/10.1007/BF01139613)
* Daniel W. Cranston, Douglas B. West, *An introduction to the discharging method via graph coloring*, arXiv:1306.4434v2, Theorem 3.4 and its proof sketch (rules R1–R3); published in Discrete Math. 340 (2017) 766–793, doi:10.1016/j.disc.2016.11.022. [free full text](https://arxiv.org/pdf/1306.4434) (arXiv)

<details><summary>Background references</summary>

* Stanislav Jendrol', Heinz-Jürgen Voss, *Light subgraphs of graphs embedded in the plane—A survey*, Discrete Math. 313 (2013) 406–421. [doi:10.1016/j.disc.2012.11.007](https://doi.org/10.1016/j.disc.2012.11.007) · [free full text](https://www.sciencedirect.com/science/article/pii/S0012365X1200489X/pdf)

</details>

## Light stars and paths in planar graphs of minimum degree five (Jendrol'–Madaras)

Palomar: [PALOMAR-2026-11-01-000025](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-01-000025&version=1) (version 1) · code: [jtraverso/lebesgue-light-stars @ 76c43b6](https://github.com/jtraverso/lebesgue-light-stars/tree/76c43b645dc6dbf14dbf6d5151fac448a1c34835) · [archived copy](https://github.com/PalomarArchive/jtraverso--lebesgue-light-stars--768fd26189ef/tree/palomar/PALOMAR-2026-11-01-000025-v1/76c43b645dc6dbf14dbf6d5151fac448a1c34835)

**What is proved.** A Lean 4 / Mathlib formalization of Theorems 1, 2 and 3 of Jendrol' and Madaras (1996), for finite simple graphs with the combinatorial planarity (genus-zero rotation systems) of the registered entry Kuratowski's theorem. Every planar graph of minimum degree at least five has: a vertex X of degree five with three distinct neighbours A1, A2, A3 such that deg A1 = 5, deg A2 ≤ 6 and deg A3 ≤ 7, or deg A1 = deg A2 = deg A3 = 6 (light_star, Theorem 1; in particular a 5-vertex with three neighbours of degree at most seven, "Lebesgue's star"); a vertex of degree five with four distinct neighbours of degree at most ten (light_star4, Theorem 2); and a path on four vertices whose degrees sum to at most 23 (light_path4, Theorem 3). Three statements. The proofs are discharging arguments run on the rotation system with face charges instead of triangulating or using edge-maximal counterexamples; the local analyses (32768, 16384, 32768 and 100000 configurations) and the parity of an 11-cycle are checked by decide in the kernel.

**Sources.**

* Stanislav Jendrol', Tomáš Madaras, *On light subgraphs in plane graphs of minimum degree five*, Discuss. Math. Graph Theory 16 (1996) 207–217: Theorem 1 (light 3-stars, pp. 209–211), Theorem 2 (light 4-stars, pp. 211–213) and Theorem 3 (light 4-paths, pp. 213–214), with their proofs. [doi:10.7151/dmgt.1035](https://doi.org/10.7151/dmgt.1035)

<details><summary>Background references</summary>

* Stanislav Jendrol', Heinz-Jürgen Voss, *Light subgraphs of graphs embedded in the plane—A survey*, Discrete Math. 313 (2013) 406–421. [doi:10.1016/j.disc.2012.11.007](https://doi.org/10.1016/j.disc.2012.11.007) · [free full text](https://www.sciencedirect.com/science/article/pii/S0012365X1200489X/pdf)

</details>

## Light 3-stars and light pairs of faces in plane graphs of minimum face size five (Madaras)

Palomar: [PALOMAR-2026-11-01-000033](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-01-000033&version=2) (version 2) · code: [jtraverso/madaras-light-stars @ 4d897b0](https://github.com/jtraverso/madaras-light-stars/tree/4d897b00e73b0742ce0ef346a0a5dd2482ff3048) · [archived copy](https://github.com/PalomarArchive/jtraverso--madaras-light-stars--fec46a2c19c6/tree/palomar/PALOMAR-2026-11-01-000033-v2/4d897b00e73b0742ce0ef346a0a5dd2482ff3048)

**What is proved.** A Lean 4 / Mathlib formalization of Theorems 1.1 and 1.3 of Madaras (2004), for finite simple graphs with the combinatorial planarity (genus-zero rotation systems) of the registered entry Kuratowski's theorem. In every plane map of a finite simple graph of minimum degree at least three whose faces all have length at least five, some vertex x of degree three has three distinct neighbours a, b, c with deg a = deg b = 3 and deg c ≤ 4 (light_star3); in particular the star K1,3 is light, with degree sum at most 13. In the same setting, some face of length five shares an edge with a face of length at most six such that all vertices of both faces have degree at most nine (light_pair; the two faces may coincide when the graph is not 2-connected). Two statements. The proof of Theorem 1.1 is a discharging argument on the rotation system with charges deg − 4 and ℓ − 4 in which every face gives each corner at a 3-vertex a weight depending only on the degrees of the two neighbours along the face, and vertices of degree at least five give 1/5 to each 3-neighbour; the local inequalities are checked by decide in the kernel. This replaces the article's transfer of charge between adjacent 3-vertices. Theorem 1.3 is proved by a second discharging with charges 2 deg − 6 and ℓ − 6: vertices give their charge to their corners, and every face gives 1/5 across each edge to an adjacent poor face (length five, all degrees at most five, at most one of degree at least four).

**Sources.**

* Tomáš Madaras, *On the structure of plane graphs of minimum face size 5*, Discuss. Math. Graph Theory 24 (2004) 403–411: Theorems 1.1 and 1.3 and their proofs. [doi:10.7151/dmgt.1239](https://doi.org/10.7151/dmgt.1239)

## Light paths and only paths in 3-connected planar graphs (Fabrici–Jendrol')

Palomar: [PALOMAR-2026-11-02-000013](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-02-000013&version=1) (version 1) · code: [jtraverso/fabrici-jendrol-light-paths @ 00ea06f](https://github.com/jtraverso/fabrici-jendrol-light-paths/tree/00ea06f84dc1b2b33d58a2b17361fc3a58189814) · [archived copy](https://github.com/PalomarArchive/jtraverso--fabrici-jendrol-light-paths--422e9fe618e5/tree/palomar/PALOMAR-2026-11-02-000013-v1/00ea06f84dc1b2b33d58a2b17361fc3a58189814)

**What is proved.** A Lean 4 / Mathlib formalization of the two theorems of Fabrici and Jendrol' (1997), for finite simple graphs with the combinatorial planarity (genus-zero rotation systems) of the registered entry Kuratowski's theorem. Theorem 1 (light_path): a 3-connected planar graph that contains a path on k ≥ 1 vertices contains such a path whose vertices all have degree at most 5k. Theorem 2 (only_paths_light): for every connected planar graph H that is not a path (not isomorphic to pathGraph on its vertex count) and every m, there is a 3-connected planar graph containing a copy of H in which every copy of H (an injective edge-preserving map) has a vertex of degree at least m. Two statements. Theorem 1 follows the proof reproduced in the Jendrol'–Voss survey (maximal counterexample, chords at major vertices, a major vertex with at most five major neighbours). Theorem 2 uses a different construction from the article's: H is completed to an edge-maximal planar graph, whose faces are triangles, and two chains of repeated stellations are inserted in every face, so that the light vertices induce disjoint paths; the result is a plane triangulation, hence 3-connected. The extremal example for 5k is not formalized.

**Sources.**

* Igor Fabrici, Stanislav Jendrol', *Subgraphs with restricted degrees of their vertices in planar 3-connected graphs*, Graphs and Combinatorics 13 (1997) 245–250: the 5k theorem for paths and the theorem that only paths are light. [doi:10.1007/BF03353001](https://doi.org/10.1007/BF03353001)

<details><summary>Background references</summary>

* Stanislav Jendrol', Heinz-Jürgen Voss, *Light subgraphs of graphs embedded in the plane and in the projective plane — a survey*, Section 5, Theorems 5.1 and 5.2 and their proofs. [doi:10.1016/j.disc.2012.11.007](https://doi.org/10.1016/j.disc.2012.11.007) · [free full text](https://www.sciencedirect.com/science/article/pii/S0012365X1200489X/pdf)

</details>

## Mader's theorem and Hadwiger's conjecture for t ≤ 4

Palomar: [PALOMAR-2026-10-16-000001](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-16-000001&version=2) (version 2) · code: [jtraverso/hadwiger-mader @ a1ffd32](https://github.com/jtraverso/hadwiger-mader/tree/a1ffd32233475c21ad474b2f80d57614911df9b0) · [archived copy](https://github.com/PalomarArchive/jtraverso--hadwiger-mader--a4b96dfb7362/tree/palomar/PALOMAR-2026-10-16-000001-v2/a1ffd32233475c21ad474b2f80d57614911df9b0)

**What is proved.** A Lean 4 / Mathlib formalization of Mader's theorem (a nonempty finite graph of average degree at least 2^(r−2) has a K_r minor), of Dirac's lemma (a graph without a K4 minor has a vertex of degree at most two, hence at most 2n − 3 edges for n ≥ 2), of Mader's bound for K5 (a graph on n ≥ 3 vertices with at least 3n − 5 edges has a K5 minor; equivalently, without a K5 minor it has at most 3n − 6 edges; added in version 2), and of Hadwiger's conjecture for t ≤ 4 (graphs without a K3 minor are 2-colourable, graphs without a K4 minor are 3-colourable). Minors are branch-set models.

**Sources.**

* W. Mader, *Homomorphieeigenschaften und mittlere Kantendichte von Graphen*, Mathematische Annalen 174 (1967), 265–268. [doi:10.1007/BF01364272](https://doi.org/10.1007/BF01364272)
* W. Mader, *Homomorphiesätze für Graphen*, Mathematische Annalen 178 (1968), 154–168.
* G. A. Dirac, *A property of 4-chromatic graphs and some remarks on critical graphs*, Journal of the London Mathematical Society 27 (1952), 85–92. [doi:10.1112/jlms/s1-27.1.85](https://doi.org/10.1112/jlms/s1-27.1.85)
* H. Hadwiger, *Über eine Klassifikation der Streckenkomplexe*, Vierteljahrsschrift der Naturforschenden Gesellschaft in Zürich 88 (1943), 133–142.

<details><summary>Background references</summary>

* Reinhard Diestel, *Graph Theory (5th edition)*, Graduate Texts in Mathematics 173, Springer (2017). [doi:10.1007/978-3-662-53622-3](https://doi.org/10.1007/978-3-662-53622-3)

</details>

## Chordal, split, threshold and cograph structure

Palomar: [PALOMAR-2026-10-18-000006](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-18-000006&version=1) (version 1) · code: [jtraverso/chordal-split-threshold-graphs @ ed65dcd](https://github.com/jtraverso/chordal-split-threshold-graphs/tree/ed65dcdc7339767d3e8e412420abbf54eae65ddb) · [archived copy](https://github.com/PalomarArchive/jtraverso--chordal-split-threshold-graphs--600d961f6749/tree/palomar/PALOMAR-2026-10-18-000006-v1/ed65dcdc7339767d3e8e412420abbf54eae65ddb)

**What is proved.** A Lean 4 / Mathlib formalization of classical structure theorems for finite simple graphs. Chordal graphs: every minimal a–b separator is a clique, a nonempty finite chordal graph has a simplicial vertex, and a connected non-complete one has two non-adjacent simplicial vertices (Dirac 1961); a finite graph is chordal iff it has a perfect elimination order (Fulkerson–Gross 1965), iff it is the intersection graph of subtrees of a finite tree (Gavril 1974); a nonempty finite chordal graph has treewidth ω − 1, and every finite graph has ω ≤ tw + 1. Split graphs: split iff the graph and its complement are chordal, iff no induced 2K₂, C₄ or C₅ (Földes–Hammer 1977). Threshold graphs: threshold iff no induced 2K₂, C₄ or P₄ (Chvátal–Hammer 1977), iff split and a cograph (no induced P₄). Mathlib has none of these graph classes; their definitions are stated in the Challenge.

**Sources.**

* G. A. Dirac, *On rigid circuit graphs*, Abhandlungen aus dem Mathematischen Seminar der Universität Hamburg 25 (1961), 71–76. [doi:10.1007/BF02992776](https://doi.org/10.1007/BF02992776)
* D. R. Fulkerson, O. A. Gross, *Incidence matrices and interval graphs*, Pacific Journal of Mathematics 15 (1965), 835–855. [doi:10.2140/pjm.1965.15.835](https://doi.org/10.2140/pjm.1965.15.835) · [free full text](http://msp.org/pjm/1965/15-3/pjm-v15-n3-p11-s.pdf)
* F. Gavril, *The intersection graphs of subtrees in trees are exactly the chordal graphs*, Journal of Combinatorial Theory, Series B 16 (1974), 47–56. [doi:10.1016/0095-8956(74)90094-X](https://doi.org/10.1016/0095-8956(74)90094-X) · [free full text](https://www.sciencedirect.com/science/article/pii/009589567490094X/pdf)
* S. Földes, P. L. Hammer, *Split graphs*, Proceedings of the 8th Southeastern Conference on Combinatorics, Graph Theory and Computing (1977), Congressus Numerantium XIX, 311–315.
* V. Chvátal, P. L. Hammer, *Aggregation of Inequalities in Integer Programming*, Annals of Discrete Mathematics 1 (1977), 145–162. [doi:10.1016/S0167-5060(08)70731-3](https://doi.org/10.1016/S0167-5060(08)70731-3)

<details><summary>Background references</summary>

* Reinhard Diestel, *Graph Theory*, Graduate Texts in Mathematics 173, 5th edition, Springer (2017), Chapter 12. [doi:10.1007/978-3-662-53622-3](https://doi.org/10.1007/978-3-662-53622-3)

</details>

## Complete minors and average degree (Kostochka–Thomason)

Palomar: [PALOMAR-2026-11-04-000001](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-04-000001&version=1) (version 1) · code: [jtraverso/kostochka-thomason-minors @ c7ddf34](https://github.com/jtraverso/kostochka-thomason-minors/tree/c7ddf34b1e4f9ba71932003c91176e2e6bb92d9f) · [archived copy](https://github.com/PalomarArchive/jtraverso--kostochka-thomason-minors--045d5f0fff3c/tree/palomar/PALOMAR-2026-11-04-000001-v1/c7ddf34b1e4f9ba71932003c91176e2e6bb92d9f)

**What is proved.** A Lean 4 / Mathlib formalization of the Kostochka–Thomason theorem, following the short proof of Alon, Krivelevich and Sudakov. complete_minor_of_edges (their Theorem 1): there is d0 such that for every integer d ≥ d0, every nonempty finite simple graph with at least d·|V| edges has the complete graph K_t as a minor for every natural number t ≤ d / (10 √(ln d)). kostochka_thomason: there is a constant c > 0 such that for every integer d ≥ 2, every nonempty finite simple graph with at least d·|V| edges (average degree at least 2d) has a K_t minor for every t ≤ c·d / √(ln d). Minors are branch-set models, with the definition of the registered entry Mader's theorem and Hadwiger's conjecture for t ≤ 4, whose library is a pinned dependency. Two statements; the thresholds d0 and c are existential (the proof gives d0 = ⌈exp(R0²)⌉ + 1 with R0 ≥ 1400).

**Sources.**

* Noga Alon, Michael Krivelevich, Benny Sudakov, *Complete minors and average degree – a short proof*, Journal of Graph Theory 103 (2023), 599–602; arXiv:2202.08530v2: Theorem 1, Lemma 2 and the proof of Theorem 1. [free full text](https://arxiv.org/pdf/2202.08530) (arXiv)
* A. V. Kostochka, *A lower bound for the Hadwiger number of graphs by their average degree*, Combinatorica 4 (1984), 307–316; announced in Metody Diskret. Analiz. 38 (1982), 37–58 (in Russian).
* Andrew Thomason, *An extremal function for contractions of graphs*, Mathematical Proceedings of the Cambridge Philosophical Society 95 (1984), 261–265.

## The crossing lemma for good drawings (Ajtai–Chvátal–Newborn–Szemerédi, Leighton)

Palomar: [PALOMAR-2026-11-30-000006](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-30-000006&version=1) (version 1) · code: [jtraverso/crossing-lemma @ 66d15be](https://github.com/jtraverso/crossing-lemma/tree/66d15be51a9994a3e74fb55dab67e0b546bfa521) · [archived copy](https://github.com/PalomarArchive/jtraverso--crossing-lemma--4555f20b0e79/tree/palomar/PALOMAR-2026-11-30-000006-v1/66d15be51a9994a3e74fb55dab67e0b546bfa521)

**What is proved.** A Lean 4 / Mathlib proof of the crossing lemma: a good drawing of a finite simple graph with n vertices and e ≥ 4n edges has at least e³/(64 n²) crossings (CrossingLemma.crossing_lemma, stated as e³ ≤ 64 n² |X| for a drawing with crossing set X), together with the linear bound e ≤ 3n + |X| (CrossingLemma.card_edgeFinset_le) and, as a sanity check on the definitions, that a graph has a good drawing without crossings exactly when it is planar (CrossingLemma.isPlanar_iff_nonempty_goodDrawing). Drawings are combinatorial: a drawing of G is a set X of crossings with, for every dart, the ordered list of crossings along its edge (reversed for the reverse dart); its planarization replaces every crossing by a vertex; a good drawing is one in which every crossing lies on exactly two edges without a common endpoint, two edges cross at most once, and the planarization is planar. Planarity is the rotation-system definition of the registered entries PALOMAR-2026-10-15-000005 and PALOMAR-2026-10-15-000018 (a rotation system of genus zero), copied verbatim. The correspondence of these notions with drawings and embeddings in the plane (the Heffter–Edmonds–Ringel rotation principle, and the fact that a drawing with the minimum number of crossings is good) is classical and not formalized; the bounds are therefore statements about all combinatorial good drawings, and so about the crossing number defined as the least |X| over them. Mathlib does not contain these results.

**Sources.**

* M. Ajtai, V. Chvátal, M. M. Newborn, E. Szemerédi, *Crossing-free subgraphs*, Theory and Practice of Combinatorics, North-Holland Mathematics Studies 60 (1982) 9–12. [doi:10.1016/S0304-0208(08)73484-4](https://doi.org/10.1016/S0304-0208(08)73484-4)
* M. Aigner, G. M. Ziegler, *Proofs from THE BOOK*, Springer; chapter on the crossing number (the probabilistic proof attributed to Chazelle, Sharir and Welzl).

<details><summary>Background references</summary>

* F. T. Leighton, *Complexity Issues in VLSI*, MIT Press, 1983.

</details>

## Ivančo's theorem on light edges of graphs on orientable surfaces

Palomar: [PALOMAR-2026-12-03-000047](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-03-000047&version=1) (version 1) · code: [jtraverso/ivanco-light-edges @ 37d2a5c](https://github.com/jtraverso/ivanco-light-edges/tree/37d2a5c89e727af713c2d22b5c93fe36c859bc3a) · [archived copy](https://github.com/PalomarArchive/jtraverso--ivanco-light-edges--1203be63a325/tree/palomar/PALOMAR-2026-12-03-000047-v1/37d2a5c89e727af713c2d22b5c93fe36c859bc3a)

**What is proved.** A Lean 4 / Mathlib formalization of J. Ivančo's extension of Kotzig's light edge theorem to orientable surfaces, for finite simple graphs with combinatorial embeddings (rotation systems, as in the registered entries Kuratowski's theorem and Kotzig's theorem on light edges). The weight of an edge uv is deg u + deg v, and G embeds in the orientable surface of genus g when some rotation system has Euler defect at most 2g. A graph of minimum degree at least three that embeds in the orientable surface of genus g has an edge of weight at most max(2g + 13, 4g + 7), i.e. at most 2g + 13 for g ≤ 3 and at most 4g + 7 for g ≥ 3 (ivanco, ivanco_of_le_three, ivanco_of_three_le); if moreover it is triangle-free, it has an edge of weight at most 8 for g = 0 and at most 4g + 5 for g ≥ 1 (ivanco_triangleFree_planar, ivanco_triangleFree). Five statements. The case g = 0 of the first is Kotzig's theorem, imported from PALOMAR-2026-11-01-000023; the cases g ≥ 1 are proved by a new discharging argument on the rotation system.

**Sources.**

* Jaroslav Ivančo, *The weight of a graph*, Fourth Czechoslovakian Symposium on Combinatorics, Graphs and Complexity (Prachatice, 1990), Ann. Discrete Math. 51, North-Holland, Amsterdam, 1992, 113–116 (MR 1206252).

<details><summary>Background references</summary>

* Stanislav Jendroľ, Milan Tuhárský, *A Kotzig type theorem for non-orientable surfaces*, Math. Slovaca 56 (2006), no. 3, 245–253 (DML-CZ 130967): Theorems 1 and 3 (Ivančo's results), Section 6.

</details>

## A theorem about a contractible and light edge (Dvořák–Škrekovski)

Palomar: [PALOMAR-2026-12-10-000013](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-10-000013&version=1) (version 1) · code: [jtraverso/dvorak-skrekovski-light-contractible-edge @ 5d86b06](https://github.com/jtraverso/dvorak-skrekovski-light-contractible-edge/tree/5d86b06fb8d590faae05043674a0ee2c5fa6fd31) · [archived copy](https://github.com/PalomarArchive/jtraverso--dvorak-skrekovski-light-contractible-edge--57d6f65953d1/tree/palomar/PALOMAR-2026-12-10-000013-v1/5d86b06fb8d590faae05043674a0ee2c5fa6fd31)

**What is proved.** A Lean 4 / Mathlib formalization of Z. Dvořák and R. Škrekovski, A theorem about a contractible and light edge (SIAM J. Discrete Math. 2006), for finite simple graphs with the combinatorial planarity (genus-zero rotation systems) of the registered entries Kuratowski's theorem and Kotzig's theorem on light edges. The weight of an edge uv is deg u + deg v. Theorem 3: every 3-connected planar graph with at least five vertices (other than K4) has an edge of weight at most 13 whose contraction is 3-connected, and one of weight at most 11 if the minimum degree is at least four (dvorak_skrekovski). Lemma 1: if a triangle xyz bounds a face (the graph with a new vertex joined to x, y, z only is planar) of a 3-connected planar graph with at least five vertices, there is an edge avoiding x, y, z of weight at most 13, and at most 11 if all other vertices have degree at least four (light_edge_avoiding_face). Corollary 1: every 3-connected planar graph is obtained from K4 by successive splittings of vertices of degree at most 11 through 3-connected planar graphs (splitConstructible). Three statements.

**Sources.**

* Zdeněk Dvořák, Riste Škrekovski, *A theorem about a contractible and light edge*, SIAM J. Discrete Math. 20 (2006), no. 1, 55–61. doi:10.1137/05062189X.

## Delcourt–Postle: graphs with no K_t minor are O(t log log t)-colourable (Theorems 1.5 and 1.6), with Lemma 2.5, Theorem 7.1, Theorem 2.3, the Norin–Postle bipartite density theorem and the colouring of small graphs

Palomar: [PALOMAR-2026-12-11-000009](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-11-000009&version=3) (version 3) · code: [jtraverso/delcourt-postle-small-graphs @ 1c41b71](https://github.com/jtraverso/delcourt-postle-small-graphs/tree/1c41b717d646c9c00c507244feb7914147dc1e4b) · [archived copy](https://github.com/PalomarArchive/jtraverso--delcourt-postle-small-graphs--c46be9099824/tree/palomar/PALOMAR-2026-12-11-000009-v3/1c41b717d646c9c00c507244feb7914147dc1e4b)

**What is proved.** A Lean 4 / Mathlib formalization of Delcourt and Postle, Reducing linear Hadwiger's conjecture to coloring small graphs (J. Amer. Math. Soc. 2024, arXiv:2108.01633v5). Version 3 proves the main results, Theorems 1.5 and 1.6, unconditionally. Setting: finite simple graphs (G : SimpleGraph V with [Fintype V]); a K_t minor is a branch-set model (CliqueMinors.MinorModel / IsMinor, the definition of the registered entry PALOMAR-2026-10-16-000001: disjoint nonempty connected branch sets, one per vertex of K_t, with an edge of G between any two); "k-connected" is Mader.IsKConnected (registered entry PALOMAR-2026-10-23-000016: more than k vertices, and connected after deleting any set of fewer than k vertices); χ is Mathlib's chromaticNumber (in ℕ∞) or "m-colourable" (Colorable m); G[S] is the induced subgraph G.induce S; log is the natural logarithm Real.log. The statements of versions 1 and 2 are for vertex types in an arbitrary universe; the four statements added in version 3 are for vertex types in Type (universe 0), which loses nothing since every finite graph is isomorphic to one on Fin n. Fourteen compared statements. (1) duchet_meyniel (Duchet–Meyniel 1982, the paper's Theorem 3.3 with 2t − 3 in place of 2(t − 1)): for t ≥ 2, if G has no K_t minor then every vertex set S contains an independent set I with |S| ≤ (2t − 3)|I|. (2) colorable_of_hallRatio (Lemma 3.1 and Corollary 3.2): if p is a natural number with p ≥ 1 and every vertex set S contains an independent set I with |S| ≤ p|I|, then G is ⌊(2 + max(log(|V|/p), 0))·p⌋-colourable. (3) colorable_of_not_isMinor: for t ≥ 2 a K_t-minor-free graph on n vertices is ⌊(2 + max(log(n/(2t − 3)), 0))·(2t − 3)⌋-colourable. (4) thm15_of_thm16 (Section 3): for every real C, if Thm16 C holds (the Prop stating Theorem 1.6 with constant C, see (14)), then there is C' > 0 such that for every t ≥ 3 every finite graph without a K_t minor is ⌈C' t log log t⌉-colourable. (5) little_lemma (Lemma 4.2): for reals r > 2, δ > 0 and a vertex set S with (r − 2)e(G[S]) > (r − 1)δ|S| + e(S, V∖S) (e(G[S]) written as inSum G S / 2 and e(S, V∖S) as outSum G S), some nonempty S' ⊆ S has |N(v) ∩ S'| ≥ δ and deg_G(v) ≤ r|N(v) ∩ S'| for every v ∈ S'. (6) small_dense_subgraph_of_np (Theorem 2.3 before its final appeal to Mader's lemma, assuming NPBipartite C₁, the Prop stating Theorem 4.1 with constant C₁, for an arbitrary real C₁): there is an integer C ≥ 1 such that for all integers 1 ≤ t ≤ k every finite graph with at least one vertex, at least Ck|V| edges and no K_t minor has a nonempty vertex set R with |R| ≤ C² t log³ t and e(G[R]) ≥ 2k|R|. (7) np_bipartite (Norin–Postle, Theorem 3.2 = Theorem 4.1 of the paper): there is a real C₁ such that for every t ≥ 3, every finite graph without a K_t minor and all disjoint vertex sets A, B, the number of edges between A and B is at most C₁ t √(log t) √(|A||B|) + (t − 2)(|A| + |B|). (8) small_dense_subgraph: the conclusion of (6) without hypothesis. (9) small_connected_subgraph_of_np (Theorem 2.3, assuming NPBipartite C₁ for an arbitrary real C₁): there is an integer C ≥ 1 such that for all integers 1 ≤ t ≤ k every finite graph with at least one vertex, at least Ck|V| edges and no K_t minor has a nonempty vertex set S with |S| ≤ C² t log³ t such that G[S] is k-connected. (10) small_connected_subgraph (Theorem 2.3): the conclusion of (9) without hypothesis. (11) exists_lemma25 (Lemma 2.5): there is a natural number C with Lemma25 C, where Lemma25 C says: for every t ≥ 3, every finite graph G and every natural number m such that every vertex set U with |U| ≤ C t log⁴ t and G[U] without a K_t minor has G[U] m-colourable (m plays the role of t·g₂.₅(G, t)), if G is not (Ct + Cm)-chromatic-separable and χ(G) ≥ 2(Ct + Cm), then G has a K_t minor. ChromSeparable G s (Definition 2.4) means that there are disjoint vertex sets U₁, U₂ with χ(G) ≤ χ(G[Uᵢ]) + s for i = 1, 2 (in ℕ∞). The constant is existential; C = 0 is impossible (the one-vertex graph with t = 3 violates Lemma25 0), so every witness has C ≥ 1. (12) exists_thm71 (Theorem 7.1): there is a natural number C ≥ 1 with Thm71 C, where Thm71 C says: for natural numbers m ≥ 1 and i ≤ m, with t = 3^m and a = 2^i·3^(m−i) (so t ≥ 3 is a power of three and a = (2/3)^i t is a positive integer), every finite graph G and every real φ ≥ 0 such that, for every natural number a' with t/√(log t) ≤ a' ≤ 14t and every vertex set S with |S| ≤ C a' log⁴ a' and G[S] without a K_{a'} minor, G[S] is ⌊a'φ⌋-colourable (φ is any upper bound for f₇.₁(G, t) over induced subgraphs): if G is Ca-connected and G is not n-colourable for any natural number n < C(t + 276a(1 + φ)) (i.e. χ(G) ≥ C(t + 276a(1 + φ))), then WovenOn G V a 3a. WovenOn G W a b (Definition 5.12 relative to a vertex set W) means: for every injective R : Fin a → W, every index set I ⊆ Fin b and all S, T : Fin b → V with S i, T i ∈ W for i ∈ I, S injective on I, T injective on I, and S i = T j (i, j ∈ I) only if i = j, there are a K_a model M with every branch set inside W and R j in the j-th branch set, and walks q_i in G from S i to T i (i ∈ I) with all vertices in W and pairwise vertex-disjoint, such that a vertex of M lying on some q_i equals some R j and also some S k or T k with k ∈ I (modelVerts M is the union of the branch sets). (13) thm16 (Theorem 1.6): there is a real C with Thm16 C, for graphs on Type. Thm16 C says: for every integer t ≥ 3, every finite graph G with no K_t minor and every real φ ≥ 0 such that, for every natural number a with t/√(log t) ≤ a ≤ t, every subgraph H ≤ G (same vertex type) and every vertex set S with |S| ≤ C a log⁴ a such that H[S] has no K_a minor, H[S] is ⌊aφ⌋-colourable, G is ⌊C t (1 + φ)⌋-colourable. Taking φ = f₁.₆(G, t), the maximum of χ(H)/a over the same a and H, gives the paper's χ(G) ≤ C t (1 + f₁.₆(G, t)); the formulation with an arbitrary upper bound φ is equivalent. Every witness C is positive (for C ≤ 0 the one-vertex graph with t = 3 is a counterexample). The paper's C₁.₆ is an integer; the compared statement only asserts a real C, and the proof supplies C = 3⁹·C₇.₁ with the natural number C₇.₁ ≥ 1 of (12) (the value is not part of the compared statement). (14) thm15 (Theorem 1.5): there is a real C' > 0 such that for every integer t ≥ 3 and every finite graph G on a type in Type with no K_t minor, G is ⌈C' t log log t⌉-colourable. For t ≥ 3, log log t > 0 (log log 3 ≈ 0.094), so the bound is a positive integer; t = 1, 2 are not covered (log log 2 < 0). The constants C₁, C (in (6)–(14)) and C' are existential: no explicit values are claimed.

**Sources.**

* Michelle Delcourt, Luke Postle, *Reducing linear Hadwiger's conjecture to coloring small graphs*, Journal of the American Mathematical Society (2024); arXiv:2108.01633v5: Theorems 1.5 and 1.6; Section 3 (Lemma 3.1, Corollary 3.2, Theorem 3.3, proof of Theorem 1.5 from Theorem 1.6); Lemma 4.2, Theorem 2.3 (Section 4.2), Theorem 4.1 (through Norin–Postle); Section 5 (Lemmas 5.3, 5.11, 5.13, 5.14, 5.15, Theorems 5.1, 5.6, 5.8); Section 6 (Corollary 6.1, Lemmas 6.2, 6.4, 2.5); Section 7 (Theorem 7.1, proof of Theorem 1.6). [free full text](https://arxiv.org/pdf/2108.01633) (arXiv)
* Sergey Norin, Luke Postle, *Connectivity and choosability of graphs with no K_t minor*, arXiv:2004.10367v1: Section 3, Lemma 3.1 and Theorem 3.2 (Theorem 4.1 of Delcourt–Postle). [free full text](https://arxiv.org/pdf/2004.10367) (arXiv)
* Sergey Norin, Luke Postle, Zi-Xia Song, *Breaking the degeneracy barrier for coloring graphs with no K_t minor*, arXiv:1910.09378v2: Lemma 3.5 (the statement of Delcourt–Postle's Lemma 5.11) and its proof. [free full text](https://arxiv.org/pdf/1910.09378) (arXiv)
* Ken-ichi Kawarabayashi, *On the connectivity of minimum and minimal counterexamples to Hadwiger's Conjecture*, J. Combin. Theory Ser. B 97 (2007) 144–150, statement (3.1) and its proof (Lemma 5.14 of Delcourt–Postle). [doi:10.1016/j.jctb.2006.04.004](https://doi.org/10.1016/j.jctb.2006.04.004) · [free full text](https://www.sciencedirect.com/science/article/pii/S0095895606000487/pdf)
* Pierre Duchet, Henri Meyniel, *On Hadwiger's number and the stability number*, P. Duchet, H. Meyniel, On Hadwiger's number and the stability number, Annals of Discrete Mathematics 13 (1982), 71–74.

[← Back to the list](../README.md)
