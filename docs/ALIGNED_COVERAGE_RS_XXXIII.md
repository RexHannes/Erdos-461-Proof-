# Erdős #461 · Rising Sea XXXIII
## Giant-prime overlaps and linear bounds for aligned residue tables

1 January 2027. Research draft for independent review. The unrestricted uniform linear bound is open in this work.

For $1\le i\le T$ and $n\ge0$ write $s_i=[n+i]_{<T}$ with full multiplicity. Let $f$ count distinct $s_i$ and $\Delta=T^{-1}\sum_i(1-\log_T s_i)_+$. A normalized collapse has $f/T+\Delta\to0$.

**Main result, Part V.** In each dyad $[P,2P)$ within $T^{.89}<p\le T^{.90}$, allow an independently selected prime period $T^{.01}\le d_P\le T^{.09}$ and an arbitrary table $R_P:\mathbb Z/d_P\mathbb Z\to\{1,\ldots,T\}$. Use the dyads beginning at $T^{.89}$ and intersect them with the band. Choose all tables after seeing the entire configuration. If
$$
        \sum_P \sum_{\substack{p\ \mathrm{in\ dyad\ and\ band}\\
                      p\mid n+R_P(p\bmod d_P)}}1/p\ge\gamma>0,
$$
then $f(n,T)\ge c_\gamma T$ for all sufficiently large $T$, uniformly in the heights of the actual starts. Entries can repeat arbitrarily. The period and the table can change between adjacent dyads. We also prove a positive gap for cheap menus restricted in this way. The full giant band has reciprocal mass $\log(.90/.89)+o(1)$.

The proof uses two estimates in opposite directions on the **same** progressions. Small auxiliary primes force many positions with a sufficiently large original label. A second moment over pairs of giant primes prevents paying for them with a vanishing set of positions. Removing the base point of each progression and retaining two coprimality conditions in (G8) are essential to the proof given here. The divisor identity (G9) removes an apparent singular-series loss for every individual nonzero difference.

**Reading order.** For this result read Part V, using Part IV §3 and Part III §§3–5 only for the finite-pole case on an affine parameter. The repeated-center case is proved in Part V §5. No theorem from a previous research draft is required for this conclusion. Parts I–II give separate coverage exclusions. Part III extends the moment calculation to nested floor formulas, with an explicit upstream dependency in the rational case. Part IV treats low primes and composite directions. Part VI audits the Phase Tails handoff and states the outstanding quantifier.

### Coverage score

On the set of primes $\mathcal P=(T^{.89},T^{.90}]$ put $\lambda=\log(.90/.89)$ and $B=\{i:T^{.10}\le b_i<T^{.11}\}$ where $b_i=[n+i]_{\le\sqrt T}$. For a menu $\mathcal R_p$ of proposals consider the score
$$
 \mathcal L_{\mathcal R}=
 \big||B|-\lambda T\big|+
 \max_{U\subseteq B}\left(|U|-\sum_{p\in\mathcal P}
 \max_{\substack{r\in\mathcal R_p\\M_{p,r}\le\epsilon |J_{p,r}|}}
 |U\cap J_{p,r}|\right),                                         \tag{1}
$$
with empty maxima inside the sum set to zero. Here $J_{p,r}$ is the progression of positions $i\equiv r\bmod p$ and $M_{p,r}$ counts distinct low labels $b_i$ there. The true phase is $r=-n\bmod p$.

**Additional results.** Restrict proposals on any subfamily of reciprocal mass at least $\gamma>0$ to the union of the translated quadratic menus of Part I and the three-summand menus of Part II. Elsewhere allow all phases. For some fixed $\epsilon>0$, uniformly over the low data, the score is at least $(\gamma-o(1))T$. If the true phases are among those proposals on this mass, then $f/T+\Delta\gg_\gamma1$. A bounded global list of quadratics gives $f\gg T$ even without normalization. Constants also depend on the fixed family parameters.

The two parts use a single unedited word. Neither assumes that the opponent acts randomly, that two cheap words coexist or that there is more than one proposed answer per prime. No proof that every possible true phase graph is captured is available. The distinction between the restricted and unrestricted score is essential.

## Part I. Quadratic phases on the critical band

### 1. Statement

Let $T^{.89}<p\le T^{.90}$ be prime. Call a residue $r$ a quadratic candidate if for **some** integers $A,C,D$ with
$$
 0< |A|\le T^\delta,\qquad |C|,|D|\le T^\delta,\qquad
 \delta=10^{-4}
$$
one has $Ar^2+Cr+D\equiv0\pmod p$, with $A X^2+C X+D$ irreducible over $\mathbb Q$. Both roots are allowed. The polynomial may vary with $p$, and the selection may depend on the entire table.

Fix arbitrary low phases $a_q$ for primes $q\le\sqrt T$. Let $J_{p,r}=\{1\le i\le T:i\equiv r\bmod p\}$ and $b_i$ be the square-root labels of the common low table, with arbitrary compatible higher powers. Write $M_{p,r}$ for the number of different $b_i$ in $J_{p,r}$.

**Proposition.** There is a fixed $c>0$ such that in each dyadic block $P\le p<2P$ starting at $T^{.89}\le P\le T^{.90}$, all but $O(P T^{-.001})$ pairs $(p,r)$ with quadratic candidates have
$$
 \#\{i\in J_{p,r}:\operatorname{rad}(b_i)>T/p\}\ge c T/p.        \tag{Q1}
$$
The prime range is always intersected with the stated band. In particular $M_{p,r}\ge cT/p$ for these pairs. Equal low labels would have distance divisible by $p b_i$, which exceeds $T$. All the overshoots would be genuine original singletons if their phase were used.

Thus, for fixed sufficiently small $\epsilon>0$, the prime harmonic mass even **admitting** a cheap quadratic candidate is $O(T^{-.001}\log T)$, uniformly in the low table. In the full score (1), including its population correction, from test (8) of the Phase Tails handoff, restricting the menus to such candidates gives an actual gap $\ge (\log(.90/.89)-o(1))T$. Indeed use $U=B$ and charge the exceptional menus at their full lengths. The same argument works with unrestricted menus outside a prime subfamily of reciprocal mass $\lambda_0>0$, giving a gap $\ge(\lambda_0-o(1))T$. The unrestricted test remains open.

Two consequences for actual, unaltered starts are worth separating.

* On a normalized collapsing sequence the mass of primes whose **true** phases are quadratic candidates tends to zero. Indeed all their overshoots are singleton rows. The entire giant-prime incidence on these rows is $o(T)$ by the first-moment argument below.
* If a fixed number $J$ of moving irreducible quadratics of this height cover the true phases on a positive harmonic mass, then $f(n,T)\gg T$ **without normalization**. Each physical row $i$ hit on these primes makes $p$ divide one of the integers $Ai^2+Ci+D$, each nonzero and $O(T^{2+\delta})$. Each has at most two prime factors in the band for large $T$. Thus the multiplicity of the union in (Q1) is at most $2J$.

For the first assertion write $z_i=\log_T\operatorname{rad}[n+i]_{<T}$, denote the original singleton set by $E$, and let $\Delta=T^{-1}\sum_i(1-\log_T[n+i]_{<T})_+$. The prime first moment gives $\mathbb E z=1+O(1/\log T)$. Off $E$ all labels are at most $T$, and removing higher powers there costs $O(1/\log T)$ on average, by summing $2\log_T q/q^k$ over $q^k\le T,\ k\ge2$. Therefore $T^{-1}\sum_{i\in E}z_i\le f/T+\Delta+O(1/\log T)$. Each band hit costs at least $.89$ in $z_i$. This proves the required control when $f/T+\Delta\to0$. More generally the harmonic mass of true quadratic phases is $O(f/T+\Delta+1/\log T)$.

### 2. Four-prime test

