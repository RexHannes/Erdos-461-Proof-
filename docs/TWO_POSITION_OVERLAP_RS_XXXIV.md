# Erdős #461 · Rising Sea XXXIV
## Two physical positions, an unrestricted pair estimate and the cost of aligned grids

1 January 2027. Research proofs for review. The general linear lower bound remains open in this work.

### Results and scope

For $n\ge0$ and $1\le i\le T$ put $s_i=[n+i]_{<T}$ and $b_i=[n+i]_{\le\sqrt T}$, with all multiplicities. Here $[m]_{\mathcal P}$ is the largest divisor supported on the indicated primes. Write $f=\#\{s_i\}$ and $\Delta=T^{-1}\sum_i(1-\log_T s_i)_+$. The desired uniform statement is $f\gg T$.

Work throughout with $T^{.89}<p\le T^{.90}$, dyads $[P,2P)$ starting at $T^{.89}$, and $H=T/P$. Truncate the last dyad. A grid $J_{p,r}$ consists of the physical rows $i\in[1,T]\cap(r+p\mathbb Z)$. Its cost $M_{p,r}$ is the number of distinct $b_i$ there. The low word is common and arbitrary. A cheap grid has $M_{p,r}\le c |J_{p,r}|$, with $c$ a sufficiently small **fixed** constant depending on the fixed losses in the assertion. The true phase is $-n\bmod p$. Harmonic mass means the sum of $1/p$.

* **Theorem 1** gives a bound on weighted pairs of distinct positions in **all cheap grids at once**. For any nonnegative weights, any fixed integer $m\ge1$ and $\eta>0$,
$$
 \sum_{p\sim P}\ \sum_{r\ {\rm cheap}}\ 
 \sum_{\substack{x,y\in J_{p,r}\\x\ne y}} w_xw_y
 \ll_{m,\eta} T^\eta\left(H^{-m}\|w\|_1^2+H^{m+1}\|w\|_2^2\right). \tag{1}
$$
* **Theorem 2** excludes even two hits per cheap grid in a prescribed set of size $T^{.55-\delta}$ per dyad on positive harmonic mass. Sets can be completely arbitrary and chosen after the arithmetic. This gives a coverage gap. For unrestricted cheap choices, one per prime, the physical second moment after an appropriate one-point deletion per grid is $O_\eta(T^{1.33+\eta})$. The target (G2) is $O(T)$.
* **Theorem 3** gives $f\gg T$ without normalization on a class outside the old lookup range. It allows two arithmetic sets of endpoints, with a common pair of strides, fresh origins and arbitrary choice among witnesses. Here a two-deletion version of (G2) holds. A genuine example defeats **every** one-deletion bound of order $T$, evades the lookups of XXXIII Part V and satisfies this new linear theorem.
* **Theorem 4** bounds the sum of the entire cheap list sizes in a dyad by $O_\eta(P T^\eta)$, via a divisibility constraint on the numerator of a combined frequency. **Theorem 5** bounds the number through every single row by $O_\eta(PH^{-4+\eta})$. We give a proof eliminating the exceptional centers for the cost statement.

All losses $\eta,\delta$ are fixed before choosing the cheapness threshold. When using several tests take the minimum of their thresholds. All estimates are uniform in the height of the common start. The argument is independent of any reduction to normalized collapse. The last sections distinguish direct conclusions on the unchanged table from the normalized implications. The main external analytic input to (1) is a classical mixed character bound, specified in §2. The other arguments below use elementary estimates including prime Mertens, the divisor bound and an upper sieve whose proof is included.

## 1. A test that fails at every lift of a cheap grid

