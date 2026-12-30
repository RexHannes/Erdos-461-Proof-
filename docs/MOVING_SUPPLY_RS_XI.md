# Moving quotient grids and the cost of concentrating witnesses

**Erdős #461 · Rising Sea XI · 30 December 2026 · Research note for review**

We obtain an averaged divisibility estimate on adaptive subpower quotient grids with the actual common integer start. It applies to products of unboundedly many primes, and to any list of $t^{o(1)}$ tests. One consequence is a positive incidence supply above an absolute square-root projection threshold on the same scales on which outer overlap can vanish. An incidence can have many different proofs at one slot. The remaining distinction is stated in (I) below. No solution of #461 or priority claim is intended.

## Hypothesis and notation

Take $n\ge0$ integral, $t\to\infty$, $s_i=\prod_{p<t}p^{v_p(n+i)}$ for $1\le i\le t$, and $f=\#\{s_i\}$. Let $I$ be a uniform parent position. For $d\ge1$ let $m_d=\lfloor n/d\rfloor$, $r_d=n-dm_d$, $H_d=t/d$, $I_d=\{1\le i\le t:d\mid n+i\}$ and $h_d=|I_d|=H_d+O(1)$. Child indices are $j=1,\ldots,h_d$, corresponding to $i=dj-r_d$. Write $L=\log t$, $\ell=\log L$, $P^-(1)=+\infty$, $P^+(1)=1$.

Assume the following rational exclusion for every fixed $\alpha>0$ and every varying reduced $a'/b'$ with $1\le b'=t^{o(1)}$ and $|a'|\le t^{1+o(1)}$,
$$
                 \sum_{\substack{t^\alpha<p<t\\p\mid b'n-a'}}1/p=o(1). \tag{R}
$$
All estimates here take (R) explicitly as a hypothesis. The affine propagation argument in the longer X manuscript is a separate proposed justification under collapse. The [previous branch note](COMMON_QUOTIENTS_RS_X.md) concerns fixed polylogarithmic lengths.

## Harmonic counts and overlap

