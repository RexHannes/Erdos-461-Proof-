# Erdős #461 · Rising Sea XXX
## Repeated-label matching and a sharp obstruction at the receiving prime

Research proof for independent review. The uniform linear bound is open in this work. The new direction is to **use the receiving row itself as the next source**, without changing the integer start. This is possible with positive mass at the proposed prime ratio, and with near-total mass for smaller diverging ratios. There is a price. The receiver has a genuine repeated label and its deficit can move. The strongest conclusion is in **§§20–24**. The proposed receiver bound in the terminal window faces a universal arithmetic obstruction, even when the singleton restriction is removed. A family of healthy integer tables attains the resulting exponent with actual repeated origins. Neither result rules out a collapse.

### 1. Setup and results

Take integers $n\ge0$, $T\to\infty$, and let
$$
 s_i=\prod_{q<T}q^{v_q(n+i)},\quad
 m_s=\#\{1\le i\le T:s_i=s\},\quad
 f=\#\{s_1,\ldots,s_T\},\quad
 R=\log Y=\log(T/f),\quad L=\log T.
$$
Letters $q,g,p$ denote primes. Write $H_d=T/d$, $D_d=\log H_d$, $J_d=\{i:d\mid n+i\}$ on this interval, and $E=\{i:m_{s_i}=1\}$. Collapse means $R\to\infty$, however slowly. Normalization additionally means $D_{s_i}/L\to0$ in probability over uniform rows. Use natural logs. $P^+$ denotes the largest prime factor, with $P^+(1)=1$.

A step from $i$ to $j$ must have
$$
    s_i=cg,\quad s_j=cp,\quad c\ge1,\quad P^+(c)<g<p,
       \qquad m_{cg},m_{cp}\ge2.                                  \tag{1}
$$
Both full labels are specified. There is a separate vertex for **each occurrence**. Let $a\ge0$ require $\log(p/g)>a$. Both sides of the matching use the same set of originals. An intermediate position can be used once as a receiver and once as a sender.

**Theorem A.** Along *any* collapse, for $0\le a\le C R$ with fixed $C$, a single integral matching respecting (1) and this jump has at least
$$
        T\left(1-2\log(1+a/R)-o(1)\right)                          \tag{2}
$$
edges. There is an exact finite formula for the optimum on any chosen subpopulation, given in §2. In particular the proportion at $p/g>Y^{3/8}$ is at least $1-2\log(11/8)-o(1)=0.36309\ldots-o(1)$. For $a=o(R)$, almost every row can be both sender and receiver. The same $c$ survives every step on every path.


**Theorem B.** Assume normalized collapse and retain just repeated rows with
$$
                       T^{3/4}<g\le T^{4/5}.
$$
Their number is $(\lambda+o(1))T$ with $\lambda=\log(16/15)$. Replace $T$ in front of the bracket in (2) by $\lambda T$. This lower bound can be met on **the same source rows in each of $K$ layers**, $1\le K\le T^{1/5}$. Each layer is injective at the physical position $j$. Over the combined assignment no ordered pair $(g,p)$ is reused. Neither is any pair $(g,j)$. Both prime grids can be required to have vanishing label density and vanishing fraction of original singletons. At the two positions the labels on their respective quotient intervals agree exactly, including prime powers. Occurrence counts on the grids can differ.

For example take $K=\lfloor r\rfloor$ for the parameter of the Prime Grids handoff, $a=3R/8$, and write $A^{\rm rep}_{p,j}$ for the resulting loads. We obtain
$$
 \sum_{p,j}\min(A^{\rm rep}_{p,j},K)=\sum_{p,j} A^{\rm rep}_{p,j}
       \ge (\lambda(1-2\log(11/8))-o(1))KT.                       \tag{3}
$$
These are genuine simultaneous returns in the *repeated* population. Each used $j$ has one available target label $cp$. Its global load across the layers is at most $K$, and $(j,cp)$ can be reused across layers. The endpoint and slot rules of the handoff (H) are different.

**Further conclusions.** Section 7 supplies paths of diverging length, with the exact row continuing through each intermediate grid. Section 8 gives a uniform elementary log bound sufficient to separate the scales. Section 9 records the additional consequence of the earlier terminal estimate, isolating its dependency. With that input one may keep **all but a vanishing fraction** even at every fixed jump $Y^A$. Section 10 tests the conclusion on a common-start example and describes where the terminal problem persists.

**Guide to the terminal results.** Theorem C allows polynomially many interchangeable genuine origins. Theorem D reduces optimal capacity to an uncoloured cut to additive $o(kT)$. Theorem E gives a moving high-part load law with an explicit transfer hypothesis. Theorems F and G in §§20–24 are independent of that hypothesis. At the proposed cap $Kr$ they give the sharp worst-case retaining power $r^{-0.0860713\ldots+o(1)}$ relative to $rT$ for the indicated terminal geometry at free scales. The upper bound applies at the endogenous scales as well. The lower examples use external scales. Section 25 discusses implications.

### 2. An exact finite cut

Use any subset of original positions with repeated labels and unique largest prime occurring to the first power. Group by $c=s_i/P^+(s_i)$. In each group $\mathcal I_c$ put
$$
 N_c=|\mathcal I_c|,\qquad
 B_c(a)=\max_x\#\{i\in\mathcal I_c:x\le D_{s_i}\le x+a\}.
$$
Closed intervals correspond to **strict** jumps. The maximum number of matched pairs is exactly
$$
                         \sum_c(N_c-B_c(a)).                       \tag{4}
$$
Indeed let $[x,x+a]$ maximize the count. The sources up to $x+a$ in deficit can only use targets strictly below $x$. The difference gives the unavoidable loss $B_c(a)$. Conversely order rows by decreasing deficit, breaking ties arbitrarily. Pair rank $i$ to rank $i+B_c(a)$ when this rank exists. Otherwise a failed strict comparison would put $B_c(a)+1$ points in a closed interval of length $a$. These pairings are simultaneously injective, including across different $c$ because the target's largest prime decodes its own group. A path has no cycle by prime growth.

For any two distinct rows, every common prime power of $n+i,n+j$ has base below $T$ since it divides their nonzero difference. On an edge,
$$
 \gcd(n+i,n+j)=(s_i,s_j)=c,\qquad 2c\mid i-j
$$
when $g,p$ are odd. Here both remaining cofactors after division by $c$ are odd. The quotient label on the grid $J_g$ at $i$ is $c$, since $c\le (T-1)/(2g)<|J_g|$ whenever $H_g>2$, and after removing $cg$ the cofactor has no prime below $T$. The same holds on $J_p$ at $j$. Every old occurrence of either full label remains a copy of $c$ on its grid. No independence of grid locations is used.


### 3. Uniform occurrence and largest-prime estimates

For $D_s\to\infty$ uniformly in the start,
$$
                 m_s\le (2+o(1))H_s/D_s.                           \tag{5}
$$
Indeed the occurrences are inside an interval of $H_s+O(1)$ consecutive quotients, sifted by all primes below $T$. Write $H=H_s$ and $Q=\lfloor\sqrt H/(\log H)^2\rfloor$. With $\mu,\varphi$ the Möbius and totient functions and $c_d$ the Ramanujan sum over reduced frequencies modulo $d$, put
$$
 F(v)=\sum_{d\le Q}\frac{\mu(d)c_d(v)}{\varphi(d)},\qquad
 G=\sum_{d\le Q}\frac{\mu^2(d)}{\varphi(d)} .
$$
At every occurrence $F=G$. The distinct frequencies have circular spacing at least $Q^{-2}$ and squared coefficient norm $G$. In the Gram matrix, geometric summation bounds the absolute off-diagonal row sum by $O(Q^2\log(2Q))$ by ordering circular distances. Using $2|ab|\le |a|^2+|b|^2$ gives a sum of squares at most $(H+1+O(Q^2\log(2Q)))G$. Finally $G\ge\sum_{v\le Q}1/v$, by grouping by the radical and then summing all powers supported on each radical. This proves (5). By increasing an absolute constant the bound $m_s\ll H_s/(1+D_s)$ holds for $s\le T$.

Consequently $D_{s_i}<R$ costs $O(T/R)$ rows on a collapse. Indeed $H/(1+\log H)$ is nondecreasing on $H\ge1$, and $s>T$ can only occur once. Use $f=T e^{-R}$. Throughout we may use $R=o(L)$ by §8 or the elementary descent in the Normalization supplement §§1–3. These proofs are independent of (2).

Also, uniformly for fixed small $\delta>0$, the repeated rows with $P^+(s_i)\le T^\delta$ cost $O(\delta T)+o(T)$. When $s_i\le\sqrt T$ sum the preceding multiplicity bound and use
$\sum_{P^+(s)\le T^\delta}1/s\ll\delta L$
by Mertens. Above $\sqrt T$ use the first moment of the part through $T^\delta$ on repeated rows. The sum of its logs is bounded by
$$
                 2T\sum_{q\le T^\delta}\frac{\log q}{q-1}
                    \le 2T(\delta L+O(1)),
$$
by counting powers no larger than $T$. Repeated rows with a square of any prime above $T^\delta$ cost $o(T)$ since each such square is at most $T$ and has at most $2T/q^2$ hits.

### 4. Summing the worst window separately in every group

We give the argument with a movable floor $U\to\infty$, $U=o(L)$. Retain only repeated rows with $D_{s_i}\ge U$, $g>T^\delta$ and $P^+(c)<g$. Further deletions are allowed. For a fixed $c$ write $l=\log H_c\ge\delta L$. At any real interval $I$ of length $a=O(U)$,
$$
 \#\{i\in\mathcal I_c:D_{s_i}\in I\}
 \le(2+o(1))\frac{T}{c}
   \sum_{\substack{g>T^\delta,\ l-\log g\in I\\ l-\log g\ge U}}
                      \frac{1}{g(l-\log g)} .
$$
One may keep the band of $g$ in this bound. By the prime reciprocal estimate of Mertens, partial summation changes the sum into
$$
            \int_{I\cap[U,l-\delta L]}\frac{dv}{(l-v)v}
                   +O_\delta(1/(LU)) .                           \tag{6}
$$
For a band restrict the integral accordingly. The error follows from the $O_\delta(1/L)$ error on every subinterval and the monotone weight $1/v$. For clarity the reciprocal estimate with this error follows by partial summation of $\sum_{q\le x}(\log q)/q=\log x+O(1)$. Since the integral splits at $v=\sqrt{UL}$, a uniform upper bound including the error is
$$
 \frac{1+O_\delta(\sqrt{U/L})}{l}\log(1+a/U)
    + O_\delta\left(\frac{a}{L\sqrt{UL}}+\frac{1}{LU}\right).        \tag{7}
$$
This bound allows completely unrelated maximizing windows for different $c$.

For the leading term we need the unit budget
$$
          \sum_{\substack{c\le T^{1-\delta}\\ P^+(c)\le T/c}}
                     \frac{1}{c\log(T/c)}\le 1+o_\delta(1).        \tag{8}
$$
Here and below $o_\delta$ takes $T\to\infty$ with $\delta$ fixed. One proof counts ordinary integers up to $T$ by their unique largest prime. The prime number theorem replaces $T/(c\log H_c)$ by $\pi(H_c)$ with uniform relative error $o_\delta(1)$. The contributions with inserted prime $q>P^+(c)$ sum to at most $T$. To bound $\sum_c\pi(P^+(c))$, split at $P^+(c)=H_c/L^2$. The lower range costs $O(T/L)$ by the harmonic sum. In the upper range write $c=bq$ with $q=P^+(c)>T^\delta/L^2$, $b\le T/q^2$. Its cost is at most $T\sum_{T^\delta/L^2<q\le\sqrt T}\pi(q)/q^2=O_\delta(T/L)$. This proves (8) including the boundary.

The errors in (7) sum against $1/c$ at cost $O_\delta(a/\sqrt{UL}+1/U)$. We obtain
$$
   \sum_c B_c(a)\le T\left((2+o_\delta(1))\log(1+a/U)
                    +O_\delta(a/\sqrt{UL}+1/U)\right).             \tag{9}
$$
Take $U=R$, apply (4), then let $\delta\downarrow0$ in the missing population from §3. A diagonal choice gives Theorem A on the original table. No assumption on typical log label size was used.


### 5. Keeping the original giant band

For Theorem B use $b_0=3/4$, $b_1=4/5$. Put
$$
 \xi=e^{-R}+1/L+(TL)^{-1}\sum_i (D_{s_i})_+=o(1).
$$
A first-power log count gives $\sum_i\log\operatorname{rad}s_i=TL+O(T)$. On repeated rows the total log correction for powers is $O(T)$ by summing $2T(\log q)/q^a$ over $a\ge2$. Subtract the repeated contribution. Thus
$$
 \sum_{g\ \mathrm{in\ band}} |J_g\cap E| \ll \xi T .
