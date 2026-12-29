# Simultaneous quotient intervals at polylogarithmic lengths

**Erdős #461 · Rising Sea X · Proposed proof for independent review**

A common integer start prevents an abundance of quotient tables with a vanishing absolute tail. We test a small-prime event on each table. Simultaneous avoidance forces three true remainders to lie on a line. Repeating the test on the line recovers almost every prime of each fixed band up to the square root. A second congruence and averaging over the possible slopes finish the argument. No assumption on the size or normalization of the start is required.

## 1. Statement

Let $s_i(n,t)$ be the part of $n+i$ supported on primes strictly below $t$, retaining all powers. For $1\le i\le t$ let $f(n,t)$ count the different $s_i$. Use nonnegative integer starts and positive integer lengths. Write
$$
 S_y(x)=\prod_{p\le y}p^{v_p(x)},\qquad
 B_C(m,h)=\#\{ S_{\sqrt h}(m+j): 1\le j\le h,\ S_{\sqrt h}(m+j)>h/C\}.
$$
Here $B_C$ counts **distinct values**. A full label determines its projection, so $B_C(m,h)\le f(m,h)$ for $h\ge 2$. For each integer $d\ge1$ put $n_d=\lfloor n/d\rfloor$.

**Theorem.** Fix $2<B_1<B_2<\infty$ and $C>2$. There are $c,\eta>0$ depending only on these parameters such that for all sufficiently large real $D$, for all integer $h$ with
$$
 (\log D)^{B_1}\le h\le(\log D)^{B_2},
$$
uniformly in $n$ one has
$$
 \boxed{\quad\#\{d\in[D,2D]\cap\mathbb Z:B_C(n_d,h)<ch\}\ll D h^{-\eta}.\quad} \tag{1}
$$
This proves a positive absolute tail for any such ensemble of quotient tables with relative density $h^{-o(1)}$. The parent problem asks for an individual table and remains open here.

For actual lengths $h_d=\lfloor(n+t)/d\rfloor-\lfloor n/d\rfloor$ and $L=\log t$, on **any** subfamily with $L^{B_1}\le h_d\le L^{B_2}$, even one chosen after inspecting $n$, put $J=\sum h_d$. Then
$$
 \sum_d f(n_d,h_d)\ge\sum_d B_C(n_d,h_d)\ge c' J-O(tL^{-\eta'}) \tag{2}
$$
with fixed $c',\eta'>0$. Choose $2<C_0<C$ and split into $O(\log L)$ blocks $[D,(1+\epsilon)D)$ with $1+\epsilon<C/C_0$. Apply (1) with $C_0$ at $h=\lfloor t/((1+\epsilon)D)\rfloor$ and slightly enlarged exponent range. Then $h\le h_d$ and $h/C_0>h_d/C$ eventually. The longer interval retains the old rows and its projected labels refine their classes. Each exception costs $O(t/D)$ and the sum has the claimed saving.

For an ordinary-disjoint family, meaning $[d,e]>t$ for distinct members with brackets denoting lcm, use $G_0$ for the sum of $1-1/c_{s_i}$ on uncovered rows, $c_s$ for the multiplicity of $s$, and $E_d=\#\{s_i:d\mid n+i\}-f(n_d,h_d)$. Each parent cell is entirely in or out of each progression and maps into one quotient cell. On repeated incidences the parent label exceeds $t$, so the row is a singleton. Thus summing the within-cell repeated weights gives $f+G_0-\sum E_d=t-J+\sum f(n_d,h_d)$ and
$$
 G_0\ge t-J+c'J-f(n,t)+\sum_d E_d-O(t L^{-\eta'}). \tag{3}
$$
Here $J\le t+O(t/L^{B_1})$ by ordinary disjointness and rounding. Thus every collapse would need a fixed positive fraction of uncovered repeated positions even after crediting all projection mergers, on every family of this type. The sign in (3) matters.

## 2. A shared test in the original quotient length

