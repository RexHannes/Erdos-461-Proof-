# Erdős #461 · Rising Sea XXI

## How much of a genuine repeat identifies the original label?

31 December 2026 · PR_Huang research series · Proofs for independent review

For integers $T\to\infty$, $n\ge0$, consider the exact labels
$$
 s_i=\prod_{p<T}p^{v_p(n+i)},\quad 1\le i\le T,\qquad f=\#\{s_i\}.
$$
A collapse has $f/T\to0$. It is normalized if $\log s_I/\log T\to1$ in probability for a uniform row $I$. One can equivalently use the radical, since the extra log from powers is tight by discarding squares above a large fixed prime cutoff and bounding each remaining valuation.

Our main result is a sharp prediction transition for genuine repeats, allowing arbitrarily slow collapse. We also give an alternative to the large-height input of [XX](https://github.com/RexHannes/Erdos-461-Proof-/blob/478a23dec9c8110f41d366995e047167b15f6e88/docs/DIVISOR_PREDICTION_RS_XX.md) in the smaller height range needed here. The original [uniform linear bound](https://www.erdosproblems.com/461) is open in this work.

**Reading order.** Section 13 gives a short proof valid for every interval, using only the elementary sieve at the beginning of §2. Section 14.1 compares the two prediction costs on the same draw, including adaptive searches. Sections 9–12 give the sharp scale for actual positions and use the repeat counts in §§6–8. The sections on rational agreement and arbitrary alignment address a separate, more adversarial observation.

### 1. The experiment

Draw $I$ uniformly, let $s=s_I$, and draw $J$ uniformly from the **other** positions with the very same label. Write
$$
 h=|I-J|=sd,\quad H=T/s,\quad D=\log H,\quad
 V=2^{\lfloor\log_2 D\rfloor},\quad l=\log V,\quad
 N(a)=\#\{p\le e^{2V}:p\mid a\}.
$$
Set aside singletons and $D<8$. These have probability $o(1)$ on a collapse by spacing. Let $x_s=\lfloor n/s\rfloor$ and
$$
 j=\frac{n+\min(I,J)}s-x_s=\left\lceil\frac{\min(I,J)}s\right\rceil .
$$
Thus $j$ is the left endpoint's coordinate in the actual $s$-grid. Both $x_s+j$ and $x_s+j+d$ have no prime below $T$. This is an exact equivalence for pairs in the grid at distance $d$ in its own coordinates.

Publish $Y=(h,V,\lfloor D\rfloor,N(s))$. The entire table is known. Both positions are hidden. Add a coarse observation $C_B=\lfloor(j-1)/B\rfloor$ for a positive integer width $B\le V^{10}$ chosen from $Y$. One may even replace $j-1$ by $\epsilon_{s,Y}j+b_{s,Y}$ where $\epsilon_{s,Y}=\pm1$, $|b_{s,Y}|\le 10 e^{\lfloor D\rfloor}$ are integers fixed for each candidate using the whole table. These registrations may try to confuse the candidates.

**Theorem A.** On any normalized collapse put $K=2^{N(h)}/V$ and write $\pi$ for posterior probability at the sampled label. Uniformly in the permitted choices,
$$
 \begin{aligned}
 -\log\pi(s\mid Y)&=\log K+O_{\Pr}((\log l)^2),\\
 -\log\pi(s\mid Y,C_B)&=
       \left(\log K-\left(\log(V^2/B)\right)_+\right)_+
                 +O_{\Pr}((\log l)^2).                          \tag{1}
 \end{aligned}
$$
With $\kappa=2\log 2-1$, the first line is $(\kappa+o_{\Pr}(1))l$. If $B=\lfloor V^\beta\rfloor$ with fixed $0\le\beta<2-\kappa$, a single label can be recovered with probability tending to one. If $2-\kappa<\beta\le10$, even the optimal success probability tends to zero. More precisely set
$$
 B=\left\lfloor V^3\,2^{-N(s)-l-z\sqrt l}\right\rfloor
 \quad\text{clipped to }[1,\lfloor V^{10}\rfloor].
$$
The optimal single-name success probability tends to $\Phi(z)$ at every fixed real $z$, with $\Phi$ the standard normal distribution function.

Thus the leading threshold exponent is $3-2\log 2=1.6137056\ldots$. The observed count $N(s)$ is retained at Gaussian resolution. Near-perfect recovery requires a proof beyond the positive-part formula at zero. We will prove that competing labels almost never occupy the sampled bin in the recovery regime. In the converse regime many genuine labels do.

The main prediction gain uses extra information from a repeat. Sections 9 and 14 explain why its cost cannot simply be erased. We give the argument in full for the normalized setting. The companion on repeat distances also treats unnormalized collapse for the first line of (1).

### 2. A direct rational implication

Put $L=\log T$. For reduced $A/B_0$, $B_0>0$, call a prime matched if $p\mid B_0 n-A$. Suppose
$$
 E=\max(B_0,|A|/T)=T^{o(1)}.
$$
We need only the following restricted inverse statement.

**Theorem B.** On a normalized sequence, if for some fixed $0<a<1/2$ the matched reciprocal mass on $(T^a,\sqrt T]$ is bounded below by a positive constant, then
$$
              \liminf f/T\ \ge\ (1-\log 2)/2.                    \tag{2}
$$
In particular any normalized collapse satisfies the exclusion of such fractions. This proof does not use the mixed bilinear sampling theorem. It gives a weaker constant than XX with that input.

**Proof.** We record the elementary sieve convention used below. In an interval of length $M$, avoiding up to a fixed $r$ classes per prime through $z$ has count bounded above by a constant times $M$ times the independent product if $z\le M^{c_r}$ for sufficiently small fixed $c_r$. For $\log z=o(\log M)$ the relative error is $o(1)$. A zero product is trivial. For details, group primes by $2^{-k-1}\log z<\log p\le2^{-k}\log z$. Total forbidden mass per group is bounded by $C_r$ and its independent avoidance probability bounded below. Multiply even Bonferroni truncations through orders $2(R+k)$. The excess over the indicator is bounded by a sum of products replacing one truncation by its next elementary symmetric term. In the independent model this costs a relative
$O_r(\sum_{k\ge0} C_r^{2(R+k)+1}/(2(R+k)+1)!)$
for large $R$. All expanded moduli are $\le z^{4R+8}$, with at most $r^{\omega(m)}$ classes per modulus $m$ per expansion. Choose fixed large $R$, or let it grow slowly, keeping $z^{4R+8}\le M^{1/4}$. Rounding is negligible by the divisor sum bound $\sum_{m\le X}r^{\omega(m)}\ll_r X(1+\log X)^r$ and Mertens' product estimate. This proof permits independent fractional thinning of prohibited classes as well.

Let $F_i=A+B_0 i$, dropping a possible zero row. Its radical below $T$ has log $L+o_{\Pr}(L)$ by the upper bound $2ET$ on $|F_i|$ and the first moment $L+o(L)$ from counting classes, since primes dividing $B_0$ cost at most $\log B_0=o(L)$. In particular a prime $\ge T$ in $F_i$ is negligible in probability.

We first rederive the part of XX §6 needed here. Divide the radicals below $T$ of $n+i,F_i$ by their gcd, obtaining $U_i,W_i$. For fixed $\tau,\alpha>0$,
$$
 \Pr\{U_i W_i\le T^{1-\tau},\ P^+(U_i W_i)>T^\alpha\}=o(1).          \tag{3}
$$
Here $P^+$ is the largest prime factor with value 1 at 1. Indeed $|\log(U_i/W_i)|\le\lambda L$ except on $o(T)$ rows for fixed $\lambda>0$. Each prescribed coprime pair $U,W$ in range imposes one progression modulo $UW$. Outside its factors, the row avoids the two disagreeing roots at each unmatched prime, or the one available root at a prime dividing $B_0$. Apply the upper sieve through $T^\epsilon$, $\epsilon<\alpha$ small relative to $\tau$. Single out one factor above $T^\alpha$. For fixed other factors its reciprocal sum is $O_\alpha(\lambda+1/L)$ by the log-ratio window and prime summation. Other factors above $T^\epsilon$ cost at most $\prod_{T^\epsilon<p<T}(1+2/p)=O_\epsilon(1)$. At each smaller prime, summing the omission weight $1-r_p/p$ and $r_p$ possible inclusion weights $1/p$ gives one, where $r_p$ counts disagreeing roots. This proves (3) on sending $\lambda$ to zero.

There is some small $u_0>0$ for which the unmatched mass on every $(T^\epsilon,T^{u_0}]$, $0<\epsilon<u_0$, tends to zero, after passing to a subsequence. Indeed take a nonzero subsequential weak limit of the matched exponent measure $\sum p^{-1}\delta_{\log_Tp}$ in the hypothesis. It is dominated by $dx/x$. Near a support point other than a reciprocal integer, choose an interval $(b,c)$ and an integer $k$ with $1/2+3\tau<kb<kc<1-3\tau$ for some $\tau>0$. Products $d$ of $k$ distinct matched primes there have positive total reciprocal mass by expansion, with negligible diagonals. The grids $d\mid F_i$ have bounded multiplicity off the zero row. On each such grid $d$ divides the common radical, hence $U_iW_i\le T^{1-\tau}$ off a negligible population. By (3), an unmatched prime in the indicated low band almost never hits $n+i$ on the grids, taking $u_0<\min(b,\tau)$. Its count has mean the unmatched mass plus $o(1)$ and bounded second moment on every grid by counting classes, since each grid has length at least $T^{3\tau}-1$. Cauchy gives the assertion.

Now take **any** $0<\epsilon<b'<1/2$. Choose a new fixed narrow exponent interval below $\min(\epsilon,u_0)$ and a new fixed number of factors so their products $d$ have exponents strictly between $1/2$ and $1-b'$ with fixed margins. The preceding paragraph supplies positive matched product mass. For every unmatched $T^\epsilon<q\le T^{b'}$, count $d\mid F_i,\ q\mid n+i$ together. The products $dq$ are below $T$ by a power, so each count is $(1+o(1))T/(dq)$ even after excluding the zero. Such rows are negligible by (3), using a new $\tau$. Their multiplicity is bounded on rows with $\log s_i\le 2L$. On the exceptional rows the number of $d$ is still bounded and the number of $q$ is uniformly integrable since the log radical divided by $L$ has limit one in probability and in mean. Hence the unmatched mass tends to zero. Sending $b'\uparrow1/2$ proves full agreement up to $\sqrt T$ away from exponent zero.

Choose $z=T^{o(1)}$ tending to infinity, $z\ge B_0$, with unmatched mass $o(1)$ between $z$ and $\sqrt T$. Squares of primes in this range cost $o(1)$ by counting. Define the low multiplier
$$
                W=\prod_{p\le z}p^{v_p(n+i)-v_p(F_i)}.
$$
Its half-weighted win probability $\Pr(W>1)+\Pr(W=1)/2$ is at least $1/2-o(1)$, also on conditioning on **any** $q\mid F_i$ for $\sqrt T<q<T^{1-\eta}$ at fixed $\eta>0$. More precisely the conditional and unconditional probabilities differ by $o(1)$ uniformly.

Indeed for either sampling law the low valuations have total variation distance $o(1)$ from independent uniform prime-adic row coordinates, using the same coordinate for both forms at each prime. Fix a large lower cutoff $P_0$ and record residues to a large fixed depth there. Higher valuations below this cutoff cost arbitrarily little by counting. Above $P_0$ squares cost $O(1/P_0)+o(1)$. The product of the remaining primes hit by either form is $\le T^{\eta/3}$ off $o(1)$ probability by the mean of its logarithm, $O(\log z+1)$, in either model. For each retained exact pattern, require one progression at the hits and the full avoidance conditions at all other primes. The progression has polynomial length and the relative sieve estimate at the start of this section applies uniformly. Summing, then removing the truncations, proves the comparison. In the model reflection exchanges the two roots at every $p\nmid B_0$ and the remaining primes only increase $W$.

Write $a_T$ for the unconditional half-weighted probability. Summing the conditional comparison, the half-weighted mass lost by excluding every prime $\sqrt T<q<T$ from $F_i$ is at most $a_T\log 2+O(\eta)+o(1)$ by the union bound and prime summation. Remove also the negligible larger factors and errors mentioned above. On the remainder $s_i\ge |F_i|W$. Thus $s_i>|F_i|$ or equality, scored with weights one and one half respectively, gives total at least $T(1-\log 2)/2-o(T)$ after sending $\eta$ to zero. This score is at most $f$. In fact equal labels imply $2B_0s_i\mid F_i-F_j$ because the cofactors are odd. Only two opposite ties can share a scored label. This proves (2) by the subsequence principle.

### 3. An inverse theorem on the true label grid

On a normalized collapse, for each fixed $C>0$ we claim that with probability tending to one over the original row, simultaneously for every pair of integers $0<|b|\le e^{CV}, |a|\le e^{CV}$,
$$
       \sum_{\substack{V^4<p<T\\p\mid b x_s-a}}\frac1p=O_C(1).       \tag{4}
$$
The upper cutoff can be lowered freely. At zero difference divisibility by every prime is understood. The signs of $b$ are immaterial. A bounded right side above a polynomial in $V$ is important here. Simply cutting off at $\log T$ may lose a positive fraction of $\log V$.

We give the details of the simultaneous assertion. We can restrict to $V\to\infty$, $V\le v_*=o(L)$ with deterministic endpoints leaving $o(1)$ probability. Write $r_s=n-sx_s$. A hit in (4) implies a hit for the parent fraction
$$
                       (sa+b r_s)/b                                  \tag{5}
$$
except possibly at primes dividing $b$. These exceptional primes above $V^4$ cost $o(1)$. The reduced height satisfies $B_0\le T^{o(1)}$, $|A|\le T^{1+o(1)}$, and every prime factor of $s$ exceeding $e^{CV}$ is captured.

**Two common prime factors.** We will use the following rule twice. For any list of $T^{o(1)}$ distinct reduced fractions of these heights, a typical $s$ cannot have all its prime factors of fixed positive exponent captured by any one member. In detail use the band $T^\alpha<p<T^{1/5}$ for fixed small $\alpha$. Two fractions share $O_\alpha(1)$ such primes by their cross difference. Discarding all shared primes costs $T^{-\alpha+o(1)}$ in row probability. The remaining disjoint capture sets have bounded total reciprocal weight and maximum weight $o(1)$ by Theorem B. The chance of two primes from any single set hitting a row is bounded by twice the sum of the squared weights, hence is $o(1)$, by counting multiples of the prime pairs. The chance of fewer than two hits in the whole band tends to zero in the successive limits $T\to\infty$, $\alpha\downarrow0$, by the mean $\log(1/(5\alpha))+o(1)$ and variance at most the mean plus $o(1)$. This proves the rule for lists capturing all primes above any deterministic subpower threshold.

**Large test primes.** Above $L^2$, the reciprocal intersection for any two distinct fractions (5) is $O(1/(L\log L))$. A list of $O(\log L)$ fractions therefore covers all those matching at mass at least 1 there, by applying inclusion-exclusion to the first $\lceil 3\log L\rceil$ such fractions and using Mertens. The rule just proved excludes all these lifts at once. The whole range $L^{1/2}<p\le L^2$ costs $O(1)$. For $V^4\ge L^{1/2}$ this proves (4).

**Small test primes.** Put $Q=\prod_{p\le L^{1/2}}p$. For each dyadic $V<L^{1/8}$ let $\mathcal B_V$ be the residues $x\bmod Q$ for which some $a,b$ in (4) give reciprocal sum exceeding 1 in $V^4<p\le L^{1/2}$. Under uniform residues
$$
             |\mathcal B_V|/Q\ll_C e^{-V^3/2}.                      \tag{6}
$$
For a fixed pair ignore divisors of $b$ at cost $O_C(V^{-3})$. The indicators elsewhere are independent with probabilities $1/p$. The exponential moment at parameter $V^3$ costs at most $\exp(O(V^3\sum_{p>V^4}p^{-2}))$. Apply Markov and pay $O(e^{2CV})$ choices.

Here uniformity for the **actual** $x_s$ needs proof. The estimate below transfers tests modulo the entire $Q$ in one step. We include the argument because the law is biased by exact label multiplicities and $V$ need not occupy one scale.

### 4. Transfer below the logarithmic cutoff

Write $\mathcal P,\mathcal S$ for primes whose log lies respectively in $[L^{.80},L^{.85}]$ and $[L^{.60},L^{.65}]$, and $A_P,A_S$ for their reciprocal sums, both $\asymp\log L$. Put $k=100$. On a set of rows of probability $1-o(1)$ the label admits at least $c_k A_P A_S^k$ ordered markings
$$
                  s=c p S,\quad p\in\mathcal P,\quad
       S=s_1\cdots s_k,\qquad s_j\in\mathcal S\ \text{distinct}.
$$
This follows by counting the first two moments on the original interval. For every such marking we may also require that $(c,n\bmod c)$ does not belong to a line containing $\ge T e^{-L^{.97}}$ points of the graph $(m,n\bmod m)$, $1\le m\le T$. Indeed there are $O(e^{2L^{.97}})$ such lines by pair counting. Lattice spacing and the vertical span give slopes with numerator and denominator $O(e^{L^{.97}})$. Every fixed-power prime factor of $s$ remains in $c$ and is captured by the reduced intercept (reduce the line equation modulo that prime, which exceeds the slope denominator), of denominator $T^{o(1)}$ and numerator $\le T^{1+o(1)}$ in absolute value. Apply the two-prime rule of §3. The deletion is common to all $V$ and markings.

By the elementary upper sieve of §2 applied to the remaining cofactor in length $H$, the multiplicity satisfies
$$
                      m_s\ll H/D.                                 \tag{7}
$$
For $V<L^{1/8}$ all eligible $c$ lie between $T e^{-L^{.89}}$ and $T$. To upper bound the probability that $x_s\bmod Q\in\mathcal B_V$ on retained rows, it suffices by (7) to bound, up to a constant depending on $k$,
$$
 \frac1V\sum_c\frac1c\,\mathbb E_{p,S}
  1_{\rm elig}\,1_{\mathcal B_V}(\lfloor n/(cpS)\rfloor\bmod Q).
                                                                    \tag{8}
$$
Here $c$ runs over that range with rich lines removed, the independent draws use normalized reciprocal weights and eligibility means distinct small draws and $V\le\log(T/(cpS))<2V$. Replacing the last indicator by its uniform mean costs at most $O(|\mathcal B_V|/Q)$ for the resulting main term, by summing $1/c$ first on the eligible interval. We show that the centered error is $O(L^{-2})$ per shell.

Sample $k$ independent lists of $\lfloor L^{.10}\rfloor$ draws from $\mathcal S$ and average over the $N=\lfloor L^{.10}\rfloor^k$ choices of one index per list. A repetition anywhere costs $o(L^{-10})$ even after the outer sum by the largest atom. For fixed distinct lists group the $c$ by $m_c=\lfloor n/c\rfloor$ modulo $Q$ and every sampled prime, and by geometric bins of relative width $e^{-L^{.6}}$.

Compute eligibility using one representative per bin. For each fixed $p,S$ a change requires $c$ within that relative width of a boundary, of negligible harmonic mass. There are $\exp(O(L^{.76}))$ groups since $\log Q=O(L^{.5})$. Groups with fewer than $T e^{-L^{.93}}$ elements have negligible harmonic mass even together. Give each remaining group its normalized $1/c$ weights and denote by $\mu_p$ the distribution of $m_c\bmod p$.

**Collision estimate.** Uniformly for each such group,
$$
                   \sum_{p\in\mathcal P}\log p\sum_x\mu_p(x)^2\ll L. \tag{9}
$$
Here is the integer determinant argument, including the loss on singular samples. Put $R=\lceil e^{L^{.85}}\rceil$, $m=\binom{R+2}2$, and draw $m$ independent points from this group. Use the square evaluation determinant on all bivariate monomials through degree $R$. Every line has probability $\ll e^{L^{.93}-L^{.97}}$ by the deletion and bin width. Every real algebraic curve of degree $\le R$ has probability $o(R^{-12})$. To see the nonlinear part, a real irreducible factor of degree $r$ with a smooth real arc has $O(r^2)$ exceptional abscissas from the leading coefficient in the vertical variable, the zeros on the curve of either partial derivative and the implicit curvature numerator
$F_{xx}F_y^2-2F_{xy}F_xF_y+F_{yy}F_x^2$ by Bézout. Identical vanishing on an arc would give a line or a constant-coordinate arc. The remaining graph splits into $O(r^3)$ monotone strictly curved arcs, plus $O(r^3)$ exceptional points. For a factor with no smooth real arc count only singular points by Bézout. On each arc the successive lattice difference vectors have distinct slopes. At most $O(T^{2/3})$ have length $\le T^{1/3}$ and the longer ones satisfy the same bound by total variation. This proves the claimed negligible mass by the group size, also counting the at most $R$ linear factors separately. Conditioning on independent initial rows of the evaluation matrix, the next dependent row must lie on one such curve. The singular probability is thus $o(R^{-9})$.

On a nonsingular sample the determinant has log absolute value $O(mRL)$. Modulo $p$, a class of $u$ rows with common value $x$ lies on $y=n-xc\bmod p$. Taylor expansion in $y-(n-xc)$ at degree $j$ gives a multiple of $p^j$ in a space of dimension $\le R-j+1$. In any nonzero multilinear term the total valuation from the class is at least $u(u-1)/(2(R+1))-u$ by filling lowest degrees first.

Summing against $\log p$ and averaging gives (9) since the expected ordered pair count is $m(m-1)\sum_x\mu_p(x)^2$, the singular loss costs at most its probability times $m^2$ per prime before normalization, and $\sum_{p\le R}\log p=O(R)$. After division by $m(m-1)/(2(R+1))$, the archimedean bound, linear occupancy error and singular error contribute $O(L)$, $O(1)$ and $O(R\Pr(\text{singular}))$ respectively.

For a fixed group and $p$ write $x=m_c\bmod p$ as a least residue. The desired argument is exactly
$$
 \left\lfloor Y_S/S\right\rfloor,\qquad
 Y_S=(m_c-x)p^{-1}\bmod QS
$$
in least residues by successive floor division. All data except $x$ are recorded. Now temporarily draw $x$ uniformly in $[0,p)$. For two distinct index tuples its law modulo $Q[S,S']$, with brackets denoting lcm, has error $O(QSS'/p)$ in total variation. Under exact uniformity the two $Y$'s are reductions of one uniform residue. Conditional on their common residue modulo $g=Q(S,S')$ they are independent. Each of the $Q$ consecutive cells of length $S$ contains $S/g+O(1)$ possible values, so the conditional mean of the centered test is $O(g/S)$, and likewise for $S'$. Both ratios decay faster than every inverse power of $L$ since a prime differs. Thus the uniform second moment of the average of the eligible centered tests (zero elsewhere, denominator $N$) is $O(1/N)$.

At the true $x$, Cauchy costs $(p\sum_x\mu_p(x)^2)^{1/2}$. Its mean over $p$ is $\ll (L^{.20}/A_P)^{1/2}$ by (9). The outer harmonic sum is $O(L)$ and $N=L^{10+o(1)}$, proving the asserted error. Sum (8) over the $O(\log L)$ layers using (6) with $V$ tending to infinity. This proves (4) at every rate of escape.

### 5. The four simultaneous exclusions

For a fixed $(s,h)$ let $P_{s,h}$ consist of all possible $j$ in §1 and put $r_{s,h}=|P_{s,h}|$. Let $s'\ne s$ be any competing integer dividing $h$ in the same unit deficit interval. Write $h=s'd'$. For a typical sampled $s$, simultaneously over these $h,s'$ and either sign,
$$
  \#\{j\in P_{s,h}: \ \pm j+c\in P_{s',h}\}
      \ \ll\ H V^{-4}l^{C_1}\qquad (|c|\le 100H).                 \tag{10}
$$
The same bound holds for $s'=s$ with a translation by $0<|c|<d$. Also $r_{s,h}\ll H V^{-2}l^{C_1}$. Constants $C_i$ below are absolute and may increase.

Indeed the four cofactor forms in $j$ are
$$
     x_s+j,\quad x_s+j+d,\quad x_{s'}\pm j+c,\quad x_{s'}\pm j+c+d'.
$$
Sieve up to $H^{c_4}$ using §2. Internal coincidences occur only at prime factors of $dd'$. For cross coincidences use $s/s'=d'/d=a/b$ reduced, so $b x_{s'}=a x_s+r$, $|r|\le a+b$ by floors. After multiplication by $b$ each coincidence requires
$$
                         p\mid (a\pm b)x_s+r'
