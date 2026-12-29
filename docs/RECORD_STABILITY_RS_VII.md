# Frozen labels and genuine quotient progressions at a density record

Research note for Erdős #461 · Rising Sea VII · 30 December 2026

**Status.** Proposed elementary arguments for review. The uniform linear lower bound remains open in this note.

For integers $n\ge0$, $t\ge3$, let $s_i$ be the part of $n+i$ supported on primes strictly below $t$, with multiplicity. Set $f(n,t)=\#\{s_i:1\le i\le t\}$, $m(t)=\min_{n\ge0} f(n,t)$ and
$$
 \delta=\min_{1\le h\le t}m(h)/h,\qquad E=f(n,t)-\delta t .
$$
Use $m(1)=1$. At a running density record attained by this start, $E=0$. Any sequence with $f/t\to0$ would imply such records with $\delta\to0$. Set $Y=1/\delta$. In particular $Y=t/f$ at a record.

Here is a consequence of optimality for a putative large gap in the divisors of the translated integers. Its hypothesis is an extra condition to test. No argument below shows that every collapsing sequence has that condition at its records.

## 1. A finite estimate with no gap hypothesis

Take $1<W<t$, $2\le z<t$, $1<B<W$. Write
$$
 \mathcal R=\{1\le i\le t:\exists b\mid n+i,\quad t/W\le b\le t\},\qquad r=|\mathcal R|.
$$
For integers $1\le d<t$, take **any** arithmetic progression $I$ of $h\ge1$ positions in $[1,t]$, with difference $dk$, on which $d\mid n+i$. Here $k\ge1$. Put
$$
 b_i(d,h)=\prod_{\substack{z<q<h,\ q\ {\rm prime}\\q\nmid k}}q^{v_q((n+i)/d)},\qquad
 C(I)=\{i\in I\setminus\mathcal R:b_i(d,h)>t/d\}.
$$
In particular $C(I)$ consists of positions with $s_i>t$. Each such position has a label occurring just once since a repeated label divides a nonzero difference smaller than $t$.

Let $\mathcal U$ be the primes below $h$ which are at most $z$ or divide $k$. For $0<\lambda<1$ define
$$
 \xi(\mathcal U,B)=B^{-\lambda}
 \prod_{q\in\mathcal U}\frac{1-q^{-1}}{1-q^{-1+\lambda}} .
$$
Then
$$
 \boxed{\quad |C(I)|+|I\cap\mathcal R|
 \ \ge\ m(h)-\frac{tB}{dW}-h\,\xi(\mathcal U,B).\quad} \tag{1}
$$

**Proof.** The values $(n+i)/d$ in the progression are $v+kj$ for $j=1,\ldots,h$. For each prime in the product defining $b_i$, prescribe a new start congruent to $v k^{-1}$ modulo a power exceeding all these positive values. This preserves their valuations on a consecutive interval of length $h$. At the missing primes $\mathcal U$ choose independent uniform residues to powers $q^{a_q}>B$. A truncated valuation $V_q$ at any fixed row has tail probability $q^{-a}$ for $1\le a\le a_q$. Thus the expectation of $q^{\lambda V_q}$ is bounded by the corresponding infinite geometric expectation in $\xi$. The event that the new product of missing prime powers exceeds $B$ is unchanged by truncation. Some simultaneous CRT completion therefore has at most $h\xi$ rows above $B$. No independence across rows is needed.

Off $\mathcal R$ the integer $d b_i$ divides $n+i$, so either $b_i>t/d$ or $b_i<t/(dW)$. In the latter case all completed labels outside the tail are positive integers below $tB/(dW)$. Their **distinct count**, however often each is used, is at most $tB/(dW)$. Charge every remaining row at most once. The completed table has at least $m(h)$ labels. This proves (1). The use of a separate completion for each progression is legitimate for this lower bound. The sets $C(I)$ are all defined from the same original integers.

## 2. A common set and a two-sided estimate

Choose integers $K\ge1$, $H$ with $z<H\le t$, and set
$$
 \mathcal C=\left\{i\notin\mathcal R:
 \prod_{\substack{z<q<H,\ q\ {\rm prime}\\ q\nmid k_0}}
 q^{v_q(n+i)}>t\right\}
$$
where for the moment $k_0=1$. For any progression of step $k\le K$ and length $h\le H$, (1) with $d=1$ gives
$$
 |I\cap\mathcal C|\ge\delta h-|I\cap\mathcal R|-tB/W-h\xi
$$
where $\xi$ may be any common upper bound. The same statement holds for arbitrary fixed $k_0$ if the primes dividing $k_0$ are included in the missing set in (1) and omitted from its product. This follows from exactly the same proof.

