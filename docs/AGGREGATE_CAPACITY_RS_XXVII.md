# Erdős #461 · Rising Sea XXVII
## Aggregate capacity at arbitrary heights and amplification on a common quotient chain

Research manuscript. The uniform linear lower bound remains unresolved here. The main estimates are proposed for independent review. The first theorem and the terminal-divisor arguments do not depend on any earlier packing theorem.

### 1. Overview and conventions

Let $n\ge0,T\ge3$ be integers. All rows $1\le j\le T$ are on this one table. Write
$$
 s_j=\prod_{p<T}p^{v_p(n+j)},\quad X_j=\log\operatorname{rad}(s_j),\quad
 f=\#\{s_j\},\quad Y=T/f,\quad R=\log Y,\quad L=\log T,\quad D_j=L-\log s_j .
$$
Primes are denoted by $p,q$. By collapse we mean $Y\to\infty$ without a rate. Put
$$
             \kappa=2\log 2-1=0.3862943611\ldots .
$$
This constant appears below through the derivative of a moment exponent at 1. The proof uses linear algebra on the cube of subset indicators, the exact interval count for divisibility, and an upper sieve to pay for primes that are absent. At sites of arbitrarily large $X_j$ we can bound the **total traffic on any lists of high products**, even lists selected after all the integer data are known. The length of the list is charged once. No bound on unlisted products is assumed.

The central conclusions are Theorems 6 and 7. They use Theorem 1 directly, bypassing the extra hypothesis of Theorems 4 and 5.