$$
for some fixed $|r'|\le e^{10V}$. The coefficient is nonzero and has size $\le e^{10V}$. By (4) the reciprocal sum of collision primes above $V^4$ is bounded. The same-label translation case uses only nonzero differences among $0,d,c,c+d$. For any nonzero integer of size $\le e^{10V}$ its prime divisors above $V^4$ cost $o(1)$. All primes through $V^4$ together cost $\log l+O(1)$. Mertens now bounds the sieve product by $\ll V^{-4}l^{C_1}$. Two forms give the last bound directly.

In particular, different labels cannot align a positive fraction of their **actual** pairs after any allowed registration, provided their individual pair counts are of order $H V^{-2}$ up to powers of $l$. The next step verifies that size at the sampled pair. It would be false to postulate this size for every divisor of a distance.

### 6. Counting the real competitors

Here and in §7 we give the normalized version of the distance argument. All small exceptional probabilities are summed on the dyadic layers $V$, with $l=\log V$ growing in constant steps. For a fixed label there are $m_s$ positions. The probability of a specific pair $(s,h)$ is
$$
             p_{s,h}=\frac{2r_{s,h}}{T(m_s-1)}.                     \tag{11}
$$
The left coordinate is conditionally uniform on $P_{s,h}$. The event $m_s<H/(Vl^2)$ on this layer has unconditional probability $O(l^{-2})$ by summing $1/s$ on the layer. At most $O(TV)$ possible $(s,h)$ occur there by summing $H$. Hence except on vanishing probability,
$$
      (TVl^3)^{-1}\le p_{s,h}\le l^{C_2}/(TV),
      \qquad r_{s,h}\gg H/(V^2 l^5).                               \tag{12}