Set $H=T/P$, $h=\lfloor H/4\rfloor$. Use the following fixed test, recalled with proof to specify the uniformity. It follows the fourth-moment argument of [Rising Sea XVIII §8.1](https://github.com/RexHannes/Erdos-461-Proof-/blob/14b82084fb27a9bf3fe7a1fbc7a0fc00b44fd1d5/docs/PAIR_RIGIDITY_RS_XVIII.md). Fix a large integer $m_0$, $d=.052/m_0$, $\varepsilon=8d\le .001$. In indices $-m_0\le j\le m_0$ use bands of primes with prices $\log_H q$ in
$$
 ((1+\varepsilon)/4+(j-1)d,\ (1+\varepsilon)/4+jd].
$$
One may remove primes dividing any nonzero integer of size at most $T^2$. The reciprocal sums $\mu_j$ tend to positive constants by Mertens, since every prime exceeds $H^{.19}$ and the removal costs $o(1)$. Relative to each trial, use one hit class per retained prime on $1\le t\le h$. Let $N_j(t)$ count band hits. For each test take four band indices with sum in $\{-2,-1,0\}$, with multiplicities $u_j$. If every test has
$$
 h^{-1}\sum_t\prod_j (N_j(t))_{u_j}=\prod_j\mu_j^{u_j}+o(1),       \tag{Q2}
$$
using falling factorials, then at least a fixed positive fraction of $t$ have a tested four-tuple. Their prime product belongs to $(H^{1+2d},H^{1+\varepsilon}]$.

Here is a proof. The third moments of each $N_j$ are bounded by counting tuples whose products lie below $H^{.91}$ for $m_0$ large. Likewise the fifth moment at $-m_0$ is bounded since even five factors there have product below $H^{.995}$. Suppose the union $S$ of tested rows has proportion $o(1)$. Set $A_j=N_j/\mu_j$ and take the pairs $U$ from the list
$$
 B_0=A_0^2,\qquad B_j=A_jA_{-j},\qquad C_j=A_{j-1}A_{-j}
 \quad (1\le j\le m_0).
$$
By the third moments $\|1_S A_j\|_2=o(1)$, in uniform row probability. For $U=A_jA_l$ the difference of $U^2$ from the corresponding normalized falling factorial is between zero and $O(U(A_j+A_l))$. Cauchy–Schwarz and (Q2) imply $\|1_SU\|_2^2=1+o(1)$ by solving the quadratic inequality. All cross inner products on $S$ are at least $1-o(1)$ by the tested moments. Thus $\|1_S(U-B_0)\|_2=o(1)$. Under the probability proportional to $1_S B_0^2$, each $U/B_0$ tends to one in probability. The finite product of $C_j/B_{j-1}$ gives $A_{-m_0}/A_0$ on the event of positive denominators, of probability tending to one. Yet the tilted fourth moment of this last ratio is $o(1)$ by $\mathbb E1_S A_{-m_0}^4=o(1)$ from the fifth moment. This contradiction proves the test, including uniform positive constants for sufficiently small test errors by sequential contradiction.

### 3. Parametrizing all candidates

For a fixed polynomial write $F(a,b)=Aa^2+Cab+Db^2$. For a root $r\in\{0,\ldots,p-1\}$ choose a primitive pair $|a|\le 2\sqrt P$, $1\le b\le 2\sqrt P$ with $a\equiv br\pmod p$. For instance take the difference of two of the first $\lfloor\sqrt p\rfloor+1$ multiples, placed in $\lfloor\sqrt p\rfloor$ equal subintervals modulo $p$, then divide by the gcd. For large $P$ the displayed bounds follow since $p<2P$.

There are integers $m,k$ with
$$
 F(a,b)=mp,\qquad 1\le |m|\le 12 T^\delta,\qquad
 b r=a+k p,\qquad 0\le k\le b.                                  \tag{Q3}
$$
Irreducibility ensures $m\ne0$. The upper endpoint $k=b$ is allowed. Write $g=(A,b)$, $B_0'=b/g$. Since $(a,b)=(p,b)=1$, $(m,b)=g$. Reducing the two identities modulo $b$ gives
$$
 k\equiv -\frac{m}{g}\,\overline{(A/g)}\,\overline a
                 \pmod {B_0'} .                                  \tag{Q4}
$$
Both inverses exist and the coefficient of $\bar a$ is a unit. Below abbreviate $B_0'$ by $B'$.

For an upper bound count all $b,m$ in these ranges with $(m,b)=g$, all integers $a$ in $[-2\sqrt P,2\sqrt P]$ coprime to $B'$, and
$$
       k= k_0(a)+jB',\quad 0\le j\le g,
$$
where $k_0(a)$ is the least nonnegative representative in (Q4), zero for $B'=1$. Each actual pair is represented and one tuple determines at most one actual pair by (Q3). We do not assume primality or that $m$ divides $F(a,b)$ in this larger space.

Discard from the test primes dividing $bm$, as allowed in §2. At any other test prime $q$, put $v_q(a)=F(a,b)\bar m\bmod q$, replaced by 1 if zero. A hit at local index $t$ is defined by
$$
              t\equiv (b a_q-a)\overline{b v_q(a)}-\bar b k\pmod q .    \tag{Q5}
$$
For actual pairs this tests exactly $r+tp\equiv a_q\bmod q$. All such $h$ positions are in $[1,T]$. For the larger space (Q5) is always one class, and its constant term depends only on $a\bmod q$ once $b,m$ have been fixed.

### 4. The incomplete inverse estimate

Use $B=B'$ in this section, $Q>1$ coprime to $B$, and $e_M(x)=\exp(2\pi\mathrm i x/M)$. For fixed $b,m,j$, any class $a\equiv a_0\pmod Q$ and any $u\not\equiv0\pmod Q$, we claim
$$
 \left|\sum_{\substack{|a|\le 2\sqrt P,\ a\equiv a_0\ (Q)\\ (a,B)=1}}
                       e_Q(u k)\right|
 \ll P^{o(1)}\left(\sqrt B+\frac{\sqrt P+Q}{B}\right)                 \tag{Q6}
$$
for $Q\le P$. All $o(1)$ in powers are uniform and can be replaced by an arbitrary fixed positive exponent for large $P$. For $B=1$ use direct counting. For $B\ge2$ the constant lift $jB$ can be removed.

Expand $e_Q(u x)$ on the integers $0\le x<B$ in additive characters modulo $B$, with coefficients $c_v$. Geometric sums give
$$
 |c_v|\le \min\left(1,\frac{1}{2B\|u/Q-v/B\|}\right),
 \qquad \sum_v |c_v|\ll \log(2B).
$$
The distance is never zero. There is also
$$
 \sum_v |c_v|(v,B)\ll Q\,\tau(B)\log(2B),                         \tag{Q7}
$$
where $\tau$ is the divisor count. Indeed majorize $(v,B)$ by $\sum_{d\mid(v,B)}d$. For $v$ divisible by $d$ the circular distances to $u/Q$ on that mesh have minimum at least $d/(BQ)$ by coprimality. The closest term after multiplying by $d$ costs $O(Q)$, and summing the remaining reciprocals costs $O(\log(2B))$.

To complete the $a$ sum write $a=a_0+Qz$ with $z$ in an interval of length $N\ll1+\sqrt P/Q$. The Fourier coefficients for this interval folded modulo $B$ are $N/B$ at zero and $O(1/\min(l,B-l))$ at nonzero frequencies $l$. In the completed sum change back to $a$ modulo $B$. Its two Kloosterman coefficients are a unit multiple of $l$ and a unit multiple of $v$, up to signs. At $l\ne0$ the classical Weil–Estermann bound is
$$
 |S(c,d;B)|\le \tau(B) B^{1/2}(c,d,B)^{1/2}.
$$
See for example [Triple sums of Kloosterman sums and the discrepancy of modular inverses, (1.4)](https://londmathsoc.onlinelibrary.wiley.com/doi/full/10.1112/jlms.70291). Thus the nonzero frequencies contribute at most $P^{o(1)}\sqrt B$, since $\sum_{l=1}^{B-1}(l,B)^{1/2}/\min(l,B-l)\ll\tau(B)\log(2B)$. At zero the Ramanujan sum is at most $(v,B)$ in absolute value. Equation (Q7) gives $P^{o(1)}NQ/B$ for this term. This proves (Q6), even at the exceptional complete periods.

### 5. Testing the fourth moments over all candidates

Fix one band test in (Q2) and $b,m,j$. Put $R=H^{1+\varepsilon}$. For each product $r_1\le R$ of the four required distinct primes write $c_{r_1}\le24$ for the ordering multiplicity. Let $L_{r_1}$ be the count of $1\le t\le h$ satisfying all four congruences (Q5). To avoid confusion the two product variables below are called $r_1,r_2$, independent of the earlier phase $r$. Consider
$$
                 Z=\sum_{r_1} c_{r_1}(L_{r_1}/h-1/r_1).
$$
Its second moment over the larger space will give (Q2), since the repeated primes lost from $\prod\mu_j^{u_j}$ cost $O(H^{-.19})$ by summing $1/q^2$.

For two products put $Q=[r_1,r_2]$ and $e=(r_1,r_2)$. Freeze $a\bmod Q$. As a function of $k\bmod r_1$, $L_{r_1}$ counts an interval under an invertible affine map, so it has mean $h/r_1$ and Fourier coefficient absolute sum $O(\log(2R))$. This follows by the geometric sum bound, since $h<r_1$. The coefficient sum stays the same when lifted to modulus $Q$. The product
$$
             (L_{r_1}-h/r_1)(L_{r_2}-h/r_2)
$$
has Fourier coefficient absolute sum $O(\log^2(2R))$ by convolution. Its constant coefficient is $O(h/Q)$. Indeed two indices $t,t'$ are simultaneously admissible in the uniform $k\bmod Q$ experiment exactly when $t\equiv t'\pmod e$, each admissible pair having probability $1/Q$. This counts $h^2/e+O(h)$ compatible pairs. Subtracting the product of means leaves the asserted error. This calculation retains every shared prime and also covers identical products.

Sum over $a$ in the enlarged space with $b,m,j$ fixed. The constant Fourier coefficient just obtained costs
$$
 O\left(\frac{\sqrt P}{h}\sum_{r_1,r_2}\frac1{[r_1,r_2]}\right)
              =O_{m_0}(\sqrt P/H).
$$
The sum is bounded by grouping the at most eight slots by their coincident primes, then using bounded reciprocal masses on the union of the fixed bands. For nonzero frequencies use (Q6) in each of at most $Q$ residue classes of $a$. As $Q\le R^2\le P^{1/2}$, $B'=b/g$, and there are $O(R^2)$ ordered pairs of products, this yields
$$
 \sum_{a} Z^2 \ll_{m_0} \frac{\sqrt P}{H}
       +P^{o(1)}H^{2+4\varepsilon}
                  \left(\sqrt {B'}+\frac{\sqrt P}{B'}\right).          \tag{Q8}
$$
Here the exponent comes from $R^4/h^2$. To see the numerical margin, $H\le T^{.11}$ and $P\ge T^{.89}$ give
$$
            H^{2+4\varepsilon} P^{-1/4}\le T^{-.00206}.
$$

There are $O(T^{3\delta})$ polynomials, $O(T^\delta)$ values of $m$, and $O(T^\delta)$ possible lifts $j$. In summing over $b\le2\sqrt P$ use
$$
 \sum_b\left(\sqrt{B'}+\sqrt P/B'\right)
       \ll P^{3/4}+\sqrt P\,T^\delta\log(2P)\ll P^{3/4}.
$$
The total over all choices is consequently
$$
        \ll P T^{5\delta+o(1)}(H^{-1}+T^{-.00206})
           \ll P T^{-.0015}
$$
for sufficiently large $T$. The finite number of tests is fixed independently of $T$. Discard all tuples with $|Z|>T^{-.0002}$ in any test, at cost $O(P T^{-.0011})$. Each genuine candidate saving no representation from this deletion is covered by at least one discarded tuple. All remaining pairs pass (Q2), with an error tending uniformly to zero. Their tested four-prime products exceed $H\ge T/p$. This proves (Q1) and the proposition.

### 6. Scope and arithmetic checks

The quantifier over the low table is uniform for each fixed word. Exceptional pairs may depend on the word. No entropy or independent randomness hypothesis is used. The proof excludes information carried by genuine quadratic congruences of small height, including moving discriminants. The case $m=0$ is outside the inverse parametrization. A linear or reducible polynomial is not included.

Every phase admits a formal relation if arbitrary coefficients are allowed. There is no proof here that a cheaply covered unmodified word must have quadratically described phases at any positive mass of primes. The unrestricted common coverage deficit and the uniform linear bound remain open.

The accompanying Python program checks finite identities in (Q3)–(Q5), the shared-prime covariance and the Fourier completion including its constant mode. It makes no numerical test of the asymptotic constants in the fourth-moment argument.

### 7. Large translated centers

The small coefficient condition can be imposed **after translating the phase**. The following variant allows the centers to be chosen after inspection of the low data.

Fix nonnegative $\theta,\kappa$ with $\theta+\kappa<.001$. Choose at most $T^\kappa$ integers $V$ of absolute value at most $T^{1+\theta}$. In a dyadic block, the centers may be arbitrary and may change from one block to the next. For every prime in the block allow every residue $r$ such that $r-V\bmod p$ is a quadratic candidate for at least one of these centers. With at most
$$
                       O(P T^{-.001+\theta+\kappa})
$$
exceptional pairs per block, (Q1) still holds for **all** these candidates. For example one may take $\theta=\kappa=.0004$. After expansion in the original variable this permits a quadratic constant coefficient much larger than $T^2$.

To prove this fix one center and partition $[P,2P)$ into $O(T^\theta)$ intervals such that every $p$ in a piece has $|p/p_0-1|\le T^{-\theta}/100$ for a common representative $p_0$. Put
$$
              j_0=\lfloor (T/2-V)/p_0\rfloor-\lfloor h/2\rfloor .
$$
For $r_0$ the residue of $r-V$ in $[0,p)$, all the rows
$$
              i=V+r_0+(j_0+t)p,\qquad 1\le t\le h
$$
lie in $[1,T]$ for large $T$. Indeed the distance from $T/2$ is at most $.015T+(h/2+3)2P<T/2-1$. Apply (Q3) to $r_0$. In (Q5) replace $a_q$ by $a_q-V$ and subtract $j_0$ on the right. These changes affect only the constant term in each class, which still depends on $a\bmod q$. In particular one may count bad representations on the **entire enlarged space** for each piece, with no interval restriction on $F(a,b)/m$. The same proof and summation over the pieces and centers give the estimate. Its uniformity is deterministic for every center, so a choice after inspection incurs only the displayed cost in the number of centers.

The coverage gap and the normalized exclusion in §1 hold with these families. The unconditional bounded-multiplicity consequence holds if there are only a bounded number of center-polynomial pairs **across the entire band**, since $|F(i-V,1)|\ll T^{2+2\theta+\delta}$ still allows at most two band prime divisors. There is no uniformity claim for heights with $\theta\ge .001$ via this subdivision argument. Nor does it permit one unrelated translated center at every prime.

## Part II. Three additive summands, including arbitrary lookup tables

### 1. A counting condition on the graph

Use $P,H,h$ as in Part I, and the local test of Part I §2. Fix $0<\xi\le .01$, $C\ge2$, and put $\kappa=\xi/1000$. Increase the fixed $m_0$ until the product overshoot parameter $\varepsilon$ of the test is at most $\kappa$. Take any finite mixture $\nu$ of laws of
$$
              (X,Y)=(X_1,Y_1)+(X_2,Y_2)+(X_3,Y_3)
$$
with the three integer pairs independent inside each component. The coordinates inside any pair can depend on each other arbitrarily. All have absolute value at most $T^C$. Allow translation by any fixed integer vector. In each component require the following.

* For every $1\le j\le3$, for $D$ any product of up to eight different test primes, and every residue $a$,
$$
                \Pr(X_j\equiv a\bmod D)\le T^\kappa/D.              \tag{S1}
$$
These products need only be tested up to $H^{2.01}$. One may omit all primes dividing an integer of fixed polynomial height, separately in each component, as allowed in Part I §2.
* For one pair indexed by 1, form integer differences $u=X_1-X_1',v=Y_1-Y_1'$ with an independent copy. Write $\gamma_u=\Pr(u)$, $\pi_u(v)=\Pr(v\mid u)$, omitting null fibers. Require
$$
              \mathcal E_*=\sum_u\gamma_u\sum_v\pi_u(v)^2
                            \le T^{-\xi}.                          \tag{S2}
$$
Use **integer** differences in this energy.

Propose as many pairs $(p,r)$ as desired, $0\le r<p$, provided that
$$
                          \nu(p,r)\ge T^{-\kappa}/P.               \tag{S3}
$$
These are counting measures on proposed points. There is no probability model for the arithmetic start, the low table, or the actual selection among proposals.

**Theorem.** For some $c>0$ depending only on the fixed parameters, all but $O(P T^{-\xi/10})$ proposed points of the dyad have at least $cH$ distinct physical positions with $\operatorname{rad}(b_i)>T/p$ in their own progression. This is uniform over the low table and construction of the proposals. The exceptional points may depend on both. Even for the smaller quotient cutoff $|J_{p,r}|$ these positions have unique labels on the progression.

### 2. A concrete class of fully specified phases

Use $p-P_0=u+Mv+MN z$, with $0\le u<M$, $0\le v<N$, $0\le z<K$, $P_0$ an integer, $MNK\asymp P$ and $M,N,K\ge T^{.24}$. The proposed representative has the form
$$
                          r=F(u)+G(v)+J(z)+c_0                    \tag{S4}
$$
whenever it is in range. Functions can be arbitrary integer tables of polynomial height. Only one of the three needs (S2). Reduction of a sum of size $O(P)$ modulo $p$ is allowed by subtracting $jp$ for bounded integers $j$. This changes the three summands by affine terms, preserving (S2).

Take uniform independent digits. Omit test primes dividing $MN$. Condition (S1) follows by counting residues since $H^{2.01}\le T^{.2211}$. A rule places mass $\asymp1/P$ on every proposed point. Up to $T^{\kappa/2}$ rules per dyad are allowed by uniform mixing for large $T$. The functions may change freely from dyad to dyad, even after inspection.

For the first block, a sufficient condition is
$$
 \#\{u_1-u_2=u_3-u_4,\ F(u_1)-F(u_2)=F(u_3)-F(u_4)\}
                        \le M^3T^{-3\xi}.
$$
Indeed discard differences $s$ with $M-|s|<M T^{-\xi}$ at probability $O(T^{-2\xi})$, then use $1/(M-|s|)\le T^\xi/M$ in (S2). This gives (S2) for large $T$.

For instance take $M=2^d$ and map binary digits to the same digits in base three. This energy is exactly $6^d$. Equality of two signed ternary digit differences forces coordinatewise equality, since the largest nonzero difference of two such vectors dominates all preceding digits together. The six choices at each coordinate are the equal differences of two binary pairs. Equality at each coordinate implies equality of the input differences as well. Hence the ratio to $M^3$ is $(3/4)^d$, which suffices even at $\xi=.01$. More generally each absolute digit weight can be greater than twice the sum of the preceding absolute weights, subject to the height limit. The two remaining lookup tables need no energy property.

### 3. From integer differences to simultaneous modular cancellation

Fix one component. For each test prime $q$ let
$$
 t_q(x,y)=
 \begin{cases}
 (a_q-y)\bar x\bmod q,&q\nmid x,\\
 0,&q\mid x,
 \end{cases}
$$
where $a_q$ is the prescribed hit class. For squarefree products $D$ of such primes combine the coordinates by CRT to define $t_D$. Write $e_D(x)=\exp(2\pi i x/D)$. We need a bound for the expectation of $e_D(k t_D(X,Y))$ for $(k,D)=1$ and $D>1$.

At one prime every normalized two-dimensional Fourier coefficient of this function has absolute value at most $2/q$. Summing first over $y$ forces at most one nonzero $x$ for a given frequency of $y$, and $x=0$ costs at most another $1/q$. Consequently the coefficients modulo $D$ are at most $2^8/D$ by CRT.

Write $\widehat\mu_j(s,t)=\mathbb E e_D(sX_j+tY_j)$, with counting measure on frequencies. Plancherel and (S1) give $\|\widehat\mu_j\|_2^2\le DT^\kappa$, also $\|\widehat\mu_j\|_4^4\le DT^\kappa$. For the first pair define
$$
 B_D=\sum_u\gamma_u\sum_{\substack{v\ne v'\\D\mid v-v'}}\pi_u(v)\pi_u(v').
$$
The distribution of $u\bmod D$ has maximum mass at most $T^\kappa/D$. Therefore
$$
 \begin{aligned}
 \|\widehat\mu_1\|_4^4
 &=D^2\sum_{s,t\bmod D}
 \left(\sum_{u\equiv s(D)}\gamma_u
                     \sum_{v\equiv t(D)}\pi_u(v)\right)^2\\
 &\le DT^\kappa(\mathcal E_*+B_D).
 \end{aligned}                                                     \tag{S5}
$$
The inequality is weighted Cauchy in $u$. In particular no independence has been assumed between the two coordinates.

Fourier inversion, independence between the three summands, and Hölder with orders $4,4,2$ now yield
$$
 \left|\mathbb E e_D(k t_D(X,Y))\right|
 \le 2^8 T^\kappa\left(T^{-\xi}+B_D\right)^{1/4}.                    \tag{S6}
$$
Translations give only a factor of modulus one in the Fourier summands. A feature of (S6) is that the modulus itself cancels.

Put $R=H^{1+\varepsilon}$. Let $r_1,r_2$ run over products in one test of Part I §2, each counted once. We claim
$$
 R^{-2}\sum_{r_1,r_2}\max_{\substack{1<D\mid [r_1,r_2]}} B_D
                              \ll_C H^{-.19}.                     \tag{S7}
$$
Here brackets mean least common multiple. For a fixed pair of unequal values $v,v'$ in (S5), at most $O_C(1)$ primes larger than $H^{.19}$ divide $v-v'$, by the height bound and $H\ge T^{.10}$. A nontrivial modulus contributing to the collision must put such a prime in $r_1$ or $r_2$. Each prime $q$ appears in at most $2R^2/q$ ordered pairs. Bound the maximum of the averages by the average of the maximum, then integrate over $u,v,v'$. This proves (S7). It also explains why the integer collision term, with $v=v'$, had to be separated first.

### 4. Restoring the absolute threshold

For one test with multiplicities $u_j$ let $c_r\le24$ be the ordering multiplicity of a product of distinct primes. Define
$$
 V_r=\#\{1\le t\le h:t\equiv t_r(X,Y)\bmod r\},\qquad
 Z=\sum_{r\le R}c_r(V_r/h-1/r).
$$
On a genuine prime proposal the factorial moment equals $Z+\sum c_r/r$, with the latter sum equal to $\prod\mu_j^{u_j}+o(1)$ by the negligible reciprocal mass of repeated prime factors.

As in Part I §5, each $V_r-h/r$ has Fourier coefficient absolute sum $O(\log(2R))$. Its product with another centered count is a function of $t_{[r_1,r_2]}$, of coefficient absolute sum $O(\log^2(2R))$ and constant coefficient $O(h/[r_1,r_2])$, including identical products. Since $\sum1/[r_1,r_2]\ll_m1$ by grouping coincident prime slots, the constant terms contribute $O_m(1/h)$ to the second moment. Here $m=m_0$ from Part I.

Reduce all nonzero frequencies to their exact denominators $D>1$ dividing the lcm. The phases use only $t_D$ even at composite abscissae. Equations (S6)–(S7) and concavity for the fourth root give
$$
 \mathbb E Z^2\ll_m H^{-1}
 +\frac{R^2}{h^2}\log^2(2R) T^\kappa
             (T^{-\xi}+O_C(H^{-.19}))^{1/4}
                     \ll_{\xi,C} T^{-\xi/5}.                        \tag{S8}
$$
Indeed $H^{-.19}\le T^{-.019}$, $R^2/h^2\ll T^{.22\kappa}$, and $\kappa=\xi/1000$. Fix $m$ after setting these parameters.

Part I §2 gives a fixed tolerance on each of the finitely many tests. By (S8) the probability of landing on a genuine proposed point with too few successful physical positions is $O_{\xi,C}(T^{-\xi/5})$. The lower bound on overshoots is uniform for all permitted omissions. We may therefore average over the mixture even if different components use different test primes. Dividing by (S3) bounds the count by $O(P T^{\kappa-\xi/5})$, sufficient for the theorem.

### 5. Paying for all simultaneous choices

Choose $\epsilon$ below the smaller of the two overshoot proportions, allowing for rounding and the difference of $H$ and $|J|$. The reciprocal mass of primes admitting even one cheap proposed choice is $o(1)$ within the restricted family, by summing the power savings over dyads. In (1) take $U=B$. Each unrestricted or exceptional prime contributes at most $T/p+1$, so the total subtraction is at most $(\lambda-\gamma+o(1))T$. This proves the stated gap. It survives fractional assignment of one unit of total phase mass at each prime. In particular a strategy that always retains just the best available answer cannot evade it.

If the proposals contain the true phases on that mass, at least a constant times $\gamma T$ incidences are original singletons. Part I §1 controls the entire giant incidence on original singleton rows by $O(f+T\Delta+T/\log T)$. This proves the introductory bound on $f/T+\Delta$. The bounded-multiplicity argument for quadratics is separate. In general there is no assumption that singletons on distinct giant grids are distinct from one another.

## Part III. Local formulas with nested integer parts

This part treats the **chosen** phases, including the case of exactly one proposed value per giant prime. The coefficients of the local formulas, their locations, even the formulas themselves may be chosen with the entire low table visible. A single formula can include arbitrarily large real coefficients, products of integer parts and a fixed number of successive roundings. There can be a polynomial number of separately chosen local formulas. An arbitrary lookup with no restrictions on its size is outside the result.

### 1. Statement and precise dependency

Use equation numbers local to this part. Let $1/2<a<b<1$, $T^a<p\le T^b$. At all primes through $\sqrt T$ choose the actual residue data of any one integer $n\ge0$. Use all valuations giving the low labels $b_i$ on $1\le i\le T$. For $1\le r\le p$ put
$$
 J_{p,r}=\{1\le i\le T:i\equiv r\bmod p\},\quad
 M_{p,r}=\#\{b_i:i\in J_{p,r}\}.
$$
One can instead use the smaller count of distinct quotient labels at the strict cutoff $|J_{p,r}|$ by retaining only those primes. A phase is **cheap** if its count is at most $\epsilon |J_{p,r}|$. For a genuine start the chosen phase is the representative of $-n\bmod p$.

Fix $0<\sigma<1$ and a positive integer $D$. A formula in an integer variable $j$ is built out of $j$, real constants, addition, subtraction, multiplication and floor, with at most $D$ operations. The constants may depend on all data. There is no coefficient size hypothesis. On $1\le j\le N$, $T^\sigma\le N\le T^D$, consider **two** such formulas
$$
                         p=F(j),\qquad r=G(j).
$$
They need only give valid integers at the indices used. Restrict to $P\le p<2P$ in a single dyad. Take any subset of indices giving distinct primes in this dyad and legitimate phases.

**Proposition.** There exist $\epsilon,\zeta>0$ depending only on $a,b,\sigma,D$ such that at most
$$
                            O(N T^{-\zeta})                       \tag{1}
$$
of these indices are cheap. The same holds for bounded trees with comparisons at the internal nodes by counting all possible formulas. The prime restriction costs no input from prime distribution in short intervals.

We give a direct proof except for one explicitly separated dependency. In the polynomial argument, if the polynomial $G$ modulo $F$ is nonconstant, the result is independent of previous rounds. In the general statement we use [Rising Sea XIX, Theorem A](https://github.com/RexHannes/Erdos-461-Proof-/blob/745febf96dcfa3b390337bf7291079d21ad84984/docs/BILINEAR_CAPTURE_RS_XIX.md) in the following form.

> For every fixed $\gamma,\xi>0$, $C\ge2$, if an interval start $m$ of length $J$ agrees modulo primes $J^\xi<q\le\sqrt J$ of reciprocal mass at least $\gamma$ with a single reduced rational of numerator and denominator at most $J^C$ in absolute value, its distinct original label count is at least $c_{\gamma,\xi,C}J$ for all sufficiently large $J$.

The preceding input is a research proof awaiting external certification. Its application is local to the actual quotient. In particular the exceptional constant-remainder case requires no claim that a lower bound for the parent transfers to a smaller grid. Without this input, the proof below gives an explicit alternative of a rational obstruction in §3 and proves (1) for all words without such an obstruction.

### 2. Consequences for true coverage

One may use, in each dyad, arbitrary formula templates indexed by $s$ with lengths $N_s$ as above, subject to
$$
                           \sum_s N_s \le P T^{\zeta/2}.              \tag{2}
$$
For instance take disjoint arithmetic progressions partitioning the integer directions in the dyad, each of length at least $T^\sigma$, and give each progression an unrelated program and an additional $T^{\zeta/3}$ candidate programs. The progressions themselves need not be intervals. A lookup according to the prime modulo a word-dependent period of size $\le P/(2T^\sigma)$ is allowed.

By (1), choosing one hit per prime for each template, the primes with **any** proposed cheap phase have total reciprocal mass $O(T^{-\zeta/2}\log T)$. This conclusion still holds after arbitrary selection among proposed phases with overlaps and multiplicities. Thus in the handoff's coverage test (8), if its cheap lists are restricted to all choices generated by these templates, choose $U=B$. The cost is at least
$$
             \big||B|-\lambda T\big|+|B|-o(T)\ge(\lambda-o(1))T,
             \qquad \lambda=\log(b/a).                            \tag{3}
$$
Indeed even the full unmasked progressions of all the surviving primes have total size $o(T)$ when selecting a phase per prime. This estimate is uniform over the low table. In particular it covers $a=.89,b=.90$.

The restriction has a consequence for the unmodified arithmetic table. For every fixed $\gamma>0$ and sufficiently large $T$, if the **true phases** on a set of giant primes of reciprocal mass at least $\gamma$ are given by (2), then
$$
        f(n,T)/T + \Delta(n,T) \gg_{a,b,\gamma,\sigma,D} 1,\qquad
        \Delta(n,T)=T^{-1}\sum_i(1-\log_T s_i)_+ .                 \tag{4}
$$
Here $s_i=[n+i]_{<T}$ is the full original label. In particular this eliminates such a class of normalized collapsing tables even when all exceptional phases cooperate and all templates were selected after the fact.

To verify (4), choose one representative of every full name. Every low label on a true grid occurs there at a representative because the prime divides the full name. Its charge is at most the number of representatives there. For $z_i=\log_T\operatorname{rad}(s_i)$ one has $\mathbb E|z-1|\ll\Delta+1/\log T$ by the prime sum for the mean, and by deleting at most one hit per prime above the power cutoff $T$ when bounding the lower deficit. The other powers have total mean log price $O(1/\log T)$ by summing reciprocal prime powers and rounding. The total grid cost divided by $T$ is at most $\mathbb E[1_{\rm rep} z]/a$, hence $O_a(f/T+\Delta+1/\log T)$. The template condition forces the cost to be at least $(\epsilon\gamma-o(1))T$ by (1)–(2). This proves (4). No lower bound on the complexity of the *true* surviving phases is assumed to hold for a general integer.

For a refinement let an arbitrary complementary family of primes have unrestricted phases. If the restricted family has mass $\lambda_0>0$, taking $U=B$ in the full test with the two types of menus gives a gap at least $(\lambda_0-o(1))T$. Each unrestricted prime can cover at most $T/p+1$ rows and the unrestricted mass is $\lambda-\lambda_0+o(1)$.

**An absolute version with no normalization.** Suppose a bounded number of ordinary polynomial templates of bounded degree capture the true phases on a fixed positive reciprocal mass, using the same templates across the entire band. Allow each template to be used only on selected indices from $1,\ldots,N$, with the sum of the lengths up to the end of each dyad bounded as in (2). For instance one may take $F(j)=j$ on the whole band and a fixed list of ordinary polynomials, testing only indices in the respective dyads. Then $f(n,T)\gg T$. To state the length condition precisely, for each template and each dyad, the selected input indices must be contained in one integer interval of length $\ge T^\sigma$, lying within $[1,T^D]$, with the sum of these lengths within that dyad at most $P T^{\zeta/2}$. Shifting the input variable on each interval preserves the degrees.

Indeed, by interpolation as in §3 the fixed templates can be taken over the rationals with polynomial height (templates accounting for only boundedly many primes can be discarded). Clear denominators with polynomial-size factors, writing the equations as $\widetilde F(j)=d p$, $\widetilde G(j)=d r$ with $d>0$. For each template form the nonzero polynomial
$$
              V(i)=\operatorname{Res}_X(\widetilde F(X),di-\widetilde G(X)).
$$
Its degree is at most $\deg F$, its coefficients are polynomially bounded and it is nonzero by the product formula over the roots of $\widetilde F$. If $i\equiv r\bmod p$, both arguments have the common root $j\bmod p$, so $p\mid V(i)$. Outside boundedly many rows at roots of any $V$, the integer $|V(i)|$ is between 1 and $T^{O(1)}$ for each template. Hence only boundedly many band primes can charge each representative. The excluded rows cost $O(T^b)=o(T)$ incidences. Thus $\sum_p M_{p,-n\bmod p}\ll f+o(T)$ on the captured set, proving the absolute bound by (1). This argument also allows any fixed list of bounded-degree nonzero integer polynomials of polynomial height controlling the incidences in the same way. It does not bound multiplicities for unrestricted families of nested floors.

### 3. Polynomial pieces and a rational exception

First suppose $F,G$ ordinary real polynomials of fixed degree at most $D'$, not necessarily integer-valued everywhere. When there are at most $D'$ selected points we can discard them. Otherwise interpolation at $D'+1$ distinct selected integer inputs shows that both polynomials have rational coefficients, with numerator and common denominator $\le T^{O_{D,D'}(1)}$ in absolute value. Indeed the inputs are integers at most $T^D$, the values are integers bounded by $2T$, and Cramer's rule applies to the Vandermonde matrix. The polynomial $F$ is nonconstant by distinctness. This is why the size of the coefficients of the original formulas does not enter (1).

Write $H=T/P$. Choose a large fixed even integer $k=2l\ge 8$ such that $2/k<\sigma/4$. For a fixed large integer $m$, put
$$
              w=1/(k^2 m),\qquad e=2kw,\qquad x_*=(1+e)/k .
$$
Use primes $q$ in the bands
$$
       x_*+(j-1)w < \log_H q\le x_*+jw,\qquad -m\le j\le m.       \tag{5}
$$
For all large fixed $m$, each $q$ is in $(H^{1/(2k)},H^{2/k})$. The product of any $k-1$ primes is $<H$, because $(k-1)(1/k+1/k^2)<1$. Any $k+1$ primes at $-m$ have product $<H$ by $(k+1)(1/k-1/k^2)<1$. A product of $k$ primes with index sum $-2,-1,0$ is in
$$
                         (H^{1+(k-2)w}, H^{1+e}].                \tag{6}
$$
The slack in these strict inequalities is fixed once $k,m$ are chosen. All these primes fit below the actual grid length when $T$ is large.

Retain primes for which the rational function
$$
                         R(u)=(n+G(u))/F(u)
$$
has a finite pole over $\overline{\mathbb F}_q$. Remove primes dividing coefficient denominators or the leading coefficient of $F$. Those cost $o(1)$ reciprocal mass. Divide $G$ by $F$ over the rationals. All resulting coefficients still have polynomial height. If the remainder is nonconstant then, outside primes dividing its chosen nonconstant coefficient and denominators, there is a finite pole. This removes at most $O(1)$ additional primes. If the remainder is a constant $-C$ the exception consists of primes with $n\equiv C\bmod q$. In this case either at least half the full reciprocal mass survives in every band of (5), or the word agrees with $C$ on a band of positive mass.

In the latter case, for any selected $p,r$ realize a nonnegative start $\widetilde n$ with $\widetilde n\equiv-r\bmod p$ and unchanged low word by CRT. For use with valuations it suffices to copy residues to the first power exceeding $T$, since the hit at that power is unique. Along $i=r+pz$ the quotient start at length $J=|J_{p,r}|$ is $m_0=(\widetilde n+r)/p-1\ge0$. It agrees with $(C+r)/p-1$ on that same band. All its primes lie in $(J^{1/(3k)},\sqrt J]$, since $H/2-1\le J\le H+1$. The rational has height at most a fixed power of $J$, as $H\ge T^{1-b}$. The input in §1 gives a uniform linear lower bound on distinct quotient labels, so no selected phase is cheap for sufficiently small $\epsilon$. This also covers $r=p$.

Henceforth use only the retained primes with every band mass $\mu_j=\sum 1/q$ bounded above and below by fixed positive constants, by the prime Mertens estimate. All saving exponents in the next section can be chosen independently of $m$.

### 4. Simultaneous moments on almost every polynomial direction

In this section use $u=1,\ldots,N$ for the input variable. Define $R(u)\bmod q$ to be zero at zeros of $F$ in each coordinate, retaining the genuine value otherwise. A selected prime value $F(u)>q$ never has this problem. Put $h=\lfloor H/4\rfloor$ and let $N_j(z,u)$ count retained primes in band $j$ for which
$$
                    z+ R(u)=0\bmod q,\qquad 0\le z<h.
$$
For an ordered tuple of $k$ prescribed band indices with sum $-2,-1,0$, let $v_j$ be multiplicities. The mean over $z$ of $\prod_j(N_j(z,u))_{v_j}$ counts distinct-prime hits, where the subscript is a falling factorial. Let $d$ run over products of the corresponding distinct primes, with ordered counts $c_d\le k!$. By additive orthogonality the difference of that mean from $\sum_d c_d/d$ is
$$
       E(u)=\sum_{\theta\in\mathbb Q/\mathbb Z,\ \theta\ne0}
                    a_\theta e(\theta R(u)),                     \tag{7}
$$
where $e(x)=\exp(2\pi\mathrm i x)$ in this display and in Fourier expressions. Evaluate the residue at the reduced denominator by the Chinese remainder theorem. In (5)–(6) the italic parameter $e$ denotes $2kw$. The frequencies have squarefree denominators dividing a product in (6). Merging like terms yields
$$
              \sum |a_\theta|\ll_k H^e\log H,\qquad
              \sum |a_\theta|^2\ll_k H^{-1+e}.                  \tag{8}
$$
For the first bound use $|a_{j/d}|$ before merging bounded by $c_d\min(h,1/(2\|j/d\|))/(dh)$, and sum over $d\le V=H^{1+e}$. For the second take instead a common uniform residue $x$ on the full period in place of $R(u)$. For two products $d,d'$ let $g=(d,d')$. Conditional on $x\bmod g$ the two counts over $z$ are independent, with conditional unnormalized means within $g/d,g/d'$ of their unconditional means. This follows by counting admissible $z$ in the fixed residue modulo $g$. Parseval and the bound
$$
       \sum_{g\le V}g^2
          \left(\sum_{\substack{d\le V\\g\mid d}}1/d\right)^2
       \ll\sum_{g\le V}(1+\log(V/g))^2\ll V
$$
give (8).

For every two different frequencies the average over $u$ of $e((\theta-\theta')R(u))$ is $O(T^{-c_*})$ for some $c_*>0$ depending only on the fixed band endpoints $a,b$, $k,\sigma,D'$. Here is a proof. By reduction and CRT this is a product of local phases at between one and $2k$ retained primes, with nonzero multipliers. Every such prime satisfies
$$
      T^{\kappa}\le q\le T^{\sigma/4},\qquad
                   \kappa=(1-b)/(2k).
$$
Retain one prime $q_0$ and apply a separate additive differencing step for each of the other primes. For an interval-supported function $|B|\le1$ on at most $N$ consecutive integers use
$$
 \left|\frac1N\sum B(u)\right|^2
 \ll \frac1M+\frac1M\sum_{s=1}^{M}
           \left|\frac1N\sum B(u+ds)\overline{B(u)}\right|,
 \qquad M=\lfloor T^{\kappa/3}\rfloor,\quad dM\le N .
$$
This follows by averaging translations and applying Cauchy on their combined support. Take $d$ successively equal to each discarded prime. The corresponding periodic factor disappears exactly, including its assigned pole values. The support remains an interval.

Off a fraction $O_{k,D'}(1/M)$ of the shift tuples, the pole sets of the different translates of the remaining rational function are disjoint over $\overline{\mathbb F}_{q_0}$. For a collision between two different subset sums of shifts, fix all shift variables except one whose coefficient in the difference is $\pm d$. For each pair of poles one residue for that shift is possible at most, because $q_0\nmid d$ and $M<q_0$. This proves the claim by the union bound.

The remaining complete sum over $u\bmod q_0$ is $O_{k,D'}(\sqrt{q_0})$ by the rational-function Weil bound, for example [Polymath, Algebra & Number Theory 8 (2014), Lemma 4.2](https://msp.org/ant/2014/8-9/ant-v8-n9-p.pdf#page=72). The disjointness preserves a pole of fixed positive order less than $q_0$, excluding an Artin–Schreier degeneracy. Assigned values at the finitely many zeros of the original denominators cost $O_{k,D'}(1)$. Summing complete periods and bounding the final remainder trivially, the normalized sum is $O_{k,D'}(q_0^{-1/2}+q_0/N)$. This applies directly if the original frequency difference involved only one prime. Iterating the displayed bound, using Cauchy over the shift indices, gives the asserted power saving, for instance $c_*=\kappa/(10\cdot 2^{2k})$.

Fix $m$ large enough that $e<c_*/8$. The mean of $|E(u)|^2$ over $u$ is
$$
             O_{k,D'}(H^{-1+e}+T^{-c_*}H^{2e}\log^2 H)
                       \ll T^{-c_1}
$$
for some fixed $c_1>0$, by (8). Since each band has fixed mass and repeated primes cost $O_{k,m}(T^{-\kappa})$ in the reciprocal main term, outside $O(N T^{-c_1/2})$ indices we have, simultaneously for all desired tuples,
$$
        \frac1h\sum_z\prod_j (N_j(z,u))_{v_j}/\mu_j^{v_j}
                       =1+o(1).                                 \tag{9}
$$
All constants may now depend on $m$. This argument deliberately averages over integer values of the parameter. Requiring primality only after the exceptional count keeps the result uniform for sparse, adversarially selected prime directions.

### 5. A support bound at any fixed even order

Fix a good selected $u$ from (9). Put $A_j=N_j/\mu_j$ and take expectations over $z$. Every monomial of degree through $k-1$ in the $A_j$, and $A_{-m}^{k+1}$, has bounded expectation. For each corresponding distinct prime product $d\le H$ the local frequency is at most $1/d+1/h\ll1/d$. Expand into falling factorials and use the size bounds after (5).

Let $S$ be the union of all successes in (9). Every row of $S$ has a radical on primes below $J$ exceeding $H^{1+(k-2)w}>J$. For the actual grid these are distinct local singleton labels. We prove $\Pr(S)\gg1$ by contradiction along any sequence with $\Pr(S)\to0$. Write $\mathbb E_S$ for integration restricted to $S$, without renormalization, and form
$$
       B_0=A_0^l,\qquad B_j=A_0^{l-2}A_jA_{-j},\qquad
       C_j=A_0^{l-2}A_{j-1}A_{-j}\quad(1\le j\le m).
$$
All their pairwise inner products on $S$ are at least $1-o(1)$ by the factorial bounds. For any member $U$ of this family, its square differs from its factorial version by at most a constant times $U$ times the sum of the degree $l-1$ products obtained by deleting one factor of $U$. Indeed a discrepancy requires coincident choices, and counting a specified coincident pair drops one free choice. The reciprocals of all $\mu_j$ are bounded for these fixed parameters. Each lower product has $L^2(S)$ norm tending to zero, by the bounds in degree $k-1$ and Hölder, since $2(l-1)=k-2$. Hence
$$
                 \|U\|_{L^2(S)}^2=1+o(1)+o(1)\|U\|_{L^2(S)}.
$$
All these norms tend to one, so $\mathbb E_S(U-B_0)^2\to0$. Under the probability tilted by $1_S B_0^2/\mathbb E_S B_0^2$, every $U/B_0$ tends to one in probability. On a set of tilted probability tending to one all these products are positive and
$$
                 A_{-m}/A_0=\prod_{j=1}^{m} C_j/B_{j-1}\to1 .
$$
But the tilted $k$th moment of this ratio is at most $\mathbb E_S A_{-m}^k/\mathbb E_S B_0^2=o(1)$ by the $(k+1)$st moment. This contradiction proves the support claim.

We have proved (1) for ordinary polynomial pieces, with a power saving uniform over their coefficients, even for real polynomials fitted only to some of the indices. The denominator $p$ at each selected index is prime and $q<p$ throughout. The occurrence of a test at $z$ is precisely $q\mid n+G(u)+p z$. There is no change to the low data.

### 6. A constructive reduction for nested floors

For every fixed integer $d\ge1$ there exists $\eta_d>0$ such that, uniformly for real $\alpha$ and large $X$, some integer $1\le q\le X$ satisfies
$$
                         \|q^d\alpha\|\le X^{-\eta_d}.             \tag{10}
$$
Here $\|\,\cdot\,\|$ is distance to the nearest integer. We recall a proof to keep coefficient size out of the argument. For $d=1$ use Dirichlet's pigeonhole argument. For $d\ge2$, take $\eta_d>0$ small, with $4\eta_d 2^{d-1}<1/4$. If all values miss this neighborhood, the Fejér kernel of order $K=\lceil X^{3\eta_d}\rceil$ is $O(X^{2\eta_d}/K)$ everywhere on the sequence. Its constant Fourier coefficient is one and its $O(K)$ coefficients have magnitude at most one. Thus some $1\le h\le K$ has
$$
             \left|\sum_{s\le X}\exp(2\pi\mathrm i h\alpha s^d)\right|
                          \gg X/K.
$$
Put $\gamma=d!h\alpha$ and choose coprime $a,b$ by Dirichlet with $1\le b\le X^{d-1/2}$ and $|b\gamma-a|\le 2X^{-d+1/2}$. If $b\ge X^{1/2}$, $d-1$ differences and the geometric sum bound give a contradiction. More explicitly, writing $Y=X^{d-1}$, the normalized sum raised in modulus to $2^{d-1}$ is at most
$$
 O_d(X^{-1})+X^{-d+o(1)}
       \sum_{s\le Y}\min(X,1/\|\gamma s\|).
$$
Indeed each differencing uses the translation inequality of §4 with step 1 and $\lfloor X\rfloor$ shifts, using Jensen between steps. The last phase is linear with coefficient $\gamma$ times the product of shifts. Each product has $X^{o(1)}$ representations by the fixed-order divisor bound. In any group of at most $\lfloor b/4\rfloor$ successive $s$ the fractional parts are separated by at least $1/(2b)$ by the rational approximation. The sum is $O((Y/b+1)(X+b\log(2b)))$. This gives $X^{-1/2+o(1)}$ in the bound for the powered normalized sum, contradicting the displayed lower estimate. If $b<X^{1/2}$ instead, take $q=d! h b$. Then $q\le X$ and $\|q^d\alpha\|\le 2 q^{d-1}X^{-d+1/2}\le X^{-\eta_d}$ for the chosen sufficiently small $\eta_d$. This proves (10).

**Polynomial floor partition.** Given any real polynomial $P$ of bounded degree $d$ on $1,\ldots,U$, there is a partition into arithmetic progressions of lengths at least $U^{c_d}$, for some $c_d>0$. On each progression, $\lfloor P\rfloor$ agrees pointwise with **one of a bounded list** of polynomials of degree at most $d$ in the new progression variable. The choice may change from point to point.

Use induction, with constants immediate. For degree $d$ apply (10) to the leading coefficient with $X=\lfloor U^{1/3}\rfloor$. On each class modulo $q$, the leading coefficient of the restricted polynomial differs from an integer by $O(U^{-\eta_d/3})$. Subdivide the class into consecutive parameter blocks of lengths between $U^{\eta_d/(6d)}/2$ and $2U^{\eta_d/(6d)}$, distributing remainders evenly. After translation to the local variable the leading coefficient is unchanged. Subtract its nearest integer times the $d$th power, retaining that integer polynomial for restoration later. The residual degree $d$ term has absolute value below one on the entire block. Thus the desired value is the restored integer polynomial plus the floor of the remaining lower degree polynomial plus one of $-1,0,1$. Apply induction on the block. The list size and all exponents depend only on $d$.

Starting at the inputs of a formula, preserve lists of polynomial possibilities for every already computed expression. Addition, multiplication and subtraction preserve finite lists. At a floor operation apply the partition successively for every possibility of its argument, refining the progression partition and restricting every earlier list. The number of refinements along each branch is bounded in terms of the operation count. All final progressions have length at least $N^{c(D)}$, and the number and degrees of the resulting ordinary polynomial choices are bounded in terms of $D$ alone. This holds jointly for both outputs. Apply §§3–5 with the new length exponent $\sigma c(D)$, summing the errors over the lists and over the disjoint final progressions. If a polynomial piece has too few selected points for interpolation, its $O_D(1)$ points per progression are absorbed by decreasing the final saving. The same decrease handles the finitely many list elements. This proves (1).

### 7. Further scope and a sharp qualification

The formulas can compute winding in the variable modulus. Suppose a real expression $A(j)$ is given by the preceding operations and satisfies $|A(j)|\le T^C$ on the selected indices. For the canonical residue of $\lfloor A(j)\rfloor$ modulo the polynomial direction $p=F(j)$, the additional division by $p$ is allowed. To see this first apply §6 to obtain ordinary polynomial possibilities for $A,F$. On pieces with sufficiently many selected points the polynomial $F$ takes values in $[P,2P]$ there. A direct interval subdivision suffices when $F$ is affine with every value in the dyad, as in the usual application $F(j)=p_0+dj$. More generally we may discard a bounded number of short intervals as follows.

Restrict to the components of $P\le F\le2P$, a bounded number of real intervals by the degree bound. In a piece of length $U\ge T^\theta$ for fixed $\theta>0$, discard components with fewer than $U^{1/2}$ integer inputs. On each remaining integer interval of length $V$ the variation of $F$ per unit is $O_{D}(P/V)$ by polynomial interpolation at equally spaced nodes. Partition each interval into blocks of lengths comparable to $\sqrt V$. There $F/F_0=1+O_D(V^{-1/2})$ with $F_0$ its initial value. The finite geometric series for $1/F$ is a polynomial of bounded degree in the input with error below $T^{-C-2}$ for sufficiently many terms, depending on $C,\theta,D$. Multiplication by $A$ approximates $A/F$ to less than one at the selected inputs. Taking a floor and allowing an additive choice in $\{-1,0,1\}$ is valid. The floor partition applies once more. The canonical representative in $[1,p]$ is $\lfloor A\rfloor-p\lfloor A/p\rfloor$, with a possible addition of $p$ at zero. The discarded points cost $O_D(U^{1/2})$ per original piece, again a power saving. This argument only bounds the winding numerator on the selected inputs, and is separate from the unrestricted real coefficient statement in §1. Here and below the saving and budget for optional winding depend also on its fixed height exponent.

For example the phases can come from a separate formula in each remainder class modulo a large period. The expression
$$
 \left\lfloor \alpha j\lfloor\beta j^2\rfloor+
              \xi\lfloor \theta j\lfloor\kappa j\rfloor\rfloor^2\right\rfloor
 \pmod{p_0+dj}
$$
is covered with polynomially bounded winding numerator, allowing different real parameters on every progression. A more general family may prescribe arbitrary lookup arrays on all but one of finitely many coordinates, provided on the remaining coordinate each formula has a polynomially long run and (2) holds. The degree, number of floor operations and lower bound on the length exponent are all fixed before the limit.

The restriction on representation is genuine. If one can use a separate single-index template at every prime, the table's preferred phase is itself a permissible formula. Likewise nothing in (1) bounds a fully arbitrary permutation of the input indices. There is no proof here that unedited aligned phases must have a representation satisfying (2). A rarity statement about randomly translated candidate lists would not fill this gap.

## Part IV. A linear bound for original labels without normalization

### 1. Independent theorem for genuine prime and composite directions

Fix $0<a<b<1$, $\eta>0$, $0<\sigma<a/2$ and $\gamma>0$. Use a set $\mathcal A$ of squarefree integers $T^a<D\le T^b$ all of whose prime factors exceed $T^\eta$, with $\sum_{D\in\mathcal A}1/D\ge\gamma$. Make either of these assumptions.

* $b\le 1/2$. In particular the directions can be **all primes** of a band below the square root, or any subfamily of the stated mass.
* Each $D$ has exactly $l$ prime factors, all $\le T^{1/(l+1)}$, for a fixed $l$. This admits composite directions up to $T^{l/(l+1)}$, even though their pairwise products need not fit in the interval.

In each dyad $P\le D<2P$, beginning at $P=T^a$, choose an integer $d$ and an integer lookup table $R$ satisfying
$$
              T^\sigma\le d\le P T^{-\sigma},\qquad
              1\le R(u)\le P,\qquad 0\le u<d.
$$
Require different entries for different indices. Suppose the actual common start $n$ satisfies
$$
                  -n\equiv R(D\bmod d)\pmod D
                  \qquad (D\in\mathcal A).                          \tag{L1}
$$

**Theorem.** Uniformly in all these data,
$$
                          f(n,T)\ge cT.                             \tag{L2}
$$
No normalization, bound on $n$, or previous research conjecture is needed. The constant may depend on the fixed parameters. The tables, the covered set and the periods may be chosen after seeing everything. In fact an entry may occur up to $dT^{-\tau}$ times for any fixed $\tau>0$, and the upper bound on entries can be increased to $T^C$ for any fixed $C\ge1$, allowing dependence on $\tau,C$.

For example in a low prime band take an arbitrary permutation of $1,\ldots,d$ in each dyad and prescribe (L1) on every prime. CRT realizes every such prescription, with arbitrary phases on every other prime. Even a single proposed phase for each prime, jointly realized by a genuine unbounded integer, is covered. For composite directions the assertion treats the actual phase modulo the entire product. It does not assume arbitrary assignments on overlapping products are realizable.

### 2. No overcount of physical positions

Let $N_i$ count the directions in $\mathcal A$ dividing $n+i$. In the first case
$$
                  \sum_i N_i^2\le 2T\sum_{D,D'\in\mathcal A}
                         1/[D,D']\ll_{a,b,\eta}T.                   \tag{L3}
$$
Here brackets denote least common multiple. It is at most $T$ and interval counting gives the inequality. Each direction has at most $b/\eta$ factors. Group their slots by equal primes in the two products and bound the reciprocal sum for each union by a bounded power of $\sum_{T^\eta<q\le T}1/q=O_\eta(1)$. In the prime-only case the sum is at most $\Lambda+\Lambda^2$, $\Lambda=\sum_{\mathcal A}1/D$.

In the second case let $Z_i$ count the primes in $(T^\eta,T^{1/(l+1)}]$ dividing $n+i$. Then $N_i\le Z_i^l$ and $\sum_i Z_i^{l+1}\ll T$ by the same interval count on products of at most $l+1$ primes. Thus in either case $\sum_i N_i^v\ll T$, with $v=2$ or $v=1+1/l$, respectively.

It suffices to put $\gg\gamma T$ direction incidences on the **actual** rows $E=\{i:s_i>T\}$. Each such row has an original singleton label by spacing. Hölder gives
$$
           \gamma T\ll\sum_{i\in E}N_i
              \le |E|^{1-1/v}\left(\sum_i N_i^v\right)^{1/v},
     \qquad f(n,T)\ge |E|\gg\gamma^{v/(v-1)}T.                     \tag{L4}
$$
No bound on powers of the complementary part of $n+i$ enters this step.

### 3. Producing actual singleton incidences

For each input class of the table, work over the entire run of integers $F(u)=D_0+du$ in the dyad, $1\le u\le N$, with $N\asymp P/d\ge T^\sigma/2$ (complete the final dyad). Use $G(u)=R$ the constant entry. Write $H=T/P$. Use the proof of Part III §§3–5 with $k$ large enough that
$$
                      2/k<\min(\sigma/8,\eta/2)
$$
and then $m$ sufficiently large. The test primes satisfy $T^{(1-b)/(2k)}<q<T^{\eta/2}$. In particular **no** selected direction has a common factor with any test prime. The run-length exponent can be taken to be $\sigma/2$. In Part III primality of the direction in the sampling and support steps was used only to ensure invertibility at these primes. The relation $D>H$ was not needed. Test rows $i=R+D z$ for $0\le z<\lfloor H/4\rfloor$ lie in $[1,T]$.

Omit primes dividing $d$ at reciprocal cost $o(1)$. The finite pole of $(n+R)/(D_0+du)$ fails at other primes precisely when $n+R\equiv0\bmod q$. The full mass in each test band has a uniform positive lower bound $\mu_*$ by Mertens. Call an entry value bad if it loses at least $\mu_*/3$ reciprocal mass to that congruence in some band. Only a bounded number of different values can be bad in the whole argument. Two different values share only primes dividing their nonzero difference of absolute value $\le T^C$, hence of total reciprocal mass $O_{a,b,k,C}(T^{-(1-b)/(2k)})$. All the test primes in all dyads have bounded total reciprocal mass as a union, being in $(T^{(1-b)/(2k)},T^{2/k})$. Take a fixed number of bad values, sum their masses and subtract pair intersections. If the number exceeds three times a bound for the full union mass divided by $\mu_*$, this contradicts the union bound from below for large $T$.

Bad entries therefore cost $O(T^{-\tau})$ reciprocal mass per dyad by counting input lengths, taking $\tau=\sigma$ for distinct entries. For good entries use Part III's finite-pole argument. In each run the number of exceptional selected directions is $O(N T^{-\zeta})$ for some fixed $\zeta>0$. Across all runs and dyads the combined exceptional mass is $o(1)$. Every remaining direction has $\gg H$ actual positions where the distinct test primes have product above $H$. The original radical there exceeds $DH\ge T$ by coprimality and (L1). This proves the premise of (L4).

For the larger entry range replace $R$ by its representative in $[1,D]$ using Part III §7 with numerator $R$. The new polynomial choices take the form $R+F(u)W(u)$. Interpolate the integer winding count at a bounded number of selected inputs, where it has polynomial size, and discard pieces with too few inputs as in Part III. Thus the obstruction is still $n+R\equiv0\bmod q$, apart from $O(1)$ excluded primes per piece from denominators and leading coefficients. Use the final positive run-length exponent in choosing $k$. All discarded portions still save a fixed power.

### 4. A broader dichotomy

In §1 replace (L1) by capture of the **actual** phase graph on the same mass by the local templates of Part III §1 with budget (2) there, including nested floors and optional polynomial winding. The output is now $(D,r)$ with $1\le r\le D$. For sufficiently small fixed $\zeta$ in that budget, either

* $f(n,T)\ge cT$, or
* some reduced rational $A/B$ of polynomial height agrees with $n$ on primes in $(T^{(1-b)/(2k)},T^{2/k})$ of reciprocal mass $\gg1$. When the directions are prime, the same rational can also be required to agree with $n$ on a positive reciprocal mass of the covered directions.

The constants may depend on $\gamma$ and all fixed template and band bounds. This dichotomy is independent of earlier research. With [XIX, Theorem A](https://github.com/RexHannes/Erdos-461-Proof-/blob/745febf96dcfa3b390337bf7291079d21ad84984/docs/BILINEAR_CAPTURE_RS_XIX.md) applied to the parent, the second outcome gives the same linear conclusion as the first. This last extension relies on that prior proof.

Indeed assign each captured direction to just one template and partition into polynomial pieces as in Part III, obtaining a fixed positive length exponent. Choose $k$ after this partition bound with $2/k<\eta/2$ as well. Apply §3 and (L4) to pieces with enough finite-pole mass. On each remaining piece polynomial division gives
$$
                         G=FW-C_0
$$
with coefficients of polynomial height, and a fixed positive mass of test primes agrees with $C_0$ modulo $q$. There are only boundedly many such exceptional rationals across the whole argument by the intersection proof of §3 using the cross determinant of two fractions.
Either the good pieces retain at least $\gamma/3$ mass, or a single rational accounts for a positive mass of the remaining directions. For the latter assertion on **prime** directions, clear denominators in $G=FW-C_0$. Except at primes dividing those denominators, $n\equiv C_0\bmod F(u)$ by the actual phase condition. There are only $O(1)$ exceptional selected primes per piece by distinctness and polynomial height. Absorb them by decreasing $\zeta$ in the template budget. For composite directions one cannot discard a whole grid of values sharing an exceptional denominator factor this way. The assertion for them uses agreement only on test primes, which suffices for XIX since $2/k<1/2$. In particular the independent proof of (L2) uses no such clearing at the directions.

### 5. A version for arbitrary giant directions with no rational input

The distinct-entry lookup statement of §1 also gives a gap in the **full score** (1) of the introduction when used as a menu on the giant band there. No bound on the multiplicity of the physical outputs is needed for this conclusion. In §3 the proof of a large radical on the low word uses only the actual low primes of the fixed word. Hence it applies to the proposed phases, even before any are selected at the giant primes. It forces $M_{p,r}\gg T/p$ except on $o(1)$ harmonic mass. One can use a different permutation in each dyad, answering on every prime with just one proposed phase. The same proof as in Part II §5 gives the stated score gap. This does not invoke XIX.

### 6. The actual Frozen Grid exponents

The same conclusion for composite directions applies to the original matrix
$$
 D=pq,\qquad T^{.48}<p\le T^{.49},\qquad T^{.31}<q\le T^{.32}.
$$
Indeed let $Z_i$ and $Z_i'$ count divisibility by primes of the two respective bands. On the original interval $\sum Z_i^2\ll T$ and $\sum (Z_i')^3\ll T$, since $.98<1$ and $.96<1$. For **any** subfamily the pointwise multiplicity satisfies $N_i\le Z_i Z_i'$, so Hölder gives
$$
     \sum_{i\in E} N_i\le |E|^{1/6}
             \left(\sum_iZ_i^2\right)^{1/2}
             \left(\sum_i(Z_i')^3\right)^{1/3}.
$$
This replaces (L3)–(L4), giving $\gg\gamma^6 T$ distinct overshoot rows under the entry hypothesis in §1. The incidence argument preceding (L4) needs no moment hypothesis and works with $\eta=.30$ here. The broader dichotomy of §4 transfers too. More generally, multiplicities bounded by $\prod_j Z_{ij}^{r_j}$ can use any fixed integer moment orders $m_j$ for which the corresponding bands lie below $T^{1/m_j}$ with fixed positive lower exponents and $\sum_j r_j/m_j<1$.

The assertion is conditional on capture of the genuine composite residues, a stronger requirement than a supply of unrelated local phases. It gives no existence theorem for such capture. For example using distinct entries much smaller than the individual primes risks making the matrix condition vacuous, since one fixed prime must see consistent residues on all its incident directions. The prime case of §1 and the next part have no such realizability problem.

## Part V. A cross-prime overlap bound for simultaneous giant-prime lookups

### 1. First statement with one common period

Fix $1/2<a<b<1$ and a constant $\sigma>0$. Take one prime $d$ with
$$
 T^\sigma\le d\le T^{\min((1-b)/2,2a-1)-\sigma}.
$$
Use dyads $[P,2P)$ beginning at $T^a$, intersected with $(T^a,T^b]$. In each dyad pick **any table** $R_P$ of integers in $[1,T]$, indexed by $0,\ldots,d-1$. Everything may depend on the entire table, and each dyad has a fresh table. For an arbitrary common start define
$$
 \mathcal A=\{p\in(T^a,T^b]:\ p\ {\rm prime},\
          -n\equiv R_P(p\bmod d)\pmod p\},\qquad
 \gamma_T=\sum_{p\in\mathcal A}1/p.
$$
Then for every fixed $\gamma>0$ and all sufficiently large $T$ there is a uniform implication
$$
                \gamma_T\ge\gamma\quad\Longrightarrow\quad f(n,T)\ge c(a,b,\sigma,\gamma)T.   \tag{G1}
$$
In particular the theorem applies to the critical band $(T^{.89},T^{.90}]$ with $T^{.01}\le d\le T^{.04}$. This is an unconditional assertion about the actual original interval. It does not use XIX. Even if there are no restrictions on the low word and there is exactly one jointly realized phase per prime, covering positive harmonic mass forces a linear number of distinct full labels.

There is no condition on how often entries repeat, or on the prime divisors of their differences. CRT realizes the whole menu with arbitrary data outside the band. Such families may simultaneously align on every prime. They cannot do so at low cost. A bounded number of lookup schemes is allowed by pigeonhole.

### 2. The overlap theorem

Count **all nonzero translates** in a phase,
$$
 I_p^*=\{i\in[1,T]:i=R_P(p\bmod d)+z p,\ z\in\mathbb Z,\ z\ne0\},\qquad
       L_i=\#\{p:i\in I_p^*\}.
$$
The count $L_i$ may use all primes of the band, whether or not in $\mathcal A$. Uniformly over all the tables just specified,
$$
                           \sum_i L_i^2\ll T.                       \tag{G2}
$$
The restriction to $z\ne0$ is essential in the proof. At $z=0$ many primes with the same entry share a row, and an untrimmed second moment could be much larger. The total number of incidences lost here is $O(T^b)=o(T)$.

The diagonal in (G2) is $O(T)$ by reciprocal prime sums. Consider distinct ordered primes $p,p'$ in dyads $P,Q$, and write $H=T/P$, $H'=T/Q$. Fix their indices $h,h'$ modulo $d$, both nonzero. For a collision put $c=R_Q(h')-R_P(h)$, so
$$
                     zp-z'p'=c,\qquad
      1\le |z|\le H,\quad 1\le |z'|\le H'.                              \tag{G3}
$$
If $c=0$ this cannot happen since $|z|,|z'|<p,p'$. Otherwise write $g=(|z|,|z'|)$, $z=gu$, $z'=gv$, so $g\mid |c|$, $(u,v)=1$. We must have
$$
                      uh-vh'\equiv c/g\pmod d.                    \tag{G4}
$$
The congruence fixes $v\bmod d$ once $u$ is given. It supplies the second factor $1/d$ below. We do **not** assume independence of the indices and the offsets.

For fixed admissible $u,v$, the solutions to $up-vp'=c/g$ are of the form $(p_0+v t,p'_0+u t)$ in the integers. The two index conditions select at most one class of $t\bmod d$, since $u,v$ are coprime. Thus the progression of pairs has slopes $vd,ud$ and parameter interval of length at most
$$
         1+L_0,\qquad L_0=\frac1d\min(P/|v|,Q/|u|)
                       \ge T^{2a-1}/d.                            \tag{G5}
$$

Write $W(x)=|x|/\varphi(|x|)$ for nonzero integers. The number of prime pairs on this line is at most
$$
                \ll_\sigma
         \frac{L_0}{(\log T)^2}\,W(uv\,c/g).                      \tag{G6}
$$
Here is the uniform upper sieve argument. Let $y=T^\chi$ with $\chi>0$ sufficiently small compared with $\sigma,a$ so $y<d$. At each prime $3\le s\le y$ the two linear forms for the primality test have two forbidden classes unless $s\mid uv c/g$. In fact the determinant is $\pm d c/g$. At a dividing prime at least one slope is a unit and there is at least one forbidden class. If a whole form vanishes modulo a sieve prime there are no admissible prime pairs, since the primes sought exceed $y$. A single forbidden class instead of two increases the product of survivor densities by a factor $(s-1)/(s-2)$. Dividing this factor by $s/(s-1)$ gives $1+1/(s(s-2))$, with bounded product. Thus Mertens gives the factor $O_\chi(W(uv\,c/g)/(\log T)^2)$.

For clarity, let $\beta_s$ be each forbidden fraction, $h_s=\beta_s/(1-\beta_s)$, and extend both functions multiplicatively on squarefree products. Use $U=T^{\sigma/20}$ and $G=\sum_{m\le U}h_m$ on this support. The full product distribution with weights $h_m$ has mean $\log m$ at most $2\log y+O(1)$, hence $G\ge\frac12\prod_s(1+h_s)$ for $\chi$ small. Let $y_m=\mu(m) h_m/G$ through $U$ and set $\lambda_j\beta_j=\sum_{j\mid m}\mu(m/j)y_m$. Then $\lambda_1=1$ and $|\lambda_j|\le j$. Square the sum of the $\lambda_j$ over products of primes at which the parameter hits a forbidden class. This majorizes survival. Expanding $1/\beta_{(j,k)}=\sum_{m\mid(j,k)}1/h_m$ gives main coefficient $\sum_m y_m^2/h_m=1/G$. Rounding each pair costs at most $jk$ before weights. Total rounding is $O(U^6)$, absorbed since $L_0\ge T^\sigma$. This proves (G6).

### 3. Cancelling the singular factor for every difference

Put $w=|c|/g$. There are **two** more restrictions on the actual pair,
$$
                              (u,w)=(v,w)=1 .
$$
If a prime divides $u,w$ it must divide $v p'$, which is impossible since $(u,v)=1$ and $|u|<p'$. The other case is symmetric. Erasing these two conditions prematurely can cost an unbounded factor when all the entries have been chosen in the same residue class at many small primes.

For $1\le X,w\le T$, uniformly in $e\bmod d$, one has
$$
       \sum_{\substack{1\le v\le X\\v\equiv e\bmod d\\(v,w)=1}}
                  \frac{W(v)}{\sqrt v}
        \ll\frac{\sqrt X}{d W(w)}+T^{o(1)} .                      \tag{G7}
$$
For a sum with no residue constraint omit $d$ on the right. To verify it for $e\ne0$ remove $d$ from $w$ at cost at most a factor two and denote the remaining part by $w_0$. Expand $W(v)=\sum_{r\mid v}\mu^2(r)/\varphi(r)$, where $(r,dw_0)=1$. For $v=rm$, inclusion-exclusion over $l\mid w_0$ and summation of $1/\sqrt m$ in the progression of step $dl$ gives
$$
       \sum_{\substack{m\le X/r\\rm\equiv e\bmod d\\(m,w_0)=1}}
             \frac1{\sqrt m}
       =\frac{2\sqrt{X/r}}{d W(w_0)}+O(\tau(w_0)).
$$
The per-progression error is $O(1)$ by monotonicity. Both series $\sum_r \mu^2(r)/(r\varphi(r))$ and $\sum_r \mu^2(r)/(\sqrt r\,\varphi(r))$ converge, and the divisor bound absorbs the error. The free sum follows in exactly the same way without the modulus. For $e=0$ the sum is zero if $d\mid w$, otherwise substitute $v=dm$ and use $W(dm)\le2W(m)$ and the free bound.

Split into the four choices of signs of $u,v$. Use $L_0\le\sqrt{PQ}/(d\sqrt{|uv|})$ in (G6). Sum over $1\le |u|\le H/g$, $1\le |v|\le H'/g$, first over $v$ using (G4) and then over $u$. We may now discard $(u,v)=1$, retaining both coprimalities with $w$. By (G7) the bound per $h,h',g$ for $c\ne0$ is
$$
 \begin{aligned}
 &\ll \frac{\sqrt{PQ}\,W(w)}{d\log^2 T}
   \left(\frac{\sqrt{H/g}}{W(w)}+T^{o(1)}\right)
   \left(\frac{\sqrt{H'/g}}{d W(w)}+T^{o(1)}\right)\\
 &\ll \frac{T}{d^2\log^2 T}
        \left(\frac1{g W(w)}+T^{-\sigma+o(1)}\right).                \tag{G8}
 \end{aligned}
$$
In the error use $W(w)\le\tau(w)=T^{o(1)}$, $1/\sqrt H\le T^{-\sigma}$ and $d/\sqrt{H'}\le T^{-\sigma}$. Now the total main weight for **each fixed nonzero difference** is exactly
$$
                   \sum_{g\mid |c|}\frac1{g W(|c|/g)}
                  =\frac1{|c|}\sum_{w\mid |c|}\varphi(w)=1.         \tag{G9}
$$
This exact identity is for the weights in the upper bound, not for the number of prime pairs. The errors sum to $o(1)$ in the parentheses. There are at most $d^2$ pairs of indices, so the contribution is $O(T/\log^2 T)$ per dyad pair. Summing over $O((\log T)^2)$ dyad pairs proves (G2).

### 4. The bounded set of exceptional centers

Use the incidence argument of Part IV §3, up to but **excluding** its use of (L4). This part needs only the size of a run and invertibility of its directions at the mark primes. Here each run has length $\asymp P/d\ge T^{\sigma}/2$, and the direction prime exceeds $T^a$. The last dyad uses the full input run before restricting the prime indices. For a given entry $R$ count $i=R+zp$ if $R\le T/2$, and $i=R-zp$ otherwise, with $1\le z\le\lfloor H/8\rfloor$. These are all physical rows. Changing sign negates the tested rational function and shifting the interval by one leaves the Fourier arguments intact. A fixed change of the sampled length from $H/4$ to $H/8$ affects only the constants. Thus no winding reduction is needed.

The proof there gives a bounded number of **entry values across all dyads** where the pole test could fail. It did not use a multiplicity assumption to bound this number. Except at these values and on $o(1)$ harmonic mass, each prime supplies $\gg T/p$ distinct rows of low radical exceeding $T/p$, using its proposed phase even if that phase is not the true one. For a captured prime each is a row of actual full label exceeding $T$. If at least $\gamma/2$ captured mass avoids the bad values, then
$$
            \gamma T\ll\sum_{i:s_i>T} L_i
                 \le \sqrt{ f(n,T)\sum_i L_i^2}.
$$
By (G2) this proves (G1). Otherwise a single integer $1\le R\le T$ satisfies $p\mid n+R$ on a fixed positive harmonic mass of giant primes. The next section deals with this case directly.

### 5. A single center, with proof of the absolute scale step

We supply the integer-center argument to keep (G1) independent of the general rational theorem. It uses the cancellation of common primes from earlier rounds, specialized here to a center inside the interval. In fact fix **any** background through $\sqrt T$ and **any** prime subfamily in the band of harmonic mass at least a fixed $\lambda_0>0$. Without requiring $p\mid n+R$, the grids $p\mid i-R$ contain $\gg T$ incidences away from the center with $p b_i\ge T/4$. Suppose for contradiction that only $o(T)$ such incidences occur. Write $L=\log T$ and $r_i=|i-R|$ away from $R$. The grids $p\mid i-R$ are disjoint away from $R$ because any two primes have product exceeding $T$. Their union $U$ away from $R$ has size $\gg T$.

On $U$, both $\log(p\operatorname{rad}(b_i))/L$ and $\log(\operatorname{rad} r_i)/L$ tend to one in probability. For the latter, $r_i<T$ and all but $o(T)$ values have $\log r_i/L\to1$ in probability. Removing powers costs $O(1/L)$ in mean by summing reciprocals of prime powers of order at least two. For the former, on the grid of length $H_p=T/p+O(1)$ add to $\log p/L$ the radical prices of the target primes below $T/p$. The grid average is $1+O(1/L)$ by counting classes. The marker sum has bounded second moment on $U$ since the grids are disjoint there and the marker primes lie below $\sqrt T$, so ordinary pair counts apply. Removing the center from all grids costs $o(T)$ in the first moment, since its charge per grid is $O(1+T/(pL))$. The partial sum is bounded above by the target radical price, which is at most one except on the assumed $o(T)$ exceptional incidences. Cauchy bounds the excess of the partial sum above one by $o(T)$ in total, so its total deficit is $o(T)$ too. This gives the convergence.

Cancel common primes of the two radicals leaving coprime squarefree remainders $A_i,B_i$. Both use only primes $\le\sqrt T$ where $-n$ and $R$ disagree as position residues. The common product contains $p>T^a$. Indeed $r_i/p<T^{1-a}$ and both radicals use exactly the same prime $p$ above $\sqrt T$. Hence on $U$, off $o(T)$ rows, $A_i B_i\le T^{1-\rho}$ for some fixed $0<\rho<2a-1$, and $|\log(A_i/B_i)|\le\lambda L$ for any fixed $\lambda>0$.

For each fixed $\delta>0$, only $o(T)$ rows of $U$ have a prime above $T^\delta$ left after cancellation. Here are the details. Count in the full interval the pairs of remainders satisfying the two inequalities and having such a prime. For fixed products $A,B$ the hits specify one class modulo $AB$, and each other disagreeing prime $3\le q\le T^\chi$ forbids two classes there. Take $\chi$ sufficiently small in terms of $\rho,\delta$, with $\chi<\delta$. The sieve in (G6) with available length at least $T^\rho$ gives an upper bound
$$
          \ll \frac{T}{AB}
                 \prod_{\substack{3\le q\le T^\chi,\ q\nmid AB\\
                                   q\ {\rm disagreeing}}}
                            (1-2/q).
$$
Single out a prime $>T^\delta$ and its side. After fixing the other factors its reciprocal sum is $O_\delta(\lambda+1/L)$ by Mertens in the log window. The remaining small disagreeing primes each cost exactly $(1-2/q)+1/q+1/q=1$ after allowing absence or assignment to either side. The prime 2 costs a constant, and the larger primes cost at most $\prod_{T^\chi<q<T}(1+2/q)=O_\chi(1)$. Thus the result follows by letting $\lambda$ decrease to zero after taking the length limit.

Choose $0<u<(1-b)/3$. On each grid count hits of target disagreement primes $T^\delta<q\le T^u$ for $\delta<u$. The mean equals their reciprocal mass plus $o(1)$, uniformly by interval counting. The second moment is bounded for fixed $\delta$ by $T^{2u}=o(T/p)$. The previous paragraph gives vanishing density of the support, so Cauchy proves that the reciprocal mass is $o(1)$. By a diagonal choice there is $z\to\infty$, $z=T^{o(1)}$, such that the total disagreement mass on $(z,T^u]$ tends to zero.

To obtain labels on the absolute scale, keep a subfamily of positive reciprocal mass on a fixed exponent interval $(a_0,b_0]$ of width less than $.05u$ by finite subdivision and a subsequence. Pick a fixed $k'$ and $0<a'<b'<u$ such that
$$
                1-.75u<a_0+k'a'<b_0+k'b'<1-.55u.
$$
This is possible by taking $k'$ large and then the smaller price interval sufficiently narrow. Use products $D=pD'$ where $p$ is in this subfamily and $D'$ is a product of $k'$ distinct agreeing primes in $(T^{a'},T^{b'}]$. These products have positive total reciprocal mass by Mertens, the vanishing disagreement mass and negligible repeated-prime costs. Take the grids $D\mid i-R$ in one interval of length $\gg T$ where $|i-R|\ge T/4$. The refined grids contain $\gg T$ incidences with bounded multiplicity, since an integer of absolute value between 1 and $T$ has at most $1/a'$ distinct factors from the small band, and only one giant factor. The residual $|i-R|/D$ is at most $T^u$. Thus every prime of $|i-R|/p$ is at most $T^u$. Except on $o(T)$ incidences, every prime above $z$ in this quotient occurs to power one and also divides $n+i$, by the disagreement mass and the square sum $\sum_{q>z}1/q^2=o(1)$, using the bounded multiplicity and counting on the whole parent interval.

For the primes up to $z$ the two products of prime powers have an exchangeable joint law up to $o(1)$ in total variation on every grid. We give the justification since a deterministic size comparison cannot be inferred from equality of marginal means. The parameter interval has length $\gg T^{.55u}$ and step $D$ invertible at those primes. Compare the joint hit pattern at first powers with independent uniform local residues. Except for $o(1)$ probability the product of all hit primes is $\le T^{.10u}$ in either experiment, by Markov on its logarithm of mean $O(1+\log z)$. For each remaining pattern the hits prescribe one class modulo this product, followed by avoidance of at most two classes at every other prime up to $z$. The prime 2 may be fixed first. For the remaining primes the avoidance probability has relative error $o(1)$ uniformly.

To see the last assertion group the primes into strips $(z^{2^{-j-1}},z^{2^{-j}}]$ of bounded reciprocal mass. In strip $j$ use the inclusion-exclusion upper sum through order $2(K+j)$ and the next lower sum. Multiply the nonnegative upper sums and for the lower estimate subtract the sum of each upper-lower difference times the other upper sums, by telescoping. In the independent model the relative errors tend to zero as $K\to\infty$, since each strip has avoidance bounded below and the next symmetric sum is at most $C^{2(K+j)+1}/(2(K+j)+1)!$. For fixed $K$ the expanded moduli are at most $z^{O(K+1)}=T^{o(1)}$, with $T^{o(1)}$ patterns of classes and strip choices, so total rounding on the remaining interval of length $\gg T^{.45u}$ is negligible even relative to a probability $\gg 1/(\log z)^2$. Take $T$ first, then $K$. Summing the uniform relative estimates proves the pattern assertion.

The proof allows first fixing full residues to any fixed power at a fixed finite set of small primes. The remaining squares contribute at most twice the tail of $\sum 1/q^2$ plus $O(z/T^{.55u})$. At the fixed primes, deeper powers have arbitrarily small probability by increasing the fixed depths. This proves the comparison for all valuations by taking these cutoffs successively. In the independent local model reflection $i\mapsto R-n-i$ exchanges the two valuations at every prime power simultaneously. Consequently on at least half the incidences up to $o(T)$ the target small part dominates the reference small part. Combined with the larger factors this gives $p b_i\ge |i-R|\ge T/4$ on $\gg T$ different positions of the given subfamily. This is the required contradiction. If the primes are captured then $p b_i\mid s_i$. A label $\ge T/4$ occurs at most five times by spacing. This proves the center assertion and finishes (G1).

**Joint coverage corollary.** For any fixed reciprocal mass $\lambda_0>0$, every subfamily of at least that mass, with the prescribed lookup phases and an arbitrary common low word, contains $\gg_{\lambda_0}T$ incidences with $p b_i\ge T/4$. Use §4 before capture if the good entries contribute half the mass, or the single-center proof of §5 otherwise. On a single grid such a $b_i$ can occur at most five times since equal labels have distance divisible by $p b_i$. Hence for some $\epsilon=\epsilon(\lambda_0)>0$ the primes with cheap prescribed phases have mass below $\lambda_0$. In particular, restricting the lists in the introductory score on mass $\gamma>0$ to one such lookup rule gives a gap at least $(\gamma/2-o(1))T$ by taking $\lambda_0=\gamma/2$. A fixed number of simultaneous rules works with $\lambda_0$ divided by their number and a common smaller tolerance. The loss $\gamma/2$ can be reduced to any fixed positive amount by choosing the tolerance accordingly.

### 6. Larger and separately chosen periods

The conclusion (G1) holds even with a different prime $d_P$ in every dyad, provided
$$
         T^\sigma\le d_P\le T^{\min(1-b,\,a-1/2)-\sigma}.            \tag{G10}
$$
Thus in the critical band every dyad may use its own period anywhere in $[T^{.01},T^{.09}]$, for example. The pole proof is unchanged, as is the treatment of exceptional centers. We detail the second moment.

Fix $0<\lambda<\sigma/2$. Estimate (G7) remains valid with $v^{-\beta}$ and $X^{1-\beta}$ in place of $v^{-1/2}$ and $\sqrt X$ for any fixed $0<\beta<1$. The summation error remains bounded per progression, and the divisor series $\sum \mu^2(r)/(r^\beta\varphi(r))$ still converges. When $d_P=d_Q=d$ use (G4) as before, but majorize
$$
                L_0\le P^\lambda Q^{1-\lambda}/
                           (d |v|^\lambda |u|^{1-\lambda}).
$$
Divide the resulting estimate by $T/(d^2\log^2 T)$. The main term is $O(1/(g W(w)))$. The errors are bounded by
$$
    T^{o(1)}\left(H^{-\lambda}
      +d/(H')^{1-\lambda}+d/(H^\lambda(H')^{1-\lambda})\right),
$$
saving a fixed power because $H,H'\ge T^{1-b}$ and $d\le T^{1-b-\sigma}$. This proves the required estimate in this case.

Now let $d=d_P$ and $e=d_Q$ be different primes. Fix the two indices. For solutions $(p_0+v t,p'_0+u t)$, prescribing the indices restricts $t$ to at most one class modulo
$$
               m=\frac{de}{(d,v)(e,u)}.
$$
If a slope is zero at its corresponding period, ignore the resulting compatibility condition for this upper bound. The parameter length used for the sieve is now $L_0=\min(P/|v|,Q/|u|)/m\ge T^{2\sigma}$. Both periods exceed the sieving primes, so (G6) applies with the same right side. For this case use the square-root geometric mean in $L_0$. The $v$ sum now has weight $(d,v)$, the $u$ sum has $(e,u)$. They are free sums except for coprimality with $w$. We have
$$
 \sum_{\substack{v\le X\\(v,w)=1}}\frac{(d,v) W(v)}{\sqrt v}
             \ll\frac{\sqrt X}{W(w)}+\sqrt d\, T^{o(1)}.
$$
Use the free estimate and add $d$ times the part with $v=dk$. The latter is zero if $d\mid w$, and otherwise follows by $W(dk)\le 2W(k)$. Divide the pair estimate by $T/(de\log^2 T)$. Its main term is still $O(1/(g W(w)))$. The error is bounded by $T^{o(1)}$ times
$$
                 \sqrt{d/H'}+\sqrt{e/H}+\sqrt{de/(HH')},
$$
which saves a power by (G10). Use (G9) and sum over $de$ index pairs and over dyads. This proves the extension.

### 7. Tests of the quantifiers

**A family beyond a bounded global polynomial list.** Fix the periods as in (G10). Fill all entries independently uniformly in $[1,T]$, then impose every proposed phase using CRT. For each fixed $C$ with probability tending to one **no** nonzero integer polynomial $A(X)$ of degree at most $C$ and coefficient height at most $T^C$ satisfies
$$
               A(-n)\equiv0\bmod p
$$
on nonvanishing harmonic mass in the band. Indeed only $O_C(1)$ primes there can divide all coefficients. At each other prime there are at most $C$ roots, so the expected captured mass is $O_C(T^{-a})$. An individual entry can affect a mass at most $1/d_P+O(1/P)$, by counting integers in its residue class in one dyad. The sum of the squares of these influence bounds, using actual masses per entry, is $O(T^{-\sigma})$. Hoeffding for the independent entry contributions at tolerance $T^{-\sigma/4}$ beats the union over the $T^{O_C(1)}$ polynomials. In particular even a bounded list of centers or rationals of any fixed polynomial height does not suffice to explain the giant phases of all the tables excluded by (G1). This argument is an existence check on the scope of (G1). Its proof uses no random choices.

**Unrestricted choices still escape.** Conversely take independent uniform residues for each prime in this band. For any one fixed proposed scheme the expected harmonic agreement is $O(T^{-a})$ and the sum of squared prime weights is $O(T^{-a})$. Agreement on mass $\gamma$ costs probability at most $\exp(-c_\gamma T^a)$ by Hoeffding. The logarithm of the number of possible schemes in (G10) is $O(T^{1-b}(\log T)^2)$ by direct counting. Since $1-b<a$, the union bound excludes capture even after optimizing the scheme. These assignments are realizable by a single CRT start. One can make them healthy by putting zero phases and sufficiently many zero lifts at every prime through $\sqrt T$. The $i\in(T/2,T]$ with all factors $\le\sqrt T$ then have $s_i\ge i>T/2$, hence singleton labels since equal labels have distance divisible by $2s_i$ for $T>2$. Their number is $(1-\log 2+o(1))T/2$ by subtracting the disjoint multiples of primes above $\sqrt T$ and using Mertens. This example precludes a universal capture claim based solely on CRT. It does not show that a collapsing word could escape the tests.

## Part VI. Audit and limits of the conclusion

### 1. The Phase Tails handoff

The phase-tail argument checks out under its stated hypotheses. Here are the points most sensitive to uniformity. The notation in this subsection is local to the handoff.

* For $k$ consecutive hits with radicals $r_j\in[H^{1-w},H]$, compatibility leaves one class modulo their least common multiple. Only primes at most $k$ can repeat since the step is invertible. Thus the reciprocal of the modulus is at most $C_k/\prod_j r_j$. There are at least $H^\eta$ trials before rounding. Primes $q>k$ outside that modulus forbid $k$ distinct classes. The square majorant of Part V §2 works with $\beta_q=k/q$ and level $H^{\eta/20}$. Taking the sieve exponent small in terms of $k,\eta$ controls the mean log product, and rounding $O(H^{.3\eta})$ is absorbed by $H^\eta/(\log H)^k$. Restoring deleted Euler factors via $\prod_{q\mid r,\ q>k}(1-k/q)^{-1}$ costs $O_k(1+w\log H)$ per reciprocal sum, since the divisor coefficients divided by their indices have finite sum. This gives the claimed $X(w+1/\log H)^k$ upper bound up to constants.
* The full-interval $l$th moment of $Z=\log R_i/\log H$ is bounded since distinct products have size $\le H^l\le X$. The conditional moment on cheap incidences costs a factor $1/D$ where $D$ is their fraction after accounting for maximum block multiplicity. In each block the mean of $Z$ is $1+O(1/\log H)$. If $b$ is the conditional mean of $(1-Z)_+$, each radical $\ge H/K$ occurs at most $K+1$ times per block. Thus $b\ge[1-(K+1)\epsilon]\log K/\log H$. Fix $K$ first large enough to absorb the rounding constant. Then $1/\log H\ll b\ll\epsilon^{1-1/l}D^{-1/l}$ by Hölder for small $\epsilon$, as $Z>1$ occurs on at most an $\epsilon$ fraction. An empty family needs no division.
* Taking $w=8kb$ leaves at least half the cheap incidence mass as starts of good runs after charging at most $k$ runs per bad point and paying for endpoints. For $w\ge1/2$ use $D\le1$ directly. Thus $D\ll b^k$, giving $D\ll\epsilon^{k(l-1)/(k+l)}$ with no residual logarithmic term. At $p>T^{.89}$, $H=\lfloor T/p\rfloor$, $k=l=9$, $\eta=1/20$ are valid on the specified band since $.11\cdot9.05<1$. This gives power 4. On the wider band starting above $T^{.8}$ take $(k,l)=(4,5)$ with $0<\eta<1$, giving $16/9$.
* The radical cutoff $q<H$ excludes a possible prime $H$. Moving to length $H+1$ can include it, which only refines the labels. Full low labels refine the radical count as well. The conditional embedding of §5 of the handoff allows that prime to change one row. It does not cover a whole band.

### 2. The one-choice stress test

For any normalized collapse the unmodified true phases satisfy the prescribed-population test with cost $o(T)$ and discrepancy $o(T)$. Indeed Part I §1 bounds the giant incidence on singletons by $o(T)$. On repeated rows a prime above $\sqrt T$ is unique if present and $s_i=p b_i$. Its exponent is $1-\log_T b_i$ up to the row deficit. Rows of $B$ without such a prime have a fixed deficit. Delete deficits larger than a small fixed tolerance, apply Mertens in the two short exponent intervals at the boundaries, then let the tolerance decrease. This proves $\sum_i|N_i-1_B(i)|=o(T)$ for the actual band count $N_i$. Taking one representative per full name works for every grid because it preserves prime divisibility and the low projection. Hence $\sum_p M_{p,-n}=o(T)$ by charging singleton incidences separately. Discarding expensive phases costs at most $\sum_p M_{p,-n}/\epsilon=o(T)$ for fixed $\epsilon$. Even if every menu contains just the true phase, the score would tend to zero in this hypothetical situation.

This explains the limitation of [XXXII](https://github.com/RexHannes/Erdos-461-Proof-/blob/c61f434ebf625025d8e2397735c9c2b86caa7d32/docs/REVERSE_GRID_RIGIDITY_RS_XXXII.md). A lower bound on the sum of an original cost and a mixed cost can be paid entirely by the mixed word. We do not transport that bound back without an additional argument. The results here do not establish the unrestricted score, an improvement to the uniform numerical lower bound over all starts, or the full large-deviation target.

### 3. The remaining question

In each dyad optimize a lookup by taking the maximum over the primes $d$ of (G10) of
$$
      \sum_{h\bmod d}\ \max_{1\le V\le T}
             \sum_{\substack{p\ {\rm in\ dyad\ and\ band}\\p\equiv h\bmod d\\p\mid n+V}}
                          \frac1p .
$$
Sum these maxima over dyads. Part V proves this tends to zero on any collapse, however slow. The open step is to force positive mass from the cost of genuine labels. The random control of Part V §7 shows that ordinary phase compatibility alone cannot do it.