Use $u/\ell\to\infty$, $u=o(L)$, $Y=e^u$, $0<a<b<1$. Take $\mathcal D$ to consist of all $d$ with $Y^a<H_d\le Y^b$ and $P^-(d)>Y$. Put $J=\sum h_d$, $U=\bigcup I_d$. We have $J/t\to c_0(b-a)$ where $c_0=e^{-\gamma_{\rm E}}$. Indeed the harmonic sum of the directions has this limit by the dimension-one fundamental lemma of sieve theory and Mertens. On each dyadic interval of size $X$ the rough count on any subinterval is its length times $(c_0+o(1))/u$ plus $O(X^{1/3})$, using level $X^{1/3}$, since $\log X/u\to\infty$. Sum by partial summation and absorb $O(1)$ per direction. The same argument works at any smaller ambient length whose log dominates the log cutoff. We use also the crude upper sieve on shorter intervals, obtained for $[1,x]$ by replacing the cutoff by $\min(Y,x^{1/10})$ and using the upper sieve at level $x^{1/3}$. For sieve background see [Ford, Theorem 3.6](https://ford126.web.illinois.edu/sieve2023.pdf#page=38).

Suppose in addition
$$
                        \log(t/s_I)=o_{\mathbb P}(u). \tag{A}
$$
For $S_y(x)=\prod_{p\le y}p^{v_p(x)}$, the law of $\log S_Y(n+I)/u$ tends to that of $T$, the sum of a Poisson process of intensity $dx/x$ on $(0,1]$. For every fixed positive truncation in log coordinates, mixed factorial moments of fixed order $k$ on disjoint bands have rounding $O_k(Y^k/t)=o(1)$, with independent Poisson limits by Mertens. Omitted first powers below $Y^\epsilon$ have scaled mean $\le\epsilon+o(1)$. Higher powers up to $t$ have bounded unscaled mean log and the first larger power costs one row per prime. This proves the claim. The density of $T$ is $c_0$ on $(0,1)$ and is continuous there. Indeed its Laplace transform $\phi(s)=\exp\int_0^1(e^{-sx}-1)dx/x$ implies $x\,dF(x)=(F(x)-F(x-1))dx$ for its distribution function $F$, with no atom at zero. The constant follows from $s\phi(s)\to e^{-\gamma_{\rm E}}$.

Under (A), $s_i/S_Y(n+i)$ lands in $\mathcal D$ on $(c_0(b-a)+o(1))t$ positions. These give separate slots, so $J-|U|=o(t)$. A label fixes membership in each grid and the child label obtained from dividing by $d$ and projecting to primes $<h_d$. Thus with $B_C(m,h)$ the number of distinct $S_{\sqrt h}(m+j)>h/C$, we have for $C>1$
$$
       \sum_d B_C(m_d,h_d)\le\sum_d f(m_d,h_d)\le f+J-|U|. \tag{I}
$$
Count a participating parent label once and charge each additional direction to a duplicated position. For a normalized collapse any $u$ dominating the absolute log deficit in probability works, provided $u/\ell\to\infty$, $u=o(L)$.

The rough harmonic mass and its restriction to primes through $\sqrt{h_d}$ in the theorem below follow by using ambient length $H_d$ and cutoff $L^B$. Before the restriction the mass tends to $c_*=c_0(w_2-w_1)/B$. At most one prime $q>\sqrt{h_d}$ can divide a qualifying $r<h_d$. For $q\le H_d^{1-\eta}$ remove that prime and use the same uniform harmonic calculation at $H_d/q$, obtaining removed mass $c_*\log(2(1-\eta))+o(1)$ for fixed small $\eta>0$. For larger $q$, fix the rough cofactor $m\le H_d^\eta$. The prime interval has log width $O(\ell)$, hence reciprocal sum $O(\ell/\log H_d)$. The harmonic mass of such $m$ is $O(1+\eta\log H_d/\ell)$ by the upper sieve summed from $L^B$ onwards, counting 1 separately. Let $\eta$ decrease to zero.

The proof below uses the elementary determinant and Fourier estimates (4) and (5) in the appendix. The appendix changes the dummy variables to $d,D$ for the abscissa and its block, and $H=t/D$.

## Divisor transfer

Here the objective is to count products right up to a polylogarithmic distance from the end of a moving quotient interval. The method removes the prime factors in order. The number of removals may grow without a fixed bound. To make this work one must first remove the exceptional lines **once for the whole calculation**. An unspecified $o(1)$ charge for each removal would not suffice.

Use the notation above, in particular $L=\log t$, $\ell=\log L$, $u/\ell\to\infty$, $u=o(L)$, $Y=e^u$, $H_d=t/d$, $0<a<b<1$, and
$$
 {\cal D}=\{d:Y^a<H_d\le Y^b,\ P^-(d)>Y\}.
$$
Assume (R). For definiteness use fixed
$$
              40<w_1<w_2<B .
$$
These deliberately generous margins make every error below summable. Use either $Z_d=\sqrt{h_d}$ or $Z_d=H_d$. Write
$$
 {\cal R}_d=\{H_d/L^{w_2}\le r<H_d/L^{w_1}:\
                    P^-(r)>L^B,\ P^+(r)\le Z_d\},
 \qquad B_d(j)=\sum_{r\in{\cal R}_d}1_{r\mid m_d+j}.
$$
Here $B_d(j)$ counts actual divisors, with $r$ allowed to have repeated prime factors. Let
$$
 \lambda_d=\sum_{r\in{\cal R}_d}1/r,\qquad
 \lambda_*=\frac{e^{-\gamma_{\rm E}}(w_2-w_1)}{B}
 \begin{cases}1-\log2& (Z_d=\sqrt{h_d}),\\ 1& (Z_d=H_d).\end{cases}
$$
The harmonic calculation above gives $\lambda_d=\lambda_*+o(1)$ uniformly.

**Theorem.** Let $\mathscr F$ be any family of $\exp(o(L))$ functions of absolute value at most one on $1\le j\le\lceil Y^b+1\rceil$. Then
$$
 \boxed{\displaystyle
 \sum_{d\in\mathcal D}\max_{g\in\mathscr F}
 \left|\sum_{j\le h_d} g(j)(B_d(j)-\lambda_d)\right|=o(t).} \tag{1}
$$
The family and the individual choices may use the entire table. No assumption on the decay of the density or the deficit is required. There is no fixed-order truncation of $r$.

## 1. Simultaneous removal of exceptional lines

Consider the entire set of points $(c,r_c)$, $1\le c\le t$, $r_c=n\bmod c$. For any threshold $M_0=t^{1-o(1)}$, all lines containing at least $M_0$ of these points can be listed together. There are at most $\binom t2/\binom{\lceil M_0\rceil}2=t^{o(1)}$ since a pair fixes a line. Each line has an equation
$$
 r=A/C+(v/w)c,\qquad (A,C)=(v,w)=1,\quad C,w>0,
$$
where $w,|v|\ll t/M_0$ by taking the two extreme abscissae and using distinct lattice points along the line, $C\mid w$, $|A|\le t^{1+o(1)}$. Indeed the extreme abscissae differ by at least $(\lceil M_0\rceil-1)w$ and the extreme ordinates differ by at least $(\lceil M_0\rceil-1)|v|$. Retain one copy of each intercept.

**Lemma.** Outside a set of $d\in\mathcal D$ of total length $o(t)$, **no** multiple $c\le t$ of $d$ gives a point on **any** of these lines.

Fix a small constant $\alpha>0$. Each prime $q>t^\alpha$ dividing $d$ divides $c$. Eventually $q\nmid w$ on every listed line, so $q\mid Cn-A$ for the corresponding intercept. For two different intercepts, a common such prime divides the nonzero cross-difference, of absolute value at most $t^{1+o(1)}$. Hence at most $O_\alpha(1)$ primes can be shared by a pair. The union of all shared primes has reciprocal mass $\le t^{-\alpha+o(1)}$. After deleting these primes the sets of agreement primes for the intercepts are pairwise disjoint. Write $\rho_j$ for their reciprocal masses over $t^\alpha<q<t$. By (R), $\max_j\rho_j=o(1)$, since a maximizing intercept would be an allowed varying rational. By disjointness $\sum_j\rho_j=O_\alpha(1)$, and therefore
$$
                         \sum_j\rho_j^2=o(1). \tag{2}
$$
One prime of agreement would not give (2). This is the reason to use two prime divisors of the *same* outer direction.

Here are the sieve details for passing from (2) to directions. Work uniformly on a dyadic block $X\le d<2X$ meeting $\mathcal D$, so $X=t^{1-o(1)}$. All costs below are in units of $X/u$. We use the upper sieve bound for the number of integers up to $x$ with least prime greater than $Y$, namely $O(x/(1+\min(\log x,\log Y)))$ for $x\ge2$. In particular the harmonic mass of these integers up to $t^\xi$ is $O(1+\xi L/u)$ by dyadic summation above $Y$ and the contribution of 1. This applies for any fixed $\xi>0$.

* Any occurrence of a shared prime costs $o(1)$ even by direct counting, since $u\,t^{-\alpha+o(1)}=o(1)$. A square of any prime above $t^\alpha$ costs $o(1)$ as well.
* Directions with largest prime above $t^{1-\nu}$ cost $O(\nu)+o(1)$ for fixed $0<\nu<1/4$, by first fixing the rough cofactor $m\le t^\nu$ and counting $O(X/(mL))$ primes. Enlarging endpoints by a constant has no effect.
* The total of $\sum_{p\mid d,\ p\le t^\alpha}\log p$ over the block is $O(\alpha L X/u)+O(X/u)$ by removing each prime and applying the rough upper sieve to the remaining cofactor. The contribution to the total log from higher powers, at all primes, is $O(X)$ by summing $\log p/p^k$ for $k\ge2$. Hence directions with at most one distinct prime above $t^\alpha$, after the preceding deletion of the largest primes, cost $O(\alpha/\nu)+o(1)$. They would have to find at least $\nu L/2$ log mass from these two other sources.
* To count pairs of distinct agreeing primes with $q q'\le t^{1-\xi}$, apply the upper sieve on the remaining rough cofactor. The cost is $O(\sum_j\rho_j^2)=o(1)$ at fixed $\xi>0$. Pairs with $q q'>t^{1-\xi}$ may be counted without agreement. Fix $m\le t^\xi$ rough. For each $q>t^\alpha$ the count of $q'>t^\alpha$ through $2X/(mq)$ is $O(X/(\alpha L m q))$ when nonempty. The cost after summation is $O_\alpha(\xi)+o(1)$.

First let $t$ tend to infinity with all three parameters fixed, then $\xi\downarrow0$, then $\alpha\downarrow0$, then $\nu\downarrow0$. The cost is $o(1)$. There are $O(u)$ blocks, each with $h_d\ll t/X$, giving the lemma. It holds for arbitrarily slow convergence in the affine exclusion. In particular the removed set costs $o(t)$ even if its multiples are used in many subsequent steps, provided the original statistic has bounded total mass per unit length there.

## 2. A quantitative estimate on the retained set

Call the remaining directions good. Let $c=ds$ with $d$ good, all primes of $s$ at most $Y$, and $c\le t$. Then $d$ can be recovered from $c$ by deleting all prime powers through $Y$. Suppose $X\le c<2X$, $H=t/X\le 2Y^b$, $P<p\le2P$ with
$$
                P\gg L^B,\qquad H/P\gg L^{w_1}.
$$
Allow arbitrary restrictions on $c$ and an interval of eligible primes depending on $c$. For any collection of $t^{o(1)}$ tests of the quotient index, including signs, prime endpoints and initial lengths, the total absolute discrepancy summed over these $c$ is
$$
 \sum_c\left|\sum_{j\le h_c}g_c(j)
                 \sum_{p\ {\rm eligible}}(1_{p\mid m_c+j}-1/p)\right|
                    \ll t L^{-14}. \tag{3}
$$
This is an **absolute** error, so no rough density divisor is needed.

For details, let $R=t^{o(1)}$ bound the number of groups with a common test, sign, prime subset and length, uniformly over all stages. Increase $R$ to at least $L^{30}$. Take $M_0=t/(R^3(10Y)^{20})$ in §1. It is $t^{1-o(1)}$. Groups with fewer than $X/R^2$ members cost $O(t/R)$ together by direct counting of prime hits. In any other group of size $M$ we have $M_0<M/\lceil 2P\rceil^{10}$, since $X\ge t/(2Y^b)$ and $P\le 2Y^b$. No line can contain more than this latter fraction on the retained set. Thus the determinant collision estimate (4) and the additive estimate (5) of the appendix apply directly to the whole group. By Cauchy the error per $MH$ is
$$
       O\!\left(\sqrt{\frac{L}{P\log P}+\frac{PL}{H}}\right)
                   \ll L^{-18}.
$$
Here the determinant argument is uniform for $M=t^{1-o(1)}$, $P=t^{o(1)}$. Summing proves (3). The choice of $R$ is made from the initial dictionary size and the list of possible parameter values, before any exceptional directions are discarded.

## 3. Telescoping the actual divisibility tests

We may drop nonsquarefree $r$ at a total cost $o(t)$ from both sides of (1). Their harmonic mass is at most
$$
 O\left((1+\log H_d)\sum_{q>L^B}q^{-2}\right)=o(1)
$$
by summing over prime squares. The number of hits of any one $r$ is at most $h_d/r+1\ll h_d/r$. This bound and $\lambda_d=O(1)$ also pay for all discarded outer $d$ **once**, before expansion.

Split complex tests into real and imaginary parts if needed. Choose the maximizing $g_d$ and sign on each retained $d$. For squarefree $r$ order the primes increasingly. Telescope the product of the indicators to the product of their means in that order. For the step at prime $p$, put $k=\prod_{q\mid r,\ q<p}q$ and $s=\prod_{q\mid r,\ q>p}q$. The signed summand for this step is exactly
$$
 \frac1k\sum_{\substack{1\le j\le h_d\\ s\mid m_d+j}} g_d(j)
                      (1_{p\mid m_d+j}-1/p). \tag{4}
$$
The sign has been included in $g_d$. Map to $c=ds$. The new index $j'$ runs through $1,\ldots,h_c$ and
$$
  j=s j'-(m_d\bmod s),\qquad m_d+j=s(m_c+j').
