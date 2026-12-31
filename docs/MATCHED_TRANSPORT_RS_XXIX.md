# Erdős #461 · Rising Sea XXIX
## Exact small parts, original sources and the capacity of physical sites

Research proof for checking. The uniform linear lower bound is unresolved here. We find a capacity obstruction before physical merging, a sharp threshold on a half-density control, and an alternative transport with bounded cost per matched direction at a site, serving almost every original source at every collapsing start. Theorem 5 strengthens this to order $\log Y$ distinct physical partners per source, with simultaneous avoidance of prescribed sparse conflicts. Under normalization this includes all occurrences of a complete source label. These results have different quantifiers.

### 1. Setting and choice of experiment

Let $n\ge0,T\ge3$ be integers. Write
$$
 s_i=\prod_{q<T}q^{v_q(n+i)},\quad m_s=\#\{1\le i\le T:s_i=s\},
 \quad f=\#\{s_i:1\le i\le T\},\quad L=\log T,\quad Y=T/f,\quad R=\log Y.
$$
Prime indices are $p,q,g$. Put $H_x=T/x$, $D_x=\log H_x$, $J_x=\{1\le j\le T:x\mid n+j\}$. Write $[x]_{\le y}$ and $[x]_{>y}$ for full prime-power parts. Equal labels have spacing divisible by twice their value since their cofactors are odd. Thus a repeated row has $s_i\le (T-1)/2$. Collapse means $Y\to\infty$ at any rate.

The XXIX handoff removes a low band, inserts a prime and matches a higher part exactly. Its conditional slot count passes our audit. There is a problem with bounded-capacity service **even before** different directions are merged at a physical site. In the handoff's notation the entire possible window of $\mathcal P$-free directions has
$$
 \sum_{T/S<d\le T,\ [d]_{\mathcal P}=1}|J_d|
 \ll T(1+\log S)\prod_{q\in\mathcal P}(1-1/q)\ll Tt^2 .
$$
Here $\ell=\log L$, $t=\log\ell$ and $\log S\asymp\ell^\gamma t$. The matched fraction on every good direction is $\ll\rho\asymp\ell^{\beta-\eta}$ with $\eta>\beta$. Thus the total number of good matched pairs is $o(T)$, and the remaining requests cost $o_{\Pr}(T)$ in total. This rules out positive service by a network argument alone using those slots at bounded capacity. The Slots supplement §§1–3 proves the estimates and compares the optimum with a deterministic cut problem.

There is a second, genuinely physical, obstruction. The Slots supplement §§7–8 uses one zero-reference CRT experiment with three reassigned bands. It has $f/T\to 1/2$ in probability. For that same random start, with handoff exponent $\gamma>1$, write $\Phi_m(A)$ for the maximum genuine request mass assigned to matched sites with total load at most $A$ per site. For every fixed $\epsilon>0$ we obtain simultaneously over the stated $m$,
$$
 \frac{\Phi_m(L^{\nu-\epsilon})}{T}\to0,\qquad
 \frac{\Phi_m(L^{\nu+\epsilon})}{T}\to\frac12
 \quad\text{in probability},\qquad
 \nu=1-a+a\log a=0.12590136\ldots ,
$$
where $(1+a)\log(1+a)-a\log a=1$, $0<a<1$. The upper obstruction allows the whole exterior line. The positive construction uses exact matching, a tilted count path and two independent pivot constraints on log products. This computes the critical exponent of optimized physical flow for that control, with no claim at equality or on an arbitrary collapsing start.

Below we change the experiment. We charge both the deficit and the prime factors of a source, then use a log window whose width pays for exact matching. No random change to the start or earlier Rising Sea result is required.

### 2. The alternative transport

Fix a sufficiently large absolute $C$. Take $W\to\infty$ with $W=o(L)$ and $y=e^W$. Count as eligible the $N$ **rows** of names satisfying
$$
                      m_s\ge2,\qquad D_s\ge4(C+1)W.                 \tag{1}
$$
From a source $i$ keep $c=s_i$, or delete one copy of a prime $g>y$ and set $c=s_i/g$. Insert a prime $p>y$ not dividing $s_i$ and put $d=cp$, with
$$
                    CW\le D_d<(C+1)W .
$$
A legal slot is $(j,d)$ with $j\in J_d$ and $[(n+j)/d]_{\le y}=1$. Thus $p<T$, $d\mid s_j$, $j\ne i$ and
$$
                    [s_j]_{\le y}=[d]_{\le y}=[s_i]_{\le y}.       \tag{2}
$$
All occurrences of the same source name have the same choices. With deletion, $s_i$ need not divide $n+j$. We do not assert a three-point return.

**Theorem 1.** An absolute integer $A$ suffices to assign $N-o(T)$ eligible source rows integrally, one legal slot per assigned row with load at most $A$ per $(j,d)$. This cap merges all source labels, multiplicities, removed primes and extension primes. It applies also per $(j,[d]_{>y})$ since (2) restores $d$. The construction has a fractional version of mass $N-o(T)$ with supply at most one per row. If $\log s_i/L\to1$ in probability on a population, only $o(T)$ of the fractional mass from it uses no deletion. In a replacement $p/g=H_s/H_d\ge\exp(3(C+1)W)$.

**Theorem 2.** For any legal assignment obeying that cap, fractional or integral, let $\Lambda_j$ be the physical load. For every fixed $b\ge0$ and any set $E$ with $s_j\le T e^{bW}$ on $E$,
$$
                        \sum_{j\in E}\Lambda_j\ll_b\sqrt{T|E|}.     \tag{3}
$$
In particular if $\delta_W=T^{-1}\#\{i:D_{s_i}\le(C+1)W\}=o(1)$ then all repeated targets together take $o(T)$. So do all singleton targets with excess $\log(s_j/T)\le bW$.

For collapse one may always use
$$
                     W=\min(\sqrt L,R/(10(C+1))) .                \tag{4}
$$
Then $N=T-o(T)$ and $\delta_W=o(1)$ since for $x\ge0$ spacing gives
$T^{-1}\#\{D_{s_i}\le x\}\le Y^{-1}(1+e^x/2)$. This proves bounded-cost assignment to actual singleton slots for almost every row on the **unchanged** table. One can equally take $W$ at a moving quantile satisfying (1) on the desired population and $\delta_W=o(1)$.

