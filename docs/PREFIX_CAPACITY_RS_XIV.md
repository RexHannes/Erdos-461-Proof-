# Erdős #461 · Rising Sea XIV

**Prescribing the prime factors used by a witness and counting again at a prefix maximum**

30 December 2026. Research proof for independent review. The uniform linear bound remains open here. All logarithms are natural. The new upper bounds have elementary proofs. The lower supply uses the common-start sampling argument in [XII](https://github.com/RexHannes/Erdos-461-Proof-/blob/99feb67809183209f6598eddcd29d4f0a405c68d/docs/TERMINAL_SAMPLING_RS_XII.md) with changes detailed below. No analytic conclusion is claimed as formally verified.

## 1. Results

Let $t\to\infty$, $n\ge0$ be integers. Use
$$
 s_i=\prod_{p<t}p^{v_p(n+i)},\qquad f=\#\{s_i:1\le i\le t\},\qquad R=\log(t/f).
$$
Set $L=\log t$, $\ell=\log L$, $w=c\ell^2$, $Z=e^w$, $V=L/w$ for fixed $c>0$. Take any real
$$
 D\to\infty,\qquad D\le\log V-3\log\log V,\qquad z_h=\exp(w e^h),\quad x=z_D,\quad v=\log x.
$$
Split $[0,D]$ at integers, merging a final short piece into its predecessor. Use the endpoints $h$, including 0 and $D$. Fix $.54\le\beta\le1$. Write
$$
 I(\beta)=1-\beta+\beta\log\beta,\quad
 A(\beta)=(1+\beta)\log(1+\beta)-\beta\log\beta,\quad b(\beta)=\max(0,A(\beta)-1).
$$
Write $I,b$ for these values at the current $\beta$. Let $\beta_0$ solve $A(\beta_0)=1$. Then
$$
 \beta_0=0.5422114197\ldots,\quad \nu=I(\beta_0)=0.1259013604\ldots,\quad b(1)=\kappa=2\log2-1.
$$
In this family $I+b$ is minimized at $\beta_0$. Its derivative on the left is $\log\beta$ and on the right is $\log(1+\beta)$.

Count distinct pairs $(i,e)$ with
$$
 t/Z^{1/2}\le e<t/Z^{1/4},\qquad e\mid n+i,\qquad P^-(e)>Z,\qquad e\ \text{squarefree}.
$$
Here $P^-,P^+$ denote the least and greatest prime factors. For all endpoints impose
$$
 |j_h(e)-\beta h|\le D^{2/3},\quad
 j_h(e)=\#\{Z<p\le z_h:p\mid e\}. \tag{1}
$$
The active count $N_h(i)=\#\{Z<p\le z_h:p\mid n+i\}$ can be much larger. Let $B_h(e)$ be the product of the primes of $e$ above $z_h$. A profile means $B_D(e)$. Let $F(i,B)$ count all pairs satisfying (1) with row $i$ and profile $B$. An empty product is 1.

**Theorem 1 (upper bound at every start).** For any fixed $\epsilon>0,C_0>0$, some $\rho>0$ gives
$$
 \#\{(i,e):N_D(i)\le C_0 D,\quad F(i,B_D(e))>e^{(b+\epsilon)D}\}
       \ll t e^{-(I+\rho)D}. \tag{2}
$$
For any fixed $s\ge0$ and arbitrary lists $\mathcal L_i$ of $\le e^{sD}$ profiles per row, even selected afterwards,
$$
 \#\{(i,e):B_D(e)\in\mathcal L_i\}
 \le O(t e^{-(I+\rho)D})+e^{(b+\epsilon)D}\sum_i|\mathcal L_i|. \tag{3}
$$
Here $\rho$ may decrease. No assumption on $N_D$ is required in (3). One may count any subfamily on the left and set the lists empty off its support.

**Theorem 2 (supply).** Assume for every fixed $\xi>0$ and every sequence of coprime integers $a,d'$ with $1\le d'=t^{o(1)}$, $|a|\le t^{1+o(1)}$ that
$$
 \sum_{\substack{t^\xi<p<t\\p\mid d'n-a}}1/p=o(1). \tag{R}
$$
Take any fixed $0<\delta<1/4$ and any subset $\mathcal P$ of the primes in $(t^{1-\delta},t^{1-\delta/2}]$ of reciprocal sum bounded below by a positive constant. Fix $0<a_0<b_0<1$ and $C>1$. Put $u=\sqrt{Lv}$, $Y_0=e^u$. For sufficiently small fixed $c$ depending on $C$, the number $W_\beta$ of pairs satisfying (1) and the following additional requirements is
$$
                 W_\beta=t\exp(-I D+o(D)). \tag{4}
$$
The requirements are
$$
 \begin{gathered}
 P^-(e)>Z^C,\qquad g\mid e\ \text{for some }g\in\mathcal P,\\
 e=dr,\quad d=\prod_{p\mid e,\,p>Y_0}p,\quad
 e^{a_0u}<H_d=t/d\le e^{b_0u},\qquad P^+(r)\le \sqrt{H_d}/2,\\
 \{p: Z^{3/4}<p\le Z^C,\ p\mid n+i\}=\{q\},\qquad q\le Z .
 \end{gathered} \tag{5}
$$
In exponentials the base $e$ denotes Euler’s number. The mark is unique. In particular $qe>tZ^{1/4}$ and $qr>H_dZ^{1/4}$. Both products divide the corresponding actual integers $n+i$ and $(n+i)/d$. The latter integer belongs to the grid starting at $\lfloor n/d\rfloor$ of length $\lfloor(n+t)/d\rfloor-\lfloor n/d\rfloor=H_d+O(1)$. All prime factors of $qr$ are below the square root of that length. Each occupied parent row has a singleton full label.

**Consequences.** At $\beta=\beta_0$, the price of reducing the exponential rate of within-profile reuse from $\kappa$ to zero is $\nu$ in the supply exponent. If all occupied rows use at most $K\le e^{sD}$ profiles each, (3) forces at least
$$
                (t/K)\exp(-(\nu+o(1))D) \tag{6}
$$
different rows. The same conclusion holds if those lists capture a fixed positive share. The profile count can instead be replaced by a moment of actual large prime incidences.

**Theorem 3 (giant primes and heights).** Fix $1<r_0\le\infty$, $r_0'=r_0/(r_0-1)$ with $\infty'=1$, $s\ge0$, $\epsilon>0$. Take sufficiently small fixed $\delta>0$ depending on these parameters. For $G_i=\#\{g\in\mathcal P:g\mid n+i\}$ assume
$$
 t^{-1}\sum_i G_i^{r_0}\ll K^{r_0-1}\quad(r_0<\infty),\qquad
 \max_iG_i\ll K\quad(r_0=\infty),\qquad 1\le K\le V^s
$$
using the applicable condition. Then
$$
 \boxed{f/t\gg K^{-1}V^{-\nu r_0'-\epsilon}.} \tag{7}
$$
Under (R) the same bound holds for the proportion of distinct rows in (4) at $\beta_0$, $D=\log V-4\log\log V$. To pass to general starts for $f$ we use XII §10, which derives (R) whenever $f/t\to0$. In particular for $A_{\rm ht}=\max(2,\log(n+t)/L)\le V^s$,
$$
              f/t\gg_{s,\epsilon} A_{\rm ht}^{-1} V^{-\nu-\epsilon}. \tag{8}
$$
This replaces the exponent $\kappa$ in XIII Giants for this height application. The moment assumption in (7) is a real restriction. Section 6 gives the precise erasure cost at this smaller supply.

## 2. A recursive estimate for localized subset sums

Use independent Poisson counts of mean $1/p$ for $Z<p\le z_h$ and distinguish copies. Conditional on counts in the bands, generate the points in increasing band order, with independent random ordering within each band. Inside the band ending at $l$, each draw has probability proportional to $1/p$. Put $X=\lfloor(\log p)/w\rfloor$. Its largest atom is $O(e^{-l})$. Indeed the harmonic mass of the band is bounded below, and an interval of log length $w$ within it has mass $O(e^{-l})$ by Mertens or dyadic prime estimates. The total mean up through $h$ is $h+O(1/w)$.

Let $\Delta_h$ be the maximum number of admissible subsets in a real interval of length 1 for the sum of $\log p/w$. Admissibility places arbitrary prescribed restrictions on the cumulative number selected at band endpoints through $h$, with no other tests. For endpoint $l$ use the allowed set $J_l$ and put
$$
 C_l=\sum_{k\in J_l}\binom{N_l}k,\qquad M_h=\max(1,\max_{0<l\le h}e^{-l}C_l).
$$
For (1), $J_l$ is the interval of integers within $D^{2/3}$ of $\beta l$. For an unrestricted family $C_l=2^{N_l}$.

**Lemma.** Conditional on any band counts with $N_h\le C_*D$ for a fixed $C_*$, for each fixed $P>5$,
$$
 \Delta_h\le D^{O_{P,C_*}(1)} 2^{B_*}M_h,\qquad
 \Pr(B_*\ge m\mid\text{counts})\le\binom{\lfloor C_*D\rfloor}m (O_{C_*}(D^{2-P}))^m . \tag{9}
$$
The auxiliary $B_*$ counts failures along the random ordering. Bounds for $\Delta_h$, which is independent of that ordering, follow by averaging.

**Proof.** Discard prefixes which cannot meet all remaining endpoint tests. At draw $j$ let $f_{j,k}(a)$ be the number of viable prefixes of size $k$ with integer sum $a$. Their total is $a_{j,k}$, deterministic given the counts. If the whole family is empty the result holds. At any viable state, $f_{j,k}$ is the sum of $f_{j-1,k}$ and the translate by $X_j$ of $f_{j-1,k-1}$. A missing state is zero. This works because future viability depends just on $j,k$, and all previous endpoint tests are already enforced. Within a band ending at $l$, every viable prefix extends to a subset satisfying the test at $l$. Distinct prefixes have disjoint extensions. Hence $\sum_k a_{j-1,k}\le C_l\le e^l M_h$.

Put $T_{m,j,k}=\sum_a f_{j,k}(a)^m$. In the binomial expansion at a viable state the mixed terms have conditional expected sum at most
$$
 C e^{-l}\sum_{b'=1}^{m-1}\binom{m}{b'}
 T_{b',j-1,k}\,T_{m-b',j-1,k-1}. \tag{10}
$$
This follows by summing over the independent translation. Declare a failure at draw $j$ if any mixed sum exceeds $D^P$ times this bound, over $k$ and $2\le m\le\lceil D\rceil$. Zero bounds cause no failures. Conditional probability is $O_{C_*}(D^{2-P})$ by Markov and the union bound. Successive conditioning proves the tail in (9).

If $B_j$ counts failures so far and $H_j=1+C'jD^{P+1} M_h$, induction gives
$$
 T_{m,j,k}\le a_{j,k}\,m!\,(H_j 2^{B_j})^{m-1}.
$$
Indeed at a good step write $H=H_{j-1}2^{B_{j-1}}$. The pure terms cost at most $a_{j,k}m!H^{m-1}$. The two parent masses multiply to at most $a_{j,k} e^l M_h$. Each binomial coefficient in (10) cancels the two factorials to $m!$. The extra cost is at most $C D^P(m-1)M_h a_{j,k}m! H^{m-2}$, absorbed by the increment in $H_j$. At a failure use $(x+y)^m\le2^{m-1}(x^m+y^m)$. The cases $m=1$ and the empty prefix start the induction.

Take $m=\lceil D\rceil$. The $m$th root of the total number of prefixes is bounded by $2^{C_*}$. There are $O_{C_*}(D)$ terminal states. Flooring each summand costs at most $N_h+2$ integer sums for a length-one interval. These losses are polynomial, proving (9).

Two useful consequences are
$$
 \mathbb E\big[(\Delta_h/M_h)^q\mid\text{counts}\big]\le D^{O_{q,C_*}(1)}
 \quad(q>0\text{ fixed}),\qquad
 \Pr\{\Delta_h>e^{o(D)}M_h\mid\text{counts}\}\le e^{-T D} . \tag{11}
$$
In the second statement $T$ is arbitrary, positive and fixed. Use $m=\lceil D/\log D\rceil$ in (9) and choose $P$ sufficiently large depending on $T,C_*$. The $o(D)$ in the threshold is $O_{T,C_*}(D/\log D+\log D)$. This is uniform over the endpoints. The first statement follows by expanding the exponential moment of $B_*$.

In particular, in the unrestricted case with $S_h^*=\log M_h$, for each fixed $q>1$
$$
 \mathbb E[\Delta_h^q e^{-(q-1)S_h^*}]\le D^{O_q(1)}. \tag{12}
$$
Indeed $\mathbb E M_h=O(1+D)$ by summing the endpoint expectations. On $N_h>C_*D$ use $\Delta_h\le2^{N_h}$ and exponential Markov with $C_*$ sufficiently large depending on $q$. This gives a proof-mass tail $D^{O_q(1)}e^{-(q-1)s}$ for the event $\Delta_h>e^{S_h^*+s}$. This elementary argument concerns the coarse, rescaled prime model used here. It does not establish sharp orders for the Erdős–Hooley function.

## 3. Charging the suffix on real progressions

Hereafter use the tests (1). Write $g_0=\lceil D^{4/5}\rceil$, $d_*=\lfloor D\rfloor-3g_0$. Use a cut $j=D$ with core $h=d_*$ or a cut $j=h+2g_0$ with integer $0\le h\le d_*$. For a contributing profile $B=B_j(e)$, put $v_j=\log z_j$. We have
$$
 v_j e^{-g_0}\le\log(t/B)\le (2D+1)v_j,\quad
 \#\{z_j<p\le x:p\mid B\}=\beta(D-j)+O(D^{2/3}). \tag{13}
$$
The lower bound follows since (1) forces a used prime in the last $g_0$ units, using the next endpoint above $j-g_0$ if necessary. The upper bound follows from $j_j(e)\le2D$ and the terminal interval. In particular $\log B=(1-o(1))L$.

The actual grid for $B$ has length $h_B=t/B+O(1)$. Summing over all eligible $B$ gives
$$
                \sum_B h_B\le t\exp(-I(D-j)+o(D)). \tag{14}
$$
To see this, weight a squarefree $z_j$-rough $B$ by $\beta$ for each factor up through $x$. Insert $1\le(2/L)\sum_{p\mid B}\log p$. With the other factors fixed, the removed prime has reciprocal log-weighted sum $O(Dv_j)$ by the interval in (13) and Mertens. The Euler product on the rest is at most
$$
 O((L/v_j)\exp((\beta-1)(D-j))).
$$
Unweighting costs $\exp(-\beta(D-j)\log\beta+O(D^{2/3}))$. This proves (14), including all rounding. Exactly the same calculation for $e$ with lower cutoff $Z$, window width $w/4$ and $j_D(e)$ gives $\sum_e1/e\le \exp(-I D+o(D))$. This proves the upper half of (4).

On any one grid, sample uniformly the consecutive integers $(n+i)/B$. For an exact simple set $Q$ of active primes in $(Z,z_h]$, $|Q|\le C_0 D$, the proportion is
$$
                  \ll e^{-h}/\prod_{p\in Q}p. \tag{15}
$$
Indeed $D\log z_h=o(\log h_B)$ by (13) and the gap between $h$ and $j$. Impose $Q$ and exclude all other core primes with an even Bonferroni truncation $k=2\lceil10(D+2)\rceil$. Tested products are $\le\exp((C_0 D+k)\log z_h)=h_B^{o(1)}$ and distinct. Thus all rounding errors cost $h_B^{-1+o(1)}$ in proportion, negligible even relative to the right side. The reciprocal remainder is at most $(h+O(1))^{k+1}/(k+1)!=O(e^{-h})$, and removal of $Q$ changes the Euler product by a factor $1+o(1)$. All core primes are coprime to $B$. The right side is within a constant factor of the probability of exactly this simple configuration in §2. Consequently any nonnegative function of this core on the count trim can be summed using that Poisson upper comparison. No independence between distinct grids is invoked.

At a fixed $(B,i)$ with $N_D(i)\le C_0D$, the factors of $e$ between $z_h$ and $z_j$ can be chosen in at most $\exp(O(g_0\log D))$ ways by (1). Fixing them leaves one log interval of width $w/4$ for the core subset. Thus at most
$$
                        e^{o(D)}\Delta_h \tag{16}
$$
pairs are charged to this slot. For each cut we may discard slots with $\Delta_h>e^{o(D)}M_h$ at cost $O(t e^{-10D})$ pairs. Apply (11), (14), (15) and the trivial $\Delta_h\le 2^{C_0D}$, taking $T$ sufficiently large. Equivalently for first moments one can always use the first estimate in (11) after conditioning on the counts.

## 4. Count again where the maximum occurs

At $j=D$ the preceding bound implies $F(i,B_D(e))\le e^{o(D)}M_{d_*}$ outside the stated exceptions on the trim. If the multiplicity exceeds the threshold in (2), choose the **first** $h\le d_*$ attaining $M_{d_*}$. It is positive and
$$
 M_h=e^{-h} C_h>\exp((b+\epsilon/2)D). \tag{17}
$$
Now forget the terminal profile and count these very same pairs at $j=h+2g_0$. This step recovers the cost of prescribing the path of used counts after $h$. Dropping that cost would give an error larger than the supply when $\beta<1$.

By (14)–(16) and (11), the count for this $h$ is bounded by
$$
 t e^{-I(D-h)+o(D)}\,
 \mathbb E[e^{-h} C_h\,1_{\{e^{-h}C_h>\exp((b+\epsilon/2)D),\,N_h\le C_0D\}}]
$$
up to the discarded errors. Indeed the condition that $h$ is a prefix record is measurable on the core and gives $M_h=e^{-h}C_h$. We can drop that condition after making the substitution.

In this expectation $N_h$ is Poisson of mean $\mu=h+O(1/w)$. For $k\in J_h$ and $N_h\ge k$, if $N_h-k\le h+\gamma D$, then
$$
 \log\binom{N_h}k\le A(\beta)h+o_{\gamma\downarrow0}(D)+o(D).
$$
This follows from the entropy upper bound with $F(a,b')=(a+b')\log(a+b')-a\log a-b'\log b'$ evaluated at $k,N_h-k$. It is increasing in each variable and uniformly continuous after division of both arguments by $D$ on the resulting compact rectangle, including zero. There are only $O(D)$ terms. Hence for small fixed $\gamma=\gamma(\epsilon)>0$, (17) forces $N_h-k>h+\gamma D$ for **every** nonzero summand. Using $\binom nk\mu^n/n!=(\mu^k/k!)\mu^{n-k}/(n-k)!$, the expectation is at most
$$
 e^{-h}\sum_{k\in J_h}\frac{\mu^k}{k!}
            \Pr\{\mathrm{Pois}(\mu)>h+\gamma D\}
 \le \exp(-Ih-\rho_1 D+o(D)).
$$
The first factor is bounded by inserting $\beta^k$ in the exponential series and undoing it on $J_h$. The independent Poisson tail has rate $\rho_1>0$ uniformly in $h\le D$ by exponential Markov. Summing over $h$ proves (2).

There is a first-passage version. For all but $O(t e^{-(I+\rho_2)D})$ pairs on the same trim, at **every** endpoint $h\le d_*$ with $e^{-h}C_h=M_h$,
$$
                   |N_h(i)-j_h(e)-h|\le\epsilon D . \tag{18}
$$
Use (14)–(16) directly at each such $h$. A violation implies $|N_h-k-h|>\epsilon D/2$ for all $k\in J_h$ by (1), and the same two-sided Poisson calculation applies. This includes the first crossing of any positive level of $\log M_h$ at an endpoint. It does not give the same control at a time specified independently of the path.

To finish (3) take $C_0$ large depending on $s$. For one profile the total choices on $N_D>C_0D$ are bounded by
$$
 \sum_{k\le 2D}\binom{N_D}k\le(2D+1)\binom{N_D}{m},\qquad m=\lfloor C_0D/3\rfloor .
$$
On ordinary rows the mean of the last binomial is at most $2(D+O(1/w))^m/m!$ by divisibility, since $x^m=t^{o(1)}$. This beats any fixed exponential cost, including $e^{sD}$, by choice of $C_0$. Apply (2) on the remaining rows. This is a list estimate. The same argument would not justify erasing all pairs on high-count rows without the lists.

## 5. Lower supply at the smaller mass

We give details because sacrificing an unspecified $o(t)$ is inadmissible here. Use the good-denominator estimate (5) in XII §§2–5. Use the two complete dyadic block ranges
$$
 L^{.10}<\log p\le L^{.20},\qquad L^{.23}<\log p\le L^{.26}.
$$
Omit dyadic blocks crossing an endpoint $z_h$. In the first range delete canonically one prime each in the first $k=\lfloor\ell/20\rfloor$ occupied blocks, and in the second one in the first occupied block. Each such block must have exactly one prime factor with exponent one. Write $c'$ for the remaining integer. Require $(c',n\bmod c')$ on no line containing $\ge t\exp(-L^{.9})$ points of $(l,n\bmod l)$, $1\le l\le t$. Use the terminal interval, (1) and (5) except for its last line. Call this set of good denominators $\mathcal H$ and put $A_0=\sum_{e\in\mathcal H}1/e$.

For $1\le m\le\exp(10^{-4}\ell^2)$ the estimate needed is
$$
 \sum_{e\in\mathcal H}\#\{i:em\mid n+i\}
 = (t/m)(A_0+O(e^{-.003\ell^2})). \tag{19}
$$
Here are the changes to XII. The deleted blocks and $c'$ determine the tests on the counts, squarefreeness and giant, and on $d,H_d$ and the largest factor of $r$, since all deleted primes are below $\sqrt{H_d}/2$ for admissible $d$ and below $Y_0$. This uses $u\ge L^{1/2}$. Only the interval for the deleted product remains. The sampling probability on chosen blocks is unaltered. The second range still has log-prime size much greater than $k L^{.20}$, so the averaging-prime comparison modulo the least common multiple in XII (7) has negligible error. The smallest auxiliary log dominates $\ell^2$. The number of sampled primes per first-range block is still $\lfloor L^{.4}\rfloor$. The log group count is $O(L^{.26}+kL^{.6}+\ell^2)=o(L^{.7})$, the large-group cutoff is $X\exp(-L^{.8})$ for dyadic scale $X$ of $c'$, and the rich-line cutoff is unchanged. The diagonal variance exponent is $-.02+2\cdot10^{-4}+o(1)$ in units of $\ell^2$. All dyadic summations in XII §5 cost $\exp(o(\ell^2))$ after averaging over the samples. This checks the applicability of that argument, including its absolute error. In particular we have not applied (19) to properties of untested factors of $n+i$.

We next show $A_0\ge\exp(-I D+o(D))$. The following construction is only for the harmonic lower bound. Each free product on a prime set uses the harmonic weight $1/m$ of its squarefree value $m$. All mass estimates refer to this weight.

1. Take $g\in\mathcal P$ and a prime $a\in(t^{\delta/10},t^{\delta/8}]$ of total pair mass $\gg1$, excluding pairs whose two primes agree with a common rich intercept. The proof is the one for [XIII §2](https://github.com/RexHannes/Erdos-461-Proof-/blob/47405c70eb692d250e4ad6c2263f13793b7daa99/docs/OVERSHOOT_SUPPORT_RS_XIII.md). Rich lines have slope denominator $O(\exp(L^{.9}))$ by lattice spacing, so intercepts have denominator $t^{o(1)}$ and numerator $\le t^{1+o(1)}$ in absolute value. There are $t^{o(1)}$ lines by counting pairs of points. Primes above $t^{\delta/10}$ agreeing with two distinct intercepts divide a nonzero cross-difference and have total reciprocal mass $o(1)$ over all such pairs of intercepts. The other agreement sets are disjoint and each has mass $o(1)$ uniformly by (R). Thus the bad pair mass is $o(1)$. Any multiple of $ga$ retained as $c'$ avoids rich lines by reducing a line equation modulo both primes.
2. On $(Z^C,x]$ tilt harmonic weight by $\beta$ per prime. The normalizing product is $\exp(\beta D+O_C(1))$, and inclusion probabilities are independently $\beta/(p+\beta)$. The mean cumulative count is $\beta h+O_C(1)$ with terminal variance $O(D)$, so (1) holds with probability $1-o(1)$ by the maximal inequality for independent centered increments. Require the log product at most $D^{1/10}v$ by Markov since its mean is $O(v)$. Undoing the tilt costs the exact factor $\exp(-\beta D\log\beta+o(D))$ on this path.
3. Independently take free products on $(x,\exp(\eta u)]$ and $(\exp u,t^{\eta'})$ with log products at most $.001a_0u$ and $.001\delta L$, respectively. Choose the fixed positive $\eta,\eta'$ sufficiently small compared with $a_0,\delta$ respectively, in particular $\eta'<\delta/20$. These sets have harmonic masses $\gg u/v$ and $\gg L/u$ after the restrictions, by the Euler product and Markov under inclusion probabilities $1/(p+1)$. Moreover $D^{1/10}v=o(u)$.
4. The first two deletion ranges are covered by steps 2 and 3 since $\eta u>L^{.26}$. Under the product measures before the log and path cuts, the expected numbers in eligible dyadic blocks are at least $(.10\beta+o(1))\ell$ and $(.03\beta+o(1))\ell$. Endpoint blocks have total mass $O((D+1)L^{-.10})$. Variances are $O(\ell)$, and the expected number of pairs in the same block is $o(1)$ by summing $O((\log P)^{-2})$ over dyadic $P$. Since $.10\beta>.05$, the deletion requirements hold with probability $1-o(1)$, compatible with the positive retained probability. No later step interferes with those blocks.
5. Form $d$ from $ga$, the free product above $Y_0$, and one more prime whose log is chosen to put $\log H_d$ in a fixed interior subinterval of $(a_0u,b_0u)$ of length $\asymp u$. This prime has log between $.3\delta L$ and $\delta L$ and contributes harmonic mass $\gg u/L$. Put $r$ equal to the two products below $Y_0$ times three primes. The first two have logs divided by $\log H_d$ in $(.29,.30)$ and $(.32,.33)$. Choose the third to place $dr$ in the terminal interval. Its log ratio is in $(.35,.41)$ and its harmonic mass is $\gg w/u$. These estimates follow uniformly by Mertens with error $O(1/\log p_{\min})$ or the prime number theorem. The first two contribute constant mass. Take $\eta$ small enough that the three primes exceed the free range. All factors are recoverable from the product, first above $Y_0$ and then using $H_d$. In particular no permutation or representation count is lost.

Multiplication gives
$$
 A_0\gg e^{(\beta-\beta\log\beta)D+o(D)}
          \frac{u}{v}\frac{L}{u}\frac{u}{L}\frac{w}{u}
       =e^{-ID+o(D)}.
$$
Finally distinguish $q\in(Z^{3/4},Z]$ and sieve the other primes in $(Z^{3/4},Z^C]$ to a fixed odd order $m_0$ high enough that the odd partial sum of $\exp(-\log(4C/3))$ is positive. Take $(m_0+1)Cc<10^{-4}$. Apply (19) to every tested product. Reciprocal sums are bounded and the main coefficient is bounded below by a positive constant, since the distinguished mass tends to $\log(4/3)$ and reciprocal squares vanish. The absolute error is $O(t e^{-.003\ell^2})=o(t A_0)$ even at the largest $D$. This proves (4).

## 6. Proof of Theorem 3 and a criterion for fast or slow collapse

Use $D=\log V-4\log\log V$, $\beta=\beta_0$. Write $\mathbb E$ for ordinary row average in this section. Every witness in (5) has just one $g$ in the giant band. The portion of its profile other than $g$ is a squarefree divisor $\le t^\delta$ supported on $(x,t^\delta]$. Let $C_i'$ count all such divisors of $n+i$, including 1, and put $T_i=\sum_{k\le 2D}\binom{N_D(i)}k$. The witness count on a row is at most $G_i C_i'T_i$.

For any fixed positive integer $m$ with $m\delta<1$,
$$
 \mathbb E(C_i')^m\le 2\prod_{x<p\le t^\delta}(1+(2^m-1)/p)=e^{O_m(\log D)},\qquad
 \mathbb E T_i^m\le 2\prod_{Z<p\le x}(1+(2^m-1)/p)\le e^{O_m(D)}. \tag{20}
$$
Expand the tuples before removing their size or count constraints. The lcm of each actual tuple is below $t$ because $t^{m\delta}<t$ or $x^{2mD}<t$. Charge at most twice its reciprocal and then enlarge the sum. The first product uses $\log(L/v)=O(\log D)$. The second bound holds for every fixed $m$.

Here is explicit control of the exceptional populations. Put $p_0=(1+r_0)/2$ for finite $r_0$, and $p_0=2$ otherwise. Take an integer $m_1\ge2p_0'$ with $p_0'=p_0/(p_0-1)$. We have $\|C'T\|_{p_0'}\le e^{c_2D}$ by (20) if $m_1\delta<1$, for $c_2$ depending only on $r_0$. For finite $r_0$,
$$
 \|G\,1_{G>e^{s_1 D}}\|_{p_0}
 \ll (K^{r_0-1}e^{-(r_0-p_0)s_1D})^{1/p_0}.
$$
Take fixed $s_1$ so large that Hölder bounds the discarded witness mass by $O(t e^{-2D})$. For $r_0=\infty$ choose $s_1>s+1$. Next for any small fixed $\eta>0$ remove $C'>e^{\eta D}$ on $G\le e^{s_1D}$. The cost divided by $t$ is at most
$$
 e^{s_1D}\|T\|_2
 \left(e^{-(m_2-2)\eta D}\mathbb E(C')^{m_2}\right)^{1/2}.
$$
Choose $m_2$ large, then $\delta$ small, so this is $O(e^{-2D})$. All choices precede the limit.

On the remaining occupied set $\mathcal A$ list all profiles used. Each list has size at most $G_i e^{\eta D}\le e^{(s_1+\eta)D}$. Apply (3) with tolerance $\eta$, then (4) and Hölder, to get
$$
 e^{-\nu D+o(D)}
 \le e^{2\eta D}\,t^{-1}\sum_{i\in\mathcal A}G_i
 \ll e^{2\eta D}(K|\mathcal A|/t)^{1/r_0'} .
$$
Taking $2\eta r_0'<\epsilon$ proves the stated support result. Each such row gives a distinct label. If the general estimate for $f$ failed, a violating subsequence with ratio to the claimed bound tending to zero would have $f/t\to0$, hence (R) by XII §10, which gives the contradiction. For (8) take the whole band and use $G_i\le A_{\rm ht}/(1-\delta)$.

**Erasing exceptional incidences.** The same (7) holds if $G_i$ counts only the slots $i$ outside arbitrary sets $E_g$ on the respective prime progressions, provided for some fixed $\sigma>0$
$$
     \sum_{g\in\mathcal P}|E_g|/g\ll Z^{1/4}V^{-\nu-\sigma}.
$$
At a fixed incidence there are at most $t/(gZ^{1/4})$ possible cofactors by size alone. The removed pairs therefore cost $o(W_{\beta_0})$ before any application of (20). For example, if every selected giant prime satisfies $P(n)\equiv 0\pmod g$ for a common nonzero integer polynomial $P$, delete the at most $\deg P$ rows per prime with $P(-i)=0$. Every remaining incidence forces $g\mid P(-i)$. For a nonzero polynomial of degree $d$ and coefficient height $H_P$ take $K=\max(1,d+\log((d+1)H_P)/L)\le V^s$. The deletion fits the allowance and $G_i\le K/(1-\delta)$ by the size of $P(-i)$. This extends the height corollary to a polynomial congruence applying to any positive-mass subset of the band. It allows a different polynomial at each length.

**Changing the scale to the true budget.** Suppose $R\to\infty$. Set
$$
 D=\min(R/\kappa,\tfrac12\log V).
$$
By [XIII, Theorem 1](https://github.com/RexHannes/Erdos-461-Proof-/blob/47405c70eb692d250e4ad6c2263f13793b7daa99/docs/OVERSHOOT_SUPPORT_RS_XIII.md) under (R), $R=O(\ell)$, hence $R=O(D)$. For every fixed $\eta>0$ the best lists of length $\lfloor\exp(R-(I+b+\eta)D)\rfloor$ per occupied row capture $o(W_\beta)$ of (4). Use (3) with $\epsilon<\eta$, since at most $t e^{-R}$ rows are occupied. Equivalently, under the uniform law on these pairs, for any probability vectors $p_i$ on profiles, even selected using the whole table,
$$
 \Pr_*\{-\log p_i(B_D(e))\le R-(I+b+\eta)D\}=o(1). \tag{21}
$$
This uses the list of atoms above the corresponding probability. It holds with the empirical profile probabilities within (4) or the larger population. At $\beta_0$ every fixed exponent $\theta<1-\nu/\kappa=0.6740792\ldots$ is allowed for lists of length $(t/f)^\theta$. If $R>\frac12\kappa\log V$ use the full stronger threshold in (21). In the slow case the rate $1-\nu/\kappa$ uses $D=R/\kappa$. It is specific to that cutoff. Smaller cutoffs change the profiles.

The exceptional term in (3) is exponentially small **relative to (4)**. Nevertheless (4) at $\beta_0$ is a vanishing fraction of $t$. Equation (21) does not assert this list exponent on a linear population. No reverse estimate yet prevents concentrated rows from using very many different giant primes. An exponential tail on ordinary low-prime counts alone does not pay for the unbounded number of profiles on such rows.

## 7. Relation to the external band argument

[H. Yoon, *The concentration of divisors II*, v1](https://hexagonmath.org/pdf/2612.10832v1), especially Proposition 3.10 and Lemma 3.11, and the separate band handoff motivated the use of a path maximum. For the coarse prime model (12) does not require either result. The proof here replaces a sum over all subsets by one subject to the actual count tests, keeps its mass at every viable state, and changes the quotient progression at a maximizing time. The switch in (14) is essential to retain the small supply scale. The paper's Pareto conclusions for other sampling laws have not been assumed for an adversarial integer start.

## 8. A moderate-deviation theorem on the original table

The fixed-$\beta$ statement loses $o(D)$. That is too large for a moving threshold close to the center. The following argument gains a smaller error. Write $\lambda=\log 2$, and suppose
$$
      \log D=o(a),\qquad a=o(\sqrt D),\qquad H=a\sqrt D,
$$
with $a>0$. Use the same (R) and (5) and let $\mathcal W$ be the whole marked family (5) in the terminal range **without** (1). The following holds for each such sequence of $a$.

There is a subfamily $\mathcal E_a$ with
$$
 |\mathcal E_a|=t\exp(-a^2/2+o(a^2)),\qquad
 j_D(e)=D-H+o(H). \tag{22}
$$
For any fixed $C_0$, on all but $o(|\mathcal E_a|)$ of its pairs with $N_D\le C_0D$ (the exception is measured against the whole of (22)),
$$
             \log F_{\mathcal W}(i,B_D(e))
                 \le \kappa D-(\lambda-o(1))H . \tag{23}
$$
The multiplicity in (23) uses the **full** family. In the regime $R=O(D)$, for any fixed $\epsilon>0$ and any row probability vectors $p_i$ on high profiles, on all but $o(|\mathcal E_a|)$ pairs, without the count trim,
$$
       -\log p_i(B_D(e))\ge R-\kappa D+(\lambda-\epsilon)H . \tag{24}
$$
For a negative right side the assertion is trivial. In particular, at the handoff depth under collapse, small usage forces dispersion on these same witnesses. The conclusion concerns a moderate tail of the full law, not a positive limiting fraction.

**Proof.** Replace (1) by $|j_h-\beta h|\le b_D=\sqrt{aD}$, where $\beta=1-a/\sqrt D$. Additionally, for every pair of endpoints at distance $[g_0-2,4g_0+3]$, require the increment in used primes to lie between $.2$ and $2$ times their distance, now taking $g_0=\lceil100\log D\rceil$. Let $\mathcal E_a$ be all pairs under these tests and (5). The tilted construction of §5 satisfies the endpoint tests in probability by the maximal inequality. Its local counts in the indicated intervals have means $\beta$ times length up to $O_C(1)$, so exponential Markov and a union bound over $O(D^2)$ intervals give the extra tests with probability $1-o(1)$. All tests are read off the retained integer and deleted blocks. The weighting errors at endpoints cost $O(b_D|\log\beta|)=O(a^{3/2})=o(a^2)$ in the exponent. Since $I D=a^2/2+o(a^2)$, this proves (22).

Use the new $g_0$ in §3 and the new endpoint intervals for $C_h$. The extra local tests need not enter the definition of $\Delta_h$. They ensure (13) with the new count tolerance and still guarantee that at most $O(g_0)$ used factors occur in the gap in (16). The log cost in (16) is now $O_{C_0}(\log^2 D)=o(a^2)$. Formula (14) holds with $o(a^2)$ in the exponent by the same Euler product calculation. The comparison (15) still holds since $D e^{-g_0}\to0$.

Use the **first** moment comparison in (11) directly, and its second moment version on exceptional slots. In particular at $j=D$ the total number of trimmed pairs with $\Delta_{d_*}>M_{d_*}\exp(3a^2)$ is
$$
         \le t\exp(-3a^2+o(a^2)).
$$
Indeed $\mathbb E M_{d_*}=O(D+1)$ since $C_l\le 2^{N_l}$, and conditional Cauchy or the second moment in (11) bounds the first moment on the tail by $D^{O(1)}M_{d_*} e^{-3a^2}$. The polynomial and strip costs fit inside $o(a^2)$.

Fix any small $\epsilon>0$. If the restricted multiplicity exceeds $\exp(\kappa D-(\lambda-\epsilon)H)$ elsewhere, the maximizing $h$ satisfies
$$
         \log M_h=\log C_h-h\ge\kappa D-(\lambda-\epsilon/2)H,
$$
since $a^2=o(H)$. But $\log C_h\le\lambda N_h$. Thus for every contributing $k\in J_h$,
$$
 \lambda(N_h-k-h)
   \ge(\kappa-\lambda a/\sqrt D)(D-h)+(\epsilon/2)H-\lambda b_D
   \ge(\epsilon/3)H .
$$
On returning to $j=h+2g_0$, the Poisson tail in §4 now saves $\exp(-c_\epsilon a^2)$ uniformly for $h\le D$ by exponential Markov with parameter a small constant times $H/D$. The first moment of (11) costs only a polynomial. Summing gives $t\exp(-ID-c_\epsilon a^2+o(a^2))$, negligible relative to (22). To pass to the full multiplicity discard pairs where the latter exceeds the restricted one by a factor $\exp(2a^2)$. They cost at most $|\mathcal W|\exp(-2a^2)$ by summing over slots, with $|\mathcal W|\ll t$ by the harmonic upper estimate. This proves (23), in the sense of every fixed positive tolerance on the coefficient.

Finally list at each occupied row the atoms of probability at least $\exp(-R+\kappa D-(\lambda-\epsilon)H)$. Taking $C_0$ large, the high-count rows in these lists cost $O(t e^{-D})$ by the last argument of §4, since the lists have size $e^{O(D)}$ or less. Use (23) with coefficient tolerance $\epsilon/2$ on the rest. The $t e^{-R}$ row budget bounds the covered population there outside the exceptions by $t\exp(-\epsilon H/2)=o(|\mathcal E_a|)$. This proves (24). The argument does not cover fixed $a$, for which the strip and polynomial costs are not negligible on the probability scale.