Partition each of the $k$ residue classes into consecutive pieces in progression order of size at most $H$, cutting at both ends of $I$ so that $I$ itself is a piece. The number of pieces is at most $N=\lceil t/H\rceil+k+2$. For an arbitrary longer subprogression also subdivide $I$ at length $H$. Since $|\mathcal C|\le f$, summing the lower bounds on the complement gives
$$
 \boxed{\displaystyle
 \big||I\cap\mathcal C|-\delta|I|\big|
 \le E+r+ N tB/W+t\xi .} \tag{2}
$$
In fact for **any union of pieces** the same bound holds, with $N$ the total number in the partition. This controls total variation on the partition. There is only a single charge for the exceptional divisor support, independent of how many pieces it meets. The same argument bounds aggregate excesses $m(h)-\delta h$ over all pieces by the right side.

For a genuine anchor $d>1$ one still has (1) on each of its progressions. A partition inside that anchor need not use up the parent budget, so (2) is asserted only for $d=1$.


## 3. Testing the extreme divisor gap

Consider the specific scales
$$
 R=\log Y\longrightarrow\infty,\qquad V=e^{.01R^2},\qquad W=e^V,
 \qquad r\le t e^{-.03R^2}. \tag{3}
$$
Assume an attained density record. These are the numerical gap conditions of the VI transformation imposed **at a record**. The VI output itself need not be a record. We necessarily have $W<t$, since otherwise the divisor 1 covers every row. Fix
$$
 K=\lfloor W^{1/8}\rfloor,\quad H=\lceil t/K\rceil,\quad
 z=\exp(V/R^3),\quad B=W^{1/4},\qquad \lambda=1/\log z.
$$
For all $k\le K$, the tail in (1) is $\ll e^{-R^3/5}$ for large $R$. Indeed for $q\le z$ the logarithm of the product defining $\xi$ is $O(1)$ by $\sum_{q\le z}(\log q)/q\ll\log z$, the mean value theorem, and $q^\lambda\le e$. For larger primes dividing $k$ it is $O((\log K)z^{-1+\lambda})=o(1)$. The same estimates allow any fixed number of added factors $k_0\le K$.

For $d=1$ let $k_0=1$ and use $\mathcal C$ from §2. Equation (2) shows, simultaneously for every subprogression of step at most $K$,
$$
 \big||I\cap\mathcal C|-|I|/Y\big|\le (1+o(1))t e^{-.03R^2}.
 \tag{4}
$$
We can sharpen the discrepancy by retaining the exceptional set rather than absorbing it into the error. Define
$$
 \mathcal A=\mathcal C\cup\mathcal R .
$$
Now $|\mathcal A|\le f+r$. For a specific partition piece the lower bound is $|I\cap\mathcal A|\ge |I|/Y-tB/W-|I|\xi$. Thus even at scales where the global error $r$ in (4) is too large, each such piece needs witnesses in the actual table. Formula (4) is in absolute units. For example it gives relative equidistribution on progressions of length at least $te^{-.02R^2}$. Claiming relative equidistribution at all shorter lengths would be unjustified.

### A simultaneous lower bound inside every marked middle-prime class

For each $t^{.56}<p\le t^{.60}$ let $h_p$ be the number of its true marks. Define
$$
 \mathcal A_p=\{i:p\mid n+i\}\cap
 \left(\mathcal R\ \cup\
 \left\{i:\prod_{z<q<h_p} q^{v_q(n+i)}>t/p\right\}\right)
$$
with prime $q$. Then $\mathcal A_p\subseteq\mathcal A$ for all sufficiently large $t$. In fact $p\ge H$ would already put all marks in $\mathcal R$. Otherwise the product times $p$ divides the product defining $\mathcal C$ and exceeds $t$. For **every** subprogression $I$ of these marks with step $pk$, $k\le K$ and $|I|\ge h_p/K$, one has
$$
 \boxed{\quad |I\cap\mathcal A_p|\ge
 |I|\left(Y^{-1}-O(W^{-5/8}+e^{-R^3/5})\right).\quad} \tag{5}
$$
Take $d=p$ in (1), use $h=|I|\le h_p<p$ and $t/(ph)\le 2K$. This argument also handles any other true anchor $d<t$ with $t/(dh)\le 2K$, using the product of the actual quotient and threshold $t/d$. In (5) a single row may pay for many different primes. In particular $r=o(f)$ does not authorize deleting the $\mathcal R$ alternative separately for all $p$.

### A consequence for multiplicities

Let $\mathcal P$ denote the whole middle band, and let $D$ be a cap. Suppose $\sum_{i\in\mathcal R} \#\{p\in\mathcal P:p\mid n+i\}=o(f)$. Then summing (5) over the full progressions gives at least $(\log(.60/.56)-o(1))f$ incidences on $\mathcal C$ with the displayed cofactor property. Otherwise a substantial share can fall on $\mathcal R$. In that case any cap $D\le e^{.02R^2}$ captures at most $Dr=o(f)$ incidences on $\mathcal R$. More precisely either there are at least $(\tfrac12\log(.60/.56)-o(1))f$ cofactor witnesses outside $\mathcal R$, or at least this many incidences on $\mathcal R$ at multiplicity above $e^{.02R^2}$. The sum uses $\sum h_p=(\log(.60/.56)+o(1))t$ by Mertens and rounding. Neither branch is dismissed.

