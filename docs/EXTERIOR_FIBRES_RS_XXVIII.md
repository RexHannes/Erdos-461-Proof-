# Erdős #461 · Rising Sea XXVIII
## Removing the heavy-direction exception by redistributing a band of genuine labels

Research manuscript for independent checking. The uniform linear lower bound is unresolved. We give a reduction on the existence of a collapse. The main distinction is between **an arbitrary fixed start** and **an alternative start with exactly the same exterior**. The source law continues to extend a full name by just one prime.

### 1. Problem and outcome

For integers $n\ge0$ and $T\ge3$ write
$$
 s_i=\prod_{p<T}p^{v_p(n+i)},\quad 1\le i\le T,\qquad
 f=\#\{s_i\},\quad Y=T/f,\quad L=\log T,\quad \ell=\log L .
$$
A collapse is a sequence $Y\to\infty$, at any rate. Write $H_s=T/s$, $D_s=\log H_s$, and $m_s=\#\{i:s_i=s\}$. A singleton is a physical row whose full label occurs once. Equal full labels have spacing divisible by twice their value since the quotients are odd.

In the experiment of [XXVII §12](https://github.com/RexHannes/Erdos-461-Proof-/blob/a67c78b61cf54e738db5714305ee0113acd78b02/docs/AGGREGATE_CAPACITY_RS_XXVII.md), a repeated name $s$ issues all prime requests
$$
               H_s/m<p\le 2H_s/m,\qquad p\nmid s.
$$
Each requests the **entire** progression $J_{sp}=\{j:sp\mid n+j\}$ at weight $m_s/P_s(m)$ where $P_s(m)$ counts the choices. Pay once per request, regardless of the number of terms. Call $G_m(d)$ the sum of weights at the shared direction $d=sp$. A source for which there are no choices is lost in full.

XXVII left open the possibility that a substantial population could evade all tests of alternative directions simply by having very large $G_m(d)$. Estimating its second moment is one proposed way to remove this exception. We bypass that estimate in a reduction of the original problem. We first obtain an upper bound on the total removable mass inside individual groups of sources, independently of how many other groups charge the same direction.

Let
$$
 z=\exp(\ell^{.035}),\qquad Z=\exp(\ell^{.8}),\qquad
 \mathcal P=\{q\text{ prime}: z<q\le Z\},\qquad
 \mu=\sum_{q\in\mathcal P}1/q=.765\log\ell+o(1).
$$
Fix all valuations at primes below $T$ outside $\mathcal P$ from a real reference start. Define $a_i$ by removing the $\mathcal P$-part from its label. These **exterior names** and the sets $F_a=\{i:a_i=a\}$ do not change. Put $M_a=|F_a|$,
$$
       \mathcal A=\{a:M_a>0,\ D_a\ge\ell\},\qquad
       N=\sum_{a\in\mathcal A}M_a,\qquad
       M=\lfloor\ell^{.006}\rfloor,\qquad K=\lfloor\ell^{.02}\rfloor .
$$
All input errors are measured in units of $T$, including if $N$ is small.

**Theorem A (fixed exterior).** Reassign the first residues in $\mathcal P$ independently and uniformly, and complete to one actual integer start with that exterior. With probability tending to one the following hold for the resulting table.

* At least $N-o(T)$ physical rows belong to retained genuine repeated labels $s=ab$, $a\in\mathcal A$, with $b$ squarefree and supported in $\mathcal P$. Each retained label keeps a $1-o(1)$ fraction of its prime choices **simultaneously** for every integer $3\le m\le M$. At each $m$ the retained mass is at least $N-o(T)$, in its original weights on this table.
* For every retained request and **every** term $j\in J_{abp}$, there are more than $K$ distinct retained names $a b'$ using this very same $p$ and $m$ at $j$, counting the name itself. All have the same exterior $a$, and each alternative requests its whole line with the same continuation property. Each such term is a singleton. Two such different directions intersect only at that term.
* Each alternative $b'\ne b$ brings a prime of $\mathcal P$ missing from $abp$. The available sets of such extra primes are disjoint between different terms of this particular line. All terms used in this experiment lie in a single set of at most $T\ell^{-.11}$ rows.

No assumption on $G_m(d)$, no rate assumption on $Y$ and no earlier sampling theorem are used in Theorem A. It holds for **every** prescribed exterior with the stated population $N$. The power lifts of the new first residues can be chosen afterwards.

**Theorem B (existence reduction).** If there is a collapse then there is one with all the conclusions of Theorem A for $N=(1-o(1))T$. In fact one can use the exterior of any collapsing sequence, at the same lengths. Every completion of this exterior is a collapse once $N=(1-o(1))T$. Almost every word in the new band has the service property. The inference from collapse to large $N$ uses the deficit input justified in the weighted transfer supplement, or [XII, Theorem A and §10](https://github.com/RexHannes/Erdos-461-Proof-/blob/99feb67809183209f6598eddcd29d4f0a405c68d/docs/TERMINAL_SAMPLING_RS_XII.md).

Consequently there is no need to rule out a separate regime where a counterexample exists but obtaining an almost fully served genuine single-prime core is impossible, even for arbitrarily slow divergence. We do not assert that $G_m$ itself has a small tail, or that the new $Y$ equals the old $Y$.

### 2. An estimate for complete exterior fibres

For $a\in\mathcal A$, form the uniform measure $\nu_a$ on the $M_a$ integers $(n+i)/a$ for $i\in F_a$, using the reference start. It is supported in an interval of length $H=H_a$ and avoids every prime less than $T$ outside $\mathcal P$. For positive integers $r$ supported in $\mathcal P$ write
$$
 E_a(r)=\sum_{h\bmod r,\ (h,r)=1}
               |\widehat\nu_a(h/r)|^2,\qquad
 \widehat\nu_a(t)=\sum_v \nu_a(v)e^{2\pi i t v}.
$$
We claim
$$
 \boxed{\quad \sum_{1<r\le H^{1/10}}^{\mathcal P} E_a(r)
              \ll \frac{H\log Z}{M_a D_a} .\quad}                 \tag{1}
$$
Summation marked $\mathcal P$ restricts every prime factor. The gain $1/D_a$ is important when there are extremely many exterior names.

Take $Q=\lfloor H^{1/10}\rfloor$. Let $c_d(v)$ denote the Ramanujan sum, and $\mu_{\rm ar}$ the Möbius function. On the support of $\nu_a$,
$$
 F(v)=\sum_{\substack{d\le Q\\(d,\prod_{q\in\mathcal P}q)=1}}
     \frac{\mu_{\rm ar}(d)c_d(v)}{\varphi(d)}
    =G=\sum_{\substack{d\le Q\\(d,\prod_{q\in\mathcal P}q)=1}}
        \frac{\mu_{\rm ar}(d)^2}{\varphi(d)}\gg D_a/\log Z .
$$
Indeed the sum of reciprocals up to $Q$ is at most $G$ times the reciprocal Euler product on $\mathcal P$, by separating the band part and grouping the remainder by its radical. The band product is $O(\log Z)$. Every $d$ is below $T$.

Multiply an arbitrary trigonometric polynomial on the reduced frequencies of (1) by $F$. All resulting frequencies modulo 1 are distinct, since the component denominators have disjoint prime supports and each fraction is reduced. Their denominators are at most $Q^2$, hence their spacing is at least $Q^{-4}$. The square sum over the whole interval is at most $O(H)G$ times the original squared coefficient norm. To see this directly, expand, bound each off-diagonal geometric sum by the inverse circular distance and sum outwards in either direction. The off-diagonal row sum is $O(Q^4\log(2Q))=o(H)$, and the squared coefficient norm of $F$ is $G$. On the fibre divide by $G^2$, then use duality with the vector assigning $1/M_a$ to each of its points. This proves (1).

In particular,
$$
 \frac1T\sum_{a\in\mathcal A}M_a
       \left(\sum_{1<r\le H_a^{1/10}}^{\mathcal P}E_a(r)\right)^{1/2}
 \ll\left(\log Z\sum_{a\le T e^{-\ell}}\frac1{a\log(T/a)}\right)^{1/2}
 \ll \sqrt{\ell\log Z}.                                          \tag{2}
$$
This is Cauchy followed by an integral comparison. We did not discard tiny fibres or replace their multiplicities by a uniform upper bound.

### 3. One common word redistributes the actual weights

For squarefree $b$ supported in $\mathcal P$, define
$$
 \lambda_b=\prod_{q\mid b}\frac1q
            \prod_{q\in\mathcal P,\ q\nmid b}(1-1/q).
$$
Let $M_{a,b}$ count the rows with full label exactly $ab$ at the fresh start $n'$. We prove a comparison in total variation, with an unnormalized absolute error
$$
 \boxed{\quad {\mathbb E}\sum_{a\in\mathcal A}\sum_b
       |M_{a,b}-M_a\lambda_b|=o(T).\quad}                           \tag{3}
$$
The exterior can be preserved by congruences modulo powers strictly above the maximum valuations seen in the original interval, one power for each exterior prime. The Chinese remainder theorem realizes any simultaneous choices at the band primes.

First ignore powers in the band. At $q\in\mathcal P$ a hit for an old quotient $v=(n+i)/a$ means
$v\equiv (n-n')a^{-1}\pmod q$. This is a uniform translation for each fixed $a$. There is only one word for the entire table. Let $P_a(d)$ be the fraction of $F_a$ hit by all factors of a squarefree band product $d$. Its expectation is $1/d$. Parseval on the uniform translation modulo $d$ gives
$$
 d^2{\mathbb E}|P_a(d)-1/d|^2=\sum_{1<r\mid d}E_a(r).
$$
Put $k=\lceil100\log\ell\rceil$. For $\omega(d)\le2k+1$ we have $d\le Z^{2k+1}\le H_a^{1/10}$ for large $T$. By bounding the root of the sum by the sum of roots, then summing first over multiples of $r$ and applying Cauchy,
$$
 \sum_{\omega(d)\le2k+1}2^{\omega(d)}{\mathbb E}|P_a(d)-1/d|
 \le \prod_{q\in\mathcal P}(1+2/q)
 \left(\prod_{q\in\mathcal P}(1+4/q^2)-1\right)^{1/2}
 \left(\sum_{1<r\le H_a^{1/10}}^{\mathcal P}E_a(r)\right)^{1/2}.
$$
Multiplying by $M_a$ and summing, (2) bounds the result by
$O(T e^{2\mu}\sqrt{\ell\log Z/z})=o(T)$.

For an exact pattern $b$ with at most $k$ factors, expand absence of the remaining primes through order $k$. Each $d$ occurs at most $2^{\omega(d)}$ times across patterns. In either law, the expected sum of the next Bonferroni terms over $b$ is at most $e^\mu\mu^{k+1}/(k+1)!$, by the exact joint hit probabilities. Larger patterns cost at most $\mu^k/k!$ in expected proportion. Both errors vanish. Finally, the number of rows hit by any band square is at most $T\sum_{q>z}q^{-2}+Z=o(T)$ for **any** lifts, proving (3) uniformly. This argument needs no independence between two different exterior fibres.

### 4. Deterministic upper weights and preparation

Trim to squarefree band names satisfying
$$
        \omega(b)\ge .95\mu,\qquad \log b\le V=(\log Z)\log\ell=o(\ell),
        \qquad M_{a,b}\le 2M_a\lambda_b .
$$
The first two trims cost $o(T)$ in probability by (3), the variance bound $\mu$ and mean log $O(\log Z)$ for the independent law. Overweight names cost at most twice the error in (3). Names occurring just once cost at most $T e^{-\ell+V}$ since each label is an integer at most this large. If desired, also trim $D_s<.9\log Y'$ for $Y'=T/f(n',T)$ on a collapse. By spacing that costs at most $(1+(Y')^{.9})T/Y'=o(T)$.

For $W\le D_a<2W$, $W=2^j\ell$ with $j\ge0$, drop exterior names having more than $e^{W/4}$ prime divisors with log in $[W/2,2W]$. This costs $o(T)$, by the $O(1)$ mean count at the original rows in each layer and the summable exponential tail in $W$ from Markov. The extensions now have
$$
       H_a e^{-V}/m < p \le 2H_a/m,\qquad p>Z,\qquad \log p\sim D_a .
$$
The prime number theorem, with the just bounded exclusions $p\mid a$, gives $P_{ab}(m)\asymp H_a/(bmD_a)$ uniformly. For every remaining edge its genuine weight satisfies
$$
 \frac{M_{a,b}}{P_{ab}(m)}
 \le\frac{2M_a\lambda_b}{P_{ab}(m)}
 \ll M_a e^{-\mu}\frac{mD_a}{H_a} .                              \tag{4}
$$
Indeed $b\lambda_b\le\exp(-\mu+\sum_{q\mid b}1/q)$ with the last sum $o(1)$. The first majorant retains the dependence on $b$ and is used below as well.

### 5. The joint deletion bill

Let $I(x)=x\log x-x+1$ and set
$$
       E=\{j:\omega_{\mathcal P}(n'+j)\ge1.6\mu\}.
$$
For a fixed row the fresh hits are independent. The exponential moment bound
$\mathbb E\exp(t\omega_{\mathcal P})\le\exp((e^t-1)\mu)$ gives $\mathbb E|E|\le Te^{-I(1.6)\mu}$. In particular $|E|\le T\ell^{-.11}$ with probability tending to one since $.765 I(1.6)>.116$.

In each group $(a,p,m)$ at each site $j\in E$, allow an arbitrary list of at most $K$ band names, chosen in hindsight. Sum the genuine weights of all listed incidences. **Off** $E$ sum all incidence weights without any list restriction. We bound the expectation of the maximum total, simultaneously over the scales, by $o(T)$. Incidences count terms, so bounding them also pays for any edge removed at one of its terms.

*On $E$.* For fixed $a,p$ the sites satisfying $ap\mid n'+j$ are entirely fixed by the exterior. Their number is at most $2H_a/p$ for the extension range in §4. Forget the additional condition $b\mid n'+j$ in the upper estimate. There are at most $K$ list entries at a site. Applying the last bound in (4), and using $\sum_p1/p\ll(1+V)/D_a$ over that range by dyadic subdivision, gives an expected charge at most
$$
       C M_a K m (1+V)e^{-\mu-I(1.6)\mu}
$$
per $a,m$. Since $e^{-\mu}(1+V)\ll \ell^{.035}\log\ell$, the sum over $a$ and $m$ is $o(T)$ by $.02+.012+.035<.765 I(1.6)$. The estimate counts one list **per group**. In particular it can charge more than one list at the same physical site and does not need a bound on $G_m$.

*Off $E$.* Enumerate every numerically eligible triple $a,b,p$ in advance, irrespective of actual survivors. At a fixed $ap$ site, the probability that $b$ divides $n'+j$ is $1/b$. Conditional on this event at least $.95\mu$ primes have already hit. The others have independent hits of total mean $\mu-o(1)$, since $\sum_{q\mid b}1/q\le V/(z\log z)$. The lower-tail exponential moment at $\log(.65)$ therefore bounds the conditional probability of being off $E$ by $\exp(-(I(.65)+o(1))\mu)$. There are at most $2bm$ possible sites. Multiply the resulting expectation by the **first** majorant in (4), sum over the $P_{ab}(m)$ primes, then over $b,a,m$. This gives
$$
           O\left(T M^2\exp(-(I(.65)+o(1))\mu)\right)=o(T)
$$
since $.765 I(.65)>.053$. This calculation never conditions on $M_{a,b}$ or on selection of a survivor. Those events could bias the site being tested.

### 6. The simultaneous core

Delete every edge with a term off $E$. Whenever a site in a group $(a,p,m)$ has between one and $K$ remaining incident band names, delete all those edges. Also delete a source across **all** scales if it has lost more than an $\varepsilon_T$ fraction of its original prime choices at any one scale. Iterate in any order to exhaustion. At the first site deletion in each group record its list. No later deletion adds a name.

By §5 the total of the direct charges over every scale is $o(T)$ in probability, uniformly in the deletion order. When a source is deleted its previous losses on the triggering scale were direct and exceed $\varepsilon_T M_{a,b}$. Thus its population is paid for once, with multiplier $1/\varepsilon_T$. Choosing deterministic $\varepsilon_T\downarrow0$ sufficiently slowly leaves $N-o(T)$ source rows in probability. No factor $M$ is needed here, since we discard source population once and measure the final retained weight separately at each scale.

At a retained term any other surviving $b'$ is within a factor two of $b$ by the common $p$ window. Distinct such squarefree band names cannot divide one another. A new prime $q\mid b'$, $q\nmid abp$, is greater than $z>m$. Hence $\operatorname{lcm}(abp,ab'p)>T$, so the directions meet only once and the full label at that row exceeds $T$. The prime $q$ cannot divide the quotient at another term of the first line since the quotient slots differ by less than $m$. This proves every assertion in Theorem A, including the disjointness assertion along a line. There is no bound here on reuse of a site by different groups.

### 7. From a bad interval to a whole family of bad intervals

For Theorem B the sole arithmetic input from outside §§1–6 is
$$
              f/T\to0\quad\Longrightarrow\quad
              \Pr(D_{s_i}<\ell)=o(1) .                              \tag{5}
$$
Here and below $i$ is a uniform original row. This follows from XII Theorem A (3) with $w_T=\ell$ and its §10. An alternative derivation, with the sampling and line exclusions spelled out, is in §§3–5 and 7 of the weighted transfer supplement. It is not necessary to assume that the sequence is normalized. Removing factors increases the deficit, so (5) gives $N=T-o(T)$.

Conversely suppose $N=T-o(T)$ for a sequence of exteriors. Under **any** completion, rows hit by a band prime power just exceeding $T$ cost at most $Z$. Up to that truncation the average log of the band part is
$$
 \ll\sum_{q\in\mathcal P}\sum_{j\ge1}(\log q)/q^j\ll\log Z=o(\ell),
$$
by the elementary $2/q^j$ interval bound for $q^j\le T$. Thus except on $o(T)$ rows, the full new label is at most $T e^{-\ell/2}$. Counting these integers and then all the exceptional rows proves collapse, uniformly in the word. This proves Theorem B.

For example if the **resulting** $Y'$ tends to infinity and $Y'\le\ell^{.017}$, the illustrative XXVII parameters $B=\min(\log Y',L^{1/3})$, $m=\lfloor e^{.003B}\rfloor$, $K_0=\lfloor e^{.007B}\rfloor$, $U=\min(e^{2B},L/(CB))$ satisfy $m\le M$, $K_0<K$, $U<\log z$. Our alternative directions then differ in their parts above $e^U$. To impose the radical excess too, trim the sources with $s/\operatorname{rad}s>B$ before deletion. The cost is $o(T)$ on repeated rows by the union bound on large prime squares and tightness of valuations at each fixed prime. Since $p\nmid s$, the fresh prime gives $\log\operatorname{rad}s_j>L+\log z-\log m-\log B$. This trim can use the final $Y'$ because the list estimates are simultaneous. Outside this comparison range our assertion uses its own parameters.

The same proof isolates the precise input needed on an **unchanged** word. Replace (3) by an estimate of the excess above $2M_a\lambda_b$ alone, together with the initial trims, and bound the two deterministic charges in §5 on that word. One cannot simply insert an arbitrary start into the two probability calculations. The weighted transfer supplement proves a separate, weaker conclusion about fresh primes on the original lines without a word change.

### 8. Several independent coordinates on the same retained sites

For clarity this is a new band choice. There is a single realization on a collapse with a diverging number of disjoint prime bands, in which **each coordinate individually** can be changed at every retained term while keeping all the others fixed. More precisely, take $h$ fixed first,
$$
 u_j=.8\cdot32^{-j},\quad
 \mathcal P_j=\{q:\ell^{u_j/32}<\log q\le\ell^{u_j}\},\qquad
                      0\le j<h,
$$
using primes only. Resample their union. For all $3\le m\le\lfloor\ell^{.005u_{h-1}}\rfloor$ the same surviving sources of mass $T-o(T)$ keep almost all choices. At every retained term they have, for each $j$, more than $K_j=\lfloor\ell^{.04u_j}\rfloor$ continuations including themselves, with common $p,m$ and common factors off $\mathcal P_j$.

Indeed, condition on all other bands. For each $j$ apply §§2–5 with $\mu_j=(31/32)u_j\log\ell+o(1)$, $V_j=\ell^{u_j}\log\ell$. The powers of $\ell$ charged by the lists, the number of scales and the lower endpoint total at most $(.04+.010+1/32)u_j$, below $(31/32)I(1.6)u_j$. Off the rare set $.010<(31/32)I(.65)$. All preliminary population trims cost $o(T)$, since the total band log is $o_{\Pr}(\ell)$ uniformly for every completion and XII gives (5) also with $2\ell$. One can instead apply (5) at $2\ell$ by enlarging the interval in the supplement's proof. The conditional errors are uniform. For this argument take the lifts independently by band, preserving the reference valuations outside their union. Retain the intersection of the preliminary trims, pay the sum of the $h$ direct bills and apply the source rule once. This proves the simultaneous claim. The same result follows with $h\to\infty$ sufficiently slowly by diagonal choice, keeping the smallest $K_j$ and the largest allowed $m$ divergent.

At a fixed site and prime, change the coordinates in order. Each partial choice has more than $K_j$ extensions, since it remains inside the same retained family. Future changes cannot alter earlier chosen coordinates. There are at least $\prod_j(K_j+1)$ distinct final labels. This argument only builds a branching family. It need not give an unrestricted Cartesian product of prescribed choices.

### 9. Measuring how much of the local capacity is actually used

There is a sharper way to test the strategy. We give **matching upper and lower estimates** on the number of genuine alternatives in one group. They include the fluctuations in the prime count. The upper bound counts even arithmetically available alternatives that might fail to have any source. Thus within these groups the combinatorial capacity is almost attained on a log scale.

This is another choice of parameters. Put
$$
 t=\log\ell,\qquad z=\ell^{100},\quad
 Z=\exp(\ell^\gamma),\quad 0<\gamma<2,\quad
 \mu=\sum_{z<q\le Z}1/q=\gamma t-\log(100t)+o(1),\qquad
 M=\lfloor\exp(t^{1/6})\rfloor ,
$$
where $q$ denotes a prime. Choose $\gamma<\gamma'<2$ and use $D_a\ge\ell^{\gamma'}$ in $\mathcal A$. In this section $v_j$ denotes the number of distinct band primes at row $j$, and
$$
              \Lambda(v)=(\log 2)v-\mu,\qquad \kappa=2\log2-1.
$$
Given a retained request $a b,p,m$ at term $j$, let $C_j$ count the retained names at that term with exterior $a$ and extension $p$ at this $m$, including $ab$. Let $C_j^+$ count **all** squarefree band products $b'$ dividing $n'+j$ with $1/2\le b'/b\le 2$, whether or not any full label $ab'$ actually occurs.

**Theorem C (local saturation).** For every sequence of exteriors with $\sum_{a\in\mathcal A}M_a=T-o(T)$, with probability tending to one in the band reassignment there is one system with Theorem A's source, continuation, singleton and disjointness conclusions, using the counts and support bound below in place of A's numerical ones. It has mass $T-o(T)$ at every $3\le m\le M$, satisfying at every one of its terms
$$
 \boxed{\quad
       \Lambda(v_j)-2t^{1/3}\ \le\ \log C_j
         \ \le\ \log C_j^+\ \le\ \Lambda(v_j)+2t^{1/3}.
       \quad}                                                      \tag{6}
$$
We may impose $|v_j-2\mu|\le t^{2/3}$. In particular the genuine and the potential counts both equal $\ell^{\gamma\kappa+o(1)}$ there. The occupied set has at most $T\ell^{-\gamma\kappa+o(1)}$ rows. A collapse gives the required exterior for every fixed $\gamma<2$ by XII (3) applied to $2\ell^{\gamma'}$ and the truncation argument of §7. The conclusion for exteriors satisfying the displayed population hypothesis does not use XII. The weighted transfer supplement §10 gives another proof of the cutoff input used in this application.

**Preparation.** Equations (1)–(4) apply without a change of principle. In the proof of (3) take $k=\lceil100t\rceil$, $V=\ell^\gamma t$. In particular $(2k+1)\log Z=o(\ell^{\gamma'})$ and
$e^{2\mu}\sqrt{\ell\log Z/z}=o(1)$. Omit the trim on the lower number of factors of $b$ since we will control both tails jointly. We retain the deterministic weight majorants in (4).

**Lower bound.** Allow at most $\lfloor\exp(\Lambda(v_j)-t^{1/3})\rfloor$ listed names per group at a site, without restricting the site. The expected budget for this list at a fixed site uses exactly
$$
     \mathbb E\exp(\Lambda(v_j))= e^{-\mu}\prod_{q\in\mathcal P}(1+1/q)\le1.
$$
Consequently the total expected direct cost is
$$
       O\big(T M^2(1+V)e^{-\mu-t^{1/3}}\big)=o(T)                    \tag{7}
$$
because $(1+V)e^{-\mu}=O(t^2)$. This estimate follows from the same fixed $ap$ sites as in §5. There is no loss from binning $v_j$. At exhaustion each surviving group exceeds its site threshold.

**Upper bound.** We explain the measure comparison first. For any discarded term whose test uses only the band indicators at that term and $b$, its expected charge is bounded, for fixed $a,m$ after summing in $b,p$, by $4mM_a$ times the probability of the corresponding failure in this experiment.

1. Choose $b$ by $\lambda_b$.
2. Force every prime of $b$ into a set $S$. Independently include each other band prime $q$ in $S$ with probability $1/q$.

Indeed an $ap$ site has probability $1/b$ of a $b$ hit, there are at most $2bm$ such sites, and (4) permits summation with the deterministic weights $2M_a\lambda_b/P_{ab}(m)$. Extend the sum over $b$ to the full law after cancelling $P_{ab}$. In this experiment the states at distinct primes are independent and membership of $S$ has probability $2/q-1/q^2$. The state distinguishes a prime of $b$ from a further hit. Write $v=|S|$. The probability of $|v-2\mu|>t^{2/3}$ is $\ll\exp(-c_\gamma t^{1/3})$ by the exponential moment bound, which survives the factor $M^2$.

Order the primes increasingly. Let $r_q=\sum_{h\le q,\ h\in\mathcal P}1/h$ and $v_{>q}=|S\cap(q,Z]|$. Except on an event of probability $\ll_\gamma(1+t)\exp(-c t^{1/3})$, simultaneously for all $q$,
$$
             (\mu-r_q)-(\log2)v_{>q}\le t^{1/3}/2 .                \tag{8}
$$
For a proof, group the suffix masses $\mu-r_q$ by their integer parts $l$. Lower bound the suffix count in each group by that for the smallest suffix in it, of mean at least $2l-O(1)$. Markov applied to $2^{-\xi v_{>q}}$ for small fixed $\xi>0$ gives an upper bound $O(\exp(-\xi t^{1/3}/2+[\xi-2(1-2^{-\xi})]l))$ for failure in that group. The coefficient in brackets is negative. Empty groups cost nothing.

Compare a candidate $b'$ to $b$. If they differ, choose their largest differing prime $q\in S$, and group it by $l=\lfloor r_q\rfloor$. Below it choose any subset of the hit primes in which to change membership. The ratio constraint on $b'/b$ confines $q$ to an interval of multiplicative width four for each of its two possible roles. In particular
$$
       \mathbb E\sum_{b'\ne b}2^{-|S\cap[z,q]|}e^{\lfloor r_q\rfloor}
                \ll 1+\mu .                                       \tag{9}
$$
Here the sum runs over the potential alternatives in $C^+$, each with its own largest difference $q$. To check (9), fix a group $l$ and sum over possible $q$ in it. Remove $q$ from its random state, or equivalently use the same independent background $S_0,b_0$ on all primes and insert a hit of either role at $q$ with coefficient at most $1/q$ per role, ignoring its old state. In a fixed background let $A$ run through all subsets of primes in $S_0$ of group at most $l$, representing the flips below $q$. The candidate $q$ must exceed $\max A$ (zero for the empty set). Its two possible intervals are now fixed by $A$ and the roles in $b_0$ on $A$. The sum of $1/q$ in either interval, in group $l$, is $O(e^{-l}/\log z)$ by Mertens and the prime upper bound, since $\log q\gg e^l\log z$.

There is a small summation point here. The background may contain hits **above** the candidate $q$ in that same group. To avoid an invalid count of subsets, let $v_0$ count all hits of $S_0$ in groups at most $l$ and $w_l$ those in group $l$. The weight $2^{-|S\cap[z,q]|}$ is at most $2^{-v_0}2^{w_l}$ after insertion. The number of subsets used is at most $2^{v_0}$ and $\mathbb E 2^{w_l}=O(1)$ by the bounded harmonic width. This proves (9), even with an extra saving $1/\log z$.

On (8), each summand in (9) is at least
$\exp(-\Lambda(v)-t^{1/3}/2-1)$. Markov therefore bounds the probability of $C^+>\exp(\Lambda(v)+2t^{1/3})$ on the typical count range by $O((1+t)e^{-t^{1/3}})$, allowing also for $b'=b$. Transfer this cost to all scales by the preceding experiment. Delete all violating edges before peeling. Together with (7) the direct loss is $o(T)$ in probability. The argument of §6 finishes the proof. The common physical support estimate follows from the ordinary one-copy tail $\Pr(v_j\ge 2\mu-t^{2/3})\le\exp(-\kappa\mu+o(t))$ at a fixed site and Markov. This proves (6).

### 10. A distribution on one completed table

In Theorem C take a deterministic choice $3\le m\le M$ and any fixed number $k\le\lfloor m/2\rfloor$ of different deterministic slot indices from $1$ through $\lfloor m/2\rfloor$. Draw a retained request on the completed table by genuine weight, normalized by total retained mass. These slots exist since $T/(abp)\ge m/2$. At them
$$
       \left(\frac{\log C_j-\kappa\mu}{(\log 2)\sqrt{2\mu}}\right)_j
       \ \Longrightarrow\
       \left(\frac{G_0+G_r}{\sqrt2}\right)_{r=1}^k ,               \tag{10}
$$
where $G_0,\ldots,G_k$ are independent standard normals. One may substitute $C^+$ in any coordinates. Convergence of the conditional laws holds in probability over the initial word, tested against each bounded continuous function. Thus the limiting Gaussian has correlation $1/2$ between distinct slots.

**Proof.** By (3) and the total deletion bound the source-weighted draw differs in total variation by $o(1)$ in probability from this ideal draw. Draw $a$ by $M_a/N$, independently draw $b$ by $\lambda_b$, then draw $p$ uniformly among its choices. Preliminary deterministic exceptions can be sent to a cemetery state at cost $o(1)$. By (6) it suffices to treat the counts $v_j$ in the ideal experiment.

Fix an eligible triple $a,b,p$. Among the consecutive $ap$ sites the first $abp$ site occupies a uniform index from 1 through $b$, since the fresh residues on $b$ select one class of indices. Later indices add deterministic multiples of $b$. Each band prime outside $b$ independently hits each chosen slot with marginal $1/q$, hitting **at most one** since $q>m$. Replacing its vector by independent indicators costs $O(k^2/q^2)$ in total variation by comparing the probabilities of zero, one and multiple hits. Completing the copies on the primes of $b$ costs $O(k\sum_{q\mid b}1/q)$. Both total errors vanish. We get a common $\omega(b)$ plus separate independent copies of a sum of Bernoulli variables of means $1/q$. Averaging over $b$ the common count has that same law. Each count has mean $\mu$ and variance $\mu+o(1)$, giving (10) in the averaged experiment by the bounded-summand central limit theorem.

Take two independent ideal draws on the **same word**. Their $b,b'$ are coprime except with probability at most $\sum_{q>z}q^{-2}$. Assume both exceed $z$ and have at most $10\mu$ factors at cost $o(1)$. Conditional on those triples, the two first indices are independent. For any selected slots $j,j'$ across lines,
$$
        \Pr(q\mid j-j'\mid\text{triples})\le1/q+1/b
$$
for each band prime. Indeed the first index on the first $ap$ line is uniform on $b$ consecutive integers, with $q\nmid ap$. This pays for any extra hit from $q\mid b'$ on the first line, since $q\mid n'+j'$. The total cross-hit cost in both directions is $O(k\mu/z)$. Condition on the indices at the remaining primes. The cost of independent indicators is $O(k^2/q^2)$ when the residues are distinct. Add $O(1/q)$ for each cross-pair of coinciding residues, by discarding the duplicated indicator and restoring it independently. In expectation the cost summed over primes is
$$
       O\left(k^2\left(\sum_{q>z}1/q^2+\mu/z\right)\right)=o(1).
$$
The missing independent indicators on primes of $bb'$ can again be inserted at negligible cost. Consequently the two vectors have independent limits even when the exteriors coincide. The two-draw identity proves vanishing variance of the conditional test integral, giving (10) in the asserted sense.

**Extremes.** The coupling errors above still vanish for $h=\lfloor m/2\rfloor$ slots with $m\to\infty$, $m\le M$. Each independent count can be replaced by a Poisson variable of mean $\mu$ at total error $O((h+1)\sum_{q>z}q^{-2})$, by coupling each Bernoulli with its Poisson counterpart. Put
$$
 d_h=\sqrt{2\log h}-\frac{\log\log h+\log(4\pi)}{2\sqrt{2\log h}},
 \quad b_h=1/\sqrt{2\log h},\qquad
 Z_j=\frac{(\log C_j+\mu)/\log 2-\omega(b)-\mu}{\sqrt{\mu}} .
$$
Then $(\max_j Z_j-d_h)/b_h$ and $(-\min_j Z_j-d_h)/b_h$ converge jointly to independent standard Gumbel variables, independent also of the limiting normal of $(\omega(b)-\mu)/\sqrt\mu$. The extrema use just the first $h$ slots. Indeed the error in (6) is $o(\sqrt\mu\, b_h)$. For fixed $x$, at $w=d_h+xb_h=O(t^{1/12})$ the upper and lower tails of the standardized Poisson both equal $(1+o(1))e^{-x}/h$. Stirling's formula through distance $2w$ from the mean in standard units gives the local normal estimate with relative error $O((1+w^3)/\sqrt\mu)=o(1)$. The lattice spacing is $o(1/w)$ and the further tail is negligible by Chernoff. The probability that none of $h$ independent samples leaves the two corresponding endpoints therefore tends to $\exp(-e^{-x}-e^{-y})$. The same two-draw comparison proves the conditional claim for these events at continuity points. This does not assert convergence in total variation for the law of the full table.

### 11. An actual half-density table saturates the same bounds

Theorem C and (10) also hold for the portion of mass $N$ whenever $N\gg T$, with $N-o(T)$ in place of $T-o(T)$ in the retained-mass conclusion. The absolute losses in the proof were all $o(T)$ and the ideal probability normalization only uses $N\gg T$. We now realize this with
$$
             N/T\to 1/2,\qquad f/T\to 1/2
$$
and with essentially **all** the repeated population served. This includes the two-sided estimate (6), the common-prime continuations, and the limit laws on the serviced population.

Start with the ordinary interval at $n=0$. Its deficit is $O_{\Pr}(1)$ apart from a possible last prime, of mass $1/T$. Independently reset first residues at the primes with
$L^{.02}<\log q\le L^{.9}$, retaining the other valuations. For completeness, in this experiment at a uniform row the change in log label has the law of a symmetric independent signed sum up to $o(1)$ in total variation for first powers, and an error tight in probability for higher powers. For fixed first residues, a changed prime contributes $+\log q$ or $-\log q$ with probabilities $1/q$ each in the comparison, and zero otherwise. To see the comparison in this particular range, truncate exact hit patterns through $k=\lceil100\ell\rceil$ primes, and expand the absence of additional hits through order $k$. There are at most $\exp(O(k L^{.9}))=T^{o(1)}$ signed patterns and inclusion-exclusion terms in total, counting all placements of the specified and additional hits. Each consistent term has interval error at most $1/T$ by CRT. The expected tails in the independent law are bounded by
$O(e^\lambda\lambda^k/k!)=o(1)$ for $\lambda=2\sum_{q\ \mathrm{changed}}1/q\le 2\ell$ as in §3, and the first omitted term also transfers by interval counts. Any square hit in the band has probability $o(1)$ by the sum of reciprocal squares and the rounding errors.

Put $v=L^{.85}$. With probability tending to one in the chosen word the changed reciprocal mass above $\log q>L^{.88}$ diverges, by Mertens and the bounded expected unchanged mass $\sum 1/q^2=o(1)$ there. Fix such a sequence of words. In the comparison law the chance of no active change above this cutoff tends to zero. For the sum $S$ of signed logs, the chance of activation there and $|S|\le 3v$ is
$$
 \le\sum_{\log q>L^{.88}}\sum_{\pm}\frac1q
             \Pr(|S_{-q}\pm\log q|\le 3v)=o(1)
$$
with summation over those changed primes. Replacing the sum without $q$ by the full one costs $O(\sum q^{-2})$. For a fixed value of $S$, the possible primes lie in two log intervals of length $6v$, of reciprocal mass $O((1+v)/L^{.88})$ by the prime upper bound. Symmetry gives two equal tails. The resulting reference thus has each of $D>2v$ and $D<-2v$ on $(1/2+o(1))T$ rows.

Erase the much smaller band of §9 next. By the truncation argument of §7 the erased log is $o_{\Pr}(v)$ and this is also true under any completion of the small band. Consequently $N/T\to1/2$, and under every such completion half the rows up to $o(T)$ have labels $>T$, while the other half up to $o(T)$ have labels $\le T e^{-v}$. The latter use at most $T e^{-v}$ names, so the repeated proportion and the distinct-label density both tend to $1/2$. Applying §§9–10 conditionally completes the construction. A deterministic sequence with the distributional conclusions can be selected by diagonalization over finite families of continuity tests.

This example rules out a bound removing a fixed fraction of the **repeated population** merely from local saturation and the existence of a common start. It does not rule out a bound removing a fixed fraction of the **entire interval**. The latter distinction is exactly the one needed in the question.


### 12. What this rules out, and where to turn

* The Adaptive Scale estimate $K=(Y/\ell)^{1-o(1)}$ on its fast branch passes the audit in the weighted transfer supplement. On **any original** collapsing table that supplement also treats whole-line singleton service without any heavy exception, but does not count genuine partners there.
* Theorems A–C bypass the need to cap the heavy directions in an **existence proof**. A proposed proof of impossibility may assume this genuine continuing family. It cannot assume uniform distribution of the original word given its exterior. No conclusion that the original $G_m$ is small follows from this work.
* For an adverse test, a normalized reference can instead be reassigned on a much wider band to generate a table with $f/T\to1/2$ and $(1/2-o(1))T$ genuine service. Our control supplement proves this with any compatible upper exterior and gives a volume obstruction to approaching full service in that experiment. The width there is above the reference deficit. Here we operate below it. An inverse-volume bound cannot exclude one exceptional word. The Hamming supplement shows why even very accurate divisor counts and individually realizable fibres can miss the problem with a single common start.

Contract the groups of §9 all the way to $a,p$ before estimating a physical output. For the fixed exterior let
$$
             A(x)=\sum_{a:\ D_a\ge x}M_a,\qquad
             E_x=\{j:a_j>T e^{-x}\}.
$$
For any fixed $0<\gamma<\gamma'<2$, let the erased band be as in §9. A counterexample requires $A(\ell^{\gamma'})=(1-o(1))T$. Conversely such a sequence of exteriors gives collapse on **every** completion by §7 with the new cutoffs. At an $ap$ site for a retained request one necessarily has $a_j\ge ap>T e^{-V}/M$. Thus all of $J_{ap}$, including the slots *between* the selected $b$-hits, lie in $E_{V+\log M}$, whose density would vanish. This inclusion survives **every** reassignment of the erased band, with no dependence on which $b$ was selected.

The challenge is to control the union of these fixed exterior progressions across different $a,p$. An upper bound on total genuine mass supported by a vanishing union, with a uniform gap below $T$, would contradict Theorem C. Further partner conditions confined to one $a,p$ are a low priority given (6). We have no bound excluding the union above, no counterexample and no new uniform numerical lower bound for $f/T$. The arguments are research proofs offered for review. All finite checks are separate from the asymptotic deductions.

