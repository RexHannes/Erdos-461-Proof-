# Erdős #461 · Rising Sea XVII

## Controlling parent multiplicity by prime exchanges

30 December 2026 · PR_Huang research series · Proposed proofs for review

For $n\ge0,t\ge3$ integers put $L=\log t,\ \ell=\log L$ and
$$
 s_i=\prod_{p<t}p^{v_p(n+i)},\quad f=\#\{s_i:1\le i\le t\}.
$$
The target $f\gg t$ uniformly in $n$ is **open in this work**. A row with $s_i>t$ is a singleton since two occurrences have difference divisible by their label. This paper bounds how often the same singleton can pay for different successful grids. The bound uses the prime factors actually exchanged between directions. It needs no hypothesis on $n$. The subsequent supply application has additional inputs.

### 1. A bound on the capped count

Fix $0<a<b$ and $\eta>0$. Throughout $u\to\infty$, $u=o(L)$, $z=\exp(\eta u)$. Write
$$
 \mathcal D=\{d:e^{au}<H_d=t/d\le e^{bu},\ P^-(d)>z\},
 \quad x_d=\lfloor n/d\rfloor,\quad h_d=\lfloor(n+t)/d\rfloor-x_d.
$$
Here $P^-$ denotes least prime factor. This allows restriction to $P^-(d)>H_d$ by setting $\eta=a$. A slot $(d,i)$ means $1\le i\le t$ and $d\mid n+i$. Its child integer $x_d+j=(n+i)/d$ has $1\le j\le h_d$. Take **any** selection of slots with squarefree directions and no duplicate pairs. One can read the whole table before selecting. Removing nonsquarefree directions costs vanishing harmonic mass as verified below.