## 4. An entire family of near-minimizers with the middle primes fixed

For **every** reassignment of all primes up to $z$, keeping all primes in $(z,H)$ fixed and either leaving the upper primes unchanged or placing all their marks on a set $U$, write $f'$ for the resulting count. Then
$$
 |\mathcal C|\le f'\le |\mathcal C|+r+|U|+tB/W+O(te^{-R^3/5}). \tag{6}
$$
Take $U=\varnothing$ in the unchanged case. Every row of $\mathcal C$ retains a product exceeding $t$ and is a singleton. Outside $\mathcal C\cup\mathcal R$ the retained product is below $t/W$. No original prime in $[H,t)$ can occur there. Off $U$, a new small part at most $B$ thus allows at most $tB/W$ distinct values.

To see that the tail is small **uniformly** for arbitrary small-prime residues, a product above $B$ has a divisor in $(B,Bz]$ made of these primes. Counting multiples and using a geometric series gives a proportion at most
$$
 B^{-\lambda}\prod_{q\le z}(1-q^{-1+\lambda})^{-1}+Bz/t
 \ll e^{-R^3/4}\log z+Bz/t\ll e^{-R^3/5}.
$$
The first product is over primes, and the estimate follows from the calculation in §3 and Mertens. This proves (6). Consequently all choices of the small primes, keeping the upper primes unchanged, simultaneously have $f'=m(t)+O(te^{-.03R^2})$. Even the number $g$ of different products using only primes in $(z,H)$ satisfies
$$
 0\le m(t)-g\le (1+o(1))te^{-.03R^2}
$$
by (4) and $g\ge|\mathcal C|$. These claims use the assumed gap at a record. They say nothing about the existence of such a record.

This gives a constraint on a strategy via inverse results. A predictor using only the primes through this particular $z$ would have to withstand **arbitrary** replacements of its input while the middle table and almost all the cost stay fixed. Here $z$ may be extremely small relative to a fixed power of $t$. There is no conflict with a theorem using primes up to $t^\epsilon$ for every fixed $\epsilon>0$.


### Stability of the gap under the same small-prime changes

If the upper primes are unchanged, then for every such reassignment the new divisor support in $[t/\sqrt W,t]$ is contained in $\mathcal R$ apart from $O(te^{-R^3/5})$ rows. Indeed off the small-part tail remove all prime factors at most $z$ from a new witnessing divisor. The remainder is at least $t/(\sqrt W B)\ge t/W$ and divides the old row. Here, if $t$ is prime, its residue must be fixed as well, which one can do by CRT. Without doing so, allow one extra row for a possible divisor equal to the prime $t$. The width shrinks, and the parameters refer to the original record.

## 5. A test that does not require guessing the optimal start

Suppose a family of $N$ disjoint arithmetic progressions $I_j$ partitions the positions. Their steps may differ. For each omit all primes up to $z$ and those dividing its step. Use (1) with $d=1$. All counted core positions have $s_i>t$, so
$$
 \boxed{\quad \sum_{j=1}^N m(|I_j|)-f(n,t)
 \le r+NtB/W+\sum_j |I_j|\xi_j.\quad} \tag{7}
$$
The right side pays for the union of actual exceptions only once. For a partition into near-equal consecutive pieces this is a lower bound on $r$ whenever the shorter lengths have a sufficient density advantage. It is useful even for an arbitrary start. At the extreme gap (3), for $N\le K$ consecutive pieces and a record, the weighted mean excess of their minimum densities over $\delta$ is at most $(1+o(1))e^{-.03R^2}$. Thus a substantial drop from one length to another rules out this particular gap at the larger length.

No bound here forces a large enough density change between these lengths. A very slowly decreasing record density is allowed by (7). It remains to rule out a sequence obeying these local demands together with a small global label budget. In particular, (3) is not implied by the definition of a density record.


For ordinary consecutive pieces there is a simpler sharpening of (7). With no missing primes each original label contributes at most one distinct projected label per piece it meets. Writing $m_s$ for its original multiplicity gives
$$
 \sum_j m(|I_j|)-f\le\sum_s(\min(N,m_s)-1)
 \le (N-1)\lfloor t/W\rfloor + r .
$$
Indeed labels above $t$ are singletons, while those in $[t/W,t]$ can charge their rows to $\mathcal R$. The earlier completion argument is what permits nonconsecutive pieces and discarding a prescribed range of small primes simultaneously.
