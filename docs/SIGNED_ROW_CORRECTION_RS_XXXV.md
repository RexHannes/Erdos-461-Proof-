# Erdős #461 · Rising Sea XXXV
## False signals from one row and an exact correction to the signed test

1 January 2027. Research proofs for review. The uniform linear bound is unresolved here. No priority or external certification is claimed.

The restricted cancellation proposed in the XXXV signed handoff is **false**. Even with vanishing agreement with every rational of polynomial height, the surviving signed sum can grow as a power. A common physical position is counted in many different translated tests. Theorem A also defeats clipping each lift at one, requiring the starting lift to lie in the prescribed population, and negligible mark deletions common to the candidate phases at each prime.

Theorem B gives a general obstruction. A fixed-degree nonnegative polynomial in the discrepancies on any fixed number of disjoint windows is vulnerable if it separates completely missing products from zero discrepancy. In the stated range **every** low word can be changed on primes of harmonic mass $O(T^{-\epsilon})$ so the polynomial gives a false signal growing as a power of the length. This works while keeping all chosen giant phases and changing the cost of **every possible grid** by a fraction $O(T^{-\epsilon})$. The search here is over phases.

Theorem C subtracts a term **inside** a square. Its signed expansion retains the original denominator scale, its physical values are nonnegative, and it detects any positive mass of cheap phases. Up to vanishing error it measures the old score off a specified set of physical centres, with an explicit term for windows missing their centre. That term vanishes under rational diffuseness. Theorem D proves complete cancellation for the new score on a family where the old one diverges. Theorem E shows how the same full set of fixed-power tests can coexist with a global change in genuine costs. We do not prove cancellation for every prospective collapse.

## 1. Sufficiency tests and arithmetic setup

Let $T$ be an integer tending to infinity, $n\ge0$, $s_i=[n+i]_{<T}$ for $1\le i\le T$, retaining all powers at the indicated primes. Put $f=\#\{s_i\}$, $\Delta=T^{-1}\sum_i(1-\log_T s_i)_+$ and $b_i=[n+i]_{\le\sqrt T}$. A normalized collapse means $f/T+\Delta\to0$. A low word specifies the phases $a_q=-n\bmod q$ and compatible lifts through the square-root range. Capping each valuation at the first power exceeding $T$ preserves equality partitions since a capped hit is unique. CRT realizes such words and arbitrary remaining prime phases by a single nonnegative integer.

Use the primes $\mathcal P=(T^{.89},T^{.90}]$, dyads $[P,2P)$ starting at $T^{.89}$ truncated to the band, $H=T/P,\ h=\lfloor H/8\rfloor$. Write $J_{p,r}=[1,T]\cap(r+p\mathbb Z)$ and $M_{p,r}=\#\{b_i:i\in J_{p,r}\}$. The true phase is $a_p$. Write $B=\{i:T^{.10}\le b_i<T^{.11}\}$ and $N_i=\#\{p\in\mathcal P:p\mid n+i\}$.

* An exact decoder or a perfect cover up to $o(T)$ errors still needs an absolute cost estimate. At $n=0$ the true grids are disjoint, the coverage error is $o(T)$, and the labels on each grid are all different. Indeed $b_i\in B$ implies either $i=b_i$, costing $O(T^{.11})$ rows, or $i=p b_i$ for a prime above the square root. Since $\log_T i\to1$ in probability, prime boundary strips give the stated error in both directions.
* Even a **single** cheap phase with $M_{p,r}/|J_{p,r}|\to0$ gives a shorter genuine collapse. For $m=|J_{p,r}|<\sqrt T$ translate the low residues in the progression parameter at primes $q<m$ using the inverse of $p$ at each power. The resulting consecutive-label count is at most $M_{p,r}$. So an unconditional example of this kind would already disprove the problem.
* Under normalized collapse, $\sum_p M_{p,a_p}=o(T)$ and $\sum_i |N_i-1_B(i)|=o(T)$. Excluding cheap phases on enough primes would suffice without proving anything more about the cover. But an all-phase signed upper bound must control false positives too.

Indeed $z_i=\log_T\operatorname{rad}(s_i)$ has mean $1+O(1/\log T)$ by prime summation. Off the singleton rows $E$, the label divides a nonzero distance below $T$. Removing repeated powers there costs $O(1/\log T)$ in mean by counting $q^k\le T$, $k\ge2$, and summing $2\log q/q^k$. Hence
$$
 .89\sum_{i\in E}N_i\le\sum_{i\in E}z_i\le f+T\Delta+O(T/\log T).
$$
Off $E$ there is at most one prime above $\sqrt T$ with exponent one. A representative of a repeated label retains both the prime and the low part. This proves the cost bound. On repeated rows with such a prime its log price differs from $1-\log_T b_i$ by the deficit. Rows in $B$ lacking such a prime have a fixed deficit. Remove deficits exceeding a small fixed tolerance and bound the boundary strips by prime Mertens, then decrease the tolerance. This proves coverage.

### Normalization descent

Here is a direct verification of the reduction used in XXXII §9. Assume $f=o(T)$ only. Fix small $w>0$, $l=\lfloor1/(2w)\rfloor-1$, and take all products $D$ of $l$ distinct primes with $\log_T q\in[w(1-w),w]$. Their reciprocal mass is bounded below for each fixed $w$. Put $Z_i=\#\{D:D\mid n+i\}$ and $V_i=\sum_{q\le\sqrt T,\ q\mid n+i}\log_T q$. Then $\mathbb E Z^{2+1/l}=O_w(1)$ by counting the underlying prime hits to order $2l+1$, since $(2l+1)w<1$. Also $\mathbb E V^2=O(1)$ by pair counting. If $A$ contains one representative per label, Hölder gives $\sum_{i\in A}Z_i(1+V_i)=o_w(T)$.

Choose a $D$ by averaging with weights $|J_D|$, where $J_D=\{i:D\mid n+i\}$. The mean of $1_A(1+V)$ on this grid is $o_w(1)$. Its length $X=T/D+O(1)$ exceeds $\sqrt T$ by a fixed power factor. The quotient integers are consecutive, and the quotient label at cutoff $X$ is a function of the parent label. Its representative stays on the grid, so the quotient density tends to zero. The mean price in base $T$ of quotient primes through $\sqrt T$ excluding primes of $D$ is $1/2+o_w(1)$ by interval counting. Off $A$ that price is at most $1-\log_T D$, since there $s_i<T$. The price lost on $A$ is $o_w(1)$, and $\log_T X=1/2+O(w)+o_w(1)$. Thus the quotient deficit is $O(w)+o_w(1)$. Diagonal selection gives normalized collapse.


## 2. The observable and the signed identity