If (1) fails, choose thresholds $c=\eta=1/j$ at successively increasing lengths, obtaining sets $\mathcal A$ with $|\mathcal A|\ge D H^{-o(1)}$ and $B_C(m_d,H)/H=o(1)$ uniformly on $\mathcal A$. Use $H=h$, $N=n$, $m_d=\lfloor N/d\rfloor$, $r_d=N-dm_d$. Since equal projected labels have positions separated by at least their value, there are $o(H)$ rows above $H/C$ in each table. Choose fixed $0<b_0<b_1<1/2$ with $H^{b_0}\le\log D\le H^{b_1}$ eventually.

Fix $0<\sigma<\min(b_0,.05)$ and group $\mathcal A$ by $m_d\bmod p$ at every prime $p\le H^\sigma$. At most $R=\exp(C_1 H^\sigma)$ groups occur for an absolute $C_1$ by the prime log sum. Fix $2\sigma<\tau<\xi<1/2$ and let $\mathcal P$ be any subset of the primes in $(H^\tau,H^\xi]$. Define $\lambda=\sum_{p\in\mathcal P}1/p$ and the functions of the row $j$
$$
 Y_d(j)=\sum_{p\in\mathcal P}1_{p\mid m_d+j},\qquad F_d=Y_d-\lambda .
$$
The row inner product uses uniform probability on $[1,H]\cap\mathbb Z$. By counting classes for prime pairs,
$$
 \langle F_d,F_e\rangle
 \le\sum_{\substack{p\in\mathcal P\\m_d\equiv m_e\bmod p}}1/p+o(1),
 \qquad \|Y_d\|_2=O_{\tau,\xi}(1). \tag{4}
$$
Different primes have joint frequency $1/(pq)+O(1/H)$ and the same prime contributes at most $1/p+O(1/H)$ when the residues coincide, zero otherwise. Total rounding is $O(H^{2\xi-1})$.

There is a common set $J_*$ of row indices in each group, of probability bounded below independently of $N,D$, on which **any hit** of $\mathcal P$ gives a projected label exceeding $H$. Indeed choose a large fixed $k$ and $0<x<y<\sigma$ with $kx>1-\tau/2$ and $(k+1)y<1$. Let $M$ count the hits from $(H^x,H^y]$. Take $J_*=\{M\ge k\}$. The factorial moment of order $k$ tends to $(\log(y/x))^k$ by counting products, and the ordinary moment of order $k+1$ is bounded by the same method. Hölder gives the claimed positive probability. A hit on $J_*$ gives the required product because $kx+\tau>1$. Hence $\langle 1_{J_*},Y_d\rangle=o(1)$ by Cauchy on the exceptional rows and (4).

Consequently if $\lambda$ is bounded below, **every** nonempty subset of the group has pair agreement of positive expected reciprocal mass. Indeed the average of its $F_d$ has inner product $-\lambda\Pr(J_*)+o(1)$ with the common indicator. Bound the squared norm from below by Cauchy and from above by averaging (4) over two independent uniform members. The bounds are uniform for these fixed exponents and any such prime subset.

## 3. Collinearity and recovery of the missing primes

Take first a fixed band $b_1<\tau<\xi<1/2$, with $2\sigma<\tau$, and all its primes. Discard groups smaller than $D/R^2$, costing at most $D/R$. In each remaining group the expected reciprocal mass of agreement for three independent members is bounded below. Indeed the frequencies $x_{p,c}$ of the residues at $p$ satisfy $\sum_c x_{p,c}^3\ge(\sum_c x_{p,c}^2)^2$, and Cauchy applies over the bounded total prime weight. Since the agreed weight is bounded and collisions of members are negligible, a fixed positive fraction of ordered distinct triples agree on weight at least some fixed $\rho>0$.

At every prime of triple agreement the points $(d,r_d)$ are on the line $r=N-dm_d$ modulo that prime. Their affine determinant has absolute value $O(D^2)$. The product of these primes exceeds $100D^2$ since at least $\rho H^\tau$ divide the determinant. Thus it vanishes. Fixing a pair by averaging, we obtain a single line containing a fixed positive fraction of the group. Keep **all** members of the group on this line. In each group the retained set $\mathcal B$ has size at least $D/R^3$ eventually.