$$
Since $p\nmid s$, the prime test is now $p\mid m_c+j'$. The transformed function is from a dictionary of at most $|\mathscr F|(2Y)^{O(1)}$ possibilities, including index maps, signs, lengths and the possible prime interval endpoints. Extend functions by zero as needed. It is important that after fixing $k$ and $c$, **both** $d$ and $s$ are known, and all the conditions on $p$ reduce to one interval or the empty set. In fact one imposes the order $P^+(k)<p<P^-(s)$, the two length bounds on $kps$, the prime bounds and the chosen dyadic block. One first rejects inadmissible $k,s$.

For each fixed $k$ apply (3) on dyadic blocks of $c,p$. In every nonempty pair $H/P\ge H_d/(sp)>k L^{w_1}$ and $P\gg L^B$. There are $O(L^2)$ pairs of blocks. Finally $\sum_{k\le Y}1/k=O(L)$, so (4) has total error $O(tL^{-11})$ on the retained set. There is no extra factor for the order because $k,s,p$ specify one and only one step. This proves (1). The proof has retained the true residue shifts, including when $s=1$. It does not assume independence of the primes in an individual quotient.

## 4. Arbitrarily slow concentration and the exact cost of a mask

Take the projected choice of $Z_d$. Use $z=L^\sigma$, $0<\sigma<1$, and
$W_d(j)=1_{\{S_z(m_d+j)\ge L^{w_2+\delta}\}}$ with fixed $\delta>0$. The number of possible functions $W_d$ is $\exp(o(L))$ by the capped low-prime count. Denote $M_{d,j}=W_d(j) B_d(j)$ and $M=\sum M_{d,j}$. These count factorizations proving a large projection at the child slot. Each certifies an actual projected child value at least $H_d L^\delta$ and an actual parent label at least $t L^\delta$. By the Poisson calculation above with $\log h_d/\log z\to\infty$, the mean of $W_d$ tends uniformly to $\kappa=\Pr(T>(w_2+\delta)/\sigma)>0$. The tail is positive by counting points near 1. Indeed $r S_z(m_d+j)$ divides the square-root projection for every counted witness. This value is above $h_d$ and cannot occur twice in that child. Only the count of proofs can repeat at one slot. Consequently $M=(\lambda_*\kappa+o(1))J$.

