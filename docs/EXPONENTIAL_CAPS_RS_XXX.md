# Erdős #461 · Rising Sea XXX · Exponential caps and actual source weights

Supplement to [the main proof](https://github.com/RexHannes/Erdos-461-Proof-/blob/1580c14b877e77492ce9f6bb661c00de9b6a546f/docs/REPEAT_MATCHING_RS_XXX.md). Research proof for independent verification. The sharpened question is about the capacity $r e^{\gamma r}$, particularly $\gamma=1/2$. The charge for a normalized collapse does extend to this cap. There is no universal small-capacity conclusion at this exponent. We compute the transition of the **optimized integral flow with genuine repeated source counts** for a family of common starts. There is also a different result for an arbitrary exterior, and an application to any hypothetical failure of the uniform bound. This is not a resolution of #461.

## 1. Statement and constants

Write $L=\log T$, $\ell=\log L$, $H_d=T/d$, $D_d=\log H_d$, $J_d=\{j:d\mid n+j,\ 1\le j\le T\}$. The full label $s_i$ of $n+i$ retains all powers at primes strictly below $T$. Use
$$
 \lambda=\log(16/15),\quad \kappa=2\log2-1,\quad
 \theta=\prod_{q\le e^2}(1-1/q)=8/35
$$
with $q$ prime. $\Phi$ denotes the standard normal distribution function. Use free parameters
$$
   r\to\infty,\quad w=2,\quad h=2r,\qquad G\asymp r,\quad
   G/r\ge1/4+\epsilon,\qquad G\le\ell-4\log\ell,\qquad Z=2e^G ,
$$
where $\epsilon>0$ is fixed. The upper restriction implies $G Z=o(L)$. Define
$$
 \mathcal B=\{q:r<q\le e^Z\},\qquad
 \rho=\prod_{q\in\mathcal B}(1-1/q)\sim\frac{\log r}{Z}.
$$
$[m]_\mathcal B$ is the full part supported there. Its complementary part is $[m]_{\rm out}=m/[m]_\mathcal B$. A random completion preserves all valuations below $T$ outside $\mathcal B$ of a prescribed integer start. On $\mathcal B$ it chooses independent uniform residues modulo powers greater than $T^4$ and takes one common nonnegative CRT lift. The probability of hitting any cutoff power at any site is $o(1)$. Outside the band, powers higher than any existing valuation in the finite interval suffice to preserve the exterior.

A donor is an actual position with repeated label $s_i=cg$, $T^{3/4}<g\le T^{4/5}$, $8h\le D_{cg}\le\eta L$, $\eta\to0$. In the zero-exterior model take $\eta=\sqrt{Z/L}$. Give each donor quota $k=\lfloor\alpha r\rfloor$ with $\alpha>0$ fixed. Use the main proof's (23) with $d=cP$, $T^{3/4}<P\le T^{17/20}$. Require singleton receivers, exact gcd $c$, unit $(j,d)$ capacity, no repeated $(g,P)$ or $(g,j)$, and
$$
       s_j^{(P)}>H_P \exp(V-2h),\qquad V=2e^{r/4}.
$$
Here $s_j^{(P)}$ is the actual label of $(n+j)/P$ with cutoff $|J_P|$. These tests include $P/g>e^{6h}$. Define
$$
         B_z=\left\lfloor r\exp\big(\kappa G+
                     z(\log2)\sqrt{2G}\big)\right\rfloor .
$$
In the split problem cap each $(j,[d]_{\rm out})$ at $B_z$. In the merged problem cap each $(P,j)$ at $B_z$. The latter is more restrictive since $[d]_{\rm out}$ specifies $P$. All maxima count integral edges and allow seeing the entire table first.

**Theorem 1.** Preserve the exterior of $n=0$. In probability $f/T\to1/2$ and the donor population is $(\lambda/2+o(1))T$. Both maxima, even with the physical cap at $j$ alone, divided by $rT$ tend to
$$
 \boxed{\quad
  \lambda\,\mathbb E\min\{\alpha U,\,2\theta\Phi(\sqrt2 z-X)\},
       \quad U\sim{\rm Unif}[0,1],\quad X\sim\mathcal N(0,1),
                  \quad U,X\ {\rm independent}.\quad}            \tag{1}
$$
For $z\to-\infty$ or $+\infty$ take the corresponding endpoint by monotonicity and the uncapped bound in §6. For $\alpha=\theta$ the ratio of the optimum to the **actual total quota** tends to $0,5/6,1$ at $z=-\infty,0,+\infty$, respectively. Indeed at zero $\Phi(-X)$ is uniform and
$$
    2\mathbb E\min(U,2\Phi(-X))=
                 2\int_0^1(1-v)(1-v/2)\,dv=5/6 .
$$
The donor factor $U$ is essential to this value. Convergence to service fraction one gives full quotas except for a vanishing relative number of missing units. It does not assert exact fairness on every row.

For $G=b r$ fixed in ratio the critical exponential rate of $K=B_z/r$ is $\kappa b$. For $K=e^{r/2}$ the boundary is
$$
             b_*=\frac1{2\kappa}=1.2943497\ldots .
$$
With $\alpha=\theta$, $b=1$ gives asymptotic full service and $b=2$ gives zero limiting fraction. Both examples have the same limiting label density. At $b=b_*$ the fraction is $5/6$. The parameter restrictions allow all three, for instance at $r=\sqrt\ell$. For general $G$ use the standardized variable $(\log K-\kappa G)/((\log2)\sqrt{2G})$. This contrasts with the universal polynomial obstruction in §20 of the main proof. No exterior-independent transition at one exponential $K$ follows.

## 2. Arbitrary exteriors and the normalized experiment

Here is a precise sense in which the donor side of the calculation persists without a zero exterior. Keep the integer positions of one fixed starting table. Select disjoint donor pools indexed by integers $b$ with
$$
   [b]_{\mathcal B}=1,\qquad
     .75 L\le\log H_b\le(.8+o(1)) L.
$$
At each selected row require the part of its full label outside $\mathcal B$ to equal $bg$ with a giant $g$ in the donor band. Require
$$
            D_{bg}/Z\to\infty,\qquad D_{bg}=o(L)                 \tag{2}
$$
uniformly. Choose $\eta\to0$ slowly enough for the upper trim. Pools are fixed before reassignment and may depend on the old whole table. Write $M_b^0$ for their actual sizes, and set
$$
          \mu_b=\frac{1}{\rho\, b\log H_b},\qquad
          u_b=\frac{\rho M_b^0\log H_b}{H_b}.
$$
Include zero pools in the indicated range. Then $\sum_b\mu_b=\lambda+o(1)$, $\mu_b u_b=M_b^0/T$ and $0\le u_b\le2+o(1)$. These follow below. Only count the rows of the prescribed pools which still meet the donor requirements after the reassignment.

**Theorem 2.** The new split maximum divided by $rT$ is
$$
 \boxed{\quad
       \sum_b \mu_b\mathbb E_X
         \min\{\alpha u_b,2\theta\Phi(\sqrt2 z-X)\}+o_{\Pr}(1).
        \quad}                                                   \tag{3}
$$
No convergence assumption on the old carrier intensities is needed. The estimate requires neither a determinant transfer nor a prior bound on the number of divisors of $n+j$.

**The collapse-specific comparison.** Start with any normalized collapse. Denote its parameters by $R_0=\log(T/f_0)$ and
$\xi_0=e^{-R_0}+1/L+\sum_i (D_{s_i})_+/(TL)$.
In the original handoff experiment with $r_0=\min(R_0/32,\log(1/\xi_0))$, the proposed intervention for assignments to original singletons is valid for every fixed $0<\gamma<1$:
$$
          \sum_{P,j}\min(A_{P,j},r_0 e^{\gamma r_0})
                      \ll r_0 T e^{-(1-\gamma) r_0}.              \tag{4}
$$
Use the singleton pair count, not a union over all primes with unit cost per site. This is an upper bound on the retained mass and does not require saturation at every available pair.

For the comparison with (3) deliberately choose a shorter experiment, with
$$
    r=\min\{R_0/32,\log(1/\xi_0),(\log R_0)/2\},\qquad G=r.
$$
These parameters diverge, possibly arbitrarily slowly. Here $Z\le 2\sqrt{R_0}$ and $R_0\le60\ell$ by the elementary main proof §8. Keep the actual old repeated donors in the giant band with $R_0/2\le D_{s_i}=o(L)$ after a slow upper trim. Their number is $(\lambda+o(1))T$ by §5 there. Separate $s_i=bag$ with $a=[s_i]_{\mathcal B}$. Condition (2) holds after a further $o(T)$ deletion since the old mean log band part on repeated rows is $O(Z)$ by first moments with powers at most $T$. These are genuine old donors at unchanged physical positions.

With probability tending to one the new common start still collapses and its own $\xi'$ is $O(e^{-r})$. Indeed by spacing all but $O(T e^{-R_0/2})$ old rows have $D_s\ge R_0/2$. On a fixed row the new band log part exceeds $R_0/4$ with probability $O(\exp(-R_0/(4Z)))$ by taking the $1/Z$ moment. Its Euler product is bounded by Mertens and $q^{1/Z}-1\ll(\log q)/Z$ through $e^Z$. These probabilities are $o(e^{-2r})$. Count the other names by $Te^{-R_0/4}$ and apply Markov to the exceptional population. For the positive log deficit add the old band log on repeated rows to the old deficit and charge at most $L$ per old singleton. This costs $O(Z/L+e^{-R_0})$ in normalized units, proving the assertion. The new parameter $r$ here is the chosen test scale. No equality with the handoff parameter recomputed from the new word is assumed.

Take $\alpha=\theta$. By (3) and $u_b\le2+o(1)$ the split optimum at $z=0$ is at least
$$
                   (\lambda\theta/2-o_{\Pr}(1))rT,                 \tag{5}
$$
since $\min(u,2v)\ge uv$ on $0\le u\le2$, $0\le v\le1$. At cap $r e^{r/2}$ it is $(\lambda\theta+o_{\Pr}(1))rT$, the entire quota to leading order. Nevertheless the merged optimum at the same cap is $O(e^{-r/2}rT)$ by the new singleton incidence bound. The zero-exterior control at **these same** $G=r$ scales has merged optimum $(\lambda\theta/2+o_{\Pr}(1))rT$. Thus an arbitrary failure, via the Normalization supplement if necessary, would admit a representative with a near-total split allocation and an exponentially small merged capacity. The two optima refer to the same occurrence counts in that representative. This separates that representative from the specified control. It does not exclude a large cost for merging in a different exterior.


## 3. A smoothing lemma for the genuine exterior

This is the arithmetic step behind the source weights. Put $H=H_b$ and take **any** subset $\mathcal S$ of the $b$ grid on which the translated quotient avoids every prime outside $\mathcal B$ up to $H^{1/8}$. Consecutive quotient coordinates may be numbered from $1$ to $H+O(1)$. After reassignment let $M_a$ count its rows with new band part exactly $a$, where $a$ is supported on $\mathcal B$. For fixed $C$,
$$
   \mathbb E\sum_{a\le e^{CZ}}
       \left|M_a-(\rho/a)\#\mathcal S\right|=o(H/(\rho L)).                 \tag{6}
$$
The estimate is uniform over such subsets fixed before drawing the band. There is no assumption of random old giant residues.

First, the weight at moduli $k\le H^{1/8}$ avoiding $\mathcal B$ satisfies
$$
 J=\sum_{k\le H^{1/8},\ [k]_{\mathcal B}=1}
             \mu^2(k)/\varphi(k)\gg\rho L .
$$
Group by radicals as in the main proof §3. The harmonic sum over integers avoiding the band is at least $\rho$ times the unrestricted harmonic sum by factoring every integer into its band part and its complement. With the Gram estimate at $H^{1/8}$ this gives $\#\mathcal S\ll H/(\rho L)$ for the general smoothing lemma. For the actual donor pools the avoidance holds through $\sqrt H$, since the exterior quotient has just the giant prime in its exterior label. For those pools the same calculation at $Q=\lfloor\sqrt H/(\log H)^2\rfloor$ with the Gram bound of §3 gives
$\#\mathcal S\le (2+o(1))H/(\rho\log H)$, proving the assertion about $u_b$. For the total mass of $b$ use the strip sieve or direct Bonferroni on the band, of order $O(\ell^2)$ with sufficiently large constant, on dyadic intervals in the stated range. It gives relative density $(1+o(1))\rho$ since $\ell^2 Z=o(L)$ and the mean is $O(\ell)$. Partial summation gives $\sum\mu_b=\lambda+o(1)$.

Write $S(\beta)=\sum_{v\in\mathcal S}e^{2\pi i v\beta}$ with the original translated quotient coordinates. For $Q_0=\exp((C+\lceil\ell^2\rceil+2)Z)$ we have
$$
 \sum_{\substack{d\le Q_0\\ [d]_{\mathcal B}=d}}
          \sum_{t\bmod d}^{*}|S(t/d)|^2
                     \ll H\#\mathcal S /(\rho L).                 \tag{7}
$$
Here a star means reduced residues including the zero frequency at $d=1$. Multiply each sum by $J$ using the Ramanujan polynomial of §3 of the main proof on the avoiding moduli $k\le H^{1/8}$. The value is $J$ at each point of $\mathcal S$. Cauchy with squared coefficient norm $J$ reduces the problem to sums at frequencies $t/d+v'/k$ with $v'$ reduced. These frequencies are all distinct modulo one by the disjoint prime supports, including when a denominator is one. Their spacing is at least $(Q_0 H^{1/8})^{-2}$. The geometric-sum Gram bound costs $O(H)$, giving (7). In particular this step is valid for arbitrary translates and sparse pools.

The probability law for a single band part is $p_a=\rho/a$. Use the product of independent uniform prime-adic shifts on the band, or its reduction to the finite lifts needed for all $a\le e^{CZ}$. Since $b$ is invertible on the band, the same shift applies to all the quotient coordinates in this grid. For the indicator of exact band part $a$, at a reduced frequency $t/d$ on the band the modulus of the Fourier coefficient divided by $p_a$ equals
$$
          \frac{|\mu(d/(d,a))|}{\varphi(d/(d,a))}.
$$
Indeed at a prime with prescribed valuation $m$, a character of order through $q^m$ is one, the next order averages to $-1/(q-1)$, and higher orders average to zero. Under the full law $p_a$, the mean **square** of this coefficient ratio is $1/\varphi(d)$. At $q^l\Vert d$ the two nonzero cases give
$q^{-l}+(q-1)q^{-l}/(q-1)^2=1/\varphi(q^l)$.
All nonzero frequencies have $d>r$. Thus (7) bounds the $p_a$-weighted variance of $M_a/p_a$ from frequencies through $Q_0$ by
$$
       o(1)\,H\#\mathcal S/(\rho L)
                  =o\big((H/(\rho L))^2\big).
$$
We used $\sup_{d>r}1/\varphi(d)=o(1)$.

For the high frequencies approximate each indicator by requiring $a$ to divide and truncating inclusion-exclusion on divisibility of the residual by the band primes through order $m=\lceil\ell^2\rceil$. Its frequencies are through $Q_0$. After conditioning on divisibility by $a$, the mean square error on one coordinate is at most $\mathbb E(4^N1_{N\ge m})\le 2^{-m}\mathbb E8^N\le\exp(-c\ell^2)$, where $N$ is the residual hit count and $c>0$ is absolute. The conditional independent prime hit law gives the last estimate. In the sum over the grid at most $2H/a$ coordinates have nonzero error simultaneously. Cauchy and the marginal probability $1/a$ give squared error in $M_a/p_a$ at most
$$
      2H\#\mathcal S\,\rho^{-2}\exp(-c\ell^2)
$$
in expectation. This is negligible on the displayed scale. Orthogonal projection cannot do worse than this approximation. Cauchy after summing with $p_a$ proves (6). All frequencies used by the exact indicators fit the finite word coordinate by coordinate. Independence between different $b$ grids was never required.

## 4. The distribution seen by the carriers

Under $p_a$ write
$$
        W_a=\log a/Z,\qquad X_a=(\omega(a)-G)/\sqrt G ,
$$
where $\omega$ counts distinct primes. Then $(W_a,X_a)$ converges in law to $(W,X)$ with independent coordinates, $X$ standard normal and $W$ the sum of Poisson points with intensity $dx/x$ on $(0,1]$. To prove this, the Bernoulli mean for first hits is $\log(Z/\log r)+o(1)=G+o(\sqrt G)$ and variance differs by $O(1)$. Above any fixed normalized log cutoff $\epsilon$ the finite-strip counts converge to Poisson by the product law, and their contribution to the standardized count tends to zero. Below the cutoff they are independent of the upper strips and the omitted expected normalized log weight is $O(\epsilon)+o(1)$, including powers. Let $\epsilon\downarrow0$. The law of $W$ is continuous by the no-point estimate on the upper strips. We write $\overline F(x)=\Pr(W>x)$. Thus $\overline F(W)$ is uniform.

In Theorem 2 put $\mathcal S$ equal to the old pool on the $b$ grid. Its translated quotients have exterior label $g$, so the avoiding hypothesis holds. Summing (6) over $b$ gives $o(T)$ error at fixed $C$. The $a>e^{CZ}$ tail costs arbitrarily little in expectation as $C\to\infty$. At bounded $W_a$, condition (2) ensures the two deficit trims eventually (choose $\eta$ with slack). The cost of unique new names in this range is $o(T)$ by counting all names with $D_s\to\infty$ uniformly. Therefore on these pools the true eligible count for $c=ba$ can be replaced in aggregate absolute error $o_{\Pr}(T)$ by
$$
                  M_b^0 p_a=\frac{H_c}{\log H_b} u_b.            \tag{8}
$$
A prime in the donor band identifies its row's decomposition uniquely on the new repeated population.

**Zero exterior.** In this case the source weight in (8) is instead
$$
                 \frac{H_c}{\log H_b}\,\overline F(W_a).          \tag{9}
$$
We justify this substitution, since it controls the optimum at the critical cap. On the zero exterior the original index of a candidate has the form $i=bgl$ with $l$ supported on $\mathcal B$. The old giant part $bg$ must be unchanged. Except for the single endpoint if $T$ is prime there are no other primes at least $T$ in the index. The new name is $bag$ exactly when the new band part is $a$. Counting by $l$ first avoids any hypothesis on the distribution of $g$ in a prescribed residue class.

For a rigorous lower approximation keep $\log H_b/L$ inside $[.75+\epsilon,.8-\epsilon]$, and $W_a\le C$. Divide $[0,C]$ into fixed small cells of mesh $\delta$. For each cell of $W_a$ with right endpoint $v$, take the fixed subset with
$$
          v+\delta<\log l/Z\le C+1,\qquad
                  H_b/(A l)< g\le H_b/l
$$
for fixed $A>1$. The primes are all in the donor band, and the index determines both factors. On the $b$ grid these points meet the avoidance condition in (6). The size of this subset is
$$
 \frac{(1-1/A+o(1))H_b}{\rho\log H_b}
            \Pr_{p_l}(v+\delta<W_l\le C+1)
$$
by the prime number theorem, with uniform relative error on the prime counts. Its new deficits lie between $\delta Z$ and $(C+1)Z+\log A$, and deletion of singletons costs $o(T)$. Apply (6) separately to the finitely many cells, then sum over $b$. Taking $T$ large, $A,C$ large and $\epsilon,\delta$ small gives a lower approximation to (9) with arbitrarily small total shortfall in units of $T$, by continuity of the limit law. Its predicted total is $(\lambda/2+o(1))T$ by the uniform law of $\overline F(W)$. Terms outside the stated interior may be set to zero when evaluating (9) and then the trims removed in these limits.

To verify the corresponding upper bound on total mass, the argument in main §19 still applies. The omitted primes through $r$ have expected log mass $O(\log r)=o(Z)$ and are unchanged. On all rows, and separately on indices divisible by an old giant, the old and new band logs divided by $Z$ converge empirically to independent copies of $W$. Indeed the old factorial counts at fixed orders use products $\exp(O(Z))=T^{o(1)}$, also after marking one giant. For the new strips bounded away from zero the mean pair total variation error is $O(\sum_q(1/q^2+1/(qT)))=o(1)$ there by the pair calculation of main §19. The small log remainder is bounded by its first moment. Hence the signed limit is continuous and symmetric. Since $h=o(Z)$ and $\eta L/Z\to\infty$, this proves $f/T\to1/2$ and the stated donor total. The lower approximation with matching total proves the aggregate absolute-error assertion in (9).


## 5. Counting the actual low-load slots

Use the numerical windows $h\le D_d<2h$ and $j\in J_d$. First allow every such $d$ and impose residual roughness through $e^2$. For a site set
$$
 N_j=\#\{q\in\mathcal B:q\mid n+j\},\qquad
 \mathcal L_z=\{j:N_j\le 2G+z\sqrt{2G}\}.
$$
We establish that a split cap $B_z$ keeps essentially just the slots on $\mathcal L_z$, to additive $o_{\Pr}(rT)$. The same statement holds for the merged cap in the zero-exterior case. This is a statement about **all numerical slots**, so errors may be used before or after choosing the donors.

First there is a domination valid for any fixed exterior. Write $d=d_0a$ with $a=[d]_{\mathcal B}$. There are at most $2T/d_0$ positions on the frozen $d_0$ progression. The remaining divisibility has probability $1/a$, and conditional on it the band hits of the residual $v=(n+j)/d$ are independent with probabilities $1/q$. Consequently the expected unfiltered measure of the band patterns is bounded by twice the harmonic sum with weights $T/d$ and independent residual hits. The first hits of the numerical $d$ side under those weights compare with independent hits in total variation, at absolute error $o(T)$ in slot units. Indeed use the second comparison of main §17 with order $\lceil10^5 G\rceil$, harmonic mass $Th$, and $GZ=o(L)$. All products and the total monomial errors fit the stated margins since $h=O(G)$. Equivalently, the factorial tails are $O(Th e^{-10G})$ and rounding costs $T^{o(1)}$. Common hits or squares in the band take negligible mass by $\sum_{q>r}q^{-2}=o(1)$ and the corresponding one-modulus comparisons. Thus $N_j=2G+O_{\Pr}(\sqrt G)$ in slot units, and intervals of width $o(\sqrt G)$ carry negligible relative slot mass. This notation in slot units means that for a diverging standardized cutoff the expected exceptional count is $o(rT)$. The argument needs only upper domination. The same comparison shows that a residual prime with log in $(V,Z]$ occurs except for $o_{\Pr}(rT)$ slots. For $d=cP$ this suffices for the singleton and local tests since $c<H_P e^{-h}$ and all such primes are below $|J_P|$.

Let $A(j,d_0)$ denote the full numerical split load. On all but $o_{\Pr}(rT)$ slots,
$$
       \log(A(j,d_0)/r)=N_j\log2-G+O(G^{.45}).                    \tag{10}
$$
We detail how the deterministic and probabilistic parts of main §18 apply, to avoid importing (19). In that argument start the strips at log height $Z_0=(\log r)\exp(G^{.2})$. The length in the strip variable up to the last strip is $G-G^{.2}-O(\log\log r)$ because $\log(Z/\log r)=G-O(\log\log r)$. The gap before $Z_0$ has at most $G^{.35}$ hits except on negligible mass. Both pattern comparisons are available from the preceding paragraph. The part outside the band is fixed by $d_0$ itself. Alternative selectors therefore have log difference at most $h+G Z_0$ above the gap. Given strip counts the odds are $1/(q-1)$ as in main §18. A last change at strip $l$ costs $O((h/Z_0+G)e^{-l})$ per candidate selector. The total number of candidates up to that strip is at most $2^{N_l}$ where $N_l$ counts hits in the strips through $l$. Suffix counts $1.6t-O(G^{.3})$ for $t$ terminal strips, followed by Markov as there, give the upper bound of (10). The extra $\log r$ in the normalization fits the error.

For the lower bound the final-strip first-side hit and the total count give
$$
          Z e^{-G^{.3}}\le \log H_{d_0}\le C G Z                 \tag{11}
$$
after negligible exceptions. The sum of $H_{d_0}$ over this range is $O(TG\log r)$ since $d_0$ avoids the band and the relative sieve density is $O(\rho)$ on every dyadic block. There are $O(GZ)$ such blocks. At least $N_j-O(G^{.4})$ of the band hits have log at most $Ze^{-G^{.4}}$ outside negligible exceptions. They divide $(n+j)/d_0$. Products at order $\lfloor G\rfloor$ fit within $H_{d_0}$. The factorial moment bound at the end of main §18 now counts, for fixed $N$ with $|N-2G|\le G^{.6}$, at most
$$
               H_{d_0}\exp(G-N\log2+O(G^{.4}+\log G))
$$
such cells per $d_0$. Cells with load below $r\exp(N\log2-G-G^{.45})$ contribute negligible mass. This proves (10) and uses no assumption on the size of an actual $n+j$.

For the zero exterior $d_0\mid j$. The number $\Theta_j$ of candidates in (11) dividing $j$ satisfies $\sum_j\Theta_j^2\ll T(G\log r)^{O(1)}$. Indeed $[j]_{\rm out}/d_0$ is a divisor at most $\exp(CGZ)$ with prime factors either $\le r$ or $>e^Z$. Expand pairs by the lcm as in main §19. The log of the Euler product is $O(1+\log\log r+\log G)$. As $\Theta_j$ is fixed and $\mathbb E2^{N_j}\ll e^G$, the retained edges at sites with $\Theta_j>\exp(G^{.48})$ take expected mass $o(rT)$ by the upper half of (10), after first removing exceptional slots. Sites where more than half the mass was removed are negligible as well. Thus (10) holds for the physical load with error $O(G^{.48})$ in this model. The giant pair and physical caps agree on the restricted slots since $j$ has at most one giant. For this step upper bounds from the unrestricted physical load suffice, and a high cell of the restricted type still has its entire numerical load if it contains a specified giant in $d_0$.

It follows that the total number of low slots needing deletion to fit the split caps, and the total number of high slots any split-cap assignment can take, are both $o_{\Pr}(rT)$. Use (10) and discard a strip of width $G^{.49}$ in $N_j$ about the cutoff by the anti-concentration estimate. On the zero exterior the same claims hold at physical caps. On an arbitrary exterior the high-slot upper bound still holds for physical caps, but the low-slot construction need not.

## 6. The carrier-by-carrier optimization

For a given $c=ba$ in the donor range count the low slots $d=cP$ that satisfy the roughness constraint. In aggregate absolute error $o_{\Pr}(rT)$ their counts are
$$
       \frac{2\theta r H_c}{\log H_c}\,
                        \Phi(\sqrt2 z-X_a).                       \tag{12}
$$
We justify the use of a single completion simultaneously for these counts and for the donor weights.

Fix $d$. Condition on $n\bmod d$, which fixes the $H_d+O(1)$ line positions. Their residual quotients are consecutive. At the reassigned primes their initial translates are still independent uniform by the next lifts. At the primes through $e^2$ the allowed indices are now a fixed periodic set of relative density $\theta+O(1/H_d)$, since they are all frozen. On one allowed index the band residual count has a uniform normal approximation with centering $G$ and scaling $\sqrt G$. The line fraction for a count threshold is concentrated about its expectation in mean absolute error $o(1)$, uniformly in the threshold. Indeed for two independent allowed indices the mean total variation cost of replacing their joint hits by independent ones is
$$
       \ll\sum_{q\in\mathcal B}\left(1/q^2+1/(qH_d)\right)
                 \ll 1/r+G e^{-h}=o(1).
$$
Conditional on the indices use the next-lift comparison from main §24, and bound the probability of a difference divisible by $q$ by $O(1/q+1/H_d)$ since the allowed fraction is bounded below. This proves the variance assertion. Common hits with $a$ cost $o(rT)$ in aggregate by §5. The normal approximation applies at the shifted threshold for every numerical $a$. Summing the mean absolute errors is valid since the sum of line lengths is $O(Th)$ and each $d$ identifies at most one $P$. Finally the reciprocal-prime mass in the window is $(1+o(1))h/\log H_c$ by Mertens, uniformly on the range since $h\to\infty$, $h=o(L)$. Every prime of the window lies in the allowed receiving range for every eligible $c$. For formulas on an enlarged numerical range we only need the counts where $M_c>0$. The missing terms when replacing $M_c$ by its approximation cost at most $k$ times the donor approximation error. These observations give (12).

Apply the optimizing lifting theorem in main §13 to precisely the low slots, trimmed first to the relevant caps, and remove the negligible failures of the singleton and local tests. This trimming is at the carrier level. The remaining pooled optimum is the sum over $c$ of the minimum of $k M_c$ and its remaining slot count. Conversely only $o_{\Pr}(rT)$ other slots can contribute. Thus the optimizer changes by $o_{\Pr}(rT)$ when using the untrimmed low counts (12). The lifting theorem is uniform over this choice. In particular it is unnecessary to assume independence between donor and receiver degrees.

On $W_a\le C$ one may replace $\log H_c$ by $\log H_b$ in (12) with relative error $o(1)$. Combine (8) or (9) with (12). The common weight after division by $rT$ is $1/(ab\log H_b)=p_a\mu_b$. Under $p_a$ use §4, then remove the fixed $W_a$ trim using the donor upper bound. Convergence of the bounded expectations in (3) is uniform for $0\le u_b\le 2+o(1)$ by Lipschitz dependence and a finite mesh. These steps prove (1) and (3). All small-probability errors were estimated on the same random completed table, so simultaneous good tables exist. No joint independence of their assignments was required.


For a diverging positive $z$ the lower bound follows by monotonicity and then a fixed-$z$ limit. The matching upper bound drops the cap entirely. At each eligible $c$ the total number of sifted slots before singleton and local tests is $(1+o(1))2\theta rH_c/\log H_c$ uniformly, by the fixed period of the four small primes and the prime sum. Apply the same source minima as above with the normal distribution function replaced by one. This also handles $\alpha>2\theta$. At a diverging negative $z$ the fixed-$z$ upper bounds suffice.

## 7. Robustness of the separation and the open step

In the collapse experiment of §2 put $\alpha=\theta$. For every fixed $0<\delta<1/2-\kappa$ there is one allocation, with the full true conflict constraints, retaining all but $o(rT)$ quota units and respecting **every** grouping of the split cells at a fixed $(P,j)$ into blocks of at most
$$
                  \exp((1/2-\kappa-\delta)r)
$$
cells per block, with the intervention cap $\lfloor r e^{r/2}\rfloor$ per block. Indeed first choose the split allocation with each cell capped at $\lfloor r e^{(\kappa+\delta/2)r}\rfloor$ using the positive endpoint of (3), then sum the bounds. This holds for all groupings chosen after the allocation. Restricting source rows to an arbitrary subfamily preserves all constraints and leaves the **same absolute** $o(rT)$ upper bound on its missing units. Thus every positive-mass subfamily sees near-total service under these intermediate identifications. The physical cap still gives only $O(rT e^{-r/2})$ even before such a restriction.

Moreover every assignment of order $rT$ has, on all but $o(rT)$ edges, at least $\exp((1-\kappa-\delta)r)$ different active exterior parts at the same $(P,j)$, for any fixed sufficiently small $\delta>0$. There are $O(T e^{-r})$ singleton pairs. A hindsight list of the indicated size per pair contributes at most
$$
       O(T e^{-r}\exp((1-\kappa-\delta)r)\, r e^{(\kappa+\delta/2)r})
                     +o(rT)
$$
by the upper half of (10), paying the exceptional numerical slots once. This estimate concerns the simultaneous experiment after reassignment. It does not assert disjoint active parts across different pairs.

The central unresolved issue is **whether the frozen exterior of a genuine zero-density sequence can sustain the merger required by (4) across all these pools**. The arithmetic smoothing lemma deals with the occurrence-weighted sending side before any receiver choices. The sharp split capacity and the contrasting physical behavior isolate a cost which survives that averaging. The exterior second-moment argument in §5 uses the bound on the ordinary index $j$ and only applies to the prescribed zero exterior. Replacing $j$ by $n+j$ there would be unjustified. Neither a universal positive physical lower bound nor a collapsing counterexample follows.

The companion finite check tests the Fourier averages, congruence separation, next lifts and the normalized quota calculation. The arguments above are analytic research proofs, not externally certified results.

