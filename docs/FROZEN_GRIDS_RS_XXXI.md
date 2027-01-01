# Erdős #461 · Rising Sea XXXI

Frozen Grids and the lower tail of the original label count. Equations are numbered separately in the two parts.

## Part I. Rigidity under simultaneous prime edits and the frozen matrix

Research draft, 1 January 2027. The uniform linear conjecture remains open in this work. The proofs here use no capacity formula or independence assumption. The second part of the collected paper treats the natural density of the exceptional starts themselves. The companion notes address Boolean decoding, genuine repeat paths and the Nested Caps control.

### 1. The price of an adversarial edit

Write $L=\log T$, $x_p=(\log p)/L$. Take arbitrary integer starts $n,n'\ge0$. For $1\le i\le T$ put
$$
 s_i=[n+i]_{<T},\quad f=\#\{s_i\},\quad z_i=\log_T\operatorname{rad}s_i,\quad
 \Delta=\mathbb E_i(1-\log_T s_i)_+,\quad \tau=\Pr_i(z_i>1).
$$
The bracket retains full valuations at primes strictly below the cutoff. Expectations over rows are uniform. Primes have phase $-n\bmod p$. Call primes with changed phase edited, regardless of changes to higher powers. Use primes below $T$ throughout. Put
$$
 D=\{p\le\sqrt T:p\text{ edited}\},\quad
 m=\sum_{p\in D}x_p/p,\quad d=\sum_{p\in D}x_p^2/p,\qquad
 g=\sum_{p>\sqrt T:\ p\ \mathrm{edited}}x_p/p.
$$
Primes on quantities such as $s'_i,f',\tau'$ designate the second start. Equal labels divide the distance, so $\tau'\le f'/T$.