* For the logarithmic-window paired system of [XXVI](https://github.com/RexHannes/Erdos-461-Proof-/blob/e985da13bb075fdddb24ade113866970d65c4142/docs/NEUTRAL_RETURNS_RS_XXVI.md), the bound controls actual same-round exchanges on a union of layers. The earlier tag theorem is needed only for this application.
* An independent transport from genuine repeated sources uses single prime extensions. Every output is a singleton. A second independent experiment takes all integers $T/2<d<T$ and all their hits. For the latter, almost every incidence must use one of many different tails above $\exp(\min(Y^c,L/(C R)))$, for any fixed $0<c<1/\kappa$. There is no deficit-layer hypothesis.
* A multiscale estimate uses the same terminal divisor and physical output at two nested quotient scales. Under a quantitative condition on the **original** deficit population, a positive fraction of all terminal denominators must land in a set of size at most $T\exp(-\Omega(u^2 r))$ with $r=\exp(\Omega(\log u/\log\log u))$ for a scale $u$ specified below. They have exponentially many actual alternatives on a second, disjoint prime band.

* Without a rate or a shape assumption on collapse, almost every direction in one growing-length window survives **recursive** deletion. Its entire progression consists of singletons. At every term many distinct high parts of surviving directions occur. For the source-weighted experiment, a second possibility is that a direction is itself paid for by many genuine names. The two laws are deliberately kept separate.

The audit, source transport and control supplements give independent arguments and hostile tests. Their experiments do not all have the same law.

### 2. A sparse-set estimate for arbitrary translated intervals

Let $I$ be any interval of $N$ consecutive positive integers. Let $A\ge\log 2$, $H\ge1$, $U\ge A$ and $G=\log(U/A)$. For $v\in I$ form the list of logs of the distinct primes dividing $v$ with $A<\log q\le U$. Let $\Delta_r(v)$ be the largest number of subsets of this list of cardinality at most $r$ whose sums lie in any common real interval of length $H$. The interval may depend on $v$. The empty subset is allowed.

**Theorem 1.** Suppose $B\to\infty$, $G\le cB+o(B)$, $\log(1+H/A)=o(B)$, $r\le C_1 B$, and
$$
                     C_2 B U\le\log N .                              \tag{1}
$$
For fixed real moment order $p>1$ and any fixed positive slack $\epsilon$, one can take $C_2$ sufficiently large in terms of $p,c,C_1,\epsilon$. Then
$$
        \frac1N\sum_{v\in I}\Delta_r(v)^p
            \le \exp\big((c(2^p-1-p)+\epsilon)B\big).               \tag{2}
$$
The estimate holds for all sufficiently large parameters, uniformly in the translate. In particular, if $|E|\le N\exp(-aB+o(B))$, Hölder gives
$$
        \sum_{v\in E}\Delta_r(v)
        \le N\exp\left(\left[\frac{c(2^p-1-p)-a(p-1)+\epsilon}{p}
                               +o(1)\right] B\right).                \tag{3}
$$
For $a>c\kappa$ this is exponentially small for a suitable fixed $p>1$ close enough to 1. These bounds are aggregate. The dependence of the cutoff in (1) on the fixed slack must be retained.

### 3. Rank bound for a prescribed path of prime counts

First use the independent model where a prime is present with probability $1/q$. Enlarge the top endpoint to $A e^m$ for $m=\max(1,\lceil G\rceil)$ and use the $m$ strips
$$
                    A e^{i-1}<\log q\le A e^i,\quad 1\le i\le m.
$$
The added primes can only increase the unrestricted subset count. In the transfer to integers enlarge the endpoint in the same way, allowing the constant factor $e$ in (1). Write $n_i$ for the count on strip $i$, $N_i=\sum_{l\le i}n_l$, $N_0=0$, $n'=N_m$. Define
$$
                    S=\max_{0\le i\le m}(N_i\log 2-i).
$$
For fixed integer $h\ge2$ and $n'\le C_3 B$, the unrestricted maximum $\Delta$ obeys
$$
              \mathbb E(\Delta^h\mid(n_i))\le
                         e^{o(B)}\,2^{n'}\exp((h-1)S).              \tag{4}
$$
The error is uniform for feasible paths and fixed constants.

In each strip randomly order the primes present. Given its count their law is that of draws with replacement with probabilities proportional to $1/(q-1)$, conditioned on distinctness. This follows from the odds ratio. For strips with lower log endpoint $<10\log B$, condition instead on all their actual prime values and retain their subset bits. Their indices are $O(1+\log\log B)$, or there are no such strips. On the other strips the normalizing reciprocal odds sums are bounded above and below by absolute constants by the prime harmonic estimate. With $O(B)$ draws, the chance of any repeated draw is $O(B^2 B^{-10})$, by the largest atom and a union bound. We can pay a bounded factor to ignore distinctness for an upper bound. In a strip of index $i$ treated by draws, any interval of log length $C_h H$ receives probability at most
$$
                         O_h((1+H/A)e^{-i}).
$$
Indeed on each unit interval starting at log coordinate $t$ the reciprocal-prime sum is $O(1/t)$ by Chebyshev's upper bound. Apply this inside the strip.

The number of ordered $h$-tuples of subsets with all sums within $H$ of the first bounds $\Delta^h$. For independent fair subset bits for every draw and subset, multiply the probability of this event by $2^{hn'}$. Read the columns in decreasing strip order, using the random order within a strip. Each column gives a vector
$$
                 (\xi_2-\xi_1,\ldots,\xi_h-\xi_1)
$$
in dimension $s=h-1$. Record a pivot precisely when the span grows. At rank $l$, the probability of a nonpivot is at most $2^{-(s-l)}$. The inverse image of the span in $\mathbb R^h$ has dimension $l+1$, so its intersection with the cube has at most $2^{l+1}$ points by an injective coordinate projection.

For a fixed bit array and all nonpivot log values, the constraints on the tuple force each pivot log to an interval of length $O_h(H)$. An invertible minor of the pivot columns has integral determinant of absolute value at least one and entries bounded by 1. Apply its inverse to the constrained sums. The intervals may depend on nonpivot logs. For the exceptional small strips use probability 1, paying at most $e^{o(B)}$ overall since there are at most $s$ pivots. Thus the cost from pivot logs is bounded by $e^{o(B)-\sum i_j}$, where $i_j$ is the index of the $j$-th pivot, or 0 for a missing pivot. The factor $1+H/A$ is paid only a bounded number of times.

There are at most $(1+n')^{O_h(1)}$ possible pivot schedules. For a specified schedule, the nonpivots before pivot $j$ each pay a factor $1/2$ for its missing dimension. At least $n'-N_{i_j}-s$ such columns precede it, also for a missing pivot with index zero. We may omit costs for earlier pivots. The negative log cost from both sources is at least
$$
 \sum_{j=1}^s\{i_j+(n'-N_{i_j})\log2\}-O_h(1)-o(B)
                \ge s(n'\log2-S)-o(B).
$$
First bound the log probability for each fixed bit array and then sum the probabilities of bit arrays with the indicated schedule. The bits are never conditioned on the target event in the span bound. Multiplication by $2^{hn'}$ proves (4).

### 4. Fractional moments and the return to the actual table

Take a fixed $h>p$. Conditional Jensen in (4) bounds the $p$-th moment on paths with $n'\le C_3B$ by $e^{o(B)+p C_3 B\log2/h}$ times the mean of $e^{pS}$. In the independent model,
$$
 \mathbb E e^{pS}
 \le\sum_{i=0}^m e^{-pi}\prod_{\log q\in(A,Ae^i]}
                        (1+(2^p-1)/q)
 \le O_p(m+1)\exp\!\big((2^p-1-p)m\big).                          \tag{5}
$$
We used the prime harmonic estimate with bounded error and $2^p-1-p>0$. We take $C_3$ large first, then $h$ large in terms of $C_3$ and the slack. No bound on a growing-rank inverse matrix is required.

Here is the comparison on $I$ for every exact hit pattern $F$ of at most $C_3B$ primes in the enlarged interval. Put $a=\prod_{q\in F}q$. Impose $a\mid v$ and use even Bonferroni through $r_0$ terms to exclude all other primes, taking $r_0$ an even integer near $C_4 B$. The main term is at most
$$
 \frac1a\left(\prod_{q\notin F}(1-1/q)
                  +\frac{(\sum 1/q)^{r_0+1}}{(r_0+1)!}\right)
$$
where the prime sets are local to the enlarged range. Its ratio to the exact independent probability is at most $1+o(1)$ for sufficiently large fixed $C_4$, by $\sum 1/q\le (c+o(1))B+O(1)$. Each term has rounding error at most $1/N$. The number of terms is at most $\exp(eU r_0)$ by unique factorization. The independent probability is at least $\exp(-e U C_3B-O_c(B+1))$. Increasing $C_2$ now gives a uniform ratio at most 2 for the actual pattern. Thus (4)–(5) transfer after summation over patterns, without multiplying an absolute total variation error by an unbounded moment.

For the omitted patterns let $l$ denote the enlarged count, $P_r(l)=\sum_{i=0}^r\binom li$ and $D=\lfloor C_3 B\rfloor$. Take an integer $m_1=\lfloor C_3 B/2\rfloor> p r+1$. For $l>D$, the ratio $P_r(l)^p/\binom l{m_1}$ is decreasing. Indeed in passing from $l$ to $l+1$ the numerator grows by at most $(1-r/(l+1))^{-p}$, at most $(1-m_1/(l+1))^{-1}$ by Bernoulli's inequality. All $m_1$-fold products are $\le N$ by (1), so interval counting gives
$$
 \frac1N\sum_{l(v)>D} \Delta_r(v)^p
       \le 2\,\frac{P_r(D)^p}{\binom D{m_1}}
                         \frac{(\sum 1/q)^{m_1}}{m_1!}.
$$
Even $P_r(D)\le 2^D$ makes this exponentially small for large enough $C_3$ since the negative exponent from the factorial grows like $-C_3B\log C_3/2$. This accounts for all exceptionally heavy rows, at every height. Taking $h$ sufficiently large and finally $C_2$ sufficiently large proves (2). Lower endpoints that include the prime 2 can be allowed by a factor $2^p$ in the moment, by splitting subsets according to its presence.


### 5. All terminal divisors, with no construction upstream

Let $\mathcal D=\{d\in\mathbb Z:T/2<d<T\}$. Use **all** incidences $(d,j)$ with $d\in\mathcal D$ and $d\mid n+j$. Each denominator occurs once or twice. Each site used is a singleton since $d\mid s_j$ and two equal labels have spacing at least twice their value. Thus there are $\asymp T$ incidences on at most $T/Y$ sites under collapse. For $U>0$ let $\tau_U(d)$ be the full factor of $d$ from primes $>e^U$. Write
$$
       F_p(c)=\frac{p-1-c(2^p-1-p)}p,\qquad F(c)=\sup_{p>1}F_p(c).
$$
This $F$ is unrelated to the deficit CDF $F_+$ in the handoff. $F(c)>0$ for $0<c<1/\kappa$ by convexity and differentiation at 1.

**Theorem 2.** For any such $c$ and any $0<\beta<F(c)$ take
$$
                    U=\min(Y^c,L/(C R)),                           \tag{6}
$$
for a sufficiently large fixed $C=C(c,\beta)$. At each site choose up to $Y^\beta$ values of $\tau_U$, with full hindsight. The total number of incidences captured by all these lists is $o(T)$. In particular outside $o(T)$ incidences there are more than $Y^\beta$ different actually occurring tails at that same site. The assertion also holds if a single hit per $d$ is chosen adversarially.

**Proof.** Discard denominators with $d/\operatorname{rad}d>R$. This costs $o(T)$ incidences by tightness for ordinary integers, using the tail sum $\sum_{q>M}1/q^2$ and the finitely many small valuations. Also discard denominators with more than $r=\lceil C_1R\rceil$ distinct prime factors up to $e^U$. Interpreting $U$ as a log cutoff, the mean reciprocal count is at most $cR+O(1)$. The factorial bound $T(\sum 1/q)^r/r!$ for the number of such integers up to $T$ is $o(T)$ for large enough $C_1$. This bound uses only the ordinary integers $d$.

For a fixed tail and fixed power correction, the remaining squarefree part determines $d$. Its log lies in an interval of length $\log2$. Thus at site $j$ at most $R\Delta_r(n+j)$ surviving incidences correspond to a given tail, with the prime 2 included as in Theorem 1. If $U<\log 2$ there is only one denominator per tail. Otherwise use (3) with $B=R$, $a=1$, $H=1$, $A=\log2$ and $p$ with $F_p(c)>\beta$. The list bound on the trimmed set is at most
$$
                  T\exp\big((\beta-F_p(c)+\epsilon+o(1))R\big).
$$
Take small fixed slack, and then $C$ large. This proves the theorem without an input rate bound on $Y$.

**Examples.** At $p=1.1,c=2$, $F_p(c)>.011$, so $\beta=.01$ is valid. The bound concerns lists even at sites with arbitrarily large radical. If $X_j\le L+U-\log(2R)$, all primes above $e^U$ in the output must occur in every surviving $d$, as $\operatorname{rad}d>T/(2R)$. When $e^U>R$ these primes have no powers in $d$. Thus (6) also gives an excess test, but that test loses the direct list statement. No removal of the clipping at $L/(CR)$ is assumed.

**Conditional redraw.** Sample a uniform incidence and redraw a denominator at the same site uniformly among its incidences. The probability that the tails agree tends to zero. Indeed the conditional collision probability is at most the largest atom, and the one-choice list bound controls its average. More generally any bounded number of previous redraws at this same site gives a list to which the theorem applies. This experiment uses terminal incidences, not pairs of equal original labels.

### 6. Original queries and the XXVI paired law

Here are two more versions of the bound. In the first, a genuine repeated name $s$ of multiplicity $m_s$ has $H_s=T/s$, $D_s=\log H_s$. Use an extension $p'\in(H_s/2,.9H_s]$, $p'\nmid s$, and send a source to any hit of $sp'$. The source transport supplement proves that all but $o(T)$ original rows on **every collapse** can be served with bounded integer capacity per $(s,p')$. It also proves a weighted version. This version of the return does not require two other donors to certify the distance. Repeated outputs cost exactly zero.

Restrict the possible extension primes to a union of bands of total reciprocal mass $\le Y^{\alpha+o(1)}$. A family of at most $Y^{\alpha+o(1)}$ dyadic $D_s$ layers suffices, at arbitrary numerical heights. Discard source rows with power correction $>R$ or with more than $R^2(1+\sum 1/q)$ primes in that union. This costs $o(T)$ rows by tightness and interval counts. Also delete source rows with more than $C_1R-1$ distinct primes up to $e^U$ for (6). To see the latter cost, each product counted on $s\le T$ is at most $T$ and has probability at most twice its reciprocal, so the same factorial proof works. A surviving denominator has only $Y^{\alpha+o(1)}$ possibilities for $p'$, by any one such source and the one added prime. Therefore the preceding proof gives
$$
   \boxed{\alpha+\beta<F_p(c)\quad\Longrightarrow\quad
   o(T)\text{ source mass captured by lists of size }Y^\beta.}       \tag{7}
$$
The conclusion holds for arbitrary nonnegative $\beta$ satisfying the strict inequality. Every estimate is in absolute units. A positive-mass family is needed for a relative conclusion.

In the second version, use **the logarithmic window only** of XXVI §§10,13. Let $k_1$ be its whole-interval round parameter, $b=\log V$, $V\le D_s<2V$, $w$ the rank parameter, $J=20b$, $g=\sqrt{\log w}$, and $z=\exp(J/g)$. There $d=(sp')_{>z}$ is squarefree, with
$$
 L-2J-4J\log w\le\log d\le L-J,\qquad
 \#\{\text{uses of }(j,V,d)\}\le k_1 w^{\rho+o(1)},\quad
 \rho=\tfrac34\kappa .
$$
These are inputs from the XXVI construction. See the audit supplement for a correction concerning the zero character in its free-prime sieve. In particular all prime choices and types are already counted at this tag.

Choose at most $Y^{\alpha+o(1)}$ layers with $w\le Y^{\alpha+o(1)}$ and let
$$
             A=J/g,\qquad U=\min(JY^c,L/(CR)).
$$
Use tails above $\exp(\max(A,U))$. When $U<A$ the entire tag is fixed. Otherwise $G\le cR+o(R)$ and the log window $H=J(1+4\log w)$ satisfies $\log(1+H/A)=o(R)$. For each layer discard distinguished sources with more than $C_1R-1$ primes in this medium band. The factorial cost can be made $\le T Y^{-\alpha-2}$ per layer by increasing $C_1$. This is a counting deletion after forming the matching, charged at most $k_1$ times per row. No assumption on the number of numerical blocks of $b$ is needed. Applying (3) to the singleton set in each layer gives the aggregate bound
$$
 \boxed{\alpha(1+\rho)+\beta<F_p(c)
     \quad\Longrightarrow\quad
     o(k_1T)\text{ singleton uses captured}.}                       \tag{8}
$$
The lists may depend on both $j$ and $V$, separately, and on every selected exchange. A given $j$ occurs in at most one matching by the XXVI output colours. Thus the per-site list can use the entire information on its round. To apply (8) to all uses, one can additionally require condition (F) in the independent handoff, reviewed in the audit note. The terminal law (7) has no such requirement. The old XXV measure, the XXVI square-root coupling, and the new one-edge law are distinct.

In particular on $Y^{o(1)}$ layers ranked first, (8) again allows $c=2$, $\beta=.01$. For $D_s\le Y^{.02}$ the number of relevant layers is $O(R)$ after the lower trim and (F) holds, so this conclusion covers all but $o(k_1 T)$ uses from that population. This does not imply the population is substantial. For wider selections use the explicit inequality or the different factorial test in the audit supplement. No universal coverage of the paired law by one such family follows.

### 7. The terminal support at a smaller scale

We develop an aggregate bound on **all high products together** after passing to genuine quotient grids. Write
$$
 \varepsilon_T(u)=Y^{-1}+\frac1u+
       \frac1T\sum_{i=1}^T \min(1,(D_i)_+/u).
$$
Take $u\to\infty$, $u^2\le L$. Define
$$
 \mathcal A_u=\{a:P^-(a)>e^{2u},\ e^{u/2}\le T/a\le e^u\}.
$$
For a positive integer $v$, write $v^{[u]}$ for its part on primes $>e^{2u}$, with powers, and apply this notation to the actual label $s_i$, which only uses primes below $T$. For $a\in\mathcal A_u$, write $M_a=T/a$, and let $I_a$ be the consecutive integer interval $(n/a,(n+T)/a]$. A pair $(a,j)$ with $a\mid n+j$ is an incidence on this grid. Let $E_a$ consist of the quotient slots $(n+j)/a$ for which **either** the row $j$ is a parent singleton **or** $s_j^{[u]}\ne a$.

**Lemma 3.** Uniformly over all starts,
$$
        \sum_{a\in\mathcal A_u}|E_a|\ll T\varepsilon_T(u),
        \qquad \sum_{a\in\mathcal A_u}|I_a|\ll T.                  \tag{9}
$$
In particular the exceptional grid count is charged with full multiplicity at a physical singleton. A bound on the union would be insufficient.

Use a nonincreasing cutoff $W(t)$ on $[0,\infty)$ equal to 1 on $[0,u]$, linear down to 0 at $2u$, and zero outside $[0,2u]$. Sum $W(\log(T/a))$ over every rough divisor $a\le T$ of $n+i$ with least prime $>e^{2u}$. The weighted mass changes by $O(T/u)$ on replacing the actual interval by $[1,T]$, because each divisor count differs by at most one and there are $O(T/u)$ such rough integers. For this last elementary estimate, summing $\log a$ over rough integers through $T$ and expanding in prime powers gives $\ll T$ times their reciprocal sum, by Chebyshev's bound. The latter is at most the Euler product $O(L/u)$ by Mertens. Split below $\sqrt T$ to conclude.

On the ordinary interval two distinct rough divisors with positive weight cannot share a row, since their lcm would exceed $T$. If one occurs it is the complete rough part of the ordinary integer, including a possible prime $T$ at the last row. Indeed an extra factor would exceed $e^{2u}$. Hence the ordinary weighted sum is
$$
          \sum_{i\le T} W(\log(T/i)+B_i(0)),\qquad
 B_i(n)=\sum_{q\le e^{2u}} v_q(n+i)\log q.
$$
This is at most $\sum_i W(B_i(0))$, proving also the second bound of (9). In the actual table charge one weighted divisor only on each nonsingleton row, using its full $s_i^{[u]}\le T$. Its log coordinate is exactly $D_i+B_i(n)$ and $D_i>0$. The weighted mass **left over** dominates the first sum in (9), term for term, even if more than one rough divisor hits a row. By the Lipschitz bound this remaining mass is at most
$$
  \sum_i[W(B_i(0))-W(B_i(n))]
              +O(T/u)+ f +\sum_i\min(1,(D_i)_+/u).
$$
We verify the required $O(T/u)$ comparison in the first difference next.


For this comparison replace the prime powers by just the first logs. The cost in the mean of $W$ is $O(1/u)$. For higher powers $q^l\le T$ use $\sum_{q,l\ge2}\log q/q^l<\infty$ and bound rounding by $O(e^{2u}L/T)$ before the Lipschitz factor. For each prime the first power exceeding $T$ hits at most one row. Use the bound 1 for the change of the cutoff on such rows. The remaining test of first powers can be nonzero only on patterns of product $\le e^{2u}$. Fix such a squarefree pattern of product $a$. Use the adjacent even and odd Bonferroni approximations of orders near $100\log u$ to exclude all remaining primes through $e^{2u}$. The main terms for the two intervals are the same. The gap divided by $T$ is bounded by $a^{-1}(\log u+O(1))^l/l!$ for $l$ near $100\log u$, plus the rounding error. Summation over $a$ costs $O(u)$ for its reciprocal weight. The total normalized rounding error is $\exp(O(u\log u))/T$, since products identify terms for fixed $a$. This proves (9). It works for arbitrarily high single prime powers in the original interval.

**Interpretation.** The left side of (9) includes every quotient occurrence of a terminal denominator $d$ with $d_{>e^{2u}}=a$. It also counts off-diagonal high products even if a physical site has many of them. The weighted cutoff uses the full sizes $s_i$. Applying a bound on $\log\operatorname{rad}s_i$ in its place could lose the exact high part.

### 8. A local list bound with no independence between grids

We record a general consequence of Theorem 1. Fix a growing scale $u$, take a subfamily of $\mathcal A_u$ and take arbitrary marked slots $Z_a\subset I_a$. Assume
$$
      \sum_a |Z_a|\le T e^{-a_0 B+o(B)},\qquad
          \log u\le c B+o(B),\qquad B\to\infty,\quad B=o(u)           \tag{10}
$$
for fixed $a_0>0$, $c\ge0$, with $u^2\le L$. For large fixed $C$ take $t=u/(CB)$, assuming $t\to\infty$. Consider all terminal incidences at the marked slots with $d_{>e^{2u}}=a$. Thus $d=a l$ with $M_a/2<l<M_a$ and $l$ divides the quotient slot. On each $(a,j)$ choose a list of at most $e^{\beta B}$ factors $l_{>e^t}$. The number of captured incidences is $o(T)$ if
$$
                   p\beta+c(2^p-1-p)<a_0(p-1)                     \tag{11}
$$
for some fixed $p>1$.

Indeed $\sum_a M_a\ll T$ by (9) or the rough count. Per $a$ drop numerical multipliers $l$ with $l/\operatorname{rad}l>B$ or more than $C_1B$ distinct prime factors through $e^t$. Their number is $o(M_a)$ uniformly as in §5, and each accounts for at most two slots. At a slot the number of remaining choices per listed tail is at most $B\Delta_{\lceil C_1 B\rceil}$ for the quotient integer in a window of log length 1. Apply (2) on each $I_a$ with lower cutoff including 2. The logarithm of its length is at least $u/2-o(1)$, so a sufficiently large $C$ gives (1). Sum the $p$-th moments on the **disjoint union** of grids. Hölder with (10) proves the assertion. A common physical row on twenty grids is counted twenty times at this stage. No conditional product model on those grids was used.

### 9. Two-scale amplification at one and the same physical output

Here is a structural consequence that cannot be read off from a large lower bound on $X_j$ alone.

**Theorem 4.** Suppose there exists a scale $u\to\infty$ with $u^4\le L$ and
$$
                      \varepsilon_T(u)\le u^{-a_0+o(1)},
                  \qquad a_0>\kappa.                               \tag{12}
$$
Set $v=u^2$. There is a small fixed $\delta>0$ and an integer
$$
                 r=\left\lfloor\exp\left(\frac{\delta\log u}
                                                    {\log\log u}\right)\right\rfloor
$$
such that a population of $\gg T$ terminal incidences is supported on at most
$$
                        T\exp(-\Omega(vr))                           \tag{13}
$$
different physical rows. In fact we can first restrict to denominators with
$$
 a_1=d_{>e^{2u}}\in\mathcal A_u,\qquad
 a_2=d_{>e^{2v}}\in\mathcal A_v .                                  \tag{14}
$$
There are $\gg T$ such denominators. All but $o(T)$ of their incidences lie in the small set (13). At all but $o(T)$ of their incidences the following features hold together at that same $j$.

* Holding $a_1$ fixed, terminal divisors at $j$ have $u^{\Omega(1)}$ different actual parts in the first prime band below.
* Holding $a_2$ fixed, terminal divisors there have $\exp(\Omega(r\log r))$ different actual parts in a disjoint second band.
* At the physical site itself at least $\exp(\Omega(vr))$ different exterior products $a_2$ from (14) occur among terminal divisors.

All statements about alternative divisors use actual hits of the same $n+j$. We do not require alternative first-level divisors and alternative second-level divisors to be arbitrarily recombinable. The estimates apply to a common population even if both incidences of the same $d$ occur.

**First band.** Use (10) with $B=\log u$, $c=1$, $Z_a=E_a$ from (9). Since $a_0>\kappa$, choose a fixed $p>1$ and then a fixed $\beta_1>0$ satisfying (11). Write $t_1=u/(C\log u)$. At all but $o(T)$ incidences with the first condition of (14), there are at least $u^{\beta_1}$ distinct factors on
$$
                      t_1<\log q\le u
$$
in the actual multipliers $d/a_1$ at this slot. Otherwise list all the factors. We may restrict to multipliers with at most $5\log\log u$ distinct primes in this band and correction $l/\operatorname{rad}l\le\log u$. Indeed the prime reciprocal sum is $\log\log u+O(1)$, and the factorial estimate for ordinary integers costs $o(M_a)$ per grid. This removal is **before** listing the remaining alternatives. A slot with fewer than $r$ distinct primes in the band then has at most
$$
           (\log u)(1+r)^{5\log\log u+1}<u^{\beta_1}
$$
possible band factors, taking $\delta<\beta_1/10$. Consequently the original integer $n+j$ has at least $r$ distinct primes in this band. The number of such physical rows is at most $T\exp(-r\log r/2)$ by the factorial bound, since $ru<L$ and $\log\log u=o(\sqrt r)$. More importantly, the same estimate holds, up to an absolute constant, **inside any grid of the next family**.

**Second band.** Indeed $a_2$ contains no prime through $e^u$. Thus the preceding count of primes at $n+j$ is exactly the corresponding count at $(n+j)/a_2$. The new grid has log length $\ge v/2-o(1)>ru$. For all $a_2$ take as marked slots precisely those with this count at least $r$. Interval counting gives
$$
      \sum_{a_2}|Z_{a_2}|\ll T\exp(-r\log r/2).
$$
This estimate does not condition on where a first-level matching went. It bounds every potentially eligible slot, across all second-level grids, through their common physical coordinates.

Apply (10)–(11) with scale $v$, $B'=r\log r$, $a_0'=1/2$, $c'=0$, since $\log v=o(B')$. Take $p=2,\ \beta_2=1/8$, and $t_2=v/(C'B')$. The second band is
$$
                         t_2<\log q\le v .
$$
It is disjoint from the first because $t_2>2u$ eventually. The first-stage conclusion ensures that, up to $o(T)$ exceptions, the incidences in (14) are on these marked slots. Hence at least $\exp(B'/8)$ different second band factors occur there at fixed $a_2$, apart from $o(T)$ incidences. Alternatives in this step need only have the second core. As before one may first remove ordinary multipliers with more than $5\log B'$ prime factors in the second band or with correction exceeding $B'$, at cost $o(T)$. There must therefore be at least $\exp(c_0 r)$ distinct primes of this band at $n+j$, for some absolute $c_0>0$, for instance $c_0=1/200$. Otherwise the count of possible factors is at most
$$
            B'(1+\exp(c_0 r))^{5\log B'+1}<\exp(B'/8).
$$

**Last physical count.** Use factorial order $\lfloor v/2\rfloor$ on the original interval, with all the products having log at most $v^2/2\le L/2$. The mean of the binomial count of this order is at most twice $(\log(C' B')+O(1))^{\lfloor v/2\rfloor}/\lfloor v/2\rfloor!$. Divide by the binomial coefficient at $\lceil e^{c_0r}\rceil$. Since $\log v=o(r)$, this gives (13), say with exponent $-c_0 vr/5$ for large enough $u$. At each site and each fixed $a_2$ there are at most $e^v$ possible numerical multipliers. Consequently sites in (13) with fewer than $\exp(c_0 vr/10)$ occurring $a_2$ in (14) carry only $o(T)$ such incidences in total. This proves the third assertion.

**Supply for (14).** For clarity, there are $\gg 1$ units of reciprocal mass of $a_2$ with $\log(T/a_2)\in[.65v,.85v]$ and least prime above $e^{2v}$. Given any such $a_2$ there are $\gg1$ units of reciprocal mass of integers $b$ with least prime above $e^{2u}$ and $\log(T/(a_2 b))\in[.65u,.85u]$. These facts follow by splitting into factor-two intervals. In each such interval of lower endpoint $X$ the number avoiding primes through $e^{2w}$ is $\gg X/w$ for $w=v,u$ respectively. Indeed use odd Bonferroni with order near $100\log w$, reciprocal mass $\log w+O(1)$ and product density $\asymp 1/w$. Its factorial tail is $o(1/w)$ and rounding costs $\exp(O(w\log w))=o(X/w)$ since $\log X\gg w^2$. There are $\gg w$ factor-two intervals in the specified log window.

Write $a_1=a_2 b$. There are $\gg T/a_1$ choices $T/(2a_1)<l<T/a_1$ for the last multiplier. Since $b<e^{2v}$ and $l<e^u$, the factorization $d=a_2 b l$ has the two required high parts uniquely. Thus there is no overcount. Each such $d$ occurs at least once at the given start. This proves the positive supply and completes the proof of Theorem 4.


### 10. Amplifying entire progressions and separating their extra primes

The terminal experiment has a serious vulnerability. For $n=\operatorname{lcm}(1,\ldots,T)^2-\lceil T/2\rceil$ every terminal denominator goes to one central position. At other positions the labels equal the distance to the centre. This actual table has $Y\to2$. In order to require a whole line of exceptional positions, we now shift the **denominator range**, keeping the base table fixed.

**Theorem 5.** Assume (12). Fix $0<\eta<a_0-\kappa$. With possibly smaller fixed $\delta>0$ defining $r$ in Theorem 4, there is a **single** set $\mathcal Z$ of at most $T\exp(-c_0vr/5)$ physical rows with the following properties. For each integer $8\le m\le u^\eta$ take every integer
$$
                T/m<d\le 2T/m\qquad\text{satisfying (14)}.           \tag{15}
$$
There are $\gg T/m$ such directions, uniformly. Use every term of their actual progressions $J_d=\{j:1\le j\le T,\ d\mid n+j\}$. Uniformly for each $m$, only $o(T)$ incidences lie outside $\mathcal Z$. Except for $o(T/m)$ directions, all but an $o(1)$ fraction of their terms are in $\mathcal Z$. For some $m_*(T)\to\infty$ one can require **all terms** for all but $o(T/m)$ directions at every $8\le m\le m_*(T)$.

At each of these terms in $\mathcal Z$ there are at least $\frac12\exp(c_0r)$ distinct primes with
$$
                t_2<\log q\le v,\qquad q\mid n+j,\quad q\nmid d,   \tag{16}
$$
after excluding $o(T/m)$ directions. For a fixed direction the prime sets in (16) are pairwise disjoint over its terms. In particular even the sites away from an arbitrarily chosen centre must exhibit large extra supports. Neither repeated use of a single physical point nor reusing a common stock of extra primes along one direction can achieve this conclusion.

**Proof.** We give the uniformity details since an argument with one hit chosen per direction would lose the factor $m$ essential here. The count in the supply paragraph of §9 applies with $M_{a_1}/m<l\le 2M_{a_1}/m$, still below $e^u$. Each resulting $d$ has between $\lfloor m/2\rfloor$ and $m$ hits. Every hit has $s_j>T/m$. The number of such physical rows is at most $(1+m/2)f$ by odd-cofactor spacing. At the first grid use the marks in (9) together with slots having the correct high part but $s_j>T/m$. Each additional physical row creates at most one such correct slot. Thus the marked total is
$$
           \ll T\big(\varepsilon_T(u)+m/Y\big)
                      \le T u^{-a_0+\eta+o(1)}.
$$
In §8, numerical multipliers now lie in $(M_a/m,2M_a/m]$. The window has the same log length. The power and count trims cost $o(M_a/m)$ such integers uniformly, by counting through $2M_a/m\to\infty$. Each costs at most $m$ slots. The moment calculation still uses the original length of $I_a$. This proves the first-band conclusion with $a_0-\eta$ in place of $a_0$ and a common choice of $\beta_1,\delta$.

The rarity transfer to the second grids is unchanged. The second multipliers also lie in $(M_a/m,2M_a/m]$ for their own $a$, with the same cancellation in the trims. All parameters can be chosen independently of $m$. Define $\mathcal Z$ simply by the condition that $n+j$ has at least $\exp(c_0r)$ distinct primes of the second band. The last physical count in §9 proves the size bound. A vanishing fraction of numerical directions has more than $5\log B'$ primes of this band by the ordinary-integer factorial bound through $2T/m$. After dropping them, (16) follows. If one of those primes occurred at a second term, it would divide $|j-j'|/d<m$, impossible since $e^{t_2}>m$.

If the uniform exceptional incidence fraction in units of $T$ is $\xi_T=o(1)$, Markov costs $O(\sqrt{\xi_T}\,T/m)$ directions for the proportional assertion, using the lower bound on $|J_d|$. For the complete-line assertion one bad slot costs at least one incidence. Take any $m_*\le u^\eta$ tending to infinity with $m_*\xi_T=o(1)$. The same set $\mathcal Z$ works for every $m$. This last conclusion gives no prescribed rate for $m_*$.

There is a further finite compatibility check. Whenever $d,d'$ both have full lines in $\mathcal Z$, any two common terms differ by a multiple of $[d,d']$. For (15) such a pair of common terms forces both reduced ratios $d/(d,d')$ and $d'/(d,d')$ to be below $m$. This only bounds overlaps of pairs of points. In particular the disjointness in (16) is **within** one direction, and must not be summed as disjointness over all directions.


### 11. Whole lines without any deficit assumption

The preceding small-set size is strong but its input (12) can fail. There is a different conclusion for which no such input is needed. It combines a list estimate with a deletion procedure in which a site is charged at most once, irrespective of the number of passes. In particular the conclusion survives removing all directions that relied on other removed directions.

Put
$$
 B=\min(R,L^{1/3}),\qquad m=\lfloor e^{\eta B}\rfloor,\qquad
 U=\min(e^{cB},L/(C B)),\qquad K=\lfloor e^{\beta B}\rfloor.
$$
Here $c,\eta,\beta>0$, $C$ is sufficiently large and for some $p>1$ we require
$$
                \beta+(2-1/p)\eta<F_p(c).                          \tag{17}
$$
For example take $p=1.1$, $c=2$, $\eta=.003$, $\beta=.007$. The clip in $B$ ensures $U/B\to\infty$ without appealing to any prior estimate on $R$. In particular $e^U>m$ eventually.

**Theorem 6.** On every collapse, among all directions $T/m<d\le 2T/m$ one can keep all but $o(T/m)$ such that the following hold simultaneously.

1. **Every term of every retained progression is a physical singleton.** All their terms are in the very same set of size $\le f$. At each such term through which a retained line passes there are more than $K$ distinct tails $\tau_U(d')$ from retained lines through it.
2. Fix any retained $d$. At each term $j$ of $J_d$ all but $o(K)$ of these distinct tails contain a prime $q>e^U$ absent from $d$. The sets of available such primes at different terms of this one line are disjoint. In particular
$$
            X_j > L+U-\log m-\log B
$$
at **every** such term. This uses the actual radical of the output.
3. Two lines with distinct tails meet in at most one term. Thus through each point one may select $K$ lines with mutually disjoint remaining portions, all in the singleton set and all retaining the continuation property in part 1. Arbitrary iterative traversals are allowed. The proof gives no lower bound on the length of the shortest cycle.

**Proof.** Trim the ordinary directions to
$$
 d/\operatorname{rad}d\le B,\qquad
 \omega_{\le e^U}(d)\le C_1 B,\qquad
 \log d_{\le e^U}\le U\sqrt B,\qquad
 \omega_{(e^U,\exp(2U\sqrt B)]}(d)\le\sqrt B.                      \tag{18}
$$
The first two trims follow as in Theorem 2 at numerical length $2T/m$. For the third, the mean on this numerical interval is $O(U)$ by the prime log sum with powers. For the fourth it is $O(\log B)$ by the reciprocal-prime sum. These are direction losses $o(T/m)$. In the second trim an exponentially small error follows from the factorial bound, even for a fixed sufficiently large $C_1$.

For any lists of size $K$ on the possible sites $\{j:s_j>T/m\}$, the number of captured trimmed incidences satisfies
$$
 \ll T\exp\left(\left[\beta-F_p(c)+\eta(p-1)/p+\epsilon+o(1)\right]B\right)
                        =o(T/m).                                  \tag{19}
$$
Indeed there are at most $(1+m/2)f\ll T e^{-(1-\eta)B}$ such sites. Each tail costs at most $B\Delta_{\lceil C_1 B\rceil}(n+j)$ for a common log window of width $\log2$, with the window location allowed to depend on the tail and correction. Apply (3) with small fixed slack. The extra $\eta$ in (17) pays for **one potentially bad term anywhere along a line**.

While some site is on at least one remaining line but has at most $K$ distinct remaining tails, record this list and remove all remaining lines through that site. The site cannot trigger twice. The eventual recorded lists are allowed in (19) since that estimate was simultaneous for every choice. Each removed direction is charged at one actual incidence. Thus only $o(T/m)$ directions are lost, and at termination every occupied site has more than $K$ tails. This argument also works after an arbitrary preliminary thinning, with the same absolute error.

The tails are squarefree since $e^U>B$. Two distinct tails have a prime $q>e^U$ in one but not the other. The lcm of the two directions is at least $q$ times the direction missing it, hence exceeds $T$. Their meeting point is a singleton, because the lcm divides $s_j$. This also proves the intersection assertion.

For the stronger one-sided claim fix $d$ through a site and write $\tau=\tau_U(d)$. Every retained $\tau'$ dividing $\tau$ satisfies
$$
                      \tau/\tau'\le 2\exp(U\sqrt B).
$$
This follows by (18) applied to the other direction and by the factor-two window. Hence the ratio uses only the last band in (18) for $d$. There are at most $2^{\sqrt B}=o(K)$ such possibilities. A remaining tail supplies a prime absent from $d$, giving the radical bound. As in (16) no such prime occurs at another term of $J_d$. This proves all assertions.

**A quantitative incompatibility test.** Under collapse, for almost every direction in this window, *at every term* one may delete up to $\lfloor K/2\rfloor$ other high-product values and still find a retained partner with a prime absent from the direction. In particular to contradict collapse it would suffice to find a positive fraction of directions having even one term with too few such alternatives, counting distinct tails. A theorem only about a typical term of one selected progression would need its quantifiers checked before use.

### 12. Putting original sources on the whole lines

Here is a version of Theorem 6 with real source names attached. It gives a precise alternative when the layer count is unrestricted. Use a fresh experiment. For each genuine repeated name $s$ with $H_s=T/s$, $D_s\ge .9 R$, use primes
$$
                   H_s/m<p'\le2H_s/m,\qquad p'\nmid s.
$$
Omit the $o(T)$ source rows needed for the trims below. Write $P_s$ for the available count. Put mass $m_s/P_s$ on each edge $(s,p')$ to direction $d=sp'$, where $m_s$ is the original multiplicity. For this section an edge requests the **entire** progression. It is charged once. This is neither a pair of donor triples nor a count of $|J_d|$ different input requests.

**Theorem 7.** Suppose $\eta<.1$ and choose $\alpha>0$ with
$$
               \alpha+\beta+(2-1/p)\eta<F_p(c).                     \tag{20}
$$
For the example after (17) one may take $\alpha=.001$. All but $o(T)$ of the original source mass can be placed in a system in which every direction has one or both of the following properties, witnessed entirely by this same system.

* At every term of the direction there are more than $K$ different tails of directions also carrying genuine source requests. These terms are singletons, with the fresh primes and excess of Theorem 6. A witnessing line may itself be heavy, so continuation through all its other terms requires that the second alternative be excluded.
* The direction $d$ itself has at least a constant times $e^{\alpha B}$ **different genuine source names** of the form $d/p'$ sending requests to it. The total incoming mass on that direction exceeds $m e^{\alpha B}$.

For each retained name at least half its prime choices are retained. A negligible source mass here means the sum of weights of missing edges, so it also implies that all but $o(T)$ original rows keep a $1-o(1)$ fraction of their choices. The second alternative is unnecessary on any preselected subpopulation whose union of possible prime bands has reciprocal mass $\le e^{\alpha' B}$ with fixed $\alpha'<\alpha$. In that case the conclusion holds on that population up to $o(T)$ absolute loss, even when the actual layers are very distant.

**Proof.** The prime number theorem gives $P_s\asymp H_s/(mD_s)$ after a small deletion. Indeed $\log m\le .1R$ and in a layer $V\le D_s<2V$ the primes are in $[e^{V/2},e^{2V}]$ for large $T$. As in the transport supplement the cost of excluding rows with more than $e^{V/4}$ factors there is summable and $o(T)$ over dyadic $V\ge .45R$. The rough-quotient estimate $m_s\ll H_s/D_s$ in that supplement now gives mass at most $C_*m$ per edge, with $C_*$ absolute.

We can impose (18) on every extension from a surviving name. The claims on the source $s$ itself follow by counting at the original rows, using probability at most $2/a$ for divisibility by each $a\le T$. For the power trim, $s\le T$ and tightness follows by summing over prime squares and then controlling each small valuation. The other three bounds follow by the same factorial and first moments as before, since products or powers exceeding $T$ never divide $s$. Take half the last three thresholds before adding a single new prime, and $C_1$ sufficiently large. The new prime does not affect the correction, adds at most one to each count and at most $U$ to the small log. All trims cost $o(T)$ genuine input rows.

Group all current edges by $d$, with total weight $G(d)$. While a direction of positive weight at most $m e^{\alpha B}$ has some term with at most $K$ remaining tails, delete that direction and charge the loss at the term. If a source has lost at least half of its initial choices, remove all its remaining edges too. Iterate both rules to exhaustion. At the **first direction charge** at a site record its list. All later charges there still belong to this list by monotonicity. Thus (19) times $m e^{\alpha B}$ bounds the sum of all direct charges by $o(T)$, by (20). Source deletions cost no more than these direct charges, since all earlier losses of a source that is about to be deleted were direct. Deleting a source can lower the weights of formerly heavy directions, which is why the test uses current weights throughout.

Now every surviving direction failing the first test has weight above the threshold. Distinct incoming edges at that direction have distinct primes and names. The per-edge bound proves the second alternative. To remove that alternative under the stated band hypothesis, first trim sources with more than $e^{(\alpha+\alpha')B/2}$ prime factors in the union, by its first moment. Each $d$ then has at most this many possible removed primes plus one by any witnessing source. Its weight cannot exceed the threshold for large $B$.

This result covers arbitrarily diffuse deficits by an explicit alternative. It does **not** let us count a multiply sourced direction as many physical sites. For example a term of a heavy direction need not have a second tail by virtue of its many names. If the extensions satisfy $p'\le e^U$, distinct tails on the first branch must already differ in the sources. Without this additional restriction it is possible for several extensions of one source to supply different tails.


**Effective test for the second branch.** The last hypothesis on prime bands can be weakened substantially. Use the initial eligible names and put
$$
     a_q=\max_{s:\ q\text{ available at }s}
                     \frac{m_s}{C_* m P_s},\qquad
     \mathcal M=\sum_q a_q/q                                     \tag{21}
$$
with empty maximum zero. Assume only $\mathcal M\le e^{\alpha' B}$ for $0\le\alpha'<\alpha$. Delete names with $\sum_{q\mid s}a_q>e^{(\alpha+\alpha')B/2}$. Their total original population is $o(T)$ by the exact interval bound and Markov. For a direction $d$ with at least one retained witness, the sum over $q\mid d$ is at most the latter threshold plus one. Multiplying by $C_*m$ bounds the entire incoming weight, including all its possible names. This excludes the heavy branch. For a fixed population the weights in (21) are computed once, before peeling.

### 13. What would now contradict collapse

The numerical line law of Theorem 6 has a useful consequence even without studying prime freshening. On the directions of §11 take any subset $\mathcal C$ for which the following deterministic removal process can empty the set. At a step it is legal to choose **one** site still incident with at most $K$ distinct remaining tails and discard all current lines incident there. If it is possible to empty the set then
$$
                              |\mathcal C|=o(T/m).                 \tag{22}
$$
This is a simultaneous assertion for every such subset and every ordering. Indeed removing the numerical exceptions (18) first preserves the existence of the order by monotonicity. Now apply (19) to the lists at the first use of each site. Thus a positive fraction of directions admitting a removal order would suffice to contradict collapse. Every direction in such a fraction could initially have high degree at **every** site. A proof by trying to exhibit many initially weak directions would impose a stronger requirement.

One can even allow a total budget of erroneous removals. If some paid steps are allowed to delete arbitrary lines, the number erased by the free steps still obeys (22), by the identical first-use argument. In particular no paid deletion of $o(T/m)$ lines can trigger a positive-proportion cascade. These statements concern the actual residues $-n\bmod d$, including all forced overlaps for composite steps.

The unresolved issue is an independent arithmetic obstruction to the resulting family, or a separate proof of linear label density. In particular the presence of many singleton terms, even with the fresh-prime constraint, is not a lower bound of order $T$ for their union. The power in (13) gives an upper bound on a necessary support size under (12). It supplies no reverse inequality. The half-density construction in the control supplement shows why conditioning on a served population alone is dangerous. The centered table in §10 tests the simpler one-hit law. Neither example has $Y\to\infty$.

### 14. Reading and checks

The moment proof uses the classical prime reciprocal estimate, Mertens product estimate, Chebyshev upper bound and elementary inclusion-exclusion. The prime extension count uses the prime number theorem. For background on prime estimates see [Dusart](https://arxiv.org/abs/1002.0442). For context on the maximum over divisor windows and random subset sums see [Ford, Green and Koukoulopoulos](https://arxiv.org/abs/1908.00378). No distribution theorem for typical unshifted integers is invoked for an arbitrary translated interval.

The quantitative tests use fixed strict slack throughout. Constants in the exponent may depend on it, and $C$ in the upper cutoff is selected after the other fixed parameters. The companion files in the research package contain the source-fibre bound and a matching audit. The elementary rough-quotient estimate used above also follows directly as follows. On $H+O(1)$ consecutive quotient slots the true occurrences avoid all primes less than $T$. For $Q=\lfloor H^{1/10}\rfloor$ put $G=\sum_{d\le Q}\mu^2(d)/\varphi(d)\gg\log H$ and form $\sum_{d\le Q}\mu(d)c_d(x)/\varphi(d)$ with $c_d$ the Ramanujan sum. Its value at every survivor is $G$. The square summed over the interval is at most $(H+1)G+O(Q^4)$, by the diagonal sum and spacing at least $Q^{-2}$ between distinct reduced frequencies, with total absolute coefficient sum at most $Q$. Division by $G^2$ proves $m_s\ll H/\log H$ as used in §12.

The code checks finite pivot schedules, weighted grid counts, nested multipliers, disjoint prime supports, lists and recursive deletion with exact rational loads. These checks address finite implications only. The manuscript is a candidate proof of the stated intermediate results, without a claim of priority or of a resolution of #461.
