# Erdős #461 · Rising Sea XV

**The law of whole quotient intervals at one fixed start**

30 December 2026 · Research proof for independent scrutiny. The uniform linear bound remains open in this work. No priority claim or formal verification is intended.

## 1. Moving the question from a witness to a whole grid

Let $t\to\infty$ and $n\ge0$ be integers. Use natural logs,
$$
 L=\log t,\quad \ell=\log L,\qquad
 s_i=\prod_{p<t}p^{v_p(n+i)},\quad f=\#\{s_i:1\le i\le t\}.
$$
Assume throughout the analytic results that for every fixed $\xi>0$ and every sequence of reduced fractions $A/B$ with $1\le B=t^{o(1)}$, $|A|\le t^{1+o(1)}$,
$$
             \sum_{t^\xi<p<t,\ p\mid Bn-A}1/p=o(1).                 \tag{R}
$$
The application to all possible collapses $f/t\to0$ uses [XII §10](https://github.com/RexHannes/Erdos-461-Proof-/blob/99feb67809183209f6598eddcd29d4f0a405c68d/docs/TERMINAL_SAMPLING_RS_XII.md). The argument under (R) is separate from this application. There is no prescribed collapse rate, height bound or Poisson–Dirichlet normalization. No prime assignment is randomized.

Choose $u\to\infty$, $u=o(L)$, $y=\exp u$, $0<a<b<1$. Set
$$
 \mathcal D=\{d:y^a<t/d\le y^b,\ P^-(d)>y\},\qquad
 m_d=\lfloor n/d\rfloor,\quad r_d=n-dm_d,\quad H_d=t/d,\quad
 h_d=\lfloor(n+t)/d\rfloor-m_d .
$$
Here $P^-$ means least prime factor. Give each $d$ weight $h_d/J$, $J=\sum_d h_d$. A slot $(d,j)$ is the actual row $i=dj-r_d$, $1\le j\le h_d$. Write
$$
 c_{d,j}=\prod_{p<h_d}p^{v_p(m_d+j)},\quad
 f_d=\#\{c_{d,j}\},\qquad l_d=\#\{s_{dj-r_d}:1\le j\le h_d\}.
$$
Thus $l_d-f_d$ counts the actual identifications due to projection. Write $c_0=\exp(-\gamma_{\rm E})$.

**Theorem A.** If $u=o(\ell^2)$, the following hold in probability over $d$ and in weighted mean.
$$
 \boxed{\quad
       f_d/h_d\longrightarrow 1-c_0,\qquad
       l_d/h_d\longrightarrow1,\qquad
       (l_d-f_d)/h_d\longrightarrow c_0 .
       \quad}                                                       \tag{1}
$$
In fact all but $o(J)$ slots have a parent label bigger than $t$, even bigger than $t h_d^K$ for **each fixed** $K$. On these slots the parent label is a singleton on the entire original interval. A positive fraction of all slots have a product exceeding $h_d$ formed **solely from primes below $\sqrt{h_d}$ in the actual child**. This fraction converges to $\Pr(T>2)$, where $T$ is the sum of the points of a Poisson process of intensity $dx/x$ on $(0,1]$. These conclusions persist on any positive weighted fraction of directions even selected using the table.

For a uniform index $j$ within a given grid let $M_{d,j}$ count the occurrences there of its child label. In probability over grids the empirical distribution satisfies
$$
 \left(\frac{\log c_{d,j}}{\log h_d},\frac{\log M_{d,j}}{\log h_d}\right)
        \ \Longrightarrow\ (T,(1-T)_+) .                           \tag{2}
$$
For example the entropy of the child label of a uniform index divided by $\log h_d$ converges to $1-c_0/2$. These results count different positions and genuine label equalities inside a child.

**Theorem B.** For **every** $u\to\infty$, $u=o(L)$, the quotient starts inherit (R) in the following sense. Given fixed $0<\xi<1$ and $\epsilon_t\downarrow0$, put
$$
 Z_d=\max_{\substack{(A,B)=1,\ 1\le B\le h_d^{\epsilon_t}\\
                          |A|\le h_d^{1+\epsilon_t}}}
       \sum_{\substack{h_d^\xi<p<h_d\\p\mid Bm_d-A}}\frac1p .
$$
Then $Z_d\to0$ in probability over $d$. This includes scales above and below Theorem A. For $u/\ell\to\infty$ there is a short lifting proof. It also works on the separate family $d=g$ prime, $t^{1-\eta}<g\le t^{1-\eta/2}$, fixed $0<\eta<1/4$, with its own normalized slot weights.

**Consequences for support.** For fixed $\epsilon>0$, on all but a vanishing weight of grids of Theorem B, [XIII Theorem 1](https://github.com/RexHannes/Erdos-461-Proof-/blob/47405c70eb692d250e4ad6c2263f13793b7daa99/docs/OVERSHOOT_SUPPORT_RS_XIII.md) gives at least
$$
                   h_d/(\log h_d)^{8+\epsilon}                       \tag{3}
$$
**different positions per grid** at which the product of distinct prime divisors of the child integer between $\exp((\log h_d)^{1/2})$ and $h_d^{.31}$ exceeds $h_d\exp(c(\log\log h_d)^2)$ for a fixed $c>0$. All are parent singletons because the product multiplied by $d$ divides $s_i$ and exceeds $t$. In particular this holds separately for almost every giant prime by reciprocal mass. One may erase half the bound (3) on each such grid after seeing the table. The same reasoning using XIII Theorem 2 gives (3) for its exact marked child family at width $c_1\log\log h_d\log\log\log h_d$, with new constants. These are **new certificates in each child**. They need not belong to the original XIV pair family.

The constant in (1) is familiar from typical-start work, for instance [2612.00879](https://aixiv.online/abs/2612.00879). Here the starts are integer quotients of the **same** $n$, which can be exceptional. We cannot use a natural-density exceptional set to control them.

## 2. Distribution of the starting residue itself

We sample the floor $\lfloor n/d\rfloor$ directly. Two or more offsets can then be tested simultaneously, including primes larger than a grid.

For this section take $u=o(\ell^2)$. Use only complete dyadic prime blocks in each of the log ranges $[L^{.1},L^{.2}]$ and $[L^{.5},L^{.6}]$. Require in $d$ at least $k=\lfloor\ell/20\rfloor$ occupied blocks of the first type and one of the second. Require the first $k$ occupied blocks of the first type and first of the second to each contain just one factor with exponent one. Write $d=cpS$ after deleting these factors, with $p$ of the second type and $S$ a product of the $k$ first-type primes. Require $(c,n\bmod c)$ on no line containing at least $t\exp(-L^{.9})$ points of $(z,n\bmod z)$ for $1\le z\le t$. Call the resulting directions good.

For every subinterval $\mathcal I$ of the allowed range of $d$, every integer $1\le q\le \exp(10^{-4}\ell^2)$ and every residue $r$ modulo $q$,
$$
 \boxed{
 \left|\sum_{d\in\mathcal D\cap\mathcal I,\ {\rm good}}
     \frac1d\left(1_{m_d\equiv r\bmod q}-\frac1q\right)\right|
       \ll \exp(-.003\ell^2).}                                     \tag{4}
$$
There is **no** extra $1/q$ claimed in the error. A fixed further test on $c$ and the deleted block names is allowed. One cannot impose an arbitrary test on $d$ after seeing the deleted primes.

**Proof.** We use the collision estimate in XII §3. For a set of $N=t^{1-o(1)}$ distinct $c\le t$ with no line containing more than $N/\lceil2P\rceil^{10}$ of their graph points, write $\mu_p$ for the distribution of $\lfloor n/c\rfloor\bmod p$. The input is
$$
       \sum_{P<p\le2P}(\log p)\sum_z\mu_p(z)^2\ll L .                \tag{5}
$$
In brief, take the determinant of all monomials of degree at most $\lceil2P\rceil$ on a square sample of points. A residue of the floor puts the corresponding rows on one line modulo $p$. Taylor expansion in the transversal coordinate, summing the resulting valuations, gives (5). The probability of a singular sample is controlled by the no-line condition and the convex lattice-arc bound. We use the proof of (6) in the linked XII for this input.

Fix the blocks, writing $P$ for the lower endpoint of the $p$ block, $S_0$ for the product of lower endpoints in the other blocks. Split $c$ into dyadic intervals $[X,2X)$. Nonempty pieces have $X=t^{1-o(1)}$ and $XP S_0\le t$. In each of the $k$ blocks sample uniformly $M=\lfloor L^{.4}\rfloor$ distinct primes, independently across blocks. There are $N_*=M^k$ possible sampled tuples. Group the eligible $c$ before choosing $p$, recording the integer endpoints of the permitted interval of $pS$, the residues of $m_c=\lfloor n/c\rfloor$ modulo every sampled prime and modulo $q$. The other block and line conditions are tests on $c$ once the blocks are specified. Log group count is
$$
 O(L^{.6}+kM L^{.2}+\ell^2)=o(L^{.7}).
$$
Discard for now groups of size less than $X\exp(-L^{.8})$. All larger ones meet (5) since $\log(t/X)=O(L^{.6}+\ell L^{.2}+u)$ and a line with that many points after division by $\lceil2P\rceil^{10}$ would violate the cutoff.

Fix a group and $p$. Vary $x_0=m_c\bmod p$ over $0,\ldots,p-1$ with uniform law. For each allowed $S$ define
$$
    Y_S=(m_c-x_0)p^{-1}\pmod{qS},\qquad
    X_S=1_{\{r S\le Y_S<(r+1)S\}},
$$
using least nonnegative representatives for $r,Y_S$. Only the recorded residue of $m_c$ modulo $qS$ is used here, so $X_S$ is a function of $x_0$ on the whole group. At the actual residue the identity
$$
 \lfloor n/(cpS)\rfloor
   =\lfloor \lfloor m_c/p\rfloor/S\rfloor
$$
makes this exactly the test in (4).

For two tuples replace $x_0$ by a uniform residue modulo $q[S,S']$, with brackets denoting lcm. This costs $O(qSS'/p)$ in total variation, smaller than any $\exp(-A\ell^2)$ for fixed $A$. In that comparison $Y_S,Y_{S'}$ are reductions of one uniform residue, by consistency of the recorded residues. Each test has expectation $1/q$. Given the shared residue modulo $g=q(S,S')$, the two coordinates are independent by CRT. Each conditional mean differs from $1/q$ by at most $g/(qS)$ or $g/(qS')$, respectively, by counting an interval in a residue class. For different tuples these errors are at most $\exp(-L^{.1})$ because a prime has changed in at least one disjoint block. The diagonal second moment is at most one. For the centered sum over eligible tuples with weights $S_0/S\le1$, its second moment is thus
$$
 \ll N_*+N_*^2\{\exp(-2L^{.1})+q(2^k S_0)^2/P\}
         \le N_*^2\exp(-.018\ell^2).
$$
The normalization uses **all** possible sampled tuples. This avoids conditioning on having enough eligible ones.

By Cauchy the mean under $\mu_p$ costs at most $N_*\exp(-.009\ell^2)(p\sum_z\mu_p(z)^2)^{1/2}$ up to constants. The latter square-root factor averages $O(\sqrt L)$ over the full block by (5) and the prime number theorem. For the additional factor $X/c$ in (4) use the same Cauchy bound on the absolute value before averaging over the group, since $X/c\le1$. Restoring $1/(X p S_0)$, summing over $p$ and over the large groups, costs
$$
 \ll N_*\exp(-.008\ell^2)/(S_0\log P).
$$
The small groups contribute less by their total size and the trivial tuple bound $N_*$. If $n_j$ is the number of primes in block $j$, average over the samples and multiply by $\prod_j(n_j/M)$. Each eligible tuple has exactly this inverse inclusion factor. Summing over blocks now costs at most $(O(\ell))^{k+1}$ by the estimates for the sums of $n_j/S_{0,j}$ and $1/\log P$ on dyadic blocks. The $O(L)$ intervals for $c$ and all these factors together cost $\exp(o(\ell^2))$. The decomposition is unique. This proves (4).


## 3. Size of the sample and loss of directions

For any $u\to\infty$, $u=o(L)$, harmonic mass satisfies
$$
 \sum_{\substack{d\in\mathcal D\\m\mid d}}\frac1d
       =\frac{c_0(b-a)+o(1)}m
       \quad(P^-(m)>y,\ 1\le m\le t^{2/5}).                         \tag{6}
$$
Indeed remove $m$. The remaining interval has log width $(b-a)u$ and lower endpoint at least $t^{.59}$. The dimension-one fundamental lemma of sieve theory on each dyadic block of scale $X$, at level $X^{1/3}$, gives the interval length times $(c_0+o(1))/u$ plus $O(X^{1/3})$ by rounding. Here $\log X/u\to\infty$ uniformly and Mertens gives the product. Partial summation gives (6), as in XII §6. This argument also gives the upper bound for a subinterval by using its own length and the same additive errors. Thus $J/t=c_0(b-a)+o(1)$ and the normalized harmonic law differs from the slot-weighted direction law by $o(1)$ in total variation, since $H_d\ge y^a$.

For $u=o(\ell^2)$ the bad directions have harmonic mass $o(1)$. Here is the check. By (6) the expected numbers of primes from the two auxiliary ranges are $(.1+o(1))\ell$ each, with variance $O(\ell)+o(\ell^2)$ by pairs. The expected number of squared factors in them or pairs in the same block is $o(1)$ by reciprocal squares and $\sum_{P\ {\rm dyadic}}O((\log P)^{-2})=o(1)$ in those ranges. Thus the required deletions are available.

At most $t^{o(1)}$ lines reach the richness threshold, by counting pairs. Writing a line in the form $r=A/B+(z/w)c$ with both fractions reduced, lattice spacing gives $w,|z|\ll\exp(L^{.9})$, $B\mid w$, $|A|\le t^{1+o(1)}$. Every undeleted prime $p>t^\alpha$ of $d$ for fixed $\alpha>0$ then satisfies $p\mid Bn-A$ if $c$ is on this line. In $(t^\alpha,t^{1/5}]$ distinct intercepts share at most $O_\alpha(1)$ such primes by taking the cross-difference. Deleting shared primes costs $t^{-\alpha+o(1)}$ in reciprocal mass and negligible direction mass by (6). Remaining disjoint agreement sets have total mass $O_\alpha(1)$ and maximum mass $o(1)$ by (R). By (6) the mass of directions containing a pair in any one of the sets tends to zero. The chance of having fewer than two prime factors anywhere in the band becomes arbitrarily small as $\alpha\downarrow0$ by the mean $\log(1/(5\alpha))+o(1)$ and variance at most that mean plus $o(1)$. This proves the claim. We will drop bad directions **only for bounded statistics**.

## 4. From residue tests to a process on each grid

Under the normalized harmonic law restricted to good directions, replace $h_d$ first by $h=\lfloor t/d\rfloor$. This changes at most one slot per grid. Partition by $h$ so all ranges of indices and test primes are fixed before applying (4). The partition costs $\exp(O(u))$. For every fixed number of fixed-power tests in $h$ on $m_d$ modulo a single modulus $\le h^{O(1)}$ we can use the uniform residue model on each piece **in the sum over pieces**. This remains true for sums of $\exp(O(u))$ tests with coefficients $\exp(O(u))$, since their total additive error is $\exp(-.003\ell^2+O(u))=o(1)$. This asserts no relative accuracy on a single piece of very small mass.

Fix $0<\beta<A<\infty$. Record for each slot $j$ the point measure
$$
        \sum_{h^\beta<p<h^A,\ p\mid m_d+j}
                      \delta_{\log p/\log h}.
$$
For any fixed number of distinct offsets $j_1,\ldots,j_s\le h$ chosen as functions of $h$, the joint limit over directions is that of independent Poisson processes on $(\beta,A)$ with intensity $dx/x$. This holds also when the offsets are sampled independently of $m_d$ given $h$, without replacement. In fact it suffices to take joint falling factorial moments of counts in finitely many disjoint subintervals at each offset. At fixed total order $k'$ the product of the tested primes is at most $h^{Ak'}$. Each consistent prescription is a single residue test modulo the product of the **distinct** primes. The total number of terms, even summing over all offsets and lengths, is at most $\exp(O_{A,k',s}(u))$.

Terms having one prime at two offsets require that it divide a nonzero difference of size $<h$. Such a difference has at most $1/\beta$ prime factors in range, so their total reciprocal mass is $O_\beta(h^{-\beta})$ for that pair. Grouping by the finitely many patterns of coincident primes, the remaining prime sums are bounded by powers of the harmonic mass of the band. In the product model the omitted diagonals also cost $o(1)$ by reciprocal squares. Distinct primes give exactly reciprocal weights by CRT. Mertens and the method of moments give the asserted joint limit. This estimates the entire contribution of coincidences, without assuming different offsets use independently chosen starting residues.

Taking one and two independent uniform indices in a grid proves convergence of the empirical law in probability by the second moment, since the diagonal has probability $\le1/h$. The same argument applies to a fixed tuple of distinct shifts of a uniform index or a prescribed family of index tuples depending on $h$ alone, provided two independent tuples intersect with probability $o(1)$. In the latter argument use bounded continuous test functions and remove intersections before computing the second moment. This covers, for example, an average over each of finitely many long subintervals.

For the log-product limit the part $p<h^\beta$ of the first-power log has normalized expected size at most $\beta+o(1)$ by (4) and the prime sum. To handle powers at all primes through $h^A$, truncate at the first $p^k>h^{A+2}$, a tested modulus $\le h^{2A+2}$. The fraction of affected slots is $o(1)$ by the union bound and (4). Below the truncation the expected extra unnormalized log is bounded by
$$
       \sum_p\sum_{k\ge2}\frac{\log p}{p^k}+o(1)=O(1).
$$
No actual height estimate on the exceptional slots is needed. Let $\beta\downarrow0$. Replacing $h$ by $h_d$ does not alter the limit. Endpoints differing by a relative $O(1/h)$ are covered by arbitrarily narrow fixed log bands, which have arbitrarily small limiting hit probability. The extra slot costs $O(1/h)$ for bounded tests. Restoring bad directions and the actual weights proves that the empirical law of
$$
     \frac1{\log h_d}\sum_{p<h_d^A}v_p(m_d+j)\log p
$$
converges in probability to $A T$ for each fixed $A>0$, with the common process coupling for several different $A$.

For clarity, the Laplace transform of $T$ is
$\phi(s)=\exp(\int_0^1(e^{-sx}-1)\,dx/x)$. It has no atom at zero, and $-\phi'(s)=\phi(s)(1-e^{-s})/s$ gives $x\,dF(x)=(F(x)-F(x-1))\,dx$ for its distribution function $F$. In particular it is continuous and linear on $[0,1]$, with slope $\lim_{s\to\infty}s\phi(s)=c_0$ by the integral formula for Euler's constant. Also $\Pr(T>2)>0$, for example from four points in $(.6,1]$.

## 5. Converting the law into label counts

On a grid of length $h_d$ labels greater than $h_d$ are unique by divisibility of differences. There are at most $h_d^{1-\epsilon}$ distinct labels at or below $h_d^{1-\epsilon}$. The empirical limit at $A=1$ followed by $\epsilon\downarrow0$ squeezes $f_d/h_d$ to $1-c_0$. At $A=1/2$ it gives the stated square-root test. Multiplying the product at any fixed $A$ by $d$ gives a divisor of the full parent label, since every prime involved is below $t$. This is true even if some of these primes divide $d$. Hence the limiting upper fraction of slots failing $s_i>t h_d^K$ is at most $\Pr(A T\le1+K)$, since $H_d/h_d\to1$. Let $A\to\infty$ **after** the limit. This proves (1) including the parent assertion. Boundedness gives the mean statements.

For (2), spacing gives $M_{d,j}\le1+h_d/c_{d,j}$. Conversely for fixed $\epsilon>0$ the number of slots with $c_{d,j}\le h_d$ and $M_{d,j}<h_d^{1-\epsilon}/c_{d,j}$ is at most
$$
              h_d^{1-\epsilon}\sum_{l\le h_d}1/l=o(h_d).
$$
This deterministic bound does not use the prime law. It gives (2) and the entropy statement by bounded convergence for the normalized log multiplicity. The mean of $(1-T)_+$ is $\int_0^1 F(x)\,dx=c_0/2$.

**An endpoint with fixed constants.** A weaker positive-supply conclusion persists at $u=c\ell^2$ for a sufficiently small **fixed** $c>0$. To see this count primes with $h^{.38}<p<h^{.39}$ dividing $m_d+j$ and test the third falling factorial. The empirical means of the third and the sixth ordinary powers of this count converge in probability to their respective Poisson moments, and so does the third factorial moment. Indeed the variance calculation uses at most twelve prime factors and two offsets. The maximum modulus is $h^{4.68}$, and even brute summation over lengths, offsets and primes uses at most $\exp(10u)$ terms for large $t$. For example take $c=10^{-6}$. Apply this first on good grids with length $h$, and restore actual lengths by keeping these same positions. The interval of primes then remains strictly below $\sqrt{h_d}$ and triples overshoot $h_d$ by a fixed power. By Cauchy the proportion with a triple is bounded below by a fixed positive constant on almost every grid, since the limiting third factorial moment is $\log(.39/.38)^3>0$ and the second moment of that factorial is bounded. This does not assert the whole law (1) at fixed $c$.


## 6. Inheritance with no gap between scales

We prove Theorem B. It suffices to fix a positive threshold $\rho$ for the reciprocal agreement. First take $u=o(\ell^2)$ and $h=\lfloor t/d\rfloor$. Enlarge the prime range to $[h^\xi/2,2h]$ and the rational box to $1\le B\le h,\ |A|\le h^2$. Exclude primes dividing $B$ since the fraction is reduced. For a given rational, if the agreement mass exceeds $\rho$, the sum of products of reciprocal weights over ordered $k'$-tuples of **distinct** agreeing primes is at least $(\rho/2)^{k'}$ for any fixed $k'$ and large enough $h$. Indeed previously selected primes remove at most $2k'h^{-\xi}$ at each step. In the uniform residue model the expected sum is at most
$$
       \left(\sum_{p\ge h^\xi/2} p^{-2}\right)^{k'}\ll_{k'} h^{-\xi k'} .
$$
Use $k'>5/\xi$. The union over $O(h^3)$ rationals still costs $o(1)$, uniformly in $h$. Transfer the **nonnegative sum** over good directions by (4) and §4, since the entire expansion has $\exp(O_{k'}(u))$ terms. Add the $o(1)$ direction mass excluded in §3. This case gives a stronger assertion even for the enlarged rational box.

For $u/\ell\to\infty$ we need no determinant. From a bad quotient lift its offending rational to the parent by the exact formula
$$
                       \frac{A'}{B'}=r_d+d\,A/B                         \tag{7}
$$
in reduced form. For rough directions $B<y$, so $(d,B)=1$, $B'=B$, and $d\mid B'n-A'$. This also holds for a giant prime since its size dominates $B$. The bounds are $B'=t^{o(1)}$ and $|A'|\le t^{1+o(1)}$. Every agreeing child prime agrees with (7), by $n=dm_d+r_d$. In the rough case the agreement is in the common window $[\exp(a\xi u/2),\exp(2u)]$. Its total prime reciprocal mass is bounded by a constant depending only on $a,\xi$. Two distinct lifts share agreement of mass at most
$$
               O\big(L\exp(-a\xi u/2)/u\big)=o(1)
$$
by the size of their nonzero cross-difference. Hence there are only $O_{a,\xi,\rho}(1)$ different offending lifts. Otherwise take a sufficiently large **fixed** number of them and apply the first two inclusion-exclusion bounds. For giant directions use the window $[t^{\eta\xi/3},t^{2\eta}]$ instead, with the same proof.

In the giant case, each bad $g$ itself agrees with a listed lift. Their combined reciprocal mass tends to zero by the parent (R). In the rough case, each bad $d$ has all its prime factors agreeing with a listed lift. Use a band $(t^\alpha,t^{1/5}]$ as in §3. Having no factor in this band costs arbitrarily little harmonic mass as $\alpha\downarrow0$, by (6). For fixed $\alpha$, having an agreeing prime of a listed lift in this band costs $o(1)$ by (6) and (R). This gives the assertion without comparing $o(1)$ with any shrinking lower bound. Splitting the ranges at $u=\ell^{3/2}$ completes Theorem B.

Here and in (3) we use a precise selection principle. For each fixed $\xi,\rho$ and any $\tau>0$ there is a small **fixed** positive box exponent $\epsilon$ for which the limsup weight of directions with agreement above $\rho$ is at most $\tau$. Otherwise diagonalize exponents decreasing to zero on a violating subsequence. If a property valid on every sequence satisfying (R) fails on a positive weight of children, prescribe a summable sequence of such $\tau$ with total smaller than that weight. Take grids in the failure set avoiding successively more exceptional sets for $\xi,\rho\downarrow0$, allowing a factor two in the exceptional budgets. The selected sequence satisfies (R), a contradiction. For a lower bound with an implicit constant use the stronger exponent $8+\epsilon/2$ first, with the fixed overshoot constant of XIII and the same parameters on the selected sequence.

This selection works at any **fixed finite number of generations**, including choices of scales based on the inherited table provided the scale assumptions hold uniformly on the selected nodes. The conditional weight at a node is its own normalized slot measure. To see the assertion for a property of the descendants, take the event that its conditional failure probability exceeds a fixed tolerance as the bad-child property, and induct. The product of the successive divisors gives the actual last direction by nested integer division. Multiple paths to that direction have not been identified. This procedure gives neither a uniform error at unbounded depth nor an independent law of different children.

## 7. Where the identities force overlap, and where they forbid it

Put $I_d=\{i:d\mid n+i\}$, $U=\bigcup I_d$, $r(i)=\sum_d1_{i\in I_d}$. Every parent equality class is wholly inside or outside each $I_d$. Indeed $d<t$ has all its primes below $t$. Two different $d$ have lcm greater than $t$, since the ratio of one to their gcd, if nontrivial, exceeds $y$ and the other exceeds $t/y^b$. Thus multiple visits concern only singleton parent labels. With $m(i)$ the parent multiplicity, the finite identities are
$$
       J-\sum_d l_d=\sum_{i\in U}(1-1/m(i)),\qquad
       J-|U|=\sum_{i\in U}(r(i)-1).
                                                                    \tag{8}
$$
For $u=o(\ell^2)$, (1) makes the first sum $o(t)$. On a collapse $|U|\le f+J-\sum l_d=o(t)$. Hence **all** the loss as a fraction of $J$ occurs between grids at these scales. This remains true though the loss from forgetting parent labels *inside* the grids, $\sum(l_d-f_d)$, is asymptotically $c_0J$. The two operations cannot be combined as two independent savings.

There is an opposite regime. If $D_i=\log(t/s_i)$ satisfies $D_I/u\to0$ in probability on a uniform parent row $I$ and $u=o(L)$ tends to infinity, then $J-|U|=o(t)$. For completeness, the log of the product of the parent prime powers through $y$, divided by $u$, converges to $T$ by the ordinary prime moment argument. For fixed moments all moduli on a fixed positive log band are $t^{o(1)}$, so direct counting has aggregate error $t^{-1+o(1)}$. Small primes and repeat powers can be treated by the same truncations as in §4. The remainder $d$ of $s_I$ after removing that product has $\log(t/d)/u$ tending in law to $T$. It supplies a slot with limiting probability $c_0(b-a)$, already equal to the limit of $J/t$ by (6). This is the small-overlap observation of XI. On a collapse this forces both $\sum f_d/J$ and $\sum l_d/J$ to vanish, by (8) and the at most $f$ different labels in $U$. Nevertheless Theorem B still applies at exactly these scales.

One can locate **a moving scale of intermediate overlap** without assuming any regular variation of deficit quantiles. Suppose a collapse has $D_I=o_{\Pr}(L)$, and fix $0<\theta<1$. Start at $u_0=\ell^{3/2}$ and end at some $u_1=o(L)$ with $u_1/u_0\to\infty$ and $D_I=o_{\Pr}(u_1)$, obtained by diagonal selection. Then for a suitable $u\in[u_0,u_1]$,
$$
              |U|/J=\theta+o(1),\qquad
              \sum l_d/J=1-\theta+o(1).                         \tag{9}
$$
For the second equality use that $|U|-(J-\sum l_d)$ counts the different parent labels in $U$, hence is $\le f$. For the first, the set of directions changes only at finitely many endpoints. A moving size boundary changes at most one integer at each endpoint, costing $O(e^{b u_1}+1)=o(t)$ slots. At $y=p$ all lost directions have $p\mid d$ and the sum of their weights $h_d$ is $O(t(1+u)/p)$ by summing $2t/d$ over all multiples in the current size window. These estimates give $o(t)$ maximal jump including coincident endpoints, and (6) gives a positive limiting denominator uniformly by the sequence formulation. This proves (9). Theorem A forces $\liminf u/\ell^2>0$ at such a crossing. It could be arbitrarily larger. No conclusion that $\sum f_d$ is linear follows from (9).

## 8. A concentration obstruction expressed without profile choices

A further consequence of the short-grid result uses the **true** budget $Y=t/f\to\infty$. For any $C_t\to\infty$ and any fixed $K>0$, discard all slots on rows with $s_i\le t h_d^K$ and then peel in either order as often as necessary:

* delete a row with at most $Y/C_t$ remaining directions,
* delete a grid with at most $(1-\eta_t)h_d$ remaining rows.

One can choose $\eta_t\to0$ so the remaining slots number $(1-o(1))J$. Indeed the initial discard is $o(t)$, and subsequent row deletions cost at most $fY/C_t=t/C_t$ since every remaining row is a singleton. Before a grid is discarded its lost slots cost at least $\eta_t h_d$. These losses come only from the initial discard and the row charges, since removing another grid removes no slot in this grid. Choose $\eta_t$ to go to zero more slowly than their combined normalized upper bound. The argument works also with $K$ increasing sufficiently slowly by a diagonal choice. The empirical limits on almost all retained grids persist, because only an $o(1)$ proportion of their positions was lost. In particular, by deleting a vanishing weight of atypical grids at the outset, one may impose any fixed finite list of those empirical tests on **all** surviving grids with errors tending to zero. Deleting indices changes the number of distinct values or the number of singleton slots by at most twice the number deleted, using the original cutoff. For bounded continuous tests of log multiplicities, old multiplicities can be kept, or use the bound on the fraction whose multiplicities fall by a factor two, at most twice the removed fraction.

This has a useful interpretation. A collapse would contain a system of almost complete actual arithmetic progressions with almost every low profile statistic of §4, yet every retained row must belong to at least $Y/C_t$ progressions. A pair of different positions is on at most one of these progressions by the lcm inequality. Choosing $C_t=Y^{o(1)}\to\infty$ gives an exponent tending to one at **every** collapse speed. This degree is for rough directions. It does not change the cutoff in XIV's profile test.

The genuine remaining obstruction is to compare grids before the loss (8). At the short scales an argument that forces regularity or even independent finite-dimensional limits **within** each grid is consistent with almost complete concentration across them. At the large scales of negligible overlap we have the inherited exclusion and the smaller support (3). The linear part of Theorem A remains out of reach there. A positive lower bound for $\sum f_d/J$ at even one such negligible-overlap scale on every putative normalized collapse would suffice to contradict (8). Proving that lower bound remains open.


## 9. Uniformity over a whole family of descendants

There is a stronger quantifier in Theorem A. **Inside almost every grid one may choose the next divisor after seeing the entire table.** This requires more than the two-offset calculation in §4.

Fix $0<\epsilon<1$, still $u=o(\ell^2)$. For each $d$ and each integer $1\le r\le h_d^{1-\epsilon}$ consider the complete subgrid indexed by $dr$. Its starting integer and size are exactly
$$
 m_{dr}=\lfloor m_d/r\rfloor,\qquad
 h_{dr}=\lfloor(m_d+h_d)/r\rfloor-\lfloor m_d/r\rfloor .
$$
Use $l_{dr}$ for the number of different **original parent** labels on this subgrid and $f_{dr}=f(m_{dr},h_{dr})$ using the new cutoff. In probability over $d$,
$$
 \boxed{\quad
 \max_{1\le r\le h_d^{1-\epsilon}}
 \left(\left|\frac{f_{dr}}{h_{dr}}-(1-c_0)\right|+
              1-\frac{l_{dr}}{h_{dr}}\right)\longrightarrow0 .
 \quad}                                                            \tag{10}
$$
The same simultaneous assertion holds for (2) against each bounded continuous test, the square-root overshoot, and the proportion failing $s_i>t h_{dr}^K$. In fact in this last assertion one may use $t h_d^K$, by raising the fixed exponent. This also controls every path of integer quotient operations as long as its product of divisors is within the budget. All estimates use complete subgrids before an erasure of positions.

**Polynomial moments with arbitrarily strong concentration.** For an auxiliary length $m\to\infty$ and uniform starting residues at the primes $m^\beta<p<m^A$, fix $0<\beta<1$ and $A>1$. For finitely many disjoint subintervals in this log range let $N(j)$ be the vector of hit counts at $j$, $1\le j\le m$. Take any fixed polynomial $P$ of degree $k$ and put
$$
       F=m^{-1}\sum_{j\le m} P(N(j)).
$$
For every fixed integer $s\ge1$,
$$
       \mathbb E|F-\mathbb E F|^{2s}
                  \ll_{P,s,\beta,A} m^{-\beta s+o(1)} .             \tag{11}
$$
We give details because summing an $o(1)$ error over the possible divisors here would be invalid.

Clip each count coordinate at $\lceil\log m\rceil$ before applying $P$. On one row the total count is a sum of independent indicators with bounded mean, hence its tail at $l$ is at most $C^l/l!$ by factorial moments. Even after multiplication by any fixed power of the count, the tail beyond $\log m$ is smaller than every power of $1/m$. Jensen's inequality over the rows gives the same negligible error for every fixed moment of the difference between $F$ and its clipped version.

Expose prime residues one at a time and form the conditional expectation martingale for the clipped average. Changing one residue at $p\le m$ changes the average by $O_P((1+\log m)^k/p)$ since at most $2(m/p+1)$ positions are touched. For $p>m$ the bound is $O_P((1+\log m)^k/m)$. In the latter case the conditional expectation as a function of the new residue is constant outside the at most $m$ choices that hit the interval. Its conditional variance is thus at most $O_P((1+\log m)^{2k}/(mp))$. Consequently the maximum absolute increment is bounded by $B=O_P((1+\log m)^k m^{-\beta})$ and the sum of deterministic bounds on conditional variances is
$$
 V\ll_P(1+\log m)^{2k}
       \left(\sum_{p>m^\beta}p^{-2}+
                       m^{-1}\sum_{m<p<m^A}1/p\right)
       \ll_{P,A}(1+\log m)^{2k}m^{-\beta}.
$$
Here $O_P$ means dependence on the polynomial. For either sign and $|\lambda|B\le1$, expanding the exponential of a centered increment bounds its conditional expectation by $\exp(2\lambda^2 V_p)$ with $V_p$ the respective variance bound. Iteration and Markov give a two-sided tail at $z>0$ at most $2\exp(-c\min(z^2/V,z/B))$. Integration gives the moment bound $O_s(V^s+B^{2s})$ and proves (11). The term $m/p$ for the very large primes is essential.

**Return to the common start.** Partition the good directions by $h=\lfloor H_d\rfloor$ as above and take $r\le 2h^{1-\epsilon}$, $m=\lfloor h/r\rfloor$. Uniform $m_d$ modulo $rQ$ makes $\lfloor m_d/r\rfloor$ uniform modulo $Q$, whether or not $(r,Q)=1$. For the moment (11) expand the **unclipped polynomial** with its deterministic model centering. Each monomial uses at most $2sk$ primes of size $m^A$ or less. Take $Q$ equal to their product without repetitions, dropping inconsistent terms. Each surviving test is a union of $r$ residues modulo $rQ$ and is covered by (4). The clipping device is used only to estimate the model moment. It is never transferred as a polynomial.

All lengths, divisors, powers of the counts, offsets, prime tuples, residues and coefficients together cost $\exp(O_{P,s,\beta,A}(u))$ by brute summation. This is still absorbed by (4). Thus the total over good directions in the harmonic law of the **sum over $r$** of these nonnegative centered moments is
$$
 \ll \sup_{h\ge y^a-1}
      2h^{1-\epsilon}\,(h^\epsilon/3)^{-\beta s+o(1)}
             +O(\exp(-.003\ell^2+O_{P,s,\beta,A}(u)))=o(1)
$$
by taking $\epsilon\beta s>2$. Markov proves simultaneous convergence of empirical factorial moments to their Poisson limits. One does not sum the loss of bad directions over $r$.

For completeness, simultaneous convergence in probability for each fixed moment implies the asserted empirical law even for an arbitrary selected $r$. Otherwise choose an offending subsequence, then directions and offending $r$ on which successively more moments converge by diagonal selection. Tightness, uniform integrability from higher moments and uniqueness of the Poisson moment law contradict the supposed failure. Using a finite mesh for integrals of log coordinates costs arbitrarily little by the first moment. The same argument handles the extra $O(1)$ indices since $|m-h_{dr}|\le2$, by using bounded tests for empirical weak convergence and sandwiching prime bands.

For small primes through $m^\beta$ the ordinary first-power log divided by $\log m$ has average $O(\beta)+o(1)$ on **every** interval of this length, by counting multiples. The extra log from powers $\le m$ has bounded average before normalization. The first powers of exponent at least two crossing $m$ for primes $\le m$ affect at most $\pi(m)=o(m)$ positions. This suffices for the full child law and the square-root test. For the assertion about very large parent labels only first powers are needed, as a lower bound, including primes above $m$. Apply §5 on the selected grids. This proves (10) and the other simultaneous assertions.

The uniform statement detects concentration even at the intersection of two progressions. Suppose $d$ is good for (10) and an arbitrary further divisor $b'$ imposes membership in its own progression. On the $d$-grid this restriction is exactly the complete grid with multiplier $r=b'/(b',d)$. Thus if this multiplier is at most $h_d^{1-\epsilon}$, the intersection has the law (10) at the intersection's scale. No independence of either divisor is required. The restriction also identifies why this does not settle the problem. Distinct directions in the original rough window have $b'/(b',d)>y>h_d$. Their intersections have at most one row and lie beyond the range of (10).


## 10. A longer range of simultaneous tests

The fixed-power restriction on $r$ in (10) can be lifted almost to the end of the grid. Let $M_0=M_0(t)\le y^{a/2}$ be any positive lower length such that
$$
                       \log M_0/\log u\longrightarrow\infty .
$$
On a set of directions of weight tending to one the same label-density limit $1-c_0$ holds uniformly for **every contiguous block of length $m\ge M_0$ inside every descendant** (including the original child). For a block the label cutoff is its own length $m$ and the starting integer is the start of the block, with the quotient taken first. The limits for the log multiplicities and the square-root test hold in this sense as well. The original parent labels on each block are pairwise distinct on a fraction $1-o(1)$ of the block. On complete descendants one still has $s_i>t h_{dr}^K$ on a fraction $1-o(1)$ for each fixed $K$. Here we no longer replace $h_{dr}^K$ by $h_d^K$.

The needed strengthening of (11) follows by keeping the order of the moment. Put $h=\lfloor H_d\rfloor$. For each length $M_0\le m\le h+2$ use
$$
                  s=\left\lceil 12\log(h+2)/(\beta\log m)\right\rceil .
$$
Clip now at $C\log(h+2)$, where $C$ is a sufficiently large constant depending on $k,\beta,A$ and the polynomial. The $2s$-moment error from clipping is $O((h+2)^{-20})$, also after centering and the factor $2^{2s}$ in the power triangle inequality. To verify this, sum the tail bound $C_1^l/l!$ times $(C_2(1+l)^k)^{2s}$ from the clipping level. Since $s=O_\beta(\log h/\log M_0+1)$, $2ks$ is less than a quarter of the clipping level eventually. The negative term $-l\log l$ absorbs the polynomial factor and all exponential constants with room to spare.

The integral of the two exponential tails in §9 now costs at most
$$
 (C_3 s V)^s+(C_3 s B)^{2s}
$$
with the clipping level replaced as above in $V,B$. Because $\log s+\log\log h=O_\beta(\log u)=o(\log M_0)$, this is $m^{-\beta s+o(s)}\le h^{-11}$ eventually. The centering is by the unclipped expectation, uniformly bounded by the ordinary factorial moments. All constants other than the displayed dependence on $s$ are independent of the moment order.

We can overcount the possible triples of divisor, block offset and length by $(h+2)^3$, requiring only that all three parameters are between zero and $h+1$, with divisor and length positive and the length at least $M_0$. This includes every actual choice and removes the dependence of validity on $m_d\bmod r$. For offset $b'$ the model start $\lfloor m_d/r\rfloor+b'$ still has uniform residues when $m_d$ is uniform modulo $rQ$. Monomials now cost at most $(C_4 m^{1+A})^{2ks+O(1)}$ in total absolute expansion weight including choices of indices and primes, and the tested moduli are at most $(h+2)m^{2Aks}$ for positive degree $k$. Both bounds are $\exp(O_{P,A,\beta}(u))$ because $s\log m=O_\beta(\log h)$. Constants require no transfer. Thus (4) still absorbs all errors. Summation of the model bounds over the triples gives $o(1)$, with the rest of the proof as in §9.

Finally, any two equal parent labels in one block give equal block labels. A block label exceeding $m$ is a singleton in the block. More strongly, a factor product through $m^A$ exceeding $m$ ensures uniqueness there by divisibility of differences **in quotient coordinates**, since both parent labels would give that same product after division by $dr$. Send $A$ to infinity after the length limit. For a complete descendant $m=h_{dr}$ use $t/(dr)=m+O(1)$ to get the claimed absolute parent threshold. Arbitrarily many nested choices do not invoke any union bound over paths, because their integer quotient and final translated block are already on the list.

The factor $o(\ell^2)$ concerns the initial $u$, not the number of descendants of one child. Extending (10) within many very short grids does not transfer (1) to the large ambient scales where (8) has small duplicate loss.


## 11. An adversarial check on the whole system

Here is a way to test what the structural conclusions actually distinguish. For each prescribed $u\to\infty$, $u=o(\ell^2)$, there exist genuine starts obeying (R), (1), (2) and (10) with the simultaneous block extension for a prescribed $M_0$ of §10, for which
$$
  f/t\longrightarrow 1-c_0,\qquad
  |U|/t\longrightarrow0 .
$$
Moreover one can retain $(1-o(1))J$ slots in a system with each surviving grid almost complete and every surviving row on at least $\exp(c\ell)$ different directions for an absolute $c>0$. Thus even the simultaneous within-grid laws and a large degree in an almost complete system do not force low *overall* label density. The degree here is external to the budget. There is no collapse in this example.

To prove existence take independent uniform residues modulo the first prime powers exceeding $t^2$ for primes below $t$ and choose a common nonnegative CRT representative. The higher digits do not affect the first-power arguments. For the parent $f/t$ the argument of §§4–5 with ordinary uniform residues and no transfer applies directly. Truncation above $t$ affects $o(t)$ rows by the power bound. Condition (R) can hold even uniformly in the larger box $1\le B\le t,\ |A|\le t^2$. Indeed apply the distinct-prime estimate at the beginning of §6 directly to these random residues, for each fixed $\xi$ and positive tolerance, then choose a diagonal sequence.

Put $z=\exp(\sqrt{uL})$ and $D=\sum_{y<p\le z}1/p\sim\ell/2$. By (6) the number of these primes dividing the direction $d$ has mean $(1+o(1))D$ and variance $o(D^2)$ in harmonic weight. The directions using more than $2D$ of them have negligible weight, as do those using fewer than $.9D$. On each remaining direction, for any original index $i$, the event $d\mid n+i$ uses only primes dividing $d$. In this argument one may omit nonsquarefree directions at total harmonic cost $o(1)$. Indeed the mass of multiples of $p^2$ for $y<p\le t^{1/5}$ sums to $o(1)$ by (6), and for larger $p$ bound it by $\sum_{p>t^{1/5}}(1+L)/p^2=o(1)$. Thus the hit event has probability $1/d$ and the unused primes of the band remain independent with mean hit count at least $D-2D/y$. By Chebyshev, the expected number of slots not reaching $1.8D$ active primes in total is $o(t)$.

On ordinary rows the expected number reaching $1.8D$ is at most $t\exp(-I(1.8)D)$, with $I(z')=z'\log z'-z'+1$, by exponential Markov for the independent indicators. By Markov again, a deterministic sequence can have all but $o(t)$ slots supported on at most $t\exp(-I(1.8)D/2)$ rows, while meeting the preceding parent and rational conditions. Every uncovered slot adds at most one row to the union, giving $|U|=o(t)$. Apply §8's pruning argument to this support, replacing the row budget there by its actual size and the row threshold by $\exp(I(1.8)D/4)$. It costs $o(t)$ more. The large parent labels and simultaneous limits follow from (R). The calculation uses no equality between the chosen external degree and $t/f$.

This control clarifies the scope of the new comparison. For a **normalized** collapse, the short-grid laws must coexist with the almost disjoint large-scale partition of §7 at the same $n$. The random example has no such normalization, since its ordinary normalized log has the nondegenerate law $T$. The outstanding step is a comparison across that change of scales. Merely enforcing more regularity on isolated short grids cannot supply it by the arguments here.