Let $\mathscr A$ be any collection of $\exp(o(L))$ subsets of the common index interval. Each direction may choose separately one of these masks $A_d$. From (1) applied to products of the two dictionaries,
$$
 \boxed{\displaystyle
 \sum_d \left|\sum_{j\in A_d,\ j\le h_d} M_{d,j}
          -\lambda_*\sum_{j\in A_d,\ j\le h_d}W_d(j)\right|=o(t).} \tag{5}
$$
In particular if the masks occupy $o(t)$ slots in total, they capture only $o(t)$ witnesses, **at any rate of sparsity**. A one-prime removal would leave an extra divisor weight in place of $\lambda_*$.

Sample $d$ with probability $h_d/J$. All information is in natural units. Define $F_d$ to be the set of indices with projected child label above $H_d L^{\delta/2}$. The statements remain valid with $F_d$ just the support of $M_{d,j}$.

1. If $\mathbb E(|F_d|/h_d)\to0$, the entropy of the random subset $F_d$ is $\gg L$. Otherwise along some subsequence Markov applied to $-\log\Pr(F_d)$ gives a dictionary of $\exp(o(L))$ carrying probability $1-o(1)$. The other directions cost $o(t)$ witnesses by the deterministic per-grid bound $O(h_d)$. Set their masks empty. This contradicts (5).
2. More generally let $A_d$ be any randomized mask with $\mathbb E(|A_d\cap[1,h_d]|/h_d)=o(1)$, covering a positive fraction of $M$ in expectation. Then $\mathrm I(d;A_d)\gg L$. This permits private randomness and the entire alphabet of subsets. Put $P$ for the joint law and $Q$ for the product of its marginals. The negative part of $\log(P/Q)$ has expectation under $P$ at most $1/e$ by $x\log(1/x)\le1/e$ on $[0,1]$. If the information were $o(L)$, some threshold $b_t=o(L)$ tending to infinity would give $\Pr_P(\log(P/Q)>b_t)=o(1)$. With joint probability bounded below a mask has relative size $\le\epsilon_t$ for some $\epsilon_t\downarrow0$, captures a fixed positive witness count per unit length, and satisfies the likelihood bound. This uses the bounded witness count per unit length. For a set of directions of probability bounded below the conditional success probability is bounded below. For each such $d$ the marginal mask law gives success probability at least a fixed multiple of $e^{-b_t}$. Sample $\lceil e^{2b_t}\rceil$ independent masks from the marginal. Some deterministic list covers a positive proportion of directions by taking expectations. Choose a successful mask for each covered direction and the empty mask elsewhere. This violates (5).
3. Conversely under (A), if $\mathrm I(d;A_d)=o(L)$ and the masks capture a fixed positive proportion, then their expected normalized size is bounded below by item 2 and subsequence selection. If the expected relative size of $A_d\cap[1,h_d]\setminus F_d$ is $o(1)$, this proves $\sum_d B_C(m_d,h_d)\gg t$ and $f\gg t$ by (I). The error requirement concerns false positives on actual slots.