$$
Use the two-root estimate for the upper probability. Also $d>10V^{10}$ except on vanishing probability by counting the possible differences at any given row with the multiplicity lower bound.

Let $Z=e^{2V}$ and $a$ be the part of $s$ on primes $\le Z$. With probability tending to one, $s/a>Z^2$. Indeed on $V\le v_*=o(L)$ the low log is $o_{\Pr}(L)$ by a first moment on the radical through $e^{2v_*}$ and tightness of powers. For a fixed $a,d$, the complementary part is at most $T/(ad)$ and free of primes through $Z$. The upper sieve (using a smaller fixed power of $Z$ if necessary) gives $O(T/(adV))$ choices when $T/(ad)\ge Z^2$. By (12), on retained pairs the mass at $(a,d)$ is at most
$$
                   l^{C_3}/(V^2 a d).                              \tag{13}
$$
Thus rare events can be discarded by comparison to independent integers $A,B'$ formed from independent prime valuations with probabilities $\Pr(v_p=j)=(1-1/p)p^{-j}$ through $Z$. Their joint masses are $\asymp1/(V^2ad)$. We can absorb any fixed power of $l$ by taking model error $O(l^{-C_3-5})$.

In particular, with probability tending to one
$$
 N(s)=l+O(\sqrt{l\log l}),\quad N(h)=2l+O(\sqrt{l\log l}),\quad
 Q_0=ad/\operatorname{rad}(ad)\le l^{C_4}.                        \tag{14}