**Theorem 3.** On a collapse use (4). In this statement "almost all" permits an absolute loss of $o(T)$ units. For fixed $0<c_0<1/3$ let
$$
              V=\max(W,\min(W e^{c_0 R}, L/(K R)))
$$
with sufficiently large fixed $K$. At each physical site select at most $Y^\beta$ high parts $[d]_{>e^V}$ with full hindsight, for any fixed $0\le\beta<(1-3c_0)/2$. The total assigned mass captured by the lists is $o(T)$. In particular almost all assigned units see more than $Y^\beta$ different assigned high parts at their site. When $V>(C+1)W$, almost all assigned units have
$$
                         \log(s_j/T)>V-(C+1)W.                     \tag{5}
$$
Indeed otherwise $s_j/d\le e^V$, leaving the sole possible tail $[s_j]_{>e^V}$. If $V=W$, the list conclusion follows already from Theorems 1 and 2. The minimum in $V$ is important. For example if $R=O(\log L)$ then $V/W\to\infty$.


### 3. Two uniform sifting estimates

On an arbitrary interval of real length $H\ge1$ of positive integers, the count avoiding primes up to $H^{1/3}$ is $O(H/(1+\log H))$. Also for $H\ge e^{CW}$ the count avoiding primes up to $e^W$ is $\asymp H/W$.

Here is a proof of the latter for a sufficiently large absolute $C$. Split the primes into strips $W/2^{l+1}<\log q\le W/2^l$, $l\ge0$, ending at the last nonempty strip. Each reciprocal sum is bounded by an absolute $B$ and each avoidance product $P_l$ is bounded below by Mertens. Majorize absence by the Bonferroni polynomial $U_l$ through even order $2(k+l)$ and minorize by $V_l$ through the next odd order. Pointwise the product of the absence indicators lies between
$$
      \prod U_l-\sum_l(U_l-V_l)\prod_{h\ne l}U_h
               \quad\text{and}\quad \prod U_l
$$
by telescoping and nonnegativity of the upper polynomials. In the independent model of means $1/q$, the sum of relative errors is bounded by $\sum_l B^{2(k+l)+1}/((2(k+l)+1)!\,P_l)$, as small as desired for large fixed $k$. Independence across strips makes both means comparable to $\prod P_l\asymp1/W$. Every monomial has modulus at most $\exp(W\sum_l(2(k+l)+1)2^{-l})=\exp(O_k(W))$. Each individual product has at most one term per squarefree modulus. Changing to the interval costs $O((1+\log W)\exp(O_k(W)))$ in the unnormalized sums by unit rounding. Choose $C$ larger than the fixed exponent plus two. This proves the second estimate. The first follows by using the second with $W=(\log H)/C$ and enlarging the constant on bounded lengths.

### 4. The full-source estimate

Give each eligible source row the following outgoing masses to intermediate integers $c$:
$$
     \lambda_{s,s}=D_s/L,\qquad
     \lambda_{s,s/g}=(\log g)/L\quad(g\mid s,\ g>y).
$$
Only distinct primes are marked. The row sum is at most one. The total missing mass is $O(T(1+W)/L)=o(T)$ since on $s_i<T$ the mean contributions of $\log(s_i/\operatorname{rad}s_i)$ and of $\sum_{q\le y,\ q\mid s_i}\log q$ over the whole interval, with zero off that set, are $O(1)$ and $O(1+W)$. Expand through prime powers at most $T$ using at most $2T/q^k$ hits. All contributions have their genuine multiplicities.

The key is a uniform estimate **before** any averaging in $c$. If $M_c$ is the incoming mass at $c$ then
$$
                         \boxed{M_c\ll H_c/L.}                     \tag{6}
$$
In fact a repeated label $v$ satisfies $m_v\ll H_v/(1+D_v)$, since its original quotient points lie in a length $H_v$ interval avoiding primes below $T$, by §3. Thus $D_c m_c\ll H_c$ when the unmarked term occurs. For small deleted primes we get
$$
    \sum_{g\le\sqrt{H_c},\ cg\ {\rm eligible}}m_{cg}\log g
           \ll \frac{H_c}{D_c}\sum_{g\le\sqrt{H_c}}\frac{\log g}g
           \ll H_c.
$$
For the rest, use the grid of $c$ just once. Every row labelled $cg$ with $g>\sqrt{H_c}$ has $(n+i)/c$ equal to $g$ times a $T$-rough number. These rows over all such $g$ are disjoint and **jointly** avoid primes up to $H_c^{1/3}$ in this grid. Their total count is $O(H_c/D_c)$, so their log-weighted total is $O(H_c)$. Division by $L$ proves (6). This is where the common start enters. Individual bounds on $m_{cg}$ alone would leave a log loss near the endpoint.

### 5. Simultaneous insertion and the matching proof

We first handle forbidden prime choices. For every dyadic log range $B\le D_c<2B$, starting at $B=4(C+1)W$, the possible inserted primes lie in $B/2<\log p\le 2B$. Discard a source if its original label has more than $e^{B/4}$ prime divisors in any such band through $B\le L$. This costs $o(T)$ since the mean count per band is $O(1)$ by Mertens and interval counting, and $\sum_B e^{-B/4}=o(1)$ over these dyadic $B$. All choices for all undeleted rows are now covered.

For a given $(s,c)$ distribute its mass among all admissible inserted primes with probabilities proportional to $1/p$. The normalizer is $\asymp W/D_c$, since
$$
   D_c-(C+1)W<\log p\le D_c-CW
$$
and Mertens has error $O(1/D_c)$ here. The prime exclusions cost at most $e^{-B/4}$. The incoming mass from this $c$ at $d=cp$ is at most a constant times
$$
              \frac{H_c}{L}\frac{D_c}{pW}
                   \ll\frac{H_d}{W}\frac{\log p}{L}.
$$
Sum over all possible inserted primes of the **same numerical** $d$. Their total log is at most $\log d\le L$. Thus $d$ receives at most $O(H_d/W)$, **including** coincidences from different marked and unmarked sources.