The two uses of $B$ differ. $B_C(m,h)$ counts distinct projected labels, whereas $B_d(j)$ counts divisors. A deterministic mask equal to the exact exceptional set is always available after reading the whole child. The theorem puts a lower bound on the information it must convey about the direction if it is sparse.

For clarity let $A=\sum_{d,j}1_{\{M_{d,j}>0\}}$. For any fixed $C>1$ and sufficiently large $t$, the difference between the established count and the usable count satisfies
$
 M-\sum_{d,j}(M_{d,j}-1)_+=A\le\sum_d B_C(m_d,h_d)\le f+J-|U|.
$
Thus if $f=o(t)$ and (A) holds, almost the entire witness count must be lost inside individual grids. The theorem limits the ways this could happen. It does not show that it cannot happen.

## 5. A sharper conditional description

On any collapse satisfying (A), let $S_d$ be the exact support of $M_{d,j}$. By (I), $\sum_d|S_d|=o(t)$. Choose $\epsilon_t\downarrow0$ slowly so that the directions with $|S_d|>\epsilon_t h_d$ have total length $o(t)$. For **any** dictionary of $\exp(o(L))$ masks, the total length of remaining directions whose support belongs to the dictionary is $o(t)$. Indeed choose the matching mask or the empty set in (5) and use
$$
                 \sum_d\left|\sum_j M_{d,j}-\lambda_*\kappa h_d\right|=o(t).
