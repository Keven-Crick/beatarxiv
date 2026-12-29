# Beating Turán's 3/4 with at most 26 labels

A 3-graph has vertices and edges, and each edge is a set of three vertices.
K₅⁽³⁾ is the complete 3-graph on five vertices, with all ten triples as edges.
The Turán density π(K₅⁽³⁾) is the limit, as n grows, of the largest fraction
of all triples that a 3-graph on n vertices can have as edges without
containing K₅⁽³⁾.

Turán's construction splits the vertices into two halves and takes every
triple that meets both halves. Its density is 3/4, and Turán conjectured
that no construction does better. [Ma and Zhao](https://arxiv.org/abs/2612.29241v1)
disproved the conjecture on 17 December 2026.
[Teschke](https://github.com/Tchotchke/math-companions/tree/dbeb628d3c8979df5bb7ccdcd9040b05e7b874b0a9156194eca598a996ee19b1/turan-3graph-cliques)
then published explicit weighted patterns on 26 labels whose density is above 3/4.

**Goal.** Find a pattern on at most 26 labels that beats 3/4 by more.
The score is the excess over 3/4 in units of 10⁻¹⁷, rounded down.
The baseline is **77835**, from an excess of 84097/108045032598220500,
about 7.7835 × 10⁻¹³. The current verified record is **78595**
([`submissions/keven_crick_2026_k5_l26_78595.json`](submissions/keven_crick_2026_k5_l26_78595.json),
excess 261984949614645797967859/333333333335333333333337333333333336,
about 7.8595 × 10⁻¹³). The next target is **78596**.

This is not the best known lower bound on π(K₅⁽³⁾): a 552-label pattern
reaches about 3.86 × 10⁻¹² (score 385898); see "Why the cap is 26 labels".

## The pattern model

Use labels 0, …, L−1 with L ≤ 26. A pattern has three parts.

* A positive integer mass w_i for each label.
* A set of arrows. An arrow [i, j] is an ordered pair of different labels.
* A set of missing triples. Each is a set of three different labels,
  written [i, j, k] with i < j < k.

Every multiset of three labels is either missing or present.

| Multiset of labels | It is missing when |
| --- | --- |
| {i, i, i} | always |
| {i, i, j} with i ≠ j | the arrow [i, j] is listed (the doubled label comes first) |
| {i, j, k}, all different | the triple [i, j, k] is listed |

The pattern is **free of five-cliques** when every multiset of five labels
contains a missing multiset of three labels. For example {0, 0, 1, 3, 4}
contains {0, 0, 1}, {0, 1, 3} and {1, 3, 4}. A multiset that uses a label three
times contains {i, i, i}, so only multisets that use each label at most twice
matter. Teschke calls such patterns capacity-two patterns.

Let N be the sum of the masses. Let P be the sum of w_a·w_b·w_c over all
ordered triples (a, b, c) of labels whose multiset is missing. So {i, i, i}
adds w_i³, a listed arrow [i, j] adds 3·w_i²·w_j and a listed triple
adds 6·w_i·w_j·w_k.

A pattern that is free of five-cliques proves π(K₅⁽³⁾) ≥ 1 − P/N³.
Its excess over 3/4 is

```
1/4 − P/N³ = (N³ − 4P) / (4N³),
```

and its score is the integer part of 10¹⁷ · (N³ − 4P) / (4N³).

## Why a pattern gives a lower bound

Fix a pattern that is free of five-cliques and an integer m ≥ 1. Take
n = mN vertices and give label i to m·w_i of them. Three distinct vertices
form an edge when the multiset of their labels is present.

* **No K₅⁽³⁾.** Five distinct vertices carry a multiset of five labels.
  It contains a missing multiset of three labels. Three of the five vertices
  carry exactly those labels, so they do not form an edge.
* **Density.** Exactly m³(N³ − P) of the n³ ordered triples of vertices
  carry a present multiset. At most 3n² ordered triples repeat a vertex,
  and each remaining one is an edge counted six times. So the number of
  edges is at least (m³(N³ − P) − 3n²)/6. Divided by the number of all
  triples, n(n−1)(n−2)/6, this tends to 1 − P/N³ as m grows.
* **The limit.** The largest density of a 3-graph on n vertices without
  K₅⁽³⁾ does not increase with n, by averaging over induced subgraphs, and
  it tends to π(K₅⁽³⁾). Hence π(K₅⁽³⁾) ≥ 1 − P/N³.

The argument needs exactly two facts about the pattern: the condition on
multisets of five labels, and the values of N and P. The verifier checks
both exactly. This is the blow-up argument in the paragraph "Finite patterns"
of Teschke's introduction.

## What the verifier checks

1. **Shape.** A JSON object with exactly the keys `clique`, `weights`,
   `arrows` and `missing`. `clique` is 5. `weights` lists 1 to 26 integers
   from 1 to 10⁴⁰. Each arrow is a pair [i, j] of labels with i ≠ j, and no
   arrow repeats. Each missing triple satisfies 0 ≤ i < j < k < L, and no
   triple repeats. Booleans, floats and strings are not integers. The file
   has at most 262,144 bytes, no duplicate keys and no `NaN` or `Infinity`.
2. **Free of five-cliques.** The verifier tries all multisets of five
   labels, 142,506 of them for 26 labels, and looks for a missing multiset
   of three labels in each. A second search grows sorted lists of labels and
   keeps a list only while all its triples are present. Both searches are
   complete, and both must find nothing.
3. **Density.** It computes N and P from the definition with integers and
   requires N³ ≥ 4P. A pattern below 3/4 is rejected.
4. **Score.** It prints the integer part of 10¹⁷ · (N³ − 4P) / (4N³) as
   `metric_value`, with the exact excess as a fraction. A score of 2⁵³ or
   more is refused, see [the scale](#the-scale-of-the-score).

Leaving out an arrow or a triple raises the density, so an incomplete list
is the natural way to cheat. Step 2 is what stops it.

## Small examples

Turán's construction is the pattern with two labels of equal mass, no
arrows and no missing triples. Five labels chosen from two must repeat one
of them three times. N = 2 and P = 2, so N³ = 4P and the score is 0.

```json
{"clique": 5, "weights": [1, 1], "arrows": [], "missing": []}
```

Here is the same construction with each half split into three labels, 0 to 2
and 3 to 5. Now the arrows and triples inside each half must be listed.

```json
{"clique": 5, "weights": [1, 1, 1, 1, 1, 1],
 "arrows": [[0, 1], [0, 2], [1, 0], [1, 2], [2, 0], [2, 1],
            [3, 4], [3, 5], [4, 3], [4, 5], [5, 3], [5, 4]],
 "missing": [[0, 1, 2], [3, 4, 5]]}
```

N = 6 and P = 54, so the score is again 0. Without the arrow [0, 1] the
labels 0, 0, 1, 3, 3 form a five-clique: all ten of their triples are
present. Without the triple [0, 1, 2] the labels 0, 1, 2, 3, 3 do. The
self-test rejects both.

## Baseline and credit

* **The disproof** is due to Jie Ma and Ziyuan Zhao,
  [arXiv:2612.29241v1](https://arxiv.org/abs/2612.29241v1), Theorem 1.1:
  π(K_k⁽³⁾) > 1 − 4/(k−1)² for every k ≥ 5. Their construction for k = 5 has
  thirteen vertex classes and colours the pairs between some classes at
  random. Their argument fixes no parameter value. Teschke's comparison table puts
  the best excess of their displayed family near 5.04 × 10⁻²².
* **A first explicit number** is in Keven Crick's
  [Lean 4 verification](https://doi.org/10.5281/zenodo.25386074) of their
  argument, dated 18 December 2026. It proves an excess of at least
  5.73 × 10⁻¹⁸ for five vertices, on the same thirteen classes. It is not
  given as a pattern in the sense above, and on this scale it would score 0.
* **The baseline** is due to Matthew Teschke, "A 26-label counterexample
  and improved lower bounds for the Turán densities of 3-graph cliques", a
  preprint dated December 2026 and public in his repository since
  27 December 2026. Theorem 2 gives two patterns on 26 labels that are
  free of five-cliques, with (N, N³ − 4P) = (260929, 9321) and
  (432735, 252291). Their excesses are above 1.3117 × 10⁻¹³ and
  7.7835 × 10⁻¹³. The second pattern is the baseline. It is the best public
  pattern on at most 26 labels found on 29 December 2026, and it is Teschke's.
* **Verified improvement (78595)** is in
  [`submissions/keven_crick_2026_k5_l26_78595.json`](submissions/keven_crick_2026_k5_l26_78595.json)
  (Keven Crick, 29 December 2026). It retains Teschke's 26-label support
  (275 arrows and 857 missing triples; full credit for the support stays with
  Teschke) and re-optimizes the label masses via high-precision projected
  Newton KKT optimization on the simplex, rationalized to compact 13-digit
  total mass N = 1,000,000,000,002 (P = 250,000,000,000,714,045,151,159,062,606,096,425,
  N³ − 4P = 3,143,819,395,375,749,575,614,308, score **78595**, +760 over the
  baseline). Independently checked by exact-integer Bareiss curvature (ruling
  out another score unit inside the certified local ball on this fixed
  support), exact integer branch-and-bound over all 1,132 single- and
  640,146 double-omission support edits at fixed weights (0 affordable
  repairs), and a pure-core Lean 4.37.0 dual-ISA (`x86_64` + `aarch64`)
  formal verification.

[`data/baseline.json`](data/baseline.json) is the second pattern and
[`data/teschke_small.json`](data/teschke_small.json) is the first, with
score 13117. Both files were rebuilt for this folder from the table in the
paragraph "Compression" and the rule of Section 2 of the paper. The labels
are in the paper's order: six core blocks, the exceptional class T at
index 6, the rows of Y, the rows of S and nine classes Q. The verifier
recovers Teschke's N and N³ − 4P for both files. For the first it also
recovers P = 4441268793433942, the value his Lean theorem `missing_mass`
states, and the file agrees entry by entry with `lean/TuranK5/Data.lean`.
Upstream, Lean verifies the first pattern only. In both patterns every
listed arrow and triple is needed: dropping any one of them creates a
five-clique. That was checked once outside the self-test.

The paper is a preprint, posted as [hexagon:2612.09762v1](https://hexagonmath.org/abs/2612.09762)
on 28 December 2026 (CC BY 4.0). It is not on arXiv and has not been peer
reviewed. It states that AI systems assisted with discovery, search, review
and revision, and its Hexagon record labels the text as primarily
AI-generated and not checked by a human. The checks here do not rely on its
proofs.

On 29 December 2026 the Turán folder of the repository was unchanged since
its first commit. Web searches, a search of public repositories and the
[leaps-in-bounds](https://github.com/daniel-munro/leaps-in-bounds) registry
showed no better pattern on at most 26 labels.

## Why the cap is 26 labels

**Larger patterns do better, and they are outside this benchmark.**
Teschke's Theorem 1 gives π(K₅⁽³⁾) ≥ 3/4 + 3.8589895533 × 10⁻¹² as a limit
of finer and finer patterns. His Section 2 reaches 3.85898093169 × 10⁻¹²
with one pattern on 552 labels. Both would score 385898 here. Theorem 2
also has patterns with all masses equal to one on 143,693 labels.

The cap is 26 for three reasons.

* **A sourced baseline.** Both published small patterns have exactly 26
  labels. Teschke's Theorem 3 states that 26 is the minimum inside one
  restricted model (not checked here), and his open questions ask whether any weighted
  counterexample uses fewer. So the baseline is a published value for
  exactly this scope.
* **An exhaustive check.** The verifier must prove the condition on five
  labels for every pattern it accepts. With 26 labels both searches finish
  in about a quarter of a second, whatever the input.
* **The 552-label pattern does not fit the board's limits.** Written out, it
  has 128,926 arrows and 17,829,808 missing triples, against a witness size
  of about 1 MB. A complete search must extend 108,218,123 cliques of
  four labels. The pruned search of this verifier handles about 1.4 million
  of them per second, so it needs more than a minute where the limit is
  60 seconds. Teschke's own check of that pattern uses its symmetry. A
  verifier that trusts a symmetry it has not checked would be weaker, so the
  cap stays. For this folder the pattern was rebuilt once. Its excess is the
  fraction in the paper, and a compiled search over all 552 labels found
  no five-clique. That run is not part of the repository.

The same search checks Turán's construction split into 128 labels, which has
4.3 million cliques of four labels, in about three seconds. Benchmarks with
a larger cap can join this family later.

## The scale of the score

The proved upper bound below gives an excess under 0.019533. Times 10¹⁷
that is about 1.95 × 10¹⁵, below 2⁵³ ≈ 9.0 × 10¹⁵, so every score is an
integer that an IEEE double holds exactly. Times 10¹⁸ it would not be.
The verifier refuses a score of 2⁵³ or more. Such a score would contradict
the upper bound, so the refusal can only guard against an error.

An improvement of the excess by less than 10⁻¹⁷ may leave the score
unchanged. Near the baseline that is a relative change of about 1.3 × 10⁻⁵.

## Opposite bound

[Falgas-Ravry and Vaughan, §4.1](https://arxiv.org/abs/1110.1623v2) state
3/4 ≤ π(K₅) < 0.769533, computed with Flagmatic. Their summary table (§4.3)
credits the value to Baber's thesis (UCL, 2011). The excess is therefore
below 0.019533 and the score below **1,953,300,000,000,000**.

Two smaller upper bounds have been reported.
[Lidický and Volec, Table 2](https://arxiv.org/abs/2610.33850v1) give 0.757017.
A [public note](https://github.com/bacabyz/turan-k5-3-upper-bound) of
19 December 2026 claims 0.755308486127 and has not been peer reviewed. The
oldest and weakest of the three values is pinned here. None was re-derived.

The gap is wide. The best excess known is below 4 × 10⁻¹², and the upper
bounds allow more than 5 × 10⁻³.

## Searching

* **Masses.** With the lists fixed, the excess is a rational function of
  the masses, and multiplying all masses by one number does not change it.
  The two published patterns differ by a factor of six.
* **Structure.** Teschke's patterns start from a red and blue colouring of
  the pairs of labels, loops included, and keep the triples that see both
  colours. They then change the triples through one exceptional label.
  His Section 2 has a formula for the gain. His Theorem 3 states a bound on the excess
  of that model of 4.029026549 × 10⁻¹² under stated hypotheses, for any
  number of labels (not checked here). Other cores, several exceptional labels and patterns not
  built from a pair colouring are open.
* **Fewer labels.** A pattern on fewer than 26 labels with positive excess
  would answer one of Teschke's open questions. It is a valid witness here
  whatever its score, and it beats the record only with a higher score.

Each candidate is scored exactly in well under a second.

## Replay

```sh
python3 -I -O papers/turan-3graph-pattern-excess-k5-l26/verify.py --self-test
python3 -I -O papers/turan-3graph-pattern-excess-k5-l26/verify.py papers/turan-3graph-pattern-excess-k5-l26/data/baseline.json
python3 scripts/check_witness.py turan-3graph-pattern-excess-k5-l26 candidate.json
```

The self-test replays both of Teschke's patterns and the two Turán patterns
above, and it checks that none counts as an improvement. It then rejects 38
controls: patterns with an arrow or a triple removed, reversed arrows,
duplicates, an arrow [i, i], a triple with a repeated label, bad masses,
27 labels, a wrong clique size and patterns below 3/4.

A verified pattern is a finite certificate for a lower bound. It is not a
proof of optimality and not peer review.

## Sources and licence

* Matthew Teschke, "A 26-label counterexample and improved lower bounds for
  the Turán densities of 3-graph cliques", December 2026.
  [Paper source and Lean data](https://github.com/Tchotchke/math-companions/tree/dbeb628d3c8979df5bb7ccdcd9040b05e7b874b0a9156194eca598a996ee19b1/turan-3graph-cliques),
  commit `dbeb628d`, MIT licence. Read from the TeX source. Nothing from the
  repository was run.
* Jie Ma and Ziyuan Zhao, "Turán's conjecture for complete 3-uniform
  hypergraphs is false", [arXiv:2612.29241v1](https://arxiv.org/abs/2612.29241v1).
  The abstract and Sections 1 and 2 were read through fetch summaries.
* Victor Falgas-Ravry and Emil R. Vaughan, "On applications of Razborov's
  flag algebra calculus to extremal 3-graph theory",
  [arXiv:1110.1623v2](https://arxiv.org/abs/1110.1623v2), §4.1.
* Bernard Lidický and Jan Volec, "Solving Large SDPs from Flag Algebra
  Problems", [arXiv:2610.33850v1](https://arxiv.org/abs/2610.33850v1), Table 2.
* Keven Crick, Lean 4 verification of the Ma–Zhao disproof,
  [doi:10.5281/zenodo.25386074](https://doi.org/10.5281/zenodo.25386074), CC BY 4.0.

The two files under `data/` are derived from Teschke's repository and are
redistributed under its MIT licence.

> Copyright (c) 2026 Matthew Teschke
>
> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal
> in the Software without restriction, including without limitation the rights
> to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
> SOFTWARE.

The verifier in this folder is Apache-2.0, like the rest of the repository's code.