Distribute this mass uniformly over the allowed slots of $d$. The grid of quotients $(n+j)/d$ has real length $H_d\ge e^{CW}$. By §3 the number of allowed slots is $\asymp H_d/W$. This proves the absolute fractional cap. The margin of allowed bin widths is material, since over all $d$ in a subwindow of log width $h\le W$ the total number of possible slots is $O(T(h+1)/W)$ by §3 and harmonic summation. In particular a bounded-width variant has sublinear total capacity.

Round the cap up to an integer $A$. Make a finite bipartite flow from unit source rows to their legal slots of capacity $A$ each. The fractional construction supplies $N-o(T)$, so integer max-flow gives at least that many integrally assigned rows. Equivalently every subset of the eligible rows has at least its size divided by $A$ minus $o(T)$ neighboring slots, with the error independent of the subset. One can remove any arcs of total fractional traffic $o(T)$ first, and apply the same argument. In particular if no-deletion traffic is negligible it can be removed in this way. This proves Theorem 1.

### 6. Passing from slots to physical rows

Let $j\in E$ as in Theorem 2. Each denominator there corresponds injectively to the integer $k=s_j/d$. Its prime factors are above $e^W$ and $\log k\le (b+C+1)W$. Hence
$$
       \Lambda_j\le A Z_j,\qquad
       Z_j=\sum_{k\le e^{(b+C+1)W},\ P^-(k)>e^W}1_{k\mid n+j},
$$
with $P^-(1)=+\infty$. In a second moment all lcm's here are at most $e^{2(b+C+1)W}<T$. Thus
$$
 \frac1T\sum_j Z_j^2
 \le 2\prod_{e^W<q\le e^{(b+C+1)W}}\left(\sum_{a,h\ge0}q^{-\max(a,h)}\right)
 \ll_b1,
$$
since the local factor is $1+3/q+O(q^{-2})$. Cauchy proves (3). A repeated site receiving any load has $D_{s_j}\le D_d<(C+1)W$. This proves the assertion about all repeated targets. Counting only the factors of a single possible $k$ would miss alternative choices drawn from a much larger label. The lcm estimate handles this issue.

There is also a finite general bound useful when most labels have moderately large excess. For any set $E$ and $U\ge W$ with $2U\le L$, the traffic there with $s_j/d\le e^U$ is
$$
               \ll \sqrt{T|E|}\,(U/W)^{3/2}.                      \tag{7}
$$
This follows from the same proof and Mertens. In particular if $V>W$ and $V\le L/2$, (7) alone proves (5) at the stated parameters by using the singleton set and paying for repeated sites separately.

### 7. Proof of the list bound

We may omit repeated output rows by Theorem 2. Suppose $V>W$. The sum of the slot capacities at a given numerical $d$ is $\ll H_d/W$. We first omit directions divisible by some $q^2$ with $W<\log q\le V$. The total cost is $o(T)$. Indeed for each such $q$, the harmonic sum of multiples of $q^2$ in the direction window is at most $(1+W)/q^2$ by direct summation, and $\sum_{q>e^W}1/q^2=o(1)$. We also omit $d$ with at least $r=\lceil 20R\rceil$ distinct factors in the band. Summing over products of $r$ such primes, the same harmonic estimate bounds this cost by
$$
       O\left(T\,\frac{(c_0 R+O(1))^r}{r!}\right)=o(T).
$$
This uses numerical directions, so it is valid for arbitrary integral assignments under the cap, without fresh probabilistic sampling.

Given a site and a proposed high part, the low part of $d$ is fixed by (2), and its remaining part is squarefree in the band with fewer than $r$ factors. Let $Z'_j$ count all such products dividing $n+j$, including 1. Choose $K=100$ so $2rV\le L$ for large $R$ whenever $V>W$. The lcm calculation gives
$$
              T^{-1}\sum (Z'_j)^2\ll e^{3c_0R}.
$$
A site with a list of length $Y^\beta$ can contribute at most $A Y^\beta Z'_j$ on the trimmed directions. There are at most $f$ singleton sites. Thus the captured mass apart from the deletions is $O(T\exp((\beta+(3c_0-1)/2)R))=o(T)$. This proves Theorem 3 without a bound on the total number of prime factors at an exceptional site.


### 8. A two-capacity theorem for arbitrary prescribed exteriors

The next result isolates a cost of varying a new band which can be computed **even when the old exterior is arbitrary**. We give the proof here independently of the optimized-flow comparison in the Slots supplement. The proof uses a narrower index of exterior divisors than the full divisor count. In particular we will not assume a moment bound on the number of divisors of a large $n+j$.

Let $B\to\infty$, $B=o(W)$, and set
$$
    Z_0=WB^2,\quad Z_1=Z_0 e^B,\quad B Z_1=o(L),\qquad
    \mathcal R=\{q:Z_0<\log q\le Z_1\}.
$$
These are separate parameters from the handoff. Use any fixed legitimate exterior, given by an integer $n_0\ge0$ outside $\mathcal R$. Write $a_j$ for its full label with $\mathcal R$ removed. Choose independent uniform residues at primes of $\mathcal R$ modulo powers $q^{k_q}>T^3$ and complete to one common $n$ preserving all exterior valuations below $T$. All $a_j$ remain fixed. At a censored power the label is already above $T$ and unique, so the lift beyond the word cannot affect eligibility. Divisibilities by the candidate directions and the low matches are also determined. We study the Theorem 1 graph at the resulting start, with all eligible source rows, of total number $N$ which can depend on the word.

Define the fixed exterior multiplicity
$$
   \Theta_j=\#\{d_0\mid a_j:\ CW\le D_{d_0}\le 2BZ_1,\
                   [d_0]_{\le y}=[a_j]_{\le y}\}.
$$
Then, uniformly in the old start,
$$
 \sum_j\Theta_j\ll TB^3,\qquad
 \sum_{j:\ a_j\le Te^{BZ_1}}\Theta_j^2\ll T B^{O(1)}.              \tag{8}
