# Erdős #461 · Rising Sea XVIII

## Rigidity of pairs of normalized tables and a sharp reassignment bound

31 December 2026 · PR_Huang research series · Proposed proofs for independent review

The [problem](https://www.erdosproblems.com/461) asks if $f(n,t)\gg t$ uniformly. It remains **open here**. Section 12 proves a uniform linear bound under one explicit condition on high-prime agreement, without a normalization hypothesis. The integer $n\ge0$ can have arbitrary height. Write
$$
 L=\log t,\quad w_p=\log p/L,\quad s_i(n)=\prod_{p<t}p^{v_p(n+i)},\qquad
 f(n,t)=\#\{s_i(n):1\le i\le t\}.
$$
All probabilities and norms without a subscript are on uniform rows $1\le i\le t$. Each prime $p<t$ has phase $a_p=-n\bmod p$. Any such table comes from one integer by CRT. In particular two tables in this paper are compared **at the same row**. No independence of their starts, grids, blocks, or phases is assumed.

### 1. Main claims

Use first powers and split the table at $\sqrt t$. Put
$$
 X=\sum_{q\le\sqrt t}w_q1_{i\equiv a_q(q)},\qquad
 Y=\sum_{\sqrt t<p<t}w_p1_{i\equiv a_p(p)},\qquad
 B=\max(\{w_p:\sqrt t<p<t,\ i\equiv a_p(p)\}\cup\{0\}).
$$
The letters $p,q$ denote primes. A sequence is normalized if $X+Y\to1$ in probability. It collapses if $f/t\to0$. These conditions are different. Section 2 recalls why it suffices to rule out their conjunction.

**Theorem A (two tables).** Let $n,m$ give normalized tables at the same lengths. Use primes strictly below $t$ throughout. Set
$$
 C_{nm}=\mathbb E[(B_n-1/2)(B_m-1/2)],\qquad
 A_{nm}(\xi)=\sum_{\substack{t^\xi<p<t\\p\mid n-m}}\frac1p .
$$
Then
$$
 C_{nm}=\sum_{\substack{q\le\sqrt t\\q\mid n-m}}\frac{w_q^2}q+o(1),
 \qquad \operatorname{dist}(C_{nm},\{0,1/8\})=o(1).                   \tag{1}
$$
On a subsequence where $A_{nm}(\xi)$ stays bounded below by a positive constant for some fixed $0<\xi<1$, one has
$$
 \sum_{\substack{t^\epsilon<q\le\sqrt t\\q\nmid n-m}}\frac1q=o(1)
 \quad(0<\epsilon<1/2),\qquad
 \|B_n-B_m\|_2=o(1).                                                 \tag{2}
$$
In particular $C_{nm}\to1/8$. On a subsequence where $C_{nm}\to0$, agreement costs $o(1)$ reciprocal mass on **every** fixed positive power range, including above $\sqrt t$. The two alternatives may alternate with $t$. In (2) we do not assert equality of high prime names.

**Theorem B (actual labels).** Suppose in addition $n$ collapses and we are on the branch (2). Write
$$
 h=\sum_{\substack{\sqrt t<p<t\\ p\mid n-m}}\frac1p.
$$
For every fixed $c>0$,
$$
 \Pr(s_i(m)\ge ct)\le 1-\tfrac12(1-\log 2+h)+o(1),\qquad
 f(m,t)/t\le 1-\tfrac12(1-\log 2+h)+o(1).                           \tag{3}
$$
Consequently any normalized comparison sequence of lower density greater than $(1+\log2)/2$ has $C_{nm}\to0$. The same follows if the comparison labels have negligible lower tail at zero in units of $t$. The estimate also holds with the appropriate mass on each preselected subset of the common high primes, even a choice made from both completed tables, as detailed in §5.

**Theorem C (sharp envelope).** Given a normalized collapse, every change of phases and powers at primes $\le z=t^{o(1)}$, allowing arbitrary further changes of powers but keeping first powers above $z$, has
$$
 f_{\rm new}/t\le 1/2+o(1).                                           \tag{4}
$$
For a suitable moving $z=t^{o(1)}$, this upper bound is attained asymptotically by genuine integer starts. In particular, conditional on a normalized collapse, the **very same high table** has completions of vanishing density and of density $1/2+o(1)$, both saturating the high score. Section 6 extends the upper bound to a class of changes above $z$ and gives a cap test. No existence of a collapse is asserted.

Our starting points are the two-root sieve of [XII §10](https://github.com/RexHannes/Erdos-461-Proof-/blob/99feb67809183209f6598eddcd29d4f0a405c68d/docs/TERMINAL_SAMPLING_RS_XII.md), the reassignment problem of [IX](https://github.com/RexHannes/Erdos-461-Proof-/blob/f602ca3d85ee990d05ca3d1df10b4a03eff264ce/docs/ROUGH_PARTITION_RS_IX.md), and the high-prime score in the XVIII handoff. XII has a bounded-height affine comparison, so the number of large factors on a reference row is bounded except at one possible zero. Neither table in (1) has this property a priori. The key steps are uniform integrability at the square-root split, reversing which modulus is fixed in the second count, and a comparison on the rows where the exact high product is synchronized.

### 2. Reductions and saturation

A label $s$ occurs at most $1+t/s$ times by spacing. Hence collapse is equivalent to $s_i/t\to0$ in probability. For the converse, at most $ct$ different positive integers lie below $ct$. Also $\log s_i/L-(X+Y)\to0$ in probability. The mean of the extra log from powers $p^j\le t,\ j\ge2$ is bounded by $2\sum_{p\ {\rm prime},\ j\ge2}\log p/p^j<\infty$ (the sum is over primes and $j\ge2$). For each $p$ the first power exceeding $t$ hits at most one row, so we may discard a union of probability at most $\pi(t)/t$. We never bound the logarithms on that union.

**Selection from an arbitrary failure.** Here is the argument for the step we use from [McKenna, normalization appendix](https://github.com/mysticflounder/erdos-461-gap/blob/main/paper/normalization.tex), with $T$ the incoming length. Fix $0<\delta<1/8$ and an integer $k$ large enough to choose
$$
 1/2-2\delta<ka<kb<1/2-\delta,\qquad (2k+1)b<1.
$$
Use all $d$ made of $k$ distinct primes in $(T^a,T^b]$. Their reciprocal sum tends to $(\log(b/a))^k/k!$. Give each incidence $d\mid n+i$ mass $1/T$. The grid lengths $h_d=\lfloor(n+T)/d\rfloor-\lfloor n/d\rfloor$ are uniformly $(1+o(1))T/d$. If $N$ counts band hits on the row, the row multiplicity $M\le N^k$ has bounded $(2+1/k)$-moment. Expand the moment of $N$ of order $2k+1$, counting any distinct-prime product $r\le T$ with probability at most $2/r$.

The child integers are the consecutive $(n+i)/d$ on the grid, with labels cut off at $h_d$. The child label times $d$ divides $s_i(n)$ at cutoff $T$. Thus on a uniform incidence the child label divided by $h_d$ goes to zero in probability under incoming collapse, by the moment bound. The weighted mean of the child distinct-label densities tends to zero by the small-label counting argument above. Write $Z$ for the parent log radical up to $\sqrt T$ in units $\log T$, with bounded second moment by pair counting. On a grid let $Z'$ count the same primes in the child in the same units. Its grid mean is $1/2+o(1)$ uniformly, by rounding since $h_d\gg T^{1/2+\delta}$. We have $Z'\le Z$. The integral of $Z'$ on incidences above any $o(T)$ rows is $o(1)$ by Hölder applied to $M,Z$ and the indicator. With $b_d=\log h_d/\log T$ the positive excess $(Z'-b_d)_+$ thus integrates to $o(1)$, since the child label contains the primes in $Z'$. By the mean, the grid-weighted average deficit in units of $\log h_d$ is at most $4\delta+o(1)$. Choose a grid with the sum of that deficit and the child density at most this amount. Let $\delta$ decrease diagonally. The upper tail follows from collapse on the chosen grids, and the lower tail from the deficit. This proves the normalized reduction, without a quantitative gap theorem.

**Clipping.** By the prime sums $\mathbb E(X+Y)=1+o(1)$, so normalization implies $L^1$ convergence by nonnegativity. Two high hits outside $(\sqrt t,t^{1/2+\epsilon}]$ force an excess of at least $2\epsilon$. Hits inside this omitted band have probability $O(\epsilon)+o(1)$. Thus the event of multiple high hits is negligible and so is its entire incidence mass, by $L^1$ convergence. In particular
$$
 \mathbb E(Y-B)=o(1),\quad \mathbb EB=1/2+o(1),\quad
 \mathbb EB^2=3/8+o(1),\quad \Pr(B=0)=1-\log 2+o(1).
$$
Low pair counting gives $\mathbb EX^2=3/8+o(1)$ uniformly. Indeed the distinct prime products are at most $t$, and the sum of absolute rounding costs in the second moment is at most $(\sum_{q\le\sqrt t}w_q)^2/t=O(L^{-2})$. The bounded function $1-B$ differs from $X$ by $o(1)$ in $L^1$. The second moments match, so
$$
                    \|X-(1-B)\|_2=o(1).                             \tag{5}
$$
In particular $X^2$ is uniformly integrable. Apply (5) to both tables and expand the mixed low moment. For equal primes with differing phases the joint count vanishes. The correction $\sum w_q^2/q^2=o(1)$ and the remaining rounding costs give the formula for $C_{nm}$ in (1).

For clarity, fixing just the high phases, let $Z$ be the sum of squared high weights on the row, $\Delta_1=\mathbb E(Y-B)$, $\Delta_2=\mathbb E(Z-B^2)$, $\lambda=\sum_{q\le\sqrt t}w_q/q$. The handoff uses
$$
 S_t=\sum_{q\le\sqrt t}\frac{w_q}{q}
 \left(\mathbb EB-\min_{r\bmod q}q\,\mathbb E[B1_{i\equiv r(q)}]\right)
 -(1-\lambda)\Delta_1 .
$$
Expanding the loss as above, its lone low-phase dependent main term is $2\mathbb E BX$. Thus
$$
 \min_{a_{\rm low}}\mathbb E(B+X-1)^2+\Delta_2=1/4-2S_t+o(1)
$$
uniformly, and the separate minimizers of the displayed class means realize the same estimate. Indeed $\mathbb EZ\to3/8$ and $\mathbb EY\to1/2$ without normalization. Since $\Delta_1/2\le\Delta_2\le\Delta_1$, (5) and the reverse implication show that $S_t\to1/8$ is equivalent to admitting a normalized completion. Consequently (1) is a restriction directly on **pairs of high tables**, computable with both low halves hidden.


### 3. Two local counting facts

We give details to specify the sieve input and its uniformity. On an interval of length $H$ let each of some primes $3\le p\le z$ forbid one or two classes. Put $g_p$ equal to the number divided by $p$. The following estimates also apply to a progression whose step is invertible at all these primes.

* If $z\le H^{c_0}$ for a sufficiently small absolute $c_0$, the fraction avoiding all the classes is $\ll\prod(1-g_p)$.
* If $\log z=o(\log H)$ this is $(1+o(1))\prod(1-g_p)$.

Here is one elementary proof. Split into bands $z^{2^{-j-1}}<p\le z^{2^{-j}}$, $j\ge0$. In each nonempty band $\sum g_p\le C$ by Mertens, and its independent avoidance product is bounded below absolutely. Let $U_j$ be inclusion-exclusion through even order $2(r+j)$ in the forbidden indicators, $D_j$ the next elementary symmetric sum, and $I_j$ the actual avoidance indicator. Thus $0\le I_j\le U_j$ and $U_j-I_j\le D_j$. Sandwich $\prod I_j$ between $\prod U_j$ and $\prod U_j-\sum D_j\prod_{k\ne j}U_k$ in decreasing order. In the independent model the relative errors are $O(\sum_j C^{2(r+j)+1}/(2(r+j)+1)!)$ for $r$ sufficiently large, by multiplication and telescoping.

Every expanded product uses a squarefree modulus at most $z^{4r+6}$, by summing $(2(r+j)+1)2^{-j}$. Each modulus occurs at most once per expansion. Its rounding error is at most $2^{\omega(d)}/H$. Thus if $z^{4r+6}\le H^{1/2}$ the total error is $O(H^{-1/2}\log^2(2H))$, negligible against the avoidance product $\gg1/\log^2(2z)$ for $z\ge2$. Use first a large fixed $r$, or choose $r\to\infty$ slowly in the second case. Prime 2 can be kept separately.

**Near balance.** Cancel the common primes of the two row radicals, leaving $P,Q$ respectively. For any fixed $\delta,\lambda>0$ and $0\le v\le1$,
$$
 \Pr\big(PQ\le t^{1-\delta},\ |\log(P/Q)|\le vL,\
                        P^+(PQ)>t^\lambda\big)
       \ll_{\delta,\lambda} v+1/L .                                   \tag{6}
$$
Here $P^+$ is the greatest prime factor, with $P^+(1)=1$. This form of the XII estimate uses no special reference. Only disagreeing primes occur in $P,Q$. For a prescribed pair of disjoint squarefree products, the single prescribed class modulo $PQ$ has length at least $\tfrac12 t^\delta$. At each remaining disagreeing prime $3\le p\le t^\xi$, $\xi<\min(\lambda,c_0\delta/2)$, forbid both roots. The preceding upper estimate bounds the probability by
$$
 \frac{O(1)}{PQ}\prod_{\substack{3\le p\le t^\xi\\p\nmid(n-m)PQ}}(1-2/p).
$$
Single out a large prime on either side. Given all others, it has log in an interval of length $2vL$, so its reciprocal sum is $O_\lambda(v+1/L)$ by dyadic prime counting. Sum freely on the remainder. Each odd small disagreeing prime contributes $(1-2/p)+1/p+1/p=1$, and the large primes contribute at most $\prod_{t^\xi<p<t}(1+2/p)=O_\xi(1)$. This proves (6).

**Exchangeability at subpower primes.** Suppose $\log z=o(L)$, $z\ge2$, and the rows range over any progression in $[1,t]$ of length at least $t^\delta$ with step coprime to every $p\le z$. The law of the entire vector
$$
           \big(v_p(n+i),v_p(m+i)\big)_{p\le z}
$$
differs by $o(1)$ in total variation from the product over primes of the two valuations on **one common** uniform local residue (uniform modulo each prime power). This product law is invariant under swapping the two coordinates simultaneously. Locally the involution is $i\mapsto -n-m-i$.

For first powers, the expected log of the product of primes hitting either side is $O(1+\log z)$ in both laws by counting classes. Discard products above $t^{\delta/4}$ by Markov. For a remaining exact hit pattern the prescribed roots give one class of product modulus, leaving length $\gg t^{3\delta/4}$, and the rest is an avoidance test at one or two roots per prime. The second sieve estimate gives relative error $o(1)$ uniformly, hence $o(1)$ in total variation after summation. For powers, first prescribe the full residues at primes up to a fixed $P_0$ in range modulo their fixed $j$th powers, removing these primes from the sieve. This costs a fixed modulus, preserving the argument. The omitted tails on both sides have probability
$$
 \ll\sum_{p\le P_0}p^{-j}+\sum_{p>P_0}p^{-2}+O(z/t^\delta)
$$
by counting square or higher-power classes, also in the model. Send $P_0,j$ to infinity after the length limit. In particular, for the two low products the law of their exact ratio is asymptotically invariant under inversion. This is a total variation statement even at a moving threshold.


### 4. From a fragment of agreement to the whole low half

Write $C(i)$ for the common radical at the row. By normalization $\log(P/Q)=o_{\Pr}(L)$. On $C(i)\ge t^{1/2+\gamma}$, outside an exceptional population of probability $o(1)$ the original radicals are at most $t^{1+\gamma/2}$ each, hence $PQ\le t^{1-\gamma}$. From (6), first with fixed $v>0$ then sending $v$ down to zero, for fixed $\gamma,\lambda>0$,
$$
 \Pr\big(C(i)\ge t^{1/2+\gamma},\ P^+(PQ)>t^\lambda\big)=o(1).         \tag{7}
$$
We must show that product incidences cannot escape into this small population.

**First count.** On a subsequence with positive agreement mass at fixed powers, the measures putting mass $1/p$ at each such agreeing exponent have subsequential limits dominated by $dx/x$ on $[\xi,1]$ by Mertens. Choose a support point $x$ different from the endpoints and all $1/(2j)$, $j\ge1$. Take $k=\lfloor1/(2x)\rfloor+1$, and a narrow band $(l,r]$ about $x$ with
$$
             1/2<kl<kr<1 .
$$
For $k=2$ take $r<1/2$. For $k\ge3$ also take $(k+1)r<1$, possible because $x<1/(2(k-1))$. Use all products $d$ of $k$ distinct agreeing primes in the band. Their reciprocal mass stays bounded below, as repeated primes contribute $o(1)$ in the expanded power. The grid count $M(i)$ of such $d$ hitting the row is uniformly integrable.

* For $k=1$ it is bounded by $Y_n/l$, uniformly integrable by normalization.
* For $k=2$ it is bounded by $X_n^2/l^2$, uniformly integrable by (5).
* For $k\ge3$ the $(k+1)$st moment of the band count is bounded by expanding and applying CRT to products below $t$. Thus $M$ has bounded $(1+1/k)$-moment.

Take a fixed $0<u_0<(1-kr)/3$, and $0<\lambda<u_0$. On each $d$-grid count hits of the $n$-phases of disagreeing primes $t^\lambda<q\le t^{u_0}$. They do not divide $d$. The conditional mean count is their reciprocal mass plus $o(1)$ uniformly, and the second moment is bounded since $t^{2u_0}=o(t/d)$. Every such incidence is on (7), with $0<\gamma<kl-1/2$. That event has $o(1)$ mass under $d$-slot counting by uniform integrability of $M$. Cauchy on the slots forces the mean count to vanish. Hence the disagreement mass in this small band is $o(1)$.

**Reversed count.** Fix $0<\epsilon<1/4$, and use all disagreeing $q$ in $(t^\epsilon,t^{1/2-\epsilon}]$. Fix their $n$-grids first. Row multiplicity on these grids is uniformly integrable since it is bounded by $X_n/\epsilon$. Choose a new, fixed, large $k$ and a narrow band $0<l<r<u_0$ with
$$
            1/2<kl,\qquad (k+1)r<1/2+\epsilon .
$$
The first count implies that agreeing primes here have asymptotically full reciprocal mass. On **each** $q$-grid, the number of hitting products $d$ of $k$ distinct such primes has mean tending uniformly to $(\log(r/l))^k/k!>0$, and bounded $(1+1/k)$-moment. Products of $k+1$ primes are smaller than the grid length by a fixed power, and the grid step is invertible. Every counted pair lies on (7). The mass there under $q$-slot counting tends to zero. Hölder now gives $o(1)$ for the total pair count divided by $t$. Thus the $q$-mass itself is $o(1)$.

The remaining strip just below $1/2$ has reciprocal mass $O(\epsilon)+o(1)$. Send $\epsilon$ down to zero for each fixed lower endpoint. The subsequence argument works inside every subsequence with agreement mass bounded below. This proves the first assertion of (2). Primes below $t^\epsilon$ cost only $O(\epsilon^2)+o(1)$ in the weighted square sum in (1). It follows that $C_{nm}\to1/8$ and hence $\|B_n-B_m\|_2\to0$. Conversely any positive lower bound on $C_{nm}$ forces a positive agreement mass on a fixed power band by (1). This proves Theorem A.

The order matters. For $q$ approaching $\sqrt t$, the elementary pair bound for two $q$'s on the first $d$-grid is unavailable. Reversing the grids replaces that pair bound by one extra small prime on a longer grid.


### 5. An absolute comparison on synchronized rows

Assume (2). Diagonal selection gives $z=t^{o(1)}$ tending to infinity such that the disagreeing low primes above $z$ have reciprocal mass $o(1)$. Hits cost $o(1)$ in ordinary probability, including the rounding. Squares above $z$ likewise cost $o(1)$ by $\sum_{p>z}p^{-2}+\pi(t)/t$. Also the two no-high-hit events differ by $o(1)$ in probability, since at a discrepancy $|B_n-B_m|>1/2$.

Let $E$ be the union of the no-high-hit event of $n$ and hits of any chosen subfamily of the high primes with equal phases. Write $h'$ for its harmonic mass. Up to $o(t)$ rows, the actual high products agree on $E$, since multiple hits of either table are negligible. Write $T_z$ for the paired valuation vector in §3 and $\mu_z$ for the product law there. For every event $A$ of that vector,
$$
 \Pr(E,\ T_z\in A)=\Pr(E)\mu_z(A)+o(1),\qquad
 \Pr(E)=1-\log 2+h'+o(1) .                                         \tag{8}
$$
The result is uniform in $A$ and the subfamily. It also holds for either piece alone with its own mass.

Indeed any subunion of high hits of $n$ can be integrated by adding its progressions with total error bounded by the multiple-hit incidence mass $o(1)$. The primes $p>t^{1-\delta}$ cost $O(\delta)+o(1)$. For the others apply the exchangeability estimate on each progression of length at least $t^\delta/2$ and step $p>z$. Sum and then send $\delta$ down to zero. Subtract from the whole interval for the no-hit event. This allows all choices of a subfamily of primes, with each selected progression taken in full. It does not allow arbitrary trimming inside progressions.

On $E$ outside a further negligible population, $s_i(m)/s_i(n)$ equals the ratio obtained from $T_z$. Thus the two finite measures on $E$ given by this full ratio and its inverse differ in total variation by $o(1)$. In particular
$$
 \Pr(E,\ s_i(m)>s_i(n))\le\tfrac12\Pr(E)+o(1).                       \tag{9}
$$
With collapse of $n$, replace the strict comparison by $s_i(m)\ge ct$ for any fixed $c>0$, paying $o(1)$. Charge all rows outside $E$ in full. This proves (3) for the full common subfamily after also using $f(m,t)\le ct+\#\{s_i(m)\ge ct\}$ and sending $c$ down to zero. The proof gives the same ordered comparison with a moving threshold $ct$ whenever the upper tail for $n$ there tends to zero. Rows with different high prime names are paid at full cost even though the log weights are close.

**Rational application.** Let $A/b$ be reduced, $1\le b=t^{o(1)}$, $|A|\le t^{1+o(1)}$. Give the comparison table the roots of $F(i)=A+bi$ at all primes not dividing $b$, arbitrarily filling the rest. This reference is normalized. Off a possible zero, its log radical from primes not dividing $b$ is bounded by $\log|F(i)|\le (1+o(1))L$, and the mean in units of $L$ tends to one by counting roots. The lost primes divide $b$, and discarding the zero costs at most $\sum_{p<t}w_p/t=O(1/L)$ in that mean. Extra hits from slope primes have weight at most $\log b/L=o(1)$.

For completeness its radical in units of $t$ has negligible lower tail at zero. Put $E_0=1+b+|A|/t=t^{o(1)}$. If a prime $\ge t$ divides a nonzero $F(i)$, write $|F(i)|=kp$, $1\le k\le E_0$. A direct sum over $k$ would require uniform counts of primes in residue classes. Instead observe that on such a row the radical from primes $<t$ is at most $E_0$, so normalization already makes these rows negligible. Away from them the extra log from powers in $|F(i)|$ is tight by the same argument as in §2, counting one root at each prime power coprime to $b$. Finally $\#\{i:|F(i)|\le ct\}\le2ct+1$. This proves the lower-tail claim for the radical, hence also for every full completion. By Theorems A and B, a normalized collapse satisfies
$$
 \sum_{\substack{t^\xi<p<t\\ p\mid bn-A}}p^{-1}=o(1)
 \quad\text{for every fixed }\xi>0.                                 \tag{10}
$$
This verifies the needed rational exclusion in the normalized case independently of the unrestricted propagation in XII. It also proves zero high covariance against every such moving affine reference.


### 6. Sharp envelope and the role of entropy

For the upper bound in (4), changes above $z$ in powers alone cost $o(t)$ rows for $z\to\infty$, so (9) applies on the whole space. The same proof permits first-power changes on a further set of reciprocal mass $o(1)$. Enlarging a bounded $z$ slowly is harmless. In fact this upper bound for subpower changes only uses collapse. The ratio comparison here uses §3 on the original interval with no conditioning on high hits.

Here is a useful stronger version of the attainment statement. Write $D_i=\log(t/s_i(n))$. Choose $v=o(L)$ with $v\to\infty$ and $D_i=o_{\Pr}(v)$, possible by normalization. Change phases only up to $e^v$. Suppose that in each fixed band $(e^{\epsilon v},e^v]$, $0<\epsilon<1$, the **unchanged** first-power phases have reciprocal mass $o(1)$. Then for every fixed $c>0$
$$
 \Pr(s_i(m)>ct)\to 1/2,\qquad f(m,t)/t\to1/2 .                        \tag{11}
$$
This holds for every deterministic reassignment meeting the condition. Higher powers may be arbitrary.

To prove it, work with the log ratio of the two radicals. The change in log ratio caused by restoring all powers is $O_{\Pr}(1)$ by §2. The independent model of §3 gives a sum of independent symmetric variables at disagreeing primes, taking values $\pm\log p$ with probabilities $1/p$ each and zero otherwise. Outside the low range the radicals agree. For any fixed $\epsilon$ the chance of no nonzero term in the displayed band is $\epsilon^2+o(1)$ by the product and Mertens. The chance that there is one and the sum lies in $[-\eta v,\eta v]$ is $O((\eta+1/v)/\epsilon)$: sum over one such term, first fixing the distribution of the sum of all others. More explicitly the law of that other sum on the required interval is bounded by $(1-2/p)^{-1}$ times the probability for the **full** sum on the same translated interval, by using the zero atom. Thus integrate against one common law and use the reciprocal prime sum over any log interval of length $2\eta v$ in the band. Send $\eta$ and then $\epsilon$ to zero. The sum has asymptotically equal signs with negligible central mass on the scale of the actual deficit. No independence of $D_i$ and the ratio is used. This proves the first limit in (11). Labels above $t$ are singletons, and labels up to $ct$ contribute at most $ct$ distinct values. The second limit follows. Equation (11) covers in particular switching every phase through $e^v$.

**An interpolation with a fixed high table.** Choose $r\to\infty$ with $r=o_{\Pr}(D_i)$, meaning $\Pr(D_i\le Cr)\to0$ for every fixed $C$. Every reassignment below $e^r$ keeps collapse, since the new low log is $O_{\Pr}(r)$ by the prime mean and the powers estimate. Start by arbitrarily reassigning those primes. Then change primes in $(e^r,e^v]$ one at a time to different phases. Changing a single prime $p$ can affect at most $2(t/p+1)$ rows in the **truncated** table when the other truncated residues are held fixed. This is an exact table operation, since for purposes of counting labels we can truncate each valuation at the first power exceeding $t$. Such a power has at most one hit, so the truncation preserves the partition. The untruncated values at other primes can change at their isolated extreme rows. All chosen residues at the truncated powers are realized simultaneously by CRT. Formula (11) applies at the other endpoint. Thus every limiting density in $[0,1/2]$ is realized with the same high phases, whereas higher densities are impossible under these changes. All interpolants are normalized by the low prime mean.

We next give a joint version in which a large set of simultaneous reuse tests also survives. This part can be proved without the analytic supply input of [XVII](https://github.com/RexHannes/Erdos-461-Proof-/blob/6404dfd41fe6c9297dbdea1fd6bfd193a105eacc/docs/PRIME_EXCHANGES_RS_XVII.md).


### 7. A simultaneous obstruction to scalar caps

Fix $0<a<b,\eta>0$ and $u_0\to\infty$ with $u_0\le U$. Assume a normalized collapse and
$$
 \Pr(D_i\le C U)\to0\quad\text{for each fixed }C>0.                   \tag{12}
$$
Such envelopes exist by diagonal selection. An externally specified $U$ must satisfy (12) for this application. Choose $r,v$ with $U=o(r)$, $r=o_{\Pr}(D_i)$, $D_i=o_{\Pr}(v)$, $v=o(L)$. Fix $0<\epsilon<\kappa=2\log 2-1$. Let $M_i(u)$ count **all** squarefree $d\mid n_{\rm new}+i$ with
$$
       au<\log(t/d)\le bu,\qquad P^-(d)>e^{\eta u}.
$$

**Theorem D.** For every $\theta\in[0,1/2]$ there are new normalized starts of limiting density $\theta$, with all phases above $e^v$ unchanged, such that
$$
 \sup_{u_0\le u\le U}\frac1t\sum_i
 \min\{M_i(u),\ (r/(\eta u))^{\kappa-\epsilon}\}=o(1).                \tag{13}
$$
At every one of these scales there are $\gg t$ distinct pairs $(d,i)$ for which the child radical below its grid length exceeds $t/d$. For any finite set of target densities, the new tables can share all assignments through $e^r$. This is conditional on the starting collapse.

**Counting directions.** Uniformly for $w\to\infty,\ w=o(L)$ and fixed $0<A<B,\lambda>0$, the squarefree directions with $Aw<\log(t/d)\le Bw$, $P^-(d)>e^{\lambda w}$ have harmonic mass $\asymp1$. For bounded positive weights,
$$
 \sum_d \frac1d\prod_{p\mid d} b_p\ll\frac wL
                    \prod_{e^{\lambda w}<p<t}(1+b_p/p).             \tag{14}
$$
Insert $\log d/L\asymp1$, remove a prime, and sum its weight $\log p/p$ over the residual window of log width $(B-A)w$, giving $O(w)$ by Mertens. Sum freely over the remaining squarefree factor. For the unweighted lower bound use remaining products of primes from $e^{\lambda w}$ through $t^{1/10}$, keeping products $\le t^{1/3}$. Their reciprocal sum is $\gg L/w$ by the Euler product and Markov, since the mean log is at most $L/10+O(1)$. Insert the unique prime above $\sqrt t$ in the required window. Its reciprocal sum is $\gg w/L$ by the log-weighted Mertens estimate. Grid counts are $t/d+O(1)$, with uniformly vanishing relative error.


**Uniform cap.** Freeze any table above $e^r$. Randomize the phases at $e^{c u_0}<p\le e^r$ independently and uniformly for sufficiently small fixed $c>0$. For $u'\le u\le 2u'$ enlarge the family by using $(A,B,\lambda)=(a,2b,\eta)$ at $w=u'$. Let $G=\log(r/(\eta u'))$ and $N_i$ count hits in $(e^{\eta u'},e^r]$. For fixed $0<x<1$,
$$
 \mathbb E_{\rm rand}\sum_{\text{enlarged slots }(d,i)} x^{N_i}
                    \ll t\exp(2(x-1)G).                            \tag{15}
$$
Separate $d$ into its frozen and randomized factors. The frozen grid has length $(1+o(1))t$ divided by its factor. On a given row averaging gives a factor $\prod(1+(x-1)/p)$ over the band, and each randomized prime dividing $d$ contributes $x/[p(1+(x-1)/p)]$ in addition. Apply (14) with $b_p=x/(1+(x-1)/p)$ on the band and 1 elsewhere. Mertens gives the other exponential. This uses no independence between rows.

Choose $\delta>0$ small with $I(2-\delta)>\kappa-\epsilon$, where $I(x)=x\log x-x+1$. Below $N_i=(2-\delta)G$ the expected slot count is $O(te^{-c_\delta G})$ by (15) with $x$ just below 1. At or above that threshold the expected **ordinary** row count is $O(t e^{-I(2-\delta)G})$ by exponential Markov for independent hits at one row. Charge those rows at the largest cap on the interval. Sum over $u'=2^j u_0\le U$. The error is a geometric sum tending to zero since $r/U\to\infty$. This proves (13) in probability, uniformly in all frozen choices.

**Simultaneous real successes.** Use geometric windows $u'\le u\le \rho u'$ with $1<\rho<b/a$ fixed, taking directions from the common family $(A,B,\lambda)=(\rho a,b,\rho \eta)$ at $w=u'$. Choose $c<c_0<c_1<\min(\eta,a)$ and a fixed integer $k$ with $kc_0>\rho b$. Require at least $k$ hits from $(e^{c_0u'},e^{c_1u'}]$. These primes are coprime to $d$ and below the true grid length $h_d=\lfloor(n_{\rm new}+t)/d\rfloor-\lfloor n_{\rm new}/d\rfloor$. They guarantee the strict child overshoot for every scale in this window. The corresponding parent label is a singleton.

Condition on all primes outside this mark band for this window only. The expected marked count is $\gg t$, since the hit count on a fixed row converges to Poisson of mean $\log(c_1/c_0)$ by independent Bernoulli sampling. Changing one marking prime $p$ touches at most $2(h_d/p+1)$ rows per grid, by invertibility. Thus the marked count in units of $t$ changes by $O(1/p)$ using (14) and $h_d\gg p$. The variance is $O(\sum_{p>e^{c_0u'}}p^{-2})=O(e^{-c_0u'})$ by the independent-coordinate variance inequality. Chebyshev and summation over the windows suffice.

**Choosing the density before revealing the bottom.** Use a deterministic path above $e^r$ which changes every prime in $(e^r,e^v]$ successively from the original phase to a different one. Keep the lower random assignments coupled, with each truncated prime-power lift a fixed function of its own phase. At the beginning the limiting density is zero uniformly over all lower assignments. At the end it is $1/2$ uniformly by (11), since $r=o(v)$. Choose one path index per target by interpolation of the **expected** density. Each step changes it by at most $2(e^{-r}+1/t)$. The variance of the actual density at each chosen index is $O(\sum_{p>e^{cu_0}}p^{-2})=o(1)$ by the same bounded differences calculation as for marks. All indices are fixed before sampling. Hence all the asserted tests hold simultaneously with errors tending to zero for any fixed finite target set, proving existence by CRT. Taking successively finer fixed meshes and then a diagonal sequence gives one common bottom assignment with vanishing approximation error for every target. This makes no assertion of uniform success over the entire interpolation path.


### 8. Inverse theorem at every high-prime scale

There is an arithmetic way to use the ordinary rows instead of a scalar cap. We prove the following restriction with no hypothesis about the residue assignment below $\sqrt t$. Write $E=\max(B,|A|/t)$ for a reduced fraction $A/B$, $B>0$. In §§8–11 the letter $B$ in a fraction denotes its denominator, not the clipped high statistic.

**Theorem E.** Suppose the table is normalized. For fixed $0<\tau<1/50$, $0<\sigma\le\tau$ and fixed $C\ge2$, take disjoint dyads $[P,2P)$ with
$$
 t^{1/2+2\tau}\le P\le t^{1-2\tau}.
$$
For some $\chi=\chi(\tau,\sigma,C)>0$, on each dyad take an arbitrary list of at most $t^\chi$ reduced fractions satisfying
$$
  t^\sigma\le E,\qquad B\le t^{1-\sigma},\qquad |A|\le t^C.            \tag{16}
$$
The union of primes captured by these lists, meaning $A+B a_p\equiv0\bmod p$ for a listed fraction on its dyad, has reciprocal mass $o(1)$. The lists may be chosen after seeing the complete table.

In particular for **any** fixed $\eta>0$, one fraction with $E\ge t^\eta$, $B\le t^{1-\eta}$, $|A|\le t^C$ captures only $o(1)$ mass in the entire high range. Use the dyads inside the trimmed range, send $t$ to infinity, and then $\tau$ to zero. On a normalized collapse the lower bound on $E$ can be removed for one fraction, by (10) on subsequences where $\log E/L\to0$. The same conclusions for a saturating high table use its normalized completion, with (10) requiring collapse or the corresponding separate rational exclusion.

The proof uses terminal fourth moments, smooth Fourier sampling on the actual congruence, and repeated differencing. In the last step a single prime is retained when possible. A real oscillation replaces that prime in the remaining large-numerator case. The external exponential-sum input is the [Weil bound for rational sums, Polymath, Lemma 4.2](https://msp.org/ant/2014/8-9/ant-v8-n9-p.pdf#page=72). The specific form needed appears in §10.

#### 8.1. A fixed fourth-moment test

Write $H=t/P$. Fix a large integer $m$, $d=.052/m$, $\varepsilon=8d$, and take prime bands of log to base $H$ in
$$
       ((1+\varepsilon)/4+(j-1)d,\ (1+\varepsilon)/4+jd],
       \quad -m\le j\le m.
$$
The small constant $\varepsilon$ will be chosen after all power savings, with $\varepsilon<\sigma/100$. Remove primes dividing $B$. This costs $o(1)$ in each band since all used primes exceed $H^{.19}\ge t^{.38\tau}$. The reciprocal masses $\mu_j$ stay bounded above and away from zero for fixed $m$. The largest prime is below $H^{.31}$. Any three multiply to at most $H^{.91}$ and any five from the lowest band to at most $H^{.995}$ for large $m$. Products of four, with index sum in $\{-2,-1,0\}$, lie in
$$
                      (H^{1+2d},R],\qquad R=H^{1+\varepsilon}.
$$

On $h=\lfloor H/32\rfloor$ consecutive indices choose one hit class for every retained prime and let $N_j$ count band hits. Suppose for every tested index multiset, with multiplicities $u_j$, the factorial moments satisfy
$$
         \mathbb E\prod_j (N_j)_{u_j}=\prod_j\mu_j^{u_j}+o(1),          \tag{17}
$$
where $(x)_k=x(x-1)\cdots(x-k+1)$. A fixed positive fraction of indices must then have at least one tested quadruple.

For clarity, suppose their union $S$ has vanishing fraction along a sequence. Write $A_j=N_j/\mu_j$ and use the pairs
$$
 B_0=A_0^2,\quad B_j=A_j A_{-j},\quad C_j=A_{j-1}A_{-j}\quad(1\le j\le m).
$$
Third moments are bounded by direct CRT, as is the fifth at $-m$. Each pair $U=A_j A_l$ has $\|1_S U\|_2^2=1+o(1)$: the difference from the normalized factorial version of $U^2$ is bounded by $O_m(U(A_j+A_l))$, and $\|1_S A_j\|_2=o(1)$ by the third moment. Apply Cauchy and solve the resulting quadratic bound. Every two pairs have inner product on $S$ at least $1-o(1)$ by (17), so $\|1_S(U-B_0)\|_2=o(1)$. Tilt by $1_S B_0^2$ normalized to mean one. Then $U/B_0\to1$ in tilted probability. Telescope $C_j/B_{j-1}=A_{-j}/A_{1-j}$ on their common positive event to get $A_{-m}/A_0\to1$. Its tilted fourth moment is at most $\mathbb E[1_S A_{-m}^4]/\mathbb E[1_S B_0^2]=o(1)$ by the fifth moment. This contradiction proves the assertion, uniformly as the errors tend to zero.

#### 8.2. Sampling the linked positions

Fix a fraction in (16), and put $T=A+Bt/2$. The sampling variables $p,x$ always satisfy
$$
        (p,B)=1,\qquad px\equiv A\pmod B,\qquad
        |x-T/p|<BH/16.
$$
For a captured prime $p\in[P,2P)$ and each such $x$, the rows
$$
                 i=(p(x+Bl)-A)/B,\qquad 1\le l\le h                 \tag{18}
$$
are distinct integers in $[1,t]$ hit by $p$. The low prime $q$ requires $x+Bl\equiv (A+B a_q)\overline p_q\bmod q$. Extend the inverse by zero at multiples of $q$ for auxiliary sampling on composite abscissae. For a tested tuple of four distinct primes, let $r$ be their product and $b_r\le24$ its ordered multiplicity in this test. The main term of (17) is $\sum b_r/r+o(1)$, since repetitions in the expanded product of the $\mu_j$ cost $o(1)$.

Take smooth nonnegative $V,W$ supported in $(1/2,3)$ and $(-1/16,1/16)$ and at least one on $[1,2]$ and $[-1/32,1/32]$, respectively. Use the positive measure
$$
 \mathcal A(F)=\frac1{PH}\sum_{p\ge1,\ (p,B)=1}V(p/P)
 \sum_{x\equiv A\overline p\ (B)}W\left(\frac{x-T/p}{BH}\right)F(p,x).
$$
Here $p$ ranges over integers. Total mass is bounded. Each captured prime admits $\gg H$ choices of $x$ with weight at least one before normalization. We will bound the mean square of the discrepancy in each factorial test by a fixed negative power of $t$.


### 9. The frequencies that survive the congruence

Let $e(x)=\exp(2\pi i x)$. Expand the difference of the unnormalized count and $h\sum b_r/r$ in the $x$ variable:
$$
       \sum_{\theta\ne0} c_\theta
            e\big(\theta(x-C'\overline p)\big),                    \tag{19}
$$
where the vector $C'\overline p$ has $q$ coordinate $(A+B a_q)\overline p_q$. Each reduced frequency has denominator dividing some $r\le R$. Its evaluation needs only the coordinates for primes in that denominator. The coefficients after merging are independent of $p$ and satisfy
$$
       \sum|c_\theta|\ll R\log(2R),\qquad
       \sum|c_\theta|^2\ll R\log^2(2R).
$$
Indeed each $r$ costs at most $24r^{-1}\sum_{a=1}^{r-1}\min(h,1/(2\|Ba/r\|))\ll\log(2r)$ in the first sum since $(B,r)=1$. The second sum is a full-period variance by Parseval. For $r,s$ with $g=(r,s)$, condition on $x\bmod g$. The two counts are then independent and their conditional means differ from the unconditional means by at most $g/r,g/s$ by rounding on one class modulo $g$. Sum $O(\sum_{g\le R}g^2(\sum_{g\mid r,\ r\le R}1/r)^2)$.

Split frequencies into classes by their components on nonmatching primes, those for which $A+B a_q\ne0\bmod q$. In the square, for a frequency difference $\theta$ across classes, the periodic factor $e(-\theta C'\overline p)$ has a nonempty squarefree modulus $d'$ of at most eight nonmatching primes, $d'\le R^2$, $(B,d')=1$, with every local coefficient nonzero. Within a class that factor is 1.

**Within classes at moderate heights.** For $E\le t^{1-\sigma/2}$ the marginal at each integer $x$ is $O((1+P/E)/(PH))$. The congruence fixes $p\bmod B$ and if $E>2B$, $|T|\gg Et$ restricts $p$ to an interval of length $O(BP/E)$ by the derivative of $T/p$. All $|x|\ll EH$. Within each class we have a nonnegative square in $x$. Distinct frequencies have circular spacing at least $R^{-2}$. Summing the geometric progression bound over neighbors and using $2|ab|\le |a|^2+|b|^2$ bounds the total within classes after dividing by $h^2$ by
$$
 \ll\log^3(2t)(1+E/P)(H^{-1+\varepsilon}+H^{3\varepsilon}/E).
$$
Indeed the unnormalized row sum on $|x|\ll EH$ is $O(EH+R^2\log(2R))$. The displayed bound saves a power by (16), including its rounding term $EH^\varepsilon/t$.

**Within classes at large heights.** For $E>t^{1-\sigma/2}$ first discard pairs with $\|B\theta\|\le H^{-1}t^{-\sigma/10}$ where $\theta$ is their difference, including zero. Multiplying the original frequencies by $B$ preserves distinctness and the spacing lower bound since all denominators are coprime to $B$. There are $O(1+R^2 H^{-1}t^{-\sigma/10})$ neighbors per frequency. The absolute cost after division by $h^2$ is
$$
            \ll(1+R^2 H^{-1}t^{-\sigma/10})R\log^2(2R)/H^2,
$$
again saving a power. The other pairs are treated along with the across-class terms.

**Poisson summation.** For a remaining difference $\theta$, Poisson summation in $x$ on its prescribed progression transforms the phase $e(\theta x)$ with its weight and $1/H$ normalization to
$$
 \sum_{j\in\mathbb Z}\widehat W(H(j-B\theta))\,
 e\left(\frac{jA\overline p}{B}+\frac{(B\theta-j)T}{Bp}\right),
 \qquad \widehat W(y)=\int W(u)e(-yu)\,du .
$$
This follows also by a Fourier series in the starting residue of that progression. Discard $H|j-B\theta|>t^{\sigma/100}$ at cost $O(t^{-10})$ per difference by smooth decay. The absolute sum of the remaining transform weights is $O(1)$. For a fixed term the reduced denominator and real phase parameter are
$$
 b_0=B/(j,B),\qquad \omega=(B\theta-j)T/(BP).
$$
We have $|\omega|\le t^{C+1}$. If $d'=1$ (within a class), this term is only needed at large heights after the near-diagonal removal. There
$$
             |\omega|\gg t^{-\sigma/10} E/B\ge t^{2\sigma/5}.         \tag{20}
$$
This is where the size of the numerator enters the argument.


### 10. Differencing with a retained prime

We claim a bound $O(t^{-c_*})$ for the normalized sum over $p$ for each retained term, for some $c_*>0$ depending only on $\sigma,\tau,C$, independent of $m$ and $\varepsilon<\sigma/100$. The factors besides $V(p/P)$ and $e(\omega P/p)$ are
$$
 1_{(p,B)=1}\ e\left(jA\overline p/B\right)
                     e(-\theta C'\overline p).
$$
The first exponential decomposes into reciprocal phases modulo the exact prime powers in $b_0$, with unit coefficients. Define each local inverse by zero on nonunits even in this prime-power decomposition, and expand the initial coprimality condition separately as $\sum_{s\mid(p,B)}\mu(s)$. This extension is valid because it agrees on units. The sum of terms with $s>t^{\sigma/1000}$ costs $O(t^{-\sigma/1000+o(1)})$ by the divisor bound and counting multiples, including the $O(1/P)$ rounding per divisor. Otherwise write $p=sk$, $X=P/s$, and drop the local phases at primes dividing $s$ since they are constant. The normalizing factor $1/P$ is at most $1/X$. Let $b'$ be the product of the remaining prime powers from $b_0$. The nonmatching primes in $d'$ all remain.

Set $D_0=P t^{-\sigma/10}$. If $b'$ has a prime $r>D_0$, retain that prime. It is unique and occurs to the first power since $D_0^2>t$ and $b'\le t^{1-\sigma}$. Otherwise, if $d'>1$, retain any one of its primes $r$. In either case
$$
       t^{.38\tau}<r\le t^{1-\sigma},\qquad r\nmid s .
$$
If neither applies retain no prime, a case treated in §11. Factor the remaining modulus into batches $D_j\le D_0$, allowing repeated prime factors in different batches. There are at most ten batches. Indeed all its prime factors are $\le D_0$, the total product is $\le t^2$ since $b'd'\le B R^2$, and greedy consecutive batches have adjacent products $>D_0>t^{1/2}$.

Use the following elementary shift estimate repeatedly. For $|a(k)|\ll1$ supported in $[X/2,3X]$ and $1\le D M\le X$,
$$
 \left|\frac1X\sum_k a(k)\right|^2
 \ll M^{-1}+\frac1M\sum_{h=1}^{M}
       \left|\frac1X\sum_k a(k+Dh)\overline{a(k)}\right|.             \tag{21}
$$
Average $M$ translations of the whole sum, apply Cauchy on their combined support and expand. Each subsequent product of translates is still supported inside the original interval. If the final normalized correlations are power-small off a power-small proportion of shift tuples and each $M$ is power-large, repeated Cauchy or Jensen in (21) yields a power saving for any bounded number of steps.


**Why the batches work for prime powers.** Each correlation takes an additive difference in the phase. At a local factor modulo $\ell^a$ other than the retained prime, commute all shifts divisible by $\ell$ to the front. On nonunits these first differences vanish. On units the iterated difference of the reciprocal is divisible in the local ring by the product of the $\ell$-divisible shifts. Indeed a difference of an integral rational function with unit denominators at unit translates has numerator divisible by the shift after cross multiplication. Factor it out and iterate. The product contains $\ell^a$ by construction. Subsequent differences preserve zero. Thus all these phases disappear, with no squarefree assumption on $B$.

**With a retained prime.** Apply (21) with each batch as step and $M=\lfloor t^{\sigma/100}\rfloor$, followed by $J=\lceil 10(C+2)\rceil$ steps with $D=1$ and the same $M$. All shifts are admissible. The final smooth factor has bounded variation in the rescaled variable $u=k/X$. The last $J$ differences applied to $\omega/u$ and its derivative give bounds $O_J(|\omega|(M/X)^J)$ on the joint support by repeated integration, and the other boundedly many differences cost at most a constant factor. The smooth cutoffs also have bounded variation.

The subset sums of the shifts are distinct modulo $r$ except for $O_C(1/M)$ of the tuples. For a collision fix every variable except one having coefficient $\pm D$ in the difference. That coefficient is invertible modulo $r$ and $M<r$. The union has boundedly many tests. For a good tuple the remaining periodic phase is a sum of translated simple reciprocal terms with nonzero coefficients and distinct poles modulo $r$. All complete additive twists have size $O_C(\sqrt r)$ by the rational Weil bound cited in §8. Indeed even after adding a linear term a simple pole rules out an Artin–Schreier difference plus a constant. The assigned values at poles cost $O_C(1)$. Completing a partial interval by finite Fourier expansion and using summation by parts with the smooth factor bounds the normalized sum by
$$
               O_C(r^{-1/2}+\sqrt r\log(2r)/X).
$$
This saves a fixed power at both ends of the range of $r$. This proves the claim whenever a prime is retained.


### 11. Large real oscillation and conclusion of Theorem E

Without a retained prime we have $d'=1$ and (20). In the batch steps use $M_j=\lfloor X/(100D_j)\rfloor$, which is power-large. Discard the shifts $e_j=D_jh_j/X<t^{-\sigma/1000}$ in rescaled units, a proportion $O(t^{-\sigma/1000})$ per step. All modular components have disappeared. The remaining phase in $u=k/X$ is the iterated forward difference of $\omega/u$ with shifts $e_j$. Put $Z=|\omega|\prod_j e_j$. Then $t^{\sigma/4}\le Z\le t^{C+1}$ eventually.

Use $J=\lceil10(C+2)\rceil$ further steps of size one with
$$
              M=\left\lfloor X(t^{\sigma/20}/Z)^{1/J}\right\rfloor.
$$
This choice may depend on the previous shifts. It is $\le X$ and power-large uniformly since $Z^{1/J}\le t^{1/10}$. Discard $h<Mt^{-\sigma/(100J)}$ in each step. The size parameter after multiplying by all additional shifts $h/X$ lies between $t^{\sigma/30}$ and $t^{\sigma/20}$ for large $t$. The derivative of the final phase on the joint support has magnitude comparable to that parameter and constant sign, and its second derivative has constant sign. This follows from the integral representation of successive positive differences of $1/u$ on $[1/2,3]$. If the joint support is empty the sum vanishes. Otherwise the smooth weight has bounded variation, and the first derivative estimate by integration by parts gives an integral $O_C(t^{-\sigma/30})$. The error in the normalized Riemann sum is $O_C((1+t^{\sigma/20})/X)$ by total variation. All discarded proportions and all $1/M$ terms in (21) save fixed powers. This proves the claimed estimate also in the last case. Summing over the $t^{o(1)}$ possible $s$ and absorbing smooth Fourier tails leaves a saving $t^{-c_*}$ after decreasing $c_*$.

**Order of choices.** Take $\varepsilon=8(.052/m)$ small enough that $2\varepsilon<c_*/2$ as well as the earlier restrictions. The remaining pairs of frequencies in §9 cost at most
$$
    O\left(t^{-c_*}h^{-2}\left(\sum |c_\theta|\right)^2\right)
    \ll t^{-c_*}H^{2\varepsilon}\log^2(2t).
$$
Together with the within-class estimates this proves a mean square $O(t^{-\zeta})$ for some fixed $\zeta>0$ for each test, centered at its distinct-prime sum. The number of tests is fixed. Markov at tolerance $t^{-\zeta/4}$ and the $\gg H$ allowed shifts per captured prime leave $O(Pt^{-\zeta/2})$ captured primes per fraction without a single shift good for every test. Take $\chi<\zeta/4$ and sum the exceptional reciprocal costs over the lists and $O(\log t)$ dyads.

For every remaining captured prime use just one good shift and one fraction. Section 8.1 gives $\gg H$ distinct rows with a tested quadruple. Each row has normalized log radical at least
$$
             (\log P+(1+2d)\log H)/L\ge 1+4d\tau .
$$
On this exceptional set the entire log radical has integral $o(1)$ in normalized units by $L^1$ convergence. It pays at least $1/2$ per distinct high-prime incidence, even on rows hit by many of the captured primes. Thus $\sum H=o(t)$ over those primes and their reciprocal mass is $o(1)$. This finishes the proposed proof.

### 12. A uniform linear bound for a class of arbitrary-height starts

The restriction to normalized tables can actually be removed for a **single** rational. There is a useful quantitative implication in the original problem.

**Theorem F.** Fix $C\ge2$, $0<\eta<1$ and $\gamma>0$. There is $c=c(C,\eta,\gamma)>0$ such that for every sufficiently large integer $t$ and every $n\ge0$,
$$
 \left.
 \begin{gathered}
 (A,B)=1,\quad 1\le B\le t^{1-\eta},\quad |A|\le t^C,\\
 \displaystyle\sum_{\substack{\sqrt t<p<t\\ p\mid Bn-A}}\frac1p\ge\gamma
 \end{gathered}\right\}
 \quad\Longrightarrow\quad f(n,t)\ge c t.                          \tag{22}
$$
No constraint is imposed on the phases at the remaining primes, on higher lifts, or on the height of $n$. The same assertion holds for a bounded global list with a constant depending also on its length. This theorem imposes a genuine restriction on the counterexample class. In particular it does not cover arbitrary phases picked independently at the different high primes.

**Proof.** If (22) fails take a collapsing sequence satisfying its premises and pass to a subsequence where $\log E/L$ has a limit. Trim the endpoints as in Theorem E, taking $\tau$ small enough to keep at least $\gamma/2$ reciprocal mass.

If the limit is positive choose $\sigma>0$ sufficiently small in (16). Up through the final invocation of $L^1$ convergence, §§8–11 depend only on the low assignments and the fraction. Thus we have $\gg t$ actual excess incidences. Every captured hit satisfies $p\mid A+B i$. At a row where $A+Bi\ne0$ the number of such primes is at most $2(C+1)$ for large $t$, since $|A+Bi|\le2t^C$. Discarding the possible one zero costs at most $\pi(t)=o(t)$ incidences. This gives $\gg t$ distinct rows with $s_i(n)>t$, contradicting collapse. More generally with a global list of $M\le t^\chi$ fractions all satisfying (16), the same calculation gives $\gg t/M$ singleton rows for fixed captured mass. Each prime is charged once, hence even the incidences assigned to the respective zero of their chosen fraction cost at most $\pi(t)$ in total.

Suppose now $E=t^{o(1)}$. We give the high-prime version of the XII argument to avoid using a normalization assumption on the original sequence. Use the affine reference of §5, choosing its phases at primes dividing $B$ arbitrarily. Take the full grids of all captured primes in the trimmed range and retain, provisionally, their zero row if any. Off that row their multiplicity is bounded as before. On a grid of length $h=t/p+O(1)$ put
$$
       Z_p(i)=\sum_{q<h} w_q\,1_{q\mid n+i},\qquad b_p=\log h/L .
$$
Its grid mean is $b_p+O(1/L)$ by counting classes. It is bounded by $X_n$ since $p$ is trimmed away from $\sqrt t$, and $\mathbb EX_n^2$ is bounded even without normalization. The possible zero contributes $o(1)$ in units of $t$ to the sum of $Z_p$ over incidences, since $Z_p\ll h/L$ and $\sum_p h\ll t$. Off the zero, $Z_p+w_p$ is bounded above by the normalized target radical, which exceeds one only on a set of probability $o(1)$ by collapse. Thus the integral of $(Z_p-b_p)_+$ in units of $t$ is $o(1)$ by Cauchy, bounded multiplicity and $w_p+b_p=1+o(1)$. By the mean so is the integral of the negative part. The target is therefore normalized **on these slots**. The reference is normalized there as well by §5 and bounded multiplicity off the zero.

The radicals share $p\ge t^{1/2+2\tau}$. Apply (6) as in (7), multiplying its exceptional population by the bounded off-zero multiplicity. For any fixed $\lambda>0$, disagreeing primes above $t^\lambda$ hit either table on only $o(t)$ of these slots. Fix $0<u_0<\tau/2$. On each $p$-grid count disagreeing primes in $(t^\lambda,t^{u_0}]$ hitting the target. Their second moment is bounded uniformly and the mean equals their reciprocal sum plus $o(1)$ since $h\gg t^{2\tau}$. Cauchy as in §4 forces this reciprocal sum to vanish. By diagonal choice, disagreements in $(z,t^{u_0}]$ cost $o(1)$ for some $z\to\infty$, $z=t^{o(1)}$.

Finally choose a fixed integer $j$ and narrow exponent band $(l,r]\subset(0,u_0)$ such that
$$
                    1-.75u_0<jl<jr<1-.55u_0 .
$$
Use grids of all products $d$ of $j$ distinct agreeing primes there. Their reciprocal mass is bounded below. Restrict each grid to the same subinterval of length $\gg t$ where $|A+Bi|>t/10$, which exists since $B\ge1$. These grids have lengths $\gg t^{.55u_0}$, total size $\gg t$ and bounded multiplicity since $d\mid A+Bi$. The residual integer $|A+Bi|/d$ has size at most $t^{u_0}$ eventually. Thus every factor of $|A+Bi|$ is at most $t^{u_0}$ and no such factor divides $B$. Apart from $o(t)$ slots the primes above $z$ in this factorization all hit the target and occur in the reference integer only to exponent one. Indeed the disagreement and square costs on ordinary rows are $o(1)$, and the multiplicity is bounded. For squares one counts the single affine class modulo $q^2$ at primes $q\nmid B$.

At primes up to $z$ coprime to $B$, choose the reference comparison residues at all required powers by solving $A+Bi\equiv0$. On each grid the low product of the target is at least that of the reference on a fraction $\ge1/2-o(1)$, by §3 applied just to those primes. Here the same proof works directly for $A+Bi$ since its slope is invertible at every retained prime. Primes dividing $B$ can only help the target. We obtain $\gg t$ distinct rows with $s_i(n)\ge |A+Bi|>t/10$, impossible under collapse. This proves (22).

The distinction between the two proofs matters. In the positive-height range the actual overshoot is built by fourth moments and the oscillation estimate. In the subpower-height range a grid of agreeing primes permits a comparison of the exact products, including the final factors below $z$. No estimate on the size of the integer implementing the target phases is used.


### 13. A test on the original rows and an erasure bound

A normalized collapse has a strong internal correlation restriction. Fix $c>0$ and use any two different affine maps $i=a+kx,\ i'=b+lx$ sending $1\le x\le h$ into the parent rows, with positive integer steps and $h\ge ct$. Then
$$
 \sup_{a,b,k,l,h}
 \left|h^{-1}\sum_{x=1}^h(B_n(a+kx)-1/2)(B_n(b+lx)-1/2)\right|
                   \longrightarrow0 .                              \tag{23}
$$
The supremum is over the indicated distinct pairs. This is for **all** bounded step sizes allowed by the length, with the translations chosen after seeing the high table. It uses the same $B_n$ on both grids.

Indeed the steps are bounded in terms of $c$. Represent the first pullback at length $h$ by a CRT start with phase $-(n+a)/k\bmod p$ for $p\nmid k$, and fill the finitely many excluded primes arbitrarily. Do the same for the second. Both are normalized. Restricting an $L^1$ error to a progression of positive density costs a bounded factor, and primes in $[h,t)$ have total expected normalized weight $o(1)$ on the parent, hence also on either progression. The change in log normalization is negligible. The strips where the high threshold moves have reciprocal mass $o(1)$ too. Thus each pulled-back clipped high function equals the corresponding original one up to $o(1)$ in $L^2$. Any agreeing prime above $t^\xi$ divides $(l-k)n+la-kb$. When $k=l$ this is a nonzero integer of size $O_c(t)$. Otherwise (10) applies after reducing the resulting fraction, with cancellation divisors bounded by $|l-k|$. Theorem A at length $h$ proves (23). For the start zero, dilation by two on the first half gives covariance tending to $1/8$, illustrating the need for the exclusion.

There is also a direct list consequence of (1). On one fixed power band of total reciprocal mass $m+o(1)$ take an arbitrary word of phases, with erasures allowed. If a fixed number $J$ of normalized tables are pairwise in the zero-covariance alternative and each agrees with the word on mass at least $\delta>0$, then $J\delta\le m+o(1)$. Indeed two agreement sets intersect only on an $o(1)$ mass by Theorem A. This controls the number of mutually separated explanations of a partial table. It supplies no assertion that any particular word must have a structured explanation.


### 14. Scope

Equations (1) and (3) distinguish a hypothetical collapse from every sufficiently dense normalized reference with which it has a positive fragment of agreement. Theorem E excludes a large range of moving fractions without requiring advance information about how the lower residues were chosen. The remaining graph could evade every permitted list while still carrying the same exceptional low classes across many intervals. Neither the pair theorem nor the exponential sum estimate forces a representation of that graph.

A sufficient next step is to show that every sequence of high tables admitting normalization has positive limiting upper covariance with some normalized comparison of lower density greater than $(1+\log 2)/2$. Another is a covering theorem at one fixed trimmed high-prime range that captures a fixed positive reciprocal mass by lists as in Theorem E, together with at most a bounded number of subpower-height fractions. For that second route one must allow the subpower alternatives, since start zero saturates. Theorems A and B or (10) exclude those alternatives on a normalized collapse. An automatic cover of either kind has not been proved. The simultaneous construction of §7 explains why a reversal of a scalar cap at prespecified scales below the deficit cannot simply be assumed.