**Theorem A.** With absolute constants, uniformly in both starts,
$$
 \boxed{\displaystyle
 d\le 3\Delta+\tau+g+
 \sqrt{(2d+O(L^{-2}))\,\tau'}+O(1/L).}                      \tag{1}
$$
The error inside the square root may be taken positive. Thus $d\ll\Delta+\tau+g+\tau'+1/L$. If $\Delta+\tau+g+1/L=o(d)$, then at least $(1/2-o(1))dT$ distinct original positions of the second table have radical above $T$ and are singletons. The second start need not be normalized. For edits in $[T^a,\sqrt T]$ the charge is at least $a^2\sum 1/p$ over these edits. No lower cutoff on edited primes is needed for (1).

**Proof.** Use $\sum_{p\le X}\log p/p=\log X+O(1)$, $\sum_{p\le X}\log p=O(X)$ and partial summation. Each congruence modulo $v$ occupies $T/v+O(1)$ positions, with error at most one. Thus
$$
 \mathbb E z=1+O(1/L),\qquad D_0=\mathbb E(1-z)_+\le\Delta+O(1/L).
$$
Each prime's first power above $T$ affects at most one row. These rows cost $O(T/L)$ in number. All remaining power corrections have mean at most $2\sum_p\sum_{k\ge2}\log p/(Lp^k)=O(1/L)$.

Let $V_i,U_i$ sum the weights $x_p$ of primes in $D$ hitting row $i$ before and after the edit respectively. Write $A=\{z\le1\}$ and $G_i$ for the old total weight of edited primes above $\sqrt T$ hitting $i$. The finite comparison is
$$
\begin{split}
 J&=\mathbb E[1_A V(V-U)]\\
 &\le\mathbb E(V-U)_+=\mathbb E(U-V)_++\mathbb E(V-U)\\
 &\le D_0+\mathbb E G+\sqrt{\tau'\mathbb E(U-V)^2}+\mathbb E(V-U).
                                                               \tag{2}
\end{split}
$$
Indeed $V\le1$ on $A$, and where $z'\le1$ we have $U-V\le1-z+G$. On the remaining sites apply Cauchy–Schwarz. New upper primes cannot reduce the cost.

For different primes all four old and new combinations have the same joint count up to rounding. At a single edited prime the two occurrences are disjoint. Consequently
$$
 \mathbb E(U-V)^2=2d+O(L^{-2}),\quad
 \mathbb E UV\le m^2+O(L^{-2}),\quad
 \mathbb E(V-U)=O(T^{-1/2}/L).
$$
Off-diagonal errors cost at most a constant times $(\sum_{p\le\sqrt T}x_p)^2/T=O(L^{-2})$. Also $\mathbb E G=g+O(1/L)$.

It would be unsafe to drop the old exceptional sites directly from the second moment of $V$. Instead use the complementary primes. On $A$, every incident pair $p\in D,q\notin D$ satisfies $pq\le T$. Hence
$$
 \mathbb E[1_A V(z-V)]
 \le\sum_{p\in D}\frac{x_p}p\sum_{\substack{q\le T/p\\q\notin D}}\frac{x_q}q
       +O(1/L)=m(1-m)-d+O(1/L).                            \tag{3}
$$
Every prime of $D$ lies below or at $T/p$, giving the full subtraction of $m$. Aggregate rounding costs $T^{-1}\sum_{p\in D}x_p\sum_{q\le T/p}x_q\ll m/L$.

Now $\mathbb E[1_{A^c} V]\le\tau+\mathbb E(z-1)_+\le\tau+D_0+O(1/L)$, so
$$
 \mathbb E[1_A V z]\ge m-\tau-2D_0-O(1/L).
$$
Subtract (3) and the upper bound for $\mathbb E UV$. This gives $J\ge d-\tau-2D_0-O(1/L)$. Inserting this in (2) proves (1).

For comparison, if only a fixed band below the square root of harmonic mass $\delta$ is edited, one can retain all other valuations by CRT. At most $2T\delta+O(\sqrt T)$ positions need change. Thus $f'\le f+2T\delta+O(\sqrt T)$. When the band is bounded away from price zero and the original error and density are $o(\delta)$, the linear dependence in the lower bound has the right order, conditionally on such a first table.


### 2. A reverse estimate measured inside actual quotient grids

Let $J'_v=\{i:v\mid n'+i\}$, $h'_v=|J'_v|$. The $h'_v$ consecutive quotients $(n'+i)/v$ have $F'_v$ distinct labels using primes strictly below $h'_v$. Let $O'_v$ count just the quotients with local radical above $h'_v$, so $O'_v\le F'_v$.

**Theorem B.** Fix $0<a<b<1/2$ with $b<2a$. Suppose all first-power edits lie in $[T^a,T^b]$. Then
$$
 \boxed{\displaystyle \sum_{p\in D}1/p
 \ll \Delta+1/L+T^{-1}\sum_{p\in D}O'_p .}                 \tag{4}
$$
There is also a two-prime version. Fix $0<c_1<c_2<a$ with $b+c_2<\min(1-b,2a)$. For primes $l$ in $(T^{c_1},T^{c_2}]$,
$$
 \boxed{\displaystyle \sum_{p\in D}1/p
 \ll \Delta+1/L+T^{-1}\sum_{p\in D,l}O'_{pl} .}             \tag{5}
$$
Constants can depend on the fixed exponents. The old oversize fraction and new deficit are both absent. In particular we can edit the two Frozen Grids bands together using $a=.31,b=.49$ and test with $(c_1,c_2)=(.002,.004)$. These tests use longer grids than the original $pq$ cells. They do not imply the same bound for the original short cells alone.

**Proof.** Treat (4) by setting $l=1,c_2=0$ and omitting the auxiliary prime. Choose an open interval $(w_-,w_+)$ strictly inside
$$
 (\max(b+c_2,1-2a),\,1-b-c_2).
$$
Choose a fixed integer $k$ so large that $(1+1/k)w_+<1-b-c_2$ and $w_+/k<a$, also $w_+/k<c_1$ when using a second prime. Use marker primes of prices in $(w_-/k,w_+/k)$. They are never edited.

On **every** grid $J'_{pl}$ a fixed positive fraction of rows contain at least $k$ distinct markers. To see this, let $M$ count marker hits on the grid. For $j=k,k+1$ the means of $(M)_j$ tend uniformly to $(\log(w_+/w_-))^j$, where $(M)_j$ is the falling factorial. CRT gives the reciprocal products, with total rounding $O(T^{(k+1)w_+/k}/h'_{pl})=o(1)$. Repeated primes have negligible reciprocal weight. For $M>R>k$ we have $(M)_k\le (M)_{k+1}/(R-k)$, so truncating at a sufficiently large fixed $R$ proves the claim.

For each $p$ the union of the marked rows has size at least $\beta T/p$ for a fixed $\beta>0$. In the two-prime case sum over $l$ and apply Cauchy–Schwarz on $J'_p$. The second moment of the number of incident $l$ is bounded since $b+2c_2<1$ (from $c_2<1-2b$ and $c_2<b$). Assign each distinct marked row to just one of its eligible $l$ for that $p$. Denote the resulting row set by $M_p$. Put $R_p=\sum_l O'_{pl}$.

Take a small fixed $\eta>0$ with $w_->b+c_2+\eta$ and $w_->1-2a+\eta$. Delete the common exceptional set $B=\{i:|z_i-1|>\eta\}$, of relative size $O_\eta(\Delta+1/L)$ by §1. At $i\in M_p\setminus B$ the true old radical has a factor of price $>w_-$ composed of markers. Every remaining old prime has price at most $1+\eta-w_-<1-b-c_2$ and their total price is less than $2a$. Thus all old primes are below $h'_{pl}$, including the markers, and at most one old prime is edited. The new phase of $p$ is false at the old start, so $p$ itself was absent.

After passing to the new quotient by $pl$, the original radical is retained except possibly for $l$ and one removed edited prime $q\ne p$. The discarded price from $l$ is at most $x_l$ (take $x_1=0$). If the new local radical is at most $h'_{pl}$, then
$$
 1-\eta-x_l-x_q \le 1-x_p-x_l+o(1).
$$
For $\eta<a/3$, a removed $q$ is necessary and $x_q\ge x_p-2\eta$. In particular, several smaller changes cannot jointly pay for this row.

Define $D_{\ge t}=\{q\in D:x_q\ge t\}$ and $\lambda(S)=\sum_{q\in S}1/q$. For different $p,q$ the intersection of the new $p$ class and the old $q$ class has size at most $2T/(pq)$. We have proved
$$
 \beta\le (p/T)(R_p+|J'_p\cap B|)+2\lambda(D_{\ge x_p-2\eta}). \tag{6}
$$
In using this bound omit $p$ itself in the actual intersections. Adding $1/p$ on the right only enlarges it.

Partition $[a,b]$ downwards in bins of a fixed width $h$ (shorten the last bin). Choose $h$ small, then decrease $\eta$ if necessary, so the reciprocal mass of all primes in any enlarged bin of width $h+2\eta$ is eventually below $\beta/4$, by partial summation. The earlier choice of $\beta$ is independent of $\eta,h$. For $p$ in bin $j$, the last term in (6) is at most $\beta/2$ plus twice the edited mass of earlier bins. Multiply by $1/p$, sum within the bin, and iterate over the **fixed** number of bins. This yields, with $\lambda=\lambda(D)$,
$$
 \lambda\ll T^{-1}\sum_{p\in D}R_p+\mathbb E[1_B N'_D],
 \qquad N'_D(i)=\sum_{p\in D}1_{i\in J'_p}.
$$
We have $\mathbb E(N'_D)^2\le2(\lambda+\lambda^2)\ll\lambda$ by CRT. Cauchy–Schwarz followed by absorption gives (4) and (5). This proof handles all edits jointly, including cycles within a bin.

Each counted local overshoot is an original singleton of the new table. Indeed, if the original label repeated, all copies would occur on the grid with identical projected label. The theorem counts distinct sites within each grid. It makes no disjointness assumption across grids.


**Physical union strengthening.** Let $U$ be the union of all the counted local overshoot positions, counting each original row once even across different $p$ and $l$. Then
$$
                  \lambda(D)\ll\Delta+1/L+|U|/T.              \tag{7}
$$
Indeed in (6) one may replace $R_p$ by $|J'_p\cap U|$, since the marked set was a union before assigning partners. Run the same bin argument with $B\cup U$ as the exception. Consequently every coordinated edit of a fixed positive harmonic mass in these bands forces linearly many **different physical singleton outputs** in the second table if the first has $\Delta=o(1)$. For example the first table can start at zero. No hypothesis of small $f'/T$ or of independence is used.

### 3. Original short cells, with all multiplicities retained

Return to one start. Let $P=(T^{.48},T^{.49}]$ and $Q=(T^{.31},T^{.32}]$ denote prime bands. Set $S=\sum_{p\in P,q\in Q} F_{pq}$ and $N_P,N_Q$ for the corresponding hit counts. Write $\delta=f/T$. The representative and Hölder bound of the handoff gives $S/T\ll\delta^{1/6}$ at arbitrary height. We have the additional estimate
$$
               \boxed{S/T\ll\delta+\Delta+1/L.}               \tag{8}
$$
It does not charge a fractional power of the singleton density. The deficit term cannot simply be discarded.

**Proof.** Let $E$ be the original singleton rows, $A=E^c$ for this section, and $V=\sum_{p\in P}x_p1_{p\mid n+i}$. On $A$ we have $z\le1$, $V\le1$, and $N_PN_Q\le1$, since two primes of either band together with one of the other exceed $T$. Also $\mathbb E[1_E z]\le\delta+D_0+O(1/L)$. Use **all** second primes different from the first. Define
$$
 C_i=\sum_{p\in P}x_p1_{p\mid n+i}\sum_{q\ne p,\ q\le T/p}x_q1_{q\mid n+i}.
$$
The unconditional mean is $\sum_{p\in P} x_p(1-x_p)/p+O(1/L)$ by the same rounding as (3), including a negligible diagonal deletion. On $A$, the inner sum for each hit equals $z-x_p$. Thus
$$
 \mathbb E[1_A C]\ge \mathbb E V-\mathbb E[1_E z]-D_0-
               \sum_{p\in P}x_p^2\Pr(p\mid n+i).
$$
Subtraction gives $\mathbb E[1_E C]\ll\delta+\Delta+1/L$. Since $C_i\ge .48\cdot .31\,N_PN_Q$, this pays for **all** singleton incidences even if some singletons carry many pairs. Every nonsingleton label seen on a grid has all its copies there with the same projected name, and serves at most one pair. Their total is at most $f$. This proves (8).

There is a finite alternative. For each cell count only projected labels on rows where $N_P=N_Q=1$. The resulting $S^\sharp$ satisfies $S^\sharp\le f$ exactly. The sites of any one original label agree on all these tests and belong to at most one retained cell. The omitted incidences can concentrate, which is why the unfiltered calculation above is useful.

### 4. An unconditional one-word test

Here we spell out how to eliminate optimization of the two phase vectors. Let $A$ now denote the low-prime data through $H=\lceil T^{.21}\rceil+2$, retaining valuations up to the first power exceeding $T$. Equality at a cap never aliases two positions as at most one position attains it. Each candidate cell is determined by its two phases and $A$. Its consecutive quotients have length $h_{pq}=T/(pq)+O(1)$ and $h_{pq}<p,q$. All local valuations are exactly the low valuations on the original sites with the indicated cutoff. Joint CRT realizes all the proposed choices.

There is a deterministic decoding of the two phase vectors from $A$ alone with reciprocal error $O(\Delta+1/L)$. Here is a short self-contained version. Use $X_i=\min(1,\log_T[n+i]_{\ell\le T^{.21}})$ with prime $\ell$. For $x=x_p\in[.31,.49]$ test each class modulo $p$ for the frequency of $|X_i-(1-x)|\le\eta$, for a sufficiently small fixed $\eta$. Output a class of greatest frequency, breaking ties by smallest representative. Delete the common rows where $|z_i-1|>\eta/4$ or $\log_T s_i-z_i>\eta/4$. The higher powers are handled as in §1, so their combined exceptional density is $O_\eta(\Delta+1/L)$.

On every $p$ class, a fixed proportion have at least 20 marker primes with prices between $(1-x-.12)/20$ and $(1-x-.10)/20$. The 20th and 21st factorial moments give this uniformly as in §2, since $21(1-x-.10)/20<1-x$. On the true class outside the deletion, the product of the markers and $p$ leaves price at most $.12+\eta/2$. Thus only $p$ is above the low cutoff, to the first power, and these rows pass the test.

On any false class outside the deletion, a passing row has a complementary product $r=s_i/[n+i]_{\ell\le T^{.21}}$ coprime to $p$, with primes above $T^{.21}$ and $|\log_T r-x|\le2\eta$. The sum of $1/r$ over all such integers is $O(\eta+1/L)$. Indeed only boundedly many factors are possible, and fixing all but one leaves a prime price interval of length at most $4\eta$. Since $pr<T$ with a fixed power margin for $\eta<.005$, the frequency on that class is at most twice this reciprocal sum. Choose $\eta$ small after fixing the positive marker proportion. On each erroneous prime either its true or its selected class then has a fixed positive deleted fraction. Summing only over erroneous primes and using the second-moment absorption at the end of §2 proves the claimed linear error.

Write $\widehat S(A)$ for the count computed using only these decoded phases, and likewise $\widehat S^\sharp(A)$. A wrong pair costs at most $2T/(pq)$ in the unfiltered count. In the filtered count, tested rows of correctly decoded pairs can also change membership when they hit an old or new erroneous phase. There are at most $O(T\sum_{\rm errors}1/p)$ such rows, and each contributes to at most one retained cell per table. Thus
$$
 \boxed{\displaystyle
  \widehat S(A)/T\ll \delta+\Delta+1/L,\qquad
  \widehat S^\sharp(A)/T\le\delta+O(\Delta+1/L).}             \tag{9}
$$
The Boolean supplement compresses the decoder input to one bit per position and proves resilience to adversarial bit changes. Counting local names still uses the full low table.


### 5. The normalization step and exactly what a proof still needs

For completeness here is a qualitative descent independent of the other archived results. Suppose $\delta\to0$. Fix an integer $k\ge3$, and use all products $d_*$ of $k-1$ distinct primes in the single band
$$
       T^{1/(2k)-1/(4k^2)}<q\le T^{1/(2k)}.
$$
Its harmonic mass tends to a positive constant depending on $k$, so $\Lambda=\sum_{d_*}1/d_*$ does too. Write $N$ for the hit count in the band, $Z=\binom N{k-1}$ and $B_i=\sum_{p\le\sqrt T,\ p\mid n+i} x_p$. We have $\|Z\|_{2k/(k-1)}=O_k(1)$ by counting tuples through order $2k$ with product at most $T$, and $\|B\|_2=O(1)$ by weighted pair counts. Thus
$$
 \mathbb E[1_E ZB]\ll_k \delta^{1/(2k)},\qquad
 \mathbb E[1_{D_*} Z]\ll_k \delta^{1/2}
$$
where $E$ is the singleton set and $D_*$ contains one representative per name. Each grid $J_{d_*}$ has full label count at most $|D_*\cap J_{d_*}|$. Averaging with weights $1/(d_*\Lambda)$ yields a grid with both this count divided by $h_{d_*}$ and its average of $1_E B$ tending to zero.

Its log length divided by $L$ lies between $1/2+1/(2k)+o(1)$ and $1/2+3/(4k)+o(1)$. The first-power log to base $T$ of the quotient through $\sqrt T$ has mean $1/2+O(1/L)$ by the ordinary interval count. It is bounded by $B_i$ everywhere and by $\log_T(T/d_*)$ off $E$, because the full old label is at most $T$ there. All these primes are below the new cutoff. Subtract the mean, paying the possible excess on $E$ by the selected average of $1_E B$. The new deficit in units of its own log length is $O(1/k)+o_k(1)$. Choose increasing $k$ by a diagonal sequence. This gives actual normalized collapsing intervals, with no assumed rate. In particular this argument does not use a distributional limit for prime factors.

As $\sum_{p,q}h_{pq}/T\to\log(.49/.48)\log(.32/.31)>0$, a uniform positive lower bound for the **unfiltered** $\widehat S(A)/T$ over all low tables is now equivalent to #461. One direction uses (9) and the descent. The other applies a putative uniform linear bound to each actual consecutive quotient. No such lower bound is established here.

For the filtered variant, the same forward implication from a uniform filtered lower bound follows from (9). A filter could delete a large proportion of the labels, so only the unfiltered equivalence is used here.

### 6. An additional test based on the whole population

For a **fixed** first start, let a proposed phase vector on $P,Q$ replace the old phases, holding all other first-power phases fixed. Any lift of these data can be used. Let $\mathcal U$ be the union of the local radical overshoots on **all** its grids $J'_{pl}$ with $p\in P\cup Q$, and $l$ as in (5). Let $S'$ use its original short cells. Combining (7) with the cost per affected short cell gives
$$
      |S-S'|/T\ll \Delta+1/L+|\mathcal U|/T.                 \tag{10}
$$
In particular an optimization over replacement words, allowing even non-normalized replacements, cannot lower the short-cell density by a fixed amount without paying a fixed fraction of the entire parent population in different local overshoots. This statement is about differences of genuine counts. The cost on the right is a union, not a sum with repeated incidence. At the unmodified word this union is contained in the old singleton set, so it is small under collapse. That is the surviving case. The test requires the indicated background for the long grids. Knowing just the original low table through $T^{.21}$ does not supply it.

### 7. Audit of the two handoffs

* In Frozen Grids (1), repeated rows carrying a tested giant are counted at most once and have multiplicity at most $1+e^{2h}$. On singleton rows the estimate $\mathbb E[1_Ez]\le\delta+\Delta+O(1/L)$ used in §3 pays for every giant. The estimate is uniform in numerical $h$.
* In the density interpolation, the first two moments on $(T^{.20},T^{.40}]$ give at least $(\log 2/(1+\log2)-o(1))T$ occupied sites. After discarding the old singletons there are more than $.37T$ retained sites when $\delta<.03$. The old top band $(T^{.90},T^{.99}]$ misses them. Greedily covering at least a $1/p$ fraction of the remainder per edit creates permanently distinct overshoots on the covered sites. Available harmonic mass gives $.37(1-1/1.1)>.03$. The first crossing uses at most $3\rho+O(T^{-.90})$ reciprocal mass, changes at most $(6+o(1))\rho T$ rows for $\rho\gg1/L$, and keeps the stated receiving and short grids fixed. The top edits cost $g$ in (1). For the exponents $.31,.49$ the longer grid words are also unchanged because their local cutoffs are smaller.
* The slow interpolation with $x=\log(1/\xi_0)$ and $\rho=x^{-1/2}$ is sound. At the common recomputed numerical $h'$ it gives the claimed upper bound $O((1+(Y')^{1/8}) e^{-(Y')^2})$ for $U_0(h')/T$. A physical matching defined as a restricted subset of those slots inherits it. One cannot transfer a lower estimate with an uncontrolled additive $o(1)$ through this step.
* For the original representative bound, use one representative per old name and Hölder on $1_{D_*} N_P N_Q$ at orders $6,2,3$. Products through orders 2 and 3 stay below $T$ respectively. The simultaneous-column Jensen inequality in Frozen Grids (6) is valid with the maximizing row phases chosen before the column. The converse upper bounds on this test remain unproved.
* Nested Caps §1 gives the claimed $3/4-\operatorname{Var}_\mu(u)/4$ and $1/12$ gap under the XXX carrier formula and its stated mean and endpoint assumptions. The same-table construction survives the audit. In particular the half-density word has length-weighted short-grid density $1/2+o_{\Pr}(1)$ even with extreme physical merging. See the separate nested note for the direct estimates, the conditional master assignment and the scope of the Gaussian input. Neither (1) nor (7) contradicts this control. Its randomized band is subpower and its original density stays positive.

### 8. What would distinguish a solution

Equations (1), (7) and (9) serve different purposes. The first two are lower estimates for the cost of changing the actual phase word. Equation (9) selects one candidate word from very little data. No step forces this candidate itself to make an error. An independent positive lower bound for the genuine short-cell label count at that word would suffice. The uniform linear conjecture and the existence of a vanishing-density construction both remain undecided here.


---

## Part II. How rare would the actual low-density starts have to be?

This is an independent result about the original count $f$, with no quotient tests or normalization assumption for the main upper bound. It treats the cost in CRT probability of a low-density start, including adversarial choices of a large initial portion of its phases. It does not show that the set is empty.

As context, [Yi Yu's preprint abstract](https://aixiv.online/abs/2612.00184) reports exponential concentration at fixed distance from the typical value with some positive power of $T$. Here we ask for the dependence of the exponent on a small **absolute** target density, and a reverse estimate from the true minimum. No estimate from that paper is used, and no priority claim is made.

### 1. Statement

Use integer $T\to\infty$, $L=\log T$ and $s_i=[n+i]_{<T}$ with multiplicities for $1\le i\le T$. Write
$$
 \delta_T=\min_{n\ge0} f(n,T)/T,\qquad
 P_T(u)=\operatorname{dens}\{n\ge0:f(n,T)\le uT\}.
$$
To compute these quantities it suffices to keep each prime below $T$ modulo its first power exceeding $T$. A position hitting such a power is unique for that prime. Further lifting cannot change equality of names. Hence the minimum is attained and the density exists, with the independent uniform CRT law on these powers.

**Theorem C.** There are absolute constants $C,u_0>0$ such that for every $\delta_T\le u\le u_0$ and large $T$,
$$
 \boxed{\displaystyle
 1-u-u^2-C(u^3+\log L/L)
 \ \le\ \frac{\log(-\log P_T(u))}{L}
 \ \le\ 1-u+\delta_T+C/L .}                                \tag{1}
$$
The left bound applies to every $0\le u\le u_0$ with $+\infty$ for zero probability. It remains true for the probability that the randomly fixed phases and lifts above $T^{.8}$ **admit even one** completion below $T^{.8}$ meeting the target. The right bound for this enlarged event follows from inclusion.

In particular, on **any** hypothetical failing subsequence $\delta_T\to0$, for any $u\to0$ with $\delta_T+\log L/L=o(u)$,
$$
                 P_T(u)=\exp\{-T^{1-u+o(u)}\}.                \tag{2}
$$
The same first-order exponent holds with the adaptive completion rule. A general exceptional-set bound $\exp(-T^c)$ with a fixed $c<1$ cannot contradict this conditional supply. A uniform estimate $\exp(-T^{1-u+\epsilon u})$ for some fixed $\epsilon>0$ and all sufficiently small fixed $u$ would suffice to prove #461 by (1). The sign before $\epsilon u$ matters.

**Theorem D.** Fix a sequence of actual normalized collapses, so $\delta=f/T\to0$ and $\Delta=T^{-1}\sum_i(1-\log_T s_i)_+\to0$. Keep all primes through $T^\alpha$, for $1/2<\alpha<1$, and redraw the remaining top primes independently. Then
$$
 \boxed{\displaystyle
 \frac{f_{\rm new}}T
   =1-\alpha-\frac{\alpha}{2}\log^2(1/\alpha)+o_{\Pr}(1).}    \tag{3}
$$
This is an exact response curve for a top interval of primes. No randomization of the frozen low word is assumed. A quantitative version below allows $\alpha$ to approach 1. In particular if $\delta+\Delta+\log L/L=o(u^2)$, the upper bound for the exponent in (1) improves to
$$
                  1-u-\tfrac12 u^2+o(u^2)                    \tag{4}
$$
on that sequence. There is a remaining gap of $u^2/2$ between the two second-order bounds. Neither equality at the second order nor existence of a collapse is claimed.

### 2. Counting singletons for every background

Fix arbitrary low data through $X=T^\alpha$ with $1/2<\alpha<1$, $h=1-\alpha$. Take any integer lift of the low data and let $b_i$ be its low label, capped at the first power above $T$ per prime. Set
$$
 F(v)=T^{-1}\#\{i:b_i\le T^v\},\quad
 f_0=\#\{b_i\},\quad A=\prod_{X<p<T}(1-1/p).
$$
Use $F(v)=0$ at negative $v$. The usual logarithmic prime estimate by partial summation gives $A=\alpha+O(1/L)$ uniformly. For a fixed row, top primes hit independently with probability $1/p$. The chance of exactly one hit at $p$ is $A/(p-1)$.

Two distinct top primes force a singleton, as does one hit at $p$ with $pb_i>T$. These are real positions, not incidences. The conditional mean $\mu$ of $f_{\rm new}/T$ thus satisfies
$$
 \mu\ge 1-A-A\sum_{X<p<T}\frac{F(1-x_p)}{p-1}
  = h-\alpha\int_0^h\frac{F(v)}{1-v}\,dv + O(1/L),          \tag{5}
$$
where $x_p=\log_T p$. Partial summation against the monotone function $F$ costs $O(1/L)$ independently of its jumps. More precisely an inequality written with $+O$ here allows a negative absolute error.

The upper bound is almost the same. Rows with no hit give at most $f_0$ names. All names at most $T/L$ give at most $T/L$ distinct values. Discard rows hitting the square of a top prime at expected relative cost $O(1/X)$. For a single top prime it now suffices to count rows with $pb_i>T/L$. Replacing $F(v)$ in (5) by $F(v-\log L/L)$ changes the integral by at most $2\log L/L$, by monotonicity and $0\le F\le1$. Thus
$$
 \mu\le h-\alpha\int_0^h\frac{F(v)}{1-v}\,dv
                   + f_0/T+O(\log L/L).                    \tag{6}
$$
The cap convention causes no issue for these inequalities. Hitting or exceeding it makes the old low label already larger than $T$.

A change at one top prime changes at most $2\lceil T/p\rceil$ rows and changes $f_{\rm new}$ by at most that many. The sum of squared bounded differences for the normalized count is $O(\sum_{p>X}p^{-2})=O(1/(X L))$ by dyadic summation. Thus either deviation from $\mu$ by $t>0$ has probability at most $\exp(-c t^2 X L)$ by the bounded differences inequality. Equivalently, expose the prime-power coordinates one by one, apply the bounded-interval exponential moment bound to each martingale difference and optimize the exponential parameter. The empty tail is deterministic.


### 3. Small low labels with no hypothesis on the lift

For $0\le v\le h$, uniformly,
$$
                 F(v)\le -2\log(1-v)+O(\log L/L).             \tag{7}
$$
Here are details of the elementary Selberg-square estimate to fix the constant. For $b\le T^v$ there are $N=T/b+O(1)$ consecutive quotients by $b$. If the low label is exactly $b$, its quotient must avoid every prime through $X$. Put $D=\lfloor\sqrt N/L^3\rfloor\le X$. For squarefree $d\le D$ put
$$
 G=\sum_{r\le D}\mu_{\rm M}(r)^2/\varphi(r),\qquad
 \lambda_d=\frac{\mu_{\rm M}(d)d}{\varphi(d)G}
    \sum_{\substack{j\le D/d\\(j,d)=1}}\mu_{\rm M}(j)^2/\varphi(j),
$$
using the Möbius function $\mu_{\rm M}$, and take all other coefficients zero. Then $\lambda_1=1$, $|\lambda_d|\le d/\varphi(d)\ll L$ by the Mertens product bound. Squaring the divisor sum majorizes the survival indicator. Its interval sum is at most
$$
 N\sum_{d,e}\frac{\lambda_d\lambda_e}{[d,e]}+O(D^2 L^2)
             =N/G+O(N/L^4).
$$
Indeed expanding $\gcd(d,e)=\sum_{r\mid d,e}\varphi(r)$ reduces the form to $\sum_r\varphi(r)(\sum_{r\mid d}\lambda_d/d)^2$, and the inner sum is $\mu_{\rm M}(r)/(G\varphi(r))$ for squarefree $r\le D$ by divisor inversion. Finally $G\ge\sum_{j\le D}1/j$ by grouping the latter series by radicals and allowing all powers. Thus the count is at most
$$
 \frac{2T}{b\log(T/b)}\left(1+O(\log L/L)\right).
$$
Summing over all $b\le T^v$ and comparing the decreasing summand with its integral gives (7).

By (5) and (7),
$$
 \mu\ge h-\alpha\log^2(1/\alpha)-O(\log L/L).                \tag{8}
$$
For small $h$ the main expression is $h-h^2+O(h^3)$. Take $h=u+u^2+C_1(u^3+\log L/L)$ with $C_1$ sufficiently large and $u_0$ sufficiently small. This ensures $\mu\ge u+1/L$ and $\alpha>.9$ for all large $T$. Section 2 gives the bound $\exp(-cT^\alpha/L)$ for the lower event. Even after revealing the entire word above $T^{.8}$ and allowing a best response below that point, this probability costs at most a factor $\exp(O(T^{.8}))$. To see this, first condition on the phases between $T^{.8}$ and $X$. Union bound over all low words up to $T^{.8}$ while leaving the top random, then remove the conditioning. The logarithm of the number of low words is at most $2L\pi(T^{.8})=O(T^{.8})$. Taking two logs proves the left side of (1).

### 4. Matching first order from the actual minimum

Fix a minimizing start. Its low projection has $f_0/T\le\delta_T$. The whole prescribed low word costs probability at least $\exp(-C T^\alpha)$ since its log modulus is at most $2L\pi(T^\alpha)$. Conditional on it, the expected normalized count is at most $\delta_T+1-A$, simply counting the old low names and all covered rows. Take $h=u-\delta_T-C_2/L$ with a sufficiently large absolute $C_2$. When $h>0$ the mean is at most $u-1/L$, so conditional success has probability at least $1/2$ for all large $T$. When $h\le0$ freeze the entire minimizing word at cost at most $O(T)$ in negative log probability. These two cases give the right side of (1). This argument uses neither an estimate of the true minimum nor a freely chosen value of $T/f$ on a different table.

### 5. The exact conditional profile

Return to the normalized collapsing start in Theorem D. Compare $F(v)$ on $[0,h]$ with
$$
                         F_*(v)=-\log(1-v).
$$
On every repeated row the old label is below $T$, so it contains either no top prime or one to the first power. Count the old repeated rows with top prime of price at least $1-v$ and above $\alpha$. By the true progression counts, their fraction is $F_*(v)+O(\delta+\Delta+1/L)$ uniformly. Indeed the cost of all top hits on old singleton rows is at most twice the mean old log radical there in units of $L$, which is $O(\delta+\Delta+1/L)$ by §1 of the main paper. The total interval rounding is $O(1/L)$.

On each repeated row with top prime $p$, the low price equals $1-x_p$ minus the row's old nonnegative deficit in units of $L$. Without a top prime use reference price 1 instead. The integral over $v\in[0,h]$ of the change of each threshold indicator is at most that deficit. Discarding singleton rows therefore gives
$$
 \int_0^h |F(v)-F_*(v)|\,dv\ll\delta+\Delta+1/L .
$$
Also $f_0/T\le\delta$. Equations (5) and (6) now yield
$$
 \left|\mu-h+\tfrac12\alpha\log^2(1/\alpha)\right|
     \ll \delta+\Delta+\log L/L,                            \tag{9}
$$
uniformly over the indicated top intervals. Concentration proves (3). If $\delta+\Delta+\log L/L=o(u^2)$ and $u\to0$, choose $h=u+u^2/2-o(u^2)$, making the subtracted term a sufficiently large constant times $u^3+\delta+\Delta+\log L/L$. Then $\mu\le u-1/L$. Freeze those low primes exactly as in §4 to obtain (4).

### 6. Where a true contradiction would have to enter

For $u=o(1)$ the exceptional probability is either zero or exponentially small on a nearly linear scale in $T$. Formula (1) separates these possibilities only under a stronger independent upper bound. Even a matching power of $T$ on both sides of (2) does not give emptiness. The half-density control is not a test of the collapsing limit in (3). Its projection can retain many distinct low names, which (6) explicitly keeps. The universal probability upper bound for low density, in contrast, allows that background without changes.


### 7. An exact exponent at fixed density inside a square-root fibre

The preceding gap can be removed on the residue fibres relevant to normalized collapse. In this section a **prefix** is a choice of the low prime-power data through $\sqrt T$, with the cap convention of §1. Write
$$
 \phi(h)=h-\tfrac12(1-h)\log^2(1/(1-h)),\qquad 0\le h\le1/2.
$$
This function is strictly increasing since $\phi'(h)=1-w+w^2/2\ge1/2$ for $w=\log(1/(1-h))$. Fix $0<u<\phi(1/2)$ and put
$$
                   h_*=\phi^{-1}(u),\qquad \alpha_*=1-h_* .
$$

**Theorem E.** Suppose a prefix admits at least one start $n$ with $\delta+\Delta\le\varepsilon_T\to0$. Under independent uniform completion of this prefix let $P(u\mid\text{prefix})$ be the probability that the actual full label count is at most $uT$. Then
$$
 \boxed{\displaystyle
   \frac{\log(-\log P(u\mid\text{prefix}))}{\log T}
    =\alpha_*+O_u(\varepsilon_T+\log L/L).}                   \tag{10}
$$
This is uniform over eligible prefixes. Moreover for **any fixed** $1/2\le b<\alpha_*$, keep only the primes above $T^b$ random and allow an adversary to choose the remaining phases and lifts after seeing them, subject to the square-root prefix. The probability of existence of a successful completion has the same limit and error (for sufficiently large $T$ depending also on $b$). The adversary can even choose the prefix itself from the entire nonempty set of eligible prefixes.

Thus the adaptive exponents are determined by **one** collapsing extension, without requiring the other completions to be normalized, to resemble its large-prime phases or to keep its label multiplicities. The entire square-root alphabet has only $\exp(O(T^{1/2}))$ possible words in total. Fixing one does not by itself account for the exponent $\alpha_*>1/2$.

**Upper bound on probability.** Let $F_{1/2}(v)$ be the distribution of log low labels of the chosen prefix and $F_\alpha(v)$ the corresponding function for an arbitrary extension of the prefix through $T^\alpha$. For $1/2<\alpha<1$ and $0\le v\le1-\alpha$ we have the pointwise inequality
$$
                      F_\alpha(v)\le F_{1/2}(v).
$$
There is no monotonicity requirement on $f$ itself here. Section 5 for the one good start applies at the endpoint $\alpha=1/2$ as well, since two primes **strictly** above $\sqrt T$ exceed $T$ and all the rounding bounds are uniform. Hence
$$
 \int_0^{1/2} |F_{1/2}(v)+\log(1-v)|\,dv
      \ll \varepsilon_T+1/L.
$$
By (5), **every** intermediate extension has conditional mean at least $\phi(h)-O(\varepsilon_T+1/L)$ when $h=1-\alpha$. Choose $h=h_*+C(\varepsilon_T+\log L/L)$ with a sufficiently large absolute constant. Then $\alpha>b$ eventually and the mean is at least $u+1/L$. Conditional on arbitrary random values between $T^b$ and $T^\alpha$, the probability bound $\exp(-cT^\alpha/L)$ from §2 applies for each possible low response through $T^b$. There are at most $\exp(O_b(T^b))$ such responses, even allowing every eligible prefix. A union bound is negligible on this scale. Taking logarithms gives the lower bound on the exponent.

**Lower bound on probability.** Now take $h=h_*-C'(\varepsilon_T+\log L/L)$ and prescribe the intermediate primes through $T^{1-h}$ from the good extension. By (9) the conditional mean is at most $u-1/L$, and at least half of the random top completions succeed. Prescribing these primes has negative log cost at most $O(T^{1-h})$. In the adaptive model one may simply set the free coordinates to that same extension. This proves the other side of (10).

The same proof for $u\to0$ works whenever $\varepsilon_T+\log L/L=o(u)$ with any fixed $b<1$ above the square-root cutoff. In particular $\alpha_*=1-u-u^2/2+O(u^3)$, now as a two-sided estimate up to the stated additional error.

**Quantifiers and the unresolved case.** For any hypothetical failure of #461 the normalization descent in the main note supplies a subsequence with nonempty eligible prefix sets. The proof gives a conditional asymptotic for every such set. No such set is constructed. An independent estimate excluding this probability law on every eligible prefix family would be a contradiction, but the upper bound alone permits a very sparse set of starts. Counting the prefixes as if their choices made the top primes independent in a deliberately chosen single start would be invalid.


### 8. An observable test with no implicit search for a completion

For an arbitrary prefix $A$ through $\sqrt T$ define
$$
 D(A)=\int_0^{1/2}\big(F_{1/2}(v)+\log(1-v)\big)_+\,dv .
$$
This is computed from the prefix itself. It suffices to integrate a step function plus a continuous term over at most $T+1$ intervals. The upper bound on success probability in §7 used **only** this one-sided test. In particular, for any fixed $u$ in its range and $b<\alpha_*$ as in §7, set $e=K\log L/L$ for a sufficiently large absolute $K$. Define $Q_T$ as the probability over the high data above $T^b$ that there exists a completion through $T^b$ with
$$
            f/T\le u,\qquad D(A)\le\eta_T ,
$$
where $\eta_T\ge0$ is any numerical tolerance tending to zero. Then
$$
  \frac{\log(-\log Q_T)}{L}\ge
                  \alpha_*-O_u(\eta_T+e).
$$
If a normalized failure exists, at each selected length take $\eta_T$ greater than a sufficiently large constant times $\delta+\Delta+1/L$ for the good start. Then the opposite inequality with a plus error also holds, by §7. The population in this test is defined without referring to any hidden good extension.

For example take $b=.8$. At $u=.1$ the limiting exponent forced on such a subsequence is approximately $.89443365$. An independent upper bound $Q_T\le\exp(-T^{.90})$ for all sufficiently large $T$ and **one fixed positive** tolerance would contradict the selected subsequence. Indeed a fixed tolerance eventually includes every prefix in that subsequence, and the lower probability proof in §7 still applies. This last sufficient inequality is not established. The gain requested in the exponent can be arbitrarily small but must be fixed for this argument. Measuring a few very rare words or showing only that $Q_T$ tends to zero would not suffice.