$$
Use Chernoff on the prime counts and the bounded $1/4$ moment of the model $Q_0$ by the Euler product. Also the number of prime bases of $ad$ through $(2V)^8$ is $O(\log l)$ by the same comparison and Mertens.

We need the actual number of potential labels at $Y$. With high probability it is at most $Kl^{C_5}$. Indeed every competing $d'$ divides $ad$ and has $|\log(d'/d)|\le1$. Replacing $d,d'$ by radicals costs at most $2\log Q_0$ in log distance, and one radical has at most $Q_0$ lifts because $1+j\le2^j$ for extra exponent $j$. It suffices to bound the probability that a random subset of the support of $ad$ comes this close to $\log\operatorname{rad}(d)$.

Here are details of the short-window estimate. Start with the primes of $d$ and independently toggle every prime of $ad$ with probability $1/2$. Use negative log signs on the initial set, positive signs outside. In the independent integer model, split the primes into bands
$$
             2V e^{-j-1}<\log p\le 2V e^{-j},\quad j\ge0 .
$$
Only $O(l)$ bands are nonempty. With the indicated small model error, every band with primes has at least $1.7j-C_6\log l$ support primes in strictly earlier bands by Chernoff, since the mean is $2j+O(1)$.

Given the factors, let $F_j$ be the probability using bands from $j$ onward only that a prime in band $j$ toggles and the signed sum lies within $u=1+2C_4\log l$ of zero. Its model expectation is $\ll (1+u)e^j/V$. To check, mark one such prime $p$. Its support probability is $\le2/p$, and all other prime states are independent of it. The sum excluding $p$ has interval probabilities at most twice the corresponding unconditional ones for the whole sum on these bands, since the toggle can be off. Now sum $1/p$ over the band with either signed log in an interval of length $2u$ around the required value, using the prime upper bound on unit log intervals. Markov and a union bound thus give $F_j\le l^{C_7} e^j/V$ simultaneously with the required precision. Sum over the earliest toggled band, paying $2^{-1.7j+C_6\log l}$. Since $1.7\log 2>1$, the total is $\ll l^{C_8}/V$ including the empty toggle by (14). This proves the competitor estimate after multiplying by $Q_0 2^{N(h)}$ and transferring by (13).

For the reverse probability estimate, $\sum_{h<T}2^{N(h)}\le T\prod_{p\le Z}(1+1/p)\ll TV$. For fixed $h,V$ there are $O(Vl)$ typical choices of $\lfloor D\rfloor,N(s)$. Hence words with
$\Pr(Y)<2^{N(h)}/(TV^2 l^4)$
cost $O(l^{-3})$ per layer on $N(s)\le3l$. For an upper bound, the conditional mass violating (12) tends to zero in probability, so with high probability at least half the word's mass is bounded via the candidate count and (12). Dividing (12) by the resulting bounds proves the first line of (1), even with error $O_{\Pr}(\log l)$.

### 7. Why the fluctuation is Gaussian

We need
$$
                    \frac{N(h)-N(s)-l}{\sqrt l}
                          \ \Rightarrow\ \mathcal N(0,1).          \tag{15}
