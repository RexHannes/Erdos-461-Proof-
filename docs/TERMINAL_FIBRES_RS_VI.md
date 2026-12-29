# Terminal fibres and what a fixed band can detect

Research note for Erdős #461 · Rising Sea VI · 30 December 2026

This is an elementary reduction for review. The uniform linear lower bound is still open in this note. It makes no change to the status of the exact-fibre programme.

Write $s_i$ for the product, with multiplicity, of prime factors strictly below $t$ in $n+i$, for $1\le i\le t$ and $n\ge0$. Write $f$ for the number of different $s_i$ and $\delta=f/t$. Assume $t\ge3$.

## A weight for each occurrence

Define
$$
 W(x)=
 \begin{cases}
 x(1+\log(1/x))& 0<x\le1,\\
 1& x>1,
 \end{cases}
 \qquad
 U=\frac1t\sum_{i=1}^t W(s_i/t).
$$
Uniformly in both parameters,
$$
 \delta^2(1+\log(1/\delta))\ll U\ll\delta.
$$
The first inequality follows by keeping one witness for each of the largest half of the labels. Each such label is at least $f/2$ and $W$ is nondecreasing.

For the other direction, fix a label $s\le t$. The integers $(n+i)/s$ from this fibre have no prime divisor below $t$. They lie in an interval of length $x=t/s\ge1$. There are $O(x/(1+\log x))$ of them, by the argument below. Thus this fibre contributes $O(1)$ to the unnormalized sum. If $s>t$ the fibre has just one position by spacing. Summing proves the other inequality.

Here are details of the short upper sieve. Set $D=\lfloor x^{1/8}\rfloor$. All indices in the following sums are squarefree positive integers at most $D$. Put
$$
 G=\sum_r1/\varphi(r),\qquad y_r=\frac{\mu(r)}{G\varphi(r)},\qquad
 \lambda_d=d\sum_{r:\ d\mid r}\mu(r/d)y_r.
$$
Then $\lambda_1=1$, $|\lambda_d|\le d$ and $\sum_{d:\ r\mid d}\lambda_d/d=y_r$ by inversion. The square of $\sum_{d\mid m}\lambda_d$ is one on the sifted integers since $D<t$, and nonnegative elsewhere. Its sum over the interval is
$$
 x\sum_{d,e}\frac{\lambda_d\lambda_e}{[d,e]}+O(D^4)
 =x\sum_r\varphi(r)y_r^2+O(D^4)
 =x/G+O(D^4),
$$
using $(d,e)=\sum_{r\mid d,e}\varphi(r)$. Finally $G\gg1+\log D$ by the harmonic sum over squarefree integers. For the latter, the union bound over multiples of squares uses $\sum_{j\ge2}1/j^2<1$, followed by partial summation. This proves the claimed upper sieve, including bounded $x$ after adjustment of the constant.

A uniform positive lower bound on $U$ would settle the problem. The weight allows a logarithmic gain over the direct spacing estimate for short labels. The estimate is one-sided on each fibre and a large number of occurrences alone gives no positive lower bound on $U$.

## A control at the origin

Let $F$ count distinct squarefree products using only primes in $(t^{.19},t^{.31})$. At $n=0$ one has
$$
 F\asymp t/\log t,\qquad f\ge t-1.
$$
Each restricted label is at most $t$ and free of primes up to $t^{.19}$. The preceding upper sieve with $x=t$ applies, since $t^{1/8}<t^{.19}$. Conversely choose an unordered triple of distinct primes in $(t^{.24},t^{.245}]$ with product $a$. Complete with a prime $q$ in $(t/(2a),t/a)$. It lies strictly above the initial band of three primes and below $t^{.31}$ for large $t$. The prime number theorem gives $\gg t/(a\log t)$ choices uniformly. The sum of $1/a$ over the triples stays bounded below by Mertens' reciprocal prime estimate with repeated choices removed. Each product is its own witness and has unique decoding. Full labels retain at least the integers $1,\ldots,t-1$.

Consequently no proof using only a universal linear count of these restricted products can work. Retaining small-prime information or imposing a further hypothesis is essential for that approach.

For historical context, [Erdős and Graham (1980), printed pp. 91–92](https://mathweb.ucsd.edu/~ronspubs/80_11_number_theory.pdf#page=87) report a lower bound of order $t/\log t$ for the full label count. This note does not establish that uniform estimate.