$$
A repeated name intersects at most one of these grids and has exact projected label $s_i/g$. Consequently if $f_g$ counts all projected labels with cutoff $|J_g|$, then $\sum_g f_g\le f+\sum_g |J_g\cap E|$. Discarding every grid with $f_g+|J_g\cap E|>\sqrt\xi H_g$ loses $O(\sqrt\xi T)$ rows. Summing the grid sizes gives $(\lambda+o(1))T$ rows, with singleton incidences and discarded grids already accounted for.

Use $U=R$, or any $U=o(L)$ tending to infinity for which $D_s<U$ costs $o(T)$ rows. Restrict repeated rows further to $D_s\le\eta L$, for some $\eta\to0$ sufficiently slowly to lose $o(T)$ rows by normalization. In (7) now $b_0L\le l\le (b_1+\eta)L$. The harmonic sum of $1/(c l)$ over this range is $\log((b_1+\eta)/b_0)+o(1)=\lambda+o(1)$ by integration. This gives
$$
 \sum_c B_c(a)\le T\left((2\lambda+o(1))\log(1+a/U)
                   + O(a/\sqrt{UL}+1/U)\right).                   \tag{10}
$$

### 6. Parallel matchings with distinct prime pairs

Use blocks of $W=\lfloor T^{.70}\rfloor$ consecutive ranks separately for each $c$. Pair each whole block with the whole block
$1+\lceil B_c(a)/W\rceil$ blocks ahead if available, neglecting the final incomplete block. Every possible pair across those blocks differs in rank by more than $B_c(a)$, as required. The loss beyond (4) is at most $3W$ per group, at most $3WT^{1/4}=o(T)$ total. All layers keep these same input blocks.

Independently in each matched block pair and layer use a uniform bijection. The population of any given target name $cp$ is at most $1+e^{\eta L}=T^{o(1)}$. For two distinct source-layer instances whose $g$ agree, the chance the target primes agree is at most $T^{o(1)}/(W-1)$, including the case of sampling without replacement in one block. There are $O(K^2T^{5/4})$ such instance pairs since $|J_g|\le 1+T^{1/4}$. The expected number of conflicts is at most
$$
             O(K^2 T^{.55+o(1)})=o(T).
$$
Choose a realization with that bound and discard all source rows involved from all layers. Since the target row determines its prime, the $(g,j)$ constraint follows. Physical injectivity holds separately throughout each layer. This proves Theorem B.

This also gives a useful estimate when the floors are much higher. On the retained population, the loss per layer in addition to (10) is $O(T^{.95+o(1)})$. The population discarded before arranging blocks is removed only once and need not be paid once per step.

### 7. Paths, alternative prime coordinates and terminal exits

Set $1\le a=o(U)$. On one layer a matching on $N$ positions with $N-b$ edges yields $b$ directed paths, counting isolated vertices. At most $kb$ vertices have fewer than $k$ outgoing steps. In (9) or (10) we have $b=O_\delta(T(a+1)/U)$ on the retained set, since $U=o(L)$. In particular with $U=R$, the giant-band conclusion holds for all positive integers $k$ with $k(a+1)=o(R)$ on all but $o(T)$ rows in the population. Likewise on the whole population take a diagonal $\delta\downarrow0$. The path may use **the very same position** at arrival and departure, with the full $c$ unchanged for all steps. For any two different vertices of the same path, the gcd of the actual integers is $c$. Every intermediate quotient has a further occurrence of its label.


**Local version.** The sender and receiver may even be required to have the same index block. Use $b$ almost equal consecutive blocks with $\log b\le \gamma U$, $0\le\gamma<1$ fixed. In (9) and (10) replace $U$ in the main logarithm by $U-\log b$ and allow the error constants to depend on $\gamma$. Indeed group by $(c,\mathrm{block})$ and apply (5) there on an interval of quotient length $H_s/b+O(1)$, retaining the original cutoff. Its count is bounded by $(2+o(1))H_s/(b(D_s-\log b))$ uniformly. The proof of (6) now uses $1/(v-\log b)$, and the factor $1/b$ cancels on summing blocks, even when every block chooses its own worst window. The giant-band block rounding still costs $T^{.95+o(1)}$ because $b=T^{o(1)}$. For example $\gamma=1/4$, $U=R$, $a=3R/8$ still give a matched proportion at least $1-2\log(3/2)-o(1)$ of the relevant population. The actual prime grids in (1) remain those of the full interval.

**Other coordinates.** One can also use the $d$-th largest distinct prime at any fixed rank $d$, preserving the rank on replacement. Require at least $d$ prime hits larger than $T^\delta$ and no square of such a prime among repeated rows. The omitted proportion tends to zero as $\delta\downarrow0$ after the length limit. Indeed count hits between $T^\delta$ and $T^{1/3}$. Their mean is $\log(1/(3\delta))+o(1)$ and variance at most the mean plus $o(1)$ by direct pair counting. Each position has one group index $c$ after removal of the prime of rank $d$. For $a=o(U)$ use just $\sum_{c\le T^{1-\delta}}1/(c\log H_c)\ll 1/\delta$ in (7), giving loss $O_\delta(T(a+1)/U)$ inside this common population. Thus we can use **any prescribed word of rank changes**, length $k$ with $k(a+1)=o(U)$ on a fixed finite alphabet, on all but $o(T)$ rows. Use the same trimmed population for every letter. Each partial map is injective, so composing adds the losses. One may even realize all words up to length $k$ from the same starting rows if the number of prefixes times $(a+1)/U$ tends to zero. This last assertion uses the union bound over the prefixes. For a diagonal choice, first keep the finite alphabet and $\delta$ fixed. Unlike paths changing only one rank, these paths need not keep the same $c$. Each step preserves the *entire* product outside its chosen coordinate.

**An exit to the original terminal experiment.** On normalized collapse, take one layer of Theorem B in the giant band with $a=o(U)$. Keep $D_s\ge R$ as well. Let $k\to\infty$ with $k(a+1)=o(U)$ and $k\le e^{R/100}$. There is a joint choice of paths and singleton assignments with the following property. From $(\lambda+o(1))T$ actual starts, follow $k$ genuine repeated steps, then take any of $\gg r$ assigned terminal exits. At that last edge, **every one of the preceding primes on that path can replace its origin prime**, including the initial one. This is a choice of alternative origins for one slot. It does not multiply slot capacity.

Here $h=R/16$, $r=\min(R/32,\log(1/\xi))$, $w=h/r$, $V=w e^{r/4}$. The exit has $d=cP$, $h\le D_d<2h$, $j\in J_d\cap E$ with $(n+j)/d$ free of primes through $e^w$. The actual local label at $j$ on $J_P$ exceeds $H_P e^{V-2h}$. For every preceding row $i$ including the final repeated row,
$$
                  P/g_i>Y^{3/8},\qquad (n+i,n+j)=c.                \tag{11}
$$

To justify simultaneous choices, fix the partial injection first. For each final repeated row having $k$ predecessors, use the one-mark handoff on that row, excluding on every candidate line the positions divisible in translation by any of its $k+1$ path primes. There is at most one position per such prime, since they differ from $P$, are coprime to $c$ and exceed $H_d+1$. By the strip count in XXIX §3 the fractional loss is $O((k+1)w e^{-h})=o(1)$. Each prime on a path is smaller than $P$ by the deficit bound. This proves (11) once the edges are retained.

The extra conflicts needed in the handoff rounding join final rows whenever their two length-$k$ histories involve a common giant prime. The degree is $O((k+1)^2 T^{1/4})$ since at each fixed lag the ancestor map is injective. The cost with the handoff marginal trim is $O(r^2 (k+1)^2 T^{5/4-1/3})=o(T)$ by §8. All the other deletions in §§4–6 of the handoff cost $o(T)$ before scaling and are monotone under the extra exclusions. The Grids supplement §1 checks the details. Each terminal row losing all its exits costs at most one starting row by injectivity. A terminal prime $P$ cannot be a vertex of that history, and no terminal position is a repeated one. Hence, taking one origin per history, the ordered prime-pair restriction and the physical restriction within each origin prime are preserved even if that choice is made afterwards. Global slot uniqueness is inherited. The original singleton budget still applies to the final exits.


### 8. Two unconditional bounds, with different purposes

**An optimal order for the number of paths at zero jump.** At this endpoint allow deletion of one copy of a repeated largest prime as well, so $P^+(c)\le g$ and $p>g$. For all starts the entire repeated population decomposes into $O(T/L)$ strictly increasing paths, with isolated vertices allowed. No assumption on $f$ enters. For the lower example this order is necessary for some starts, even disregarding all labels equal to one.

To prove it, apply (4) at $a=0$. The number required in each group is exactly the largest multiplicity, including ties. The same cut formula holds as $s/P^+(s)$ still determines the group. For $s=cg\le\sqrt T$, (5) bounds the contribution after summing the group maxima by
$$
             \ll\frac{T}{L}\sum_{c\ge1}\frac{1}{c P^+(c)}\ll T/L.
$$
For $P^+(c)=q$ the sum of $1/c$ is at most $q^{-1}\prod_{p\le q}(1-1/p)^{-1}\ll (\log q)/q$. The label 1 separately costs $O(T/L)$. For $cg>\sqrt T$ and $g\ge L^3$ the maxima cost $O(T\sum_{c\le T}1/(cL^3))=O(T/L^2)$ by spacing. For $g<L^3$ use
$$
 \sum_{\substack{s>\sqrt T\\P^+(s)<L^3}}\frac1s
 \le e^{-\sqrt L/2}\prod_{q<L^3}(1-q^{-1+1/\sqrt L})^{-1}
 \ll e^{-\sqrt L/2}\log L,
$$
by Mertens and $\sum_{q<L^3}(\log q)/q\ll\log L$. This pays for all these rows. The exact gcd on such paths is still $c$, since consecutive prime multipliers are different even if one divides $c$. For sharpness average $n$ by CRT over the modulus $4\prod_{2<q<T}q$. At a fixed site the probability of full label 2 is $\tfrac14\prod_{2<q<T}(1-1/q)\gg1/L$. At a maximizing start at least that order of rows have this same label, so they require that many separate paths. No asymptotic conjecture is being used here.

**A short independent rate estimate.** Here we rederive a deliberately weak version of the fourth moment method of the Rising Sea VII Moments note, to make the needed rate input reproducible. For all sufficiently large $T$,
$$
                             f>T/L^{60}.                           \tag{12}
$$
This exponent has no claim to numerical improvement. Suppose otherwise. Write $\ell=\log L$, $m=\lfloor .052L\rfloor$, $X=(L-12\ell)/4$. For $-m\le j\le m$ use prime bands $X+j-1<\log q\le X+j$. Let $N_j$ count hits on the random original row and $A_j=N_j/\mu_j$ for the band reciprocal sum $\mu_j\asymp1/L$ by the prime number theorem. Use the uniform law. Let
$$
          U_0=A_0^2,\qquad U_j=A_jA_{-j},\quad
          V_j=A_{j-1}A_{-j},\quad 1\le j\le m .
$$
For any two displayed variables, the factorial version of their product (replace powers of $N$ by falling factorials, retaining the denominators) has full expectation $1+O(L^{-12})$. Indeed four distinct primes across these indices have product in $(T L^{-12}e^{-6},T L^{-12}]$, so relative rounding is $O(L^{-12})$. A collision of reciprocal draws on a band has exponentially small probability in $L$. The factorial contribution off $E$ is $O(L^{4+12-60})$ since every contributing name is at least $T L^{-12}e^{-6}$, occurs $O(L^{12})$ times, and has at most five band factors.

Use unnormalized norms on $E$. Each $\mathbb E[1_E A_j^3]\ll1$, by the third factorial bound, bounding ordinary powers on $N_j\ge3$ by a constant times factorials and paying $O(L^3|E|/T)$ elsewhere. All triples fit as each prime is below $T^{.31}$. Similarly $\mathbb E[1_E A_{-m}^5]\ll1$ since $5(X-m)<L$ for large $T$. Thus $\|A_j\|_{2,E}\ll L^{-10}$. For $U=A_v A_w$ in the display the difference of its raw and factorial squares is bounded pointwise by $O(L)U(A_v+A_w)$, also for $v=w$. Therefore
$$
      \|U\|_{2,E}^2\le 1+O(L^{-12})+O(L^{-9})\|U\|_{2,E}.
$$
All norms squared are at most $1+O(L^{-9})$ and all inner products at least $1-O(L^{-12})$ by the factorial lower bound. Hence each $\|U-U_0\|_{2,E}^2\ll L^{-9}$.

Tilt by $1_E U_0^2/\|U_0\|_{2,E}^2$. Except on tilted mass $O(L^{1+4-9})$, every $U_j/U_0,V_j/U_0$ lies within $L^{-2}$ of one. Dividing gives $A_j/A_{j-1}=1+O(L^{-2})$ throughout, so $A_m/A_0=1+o(1)$ and then $A_{-m}/A_0=1+o(1)$. This forces $\mathbb E[1_E A_{-m}^4]\ge1-o(1)$, impossible by the fifth moment and $|E|/T\le L^{-60}$. This proves (12) without any moving-scale or normalization assumptions.