We detail the four-prime support argument of [XXXIII Part I](https://github.com/RexHannes/Erdos-461-Proof-/blob/c19300876bf306dcc670cdb779415ca7a8e228b2/docs/ALIGNED_COVERAGE_RS_XXXIII.md). Fix a sufficiently large integer $j_0>52$, let $d_0=.052/j_0,\ \tau=8d_0,\ V=H^{1+\tau},\ h=\lfloor H/8\rfloor$. Use disjoint bands of mark primes
$$
 (1+\tau)/4+(j-1)d_0<\log_H q\le (1+\tau)/4+jd_0,\qquad -j_0\le j\le j_0 .
$$
Their harmonic masses $\mu_j$ are bounded above and below by positive constants, by prime Mertens. We may omit marks provided this property holds with fixed bounds. In particular the marks dividing any one positive integer $k\le H$ may be discarded. Every mark is between $H^{.19}$ and $H^{.31}$ and below $\sqrt T$.

For an anchor $x\in J_{p,r}$ choose $\sigma=1$ if $x\le T/2$ and $-1$ otherwise. All $x+\sigma pz$, $1\le z\le h$, are physical. The mark with position residue $a_q$ hits when $z\equiv \sigma(a_q-x)\bar p\bmod q$. For each ordered four-band pattern with index sum $-2,-1,0$, count ordered selections of distinct marks. The products $d$ satisfy $H<d\le V$ and have multiplicities $c_d\le24$. A selection succeeds if all four hit. Its product divides the low label, making that label unique on this grid since a repeat distance would be divisible by $p b_i>T$.

Write $t$ for the CRT vector of the target $z$ residues. For each pattern define
$$
 Z(t)=\sum_d c_d\left(\frac1h\sum_{1\le z\le h}1_{z\equiv t\bmod d}-\frac1d\right).
$$
There are constants $c,\beta>0$ such that cheapness forces $|Z(t)|\ge\beta$ in at least one pattern **at every anchor**, with either permitted set of marks. To prove this suppose a sequence has costs divided by length and all errors tending to zero. The union $S$ of successful rows has probability $o(1)$ for uniform $z$. If $N_j$ counts hits, put $A_j=N_j/\mu_j$. All tested products of falling factorials of $N_j$ divided by the corresponding products of means are supported on $S$ and have expectations $1+o(1)$, since repeated marks in reciprocal sums cost $o(1)$. Third moments are bounded and the fifth moment in the bottom band is bounded by direct CRT counting, since the respective products lie below $H$.

Use the list $B_0=A_0^2$, $B_j=A_j A_{-j}$ and $C_j=A_{j-1} A_{-j}$ for $1\le j\le j_0$. All pairwise inner products restricted to $S$ are at least $1-o(1)$. For any such $U=A_a A_b$ the difference between its square and the tested factorial version is at most $O(U(A_a+A_b))$ by specifying a repeated choice. The $L^2$ norms of $1_S A_a,1_S A_b$ tend to zero by the third moments. Thus $\|1_S U\|_2^2=1+o(1)+o(1)\|1_S U\|_2$ and all these norms tend to one. By subtraction all entries approach $B_0$ in restricted $L^2$. Under the probability proportional to $1_S B_0^2$, each ratio $U/B_0$ tends to one in probability. Where all entries are positive the product of $C_j/B_{j-1}$ is $A_{-j_0}/A_0$. Its fourth moment on this event is $o(1)$ by the fifth moment and $\Pr(S)=o(1)$, a contradiction. This sequential argument gives fixed tolerances uniformly with the stated mass bounds.

### A denominator estimate used in three different ways

Use $e(v)=\exp(2\pi\mathrm i v)$. In the Fourier expansion of $Z$ group terms by reduced denominator. The total absolute coefficient mass for any one denominator $D>1$ is
$$
                    O(h^{-1}\log^2(2V)).
$$
Indeed the coefficient from $d$ at a reduced $a/D$ costs at most $O(D/(dh\min(a,D-a)))$ if $D\mid d$. Sum first over numerators and then over multiples. There is no constant term. All denominators are squarefree with at most four prime factors. In $Z^{2m}$, let $b_D$ be the absolute coefficient sum at exact reduced denominator $D$, allowing $D=1$. Then
$$
 b_D\ll_m \frac{V^m}{h^{2m}\sqrt D}\log^{4m}(2V),\qquad
 \sum_D b_D\ll_m (V/h)^{2m}\log^{4m}(2V).                         \tag{2}
$$
For the first inequality let $Q$ be the lcm of the $2m$ **reduced** input denominators. A prime appearing exactly once cannot disappear from the sum frequency. Hence $D\mid Q$ and $Q^2\le D V^{2m}$. For fixed $D$ there are at most $V^m/\sqrt D$ possible multiples $Q$, each with boundedly many assignments to the input slots. For each assignment multiply the absolute sums. The second estimate follows from the triangle inequality before multiplication. All constants and numbers of patterns may depend on $j_0$. We always choose $m$ first, then $j_0$ so large that losses $H^{O(m\tau)}$ fit inside any prescribed positive power.

## 2. Two arbitrary rows and the proof of Theorem 1

Given **different** rows $x<y$ on a proposed grid put $k=(y-x)/p$, so $1\le k\le H$. Fix $k$, omit the marks dividing $k$, and choose the orientation from $x$. The test coordinates at this actual pair are
$$
             t_q=\sigma k\frac{a_q-x}{y-x}\pmod q .              \tag{3}
$$
For the extension to arbitrary $x,y$ give $t_q$ value zero when $y=x\bmod q$. This never alters an actual tested pair. For each $k$, sum over classes modulo $k$ and both orientations. For fixed class, pattern and sign, bound the contribution by the sum of $w_x w_y Z(t)^{2m}/\beta^{2m}$ over **all** ordered pairs in that class. This majorization, before any Fourier expansion, uses nonnegativity. We may drop the prime condition, inequalities on the quotient and the orientation restriction. An original ordered increasing pair with given $k$ determines the prime and the grid. No cost for searching over phases is incurred. Double for the reverse ordering.

### The local operator

For a nontrivial character at $q$, translation by $a_q$ in both variables reduces the matrix to
$$
         K(X,Y)= e_q(c X/(Y-X)),\quad c\ne0,\qquad K(X,X)=1,
$$
where $e_q(u)=e(u/q)$. It has operator norm $O(\sqrt q)$ for counting measure. The row and column through zero cost at most $2\sqrt q$ by their Euclidean lengths. Off the axes it is a function of $Y/X$ and multiplicative characters diagonalize it. The diagonal costs one. The other eigenvalue contributions, up to conjugating the character, are
$$
                    \sum_{v\ne0,1}\chi(v)e_q(c/(v-1)).
$$
Use [Fu and Wan, *A Class of Incomplete Character Sums*, Theorem 4.6](https://arxiv.org/pdf/1303.3650#page=16) at extension degree one with multiplicative argument $v$ and additive argument $c/(v-1)$. The latter has a simple pole, excluding $u^q-u$. The bound is $2\sqrt q$ (the trivial character also follows directly). The sign and $k$ are units at this prime.

At a reduced character modulo $D$, CRT gives a tensor product of these matrices. The norm is $O_m(\sqrt D)$ since $D$ has at most $8m$ prime factors. At $D=1$ the operator on the one residue has norm one. Put
$$
       W_{D,k,b}(u)=\sum_{x\equiv b\bmod k,\ x\equiv u\bmod D} w_x .
$$
The bilinear form of one character is bounded by $O_m(\sqrt D)\sum_u W_{D,k,b}(u)^2$. This bound also holds for complex entries since the weights are real. In (2) the denominator factor cancels this entire square root.

### Paying for all spacings and diagonals

The preceding estimates give an upper bound for the left side of (1) of
$$
 \ll \frac{V^m\log^{4m}(2V)}{h^{2m}}
     \sum_{k\le H}\sum_{D\le V^{2m}}\sum_{b\bmod k}\sum_{u\bmod D}
                                      W_{D,k,b}(u)^2.             \tag{4}
$$
After taking norms the sums are nonnegative, so one can enlarge the denominator range regardless of the omissions at $k$. A pair of distinct positions now costs at most $\tau_0(|x-y|)^2=T^{o(1)}$, where $\tau_0$ is the divisor function. The diagonal costs at most $HV^{2m}$ per position. Inserting these losses and choosing $\tau$ small proves (1). In particular there is no omitted diagonal saving in (1), even though the original target concerns distinct inputs. This is where a full linear second moment is lost.

## 3. Physical consequences

**Theorem 2a (covering obstruction).** Fix $\delta>0$. For every dyad let $A_P$ be an arbitrary set of at most $T^{.55-\delta}$ positions. A grid must meet this set in **two distinct points** to count. The harmonic mass of the primes admitting even one such cheap grid is $o(1)$ for a sufficiently small fixed cheapness threshold. This holds for sets chosen with knowledge of the entire word.

Indeed take $m=2$ and $w=1_{A_P}$ in (1). Writing $P=T^a$ the two powers before the arbitrarily small loss are
$$
        2a-.90-2\delta,\qquad 3.55-3a-\delta .
$$
The first is at most $a-2\delta$, the second at most $a-.01-\delta$. Sum over dyads. This also holds if two different allowed sets have union bounded by a constant times the size threshold. There is no requirement that the two positions be consecutive on the grid.

For the prescribed-population score of XXXIII take $B=\{i:T^{.10}\le b_i<T^{.11}\}$ and $\lambda=\log(.90/.89)$. Suppose on mass at least $\gamma>0$ the proposed menus require these two contacts, with all other menus unrestricted. Even taking the best cheap answer independently at each prime,
$$
 \big||B|-\lambda T\big|+|B|-
 \sum_p\max_{\substack{r\ {\rm allowed}\\ r\ {\rm cheap}}}|B\cap J_{p,r}|
 \ \ge\ (\gamma-o(1))T.                                         \tag{5}
$$
Empty maxima are zero. Indeed the sum is at most $(\lambda-\gamma+o(1))T$ by the grid lengths and prime Mertens. This uses a single prescribed set in the maximum of the old score.

If true phases meet the two-contact hypothesis on mass $\gamma$, then $\sum_p M_{p,-n}\gg_{\gamma,\delta} T$, since outside vanishing mass they must be expensive there. In particular $f/T+\Delta\gg_{\gamma,\delta}1$. To see the last implication directly, off the singleton set $E$ of full labels, each row has at most one giant prime, to the first power. A representative of each repeated label preserves both the low part and the prime. Thus
$$
 \sum_p M_{p,-n}\le f+\sum_{i\in E}N_i,\qquad N_i=\#\{p:p\mid n+i\}
$$
where $p$ is in the giant band. The radical price $Z_i=\log_T\operatorname{rad}s_i$ has mean $1+O(1/\log T)$ by prime summation. Off $E$ the label divides a nonzero distance $<T$, so the mean price lost on erasing powers there is $O(1/\log T)$ by summing $(\log q)/q^j$ over $j\ge2,\ q^j\le T$ with rounding bounded by a second copy. Therefore $.89\sum_E N_i\le\sum_E Z_i\le f+T\Delta+O(T/\log T)$. The deficit term is material here.

**Theorem 2b (unrestricted trimmed overlap).** Use any $N$ distinct cheap grids in the dyad, even allowing more than one phase per prime. There is a deletion of one hit from each grid such that the remaining counts $L_x$ satisfy
$$
 S=\sum_x L_x^2\ll_{m,\eta} T^\eta
       \left(N^{3/2} H^{1-m/2}+N H^{m+1}\right).                 \tag{6}
$$
Choose deletions minimizing $S$. For any one grid with deleted row $z$ and any retained $x$, swapping deletions costs $2(L_z-L_x+1)\ge0$. Thus
$$
 \left(\sum_{x\ {\rm kept}} L_x\right)^2
 \le \sum_{x\ne y\ {\rm on\ original\ grid}} L_xL_y+
            \sum_{x\ {\rm kept}} L_x .
$$
Indeed $L_x^2\le L_x L_z+L_x$. The sum over grids of the inner retained load sums equals $S$. Use Cauchy and (1) at $w=L$ with $\|L\|_1\ll NH$ to get
$$
 S^2\ll N\left[T^\eta\left(H^{-m}(NH)^2+H^{m+1}S\right)+S\right].
$$
Solving gives (6). The proof also works at a local minimum under individual swaps.

Take $N\ll P T^{\eta'}$ and $m=3$. For $P=T^a$ the two exponents at $\eta'=0$ are $2a-.5$ and $4-3a$. Both are at most $1.33$. Cauchy on the dyads and smaller internal losses give
$$
                      \sum_x L_{\rm band}(x)^2\ll_\eta T^{1.33+\eta}.       \tag{7}
$$
For one arbitrary cheap phase per prime $N\le 2P$ suffices. By Theorem 4 we may take **every cheap phase simultaneously**, decreasing the threshold in terms of $\eta$. For any selection carrying positive harmonic mass this implies at least $\gg_\eta T^{.67-\eta}$ physical positions even after arbitrary further removal of incidences leaving a positive fraction of $T$ hits. Indeed the number of initial deletions is $o(T)$ and Cauchy applies to the retained subfamily.

Directly from (1), if a set of $A$ rows contains two points on each of $N$ cheap grids, then
$$
           A\gg T^{-\eta}\min\{H^{m/2}\sqrt N, NH^{-m-1}\}.
$$
Theorem 2a is its band-uniform application. In (7) neither the power nor the implied constants are asserted optimal. Occupancy of a positive fraction of the $T$ rows alone would also be compatible with a normalized collapse. To turn occupancy into a lower bound for $f$, one needs genuinely different labels.

## 4. A linear theorem where one deletion fails

**Theorem 3.** Fix a constant $C_0\ge1$. Choose distinct primes $M,W$ with $T^{.40}\le M\le T^{.49}$ and $T^{.14}\le W\le T^{.35}$, or use the same range of prime $M$ and $W=1$. Use this common pair throughout the band. In each dyad choose two arithmetic sets
$$
            X_P=A_P+W u,\qquad Y_P=B_P+M v
$$
where $u,v$ range over arbitrary integer intervals of lengths at most $C_0 M,\ C_0 P/M$ respectively. Only values in $[1,T]$ count. Origins and intervals may change with the dyad. Select any primes in the band with a representation
$$
     x=A_P+Wu,\quad y=B_P+Mv,\quad p=y-x,\qquad
                              r_p=x\bmod p.                     \tag{8}
$$
Use any one representation per selected prime. Then after dropping its two indicated endpoints $x,y$ the physical second moment is $O_{C_0}(T)$. On any such family of fixed positive harmonic mass $\gamma$, if $r_p=-n\bmod p$ then
$$
                         f(n,T)\gg_{\gamma,C_0} T .              \tag{9}
$$
No conditions on the remaining primes or on $\Delta$ are imposed.


### Proof of the two-endpoint overlap

The diagonal over primes is $O(T)$. Count off-diagonal coincidences from dyads $P,Q$, taking $P\le Q$, $H=T/P,\ H'=T/Q$. Write a remaining row as $(1-z)x+zy$, where $z\ne0,1,\ |z|\le H$, and likewise $z'$ in the other dyad. Fix both parameters. Equality is
$$
       W[(1-z)u-(1-z')u']+M[zv-z'v']=C,                          \tag{10}
$$
with an integer $C$ fixed by the parameters and origins.

If $z=z'$ and the dyads coincide, the two differences $u-u',v-v'$ vary together on one integer line. In this case **only selected representations** matter. More generally for equal $z$ in any pair of dyads, the difference $u-u'$ is fixed modulo $M$ since $1-z$ and $W$ are units. There are $O_{C_0}(1)$ possibilities, each fixing $v-v'$ and hence $p-p'$. There are $O(P/\log T)$ possible primes $p$, so this case costs $O(T(P/Q)/\log T)$ per pair of dyads, using $O(H')$ choices of $z$. The sum is $O(T)$ by geometric summation. This deals also with $C_0>1$.

Suppose $z\ne z'$. Put $g_0=(|z|,|z'|)$ and $g_1=(|1-z|,|1-z'|)$. They are coprime, and $g_0g_1\mid z-z'$. Write $Z=\max(|z|,|z'|)$, so $g_0g_1\le2Z$. Set $a=(1-z)u-(1-z')u'$, $b=zv-z'v'$. Solutions of $Wa+Mb=C$ vary as $(a_0+Ml,b_0-Wl)$. Necessarily $g_1\mid a,\ g_0\mid b$. Since $M,W$ are units at the respective gcds, $l$ lies in one class modulo $g_0g_1$. The range of $a$ has length $O_{C_0}(MZ)$. Thus the number of possible $(a,b)$ is $O_{C_0}(Z/(g_0g_1))$, including rounding.

At fixed $(a,b)$, the two pairs of variables run on separate integer lines. The $u,u'$ slopes are $(1-z')/g_1,(1-z)/g_1$, and the $v,v'$ slopes are $z'/g_0,z/g_0$. The parameter rectangle can be enclosed in intervals of lengths bounded by constant multiples of
$$
           L_1=M g_1/Z,\qquad
           L_2=\frac{g_0}{M}\min(P/|z'|,Q/|z|).
$$
Here $|1-z|\asymp |z|$. Both lengths are at least $T^{.29}$ up to constants, since $M$ lies in the indicated range. The two primality forms $p,p'$ in the rectangle have slope determinant of absolute value
$$
                  W M\,|z-z'|/(g_0g_1).
$$
It is nonzero. The number of prime pairs is
$$
          \ll_{C_0} L_1 L_2\,\mathfrak W(z-z')/\log^2 T,
          \qquad \mathfrak W(d)=|d|/\varphi(|d|).                 \tag{11}
$$

Here are details of the sieve in (11). Sieve odd primes up to $T^\chi$ with a small fixed $\chi>0$ below $.14$. At primes away from the determinant the forbidden fraction $\beta_q$ is $2/q-1/q^2$. At the other primes at least one form has a nonzero slope since the primitive slope pairs have no common factor and $M,W$ are units. A constant zero form gives no solutions since the primes sought exceed the sieve range. Otherwise the forbidden fraction is between $1/q$ and $2/q$. Relative to $(1-1/q)^2$, the survival factor costs at most $(1-1/q)^{-1}$ at determinant primes. The determinant primes in the sieve range all divide $z-z'$.

For completeness, use squarefree indices on the sieve primes. Extend $\beta_q$ and $h_q=\beta_q/(1-\beta_q)$ multiplicatively. For $U=T^{.01}$ let $G=\sum_{d\le U}h_d$. In the full product distribution proportional to $h_d$, the mean $\log d$ is at most $2\chi\log T+O(1)$. Thus $G$ contains at least half the product for small $\chi$. Set $y_d=\mu(d)h_d/G$ through $U$, zero elsewhere, and define $\lambda_j\beta_j=\sum_{j\mid d}\mu(d/j)y_d$. Then $\lambda_1=1,\ |\lambda_j|\le j$. The square of the sum of $\lambda_j$ over indices all of whose primes are forbidden at a point majorizes the survivor indicator. Its uniform main coefficient is $\sum_d y_d^2/h_d=1/G$, by expanding $1/\beta_{(j,k)}=\sum_{d\mid(j,k)}1/h_d$. For modulus $l=[j,k]$ there are at most $l^2$ residue pairs, so the rounding before weights is $O((L_1+L_2)l+l^2)$. The total error $O((L_1+L_2)U^6+U^8)$ is absorbed. Prime Mertens now gives (11).


Multiply (11) by the number of choices of $(a,b)$. Both gcds cancel. The cost at $z,z'$ is at most
$$
             \ll\frac{\mathfrak W(z-z')}{\log^2 T}
                           \min(P/|z'|,Q/|z|).
$$
In a box $|z|\asymp U,\ |z'|\asymp U'$ the sum of $\mathfrak W(z-z')$ off the diagonal is $O(UU')$. Hold the shorter variable fixed and use $\sum_{1\le n\le X}\mathfrak W(n)\ll X$, from $\mathfrak W(n)=\sum_{d\mid n}\mu^2(d)/\varphi(d)$. The box thus costs $O(\min(PU,QU')/\log^2 T)$. Sum dyadic boxes from $H,H'$ downwards using $\sum_{j,k\ge0}2^{-\max(j,k)}<\infty$. This costs $O(T/\log^2 T)$ per dyad pair. Summing over dyads finishes the overlap proof.

### Actual labels

The endpoint union in each dyad has size $O(M+P/M)=O(T^{.50})$. Thus Theorem 2a forces $\sum M_{p,r_p}\gg T$ on any selected subfamily of fixed positive harmonic mass. Take one representative of each original full label. If a label occurs on a true grid, its representative belongs to that grid since it retains divisibility by $p$. It retains the entire low label as well. Hence the representative set sees at least $M_{p,r_p}$ hits on that grid before trimming. Removing the two endpoints costs at most $O(T^{.90})$ in total. The remaining representative incidence is $\gg T$. Cauchy and the proved second moment give (9). This step does not require any bound on singleton incidence.

### An example that separates the old and new conclusions

Take $M$ prime in $[T^{.45},2T^{.45}]$, $W=1$. Take $C_0=2$ and put $x_p=M-(p\bmod M)$, $y_p=x_p+p$. These are in $[1,M]$ and the multiples of $M$ in $[P,2P+M]$, respectively. Prescribe $-n\equiv x_p\bmod p$ simultaneously for **every** band prime by CRT. All lower-prime data are free. Theorem 3 gives $f\gg T$ for every such start. Here one may take the integer interval for $v$ to start at the first multiple index and use $C_0=2$ for all sufficiently large $T$.

No choice of just one erasure per prime can give (G2) on the whole family. In the highest full dyad, $P\asymp T^{.90}$, at least one of the two hits per prime survives inside $O(T^{.45})$ positions. Thus the second moment is $\gg T^{1.35}/\log^2 T$. This example is expensive and so is consistent with Theorem 2b.

Nor does the old lookup theorem explain the example. Each fixed candidate center $R\in[1,T]$ with $x_p\ne R$ can match only $O(M)$ primes since $p\mid R-x_p$ and each nonzero difference has boundedly many giant prime divisors. If $x_p=R$, there are $O(1+P/M)$ candidates by the residue of $p\bmod M$. Even $T^{.1}$ centers per dyad catch negligible harmonic mass. This defeats the entire Part V period range, including optimized tables. In this example (9) holds on the very configurations producing the simultaneous obstruction to one deletion and to capture.

There is also an obstruction to an aggregate-cost-only formulation. Suppose a normalized collapse exists. Change phases on just the highest full dyad to the two-endpoint example, retaining all other primes and the low lifts. The union of old and new grids has $O(T/\log T)$ rows, so $f/T$ and $\Delta$ change by $o(1)$, and the sum of grid costs changes by $o(T)$. CRT realizes the edit by keeping powers up to the first one exceeding $T$ at unchanged primes. Beyond that cutoff a hit is necessarily unique, so equality classes are preserved off the edited positions. The one-deletion obstruction persists. This conditional construction does not keep individual cheapness on the edited dyad. The distinction explains the individual hypothesis in (1).

An even stronger geometric control ignores costs. On that full dyad, set $k=8$, $M_0=\lceil (2P)^{1/k}\rceil$ and $p=\sum_{j<k}u_j M_0^j$ in base $M_0$. Use the phase through $2k\lceil P\rceil-\sum_{j<k} j u_j M_0^j$. Adding $lp$ for $0\le l<k$ gives a physical row independent of digit $u_l$. All $k$ hits lie in a union of size $\le k M_0^{k-1}$. Even after seven arbitrary deletions per grid the moment is $\gg P^{1+1/k}/\log^2 T$, superlinear in $T$. No low cost is inferred.


## 5. Counting the full cheap list by an exact divisibility test

**Theorem 4.** For every $\eta>0$, choosing a sufficiently small fixed $c>0$, every common low table satisfies
$$
               \sum_{p\sim P}\#\{r:M_{p,r}\le c|J_{p,r}|\}
                          \ll_\eta P T^\eta .                   \tag{12}
$$
Consider every anchor $x\in[1,T/2]$ with sign $+$. Each cheap grid has $\gg H$ such lifts and fails a test at every one. Use all marks. With $a$ the CRT residue of the low position classes, the nonnegative test moment at $x$ is $Z((a-x)\bar p)^{2m}$, evaluated modulo the period of all marks.

For any $D>1$ through $V^{2m}$ composed of marks and any reduced $K/D$ with $0<|K|\le D/2$,
$$
 \frac1T\sum_{p\sim P}\left|\sum_{1\le x\le T/2} e_D(K\bar p x)\right|
                          \ll_m 1 .                            \tag{13}
$$
Indeed let $b_p$ be the nonzero least signed representative of $K\bar p$. The geometric bound after normalization is at most $\min(1,D/(2T|b_p|))$. If $|b_p|\le L D/T$ then $pb_p=K+jD$ with $|j|\le 1+2LP/T$. Each right side is nonzero and of fixed polynomial height for $1\le L\le 2T$. Only boundedly many primes of this size divide it. A dyadic sum now gives $O_m(1+(P/T)\log(2T))$, proving (13).

Expand **after** taking the power. The constant term costs $O_m(P V^m h^{-2m}\log^{4m}(2V))$ in the sum over primes and anchors divided by $T$, by (2). Every other term has denominator at most $V^{2m}$, and (13) absorbs its prime sum since the additional phase involving $a$ has modulus one. Their total cost is $O_m((V/h)^{2m}\log^{4m}(2V))$. Take $m=10$, so $P H^{-m}\le1$, then make $\tau$ small. Sum over patterns and divide by the lifts per cheap phase. This proves (12).

In particular for any threshold tending to zero, the average list size on full dyads is $T^{o(1)}$ or smaller. For any fixed $\nu>0$ the primes with lists longer than $T^\nu$ have vanishing harmonic mass. This applies before choosing any one phase. The estimate on its own allows one cheap option per prime. The overshoot test alone cannot exclude one exceptional option per prime, since at $n=0$ the zero grids have $b_{jp}=j$ and no such overshoots, yet have full cost.

## 6. A uniform bound at a single physical row

**Theorem 5.** Uniformly in $1\le R\le T$ and the low word,
$$
          \#\{p\sim P:M_{p,R\bmod p}\le c |J_{p,R}|\}
                            \ll_\eta P H^{-4+\eta}.             \tag{14}
$$
There is no excluded central row for this cost assertion. Consequently even one required point per grid in a set of $T^{.40-\delta}$ arbitrary rows per dyad forces the gap (5). The one-point and two-point thresholds differ.

### Permuting the input

For every retained mark use any permutation $t_q(u)$ of its residue field. On the complete period of $u$ their combined vector is uniform. Thus (2) bounds the complete mean of $Z(t(u))^{2l}$ by $O_l(V^l h^{-2l}\log^{4l}(2V))$. Now expand $Z(t(u))^l$ in ordinary additive frequencies of **the input** $u$. Each product has period at most $V^l$ before summation. Merge coincident frequencies and use Parseval on the full period. The remaining frequencies have spacing at least $V^{-2l}$ on the circle. Over any $N$ consecutive inputs each row of the exponential Gram matrix has absolute sum $O(N+V^{2l}\log(2V))$ by the geometric bound and ordering the distances. Applying $2|ab|\le |a|^2+|b|^2$ gives
$$
   \sum_u |Z(t(u))|^{2l}
   \ll_l (N+V^{2l}\log(2V)) V^l h^{-2l}\log^{4l}(2V).           \tag{15}
$$
In particular at a fixed prime varying $R=1,\ldots,p$ gives the same bound as (14) on its number of cheap phases by $l=4$, since $H^8\le P$. At a fixed $R$, let $u$ be the integer direction, subsequently restricted to primes. Omit the marks with $a_q=R\bmod q$. The maps $\sigma(a_q-R)/u$ extended by zero at zero are permutations. If at least half the harmonic mass of each band is retained, (15) proves (14).


### Removing the exceptional-center alternative

Here is an independent argument at the absolute scale. Consider $1\le z\le X$ with arbitrary compatible phase data for the primes below $X$ and labels $c_z$ retaining multiplicities. It suffices to use positive-integer CRT realizations. The valuations may be truncated above the first power exceeding $X$ without affecting equality. Suppose that on a set of primes $\mathcal Q$ in $(X^{.18},X^{.32})$ of harmonic mass bounded below the hit class is $z=0$. Then
$$
                         \#\{c_z:1\le z\le X\}\gg X .            \tag{16}
$$
For (14) take $X=h$, $i=R+\sigma pz$. The data through $X$ induce such a word since the step is invertible. A loss of half of any test band gives the hypothesis of (16), whose exponent margins accommodate $h/H\to1/8$. Distinct local labels give distinct $b_i$ since the latter retain all these prime powers. Thus every such grid is expensive at a fixed tolerance.

To prove (16), suppose to the contrary that the label count is $o(X)$. Take all products $D$ of three distinct primes in $\mathcal Q$, so $X^{.54}<D<X^{.96}$, and grids $D\mid z$. They give $\gg X$ incidences by their reciprocal sum, with bounded multiplicity since $z$ has at most five factors above $X^{.18}$. On their union, off $o(X)$ exceptions, both radicals of $z$ and $c_z$ have log price $1+o_{\mathbb P}(1)$ in base $X$. For $z$ this follows from prime-power counting. For the other, on each grid take the product of $D$ and the distinct hit primes $\le X/D$ outside $D$. Its mean log price is $1+O(1/\log X)$ by prime Mertens and interval counting. Its second moment over incidences is bounded, since all the additional primes are below $X^{.46}$, so pair counts on the whole interval suffice. The rows with $c_z>X$ have vanishing mass by spacing. Cauchy therefore makes the mean excess of the partial price vanish, hence also the mean deficit. This proves the assertion.

Cancel common primes in the two radicals, leaving $A,B$ supported on disagreeing primes. Their common factor contains $D$. Thus with probability tending to one $AB\le X^{.95}$ and $|\log_X(A/B)|\le\lambda$ for any fixed $\lambda>0$. For each fixed $\delta>0$ only $o(X)$ incidences have a remaining factor $>X^\delta$. Here are the details. Work in the whole interval, dropping the bounded grid multiplicity, and omit $z=X$. At fixed $A,B$ there is one class modulo $AB$, and each other disagreeing prime $3\le q\le X^\chi$ forbids two classes. With $0<\chi<\min(.001,\delta)$, the one-variable square sieve of §4 gives the upper bound
$$
 \ll \frac X{AB}\prod_{\substack{3\le q\le X^\chi,\ q\nmid AB\\
                     q\ {\rm disagreeing}}}(1-2/q).
$$
Indeed the interval length is at least $X^{.05}+O(1)$, and a sieve level $X^{.004}$ has rounding cost $O(X^{.024})$ from summing the products of two weights and the numbers of forbidden classes. Single out a factor $>X^\delta$ with $\chi<\delta$. Given all other factors and its side, the ratio constraint costs $O_\delta(\lambda+1/\log X)$ in reciprocal sum. The other large primes contribute a bounded Euler product for fixed $\chi$. At every small disagreeing prime the three choices contribute exactly $(1-2/q)+1/q+1/q=1$, treating 2 at bounded cost. Let $\lambda$ decrease after taking the length limit.

Fix $u=.01$. On each grid the mean number of disagreeing target hits in $(X^\delta,X^u]$ for $0<\delta<u$ is their reciprocal sum plus $o(1)$, with bounded second moment depending on $\delta$, since $X^{2u}\ll X/D$. Any such hit leaves an uncancelled prime. Cauchy implies their harmonic mass tends to zero. Choose $Z\to\infty$, $Z=X^{o(1)}$ by diagonalization so the total disagreement mass in $(Z,X^u]$ is $o(1)$.

To pass from logarithms to integers choose fixed $k$ large and $0<v<w<u$ with $1-.75u<kv<kw<1-.55u$. Use all products $D'$ of $k$ distinct agreeing primes in $(X^v,X^w]$. Their harmonic sum is bounded below. The grids $D'\mid z$ on $[X/2,X)$ give $\gg X$ incidences of bounded multiplicity. Every prime of $z$ is $\le X^u$. Apart from $o(X)$ incidences every factor above $Z$ is simple and agreeing, by counting multiples in the parent interval and summing $\sum_{q>Z}q^{-2}$.


The two small-prime parts through $Z$ are exchangeable up to $o(1)$ in total variation on each such grid. We justify this step, since matching first powers alone would leave an absolute loss. The parameter interval has length $\gg X^{.55u}$ and step prime to all primes through $Z$. First fix any finite initial set of primes to fixed depths. For the remaining first powers compare the entire two-class hit pattern with independent uniform local residues. The expected log product of primes hitting either class is $O(1+\log Z)$ in both models by interval counting, also after the fixed conditioning. Except for $o(1)$ probability this product is at most $X^{.10u}$. Each possible hit pattern with product below this cutoff prescribes a single class modulo the product and avoidance of at most two classes at each remaining prime. For coincident classes count a joint hit as a single specification. Fix 2 among the initial primes.

The avoidance probabilities have relative error $o(1)$ uniformly. Indeed group remaining primes into strips $(Z^{2^{-j-1}}, Z^{2^{-j}}]$ of bounded reciprocal sums. On strip $j$ take Bonferroni upper and lower sums of orders $2(K+j)$ and $2(K+j)+1$. Multiply the nonnegative upper sums. For a lower bound subtract each upper-minus-lower difference times all other upper sums, by telescoping. In the independent model the avoidance probability per strip is bounded below, and the successive error divided by it is at most a constant times $C^{2(K+j)+1}/(2(K+j)+1)!$. Their sum tends to zero as $K$ increases. For fixed $K$ the expanded moduli are $\le Z^{O(K+1)}=X^{o(1)}$, since $\sum_j(K+j+1)2^{-j}=O(K+1)$. The number of terms including choices of classes is $X^{o(1)}$ by counting their squarefree products with at most $2^{\omega}$ class choices and the possible distinguished strip. Rounding on the residual interval of length $\gg X^{.45u}$ is negligible even relative to the full avoidance probability $\gg1/\log^2(2Z)$. First let $X$ grow and then $K$ grow. Summing the uniform estimates proves the pattern comparison.

At the remaining primes squared hits have probability at most twice the tail sum of $q^{-2}$ plus $O(Z/X^{.55u})$ without conditioning. At the fixed primes take the fixed depths to infinity and then enlarge the initial set. In the resulting independent local model, reflection about the sum of the two local roots interchanges their valuations at every power. Thus with probability at least $1/2-o(1)$ the target small part dominates that of $z$. On $\gg X$ distinct positions $c_z\ge z\ge X/2$ follows. Such a label has bounded multiplicity, proving (16) and finishing Theorem 5.

### Local tables and arbitrary choices

A further cost exclusion follows from the same proof. In a dyad permit arbitrary arithmetic runs in the dyad of at most $N$ integer directions, each with its own row $R$. Each entry consists of a run and a row and can be assigned a nonnegative weight. A phase is represented if the total weight of entries containing $p$ and matching $R\bmod p$ is at least one. For $1\le l\le4$ and any fixed $\delta>0$, allow total entry weight
$$
                     \frac{P H^{l-\delta}}{N+H^{2l}}.
$$
Then represented cheap phases have vanishing harmonic mass. In a run $p=p_0+ju$, parameterized by $u$, omit the marks dividing the step $j$ (take $j=1$ for one input). They cost $o(1)$ uniformly. After the center exclusions accounted for by (16), the permutation argument of (15) bounds the number of cheap inputs per entry by $O((N+H^{2l})H^{-l+\delta/2})$. Multiply by the weights and sum over dyads. For example, partitioning directions into runs of length about $H^2$ allows $\lfloor H^{1-2\delta}\rfloor$ arbitrary rows per run for small fixed $\delta$, with an unrestricted choice for each prime. The total number of entries can approach $T^{.80}$ on the exponent scale at the upper edge. Pins of comparable cardinality do not by themselves imply this representation.


## 7. Independent audit

### XXXIII Part V

I checked commit c19300876bf306dcc670cdb779415ca7a8e228b2. The archive core and that file agree byte for byte. The 19 old hashes and six deterministic replays passed. The proof checks below are separate from those runs.

* In (G3) a common center gives no collision between distinct primes after deleting its zero translate. For unequal centers put $z=gu,\ z'=gv,\ w=|c|/g$. A common prime of $u,w$ would divide $vp'$ and hence $p'$, impossible since $0<|u|<p'$. The same argument applies to $v$. Keep both restrictions when dropping $(u,v)=1$ for an upper bound.
* For a common prime period $d$, the reduced congruence fixes $v\bmod d$ at each $u$. On the solution line at least one slope is invertible there, so the parameter occupies at most one class modulo that period. The determinant in (G6) has absolute value $dw$. At a sieving prime dividing it at least one slope is still a unit since $d$ exceeds the sieve range. The one-parameter version of the square sieve in §4, with local density $2/q$ at good odd primes, gives rounding $O(U^6)$ absorbed by (G5).
* Expanding $\mathfrak W(v)$ and imposing coprimality to $w$ in each of the two sums gives one factor $1/\mathfrak W(w)$ each. For a nonzero class at $d$, remove the $d$-part of $w$ at bounded cost. For a zero class either the sum vanishes or substitute $v=dv'$. With weight $v^{-\beta}$, $0<\beta<1$, each progression has $O_\beta(1)$ partial-summation error and $\sum_{r\ge1}1/(r^\beta\varphi(r))<\infty$. The surviving main factor sums to $\sum_{g\mid |c|}1/(g\mathfrak W(|c|/g))=1$. Dropping either coprimality earlier loses this proof of uniformity.
* For distinct prime periods the exact line modulus is $de/((d,v)(e,u))$. The exceptional slope weights cost at most $\sqrt d\,T^{o(1)}$ and $\sqrt e\,T^{o(1)}$ in the square-root sums. In (G10) the chosen upper bound for the available parameter length is at least $T^{2\sigma}$ and both period-to-grid-length ratios save a power. In the equal-period case the asymmetric geometric mean needs its small fixed exponent below $\sigma/2$. Thus the errors remain negligible after divisor summation.
* In the finite-pole proof each differencing shift discards one local factor. The retained pole positions are disjoint except for a vanishing fraction of shifts since each other prime is invertible at the retained prime. The test monomial norms use the restricted, unnormalized measure on the success set. The proof in §1 checks this at order four. At an exceptional integer center the absolute comparison requires the two-root sieve, including joint hits. On the critical band (16) gives a separate way to handle the cost. Positive cost plus (G2) gives the linear bound via representatives as in §4. I found no fatal gap in Part V within its stated scope. Its one-point bound fails for unrestricted geometric assignments by §4 here.

### Pinning handoff

Let $N$ count the chosen band grids, $E=\sum_i|N_i-1_B(i)|$, $U=\{i\in B:N_i=1\}$ and $D=B\setminus U$. In a false grid all points in $U$ have distinct true owners because $pp'>T$. None is owned by the tested prime. Pinning independently at rate $\theta\ge256\log T/\lfloor T^{.10}\rfloor$ catches at least $\theta h'/8$ contacts in every false grid of length $h'$ with at least $h'/4$ such points, with probability $1-o(1)$ by a binomial lower tail and a union bound over at most $T^2$ grids. A competitor agreeing on the pins pays for every such contact by excess multiplicity. Other changed grids have over $3h'/4$ points outside $U$, which cost at most $|D|+E_{\rm competitor}$ in total. This gives the stated $4(E+E_{\rm competitor})/3+8E_{\rm competitor}/\theta$ bound.

For separate decoding mark the pinned incidences outside $U$ and the points of $D$ in an independent row sample of rate $\theta$. A false grid with at least $3h'/4$ points in $B$ and fewer than $h'/4$ in $U$ has at least $h'/2$ in $D$. Its lower-tail failure probability at threshold $\theta h'/4$ is at most $\exp(-\theta h'/16)$. On a true grid with at most $h'/8$ outside $U$, the opposite tail is at most $\exp(-\theta h'/24)$ by stochastic domination. Unmarked pinned positions cannot intersect a true unpinned grid. Finally $\sum_{i\notin U}N_i\le2E$ gives the stated $16E$ lost length. The residual mask term $O(\epsilon\log(e/\epsilon)T^{.90}\log T)$ for $E\le\epsilon T$ must be retained at general slow decay. The supplied tests replayed, including the load-25 case.


The normalization application is consistent. On $f/T+\Delta\to0$, §3 gives $o(T)$ band incidence on singletons. Each repeated row has at most one prime above $\sqrt T$ and, when present, its price differs from $1-\log_T b_i$ by the full deficit. Rows in $B$ with no such prime have a fixed deficit. Remove deficits above a fixed small tolerance, bound the boundary strips by prime Mertens, then let the tolerance decrease. This yields $E=o(T)$. The same representative count in §3 gives $\sum_p M_{p,-n}=o(T)$. Thus successful decoding on all but vanishing harmonic mass must also have vanishing total cost on those recovered coordinates.

The test uses the **absence** of contacts with unmarked pins. It gives no two positive contacts with a small set. For $n=0$, apart from the final row the label is the position. The true band grids satisfy the normalized coverage rule while $b_{jp}=j$ gives full cost. Perfect decoding alone cannot supply the missing implication.

## 8. What would close the argument

There are two separate issues. First, on a normalized collapse, the true grids have nearly disjoint first-moment coverage and low cost. Even a linear bound on their second moment could be consistent with both. A contradiction needs an independent source of cost, as in Theorem 2a. For example it would suffice to find, in every such sequence, two physical contacts on positive harmonic mass with some sets of size $T^{.55-\delta}$ per dyad. No such extraction is proved. In fact when $E=o(T)$ any such small sets can collect only $o(T)$ incidences in total, though their count could still be of order the number of primes. Counting ordinary incidences without using the errors or additional arithmetic cannot force this.

Second, without normalization the representative argument needs concentration control on the very grids that produce positive cost. Theorem 3 supplies both on the same grids. The unrestricted bound (1) concerns the complementary low-cost tests. It cannot be applied to arbitrary expensive grids. One precise place for additional cancellation is the sum over reduced denominators in (4), before taking absolute operator norms. The diagonal term in that sum is real, and simply discarding it would be invalid. The prime numerators in (13) retain signed factors involving the common low residues. They are discarded in (12).

No unconditional improvement to the all-start numerical lower bound is claimed, and no example of $f=o(T)$ has been constructed. The claims here are research proofs, without a claim of priority or external certification.

