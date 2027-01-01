# Erdős #461 · Rising Sea XXXII
## A reverse inequality on the original quotient grids

Research draft, 1 January 2027. This is a partial result. No uniform linear bound or collapsing example is claimed. The arguments below use elementary prime estimates, an upper sieve proved here, interval counting and probability. They require neither a distributional hypothesis on prime factors nor any of the earlier exchange results.

### 1. Main conclusion

For $1\le i\le T$ and $n\ge0$ let $s_i=[n+i]_{<T}$ retain all powers of primes strictly below $T$. Write
$$
 f(n,T)=\#\{s_i\},\quad \Delta(n,T)=T^{-1}\sum_i(1-\log_T s_i)_+,
 \quad x_p=\log_T p,\quad L=\log T .
$$
Call a sequence normalized when $\Delta=o(1)$. The label density can be large on a normalized sequence. A phase at a prime is the residue of the position hit by that prime. Define the distance between two words on the low primes by
$$
 m_\omega(A,A')=\sum_{\substack{q\le T^\omega\\
       \text{different phases mod }q}}\frac{x_q}{q}.
$$
Prime letters denote primes unless specified otherwise. An arbitrary word through $\sqrt T$ specifies the starting residue at each such prime up to its first power above $T$. The CRT realizes it by some $n'$. The caps preserve all distinct-label comparisons, since any cap hit at one prime is unique.

Use either of the following families at a normalized reference $n$.

* **Giant primes.** $d=p$, $T^a<p\le T^b$, with $1/2<a<b<1$. Take $\gamma=1-b,\ \beta=1-a$.
* **The original Frozen Grids.** $d=pq$, $T^{.48}<p\le T^{.49}$ and $T^{.31}<q\le T^{.32}$. Take $\gamma=.19,\ \beta=.21$.

Put $h_d=\log_T(T/d)\in[\gamma,\beta]$, $J_d=\{i:d\mid n+i\}$ and $H_d=|J_d|=T/d+O(1)$. The grid phases stay at their original values. For a second, completely arbitrary low word $A'$ use
$$
 b'_{di}=[n'+i]_{<H_d},\qquad
 F_d(A')=\#\{b'_{di}:i\in J_d\},\qquad
 U_d(A')=\{i\in J_d:\operatorname{rad} b'_{di}>T/d\}.
$$
For each family the primes of $d$ exceed every grid cutoff. Consequently all the $F_d$ are simultaneously actual consecutive-quotient counts. Realize the trial data below the largest cutoff and the original phases at the direction primes. Data beyond these constraints are immaterial. Each member of $U_d$ is a local singleton, since equal local labels imply a distance divisible by $d b'_{di}$.

