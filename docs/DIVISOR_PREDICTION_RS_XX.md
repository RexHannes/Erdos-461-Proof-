# Erdős #461 · Rising Sea XX

## Prime prediction, an exact divisor law and the sharp half-density branch

31 December 2026 · PR_Huang research series · Research note for independent review

For an interval of length $T\to\infty$ starting after the integer $n\ge0$, set
$$
 s_i=\prod_{p<T}p^{v_p(n+i)},\qquad
 D_i=\prod_{p<T,\ p\mid n+i}p,\qquad
 f=\#\{s_i:1\le i\le T\}.
$$
Here and below $p$ denotes a prime. All probabilities on rows use a uniform row $1\le i\le T$ unless specified. Normalization means $\log_T D_i\to1$ in probability. Collapse means $f/T\to0$. The [problem](https://www.erdosproblems.com/461) asks whether $f/T$ is bounded away from zero uniformly in $n,T$. It remains open in this work.

**Overview.** Sections 1–6 classify the bottom edge of the affine branch. Sections 7–11 treat the opposite branch and give a separate bound for every start. For a row whose prime names are partially erased, consider predicting the Boolean arrays of the corresponding genuine quotient intervals. On the branch without a polynomial-height rational, the optimal gain under a fixed message budget is governed by the largest allowed divisor of the erased product. This remains true with the entire complementary label disclosed. With all macroscopic primes erased, the limiting gain is a subset-sum functional of the Poisson–Dirichlet law. These results give a test for a rational winner requiring no rational as input.

### 1. Sharp density and stability

We start with an explicit arithmetic hypothesis so that the new argument can be checked independently of previous inverse theorems. Let $A/B$ vary with $T$, reduced, $B\ge1$, and put $F_i=A+Bi$. Suppose
$$
 E=\max(B,|A|/T)=T^{o(1)},\qquad
 \sum_{\substack{T^\epsilon<p<T\\p\nmid Bn-A}}\frac1p=o(1)
 \quad\text{for every fixed }\epsilon>0. \tag{1}
$$
This hypothesis implies normalization. There is no height restriction on $n$. Write $\delta_p=v_p(Bn-A)$, with $v_p(0)=\infty$, and define the disagreement budget
$$
 \Lambda=\sum_{\substack{p<T\\p\nmid B}}p^{-1-\delta_p}.
$$

**Theorem 1.** Under (1),
$$
                        f/T\ \ge\ 1/2-o(1).                         \tag{2}
$$
The equality cases admit the following subsequential classification.

* If $\Lambda$ stays bounded, then $f/T\to1/2$ if and only if $B=1$ eventually, $-A/T\to1/2$ and $\Lambda\to0$. In this case all except $o(T)$ rows have $s_i=|A+i|$.
* If $\Lambda\to\infty$, there is an explicit distribution formula
$$
 f/T = 1/2+\Pr(0<W\le\log E+G)+o(1),                              \tag{3}
$$
where the law below depends only on prime powers, $E$ and $B$. In this regime the proportion with $cT\le s_i\le CT$ tends to zero for every $0<c<C<\infty$. In this regime half density is equivalent to divergence of the budget restricted to $p>E$, as proved in §5.1.

For a general sequence the two tests apply on all subsequences of the indicated types. Every subsequence has a further subsequence of one type. Formula (3) allows unbounded $E$ with no quantitative comparison assumed between its growth and $\Lambda$.

For $p<T$ choose mutually independent $p$-adic uniform $I_p$ (equivalently, compatible uniform residues at all powers). Define
$$
 W=\sum_{\substack{p<T\\ p\nmid B}}\big[v_p(A+B I_p)-v_p(n+I_p)\big]\log p,\qquad
 G=\sum_{p\mid B} v_p(n+I_p)\log p .
$$
For large $T$ all prime divisors of $B$ are below $T$. These variables are independent and $W$ is symmetric. In §6 we give the reduction from agreement on a single fixed low prime band, including the precise input from [XIX](https://github.com/RexHannes/Erdos-461-Proof-/blob/745febf96dcfa3b390337bf7291079d21ad84984/docs/BILINEAR_CAPTURE_RS_XIX.md).

### 2. An absolute comparison in total variation

Choose $z=T^{o(1)}$, $z\ge B$, $z\to\infty$, so the mismatch sum on $z<p<T$ is $o(1)$, by diagonalization in (1). Ignore the possible single zero of $F$. The radical contributed by primes $p<T$ of $F_i$ is at most $2ET$ and its mean logarithm divided by $\log T$ tends to 1. Indeed count one class for each $p\nmid B$, losing $O(\log B)$ for the missing primes and $O(T^{-1}\sum_{p<T}\log p)=O(1)$ for rounding and deleting the zero. Use $\sum_{p<T}(\log p)/p=\log T+O(1)$. Thus this radical is $T^{1+o_{\Pr}(1)}$. The occurrence of any prime factor $\ge T$ of $F_i$ would leave a radical $\le2E$ and so is negligible. A union bound for either linear form at squares above $z$ costs at most $2\sum_{p>z}p^{-2}+2\pi(T)/T=o(1)$, counting only $p<T$. Disagreements above $z$ cost $o(1)$ including rounding. Therefore on all but $o(T)$ rows
$$
 \frac{s_i}{|F_i|}=\prod_{p\le z}p^{v_p(n+i)-v_p(F_i)}.                 \tag{4}
$$
This argument uses neither moments of the full labels nor an upper bound on exceptional multiplicities. The expected log radical from $p\le z$ for either form is $o(\log T)$ by counting, proving the normalization assertion.

The joint law of the valuations on the right of (4) differs by $o(1)$ in total variation from using $I_p$ in place of $i$. We give details for uniformity in both roots. First prescribe the residues at all primes up to a large fixed $P$ to a large fixed depth $j$. The cost of missing a higher valuation is bounded by $\sum_{p\le P}2(p^{-j}+1/T)$, and the remaining primes with a square cost $O(1/P)+o(1)$. It suffices to handle the exact pattern of first-power hits beyond $P$. In either model the expected log of the product of primes hit at either root is $O_{P,j}(1+\log z)$. Discard products $>T^{1/4}$ by Markov. Each remaining pattern specifies one CRT class and avoidance of up to two roots at each unselected prime. The residual progression has length $\gg_{P,j}T^{3/4}$. The probability of the pattern is its independent probability times $1+o(1)$ uniformly, by the following elementary sieve argument.

Group the unselected primes in $(z^{2^{-a-1}},z^{2^{-a}}]$, $a\ge0$. Each group's total forbidden fraction is bounded by an absolute constant $C$ by prime summation. Multiply the even inclusion-exclusion sums through $2(R+a)$ in each group. Their excess above exact avoidance is at most the sum of products replacing one group at a time by its next elementary symmetric term, by telescoping and Bonferroni. In the independent model each group's avoidance probability is bounded below absolutely for $P\ge3$. The combined relative error is thus
$O(\sum_{a\ge0} C^{2(R+a)+1}/(2(R+a)+1)!)$
for large $R$. All moduli are $\le z^{4R+6}$, with at most $2^{\omega(d)}$ classes per modulus per expansion. Take $R\to\infty$ slowly so the level stays below $T^{1/4}$. The sum of rounding errors is then negligible even relative to the avoidance product $\gg(\log(2z))^{-2}$, by $2^{\omega(d)}\le\tau(d)$ and the elementary divisor sum bound. Summing over patterns and removing the fixed truncations proves the assertion. The same argument works on any interval of length $\gg T$.

At each $p\nmid B$ reflection exchanging the two roots shows the difference is symmetric. Its probability of either strict sign is $p^{-1-\delta_p}$, since the two strict events are precisely the two separate root classes modulo $p^{1+\delta_p}$ for finite $\delta_p$. The terms beyond $z$ in $W$ vanish jointly with probability $1-o(1)$. Consequently
$$
 \mathcal L\big(\log(s_i/|F_i|)\big)
       =\mathcal L(G-W)+o_{\rm TV}(1).                               \tag{5}
$$
Give a zero row any dummy value. This is a distributional comparison, with no independence asserted between the actual ratio and the row index.


### 3. Counting labels with the correct parity

Call a nonzero-reference row a win, a tie or a loss according as $s_i$ exceeds, equals or falls short of $|F_i|$. If $s_i=s_j=s$, then the two quotients by $s$ are odd for $T>2$. Hence
$$
                   2Bs\mid F_i-F_j .                                 \tag{6}
$$
Among wins and ties with a common label the only possible collision is the pair $F_i=-F_j=\pm s$ with $B=1$. Thus, writing $U$ for the number of ties unpaired with any other tie and $N$ for the number of distinct loss labels absent among wins and ties, we have the exact count on the nonzero-reference rows
$$
 f_{\ne0}=\#\text{wins}+\tfrac12\#\text{ties}+\tfrac12 U+N .           \tag{7}
$$
An extra zero row changes the label count by at most one. By (5), the first two terms divided by $T$ sum to at least $1/2-o(1)$ by symmetry and $G\ge0$. This proves (2). In particular at equality $U+N=o(T)$. No upper bound on the number of losses in a fibre has been used.

### 4. Rigidity for bounded disagreement

Suppose $\Lambda\le K$ and $f/T\to1/2$. Constants in this section can depend on $K$. For any selection of odd primes coprime to $B$, the probability of no valuation differences on the selection is bounded below by a fixed positive constant, since
$\prod(1-2p^{-1-\delta_p})\ge\exp(-6K)$.
Also $\Pr(G=0)=\prod_{p\mid B}(1-1/p)$, which need not stay positive for growing $B$. We first handle growing $E$ without using this product.

**Bounded height in units of the interval.** If $E\to\infty$ on a subsequence, a positive fraction of the model has $|W|\le\log 2$. Indeed require no odd differences and at 2 require equality if available with probability at least $1/2$, or absolute difference one (probability $1/2$ if $\delta_2=0$ and $2\nmid B$). If $2\mid B$, 2 is absent from $W$. On the symmetric event $|W|\le\log 2$, the expected half-weighted win indicator for $-W$ is exactly half the event probability. The actual ratio is at least $1/2$ throughout this model event even after adding $G$. To see the gain rigorously, use the function
$$
 H(v)=1_{v>0}+\tfrac12\,1_{v=0},\qquad
 H_*(v)=\max(H(v),1_{v\ge-\log 2}).
$$
It is nondecreasing and $\mathbb E H_*(G-W)\ge1/2+c_K$. Apart from $o(T)$ rows, $|F_i|>2T$ when $E\to\infty$ (use the slope if $B\ge E/2$, otherwise the intercept). Every row receiving an upgrade from $H$ to $H_*$ is then a singleton since $s_i>T$. These upgrades are disjoint from all other rows of the same label. Thus $f/T\ge\mathbb E H_*(G-W)-o(1)$ by (5)–(7), impossible. This proves $E=O(1)$.


**Odd $B$ and a displaced 2-adic root.** Now $\Pr(G=0)$ is bounded below. If $B$ is odd and $\delta_2$ is bounded on a subsequence, require $G=0$, all odd differences zero and $v_2(F_i)-v_2(n+i)=1$. The last model event has probability $2^{-2-\delta_2}$. Thus a fixed positive proportion have $F_i/s_i=\pm2$ by (4)–(5). Remove $|F_i|<cT$ with $c$ sufficiently small, costing at most $2cT+1$ rows. Each remaining such label is $\ge cT/2$ and therefore has bounded multiplicity by (6). It cannot occur among wins or ties, since $F_j/s_j$ would have to be an even integer in $[-1,1]$ different from zero. Hence $N\gg T$, a contradiction.

**Unpaired ties.** If $B\ge2$ infinitely often, restrict to a constant $B$. At 2 there is either no comparison or $\delta_2\to\infty$ by the preceding paragraph. The probability of $G=W=0$ is bounded below. All the resulting ties are unpaired by (6), impossible. Thus $B=1$ eventually and $\delta_2\to\infty$.

The positive lower bound on tie probability applies on every interval of length $\gg T$ by §2. The involution taking $F_i$ to $-F_i$ is $i\mapsto-2A-i$. Any failure of $-A/T\to1/2$ leaves along a subsequence an interval of length $\gg T$ whose reflections lie outside the row range. This gives too many unpaired ties. Hence the centre is asymptotically the midpoint.

It remains to exclude a positive total odd disagreement, possibly at primes tending to infinity. Write $K_0=n-A$. In the local model, on the event of equality of both valuations at every $p\le z$, tests at different primes remain independent. At an odd $p$ with finite $\delta_p$, the class
$$
                 F_i\equiv K_0\pmod{p^{1+\delta_p}}
$$
forces $v_p(K_0+F_i)=v_p(F_i)=\delta_p$, yet $v_p(K_0-F_i)>\delta_p$. Its probability conditional on equality at $p$ is $p^{-1-\delta_p}/(1-2p^{-1-\delta_p})$. Thus if the odd budget stays positive, a positive proportion are ties with some such obstruction. For this transfer, at large primes the extra test amounts to a third forbidden or specified class when $\delta_p=0$ (larger depths there have combined probability $\le\sum_{p>P}p^{-2}$). Use the proof of §2 with three classes, taking $P\ge5$, $3^{\omega(d)}\le\tau_3(d)$ and the corresponding third-power logarithmic sieve bound. Equivalently for primes with $\delta_p\ge1$ above $P$, the actual cost is $\le\sum_{P<p\le z}(1/p^2+1/T)$. For a reflected row in range, the extra factor of $p$ prevents it from having label $|F_i|$, exactly. This contradicts $U=o(T)$. Hence $\Lambda\to0$.

Conversely these three conditions make (4) equal to one on $1-o(1)$ of the rows. Counting the absolute values about the midpoint proves sufficiency. Changing $o(T)$ entries changes the number of distinct labels by at most $o(T)$.


### 5. Divergent disagreement and genuine examples

Let $\Lambda\to\infty$. The number of nonzero terms of $W$ has mean $2\Lambda$ and variance at most $2\Lambda$. Condition on their indices and absolute values. The signs are independent fair signs. With $k$ terms, a sum in a given interval of length $\log2$ corresponds to an antichain of positive-sign subsets, since changing one negative sign to positive increases the sum by at least $2\log 2$. A random maximal chain sees at most one such subset, and a given subset of size $j$ is seen with probability $1/\binom kj$. Thus its conditional probability is $\le 2^{-k}\binom{k}{\lfloor k/2\rfloor}=O(k^{-1/2})$. This proves
$$
 \sup_a\Pr(|W-a|\le C)=o(1)
$$
for every fixed $C$, including after convolution with an independent variable.

For small fixed $c>0$, all except $O(cT+1)$ rows have $c\le |F_i|/(ET)\le2$, by the same slope or intercept argument. By (5) and the last concentration estimate, the sign of $\log(s_i/T)$ can therefore be tested using $\log E+\log(s_i/|F_i|)$ with $o(1)$ probability of error, taking $c\downarrow0$ after the length limit. The same calculation makes every fixed multiplicative window about $T$ negligible. Labels above $T$ are singletons and labels below $\eta T$ contribute at most $\eta T$ different values. Letting $\eta\downarrow0$ yields
$$
                 f/T=\Pr(W<\log E+G)+o(1).
$$
Symmetry and the absence of large atoms give (3).

Both mechanisms are realizable. For the first, take $A=-\lfloor T/2\rfloor$, $B=1$, $n=T!+A$. For the second take $A=0$, $B=1$, $z=\exp(\sqrt{\log T})$, $n\equiv1\bmod p$ for $p\le z$ and $n\equiv0\bmod p$ for $z<p<T$. Use any positive CRT lift. Here $\Lambda\to\infty$ by Mertens. The second construction and $n=0$ even have identical top-band bit data for every fixed cutoff $T^\alpha$ with $0<\alpha<1$ eventually. One gives density $1/2$, the other density tending to one. In the first example most mass lies in bounded multiplicative windows as those windows expand. In the second no fixed such window captures positive mass.


### 5.1. The exact equality threshold in the second regime

Write $\Lambda_{>u}$ for the portion with $p>u$. Suppose $\Lambda\to\infty$. If $\Lambda_{>E}\to\infty$, repeat the antichain argument on primes above $E$ conditional on everything else. It works on intervals of length $\max(\log E,\log 2)$. Since $\mathbb E G=\sum_{p\mid B}\log p/(p-1)\le\log B\le\log E$, the width in (3) is tight in those units by Markov. Thus (3) gives half density.

Conversely suppose $\Lambda_{>E}$ stays bounded on a subsequence, so $E\to\infty$. Fix small $a>0$. The sum $\Lambda_{>E^a}$ remains bounded by Mertens. There is probability bounded below of no differences there. Independently, the expected absolute contribution of $p\le E^a$ is at most $2\sum_{p\le E^a}\log p/(p-1)\le(2a+o(1))\log E$. Thus $\Pr(|W|\le\log E)$ stays positive, while $\Pr(W=0)\to0$. By symmetry (3) excludes half density.

All limiting densities in $[1/2,1]$ occur. For fixed $\lambda\ge0$ take $B=1$, $A=\lfloor T\exp((\log T)^{1/3})\rfloor$, $K=(\log T)^{1/3}$. Set $n-A\equiv1\bmod p$ for $p\le\exp(\sqrt{\log E})$ and for $E^K<p\le E^{K\exp(\lambda)}$. At every other $p<T$ require $n-A\equiv0\bmod p^j$ with $p^j>T^2$. These are compatible, (1) holds, $\Lambda\to\infty$, and the first group contributes $o_{\Pr}(\log E)$ in (3). The chance of no differences in the second group tends to $\exp(-2\lambda)$. The probability of any difference there together with $|W|\le\log E$ tends to zero. Ignore differences larger than one valuation step there, of total probability $O(\sum_{p>E^K}p^{-2})$. Sum over a marked nonzero term $\pm\log p$, of either sign with probability at most $1/p$. The law of the remaining sum is dominated by $(1-2/p)^{-1}$ times the unconditional law of $W$, by conditioning on the marked term being zero. Against this common law the possible $\log p$ occupy an interval of length $2\log E$ for each sign. Its reciprocal mass is $O(1/K)+o(1)$ uniformly by Mertens. Symmetry in (3) now gives the limit $1/2+\exp(-2\lambda)/2$.


### 6. From one prime band to (1)

Here the logical dependency changes. We give the connection using the large-height part of XIX, an analytic input independent of §§1–5. It is useful to spell out the exact strength needed. In the language of [XIX §§2–6](https://github.com/RexHannes/Erdos-461-Proof-/blob/745febf96dcfa3b390337bf7291079d21ad84984/docs/BILINEAR_CAPTURE_RS_XIX.md), the following is the input, with constants uniform for fixed parameters.

> If $|A|,B\le T^C$, $E\ge T^\sigma$, and the captured primes $p\mid Bn-A$ in $(T^\xi,\sqrt T]$ have reciprocal sum at least $\gamma>0$, then $\gg T$ rows have $D_i>T^{1+\beta}$ for some fixed $\beta>0$.

Indeed trim a sufficiently thin fixed strip at $1/2$ to keep at least half the mass, decrease the working cutoff exponent if needed, square the remaining mass, remove the diagonal and then the finitely many narrow resonance strips of XIX (6) at a sufficiently small fixed width. The positive mass left has $H=T/(PQ)$ above a fixed power on each dyad pair. Case 1 of the sampling lemma in XIX §4 loses a power per dyad and gives $D_i\ge pq H^{1+2b}\ge T H^{2b}$ on $\gg H$ rows per surviving pair. Every pair divides $F_i$. The zero row costs at most $O(T^{1-\xi}\log T)$ incidences by counting products $\le T^{1-\xi}$ up to a constant, and all other rows carry boundedly many pairs. Thus the overshoot has a fixed power margin. A bare lower bound $f\gg T$ in place of this input would not give the propagation below.

Consider now a normalized sequence with the displayed agreement and polynomial height, dropping the condition on $E$. Necessarily $E=T^{o(1)}$. We recall how to propagate to all primes, giving details to distinguish matching prime names from matching log sizes.

Pass to any subsequence and take a further weak limit of the captured exponent measures within $[\xi,1/2]$. It is nonzero and dominated by $dx/x$ by Mertens. Around a support point not a reciprocal integer choose a narrow band $(a,b]$ and $k$ with $1/2+3\tau<ka<kb<1-3\tau$ for some $\tau>0$ (take $k=\lfloor1/x\rfloor$ at the point). Products $d$ of $k$ distinct captured primes there have positive total reciprocal mass. Their actual grids $d\mid n+i$ have total incidence $\asymp T$ and bounded multiplicity away from $F_i=0$. The zero contributes $o(T)$ as before. Compare the radicals below $T$ of $n+i$ and $F_i$, both normalized by hypothesis and the first paragraph of §2. After cancelling their gcd, the two remainders $U,V$ are coprime. On all except $o(T)$ incidences
$$
 UV\le T^{1-\tau},\qquad |\log(U/V)|\le\lambda\log T
$$
for every fixed $\lambda>0$, since the gcd contains $d$.


For fixed $\alpha>0$ the fraction of ordinary rows satisfying both bounds and having a prime $>T^\alpha$ in $UV$ is $O_{\tau,\alpha}(\lambda+1/\log T)$. Fix $U,V$. They specify one class modulo $UV$ and require avoidance of the remaining disagreeing roots. Sieve just up to $T^\epsilon$ for sufficiently small fixed $\epsilon<\alpha$ relative to $\tau$ by §2 with fixed large $R$. This gives an upper bound by a constant times $1/(UV)$ times the avoidance product. For $p\mid B$ there is only one root, otherwise two at a disagreement. Single out a prime $>T^\alpha$ in one remainder and sum its reciprocal in the log window after fixing all other factors. This costs $O_\alpha(\lambda+1/\log T)$ by Mertens. At small primes the avoidance and inclusion weights sum to one, and higher primes cost at most $\prod_{T^\epsilon<p<T}(1+2/p)=O_\epsilon(1)$. The prime 2 costs a bounded factor. This proves the claim.

Letting $\lambda\downarrow0$ eliminates those rows on the selected grids by bounded multiplicity. For $0<l<u_0<\min(a,\tau)$ the number of hits on mismatching primes $(T^l,T^{u_0}]$ has grid mean their reciprocal mass plus $o(1)$ and bounded second moment by CRT, since grid lengths are $\gg T^{3\tau}$. At every such hit $U$ has a large prime (use $\alpha=l$). Cauchy gives $o(1)$ mismatch mass throughout that band.

Finally fix $0<\epsilon<1/2$. If a positive mass of mismatching $r\in(T^\epsilon,T^{1-\epsilon}]$ remained, descend on each such $r$ to the true grid of length $M=\lfloor(n+T)/r\rfloor-\lfloor n/r\rfloor$ at start $\lfloor n/r\rfloor$. Its fraction
$$
                     \frac{A-B(n\bmod r)}{Br}
$$
is reduced by mismatch and coprimality. It has denominator at least $T^\epsilon$, polynomial height in $M$, and positive agreement from $(T^l,T^{2l}]$ for $l<\min(u_0/3,\epsilon/6)$. This band is below $\sqrt M$. Apply the large-height input at length $M$. The resulting child radicals $>M^{1+\beta}$ lift to parent radicals $\ge r M^{1+\beta}$ **provided $r$ is not counted twice**. In the child the repeated-$r$ exception has at most $M/r+1=o(M)$ rows uniformly. The other slots give fixed-power excess in the parent, with total incidence $\gg T$. But the number of these grids through any row is at most $\epsilon^{-1}\log_T D_i$, uniformly integrable by normalization and convergence of the mean to 1. This is impossible. The upper strip beyond $T^{1-\epsilon}$ costs at most $-\log(1-\epsilon)+o(1)$, so (1) follows by taking $\epsilon$ small. The argument works on a further subsequence of every subsequence and the fraction used throughout is the originally selected one.

Consequently the sharp bound and classification hold for the entire normalized branch recognizable by positive low agreement, subject to the stated analytic input. The signed test in §10 is one way to observe this branch when the true classes are predicted. This does not guarantee a gain. In particular, nothing in (2) gives existence of a polynomial-height approximation on the remaining branch.


### 7. A test using the whole label with selected prime names erased

We now work on a normalized sequence with
$$
 \sup_{\substack{|A|,B\le T^C\\ B>0,\ (A,B)=1}}
 \sum_{\substack{T^\xi<q\le\sqrt T\\ q\mid Bn-A}}\frac1q=o(1)
 \qquad(\xi>0,\ C\ge2\text{ fixed}).                               \tag{8}
$$
Call this the opaque case. Theorems 2 and 3 below use no bilinear input under (8). By §6, the alternative of a positive supremum along a subsequence gives (1) there, using the stated input. In particular (8) is necessary on a normalized collapse. We will only need (8) at small fixed polynomial heights for Theorem 2.

Fix $0<a<b<1$ and $0<\rho<1/8$. On a uniform original row $i$, select **any** subset $S_i$ of the distinct prime factors of $s_i$ in $(T^a,T^b]$. The rule can inspect the whole table and vary with the row. Let
$$
 d_i=\prod_{p\in S_i}p,\qquad c_i=s_i/d_i,\qquad x_p=\log_T p.
$$
Reveal $c_i$ exactly, including powers, and the dyad $[P,2P)$ of each hidden prime in increasing order. Also allow any free tag of $T^{o(1)}$ possible values. The tag and selection rules need not be independent of anything. The decoder can know the entire fixed arithmetic table. Only the index of the sampled row is private. An encoder can send one of $\lfloor T^r\rfloor$ messages, for fixed $0<r<1$.

The prediction target for a hidden $p$ is a genuine quotient mask. Set
$$
 m_p=\lfloor n/p\rfloor,\quad h_p=\lfloor(n+T)/p\rfloor-m_p,\quad
 A_p(k)=1_{\{\exists\text{ prime }q:\sqrt{h_p}<q<h_p,\ q\mid m_p+k\}} .
$$
The decoder outputs for each hidden coordinate a binary template $G(j)$ of length $K_P=\lfloor\rho T/P\rfloor$. Score it against any integer affine reading $k=u+v j$ in $[1,h_p]$, $v\ne0$, with free best alignment **after** the template is fixed. The decoder cannot use this alignment as another input. Define the gain over always answering one by
$$
 g_p=\max_{u,v} K_P^{-1}\sum_{j=1}^{K_P}
  \big(1-A_p(u+vj)-|G(j)-A_p(u+vj)|\big).
$$
One may decline to predict for zero gain. Write $c_*=1-\log 2$ and
$$
        V_i(r)=\max_{d\mid d_i,\ d\le T^r}\log_T d .
$$

**Theorem 2 (fixed message budget).** Under normalization and (8),
$$
 \boxed{\quad
 \sup_{\rm codes}\ \mathbb E_i\sum_{p\in S_i}x_p g_p
           = c_*\,\mathbb E_i V_i(r)+o(1).
 \quad}                                                            \tag{9}
$$
In fact the positive part of the rowwise excess over $c_*V_i(r)$ tends to zero in mean, uniformly over codes, and one code attains equality up to vanishing mean absolute error. The same conclusion holds if the number of messages is $T^{r+o(1)}$. These assertions allow a new code for every length, with no computational restrictions. Independent random seeds can be frozen for the upper bound. At $r=0$, allowing any subpower number of messages, the optimal gain is $o(1)$. In particular the free disclosure may include the true multiplicity, the ordinal within the fibre and $\lfloor i/s_i\rfloor$, on truncating to a suitable subpower range. The truncation loses $o(1)$ since $\log_T s_i\to1$ in probability and multiplicities are at most $1+T/s_i$. These bounds also follow immediately from the counting proof if the extra tags are restricted only with high probability.


### 8. Proof of the divisor law

We include the arithmetic details of the quotient comparison. First $\log_T D_i\to1$ in $L^1$ by its mean. Also $\log_T s_i\to1$ in probability, since the squares at $p>R$ cost $O(1/R)+o(1)$ by counting, and each fixed prime has tight valuation. No integrability of $\log s_i$ is needed.

**Transferring normalization.** Prime slots $(p,i)$ with $p$ in the band and $p\mid n+i$ have bounded total mass with weight $1/T$ per slot. The multiplicity on one row is at most $(\log_T D_i)/a$, so a negligible row set gives negligible slot mass. To control pairs, on a $p$-grid put $w=1-x_p$ and let $Y$ sum the other log weights $x_q$ with $q\le T/p$ on the same row. Its mean on this grid is $w+o(1)$ uniformly, by CRT and rounding $O(1/\log T)$.

In slot probability $Y=w+o_{\Pr}(1)$. Indeed a discarded $q>T/p$, $q\ne p$, forces fixed-power excess if any prime in $(T^{2\delta},T^{\min(a,1-b)/3}]$ also occurs, with $\delta$ small and fixed. The chance of no such prime on a $p$-grid is $O_{a,b}(1/\log(1/\delta))+o(1)$ uniformly, by the first two moments there, since products of two testing primes are below the grid length by a power. Send $\delta$ down after the length limit. The claim follows from slot normalization of $\log_T D_i$. The negative part of $Y-w$ is bounded, so the means imply convergence in $L^1$ as well. In particular the number of pairs $p,q$ per row with $q>T^{a'}$, $pq\le T$, $q\ne p$, costs $o(1)$ in row mean on any negligible row set, for fixed $a'>0$.

Child first-power log sums in parent units differ from $Y$ only at the cutoff or at $p$ itself. The cutoff discrepancy involves at most two candidate integers within one of $T/p$, costing $O(1/h_p)$ in mean on each grid. The repeated $p$ costs $O(1/p+1/h_p)$. Thus the mean absolute normalization error in child units vanishes on the slots. Discard primes of reciprocal mass $o(1)$ so normalization holds uniformly along all remaining grids, by Markov. Call these grids good.

**Rigidity of a single template.** On a good grid set $B_p(k)$ to the largest high exponent $\log_{h_p}q$ in the bit, or zero, and $X_p(k)$ to the sum of the exponents at primes $\le\sqrt{h_p}$. Then
$$
                B_p=1-X_p+o_{L^2}(1).
$$
Indeed the total log sum tends to one in $L^1$, and the first moment lost by clipping multiple high hits vanishes by trimming a thin strip at $1/2$ and using uniform integrability on the remaining excess rows. Thus $X_p+B_p\to1$ in $L^1$. Further $\mathbb E X_p^2\to3/8$ by CRT on pairs and $\mathbb E B_p^2\to3/8$ by one-prime summation and clipping. Expanding the squared difference against the bounded $1-B_p$ proves the assertion. The estimate survives any allowed reading, which retains a positive fraction. On each reading the mean of $A_p$ tends to $\log2$ and that of $B_p$ to $1/2$, since $|v|=O_\rho(1)$ and the total high-prime rounding cost is $o(1)$.


Two different good primes $p,q$ in a dyad have actual row maps $\alpha_p+\beta_p j$, where $\alpha_p=pu_p-(n\bmod p)$ and $\beta_p=pv_p$, and likewise for $q$. The slopes differ. With $L_P=\log(T/P)$ and $W_p=B_p-1/2$ on the reading, CRT gives
$$
 \langle W_p,W_q\rangle=
 \sum_{\substack{l\le\sqrt{\min(h_p,h_q)},\ l\ {\rm prime}\\
 l\nmid\beta_p\beta_q\\
 l\mid(\beta_q-\beta_p)n+\beta_q\alpha_p-\beta_p\alpha_q}}
       \frac{(\log l)^2}{l L_P^2}+o(1).                             \tag{10}
$$
Indeed substitute the two low sums. Prime divisors of the bounded steps have negligible weights. A possible omitted large prime $p$ or $q$ tests one class in a child and costs $o(1)$ in $L^2$. Distinct primes give the product mean up to $O(1/K_P)$ per pair, a summed $o(1)$. Equal primes give the displayed congruence, with the subtracted product costing $O(1/L_P^2)$ in total. Replacing either log denominator by $L_P$ costs $o(1)$. The sum is $o(1)$ by (8), uniformly in the alignments. To see this, remove primes dividing $\beta_q-\beta_p$ at cost $o(1)$ by polynomial size, and primes below $T^\lambda$ at cost $O_b(\lambda^2)+o(1)$. Apply (8) to the reduced fraction
$$
                 \frac{\beta_p\alpha_q-\beta_q\alpha_p}{\beta_q-\beta_p}       \tag{11}
$$
and then let $\lambda\downarrow0$. The denominator in (11) is nonzero since prime directions grow and reading steps are bounded.

If a template has gain $\ge\delta$ on $m$ different good primes in this dyad, choose their best readings. With $F=1-G$ one has
$\delta\le\langle1-2A_p,F\rangle\le-2\langle W_p,F\rangle$.
The average of the $m$ centered profiles thus has squared norm at least $\delta^2/4$, and by (10) at most $1/(4m)+o(1)$. Hence
$$
                    m\le 2/\delta^2                                \tag{12}
$$
for large $T$ at each fixed positive $\delta$. This bound is simultaneous over all templates.

**Counting with the complementary label disclosed.** On the rows $s_i\le T^{1+\epsilon}$ there are at most $(1+\epsilon)/a$ hidden primes. Other rows have negligible total weight by uniform integrability of $\log_T D_i$. Bad directions likewise cost $o(1)$ by their reciprocal mass and rounding. Fix any code. List the good coordinates on which the gain is at least $\delta$ as a subset of the ordered positions. We claim that except with probability $o(1)$ their product is at most $T^{r+\eta}$, for any fixed $\eta>0$.


To prove this, fix $0<\epsilon<\eta/2$, a cofactor $c$, the ordered dyads, that subset, a tag and a message. Each successful coordinate has at most $2/\delta^2$ possible primes by (12). The other hidden primes cost a bounded reciprocal sum per dyad. Every specified label $s=c\prod p\le T^{1+\epsilon}$ has probability at most
$$
              1/s+1/T\le 2T^\epsilon/s .                            \tag{13}
$$
If the recovered product exceeds $T^{r+\eta}$, its reciprocal costs at most $T^{-r-\eta}$. Sum $1/c$ up to $T^{1+\epsilon}$ at cost $O(\log T)$. There are only $T^{o(1)}$ ordered dyad lists, subsets and tags, and $T^{r+o(1)}$ messages. The total cost is $O_\delta(T^{\epsilon-\eta+o(1)})$. This sum permits separate decoders at every single value of the complementary label.

The gain at a good coordinate is at most $c_*+o(1)$, as perfect prediction is optimal. Thus the positive excess over $c_* V_i(r+\eta)$ has mean at most $\delta+o(1)$. Removing $\eta$ costs $o(1)$ in the successive limits. For $0<r<1$ any newly admitted product has exponent in $(r,r+\eta]$. For $\eta<1-r$ count its divisibility by CRT with probability at most twice the reciprocal of the product. Sum over ordered tuples of at most $1/a$ primes. After fixing all but one, the reciprocal sum for the last in the indicated exponent window is $O_a(\eta)+o(1)$ by Mertens. The case $r=0$ is immediate for $\eta<a$. Send $\eta,\delta$ to zero.

For achievability transmit an actual maximizing divisor, an integer in $[1,T^r]$. Factor it and use the exact masks for its prime names, with the constant one elsewhere. Matching a prime to its coordinate costs nothing outside the event of repeated dyads, which has probability $o(1)$. Indeed on $\log_T s_i\le1+o(1)$ any same-dyad pair with product $\le T$ costs $O(1/\log T)$ in total by pair counting and Mertens. A pair with product above $T$ on these rows must have both exponents in a shrinking strip about $1/2$, negligible by first moments. One can alternatively include the subset indices as a bounded tag on typical rows. The lower bound with $T^{r+o(1)}$ messages follows by decreasing $r$ by a small fixed amount before taking limits. This proves (9).


### 9. A nonlinear limit, even though expected information has a linear law

Select all distinct primes in the fixed band. Let $\mathcal P$ be the decreasing random partition of 1 with Poisson–Dirichlet law of parameter 1, and put
$$
 M_r(\mathcal P)=\max\left\{\sum_{x\in S}x : S\text{ a subcollection of }\mathcal P,\ \sum_{x\in S}x\le r\right\}.
$$
The subset sums form a compact set by summability, and finite subsets approximate any admissible sum from below.

**Theorem 3.** Under the assumptions of Theorem 2, when the length limit is followed by $a\downarrow0$, $b\uparrow1$, the optimum in (9) tends to
$$
       (1-\log 2)\,\mathbb E M_r(\mathcal P).
$$
For $0<r<1$, with $m=\max(r,1-r)$, this has the strict gap
$$
       r-\mathbb E M_r(\mathcal P)
       \ \ge\ \int_m^1 (x+r-1)\frac{dx}{x}>0 .                    \tag{14}
$$
The gain is positive since the expected sum of parts in $(r/2,r)$ is positive. At $r=1/2$ (14) bounds the gain by $(1-\log 2)(\log 2)/2$. Under an **average** information budget $r\log T+o(\log T)$, a randomized scheme can instead spend the entire label description on a fraction $r$ of rows and otherwise decline. Indeed one can encode all the trimmed primes using their product up to $T^{1+o(1)}$ on a typical set, ignoring the negligible complement. This attains gain $r(1-\log2)$ in the iterated limit. The hard message limit in (9) is essential.

Here are details of the partition limit, to make clear where exceptional rows are paid. Put $J(d)=\prod_{p\mid d}(\exp(x_p)-1)$ on squarefree integers and $U_i=\sum_{d\mid D_i,\ d\le T}J(d)$. Then
$$
 \sum_{d\le T}J(d)/d=O(1),\qquad
 \sum_{d\le T}J(d)\log d\le
 \sum_{a'\le T}J(a')\sum_{p\le T/a'}(e^{x_p}-1)\log p\ll T
$$
with $J$ extended by zero off squarefree numbers. Use the Euler product and Chebyshev's bound. Hence $\sum_{d\le T}J(d)\ll T/\log T$ by splitting at the square root. The mean of $U$ differs from its mean at start zero by $o(1)$ by rounding. At zero it is $\le e$. Conversely for fixed small $u>0$, the band $(T^u,T^{\sqrt u}]$ has a hit off a proportion $O(1/\log(1/u))+o(1)$ by its first two moments. If $|\log_T D_i-1|\le u$, dropping such a prime leaves a product $\le T$, whence $U_i\ge e^{1-u-\sqrt u}$. Sending $u$ down gives $U_i\to e$ in $L^1$.


In a subsequential limit of the decreasing lists of log parts the total mass is one, since parts below $a$ cost $a+o(1)$ in mean and the total converges in $L^1$. Infinitely many parts are positive almost surely, by the same small-band count applied with any fixed required number of hits. Therefore no finite tuple exhausts 1. For continuous tests supported on positive coordinates of sum at most $1-\epsilon$ and bounded away from zero, sums over ordered distinct parts are bounded by a fixed multiple of $U_i$. They thus pass to the limit (truncate to finitely many leading coordinates, using bounded total mass on typical rows). CRT gives their limiting factorial measures
$$
                   1_{\{\sum x_j<1\}}\prod_j dx_j/x_j .
$$
Indeed at most $k!T^{1-\epsilon}$ ordered $k$-tuples enter the rounding cost. The main term follows by prime summation. These measures determine the law by bounded counts away from zero. Equivalently, picking parts successively with probabilities proportional to remaining size gives independent uniform fractions of the remaining total, by multiplying the displayed measures by $\prod_j x_j/(1-\sum_{l<j}x_l)$. This identifies the stated law without a typical-start assumption. No finite nonempty subset has sum exactly a prescribed $r\in(0,1)$ with positive probability. Thus the trimmed optimum passes to the limit. Monotone convergence removes the trim. On the event of a part $x>m$, that unique part cannot be selected, leaving at most $1-x$ available. Its intensity is $dx/x$, proving (14).

### 10. How to use the test and what it does not settle

With normalized data, a fixed excess over the divisor law (9) along a subsequence forces a rational. For example at $r=0$ **any** fixed gain with the full complementary label disclosed suffices. Indeed failure of the vanishing-agreement hypothesis (8) at a fixed pair of parameters means positive agreement along a subsequence. More directly the proof needs (8) only for fractions (11). A fixed gain in excess of (9) requires a template with unboundedly many good prime names gaining a fixed amount. Two of the corresponding affine row maps have positive scalar product by the proof of (12). Their intersection gives the low-band winner (11). Applying §6 gives (1) and (2) along that subsequence. As usual if the excess holds uniformly, apply this argument to every proposed subsequence violating the consequent lower bound.

In the reverse direction, under (1) the full trimmed-band mask gain is attainable with a subpower number of messages. For matched good primes in a dyad put $z_p=(A-B(n\bmod p))/p$. Group them by $z_p\bmod B$ and by intervals of length $T/(8P)$ for $z_p/B$. There are $T^{o(1)}$ groups. Shift each reading by the integer bringing $z_p/B$ up to its group maximum, at step one. These readings fit. For two primes in a group, the actual low phases in (10) coincide up to negligible reciprocal mass on every fixed power band by (1). Indeed the child rational is $z_p/B$ before shifting. Thus the scalar product tends uniformly to $1/8$, the common limiting variance, and the two weighted profiles coalesce in mean square. Disagreeing bits cost at least $1/4$ in squared difference. Use one member as template and send the group indices for the bounded number of trimmed directions on typical rows. Unmatched and bad directions have vanishing weight. Consequently the full-band trimmed gain tends to $c_*(b-a)$, by the prime mean. This converse allows a suitable subpower alphabet, which may be larger than one.


For the signed statistic in the XX handoff, take the bit $A_*$ for a prime above $\sqrt T$ and below $T$. Let $G$ sum $1_{p\mid A+Bi}-1/p$ for $T^{1/32}<p\le T^{1/16}$ with $p\nmid B$ and let $Z$ be the reciprocal mass of the band. On (1),
$$
 -\operatorname{Cov}(A_*,G)/Z =
 Z^{-1}\sum_{p\text{ in band}}\frac{-\log(1-x_p)}p+o(1)
 \ge1/32-o(1).                                                     \tag{15}
$$
Indeed replace the predicted classes by the true ones using the vanishing mismatch mass. When counting $p$ against high primes $q$ with $pq\le T$, CRT gives $\sum_p\log(2(1-x_p))/p+o(1)$ for the joint mean, since the total rounding cost is $\ll\sum_p1/(p\log T)$. Multiple high hits cost $o(1)$ by the pair estimate in §8, and $pq>T$ costs $o(1)$ in slot probability by its small-band argument. Centering gives (15). In particular the intersection criterion leads back to the original signed test, even when the message depends on the full factorization of the complementary label.

### 11. Terminal pair prediction without any leftover power of grid length

Here is a separate extension of XIX to applications in which the pair of erased primes is being predicted directly. It uses the case 2 sampling lemma of XIX §4 and its resonance exclusion (6). Suppose (8) and normalization. Fix $\xi>0$ and $C\ge2$. From a row select two distinct primes $p<q$, $p,q>T^\xi$, dividing $s_i$, by any rule, or abstain. Give the predictor
$$
             c=s_i/(pq),\quad\text{both dyads, and a subpower tag}.
$$
At each input allow an arbitrary list of $T^{o(1)}$ reduced fractions $A/B$ with $|A|,B\le T^C$. All lists may be specified after viewing the whole arithmetic table. A success means one listed fraction captures **both** primes.

**Theorem 4.** The probability of success on the original rows is $o(1)$. There is no condition $cpq\le T^{1-\eta}$. In particular this covers the actual terminal layer $cpq=T^{1+o_{\Pr}(1)}$. The weights are ordinary row probabilities. Neither a Jordan factor nor a roughness condition on $c$ is needed.

**Proof.** The limiting factorial measures in §9 allow removal of $pq>T^{1-\eta}$ at a cost tending to zero as $\eta\downarrow0$. For clarity the event of a pair with exponents summing to at least 1 in the limit has probability zero, by the infinite remainder. Only boundedly many coordinates need to be considered on typical rows. In the remaining range trim the finitely many narrow resonance strips for the pair dyads of XIX, at fixed $\eta$ and working exponent $\xi'<\min(\eta,\xi)$. By one-class counting with $pq\le T$ this costs $O_{\xi',C}(\rho')+o(1)$ in probability for strip width $\rho'>0$. Do both removals **before** enumerating cofactors.


Call a pair overfull if a fixed fraction of its $pq$-grid has $D_i>T^{1+\beta}$. Choose both positive constants sufficiently small for the conclusion of XIX §4 on the retained blocks. Normalization and the pair uniform integrability in §8 show the total reciprocal mass of overfull pairs is $o(1)$. Thus their row cost is $o(1)$. This deletion is made on the parent system, once for all outputs.

In a retained dyad pair $P,Q$, for **every** single polynomial-height fraction there are at most $O(PQ T^{-\zeta})$ remaining captured pairs for fixed $\zeta>0$. Indeed take the sampling lemma at the original length with $H=T/(PQ)$ and no additional divisor. Its central marks lie between a fixed positive power and $\sqrt T$, so (8) guarantees the required nonmatching mass uniformly, and the excluded denominator primes cost $o(1)$. All captured pairs outside the lemma's exception are overfull since $pqH^{1+2b}\ge TH^{2b}$.

Now fix a complementary label $c$ and a dyad pair. Union the lists over all tags. The reciprocal mass of the possible successful pairs is $O(T^{-\zeta+o(1)})$. Restrict to $s_i\le T^{1+\zeta/3}$ at negligible cost and use (13). Summing $1/c$ and the dyads now costs only $O(\log^3 T)$. The surviving probability tends to zero. Send $\rho'$ and then $\eta$ to zero. The saving need not be uniform as the strips shrink. This proof also permits a transcript of conditional Shannon entropy $o(\log T)$ given the disclosed cofactor and dyads, by truncating its conditional information at a suitable $o(\log T)$ with vanishing tail by Markov.

The quantifiers matter. A separate fraction per pair can always be found by CRT. Sending the exact sampled row also gives a trivial winner. The theorem allows the exact complement, true multiplicity and rank together, but charges information that varies with the hidden pair at the same disclosed input.

### 11.1. A moving-scale bound in actual prime counts

The preceding proof at fixed exponents can lose a power when the message alphabet is close to the number of possible prime names. The next estimate keeps even the logarithmic factors in that population. Write $\mathscr D=\log(T/s_i)$ here to distinguish the deficit from the radical $D_i$.

Select exactly $k\ge1$ distinct marked primes in $(T^a,T^b]$, or abstain, by any rule. Condition on an arbitrary event of probability $\gamma>0$ on which all are selected and $s_i\le T$. The event could be an entire observed population or one chosen after inspecting the data. Use ordered prime names $\mathbf p$ and their dyads $\mathbf P$, with $c=s_i/\prod p_j$ disclosed as before. Define the shell index
$$
           J=\lfloor\log_2(1+\mathscr D)\rfloor .
$$
Let $U_{\mathbf P}$ be the product of the uniform distributions on primes in each **whole** dyad (repetitions are allowed in this reference law). All entropies use natural logs, under the conditioned row law.

**Theorem 5.** For every integer start,
$$
 \mathbb E\,{\rm KL}\big(\mathcal L(\mathbf p\mid c,\mathbf P,J)
                      \,\Vert\, U_{\mathbf P}\big)
      \le H(J)+\log(1/\gamma)+O_{a,b,k}(1).                          \tag{16}
$$
Equivalently the conditional entropy of the marked names is at least the mean log product of the dyadic prime counts less the right side. The shell penalty is at most $\log(1+\lfloor\log_2(1+\log T)\rfloor)$. It is bounded whenever $1+\mathscr D$ lies between two fixed positive multiples of any single moving scale. No uniform integrability assumption enters (16).

**Proof.** If $s\le T$, its multiplicity is at most
$$
                  C T/[s(1+\log(T/s))] .                           \tag{17}
$$
Indeed $(n+i)/s$ is free of primes below $T$ and ranges over an interval of length $H=T/s$. Use the upper sieve of §2 on primes through $H^{c_0}$ with small fixed $c_0>0$ and the harmonic bound for their avoidance product, treating 2 separately. For bounded $H$ count directly.

For fixed $j,\mathbf P$, any feasible $c$ lies in
$$
 2^j-1\le\log(T/(c\prod P_l))<2^{j+1}-1+k\log2 .
$$
The sum of $1/c$ on this range is $O_k(2^j)$ by harmonic summation. By (17) the conditioned joint probability of $(j,\mathbf P,c,\mathbf p)$ is at most
$$
                   C/(\gamma\, c\,2^j\prod_l P_l).
$$
Let $N_P$ count the primes of $[P,2P)$. This majorant equals the probability of $\mathbf p$ under $U_{\mathbf P}$ times the weight
$C(\gamma c 2^j)^{-1}\prod_l (N_{P_l}/P_l)$.
For each $j$ the weights sum to $O_{a,b,k}(1/\gamma)$ over $\mathbf P,c$ by the harmonic estimate and $\sum_P N_P/P=O_{a,b}(1)$. Normalize these weights separately at each $j$ and give $j$ its actual marginal. The joint likelihood ratio to this reference is at most $C_{a,b,k}/(\gamma\Pr(J=j))$. Take expected logarithms and discard the nonnegative divergence of the $(j,\mathbf P,c)$ marginal to obtain (16).


**Cardinality consequence.** On a single shell (or a bounded number of shells), a list covering a fraction at most $\lambda$ of the full prime tuples at each disclosed input succeeds with *unconditional* row probability $O_{a,b,k}(\lambda)$ per shell. This follows by summing the majorant before dividing by $\gamma$. A list may depend on the shell, dyads, cofactor and the full fixed table. Additional tags must be unioned before applying this bound. Across arbitrary shells the cost is $O_{a,b,k}(\lambda\log(2+\log T))$. These statements charge positions just once and continue to hold for arbitrary choices of marked coordinates.

Consequently on (8), to attain a fixed gain $\delta>0$ on **each** of $k$ marked quotient masks simultaneously with positive row probability in a fixed number of moving shells requires, somewhere, a message count comparable to $\prod_l N_{P_l}$ even with the exact cofactor, shell and ordered dyads given. Indeed each output tuple handles at most $(2/\delta^2)^k$ good prime tuples by (12). Bad primes have negligible row cost. On any collapse $s_i>T$ already costs $o(1)$, and across unrestricted shells a message count uniformly $o(\prod_l N_{P_l}/\log(2+\log T))$ is insufficient. This conclusion resolves an endpoint of the conditional prediction problem even on arbitrarily slow collapse. Sending the tuple index uses $\prod_l N_{P_l}$ possible messages and gives perfect readings. It does not show that a hypothetical collapsing table has the cheaper encoder.

For a *single* erased prime there is another useful deterministic test in this argument. If a template succeeds for many primes at each context, two of the true affine coordinate maps must intersect in an explaining rational by (10)–(12). Conversely on the opaque branch, the rate cost is already forced at the level of the number of possible primes in a dyad. A predictor that is given the cofactor of the real label has very little extra information in the sense of (16), though that cofactor can be enormous.


### 12. The remaining obstruction

The conclusion of (9) has two directions. A code beating the divisor optimum by a fixed amount would give positive signed correlation, and a known affine table permits essentially perfect prediction with a subpower alphabet on any fixed band. The divisor code itself works on every normalized table. It cannot force an excess.

In particular, sending the name of a distinct label uses $\log f$ nats in a fixed-length code up to rounding. Under normalization $\log f/\log T\to1$, even in a putative collapse. For any fixed $\epsilon>0$ the labels below $T^{1-\epsilon}$ cover $o(T)$ rows, and all others have multiplicity $\le1+T^\epsilon$. Thus an argument replacing $f=o(T)$ by an exponent saving would lose the case under investigation. Even at the true scale, for fixed $C>0$,
$$
                \Pr(s_i>Cf)\le f/T+1/C
$$
by spacing. The message carrying a label can fit its large divisor too. No contradiction follows at that moving endpoint without a new comparison.

The open issue is whether the actual arithmetic can realize the opaque case **together** with collapse. The results here give neither a universal positive excess in (9) nor an integer sequence disproving the original conjecture.

