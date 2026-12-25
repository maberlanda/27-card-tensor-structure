# 27-card tensor structure

**Can six sums tell us where all 27 cards ended up?** If the cards were
dealt and collected according to the rules below, six carefully chosen sums recover
the entire arrangement. They can also detect any arrangement that the
procedure cannot produce.

## Read the paper

| Edition | PDF | LaTeX source | Main text |
| --- | --- | --- | --- |
| English translation | [Read in English · 35 pages](paper-en/Paper.pdf) | [Paper.tex](paper-en/Paper.tex) | [body.tex](paper-en/body.tex) |
| Originale italiano | [Leggi in italiano · 34 pagine](paper/Articolo.pdf) | [Articolo.tex](paper/Articolo.tex) | [articolo_corpo.tex](paper/articolo_corpo.tex) |

**Maurizio Berlanda (2026)**

*Digitally Separable Permutations in Card Games on b<sup>m</sup> Positions*<br>
*Recognition and Reconstruction from Sums over Digital Fibers*

*Permutazioni digitalmente separabili nei giochi di carte su b<sup>m</sup> posizioni*<br>
*Riconoscimento e ricostruzione da somme su fibre digitali*

Both editions use the same section and theorem numbers and the same 29
references. The English PDF
links to the [Italian version used for the translation](https://github.com/maberlanda/27-card-tensor-structure/blob/25ee19267fb7a6760a64438eaff06c8d2896b4dc/paper/Articolo.pdf).

[Citation details](CITATION.cff) · [Notes on the earlier revision of December 14, 2026, in Italian](revisioni/REVISIONE_AB_2026-12-14.md)

## Six sums for 27 cards

Number the initial and final positions from 0 to 26. Write each initial
position using three base-three digits, including leading zeros.
For each digit position, group the cards by the value of that digit.
Each group of nine cards is a **digital fiber**.

For each of the three digit positions, record the sum of the final
positions of the cards in each of two groups. The third sum follows by
subtraction from $0+1+\cdots+26=351$.

For example, the cards starting at positions 0, 3, 6, …, 24 form the
fiber whose last digit is 0. In Example 7.1, their final positions sum
to 117. The sum for last digit 1 is 126, so the sum for last digit 2 is
$351-117-126=108$. Repeat this calculation for the other two digit
positions to recover all nine sums from six observations.

## What can the observations tell us?

**Reconstruction** assumes the rules were followed and asks where
every card ended up. **Recognition** starts with an arbitrary
arrangement and asks whether the procedure could have produced it.

The table gives the minimum number of exact observations needed in the
worst case (Propositions 6.9 and 6.9a). Each row uses just one kind of observation.

| Observations | Reconstruction | Recognition |
| --- | ---: | ---: |
| Fiber sums, 27 cards | **6** | **6** |
| Final positions of individual cards, 27 cards | **2** | **26** |
| Fiber sums, $N=b^m$ cards | $m(b-1)$ | $m(b-1)$ |
| Final positions of individual cards, $N=b^m$ cards | $b-1$ | $N-1$ |

Why do two cards suffice for reconstruction? After a complete cycle,
each digit position has its own permutation of 0, 1 and 2. The initial
positions 0 and 13 are written as 000 and 111 in base three. Their final positions
reveal how each digit position maps 0 and 1. The image of 2 is then
forced. For recognition, even 25 individual observations can leave an
ambiguity: swapping the two unseen cards in an otherwise unchanged deck
produces an impossible outcome without changing any observed position.

Choosing the next observation based on earlier answers cannot lower
any of these four worst-case minima for deterministic strategies.
The moves of the game itself are fixed in advance. The table counts
observations, not the work needed to compute a sum.

**Randomized strategies.** The same lower bounds hold on every outcome of the
procedure for zero-error randomized strategies, which stop and answer correctly
with probability one on every admissible input (Corollary 6.9b). On an
arrangement that the procedure cannot produce, recognition may stop earlier.
Strategies with a positive error probability are not covered.

**Mixed observations.** Suppose each step may use either a fiber sum or the
final position of one card, at the same unit cost. With exact data and
deterministic strategies, the worst-case minima are $b-1$ for reconstruction
and $m(b-1)$ for recognition (Corollary 6.9c). For 27 cards these are 2 and 6,
so mixing does not improve on the better single kind of observation.

## From dealing to permutations

For a deck of $N=b^m$ cards with integers $b,m\ge 2$, each of $m$ stages
deals cyclically into $b$ piles, preserving the order within each pile.
The collection order and any whole-deck reversal before dealing are
fixed in advance.

A stage rotates the digit positions. After a full cycle, each output
digit depends only on the corresponding input digit. These **digitally
separable permutations** form a group isomorphic to $\mathfrak{S}_b^m$.
Their permutation matrices have a unique Kronecker factorization into
$b \times b$ permutation matrices in the prescribed order.

For 27 cards, there are 216 distinct outcomes. Allowing an optional
reversal at each stage gives 1,728 procedures, eight per outcome.
The final arrangement therefore determines the local permutations
but does not reveal the full sequence of moves.

## Recovering the local permutations

Given the full permutation matrix, Corollary 4.4 uses fiber incidence
matrices to count how many cards from each fiber reach each destination
fiber at the same digit position. Dividing by the fiber size gives a
transport matrix. The arrangement is digitally separable exactly when
every transport matrix is a permutation matrix. These matrices are then
the local Kronecker factors.

Theorem 6.4 shows that no other permutation can reproduce the fiber
sums of a separable permutation. By Proposition 6.9, a fixed selection
of sums suffices for either task exactly when it contains at least
$b-1$ sums at each of the $m$ digit positions.

The sums also uniquely identify the arrangement if the game stops
before the cycle ends. After at least one but fewer than $m$ stages,
the remaining rotation moves digits between positions, so the
arrangement fails the test for a completed cycle.

## How much error can the sums tolerate?

For a fixed selection satisfying Proposition 6.9, Theorem 6.10 gives
sharp guarantees when each retained sum has an unknown real error
of absolute value at most $\delta$.

| Question | Guaranteed exactly when | For 27 cards |
| --- | --- | --- |
| Could an arbitrary deck have arisen from the procedure? | $\delta < 1/2$ | $\delta < 0.5$ |
| Given that it did, where did every card end up? | $\delta < b^{m-1}/2$ | $\delta < 4.5$ |

For example, if the deck is known to be a valid outcome, an integer
error of up to four in each of the six sums still allows exact recovery.
When testing an arbitrary deck, a change of one in a single retained
sum can make an impossible arrangement look valid. Reconstruction takes
the rules for granted and does not check them.

The error bound may also depend on the digit position. Let $\delta_i$ be the
bound for the sums at the position of weight $b^i$. Reconstruction is
guaranteed exactly when $\delta_i < b^{m-1+i}/2$ for every $i$. Recognition
still requires $\delta_i < 1/2$ for every $i$, with one exception: for four
cards ($b=m=2$), the conditions are $\delta_0 < 1/2$ and $\delta_1 < 1$
(Theorem 6.11).

## How far apart can two arrangements be?

Theorem 6.12 compares an outcome of the procedure with an arbitrary
arrangement. Let $E$ be the sum of the squared differences between the final
positions of each card. Suppose that corresponding fiber sums differ by at
most $\varepsilon$.

| Sums compared | Bound on $E$ | For 27 cards |
| --- | --- | --- |
| All sums | $2\varepsilon\lfloor b^2/4\rfloor (N-1)/(b-1)$ | $52\varepsilon$ |
| All but one at each digit position | $\varepsilon b(N-1)$ | $78\varepsilon$ |

The constants are sharp as uniform constants, when the arrangements and
$\varepsilon$ are allowed to vary. The paper does not prove sharpness for every
prescribed $\varepsilon$. A small discrepancy does not mean that few cards have
moved: with 27 cards, 26 can change position while no fiber sum changes by
more than one.

## Different bases at different digit positions

Section 9.3 extends the formulas for the sums to mixed-radix representations,
where $N=\prod_i b_i$ and the digit positions may have different bases. For
reconstruction, $b_i-1$ sums are necessary and sufficient at each position.
The same minimum holds for recognition when at least two bases exceed one.
In that case the error thresholds also carry over, with a reconstruction
threshold that can depend on the order of the factors.

This extension is static: it concerns sums on a given product of digit sets.
It does not claim that a dealing procedure with unequal factors closes after a
full cycle.

## Relation to earlier work

The group structure, its Kronecker representation and the general uniqueness
principle have documented precedents. In particular, Medvedoff and Morrison
describe the group generated by perfect shuffles on $b^m$ cards, and the
uniqueness in Theorem 6.4 follows from a lemma of Kemperman. Reconstruction from
exact observations is related to bases of permutation groups.

The paper connects these ideas with the physical procedure. It develops the test
on the fiber sums, the selections of sums that suffice, the error thresholds
and the stability estimates. Section 9.2 separates earlier results, equivalent
formulations, consequences of published results and deductions made within this
model. For some of the specific results, no equivalent antecedent was
ascertained in the sources examined. This does not establish scientific priority.

## Further results

The paper also studies independent local controls, permutation orders
and fixed points. For 27 cards, the 27 conjugacy classes within the
digitally separable group give just seven cycle types in the full
symmetric group (§8). Appendix A explains why the
classical 21-card trick can narrow down the position of a selected card
even though each physical step is reversible. The paper does not apply the
fiber-sum results to finding a selected card. Appendix B contains the proofs
for Theorem 6.11 and the constructions that attain the constants of
Theorem 6.12.

## Building the PDFs

Each edition is self-contained. Run XeLaTeX from the corresponding
directory until the cross-references stabilize, usually in two or three passes.

| Directory | Command |
| --- | --- |
| [paper-en/](paper-en/) | `xelatex Paper.tex` |
| [paper/](paper/) | `xelatex Articolo.tex` |

## Companion software

Explore the permutations with the [27-Card Trick Explorer](https://github.com/maberlanda/27-card-trick-explorer).

## Copyright and licensing

Copyright © 2026 Maurizio Berlanda.

The paper and its LaTeX source are currently provided under standard
copyright protection. No permission for redistribution, modification or
derivative works is granted unless explicitly stated.

Supplementary datasets or other material added to this repository may be
distributed under separate licenses, specified where applicable.