**Theorem 1.** Fix $0<\omega\le\gamma/8$ and $\lambda_0,m_0>0$. There are $c,\zeta>0$ and $T_0$ depending only on these parameters and the fixed family, with the following property. Suppose $T\ge T_0,\ \Delta(n,T)\le\zeta$ and $m_\omega(n,A')\ge m_0$. For every subfamily $\mathcal D$ with $\sum_{d\in\mathcal D}1/d\ge\lambda_0$,
$$
 \boxed{\quad \sum_{d\in\mathcal D} F_d(A')
 \ \ge\ \sum_{d\in\mathcal D}|U_d(A')|
 \ \ge\ \left|\bigcup_{d\in\mathcal D}U_d(A')\right|\ \ge cT .\quad}       \tag{1}
$$
The cutoff $T/d$ is absolute. The second word needs no normalization, label bound or control of its other coordinates. The subfamily can depend on both tables. The rows in the last bound are different physical positions.

For giant primes one can use the larger overshoot set $p b'_i>T$ with $b'_i=[n'+i]_{\le\sqrt T}$. For the double grid (1) is a reverse bound on the very same short cells of XXXI. It changes the background while holding the genuine grid phases fixed. In particular, **for every** nonzero integer $v$ of height $|v|\le T^C$, the word $n+v$ on the low primes incurs a linear cost there, uniformly for fixed $C$. Interpret negative lifts by CRT. The price mass of the primes dividing $v$ is $o(1)$, by splitting at $\log^2 T$ and using $\log |v|\le C L$ above it.

The essential limitation is $m_\omega\ge m_0$. At $A'=n$ there is no such conclusion.

### 2. The two-word sieve estimate

We give the anti-concentration step first. All implied constants here may depend on a fixed $0<\gamma\le\beta<1/2$. Let the reference and trial words be arbitrary. For each counted position take squarefree products $R,R'$ of primes dividing respectively $n+i,n'+i$, including **every** prime hit up to $T^{\gamma/2}$ in the corresponding word. Above that cutoff arbitrary subsets through $\sqrt T$ are allowed, even different choices at different positions. Fix $u\in[\gamma,\beta]$, a small $w>0$, and a squarefree $D$ supported through $T^{\gamma/2}$ with $\log_T D\le u/2$. Count rows satisfying
$$
 D\mid R',\quad |\log_T R-u|,\ |\log_T R'-u|\le w,\qquad
 \exists q\mid R',\quad x_q\ge\sigma,\quad q\nmid R,\quad q\nmid D ,
 \tag{2}
$$
for a prime $q$ and fixed $\sigma>0$. Provided $w$ is sufficiently small, the count is
$$
                  \ll_{\gamma,\beta,\sigma} \frac{T}{D}(w+1/L)^2.    \tag{3}
$$
The constant is independent of $D,u,w$ and the words. Two powers of the width will matter.

**Proof.** Set $R=c e,\ R'=c g$ with $c=(R,R')$. The products $c,e,g$ are pairwise coprime. For each specified compatible triple the required hit congruences give one progression of modulus $M=ceg\le T^{2\beta+2w}\le T^{1-\nu}$ for some fixed $\nu>0$. Below $T^{\gamma/2}$ a prime with equal phases may occur only in $c$. A prime with different phases may occur in $e$ or $g$. A prime of $D$ must occur on its forced side, in $c$ or $g$ respectively. On every remaining small prime $r\nmid M$ the progression must avoid $v_r=1$ or $2$ classes, according as the phases agree or disagree.

For clarity, the required upper sieve bound for this progression is
$$
           \ll \frac{T}{M}\prod_{\substack{3\le r\le Z\\r\nmid M}}(1-v_r/r),  \tag{4}
$$
where $Z=T^\chi$ with a sufficiently small positive fixed $\chi<\gamma/2$. Omit 2 from the sieve. To verify (4), take $D_0=T^{\nu/20}$ and use squarefree integers $j\le D_0$ supported on the sieving primes. Put $g_0(r)=v_r/r$, $h(r)=g_0(r)/(1-g_0(r))$ and extend multiplicatively on squarefree numbers. Let $G=\sum_{j\le D_0}h(j)$ on this support. Under the full product weights proportional to $h(j)$, expected $\log j$ is at most $2\log Z+O(1)$. Choose $\chi$ so this is at most $\frac12\log D_0$. Thus $G\ge\frac12\prod(1+h(r))$.

Majorize survival by the square of a divisor sum with coefficients $\lambda_j$, $\lambda_1=1$, using the event of hitting a forbidden class at every prime of $j$. With $\mu_{\rm M}$ the Möbius function define
$$
 y_k=\mu_{\rm M}(k)h(k)/G,\qquad
 \lambda_j g_0(j)=\sum_{k:\,j\mid k}\mu_{\rm M}(k/j)y_k .
$$
Inversion gives $\lambda_1=1$ and $\sum_{j:k\mid j}\lambda_j g_0(j)=y_k$. The main quadratic form is $\sum_k y_k^2/h(k)=1/G$, by expanding $1/g_0((j,l))$ as a divisor sum of $1/h$. Also $|\lambda_j|\le1/g_0(j)\le j$. The number of simultaneous forbidden classes modulo $[j,l]$ is at most $jl$. All rounding thus costs $O(D_0^6)$, absorbed by (4) since $T/M\ge T^\nu$ and the product is $\gg_\chi L^{-2}$ by Mertens. This proves (4).

For a given triple in (2), mark $q$ on side $g$ outside $D$ and a prime $r$ of $R$ outside $D$, with weight $x_r$. Their total mark weight is at least $u/2-w\ge\gamma/4$. Remove the two marks temporarily. For fixed remaining factors and a specified side of $r$, its log price lies in an interval of length $2w$ by the **first** product constraint. After restoring it, the price of $q$ lies in an interval of length $2w$ by the **second** constraint. The sum of $x_r/r$ is $O(w+1/L)$, and that of $1/q$ is $O_\sigma(w+1/L)$. This triangular order is valid even for a shared $r$.

To see that no hidden logarithm is lost, allocate the sieve product locally. At a prime $3\le l\le Z$ outside $D$ the absent choice has weight $1-v_l/l$, and all allowed present choices have combined weight $v_l/l$. Thus their sum is 1. At a removed mark, inserting a temporary absent factor costs a correction at most 3. A forced prime of $D$ has weight exactly $1/l$. Above $Z$ the extra product is bounded by $\prod_{Z<l\le\sqrt T}(1+3/l)=O_\chi(1)$ and the prime 2 costs an absolute factor. Discarding any remaining incompatibilities only enlarges the upper bound. This proves (3) with the full $1/D$.

### 3. Proving (1) by a second conditioning inside the grid

If uniform constants did not exist we could take a sequence with $\Delta\to0$, a union in (1) of size $o(T)$ and both input masses bounded below. Fix a large integer $k$, send $T$ to infinity, then increase $k$.

Write $z_i=\log_T\operatorname{rad}s_i$. The interval count and $\sum_{p\le X}(\log p)/p=\log X+O(1)$ give $\mathbb E z=1+O(1/L)$. Powers beyond the first have average extra log price $O(1/L)$ after removing at most one row per prime, where its first power above $T$ hits. Thus
$$
                         \mathbb E|z-1|\ll\Delta+1/L.             \tag{5}
$$
Any $o(T)$ exceptional population has $o(T)$ total grid incidences. For giants use $N(i)=\#\{d:i\in J_d\}\le z_i/a$. For pairs use $N\le N_P N_Q$ with bounded second and third moments of the two band counts respectively by CRT counts of tuples with product below $T$. Hölder gives the claim. These conclusions hold for subfamilies. On $|z_i-1|\le1/k$ there is at most one incident grid in either family for large $k$. Two distinct pairs require one extra prime of price at least $.31$. On such a grid the reference radical through $\sqrt T$, **omitting the factors of $d$**, has price within $1/k$ of $h_d$, as every remaining prime has price below $1/2$. For pairs the omitted primes have price above $\gamma/2$, which (2) allows. Use $R'=\operatorname{rad} b'_{di}$.

Choose $\sigma>0$ so small that the differing primes $\mathcal R$ of prices between $\sigma$ and $\omega$ have reciprocal sum at least $m_0/2$ and at most a fixed constant. This follows by Mertens. On their trial hits these primes cannot divide $n+i$.

Divide $[\gamma,\beta]$ into at most $k+1$ bins of width at most $1/k$ with lower endpoints $u$. In each bin take all $D$ that are products of $k-1$ distinct primes in
$$
             u/(2k)-u/(4k^2)<x_l\le u/(2k).
$$
These do not include any prime of $\mathcal R$ for large $k$. Their harmonic mass $\Lambda_u$ tends to
$$
             \Lambda_k=\frac{\log^{\,k-1}(1/(1-1/(2k)))}{(k-1)!}>0,
$$
the same in every bin. Although very small, this factor will cancel. On $J_d$ let $Z_d(i)$ count these $D$ dividing $n'+i$. For every pair $(d,D)$ the trial hits form a progression of $T/(dD)+O(1)$ rows. The aggregate mass of these triples $(d,D,i)$ is
$$
                      (\Lambda_k+o_k(1))T\sum_{d\in\mathcal D}1/d.     \tag{6}
$$
The relative rounding is uniformly negligible since $T/(dD)\ge T^{u/2}$. On **each** progression a fixed fraction $\beta_0>0$ of the rows hit at least one trial prime of $\mathcal R$. The first moment is at least $m_0/2-o(1)$ and the second bounded, using coprimality and $2\omega<u/2$. Cauchy gives $\beta_0$ independent of $k$. No trial phase at a prime of $d$ is needed.

We claim that for a sufficiently large constant $C$ independent of $k$, a fraction at least $\beta_0/2$ of (6) satisfies the following conditions together with the mark.
$$
 |z_i-1|\le1/k,\qquad
 h_d-C/k\le\log_T R'\le h_d,\qquad
 i\notin\bigcup_{d\in\mathcal D}U_d(A').                         \tag{7}
$$

Call the union in (7), together with the failures of the first inequality, bad. Its total original grid incidence is $o_k(T)$ by (5). On $J_d$ the moment of $Z_d$ of order $2k/(k-1)$ is bounded in terms of $k$ alone. Expand the first $2k$ factorial moments of the number of marker primes. Their products are at most $T^u\le T/d$, so one may use twice the reciprocal counts with a harmless fixed adjustment for rounding. The trial radical price $V$ through $T^{u/2}$ has bounded second moment there by weighted pairs. Therefore Hölder on grid incidences gives
$$
                   \sum_{d}\sum_{i\in J_d,\ \mathrm{bad}} Z_d(i)(1+V_i)
                                    =o_k(T).                       \tag{8}
$$
All moments may use the bin appropriate to $d$. This avoids assuming any uniform second moment of the giant hit count.

On each $(d,D)$ progression look at the price through $T^{u/2}$ of the radical of $(n'+i)/D$, excluding primes already in $D$. Its mean is $u/2+o_k(1)$ uniformly. Each tested prime has one class along the progression since it advances by $d$ after division. Summing the rounding errors costs $O(1/L)$ since the progression has length at least $T^{u/2}+O(1)$. Removing primes of $D$ costs at most $\sum_{l\mid D}x_l/l+o_k(1)=o_k(1)$ by the same count. Call this price $V_D^*$. We have $V_D^*\le V$. On good triples
$$
                  h_d\ge\log_T R'\ge\log_T D+V_D^*
$$
because all these primes are below $H_d$. As $\log_T D\ge u/2-O(1/k)$, the mean of $h_d-\log_T R'$ on good triples, relative to (6), is $O(1/k)+o_k(1)$ by (8), with absolute leading constant. Markov's inequality proves (7) on the asserted marked fraction.

Finally discard the large grid divisor **after** this conditioning. On (7) a position identifies at most one $d$. For a fixed bin and $D$ every retained position satisfies (2) with $w=(C+2)/k$, using the actual reference residual and the actual trial radical. Thus (3) bounds the total in (7) with marks by
$$
       \ll (k+1)T(\Lambda_k+o_k(1))\big((C+2)/k+1/L\big)^2.
$$
Divide by $T\Lambda_k$ and take the limits in the stated order. This tends to zero, contradicting the lower bound $\beta_0\lambda_0/2$. This completes the proof.

The $k$ bins would have consumed the entire gain from just one logarithmic window. Both windows, the forced $1/D$, and the order of the limits are essential.

### 4. Agreement on any positive mass forces low-prime agreement

This section turns the reverse bound into a rigidity theorem with no designated bands. A partial trial word $A'$ specifies at least the primes through $\sqrt T$ and any further primes strictly below $T$ of one's choice. Let $\tau(A')$ be the fraction of positions where the product of its hitting **distinct** primes exceeds $T$. Write
$$
 \lambda(n,A')=\sum_{\substack{p<T\ \mathrm{specified}\\
                       \mathrm{same\ phase}}} x_p/p .
$$

**Theorem 2.** For each $\lambda_0,m_0>0$ there are constants $c,\zeta>0$ such that, uniformly for sufficiently large $T$,
$$
 \boxed{\quad\Delta(n,T)\le\zeta,\quad\lambda(n,A')\ge\lambda_0,
       \quad m_{1/2}(n,A')\ge m_0
       \quad\Longrightarrow\quad\tau(A')\ge c.\quad}               \tag{9}
$$
This forces at least $cT$ distinct original labels under **every** completion. There is no assumption on the distribution of the trial low labels. In particular even if the trial table is very far from normalized, a small overshoot population and a fixed positive mass of agreement anywhere force agreement in weighted measure through the square root.

**Proof, first step.** Suppose $\Delta,\tau(A')\to0$ with agreement mass at least $\lambda_0$. We record the needed uniform integrability of prime tuple counts for the reference. For each fixed $j$ form the row score
$$
 C_j(i)=\sum_{\substack{p_1,\ldots,p_j<T\text{ ordered distinct}\\
          p_1\cdots p_j\le T,\ p_1\cdots p_j\mid n+i}}
                x_{p_1}\cdots x_{p_j},\qquad C_0=1.
$$
The mean tends to $1/j!$. In fact the corresponding measure of price tuples tends to Lebesgue measure on $\sum x_i\le1$, $x_i\ge0$. For the reciprocal main term use $\sum_{p\le T^t}x_p/p=t+O(1/L)$ and the negligible mass of diagonals. Rounding costs $O_j(1/L)$ by summing the last prime using $\sum_{p\le y}x_p\ll y/L$, then the other $j-1$ prime reciprocal weights.

For every set of $o(T)$ rows the sum of $C_j$ there divided by $T$ is $o(1)$. To prove this, choose $\eta_T\downarrow0$ sufficiently slowly that $|z-1|\le\eta_T$ off $o(T)$ rows and $\eta_T L\to\infty$. With probability tending to one a row also has at least $j+1$ distinct prime hits in $2\eta_T<x_p\le1/4$. Indeed the mean tends to infinity and the variance is at most the mean plus $o(1)$ by pair counting. On these good rows every tuple through length $j$ fits under $T$, since it omits a hit of price $>2\eta_T$. Remove also the prescribed $o(T)$ rows. Induct on $l\le j$. If the retained measure at order $l-1$ still converges to the simplex law, the total retained mass at order $l$ is obtained by integrating $z-\sum_{a<l}x_{p_a}$ over the preceding tuples. Replacing $z$ by 1 costs $o(1)$. The integral tends to $1/l!$. Domination by the full measure and equality of limiting masses prove the induction. This proof is insensitive to how the exceptional set is selected.

Discard prices very close to 0, to 1 and to reciprocals of integers, losing less than $\lambda_0/2$ in total price mass. This can be done by first discarding a short initial interval and then only finitely many neighborhoods. A finite partition of the remainder gives a fixed interval $[v,w]$ and a fixed $j\ge1$ with
$$
       1/(j+1)<v\le w<1/j
$$
on which the agreed primes have positive mass along a subsequence. Take all products $d$ of $j$ distinct such primes. They have positive total reciprocal mass by expansion and negligible diagonal terms. Here $\gamma=1-jw>0,\ \beta=1-jv<1/2$ and every prime factor of $d$ has price $>\beta$. Off $|z-1|>1/k$ at most one such product can occur for sufficiently large $k$, since $(j+1)v>1$. Grid incidences on $o(T)$ exceptional rows are negligible by the $C_j$ result, as all tuple weights are at least $v^j$. If any prime of $d$ is below the square root, omitting it in the reference product is allowed in §2 because $v>\beta$.

These are exactly the grid properties used in §3. Its proof applies verbatim with these $d$ and $H_d$. In particular $\bigcup U_d$ is contained in the trial radical overshoots since the factors of $d$ agree and exceed every $H_d$. We conclude
$$
                          m_{\gamma/8}(n,A')\to0 .              \tag{10}
$$

**Second step.** We prove propagation without assuming the trial word normalized. Put $\omega=\gamma/8$. If (9) fails, after (10) there is a fixed $\omega<b_1<1/2$ such that the differing primes $q$ with $\omega<x_q\le b_1$ have reciprocal mass bounded below along a subsequence. This follows by taking $b_1$ sufficiently close to $1/2$ and using Mertens. Denote the set of these primes by $\mathcal Q$.

Choose a fixed integer $l$ and a tiny fixed price interval $I=[v_0,w_0]\subset(0,\omega)$ such that
$$
             1/2<lv_0,\qquad (l+1)w_0+b_1<1 .
$$
For example take $l$ large and $lv_0$ just above $1/2$. Use as $d$ every product of $l$ distinct common-phase primes from $I$. Their total reciprocal weight is bounded below by (10). Now $h=\log_T(T/d)<1/2$ and $s=h-x_q$ is bounded below by a positive constant. Both ranges are compactly inside $(0,1/2)$.

Take incidences with $d\mid n+i$ and $q\mid n'+i$. The second condition is a **trial** hit. We check first that any $o(T)$ exceptional rows have $o(T)$ such incidences. The trial $q$ count has bounded second moment because $2b_1<1$. On each trial $q$ progression the number of eligible $d$ has bounded $(l+1)/l$ moment by expanding the marker count through order $l+1$, since $(l+1)w_0<1-b_1$. First use Cauchy on the trial $q$ count, then Hölder on its incidences. This proves the assertion, including for assignments of the remaining low primes made after all grids are seen.

Bin $h$ and $x_q$ separately into intervals of width at most $1/k$. For each bin pair use a common lower bound $u$ for $s$ with $0\le s-u\le2/k$. Use the products $D$ of §3 at this $u$, this time keeping only **common-phase** primes. Their harmonic mass still tends to $\Lambda_k$ by (10) for every fixed sufficiently large $k$. Their primes lie below $I$. On each $(d,q)$ progression sum over the eligible $D$ dividing $n'+i$. The total mass is
$$
       T(\Lambda_k+o_k(1))\sum_{d,q}1/(dq)
$$
by CRT. Removing trial overshoots and $|z-1|>1/k$ loses $o_k(T)$ incidences even weighted by $Z(1+V)$, with $Z,V$ as in (8) on this progression but omitting all prime divisors of $dq$ in $V$. Indeed its length is $T^s+O(1)$ and we just proved the unweighted exception estimate. The moment argument of (8) applies since $u\le s$.

For the remaining rows let $R$ be the old radical divided by $d$ and $R'$ the trial radical through $\sqrt T$ divided by $d$. Their prices are at most $h+1/k$ and $h$ respectively. In the old word all primes outside $d$ are below the square root for large $k$. Both residuals contain $D$, and $q$ divides only $R'$. On a $(d,q,D)$ progression use the price through $T^{u/2}$ after division of $n'+i$ by $dqD$, excluding also the primes of $dqD$. It has mean $u/2+o_k(1)$, since the quotients are consecutive and the removed primes have negligible reciprocal weight. It is bounded by $V$ and adds to $x_q+\log_T D$ in a lower bound for $\log_T R'$. Therefore, exactly as in (7)–(8), at least half the total mass for large $T$ satisfies
$$
           |\log_T R-h|\le1/k,\qquad h-C/k\le\log_T R'\le h         \tag{11}
$$
for a fixed $C$ independent of $k$. This extra conditioning matters. A one-sided upper bound on the trial radical alone does not imply (11).

Here is the three-mark version of §2. Temporarily forget $d$ and the particular trial $q$, but retain the two bins and $D$. The sieve (4) still applies. Both $R,R'$ include all prime hits of their words through $T^{v_0/2}$ and both contain $D$. Their product is at most $T^{1-\nu}$ for fixed $\nu>0$ and large $k$. A good row has boundedly many choices of $d,q$ because the old and trial radical prices are bounded and $v_0,\omega$ are fixed. Enlarge both log-product windows to the common $h$ bin with the errors in (11), of width $O(1/k)$ each. For each compatible pattern mark

1. the trial-only prime $q$ in its bin,
2. a prime $t\mid R'$ outside $Dq$, with weight $x_t$,
3. an old-only prime $r\mid R$, with weight $x_r$.

The weight sum at step 2 is at least $s-u/2-C/k$, bounded below. At step 3 it is at least $x_q-(C+1)/k$ by comparing the two prices and removing all shared primes. These old-only primes are automatically outside $D$ and distinct from $t$. Removing all three marks, restore first $q$ using its bin, then $t$ using the trial window, then $r$ using the old window. If $t$ is shared it has already been restored when testing the old window. This yields a bound
$$
                   \ll (T/D)(1/k+1/L)^3
$$
by (4) and the local summation in §2. The sieve cutoff is fixed sufficiently far below $v_0$ and all primes of $D$ are below it for large $k$. No prime of the discarded $d$ is below the cutoff. The bound absorbs the bounded multiplicities of $d,q$. Summing over $D$ and $O(k^2)$ bin pairs now contradicts (11) after division by $T\Lambda_k$ and the two successive limits. This proves (9).

### 5. A simultaneous descent without normalization

Write $\tau_{\rm low}(A)$ for the overshoot fraction using just the radical through $\sqrt T$. The next theorem uses no initial normalization, no high primes and no assumption on distinct-label density. It applies in particular to arbitrary collapsing starts, however slow the rate.

**Theorem 3.** Fix $\eta,\lambda>0$. There is $e_0(\eta,\lambda)>0$ with the following property. For any sequence of words satisfying
$$
 \tau_{\rm low}(A)+\tau_{\rm low}(A')\to0,\quad
 m_{1/4}(A,A')\ge\eta,\qquad
 \sum_{q\le\sqrt T:\,\mathrm{same\ phase}} x_q/q\ge\lambda,      \tag{12}
$$
one has
$$
                       \sum_{q\le T^{e_0}:\,\mathrm{same\ phase}}x_q/q=o(1).
                                                                   \tag{13}
$$
In particular, if the two low tables agree on positive mass at arbitrarily low fixed price cutoffs along a sequence of convergent agreement distributions, they must agree up to $T^{1/4}$ in weighted measure. The fixed anchor $\lambda$ keeps (9) uniform when the descent scale is chosen. No lower bound is required for the agreement mass near zero beyond positivity in the limiting distribution.

**Proof.** It suffices to treat small $\eta$. Choose $e=e_0>0$ sufficiently small in terms of $\eta,\lambda$ as specified below. Suppose the upper limit on the left of (13) is positive. For each such $e$, choose an interval $[v,w]\subset(0,e]$ of fixed positive agreement mass along a subsequence, with $w/v\le1+e$. This follows by dropping an initial segment of arbitrarily small price mass and using a finite partition. Put $l=\lfloor1/(2w)\rfloor-1$. Form all products $D$ of $l$ distinct agreed primes of this interval. Their total reciprocal weight is bounded below for fixed $e,v,w$ and
$$
                  1/2-O(e)\le\log_T D\le 1/2-w .
$$
On each common grid $J_D$ both quotient sequences are genuine intervals of the same length $H=T/D+O(1)$, with starting integers $\lfloor n/D\rfloor,\lfloor n'/D\rfloor$. We use this common grid in both directions.

The number $Z$ of these $D$ on a row has bounded $(2l+1)/l$ moment since $(2l+1)w<1$. The two prices $V,V'$ of the respective low radicals have bounded second moments. As in (8), with $E$ the union of the two low overshoot sets,
$$
                    \mathbb E 1_E Z(1+V+V')=o_e(1),
$$
where constants may depend on the fixed interval and agreement mass. Select one grid where the average of $1_E(1+V+V')$ is $o_e(1)$, by weighting grids by length.

On this grid each quotient radical through $\sqrt T$, excluding the primes of $D$, has mean price $1/2+o_e(1)$ in base $T$, by interval counting since $H\ge T^{1/2+w}+O(1)$. In fact the same mean holds with the primes of $D$ included. For the upper bound off $E$ use **only the version excluding them**, whose price is at most $1-\log_T D$. Thus the first quotient has deficit in its own base $O(e)+o_e(1)$, since $H>\sqrt T$. For the second quotient use a partial word on primes through $\sqrt T$ **excluding** $D$ and restore the primes of $D$ at their genuine quotient phases. A restored prime hits at most $1/q+1/H$ of these rows, with sum $o_e(1)$. Outside those hits and $E$, the trial quotient radical is at most $T/D$ and is an integer. If $H=\lfloor T/D\rfloor$ it is at most $H$, as it also is if the ceiling occurs. Thus its overshoot fraction is $o_e(1)$. All primes through $\sqrt H$ are included.

Since $n\equiv n'\pmod D$, at every prime outside $D$ agreement is identical before and after passage to the quotients. All old primes through $\sqrt T$ lie below $H$. Removing the prime divisors of $D$ costs $o_e(1)$ in price mass. Changing the log base multiplies prices by $L/\log H>1$. Hence the agreement mass in the partial quotient is at least $\lambda/2$ and its mismatch mass through $\sqrt H$ is at least $\eta/2$ since $\sqrt H\ge T^{1/4}$. Choose $e$ so small that the absolute $O(e)$ term of the reference deficit is below half the tolerance in (9) for these fixed inputs. Then take $T$ sufficiently large, allowing all dependence on the possibly tiny marker mass. Theorem 2 contradicts the trial overshoot bound. This proves (13).

### 5A. Extending the simultaneous descent all the way to the square root

The precise strengthening is
$$
       \tau_{\rm low}(A)+\tau_{\rm low}(A')+m_{1/4}(A,A')=o(1)
                   \quad\Longrightarrow\quad m_{1/2}(A,A')=o(1).
                                                               \tag{13a}
$$
Consequently (12)–(13) hold with $m_{1/2}$ in place of $m_{1/4}$ in the hypothesis. Indeed for any fixed lower bound on $m_{1/2}$, (13a) by contradiction gives a fixed positive lower bound on $m_{1/4}$ once both overshoot fractions are sufficiently small. This is useful precisely when **neither word is known to be normalized**.

Assume (13a) fails. Along a subsequence there are differing primes $q$ with $1/4<x_q\le b<1/2$ of total reciprocal mass bounded below. Choose a fixed $\rho>0$ so small that $b+6\rho<1/2$ and $6\rho<1/4$. Use as bridges the common-phase primes $t$ with $5\rho<x_t\le6\rho$. Their harmonic mass stays bounded below. Choose a fixed large integer $l$ and a narrow interval $I=[v,w]\subset(0,\rho)$ with
$$
          1/2-2\rho<lv<lw<1/2-\rho,\qquad(2l+1)w<1.
$$
Let $d$ run over products of $l$ distinct common-phase primes from $I$. The total reciprocal weight is bounded below. Write $y=\log_T d$.

Fix a large integer $k$. Divide the possible $y$ into $O(k)$ bins of width at most $1/k$. In a bin with upper endpoint $y_+$ put $u=1/2-y_+$, bounded below by $\rho$. Choose products $D$ of $k-1$ distinct common-phase primes of prices
$$
                       u/k-u/(2k^2)<x_r\le u/k .
$$
For fixed large $k$ these lie below $I$, and the total reciprocal weight in each bin tends to the same $\Lambda_k$ as in §3. This uses the hypothesis on $m_{1/4}$. The product $dD$ has price in $[1/2-C_0/k,1/2)$ with an absolute $C_0$.

Condition the rows on each $dD\mid n+i$, equivalently $dD\mid n'+i$. The resulting triples $(d,D,i)$ have total mass
$$
                      T(\Lambda_k+o_k(1))\sum_d 1/d.
$$
All grids have length at least $\sqrt T+O(1)$. Let $Z$ count the pairs $(d,D)$ incident to a row.

**The mixed moment.** For fixed $k$, $Z$ has a bounded moment of order strictly above two. Within one bin let $X$ count $d$ hits and $Y$ count $D$ hits. Expansion into falling factorials gives
$$
        \mathbb E X^{2+1/l}\ll_k1,\qquad
        \mathbb E X^2Y^{\,2k/(k-1)}\ll_k1.
$$
For the first bound use $(2l+1)w<1$. For the second, expand $X^2$ as pairs of actual products **in the bin**, so the lcm has price at most $2y_+$. Bound $Y^{2k/(k-1)}$ by a constant times the $2k$th power of its prime count. Any ensuing product of distinct primes has additional price at most $2u$, and $2y_++2u=1$. Each CRT incidence has frequency at most twice the reciprocal product. The sum of these reciprocal main terms is bounded, since each possible pattern of repeated primes uses finitely many factors in bands of bounded harmonic mass for fixed $k$. For sufficiently small $s>0$ choose $t_0=(2+s)(k-1)/(2k)<1$ with $s/(1-t_0)\le1/l$. Hölder with powers $t_0,1-t_0$ on these mixed and pure bounds now controls $\mathbb E(XY)^{2+s}$, since the needed pure exponent is $2+s/(1-t_0)$. Sum across the fixed bins.

Let $E$ be the union of both overshoot sets. Write $V,V'$ for the two low radical prices. Let $P$ count trial hits of the differing $q$ and $B$ count bridge hits. Each of $V,V',PB$ has bounded second moment, the last by $2(b+6\rho)<1$. Hence
$$
              \mathbb E1_E Z(1+V+V'+PB)=o_k(1).
$$
The mean of $PB$ on **every** conditioned grid stays bounded below independently of $k$, by $b+6\rho<1/2$ and CRT. Off $E$ the product $PB$ is bounded by a constant depending on $\rho$, because each contributing prime has positive price bounded away from zero. Thus a fixed fraction of the triples outside $E$ has both a differing trial hit $q$ and a bridge.

On each grid the mean price of the primes through $\sqrt T$ outside $dD$ in each word is $1/2+o_k(1)$, by counting along a progression coprime to each of those primes. Restoring $dD$ adds at least $1/2-C_0/k$. On deleting $E$ the two mean losses are $o_k(1)$ relative to the triple mass. Outside $E$ each price is at most one. By Markov, a fixed positive fraction retains both hits and $V,V'\in[1-C_1/k,1]$, with fixed $C_1$.

Now remove **only $d$** from each radical, retaining $D$. Let these residual products be $R,R'$. Their prices lie in the same interval of width $(C_1+1)/k$ around $1-y_+$, whose upper end is at most $1/2+2\rho$. Their lcm has price at most
$$
                     2(1/2+2\rho)-5\rho=1-\rho,
$$
because the bridge remains common. The residuals both contain $D$, and $q$ occurs only on the trial side. Outside $E$, the number of choices of discarded $d$ per row is bounded independently of $k$ because its prime factors have prices at least $v$.

Use the proof of (3) with these windows. That proof needed the price restriction below $1/2$ only to get a fixed power saving for the lcm, now supplied by the bridge. Restrict (4) to triples with that lcm bound before enlarging the harmonic sums. All hits through $T^{v/2}$ are retained, the primes of $D$ are below the sieve cutoff for large $k$, and the old weight available outside $D$ is bounded below because $y+\log_T D\le1/2$. Mark the differing trial prime and a weighted old prime outside $D$. Thus one bin and one $D$ cost $O((T/D)(1/k+1/L)^2)$ uniformly in $k$. Summing over $O(k)$ bins and all $D$ costs $O(T\Lambda_k/k)$ after the length limit. The retained positive fraction requires $\gg T\Lambda_k$. Taking $k$ large gives the contradiction.

This explains why both factors in the conditioning matter. Discarding the whole marker product would lose the possibly very small factor $\Lambda_k$. Retaining it all would put the lcm beyond the interval where the sieve has a power margin. The common bridge allows an intermediate choice.


**Consequence for an adaptive mixture.** Suppose $\tau_{\rm low}(n)\to0$. Fix $J<\infty$ and arbitrary distinct integer shifts $0\le v_j=o(T)$, even chosen after seeing $n$. At each prime through $T^{1/2}$ a trial may copy any one of the phases of $n+v_j$. All choices above that are arbitrary. If $\tau_{\rm low}(A')\to0$, then
$$
                    \min_{j\le J}m_{1/2}(A',n+v_j)\to0.              \tag{14}
$$
In fact it suffices that the menu supply a fixed positive fraction of the available price mass below arbitrarily small fixed cutoffs, in the subsequential sense used next. For the stated version suppose all the distances stay bounded below on a subsequence. Extract limits of the agreement masses for every $j$ through the square root and at a sequence of positive cutoffs tending to zero. For every such cutoff $e<1/2$ one index has limiting agreement mass at least $e/J$. One index recurs infinitely often. Its total low agreement has a fixed positive lower bound from the first of those cutoffs. The corresponding shifted reference still has vanishing low overshoot fraction since at most $v_j$ rows were replaced. Apply (13) and (13a) to that index, a contradiction.

Thus if a splice stays a fixed distance from all inputs, either the initial low overshoot fraction or the resulting fraction is bounded below by a fixed positive constant. This is a bound on genuine different outputs even when all untested primes are set adversarially. It holds without assuming a rate of collapse or even using high-prime assignments.

In particular take two shifts $0,1$. For every division of the primes through $T^{1/2}$ into two parts of weighted masses at least $\eta$, use $n$ on the first part and $n+1$ on the second. For all sufficiently large $T$,
$$
                 f(n,T)+ f(n_{\rm mix},T)\ge c_\eta T.              \tag{15}
$$
Indeed otherwise a sequence would contradict (14). This argument bounds the **sum**. It does not transfer the second count to the first.

### 6. Two separated reference tables and fractional pricing

Theorem 1 permits a fractional use of the prescribed giant directions. Suppose a nonnegative weight $w_p\le1$ is placed on the true phase of each giant prime in the band with $\sum w_p/p\ge\lambda_0$. Then a subset of reciprocal mass at least $\lambda_0/2$ has weight at least a fixed positive constant, by deleting all smaller weights and using Mertens. On that subset (1) applies unchanged. In particular, for two normalized reference tables with $m_{\gamma/8}$ distance at least $\epsilon$, any low word has distance at least $\epsilon/2$ from one of them. A fractional plan using positive reciprocal mass of phases from **both** references pays linear aggregate cost $\sum_{p,r}\pi_{p,r}M_{p,r}$ on that word. This holds without a coverage condition. Here $M_{p,r}$ counts distinct low labels on the progression through $\sqrt T$. Different phases of one prime may carry different fractions. No union bound over the number of fractional plans is required.

A version of (9) is stronger for integral words. Two normalized references at positive weighted distance through the square root cannot both supply fixed positive masses of any primes to a trial with small overshoot count. For example take the two reference intervals at $n$ and $n+v$ for any $0<v=o(T)$ when $n$ is normalized. They are at distance $1/2-o(1)$ on the low primes, since the agreements divide $v$. Even two positive masses taken only from giants above the square root force linear cost on **every** completion of their mixture. Here no restrictions on the low response or the unsupplied giant residues are imposed.

The difference between the two directions is important. The fractional result controls the individual costs on independently chosen cells. The integral result can also charge radical overshoots outside the copied cells.

### 7. An exponent gain for part of the adaptive event

Let phases and lifts at $T^{.8}<p<T$ be independently uniform modulo $p^2$. Let $A$ denote an adaptive response through $T^{.8}$, $b_i$ its labels through $\sqrt T$, $F_A(v)=T^{-1}\#\{i:b_i\le T^v\}$ and
$$
 D(A)=\int_0^{1/2}(F_A(v)+\log(1-v))_+\,dv .
$$
The event defining $Q_T$ is existence of a response with $D(A)\le t_0$ and $f/T\le .10$. Use
$$
   \phi(h)=h-\tfrac12(1-h)\log^2(1/(1-h)),\qquad
   \alpha_*=1-\phi^{-1}(.10)=.89443364866\ldots .
$$
Here $\phi'(h)=1-w+w^2/2\ge1/2$ with $w=-\log(1-h)$.

**Theorem 4.** Fix $\lambda_0,m_0>0$. Restrict to successful responses whose word $W_*$ through $T^{\alpha_*}$ has
$$
 \exists n\qquad
       \Delta(n,T)\le\zeta,\quad
       \lambda(n,W_*)\ge\lambda_0,\quad m_{1/2}(n,W_*)\ge m_0.      \tag{16}
$$
For some fixed $\zeta,t_0,\epsilon>0$, the probability of this restricted event is at most
$$
                       \exp(-T^{\alpha_*+\epsilon}).             \tag{17}
$$
The witness $n$ may be selected **after** the data are revealed. This is a strict increase in the exponent, with no claim that $\epsilon$ reaches $.90-\alpha_*$.

**Proof.** Take $\zeta,c$ from (9). Each such intermediate word already has at least $cT$ distinct positions with radical above $T$. They stay above $T$ under every extension. Choose a fixed $\alpha\in(\alpha_*,.90)$ close enough to $\alpha_*$ that
$$
                       \phi(1-\alpha)+\alpha c>.10 .
$$
Expose through $T^\alpha$ and fix any response. Write $C_i$ for its full labels through this cutoff. With $h=1-\alpha$ and $A_0=\prod_{T^\alpha<p<T}(1-1/p)=\alpha+O(1/L)$, the expected fraction of rows hit by at least two fresh primes or by one with $pC_i>T$ equals
$$
  1-A_0-A_0\sum_{T^\alpha<p<T}
       \frac{\#\{i:C_i\le T/p\}}{T(p-1)} .
$$
All are singletons. The $cT$ original overshoots which are **not** freshly hit supply another $cA_0$ in expectation. By $C_i\ge b_i$ and partial summation of the monotone distribution function, the total mean is at least
$$
        \phi(h)+\alpha c-D(A)-O(1/L).
$$
Choose $t_0$ small so there is a fixed margin. Altering one fresh phase and lift changes $f/T$ by at most $2\lceil T/p\rceil/T$. Squared sensitivities sum to $O(T^{-\alpha}/L)$ by dyadic prime counting. Bounded differences give probability $\le\exp(-c' T^\alpha L)$ conditional on the intermediate coordinates, for each allowed response. The response words number $\exp(O(T^{.8}))$ by the cap convention. No union over $n$ occurs, since (9) applies to every response satisfying (16). Taking the union and then removing the conditioning proves (17) with $\epsilon=\alpha-\alpha_*$.

At $\alpha=.90$, it would suffice to have a pre-existing radical overshoot fraction strictly above
$$
                    \frac{.10-\phi(.10)}{.90}=.0055504191\ldots
$$
by a fixed amount, and to take $t_0$ small enough. The distinct residual term in the handoff has a different threshold $.0049953772\ldots$ because it has already paid for the fresh-hit probability.

**Where (17) stops.** The restriction (16) excludes the original normalized prefix of any hypothetical collapse. Indeed (9) shows that its partial word cannot satisfy (16) for the indicated constants, even with another reference, because its overshoot fraction is at most $f/T$. The lower-probability construction can therefore still use this word. Fix an assumed normalized collapsing start, prescribe its phases from $T^{.8}$ through $T^\alpha$ with $\alpha>\alpha_*$ and use its old low response. The cost is $\exp(-O(T^\alpha))$. The remaining mean tends to $\phi(1-\alpha)<.10$ by the calculation below. Thus even after excluding the whole class (16) the original exponent can survive conditionally.

### 8. An unconditional packing bound for arbitrary menus

The fixed shifts in (14) can be dispensed with entirely. This yields a probability conclusion which does not need a normalized starting table.

**Theorem 5.** Fix a positive integer $M$, $\eta>0$ and any $\rho>0$. Give each prime $p\le T^\rho$ below $T$ an arbitrary menu of at most $M$ phases. Other phases and all lifts are unrestricted. For some $c>0$ and all sufficiently large $T$ the words with $\tau_{\rm low}\le c$ lie in at most $M$ balls of radius $\eta$ in $m_{1/2}$. In particular this holds for the words with $f\le cT$. The centers may be chosen from the words themselves.

Indeed, otherwise there are $M+1$ words mutually at distance at least $\eta$ with $\tau_{\rm low}\to0$. Pass to joint limits of their pairwise agreement masses at the square root and a countable sequence of positive cutoffs $e<\min(\rho,1/2)$ tending to zero. At each cutoff the sum of pairwise agreement masses is at least $e+o(1)$ since every prime forces one agreement. Some pair has positive limiting mass at infinitely many cutoffs. It has positive total low agreement by the first such cutoff, contradicting (13) with (13a). Uniformity follows by contradiction and the balls by greedy packing.

For a fixed small input, $M=1$, even unnormalized small-overshoot extensions have asymptotically unique phases through $T^{1/2}$ in this metric. The radius cannot in general be replaced by literal equality. For necessity of allowing multiple centers, if a collapsing sequence exists, the $M$ fixed translates $n,\ldots,n+M-1$ all collapse, can share such lists, and have pairwise distance $1/2-o(1)$.

**Unconditional probability consequence.** Fix $0<\beta<1/2$. At each prime through $T^{1/2}$ offer two distinct residues, arbitrarily specified. Choose independently and fairly just at $T^\beta<p\le T^{1/2}$ and let an adversary choose between the two options at every smaller prime and choose everything else freely after inspection. For some constants $c,c'>0$ the probability of even one word with $f\le cT$ is at most
$$
                      2\exp(-c' T^\beta\log T).                     \tag{18}
$$
Apply the packing theorem with $M=2$, $\rho=1/2$, $\eta=(1/2-\beta)/4$. For either fixed center the expected distance on the random coordinates alone is $(1/2-\beta)/2+o(1)$, and the sum of the squared weights is $O_\beta(1/(T^\beta L))$ by dyadic prime counting. Apply Hoeffding and sum over the two centers. They are fixed before the random choices since the balls cover the full set of possible successes. This result also holds with the success condition $\tau_{\rm low}\le c$. No assumption is made about the number of available high completions.

**Theorem 6. Near-full random lists with all other primes free.** Fix $0<a<b\le1/2$. At each $T^a<p\le T^b$ choose independently a uniform subset of $k_p$ residues, with $1\le k_p\le (1-\sigma)p$ for some fixed $\sigma>0$. After seeing the lists one can choose **every** phase and lift, constrained only to use an offered residue on the band. Smaller primes are completely free too. For any nonnegative $\chi_T\to0$, even identically zero, the probability of an admissible word with $\tau_{\rm low}\le\chi_T$ is
$$
                         \exp(-T^{b+o(1)}).                       \tag{19}
$$
For $f/T\le\chi_T$ the same upper bound holds in the sense of every fixed exponent below $b$. The matching lower estimate for that event holds on any subsequence where such a start exists.

To prove this, fix $a<l<b$ and $0<\rho<a$. Group candidate words by their first-power phases through $T^\rho$. Each group has a single center at radius $\eta=\sigma(b-l)/4$ by Theorem 5 with $M=1$, chosen before randomization from the unrestricted set of low-overshoot candidates. The number of groups is $\exp(O(T^\rho))$. The sum of the weights $x_p/p$ for center phases omitted from the random lists on $(T^l,T^b]$ has mean at least $\sigma(b-l)+o(1)$. Its squared sensitivities sum to $O(T^{-l}/L)$. The probability of reaching the ball is at most $\exp(-c_l T^l L)$ by Hoeffding. Sum over the groups and let $l$ tend to $b$. This argument only requires independence and an inclusion probability at most $1-\sigma$ for each residue. In the specified uniform model, prescribing any one word on the band has probability $\prod k_p/p\ge\exp(-O(T^b))$. Use $n=0$ for the low-overshoot event and a minimizing start if eligible for the full-label event. This proves (19).

In particular the first conclusion is unconditional with the actual height of the trial integer unrestricted. For $k_p=\lfloor .9p\rfloor$ on $T^{.20}<p\le T^{.50}$, even these long lists and a free response everywhere else give exponent $.50$. The lists have random omissions. Deleting residues deliberately to keep one special table is different, as the matching lower estimate illustrates. This does not bound $Q_T$, whose exposed primes all exceed $T^{.8}$.


### 9. Audit of the arithmetic reductions

The reference version of XXXI is [Frozen Grids, 4bbc050](https://github.com/RexHannes/Erdos-461-Proof-/blob/4bbc05001b48bbd2682f9bef20d7de3b8796ddf8/docs/FROZEN_GRIDS_RS_XXXI.md). The checks here concern the proof steps used in this argument.

* In XXXI A the old-exception restriction in the lower covariance estimate is necessary. For edited low price $V$, on $z\le1$ bound $V(z-V)$ by summing only complementary pairs of product at most $T$. The inner reciprocal price sum is $1-x_p-m+O(1/L)$ because the whole low edit set fits below $T/p$. Rounding is $O(1/L)$ after summing the outer prices. Subtracting from the lower bound on $Vz$ there gives $m^2+d$ up to the exceptional costs, with $d$ the squared-price mass. The mixed old/new low product has expectation at most $m^2+O(L^{-2})$ since the edited diagonal is disjoint. This checks the sign and the retained cost of upper edits.
* XXXI B uses markers on grids longer than the original double grids. The marker count has its two required factorial moments because $(k+1)w_+/k<1-b-c_2$. The upper cutoff on surviving old primes is valid from $w_->b+c_2+\eta$, and $w_->1-2a+\eta$ leaves at most one edited prime. Same-bin interference is absorbed after choosing the bin width relative to the fixed marker proportion. The common exceptional union is paid by the second moment of erroneous classes. These estimates do not on their own yield (1).
* The normalization reduction works at arbitrarily slow rates. For $f/T\to0$ the singleton set and a set of one representative per label both have size $o(T)$. Apply the common-grid construction of §5 to one word, using all primes in a narrow interval with small upper price $w$ and $l=\lfloor1/(2w)\rfloor-1$. Add the representatives to the exceptional set. Each full label on a selected grid has its representative there because $D$ divides that label. The local quotient label is a function of the original label. Hence the selected quotient has both density $o_w(1)$ and deficit $O(w)+o_w(1)$. Diagonal choice gives a normalized collapse.
* For the handoff (1)–(5), on repeated rows the giant owner, if present, has price $1-\log_T b_i$ up to the row deficit. On singleton rows the sum of all incident giant prices divided by $T$ is at most $f/T+\Delta+O(1/L)$ by the first moment and the radical deficit estimate. A boundary layer of width $\sqrt{\Delta}+1/L$ gives the stated coverage error for $B=\{T^{1-b}\le b_i<T^{1-a}\}$. Summing $M_{p,-n}$ can use one representative per name plus all extra giant hits at those representatives. Off singletons no such extra hit exists. Maximizing a common linear functional over the row cube gives the $\ell^1$ discrepancy after finite minimax. A negative indicator on a subset of $B$ charges cheap phases, and expensive phases pay their own cost. No integral rounding of the phase choices follows.
* For the conditional mean let $m_c$ be the multiplicities of $C_i$ and $U_\alpha=T^{-1}\sum_c(1-h^{m_c})$. The normalized untouched contribution is $U_\alpha+O(1/L)$. For $k$ distinct positions the joint miss probability differs from $A_0^k$ by $O(k^2/T^\alpha)$ since one pair can coincide for at most one top prime. Use inclusion-exclusion up to class size $L/4$ and charge larger classes by their number. In the touched count the unforced labels up to $T/L$ cost $\le1/L$. A single hit with $T/L<p C_i\le T$ costs $O(\log L/L)$ in expectation by the reciprocal prime sum. Top squares cost $O(T^{-\alpha})$. Thus
$$
 \mu_\alpha=\phi(h)+U_\alpha+\alpha W_\alpha
 -\alpha\int_0^h \frac{F_A(v)+\log(1-v)}{1-v}\,dv+O(\log L/L),
$$
where $W_\alpha$ is the mean of $\log(\max(\alpha,1-\min(1,\log_T b_i))/\alpha)$ over rows with a hit in $(\sqrt T,T^\alpha]$, using denominator $T$. It charges the union only once. This verifies the sign, multiplicities and fixed-margin test of the handoff.
* In XXXI E, on a normalized collapse $U_\alpha\le f/T$. Counting the owners on repeated rows gives $\int_0^h|F_{C}(v)+\log(1-v)|\,dv=o(1)$ at every fixed cutoff, where $F_C$ is the distribution function of $\log_T C_i$. The no-owner reference price is 1. Integrating the threshold error costs at most the mean deficit. This also holds through the square root, so $W_\alpha=o(1)$. This verifies the mean used in the lower construction and, by bounded differences on the opposite side of the inverse threshold, the two-sided conditional exponent for vanishing tolerances that include the reference. A fixed tolerance suffices for the lower probability construction.

### 10. Remaining case

The proof rules out inexpensive uses of conflicting low data on prescribed cells and gives a strict probability improvement when a response mixes separated phase information. It leaves the correctly aligned word and the case of almost no agreement with a chosen reference. In particular, the unmodified giant-prime assignment of a hypothetical normalized collapse already covers its prescribed rows with vanishing label cost. No argument here gives a positive minimum for that simultaneous assignment. The full bound $Q_T\le\exp(-T^{.90})$ and the uniform linear inequality in #461 remain unproved.