$$
To see the first estimate, each allowed $d_0$ is free of primes of $\mathcal R$ and the associated sites have $(n_0+j)/d_0$ free of primes up to $y$. There are $O(H_{d_0}/W)$ such sites. On each dyadic interval of possible $d_0$ the density of numbers free of $\mathcal R$ is $O(e^{-B})$. Indeed use even Bonferroni through order $2\lceil 10B\rceil$ with mean $B+o(1)$, factorial error $o(e^{-B})$ and rounding cost $\exp(O(B Z_1))=T^{o(1)}$ on intervals of size $T^{1-o(1)}$. Harmonic summation gives the first estimate. For the second, $k=a_j/d_0$ is at most $\exp(3BZ_1)$ and uses primes only with logs in $(W,Z_0]$ or $(Z_1,3BZ_1]$. The sum of reciprocals is $O(\log B)$. Apply the lcm proof of (3) to $k$, since the product of any two is $T^{o(1)}$. This proves (8).

Use the incidence graph of §2, imposing both a capacity $U$ per $(j,d)$ and a capacity $P\Theta_j$ per physical $j$. The latter allows precisely a factor $\Theta_j$ in the budget. It is **not** the constant physical cap. Write $\Psi(U,P)$ for maximum fractional flow from the unit source rows, with arbitrary postselection. The positive result below actually caps each $(j,d_0)$ separately at $P$, for $d_0=d/[d]_{\mathcal R}$. The negative result allows pooling of these capacities at a site.

Define $I(t)=t\log t-t+1$ and let $a_*\in(0,1)$ solve
$(1+a_*)\log(1+a_*)-a_*\log a_*=1$. The left side increases strictly from 0 to $2\log2>1$. For fixed $a_*\le a\le1$ put
$$
       u=I(a),\qquad v=I(1+a),\qquad
       \psi=v-u=(1+a)\log(1+a)-a\log a-1\ge0 .
$$

**Theorem 4 (tradeoff).** For every prescribed exterior and every fixed $\epsilon>0$, the following hold in probability, in units of the whole table:
$$
 \begin{split}
   \Psi(e^{(u+\epsilon)B},e^{(v+\epsilon)B})&=N-o_{\Pr}(T),\\
   \Psi(e^{uB+o(B)},e^{(v-\epsilon)B})&=o_{\Pr}(T).
 \end{split}                                                     \tag{9}
$$
The upper estimate holds for any deterministic subexponential prefactor at the first cap. At $a=1$ the positive assertion allows a sufficiently large **constant** first cap. At $a=a_*$ the negative assertion allows removal of the first cap when the second cap is imposed separately per $(j,d_0)$ or is a flat cap per physical site. All constructive positive flows can use only singleton targets. These estimates apply at arbitrary rates of divergence of $B$ subject to the scale conditions.

On the **zero exterior** the same assertions hold with physical cap $P$ instead of $P\Theta_j$, and $N/T\to1/2$ in probability. Thus the exponent of the necessary and sufficient physical capacity there changes from
$$
        \kappa=I(2)=0.38629436\ldots\quad
        \text{at bounded slot capacity to}\quad
        \nu=I(a_*)=0.12590136\ldots\quad\text{with free slot capacity}.
$$
The exponents are measured in $B$, the reciprocal mass of the reassigned band up to $o(1)$. More generally the unweighted positive proof works on a prescribed exterior if $\sum_j\Theta_j^2\le T\exp(o(B))$. Below we identify precisely where this extra condition is used. The estimates away from the curve do not assert a law on it.

### 9. Negative direction of (9)

Discard $o_{\Pr}(T)$ source mass with fewer than $B-B^{2/3}$ distinct remote factors, by the variance of independent Bernoulli first hits at each fixed row, then Markov. Every legal denominator from the rest has at least $B-B^{2/3}-1$ remote factors, since the graph can remove at most one. This argument applies to the **whole allowed graph**, regardless of placement. Write $w_j$ for the remote count at site $j$.

