# The minimum number of convex subsets of a planar point set

**Will Howe, Grant Huffman, Jensen Kohlmeyer and Liam Kruer**

Research manuscript · Version 1 · 12 December 2026

[Read the paper](paper/Erdos838.pdf) · [LaTeX source](paper/Erdos838.tex) · [Authorship and contributions](AUTHORS.md) · [Citation](citation.bib)

## The problem

Among all sets of $n$ points in the real plane with no three collinear, let $f(n)$ be the minimum number of subsets in convex position. Other points of the ambient set may lie inside a counted polygon. This is the question of Erdős and Hammer in [Some more problems on elementary geometry, pp. 52–53](https://users.renyi.hu/~p_erdos/1978-44.pdf), listed as [Erdős problem 838](https://www.erdosproblems.com/838) and [JSP-000694](https://github.com/TheJustinSunPrize/awards/blob/main/problems/catalog-0601-0700.md#JSP-000694).

## Result

Theorem 1 gives a positive constant $c_*$ such that

$$
\lim_{n\to\infty}\frac{\log_2 f(n)}{(\log_2 n)^2}=c_*.
$$

The corresponding natural logarithm equivalent is $\ln f(n)\sim (c_*/\ln 2)(\ln n)^2$. The manuscript also gives a one-sided error estimate and expresses the constant as a supremum of quantities determined by finite systems of inequalities. Its numerical value remains undetermined.

The count includes the empty set, singletons and pairs. Counting polygons alone subtracts $1+n+\binom n2$, which leaves both logarithmic conclusions unchanged by the lower bound in §8.1. The empty-polygon question that follows the limit question on page 53 is a separate problem.

## Guide to the proof

| Pages | Result | Role |
| --- | --- | --- |
| 1–3 | Theorem 1 and Proposition 2 | Compare the logarithm of the minimum convex count with the logarithm of the minimum product of the two directional chain counts. |
| 4–9 | Lemmas 3 and 4, then §5 | Construct bounded-height groups of pair reversals, optimize a probability law on chains and control the observations at a dense group of reversals. |
| 10–17 | Theorem 5 and §6.10 | Restrict arbitrarily large configurations to each sufficiently large target size. This transfers a lower-limit sequence to an upper bound for the full sequence. |
| 17–18 | Proposition 6 | Track the loss at the target scale and obtain the one-sided estimate. |
| 18–19 | Equation (8.1) and §8.1 | Characterize the coefficient, establish its positivity and conclude Theorem 1. |

The proof of the restriction theorem is the central contribution submitted for review. It imposes no recursive decomposition assumption on extremal point sets. See the [contribution record](AUTHORS.md) for the relation to earlier results.

## Version and reproduction

This is an unpublished mathematical manuscript. It has not been independently refereed or accepted by the prize committee. No formal verification or claim of first publication is asserted.

The source contains its own bibliography and uses the AMS article class. From the repository root, run the following with Tectonic and its standard resource bundle available.

~~~sh
tectonic --untrusted paper/Erdos838.tex
~~~

The reference edition has 19 pages. The [checksums](SHA256SUMS) identify the archived files. Output timestamps and font packages can affect the byte sequence of a new typesetting.