### 9. A higher floor and its dependency

Taking $U=R$ above is self-contained. A stronger use of §4 is to take
$$
               U=(\log L)^{2-\epsilon},\qquad 0<\epsilon<1.
$$
For this paragraph only, use the earlier near-terminal estimate in [XXVIII](https://github.com/RexHannes/Erdos-461-Proof-/blob/fc740b63ceb099a423abf641f3506b711fcf44ed/docs/EXTERIOR_FIBRES_RS_XXVIII.md), specifically the accompanying Weights note §§3–5, 7 and 10 enclosed for checking. It gives $\#\{i:D_{s_i}<U\}=o(T)$ along collapse. This estimate involves nontrivial determinant sampling and exclusion of common rational offsets. It is separate from the elementary proof above.

To make the dependency precise, one needs removal of $o(T)$ source rows to obtain good numerical names, and the numerical transfer (1) there on $[Te^{-U},T)$ for $q\le\exp(10^{-4}\ell^2)$, $\ell=\log L$. Given these inputs, let $b=\log\ell$ and count primes of the residual quotient with logs in $(\exp(b^{3/4}),10^{-4}\ell^2/(200b)]$. Their reciprocal mass is $\mu=2b-b^{3/4}+O(\log b)$. The even Bonferroni bound at order $2\lceil25b\rceil$ costs at most
$$
 O\left(T(1+U)(e^{-\mu}+e^{-10b})+
               T\exp(-.001\ell^2+\mu)\right)=o(T)
$$
for the zero-hit incidences. Indeed every squarefree product used is in range, the independent main term has the indicated factorial tail, and the weighted errors sum to at most the last term. Actual full names give zero hits, so the stated trim follows. The terminal input is used only for its small-deficit bound. No conclusion about physical assignment is imported from it.

By (12), $R\le60\ell$. Thus for every fixed $A>0$ one can use $a=AR$ and any $k=o(\ell^{1-\epsilon})$ in the repeated paths of §7. The same applies to the localized version in blocks with $\log b_{\rm blocks}\le U/4$. A vanishing total error in the initial trim suffices, since each missing vertex is removed **before** arranging any ranks. In the terminal-exit paragraph also impose $k\le e^{R/100}$, or use the stronger construction below at zero internal jump.

### 10. A control and a precise separation

On the zero-exterior random reassignment of [XXIX §11](https://github.com/RexHannes/Erdos-461-Proof-/blob/90f6d3dab678c77ec7533cfbea23c00f19cc44c3/docs/MATCHED_TRANSPORT_RS_XXIX.md), $D_{s_i}/Z_1$ has a continuous symmetric limiting law in empirical probability and $f/T\to1/2$. Thus one may take $U\to\infty$ with $U=o(Z_1)$ and obtain $(1/2+o_{\Pr}(1))T$ repeated rows with $D_{s_i}\ge U$. Indeed at most $Te^{-U}$ of these can be singletons by counting numerical names. Sections 3–4 with $a=o(U)$ give a matching covering all but $o_{\Pr}(T)$ of this population. Strong within-population mobility by itself is compatible with a healthy example. This application uses the distribution calculation only, independently of the optimal-flow assertions in XXIX.

There is also a direct obstruction to silently narrowing our new receiving window. For **any** assignment into rows $j$ with $s_j\ge Te^{-R/8}$ at physical load at most $K$, spacing gives total traffic at most
$$
                     K f(1+e^{R/8})=o(KT).
$$
This includes all slots of the handoff. Even if the bound is imposed only per $(p,j)$ for giant $p$, the cost of singleton pairs is $O(K\xi T)$ by §5 and each repeated row has at most one such $p$. The use of full repeated targets in (3) is essential. The needed contradiction would have to come from an **independent** reason the terminal experiment has many distinct available pairs.

### 11. Polynomially many genuine origins for each terminal exit

Here we go back to the **original one-prime terminal window** and the unmodified integer start. The construction strengthens the origin quantifier in the handoff. A group of distinct complete names can pool all its assignments with no restrictions whatever on the eventual division of its slots. The order of choosing the output and choosing the origin is reversible inside each group.

**Theorem C.** Assume normalized collapse. Keep $\lambda,h,r,w,V,\xi$ as above. Fix $0<\theta<1/16$, for instance $1/20$, and put $B=\lfloor T^\theta\rfloor$. One can partition $(\lambda+o(1))T$ original positions into disjoint groups of size $B$. Each group has the same $c$ throughout and $B$ **different** giant primes $g$ in the band. Each member has full repeated label $cg$ with $D_{cg}\ge R/2$. The group is assigned exactly $B\lfloor b r\rfloor$ exits $(P,j,cP)$ for some absolute $b>0$, where
$$
 \begin{gathered}
 T^{3/4}<P\le T^{17/20},\qquad h\le D_{cP}<2h,\qquad j\in E\cap J_{cP},\\
  P^-((n+j)/(cP))>e^w,\qquad
  s_j^{(P)}>H_P e^{V-2h}.
 \end{gathered}                                                     \tag{13}
$$
Here $P^-(1)=+\infty$ and $s_j^{(P)}$ denotes the local full label of $(n+j)/P$ at cutoff $|J_P|$. The following properties hold together.

* **Every member is compatible with every assigned exit.** In particular $P/g>Y^{3/8}$ and $\gcd(n+i,n+j)=c$ for all $B$ choices. Sorting any group's rows by increasing giant gives a path of $B-1$ genuine steps of (1), and every vertex permits the same final exits. There is no lower bound $Y^{3/8}$ on each of those internal ratios.
* Each $(j,cP)$ is unique across the whole assignment. Within a group and between any groups sharing any old giant, all assigned exits use mutually different $P$ and mutually different $j$. Thus one may assign **arbitrary nonnegative integer demands** to the individual members, even after seeing all exits, as long as their sum is the group total. Assign exits in any order. The resulting allocation never repeats $(g,P)$ or $(g,j)$. Equal demands restore the original row multiplicities.
* At every used pair $(P,j)$ there are more than $e^{r/10}$ distinct tails $[c]_{>e^V}$, with $[\,]_{>z}$ retaining full powers above $z$. Hence **more than $B e^{r/10}$ distinct actual prime origins** are available there. At most one member per incoming exit can be used at a time. Even full freedom to choose these origins does not change the number of different $(P,j)$.

All powers refer to the original length. In particular the group size can be much greater than the number of positions on a single terminal line. It is the marginal distribution across many lines that makes the universal quantifier possible.


### 12. Proof of Theorem C

Keep repeated giant rows with $R/2\le D_{cg}\le\eta L$ as in §5, choosing $\eta\downarrow0$ slowly. To group rows of common $c$, separate the first, second and subsequent occurrences of each name. In each such list the $g$ are distinct. Partition into groups of size $B$, discarding the incomplete group. There are at most $T^{1/4}$ possible $c$ and at most $1+T^\eta$ occurrence lists per $c$. Total loss is $o(T)$. One could separate the lists into $T^{o(1)}$ prescribed spatial blocks as well. On the grid of $c$ all these rows have quotient $g$ times a $T$-rough integer. The argument of §3 with $Q=H_c^{1/4}$ shows their number together is $O(H_c/L)$ since all $g>T^{3/4}$.

For each row choose $P$ proportionally to $1/P$ in
$$
                 H_c e^{-2h}<P\le H_c e^{-h}.
$$
This single law is valid simultaneously for the group. It satisfies the required ratio, band constraints and normalizer $\asymp h/L$ by Mertens. Initially choose $j$ uniformly on the line $J_{cP}$ among sites satisfying the roughness condition of (13). There are $\asymp H_{cP}/w$ such sites. This is the elementary strip sieve of XXIX §3 since $h/w=r\to\infty$. More explicitly, group the primes by $w/2^{l+1}<\log q\le w/2^l$. Each strip has bounded reciprocal sum and its avoidance density is bounded below. Approximate absence on each strip by the even Bonferroni sum through $2(k+l)$ and the next odd sum. The product of the upper sums majorizes simultaneous absence. Subtract the sum of the individual upper-minus-lower gaps times the other upper sums for a minorant, by telescoping. In the independent main term the total relative gap can be made arbitrarily small by the convergent factorial tails for fixed large $k$. All moduli are at most $\exp(O_k(w))$ and each product uses each modulus at most once. The total rounding error $O((1+\log(2w))\exp(O_k(w)))$ is negligible. Bounded $w$ can alternatively use exact inclusion-exclusion.

The law gives each prime mass at most $T^{-3/4+o(1)}$. The total incoming weight at each slot $(j,cP)$ is
$$
                  \ll (H_c/L)(L/(Ph))(w/H_{cP})\ll1/r,             \tag{14}
$$
since $cP<T$ decodes its unique giant. All subsequent removals are without renormalization.

**A whole group can be excluded at once.** Choose $\tau$ with $1/4+2\theta<\tau<3/8$. For the initial distribution at fixed $c$ remove every site of marginal probability greater than $T^{-\tau}$. Of the at most $T^\tau$ such sites any two belong to at most one common line, since two common giants have product larger than the distance. Primes meeting two or more cost $O(T^{2\tau-3/4+o(1)})$. Each other line loses at most one site, costing $O(w e^{-h})$ in total. Now remove every site hit by **any** old $g$ of the group. On $J_c$ the sites hit by that $g$ are precisely $J_{cg}$ and number at most $1+T^\eta$. Their combined cost on the remaining law is at most
$$
                 B(1+T^\eta)T^{-\tau}=o(1).                       \tag{15}
$$
These exclusions are identical within the group. It would be invalid to estimate their cost by multiplying the one-line rounding error by $B$. Every retained site now has the exact stated gcd with all group members.

**Terminal restrictions.** We give the count to ensure that discarding subsequently by groups is legitimate. Every slot has $s_j>T e^{-2h}$. At repeated sites there are $O(T e^{-7R/8})$ possible rows, and at most $e^{2h}$ slots per such row since $s_j/(cP)$ is an integer at most $e^{2h}$ and determines the slot. This is $o(T)$ slots. For fixed $P$ all available slots are $O(rH_P)$ in number by harmonic summation over $H_P e^{-2h}<c\le H_P e^{-h}$. In that window discard $c$ with $\log[c]_{\le e^V}>rV$. On a dyadic interval the sum of $\log[c]_{\le e^V}/c$ is $O(V)$ by summing the powers of each prime and using Mertens. Hence these deletions cost $O(H_P)$ slots per $P$, or $O(T)$ in total. By (14) this is $o(T)$ fractional weight.

On the remaining singleton pairs, any list of at most $e^{r/10}$ tails per pair captures $o(T)$ slots uniformly. For a specified tail the part through $e^w$ is forced by $(n+j)/P$ because of the roughness condition. The remaining part of $c$ is a divisor $\le e^{rV}$ with primes above $e^w$. Write $Z$ for the count of such divisors. Since $R/L\ll\xi$ by spacing and $D_{s_i}\ge R/2$ on almost all rows, $rV=h e^{r/4}=o(L)$. On each $P$ grid the square of the cutoff is less than the grid length. Pairing divisors, counting by lcm and using Mertens gives
$$
 \sum_{j\in J_P} Z((n+j)/P)^2
 \ll H_P\prod_{e^w<q\le e^{rV}}(1+3/q+O(1/q^2))
 \ll H_P(rV/w)^3 .
$$
By §5, extended to the upper endpoint $17/20$, and Cauchy the total captured is
$$
    O\big(T e^{r/10}\sqrt{\xi}(rV/w)^{3/2}\big)
           \ll T r^{3/2}e^{-r/40}=o(T).
$$
If $s_j^{(P)}\le H_P e^{V-2h}$ then $c\mid s_j^{(P)}$ and the quotient is at most $e^V$. All such slots use the single tail of that local label. Delete those slots. These arguments justify all of (13).

**Integral allocation.** Multiply the surviving probabilities by $\mu=b_0' r$ with $b_0'>0$ sufficiently small that (14) allows one selection per slot. Independently in each slot choose one incident row with the scaled probabilities, leaving it unused with the remaining probability. Mark the row's group as owner. Before scaling the total surviving mass is $(\lambda+o(1))T$. Thus all but $o(T/B)$ groups have mean selections at least $3B\mu/4$. Their lower deviations below $B\mu/2$ cost $o(T/B)$ groups in expectation, by the variance bound for independent indicators.

A group has at most $O(B T^{1/4})$ other groups sharing an old prime. For two different selections with prescribed source rows, including a self-pair, the expected number agreeing in $P$ or $j$ is at most $\mu^2(T^{-3/4+o(1)}+T^{-\tau})$ by independence of distinct slots. The total over rows of the same or conflicting groups is
$$
      O\left(T B^2 T^{1/4}\mu^2(T^{-3/4+o(1)}+T^{-\tau})\right)=o(T).
$$
Choose a realization satisfying both aggregate error bounds. Erase all conflicting edges and discard groups below $B\mu/3$. The discarded groups cost $o(T)$ input rows. Trim remaining groups to $B\lfloor\mu/4\rfloor$ edges each.

Finally repeatedly remove all edges at any pair $(P,j)$ having at most $e^{r/9}$ distinct remaining tails, and discard any group below $B\mu/8$ edges. A pair can be removed only once. The list bound, applied with hindsight to its last tails, charges all such direct erasures together at $o(T)$. Every group lost had to suffer $\gg B\mu$ direct erasures, so the original row cost is $o(T)$. To make **exact** quotas without breaking the tail conclusion, one needs a final selection argument. This is given next.


For this larger pruning threshold use the same list calculation. The same estimate is $O(T r^{3/2}e^{-r/72})=o(T)$, since $1/9-1/2+3/8=-1/72$. At each surviving pair distinguish one edge per distinct tail. Form a bipartite multigraph of groups against two nodes per pair, distinguishing the designated and the other edges. Choose exactly $Q=B\lfloor\mu/16\rfloor$ edges per group. At every designated node require at least the floor of one fifth of its degree. This is fractionally feasible by giving each edge of a group the weight $Q$ divided by the remaining group degree, a fraction between $1/5$ and $1$ for large $T$. The degree-constrained bipartite selection is integral by the integer flow theorem, using unit edge capacities, fixed source-to-group flows and the indicated lower quotas into the sink. Equivalently subtract integer lower bounds and run augmenting paths with the resulting integer supplies. There remain at least $\lfloor e^{r/9}/5\rfloor>e^{r/10}$ distinct tails at each occupied pair for large $T$. This proves Theorem C with $b=b_0'/16$.

**How much freedom has been gained?** Choose one of the surviving exits uniformly. Conditional on its group, choose an origin uniformly and independently of the exit in that group. This realizes the true uniform original row law on the retained population. Even on revealing the whole exit including $c$ and the group, the entropy of the old giant is $\log B$ in this experiment. All these one-edge marginals come from a distribution on simultaneous, equal-demand, integral allocations by randomly permuting each group's exits among its equal quotas. The full array is dependent. In particular a proof trying to reconstruct the removed prime just from one exit, with a list of $o(B)$ and without knowing the realized allocation, fails in this experiment. The *same* terminal relation has near-total flexibility on the input side and vanishing capped support under the collapse hypothesis on the output side.


### 13. Removing origin choices from the *optimal* terminal capacity

The preceding theorem built convenient exits. The next one applies even to a collection of slots chosen by an adversary or an optimizer. It charges every genuine source occurrence and permits caps simultaneously at the physical site and at the pair consisting of the prime and the site. It does not require collapse.

**Theorem D.** Let $h\to\infty$ with $h=o(L)$ and take $1\le k=T^{o(1)}$ integral. On any integer start choose any population of repeated rows $s_i=cg$ with giant $g$ in the original band and
$$
                          8h\le D_{cg}\le\eta L
$$
for some $\eta\to0$. Let $M_c$ count the chosen occurrences. For each $c$ take **any subset** $\Omega_c$ of pairs $(P,j)$ with $P$ prime, $h\le D_{cP}<2h$, $j\in J_{cP}$. These subsets may incorporate the entire arithmetic table, including exterior tests, target classification and prime powers. They must be chosen at the level of $c$, independently of which member of the group eventually uses the pair. At this stage there is no gcd test. The prime automatically lies above $g e^{6h}$, and below $T^{17/20}$ eventually.

Let $\Phi$ be the maximum number of integral assignments with each original row sending at most $k$, each $(c,P,j)$ used at most once, and arbitrary nonnegative integer capacities $b_{P,j}$ on $(P,j)$ and $b_j$ on $j$. Enforce exact gcd $c$ and uniqueness of $(g,P)$ and $(g,j)$ globally. Unlimited capacities may be truncated at $kT$. Define
$$
 m_{\mathcal A}(P,j)=\#\{c\in\mathcal A:(P,j)\in\Omega_c\},\qquad
 W(\mathcal A)=\sum_j\min\left(b_j,\sum_P
                      \min\{b_{P,j},m_{\mathcal A}(P,j)\}\right).
$$
Then the following holds uniformly in the table, populations, admissible subsets and caps at the stated scales:
$$
 \boxed{\quad
 0\le
 \min_{\mathcal A}\left(k\sum_{c\notin\mathcal A} M_c+
                           W(\mathcal A)\right)-\Phi
                =o(kT).\quad}                                    \tag{16}
$$
One may take the minimum over subsets of the carriers with $M_c>0$. In fact **any** optimally chosen relaxed set of slots can be retained except for $o(kT)$ of its slots, under the complete within-group freedom of Theorem C for groups of size $\lfloor T^\theta\rfloor$. Use $0<\theta<1/16$ and $1/4+2\theta<\tau<3/8$ as in §12. Capacities per group are now at most $kB$, and each allocation must still respect the original row caps.

**Proof.** First pool the $k M_c$ supply at each $c$ and forget all origin restrictions. Use an edge of capacity one for each allowed incidence from $c$ to $(P,j)$, then an edge of capacity $b_{P,j}$ to the site and one of capacity $b_j$ to the sink. The finite maximum equals the minimum in (16). In a cut with source-side carriers $\mathcal A$, a site on the source side costs $b_j$, with all its pair nodes moved there for free. A site on the sink side costs the sum of the smaller of the incoming and outgoing pair capacities. The network has an integral optimizer.

Fix **any** such selected set of distinct slots. First drop $c$ with $M_c<T^{3/4}/L^2$, losing $O(kT/L^2)$ since $c<T^{1/4}$. Discard incomplete groups formed as in §12 at cost at most $O(k B T^{1/4+\eta})$, reducing the selected slots arbitrarily as needed. If the remaining size is $M'_c$, then $M'_c\ge M_c/2$ eventually. The $B$ giant factors in each group are distinct.

Trim at each $c$ those sites $j$ used more than $k M'_c T^{-\tau}$ times in its selected slots. At most $T^\tau$ sites are marked. For each $P$, if $u$ marked sites occur, the cost is at most $1+\binom u2$. Two distinct marked sites share at most one such prime. Thus at fixed $c$ the total cost is at most
$$
              \pi(H_c e^{-h})+T^{2\tau}
                  \ll H_c e^{-h}/L+T^{2\tau}.
$$
Summing gives $O(T e^{-h}+T^{1/4+2\tau})=o(T)$. A given $P$ has at most $1+e^{2h}$ distinct sites on that line. Therefore after padding the selected list at $c$ with blanks to length $k M'_c$, both site and prime frequencies for nonblank values are at most $T^{-\tau}$ for large $T$.

For each $c$ independently put the padded list in uniform random bijection with $k$ places per row. For any given place the probability of a nonblank output hit by any of the old primes in its group is $\le B(1+T^\eta)T^{-\tau}$ by (15). Delete those assignments. For any two distinct places in the same or conflicting groups, the chance of equal nonblank site or equal nonblank prime is at most $4T^{-\tau}$, allowing the removal of one object in sampling without replacement. Thus expected total deletion, including both edges of every conflict, is
$$
 \ll kT B(1+T^\eta)T^{-\tau}
           +k^2 T^{1+1/4} B^2 T^{-\tau}=o(kT).
$$
Fix a good permutation. Every retained slot is now valid for the entire receiving group of origins. Redistributing that group's slots among its rows in any way respecting $k$ cannot create an old-prime conflict. All receiver caps were inherited from the original optimizer. This proves (16). In particular an optimizing flow need not resemble the product measure used in §12.

### 14. An incidence test with no minimization

Keep $h\to\infty$, $h=o(L)$, impose at least the quotient roughness condition in (13) with $1\le w=o(h)$, and let $k\asymp h/w$. For $0<z\le1$ put
$$
          \mathcal A_z=\{c:M_c\ge z H_c/L\}.
$$
For absolute constants depending only on the comparison in $k\asymp h/w$,
$$
   c_0 z W(\mathcal A_z)-o(kT)
       \ \le\ \Phi\ \le\ W(\mathcal A_z)+C_0 z kT .                \tag{17}
$$
Indeed the omitted supply is $\le zk\sum_{c\le T^{1/4}} H_c/L=O(zkT)$. On $\mathcal A_z$ the full degree satisfies
$$
      |\Omega_c|\ll\sum_{H_c e^{-2h}<P\le H_c e^{-h}}
                 H_c/(Pw)\ll k H_c/L.
$$
Start with a maximizing selection of $W(\mathcal A_z)$ before applying source caps. Retain a fraction $c_0z$ of each selected edge. All carrier constraints now hold, so integral max flow and (16) give the lower bound.

In particular **positive-order capacity is equivalent to a positive-order count $W(\mathcal A_z)$ at some fixed positive density cutoff**. This test may use a different favorable $z$ for each sequence. It has no assignment or subset optimization. In applying the principle to (H) one can set $b_{P,j}=\lfloor Kr\rfloor$, remove the physical cap, and take the handoff population. One may even omit the terminal singleton and excess tests from $\Omega_c$ under normalized collapse. The deletions in §12 remove $o(rT)$ slots in total. A lower bound on $W$ must still be obtained without assuming it for the outputs. The right side is small under collapse by the elementary accounting of §10. The reduction isolates what would have to contradict that accounting.


### 15. A reuse law on the original table

Here we give a sharper answer at the intermediate level between a numerical slot and a physical receiver. The result is **conditional on a specified earlier arithmetic input**. It uses no random reassignment of any prime. Uniform sampling below is from the actual assigned edges, and not from the sites.

Assume normalized collapse, use $h=R/16$, $1\le w=o(h)$, $r_0=h/w$, $\ell=\log L$, and choose $Z$ with
$$
      G=\log(Z/w)\to\infty,\qquad h\le
                     Z\le \ell^{2-\epsilon_0}
$$
for a fixed $\epsilon_0>0$. Consider **any** terminal selection with $\gg r_0 T$ edges, at most $O(r_0)$ per actual repeated donor row of the giant band, and unit capacity on $(j,d)$. As before $s_i=cg$, $d=cP$, $P$ in the handoff receiving band, $h\le D_d<2h$, $d\mid n+j$, and the residual $(n+j)/d$ avoids primes through $e^w$. Neither singleton status nor a high-tail restriction is needed. For this selection let
$$
 a_Z(j,b)=\#\{\text{edges arriving at }j:[d]_{>e^Z}=b\},\qquad
 \kappa=2\log 2-1.
$$

**Theorem E, with transfer input.** On a uniform selected edge, let $N$ count the distinct primes with $w<\log q\le Z$ dividing $n+j$. Then
$$
 \boxed{\quad
 \log\!\left(a_Z(j,[d]_{>e^Z})/r_0\right)
          =N\log 2-G+o_{\Pr}(\sqrt G)
          =\kappa G+O_{\Pr}(\sqrt G).\quad}                        \tag{18}
$$
These estimates are uniform over postselection subject to the fixed mass constants. The probabilities of the normalized log loads in **any** intervals of width $o(\sqrt G)$ in log units tend to zero. This is an anti-concentration statement. Arbitrary postselection need not preserve a Gaussian distribution. The high part includes the unique inserted prime $P$, so the cell already specifies $P$. The total at $(P,j)$ can be much larger.

Apply this to Theorem C with $r_0=r$ and
$$
          Z=\min(V,\ell^{1.9}),\qquad V=w e^{r/4}.
$$
Here $Z\ge h$ eventually and $G\le r/4$. At the original cutoff when $V\le\ell^{1.9}$, the typical log load in one high part is $(\kappa/4+o_{\Pr}(1))r$. For all allowed $Z$, lists at each $(P,j)$ of size at most
$$
                \xi^{-1}\exp(-(\kappa+\epsilon)G)
$$
capture only $o(r_0T)$ total edges for every fixed $\epsilon>0$. Indeed repeated targets can be discarded by the slot count of §12, and on $O(\xi T)$ remaining pairs apply the upper half of (18) with $\epsilon/2$. Thus even $\exp((1-\kappa/4-\epsilon)r)$ choices fail at the displayed **truncated** cutoff. At $Z=h$ the list size can instead be $\xi^{-1}r^{-\kappa-\epsilon}$. If $V>\ell^{1.9}$ these results concern finer profiles. They do not bound the reuse after merging them at $V$. From $R=O(\ell)$ it would be incorrect to infer $e^{r/4}\le\ell^{O(1)}$.

### 16. The exact transfer input and why it applies

We use the good-direction estimate (1) of **XXVIII Weights §4**, with the interval extension of §10, and the common rational exclusion of its §7. The earlier file is included in the verification archive. To avoid confusing it with a result about arbitrary subsets of directions, here is the precise use. For one fixed type of good numerical $d$ with $h\le D_d<2h$, write $\mathcal D$ for the entire family. For $1\le A,Q\le\exp(10^{-4}\ell^2)$ assume
$$
 \sum_{d\in\mathcal D,\ A\mid d}\#J_{d Q}
   =\frac{T}{Q}\sum_{d\in\mathcal D,\ A\mid d}\frac1d+
                         O((T/Q)e^{-.001\ell^2}).                  \tag{19}
$$
There is no coprimality condition. By (12), $2h=O(\ell)$, so the extended interval suffices. We also use that, after omitting $o(T)$ original sources, every giant replacement of such a source in this window is good. Here is the adjustment of XXVIII §3.

Use the first type there. The canonical occupied auxiliary prime blocks with log in $[L^{.10},L^{.15}]$ and the averaging block with log in $[L^{.50},L^{.55}]$ are unchanged when exchanging giants. Their count, square and double-occupancy errors are $o(T)$ by first and second moments on the original rows. For the rich-line condition, all primes of the source in $(T^\theta,T^{1/5}]$ for fixed $0<\theta<1/5$ still divide the integer left after removing the canonical factors of $d$. If its remainder point lies on an excluded line, all these primes must agree with its rational intercept, except those dividing the denominator, which are eventually below $T^\theta$. The lines number $T^{o(1)}$ by pair counting, with slope denominator $\le T^{o(1)}$ by differences of nearby abscissae. Distinct intercepts have a common agreement set of at most $O_\theta(1)$ primes by the cross-difference bound. Delete the shared primes at total reciprocal cost $T^{-\theta+o(1)}$. The other agreement sets have bounded total reciprocal mass and maximum mass $o_\theta(1)$ by the cited common rational exclusion. Two hits from one such set cost $o_\theta(T)$ by summing squares of these masses. Fewer than two hits in the band cost an arbitrarily small proportion as $\theta\downarrow0$ by pair counting. This proves the claimed adjustment. The per-source cap now pays for discarded sources. We do **not** apply (19) to directions chosen by the matching.

### 17. Transfer of both prime patterns

Give each pair $(j,d)$ with $d\in\mathcal D$, $j\in J_d$ mass one. Record first hits through $e^Z$ separately for $d$ and $v=(n+j)/d$. The following domination is sufficient. If an event of these two hit patterns has probability $o(1)$ under two independent product laws of prime hits of mean $1/q$, **conditioned** on $v$ avoiding primes through $e^w$, its actual count with this avoidance is $o(r_0 T)$.

Here are details of the total errors. The number of recorded coordinates is at most $2e^Z$ and the sum of their reference hit probabilities is $O(\log\ell)$. At any joint monomial of at most $m=\lceil 10^5\log\ell\rceil$ coordinates, the prescribed products on both sides are at most $e^{m Z}=\exp(o(\ell^2))$. Use (19) after summing over $d$. In the comparison measure the $v$ side uses product probabilities and the exact $d$ side has mass $T/d$. There is no assertion for one fixed $d$. All monomial errors together, even with factors $3^m$, are $T\exp(-.001\ell^2+o(\ell^2))$. In this comparison model extend $d$ to **all** integers in the window for upper bounds on nonnegative events. In that full model a prescribed $A\mid d$ has harmonic mass
$$
        \sum_{T e^{-2h}<d\le T e^{-h},\, A\mid d}1/d
                          =h/A+O(e^{2h}/T)
$$
uniformly in the products used. Thus a second comparison replaces the full model by the two independent hit laws of total mass $Th$.

For clarity, to compare arbitrary events truncate to patterns with at most $m/2$ hits. Larger counts cost $o(T)$ by the factorial moment of order $\lfloor m/2\rfloor$, bounded in the full model by $Th(C\log\ell)^l/l!$ at order $l$, plus the stated negligible errors. Here $C=10$ suffices for large $\ell$. For each shorter prescribed pattern use alternating upper and lower truncations on all remaining misses, ending at total orders $m-1,m$. The sum over patterns of the gaps is bounded by $2^m$ times the moment of order $m$, hence $o(T)$ as well. In the first comparison this last moment is majorized by the full model. Only after comparing to the exact nonnegative event in the comparison model do we enlarge the set of numerical $d$. The independent avoidance factor is $\asymp 1/w$. This proves the domination, with no power of $h$ hidden in a qualitative error.

Primes above $e^w$ through $e^Z$ that are squared in $d$ or $v$ or divide both require a minor precaution when $w$ is bounded. For each fixed integer $A$ supported there, the count with $A\mid d$ or $A\mid v$ and the required avoidance is $O(Tr_0/A)$ plus negligible error for $A\le\exp(o(\ell^2))$ uniformly within the preceding margins. Use the same truncation on the avoiding primes alone in (19) and the harmonic comparison. A common prime on both sides costs $O(Tr_0/q^2)$ the same way. In particular beyond $e^{Z_0}$, $Z_0=w e^{G^{.2}}$, all three pathologies cost $o(Tr_0)$ in total. In the lower gap $e^w<q\le e^{Z_0}$ the count of prime factors **with multiplicities** on the two sides together is $o_{\Pr}(\sqrt G)$ in units of $Tr_0$. Indeed the expectation up to powers of exponent $\lceil G\rceil$ is $O(1+\log(Z_0/w))=O(1+G^{.2})=o(\sqrt G)$ in those units, and higher powers cost $o(1)$ by summing $q^{-\lceil G\rceil}$ over primes. Here $\lceil G\rceil Z=o(\ell^2)$. These estimates use only positive union bounds and may be summed over $\exp(o(\ell^2))$ tests of the indicated sizes.

### 18. Proof of the load law

Write $\mathcal R$ for primes with logs in $(Z_0,Z]$, $Z_0=w e^{G^{.2}}$. Split them in the variable $\log(\log q/Z_0)$ into strips of length one, merging the last incomplete strip into its predecessor. There are $m_1=\lfloor G-G^{.2}\rfloor$ strips. All exceptional probabilities below are transferred by §17 in units of $r_0 T$.

Under the comparison law conditioned on avoidance, the distinct combined count $N$ in the full range is a sum of independent indicators of parameters $2/q-1/q^2$. Its mean and variance are $2G+O(1)$ by Mertens. Thus $|N-2G|\le G^{.6}$ except on negligible mass. The usual independent triangular-array central limit theorem applies since summands are bounded and variance diverges. In particular the comparison law gives negligible probability to **any** interval of length $o(\sqrt G)$, by uniform convergence of distribution functions to a continuous limit after standardization. It also gives $N=2G+O_{\Pr}(\sqrt G)$. These claims transfer by the upper domination in §17, whose factor is bounded after dividing by the selected mass. The centering and variance here describe the comparison law.

Outside the exceptions of §17 the hits in $\mathcal R$ are distinct on the two sides. Write $N_l$ for the combined count through strip $l$ and $N_*$ for the total in $\mathcal R$. With negligible extra exceptions the following hold.
  
* Every suffix of $t$ strips contains at least $1.6t-O(G^{.3})$ combined hits. This follows under the product comparison by Chernoff and summing $O(e^{-c t})$ over $t\ge G^{.3}$. For shorter suffixes use nonnegativity.
* The $d$ side has a hit in the last $\lceil G^{.25}\rceil$ strips. At most $O(G^{.4})$ combined hits have $\log q>Z e^{-G^{.4}}$. These assertions follow from the first-side avoidance probability and a Chernoff upper tail in the comparison law.
* The low gap $w<\log q\le Z_0$ has $o_{\Pr}(\sqrt G)$ factors with multiplicity as proved in §17. One can use $G^{.35}$ as a deterministic upper bound at negligible cost by Markov.

**Upper bound.** At one of these slots let $X$ select the hit primes of $\mathcal R$ used by $d$ from the combined hits. Any other slot at that site with the same high part uses a selector $X'$ of those same hits. Its part through $e^w$ is forced by the site since the residual is sifted. The gap contributes at most $2^{G^{.35}}$ choices. Thus
$$
         \left|\sum_{q\in X'}\log q-\sum_{q\in X}\log q\right|
                          \le h+G Z_0.                             \tag{20}
$$
Any other slot at the pair was allowed, even one that fails the typicality tests.

Under the comparison law condition on the counts on both sides of every strip and on no common hits in $\mathcal R$. Within each strip the ordered draws for both sides have weights proportional to $1/(q-1)$, independently with replacement and conditioned on distinctness, by multiplying Bernoulli odds. This last conditioning costs $1+o(1)$ uniformly since there are $O(G)$ draws and every atom is $O(e^{-Z_0})$. The strips have reciprocal mass bounded below. If the last differing strip between selectors is $l$, there are at most $2^{N_l}$ choices of changed subsets of the columns. Reveal every draw except one differing column in that strip, chosen using indices alone. Its coefficient is $1$ or $-1$, so (20) costs
$$
                  O\big((h/Z_0+G)e^{-l}\big)
$$
by the reciprocal prime upper bound on a log interval of length $2(h+GZ_0)$, or the trivial bound one if this is large. Apply this argument before distinctness conditioning and divide by its probability.

The suffix inequality and $1.6\log 2>1$ imply
$$
     N_l\log 2-l\le N_*\log 2-m_1+O(G^{.3}).
$$
Summing the bounds over $l$ and including the unchanged selector yields expected selector count at most
$$
            \exp\big(N_*\log 2-G+\log r_0+O(G^{.3}+\log G)\big)
$$
on the indicated count vectors, since $h/Z_0\le r_0$ and $N_*=2G+o(G)$. Markov with extra log allowance $G^{.45}$ and §17 transfer this upper bound with $o(\sqrt G)$ log error. Here the event involving (20) is defined by the first-hit patterns alone. The small gap factor and the change from $N_*$ to $N$ fit within the same error scale. This proves the upper half of (18).

**Lower bound.** The surviving high part $b$ has no prime factor through $e^Z$. We have
$$
                 Z e^{-G^{.3}}\le\log H_b\le C G Z                  \tag{21}
$$
after negligible deletions. The lower bound follows from the final $d$ hit. For the upper bound account also for the forced part through $e^w$. The harmonic mass of all numerical $d$ in the window with log of this part above $GZ$ is $O((1+h)w/(GZ))$ by the prime-power first moment on dyadic intervals. Multiplication by $O(T/w)$ from the strip sieve gives $o(r_0 T)$ slots. The other factors through $e^Z$ are controlled by the preceding count and square bounds.

Over all possible $b$ in (21), $\sum H_b=O(TG)$. Indeed $b\ge T^{1-o(1)}$ and the strip sieve gives relative count $O(1/Z)$ on each of $O(G Z)$ dyadic intervals. Fix a value of $N$ in $2G\pm G^{.6}$. On $J_b$ the quotients are consecutive integers and every surviving cell $(j,b)$ must have at least $N-C'G^{.4}$ first hits in $w<\log q\le Z e^{-G^{.4}}$ for a fixed sufficiently large $C'$. Products of $\lfloor G\rfloor$ of these primes are below $H_b$ by (21), since $G e^{G^{.3}-G^{.4}}\to0$. The number of such cells for one $b$ is bounded by
$$
 \frac{2H_b (G+O(1))^{\lfloor G\rfloor}}
 {\lfloor G\rfloor!\binom{\lfloor N-C'G^{.4}\rfloor}{\lfloor G\rfloor}}
 \le H_b\exp\big(G-N\log2+O(G^{.4}+\log G)\big).
$$
The first step expands the factorial moment. The second follows by Stirling and the expansion of the binomial entropy about one half, with quadratic loss $O((|N-2G|+G^{.4}+1)^2/G)=O(G^{.2})$. Thus cells of load below
$r_0\exp(N\log2-G-G^{.45})$ take $o(r_0T)$ edges even after summing over $b,N$. The value $N$ is fixed by the site. Combined with the upper half this proves (18) and the claimed anti-concentration.

In particular at two allowed levels $Z_1<Z_2$ one may subtract the two estimates on the **same sampled edge**. If $G_1/G_2$ stays bounded below one, the log ratio of the coarser to the finer cell load is $\kappa(G_2-G_1)+O_{\Pr}(\sqrt{G_2})$. No uniform estimate on atypical children is being used.


### 19. A sharp physical control on one family of genuine starts

Here is an independent test of what it would take to pass from (18) to the full receiver. The parameters in this section are **external**. No normalization reduction, determinant estimate or hypothesis of collapse is needed.

Take $h=\log L$, $w=1$, $r_0=h$, $Z=L^{1/3}$, $G=\log Z$. Preserve all valuations of the zero start at primes $q<T$ outside $2<q\le e^Z$ and reassign those inside independently and uniformly modulo powers exceeding $T^4$. Lift by CRT to a single nonnegative start. A capped power hit has probability $o(1)$ in the whole table by a union bound. Work in probability over this choice.

Then $f/T\to1/2$. In the original giant band there are $(\lambda/2+o_{\Pr}(1))T$ repeated rows with $8h\le D_s\le \eta L$ for a sufficiently slowly vanishing $\eta$. Indeed $D_s/Z$ converges empirically to the difference of two independent copies of the sum of Poisson points with intensity $dx/x$ on $(0,1]$, just as in XXIX §11. For the old part use counts in finitely many intervals of $\log q/Z$ bounded away from zero. Products at any fixed order are $T^{o(1)}$, giving joint Poisson factorial moments by interval rounding. On the old giant population sum those counts over $g$ with $g\mid i$. Each modulus after marking $g$ is at most $T^{.8+o(1)}$, so this has exactly the same limit after normalization by the size of the band population. There is at most one old giant per position. For the reassigned word the counts on a fixed row are independent across primes. On two rows the joint law on these strips differs from the independent one in mean total variation by at most a constant times
$$
              \sum_q (1/q^2+\Pr(q\mid i-j)/q)=o(1)
$$
over the restricted primes, by bounding the row-pair probabilities by those on the whole interval divided by a fixed population fraction squared. This gives convergence of empirical proportions by the second moment. The omitted log mass through $e^{\delta Z}$ has expectation $O(\delta Z+1)$, using first powers and the convergent corrections from squares on the old and new sides. The elementary term $\log(T/i)$ is tight and the one possible prime endpoint $i=T$ costs one row. The limiting sum has no atoms since the part above $\delta$ has at most the atom of size $\delta$ at zero and the rest is independent. The signed limit is symmetric. Positive deficits above $8h$ give at most $Te^{-8h}$ names, while negative deficits are singleton. This proves both assertions.

Using just the roughness, gcd and prime conflict requirements and the singleton restriction, the packet construction gives $\gg hT$ edges with $O(h)$ per row, unit slot cap and the full group freedom. Indeed §§11–12 before the tail pruning apply to this population. To remove repeated targets here we use the following unconditional slot comparison. For any numerical $d$ in the window write $d_1$ for its part on the reassigned primes and $d_0=d/d_1$. For $j\in J_d$, necessarily $d_0\mid j$. There are at most $T/d_0$ such candidates and divisibility by $d_1$ has probability $1/d_1$. Given this divisibility, the residual $v=(n+j)/d$ has independent first hits of means $1/q$ at the reassigned primes, including primes of $d_1$, by the next lifts. The powers used in the argument fit below the word cutoff since $T e^{O(G Z)}<T^4$.

Thus the expected counting measure of these slots, for tests of the reassigned factors of $d$ and $v$, is dominated by the full harmonic comparison model of §17. For that model take truncation order $\lceil10^5 G\rceil$ since the mean is $O(G)$ and $GZ=o(L)$. The same harmonic and Bonferroni errors are $o(T)$. Ignoring the residual parity restriction for the comparison costs at most a constant. With $o_{\Pr}(hT)$ slot exceptions, the residual has a prime with log $>2h$, by the final-strip test applied to the residual. Therefore $s_j>T$, proving the singleton assertion needed for the construction. All deletions here take place before sampling slots, and one does not condition the numerical comparison on the random source names.

For any realized assignment of order $hT$ as above, let $A_j$ be the total number arriving at $j$. The sole possible giant there is the original giant of $j$, so $A_j=A_{P,j}$ on every occupied site. On a uniform assigned edge the **physical** law is
$$
        \log(A_j/h)=N\log2-G+o_{\Pr}(\sqrt G)
                 =\kappa G+O_{\Pr}(\sqrt G).                      \tag{22}
$$
Here convergence is in the joint experiment, equivalently in probability of the conditional exceptional proportions for the little-oh assertions. To check this, the preceding slot comparison proves (18) by §§17–18 without using (19). The upper bound on the small factor through $e^w$ uses only the harmonic sum or a direct parity count. The lower count of cells uses actual interval arithmetic.

For the additional step discard atypical edges in (18) and (21), at total cost $o_{\Pr}(hT)$, using the proof's upper error $O(G^{.45})$. The number $\Theta_j$ of possible high parts satisfying (21) and dividing the old $j$ is **fixed before reassignment**. One has
$$
                  \sum_j\Theta_j^2\ll T G^{O(1)}.
$$
Indeed $[j]_{>e^Z}/b$ is a distinct divisor at most $\exp(CGZ)$ with primes above $e^Z$. Expand pairs of such divisors on $[1,T]$ and bound the mean by the product of $1+3/q+O(q^{-2})$ up to $\exp(CGZ)$ starting above $e^Z$. On the actual site the new $N$ is a Bernoulli count with $\mathbb E 2^N\ll e^G$. The expected **retained** edge mass on $\Theta_j>\exp(G^{.48})$ is at most
$$
             O\left(h\exp(O(G^{.45}))
                  \sum_{\Theta_j>\exp(G^{.48})}\Theta_j\right)=o(hT),
$$
using the cell bound $h\,2^N e^{-G+O(G^{.45})}$ and the fixed second moment. Elsewhere multiplying the cell bound by $\Theta_j$ costs $o(\sqrt G)$ on the log scale. Sites where discarded edges are more than half the original mass cost at most twice the discarded mass. On the rest the retained upper bound loses a factor two and the lower bound follows from the sampled edge's own cell. This proves (22).

Thus for every fixed $\epsilon>0$ a physical cap $h e^{(\kappa-\epsilon)G}$ captures $o_{\Pr}(hT)$ of any positive-order selection, and a cap $h e^{(\kappa+\epsilon)G}$ captures all but $o_{\Pr}(hT)$. This tests the original one-giant geometry, with real repeated sources and full slot exclusion, on a healthy half-density word. This word uses $h=\log L$ while $\log(T/f)\to\log2$. It is not a counterexample. For a general start the high parts divide $n+j$, which can have no size bound in terms of $T$. The second-moment step using divisors of $j$ is then unavailable.


### 20. A universal obstruction to the fixed-prime reverse target

We drop (19), normalization, collapse and even the requirement that a slot have an origin. All results in §§20–24 are independent of the determinant transfer. Write
$$
 h=o(L),\quad w\ge1,\qquad r=h/w\to\infty,\quad u=\log r,\qquad I(x)=x\log x-x+1.
$$
This $r$ agrees with the handoff at its specific parameters. Allow **all** slots
$$
       (j,d),\quad h\le D_d<2h,\quad d\mid n+j,\qquad
                  P^-((n+j)/d)>e^w.                              \tag{23}
$$
Each slot has unit capacity. Select arbitrary fractional weights up to one. Write $A_j$ for their total at $j$ and $A_{P,j}$ for the part with $P\mid d$, $T^{3/4}<P\le T^{17/20}$. Such a prime is unique if present.

**Theorem F.** Uniformly in the common start, for $0\le\nu\le\kappa=2\log 2-1$, put
$$
      x=\frac{1+\nu}{\log 2},\qquad \delta(\nu)=2I(x/2).
$$
For every fixed $K>0$,
$$
 \boxed{\quad
 \max\left\{\sum_j\min(A_j,Kr^{1+\nu}),\
              \sum_{P,j}\min(A_{P,j},Kr^{1+\nu})\right\}
           \ \ll_K\ rT\,r^{-\delta(\nu)}(1+u)^{O(1)} .\quad}       \tag{24}
$$
In the second sum every possible prime at the same site is paid separately. At $\nu=0$ the exponent is
$$
         \delta(0)= I(1/\log 2)
             =1-\frac{1+\log\log 2}{\log 2}=0.08607133\ldots .
$$
Thus the small side of (H) follows without the label budget, the bound on singleton pairs, or information about $\xi$. Even before a receiving table is required to serve any donors, its capped capacity is already $o(rT)$. Slot counting and site counting give different typical numbers of small prime hits. The difference occurs inside the terminal length, where both sides of each numerical slot can be tested by elementary congruences.

**Proof.** Use the primes
$$
              \mathcal Q=\{q:w<\log q\le h/u^3\},\qquad
              N_j=\#\{q\in\mathcal Q:q\mid n+j\}.
$$
The reciprocal sum is $u-3\log u+O(1)$. We claim
$$
\begin{aligned}
 \#\{(j,d)\text{ in (23)}:N_j\le xu\}
      &\ll rT \exp(-2I(x/2)u+O(\log u)),\\
 \#\{j:N_j>xu\}+\sum_P\#\{j\in J_P:N_j>xu\}
      &\ll T\exp(-I(x)u+O(\log u)).
\end{aligned}                                                       \tag{25}
$$
For the second use the factorial moment of order $m=\lfloor(x-1)u\rfloor$. Products of $m$ test primes are $\le\exp(O(h/u^2))$ and coprime to $P$. On each grid the total of $\binom{N_j}m$ is at most $2H_P(u+O(1))^m/m!$, and on the full interval replace $H_P$ by $T$. Divide by $\binom{\lfloor xu\rfloor}m$, apply Stirling and sum $\sum_P H_P\ll T$.

For the first estimate let $z=x/2\in[1/(2\log 2),1]$. On $J_d$ denote the consecutive quotients by $v$. For fixed $d$ write $N(d)$ for its number of hits in $\mathcal Q$. The weight $z^{N_j}$ is
$$
             z^{N(d)}
             \prod_{\substack{q\in\mathcal Q\\q\nmid d}}
                    (1-(1-z)1_{q\mid v}).
$$
Majorize the product by the even Bonferroni sum of order $2\lceil100u\rceil$. This works for fractional coefficients by independent thinning. Multiply by the nonnegative strip majorant for avoidance through $e^w$ from §12 with a sufficiently large fixed order. The prime supports are disjoint. Rounding costs at most
$\exp(O(w+h/u^2)+O(\log(2+w)))=\exp(o(h))$
per line, since the total modulus is so bounded and each squarefree modulus occurs at most once. The comparison mean of the strip majorant is $O(1/w)$. In the other factor truncation costs $\ll e^{-100u}$ by the factorial bound with mean $\le u+O(1)$. The independent main term is at most
$$
       \exp\left(-(1-z)\sum_{q\in\mathcal Q,\ q\nmid d}1/q\right).
$$
Uniformly ignoring the primes of $d$ here would be wrong. Instead factor out the full exponential and use
$$
 z^{N(d)}\exp\left((1-z)\sum_{q\mid d,\ q\in\mathcal Q}1/q\right)
    =\prod_{q\in\mathcal Q}\big(1-\gamma_q1_{q\mid d}\big),
 \qquad
 \gamma_q=1-z e^{(1-z)/q}\in[0,1].
$$
Here $\log z\le z-1$. Majorize again by the same even truncation. In the harmonic sum over $T e^{-2h}<d\le T e^{-h}$ use $h/A+O(e^{2h}/T)$ for terms with $A\mid d$. There are $\le\exp(O(h/u^2))$ monomials. The harmonic main term is at most
$$
 h\left(\exp\left(-\sum_{q\in\mathcal Q}\gamma_q/q\right)
                       +O(e^{-100u})\right)
           \ll h\exp(-(1-z)u+O(\log u)),
$$
since $\gamma_q=(1-z)+O(1/q)$. The first rounding errors sum to $O(Te^{-h+o(h)})$ and the harmonic errors after rescaling are $T^{o(1)}$. Thus the total weight of slots is $\ll rT\exp(-2(1-z)u+O(\log u))$. Multiply by $z^{-xu}$ to get the first line of (25).

Use the first line for the low population and charge the full cap times the second line for the high population. The exponents agree since
$$
                I(x)-2I(x/2)=x\log 2-1=\nu .
$$
This proves (24). No estimate here requires $w$ bounded.

The high population in (25) can be fixed once for the whole table. Outside of it only the first line's number of slots remains across *every* feasible assignment. At $x=1/\log 2$ this gives a deterministic set of $O(T r^{-\delta(0)}(1+u)^{O(1)})$ sites with the analogous bound on giant-prime incidence, carrying all but $O(rT r^{-\delta(0)}(1+u)^{O(1)})$ available slots.


### 21. An unconditional transition at the terminal length

We give two refinements. Let $\mathcal Q,N_j,u$ be as in §20, and let $\mathfrak N$ be the standard normal distribution function. Define
$$
       C_z=\left\lfloor\exp(2u\log2+z(\log 2)\sqrt{2u})\right\rfloor,
       \qquad
       \omega_j=\#\{q:w<\log q\le h,\ q\mid n+j\}.
$$
Count all numerical slots (23) with equal weights. Their number $S$ is $(1+o(1))Th\prod_{q\le e^w}(1-1/q)\asymp rT$. Uniformly in the actual start,
$$
  \frac{N_j-2u}{\sqrt{2u}}\ \Rightarrow\ \mathcal N(0,1),\qquad
                 \omega_j-N_j=o_{\Pr}(\sqrt u).                   \tag{26}
$$
Indeed the strip bound in §12 gives relative $o(1)$ on each line by taking the fixed strip order large and then letting $r\to\infty$. Under the harmonic law for $d$, the count $N(d)$ is asymptotically normal with mean parameter $u$ and scale $\sqrt u$. Expand every fixed moment via prescribed primes as in §20. The errors cost $\exp(O_m(h/u^3)+2h-L)$ for fixed order $m$, negligible even with polynomial factors in $u$. The independent comparison has mean and variance $u+O(\log u)$ by Mertens, and normal limiting moments by expanding centered products (only pairings survive). These moments determine the law.

Given $d$, the count from $v$ in $\mathcal Q$ on the sifted line has the same marginal limit uniformly. For each fixed monomial the prescribed primes leave length $\ge e^{h-O_m(h/u^3)}$. Use both strip bounds, now with base order $\lceil u\rceil$ so the relative truncation error is smaller than any power of $1/u$, at modulus cost $\exp(O(uw))=\exp(o(h))$. Thus centered moment comparisons still apply. Primes counted on both sides have total expected count $O(1)$ by harmonic averaging of $\sum_{q\mid d,\ q\in\mathcal Q}1/q$. This proves the first assertion by the two sequential comparisons.

Omit the lines with $D_d<h+h/\sqrt u$, of total mass $O(S/\sqrt u)$. On the others each remaining prime through $e^h$ leaves log length at least $h/\sqrt u\gg w$, with the ratio tending to infinity. Its sifted hit probability on the residual is $\ll1/q$. Harmonic counting gives the same bound on the $d$ side in the aggregate. The remaining band has reciprocal sum $O(1+\log u)$, proving (26). In addition the excess of multiplicities over distinct factors in the band defining $\omega_j$ is $O_{\Pr}(1)$ on slots. On the numerical side use the prime-power harmonic sum. On a quotient line use the strip upper bound for $q^a\le e^{h/2}$, $a\ge2$. For larger powers take only the first power above that threshold for each prime and use unsifted counting. The exceptional fraction is
$$
 \ll w\left(\sum_q\min(q^{-2},e^{-h/2})+\pi(e^h)e^{-h}\right)=o(1).
$$
Here for primes already exceeding $e^{h/2}$ take the square. This also pays for unbounded valuations.

**High parts at $Z=h$.** In any selection of order $rT$ at unit slot capacity, the edge-sampled cell load satisfies the sharper local relation
$$
                   \log a_h(j,b)=\omega_j\log 2+O_{\Pr}(1),
                 \qquad b=[d]_{>e^h}.                             \tag{27}
$$
There is no use of (19). The upper estimate follows from the forced part through $e^w$ and the multiplicity assertion. For the lower estimate fix a small exceptional fraction. Except on this fraction we may suppose $\log H_b\le C h$ for a sufficiently large fixed $C$. Indeed $\log[d]_{\le e^h}$ has harmonic average $O(h)$ by summing prime powers over dyadic intervals, and each line has weight $O(H_d/w)$. Also $H_b\ge e^h$ and $\sum_b H_b\ll_C T$ in this range by the rough sieve on $O_C(h)$ dyadic intervals.

Choose a sufficiently small fixed $\epsilon>0$. With arbitrarily small additional exceptions the primes counted by $\omega_j$ up to $e^{\epsilon h}$ have product at most $e^h$. Their expected log product is $O(\epsilon h+1)$ by the two first-moment comparisons. At most a bounded number of further primes remain with arbitrarily high probability by the same comparisons and Mertens, with this bound depending on the chosen exceptional fraction. Call the shorter count $N'$. On cells with the product bound all $2^{N'}$ divisors are at most $H_b$ and divide $(n+j)/b$. Hence
$$
 \sum_{\text{such }(j,b)}2^{N'}
 \le 2\sum_b H_b
       \prod_{e^w<q\le e^{\epsilon h}}(1+1/q)
 \ll_C rT.
$$
Cells with $a_h<2^{N'}/K$ thus account for $O_C(rT/K)$ mass. Let $K$ be sufficiently large after fixing the exceptions. This proves (27) even after arbitrary positive-order selection.

For the full numerical table, (26)–(27) give
$$
     \frac1S\sum_{j,b}\min(a_h(j,b),C_z)\ \longrightarrow\
                                  \mathfrak N(z).                 \tag{28}
$$
To see it, average $\min(1,C_z/a_h)$ under slot sampling and squeeze outside a vanishing-width central band on the normal scale. The corresponding caps at $j$ or at $(P,j)$ give at most this upper limit since they merge or omit cells. No equality is asserted after that merging. Thus the scale at which a positive fraction first becomes available **within** the high parts is also accessible by elementary interval arguments. At $Z=h$ this proves a version of (18) for all starts with tight log error and removes every prior transfer assumption.


### 22. An optimal curve with the original donor counts

For clarity one can even optimize the cap in (28) at the level of complete source rows. Use Theorem D with $k\asymp r$ and allow all (23) in its carrier windows, $d=cP$. Let $\Psi_z$ be the maximum with cap $C_z$ per $(j,[d]_{>e^h})$, unit slot capacity and the original gcd and prime conflicts. Put
$$
 X_c=\frac{N(c)-u}{\sqrt u},\quad
 N(c)=\#\{q\in\mathcal Q:q\mid c\},\quad
 S_c=\#\{(P,j):(j,cP)\text{ satisfies (23)}\}
$$
where $P$ is in the indicated giant range. Then uniformly for each fixed $z$,
$$
 \boxed{\quad
 \Psi_z=\sum_{c:M_c>0}\min\{kM_c,\,
                    S_c\,\mathfrak N(\sqrt2 z-X_c)\}+o(rT).
       \quad}                                                     \tag{29}
$$
In particular, on the original handoff population under normalized collapse this is $\gg_z rT$ for every fixed real $z$. Singleton and local excess tests (13) can then be added at loss $o(rT)$ by §12. This last count uses $r\le\log(1/\xi)$ and the handoff scales. No ratio of $\Psi_z$ to its unconstrained optimum is asserted to be a universal distribution function.

**Proof.** On the full numerical table call a slot low when $N_j\le 2u+z\sqrt{2u}$. The set of low slots and a maximizing cap selection in (28) differ by $o(rT)$ slots. Indeed on cells below the transition by any fixed number $\epsilon$ of normalized units, (26)–(27) imply that all but negligible slot mass lies on cells that fit entirely under the cap. Above by $\epsilon$ the capped fraction is negligible. The remaining proportion goes to zero as $\epsilon\downarrow0$. The statistic $N_j$ is constant on each cell. Consequently **every** feasible assignment takes only $o(rT)$ slots outside the low set, and only $o(rT)$ low slots must be removed to make the low set feasible for all cell caps. These errors hold as absolute bounds even for arbitrary carrier subpopulations.

The number of low slots per $c$ is $S_c\,\mathfrak N(\sqrt2 z-X_c)$ up to errors whose absolute sum is $o(rT)$. Indeed $P$ is above $\mathcal Q$. On each sifted residual line use the uniform normal approximation from (26) at the threshold shifted by $N(c)$. Overlaps counted twice have bounded average over the full table, so changing the convention to distinct hits costs $o(rT)$ by a shrinking normal-scale window. Explicitly, discard overlaps larger than $u^{1/4}$ by Markov and use uniform convergence of the residual distribution functions on intervals of length $u^{-1/4}$ in normalized units. Each numerical slot in these sums belongs to at most one carrier. Source supply now gives the upper bound. For the lower bound take the low slots trimmed to the cell caps and apply (16) to this allowed subfamily with no other receiving caps. Its pooled optimum is just the sum of minima. Decreasing degrees by $o(rT)$ in total changes this by at most the same amount.

For the positivity claim $M_c\ll H_c/L$ by §12, while $S_c\asymp rH_c/L$ by the prime sum and the strip estimates. On the full handoff population $X_c$ is tight under original row sampling. To see this directly, sum the fixed centered moment comparisons in (26) for the original divisibility indicators on $J_g$ (length at least $T^{1/5}$), and omit the negligible singleton incidences and trimmed rows of §5. On an original repeated row the small hits are exactly those in $c$. Thus a fixed compact range of $X_c$ carries positive original mass, and every term in it contributes $\gg_z r M_c$. This proves the claim. In particular, at this cutoff the last aggregation from high parts to actual receivers cannot be justified by an unknown loss on the sending side.


### 23. A physical lower example with genuine origins

**Theorem G.** At the external scales
$$
 h=\log L,\quad w=2,\quad r=h/2,\quad V=2e^{r/4},
$$
there are nonnegative common integer starts with $f/T\to1/2$ on which the exponent of (24) is sharp. For any fixed $0\le\nu<\kappa$ one can route
$$
              \ge rT\,r^{-\delta(\nu)-o(1)}                        \tag{30}
$$
actual edges with physical cap $\lfloor r^{1+\nu}\rfloor$ at $j$, hence also at $(P,j)$. For each fixed real $z$ a physical cap $C_z$ permits $\gg_z rT$ edges. One can use at most $\lfloor r\rfloor$ edges per donor, with full labels $s_i=cg$ repeated, $T^{3/4}<g\le T^{4/5}$, $P/g>e^{6h}$, all of (13), unit $(j,d)$ exclusion, exact gcd $c$, and globally distinct $(g,P)$ and $(g,j)$. No coverage quota on individual donor rows or large-tail dispersion assumption is imposed. The conclusion is for each cap separately. This matches the capacity order on the indicated **bare** physical problem, including the critical power. It does not realize the endogenous collapse parameters.

**The word.** Put $y=e^{100h}$ and let $\mathcal B$ be the extra prime band $2V<\log q\le3V$. Reassign all primes through $y$ and in $\mathcal B$ independently and uniformly modulo powers larger than $T^4$, and preserve the zero word elsewhere below $T$. Take a single CRT lift as in §19. The small and remote bands are disjoint eventually. We record why $f/T\to1/2$ in probability. In the old and new log products from $\mathcal B$, divided by $V$, one obtains independent copies of the sum of Poisson points with intensity $dx/x$ on $(2,3]$. The ordinary and reassigned small log products divided by $100h$ give two further independent copies of the continuous law in §19, jointly independent of the first pair. This follows by the same finite-strip counts in §19, now using $V=o(L)$ for the old factorial moments and the same pair variance estimate for the combined new strips. Valuations beyond the first power are negligible on these scales. When the remote products differ on the limiting scale they determine the sign by symmetry. The only atom of equality occurs when both are empty. This event is detected by their two counts being zero. Conditional there, the small scale determines the sign with a symmetric continuous law. The contribution $\log(T/i)$ is tight. More explicitly omit a fixed small neighborhood of remote equality except for double emptiness, then let its width tend to zero. It follows that both $D_s>\sqrt h$ and $D_s<-\sqrt h$ have empirical proportions tending to $1/2$. The former contributes at most $Te^{-\sqrt h}$ labels and the latter consists of singletons. This proves the density claim.

**Numerical carriers.** Use $c=ba$ where
$$
           T^{.21}<b\le T^{.24},\qquad P^-(b)>y,\qquad
                 q\nmid b\quad(q\in\mathcal B).
$$
Then $\sum_b1/b\asymp L/h$. Indeed the rough sieve with relative error tending to zero gives harmonic mass asymptotic to $.03L\prod_{q\le y}(1-1/q)$ before the last exclusion. Removing multiples of each band prime costs at most its $1/q$ fraction times $1+o(1)$ by applying the same estimate after division. This is uniform since $3V=o(L)$. Their reciprocal mass tends to $\log(3/2)<1$.

Let $a\le e^h$ be squarefree, built from primes in $100<q\le e^{\epsilon h}$ for a sufficiently small fixed $\epsilon>0$. Set $m=\omega(a)$, where $\omega$ counts distinct primes. For a donor take all primes $g$ with $9h\le D_{cg}<10h$ and for a target take all $P$ with $h\le D_{cP}<2h$. Both prime ranges lie inside $(T^{3/4},T^{4/5}]$ for large $T$. All harmonically weighted prime sums here are $\asymp h/L$ at each $c$.

On a donor line $J_{cg}$ require the residual $(n+i)/(cg)$ to miss **all** reassigned primes. As $bg\mid i$ and $i/(bg)\le a e^{10h}<y$, the unchanged part of the label is exactly $bg$. The residual condition therefore gives exactly $cg$. On a target line $J_{cP}$ require the residual to avoid primes through $e^2$, to have exactly $m'$ distinct hits in $e^2<q\le y$ (or a specified range of counts), and to hit at least one prime of $\mathcal B$. Then (13) holds. Indeed $c$ and every band prime are below $|J_P|$, and the extra prime contributes more than $2V$ log units in the residual. This makes the original site a singleton. Since $j/(bP)\le a e^{2h}<y$, the product of all prime powers of the ordinary index $j$ above $y$ is **exactly** $bP$. It specifies $P$ and $b$. Thus at this site all possible $a$ are squarefree divisors built out of at most $m+m'$ actual primes. The full slot count at $j$ is at most $2^{m+m'}$ using a common upper bound for $m+m'$ over possible choices. This holds even if the two sets of primes overlap.

**Choosing the counts.** For $0\le\nu<\kappa$ use $m=m'=\lfloor xu/2\rfloor-2$. Then $2^{m+m'}\le\lfloor r^{1+\nu}\rfloor$. Put $\beta=I(x/2)$. We have
$$
        \sum_a 1/a\gg h\,r^{-\beta-o(1)},\qquad
        \Pr(\text{target test on the residual})\gg r^{-\beta-o(1)}. \tag{31}
$$
The probability refers to independent prime hits with means $1/q$. For the first estimate the reciprocal mass $M$ of the allowed primes is $u+O_\epsilon(1)$. Take $m$ ordered draws with weights proportional to $1/q$. The probability of any coincidence is bounded above by $\binom m2 M^{-2}\sum_{q>100}q^{-2}<1/10$ eventually. The expected log product is $\le 2\epsilon h$ eventually by Mertens. So a positive proportion gives the permitted squarefree products. Their harmonic mass is $\gg M^m/m!$. For the second estimate require the $m'$ hits to lie in that same small band, no others through $y$, and some remote hit. The product of avoidance probabilities through $y$ is $\asymp1/h$, and the hit odds $1/(q-1)$ dominate $1/q$. Remote success has limiting probability $1/3$. Stirling gives (31).

For $C_z$ instead allow each of $m,m'$ to range independently over the integers in
$$
        u+[z/\sqrt2-3,\ z/\sqrt2-2]\sqrt u .
$$
The cap still holds since $m+m'\le 2u+z\sqrt{2u}-4\sqrt u$. Now the two bounds in (31) are $\gg_z h$ and $\gg_z1$. Indeed the same estimates sum over $\asymp\sqrt u$ integers, with $M^m/m!\asymp_z h/\sqrt u$ by Stirling for fixed $\epsilon$. The donor test in both cases has probability $\asymp1/h$.


### 24. Realizing the tests and the capacities together

Here are details to account for the fact that the same low residues are used on every line in the preceding construction.

On a prescribed line $J_{a b p}$, $p=g$ or $P$, first condition on $n\bmod a$. The residue modulo $bp$ is already fixed. Hence the positions are fixed and the quotients form a consecutive interval of length $H\ge e^h-1$. Their starting residues at every reassigned prime are independent uniform residues. For a prime of $a$ this uses the next lift after imposing the congruence. The following uniform estimate applies to either first-hit test above. If $Z_H$ denotes its fraction of successful rows, then
$$
         \mathbb E Z_H=\Pr(\text{test}),\qquad
         \operatorname{Var} Z_H=O(h^{-11}).                         \tag{32}
$$
The mean is conditional on the fixed congruence, using the independent law. For the variance take two independent indices in the quotient interval. Conditional on the indices, at $q>h^{12}$ the total variation cost of replacing the pair by independent hits is at most $O(q^{-2}+1_{q\mid i'-j'}/q)$ where $i',j'$ are the quotient indices. Averaged over them the sum is $O(h^{-12}+(\log h)/H)$ by the reciprocal mass bound and the probability $\le 1/q+1/H$ of coincidence. Thus these coordinates can be replaced even in an arbitrary joint event.

For the remaining primes through $h^{12}$ compare all hits of the two indices with independent Bernoulli variables. For a prescribed monomial using products $A,B$ the error is $O(1/H)$, since even for fixed starting residues the two independently chosen indices have their separate divisibility probabilities $1/A+O(1/H),1/B+O(1/H)$. This includes shared primes. Use even and odd truncations as in §17 through total order $\lceil(\log h)^2\rceil$. All monomial errors with multiplicities cost at most $\exp(O(\log^3 h))/H$. The independent factorial tail, including factors $2^m$ at order $m$ and truncation of long patterns at half order, is smaller than every negative power of $h$ since the mean is $O(\log\log h)$. This proves (32). No comparison of all lines at once by a union bound is valid or needed.

Call a line bad if its successful fraction differs from the comparison by more than $h^{-2}$. At each $c$ the expected fraction of bad lines in either reciprocal-prime law is $O(h^{-7})$. Hence with probability tending to one all but $o(1)$ of the selected $1/c$ mass have at least half of both prime sums on good lines, by Markov twice. Intersect this event with the density conclusion of §23, taking a slowly vanishing tolerance. On every good carrier the donor population has
$$
           M_c\gg H_c/L
$$
true rows, since each good donor line supplies $\gg H_{cg}/h$ occurrences of the full name, in particular at least two. They are disjoint over all $(c,g)$ by the largest-prime decomposition. The good target lines supply at least
$$
          \gg r\,r^{-\beta-o(1)} H_c/L
$$
slots at the first caps, or $\gg_z rH_c/L$ at the critical cap. The relative errors from $h^{-2}$ are negligible. No physical cap is exceeded even if **all** these slots are used, by §23.

With $k=\lfloor r\rfloor$ the pooled optimum is therefore at least the sum of the smaller of these target counts and $kM_c$ over good carriers. The harmonic mass is
$$
       \sum_{c\ \mathrm{good}}1/c\gg L r^{-\beta-o(1)}
$$
or $\gg_z L$ at the critical cap. Here the decomposition $c=ba$ is unique. To lift this count it matters that the little-oh in (16) be small compared with (30). In this construction $\eta=10h/L$, so the proof there with $\theta=1/20$ and $\tau=.36$ loses
$$
        O(kT/L^2 + T e^{-h}+ T^{1-\epsilon_1})
$$
for some fixed $\epsilon_1>0$. This follows directly from the initial trim, the site trim and the two conflict costs. Since $r=(\log L)/2$, the error is negligible even in (30). This yields the claimed integral assignment. In this example the gap factor $P/g$ exceeds $e^{7h}$, and every retained origin is a genuine repeated row in the original and quotient experiments. This proves Theorem G.

The examples have no claim to the large-tail list property of Theorem C. In fact at a fixed occupied pair in §23 all the carriers have the same tail above $e^V$, since $bP$ and $P$ are determined. The experiment separates the cost of the window itself from the extra cost which would have to be forced by a collapsing table.


### 25. A separate control that also meets large-tail dispersion

One might seek a weaker reverse bound in (H), counting only $rT\exp(-O(r))$ of the capacity or using the large-tail requirement. There is an obstruction even to that approach at freely chosen scales. The following example is different from the extremal example of §§23–24.

Use §19 with **all** primes through $e^Z$ reassigned (including 2) and
$$
        \ell=\log L,\quad Z=L/\ell^4,\quad G=\log Z,\quad
        h=\sqrt\ell,\quad w=2,\quad r=h/2,\quad V=2e^{r/4}.
$$
Then there are common integer starts with $f/T\to1/2$ and with all but $o(T)$ of $(\lambda/2+o(1))T$ giant-band repeated origins each sending $\lfloor b r\rfloor$ edges for an absolute $b>0$. They have the compatibility of Theorem C, including polynomial-sized groups and (13), with $D_{cg}\ge8h$ and $P/g>e^{6h}$ in place of the endogenous conditions. In addition,

* even the union over **all** lines $J_d$, $h\le D_d<2h$, without any sifting, has at most $T\exp(-(\delta(0)-o(1))\ell)$ sites,
* every occupied pair may be required to have more than $\exp(.01\ell)$ different tails $[c]_{>e^V}$.

In particular the physical obstruction for these parameters is far stronger than (24). At cap $Kr$ the retained proportion can be smaller than $e^{-C r}$ for every fixed $C$. This is true at the prime-site level since the unique possible receiving giant is the giant of the ordinary index. These are **external** scales, with $R\to\log 2$. There is no requirement here of vanishing label density on all the grids.

**Proof.** The two independent continuous log laws in §19, including conditioning on a fixed original giant band, are unchanged because $Z\to\infty$ and $Z=o(L)$. The very same argument gives the claimed donor population.

For the union use $N$ equal to the count of distinct reassigned primes dividing $n+j$. A site alone has the independent Bernoulli law and the expected number above $xG$, $x=1/\log2$, is $\le T\exp(-I(x)G+O(1))$ by the exponential moment with base $x$. For the low sites count all numerical slots without sifting. As in §19 the expected measure is dominated by the harmonic model of total mass $(1+o(1))Th$, with separate independent residual marks of means $1/q$. Within this dominating measure its numerical first-side marks may be replaced by the independent model at cost $o(T e^{-G})$ for any bounded first-hit test. Indeed the order $\lceil10^5G\rceil$ Bonferroni argument of §17 has total harmonic rounding loss $T^{o(1)}$ since $G Z=o(L)$, and factorial tails $O(Th e^{-10G})$. The combined hits now have parameters $2/q-1/q^2$. Using the exponential moment with base $x/2$ bounds the expected low count by $O(Th\exp(-2I(x/2)G))$. The two exponents are equal, $\log h=o(\ell)$ and $G/\ell\to1$. Markov with a subexponential diverging slack gives the asserted union size with probability tending to one. This use of a numerical slot model is in expectation over the reassignment. It is independent of the actual donor names.

The same comparison shows that only $o_{\Pr}(rT)$ slots have no residual mark with log in $(V,Z]$, since $h/r=2$ and $V/Z\to0$. At a slot with such a mark and a giant $P$, division by $P$ leaves $c$ times that marked residual. The mark and all primes of $c$ are below the grid length. This implies both singleton status and the local excess in (13).

Let $\tau_j$ count all divisors of the part of $n+j$ through $e^V$. With probability tending to one,
$$
                  \sum_j \tau_j^2\le T\exp(o(\ell)).
$$
To justify the assertion even at unbounded start height, first cap valuations at the CRT powers. Their product expectation for the square of the divisor count is bounded by $\prod_{q\le e^V}(1+3/q+O(q^{-2}))\ll V^3$ per site. With probability tending to one no valuation reaches the cap anywhere in the table. Use Markov with slack $e^{\sqrt\ell}$. At a fixed $(P,j)$ each listed tail accounts for at most $\tau_j$ slots. The unique giant property and Cauchy with the union estimate show that **any** lists of length $\le\exp(.02\ell)$ capture at most
$$
              T\exp((.02-\delta(0)/2+o(1))\ell)=o(T)
$$
slots. This is a simultaneous deterministic bound on the good tables.

Apply §12 on these tables, using the last two deletion estimates instead of its collapse estimates. The strip supply holds since $h/w\to\infty$. The sparse conflict costs and the loss of incomplete groups are still negligible, and (14) still holds. Prune at $\exp(.02\ell)$ distinct tails and take the final integral quotas by the same reservation argument. This proves both assertions. In particular large-tail dispersion and optimal freedom among many possible origins do not imply even a weak physical reverse bound in this external experiment. Neither §19 nor this example contradicts (29), which caps each high part separately.


### 26. What can still distinguish collapse?

The proposed reverse bound (H) for the same slot experiment cannot be justified as a general capacity law. Theorem F already obstructs it on every input. Assuming collapse as an extra hypothesis could still lead to a contradiction, but that argument would have to exploit something beyond the mechanism producing (25). Merely finding a good way of choosing the donor of an exit is insufficient by (16).

Here is one remaining quantitative test which avoids asking for a fixed proportion under that cap. Work on normalized collapse with the handoff parameters. Take the repeated giant population trimmed as in §12. For $c$ in $\mathcal A_z$ of §14 let $\Omega_c$ use every slot of (23) with $d=cP$ and inserted $P$ in the handoff range. Use no source test at the receiving end. For fixed $1/8<\epsilon<1$ a sufficient reverse estimate would be
$$
  \sum_{P,j}
    \min\{\lfloor r\rfloor,\#\{c\in\mathcal A_z:(P,j)\in\Omega_c\}\}
                 \ \ge\ rT\,\xi^{\,1-\epsilon}                     \tag{33}
$$
along a subsequence, for some fixed $z>0$. Indeed every contributing site has $s_j>Te^{-2h}$, so the repeated sites cost $O(rT e^{-7R/8})$ using just spacing. This term is $o(rT\xi^{1-\epsilon})$ since $\xi\ge e^{-R}$ and $1-\epsilon<7/8$. If counting singleton slots only in (33), one may allow every fixed $0<\epsilon<1$. Singleton pairs cost $O(rT\xi)$ by §5. Thus for the stated range there is a contradiction, independent of the assignment theorem. In using (33) at small mass one must not drop an unspecified $o(rT)$ from (16) or (17). Alternatively use $rT e^{-r/2}$ on the right, which dominates both adverse terms and remains far below (24).

The smaller target is compatible with the universal **upper** bound. There is no corresponding general **lower** bound at the last external scale in §25. The extra information must concern the actual relation between the density, the ordinary population on the prime grids and the residual roughness. The near-complete repeated paths give a way to move among real inputs. Each point of such a path can remain repeated, while the final destination of the terminal experiment is a singleton. This difference is still decisive.

**Audit map.** The Grids supplement §1 audits the actual handoff and the relevant XXIX assignment estimates. The Normalization supplement §§1–4 gives a separate descent with explicit exceptional costs. Its later sections address many substitutions of one source. The Independent supplement studies planted receivers and a limitation of pointwise kernel comparisons. These are different experiments. The main terminal calculation in §§20–25 does not require the conditional transfer in §§15–18, the XXIX optimal-budget theorem, or any assumption about collapse to obtain (24), (26)–(28), (30) or the example in §25. The dependency for the **source** statement (29) is Theorem D, with the additional normalization hypothesis only for the indicated positive-order application. The previous archive and the supplied checker were replayed. The finite checks in this round concern exact formulas and internal arithmetic, and cannot certify asymptotic arguments. No priority or formal verification is claimed.