$$
Domination by (13) alone cannot transfer this limit. Take independent cofactors from a fixed fibre with $m_s\ge H/(Vl^2)$, temporarily allowing equality. For their uniform measure $\nu$, Fourier orthogonality gives
$$
 \Pr(q\mid k-k')=q^{-1}\sum_{r\mid q}C_r,\qquad
 C_r=\sum_{a\bmod r,\ (a,r)=1}|\widehat\nu(a/r)|^2,\qquad C_1=1 .
$$
Here the $C_r$ denote Fourier energies just in this section. We have $\sum_{r\le H^{1/3}}C_r\ll H/m_s$. Translate the fibre into $[0,H+1]$. The reduced frequencies are $H^{-2/3}$ separated. On disjoint intervals of length $1/(2H)$ bound each squared value by the interval mean plus the integral of the absolute derivative of the squared modulus. Cauchy and Parseval give the asserted bound.

For $D^8<p\le y=H^{l^{-1/4}}$ the full divisor-indicator pattern of $k-k'$ is within $o(1)$ total variation of independent Bernoulli hits with probabilities $1/p$. The expected log of the hit product is $O(\log y)+O((\log y)D^{-8}H/m_s)=o(D)$ by the preceding bound. Discard products $>H^{1/6}$. Prescribe each remaining product and upper-sieve all other primes by the grouped Bonferroni argument of §2 with $R=\lfloor l^{1/8}\rfloor$. All moduli including the prescribed product are $\le H^{1/3}$. The independent upper estimates have uniform relative error $o(1)$. Summed over patterns the total extra error is at most
$$
 \sum_{\substack{q\le H^{1/3}\\q\ \mathrm{squarefree\ on\ the\ band}}}
       \frac{2^{\omega(q)}}q\sum_{r\mid q,\ r>1}C_r
  \ll (\log y)^2 D^{-8}H/m_s=o(1).
$$
Indeed $2^{\omega(r)}/r\le 2D^{-8}$ on this support and the remaining Euler product costs $O((\log y)^2)$. Controlling positive excess suffices for total variation. Removing equality costs $1/m_s$. The independent count has mean and variance $l+O(\log l)$ by Mertens and obeys the bounded-summand central limit theorem. Larger primes of $d$ number at most $l^{1/4}$. The smaller primes and bases shared by $s,d$ contribute $O(\log l)$ outside the discarded event of (14). This proves (15), including conditional convergence at each fixed threshold in probability over the label.

### 8. The bin calculation

Given $Y$, write $H_0=e^{\lfloor D\rfloor}$ so $H_0\le H<eH_0$. For each candidate $s$ let $u_{s,c}$ be its number of left coordinates in bin $c$. For distinct candidates, provided the first satisfies (4),
$$
 \sum_c u_{s,c}u_{s',c}\ll B H_0 V^{-4}l^{C_9}.                  \tag{16}
$$
Indeed coincidence of bins requires registered arguments to differ by one of $2B-1$ integers and (10) applies for each. On the diagonal $s'=s$ add $r_{s,h}$ to the bound for the identical argument, using $B\le V^{10}<d$ for the other translations. That diagonal cannot be dropped.

Here is a detailed probability comparison. At typical words keep only labels satisfying (4), (12), $d>V^{10}$ and the posterior bounds $l^{-C_{10}}/K\le\pi(s\mid Y)\le l^{C_{10}}/K$. The total deleted probability tends to zero with a sufficiently large fixed power from the preceding estimates. Equivalently any needed tight error can be absorbed by $\exp(O((\log l)^2))$. Renormalization affects log probabilities by $o_{\Pr}(1)$ at the sampled word and sampled bin, since the conditional discarded fraction has expectation tending to zero in either experiment. We may thus work with the retained conditional law, of mass at least half before renormalization for typical words. The coordinate remains uniform given $s,Y$, as deletion used only that data.

Use $R=H_0/V^2$, $U=H_0/B$. The bin law at a retained label has support at most $\min(r_{s,h},O(U))$. By (16) and the diagonal, its sum of squared probabilities is
$\ll l^{C_{11}}(R^{-1}+U^{-1})$.
The mixture over labels has support at most $l^{C_{12}}\min(KR,U)$. Its sum of squared probabilities is
$$
                 \ll l^{C_{13}}\big((KR)^{-1}+U^{-1}\big),
$$
because the diagonal weight is at most the largest posterior probability. If a probability law has support at most $Al^c$ and squared mass at most $l^c/A$, the log reciprocal probability of its draw is $\log A+O_{\Pr}(\log l)$, by counting small atoms and Markov on large ones. Apply this first at fixed label, then to the mixture. Bayes' rule gives
$$
 -\log\pi(s\mid Y,C_B)
      =\log K+\log\min(R,U)-\log\min(KR,U)+O_{\Pr}((\log l)^2).
$$
Since $K>1$ with high probability this is (1).

For **unique** recovery, if $KB/V^2\le\exp(-l^{1/4})$, (16) divided by the lower bound on $r_{s,h}$ and summed over the $\le Kl^{C_5}$ rivals bounds the chance that any rival shares the sampled bin by $o(1)$. This also proves unique decoding under additive registration error $<B$ by enlarging the comparison to $O(B)$ shifts. Conversely when $KB/V^2\ge\exp(l^{1/4})$ the sampled posterior tends to zero on that event by (1) and (14). A decoder's chance of naming an atom of posterior at most $\epsilon$ is at most $\epsilon$ in total. Thus recovery there costs $o(1)$ success probability. For the displayed Gaussian choice of $B$ in §1,
$$
     \frac{\log(KB/V^2)}{(\log2)\sqrt l}
       =\frac{N(h)-N(s)-l}{\sqrt l}-z+o_{\Pr}(1).
$$
Use (15) and continuity. For fixed powers use (14). This completes Theorem A.

### 9. A stronger result in physical coordinates

There is a second way around the alignment issue. It uses the original interval directly and removes both normalization and the rational input. It also gives a statistic defined from genuine repeated pairs without designing any messages.

**Theorem C (nearest larger repeat).** Assume only $f/T\to0$. Put $i=\min(I,J)$. Among all positions $i'$ with
$$
                 s_{i'}=s_{i'+h}>s,\qquad 1\le i'\le T-h,
$$
write $R_*$ for the smallest $|i'-i|$, or infinity for an empty set. Then
$$
 \boxed{\displaystyle
         \log(R_*/s)=3l-(\log2)N(h)+O_{\Pr}((\log l)^2).}           \tag{17}
$$
In particular a larger repeat of the very same gap exists with high probability, and
$$
 R_*=s\,V^{\,3-2\log2+o_{\Pr}(1)},\qquad
 \frac{3l-(\log2)(N(s)+l)-\log(R_*/s)}
                 {(\log2)\sqrt l}\ \Rightarrow\ \mathcal N(0,1).       \tag{18}
$$
The same conclusions hold with the strict inequality replaced by $s_{i'}\ne s$ **if** the rival is required to have $\log(T/s_{i'})$ in the same unit interval as $D$. Both targets use original full labels. The larger-label version has no window restriction on the rivals.

The proof uses §§6–7 with the extension in §10 and the diagonal of §8. It does not use §§2–5. In particular the four-root correlations between *different* labels will come from two-dimensional counting here.

**First consequence.** Publish only the integer $h$ and the index of the left position in a fixed equal-cell division of the original interval. Write $M$ for the number of cells, $1\le M\le T$ and define the index as $\lfloor(i-1)M/T\rfloor$. For every collapse, uniformly in deterministic $M$ chosen before the draw,
$$
 \boxed{\displaystyle
    \sup_{\rm decoders}\Pr(\widehat s=s)
               =\Pr(D\le\log M)+o(1).}                             \tag{19}
$$
A decoder attaining this accuracy always takes the **largest** feasible label. In particular, it gets no advice about $D,V,N(s)$ or any prime. With these quantities disclosed down to the precision of $Y$, the Gaussian threshold of §1 holds for physical cells of width $e^{-\lfloor D\rfloor}TB$, uniformly at every speed of collapse.

### 10. Distance counting without normalization

We detail the modification so Theorem C can be checked independently. In (12) the two-root upper bound needs just the two internal shifts $0,d$, valid at every start. Condition (4) is unnecessary. To replace (13), choose the largest prime $q_0$ in $s$. With high probability
$$
           \log q_0\ge L/l^2,\qquad q_0^2\nmid s,\quad q_0\nmid d.
$$
Indeed for $l\ge A$ at any fixed large $A$ count primes of $n+I$ in $(T^{1/A^2},T^{1/4}]$ by the first two moments and send $A$ up. Squares above the threshold cost $o(1)$ since $l\le\log L$. Conditional on a fibre with the preceding lower bound on $m_s$, a difference divisible by $q_0$ has probability $O(Vl^2/q_0)$ by counting positive differences. Summing the upper probability (12) over possible removed $q_0\le T/(ud)$ with $u=s/q_0$ bounds the mass of $(u,d)$ per layer by
$$
                       \ll l^{C_{14}}/(V L u d).
$$
Use independent geometric products through $T$ and $Z$ respectively. This suffices for (14), the small-prime counts, and the prefix lower bounds preceding (15), since restoring $q_0$ adds at most one and no repeated power. The Fourier argument for (15) applies verbatim. It also supplies a prime $q_1\mid d$ with $\log q_1\ge V/l^2$ with high probability, by the diverging reciprocal mass up to $y$ in §7. It occurs simply across $s,d$ by (14).

We need the bound on possible $d'$ in §6 with the enlarged window $|\log(d'/d)|\le 12l$ and $d'\le Z$. In the normalized argument this replaces $u$ in the toggle bound by $O(l)$, harmless. Here is a proof also when $Z$ is macroscopic. In a band of §6 with $V e^{-j}> l^2$ every toggled prime $p$ occurs simply on (14). Choose another prime $q$ with a different coefficient in the signed sum. If $p\mid d$ use $q_0$. If $p\mid s$ and $q_0>Z$ use $q_0$ with zero coefficient. Otherwise for $p\mid s$ use $q_1$ whose coefficient is zero or negative. In the last case $L\le 2V l^2$. Thus in every case $\log q\ge L/(2l^4)$.