Write the line $r=A+(u/v)d$ in lowest slope terms, $v>0$. Abscissa differences are multiples of $v$, with corresponding ordinate differences the same multiples of $u$. Thus $v,|u|\le4R^3$, $|A|\ll DR^3$ and $A=a/b$ reduced has $b\mid v$.

Here we upgrade positive agreement to agreement throughout every fixed band with $2\sigma<\tau<\xi<1/2$. For any fixed $d$ the number of other abscissae in $[D,2D]$ whose difference from $d$ is divisible by at least $l=\lfloor H^{\tau/2}\rfloor$ distinct band primes is at most
$$
 2D\,\frac{(\sum_{H^\tau<p\le H^\xi}1/p)^l}{l!}=o(D/R^3).
$$
Count nonzero differences by multiples of products, using $l!$ to remove ordering. The same estimate holds for the number of abscissae themselves divisible by at least $l$ band primes, using multiples through $2D$. All other such integers have reciprocal divisor mass $O(H^{-\tau/2})$ in this band. Primes dividing $v$ have total mass $o(1)$ by $\log v=O(H^\sigma)$.

Apply §2 **again**, now to $\mathcal B$ and the subset of band primes with $p\nmid v$ and $p\nmid bN-a$. On this subset $m_d\equiv m_e$ implies $d\equiv e\bmod p$ by the line equation. Otherwise subtraction forces the common residue $-u/v$ and then $bN\equiv a\bmod p$. By the difference count the expected reciprocal mass of agreement tends to zero, including the negligible diagonal. Thus these residual primes have total mass $o(1)$ by §2. All but vanishing reciprocal weight in the band divide $bN-a$. At every such prime outside the divisors of $vd$, $m_d\equiv-u/v$. The abscissa count proves that for all but a vanishing fraction of $\mathcal B$ the reciprocal weight of slope disagreement is $o(1)$.

In particular on the first band any two intercepts agree modulo primes of positive total reciprocal mass, after omitting their denominators. A nonzero numerator of their difference has size $O(DR^9)$, smaller than that prime product, so **all intercepts coincide**.

We detail the limits because the initial tests can have very small probabilities. For each fixed $\sigma$ all preceding estimates are uniform in groups, and the retained fraction of $\mathcal A$ is bounded below by a positive constant depending on $\sigma$. At stage $j$ use $\sigma_j\downarrow0$ sufficiently small and the single further band $(1/j,1/2-1/j)$ in exponent coordinates, for large $j$. Take lengths sufficiently large that the fraction retained after removing the exceptional abscissae is at least $H^{-1/j}$ and all remaining disagreement weights on this band are at most $1/j$. Proceed along a subsequence. With $R$ now given by the stage's $\sigma_j$, we retain $D H^{-o(1)}$ directions, a common intercept, and, for every fixed $\lambda>0$, uniformly
$$
 \sum_{\substack{H^\lambda\le p\le\sqrt H\\p\nmid v,\ p\nmid vm_d+u}}1/p=o(1). \tag{5}
$$
The top strip follows by first using any fixed interior endpoint and then Mertens. We may always use $\log R=O(H^{.05})$ and $R=D^{o(1)}$.

## 4. The second use of the common start

Write the common intercept as $A=a/b$ in lowest terms, $b>0$. Set $M=1+|A|/D\ll R^3$. For each slope we have $v=bk$, $k\mid d$ since $r_d=a/b+u d/v$ is integral and $(u,v)=1$. Now use the actual common start a second time. The identity
$$
                  bN-a=u(d/k)+b d m_d
$$
implies
$$
                     u(d/k)\equiv bN-a\pmod v . \tag{6}