Use the bands from [XXXIV §1](https://github.com/RexHannes/Erdos-461-Proof-/blob/7471a9e33a2f083d24c69331c9da3c4ae079be0d/docs/TWO_POSITION_OVERLAP_RS_XXXIV.md). Fix a sufficiently large $j_0$, $d_0=.052/j_0$, $\tau=8d_0\le .0005$, $V=H^{1+\tau}$ and
$$
 b(j)=(1+\tau)/4+jd_0,\qquad
 \mathcal Q_j=(H^{b(j)-d_0},H^{b(j)}],\quad -j_0\le j\le j_0.
$$
These are prime bands inside $\mathcal L=(T^{.018},T^{.035})$. All marks lie between $H^{.19}$ and $H^{.31}$. Write $\mu_j=\sum_{\mathcal Q_j}1/q$. The ordered four-band patterns $\lambda$ have index sum $-2,-1,0$. In each, $d$ ranges over products of four distinct primes, $c_d$ counts orders realizing the pattern, and $H^{1+2d_0}<d\le V$. Put
$$
 m_\lambda=\sum_d c_d/d=\prod_{j\in\lambda}\mu_j+O(H^{-.19}),\quad
 Z_{\lambda,W}(t)=\sum_d c_d\left(|W|^{-1}\sum_{z\in W}1_{t=z\bmod d}-1/d\right).
$$
Patterns include multiplicities. The standard window is $W=[1,h]$ and its subscript may be dropped. At a physical lift $x\in[1,T/2]$ put $t_q=(a_q-x)\bar p\bmod q$. A hit is exactly at $x+pz$. Define
$$
 F_0(t)=\sum_\lambda Z_\lambda(t)^{20},\quad
 \mathcal A(F)=\frac1T\sum_P\sum_{p\sim P}\sum_{1\le x\le T/2} F_P((a-x)\bar p).
$$
Here $p\sim P$ includes the band restriction. $F_P$ in the Fourier statement is common to a dyad.

Define
$$
 \Gamma_C(\mathcal S)=\max_{\substack{|u|\le T^C,\ 1\le v\le T^C\\(u,v)=1}}
     \sum_{\substack{q\in\mathcal S,\ q\nmid v\\va_q=u\bmod q}}\frac1q .
$$
The handoff uses $\Gamma_2(\mathcal L)=o(1)$. It tests whether seven distinct top marks sampled successively with weights $1/q$ have lift residues agreeing with a common reduced $u/v$, $|u|\le H^{1.05}$, $1\le v\le H^{.02}$. Call this probability $R(t)$. Six marks suffice for uniqueness by the determinant bound. The last must agree with $(xv+pu)/v$ in the original coordinates. Therefore $R(t)\le\Gamma_2(\mathcal L)/(\mu_{j_0}-o(1))$ uniformly on physical lifts. In particular $(1-R)F_0$ and $F_0$ are comparable under diffuseness.

Write $F=\sum_{D,K}c_{D,K}e_D(Kt)$ in normalized Fourier coefficients at exact reduced frequencies with $|K|\le D/2$, $e_D(u)=\exp(2\pi\mathrm i u/D)$. Let $a_D$ be the combined low residue. Put $G_T(y)=T^{-1}\sum_{1\le x\le T/2}\exp(-2\pi\mathrm i x y)$ and
$$
 \mathcal R(F)=\sum_P\sum_{\substack{D>1,\ (K,D)=1\\0<|K|\le D H^{-7/8}}}
 c_{D,K}\sum_{\substack{p\sim P\\p\mid K}}
 e_D((K/p)a_D)G_T(K/(pD)).                                      \tag{1}
$$
Coefficients depend on $P$. For $F_0,(1-R)F_0$ and the new test in §6,
$$
                    \mathcal A(F)=\mathcal R(F)+o(1).           \tag{2}
$$

**Audit.** A single interval modulo $d$ has Fourier absolute sum $O(\log(2d))$ by the geometric series bound. Thus $\|\widehat Z\|_1\ll H^\tau\log H$. The complete mean of $Z^{20}$ is $\ll H^{-10+10\tau}(\log H)^{40}$. Indeed at any reduced nonconstant denominator the absolute coefficient sum of $Z$ is $O(h^{-1}\log^2(2V))$ by first summing over multiples of the denominator. For a zero sum of twenty reduced frequencies every prime in their lcm occurs at least twice, so the lcm is at most $V^{10}$. Boundedly many assignments are possible at each lcm. For the rational filter, sampled reduced fractions are distinct modulo the sample product. At fixed $v$ use Möbius inversion on $(u,v)$, leaving intervals dilated by units. Summing the interval estimate over divisors and $v$ costs $O(H^{.02}(\log H)^2)$. The constant coefficient of the filtered nonnegative test is at most that of $F_0$.

For all three tests the Fourier absolute sum is $\ll H^{.04}$ and $D\le H^{23}$, with the new case checked in §6. The constant term costs $o(1)$ even after multiplying by $P\le H^9$ and summing dyads. For a nonconstant frequency write $p b=K+jD$ with $b$ the least signed residue of $K\bar p$. For $j\ne0$ the normalized lift sum is $\ll 1/(H|j|)$. Only boundedly many primes divide each nonzero $K+jD$ by its height and $|j|=O(P)$. These terms cost $O(H^{-1}\log T)$ per frequency. For $j=0$ one must have $p\mid K$, and the omitted large numerators cost $O(H^{-1/8})$ per frequency. This proves (2) with a power saving. It would not justify arbitrary changes of the detector separately for each prime.

For the handoff's sparse-contact calculation, if there are two contacts in a set of size $T^{.55-\delta}$ on each of $N\gg P/\log T$ grids then one deletion per grid leaves sum of squared loads at least $N^2/T^{.55-\delta}$ by Cauchy. This requires positive contacts which reconstruction by absence does not produce. Its seven-mark argument for retention on cheap grids additionally invokes [XIX Theorem A](https://github.com/RexHannes/Erdos-461-Proof-/blob/745febf96dcfa3b390337bf7291079d21ad84984/docs/BILINEAR_CAPTURE_RS_XIX.md). The counterexamples and the new test do not require that upstream theorem.


## 3. Theorem A. Diffuse obstruction even with adaptive deletion of mark mass

Let $\tau=.416/j_0$ and $d_0=\tau/8$ as in XXXIV, with $\tau\le .0005$. Put $\delta=\tau/200$, $K=\lfloor T^\delta\rfloor$, and $x_l=\lfloor T/2\rfloor-K+l$ for $1\le l\le K$. Cycle the primes of $(T^{.018},T^{.035})$ in increasing order through these $K$ centres, using the assigned $x_l$ as position residue. At primes outside this detector range choose independent uniform residues through the first power exceeding $T$, except that any true giant phases and their lifts may be prescribed separately. Take an actual nonnegative CRT representative.

Every reduced rational of height $\le T^C$ agrees with at most one centre exactly. Other agreements require the prime to divide a nonzero integer $B x_l-A$ of polynomial size. This costs $O_C(KT^{-.018})$ reciprocal mass. The mass of one colour in any interval of the marked range differs from its $1/K$ share by at most $2T^{-.018}$ by monotonicity of reciprocals and cyclic balance of prefix counts. Hence the handoff quantity $\Gamma_C(\mathcal L)=O_C(K^{-1}+KT^{-.018})$ at any fixed polynomial height.

Fix a dyad and prime $p$ in it. Allow an arbitrary deletion of $o(1)$ harmonic mass of marks separately at each $p$, uniformly, after seeing the word. The deletion may depend on $p$ but is common to its possible phases. The mark slice
$$
 H^{(1+\tau/2)/4}<q\le H^{(1+\tau)/4}
$$
is the whole band of index zero, inside our detector range. Its mass tends uniformly to a positive constant. At least $K/2$ colours still have harmonic mass $\gg 1/K$ each and hence at least $\gg H^{(1+\tau/2)/4}/K$ marks each. For each retained colour and each anchor
$$
                         x=x_l-pz,\qquad 1\le z\le h,
$$
the single physical point $x_l$ pays for all ordered distinct quadruples from that colour. As the subtracted reciprocal sum stays bounded,
$$
 Z_{0000}((a-x)\bar p)\gg H^{\tau/2}K^{-4}\to\infty .
$$
The $K$ colours have distinct phases modulo $p$. The rational correction $R=o(1)$ uniformly on every anchor by the seventh-mark argument of §2. Consequently even if the nonnegative test value at every lift is clipped to one, its all-anchor mean summed over the band is $\gg K$, and this holds after any such deletions. Without deletions or clipping this gives a lower bound for the actual signed sum via (2). It would be invalid to invoke (2) as stated after arbitrary $p$-dependent Fourier changes.

Even true membership in the low target population can be required at the observed anchor. Here are details, also verifying high cost on the offending grids. Fix $p,l$ and the $h$ anchors displayed above. The fraction meeting the detector primes is at most $\log(.035/.018)+o(1)<.67$ by a union bound and counting each progression modulo $q$. Put $u=.0001$. Of all anchors, erase at most one per prime $q\le T^u$ where the first power above $h$ hits. On the remaining anchors the mean log price of these primes, divided by $h$ when summing, is at most $2u+o(1)$ by the bound $2h/q^k$ through powers at most $h$. Thus at least a quarter of all anchors meet no detector prime and have tiny-prime price at most $.004$. Condition on these tiny residues. At any remaining anchor, there is a fixed positive probability that among all other low primes through $\sqrt T$ exactly one hits, at price in $(.101,.104)$ and to exponent one. This follows by prime Mertens and independent CRT. Such anchors are in $B$.

The number of these events divided by $h$ has variance $o(1)$ uniformly in $p,l$ and in the conditioning. In fact, a resampled prime $q$ changes $O(1+h/q)$ indicators and changes any only with probability $O(\min(1,h/q))$. The independent-input variance bound gives
$$
 O\left(\sum_{q>T^u}^{\sqrt T}
       (1/h+1/q)^2\min(1,h/q)\right)=O(T^{-u}+1/h).
$$
Here the sum is only over random primes. Chebyshev therefore gives $\gg h$ such anchors except with probability $o(1)$. The same variance argument on the entire grid shows that a fraction $(1-.11/.50+o(1))$ of the rows have a prime of price in $(.11,.5]$, by Mertens. They have low labels individually unique within this grid because the prime exceeds the grid length, up to the harmless floor in $H$ (use prices $(.111,.5]$ for a strict power margin and lower bound $.77$). Each of these assertions holds simultaneously outside $o(1)$ mass of pairs with weights $1/(pK)$ by averaging. Thus even the clipped, restricted-anchor test remains $\gg K$ after the deletions by intersecting the retained colours with these good pairs.

Independently, a fixed positive fraction of all $T$ rows have at least three hits at primes of prices $(.34,.40]$ with probability tending to one. For example divide into three fixed bands and require at least one in each. The same variance calculation applies directly to $T$ positions. Each gives a full singleton, proving $f\gg T$. These conclusions coexist on a deterministic word by the probabilistic method. One may now prescribe the true giant phases at one good retained centre at each available prime, since all probabilistic arguments concerned only the low word. Distinct prime lifts are unconstrained. If using one designated centre per prime in advance, the no-deletion statements also hold outside vanishing reciprocal mass by the same expectation argument.


For a simultaneous true-phase version, cycle the giants through the same $K$ centres. With no deletion a preassigned pattern gives the asserted conclusions at its designated lifts outside negligible harmonic prime mass by the same variance estimates. The cyclic assignment is diffuse also on the giant band. The other random primes can be required to give diffuse agreement on **every fixed positive price interval** simultaneously for every fixed polynomial height. Indeed, on $q>T^\epsilon$, the probability of $m$ specified independent agreements is $\prod 1/q$. Summed over choices this is at most $O_\epsilon(1)^m/m!$. Use $m=\lfloor T^{\epsilon/2}\rfloor$, a union bound on the polynomially many fractions, then a diagonal choice over countably many intervals and heights. The construction makes no assertion of normalization. A deletion chosen separately per prime could remove that prime's designated true colour. The adaptive assertion above concerns the sum over all phases, not that one preassigned phase.

Thus $\mathcal R(F_0),\mathcal R((1-R)F_0)\gg K$ in the unchanged example. The same lower order holds for the physical mean even when restricted to $x\in B$ and capped at one, by summing the good pairs. Here and below the cap on a lift follows the computation of its score. Capping before summing the hits within a lift is different.


## 4. What a test sees near a fixed physical row

For any row $y$ define two counts for a pattern. The notation $d\to y$ means $a_d=y\bmod d$.
$$
 C_\lambda(y)=\sum_{d\to y}c_d,\qquad
 U_\lambda(y)=\sum_{d\to y}c_d/d,\qquad
 L_\lambda(y)=C_\lambda(y)/h-U_\lambda(y).
$$
The complete set of marks at $y$ is denoted $A_y$. These objects only use the low word.

**Lemma.** Fix $y$, $|\ell|\le H+2$ and an integer window $W\subseteq[1,h]$ consisting of a consecutive interval of length $h_W\gg H$. At the lift $x=y-\ell p$ we have
$$
 Z_{\lambda,W}((a-x)\bar p)
     =-U_\lambda(y)+1_{\ell\in W}C_\lambda(y)/h_W+e_{p,\ell},
 \qquad \sum_{p\sim P}|e_{p,\ell}|^2\ll P H^{-.14}.               \tag{3}
$$
We can restrict the sum to physical lifts. Constants are uniform in $y,\ell$ and the low word.

**Proof.** All four aligned marks can meet only at $z=\ell$, except for a possible nonzero multiple of $d$ in $z-\ell$. In this range $|z-\ell|\le 2H+2<d$ eventually. At the centre no unaligned mark hits. For $z\ne\ell$, at most five aligned primes hit, since they divide $z-\ell$ and exceed $H^{.19}$.

Exclude $z=\ell$ from the following random comparison. For unaligned primes first replace their offsets in the coordinate $z-\ell$ by independent uniform residues. In a quadruple with aligned part $c$ and unaligned part $e>1$, the expected success rate over the window is $1/(ce)+O(1/(h_W e))$ by counting multiples of $c$ and excluding $\ell$. Since $c\le H^{.93}$, summation costs $O(H^{-.07})$ using the bounded reciprocal mass of all tuples. Thus the reference main term for the unaligned or partly aligned tuples is $m_\lambda-U_\lambda(y)$ with this error.

At one noncentral $z$ the multiplicity of successes has bounded second moment. The at most five deterministic marks and the independent Bernoulli counts of bounded total mean have bounded moments to order eight. In the covariance at distinct $z,z'$ the disjoint random prime sets cancel. A shared random prime in a joint success must divide $z-z'$, giving at most five possibilities each of probability $\le H^{-.19}$. All other marks cost bounded reciprocal sums after grouping equal primes, with at most five deterministic choices per position. For the product of the two expectations the shared-prime cost is bounded by $\sum_{q>H^{.19}}q^{-2}$. The variance of the window mean is therefore $O(H^{-.19}+1/h_W)$.

For integer inputs $u\in[P,2P)$ replace each random residue by $(a_q-y)/u\bmod q$, extending by zero at $q\mid u$. At each unaligned prime this is a permutation. For any one term or pair of terms the probability under complete input residues is exact, by CRT. For specified $z,z'$ the congruences give one class or no class, so each interval average has error $O(1/P)$. The normalized second-moment comparison costs $O(V^2/P)$, negligible since $P>H^8$. Sum the squared deviations from the displayed deterministic prediction, then restrict to primes. At those inputs the model is the actual evaluation. This proves (3).

The prediction includes the negative term even when the window misses $y$. In particular, a distant window with a small systematic negative bias can be multiplied by a large positive signal from another window.

## 5. Theorem B. An obstruction for polynomial tests on disjoint windows

Fix a positive integer number of pairwise disjoint interval windows $W_a\subseteq[1,h]$, each of length $h_a\gg H$. Use the full vector of all $Z_{\lambda,W_a}$. Consider a real polynomial $W^*$ in this vector, with degree $\le d$ fixed and $d\tau\le .01$, and coefficients bounded by $H^{o(1)}$. It may depend on the dyad, even on $p$, with the windows fixed within a dyad. Suppose it is nonnegative at all evaluations, and uniformly
$$
 W^*(0)=o(1),\qquad W^*((-m_\lambda)_{a,\lambda})\ge c>0.       \tag{4}
$$
The latter is the vector seen when all tested products are missing from all windows. The real polynomial is assumed to have fixed finite ambient dimension as determined by the bands and windows. We also allow the rule for selecting the polynomial to inspect the final word, provided these same bounds hold and the polynomial for a prime is common to all its lifts. Only dyad-common tests with the required Fourier estimates can automatically use (2).

**Conclusion.** For some $\epsilon>0$ depending only on the fixed data, from **any** base table one can change primes of reciprocal mass $O(T^{-\epsilon})$ in $\mathcal L$ only, leaving all giant phases fixed. For all but $o(1)$ harmonic mass of $p$, some phase has $\gg H$ lifts in $[1,T/2]$ each scoring $\gg H^{d_0}$, and that phase has $M_{p,r}\gg |J_{p,r}|$. In particular an all-lift little-oh upper bound fails even after clipping each final score at one. Uniformly over the starting table the changes in
$$
 f/T,\quad \Delta,\quad |B\mathbin\triangle B_{\rm old}|/T,\quad
 \sup_{p,r}\frac{|M_{p,r}-M^{\rm old}_{p,r}|}{|J_{p,r}|},\quad
 \Gamma_C(\mathcal L)
$$
are $O(T^{-\epsilon})$ in magnitude, interpreting the third expression as the size of the change. So are the change in $T^{-1}\sum_i |N_i-1_B(i)|$ and the change in $T^{-1}\sum_p M_{p,a_p}$. In particular, a statement that the score is uniformly small on every member of a nonempty class stable under these edits is impossible. If normalized collapse exists, the assertion also applies to that class. It does not manufacture the first collapse.

### Proof by interpolation at several scales

Take $\xi=d_0/(100(d+1))$. In each dyad make a finite array of distinct centres $y$ in $[.40T,.49T]$, indexed by $t$ and all $v_j$ independently on a fixed grid of $4d+1$ distinct numbers in $[1,2]$. Use different centres across dyads. Require no original prime in $\mathcal L$ to hit these centres. This is possible by the union bound since $\log(.035/.018)<1$, with $o(T)$ rounding, and we may require all centres within one interval of length $T^{.05}$. Indeed apply the same count to such a subinterval, since the number of primes is $O(T^{.035})$. Within it take a shorter interval of length $T^{.01}$ with enough initially unhit positions by pigeonholing. Its diameter is smaller than any mark.

At its own dyad assign each such centre a disjoint set of marks in band $j$ of cardinality and harmonic sum
$$
 n_j=\lfloor v_j H^{b(j)-2\xi}\rfloor,\qquad
 u_j=t\mu_j H^{-\xi}+O(H^{-.19}).                              \tag{5}
$$
Here and below the construction uses the original full bands, with no deletion. To see availability, use two fixed relative-width prime intervals near $H^{b(j)}$ and $H^{b(j)-d_0/2}$ inside the band. Divide each into a reserved pool for its request by the following device. Choose a complete dyadic prime bin within a factor four below each indicated endpoint, then split any shared bin evenly among its requests. The number of requests per bin is bounded by a fixed constant because for fixed $j$ and choice of endpoint its log changes by a fixed positive amount at each step. Prime number estimates give $\gg U/\log U$ entries per pool at size $U$. At the upper size there is room for all $n_j$, giving harmonic sum $O(H^{-2\xi})$. Replace entries by primes from the lower pool one at a time. There is enough lower-pool mass, and only $O(H^{b(j)-d_0/2-\xi})=o(n_j)$ replacements are needed. The crossing step costs $O(H^{-.19})$. Assign each selected prime the residue of its centre. Nearby centres have distinct residues at every mark. This gives (5) with total edit mass $O(\log T\cdot T^{-.10\xi})$.

Only rows hit by an old or new changed prime can have label comparisons altered, and the same holds on every proposed grid. The fraction of such rows is at most twice the edit mass plus $O(T^{.035}/H)$ on any grid, since the step is invertible. Equality of labels off this set is preserved by retaining the other lifts. The deficit is bounded by one. This proves the stability assertions with a reduced $\epsilon$.

For a lift with $\ell\in W_a$, (3) and (5) give the following ideal inputs, indexed by window $b$ and pattern $\lambda$. Write $m^*_\lambda=\prod_{j\in\lambda}\mu_j$ and $s_\lambda=\sum_{j\in\lambda} b(j)-1\in[2d_0,\tau]$.
$$
 X_{b,\lambda}=-H^{-4\xi} t^4 m^*_\lambda+
        1_{b=a}(H/h_a)H^{s_\lambda-8\xi}\prod_{j\in\lambda}v_j . \tag{6}
$$
The error is $O(H^{-.04})$ for all but a vanishing fraction of lifts on each window for all but vanishing harmonic prime mass, simultaneously in the finite array. Indeed (3), summed over $\ell$, gives a power saving after Chebyshev and a second averaging over primes. Counting distinct quadruples instead of unrestricted products costs $O(H^{-.19})$ in the harmonic term and $O(H^{\tau-.18})$ after division by $h_a$ in the cardinality term. The polynomial evaluation error is $o(1)$ by $d\tau\le .01$ and the $O(H^\tau)$ bound for inputs.

To check that some ideal input scores highly, put $g(u)=W^*((-u m^*_\lambda)_{b,\lambda})$. Then $g(1)-g(0)\ge c/2$ by (4). By the chain rule some coefficient of $u^l$, $0\le l<d$, in a first partial derivative of $W^*$ evaluated on this line has absolute value bounded below by a fixed constant. Combine identical patterns up to permutation before taking derivatives. Choose the window $a$ and pattern $\lambda$ for that derivative. After substitution (6) the monomial $t^{4l}\prod_{j\in\lambda}v_j$ has coefficient of magnitude
$$
                   \gg H^{s_\lambda-8\xi-4l\xi}\ge H^{d_0}.
$$
Higher Taylor terms have $v$-degree at least eight, and distinct unordered patterns give distinct degree-four monomials. Tensor interpolation on the fixed grid bounds each coefficient by a fixed constant times the maximum absolute sampled value. Nonnegativity at the actual evaluations and the preceding error estimate give the required large positive score. The centre and window may be selected separately for each prime. The grid phase is $y\bmod p$.

Finally, for each centre omit its own hitting marks in the **cost check**. Only $o(1)$ harmonic mass per band is lost. Applied to these remaining marks, (3) has zero prediction on the right. Take $\ell=0$ and window $[1,h]$. For almost all primes every pattern has discrepancy $o(1)$ at every designated centre, by the same estimate, without deleting any actual row or editing the table further. The support lemma in §6 therefore gives a fixed positive cost on all those grids. This proves the theorem.

The condition (4) has content. A detector can evade this theorem by using information inside each window, a nonpolynomial operation before aggregation, or a proof that treats complete absence separately. No bound is asserted against every imaginable signed test.


## 6. Theorem C. Removing a common physical row before squaring

Use the original window $[1,h]$ and the following **dyad-common** CRT test:
$$
 C_{\lambda,z}(t)=\sum_d c_d(1/h-1/d)1_{t=z\bmod d},\qquad
 D_\lambda(t)=\sum_{z=1}^h C_{\lambda,z}(t)^{10},\qquad
 F_\circ(t)=\sum_\lambda\big(Z_\lambda(t)^{10}-D_\lambda(t)\big)^2 .       \tag{7}
$$
In physical coordinates $C_{\lambda,z}(t)=L_\lambda(x+pz)$. We use the factor $1/h-1/d$ to include the missing reciprocal contribution of the aligned products. Subtracting only a raw multiplicity would leave an error multiplied by a large ninth power.

For a given dyad let
$$
 r(y)=\max_j H^{-b(j)}\#(A_y\cap\mathcal Q_j),\qquad
 \mathcal E_P=\{1\le y\le T:r(y)\ge H^{-.003}\}.
$$
A regular lift means that the **entire** grid $J_{p,x\bmod p}$ misses $\mathcal E_P$. Put $\mathcal A_{\rm reg}(F_0)$ for its contribution with the original normalization $1/T$. In the next formula $\mathcal B$ uses triples $(p,x,y)$ where $p\sim P$, $1\le x\le T/2$, $y\in\mathcal E_P$, $p\mid y-x$ and $(y-x)/p\notin[1,h]$:
$$
 \mathcal B=\frac1T\sum_P\sum_{(p,x,y)}\sum_\lambda U_\lambda(y)^{20}.
$$

**Theorem C.** Uniformly on arbitrary low words,
$$
 \boxed{\ \mathcal R(F_\circ)=\mathcal A_{\rm reg}(F_0)+\mathcal B+o(1).\ } \tag{8}
$$
If $\Gamma_2(\mathcal L)=o(1)$ then $\mathcal B=o(1)$. Moreover for some fixed $c_*,c_1>0$,
$$
 \boxed{\ \mathcal R(F_\circ)\ \ge\
 c_1\sum_{\substack{p\in\mathcal P:\ \exists r\\ M_{p,r}\le c_* |J_{p,r}|}}\frac1p-o(1).\ }       \tag{9}
$$
No rational hypothesis is used in (9). The estimate holds for the actual word without substituting an edited word. The regular restriction is a conclusion of the comparison. One cannot simply insert an arbitrary mask into (1).

### Support lemma used here and in Theorem B

We record the argument to make the dependence on absolute cost explicit. With fixed positive upper and lower bounds for the band masses, a sufficiently cheap grid has $\max_\lambda |Z_\lambda|\ge\beta>0$ at every lift. This still holds on fixed-length-fraction windows. Each successful quadruple makes a label unique on the grid, since a repeated distance would be a multiple of $pd>T$. If the cost fraction and all discrepancies tend to zero, the union $S$ of successful offsets has vanishing probability on the window. Let $A_j$ now denote the count of hitting marks in band $j$ divided by its harmonic mass, on a uniform offset. The normalized fourth factorial expectations for all tested patterns are $1+o(1)$. Third moments are bounded by direct counting since products of three marks are below $H^{.93}$. The bottom-band fifth moment is bounded since $5b(-j_0)<1$.

Use the list $B_0=A_0^2$, $B_j=A_j A_{-j}$ and $C_j=A_{j-1}A_{-j}$ for $1\le j\le j_0$. All pairwise inner products restricted to $S$ are at least $1-o(1)$ by the tested factorial expectations. For $U=A_a A_b$, the difference of $U^2$ from its factorial version is $O(U(A_a+A_b))$ by specifying a repeated mark. Since $\|1_S A_j\|_2=o(1)$ by the third moments, $\|1_S U\|_2^2=1+o(1)+o(1)\|1_S U\|_2$. All these norms approach one and the list entries approach each other in restricted $L^2$. Under probability proportional to $1_S B_0^2$, each ratio to $B_0$ tends to one in probability. On the event all are positive, $\prod_{j=1}^{j_0}C_j/B_{j-1}=A_{-j_0}/A_0$. The fourth moment of this last ratio restricted to the event is $o(1)$ by the bottom fifth moment and $\Pr(S)=o(1)$. This is impossible. The sequential argument yields fixed $c_*,\beta$.

### The Fourier cost of (7)

At the complete CRT measure, all moments of any fixed order of the mark count at a single $z$ are bounded by independent Bernoulli counting. Thus $\mathbb E D_\lambda^2\ll h^2 h^{-20}=O(H^{-18})$ by Cauchy. Together with §2 this bounds the constant term of $F_\circ$. Expand the tenth power in $D_\lambda$ **before** summing $z$. A tuple of ten products has lcm $Q\le V^{10}$ and gives the interval indicator $1_{t\bmod Q\in[1,h]}$, as $Q>h$. Its Fourier absolute sum is $O(\log H)$. The total absolute weight of the tuples is $O((V/h)^{10})$, hence
$$
 \|\widehat D_\lambda\|_1\ll H^{10\tau}\log H,\qquad
 \|\widehat F_\circ\|_1\ll H^{20\tau}(\log H)^{20}.
$$
Every denominator is at most $V^{20}$, so (2) applies. No payment of $h$ in the Fourier norm was made for testing the individual locations.

## 7. Proof of the physical decomposition

First, for $H^{-.08}\le v\ll1$ there are $O(1/v)$ rows with $r(y)\ge v$. For one band put $Q=H^{b(j)}$. Distinct rows share at most $O(1)$ marks, since those divide a nonzero difference bounded by $T\le H^{10}$. If $m$ rows each have $\ge vQ$ hits, and $I$ counts incidences on them, Cauchy on the mark degrees gives
$$
             m vQ\le I,\qquad I^2\le Q(I+O(m^2)).
$$
Since $v^2Q\to\infty$ the claim follows. In particular $|\mathcal E_P|\ll H^{.003}$. Also
$$
 \sum_{y\in\mathcal E_P}\sum_{q\in A_y}1/q=O(1),
$$
because repeated incidences cost $O(|\mathcal E_P|^2 H^{-.19})$. The few primes identifying two centres are harmless. Each difference has at most one prime factor in the giant band.

### The small diagonal away from the centres

Fix a pattern and abbreviate $C=C_\lambda$, $L=L_\lambda$. The parent estimate
$$
               \sum_{y\le T} C(y)^9\ll T                       \tag{10}
$$
is for the entire four-mark count. Every term uses a modulus at most $V^9<T$ since $T\ge H^{1/.11}$. Count each by at most twice its reciprocal mass times $T$, grouping the at most 36 prime slots by equalities. Each distinct prime costs only its reciprocal. Also $0\le L\le C/h\ll H^\tau r^4$. Consequently
$$
 \sum_{y\notin\mathcal E_P}L(y)^{20}\ll H^{-.20},\qquad
 \sum_y L(y)^{10}\ll H^{1+\tau}.                              \tag{11}
$$
For the first inequality the rows with $r<H^{-.08}$ cost $O(H^{1+11(\tau-.32)})$ by (10). Dyadic levels above this cost $O(H^{20\tau-79\cdot .003})$ in total. For the second use (10) and $\sup L\ll H^\tau$.

Let $D_{\rm small}$ keep just the $z$ landing outside $\mathcal E_P$. In the physical mean of $D_{\rm small}^2$ the diagonal costs $O(H^{-.20})$ per dyad by (11), since a given row admits at most $h$ lifts per prime. Two different rows admit at most one prime and at most $h$ lifts there. Their total costs $O(H^{2+2\tau}/P)$ per dyad. Thus deleting $D_{\rm small}$ inside the square changes the final mean by $o(1)$ by Cauchy. Indeed $\mathcal A(F_0)\ll H_{\max}^{.04}$ by (1)–(2) up to logarithmic factors, since each nonzero $K$ has boundedly many giant prime factors. The same simple bound or direct centre counting controls the squared large diagonal. More explicitly $\sum_z C_{\lambda,z}\ll V/h$ since each $d$ can succeed at most once, so $D_\lambda^2\ll H^{20\tau}$ on any lift. Lifts through $\mathcal E_P$ have mass $O(H^{.003})$ per dyad. The Cauchy losses are absorbed since $H_{\min}\ge T^{.10}$ and $H_{\max}\le T^{.11}$.

### The remaining large diagonal

Triples with two or more centres on a grid can be discarded from each affected expression. Their mass including multiplicities is $O(|\mathcal E_P|^2/P)$ per dyad by counting ordered centre pairs, and scores are $O(H^{20\tau})$. Off all centres the remaining test is exactly $F_0$.

For a unique centre $y$, (3) predicts $Z_\lambda=L_\lambda(y)$ if $\ell=(y-x)/p$ is in the window and $Z_\lambda=-U_\lambda(y)$ otherwise. Replacing $Z_\lambda$ by the prediction in the square costs $O(H^{19\tau}|e_{p,\ell}|)$ per lift by the polynomial difference bound. Summing over $\ell$, then all centres with (3) and Cauchy, costs $O(H^{.003+19\tau-.07})$ per dyad. In the first case the tenth powers cancel exactly. In the second case the square is $U_\lambda(y)^{20}$. This proves (8). Under the stated diffuseness, $U_\lambda(y)\le(\sum_{q\in A_y}1/q)^4$ and the sum of these harmonic masses over the centres is bounded. Therefore $\mathcal B\ll\Gamma_2(\mathcal L)^{79}\sum_{p\in\mathcal P}1/p=o(1)$. The prime sum here matters when diffuseness is arbitrarily slow.

### Why no positive mass of cheap phases was lost

For a direct proof of (9), for each prime with a qualifying grid choose one. Apart from $O(|\mathcal E_P|^2)$ primes per dyad it meets at most one centre. At least $H/4-O(1)$ lifts are in the first half. At most $h$ have this centre in their window, leaving $\gg H$ usable lifts. There the large diagonal vanishes, and the support lemma gives $F_0\ge\beta^{20}$. The small-diagonal comparison applies even on this subcollection by the same Cauchy bound. Nonnegativity elsewhere and (2) prove (9). This argument needs no inverse theorem on rational phases.

One can also exclude all cheap grids through the centres on all but vanishing harmonic prime mass under diffuseness. Omit their aligned marks in (3), using $\ell=0$ and a forward or backward window according to the physical half containing $y$. Reversing the sign permutes unaligned coordinates in precisely the same proof. The prediction is zero. The omitted mass is $o(1)$ at each centre. Summing (3) over $O(H^{.003})$ centres leaves a power saving, and the support lemma applies. This locates the positive score specifically on grids that avoid all the centres.


## 8. Theorem D. Total cancellation of the repaired statistic on a hostile word

There exist genuine CRT words with $f\gg T$, $\Gamma_C(\mathcal L\cup\mathcal P)=o(1)$ for every fixed $C$, and
$$
 \mathcal R(F_0),\ \mathcal R((1-R)F_0)\ \gg T^{.005\tau},
 \qquad \boxed{\ \mathcal R(F_\circ)=o(1).\ }                    \tag{12}
$$
The last assertion concerns **all lifts of all phases**, including the ones never selected. The true phases can display the large old signal on a fixed fraction of their lifts at every prime. The example differs from the full-colouring construction of §3. Here the entire deterministic planting can be sparse.

### Step 1. A bound with two powers to spare

For any fixed low word and a single pattern, the argument of §2 with 18 powers gives on each dyad
$$
 \frac1T\sum_{p\sim P}\sum_{x\le T/2}|Z_\lambda|^{18}
       \ll H^{18\tau}(\log H)^{36}.                              \tag{13}
$$
Indeed the complete coefficient costs $O(P H^{-9+9\tau}(\log H)^{36})$. The sum of normalized lift absolute bounds over primes for each nonconstant frequency is bounded by a constant using $j=0$ and $j\ne0$ as in (2), including all numerators. This works without diffuseness.

### Step 2. A random thinning of a deterministic table

Use $k=\lceil\log T\rceil$ consecutive centres in $[.40T,.49T]$. First assign **every** prime in $\mathcal L$ cyclically to them as in §3. Write $Z^a$ for this auxiliary deterministic evaluation. Subsequently, independently at every such prime keep its assignment with probability
$$
 \alpha=T^{-\sigma},\qquad \sigma=.024875\,\tau .
$$
Otherwise choose the phase uniformly and independently. At all other low primes choose ordinary independent uniform residues and lifts. Cycle the giant primes through the same centres. All these are joint choices of one integer.

With probability tending to one, in every dyad each centre retains $\gg \alpha H^{b(0)}/(\log T)^2$ marks of band zero. Indeed its top half in ordinary size has $\gg H^{b(0)}/\log H$ primes by the prime number theorem, and binomial concentration applies simultaneously to the polylogarithmic collection. All centres are in $\mathcal E_P$. At $x=y-\ell p,\ 1\le\ell\le h$ for the true centre of $p$,
$$
 Z_{0000}\gg \alpha^4 H^\tau/(\log T)^8 - O(1)
       \gg T^{.0005\tau}/(\log T)^8 .
$$
The retained harmonic mass in $\mathcal L$ is $o(1)$ by Markov. The independent part gives polynomial-height diffuseness by the union estimate in §3. The giant cycle also has that property. Hence (2) gives both lower bounds in (12), with slack after raising to power 20. Independent primes of prices in $(.34,.40]$ give $f\gg T$ as in §3.

### Step 3. Uniform comparison off the centres

Consider any lift whose tested window contains no centre. On each of its physical rows the deterministic auxiliary table has $O(\log T)$ mark hits. Indeed a hit requires a prime divisor of a nonzero difference from one of the $k$ centres. Thus $|Z^a|\ll(\log T)^4$. For the thinned table one has, with probability tending to one, **simultaneously for every such lift and pattern**,
$$
             Z=\alpha^4 Z^a+O(H^{-.04}).                       \tag{14}
$$
To check the mean, expand according to the subset of a quadruple still assigned deterministically. If the whole tuple is kept it contributes $\alpha^4$ times the old discrepancy. Otherwise write its deterministic and fresh parts as $c,e$ with $e>1$. The hit count divided by $h$ has expectation $1/(ce)+O(1/(he))$, since the assigned hits impose one residue modulo $c$ even for several centres. The total error is $O(H^{-.07})$ by $c\le H^{.93}$ and the bounded reciprocal sums.

For concentration cap the number of successful ordered tuples at each row at $(1000\log T)^4$. Outside the centres there are at most $56k$ deterministic hits per row and the independent fresh hits have bounded total mean. The probability that their number exceeds $500\log T$ is smaller than any fixed inverse power of $T$, by the factorial bound. Thus on all these rows jointly the cap makes no change with probability tending to one. The expectation change is also negligible since untruncated counts are polynomially bounded. Resampling one prime affects at most $2(1+h/q)$ offsets. Its influence on the capped average is $O((\log T)^4/q)$, since $q<h$. The sum of squared influences is $O((\log T)^8 H^{-.19})$. The bounded differences inequality at $H^{-.04}$ gives a failure probability $\le 2\exp(-cH^{.11}/(\log T)^8)$. A union bound over all lifts proves (14).

### Step 4. Paying for the number of phases

A pointwise $o(1)$ in (14) would not suffice after summing over all phases. For real $z,w$ satisfying $|z-\alpha^4w|\le E$, either $|z|\le 2E$ or $|z|\le2\alpha^4|w|$. Accordingly
$$
 |z|^{20}\le 4E^2 |z|^{18}+2^{20}\alpha^{80}|w|^{20}.
$$
Use $w=Z^a$ and $z=Z$. On all regular lifts no centre occurs. Bound two powers of $Z^a$ by $O((\log T)^8)$ and apply (13) twice, on the two complete tables. This bounds the regular mean on each dyad by
$$
 \ll(\log T)^{44} H^{18\tau}\big(H^{-.08}+T^{-80\sigma}\big).
$$
Both terms save a fixed power uniformly. Indeed $18\tau<.08$, and $18\cdot .11\,\tau=1.98\tau<80\sigma=1.99\tau$, while $4\sigma=.0995\tau<.10\tau$ was needed for the old score to grow. Summing and applying (8) proves (12). The high probability construction therefore has deterministic realizations. All conclusions concern the same final choice of phases. There is no requirement of finding such a choice effectively at feasible finite $T$.

### Scope of the separation

Theorem D genuinely separates the two tests, but only on a constructed family. For instance it supplies no estimate on a low word having small normalized deficit and a near-perfect cheap cover. The theorem uses independent randomness to prove existence of the control. It does not model a hypothetical collapse by independent randomness.

## 9. What is still sufficient, and what is still missing

For the new test an estimate
$$
                \mathcal R(F_\circ)=o(1)                         \tag{15}
$$
on all putative normalized collapses would finish the problem by (9) and §1. More ambitiously one could ask for (15) on all low words with $\Gamma_2(\mathcal L)=o(1)$. The stronger version would use XIX Theorem A to pass to collapsing words. For that passage take numerator with the opposite sign to the position residue, denominator height $T^2$ and any lower price strictly below $.018$. The independent conditional implication using (9) does not require XIX. Neither version of (15) has been proved.

### A test on the prescribed population

There is a concrete option that also uses actual joint compatibility. For each prime let $\mathcal C_p$ consist of phases with cost at most $c_*|J|$ and with at most $|J|/16$ positions outside $B$. On the original normalized collapse their true phases qualify outside vanishing harmonic mass by §1. Thus even a vanishing total **restricted physical** mean of (7) over these phases would suffice, by the proof of (9) with one qualifying choice per prime. Equation (2) does not Fourier-expand this restriction for free. A proposed cancellation proof must either pay for that restriction or control the full sum. In particular a second moment for occupancy, a bound on list cardinality, or uniqueness of the decoded owner does not give either estimate.

The corrected physical score can in fact be charged to **almost every distinct prescribed row**, using two windows. Use direction $\sigma_x=+1$ up to $T/2$ and $-1$ above it, and two windows $W_1=[1,h]$, $W_2=[h+1,2h]$. Both are physical since $2hp\le T/2$. Evaluate (7) separately on each window at $t_q=\sigma_x(a_q-x)\bar p$, summing its diagonal over that window. Let $V_x$ be the maximum of these scores over both windows and all band primes with $x\bmod p\in\mathcal C_p$, with empty maximum zero. Then a normalized collapse requires
$$
 \boxed{\quad\frac{1}{T}\#\{x\in B:V_x\ge\beta^{20}/2\}
        \longrightarrow\log(.90/.89).\quad}                      \tag{16}
$$
Here $\beta$ works for both windows. In fact the true prime of the row witnesses success except on $o(T)$ rows.

Use only qualifying true phases and discard the centre-pair primes as in (9). At most one of the two windows sees a centre on any remaining incidence. Use the other one. The raw score there is at least $\beta^{20}$. The small diagonal costs $o(1)$ in mean absolute score change by the same calculation as §7. Indeed (11) is unchanged, each position has at most $2h$ lifts per prime per window, and the Fourier bound for the raw moment is unchanged by translation of the window or reversing the input sign and using the second physical half. Thus only $o(T)$ incidences can fail the threshold. All but $o(T)$ true incidences are on uniquely owned rows in $B$ by the coverage error. The total size of $B$ is $(\log(.90/.89)+o(1))T$. This proves (16), with no need for a rational-exclusion result.

Maximizing over phases already known to be cheap would beg the question if an upper bound used their nonexistence. One can relax the maximum to **all** primes with $|J_{p,x\bmod p}\setminus B|\le |J_{p,x\bmod p}|/16$, dropping the cost check entirely, and retain (16). Any attempt to force a gap on this enlarged population must confront the zero-start example. There the true lifts miss all four-mark products and still have high absolute cost. A conclusion under an additional rational-exclusion hypothesis remains a separate problem. Theorem D also works for either translated or reversed window, by identical estimates, so this relaxation does not restore its planted false signal on a positive proportion of all rows.

Across the project the rough partitions and replacement controls explain why normalized and unnormalized statements differ. The exchange and repeat arguments track multiplicity that an overshoot-only detector forgets. The reference-table inequalities charge a change of word. Here an edit of mass $O(T^{-\epsilon})$ already destabilizes the raw analytic statistic without a macroscopic change of **any** grid cost. The correction deals with the same-location contribution on the original word, leaving correlations across genuinely different locations, including grids on which successful products may be almost absent. A bound for those correlations, or an independent source of positive absolute cost on those grids, is the unresolved step.


## 10. Theorem E. A simultaneous change of genuine costs invisible to all fixed-power tests

This final check connects (16) with the small-prime exchange arguments in IX–XX. It concerns a different operation from Theorem B. There the costs were stable while the statistic changed. Here all mark statistics stay **exactly** fixed while the costs can change on essentially the whole family of true grids.

Start with **any normalized sequence**, and fix $k\ge1$. There are $u\to\infty$, $u=o(\log T)$ and $k$ genuine new starts $n_a$, $1\le a\le k$, with the following properties. For all primes above $z=\exp u$ and below $T$ keep the original lifts through the first power exceeding $T$. For $q\le z$ use those of $n+a$. These prescriptions are simultaneous within each table. At every large $T$ all the original giant phases, all fixed-power mark data and both scores at every lift are unchanged. Every new sequence is normalized, its prescribed population changes by $o(T)$ rows, and
$$
 \boxed{\quad
 f(n_a,T)/T\longrightarrow 1/2,\qquad
 \sum_{p\in\mathcal P}\frac1p
 \left|\frac{M^{(a)}_{p,a_p}}{|J_{p,a_p}|}-\frac12\right|\longrightarrow0 .
 \quad}                                                         \tag{17}
$$
The absolute value **inside** the prime sum is important. Even after choosing a subfamily from all the data, its total cost equals half its total length up to $o(T)$. Moreover on the same physical row the events that the new labels exceed $T$ have the following joint law. For any specified $j$ of the $k$ new labels to exceed $T$ and the others to be below $T$, the probability tends to
$$
                           j!(k-j)!/(k+1)!.                        \tag{18}
$$
The corresponding statement with $p b_i^{(a)}>T$ holds on true giant grids with errors tending to zero in harmonic mean absolute value. In particular the favourable signs are not independent fair coins.

**Proof.** The radical price has mean $1+O(1/\log T)$. The power terms through $T$ have bounded mean in natural logarithms and the first larger power at each prime hits at most one row. Hence the radical price tends to one in $L^1$ by normalization, and $\log(s_i/T)=o_{\mathbb P}(\log T)$. This also holds in giant-incidence probability, since $N_i\le z_i/.89$ with $z_i$ the radical price, so exceptional row sets of size $o(T)$ carry $o(T)$ such incidences. On all but $o(T)$ giant incidences there is only the one prime above $\sqrt T$ and it is simple. Indeed two such primes with one in the band have price at least $1.39$, and repeated powers above $T$ were just handled. Thus $s_i=p b_i$ there.

Choose $u$ tending to infinity slowly relative to $\log T$ but large enough that $\log(s_i/T)=o_{\mathbb P}(u)$ on both populations. On a uniform parent row or uniformly on **each individual true giant grid**, the vector
$$
 X_a=u^{-1}\log [n+i+a]_{\le z},\qquad 0\le a\le k,
$$
converges in law to independent copies of a continuous variable. To check this, restrict first to $e^{\eta u}<q\le e^u$ with fixed $0<\eta<1$ and count distinct hits in disjoint intervals of $\log q/u$. For each fixed joint factorial moment, tuples of distinct primes have probability $1/\prod q+O(T^{-.10})$ since the common step is invertible. There are $T^{o(1)}$ tuples. The same prime cannot hit two translates when $q>k$, and diagonals in the independent reciprocal sums have vanishing mass. Prime Mertens therefore gives independent Poisson counts of intensities $dx/x$ on $(\eta,1]$. The factorial moments determine these laws. Approximate the sum of prices by finer intervals. Extra powers contribute $o_{\mathbb P}(1)$ after normalization by $u$, by counting up to the grid length and excluding at most one further hit per prime. The expected first-power contribution below $\eta$ is $O(\eta)+o(1)$. Finally the limiting sum of Poisson points is atomless because the sum of the points above $\eta$ has only one possible atom of mass $\eta$ at zero and the rest is independent. All estimates hold uniformly over the grids. This also proves the parent version.

Ignoring $o(T)$ cap exceptions, the new full log ratios divided by $u$ are $X_a-X_0+o_{\mathbb P}(1)$. The same holds for the ratios $\log(p b_i^{(a)}/T)/u$ on giant incidences. The probabilities of a fixed positive error are small in incidence average there, which suffices. No mean bound on the uncapped logarithm is needed. The independent continuous ranks give (18). For the grid assertion first allow a fixed tolerance around each comparison. The near-tie probability is small uniformly over grids, and the remaining exception probabilities sum to $o(1)$ with weights $1/p$. Now decrease the tolerance. For a positive difference exceeding that tolerance the new label is unique, globally or locally as appropriate. For a negative difference below minus the tolerance, say $-\epsilon$, at most $T e^{-\epsilon u}$ different integers occur globally, or $(T/p)e^{-\epsilon u}$ on the grid. This proves (17). Changing large lifts beyond the caps damages at most $o(T)$ rows or incidences as above. The new log-price change is $o_{\mathbb P}(\log T)$, giving normalization. As in §1 the original prescribed population agrees with the giant incidence up to $o(T)$ errors, using typical log price one and negligible weighted exceptions in place of the repetition argument. The new one does too.

**Sufficiency consequence.** Conditional on the existence of a normalized collapse, these new starts still satisfy the relaxed, cost-blind test following (16) at almost every prescribed position. The witnessing prime remains the same outside $o(T)$ rows since its grid retains near-complete coverage and the scores are identical. Yet its true grid cost fraction now tends to $1/2$ in the sense of (17). This does not disprove the possibility of a contradiction from high-prime data alone. Such a contradiction would have to rule out the entire shared high-prime configuration, including these hypothetical healthy completions. Conversely, simply inferring that all compatible completions are cheap from the cost-blind scores is untenable. The construction unconditionally applies to $n=0$ as well, where full cost changes to half cost. That example has rational agreement.


### Verification

The separate archive records the XXXIV comparison and replays, the supplied signed handoff and checker, and finite tests of the new identities. These verify finite algebra and implementation, not asymptotic estimates. All proofs above are research arguments for independent scrutiny.