Remove both primes from $s,d$ leaving $s_0,d_0$ respectively. Fix their allocation, coefficients $c_p\ne c_q$, and the other toggle bits with total $b_0$. Drop the probability factors of the removed bits. Count
$$
 pq\le X=T/(s_0d_0),\qquad |c_p\log p+c_q\log q+b_0|\le O(l).
$$
Unit log bins of lower endpoints $i,k$ give $\ll e^{i+k}e^j l^4/(VL)$ prime pairs by the size lower bounds, and $O(l)$ possible bin pairs per fixed $i+k$ by the different coefficients. Sum geometrically and then over $s_0\le T,d_0\le Z$, using $\sum1/(s_0d_0)\ll LV$. Averaging the other bits costs no extra factor. By (12) the unconditional integral on good pairs of the toggle probability $F_j$ is $\ll l^{C_{15}}e^j/V$ per layer. For the remaining bands the same bound is trivial. Markov and the same earliest-toggle summation prove, on a set of probability tending to one,
$$
 \#\{d'\mid h:d'\le Z,\ |\log(d'/d)|\le12l\}\le K l^{C_{16}}.          \tag{20}
$$
Repeating with a fixed larger constant in the window is harmless. In the same-unit case $d'$ may exceed $Z$ only if $D'$ leaves the layer, which it cannot since $V,2V$ are integers. This proves the first line of (1) under collapse alone. We also have at most $2^{N(h)}l^{C_4}$ divisors of $h$ through $Z$ without imposing any window, by (14).

### 11. Comparing original positions

Fix a typical sampled pair $(s,h)$. Use $H_0=e^{\lfloor D\rfloor}$. For a competing $s'$ put
$$
               a/b=s/s'=d'/d,\qquad (a,b)=1 .
$$
Thus $a\mid s$, $b\mid d$, $b\le H$. We need $s'>s$ or a competitor in the same unit interval, so $a/b\le e$. Take a width $1\le B\le V^3$. We count pairs of endpoints $j,j'$ at physical distance at most $sB$. Our estimate for **every** $V^{-10}\le a/b\le e$, $a\ne b$, off a vanishing event of sampled $(s,h)$, is
$$
                       \ll B H V^{-4} l^{C_{17}}.                    \tag{21}
$$
For $a/b<V^{-10}$ use instead the upper bound $O(B H a/b)$. Indeed $i'-i$ is a nonzero multiple of $g=(s,s')=s/a$ and has at most $2aB$ choices, each fixing $j$ modulo $b$. Since $H\ge b$, this proves the bound.

**Avoiding a nearly rational slope.** We can exclude the possibility
$$
  1\le r\le H^{1/3},\qquad
  0<|r a/b-t|\le H^{-.85}\quad(t\in\mathbb Z).                     \tag{22}
$$
Indeed $b\ge H^{.85}$. At fixed $H_0$ and fixed $a,b$, there are $O(T/(ab))$ choices of $(s,d)$ by the two divisibilities, counting $s\le T/H_0$, $d\le eH_0$. For each $r,t$ and $b$, there are $O(1+bH_0^{-.85})$ possible $a$ and $1/a\le V^{10}/b$. Hence the sum of $1/(ab)$ for the bad ratios is
$\ll V^{10}(1+\log H_0)H_0^{2/3-.85}$,
using $O(H_0^{2/3})$ choices of $r,t$. Multiply by the upper bound (12) times $T$ and sum over unit intervals. This cost tends to zero. The argument does not assume any randomness of reduced ratios.