$$
Thus for fixed $u,v$ the possible $d$ lie in one residue class modulo $vk$. Merely imposing integrality of the remainder would lose the factor $k$. Also $|u|\le vM$ and the allowed abscissae lie in an interval of length $O(D/M)$. For $M\le 8$ this is automatic. Otherwise $0\le A+(u/v)d<d$ implies $|u/v|\gg M$, and the ordinates vary by at most $2D$. Since $vkM\ll R^9=o(D)$, the number of possible abscissae for one numerator and denominator is at most
$$
                         O\left(\frac{D}{v k M}\right). \tag{7}
$$
The argument includes $u=0,v=1$, for which (6) is vacuous.

## 5. Excluding polynomially bounded parameters

If along any subsequence a retained direction has $v=H^{o(1)}$ and $M\le H^{1+o(1)}$, then $|u|\le vM\le H^{1+o(1)}$ contradicts (5) and §7. Hence there is a fixed $\kappa\in(0,.1)$ along the hypothetical sequence such that for every remaining slope eventually
$$
                         v(H+M)>H^{1+\kappa}. \tag{8}
$$
Otherwise take a subsequence with $\kappa\downarrow0$. This is a qualitative argument and suffices for the final contradiction in §6.

Consider first $vM\le H^{10}$. We show that only $O(vM H^{-\kappa/2})$ numerators $|u|\le vM$ can represent a retained direction with this denominator. Let $\mathcal P$ be the primes coprime to $v$ of exponents
$$
       (1+\kappa/20)/3<\log_H p<(1+\kappa/10)/3.
$$
Let $\mathcal Q$ consist of the products of three different such primes. Their reciprocal sum $\mu$ is bounded below by a positive constant depending only on $\kappa$, by Mertens and the negligible weight of the slope divisors. The largest product is at most $Q=H^{1+\kappa/10}$. Write $l=\lfloor H/2\rfloor$ and consider the sliding average
$$
 Z(x)=\frac1l\sum_{j=1}^l \sum_{r\in\mathcal Q}1_{r\mid x+vj}.
$$
On the integer range $|x|\le X=\lceil 2v(H+M)\rceil$ the mean square of $Z(x)-\mu$ is
$$
 \ll \left(1+\frac{Q^2\log(2Q)}{X}\right)\frac1H
 \ll H^{-\kappa/2}. \tag{9}
$$
Here are details establishing the saving even when the period of the entire prime table is enormous. Expand each divisibility indicator by additive characters and combine equal reduced nonzero fractions $a/s$ in $(0,1)$. The coefficient at $a/s$ is
$$
 \left(\sum_{\substack{r\in\mathcal Q\\s\mid r}}1/r\right)
 \frac1l\sum_{j=1}^l e^{2\pi i a vj/s}.
$$
The first factor is $O(1/s)$ by bounded reciprocal mass of the prime band. The sum of squared moduli of the second factor over the reduced nonzero numerators is $O(s/l)$. Indeed $v$ is a unit modulo $s$, and by character orthogonality even the sum over all nonzero numerators equals $s/l^2$ times the sum of squared deviations of the class counts from $l/s$. The latter sum is at most $\min(l,s)$. Summing over all divisors $s>1$ that occur costs $O(1/H)$ in squared coefficient norm since $\sum_s1/s=O(1)$. The distinct reduced fractions have circular separation at least $1/Q^2$. Summing a geometric progression over $x$ for each pair of frequencies gives diagonal bound $2X+1$ and total off-diagonal absolute row sum $O(Q^2\log(2Q))$, by ordering the distances in multiples of $1/Q^2$. Bounding each pair of coefficient products by the arithmetic mean of their squares proves (9) using (8).

For a retained numerator, $Z(vj_0-u)=o(1)$ for every $0\le j_0<l$. To see this, in the first $H$ positions the number of indices where a prime from the band hits $vj-u$ but fails the child comparison is $o(H)$ by (5) and rounding. Elsewhere a triple hit gives a square-root projected label exceeding $H$ and therefore a singleton. Their number is $o(H)$ by the tail hypothesis. No affine value $vj-u$ vanishes here. By coprimality a zero requires $v=1$ and $|u|\le H$, and if $v=1$ with a retained direction then $M=1+|A|/D\le 3+2|u|$ by the line equation, contradicting (8). Each nonzero value has magnitude $O(H^{11})$, hence only boundedly many triples divide it. This proves the assertion for every such starting index.

