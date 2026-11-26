# Recently registered: details

[← Back to the list](../README.md)

## Overfull criteria for edge colouring (Plantholt; Chen–Cao; Cao–Chen–Jing–Shan), unified

Palomar: [PALOMAR-2026-11-08-000004](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-08-000004&version=1) (version 1) · code: [jtraverso/overfull-criteria @ 2af917d](https://github.com/jtraverso/overfull-criteria/tree/2af917da6f41ebf2275c4ee4b21d5861e02fac49) · [archived copy](https://github.com/PalomarArchive/jtraverso--overfull-criteria--2e39e1179caf/tree/palomar/PALOMAR-2026-11-08-000004-v1/2af917da6f41ebf2275c4ee4b21d5861e02fac49)

**What is proved.** A thin wrapper that restates, in one vocabulary and with Mathlib definitions only, the overfull criteria proved in PALOMAR-2026-11-04-000016 and PALOMAR-2026-11-04-000009. class_two_iff_overfull_subgraph: a finite simple graph of even order n with 12 n ≤ 7 (3δ − Δ) is of class two (its line graph is not Δ-colourable) iff it has a Δ-overfull subgraph (odd order at least 3, more than Δ (|V(H)| − 1)/2 edges); this is Plantholt's criterion with Chetwynd–Hilton's 6/7. critical_overfull: a Δ-critical graph (connected, class two, every edge-deleted subgraph Δ-colourable) with 2n + 5δ ≤ 3Δ + 6 (Chen–Cao), or 3n + 7δ ≤ 4Δ + 10 (Cao–Chen–Jing–Shan, variant), or 3n + 7δ ≤ 4Δ + 17 and n + δ ≥ 27 (Cao–Chen–Jing–Shan) has odd order, is overfull (|E| > Δ ⌊n/2⌋), and so is a Δ-overfull subgraph of itself. The only new proof is the elementary step from overfullness to odd order at least 3 (degree sum) and the conversion to the subgraph form. Two statements; no definitions beyond Mathlib's.

**Sources.**

* Michael J. Plantholt, *Overfull conjecture for graphs with high minimum degree*, Journal of Graph Theory 47 (2004), 73–80: Theorem 1.2. [doi:10.1002/jgt.20013](https://doi.org/10.1002/jgt.20013)
* Yan Cao, Guantao Chen, Guangming Jing, Songling Shan, *The overfullness of graphs with small minimum degree and large maximum degree*, SIAM Journal on Discrete Mathematics 36 (2022), 2258–2270: Theorem 1.2. [free full text](https://arxiv.org/pdf/2105.05333) (arXiv)
* Yonglei Chen, Yan Cao, *Short brooms in edge-chromatic critical graphs*, arXiv:2512.07252v2: Theorem 1.3. [free full text](https://arxiv.org/pdf/2512.07252) (arXiv)

## Nearly Quadratic Additive Gaps for Edge-Clique Partitions of Split Graphs

Palomar: [PALOMAR-2026-11-22-000012](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-22-000012&version=1) (version 1) · code: [jtraverso/split-clique-partition-gap @ ccb5444](https://github.com/jtraverso/split-clique-partition-gap/tree/ccb5444b2ecdff9de1d6221133633a25a224953d) · [archived copy](https://github.com/PalomarArchive/jtraverso--split-clique-partition-gap--6582873a5c40/tree/ccb5444b2ecdff9de1d6221133633a25a224953d)

**What is proved.** For all sufficiently large n there is an n-vertex split graph that stays connected after removing any set of fewer than ceiling(n/5) vertices. Its exact edge-clique partition number exceeds the fractional optimum by at least a positive constant times n^2 (log n)^(-5/2) times exp(-2 sqrt(log(24/7) log n)). The same lower bound holds with the fractional optimum restricted to cliques of order at most four. The construction combines a local triangle-packing obstruction, a signed weight estimate on affine blocks, and host assignments in a split graph.

**Sources.**

* Juan Pablo Traverso Gianini, *Nearly Quadratic Additive Gaps for Edge-Clique Partitions of Split Graphs*, https://github.com/jtraverso/split-clique-partition-gap/tree/45a332df5197146f0fb576fb5fdef77e4303a785/preprints/SPLITGAP.

## Robust expanders: spanning structures and Hamilton decompositions

Palomar: [PALOMAR-2026-11-22-000032](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-22-000032&version=1) (version 1) · code: [jtraverso/overfull-criteria @ ce7f10c](https://github.com/jtraverso/overfull-criteria/tree/ce7f10c99acd753956f214fa93f1b9f48ecba654) · [archived copy](https://github.com/PalomarArchive/jtraverso--overfull-criteria--2e39e1179caf/tree/ce7f10c99acd753956f214fa93f1b9f48ecba654)

**What is proved.** Seven Lean results on robust expansion. Fixed-cardinality sampling preserves robust out-expansion with an explicit expansion parameter and failure bound. Sufficiently large robust outexpanders of linear minimum semidegree have a Hamilton cycle. Robust graphs of linear minimum degree admit spanning vertex-disjoint paths between prescribed pairs. Almost regular robust graphs admit edge-disjoint realizations of small layouts with a robust remainder. The final three results prove approximate and exact Hamilton decompositions for regular digraphs and exact Hamilton decompositions for even-regular graphs.

**Sources.**

* Allan Lo, Viresh Patel, *Hamilton cycles in sparse robustly expanding digraphs*, Theorem 1.3, the Hamilton cycle conclusion at an eventual threshold for fixed parameters and linear minimum semidegree. [free full text](https://arxiv.org/pdf/1507.04472) (arXiv)
* Yuping Gao, Songling Shan, *Linear arboricity of robust expanders*, Lemma 2.8 and Theorem 2.12. [free full text](https://arxiv.org/pdf/2405.18494) (arXiv)
* António Girão, Bertille Granet, Daniela Kühn, Allan Lo, Deryk Osthus, *Path decompositions of tournaments*, Lemmas 7.3 and 14.3. [free full text](https://arxiv.org/pdf/2010.14158) (arXiv)
* Guantao Chen, Jessica McDonald, Songling Shan, *Towards the Overfull Conjecture II*, Lemmas 3.14 and 3.15 and Theorem 5.5. [free full text](https://arxiv.org/pdf/2607.02270) (arXiv)
* Deryk Osthus, Katherine Staden, *Approximate Hamilton decompositions of robustly expanding regular digraphs*, Theorem 1.1, existence conclusion. [free full text](https://arxiv.org/pdf/1206.2810) (arXiv)
* Daniela Kühn, Deryk Osthus, *Hamilton decompositions of regular expanders: a proof of Kelly's conjecture for large tournaments*, Theorem 1.2, existence of directed Hamilton decompositions. [free full text](https://arxiv.org/pdf/1202.6219) (arXiv)
* Daniela Kühn, Deryk Osthus, *Hamilton decompositions of regular expanders: applications*, Theorem 1.2, equivalently CMS Theorem 5.5 in the even-degree case. [free full text](https://arxiv.org/pdf/1203.0659) (arXiv)

## Stability of the Clique Partition Gap in Split Graphs

Palomar: [PALOMAR-2026-11-23-000028](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-23-000028&version=1) (version 1) · code: [jtraverso/split-clique-partition-gap-ii @ cf86a53](https://github.com/jtraverso/split-clique-partition-gap-ii/tree/cf86a53a6aa6e6db6b5e55c36381edbeb80ec200) · [archived copy](https://github.com/PalomarArchive/jtraverso--split-clique-partition-gap-ii--7ea79274f46e/tree/cf86a53a6aa6e6db6b5e55c36381edbeb80ec200)

**What is proved.** In a finite split graph whose host neighborhoods are independent in the residual core graph, a proper assignment missing L required pairs realizes the residual integral-fractional packing gap to within 2L. Deleting q crossing edges from a complete assignment changes the gap by at most 2q. For a split presentation with core size c and at least 2c hosts, the gap is at most twice the sum of endpoint omissions in excess of floor(c/2).

**Sources.**

* Juan Pablo Traverso Gianini, *Stability of the Clique Partition Gap in Split Graphs*, Split Gap II, preprint 1.0, Theorem 1, Corollary 5 and Corollary 8 (equation 10). [doi:10.5281/zenodo.24452724](https://doi.org/10.5281/zenodo.24452724) · [free full text](https://doi.org/10.5281/zenodo.24452724) (Zenodo)

<details><summary>Background references</summary>

* Juan Pablo Traverso Gianini, *Nearly Quadratic Additive Gaps for Edge-Clique Partitions of Split Graphs*, Split Gap I, Lemma 2.1. [doi:10.5281/zenodo.24408988](https://doi.org/10.5281/zenodo.24408988) · [free full text](https://doi.org/10.5281/zenodo.24408988) (Zenodo)

</details>

## Towards the Overfull Conjecture II in Lean

Palomar: [PALOMAR-2026-11-24-000003](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-24-000003&version=1) (version 1) · code: [jtraverso/overfull-criteria @ 932d0cd](https://github.com/jtraverso/overfull-criteria/tree/932d0cd927c8e3f6d3993e76087363d122f2fdcb) · [archived copy](https://github.com/PalomarArchive/jtraverso--overfull-criteria--2e39e1179caf/tree/palomar/PALOMAR-2026-11-24-000003-v1/932d0cd927c8e3f6d3993e76087363d122f2fdcb)

**What is proved.** A Lean formalization of the two main theorems of Chen, McDonald, and Shan. Theorem 1.3 proves the overfull criterion for sufficiently large robust expanders with linear maximum degree, weak Vizing adjacency, and few vertices of large degree deficit. Theorem 1.4 gives the criterion for sufficiently large simple graphs whose maximum degree is at least (1 + epsilon) times half the order, for every fixed positive epsilon. The proof includes the reduction to critical graphs, the two stopping routes, and the coloring of the canonical completion.

**Sources.**

* Guantao Chen, Jessica McDonald, Songling Shan, *Towards the Overfull Conjecture II*, Theorems 1.3 and 1.4 of v1, with the reduction and proof in Sections 2–5. [free full text](https://arxiv.org/pdf/2607.02270) (arXiv)
* Yan Cao, Guantao Chen, *On the average degree of edge chromatic critical graphs II*, The asymptotic average-degree estimate used as Lemma 2.4 of Chen–McDonald–Shan. [doi:10.1016/j.jctb.2020.07.007](https://doi.org/10.1016/j.jctb.2020.07.007) · [free full text](https://doi.org/10.1016/j.jctb.2020.07.007)
* Daniela Kühn, Deryk Osthus, *Hamilton decompositions of regular expanders: applications*, Theorem 1.2, existence of undirected Hamilton decompositions at even degree. [free full text](https://arxiv.org/pdf/1203.0659) (arXiv)

## Physical host recovery and gap preservation after random crossing-edge deletions

Palomar: [PALOMAR-2026-11-26-000005](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-26-000005&version=1) (version 1) · code: [jtraverso/split-clique-partition-gap @ 211344a](https://github.com/jtraverso/split-clique-partition-gap/tree/211344a482c4f94fc8b3101cf039f10827180b96) · [archived copy](https://github.com/PalomarArchive/jtraverso--split-clique-partition-gap--6582873a5c40/tree/palomar/PALOMAR-2026-11-26-000005-v1/211344a482c4f94fc8b3101cf039f10827180b96)

[← Back to the list](../README.md)