Let $W$ be the selected count, $M_i$ the number at row $i$, $U=\#\{i:M_i>0\}$. For a selected slot put
$$
 \mathcal P_i=\bigcup_{d':(d',i)\ {\rm selected}}\{p:p\mid d'\},
 \qquad k(d,i)=|\mathcal P_i\setminus\{p:p\mid d\}|.
$$
These extra primes must be **used at this row**. Factors of $n+i$ absent from the selected directions cost nothing. Let $W_{\le k}$ count selected slots with $k(d,i)\le k$.

**Theorem A.** There are fixed $A,C,c>0$ depending only on the window parameters such that for every integer $k\ge0$, real $v\ge0$ and positive integer $B$,
$$
 \boxed{\quad \sum_i\min(M_i,B)\ \ge\
 \min\left(1,\frac{B}{2^k(1+k)^A e^v}\right)
          [W_{\le k}-C\rho t e^{-cv}]_+ .\quad}                         \tag{1}
$$
Here $[x]_+=\max(0,x)$ and at most $\rho h_d$ slots per direction are selected. One can always take $\rho=1$. There is also a deterministic $D(d)\ge1$, independent of $n$ and the selection, satisfying $\sum_{d\in\mathcal D,\ d\ {\rm squarefree}}D(d)^c/d\ll1$ and
$$
 \boxed{\quad \sum_i\min(M_i,B)\ \ge\
 \sum_{(d,i)\ {\rm selected}}\min\left(1,
       \frac{B}{2^{k(d,i)+1}(1+k(d,i))^{A+2}D(d)}\right).\quad}          \tag{2}
$$
If all selected rows satisfy $s_i>t$, the left sides are at most $Bf$. The bounds persist after recomputing $\mathcal P_i$ on any pruned table.

The elementary count of at most $2^k$ ways to insert new primes leaves the question of how many subproducts can be removed from $d$. A bound for **all** divisors, even a power of $\log\log t$, could dominate the entire budget in a slow collapse. We obtain a power of $1+k$ uniformly in the ambient size. The method is related to the divisor concentration problem in [Ford, Green and Koukoulopoulos](https://link.springer.com/article/10.1007/s00222-022-01177-y). We give a self-contained argument for this restricted maximum.

### 2. A divisor estimate uniform in the number of changes

For squarefree $d$ put
$$
 \Delta_j(d)=\sup_x\#\{r\mid d:\omega(r)\le j,\
                     x\le(\log r)/(\eta u)\le x+w\},\qquad w=(b-a)/\eta,
$$
where $\omega$ counts distinct primes. We claim that for an absolute $A$ and some $c>0$
$$
 D(d):=\sup_{j\ge0}\frac{\Delta_j(d)}{(1+j)^A},
 \qquad
 \sum_{d\in\mathcal D,\ d\ {\rm squarefree}}\frac{D(d)^c}{d}\ll_{a,b,\eta}1.
                                                                    \tag{3}
$$
In particular $\log D$ has an exponential tail even when weighted by actual grid lengths $h_d/t\le2/d$. Only a fractional moment will be used.

**Independent auxiliary law.** Include each prime $z<p\le t$ independently with probability $1/(p+1)$, writing $Q$ for the squarefree product. Equivalently $Q=q$ has probability $1/(Zq)$ on allowed squarefree $q$, where $Z=\prod_{z<p\le t}(1+1/p)\ll L/(\eta u)$ by Mertens. Write $X_p=\log p/\log z$, $V=L/\log z$. We first prove
$$
                    \Pr(\log D(Q)>s)\ll_w e^{-c_1s}.                \tag{4}
$$
This auxiliary probability concerns the factorization of a **direction**. We will pass back to the harmonic interval, with no probabilistic model for the start.

Use integer levels $m=1,\ldots,\lceil\log V\rceil$, taking $X_p\le e^m$ at level $m$. At any sufficiently large level, the following three properties hold except with probability $O_w(e^{-c_2m})$.

1. At most $1.1m$ primes are present up to the level.
2. For **every** interval of length $w$, the incidence vectors of subsets up to this level whose sums of $X_p$ lie in it have projections onto $e^{.9m}<X_p\le e^m$ of affine dimension less than 12.
3. For every such interval, all these projected vectors coincide if only subsets of size at most $.01m$ are used.

For the first assertion the count has mean $m+O(1)$ by Mertens, also at the last level cut off by $V$. The exponential Markov bound for a sum of independent indicators applies. Given count $N\le1.1m$, the randomly ordered list is distributed as $N$ independent primes each with probabilities proportional to $1/p$ up to the level, conditioned on distinctness. The conditioning costs a factor at most two for large $z$, since the normalizing sum is $m+O(1)$ and collisions cost $\ll N^2\sum_{p>z}p^{-2}/m^2$. A coordinate lying in the high part $X_p>e^{.9m}$ and in a prescribed interval of any fixed length $C_w$ has probability $\ll_{C_w}e^{-.9m}$. This follows by differencing the reciprocal prime formula with error $O(1/\log x)$, clipping at the lower edge of the high part.

If property 2 fails, select 13 binary vectors and 12 high pivot coordinates for the 12 independent differences from the first vector. Condition in the independent sampling law on every nonpivot coordinate. The differences of sums are bounded by $w$. Inverting the pivot matrix constrains each high pivot to a fixed interval of bounded length depending only on $w$. Indeed this is a $12$ by $12$ integer matrix with entries in $\{-1,0,1\}$ and nonzero determinant. A union bound costs at most
$$
 \ll_w (1+N)^{12} 2^{13N}e^{-.9\cdot12m}\ll_w e^{-c_2m}
$$
since $13(1.1)\log2<10.8$. This union already handles the continuum of interval locations. For property 3 use two subsets and one high pivot. There are at most $\sum_{r\le.01m}\binom{\lfloor1.1m\rfloor}r\le e^{.07m}$ choices per subset for large $m$ by $\binom nr\le(en/r)^r$. The cost is $\ll_w (1+N)e^{.14m-.9m}$.

Fix a large integer $m_0$. Except on probability $O_w(e^{-c_3m_0})$ the three properties hold at all integer levels at least $m_0$ through the last, and the total number of coordinates through level $m_0$ is at most $2m_0$, even if the last level is smaller. Starting at the last level, decrease $m$ to $\lceil.9m\rceil$ until reaching or passing below $m_0$. Use $m_0\ge20$ so each step contracts by at least a fixed factor. For sums in one given interval, freeze the high coordinates removed at each step. Each choice leaves a translated interval of the same length. Above $100j$ there is only one choice by property 3 for subsets of size at most $j$. At every other nonterminal step there are at most $2^{12}$ choices by property 2, since an affine space of dimension $r$ has an injective projection to $r$ coordinates. Only $O(\log(1+j))$ branching steps occur. The final choices number at most $2^{2m_0}$. Thus $\Delta_j\le 2^{2m_0}(1+j)^A$ simultaneously for every $j$, with $A$ absolute, proving (4).

**Passing to actual direction mass.** Delete the largest prime $p$ of $d$ and call the remainder $q$. We have $D(d)\le2D(q)$ by splitting subsets according to $p$. For $p\ge t^{1/R}$, $R\ge2$, and each fixed $q$, the admissible $p$ have reciprocal sum $\ll_{a,b}Ru/L$. Indeed their log window has width at most $(b-a)u$ and lower edge at least $L/R$, so Mertens suffices. This argument will be used with $R$ fixed or dyadic, up to $2V$. For $p>\sqrt t$ the total harmonic cost on $\log D(d)>s$ is therefore $\ll_{a,b,\eta}\Pr(\log D(Q)>s-\log2)$.

For $t^{1/R}<p\le t^{2/R}$, $R=4,8,\ldots$, we have $q\ge t^{1/3}$ eventually and all its primes are $\le t^{2/R}$. In the independent model this event has probability $\ll e^{-R/6}$, since
$$
 \mathbb E\exp\left(\frac{R}{2L}\sum_{p'\mid Q,\ p'\le t^{2/R}}\log p'\right)
 \le\exp\left(C\frac{R}{L}\sum_{p'\le t^{2/R}}\frac{\log p'}{p'}\right)\ll1.
$$
Here the exponent per prime is at most one. Hence the harmonic cost for this bin is $\ll R\min(e^{-R/6},C_w e^{-c_1s})$. Taking the geometric mean of the two bounds and summing proves the exponential tail on $\mathcal D$ and thus (3). This avoids conditioning the independent law on a vanishing-probability shell.

For reference, the harmonic mass of the full family is $(e^{-\gamma}+o(1))(b-a)/\eta$ by the [fundamental lemma, Tao, 254A Notes 4, Lemma 17](https://terrytao.wordpress.com/2015/01/21/254a-notes-4-some-sieve-theory/) on dyadic intervals at level $X^{1/3}$ for integers of size $X=t^{1-o(1)}$, then partial summation and Mertens. Here $\gamma$ denotes Euler's constant. The upper bound after specifying $p^2\mid d$ for $p\le t^{1/5}$ is $O(1/p^2)$ by the same argument after division. For larger primes the total is $\ll(1+L)\sum_{p>t^{1/5}}p^{-2}=o(1)$. Thus squarefree directions retain the limiting mass. This size calculation is separate from (3).

### 3. Paying for exchanges

At a row $i$, retain slots having $k(d,i)\le k$. Fix any one of the retained directions $d$. Every other such $d'$ has the unique form
$$
              d'=d\,b'/r,\quad r=d/(d,d'),\quad b'=d'/(d,d').
$$
There are at most $2^k$ choices for $b'$ since it is supported on $\mathcal P_i$ outside $d$. Conversely **the primes of $r$ are missing at $d'$**, so $\omega(r)\le k$. At a given $b'$ the allowed $\log r$ lie in a translated interval of length $(b-a)u$, giving at most $\Delta_k(d)$ choices. In particular the number $m_{i,k}$ of retained slots satisfies
$$
          m_{i,k}\le 2^k(1+k)^A D(d)                                \tag{5}
$$
for **every** retained $d$. Restrict to $D(d)\le e^v$ in (5). At most $C\rho t e^{-cv}$ slots have been removed, by (3). Counting with cap $B$ at each row proves (1). Alternatively sum $1/(2^k(1+k)^A D(d))$ over all slots at a row with $k(d,i)=k$. By (5) this costs at most 1 per level. Summing with weights $1/(2(1+k)^2)$ costs at most 1. Multiplying by $B$ and capping the individual terms at 1 also gives the trivial upper bound $M_i$ for the resulting sum. This proves (2).

**Cost at the actual supply density.** Suppose $W\ge c_0\rho t$ for a fixed $c_0>0$. This is possible even with $\rho\to0$ by balanced selection below. Write $\Pr_*$ for uniform sampling of the selected slots. By (1) with $B=1$, for every $v\ge0$
$$
 \Pr_*\{k(d,i)\le k\}\le C'e^{-cv}+
                        2^k(1+k)^A e^v U/W.                          \tag{6}
$$
For $s_i>t$ on the selection, use $R_*=\log(W/f)$. If $R_*\to\infty$, then for every fixed $\epsilon>0$
$$
 \Pr_*\left\{ k(d,i)\log2 <
           R_*-(A+\epsilon)\log(1+R_*)\right\}\to0.                  \tag{7}
$$
Indeed take $v=(\epsilon/2)\log(1+R_*)$. In particular for a linear supply, every coefficient below $1/\log2=1.442695\ldots$ works in front of $\log(t/f)$, even for arbitrarily slow collapse. This uses only participating primes after an arbitrary selection of linear mass. Also (6) gives the positive bound
$$
 U\gg W \Pr_*\{k(d,i)\le k\}^{1+1/c}\,2^{-k}(1+k)^{-A}             \tag{8}
$$
by choosing $v$ to absorb half the indicated probability, increasing $C'$ to at least one. All bounds are on the original support.

There is a useful simultaneous version. For **each** fixed $0<\theta<1$ one has
$$
 \frac{U}{W}\gg_\theta
       \left(\mathbb E_*\,2^{-\theta k(d,i)}\right)^{p_\theta}       \tag{9}
$$
for some finite $p_\theta$. Indeed put $X=U/W\le1$. Take $k=\lfloor\log(1/X)/(2\log2)\rfloor$, $v=\tfrac14\log(1/X)$. The expectation is at most the right side of (6) plus $2^{-\theta k}$, hence $O_\theta(X^{\min(c/4,1/8,\theta/2)})$. This gives a weighted test using even arbitrarily mild fixed discounts. It does not supply its own positive first moment.

### 4. The cost can be charged to actual redraws

There is a version that can be useful when many primes participate with negligible frequency. Take a uniform selected slot $(D_1,I)$ and independently redraw $D_2$ uniformly at row $I$. Write
$$
      A_+=D_2/(D_1,D_2),\quad A_-=D_1/(D_1,D_2),\quad J_-=\omega(A_-).
$$
Assume $W\ge c_0\rho t$ as above. Denote Shannon entropy with natural logarithms by $\mathsf H$. Then
$$
 \boxed{\ \log\frac WU\le\mathbb E_*\log M_I
 \le \mathsf H(A_+\mid I,D_1)+(A+2)\mathbb E_*\log(1+J_-)+O(1).\ }     \tag{10}
$$
Here the implied constant is uniform even if the supply decays.

Indeed $\mathbb E_*\log M_I=\mathsf H(D_2\mid I,D_1)$ and the left inequality follows by Jensen applied to $1/M_I$. Describe $D_2$ by first specifying $A_+$, then $J_-$, then a choice of divisor of $D_1$ in a prescribed interval. Conditional on the first two data and $(I,D_1)$ the number of choices in the final step is at most $D(D_1)(1+J_-)^A$ by (3). Also $\mathbb E_*\log D(D_1)=O(1)$ by (3) and balance. To describe a nonnegative integer $j$ the cross entropy against probabilities proportional to $(1+j)^{-2}$ costs at most $2\mathbb E\log(1+j)+O(1)$. This proves (10).

For each prime in $\mathcal P_i$, write $\theta_{i,p}$ for the fraction of that row's selected directions containing it. With $h(q)=-q\log q-(1-q)\log(1-q)$, endpoints defined by continuity, one obtains
$$
 \log(W/U)\ \le\
 \mathbb E_* \sum_{p\in\mathcal P_I}(1-\theta_{I,p})h(\theta_{I,p})
 +(A+2)\log\left(1+\mathbb E_* \sum_{p\in\mathcal P_I}
                      \theta_{I,p}(1-\theta_{I,p})\right)+O(1).
                                                                    \tag{11}
$$
Subadditivity bounds the entropy of the new subset given $D_1$ by the sum of its marginal binary entropies outside $D_1$. The last term uses the actual mean of $J_-$ and Jensen. The first term may be much smaller than $(\log2)\mathbb E_* k(D_1,I)$. Equation (10) also allows a direct upper bound on the joint entropy when the primes are strongly dependent. A test on an unweighted uniform row would use the wrong law.

**List version.** Give each reference $(d,i)$ its own arbitrary list of at most $T$ possible insertion products, after inspection. For $j\ge0$,
$$
 \Pr_*\{A_+\ {\rm listed},\ J_-\le j\}
 \le C'e^{-cv}+T(1+j)^A e^v\,U/W .                                 \tag{12}
$$
Off $D(d)>e^v$, at most $T\Delta_j(d)$ second choices succeed. Average their probabilities using $\mathbb E_*(1/M_I)=U/W$. This controls predicting a *change* from an observed slot, even if the list depends on the observation. In particular, if $R_*=\log(W/f)\to\infty$ on singleton supply and $\log(1+J_-)=o_{\Pr_*}(R_*)$, almost no redraw can be predicted by lists of length $e^{(1-\epsilon)R_*}$. This assertion needs no hypothesis on the number of unused factors.

### 5. A sharp one-row stress test

The factor $2^k$ in the row argument cannot be replaced by $e^{(\log 2-\epsilon)k}$ uniformly, even on directions with $\Delta_j=1$ for every $j$. Here is a sequence of actual common starts. Set $u=k^2$, choose fixed $a<c<b$ and $T_0>10(\eta+b+1)$. For $1\le j\le k$ choose two different primes $p_j,q_j$ in
$$
              [\exp(T_0 4^j u),2\exp(T_0 4^j u)].
$$
These exist for large $k$ by the prime number theorem. Put $d_0=\prod p_j$, $t=\lfloor d_0 e^{cu}\rfloor$ and $n=\prod p_j q_j-1$. Select at row one every direction formed by choosing one prime per pair. Its log differs from $\log d_0$ by at most $k\log2=o(u)$. Thus all $2^k$ are admissible. For each individual direction its distinct divisors are separated in log by more than $(b-a)u$, by examining the largest differing index and summing the geometric series. All these primes are below $t$ eventually and the parent label exceeds $t$.

To require genuine child overshoots too, multiply $n+1$ by three distinct additional primes in $[\exp(.5cu),2\exp(.5cu)]$. They are below every $h_d$ in this selection for large $k$ and their product exceeds $H_d\exp(.4cu)$. The exchange count is still exactly $k$ and (10)'s insertion product is uniform over $2^k$ possibilities conditional on the reference. This example has negligible selected mass. It establishes sharpness of the local coding obstruction only. It gives no high-mass example of collapse.

### 6. Locating the other primes, from slow to fast collapse

For this section assume $b<\eta$ and $W\gg t$ with singleton success $s_i>t$. Write $R=\log(t/f)\to\infty$, $G=\log(L/\log z)$ and $\kappa=2\log 2-1$. The following results use the weighted list theorem of **XIII, Profiles §§1–4, (1)**. Here is the precise input. Put $y=z^{\exp m}$, $0\le m\le C_0R$ integral, $m=0$ or $\log y\le L/R^2$. Give every row an arbitrary list of $K_i$ products of primes above $y$, empty lists allowed. If a linear number of slots have their high product $P_y(d)=\prod_{p\mid d,\ p>y}p$ on the list, then for each fixed $\epsilon>0$
$$
           \sum_i K_i^{1+\epsilon}\ge t\exp(-\kappa m-\epsilon R).
                                                                    \tag{13}
$$
A proof is included in the appendix. The reference uses $H=t$, $a/\eta,b/\eta$ for its two exponents. Its argument takes a moment on the progression of each high product and a separate ordinary-row moment on intermediate factors. A list-size bound for constant $K_i$ alone would not suffice for the second result here.

**Moving cutoff.** Let $k_y(d,i)$ count just the primes in $\mathcal P_i$ above $y$ absent from $d$. For any fixed $\epsilon>0$, under the conditions on $m$ above,
$$
 \Pr_*\big\{(\log2)k_y(d,i)<R-\kappa m-\epsilon R\big\}\to0.          \tag{14}
$$
This is valid at any one admissible moving cutoff and simultaneously at a fixed finite number of them.

Indeed the variable $\log(d/P_y(d))/\log y$ has bounded mean in the selected law. Use $h_d/t\le2/d$ and for each $z<p\le y$ the rough multiple estimate $O(1/p)$, followed by $\sum_{p\le y}(\log p)/p\ll\log y$. Discard an arbitrarily small fixed fraction to have all the remaining $P_y(d)$ in $[t/y^{C_1},t]$, with fixed $C_1$ large. Also $D_y(P_y(d))$ from (3), using unit $\log y$ and width $C_1$, is tight under this same **slot** law. To see it, in the proof of (3) delete the largest prime from $d$ as before. For the rest use (4) with just the independent coordinates above $y$. The largest removed prime increases the maximum by at most two as a factor. The bound on the column of choices for the removed prime and the $e^{-R'/6}$ tail for its dyadic exponent parameter $R'$ still use the original $z$ and $u$, so no factor $\log y/\log z$ occurs.

If (14) fails on positive mass along a subsequence, retain that population after both trims, fixing the cap on $D_y$ sufficiently large. On each occupied row apply the argument of (5) to the **distinct high products** in that population. Their logarithms have range $\le C_1\log y$. The resulting list length is at most $\exp(R-\kappa m-\epsilon R/2)$ eventually, absorbing the polynomial in $R$. There are at most $f$ occupied rows. This contradicts (13) with a sufficiently small fixed exponent parameter. For $m=0$ the sharper (7) is already available independently.

**Fixed power cutoff in the fast regime.** Suppose
$$
                        \kappa G\le(1-\sigma)R
$$
for a fixed $0<\sigma<1$. For every $\delta>0$ there is a fixed $\beta>0$ such that, apart from at most a $\delta$ fraction of selected slots in the limit superior,
$$
 \#\{P_{t^\beta}(d'):(d',i)\ {\rm selected}\}>\exp(\sigma R/3).
                                                                    \tag{15}
$$
In particular the **participating** primes above $t^\beta$ number at least $\tfrac12\exp(\beta\sigma R/3)$ on these rows for large $t$. Each profile has at most $\lfloor1/\beta\rfloor$ factors, so the count bound follows by encoding subsets as padded ordered lists. Almost all these primes lie outside the reference direction. The threshold $\beta$ depends on the permitted loss and need not be close to one.

To prove (15), take $m=\max(0,\lfloor G-2\log R\rfloor)$. Then $m=O_\sigma(R)$, $G-m\ll1+\log R$ and $y<t^\beta$ eventually for every fixed $\beta>0$. Choose a fixed integer $r>20/\sigma$. Discard slots where the product of the factors of $d$ in $(y,t^\beta]$ exceeds $t^{1/r}$. This costs at most $O(r\beta)+o(1)$ of the selected mass, by the same first-moment calculation, for $\beta<1/5$. Choose $\beta$ so this is less than $\delta/2$.

Let $C_i$ count squarefree divisors of $n+i$ up to $t^{1/r}$ supported on $(y,t^\beta]$, including 1. We have
$$
 \frac1t\sum_i C_i^r
 \le 2\prod_{y<p\le t^\beta}\big(1+(2^r-1)/p\big)=\exp(o(R))
$$
as an upper bound. Indeed the lcm in every term is at most $t$, so divisibility costs at most twice its reciprocal. Drop the individual restrictions only after this step. The reciprocal prime sum is $O(1+\log R)$ for fixed $\beta$. On rows violating (15) list the remaining profiles through the finer cutoff $y$. Their number is at most $\exp(\sigma R/3)C_i$. By Hölder on their support of at most $f$ rows, for small fixed $\epsilon>0$,
$$
 t^{-1}\sum K_i^{1+\epsilon}
 \le\exp\left(\left[(1+\epsilon)\sigma/3-1+(1+\epsilon)/r+o(1)\right]R\right).
$$
This is below $\exp(-\kappa m-\epsilon R)$ since $\kappa m\le(1-\sigma)R$. Equation (13) gives only $o(t)$ surviving slots on these rows, proving (15).

Thus if a positive fraction of a linear selection can for **every** small fixed $\beta$ keep the number of participating primes above $t^\beta$ at $e^{o(R)}$, the fast regime is impossible. For instance the condition holds if on that fraction $\log s_i/L\le e^{o(R)}$ uniformly. There is no height bound on the exceptional singleton population in the original problem. A large prime product can be carried by very few positions.

### 7. The supply audit and its interface to the cap

We use the exclusion (R) of [XV](https://github.com/RexHannes/Erdos-461-Proof-/blob/4dce828318b6826c318a8afdad26ef0a60c36e03/docs/QUOTIENT_LAWS_RS_XV.md). For every fixed $\xi>0$ and every sequence of reduced fractions $A'/B'$ with $1\le B'=t^{o(1)}$, $|A'|\le t^{1+o(1)}$ we require
$$
         \sum_{t^\xi<p<t,\ p\mid B'n-A'}1/p=o(1).
$$
The application to *every* hypothetical collapse invokes separately [XII §10](https://github.com/RexHannes/Erdos-461-Proof-/blob/99feb67809183209f6598eddcd29d4f0a405c68d/docs/TERMINAL_SAMPLING_RS_XII.md). The residue condition would fail at $n=0$. Sections 1–5 do not invoke it.

Write $K=1+u/\ell^2$ and $v_0=\min(u,\ell^2)$. The proof in the companion on transfer, with the moment companion, gives the following proposed extension of [XVI §11](https://github.com/RexHannes/Erdos-461-Proof-/blob/4f49e9050727e53c115aa01b574fc301b9a38001/docs/DIVISOR_PROCESS_RS_XVI.md). Outside $\sum1/d=o(1)$ on $\mathcal D$, for fixed $\epsilon>0$ and suitable fixed $\delta_0,c_1,c_2>0$, **every** arithmetic progression in $1\le j\le h_d$ containing at least $h_d e^{-\delta_0 v_0}$ indices has a fraction at least $c_1 P(K)$ of indices satisfying
$$
         \prod_{p<h_d,\ p\mid x_d+j} p>H_d e^{c_2 v_0}.             \tag{16}
$$
Here $P(K)=K^{-8-\epsilon}$, and in the direct range $u\le L^{1/20}$ we can take
$$
              P(K)=K^{-8}\log(2K)\log\log(10K).                   \tag{17}
$$
The direct proof of (17) works also for one prescribed unrestricted dyadic family of directions with log lengths comparable to $u$ at **any** $u=o(L)$. Such a family need not satisfy the roughness required for the outer bound. The longer rough case in (16) uses [XIII Theorem 1](https://github.com/RexHannes/Erdos-461-Proof-/blob/47405c70eb692d250e4ad6c2263f13793b7daa99/docs/OVERSHOOT_SUPPORT_RS_XIII.md) and the rational lift.

**Audit details.** The direct proof preserves the handoff's pair mark and adds an alternative counting just primes in $(e^{1.84V},e^{1.94V}]$ for $V=\min(10^{-8}\ell^2,au/(2M_*))$ with sufficiently large fixed $M_*$. For orientation, here are the pivotal steps.

* Write $d=cpS$ by recording auxiliary prime blocks as in XV. Delete rich lines once on $(c,n\bmod c)$. For $n_r=\lfloor n/r\rfloor$ the identity $n\bmod c=r(n_r\bmod c)+(n\bmod r)-jc$ with $0\le j<r$ puts the preimage of any line on at most $r$ lines. The retained number on that new line is therefore bounded by $r$ times the old threshold. No individual point is presumed to be on a rich lifted line. Two macroscopic anchor primes control the common deletion by (R). This part costs only a qualitative $o(1)$.
* The determinant and block sampling then give absolute error $O(e^{-.002\ell^2})$ per tested residue. For a fixed product $r$ in the terminal range, the complementary length is at least $e^{1.5V}$. On progression cells cut into $\lceil e^{.01V}\rceil$ pieces and residues modulo $m\le e^{.005V}$, test both deterministic endpoint bounds. With one mark, each prime count in a cell of length $N$ is an integer part plus a Bernoulli remainder in the uniform residue law. The variance of the mark average is $O(1/N)$ even for primes exceeding the cell length. Nonnegativity handles the unknown endpoints.
* In a bin $Y\le\log H_d\le Y+V/10$ take $M=Y/V$. The marked factorial moments for four central bands use $r$ with its ordered prime factorizations counted. The normalized **absolute** errors for fixed $r$ are averaged with weights proportional to $1/r$. One takes a union over $O(M^4)$ band tuples and $O(e^{.02V})$ cells only. The common mark gives one and the same probability measure for all moment comparisons. The support gain in the moment companion is $M^{-8}(\log M)^2$ in this measure. On removing rows with mark at least $\lceil40\log M/\log\log M\rceil$ the cost is $o(M^{-10})$ by factorial moments. Dividing by this cap gives (17). All fixed lower thresholds on $M$ can be enforced before taking the length limit.
* The endpoint argument uses the two actual floor lengths or inner and outer cells. It never bounds an individual end mark by a constant. The overshoot is on the original integer because $d$ times the child product divides $s_i$, even when some primes occur in both.

**A balanced application.** Restrict to the full squarefree family, or to $P^-(d)>H_d$ using $\eta=a$. Both have positive limiting harmonic mass, for the latter already by the subfamily $P^-(d)>e^{bu}$. Choose $\rho=c_3 P(K)$ with a sufficiently small fixed $c_3$. In each good direction select exactly $\lfloor \rho h_d\rfloor$ successes in (16). The selection can otherwise be adversarial. We have $\rho h_d\to\infty$ uniformly, so $W\asymp \rho t$. Hence (1)–(12) hold **relative to this supply**, with the scale in (7) equal to
$$
                   R_*=\log(t/f)+\log P(K)+O(1).                   \tag{18}
$$
A factor $e^{o(\log(t/f))}$ in a comparison with $t/f$ cannot be silently dropped when $K$ grows. In particular, for each fixed $C$ at $u=C\ell^2$ the fraction $\rho$ is positive and constant in the length limit. In the stricter rough family with $b<\eta$ we also obtain (14) and, in its regime, (15). Without balance, even on a good source family, (1) might only be usable with $\rho=1$.

### 8. What the process adds, and the remaining gap

For a different comparison using no (R), suppose that at $u$ and every fixed comparable window the **uncapped** number of child overshoots is $o(t)$, for every fixed positive roughness exponent. Here use all directions, counting the child label with multiplicity in its prime factors, above $H_d$. By the companion on removing factors in sequence, there is an absolute $c_*>0$ such that for every sufficiently small fixed $\alpha>0$, with $I$ uniform on the original rows,
$$
 \liminf \Pr\{\log(t/s_I)<\alpha u\ \text{or}\ \log(t/s_I)>u\}
                             \ge c_*\alpha^4.                       \tag{19}
$$
This consequence applies in particular under vanishing of the projected Jordan average from XVI at $1/u$. To see the mechanism, order prime factors of a source direction by increasing weight $\log p/u$. Removing a factor whose weight is smaller than the current residual length in log units lets one bound reverse incidence by a second moment. Iterate a fixed number of steps, enlarging that residual length each time. In the limiting process at intensity $dx/(2x)$ the unused capacity $Q(x)$ decreases at speed one and jumps by $x$ at a point, with absorption at zero. The function $Q(x)^2+xQ(x)$ has zero drift, giving a survival probability comparable to $(\delta/x)^2$ from $Q(\delta)=\delta$. The conversion back to arithmetic uses first a fixed parameter, then a length limit, then the choice $\delta$ proportional to $\alpha^2$ in the bound valid for each fixed pair. It uses no independence between the deficit and the actual small-prime event.

Equation (19) excludes excessive confinement to a finite positive window. It allows the whole mass to be on one side. In particular small parent support alone does not imply its premise. Equations (1) and (2) address the other possibility, large uncapped supply with small support. They show that one must actually use many other primes even after pruning. They do not upper-bound how many such primes an adversarial start can use on a positive fraction of slots.

One sufficient reverse estimate at a fixed multiple of $\ell^2$ is bounded conditional entropy of the inserted product and bounded mean $\log(1+J_-)$ for **some** balanced linear selection, by (10). Another is positive mass at bounded $k$ by (8). The one-row example explains why an argument using just the worst row cannot supply either estimate. No such reverse bound over a linear family, or collapsing sequence of integer starts, has been proved here.

### Appendix. Rechecking the list input (13)

We include this argument from the XIII Profiles method to specify what is used in (14)–(15). Only squarefree directions matter here. Write $z_j=z^{\exp j}$, $d_0=\max(0,m-\lceil2\log R\rceil)$, $y_0=z_{d_0}$. The case $m=0$ follows at once by counting listed directions, so assume $m>0$.

**Trims.** For any fixed small loss in units of $t$, keep $y^\alpha\le t/P_y(d)\le y^\lambda$ with fixed $0<\alpha<1<\lambda$. The upper trim was proved in §6. For the lower one, $t/P_y(d)<y^\alpha$ requires $z^{a/\eta}<y^\alpha$, hence $z<y^{\sqrt\alpha}$ for small $\alpha$, and no divisor prime in $(y^{\sqrt\alpha},y]$. In the normalized harmonic law on all directions the count in that interval has limiting mean and variance $\tfrac12\log(1/\alpha)$ by first and second factorial moments. Indeed the harmonic mass of multiples of $r$ supported on the allowed primes is asymptotic to the full mass divided by $r$, uniformly for $r=t^{o(1)}$, by the same sieve as in §2 after division. Chebyshev and then $\alpha\downarrow0$ give the trim. For any fixed $\delta>0$ we may also impose at most $J=\lfloor d_0+\delta R\rfloor$ factors up to $y_0$, losing $o(t)$ slots by the same mean and variance estimates. For growing mean they give variance $O(R)+o(R^2)$.

**A weighted small subset maximum.** On an actual interval of $h$ consecutive integers with $\log y_0\ll(\log h)/R^2$ when $d_0>0$, take the primes present on a row in $(z,y_0]$. Let $\Delta$ be the maximum, over intervals of length one in units $\log z$, of the sum of $v^{|S|}$ over subsets with log product in that interval and $|S|\le J$. For fixed $q>1$ set $v=(1+q)^{1/q}-1$. Then
$$
                   \mathbb E_h\Delta^q\le\exp(o(R)).                \tag{20}
$$
For $d_0=0$ this is trivial. To see the large-count tail, take $r_0=\lceil q\rceil$, $J_0=\lceil C R\rceil>J$ with $C$ sufficiently large. If the count $N>2J_0$, then $\Delta\le(J+1)\binom{N}{J_0}$. The $r_0$-th binomial moment here means the ordinary $r_0$-th power of this binomial coefficient. In its expansion each union product is at most $y_0^{r_0J_0}=h^{o(1)}$. Replacing divisibility by twice the reciprocal of the union product and then using the binomial theorem bounds its mean by
$$
 2^{1-r_0J_0}\prod_{z<p\le y_0}(1+(3^{r_0}-1)/p).
$$
This is exponentially small for the stated choice of $C$.

For a prescribed exact set of $N\le2J_0$ primes of product $r$, upper Bonferroni of even order $2\lceil10(d_0+1)\rceil$ on the other primes gives probability
$\ll e^{-d_0}\prod_{p\mid r}(p-1)^{-1}$.
In fact the product-model truncation error before the factor $1/r$ is at most the corresponding factorial bound $(d_0+o(1))^l/l!\ll e^{-d_0}$ at the first omitted order $l$. Total rounding error per prescribed set is $h^{-1+o(1)}$ since all products in this expansion are $h^{o(1)}$. This is absorbed by $e^{-d_0}/r$. The bound is a constant times the probability of that simple configuration in a Poisson model of means $1/(p-1)$. We may upper-bound by summing over all multisets with the count cap, labeling repeats separately.

Condition on counts in $(z_{j-1},z_j]$ in this Poisson model, writing $N_j$ for cumulative counts. Locations are now independent within bands and across bands. For fixed integer $s>q$ the conditional $s$-th moment of the maximum, even without the subset-size cap, is
$$
 \ll_s (N+1)^s (1+v)^N
         \left(\max_{0\le j\le d_0}(1+v)^{N_j}e^{-j}\right)^{s-1}.
$$
Indeed sum weights of $s$-tuples of subsets with sums within one of the first. Scan their binary membership columns in decreasing bands, subtracting the first row from all others. Choose as pivots the columns that increase difference rank. Specifying them and their patterns costs $O_s((N+1)^s)$. At rank $r'$ each nonpivot binary column lies in a space of dimension at most $1+r'$. Projection onto that many coordinates is injective for a suitable choice of coordinates, and dropping ones increases weight, so its total weight is at most $(1+v)^{1+r'}$. A pivot in band $j$ increases the exponent on at most $N_j$ later columns. Given nonpivot locations the pivot locations are constrained by an invertible minor to intervals of bounded length in scaled units, costing $O_s(e^{-j})$ per pivot by Mertens. This gives the displayed estimate, including rank zero.

Raise this conditional bound to $q/s$. The expected $q$-th power of the maximum in parentheses is $O(d_0+1)$ by summing the individual expectations, since $\mathbb EN_j=j+o(1)$ uniformly and $(1+v)^q-1=q$. The remaining exponential costs at most $(1+v)^{2J_0 q/s}$. First take the limsup of the log moment divided by $R$, then send $s$ to infinity, proving (20).

**Two different populations.** Sum (20) on the quotient intervals for *all* high products $P$ in the retained range, with $P^-(P)>y$. They have total length $O_\lambda(t)$ by the rough sieve, and $\log h_P\ge(\alpha/2)\log y$. Their small-prime data coincide with those at the original rows for primes up to $y_0$. Thus over listed incidences $(i,P)$ the sum of $\Delta_i^q$ is at most $t\exp(o(R))$. For a row let $C_i'$ count all squarefree divisors through $y^\lambda$ supported on $(y_0,y]$, including 1. For each fixed integer $k$ their $k$-th moment on **ordinary rows** is at most
$2\prod_{y_0<p\le y}(1+(2^k-1)/p)=\exp(o(R))$,
since $y^{\lambda k}\le t$ eventually and $m-d_0=O(\log R)$. For each $(i,P)$ the number of possible trimmed directions is bounded by $v^{-J}\Delta_i C_i'$ by fixing the middle product and using $b-a<\eta$.

Write $r_1=1-1/q-1/k>0$. Apply Hölder on the listed incidences to $\Delta_i$, $C_i' K_i^{-1/k}$, and $K_i^{1/k}$, omitting empty lists. If a positive fraction in units of $t$ was retained then
$$
          1\ll v^{-J}\exp(o(R))
                  \left(t^{-1}\sum_i K_i^{1+1/(kr_1)}\right)^{r_1}.
$$
Each $i$ occurs at most $K_i$ times. Finally $(-\log v)/(1-1/q)\to2\log2-1$ as $q\downarrow1$. Choose $q$ close to one, $k$ sufficiently large, and $\delta$ sufficiently small, all fixed in terms of the error and the bound on $m/R$. Using $J\le m+\delta R$ proves (13).