Each pair $(j_0,u)$ gives an integer $x$ in (9), with multiplicity $O(\min(H,M))$ since $|u|\le vM$. Chebyshev in (9) now gives the desired count of numerators by dividing the exceptional count times this multiplicity by $l$ and using $(H+M)\min(H,M)\le2HM$. By (7), all these abscissae together cost
$$
 \ll D H^{-\kappa/2}\sum_{k\le H^{10}}1/k
 \ll D H^{-\kappa/2}\log H . \tag{10}
$$

## 6. Larger parameters and the conclusion

If $vM>H^{10}$, use the band of primes $H^{.37}<p<H^{.39}$ coprime to $v$. Its reciprocal mass $\lambda$ tends uniformly to $\log(.39/.37)\in(0,1)$ since $\log v=O(H^\sigma)$. For uniform integer $u$ in $[-vM,vM]$, temporarily ignoring coprimality, let $Y_j$ count band hits on $vj-u$, $1\le j\le H$. Use the polynomial
$$
 P(y)=(y)_3-(y)_4,\qquad
 (y)_a=y(y-1)\cdots(y-a+1).
$$
For nonnegative integers $P(y)\le6\,1_{\{y\ge3\}}$. We have
$$
 \mathbb E\frac1H\sum_j P(Y_j)=\lambda^3(1-\lambda)+o(1),
 \qquad
 \operatorname{Var}\left(\frac1H\sum_j P(Y_j)\right)\ll H^{-.37}. \tag{11}
$$
Indeed the factorial expansions through total order eight cost $O(H^{8\cdot .39}/(vM))$ in CRT rounding. For disjoint prime occurrences the model main terms are products of reciprocals. Coincidences in independent reciprocal summations cost $O(H^{-.37})$ by the reciprocal squares. In the two-position expansion, a nonempty common set of primes of product $s$ requires $s\mid j-j'$ since the slope is invertible. This costs at most $1/s+1/H$ averaged over $j,j'$, at most $2H^{-.37}$. The remaining density is the reciprocal of the product of all unique primes. Its sum is bounded for every pattern by the bounded prime reciprocal mass. This proves (11), including coincident slots and the possibility of zero values in the polynomial calculation.

On a retained direction, (5) and the projected tail bound again give $\#\{j:Y_j\ge3\}=o(H)$. Hence the polynomial average is at most $o(1)$, regardless of negative values on high incidences. By (11) there are only $O(vM H^{-.37})$ possible numerators. Summing (7) over denominators gives at most
$$
 \ll D H^{-.37}\sum_{k\le4R^3}1/k
 \ll D H^{-.37+\sigma}.
$$
Together with (10), this contradicts the retained cardinality $D H^{-o(1)}$. The proof uses no effective value of $\kappa$. If (1) were false, the constructed sequence with thresholds $1/j$ would contradict any fixed positive power saving along that sequence. This proves (1) subject to the following final input.

## 7. Excluding small rational slopes

Suppose a retained slope has $v=H^{o(1)}$ and $|u|\le H^{1+o(1)}$. Consider the primitive form $F(j)=vj-u$. Its mean log radical below $H$ is $\log H+o(\log H)$ by counting prime classes, as slope divisors lose at most $\log v=o(\log H)$. Its pointwise log size is at most $(1+o(1))\log H$ off a possible zero, so only $o(H)$ indices have a prime at least $H$. Ignore the zero throughout, which costs $O(1)$ in the mean prime log by the prime counting bound. By diagonal selection take $z=H^{o(1)}\to\infty$ with negligible reciprocal disagreements in $(z,\sqrt H]$. At primes through $z$ coprime to $v$ form the signed log difference $W$ of the small parts of $m_d+j$ and $F(j)$, in this order. Its independent-prime local model uses a common uniform $p$-adic index for both forms at each prime. The probability $w$ of $W\ge0$ in this model is at least $1/2$ by reflection of the two roots at each prime.