For fixed $0<a'<a$, the expected total $\Theta_j$ on sites with $w_j\ge(1+a')B$ is at most $TB^{O(1)}e^{-I(1+a')B+o(B)}$ by (8) and the positive exponential moment. For unweighted caps simply use $T$ in place of the sum in (8).

At lower-count sites, count numerical direction-site pairs. For a given $d=d_0 d_1$ with $d_1=[d]_{\mathcal R}$, its possible sites before imposing $d_1$ number $O(H_{d_0}/W)$ by §3 and exact matching. The remaining divisibility costs probability $1/d_1$ per site, since $d_1<T$. There can be at most $(1+a')B$ forced distinct remote primes in this case. The unforced ones have independent hits of total mean $B+o(1)$. At most $a'B+O(B^{2/3})$ additional hits are allowed. The negative exponential moment at $\log a'$ bounds the expected low-count pairs by
$$
           \ll \sum_{d:\ CW\le D_d<(C+1)W} \frac{H_d}{W}
                 \exp(-I(a')B+o(B))
           \ll T\exp(-I(a')B+o(B)).
$$
Take $a'<a$ sufficiently close so $I(a')>u$ and $I(1+a')>v-\epsilon$. Multiplying by the two respective caps proves the upper bound by Markov. For $a=a_*$ and a flat physical cap, each individual slot already has capacity at most $e^{(v-\epsilon)B}$ with $v=u$. The same holds with a cap per $(j,d_0)$ when all pairs, including any outside the window defining $\Theta_j$, are so capped. In the latter variant one first drops $o_{\Pr}(T)$ sources with a remote square or more than $B+B^{2/3}$ remote factors. These cost a vanishing fraction by the union bound and the same variance estimate. All remaining $d_0$ are counted by $\Theta_j$, so the high-site estimate still applies. For the pooled weighted cap alone we retain the first cap in (9).


### 10. Positive direction of (9)

Put $k=\lfloor B\rfloor$, $b=B^{2/3}$. Divide the remote band into strips in $\log(\log q/Z_0)$ with endpoints $0,1,\ldots,k-1,B$. The reciprocal mass through strip $l$ is $l+O(1)$ uniformly. For a prime set $X$ let $X_l$ denote its prefix cardinality through strip $l$.

Use the fractional assignment of §§4–5 before distributing to sites. It has incoming mass $\ll H_d/W$ per numerical $d$. Drop sources with a remote square or any remote prefix count differing from $l$ by more than $b$. The expected loss is $o(T)$ by the square bound and Bernoulli exponential bounds $O(B e^{-c b^2/B})$ at a fixed source. No conditioning on eligibility is required. Every resulting $d$ has squarefree remote part with prime set $X$ satisfying $|X_l-l|\le2b$. Its complement $d_0$ has $CW\le D_{d_0}\le 2BZ_1$. At a legal slot keep only sites where the **additional** remote hits outside $X$ have prefix counts within $b$ of $al$. Such a site has a new remote prime exceeding $H_d$, so $s_j>T$ and it is a singleton.

We verify availability using **all numerical** $d$ satisfying these deterministic restrictions, without conditioning on which appeared in the assignment. Condition on the word modulo the remote part of $d$. Legal sites are determined, since small-prime matches use only the fixed exterior. Their number is $\asymp H_d/W$. At each such site the chance of passing the additional test is
$$
                    \pi_X=\exp(-uB+o(B))
$$
uniformly. Indeed each deleted reciprocal mass is at most $O(B e^{-Z_0})$ in total. Replace the remaining hit means $1/q$ by $a/q$ independently. Under this tilt the prefix test succeeds with probability $1-o(1)$. On the test the log likelihood of the original law relative to the tilt is $-(aB+O(b))\log a-(1-a)B+o(1)$. This proves the estimate and for $a=1$ gives $\pi_X=1-o(1)$.

At two different slots of one direction, every nonforced remote prime gives mutually exclusive first hits since the index difference on the line is less than the prime and it does not divide $d$. The joint law differs from independence by $O(\sum_{q\in\mathcal R}1/q^2)=O(e^{-Z_0})$ in total variation. The probability of losing more than half the expected supply is
$$
                   O(W/(\pi_X H_d)+e^{-Z_0}/\pi_X^2)=o(1)
$$
by Chebyshev, uniformly because $B=o(W)$. The sum of the numerical upper costs $O(H_d/W)$ is $O(T)$. Thus deleting failing directions costs $o_{\Pr}(T)$ in genuine mass. Distribute uniformly on the surviving sites. The resulting slot load is bounded by $e^{uB+o(B)}$, or an absolute constant when $a=1$.

Here is the physical calculation. Let $N_{j,d_0}$ count distinct numerical directions with outside part $d_0$ at site $j$ satisfying the preceding prefix and slot restrictions. Put $N_j=\sum_{d_0}N_{j,d_0}$. Use zero when $\Theta_j=0$, including in ratios with numerator zero. We claim
$$
 \begin{split}
    \mathbb E\sum_{j,d_0}N_{j,d_0}^2
             &\le T e^{(2\psi-v)B+o(B)},\\
    \mathbb E N_j^2
             &\le\Theta_j^2 e^{(2\psi-v)B+o(B)} .                 \tag{10}
 \end{split}
$$
The first estimate absorbs a polynomial in $B$. The expectations are over the same word for every site.

At a fixed $j$, if any of these directions occurs, the total remote hits have prefix counts $(1+a)l+O(b)$. This event costs at most $e^{-vB+o(B)}$ by tilting the final count upward. Condition on any such vector of strip counts. Order the hits within each strip uniformly. Their law is independent drawing with replacement from weights proportional to $1/(q-1)$ conditioned on distinctness, by the Bernoulli odds formula. The strips are independent. We may forget distinctness for an upper bound at total factor $1+o(1)$ since there are $O(B)$ hits and each atom is $O(e^{-Z_0})$. In strip $l$ the probability of an arbitrary log interval of length $2W$ is $O(e^{-l})$ by the prime upper bound in unit log intervals and $\log q\ge Z_0e^{l-1}$.

Fix two possible exterior divisors, allowing equality. Each selector of hit indices has prefix sizes $l+O(b)$ and, for its exterior divisor, a log sum restricted to a fixed interval of length $W$. Before the log test there are at most $\exp((1+\psi)l+o(B))$ possible selections through strip $l$, by the binomial bound with $(1+a)l+O(b)$ choices of elements and $l+O(b)$ selected. The factorial errors, including the perturbations of the counts, are $O(b\log B)=o(B)$ uniformly.

For equal selectors there are at most $\exp((1+\psi)k+o(B))$ choices. Each has a selected column in the last $\lceil10b\rceil$ strips by the prefix requirements. Its log test costs at most $\exp(-k+o(B))$ after exposing all other draws. For unequal selectors let $l$ be the last strip of disagreement. There are at most $\exp((1+\psi)(k+l)+o(B))$ choices, since the second selection is then fixed above $l$. Choose a differing column in strip $l$ and a selected column among the last $\lceil10b\rceil$ strips of the selector missing the first column. Their membership columns have determinant $\pm1$. Expose the other draws. The two log tests constrain these two independent draws to intervals of length at most $2W$ each, costing $\exp(-k-l+o(B))$ together. The choices of columns used only the subset indices. Summing over $l$ gives an upper bound $\exp(2\psi B+o(B))$ per pair of exterior divisors, since $\psi\ge0$. Multiplication by the prefix event probability proves the second bound of (10). Using only equal exterior divisors and summing (8) proves the first one.

Truncate the load on each $(j,d_0)$ at $P=e^{(v+\epsilon)B}$. Its lost mass is bounded by its squared load divided by $P$. By (10) the expected total loss is at most
$$
     T\exp\big((2u+2\psi-v-v-\epsilon)B+o(B)\big)=o(T).
$$
This proves the weighted positive statement, with the announced separate caps, by Markov. When $\sum\Theta_j^2\le T e^{o(B)}$, the second estimate of (10) pays the same loss with just **one physical cap per site**. In every positive result, integer capacities rounded up permit an integral assignment by inserting the intermediate slot and site nodes in the flow network.

### 11. Why the zero exterior supplies half

With $n_0=0$, $a_j\mid j$, so (8) gives the sufficient second moment for flat caps. Omit the single index $j=T$ in the distribution argument if $T$ is prime. To verify the population, compare the old and new log remote parts at a uniform row, divided by $Z_1$. They tend in law to independent copies of a sum of Poisson points on $(0,1]$ with intensity $dx/x$. Here are details of the limit used. Above any fixed fractional cutoff $\delta>0$ the distinct prime counts on finitely many disjoint log bands converge jointly to independent Poisson counts by factorial moments. For the old counts a fixed order $r$ costs a total rounding error at most $O_r(e^{rZ_1}/T)$, and the reciprocal sums converge by Mertens. For the new counts independence holds at the row and the conditional law is independent of its index. At two independent uniform rows, the comparison of the joint hit law with independence charges coincident residues weighted by their hit probabilities. More explicitly the total variation cost is
$$
      O\left(\sum_{q\in\mathcal R}(q^{-2}+q^{-1}\Pr(q\mid i-j))\right)
         \ll e^{-Z_0}+B/T
$$
since equal residues cost $O(1/q)$ and different residues cost $O(1/q^2)$. The two old samples are independent, so the same comparison proves convergence in probability of the empirical proportions. Remote squares have probability $o(1)$ for either copy. The log mass below $\delta Z_1$ divided by $Z_1$ has mean $O(\delta)+o(1)$ for first hits. Finally $\log(T/i)/Z_1\to0$ in probability. The limiting sum has no atom since the part above $\delta$ has maximum atom $\delta$ and is independent of the lower part.

The full deficit divided by $Z_1$ therefore tends empirically to a continuous symmetric difference. Since $W=o(Z_1)$, half the rows have $D_s\ge4(C+1)W$ and half have $D_s<0$, up to $o_{\Pr}(T)$ rows. The first group uses at most $T e^{-4(C+1)W}=o(T)$ names. The second consists of singletons. This proves both $N/T\to1/2$ and $f/T\to1/2$, and completes the flat-cap example.


### 12. Optimal budgets fixed in advance, including genuine collapse

We can dispense with the prescribed site multiplier in (9). Allow a planner who knows the entire exterior to choose **any** nonnegative physical capacities $(P_j)$ of total at most $T e^{zB}$. Then sample the remote word. The routing itself sees everything. Take the point $(u,v)$ of the curve in §8. Use a slot cap $U$ with $\log U=uB+o(B)$.

* If $z<v$, every preassigned scheme routes only $o_{\Pr}(T)$. The proof is uniform in the scheme, meaning the supremum of its expected maximum flow is $o(T)$.
* If $z>v$, there are preassigned capacities routing $N-o_{\Pr}(T)$. For this assertion at $u=0$ we require $U$ at least a sufficiently large absolute constant.

For the first assertion use §9 unchanged, charging the high-count event against the predetermined sum $\sum P_j$ instead of $P\sum\Theta_j$. For the second, choose $a'>a$ sufficiently close to $a$ that $I(1+a')<z$ and $I(a')<u$ when $u>0$. At $a=1$ keep $a$ itself. Preassign $\lceil e^{(I(1+a')+\epsilon)B}\Theta_j\rceil$ with small enough slack. Equation (8) pays this total budget and §10 delivers the flow. The construction works integrally by rounding up within the slack. Hence at all points of this curve we know the critical exponential rate of the **optimized total advance budget** for any exterior with nonvanishing eligible mass. The order of optimization matters. If the planner may see the word, the Theorem 1 matching itself tells us how to place at most $T$ units of physical capacity at a bounded slot cap.

Here is a direct application with no upstream hypotheses. Suppose the original start $n_0$ has $Y_0=T/f(n_0,T)\to\infty$, and write $R_0=\log Y_0$. Take
$$
          W=R_0^{1/4},\qquad B=\tfrac14\log R_0 .
$$
Then $BZ_1=o(R_0)$, even for arbitrarily slow divergence. On $T-o(T)$ original rows $D_{s_i(n_0)}\ge R_0/2$ by spacing. Erasing the remote part only increases these deficits. Under **every** completion, powers of remote primes just exceeding $T$ affect at most $e^{Z_1}=o(T)$ rows, and the mean inserted log below that power cutoff is $O(Z_1)$ by the elementary interval count. Markov shows that $T-o(T)$ new rows have deficit at least $R_0/4$. There are at most $T e^{-R_0/4}$ names on them, so $N=T-o(T)$ and every completion still collapses. No assertion that the speed is preserved is needed. The two budget estimates now apply with near-total true source mass for this very exterior.

### 13. A deterministic physical concentration law for the missing exterior cost

At the preceding scales a sharper statement about the *fixed* exterior holds. For fixed $0<x<z$ count
$$
  \Theta_j(x,z)=\#\{d_0\mid a_j:\ x Z_1<D_{d_0}\le z Z_1,\
                                  [d_0]_{\le y}=[a_j]_{\le y}\}.
$$
For every fixed $h>0$, if $n_0$ collapses, then
$$
   \boxed{\quad
   \sum_{j:\ a_j>T e^{hZ_1}}\Theta_j(x,z)
               \sim e^{-\gamma_E}(z-x)TB^2 .\quad}                 \tag{11}
$$
Here $\gamma_E$ is Euler's constant. The same asymptotic holds with all $j$. These counts concern potential exterior slots on the prescribed original table, with no source weighting.

Indeed for each $d_0$ free of $\mathcal R$ in the window, the matched count is $(1+o(1)) e^{-\gamma_E} H_{d_0}/W$ by the strip proof of §3. First make its fixed truncation error arbitrarily small, then use $\log H_{d_0}/W\to\infty$. By the Bonferroni argument of (8) with relative $o(1)$ error, the harmonic sum of these $d_0$ is $(1+o(1))(z-x)Z_1 e^{-B}$ using Mertens. To justify the endpoints, apply the expansion on whole intervals of log length one with lengths $T^{1-o(1)}$, by partial summation with the rounding error of (8). Cover the two endpoint pieces by two more full intervals at negligible relative cost. This proves the total. Every row with positive count has $D_{a_j}\le zZ_1$, so their number is at most $f(n_0,T)(1+e^{zZ_1}/2)$ by spacing for the **original** full labels. On rows with $a_j\le Te^{hZ_1}$ apply the second moment of (8) and Cauchy. Their total is at most $TB^{O(1)}e^{-R_0/2+O_z(Z_1)}=o(T)$. This proves (11).

A related bound applies to the actual positive flows of §10. Every selected $j$ has $D_{a_j}\le2BZ_1$. Apart from $o(T)$ traffic, these sites must already satisfy $a_j>Te^{BZ_1}$ and
$$
                    \Theta_j > \exp((1-\epsilon)R_0)
$$
for any fixed $\epsilon>0$. For the first claim use (8), Cauchy and the same support count with $2B$ replacing $z$, allowing the factor $e^{O(B)}$ from the chosen capacities. For the second simply multiply the support bound by the threshold and $e^{O(B)}$. In particular this inherited concentration is present **before** the independent word is drawn. On the half-density example it is impossible since $a_j\le j$ everywhere.

These estimates pinpoint a limitation of the advance budget. A scheme can prepay an already exceptional old population, and (11) shows why simple harmonic counting of potential directions cannot exclude it. A bound on the incoming *source-weighted* part of this exterior concentration would be substantially stronger.

### 14. Many distinct physical partners and simultaneous non-reuse within full names

We return to the unchanged original table. There is a stronger matching if the small cutoff is below the width paid for by the genuine deficit. Write
$$
 h=R/16,\qquad 1\le w=o(R),\qquad
 U_*=\min(e^{R/4},L/4).
$$
One may take $w=1$ to maximize the order of the number of copies, or let $w$ grow. Apply (2) with $y=e^w$, but now require $h\le D_d<2h$ and $D_s\ge R/2$. Keep the same insertion and optional one-prime deletion.

**Theorem 5.** On any collapse, there are absolute constants $c_1,c_2>0$ with the following properties.

* All but $o(T)$ source rows can each be assigned at least $\lfloor c_1 R/w\rfloor$ different physical singleton sites $j$, using different inserted primes $p$ for that row. Every assignment satisfies (2) and $\log(s_j/T)>U_*$. Globally each $(j,d)$ occurs at most once. Even without the excess requirement there are at most $c_2 TR/w$ numerical slots in the whole window. Thus the simultaneous copy order is optimal at the slot level.
* Prescribe **any** graph on the $T$ source rows of maximum degree $\exp(o(L))$ before constructing the assignment, with full knowledge of the arithmetic table. Adjacent sources need never share a physical output or an inserted prime. This includes every prescribed partition into groups of size $T^{o(1)}$ by using the complete graph in each group.
* Suppose additionally $D_{s_i}/L\to0$ in probability over original rows. All selected edges can then use genuine deletion, and one can require the conflict rule across **all occurrences of the same full source label** in addition to the prescribed conflicts.

This is an existence assertion separately for each prescribed graph. It does not give one assignment avoiding every possible graph. The normalization is an explicit hypothesis for the third part only.

**Proof.** The eligible mass is $T-o(T)$ by spacing. Repeat §§4–5 with these parameters. The incoming bound (6) is unchanged. The prime interval now has reciprocal mass $\asymp h/D_c$ and lies above $H_c^{1/2}$, so the simultaneous prime trim still works, starting at $B=R/2$. Each $d$ receives $O(H_d/h)$, and has $\asymp H_d/w$ slots by §3. For bounded $w$, use the finite inclusion-exclusion formula at the finitely many small primes instead. The constants can be chosen uniform over $w\ge1$ by using this formula up to the fixed starting threshold of §3. The fractional load is therefore $O(w/h)$ per slot. Harmonic summation gives the asserted upper bound on the number of slots.

Each occupied $j$ has $s_j>T e^{-2h}$, so their number is at most $O(T e^{-7R/8})$. Count **all** slots at these sites with $\log(s_j/T)\le U_*$. Each corresponds to $k=s_j/d\le\exp(U_*+2h)$. Drop even the roughness constraint. The lcm second moment in §6 with primes starting at 2 costs $O(T(1+U_*+2h)^3)$ since $2U_*+4h\le3L/4$. Cauchy bounds their total count by
$$
           \ll T e^{-7R/16}(1+U_*+2h)^{3/2}
                \ll T e^{-R/16}=o(T).                              \tag{12}
$$
Remove all those slots, at negligible fractional cost. The survivors are automatically singleton sites.

For the first part, conditional on a fixed starting row and operation, an individual $p$ has probability $\ll D_c e^{-D_c+2h}/h\ll e^{-R/4}$ for large $R$, since $D_c\ge R/2$. A particular $j$ has probability $O(w e^{-h})$ by uniform distribution on matched slots after choosing $p$. Subprobabilities after arc deletion satisfy the same upper bounds.

For the second part choose $\tau\ge\sqrt L$, $\tau=o(L)$ so the graph degree is at most $e^\tau$. Drop just those operations for which $D_c<24\tau$. An unmarked contribution so lost is at most $24\tau/L$ per row. Every removed mark has $g\le e^{24\tau}$, costing $o(T)$ in aggregate by the mean small-prime log bound. For the third part take $\tau$ also large enough that all but $o(T)$ rows have $D_s\le\tau$, possible by normalization. Drop those exceptional rows and add edges on retained equal names. By spacing the combined maximum degree is at most $3e^\tau$. The retained operations now all use a deletion in the third part. In both cases $D_c\ge24\tau$ and $2h\le D_c/4$. The conditional probability of any one $p$ is at most $e^{-14\tau}$ for large $T$.

For a fixed source row and a retained mark, remove sites with conditional probability greater than $e^{-3\tau}$. There are at most $e^{3\tau}$ such sites. Two distinct sites can lie together on at most one of the candidate $cp$ lines. Indeed two different primes would force their product to divide the nonzero site difference divided by $c$, of absolute value at most $H_c$, whereas each prime exceeds $\sqrt{H_c}$. Thus at most $e^{6\tau}$ primes meet two or more removed sites. These primes account for at most $e^{-8\tau}$ of conditional mass. On every other line at most one site was removed, costing $O(w e^{-h})$ after averaging. This is $o(1)$ independently of the mark. Consequently the trimmed mass is still $T-o(T)$ and the per-row marginal at any particular $j$ is at most $e^{-3\tau}$.

Finally scale the surviving edge weights by $m=c h/w$ for a small absolute $c>0$ such that the total at any slot is at most one. Independently for each $(j,d)$ choose one incident edge with its scaled probability, leaving the slot empty with the unused probability. The edge identifies the source row and the operation. Each row has expected count at most $m$ and all but $o(T)$ rows have expectation at least $3m/4$, by total mass. Its count is a sum of independent indicators of variance at most $m$. Since $m\to\infty$, the expected number falling below $m/2$ is $o(T)$.

For any two rows, including a row with itself, the expected number of ordered pairs of different selected edges agreeing in $j$ or in $p$ is bounded by $2m^2$ times the maximum of the two unscaled marginal bounds. Different slots are independent and a single slot never selects two edges. For part one sum just over the $T$ self-pairs using $O(w e^{-h}+e^{-R/4})$. For parts two and three sum over self-pairs and adjacent pairs using $e^{-3\tau}$ and degree $\le3e^\tau$. Both totals are $o(T)$. Drop every source row involved in a conflict or a shortfall. Some realization drops $o(T)$ rows in total and keeps at least $m/2$ copies at all remaining rows. This proves all three assertions.

The same proof allows requiring distinct $d$ within each source row by discarding pairs with that coincidence. Conditional on a mark, a specified $d$ determines $p$, so its marginal has the same bound. This strengthening does not imply global uniqueness of $d$. Only the pairs $(j,d)$ are globally unique.

### Corollary. Arithmetic separation between different source classes

Under the normalization of Theorem 5, for any predetermined $b_T\ge1$ with $\log b_T=o(L)$, one can require that at each occupied physical site **every pair** of different incoming rows $i,i'$ satisfies
$$
 \operatorname{lcm}(s_i,s_{i'})>Tb_T,\qquad
 \frac{s_i}{(s_i,s_{i'})}>b_T,\qquad
 \frac{s_{i'}}{(s_i,s_{i'})}>b_T .
$$
Indeed restrict first to $D_s\le\tau=o(L)$ as in that proof. For fixed $s$ there are at most $\tau_0(s)e^\tau b_T$ possible $s'$ with $\operatorname{lcm}(s,s')\le T b_T$, where $\tau_0$ counts divisors. Choose $(s,s')$ and then $s'/(s,s')$. Each such name has at most $1+e^\tau$ occurrences. Uniformly on $s\le T$, $\tau_0(s)=T^{o(1)}$, by splitting the primes at $2^{1/\epsilon}$ and bounding each larger prime's factor $k+1$ by $q^{\epsilon k}$, with the finitely many smaller primes costing a fixed power of $1+L$. Connect these pairs in the conflict graph on retained rows, leaving excluded vertices isolated. Its degree is $T^{o(1)}$. Theorem 5 applies and the ratio bounds follow since $s,s'\le T$. The lcm here is of the original labels. After deleting the two primes their remaining parts can have much smaller lcm.

There is a fixed-power version with a specified loss of source population. Given $\eta>0$, there is $\delta(\eta)>0$ such that for large $T$ the same separation holds with $b_T=T^\delta$ on at least $(1-\eta)T$ source rows and with $\gg R/w$ copies per retained row. To see this, take $\tau=\delta L$ in the trimming and conflict argument, but keep only rows with $D_s\le\delta L/4$. Their omitted proportion is $o(1)$ by normalization. The graph just constructed has degree $\le T^{3\delta/2+o(1)}$. The total loss from the discarded unmarked traffic, deleted small primes through $e^{24\tau}$ and the original weight deficit is $O(\delta T)+o(T)$ by the prime first moment, with an absolute constant. Choose $\delta<1/32$ sufficiently small in terms of $\eta$. The heavy-site argument still costs $o(T)$, and the expected number of conflicts after scaling is $O(Tm^2 T^{3\delta/2+o(1)} e^{-3\delta L})=o(T)$. The number of rows whose expected count is below $3m/4$ is $O(\delta T)+o(T)$. The same rounding gives the assertion. No fixed power for a loss of $o(T)$ is claimed.


### 15. The remaining distinction

In Theorem 5 the received total is of order $TR/w$ and the possible receiving sites are at most $T/Y$. Even when conflict avoidance is imposed, one cannot replace the gap between $T^{o(1)}$ allowed neighbors and $T$ possible competitors by a union bound. Site collisions between unrelated complete labels are still possible. For example, a graph made of disjoint cliques of size $q$ only prevents sharing *within* a clique. Its combinatorics allow the same output set to be used again in every other clique.

As a concrete sufficient target, for a collapse with the choices of §12, suppose the set of $j$ with $a_j>Te^{BZ_1}$ and $\Theta_j>\exp((1-\epsilon)R_0)$ could absorb only $(1-\eta)T$ of the §10 actual flow for some fixed $\epsilon,\eta>0$ on a set of completed words of probability bounded away from zero. This would contradict §13. We have no such estimate. A bound on the average of $\Theta_j$ alone cannot give it. The sharp capacity thresholds and the advance-budget theorem are compatible with the hypothetical high exterior multiplicities.

The accompanying Flow supplement proves a separate original-table result for extension after a variable cutoff, including a marked second moment. The Pivot supplement uses a signed prime identity and adaptive descent, giving a lower bound for the full label density under a signed deficit condition. Neither supplement is required to prove §§2–14. The reproducible finite checks test identities, comparisons and assignments. They do not certify asymptotic estimates or establish priority.

Related work in this project includes [XXVII](https://github.com/RexHannes/Erdos-461-Proof-/blob/a67c78b61cf54e738db5714305ee0113acd78b02/docs/AGGREGATE_CAPACITY_RS_XXVII.md) and [XXVIII](https://github.com/RexHannes/Erdos-461-Proof-/blob/fc740b63ceb099a423abf641f3506b711fcf44ed/docs/EXTERIOR_FIBRES_RS_XXVIII.md). Classical inputs used in this core include the Mertens prime estimates, elementary concentration for independent Bernoulli variables and integrality of finite bipartite flows.

