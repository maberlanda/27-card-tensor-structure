# 27-card tensor structure

**Can six sums tell us where all 27 cards ended up?** If the deck was
shuffled according to the rules below, six carefully chosen sums recover
the entire arrangement. They can also detect any arrangement that the
procedure cannot produce.

[Read the paper in Italian (PDF)](paper/Articolo.pdf) · [LaTeX source](paper/Articolo.tex) · [Main text](paper/articolo_corpo.tex)

*Permutazioni digitalmente separabili nei giochi di carte su b<sup>m</sup> posizioni*

*Prodotti di Kronecker e ricostruzione da fibre digitali*

Maurizio Berlanda

## Six sums for 27 cards

Number the initial and final positions from 0 to 26. Write each initial
position using three base-three digits, including leading zeros.
For each digit position, group the cards by the value of that digit.
Each group of nine cards is a **digital fiber**.

For each of the three digit positions, record the sum of the final
positions of the cards in each of two groups. The third sum follows by
subtraction from $0+1+\cdots+26=351$.

The six recorded sums determine whether the deck is a possible outcome.
If it is, they determine the final position of every card. No smaller
selection of individual fiber sums works for every deck. Different
sequences of moves can still produce that same arrangement.

## From dealing to permutations

For a deck of $N=b^m$ cards, each of $m$ stages deals cyclically into
$b$ piles, preserving the order within each pile. The collection order
and any whole-deck reversal before dealing are fixed in advance.

A stage rotates the digit positions. After a full cycle, each output
digit depends only on the corresponding input digit. These **digitally
separable permutations** form a group isomorphic to $\mathfrak{S}_b^m$.
Their permutation matrices have a unique Kronecker factorization into
$b \times b$ permutation matrices in the prescribed order.

For 27 cards, there are 216 distinct outcomes. Allowing an optional
reversal at each stage gives 1,728 procedures, eight per outcome.

## Recognition and reconstruction

Theorem 6.4 shows that no other permutation can reproduce the fiber
sums of a separable permutation. Proposition 6.9 gives the exact
requirement for both recognition and reconstruction. At least $b-1$
sums must be retained at each of the $m$ digit positions.

Theorem 6.10 gives sharp guarantees when each retained sum has an
unknown real error of absolute value at most $\delta$.

| Question | Guaranteed exactly when | For 27 cards |
| --- | --- | --- |
| Could an arbitrary deck have arisen from the procedure? | $\delta < 1/2$ | $\delta < 0.5$ |
| Given that it did, where did every card end up? | $\delta < b^{m-1}/2$ | $\delta < 4.5$ |

For example, if the deck is known to be a valid outcome, an integer
error of up to four in each of the six sums still allows exact recovery.
When testing an arbitrary deck, a change of one in a single retained
sum can make an impossible arrangement look valid.

The paper also studies independent local controls, permutation orders,
fixed points and conjugacy classes. The appendix explains why the
classical 21-card trick can narrow down the position of a selected card
even though each physical shuffle is reversible.

## Companion software

The structures discussed in the paper can also be explored computationally with:

**27-Card Trick Explorer**

https://github.com/maberlanda/27-card-trick-explorer

## Author

Maurizio Berlanda

## Copyright and licensing

Copyright © 2026 Maurizio Berlanda.

The paper and its LaTeX source are currently provided under standard
copyright protection. No permission for redistribution, modification or
derivative works is granted unless explicitly stated.

Supplementary datasets or other material added to this repository may be
distributed under separate licenses, specified where applicable.