$$
The same proof applies to a dictionary offering a sparse set capturing only a fixed fraction of each direction's witnesses. The dictionary may depend on the parent, the length and the scale. It cannot contain a separate free list for every direction.

For example, a union of $k$ arithmetic progressions of child indices with $ku=o(L)$ can be listed with $O(ku)$ nats by giving first terms, steps and lengths. The exact low-prime residue word through $L^\sigma$ with powers capped at any fixed $L^K$ can be included in a common description at a further cost $o(L)$. The information requirement persists after revealing that word $V_d$, since $\mathrm I(d;A_d\mid V_d)\ge\mathrm I(d;A_d)-H(V_d)$.

A low-prime reassignment tests the hypotheses. With $D_I/u\to+\infty$ the overlap condition (A) fails. In that case (1) and (5) still apply if the rational exclusion holds, but cannot force a sparse support. Altering primes through $Y$ preserves the parent affine exclusion because $Y=t^{o(1)}$. At an admissible scale a random reassignment may preserve the outer grids and change their labels and deficits. Every bound concerns the table on which it is applied. No mask or projection has been transported from a modified table back to the original.

## 6. The remaining question

It suffices on every putative normalized collapse along a subsequence to obtain the masks in item 3 at admissible scales. Another sufficient condition is a positive fraction of the witnesses at bounded multiplicity. Neither is proved here. Formula (5) controls all indicated dictionaries on the exact scale of small outer overlap, but the underlying witnesses could still be supported by sparse, highly direction-dependent sets.

## Appendix A. A collision inequality for modular lines

For a set $S\subseteq[D,2D)$ of directions of size $M=t^{1-o(1)}$ consider the points $(d,r_d)$, $d\in S$. Define
$$
 \mu_p(a)=M^{-1}\#\{d\in S:m_d\equiv a\pmod p\},\qquad
 Q_p=\sum_{a\bmod p}\mu_p(a)^2.
$$
Suppose no line has more than $M/k^{10}$ of the points, where $k=\lceil2P\rceil$. Then
$$
 \boxed{\quad\sum_{P<p\le2P}(\log p)Q_p\ll L.\quad} \tag{4}
$$
This is an assertion about the scalar quotient start modulo each prime. Point collisions modulo $p$ would be a weaker statistic.

Here are the geometric details. A nonzero polynomial in two variables of total degree at most $k$ vanishes on at most
$$
               k M/k^{10}+O(k^5 D^{2/3})
$$
points of the graph. Factor over the reals and discard repetitions. Linear factors give the first term. On an irreducible nonlinear factor $G$ of degree $l$ cut the graph in the box $[D,2D]\times[0,2D]$ at critical vertical lines. These include the box edges and the abscissae of intersections with horizontal edges or with the zero sets of $G_x,G_y$ and
$$
            G_{xx}G_y^2-2G_{xy}G_xG_y+G_{yy}G_x^2.