On any progression of $M'\ge H^\epsilon$ indices with step coprime to primes through $z$, for fixed $\epsilon>0$, the probability of $W\ge0$ is $w+o(1)$ uniformly. The joint valuation vector has total variation error $o(1)$. Indeed the two model parts have expected logarithms $O(1+\log z)$ each, so both are at most $(M')^{1/10}$ with probability $1-o(1)$. For each prescribed pair of such parts, the divisibilities give one index class modulo their lcm or none. Exactness excludes at most two next classes at each prime on the resulting grid. A forced failure or a completely excluded prime gives zero. Otherwise the dimension-two fundamental lemma, [K. Ford, Sieve Methods, Theorem 3.6](https://ford126.web.illinois.edu/sieve2023.pdf#page=38), at level $(M')^{1/4}$ gives a relative $o(1)$ in the product main term because $\log M'/\log z\to\infty$. Mertens gives the dimension bound since at most two classes are excluded. In the notation of that theorem one may also enlarge the dimension constant to absorb the convergent quadratic corrections for primes above 2, treating 2 separately. The sum of absolute remainders over the pairs is $\ll (M')^{1/5}\sum_{r\le (M')^{1/4}}2^{\omega(r)}\ll (M')^{.45}\log M'=o(M')$ by CRT rounding and the divisor sum, where $\omega$ counts distinct prime factors. The neglected pairs cost $o(1)$ by subtraction. This proves the stated uniform estimate.

Retain the at most two intervals where $|F(j)|>H/C$. Their total length is at least $(1-2/C)H-O(1)$. On a component of length at least $\epsilon H$ the $W\ge0$ fraction is $w+o(1)$. Subtract the hits of all reference primes $\sqrt H<p\le H^{1-2\epsilon}$ there. For $0<\epsilon<1/4$ each nonempty such progression has length $\gg_\epsilon H^{2\epsilon}$, and its step is coprime to the small primes. Its cost is at most $w+o(1)$ times its relative length. The total relative length counted with multiplicity on this component is at most $\log 2+o(1)$ by Mertens and rounding. The strip from $H^{1-2\epsilon}$ through $H$ costs $O(\epsilon)+o(1)$ on the full interval. Discard shorter components at cost at most $2\epsilon$. Send $\epsilon$ to zero after $H$ tends to infinity. This leaves lower limiting mass at least
$$
                   \tfrac12(1-2/C)(1-\log 2)>0 .
$$
Reference primes at least $H$ already affect $o(H)$ rows. Also discard disagreements and squares above $z$ through $\sqrt H$ on the reference, costing $o(1)$ by (5), the choice of $z$, reciprocal squares and rounding. Since primes dividing $v$ do not divide $F$, on the remaining rows $S_{\sqrt H}(m_d+j)\ge |F(j)|>H/C$. This contradicts the vanishing proportion of these rows and completes the proof.

## 8. Why the threshold starts at two

Even the common-start conclusion (1) fails at $C=2$. Take integers $D\to\infty$, $H$ in the prescribed range and all $D\le d\le D+D/\log H$. Let $K$ be a common multiple of these $d$ times a product of prime powers, one power exceeding $2H$ for every prime through $H$. Enlarge $K$ if necessary and take $N=K-\lfloor DH/2\rfloor\ge0$. Then
$$
 \lfloor N/d\rfloor=K/d-\lceil\lfloor DH/2\rfloor/d\rceil.
$$
The subtracted integer equals $H/2+O(H/\log H+1)$ uniformly. Apart from the one possible central zero, the small parts are those of the absolute differences from that center, including powers. Only $O(H/\log H+1)$ rows can exceed $H/2$, even for full labels. This happens on a family of relative size $\asymp1/\log H$.

The theorem has no uniform constants as $B_2\to\infty$ or $B_1\downarrow2$. Even with (2), a single parent singleton can support incidences at many different $d$. The finite checks in the companion package cover congruences, agreement counts, character expansions, the polynomial minorant and the centered construction. Finite checks do not establish asymptotic estimates.
