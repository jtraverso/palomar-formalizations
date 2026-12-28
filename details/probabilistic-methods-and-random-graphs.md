# Probabilistic methods and random graphs: details

[← Back to the list](../README.md)

## Graphs of large girth and large chromatic number: Erdős, Mycielski, and the fractional chromatic number of Mycielski graphs

Palomar: [PALOMAR-2026-10-17-000009](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-17-000009&version=2) (version 2) · code: [jtraverso/erdos-girth-chromatic @ 05407c1](https://github.com/jtraverso/erdos-girth-chromatic/tree/05407c110b29ebb412667c688b2758d23bc744dd) · [archived copy](https://github.com/PalomarArchive/jtraverso--erdos-girth-chromatic--0532ff066cce/tree/palomar/PALOMAR-2026-10-17-000009-v2/05407c110b29ebb412667c688b2758d23bc744dd)

**What is proved.** A Lean 4 / Mathlib formalization of three classical results on graphs with large chromatic number. (1) Erdős' 1959 theorem: for every g and k there is a finite graph with girth greater than g and chromatic number greater than k, in the structural form given by the probabilistic argument (for every ε > 0 and all large n, a graph on n vertices with girth greater than g whose independent sets have fewer than εn vertices). (2) Mycielski's 1955 construction M(G): it preserves and reflects triangle-freeness, M(G) is (k+1)-colourable exactly when G is k-colourable, χ(M(G)) = χ(G) + 1 for every finite G, and iterating from K₂ gives triangle-free graphs with 3·2ⁿ − 1 vertices and chromatic number n + 2. (3) Larsen, Propp and Ullman (1995): for the fractional chromatic number χ_f (least total weight of a fractional colouring by independent sets), χ_f(M(G)) = χ_f(G) + 1/χ_f(G) for every finite graph G with at least one vertex. Version 2 adds (2) and (3); the statements of version 1 are unchanged. Mathlib has girth and chromatic number but none of these theorems, and no fractional chromatic number.

**Sources.**

* Paul Erdős, *Graph Theory and Probability*, Canadian Journal of Mathematics 11 (1959), 34–38. [doi:10.4153/CJM-1959-003-9](https://doi.org/10.4153/CJM-1959-003-9) · [free full text](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/154EF813293BC7D0652C4CBCD9D18E84/S0008414X00002947a.pdf/div-class-title-graph-theory-and-probability-div.pdf)
* Jan Mycielski, *Sur le coloriage des graphs*, Colloquium Mathematicum 3 (1955), 161–162. [doi:10.4064/cm-3-2-161-162](https://doi.org/10.4064/cm-3-2-161-162) · [free full text](https://www.impan.pl/shop/publication/transaction/download/product/94136?download.pdf)
* Michael Larsen, James Propp, Daniel Ullman, *The fractional chromatic number of Mycielski's graphs*, Journal of Graph Theory 19 (1995), 411–416. [doi:10.1002/jgt.3190190313](https://doi.org/10.1002/jgt.3190190313)

## The Lovász Local Lemma and two applications

Palomar: [PALOMAR-2026-10-20-000004](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-20-000004&version=1) (version 1) · code: [jtraverso/lovasz-local-lemma @ 9d020fa](https://github.com/jtraverso/lovasz-local-lemma/tree/9d020fa8fb20e9426c2d6780a3cfab4a68794d89) · [archived copy](https://github.com/PalomarArchive/jtraverso--lovasz-local-lemma--3b6f209cddb3/tree/palomar/PALOMAR-2026-10-20-000004-v1/9d020fa8fb20e9426c2d6780a3cfab4a68794d89)

**What is proved.** A Lean 4 / Mathlib formalization of the Lovász Local Lemma for finitely many events in a probability space with a dependency graph (each event mutually independent, in the sense of Mathlib's `ProbabilityTheory.Indep` of generated σ-algebras, of its non-neighbours), in its general form (P(A_i) ≤ x_i ∏_{j∼i}(1 − x_j) implies P(no event) ≥ ∏(1 − x_i)) and its symmetric form (e p (d + 1) ≤ 1 implies P(no event) > 0); and of two applications: Spencer's Ramsey lower bound (if 2e(C(k,2)C(n,k−2) + 1) ≤ 2^C(k,2) then R(k,k) > n) and the Erdős–Lovász property B theorem for k-uniform hypergraphs (each edge meeting at most d others with e(d + 1) ≤ 2^(k−1); and the case where every vertex lies in at most k edges, for k ≥ 9). Mathlib has independence and product measures but not the Local Lemma.

**Sources.**

* P. Erdős, L. Lovász, *Problems and results on 3-chromatic hypergraphs and some related questions*, Infinite and Finite Sets (Colloq. Keszthely, 1973), Colloq. Math. Soc. János Bolyai 10, North-Holland (1975), 609–627.
* Joel Spencer, *Asymptotic lower bounds for Ramsey functions*, Discrete Mathematics 20 (1977), 69–76. [doi:10.1016/0012-365X(77)90044-9](https://doi.org/10.1016/0012-365X(77)90044-9) · [free full text](https://www.sciencedirect.com/science/article/pii/0012365X77900449/pdf)

<details><summary>Background references</summary>

* Noga Alon, Joel H. Spencer, *The Probabilistic Method (3rd edition)*, Wiley (2008), Chapter 5. [doi:10.1002/9780470277331](https://doi.org/10.1002/9780470277331)

</details>

## Hamiltonicity and connectivity thresholds of the random graph G(n, p)

Palomar: [PALOMAR-2026-10-28-000021](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-28-000021&version=1) (version 1) · code: [jtraverso/random-graph-thresholds @ 86325fa](https://github.com/jtraverso/random-graph-thresholds/tree/86325faff71fb76c0769963525b69095fa0a6241) · [archived copy](https://github.com/PalomarArchive/jtraverso--random-graph-thresholds--8101b919ee82/tree/palomar/PALOMAR-2026-10-28-000021-v1/86325faff71fb76c0769963525b69095fa0a6241)

**What is proved.** A Lean 4 / Mathlib formalization of two classical threshold results for the binomial random graph G(n, p), modelled as a finite product probability space with one independent Bernoulli(p) coin per pair of vertices: Pósa's theorem (1976) that G(n, p) with p ≥ C log n / n is Hamiltonian with probability tending to 1, also stated with the explicit constant C = 80 (posa_eighty), and both sides of the Erdős–Rényi connectivity threshold (1959): G(n, (log n ± ω(n))/n) with ω(n) → ∞, the edge probability clipped to [0, 1], is connected with probability tending to 1, resp. 0. Hamiltonicity and connectivity are Mathlib's SimpleGraph.IsHamiltonian and SimpleGraph.Connected. Mathlib defines the binomial random graph as a measure on graphs (SimpleGraph.binomialRandom); this project uses its own finite product model instead, and these threshold theorems are not in Mathlib.

**Sources.**

* L. Pósa, *Hamiltonian circuits in random graphs*, Discrete Mathematics 14 (1976), 359–364. [doi:10.1016/0012-365X(76)90068-6](https://doi.org/10.1016/0012-365X(76)90068-6) · [free full text](https://doi.org/10.1016/0012-365x(76)90068-6)
* P. Erdős, A. Rényi, *On random graphs I*, Publicationes Mathematicae Debrecen 6 (1959), 290–297. [doi:10.5486/PMD.1959.6.3-4.12](https://doi.org/10.5486/PMD.1959.6.3-4.12)

## The Hamiltonicity threshold of the random graph G(n, p) (Komlós–Szemerédi)

Palomar: [PALOMAR-2026-11-01-000032](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-01-000032&version=1) (version 1) · code: [jtraverso/komlos-szemeredi-hamiltonicity @ 9a69e6d](https://github.com/jtraverso/komlos-szemeredi-hamiltonicity/tree/9a69e6d92eb29200d50580b9a54d07a4b37c28b8) · [archived copy](https://github.com/PalomarArchive/jtraverso--komlos-szemeredi-hamiltonicity--b380d65dec62/tree/palomar/PALOMAR-2026-11-01-000032-v1/9a69e6d92eb29200d50580b9a54d07a4b37c28b8)

**What is proved.** A Lean 4 / Mathlib formalization of the sharp Hamiltonicity threshold of the binomial random graph: if ω(n) → ∞, then G(n, (log n + log log n + ω(n))/n) is Hamiltonian with probability tending to 1, and G(n, (log n + log log n − ω(n))/n) is Hamiltonian with probability tending to 0 (Komlós–Szemerédi 1983; Bollobás 1984). The edge probability is clipped to [0, 1] (min 1 above, max 0 below). The statements are given in the finite product model of the registered entry PALOMAR-2026-10-28-000021 (one independent Bernoulli(p) coin per pair of distinct vertices of Fin n) and, as corollaries, for Mathlib's SimpleGraph.binomialRandom with the edge probability projected to [0, 1]. Hamiltonicity is Mathlib's SimpleGraph.IsHamiltonian.

**Sources.**

* J. Komlós, E. Szemerédi, *Limit distribution for the existence of Hamiltonian cycles in a random graph*, Discrete Mathematics 43 (1983), 55–63. [doi:10.1016/0012-365X(83)90021-3](https://doi.org/10.1016/0012-365X(83)90021-3) · [free full text](https://doi.org/10.1016/0012-365x(83)90021-3)
* M. Krivelevich, *Long paths and Hamiltonicity in random graphs*, arXiv:1507.00205: Hamiltonicity of G(n, p) at the sharp threshold (sparse expander and boosters). Published in Random Graphs, Geometry and Asymptotic Structure, LMS Student Texts 84, Cambridge University Press, 2016. [free full text](https://arxiv.org/pdf/1507.00205) (arXiv)

<details><summary>Background references</summary>

* B. Bollobás, *The evolution of sparse graphs*, Graph Theory and Combinatorics, Academic Press, 1984, 35–57.

</details>

## Pseudorandom hypergraph matchings (Ehard–Glock–Joos)

Palomar: [PALOMAR-2026-10-17-000004](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-17-000004&version=1) (version 1) · code: [jtraverso/pseudorandom-hypergraph-matchings @ 3957f3c](https://github.com/jtraverso/pseudorandom-hypergraph-matchings/tree/3957f3c0dbc34fd310cb5fecf7941fddc9ef6c8f) · [archived copy](https://github.com/PalomarArchive/jtraverso--pseudorandom-hypergraph-matchings--40c1ca802506/tree/palomar/PALOMAR-2026-10-17-000004-v1/3957f3c0dbc34fd310cb5fecf7941fddc9ef6c8f)

**What is proved.** A Lean 4 / Mathlib formalization of the main results of Ehard, Glock and Joos, "Pseudorandom hypergraph matchings" (Combin. Probab. Comput. 2020): Pippenger's theorem on almost perfect matchings in almost regular hypergraphs with small codegrees (Theorem 1.1); the existence of a matching M in any r-uniform hypergraph with Δ(H) ≤ Δ, codegrees ≤ Δ^{1−δ} and at most exp(Δ^{ε²}) edges such that ω(M) = (1 ± Δ^{−ε}) ω(E(H))/Δ simultaneously for up to exp(Δ^{ε²}) weight functions (Theorem 1.2, with ε = δ/(50r²)); the generalization to weight functions on ℓ-tuples of edges, under the same exponential cap on the number of edges and of weight functions (Theorem 1.3, the main theorem, with ε = δ/(50L²r²)); the concentration inequality for pattern weights under a uniformly random colouring (Theorem 3.1); and the existence of partial Steiner systems whose subgraph counts behave as in the random model (Theorem 4.1). The formal proof is self-contained over Mathlib: Freedman's and Bernstein's inequalities are proved inside the project, and the Molloy–Reed colouring theorem used as a black box in the paper is replaced by a self-contained nibble.

**Sources.**

* Stefan Ehard, Stefan Glock, Felix Joos, *Pseudorandom hypergraph matchings*, Combinatorics, Probability and Computing 29 (2020), 868–885; arXiv:1907.09946. [doi:10.1017/S0963548320000280](https://doi.org/10.1017/S0963548320000280) · [free full text](https://arxiv.org/pdf/1907.09946) (arXiv)

<details><summary>Background references</summary>

* Nicholas Pippenger, Joel Spencer, *Asymptotic behavior of the chromatic index for hypergraphs*, Journal of Combinatorial Theory, Series A 51 (1989), 24–42. [doi:10.1016/0097-3165(89)90074-5](https://doi.org/10.1016/0097-3165(89)90074-5) · [free full text](https://doi.org/10.1016/0097-3165(89)90074-5)
* Noga Alon, Raphael Yuster, *On a Hypergraph Matching Problem*, Graphs and Combinatorics 21 (2005), 377–384. [doi:10.1007/s00373-005-0628-x](https://doi.org/10.1007/s00373-005-0628-x)
* David A. Freedman, *On Tail Probabilities for Martingales*, The Annals of Probability 3 (1975), 100–118. [doi:10.1214/aop/1176996452](https://doi.org/10.1214/aop/1176996452) · [free full text](https://projecteuclid.org/journals/annals-of-probability/volume-3/issue-1/On-Tail-Probabilities-for-Martingales/10.1214/aop/1176996452.pdf)
* Michael Molloy, Bruce Reed, *Near-optimal list colorings*, Random Structures and Algorithms 17 (2000), 376–402. [doi:10.1002/1098-2418(200010/12)17:3/4<376::AID-RSA10>3.0.CO;2-0](https://doi.org/10.1002/1098-2418(200010/12)17:3/4<376::AID-RSA10>3.0.CO;2-0)

</details>

## The Moser–Tardos theorem (algorithmic Lovász Local Lemma)

Palomar: [PALOMAR-2026-10-29-000008](https://palomar-registry.org/entry.html?id=PALOMAR-2026-10-29-000008&version=1) (version 1) · code: [jtraverso/moser-tardos @ 5a3024a](https://github.com/jtraverso/moser-tardos/tree/5a3024a6d3eb442ac6925f9b3660b93c36cfb8b4) · [archived copy](https://github.com/PalomarArchive/jtraverso--moser-tardos--5ec56ed9b1a0/tree/palomar/PALOMAR-2026-10-29-000008-v1/5a3024a6d3eb442ac6925f9b3660b93c36cfb8b4)

**What is proved.** A Lean 4 / Mathlib formalization of the Moser–Tardos theorem in the variable setting: finitely many independent random variables with finite ranges, n events each determined by a finite set of variables, neighbours sharing a variable. If P(A_j) ≤ x_j ∏_{k ∈ Γ(j)} (1 − x_k) with 0 ≤ x_j < 1, the resampling algorithm (always resampling the first violated event), run on a random resampling table, resamples A_j at most x_j / (1 − x_j) times in expectation among its first t steps, for every t; the expected total number of resamplings is at most ∑_j x_j / (1 − x_j); the probability that it has not stopped after t steps is at most (∑_j x_j / (1 − x_j)) / t; and some assignment avoids all events (the Lovász Local Lemma in the variable setting). The proof formalizes witness trees built from the log, the τ-check coupling with the resampling table, and the Galton–Watson bound.

**Sources.**

* Robin A. Moser, Gábor Tardos, *A constructive proof of the general Lovász Local Lemma*, Journal of the ACM 57 (2010), no. 2, Article 11. [doi:10.1145/1667053.1667060](https://doi.org/10.1145/1667053.1667060)

## Counting matchings in near-regular hypergraphs: Glock-Joos-Kim-Kühn-Lichev, Theorem 3.5 without conflicts

Palomar: [PALOMAR-2026-11-19-000008](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-19-000008&version=1) (version 1) · code: [jtraverso/gjkkl-matching-count @ 2d51367](https://github.com/jtraverso/gjkkl-matching-count/tree/2d51367b7777a669de247e10b5e93229c8e06f1c) · [archived copy](https://github.com/PalomarArchive/jtraverso--gjkkl-matching-count--531f66fb4289/tree/palomar/PALOMAR-2026-11-19-000008-v1/2d51367b7777a669de247e10b5e93229c8e06f1c)

**What is proved.** A lower bound for the number of matchings of a given size in an almost regular uniform hypergraph with small codegrees. For every k >= 2 there is eps_0 > 0 such that for every eps in (0, eps_0) there is d_0 such that, for all d >= d_0, every k-uniform hypergraph H on n <= exp(d^{eps^3}) vertices with (1 - d^{-eps}) d <= delta(H) <= Delta(H) <= d and codegrees at most d^{1-eps} has, for every natural number m <= (1 - d^{-eps^3}) n / k, at least ((1 - d^{-eps^4}) d / e^{k-1})^m matchings with m edges. This is Theorem 3.5 of Glock, Joos, Kim, Kühn and Lichev, Conflict-free hypergraph matchings, in the case of an empty conflict system, stated for every integral size up to the paper's value of m. The proof analyses the random greedy matching process on a finite history tree: the remaining degrees follow the trajectory d(1 - tk/n)^{k-1}, tracked with explicit errors by Freedman's inequality for stopped supermartingales, and the count follows by comparing the probability of each sequence of chosen edges with the number of available edges at each step. The constants eps_0 = 1/(64k^2) and d_0 = max(2, 2^{16/eps}, (19200k^4)^{2/eps}) are explicit.

**Sources.**

* Stefan Glock, Felix Joos, Jaehoon Kim, Marcus Kühn, Lyuben Lichev, *Conflict-free hypergraph matchings*, J. Lond. Math. Soc. (2) 109(5) (2024), e12899; doi:10.1112/jlms.12899. [free full text](https://arxiv.org/pdf/2205.05564) (arXiv)

<details><summary>Background references</summary>

* David A. Freedman, *On tail probabilities for martingales*, Ann. Probab. 3(1) (1975), 100-118. [doi:10.1214/aop/1176996452](https://doi.org/10.1214/aop/1176996452) · [free full text](https://projecteuclid.org/journals/annals-of-probability/volume-3/issue-1/On-Tail-Probabilities-for-Martingales/10.1214/aop/1176996452.pdf)

</details>

## Frieze (1985): the weight of a random minimum spanning tree tends to ζ(3)/D

Palomar: [PALOMAR-2026-12-20-000043](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-20-000043&version=1) (version 1) · code: [jtraverso/frieze-random-mst-zeta3 @ a3ebc15](https://github.com/jtraverso/frieze-random-mst-zeta3/tree/a3ebc15c4210411f7e80b1eaba112dfa0566bb4c) · [archived copy](https://github.com/PalomarArchive/jtraverso--frieze-random-mst-zeta3--3e6ee463622f/tree/palomar/PALOMAR-2026-12-20-000043-v1/a3ebc15c4210411f7e80b1eaba112dfa0566bb4c)

**What is proved.** Frieze's theorem on the random minimum spanning tree, parts (1a) (convergence of the expectation) and (1b) (convergence in probability), for i.i.d. nonnegative edge weights with a general distribution F with finite mean and right derivative F'(0) = D > 0, and its uniform [0, 1] case. Definitions made here (Mathlib only, no dependency definitions): FriezeZeta3.KEdge n := {e : Sym2 (Fin n) // ¬ e.IsDiag}, the N = n(n − 1)/2 edges of the complete graph K_n on Fin n; FriezeZeta3.treeWeight w T, the sum of w e over the edges e of a graph T : SimpleGraph (Fin n), for w : KEdge n → ℝ; FriezeZeta3.mstWeight n w, the infimum (a minimum, for n ≥ 1) of treeWeight w T over all T : SimpleGraph (Fin n) with T.IsTree (Mathlib: connected and acyclic); for n = 0 there is no tree and the infimum over the empty family is 0 by Lean's convention. The random weights have the product law Measure.pi (fun _ : KEdge n => ν): one independent weight with law ν for each edge of K_n. Write ζ₃ := ∑' k : ℕ, 1 / (k + 1)^3 (a real number) and (H) for the hypotheses: ν is a probability measure on ℝ with ν (Set.Iio 0) = 0 (nonnegative weights), Integrable (fun x => x) ν (finite mean), and D is a real number with D > 0 and ν.real (Set.Iic x) / x → D as x → 0 from the right (Filter 𝓝[>] 0). (1) FriezeZeta3.frieze_mst: under (H), for every n : ℕ the map mstWeight n is integrable for Measure.pi (fun _ : KEdge n => ν), and the expectation ∫ w, mstWeight n w ∂(Measure.pi fun _ => ν) tends to ζ₃ / D as n → ∞. (2) FriezeZeta3.frieze_mst_prob: under (H), for every real ε > 0, the probability (Measure.pi fun _ : KEdge n => ν) {w | ε < |mstWeight n w − ζ₃ / D|} (an extended nonnegative real) tends to 0 as n → ∞. No finite-variance hypothesis is assumed. (3) FriezeZeta3.frieze_uniform: the conclusion of (1) for ν = volume.restrict (Set.Icc 0 1) (uniform [0, 1] weights), with limit ζ₃. (4) FriezeZeta3.frieze_uniform_prob: the conclusion of (2) for the same uniform ν, with limit ζ₃: for every ε > 0, the probability of {w | ε < |mstWeight n w − ζ₃|} tends to 0. (5) FriezeZeta3.zeta_three_eq: riemannZeta 3 = ζ₃ (the real series cast to ℂ), so the limits are ζ(3)/D and ζ(3). (6) FriezeZeta3.mstWeight_one: mstWeight 1 w = 0 for every w : KEdge 1 → ℝ (K_1 has no edge). (7) FriezeZeta3.mstWeight_two: mstWeight 2 w = w e for every w : KEdge 2 → ℝ and every e : KEdge 2 (K_2 has exactly one edge). Proof: for nonnegative weights and n ≥ 1, mstWeight n w = ∫_{t>0} (κ(G_w(t)) − 1) dt, where G_w(t) is the graph of the edges of weight ≤ t and κ counts its connected components (a forest with edge set A has |A| + κ(A) = n, and an exchange argument shows that the edges of weight ≤ t of a minimum spanning tree form a spanning forest of G_w(t)); by Tonelli the expectation is ∫_{t>0} (E κ(G(n, F(t))) − 1) dt. The expected number of components is bounded above and below by counting tree components of each size with Cayley's formula (imported from the registered entry PALOMAR-2026-10-16-000019) and small dense vertex sets with a union bound; with t = x/n and dominated convergence (dominating function e^(12 − D x / 4) on the region where F(t) ≥ D t / 2), the integral tends to ∫_0^∞ H(Dx) dx with H(c) = ∑_{k≥1} k^(k−2) c^(k−1) e^(−kc) / k!, which equals ∑_{k≥1} 1/(D k^3); the remaining range of t contributes at most ε_n ∫ (1 − F) with ε_n → 0. For (2): κ(G_w(t)) decreases in t, so the minimum spanning tree weight is at least a Riemann lower sum of κ − 1 at finitely many thresholds t = x/n; κ is at least the number of tree components with at most K vertices, whose variance is at most its mean plus K² F(t) n² (second moment over pairs of disjoint vertex sets); Chebyshev's inequality and the monotonicity of H give the lower tail P(L_n < ζ(3)/D − δ) → 0, and the upper tail follows from L_n ≥ 0 and the convergence of the expectation.

**Sources.**

* Alan M. Frieze, *On the value of a random minimum spanning tree problem*, Discrete Applied Mathematics 10 (1985), no. 1, 47–56. The Theorem on p. 47: (1a), for i.i.d. nonnegative edge lengths with distribution function F differentiable at 0 with D = F'(0) > 0 and finite mean, lim E(L_n) = ζ(3)/D; (1b), under finite variance, L_n → ζ(3)/D in probability. Sections "The uniform case" and "Extension to the general case". [doi:10.1016/0166-218X(85)90058-7](https://doi.org/10.1016/0166-218X(85)90058-7) · [free full text](https://doi.org/10.1016/0166-218x(85)90058-7)

[← Back to the list](../README.md)