**Exact small slope.** If $b\le H^{1/3}$, use each of the $O(aB)$ nonzero integers $m=(i'-i)/g$ separately. In the cofactor variables $k=x_s+j$, $k'=x_{s'}+j'$ we have
$$
                   b k'-a k=m,\qquad a d=b d'=h/g .
$$
The solutions trace a progression with steps $b,a$, in an interval of parameter length $O(H/b)$. If $m=\pm h/g$ the pairs share an original endpoint, impossible for different labels. For all other allowed $m$, the four forms $k,k+d,k',k'+d'$ have four distinct roots except at primes dividing
$$
                   abdd'm(m-h/g)(m+h/g).
$$
This nonzero product has log $O(V)$. Pad to length $\asymp H/b$ and apply the upper sieve of §2 with a small fixed power of $H$. The exceptional primes cost at most a power of $l$ as in §5. Summation gives (21).

**All other slopes.** Dirichlet approximation gives coprime $r,t$ with $1\le r\le H^{1/3}$ and $|\delta|=|r a/b-t|\le 2H^{-1/3}$. The present case and (22) give $|\delta|>H^{-.85}$. We work with the strip
$$
              1\le j\le H+1,\qquad
              |j'-(a/b)j-\alpha|\le B a/b
$$
where $\alpha$ is the fixed intercept coming from the two remainders.

Change to unimodular integral coordinates with first coordinate $m=rj'-tj$. At fixed $m$ the other coordinate moves with step $(r,t)$. The $m$ interval fits in length $O(W)$, $W=H|\delta|+rB$. Each slice fits in length
$$
          O(1+\min(H/r,B/|\delta|))\ll HB/W .
$$
Here $a/b\le e$ is used. We have $H^{.15}\le W\ll H^{.70}$ eventually. Pad to a consecutive interval of $\asymp W$ values of $m$ and each slice to $\asymp HB/W$ integers. Its initial point may be different in every slice.

For clarity, the sieve on this region can be run by the same even truncations as §2, on primes through $H^\epsilon$ for sufficiently small fixed $\epsilon$. At $p$ the independent two-dimensional surviving fraction is
$$
              (1-\nu_p(d)/p)(1-\nu_p(d')/p),
 \qquad \nu_p(x)=\#\{0,x\bmod p\}.
$$
The change of coordinates is invertible modulo every modulus. Discard primes below 5. For a squarefree modulus $q$ in the expansion each prescribed residue pair occurs with count equal to the padded area divided by $q^2$, up to $O(W+HB/W+1)$ by counting the first coordinate then the second. Use identical padded lengths for the second coordinate on all slices. At most $q^2$ residue pairs enter. Fix a large truncation order first and take $\epsilon$ so all moduli are $\le H^{.02}$. Even summing these crude errors over all moduli, the total is $o(H/V^4)$, since both side lengths are at least a constant times $H^{.15}$. The independent upper product is $\ll l^{O(1)}V^{-4}$, with only factors of $dd'$ affecting the usual four-root estimate. This proves (21) and ends the strip argument.

### 12. From intersections to nearest neighbours

Set $B_*=V^2/K=V^3/2^{N(h)}$. By (14) it is $V^{3-2\log2+o_{\Pr}(1)}$. For the lower bound on $R_*/s$ use $B=B_* e^{-(\log l)^2}$, within $[1,V^3]$ on typical pairs. Sum (21) over at most $K l^{C_{16}}$ relevant nearby competitors from (20), and divide by $r_{s,h}\gg H/(V^2l^5)$. This costs $o(1)$. For the remaining ratios $<V^{-10}$, the crude bound of §11 summed over at most $V^{2\log2+o(1)}$ choices costs $o(1)$ as well. These bounds are conditional on the actual sampled $(s,h)$ before drawing its uniform left coordinate.

For the reverse bound, at each word $Y$ divide the original positions into cells of length $BT/H_0$, $B=B_*e^{(\log l)^2}$. For a fixed label its coordinates in one cell differ by at most $eB$. Its bin law has squared mass $\ll l^{C_{18}}(V^2+B)/H_0$ by the diagonal translation argument of §8, valid at arbitrary starts. Use the typical restriction of that section with posterior $\ll l^{C_{19}}/K$, which is available by §10 without normalization. For any decoder, Cauchy over the $O(H_0/B)$ cells, bounding a maximum by a Euclidean norm, gives success probability at most
$$
                \ll l^{C_{20}}\left(\frac{1+V^2/B}{K}\right)^{1/2}.
                                                                    \tag{23}
$$
This tends to zero. But if no larger feasible label shares the sampled cell at this $Y$, taking its largest candidate succeeds. Hence a larger competitor exists with high probability already in the same unit interval and within physical distance $eBs$. This proves (17) and the restricted variant. Equation (15) gives (18). The same two comparisons with a width on either side of $B_*$ by a factor $e^{l^{1/4}}$ give the physical Gaussian threshold. For the lower bound on success the largest-label decoder needs only the cell and its boundaries, even if no other word components are supplied besides $h$.

Finally on $D\le\log M$ the cell of §9 has width $\le s$, which suffices by (17). On $D\ge\log M+5l$ a cell has width at least $V^5s$. For an upper bound give $Y$ away and subdivide the cells to lengths of order $V^3 T/H_0$, retaining any last partial cells. The number of refined cells is still $O(H_0/V^3)$ and (23) applies. To avoid conditioning on an undisclosed fraction of $D$, apply it on $\lfloor D\rfloor\ge\log M+5l-1$. The intervening strip has vanishing probability uniformly in $M$. Indeed (7) and harmonic summation give $O(1/j)$ row mass per unit interval $j\le D<j+1$, $j\ge8$. For $\log M\to\infty$ the strip uses $O(1+\log\log M)$ such intervals, and for bounded $\log M$ use $D\to\infty$ in probability. This proves (19).

### 13. A short uniform theorem at every start

Here is an independent quantitative result. It uses only the elementary sieve, congruences and the true pair weights. Keep every row, even when $f/T$ is positive. A singleton is reported by a dedicated symbol and the decoder must answer “singleton” on that symbol. In every other case it must give the numerical label. Let $P_M$ be optimal success given just $h$ and the physical cell of §9. Write $v=\log M$ and $D=\log(T/s_I)$ without any truncation. Cell indices are always $0,\ldots,M-1$.

**Theorem D.** For all $1\le M\le T$ and $w\ge1$, every decoder satisfies
$$
     \Pr(\text{success},\ D>v+w)\ll (1+w)^{-1/2}.                  \tag{24}
$$
A list of $k$ candidates costs at most an extra factor $\sqrt{k}$. Conversely the largest feasible label rule satisfies
$$
     \Pr(\text{failure},\ D\le v-w)\ll(1+v)^3 e^{-w/3}.              \tag{25}
$$
Consequently, uniformly over all integer starts,
$$
 \Pr(s_I\ge T/M)-O\left(\frac{\log(2+v)}{1+v}\right)
     \ \le P_M\le\
 \Pr(s_I\ge T/M)+O((1+v)^{-1/3}).                                 \tag{26}
$$
The lower bound also holds for the displayed rule. None of these estimates has a hypothesis on the deficit distribution, on rational agreement or on normalization.

**Proof of (24).** For $h>0$ let
$$
  G(h)=\prod_{p\mid h,\ p>2}(1+1/(p-2)).
$$
Expanding over squarefree divisors gives
$\sum_{h<T}G(h)\le T\prod_{p>2}(1+1/(p(p-2)))\ll T$.
Write $r_{s,h,c}$ for the number of actual pairs with left endpoint in cell $c$ and distance $h$. At $D>v+w$, using the two roots in an interval of length $H/M$,
$$
 r_{s,h,c}\ll\frac{H G(h)}{M(1+D-v)^2}.                              \tag{27}
$$
Indeed sieve the two shifted cofactors at a fixed small power of $H/M$ by §2. Odd primes dividing $d=h/s$ change $1-2/p$ to $1-1/p$ with the ratio displayed in $G$. The prime 2 costs a constant. Bounded lengths use counting. Keeping $G$ inside the calculation is what avoids a worst-case logarithmic loss.

For $m_s>1$, set $p_{s,h,c}=2r_{s,h,c}/(T(m_s-1))$. Since $\sum_{h,c}r_{s,h,c}=m_s(m_s-1)/2$, one factor of (27) suffices to give
$$
   \sum_{h,c}\frac{p_{s,h,c}^2}{G(h)}
       \ll\frac{H}{T^2 M(1+D-v)^2}.
$$
Apply Cauchy to the terms selected by the decoder. The first squared factor is $\le kM\sum_h G(h)\ll kMT$. The second is bounded by summing over all deep $s$. Thus squared success on the repeated population is
$$
          \ll k\sum_{s:\log(T/s)>v+w}
                  \frac{1}{s(1+\log(T/s)-v)^2}
          \ll \frac{k}{1+w}.
$$
Use unit log intervals in the last step. Singleton success here costs at most $e^{-v-w}$ by the number of available integers. This proves (24).

**Proof of (25).** Only repeated labels matter. Discard $m_s<H e^{-w/3}$ in $0\le D\le v-w$ at row cost $O((1+v)e^{-w/3})$ by harmonic summation. For fixed $s,d$ and a larger rival $s'$ sharing this gap write $s/s'=a/b$ reduced. As in §11, $a\mid s,\ b\mid d,\ a<b$. The physical distance is less than $T/M=s e^{D-v}$. It is a nonzero multiple of $s/a$, and each such multiple fixes the left $j$ modulo $b\le H$. Thus at most $O(H e^{-w})$ sampled pairs are lost per rival. After division by $T(m_s-1)/2$ this costs $O(e^{-2w/3}/T)$. To sum, count
$$
 \sum_{s,d}\sum_{\substack{a\mid s,\ b\mid d\\ a<b\le e^v}}1
 \ \le\sum_{a,b\le e^v}\sum_{\substack{T e^{-v}\le s\le T\\a\mid s}}
                   \frac{T}{bs}
 \ll T(1+v)^3 ,
$$
where $d\le T/s$. This proves (25). Now (7) costs $O(1/j)$ mass per unit interval about $D=j\ge8$. In (24) take $w=(1+v)^{2/3}$ and in (25) take $w=15\log(2+v)$. This gives (26) by treating bounded $v$ trivially. $\square$

### 14. The remaining comparison is a lower bound

Take $M=1$, so the observation contains **no location information at all**. With $R=\log(T/f)$ the same proof yields
$$
 \frac14(f/T)^2\ \le\
 P_1=\frac{\#\{i:m_{s_i}=1\}}{T}
       +\frac{2}{T}\sum_{h=1}^{T-1}
            \max_{\substack{s\mid h\\ m_s>1}}
                 \frac{r_{s,h}}{m_s-1}
 \ \ll\ \frac1{\sqrt{1+R}}.                                         \tag{28}
$$
Use zero for an empty maximum. For the upper bound take $w=R/2$ for large $R$. On $D\le w$ there are at most $f(1+e^w)$ rows by spacing. For the lower bound at least $f/2$ label names are $\ge f/2$, covering at least that many rows. Guess uniformly among the integers $1\le d\le\lfloor 2T/f\rfloor$ and try $h/d$, answering the singleton symbol correctly. This proves (28). In particular the original uniform lower bound is equivalent to a uniform positive bound on the best single answer to this unlocated observation.

There is a useful further comparison with choosing a modal label at each gap, without any bin. Put
$$
 B_2=\frac{\#\{i:m_{s_i}=1\}}T+
       \sum_{h:\Pr(h)>0}\frac{\sum_s p_{s,h}^2}{\sum_s p_{s,h}},
$$
where only positive distances enter. This is the chance of matching the original label on resampling at the same observed distance, treating the flag as an automatic match. Squaring conditional probabilities and applying Jensen gives $P_1^2\le B_2\le P_1$. A universal positive lower bound for this **specific pair experiment** would settle the problem. Neither the number of divisors of $h$ nor a positive mass of repeated pairs gives that lower bound.

In fact (19) shows where a misleading prediction gain can enter. With $M$ cells the number of distinguishable positions is being paid for separately. If $M$ grows fast enough to locate the relevant label spacing, the recovery can be excellent even when every unlocated predictor fails. The companion on moving prediction shows a second obstruction. On collapse a direct code naming integers through $f\exp(-o(R))$ already recovers the full labels of almost all rows. Giving away the distance and cell in that code would change its information budget. No such step is used here.

Theorem C is stronger than a necessary statement under normalized collapse. Its proof survives restriction to **any** fixed positive fraction of original rows on which $D\to\infty$ in probability, drawing both partners within the restriction and testing rivals there. All counting majorants only decrease, the denominator $T$ in (11) becomes the population size, and exceptional masses cost at most a fixed factor. This provides a genuine adverse control.

To see it, take $b=\sqrt L$ and a positive start congruent to one on primes $e^b<p\le e^{2b}$ and zero on all others below $T$, prescribing each congruence through the first prime power above $T$. On a fraction tending to $(\log 2)/4$ of the rows exactly one band prime divides $i$ and none divides $i+1$. Apart from $o(T)$ errors their labels are $i/p$ and $D\ge b$. The reversed event has the same limiting probability, with labels $i p>T$ outside $o(T)$ errors. Indeed the band counts on $i,i+1$ have independent Poisson limits of mean $\log2$ by fixed factorial moments and CRT, since at each fixed order the number of tuples is $T^{o(1)}$ and shared primes cannot hit both. Squares in the band and $i=T$ cost $o(T)$ rows. Thus the local nearest-repeat phenomenon is compatible with positive global density. A proof must use its extent across the population or another genuinely global restriction.

### 14.1. A joint law for two ways to identify a label

The position theorem also admits a converse against adaptive comparisons. This matters if a predictor chooses its grid after seeing the gap or chooses when to stop. Let $A(s)$ be the rank of $s$ in decreasing order of the multiplicity $m_s$, breaking ties by increasing $s$. The first $a$ names are the optimal $a$-entry dictionary for a random row with no observations. Use the same row and partner as before.

For $b=0,1,\ldots,\lceil\log_2 T\rceil$ split into $2^b$ cells as in §9, allowing empty cells. At each depth take the largest feasible label. Define $Q$ as $2^b$ at the first **correct** answer. It exists on every repeated pair, and that answer stays correct as the cells refine. It need not be identifiable as correct at the time.

**Theorem E.** On any collapse, without a rate or normalization,
$$
  \boxed{\displaystyle
  \log\frac{A(s)Q}{T}=(\log 2)N(h)-3l+O_{\Pr}((\log l)^2).}          \tag{29}
$$
In particular the product of these two costs is $T D^{-(3-2\log 2)+o_{\Pr}(1)}$. After subtracting $(\log2)(N(s)+l)-3l$ from the log ratio and dividing by $(\log 2)\sqrt l$, the limit is standard normal.

There is a precise online interpretation. Even given $Y$, allow a predictor to make adaptive comparisons $i\le x$ at arbitrary thresholds and stop with a single answer after $b$ comparisons. The probability that it is correct **and**
$$
       \log(A(s)2^b/T)<(\log2)N(h)-3l-(\log l)^2                    \tag{30}
$$
tends to zero. With $Y$ available there is a procedure succeeding with probability tending to one within the reverse budget with $+(\log l)^2$. Without $Y$ we assert the lower bound and the first-correct-depth law. The latter alone does not implement a stopping rule. In particular no auxiliary shell is silently provided to a decoder in (26).

**Proof.** First, $\log A(s)=\log s+O_{\Pr}(\log l)$. On the good event $m_s\ge H/(Vl^2)$ of §6, every label $s'$ ranked ahead of $s$ satisfies $s'\ll sl^2$. Indeed spacing first gives $T/s'\gg H/(Vl^2)$, hence $\log(T/s')\ge V/2$ eventually. Use (7) on $s'$ to finish. For the opposite bound, in a unit shell $j\le D<j+1$ the labels with $A(s)<s/l^3$ number at most $T e^{-j}/l^3$. Each has multiplicity $\ll e^j/V$. Sum the resulting $O(1/(Vl^3))$ per shell over the layer and then sum the $O(l^{-3})$ over dyadic layers in the tail. Here and below $V\to\infty$ in probability.

Write $F=(\log l)^2$ and $B_*=V^3/2^{N(h)}$ as before. Both $H_0=e^{\lfloor D\rfloor}$ and $B_*$ are known from $Y$. Consider the depth
$$
       b_-=\left\lfloor\log_2(H_0/B_*)-F/(2\log 2)\right\rfloor .
$$
It is positive on typical words. Truncate an adaptive procedure at this depth, using a dummy guess on unfinished paths. At fixed $Y$ and fixed random seed it has at most $2^{b_-}$ leaves and each leaf is an interval. Refine them by a regular grid of $2^{b_-}$ cells. There are at most twice as many resulting intervals, and each has length at most $T/2^{b_-}+1$. Use (23) with $B=H_0/2^{b_-}\asymp B_* e^{F/2}$. Indeed the diagonal estimate only counts close pairs of coordinates in each label, and summing across disjoint short intervals counts each such pair at most once. The number of intervals has changed by a factor at most two. The upper bound is $O(l^{C_{20}}(1/K+e^{-F/2})^{1/2})=o(1)$ on typical words. Since (30) implies stopping by this depth outside a set of vanishing probability, this proves the online converse. It also excludes $Q\le2^{b_-}$ with high probability, by persistence of the largest feasible answer.

Conversely use $b_+=\lceil\log_2(H_0/B_*)+F/(2\log 2)\rceil$ comparisons to find the regular cell by binary search. Its width is at most $e s B_* e^{-F/2}$. The lower-distance proof of §12 works unchanged with $F/2$ in place of $F$ since it still dominates every fixed multiple of $\log l$. Hence the largest feasible label is correct with high probability. This proves the claimed upper budget and (29). The Gaussian assertion follows from (15). $\square$

A coarser relation holds **at every start** without any side information. Let $P^{\rm dict}_a$ be the mass of the first $a$ names. For integer $M\to\infty$ up to $T$,
$$
               P_M+P^{\rm dict}_{\lfloor T/M\rfloor}=1+o(1).        \tag{31}
$$
Indeed for $a=\lfloor T/M\rfloor$ the mass of the first $a$ names differs from $\Pr(s_I\le a)$ by $O(1/(1+\log M))$. All names up through $a$ fit, and each larger label has multiplicity $O(M/(1+\log M))$ by the one-root sieve and monotonicity of $x/(1+\log x)$ for $x\ge1$, or is a singleton. Equality at $T/M$ costs $O(1/(1+\log M))$ as well. Use (26). On collapse this holds uniformly even for bounded $M$, by (19) and spacing. The upper bound in (26) holds even if the $M$ location intervals are chosen separately for each observed $h$. Intersect them with the fixed cells as in the online proof. This at most doubles the first squared factor in the proof of (24) and preserves (27).

These comparisons describe two separate experiments. Multiplying the costs in (29) cannot give a shorter direct code without also paying to transmit the gap or proving how to produce it at the receiver.

### 15. Audit boundary and references

The starting document was [XX at 478a23d](https://github.com/RexHannes/Erdos-461-Proof-/blob/478a23dec9c8110f41d366995e047167b15f6e88/docs/DIVISOR_PREDICTION_RS_XX.md). Section 2 here rechecks its small-height propagation and odd-cofactor step. Sections 3–4 use a determinant method in the spirit of the quotient sampling in [XV](https://github.com/RexHannes/Erdos-461-Proof-/blob/4dce828318b6826c318a8afdad26ef0a60c36e03/docs/QUOTIENT_LAWS_RS_XV.md) and the series' later sampling arguments. The proofs of C and D require no earlier inverse, no unproved uniform distribution at a moving modulus, and no assertion about how slowly collapse could occur. The elementary sieve argument in §2, Mertens' estimates, CRT and the explicit comparisons above suffice. Theorem A additionally uses the plane curve count and the rational implication. These are research proofs subject to independent scrutiny. The current work proves neither a uniform positive lower bound in (28) nor the existence of a collapsing sequence.
