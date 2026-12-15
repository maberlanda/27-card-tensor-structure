# 27-card tensor structure

**Can six sums tell us where all 27 cards ended up?** If the cards were
dealt and collected according to the rules below, six carefully chosen sums recover
the entire arrangement. They can also detect any arrangement that the
procedure cannot produce.

## Read the paper

| Edition | PDF | LaTeX source | Main text |
| --- | --- | --- | --- |
| English translation | [Read in English · 29 pages](paper-en/Paper.pdf) | [Paper.tex](paper-en/Paper.tex) | [body.tex](paper-en/body.tex) |
| Originale italiano | [Leggi in italiano · 29 pagine](paper/Articolo.pdf) | [Articolo.tex](paper/Articolo.tex) | [articolo_corpo.tex](paper/articolo_corpo.tex) |

**Maurizio Berlanda (2026)**

*Digitally Separable Permutations in Card Games on b<sup>m</sup> Positions*<br>
*Kronecker Products and Reconstruction from Digital Fibers*

*Permutazioni digitalmente separabili nei giochi di carte su b<sup>m</sup> posizioni*<br>
*Prodotti di Kronecker e ricostruzione da fibre digitali*

Both editions use the same section and theorem numbers. The English PDF
links to the [Italian version used for the translation](https://github.com/maberlanda/27-card-tensor-structure/blob/53dc55d7691a871eadc31726f5dc8d3eb3edce1c/paper/Articolo.pdf).

[Citation details](CITATION.cff) · [Revision notes in Italian](revisioni/REVISIONE_AB_2026-12-14.md)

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
worst case (§6.1). Each row uses just one kind of observation.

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
sum can make an impossible arrangement look valid.

## Further results

The paper also studies independent local controls, permutation orders
and fixed points. For 27 cards, the 27 conjugacy classes within the
digitally separable group give just seven cycle types in the full
symmetric group (§8). The appendix explains why the
classical 21-card trick can narrow down the position of a selected card
even though each physical step is reversible.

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
