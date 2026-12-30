# Erdős #461 · Rising Sea XIX

## A two-prime inverse theorem with unrestricted polynomial denominators

31 December 2026 · PR_Huang research series · Proposed proofs for independent review

The [problem](https://www.erdosproblems.com/461) asks for a uniform positive lower bound on $f(n,t)/t$. This note proves such a bound under a two-prime approximation hypothesis that can be tested on reconstructed low phases. The unrestricted problem remains open in this work.

Theorem D in §9 gives a version based on a single Boolean observation per position. Even a sparse random sample suffices for a probabilistic test.

The new step is a mixed real and modular bilinear estimate. A rational can have a denominator much larger than the interval, including a single prime of size about $t^{100}$. We take two prime directions together. The same lattice measures real localization and congruence of sums of reciprocals. No factorization hypothesis on the denominator or estimate for an individual short Kloosterman sum enters this argument.

### 1. Statements

Take integers $n\ge0$, $t\to\infty$, uniform $1\le i\le t$, and define
$$
 s_i=\prod_{p<t}p^{v_p(n+i)},\quad f=\#\{s_i\},\quad
 D_i=\prod_{p<t,\ p\mid n+i}p,\quad L=\log t.
$$
All products defining labels are over primes. Collapse means $f/t\to0$. Normalization means $\log D_i/L\to1$ in probability. These are separate hypotheses. Put $a_p=-n\bmod p$. A reduced fraction $A/B$ captures $p$ when $p\mid Bn-A$, equivalently $A+B a_p=0\bmod p$. Capture of a pair requires the **same fraction** at both primes. Throughout, $1\le B\le t^C$, $|A|\le t^C$ for an arbitrary fixed $C\ge2$.

**Theorem A.** Fix $0<\xi<1/2$ and $\gamma>0$. There exists $c=c(C,\xi,\gamma)>0$ such that, for every sufficiently large $t$ and every start,
$$
 \sup_{A/B}\sum_{\substack{t^\xi<p\le\sqrt t\\p\mid Bn-A}}\frac1p
 \ \ge\ \gamma\quad\Longrightarrow\quad f(n,t)\ge ct.                 \tag{1}
$$
This includes denominators with any number of large prime factors. The conclusion concerns the full labels. There is no hypothesis of normalization or bound on the height of the common integer start. The [XVIII theorem](https://github.com/RexHannes/Erdos-461-Proof-/blob/14b82084fb27a9bf3fe7a1fbc7a0fc00b44fd1d5/docs/PAIR_RIGIDITY_RS_XVIII.md) treated agreement above the square root with $B\le t^{1-\eta}$, using a different estimate.

**Theorem B.** Fix $0<\xi<1/4$ and $\gamma>0$. In each pair of dyadic blocks $P\le p<2P,\ Q\le q<2Q$ allow a separate list of up to $t^\chi$ fractions, chosen after seeing the entire assignment. Count only pairs satisfying
$$
 t^\xi<p<q,\qquad pq\le t^{1-\xi}.                                   \tag{2}
$$
Their mass is measured by $1/(pq)$. For some $\chi=\chi(C,\xi,\gamma)>0$ the following hold.

* If captured mass at least $\gamma$ lies in $p^2q\le t$, $q\le\sqrt t$, then $f(n,t)\ge ct$ for a constant depending only on the same parameters.
* On any normalized collapsing sequence, the total captured mass in (2) is eventually below $\gamma$. Thus for lists of size $t^{o(1)}$ the captured mass tends to zero, without a condition on $p^2q$.

In a fixed pair of exponent intervals avoiding the finitely many resonances specified below, a fixed $\chi>0$ gives $o(1)$ captured mass on the respective collapsing sequences. Lists may always contain fractions of small height, including zero.

**Theorem C.** The normalized conclusion extends to directions $d=v p q\le t^{1-\xi}$ with $d$ squarefree, $t^\xi<p<q$. Lists can now be chosen separately for **every** integer $v$ and pair of dyads. They need only capture $p,q$. There is no requirement at primes dividing $v$. Use weight
$$
             \frac{J(v)}{vpq},\qquad J(v)=\prod_{l\mid v,\ l\ {\rm prime}}(l^{1/L}-1).
                                                                         \tag{3}
$$
For $v$ with all prime factors above any fixed $t^\alpha$ the same conclusion holds with $1/(vpq)$, allowing dependence on $\alpha$. Section 8 gives an entropy consequence and explains its limits.


### 2. A real and modular count from one lattice

Write $e(u)=\exp(2\pi\mathrm i u)$ and $e_m(u)=e(u/m)$. The modular part of the method is inspired by [Bourgain and Garaev, *Kloosterman sums in residue rings*, Theorem 2 and Corollary 3](https://arxiv.org/abs/1309.1124). We give the joint argument since summation by parts in a real twist of polynomial frequency would cost too much.

For integer $m\ge1$, real $\omega$ and primes $p\in[P,2P)$ coprime to $m$ put
$$
 x_p=\bar p\bmod m,\qquad u_p=P/p,\qquad M=\max(1,\lceil|\omega|\rceil),\quad Z=mM.
$$
Use a trivial modular coordinate if $m=1$. Let $\mu$ be the counting measure on ordered $k$-tuples of these primes, divided by $P^k$, pushed to the cells
$$
 \left(\sum x_p\bmod m,\ \left\lfloor M\sum u_p\right\rfloor\right).
$$
For fixed $k\ge1$,
$$
 \|\mu\|_2^2\ll_k P^{-k}+P^{k-1}/Z.                                 \tag{4}
$$

Indeed put $d=\prod p,\ b=d\sum 1/p$ with repetitions retained. A cell $(a,j)$ places the integer point $(d,b)$ in the determinant-$m$ lattice $b\equiv ad\bmod m$, inside
$$
 0\le d\le(2P)^k,\qquad |P b-(j/M)d|\le (2P)^k/M .
$$
This parallelogram has area $O_k(P^{2k-1}/M)$ and includes the origin. If there are two independent points, triangulate the convex hull of the occupied points and the origin using all of them as vertices, subdividing edges at collinear points. Every triangle has area at least $m/2$, bounding the number of distinct points by $O_k(1+P^{2k-1}/Z)$. Each point comes from at most $k!$ tuples. Otherwise all occupied points are on one line through the origin. For $P>k$ the reduced denominator of $b/d$ is exactly the product of its distinct primes, since no multiplicity vanishes modulo its prime. The prime set is fixed, allowing at most $k^k$ ordered tuples. The bounded $P$ case is harmless. After division by $P^k$ this bounds the largest cell, and total mass is bounded. This proves (4).

For primes $p,q$ in the two blocks and coprime to $m$, coefficients of modulus at most one, and $(a,m)=1$, define
$$
 S=\frac1{PQ}\sum_{p,q}\alpha_p\beta_q\, e_m(a\bar p\bar q)\,
                              e(\omega PQ/(pq)).
$$
For any fixed positive integers $k,l$ we claim
$$
 |S|^{2kl}\ll_{k,l}
 \left(\frac{\sqrt Z}{P^k}+\frac{P^{k-1}}{\sqrt Z}\right)
 \left(\frac{\sqrt Z}{Q^l}+\frac{Q^{l-1}}{\sqrt Z}\right).            \tag{5}
$$
Apply Hölder in $q$ at exponent $k$, removing $\beta_q$ and writing the absolute $k$th power of the inner sum as a unit phase depending on $q$ times its ordinary $k$th power. Expand. Apply Hölder in the $p$-tuple at exponent $l$, then do the same expansion in $q$. This bounds $|S|^{kl}$ by a constant times the absolute value of a bilinear sum on tuples with separate bounded coefficients, normalized by $P^k Q^l$. The phase is $e_m(a x y)e(\omega U V)$ where $x,y$ are the two sums of inverses and $U,V$ the sums of scaled real reciprocals. These operations also work for odd exponents.


Write $U=(j+u)/M,\ V=(h+v)/M$ with $0\le u,v<1$. With $\lambda=\pm1$ of the sign of $\omega$ (take $+1$ at zero), factor out $e(\lambda jh/M)$. The remaining exponent is
$$
 (\omega-\lambda M)(j/M)(h/M)+(\omega/M)((j/M)v+(h/M)u+uv/M).
$$
Expanding the four exponentials by Taylor gives a sum of separated bounded functions with total absolute coefficient $O_{k,l}(1)$, since $j/M\le k,h/M\le l$. On each such term the cell masses are dominated by the respective measures of (4). Group $j,h$ modulo $M$ at a bounded cost in their $\ell^2$ norms. The remaining matrix is the Fourier matrix on $\mathbb Z/m\times\mathbb Z/M$ with unit multipliers, of operator norm $\sqrt Z$ by orthogonality. This proves (5) on squaring.

**Resonances.** Put $K_0=\lceil 10(C+10)/\xi\rceil$ and fix a small $0<\rho<\xi/10$. Omit block pairs for which
$$
               |j\log P-h\log Q|\le\rho L
             \quad(1\le j,h\le K_0).                                \tag{6}
$$
For $P,Q\ge t^{\xi}/2$, $t^\delta\le Z\le t^{C+8}$, choose $k,l$ by rounding $\log\sqrt Z/\log P,\log\sqrt Z/\log Q$ up to integers. Both factors of (5) are bounded. At least one saves a fixed power of $t$, uniformly in $Z$. Indeed one of the two logarithmic grids must be at distance $\ge\min(\delta,\rho)L/4$ from $\log\sqrt Z$, including their zero point. The orders needed are $\le K_0$. Thus $S\ll t^{-c_0}$ for a $c_0=c_0(C,\xi,\rho,\delta)>0$. The dyads in (6) cost $O_{C,\xi}(\rho)+o(1)$ in pair mass by Mertens, by fixing $p$ and varying the exponent of $q$. This cost cannot be silently discarded for fixed $\rho$.

### 3. A support test on an actual progression

We recall the finite fourth-moment argument of [XVIII §8.1](https://github.com/RexHannes/Erdos-461-Proof-/blob/14b82084fb27a9bf3fe7a1fbc7a0fc00b44fd1d5/docs/PAIR_RIGIDITY_RS_XVIII.md). Let $H\ge t^\xi$ and $h=\lfloor H/64\rfloor$. Fix a sufficiently large integer $m_*$, $b=.052/m_*$ and $\epsilon=8b$. In band $j$ use any set of primes $r$ with
$$
 (1+\epsilon)/4+(j-1)b<\log_H r\le (1+\epsilon)/4+jb,
                 \qquad -m_*\le j\le m_* .
$$
Assume the band masses $\mu_j=\sum 1/r$ are bounded above and bounded below by a positive constant. On $1\le z\le h$ each retained prime tests one residue class. Let $N_j$ count hits. For each multiset of four indices with sum $-2,-1,0$, require, with $v_j$ its multiplicities,
$$
 h^{-1}\sum_z\prod_j(N_j(z))_{v_j}=\prod_j\mu_j^{v_j}+o(1).           \tag{7}
$$
Here $(N)_k$ is the falling factorial. Every tested product of four different primes belongs to $(H^{1+2b},H^{1+\epsilon}]$.


The union $U$ of the successes in (7) has size $\gg h$. Suppose $|U|/h\to0$. Third moments are bounded by CRT, as is the fifth at $-m_*$, since the relevant products are below $H$ by a power. Write $A_j=N_j/\mu_j$. Consider
$$
 B_0=A_0^2,\quad B_j=A_j A_{-j},\quad C_j=A_{j-1}A_{-j}
                  \quad(1\le j\le m_*).
$$
For any such $V=A_j A_k$ the difference between $V^2$ and its normalized factorial version is nonnegative and $O(V(A_j+A_k))$, by counting repeated choices. The squared integrals of $A_j,A_k$ on $U$ tend to zero by the third moments. Cauchy and (7) imply $\|1_U V\|_2^2=1+o(1)+o(1)\|1_U V\|_2$, hence convergence to one. Any two monomials have inner product on $U$ at least $1-o(1)$ by (7). With probability tilted by $1_U B_0^2$, all $V/B_0\to1$ in probability. Telescoping $C_j/B_{j-1}$ gives $A_{-m_*}/A_0\to1$. Its tilted fourth moment is at most $\mathbb E[1_U A_{-m_*}^4]/\mathbb E[1_U B_0^2]=o(1)$ by the fifth moment. This proves the assertion, uniformly by sequential contradiction for fixed band parameters.

### 4. A bilinear sampling lemma

Work at start $N$, length $T\le2t$, with $P,Q\ge t^\xi/2$, $H=T/(PQ)\ge t^\xi/2$ and (6) avoided. The factor $1/2$ in the size of $H$ does not affect §3. Use a reduced fraction $A/B$ of numerator and denominator bounded in absolute value by $t^{C+2}$. Put $E=\max(B,|A|/T)$.

**Lemma.** For fixed $0<\sigma<\xi/100$ there are $b,\zeta>0$ depending only on $C,\xi,\rho,\sigma$ with the following property. Suppose either

1. $E\ge t^\sigma$, or
2. the primes $r$ in §3 with $r\nmid B$ and $r\nmid BN-A$ have mass in each band at least half its full reciprocal mass.

Except for $O(PQ t^{-\zeta})$ pairs in the blocks, every pair of distinct primes captured at $N$ has $\gg H$ different rows $1\le i\le T$ with $pq\mid N+i$ and radical below $T$ at least $pq H^{1+2b}$. In case 2 use the bands fixed in the proof, with $b$ independent of the fraction. The exceptional bound is per fraction.


Take all band primes not dividing $B$ in case 1, and only the nonmatching ones in case 2. The mass lost to $B$ is $o(1)$ uniformly since each prime is above $t^{.18\xi}$. Put $D=pq$, $T_0=A+BT/2$. Sample with the positive measure
$$
 \frac{1}{PQH}\sum_{p,q}\ \sum_{x\equiv A\bar D\ (B)}
       W\left(\frac{x-T_0/D}{BH}\right).
$$
Here $p,q$ range over primes of the dyads not dividing $B$, whether captured or not. The smooth nonnegative $W$ is supported in $(-1/32,1/32)$ and at least one on $[-1/64,1/64]$. The measure has bounded mass. Each captured distinct pair admits $\gg H$ choices of $x$ with weight at least one before normalization. Its actual integer rows are
$$
 i=\frac{D(x+Bz)-A}{B},\qquad 1\le z\le h.
$$
Indeed $|i-T/2|\le 4PQH(1/32+1/64)<T/2$, and $D\mid N+i$.

For the mark prime $r$ put $C_r=A-BN\bmod r$. Test $x+Bz\equiv C_r\bar D\bmod r$, using inverse zero if $r\mid D$. This is exact for $r\nmid D$. After the support step one may discard all indices with an auxiliary hit from either prime dividing $D$ at cost $o(h)$, since each tests one class. Thus each remaining success gives the radical claimed.

For a test (7) let $c_d'\le24$ count ordered tuples with product $d$, and put $R=H^{1+\epsilon}$. Subtracting the constant term $h\sum c'_d/d$ from the count in the test gives a finite sum
$$
 \sum_{\theta\ne0} c_\theta e(\theta(x-C'\bar D)),\qquad
 \sum|c_\theta|\ll R\log(2R),\qquad
 \sum|c_\theta|^2\ll R\log^2(2R).                                   \tag{8}
$$
The notation $C'$ uses the CRT coordinates $C_r$. Frequencies are merged modulo one. Their reduced denominators divide some $d\le R$ and are coprime to $B$. The constant divided by $h$ is the right side of (7) up to $o(1)$ by deleting repeated primes. For the first bound sum the geometric bounds $\min(h,1/(2\|Ba/d\|))/d$ over $0<a<d$. For the second take the variance over the full period of $x$. Given $x\bmod g$ for $g=(d,d')$, the counts for the two products are independent, with conditional means differing from their means by at most $g/d,g/d'$ by progression rounding. Parseval and $\sum_{g\le R}g^2(\sum_{d\le R,g\mid d}1/d)^2\ll R\log^2(2R)$ prove (8).


### 5. Removing small frequencies without assumptions on the denominator

Square (8) and write $\theta$ for a frequency difference. Poisson summation on the indicated $x$ progression, including the factor $1/H$, gives for its $e(\theta x)$ part
$$
 \sum_{j\in\mathbb Z}\widehat W(H(j-B\theta))
   e\left(\frac{j A\bar D}{B}+\frac{(B\theta-j)T_0}{B D}\right).
$$
Use the Fourier transform with negative sign. This identity also follows by the Fourier series of the periodized test. Fix $\delta=\sigma/20$, assume $\epsilon<\delta/20$, and discard $H|j-B\theta|>t^\delta$ at cost $O(t^{-10})$ per difference by smooth decay. There is at most one retained $j$.

At primes supporting $\theta$, the remaining phase $e(-\theta C'\bar D)$ uses the product $d'$ of those primes where $C_r\ne0$. It is a primitive reciprocal phase there. For a given difference discard from this individual average the cases $p$ or $q$ dividing $d'$ at cost $O(t^{-\xi})$, since $d'$ uses at most eight primes. The combined phase now has exactly the form of (5), with
$$
 m=d' B/(B,j),\qquad
 \omega=(B\theta-j)T_0/(BPQ).
$$
Indeed $(B,d')=1$ and $(A,B)=1$. We have $m\le R^2 B$ and $|\omega|\le t^\delta(1+|A|/(BT))$, hence $mM\le t^{C+8}$. There is no loss proportional to the real frequency. When $mM\ge t^\delta$, (5) saves a uniform power, independently of the band width.

For smaller $mM$ we show that there are few neighbors of any one original frequency.

* In case 2 any nonzero difference has $d'\ge t^{.18\xi}$, so only the diagonal remains.
* In case 1 with $B\ge t^{\sigma/2}$, the fraction $j/B$ has reduced denominator below $t^\delta$. Modulo one there are $O(t^{2\delta})$ such rationals. Around each, $\theta$ is within $t^\delta/(BH)$. The original frequencies have spacing at least $R^{-2}$. There are at most $O(t^{2\delta}(1+R^2 t^\delta/(BH)))$ neighbors.
* In case 1 with smaller $B$, $|T_0|\gg Tt^\sigma$. Since $|\omega|<t^\delta$, we have $|\theta-j/B|\ll t^{\delta-\sigma}/H$. All $B$ possible centers give $O(B(1+R^2 t^{\delta-\sigma}/H))$ neighbors.

In all cases multiply the neighbor bound by $O(R\log^2(2R)/h^2)$ using (8) and $2|ab|\le |a|^2+|b|^2$. The result saves a power of $t$ since $H\ge t^\xi/2$, $\epsilon<\delta/20$. This includes every small-frequency cost even when all the local mark phases match.


Let $c_0$ be the saving in (5) with these choices. Fix $m_*$ so large that $2\epsilon<\min(c_0,\xi)/2$ as well. The large-frequency and nonunit errors together cost
$$
 \ll (t^{-c_0}+t^{-\xi})H^{2\epsilon}\log^2(2t)
$$
by the first bound of (8) after division by $h^2$. Thus the sampled mean square about the exact constant divided by $h$ saves a power. Markov at a sufficiently small power tolerance and a union over the fixed tests leave $O(PQ t^{-\zeta})$ pairs with no simultaneous good shift, since each candidate pair had $\gg H$ shifts. Section 3 proves the lemma. All constants are chosen before $t$ and before testing a list.

### 6. Theorem A and the small-height case

If (1) fails, use a collapsing sequence with an explaining fraction and pass to a subsequence on which $\log E/L$ has a limit, now $T=t$. On any collapse
$$
               \Pr(s_i\ge c t)\to0\qquad(c>0\ \text{fixed})           \tag{9}
$$
since each such label repeats at most $1+1/c$ times by spacing.

If the limit is positive, discard primes in a narrow fixed exponent strip up to $1/2$ to keep positive mass below $1/2$ by a fixed amount. Pairs of distinct captured primes have positive mass by squaring. Decrease the working $\xi$ as needed so that (2) holds. Choose $\rho$ sufficiently small to keep positive mass outside (6), and $\sigma$ small enough for case 1. The exceptional cost summed over dyads is $O(t^{-\zeta}L^2)$. Good pairs supply $\gg t$ incidences on rows with $D_i>t$. Every such pair divides $A+Bi$. Off its possible zero there are only $O_{C,\xi}(1)$ pairs per row since $|A+Bi|\le 2t^{C+1}$. The zero costs at most $O(t^{1-\xi}\log t)$ incidences by counting all products under that bound. This contradicts (9).

We include the other case $E=t^{o(1)}$ to specify the absolute-scale input. This is the small-height argument of XVIII with products of agreeing primes. The reciprocal measures of their exponents on $[\xi,1/2]$ have a nonzero subsequential limit dominated by $dx/x$ by Mertens. Choose a support point $x$ off the endpoints and reciprocals of integers. For $k=\lfloor1/x\rfloor$, pick a narrow band $(a,b']$ about it with
$$
                 1/2+3\tau<ka<kb'<1-3\tau
$$
for some $\tau>0$. Products $d$ of $k$ distinct agreeing primes there have positive harmonic mass. Their grids $d\mid n+i$ have lengths $h_d=t/d+O(1)$. Grid incidences total $\asymp t$ with bounded multiplicity off $F(i)=A+Bi=0$, as above. The possible zero costs $o(t)$ incidences.


Give the reference table the roots of $F$ for primes not dividing $B$, arbitrary classes otherwise. Its log radical divided by $L$ tends to one in probability. Off the zero it is bounded by $\log(|F|B)/L\le1+o(1)$, its mean is $1+o(1)$ by counting classes, and the zero costs $O(1/L)$ in that mean by Chebyshev. Thus it is normalized on the incidences as well.

On each grid let $Z_d$ sum the target weights $w_r=\log r/L$ at hits of $r<h_d$ with $r\nmid d$. The grid mean is $\log h_d/L+O(1/L)$ by counting. Its second moment on the combined incidences off the zero is bounded, by bounded multiplicity and the bounded second moment of the sum for $r\le\sqrt t$ on ordinary rows (count pairs by CRT). The zero contributes $o(1)$ to the combined first moment since $Z_d\ll h_d/L$ there. As $\log D_i/L\ge Z_d+\log d/L$, (9) and Cauchy give vanishing mean positive excess of $Z_d$ over $\log h_d/L$. By the means the negative part also vanishes. Hence the target is normalized in probability on the incidences.

Use the [elementary sieve of XVIII §3](https://github.com/RexHannes/Erdos-461-Proof-/blob/14b82084fb27a9bf3fe7a1fbc7a0fc00b44fd1d5/docs/PAIR_RIGIDITY_RS_XVIII.md). For at most two forbidden classes at primes $3\le r\le z$ on an interval of length $H'$ with invertible step, the avoidance fraction is $\ll\prod(1-g_r)$ for $z\le(H')^{c_1}$, where $g_r$ is the forbidden fraction and $c_1$ is sufficiently small. For $\log z=o(\log H')$ the ratio tends to one. This follows by grouping into $(z^{2^{-j-1}},z^{2^{-j}}]$, $j\ge0$, with bounded total local mass. Use the inclusion-exclusion upper sum through order $2(R_0+j)$ in each group and bound the product error by the sum replacing one upper sum by its next elementary symmetric term. This follows by telescoping. The independent relative error is $O(\sum_j C_1^{2(R_0+j)+1}/(2(R_0+j)+1)!)$ for $R_0$ large. The moduli are $\le z^{4R_0+6}$, with error $\le2^{\omega(d)}/H'$ per modulus per expansion. Keep the level $\le (H')^{1/2}$, giving negligible error even relative to $\gg1/\log^2(2z)$ by summing the divisor bound. Use fixed large $R_0$, or let it grow slowly in the second case.

Cancel common primes of the two radicals leaving $U,V$. The shared product contains $d$. Hence on all but $o(t)$ incidences we have $UV\le t^{1-\tau}$ and $|\log(U/V)|\le\lambda L$ for each fixed $\lambda>0$. On ordinary rows the joint probability of both constraints and a prime above $t^\delta$ in either remainder is $O_{\delta,\tau}(\lambda+1/L)$ for every fixed $\delta>0$. Indeed fixing the products specifies one class modulo $UV$ followed by avoidance of both roots for every other disagreeing prime $3\le r\le t^\epsilon$ with $\epsilon<\min(\delta,c_1\tau/2)$. Single out one large prime, summing its reciprocal in the log window of width $2\lambda L$ by Mertens. After the upper sieve the remaining small disagreeing primes cost $(1-2/r)+1/r+1/r=1$ each. Larger ones cost at most $\prod_{t^\epsilon<r<t}(1+2/r)=O_\epsilon(1)$, and 2 costs a constant. Multiply by bounded off-zero multiplicity and let $\lambda\downarrow0$.


Fix $u<\min(a,\tau)/2$, positive. On each grid the count of hits on the target's disagreeing primes between $t^\delta$ and $t^u$ has mean their reciprocal sum plus $o(1)$ and bounded second moment by CRT. The previous paragraph and Cauchy make that sum $o(1)$. By a diagonal choice for some $z\to\infty$, $z=t^{o(1)}$, the disagreement mass between $z$ and $t^u$ is $o(1)$.

Take a fixed $k'$ and narrow band $(a',b'']\subset(0,u)$ with $1-.75u<k'a'<k'b''<1-.55u$. Products of $k'$ distinct agreeing primes there, excluding divisors of $B$, have positive harmonic mass. Restrict their grids to a common subinterval of length $\gg t$ on which $|F|>t/10$. There are $\gg t$ incidences with bounded multiplicity. The cofactor of $|F|$ after division by the new grid modulus is at most $t^u$ eventually. Hence all factors of $|F|$ are $\le t^u$ and are coprime to $B$. Except on $o(t)$ incidences those above $z$ hit the target and occur to power one in $|F|$, by the disagreement mass, square cost $\ll\sum_{r>z}1/r^2+t^u/t$ and bounded multiplicity.

At primes $\le z$ coprime to $B$ the target low product dominates the reference low product on at least half the incidences up to $o(t)$. Here are details justifying the lifts. On each grid of length $\gg t^{.55u}$ the joint valuations have total variation distance $o(1)$ from the model with independent local uniform residues, the same residue for both roots at each prime. First keep only first powers. The expected log of the product of all primes hitting either root is $O(1+\log z)$ in both models. Discard products above $t^{.1u}$ by Markov. Each remaining exact hit pattern specifies one class modulo its product followed by an avoidance test with available length $\gg t^{.45u}$. The relative sieve estimate gives $o(1)$ total variation after summation. The argument allows first fixing residues modulo any fixed powers of finitely many small primes, including 2. The remaining squares cost at most twice the corresponding sum of $1/r^2$ plus $O(z/t^{.55u})$. Send the finite cutoff and fixed depths to infinity after the length limit. The local model is exchangeable by reflecting a uniform residue about the sum of the two roots at every power. This proves the half bound. Extra primes of $B$ can only help the target. We have $\gg t$ distinct rows with $s_i\ge|F(i)|>t/10$, contradicting (9) and proving A.


### 7. From pair lists to distinct positions

Assume collapse. Theorem A rules out positive reciprocal agreement with any one polynomial fraction on any fixed power band below $\sqrt t$. This maximum is taken separately at each $t$, so it applies to every individual model in every subsequent list, with no loss from their number. Only the exceptional pairs of §4 will be union-bounded.

For Theorem C set $N=\lfloor n/v\rfloor$, $r_v=n-vN$ and $T=\lfloor(n+t)/v\rfloor-N$. Use this also for B with $v=1$. For the base pair model $A/B$ use at the child the reduced form of
$$
                          \frac{A-Br_v}{vB}.                          \tag{10}
$$
Its numerator and denominator satisfy the enlarged bounds of §4. A captured pair prime is coprime to $vB$, so it remains captured. At every mark prime not dividing $vB$, child agreement is exactly agreement with $A/B$ at the parent. The mark primes are in $(t^{.18\xi},\sqrt t)$, hence Theorem A gives $o(1)$ matching mass uniformly. Primes of $vB$ cost $o(1)$ as well. Thus case 2 of the lemma applies for all models, for sufficiently large $t$. There is no required rate of convergence. In a block meeting (2) with $vpq\le t^{1-\xi}$ we have $H\ge t^\xi/2$. All but the exceptional pairs supply $\gg t/(vpq)$ distinct parent rows $i=v(N+j)-n$ on the respective grids. On each one
$$
              s_i(n)\ \ge\ v\,pq\,H^{1+2b}>t.                       \tag{11}
$$
Indeed each prime in $v$ is below $t$ and the radical in the child divides the child's full label at the parent cutoff. This multiplication uses actual powers even if some mark prime divides $v$. Each such parent row has a singleton label by spacing.

For the first assertion of B the multiplicity on the exceptional set of rows $\mathcal E=\{s_i>t\}$ can be paid without normalization. Let $Y$ count all hits of $t^\xi<q\le\sqrt t$. For each $q$ let $X_q$ count hits by $t^\xi<p<q$ with $p^2q\le t$. Then
$$
 \mathbb E Y^2\ll_\xi1,\quad
 \mathbb E\sum_q1_{q\mid n+i}X_q^2\ll_\xi1.
$$
For the second estimate every required modulus $qpp'$ with $p\ne p'$ is at most $t$ by the larger of the two square constraints, and the diagonal costs only $qp$. Hence the expected pair count on $\mathcal E$ is
$$
 \le(\mathbb E[1_{\mathcal E}Y])^{1/2}
        \left(\mathbb E\sum_q1_{q\mid n+i}X_q^2\right)^{1/2}
          \ll_\xi (f/t)^{1/4}.                                      \tag{12}
$$
In particular positive mass of good pairs is impossible. This is a bound on distinct support even under adversarial reuse.


For the normalized conclusion we need only the following elementary part of the Jordan method, valid on any normalized **collapse**. On squarefree divisors let
$$
 T_i=\sum_{d\mid D_i,\ d\le t} J(d).
$$
One has $\sum_{d\le t}J(d)/d\ll1$ over squarefree integers by the Euler product and $p^{1/L}-1\ll(\log p)/L$. Also
$$
 \sum_{d\le t}J(d)\log d
 \le\sum_{a\le t}J(a)\sum_{p\le t/a}(p^{1/L}-1)\log p\ll t
$$
by Chebyshev. Splitting at $\sqrt t$ yields $\sum J(d)\ll t/L$. Compare the mean of $T_i$ to start zero by counting one class per divisor on primes below $t$. The difference is $O(1/L)$. At zero, $T_i=D_i^{1/L}\le e$ by the product identity. Off $\mathcal E$ at the original start we again have $T_i=D_i^{1/L}$, which converges in probability there to $e$ by normalization. Since $\Pr(\mathcal E)=o(1)$, subtraction gives
$$
                       \mathbb E[1_{\mathcal E}T_i]=o(1).            \tag{13}
$$
Each squarefree $d$ can be represented in (3) at most $\xi^{-2}$ times, and $J(v)\le J(d)/(e^\xi-1)^2$. Thus all good incidences weighted by $J(v)$ on (11) total $o(t)$ by (13). This argument retains the direction names when different lists share a row. For any fixed $\alpha>0$, $J(v)$ is bounded below on $v$ composed only of primes above $t^\alpha$ since there are at most $1/\alpha$ such factors.

Finally choose $\rho$ so that (6) costs less than $\gamma/3$ for large $t$, using $\sum J(v)/v\ll1$ in C. Choose $\chi<\zeta/2$. All exceptional costs together are $O(t^{\chi-\zeta}L^2)$, again summing $J(v)/v$ where needed. Charge each captured triple just once. Equations (11)–(13) now contradict any sequence with collapse and the stated positive mass. This proves B and C, including the fixed separated version where the resonance strips are absent. A failure of the uniform constant in B would itself give a collapsing sequence.

### 8. What the theorem forces on a reconstructed table

Here is a concrete unconditional consequence using only the high-prime data, plus an entropy formulation. For a normalized collapsing sequence the low phases in any fixed band inside $(0,1/2)$ can be reconstructed from the high weights $B_i$ of XVIII, up to $o(1)$ harmonic error. Indeed $X+B_i=1+o_{L^2}(1)$ with $X$ the sum of low log weights. For arbitrary single classes chosen at primes in that band, their centered indicators have Gram matrix with diagonal at most $1/p+O(1/t)$ and off-diagonal $O(1/t)$ by counting. Duality therefore makes the maximum error in the class mean of $X+B_i-1$ negligible in harmonic mean square. The class mean of $1-X$ is $1/2-w_p1_{r=a_p}+o(1)$ by CRT, uniformly, with $w_p=\log p/L$. The minimizing class for $B_i$ is correct except on vanishing harmonic mass. Each corrupted phase costs only a bounded multiple of its harmonic weight in the pair test. This uses no claim about the rate of normalization.


More precisely, take $t^{.20}<p<q\le t^{.24}$ and choose each minimizing phase with arbitrary tie-breaking. Let $Y$ now denote the sum of high log weights and $\Delta=\mathbb E(Y-B_i)$. For every fixed $\gamma>0,C\ge2$ there are $\chi,\eta,c>0$ such that
$$
 \Delta\le\eta\quad\text{and reconstructed pair capture mass}\ge\gamma
        \quad\Longrightarrow\quad f(n,t)\ge ct                      \tag{14}
$$
with lists of size $t^\chi$ per dyad pair. Take $\chi$ for B at $\gamma/2$. Failure for every $\eta,c$ gives collapse with $\Delta\to0$. Since $B_i$ is bounded and $\mathbb EX^2=O(1)$, the positive part of $X+B_i-1$ has vanishing mean by (9). Its mean before taking positive parts is $-\Delta+o(1)$ by prime summation. Thus $X+Y\to1$ in probability. For completeness $\mathbb EX^2\to3/8$ by pair counting, $\mathbb EB_i\to1/2$, and $\mathbb EB_i^2\to3/8$ since the missing high squares cost at most $\Delta$. Multiplying the $L^1$ relation by $1-B_i$ gives the stated $L^2$ relation. Reconstruction and B now contradict the failure, since the example range satisfies the two size constraints. The recovery can also be performed on the blocks of the XVIII handoff followed by a vote.

In any fixed pair of exponent intervals of positive mass separated as in (6) and satisfying the first part of B, sample a pair by reciprocal mass. For each pair output any polynomial fraction capturing it, chosen with knowledge of the entire table, with randomization allowed. Such an output always exists by CRT. Under collapse its conditional Shannon entropy given the two dyad names is at least
$$
                       (\chi-o(1))\log t.                            \tag{15}
$$
Indeed the $\lfloor t^\chi\rfloor$ likeliest answers per block have total probability $o(1)$ by B. Every other answer has conditional probability at most $1/\lfloor t^\chi\rfloor$. The statement also holds for recovered phases under normalized collapse, and for the law in C on separated ranges of mass bounded below, conditioning additionally on $v$. The price in (15) is for naming a **shared rational**. This does not estimate the entropy of the space of normalized tables.


### 9. A one-sided certificate with every prime name hidden

This strengthens the use of (14). No bound on clipping loss or normalization error of the target is needed. Fix **any** $0<h\le1/2$ and observe only
$$
         A(i)=1_{\{\text{some prime }t^{1-h}<r<t\text{ hits }i\}}.
$$
Use $p,q$ with
$$
 t^{.395h}<p\le t^{.405h},\qquad t^{.575h}<q\le t^{.585h}.
$$
Thus $d=pq$ has $t^{.97h}<d\le t^{.99h}$. Call a class $a\bmod d$ sparse if
$$
               m_d(A,a)=\frac d t\sum_{i\equiv a(d)} A(i)\le .15h.
$$
Decode only where there is a unique sparse class. Use lists of polynomial fractions as in B, checking the decoded value by $A'+B'a=0\bmod d$ for a list entry $A'/B'$.

**Theorem D.** For fixed $h,C,\gamma>0$ in the stated ranges, there exist $\chi,c>0$ such that if the mass of decoded and captured pairs is at least $\gamma$ with at most $t^\chi$ entries per dyad pair, then **every** integer start producing that mask has $f\ge ct$. On a normalized sequence the decoder returns the true class except on $o(1)$ pair mass. The same implications hold with arbitrary uniform $o(1)$ errors in the class means, in the sequential sense.

First, on any collapse the true class $a_d=-n\bmod d$ has
$$
                m_d(A,a_d)\le .06h+o(1)                              \tag{16}
$$
outside $o(1)$ pair mass. The raw number of hits at $t^{1-h}<r\le t/d$ in this class, in the same units, is at most
$$
              \log\frac{1-\log_t d}{1-h}+o(1)\le .06h+o(1)
$$
by CRT rounding and Mertens. A hit with $r>t/d$ forces $s_i>t$ there. Count this last event once per class and row. The error summed with $1/d$ is $o(1)$ by (12), since $q\le\sqrt t$ and $p^2q<t$. Markov with a slowly vanishing tolerance proves (16). This is why the certificate is one-sided. On a collapse a unique sparse class must be the true one except on negligible mass, even if many other pairs are undecodable. Theorem B at mass $\gamma/2$ gives the uniform conclusion.


For the other assertion assume normalization only. The proof of (16) still works. Indeed any bad triple $pqr>t$ at a row costs a fixed radical excess if there is one further prime above $t^\lambda$. Outside a population whose limiting upper density tends to zero with $\lambda$ there are at least four primes in $(t^\lambda,t^{1/4}]$, by their mean $\log(1/(4\lambda))+o(1)$ and variance at most their mean plus $o(1)$ by CRT. Send $\lambda\downarrow0$ after the length limit and use (12) with this exceptional population.

Let $W_d(a)$ sum the weights of the members of $\{p,q\}$ whose true phases agree with $a$. For a normalized table $B_i+X_i=1+o_{L^2}(1)$ by the calculation of §8, since normalization gives $L^1$ convergence by positivity and convergence of the mean and thus $\Delta=o(1)$ by deleting an arbitrarily thin strip above $\sqrt t$ before counting multiple hits. For any one chosen class per $d$ the count of those classes at a uniform row has bounded second moment. Indeed $de\le t$ for two such moduli, so the bound is $2\sum_{d,e}(d,e)/(de)=O_h(1)$ by separating the possible shared primes. Cauchy applied after choosing the worst class in each modulus therefore gives, outside vanishing pair mass, uniformly in $a$,
$$
               m_d(B,a)=1/2-W_d(a)+o(1).
$$
Here $m_d(1-X,a)$ is evaluated by CRT with rounding $O(d(1+\sum_{l\le\sqrt t} w_l)/t)=o(1)$, the sum over primes. On every class the raw high weight up to $t^{1-h}$ starting above $\sqrt t$ is $1/2-h+o(1)$ by rounding. Since the excess of the maximum over that raw sum is bounded above by the observed bit,
$$
             m_d(A,a)\ge h-W_d(a)-o(1)\ge .395h-o(1)
                      \qquad(a\ne a_d).                             \tag{17}
$$
This proves the strict separation on normalized inputs, including the start zero. It does not give the rational lists.


**Sampling and an adversarial test.** After the integer is fixed, $M=\lceil t^{.99h}L^2\rceil$ independent uniform row queries of the same bit suffice with probability tending to one for simultaneous $o(1)$ errors. Estimate each mean by $d/M$ times the number of affirmative answers in that class. For $0<u<1$ the binomial tail at error $u$ is $\le2\exp(-c M u^2/d)$ since the success probability is at most $1/d+1/t$. Take $u=L^{-1/4}$ and sum over at most $O(t^{1.98h})$ classes. The deterministic certificate uses the exact mask. Sampling before the test gives a probabilistic implication, with a uniform vanishing false-positive probability for each fixed input. It makes no assertion of efficient list search.

Conversely even an adaptive deterministic sample of $o(t^{1-h})$ rows can be fooled on normalized tables. Fix any consistent transcript. Start from zero and separately from one. Both are normalized, and their low phases disagree everywhere. Move the high primes above the bit threshold hitting prescribed zeros to classes missing the entire sample. There are at most two such hits per queried row since the reference integers are at most $t+1$. Then force each prescribed one with a separate unused prime above $\max(t/2,t^{1-h})$ and below $t$. At most the sample size of primes are forbidden by differences with prescribed zeros per choice, whereas $\gg t/\log t$ are available. Total altered row mass is $o(1)$ by counting both old and new hits. CRT gives two normalized starts with the same transcript and disjoint low phases. This does not spoof (16)–(17) on the full mask. It shows why the input must precede the random draw.

**Comparison consequence.** For fixed $h$ any collapse misses a positive fraction of the ones of any normalized comparison whose phases disagree with the target on almost all the chosen pairs by reciprocal mass. Indeed on those true target classes subtract (16) from (17) for the comparison. Sum over pairs and use the same second-moment bound to get $\Pr(A_{\rm ref}=1,A=0)\gg_h1$. In particular this applies to the zero start by A. This implication does not require a normalized target. It works for an arbitrarily thin fixed top band.


### 10. Controls and the unresolved implication

**A wider version of (5).** It also holds over integer variables for $P,Q\le t^{O(1)}$ with $t^{o(1)}$ loss for fixed orders. In the full-rank cells a point has $t^{o(1)}$ factorizations by the divisor bound. In rank-one cells count all pairs of tuples with equal rational reciprocal sum. Every prime in the product of the $2k$ denominators occurs at least twice, since a prime occurring just once contradicts the cleared equation modulo that prime. This product is squarefull and at most $(2P)^{2k}$. There are $O_k(P^k)$ possibilities by writing a squarefull number as $a^2 b^3$ with $b$ squarefree, each with $t^{o(1)}$ factorizations. This gives the same squared-mass bound. Only the prime version was needed above.

**A central spike.** At $n=t!-i_0$ with $1\le i_0\le t$, one row has every first-power hit. The other rows have the radical of $|i-i_0|$ and are normalized in probability by the prime-power estimate. The fraction $-i_0$ captures every pair and the full density is bounded below, as expected. This example would break an argument that bounded raw multiplicity at every single row in §6.

**Independent residues.** The [XIII §7 control](https://github.com/RexHannes/Erdos-461-Proof-/blob/47405c70eb692d250e4ad6c2263f13793b7daa99/docs/OVERSHOOT_SUPPORT_RS_XIII.md) concerns a different family, with primes down to subpower size. Linear incidence there can occupy $o(t)$ rows. Formula (12) pays for both repeated prime names by a mixed moment on a fixed-power region. Formula (13) instead requires both normalization and collapse. Neither formula asserts that all XVII multiplicities are uniformly integrable.

In fact avoidance of all our pair lists is easy in a dense table. Take independent uniform phases at all primes. For fixed $C,\xi$ and a fixed fraction, the probability of at least $k$ agreeing primes above $t^\xi$ is at most $(\sum_{t^\xi<p<t}1/p)^k/k!$. With $k=\lceil L^2\rceil$ a union over $O(t^{2C})$ fractions still gives $o(1)$. Thus even lists of size $t^\chi$ per pair of dyads for $\chi<2\xi$ catch vanishing mass, since each pair weighs at most $t^{-2\xi}$. Yet a positive fraction of rows have a hit in each of two disjoint fixed exponent bands above $1/2$ with probability tending to one. The expected fraction is positive by the independent product, and changing one phase changes that fraction by at most $2(1/p+1/t)$, whose squares sum to $o(1)$ over the bands. The resulting singleton rows are realized by one CRT integer. Such a table fails normalization. The example does not answer whether a **normalized** table can evade every polynomial pair list.

**Missing implication.** It suffices to force a fixed positive mass of simultaneous capture on one fixed low pair region of positive mass by $t^{o(1)}$ fractions per block pair for every normalized collapse. Alternatively, one can use (14) directly on the high table. The [selection argument in XVIII §2](https://github.com/RexHannes/Erdos-461-Proof-/blob/14b82084fb27a9bf3fe7a1fbc7a0fc00b44fd1d5/docs/PAIR_RIGIDITY_RS_XVIII.md) explains why a failure of the original problem yields a normalized failure at possibly different lengths. Reconstructing the actual phases, even uniquely and with few observations, has not supplied the required common rational descriptions. No unconditional lower bound on the captured mass, and no collapsing integer sequence, is provided here.