$$
By the plane Bézout bound there are $O(l^2)$ exceptional abscissae when the auxiliary polynomials are relatively prime to $G$. Vanishing of a first derivative identically reduces to a univariate factor, with no real zeros for an irreducible nonlinear one. If $G$ divides the last polynomial, any smooth arc with $G_y\ne0$ has zero second derivative throughout, giving a straight line factor. Thus in that case all real points already lie on $G=G_y=0$, also covered by the bound. Between successive cuts there are at most $l$ real sheets in the box, each a monotone strictly convex or concave graph by implicit differentiation. A sheet continues throughout the open strip since it can encounter neither a vertical tangent, singularity nor horizontal boundary. The exceptional verticals cost $O(l^3)$ points. On each sheet successive lattice chords have distinct slopes and total length $O(D)$. There are $O(D^{2/3})$ possible integer vectors of length $\le D^{1/3}$ and at most $O(D^{2/3})$ longer chords. This proves the claimed estimate by the elementary convex-arc argument. The degree grows as $t^{o(1)}$.

Sample $N=\binom{k+2}{2}$ points independently and uniformly from $S$. Form the integer determinant $\Delta$ of the rows of all monomials through total degree $k$. Whenever the earlier rows are independent and fewer than $N$, a nonzero polynomial of this degree vanishes on them, so dependence at the next step has probability at most $k^{-9}+O(k^5D^{2/3}/M)$. By the union bound,
$$
                    \Pr(\Delta=0)\ll k^{-7}+t^{-1/3+o(1)}.
$$
For a sample with nonzero determinant, $\log|\Delta|\ll Nk L$ by the entry bound. For prime $p$ the $c_a$ rows with quotient residue $a$ lie on $r=n-a d$ modulo $p$. Write $r=n-ad+pz$. For every row in this group expand its monomials in powers of $pz$. At any exact order $j$ the coefficient vectors, as $d$ varies, lie in a space of dimension at most $k-j+1$ because they are polynomials in $d$ of degree at most $k-j$. The scalars $z^j$ do not increase this dimension. By multilinearity, a nonzero term in the expansion must therefore spend at least $\sum_{i=0}^{c_a-1}\lfloor i/(k+1)\rfloor$ powers of $p$ on the group, regardless of any intersections of the lines. In particular
$$
 v_p(\Delta)\ge \sum_a \frac{c_a(c_a-1)}{2(k+1)}-N .
$$
Sum with weights $\log p$, use $\sum_{p\le2P}\log p\ll P$, and divide by $N(N-1)/(2(k+1))$. This bounds the weighted collision sum for distinct sample indices by $O(L+P/k)$. On the singular samples the same statistic is trivially $O(P)$, whose contribution in expectation vanishes. The expectation of the pair fraction for independent indices is exactly $Q_p$. This proves (4).

## Appendix B. The additive estimate

Write $F_d(j)=\sum_{p\in\mathcal P}(1_{p\mid m_d+j}-1/p)$ for any common subset of primes in $(P,2P]$. Use $D=t/H=t^{1-o(1)}$, $P=t^{o(1)}$ and the margins in §2.

Whenever (4) holds on $S$, average $F_d(j)$ over $d\in S$. The resulting function has no constant Fourier coefficient. Its coefficient at $a/p$, $1\le a<p$, is
$$
               \frac1p \sum_c\mu_p(c)\exp(2\pi i ac/p).
$$
By orthogonality their total squared modulus is at most $\sum_{P<p\le2P} Q_p/p\ll L/(P\log P)$. The nonzero frequencies are separated on the circle by at least $1/(4P^2)$. On an interval of $U=\lceil H+1\rceil$ consecutive integers the Gram matrix of exponentials has diagonal $U$ and absolute off-diagonal row sums $O(P^2\log P)$ by the geometric-series bound ordered by distance. Using $2|a b|\le |a|^2+|b|^2$ gives
$$
 \frac1U\sum_{j\le U}\left|\frac1M\sum_{d\in S} F_d(j)\right|^2
 \ll \frac{L}{P\log P}+\frac{PL}{H}=o((\log P)^{-2}) . \tag{5}
$$
The proof only needs (4) on the chosen primes.
