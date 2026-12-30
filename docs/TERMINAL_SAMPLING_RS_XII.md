# Erdős #461 · Rising Sea XII

**Sampling auxiliary prime factors at the actual end of the interval**  
30 December 2026 · Proposed proofs for independent review

The uniform linear lower bound is open in this work. We exclude tight and mixed collapse at the old $\log\log t$ scale by giving a direct proof of the needed affine implication. The old terminal witnesses necessarily concentrate even at many high-density starts. A new family in §11 has positive linear supply and excludes every exchange of factors through $\exp(c'\ell^2)$ for a fixed $c'>0$. Repetition by larger factors is open. The argument is for review and carries no priority claim.

## 1. Statements

Use integers $t\to\infty$, $n\ge0$, $1\le i\le t$, and
$$
 L=\log t,\quad \ell=\log L,\quad s_i=\prod_{p<t}p^{v_p(n+i)},\quad D_i=\log(t/s_i),\quad f=\#\{s_i\}.
$$
Logs are natural. Let $I$ be a uniform row. A collapse means $f/t\to0$. Our arithmetic hypothesis is the following condition of [Rising Sea XI](https://github.com/RexHannes/Erdos-461-Proof-/blob/17acbf0bfaa690f5d087250112b84c53a9722022/docs/MOVING_SUPPLY_RS_XI.md), for each fixed $\alpha>0$ and any varying reduced rational $a/b$ with $1\le b=t^{o(1)}$, $|a|\le t^{1+o(1)}$,
$$
             \sum_{\substack{t^\alpha<p<t\\p\mid bn-a}}1/p=o(1). \tag{R}
$$
Results under (R) require no normalization. Section 10 proves directly that every collapse satisfies (R), adapting X Propagation §9. The proof at full cutoff uses only the radical version of the small-prime comparison. No general propagation or Poisson–Dirichlet theorem is assumed.

**Theorem A.** Assume (R). There is an absolute $C_0$ such that for any $0\le v_t=o(L)$ and interval $J_t\subset[-10^{-4}\ell^2,v_t]$,
$$
 \boxed{\Pr(D_I\in J_t)\le C_0\frac{|J_t|+1}{\ell^2}+o(1).} \tag{1}
$$
The additive error is uniform over the interval, with no rate claimed. In particular
$$
           \Pr(|D_I|\le w_t)=o(1)\qquad(0\le w_t=o(\ell^2)). \tag{2}
$$
All weak limits of $D_I/\ell^2$ on the extended line have bounded density on the finite nonnegative axis, including no atom at zero. Mass can escape.

On collapse with (R),
$$
 D_I/\ell\to+\infty\quad\text{in probability},\qquad
 \Pr\{s_I\ge t\exp(-w_t)\}=o(1)\quad(0\le w_t=o(\ell^2)). \tag{3}
$$
Indeed negative deficits cost at most $f/t$. For $w_t\to\infty$ in this range all but $o(t)$ rows have multiplicity at least $e^{w_t}$, since there are at most $t e^{-2w_t}$ possible labels below $t e^{-2w_t}$. This removes the finite part of every old mixture. It allows a diffuse law at scale $\ell^2$ or faster escape.

**Theorem B.** Fix $0<w_1<w_2<B$ and let
$$
 z=L^B,\quad \mathcal E=\{e:t/L^{w_2}\le e<t/L^{w_1},\quad P^-(e)>z\}.
$$
Under (R), over **all** actual pairs $e\in\mathcal E$, $e\mid n+i$, the number of extra distinct primes in $L^B<p\le\exp(v)$ is $(1+o_{\mathbb P}(1))\log(v/(B\ell))$ whenever $v/\ell\to\infty$ and $v\le10^{-5}\ell^2$. An extra prime divides $(n+i)/e$ but does not divide $e$. We sample incidences uniformly.

On the XI moving grids with $u/\ell\to\infty$, $u=o(L)$, write $K$ for the number of distinct primes $z<p<t$ in $(n+i)/e$ absent from $e$. Write $K_{\rm in}$ for the same count restricted to $p\le\sqrt{h_d}$, where $h_d$ is the child length (see §§2 and 8). In the sums take any subset of the XI pairs $(e,i)$ described in §8, with $e$ squarefree. Then for each fixed $0<q_0<1$,
$$
 \boxed{\displaystyle
 \frac1t\sum_{\rm sf\ proofs}q_0^{K_{\rm in}}\to0,\qquad
 \frac1t\sum_{\rm sf\ proofs}q_0^{K}\to0.} \tag{4}
$$
This includes $q_0=1/3$ and holds for every subfamily, with or without the low-prime mark. There is no assumption of escape or collapse in (4). A proof of positive weighted supply using *additional* collapse information would itself give a contradiction. This is consistent with the upper second-moment comparison $\sum_i(\sum_e 3^{-K(e,i)})^2\ll t$ over squarefree pairs. That comparison supplies no lower bound on the first moment.

## 2. A counting lemma beyond the ordinary rounding range

Write $m_c=\lfloor n/c\rfloor$, $r_c=n-cm_c$, $h_c=\lfloor(n+t)/c\rfloor-m_c$. Then $i=cj-r_c$ bijects $1\le j\le h_c$ with $c\mid n+i$. Fix
$$
 k=\lfloor\ell/20\rfloor,\quad M=\lfloor L^{2/5}\rfloor,\quad
 \eta=10^{-4},\quad Q_0=\exp(\eta\ell^2).
$$
In each range use only complete dyadic prime blocks $(P,2P]$,
$$
 \mathcal S:\ e^{L^{1/10}}<p\le e^{L^{1/5}},\qquad
 \mathcal P:\ e^{L^{1/2}}<p\le e^{L^{3/5}}.
$$
Require at least $k$ occupied blocks in $\mathcal S$ and one in $\mathcal P$ among the prime factors of $e$. In each of the first $k$ occupied $\mathcal S$ blocks and the first occupied $\mathcal P$ block require exactly one such prime, of exponent one. Delete these factors canonically, writing $e=c\,p\,S$ with $S=s'_1\cdots s'_k$ a product of auxiliary primes from $\mathcal S$, $p\in\mathcal P$. Require further that $1\le c\le t$ and $(c,r_c)$ lies on no line containing at least $M_0=t\exp(-L^{9/10})$ of the points $(l,r_l)$, $1\le l\le t$. Call this selection *good*. It uses no test of $(n+i)/e$.

Let $\mathcal H$ be any interval of integers inside $[t\exp(-v_t),tQ_0]$, $0\le v_t=o(L)$, optionally restricted to $P^-(e)>y$ with $2\le y\le Q_0$. For integers $1\le q\le Q_0$ put
$$
 N(q)=\sum_{\substack{e\in\mathcal H\\ e\ {\rm good}}}
                     \#\{1\le i\le t:eq\mid n+i\},
 \qquad A=\sum_{\substack{e\in\mathcal H\\ e\ {\rm good}}}1/e .
$$
We claim uniformly
$$
         \boxed{\displaystyle
       \left|N(q)-\frac{tA}{q}\right|
            \ll\frac{t}{q}\exp(-.003\,\ell^2).} \tag{5}
$$
Condition (R) will only be needed to bound the loss of discarded lines. The integer $q$ may share primes with $c$. Divisibility after dividing by $e$ requires the product $eq$ even in this case. The estimate reaches $eq>t$.

The device is to expose a small sample of prime residues in each deleted block. The number of tuples visible from the samples is $M^k$, large enough to pay for a residual test of very low density. The large prime $p$ supplies the averaging coordinate.

## 3. Collision input and parameter count

We recall the precise determinant estimate used from XI. On a set of graph points indexed by $c\le t$ of size $N=t^{1-o(1)}$, suppose no line contains more than $N/K^{10}$ points, $K=\lceil2P\rceil$ and $P=t^{o(1)}$ tending to infinity. Write $\mu_p(x)$ for the fraction having $m_c=x\bmod p$. Then
$$
                  \sum_{P<p\le2P}(\log p)\sum_x\mu_p(x)^2\ll L. \tag{6}
$$
For completeness take the evaluation determinant of the $\binom{K+2}2=N_0$ monomials of degree at most $K$, on independently sampled points. A degree-$K$ nonzero polynomial vanishes on at most $N/K^9+O(K^5t^{2/3})$ points by the line hypothesis and the elementary convex-arc lattice bound. For the latter, factor over the reals and cut each nonlinear component at vertical tangencies, singularities, horizontal tangencies, boundary intersections and inflections. On an irreducible component of degree $l$, Bézout gives $O(l^2)$ cutting abscissae from the two first derivatives, box edges and the curvature numerator $G_{xx}G_y^2-2G_{xy}G_xG_y+G_{yy}G_x^2$. If that numerator vanishes identically along the component any smooth nonvertical arc would be a line, so only points with $G_y=0$ need counting in this case. An identically zero first derivative leaves a univariate factor. The at most $l$ sheets per open strip are strictly convex or concave and monotone. Successive lattice chords have distinct slopes and total length $O(t)$, so at most $O(t^{2/3})$ chords are possible by cutting at length $t^{1/3}$. The exceptional verticals cost $O(l^3)$ points. This yields the bound with slack.

Condition on previously independent rows. While fewer than $N_0$ independent rows have been sampled, choose a nonzero polynomial of degree at most $K$ vanishing on them. The next row can be dependent only where it vanishes. Hence singular probability is $O(K^{-7})+t^{-1/3+o(1)}$. On a nonsingular sample the log absolute determinant is $O(N_0KL)$. The rows with residue $x$ lie on $r_c=n-xc\bmod p$. In the expansion $r_c=n-xc+pz_c$ the coefficient vectors at exact order $j$ span at most $K-j+1$ dimensions, even after multiplication by row scalars $z_c^j$. A group of $a_x$ rows spends at least $\sum_{0\le j<a_x}\lfloor j/(K+1)\rfloor$ powers of $p$ by multilinearity. Thus the valuation is at least $\sum_x a_x(a_x-1)/(2(K+1))-N_0$. Sum against $\log p$ and take expectations of the fraction of ordered pairs of distinct indices with equal residue, charging $O(P)$ on singular samples. This proves (6) without restricting the height of $n$.

First handle $t/e\ge\exp(.01\ell^2)$ in (5) directly. Rounding has relative cost at most $q e/t\le\exp(-(.01-\eta)\ell^2)$ and $\sum1/e\le 1+2L$. On the rest, fix the blocks for $p$ and the $s'_j$ and split $c$ dyadically in $[X,2X)$. Let $P$ be the lower endpoint for $p$ and $S_0$ the product of the auxiliary lower endpoints, so $S_0<S\le 2^kS_0$. On any contributing block $X\ge t\exp(-O(L^{3/5}))$ and $h_c\le2^{k+2}PS_0\exp(.01\ell^2)+1$.

Choose independently in each auxiliary block a uniform subset of $M$ distinct primes. There are enough primes by the prime number theorem. We treat each choice deterministically before averaging. For fixed blocks the requirements of canonical factorization on $c$ forbid primes in the chosen blocks and all earlier unchosen blocks of the relevant ranges. Later blocks are free. Thus these requirements, goodness and the possible roughness cut are conditions on $c$ alone. Group the retained $c$ by

* $h=h_c$ and two rounded endpoints for $pS$ from the remaining interval divided by $c$, using the exact open or closed convention, clipped to the possible range $[PS_0,2^{k+1}PS_0]$,
* $m_c$ modulo $q$ and modulo every sampled auxiliary prime.

The total log number of groups is $O(L^{3/5}+k M L^{1/5}+\ell^2)=o(L^{7/10})$. Groups of size below $X\exp(-L^{4/5})$ are charged in §5. On every larger group $M_0<N/K^{10}$, so (6) applies on one common group for the whole dyadic $p$ band.

## 4. A variance estimate for the exposed samples

Fix one group and one $p$. Each tuple of sampled auxiliary primes gives a different product $S$. Use only the tuples with $pS$ in the recorded interval. For each of them $F=qS$ is coprime to $p$ and $m_c\bmod F$ is fixed throughout the group, since $q$ is below every auxiliary block. Write $T=h/p$. For a uniform residue $x\bmod p$ define
$$
 X_F(x)=\#\{1\le j\le h:j\equiv-x\bmod p,\quad j\equiv-m_c\bmod F\}.
$$
At the real value $x=m_c\bmod p$, this counts exactly the original slots divisible after translation by $cpqS$. Let $G_p(x)$ be the sum over the eligible sampled tuples. If there is no eligible tuple put $G_p=0$. In the nonempty case put $D_0=M^k T/(qS_0)$. This normalizer uses all potential tuples, even when many are cut off. Uniformly
$$
 \mathbb E_x G_p(x)=\sum_{S\ {\rm eligible}}\frac{h}{pqS}+O(M^k/p),
 \qquad
 \operatorname{Var}_x G_p(x)\ll D_0^2\exp(-.018\,\ell^2). \tag{7}
$$

The mean follows by counting one progression modulo $F$. To verify the variance put $j=j_0+p l$, $j_0\in[1,p]$ the representative of $-x$. First use $0\le l<\lfloor T\rfloor$ for every $j_0$. The omitted last index can satisfy each congruence for at most $1/F+1/p$ of the $j_0$. The squared $L^2$ cost of the sum of the omissions is at most $M^{2k}(1/(q S_0)+1/p)$ by Cauchy. Here
$$
   S_0/(2Q_0)\le T\le 2^{k+1} S_0\exp(.01\ell^2),\qquad
   \log S_0\ge k L^{1/10},\qquad \log p\ge L^{1/2}.
$$
The bounds on $T$ follow from one eligible tuple. Thus the omission divided by $D_0$ has mean square $o(\exp(-\ell^2))$.

For any two tuples, write $F'=qS'$, $g=\gcd(F,F')$. Replacing $j_0$ uniform on $[1,p]$ by uniform modulo $[F,F']$ (lcm) costs total variation at most $[F,F']/p$. The resulting error in a product of two counts is at most $O((1+T)^2 FF'/p)$, also enough for the product of their means. After summing over the at most $M^{2k}$ pairs and dividing by $D_0^2$ this is $o(\exp(-\ell^2))$, since $\log(2^k S_0)=O(\ell L^{1/5})$.

In this uniform comparison, two indices $l,l'$ satisfy both required congruences with probability $g/(FF')$ when $g\mid l-l'$, and zero otherwise. This uses the consistency of the residues of $m_c$ and the fact that $p$ is invertible modulo $g$. With $T_0=\lfloor T\rfloor$, the number of such pairs is $T_0^2/g+O(\min(g,T_0))$ by counting class sizes. The covariance is therefore
$$
                     O\!\left(\frac{g\min(g,T_0)}{FF'}\right).
$$
Off the diagonal at least one auxiliary factor is missing from the gcd. Because the blocks are disjoint,
$g/T\le 2^{k+1}qQ_0\exp(-L^{1/10})$. The relative contribution is negligible. On the diagonal use $O(T/F)$ and retain all $M^k$ possible terms. Their total cost divided by $D_0^2$ is at most
$$
             O(qS_0/(TM^k))\ll Q_0^2/M^k
                   =\exp\big((-.02+2\eta+o(1))\ell^2\big).
$$
The square norm triangle inequality proves (7). In particular the estimate still has room when the expected hit count of an *individual* tuple is far below one.

## 5. Returning to the real residues

For a large group the actual average uses $\mu_p(x)$ instead of the uniform law. Cauchy and (7) bound the error at $p$ by
$$
                O\big(D_0 e^{-.009\ell^2}\sqrt{p\sum_x\mu_p(x)^2}\big).
$$
By (6) and the prime number theorem the mean of the square-root factor over the full block is $O(\sqrt L)$. Use $T\le 2t/(XP)$, centering even the empty subfamilies at their own means. The rounding error $M^k/p$ in (7) and the cost of converting $h$ to $t/c$ are negligible on this scale. Thus the total error per member, averaged over the group and summed over the primes, is at most
$$
             O\left(e^{-.008\ell^2}\frac{M^k t}{Xq S_0\log P}\right).
$$
For small groups a single tuple contributes at most $1+h/(p q S)$ in actual count. On eligible tuples this and the main term are $O(Q_0^2 t/(XPq S_0))$ since $t/e\ge1/Q_0$. The fraction of members of small groups relative to $X$ is $\le\exp(-L^{4/5}+o(L^{7/10}))$. This absorbs the loss. Summing over $c$ therefore removes the $X$ in the denominator of the preceding bound.

If the auxiliary blocks have $n_j$ primes, multiply by $\prod_j(n_j/M)$ and average over all samples. Every tuple is retained with exactly the inverse factor. All eligibility conditions are unchanged by this averaging. The resulting error for fixed blocks is
$$
       \ll e^{-.008\ell^2}\frac{t}{q\log P}\prod_j\frac{n_j}{S_{0,j}},
$$
where $S_{0,j}$ are the auxiliary lower endpoints. The sums of $n_j/S_{0,j}$ over all possible blocks and of $1/\log P$ over the large-prime blocks are both $O(\ell)$ by the prime count and dyadic summation. Even ignoring the ordering of the auxiliary blocks gives a factor $(O(\ell))^{k+1}=\exp(o(\ell^2))$. There are $O(L)$ choices for the block of $c$. The canonical deletion counts each good $e$ exactly once. This proves (5), including the initial rounding range.

## 6. What the excluded factors and lines cost

There are two distinct sampling laws. We justify both, without transferring an unweighted exceptional probability to a size-biased sample.

**Actual labels.** Among uniform rows with $s_i\in[t\exp(-v_t),tQ_0]$, the *unconditional* probability that $e=s_i$ is not good is $o(1)$. In fact the numbers of distinct prime factors from $\mathcal S,\mathcal P$ of $n+I$ have means $(.1+o(1))\ell$ and variances $O(\ell)$ by the reciprocal prime sums and CRT rounding for pairs. These prime factors all occur in the label. Squares and two primes in any one dyadic block cost $o(1)$ in total by reciprocal squares and $\sum_{P\ {\rm dyadic}}O(1/(\log P)^2)=o(1)$ in these ranges. All rounding costs are $t^{-1+o(1)}$. Chebyshev gives the required blocks with probability $1-o(1)$. The size of the deleted $p$ ensures $c\le t$.

For the line condition, at most $O((t/M_0)^2)=t^{o(1)}$ lines contain $M_0$ or more graph points by counting pairs. Each has equation
$$
                r=A/C+(v/w)c,\qquad (A,C)=(v,w)=1,\quad C,w>0 .
$$
Consecutive lattice abscissae differ by multiples of $w$ and the ordinates by multiples of $v$. Hence $w,|v|\ll t/M_0$, $C\mid w$, $|A|\le t^{1+o(1)}$. List distinct intercepts only. For any fixed $0<\alpha<1/5$, a prime $q\in(t^\alpha,t^{1/5}]$ of the label divides $c$ since none was deleted in that range. If $c$ is on this line it follows that $q\mid Cn-A$, since $q\nmid w$.

A pair of distinct intercepts can share only $O_\alpha(1)$ such primes by the nonzero cross-difference of size $t^{1+o(1)}$. The total reciprocal mass of shared primes is therefore $t^{-\alpha+o(1)}$. Drop them. The remaining agreement sets are disjoint and their masses $\rho_j$ satisfy
$$
      \sum_j\rho_j^2\le\max_j\rho_j\sum_j\rho_j=o_\alpha(1)
$$
by (R) and the prime sum. On an actual parent row, two such prime factors in the same set cost $o_\alpha(1)$ by summing $1/(q q')+1/t$ over pairs. The rounding costs at most $t^{2/5}/t$. The chance of having fewer than two prime factors anywhere in this band can be made arbitrarily small as $\alpha\downarrow0$, by the mean $\log(1/(5\alpha))+o(1)$ and variance at most the mean plus $o(1)$. This proves the claim. In particular we did not multiply a qualitative error in (R) by the width of the deficit interval.

**Terminal incidences.** Under the law proportional to $1/e$ on $\mathcal E$ in Theorem B, the same deletions cost $o(1)$. We include details to handle the use of a growing number of primes. The total harmonic mass is $c_0(w_2-w_1)/B+o(1)$ with $c_0=e^{-\gamma_{\rm E}}$. If $m\le t^{2/5}$ is rough through $z$, the mass of its multiples is
$$
            m^{-1}\{c_0(w_2-w_1)/B+o(1)\} . \tag{8}
$$
Remove $m$ and apply the dimension-one fundamental lemma to the remaining rough interval on dyadic blocks of size $X\ge t^{.59}$ for large $t$. At level $X^{1/3}$, $\log X/\log z\to\infty$, so the count on any subinterval is its length times $(c_0+o(1))/\log z$ plus $O(X^{1/3})$. Partial summation gives (8) uniformly. See [Ford, Sieve Methods, Theorem 3.6](https://ford126.web.illinois.edu/sieve2023.pdf#page=38). Alternatively the zero-start calculation of XI works after removal of $m$.

Only first and second moments of the prime counts are required. By (8) the variance in either auxiliary range is $O(\ell)+o(\ell^2)$, sufficient for the fixed slack in $k$. The same-block and prime-square estimates cost $o(1)$ as before. On the fixed band $(t^\alpha,t^{1/5}]$ use (8) for pairs and singles and take the limits in the preceding order. This proves negligible cost of bad $e$ on the harmonic measure. Since $h_e=t/e+O(1)$ and $t/e>L^{w_1}$ on $\mathcal E$, it proves the claim for the *actual* incidences at any start satisfying (R). We require no upper bound on the number of extra primes at the discarded slots.

## 7. From counts to genuine labels

Take $\mathcal H$ from $D_i\in J_t$ by inverting the endpoints, with no roughness restriction. By §6 it suffices to count rows with good $e=s_i$. The defining advantage of choosing $e$ equal to the full label is that **every** prime below $t$ is absent from the quotient $(n+i)/e$. This includes the primes of $e$. Count the larger set of all good incidences surviving this test through $Z=\lfloor Q_0^{1/3}\rfloor$.

Here is the elementary upper sieve in this specific application. Set $G=\sum_{m\le Z}\mu^2(m)/\varphi(m)$ and
$$
 \lambda_d=\frac{\mu(d)d}{G\varphi(d)}
       \sum_{\substack{l\le Z/d\\(l,d)=1}}\frac{\mu^2(l)}{\varphi(l)}
             \quad(1\le d\le Z).
$$
Then $\lambda_1=1$ and $|\lambda_d|\le1$ by including all products of a summand's $l$ with divisors of the squarefree $d$. Moreover
$\sum_{d\le Z,\ j\mid d}\lambda_d/d=\mu(j)/(G\varphi(j))$
by inversion on multiples. Expanding $\gcd(d,d')$ as a totient sum gives
$\sum_{d,d'\le Z}\lambda_d\lambda_{d'}/[d,d']=1/G$.
Also $G\ge\sum_{m\le Z}1/m$ by grouping reciprocals by their squarefree radicals, since all integers of radical $r$ have reciprocal sum $1/\varphi(r)$.

The square of the divisor sum of the $\lambda_d$ on the quotient is one on survivors and nonnegative elsewhere. By (5) the required count is thus at most
$$
 \sum_{d,d'\le Z}\lambda_d\lambda_{d'}N([d,d'])
 \le t A/G+O(tZ^2\exp(-.003\ell^2)).
$$
The remainder is $o(t)$. The harmonic mass $A$ is at most $|J_t|+o(1)$ by comparison with an integral. Combining with the actual-row deletion in §6 proves (1), for instance with $C_0=4/\eta$. For the limiting density claim use the bound on open intervals and then outer regularity. Small open neighborhoods of zero also cover mass approaching zero from below. This proves Theorem A.

## 8. The direction of the weighted estimate

Take $\mathcal H=\mathcal E$ in (5). Work first on the good incidences. Their mass $N(1)$ is asymptotic to $t c_0(w_2-w_1)/B$ by §6. For the distinct prime count in $(z,e^v]$ of the quotient, its first two falling moments are obtained by summing $N(q)/N(1)$ and $N(qq')/N(1)$ over primes and ordered distinct pairs. These products are below $Q_0$. Formula (5) has a reciprocal factor in its error, so the accumulated absolute errors are $o(1)$ even in the second moment. The mean is $\mu+o(1)$ and the variance is $\mu+o(1)$ for $\mu=\sum_{z<q\le e^v}1/q=\log(v/(B\ell))+o(1)$. Chebyshev gives the equivalent.

To exclude primes already in $e$, the expected number shared by $e$ and the quotient on **all** these incidences is $o(1)$. Indeed for each $q$ remove $q$ from $e$. The count contributed is bounded by
$$
             \sum_{\substack{e\in\mathcal E\\q\mid e}}(t/(eq)+1).
$$
The first part summed over $q$ is $O(t\sum_{q>z}1/q^2)$ by (8). For the second part bound $\#\{e\in\mathcal E:q\mid e\}\le t/(qL^{w_1})$. The total is $O(t\mu/L^{w_1})=o(t)$. Removing bad incidences costs only $o(1)$ in probability, which proves Theorem B. This step asserts no second moment on the untrimmed population.

Write $r_d=n\bmod d$ and $m_d=\lfloor n/d\rfloor$. For the application, XI uses $Y=e^u$, $Y^a<t/d\le Y^b$, $0<a<b<1$, with $P^-(d)>Y$. Write $e=dr$ for a projected witness, $r$ supported on $(z,\sqrt{h_d}]$ and in the specified terminal interval after multiplication by $d$. The pair $(e,i)$ determines $d$ as the part above $Y$, hence determines $r$ and $j=(n+i)/d-m_d$. There is no multiplicity of proofs of one such pair. Choose $v=\min(10^{-5}\ell^2,au/3)$. It satisfies $v/\ell\to\infty$ and $e^v<\sqrt{h_d}$ uniformly. Every extra prime in that range contributes to $K_{\rm in}$ and $K$. The total number of incidences is $O(t)$. For any fixed $k_0$ those with fewer than $k_0$ such primes are $o(t)$ and the rest cost at most $O(t q_0^{k_0})$. Let $k_0$ tend to infinity. This proves (4). It also gives the same conclusion before a squarefree cut.

Here is an additional statement about the full unselected incidence population. For $v/\ell\to\infty$ in the indicated range and fixed $0<\epsilon<1$, take the log-prime band $[\epsilon v,v]$. Its limiting count on good incidences has first and second factorial moments $\log(1/\epsilon)$ and $\log^2(1/\epsilon)$. More generally for any fixed $r$ with $rv\le\eta\ell^2$ the same calculation applies to order $r$. If $v=o(\ell^2)$ the band process converges to Poisson in disjoint fixed relative log bands by the mixed factorial moments, since assigning distinct primes to disjoint bands produces products still below $Q_0$ at each fixed order eventually and the Poisson law is moment determinate. First pass to convergence in law on good incidences. The discarded mass and probability of sharing a prime vanish, giving convergence in law on the full population. A selected subfamily may bias the limiting process. Only vanishing exceptions transfer automatically to every subfamily of positive relative mass.

## 9. What disappears and what survives

### Density and stability at the new scale

Under (R), for every $0\le w=o(\ell^2)$,
$$
       f/t=\Pr(D_I<-w)+o(1)=\Pr(D_I\le w)+o(1). \tag{9}
$$
Every label above $t$ is unique. The remaining distinct labels cost at most $t\Pr(0\le D_I\le w')+t e^{-w'}$ with $w'=\max(w,\ell)$, by counting integers. Apply (2). Even when the density does not converge, it is stable up to $o(1)$ under **arbitrary simultaneous reassignment** through $\exp(o(\ell^2))$, and changes at an additional set of primes of reciprocal mass $o(1)$, with any changes of higher powers. Indeed (R) is preserved. The first-power log at the low primes has expectation $o(\ell^2)$ in each table, by counting progressions. Additional changed primes cost $o(1)$ in probability by a union bound including $\pi(t)/t$. Higher powers through $t$ cost bounded mean log, while the first power above $t$ at each prime costs at most one row. Hence the deficit changes by $o_{\mathbb P}(\ell^2)$ and (2) implies the signs agree off $o(t)$ rows. In particular all these modifications preserve collapse if it occurs.

Any choice of $u$ satisfying the XI hypothesis $D_I=o_{\mathbb P}(u)$ under (R) must have $u/\ell^2\to\infty$. A bounded ratio on a subsequence would force $D_I=o_{\mathbb P}(\ell^2)$ there, contradicting (2) by a slow diagonal choice. In (4) on such grids one may therefore take $v=10^{-5}\ell^2$. For any positive linear subpopulation of proofs, $K_{\rm in}\ge(1-o_{\mathbb P}(1))\log\ell$.

### An explicit sparse set carrying essentially every old proof

Under (R), take the full $\mathcal E$ in Theorem B and $\mu=\log(v/(B\ell))\to\infty$. Let $N_i$ count distinct primes in $(L^B,e^v]$ dividing $n+i$. Under the uniform incidence law,
$$
                         N_i/\mu\longrightarrow 2
                    \quad\text{in probability}. \tag{10}
$$
Indeed the count in $e$ itself has mean $(1+o(1))\mu$ and variance $O(\mu)+o(\mu^2)$ on the harmonic measure by (8) for one and two primes. The same convergence in probability holds for the actual incidence measure by rounding. The remaining count is supplied by Theorem B. No independence of the two counts is used.

In contrast, put $\kappa=2\log 2-1$. For any fixed $0<\epsilon<\kappa$, a set defined by $N_i\ge (2-\delta)\mu$, with fixed sufficiently small $\delta>0$, has size at most
$$
                t\exp(-(\kappa-\epsilon)\mu) . \tag{11}
$$
For a uniform row take $j=\lfloor(1-\delta)\mu\rfloor$. The expectation of $\binom{N_i}j$ is at most $(\mu+o(1))^j/j!+e^{jv}/t$ by counting the products. Here $jv=o(L)$. Divide by $\binom{\lceil(2-\delta)\mu\rceil}j$ and apply Stirling. The rate is $(2-\delta)\log(2-\delta)-(2-\delta)+1$, which gives (11).

These rows contain all but $o(t)$ terminal pairs. On the XI grids take $v=\min(10^{-5}\ell^2,au/3)$ and test the **same band on the child index** $j$ using $m_d+j$. This is the same count since the primes of $d$ exceed $Y$. The argument for (11) on the child needs $j' v=o(u)$ for moment order $j'\asymp\mu$. To guarantee this even on slowly growing grids, use instead
$$
        v=\min(10^{-5}\ell^2,\sqrt{u\ell}).
$$
Then $v/\ell\to\infty$, $v<au/3$ eventually and $\mu v=o(u)$ since $\log x/\sqrt x\to0$ for $x=u/\ell$. The loss compared to the first choice is unnecessary if $u\gg\ell^2\log\ell$ with ratio tending to infinity. On every admissible grid $u/\ell^2\to\infty$, one may also take $v=\min(10^{-5}\ell^2,u/(\log\ell)^2)$, giving $\mu\sim\log\ell$.

Summing (11) over children, at most $O(t\exp(-(\kappa-\epsilon)\mu))$ slots contain all but $o(t)$ proofs, even before the low-prime mark. It follows that outside $o(t)$ proofs, the same child slot has at least $\exp((\kappa-2\epsilon)\mu)$ proofs of the selected family, by charging the smaller multiplicities there. This holds for each selected family, and is substantive when the selected mass is linear. **The old positive supply is itself forced to concentrate.** In particular on any admissible grid with (R), the full terminal proof family can occupy only $o(t)$ slots. This is compatible with positive density of other large projected values.

A related conclusion holds for the *outer* rough directions alone whenever $u=o(\ell^2)$ with $u/\ell\to\infty$. Take $z=e^u$ and replace $w_1\ell,w_2\ell$ by $au,bu$ in Theorem B. Equations (5) and (8) apply unchanged with harmonic mass $c_0(b-a)+o(1)$, and the shared-prime rounding error is now $O(t\log(v/u)e^{-au})=o(t)$. With $v=10^{-5}\ell^2$, the same argument on the parent gives $|U|=o(t)$ while $J\sim c_0(b-a)t$, where $U$ is the union of parent rows hit by those directions and $J$ counts their incidences. This conclusion requires (R) alone.

### Hostile cases

The near-linear control of XI Part IV violates (R) by taking the intercept $n/1$. It can have high density while witnesses concentrate. The independently randomized CRT control in the handoff can satisfy (R) with positive density and vanishing weighted mass, as (4) requires. Neither control has been discarded because of its density. In particular the high-density example does not establish that every sparse set of proofs represents a collapse. The distinction is between the number of proofs, their support, and the support of **all** large labels.


## 10. Direct affine exclusion at full cutoff

We give the qualitative argument needed here so that (3) and its consequences for collapse can be checked without assuming the full strength of X. This section adapts the bounded-multiplicity argument of X Propagation §9. We only use a comparison of radical products. In this section $a,b$ refer to the rational in (R). Let $F(i)=a+bi$, primitive, $1\le b=t^{o(1)}$, $|a|\le t^{1+o(1)}$. Omit a possible zero of $F$ and call the two tables the reference $|F(i)|$ and target $n+i$. Ignore primes dividing $b$ in the reference. Suppose collapse holds. For every fixed $C>1$ the probability that $s_I>t/C$ is $o(1)$ by spacing. A contradiction will follow if (R) fails.

### A two-root estimate

Write $P_i,Q_i$ for the respective radicals at primes $p<t$ after cancelling their common part from both. For any fixed $\delta,\lambda>0$ and $0\le v\le1$,
$$
 \Pr(P_I Q_I\le t^{1-\delta},\ |\log(P_I/Q_I)|\le v L,\
                  P^+(P_I Q_I)>t^\lambda)
                   \ll_{\delta,\lambda} v+1/L . \tag{12}
$$
For a prescribed pair each prime in $P_iQ_i$ fixes one root. At every unprescribed prime $3\le p\le t^\xi$ with two distinct roots forbid both. At an unprescribed slope divisor in that range forbid the one target root. Take $\xi<\min(\lambda,\delta/40)$ and put $g(p)=2/p$ or $1/p$ respectively, omitting primes with identical roots. Counting on the prescribed progression gives a probability bounded by
$$
 \frac{O(1)}{P_i Q_i}
     \prod_{\text{forbidden }p}(1-g(p))
           +O(t^{-1+\delta/2}\log^2 t).
$$
Indeed use the upper sieve of §7 on the indicated primes with these densities, weights $w(p)=g(p)/(1-g(p))$ extended multiplicatively on squarefree products, and level for the squared weights $D=t^{\delta/4}$. In the formula for $\lambda_d$ replace $1/\varphi(l)$ by $w(l)$ and $d/\varphi(d)$ by $w(d)/g(d)$, restricting all variables to these squarefree products. As before $|\lambda_d|\le1$, and use $1/g((d,d'))=\sum_{j\mid(d,d')}1/w(j)$ in the quadratic form. The normalizer $\sum_{d\le D}w(d)$ is at least half the full product since the normalized mean log is $\sum g(p)\log p\le2\xi L+O(1)$. Rounding per pair of weights costs at most $2^{\omega(d)}2^{\omega(d')}$ before division by $t$ and $\sum_{d\le D}2^{\omega(d)}\le D(1+\log D)$.

There are $O(t^{1-\delta}(1+L))$ prescribed pairs by summing the divisor function. In the main term single out one prime $>t^\lambda$ on either side. Given the remaining factors its log is in an interval of length $2vL$, costing $O_\lambda(v+1/L)$ in reciprocal sum by the prime number upper bound on dyadic blocks. Summing freely over all remaining factors costs a bounded multiplier. Each small two-root prime gives $(1-2/p)+1/p+1/p=1$. Agreeing primes cannot occur in the cancelled pair. Each small slope divisor contributes $(1-1/p)+1/p=1$. The factor at 2 is bounded outright. Primes above $t^\xi$ cost $O_\xi(1)$ by Mertens. This proves (12), with the product in the probability bound understood to include the corresponding one-root factors.

### Common factors force agreement at smaller positive exponents

If (R) fails, along a subsequence there is a fixed band $(t^l,t^r]$ of agreement of reciprocal mass bounded below, and a fixed integer $k$ such that
$$
                  1/2<kl<kr<1 .
$$
Indeed the limiting measure on the fixed positive exponent range is dominated by $dx/x$ and has a support point other than $1/2$ or 1. For a point $x<1/2$ take $k=\lfloor1/(2x)\rfloor+1$, and above $1/2$ take 1. Use all products $d$ of $k$ distinct agreeing primes there. Their reciprocal sum is bounded above and bounded away from zero. Every nonzero reference row belongs to $O_l(1)$ grids since $d\mid F(i)$ and $|F(i)|\le t^{1+o(1)}$.

Give mass $1/t$ to each grid slot and put $b_d=\log h_d/L$. Let $T_d$ be the log of the child radical below $h_d$ divided by $L$. Its mean on a grid is $b_d+O(1/L)$ by counting first powers. A possible reference zero contributes $O(1/L)$ in total to the integral of $T_d$, since the log of the product of primes below $h_d$ is $O(h_d)$ and $\sum h_d=O(t)$. Off that zero the integral of $T_d^2$ is bounded. Indeed these primes are all below $2t^{1-kl}$, and the square of the corresponding parent log divided by $L^2$ has bounded expectation by pair counting since $2(1-kl)<1$. Use bounded grid multiplicity. Also $s_i$ contains $d$ times the child radical, including when primes repeat. Consequently outside $o(1)$ slot mass $T_d\le b_d+o(1)$ by collapse, and the positive excess integrates to $o(1)$ by Cauchy. The mean identity gives the same for negative excess. Thus the full target radical has normalized log tending to 1 in slot probability, since repeated primes of $d$ in a child cost at most $\sum_{p\mid d}(1/p+1/h_d)=o(1)$ and the upper tail is negligible.

The reference radical below $t$ has normalized log tending to 1 on ordinary rows, hence also on these slots. It is bounded above by $1+o(1)$ off zero and its mean tends to 1 by the prime sums, with loss at most $\log b/L+o(1)$ from slope divisors. The zero affects the mean by $O(1/L)$. The two radicals share $d$. Thus $\log(P_i/Q_i)/L$ tends to zero in slot probability, and $P_i Q_i\le t^{1-\delta}$ for some fixed $\delta>0$ outside negligible mass, using $2kl>1$. By (12), first at fixed $v$ and then as $v$ tends to zero, a mismatched prime above $t^\lambda$ hits either side on only $o(1)$ slot mass for each fixed $\lambda>0$.

Fix $0<u_0<\min(l/3,(1-kr)/3,.01)$. Every mismatched prime in $(t^\lambda,t^{u_0}]$ on the reference has $t/(dq)+O(1)$ hits on each $d$-grid, with uniform relative error tending to zero. Their multiplicity on any nonzero reference row per grid is $O_\lambda(1)$, and counting the zero separately costs $O(t^{kr+u_0-1})$. Thus for every fixed $0<\lambda<u_0$ their reciprocal mass tends to zero. By diagonal choice there is $z_0\to\infty$ with $\log z_0=o(L)$ such that every mismatch in $(z_0,t^{u_0}]$ together costs $o(1)$ in reciprocal mass. Slope divisors on fixed positive bands are absent eventually and can be included in this diagonal choice.

### A radical comparison on shorter grids

Fix an integer $j$ and a small fixed interval in $(.2u_0,.4u_0)$ about $(1-.65u_0)/j$, choosing $j$ to make this possible. Make the interval narrow enough that every product $d'$ of $j$ distinct primes in it is between $t^{1-.75u_0}$ and $t^{1-.55u_0}$. Use only agreeing primes. Their products have a positive reciprocal mass bounded away from zero. Use the full grids of these $d'$ in the parent, restricted to a common segment of length $\gg t$ on which $|F(i)|>t/10$. Such a segment exists by the slope bound $b\ge1$. Each subgrid has length $\gg t^{.55u_0}$, with step $d'$ and bounded parent multiplicity.

On any such subgrid compare the two radical products through $z_0$, omitting slope primes on both sides. The probability that the target product is at least the reference product is $\ge1/2-o(1)$ uniformly. Here are details. Only mismatched primes matter, each with two distinct roots since the step is invertible. Compare their complete hit pattern to the independent model with probabilities $1/p,1/p,1-2/p$. Let $h$ be the subgrid length. In both laws the log of the product of hit primes has mean $O(\log z_0)+O(z_0\log z_0/h)=o(\log h)$, so restrict to hit products $m\le h^{1/5}$. For each prescribed pattern of product $m$, impose its roots and forbid both roots at all remaining mismatch primes. A missed 2 when 2 is mismatched is impossible. The dimension-two fundamental lemma (Ford, Theorem 3.6) at level $h^{1/5}$ gives its probability as the model mass times $1+o(1)$ plus $O(h^{-4/5}\log h)$ by summing $2^{\omega(d)}$ rounding errors. The sieve dimension bound follows directly from the product over all odd primes, and $\log h/\log z_0\to\infty$. There are $O(h^{1/5}\log h)$ patterns by the same divisor sum. Total variation tends to zero. Interchanging the two signs in the model proves the comparison.

On these grids $|F(i)|/d'\le t^{u_0}$ eventually. Reference hits in the mismatches above $z_0$ cost $o(t)$ rows, hence $o(t)$ slots. The factor by which $|F(i)|$ exceeds its full radical is bounded by a fixed constant on all but an arbitrarily small fraction of rows. Indeed powers $p^k\le t,\ k\ge2$ have bounded total expected extra log, while larger powers of primes $\le\sqrt t$ touch $O(\sqrt t)$ rows. For primes above $\sqrt t$ with a square dividing the nonzero reference, $p\le t^{1/2+o(1)}$ and at most one row per prime is affected. Choose the constant sufficiently large using bounded multiplicity. Thus on $\gg t$ distinct rows the target radical dominates the reference radical, which is at least $t/C$ for some fixed $C$. This contradicts collapse by spacing, proving (R).


## 11. A different supply with no exchanges up to a new cutoff

We next produce actual marked proofs which avoid the source of repetition just identified. This requires changing the terminal family. It does **not** assert that all repetition is gone.

**Theorem C.** Assume (R), fix $0<a<b<1$ and any fixed $C>1$, and take $L^{7/10}\le u=o(L)$. As in XI let $Y=e^u$, $H_d=t/d$, $Y^a<H_d\le Y^b$, $P^-(d)>Y$. There is a constant $c=c(C)>0$ such that with
$$
     w=c\ell^2,\qquad Z=e^w
$$
there are $\gg_{a,b,C} t$ different pairs $(e,i)$ with
$$
 \begin{gathered}
    e=dr,\quad H_d/Z^{1/2}\le r<H_d/Z^{1/4},
      \quad P^-(r)>Z,\quad P^+(r)\le\sqrt{h_d},\qquad e\mid n+i,\\
    \text{exactly one distinct prime in }(Z^{3/4},Z^C]
       \text{ divides }(n+i)/e,\quad
       \text{and that prime lies in }(Z^{3/4},Z].
 \end{gathered} \tag{13}
$$
One may take squarefree $e$. In particular, writing $i=dj-r_d$,
$$
             S_{\sqrt{h_d}}(m_d+j)> H_d Z^{1/4},
                  \qquad s_i> t Z^{1/4}. \tag{14}
$$
Here $S_x$ keeps all powers of primes through $x$. If two such proofs at the same parent row have different denominators $e,e'$, **both** $e/(e,e')$ and $e'/(e,e')$ have a prime factor above $Z^C$. Thus the result survives removal of every proof with even one unused prime in $(Z,Z^C]$, and no alternate denominator can be obtained just by exchanging primes through $Z^C$. The constant $c$ may decrease when $C$ increases. The result does not allow $C$ to diverge at fixed $c$.

**Proof.** Start with the product conditions in the first line of (13). They are a restriction of the parent family $t/Z^{1/2}\le e<t/Z^{1/4}$ rough through $Z$. The decomposition $e=dr$ is unique since $d$ is exactly the part above $Y$. The harmonic mass of the restriction tends to
$$
                   A_* = c_0^2(b-a)(1-\log 2)/4>0 . \tag{15}
$$
For clarity, the outer harmonic sum is $c_0(b-a)+o(1)$ by the rough count used in (8). Given $d$, the cofactor sum without the largest-prime test tends uniformly to $c_0/4$. At most one prime $p>\sqrt{h_d}$ can divide $r$. Up to $H_d^{1-\nu}$, for any fixed small $\nu>0$, removal of this prime gives harmonic mass $(c_0/4+o(1))/p$ since $w=o(\log H_d)$ uniformly. The sum of reciprocals is $\log(2(1-\nu))+o(1)$. Above that cutoff fix $m=r/p\le H_d^\nu$. The reciprocal sum over possible $p$ is $O(w/\log H_d)$, and the harmonic mass of such rough $m$ is $O(1+\nu\log H_d/w)$. For the latter bound use the upper sieve with cutoff $\min(Z,x^{1/10})$ on dyadic blocks of size $x\ge Z$ and include 1 separately. Let $\nu\downarrow0$. This proves (15). Bad $e$ have harmonic mass $o(1)$ by the second part of §6 with $\log z=w$ in place of $B\ell$, which applies to the unrestricted parent interval since $w\ll\ell^2$ and $Z$ lies below the auxiliary blocks.

The decisive point is that (5) continues to hold on the restricted good family. In its proof every deleted auxiliary prime, including $p$ in $\mathcal P$, is above $Z$ and below $\sqrt{h_d}$ for every admissible $d$, since $u\ge L^{7/10}$. Hence $d$ is read from the retained $c$ of §2 alone (here the letter $c$ for the retained integer is unrelated to the constant in $w$). The grid test and largest-prime test on its remaining cofactor are conditions on that integer. The possible $pS$ interval is still exactly the parent interval divided by that integer. Neither the grouping nor the sampling probability changes. We may and do take the scale constant sufficiently small that $Z\le Q_0$.

Let $B_0=(Z^{3/4},Z]$ and $B_1=(Z^{3/4},Z^C]$ denote prime sets. Count a distinguished residual hit in $B_0$ and exclude every other distinct residual hit in $B_1$. Use the odd Bonferroni truncation $m$ on the other hits. At a slot with $h$ other hits the polynomial $\sum_{j=0}^m(-1)^j\binom hj$ is a lower bound for $1_{h=0}$, including for $h=0$. Choose $m$ odd, depending only on $C$, so that
$$
          \sum_{j=0}^m\frac{(-\log(4C/3))^j}{j!}
                         >\tfrac12\exp(-\log(4C/3)).
$$
Choose $c$ with $(m+1)Cc<\eta$. Then every product of tested primes is below $Q_0$. Apply (5) to each distinct product. The summed remainder is $o(t)$ since the reciprocal sums are bounded at fixed $C,m$. The main term, divided by $t$, tends to
$$
          A_*\log(4/3)\sum_{j=0}^m\frac{(-\log(4C/3))^j}{j!}>0 .
$$
This follows by the reciprocal prime sums, with repeated draws costing $o(1)$. No distinguished choice remains on exact survivors. Nonsquarefree $e$ cost $o(t)$ even among all parent incidences, by (8) for squares up to $t^{2/5}$ and the bound $O((1+w)\sum_{p>t^{1/5}}p^{-2})$ for the remaining harmonic mass. Rounding is relatively negligible since $t/e\ge Z^{1/4}$.

The distinguished prime times $r$ divides the actual quotient, giving (14). For two survivors, $e'\nmid e$ and $e\nmid e'$ because distinct comparable multiples would differ by a factor exceeding $Z$ whereas the interval ratio is $Z^{1/4}$. Every prime dividing $e'/(e,e')$ exceeds $Z$ and divides $(n+i)/e$. It must exceed $Z^C$ by the residual condition. Interchange the roles to finish. This proves the stronger assertion that *all* prime factors on the two exchanged sides exceed $Z^C$.

### The residual problem

On a normalized collapse choose $u$ as in Theorem C with $D_I=o_{\mathbb P}(u)$, possible by slowing the growth of $L/u$ if $D_I=o_{\mathbb P}(L)$. The XI outer overlap is then $o(t)$. Indeed $\log S_Y(n+I)/u$ has limit the sum of the points of a Poisson process of intensity $dx/x$ on $(0,1]$ by fixed factorial moments above each fixed log fraction and the small-prime first moment below, with powers controlled as in §9. This sum has density $c_0$ on $(0,1)$ as recalled in the linked XI note. Thus $d=s_I/S_Y(n+I)$ lies in the outer band on $(c_0(b-a)+o(1))t$ rows, matching total incidence up to $o(t)$. Inside one child the remaining exchanges in (13) have both sides supported in
$$
                             (Z^C,\sqrt{h_d}].
$$
They may still be numerous. For example, an independent bound saying that a positive fraction of the proofs in (13) have at most a fixed number of alternatives **in that same child slot** would finish this branch. Indeed the resulting linear number of slots gives a linear number of parent rows after the outer excess is deducted, and all parent labels there are unique by (14). This is a sufficient condition, not an estimate obtained here. On a general collapse the outer normalization need not be assumed for the parent form of (13), and a bound on alternatives at the whole parent row would suffice directly.


### Finite check on the remaining alternatives

Take $Z=4$, $C=2$, $d=10007$, $H_d=h_d=650$, $t=6504550$, $n=222705840$, $i=320169$ and $j=32$. The outer inequalities hold, for example, with $Y=2000$, $a=.8$, $b=.9$. Now $(n+i)/d=3\cdot17\cdot19\cdot23$. Both $r=17\cdot23$ and $r'=19\cdot23$ meet the first line of (13), and the sole distinguished prime in each quotient is 3. Both satisfy the absolute thresholds in (14). The exchanged primes 17 and 19 exceed $Z^C=16$. This finite illustration tests the arithmetic conditions, with $Z$ chosen directly. It is not an asymptotic family or an instance of the asymptotic scale choice for $c$.

The new estimates distinguish arbitrary starts satisfying (R) from the separate collapse assumption. They force an obstruction for the original witnesses and give a different positive supply. A lower bound for the number of distinct rows in (13) remains missing.
