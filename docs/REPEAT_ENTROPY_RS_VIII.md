# A positive weighting of all quotient intervals

**Erdős #461 · Rising Sea VIII · 30 December 2026**

Proposed proofs for review. The uniform linear bound remains open in this note. Sections 4 to 6 apply to strict density records independently of any normalization or fourth-moment argument. All logarithms are natural.

For integers $n\ge0$ and $t\ge3$, use indices $1\le i\le t$ and let $p$ run over primes. Write $L=\log t$, $s_i=\prod_{p<t}p^{v_p(n+i)}$, $c_s=\#\{i:s_i=s\}$, $f=\#\{s_i\}$, $\delta=f/t$, $D_i=(\log(t/s_i))_+$ and $g_i=1-1/c_{s_i}$. Thus $\sum_i g_i=t-f$. For $1\le d<t$ let $I_d=\{i:d\mid n+i\}$, $h_d=|I_d|$, $n_d=\lfloor n/d\rfloor$. The quotients form $(n_d,n_d+h_d]$. At lengths 1 and 2 the empty prime product is 1. Use primes strictly below $h_d$ for child labels and put $f_d=f(n_d,h_d)$.

Call a row repeated if $c_{s_i}\ge2$. Then $s_i<t/2$ by parity of the rough quotients. Membership in $I_d$ is equivalent to $d\mid s_i$. Each repeated cell enters together. Its child label is exactly $s_i/d$ since $s_i/d<t/(2d)<h_d$ and the rough cofactor is unchanged. Different repeated labels stay distinct. Each can grow only by absorbing original singleton rows.

## 1. Positive weights

For $0<\theta\le1$ use the generalized Jordan totient
$$
 J_\theta(d)=d^\theta\prod_{p\mid d}(1-p^{-\theta}),\qquad
 \mathcal M(d,i)=t^{-1-\theta}J_\theta(d)1_{i\in I_d}.
$$
Telescoping at prime powers gives $\sum_{d\mid s}J_\theta(d)=s^\theta$. The marginal at every repeated row is exactly
$$
 \sum_{d<t}\mathcal M(d,i)=t^{-1}e^{-\theta D_i}.\tag{1}
$$
No bound on the number of grids through the row is needed.


Uniformly in $x\ge1$,
$$
 \sum_{d\le x}J_\theta(d)\ll 1+\theta x^{1+\theta},\qquad
 \sum_{d\le x}J_\theta(d)/d=x^\theta(1+O(\theta+1/x)). \tag{2}
$$
For $x\ge3$, $\epsilon=1/\log x$, the divisor identity gives
$$
 \sum_{d\le x}J_\theta(d)d^{-1-\theta}
 \le e\frac{\zeta(1+\epsilon)}{\zeta(1+\theta+\epsilon)}
 \ll 1+\theta\log x
$$
by integral comparison. Logarithmic differentiation of the absolutely convergent Euler product gives
$$
 J_\theta(d)\log d=\sum_{a\mid d}\Lambda(a)(a^\theta-1)J_\theta(d/a),
$$
with $\Lambda$ the von Mangoldt function. Summing and using $\sum_{a\le u}\Lambda(a)\ll u$ gives a bound
$$
 \ll x^{1+\theta}\min(1,\theta\log x)(1+\theta\log x)
 \ll \theta x^{1+\theta}\log x .
$$
This treats $d>\sqrt x$. For $2\le d\le\sqrt x$ use $J_\theta(d)\le d^\theta-1\le\theta d^\theta\log d$. Now sum the divisor identity through $x$. Replacing $\lfloor x/d\rfloor$ by $x/d$ costs at most the first bound, and $\sum_{j\le x}j^\theta=x^{1+\theta}/(1+\theta)+O(x^\theta)$. This proves (2).

Thus $Z=\sum_{d,i}\mathcal M(d,i)=1+O(\theta+1/t)$. Replacing $h_d$ by $t/d$ costs $O(\theta+1/t)$ in total mass even with arbitrary signs. Excluding $d=t$ costs at most $1/t$. Suppose $v=1/\theta\to\infty$ and $v=o(L)$. Under $\mathcal M/Z$, $\log h_d/v$ converges to the exponential law of mean 1. Indeed $\log(t/d)\ge av$ for fixed $a>0$ corresponds to $d\le te^{-av}\to\infty$. By (2) its mass is $e^{-a}+o(1)$. The rounding changes the scaled variable by at most $\log(2)/v$. Thus $h_d\to\infty$ and $\log h_d/L\to0$ in probability.


## 2. Exact accounting for new coincidences

Let $T_d$ count original singleton rows inside $I_d$, and $u_d$ count child labels occupied exclusively by original singleton rows. Then
$$
 h_d-f_d=\sum_{i\in I_d}g_i+T_d-u_d .
$$
The last difference is nonnegative and at most $T_d$. By (1),
$$
 \boxed{\ \sum_{d<t}\frac{J_\theta(d)}{t^{1+\theta}}(f_d+T_d-u_d)
 =Z-1+\delta+\frac1t\sum_i g_i(1-e^{-\theta D_i}).\ } \tag{3}
$$
This keeps the merger credit even if an entire child cell consists of formerly distinct singletons. Also
$$
 \sum_{d<t}\frac{J_\theta(d)T_d}{t^{1+\theta}}
 =Z-1+\frac{\#\{i:c_{s_i}=1\}}t+
 \frac1t\sum_{i:c_{s_i}\ge2}(1-e^{-\theta D_i}). \tag{4}
$$
A huge singleton can appear in numerous grids. Formula (4) controls the weighted population without a height condition.

## 3. Descending almost the entire repeated partition

Suppose $\delta\to0$ and $D_i/L\to0$ in probability for a uniform parent row. Take any $v\to\infty$, $v=o(L)$ with $D_i/v\to0$ in probability. Such scales exist by diagonal selection of quantiles. Equations (3) and (4) imply, in probability over the modulus with probabilities $h_dJ_\theta(d)/(Zt^{1+\theta})$,
$$
 f_d/h_d\to0,\qquad T_d/h_d\to0.
$$
When choosing a modulus and then a uniform child row, the marginal parent index is within $o(1)$ of uniform in total variation by (1) and (4). The joint mass of repeated rows whose cell has grown by a relative fraction $\ge\eta$ is $o(1)$ for every fixed $\eta>0$. Indeed a cell of size $c$ growing by at least $\eta c$ uses at least $\eta c$ original singletons. At each $d$ charge at most $T_d/\eta$ rows. Equality of integer multiplicities would be a stronger statement.

On a repeated row the child ratio satisfies $h_d/(s_i/d)=(t/s_i)(1+O(1/h_d))$. The translated integer divided by its label is precisely the original rough cofactor. For any two inherited members the index difference divided by the corresponding label is unchanged. The transfer thus preserves the absolute logarithmic deficit to $o(1)$ in probability, the multiplicity up to a factor $1+o(1)$ in probability, and the actual cofactor, jointly.

Conversely, if $T_d/h_d$ and the child density both converge to zero in probability, boundedness makes the left side of (3) tend to zero. Hence $\delta\to0$ and $D_i/v\to0$ in probability since $g_i\ge1/2$ on repeated rows. The criterion keeps the original singletons in the test.

Conditioning on $a\le\log h_d/v\le b$ for fixed $0<a<b$ retains all events of probability tending to one since its limiting probability is $e^{-a}-e^{-b}>0$. The unconditional total variation conclusion for the parent index need not survive that conditioning.

### Obtaining a normalized input from an arbitrary collapse

Here is a check of the needed part of Rising Sea I, chapter IV. Begin with any collapse at lengths $N$. Fix $k\ge2$, and take all products $d$ of $k$ distinct primes in $(N^{1/(2k+2)},N^{1/(2k+1)})$. On a uniform original row let $M$ count primes in that band and $X$ be the sum of normalized prime logs through $\sqrt N$, using distinct prime divisors and denominator $\log N$. Complete-interval divisibility counts and Mertens give $\mathbb E M^{2k+1}=O_k(1)$ and $\mathbb E X^2=O(1)$ since all requisite products lie below $N$. Also $\sum_d h_d\asymp_k N$ by reciprocal prime sums. For the original singleton set $S$ the expectations of $1_S\binom Mk$ and $1_S\binom Mk X$ tend to zero by Hölder, since $k/(2k+1)+1/2<1$. Using a single representative per original label in the first estimate also costs $o(1)$ and proves small mean child density.

A child row with label at least $h_d$ comes from a parent label at least $dh_d>N/2$ for large $N$, hence from $S$. Primes above $\sqrt N$ in the child cost at most $(\log h_d-\tfrac12\log N+O(1))/\log h_d\le1/(k+2)+o(1)$ in average normalized log weight by Mertens and rounding since $h_d\le N^{(k+2)/(2k+2)}+1$. Below $\sqrt N$ the preceding second estimate applies with bounded change in normalization. Select a child with density plus mean radical log on the exceptional rows at most $1/(k+2)+o(1)$, then let $k$ tend slowly to infinity. The full mean of the child radical log tends to one by counting each prime. Its positive excess above one vanishes, hence so does its absolute deviation from one. This gives the required input with $t=h_d$. No record is guaranteed at that length.

Even the new children in §3 have vanishing mean absolute deviation of the normalized radical log in probability over $d$. In a child of length $h$ the positive difference between the full log capped at $\log h$ and the radical log is bounded by the sum of $\log p$ over $p<h$, $2\le a\le\lceil\log h/\log p\rceil$ with $p^a$ dividing the translated value. Its expected sum is $O(1)$ from $\sum_p(\log p)/(p(p-1))$ and $O(\pi(h)\log h/h)$ for rounding. The mean normalized radical log is $1+O(1/\log h)$, so control of its negative deviation suffices. The transfer gives $D_{\rm child}/\log h\to0$ in joint probability because $D_i/v\to0$ and $\log h/v$ has no limiting atom at zero. Exclude $h=1$, of vanishing probability. All negative deviations are bounded by one. This proves the claim by averaging.


## 4. The log-weight identity and a lower bound on hidden information

This part applies independently of §3, even to unnormalized records. Write $\delta_x=\min_{1\le j\le x} m(j)/j$, $m(j)=\min_n f(n,j)$, $\Delta_j=\delta_{j-1}-\delta_j$. Put
$$
 A(t)=\sum_{2\le j\le t}\Delta_j\log j
 =\int_1^t (\delta_x-\delta_t)\,\frac{dx}x.
$$
For every start,
$$
 \boxed{\displaystyle
 \frac1t\sum_i g_iD_i\ \ge\ A(t)-(\delta-\delta_t)L-O(1).} \tag{5}
$$
To see the arithmetic behind this, differentiate the unnormalized finite divisor identity at $\theta=0$, or simply use $\sum_{d\mid s}\Lambda(d)=\log s$. On repeated cells only, all divisors are below $t$. Thus
$$
 \frac1t\sum_i g_iD_i
 =(1-\delta)L-\frac1t\sum_{d<t}\Lambda(d)(h_d-f_d-T_d+u_d).
$$
Here are all the remaining terms when replacing child densities by historical minima:
$$
 \frac1t\sum_i g_iD_i
 = A(t)-(\delta-\delta_t)L
 +\frac1t\sum_{d<t}\Lambda(d)
 \big[(f_d-h_d\delta_{h_d})+(T_d-u_d)\big]+O(1). \tag{6}
$$
Both bracketed differences are nonnegative. For the bounded error use $\sum_{d\le x}\Lambda(d)/d=\log x+O(1)$ and $\sum_{d\le x}\Lambda(d)\ll x$. Replacing $h_d/t$ by $1/d$ in the baseline sum costs $O(1)$. For $1\le x\le t$, the mass of $h_d\le x$ with weights $\Lambda(d)/d$ is $\log x+O(1)$ uniformly, by sandwiching $t/d$ within the two thresholds $x/2$ and $2x$. Partial summation against the monotone function $\delta_x$ of variation at most 1 proves (6).

Let $I$ be uniform in the parent interval and write logarithmic entropy in natural units. The conditional entropy of the index given its exact full label is
$$
 \mathcal H=H(I\mid s_I)=t^{-1}\sum_i\log c_{s_i}.
$$
This differs from the mean deficit by at most a logarithmic error in $L$. Indeed
$$
 \mathbb E\frac{e^{D_I}}{c_{s_I}}
 =\sum_{s\le t,\ c_s>0}\frac1s+\frac1t\#\{s>t:c_s>0\}\le2+L.
$$
Jensen gives $\mathcal H\ge\mathbb E D_I-\log(2+L)$, and parity gives $c_s\le t/s$ for repeated cells, so $\mathcal H\le\mathbb E D_I$. In particular
$$
 \boxed{\ \mathcal H\ge A(t)-(\delta-\delta_t)L-\log(2+L)-O(1).\ } \tag{7}
$$
The entropy here counts positions within their actual cells. A single giant label occurring once contributes exactly zero. More quantitatively,
$$
 \Pr\{D_I-\log c_{s_I}>w\}\le(2+L)e^{-w}.
$$
These estimates require no conjecture concerning the rate of growth of $m(t)$.

### Removing the loss from the ambient length

In fact one can use the mean deficit itself in the error. Put $\bar D=\mathbb E D_I$. For $0<b\le1$,
$$
 \mathbb E\frac{e^{(1-b)D_I}}{c_{s_I}}
 \le 1+t^{-b}\sum_{s\le t}s^{b-1}\le 1+1/b .
$$
Take $b=(1+\bar D)^{-1}$ and use Jensen. This yields
$$
 \boxed{\quad \bar D-1-\log(2+\bar D)\le \mathcal H\le \bar D .\quad} \tag{7a}
$$
The left side is increasing in $\bar D$. In particular, in (7) one can instead take $B=(A(t)-(\delta-\delta_t)L)_+$ and use $\mathcal H\ge B-\log(2+B)-O(1)$.

There is a pointwise refinement for almost every row of **any** collapsing sequence, at the actual starting length. In probability for a uniform row,
$$
 \boxed{\qquad D_I\to\infty,\qquad
 \frac{D_I-\log c_{s_I}}{\log(1+D_I)}\to1 .\qquad} \tag{7b}
$$
Ignore the vanishing set $D_I=0$. Indeed $\mathbb E(1/c_{s_I})=\delta\to0$ and $\log c_{s_I}\le D_I$. On the one hand the rough cofactors of a fixed $s\le t$ lie in an interval of length $x=t/s$ and have no prime divisors below $t$. This gives $c_s\ll x/(1+\log x)$. For completeness, set $M=\lfloor x^{1/8}\rfloor$ and sum over squarefree indices at most $M$. Let $G=\sum_r 1/\varphi(r)$, $y_r=\mu(r)/(\varphi(r)G)$ and $\lambda_d=d\sum_{r:d\mid r}\mu(r/d)y_r$. Then $\lambda_1=1$, $|\lambda_d|\le d$, and $\sum_{d:r\mid d}\lambda_d/d=y_r$ by inversion. Summing the majorant $(\sum_{d\mid j}\lambda_d)^2$ on the interval costs
$$
 x\sum_{r}\varphi(r)y_r^2+O(M^4)=x/G+O(M^4)
$$
by the gcd identity for $\varphi$. Here $G\gg1+\log M$ by positive lower density of squarefree integers, also obtained by the union bound over multiples of squares. This proves the claimed sieve bound.

On the other hand divide $D_I\ge0$ into unit bins $[j,j+1)$. On any such bin the expectation of $e^{D_I}/c_{s_I}$ times the bin indicator is bounded by an absolute constant, by summing $1/s$ in a single multiplicative interval and allowing one extra unit for $s>t$. Thus for fixed $\epsilon>0$ and $J\ge2$,
$$
 \Pr\{D_I\ge J,\ D_I-\log c_{s_I}>(1+\epsilon)\log(1+D_I)\}
 \ll\sum_{j\ge\lfloor J\rfloor}(1+j)^{-1-\epsilon}.
$$
Let $J\to\infty$ after the collapse limit. Together with the sieve this proves (7b). Equivalently a typical full label at collapse is realized by $x/(\log x)^{1+o(1)}$ actual rough cofactors, $x=t/s_I$. The exponent statement allows unbounded losses in the ratio to the upper sieve. It is a row-weighted assertion, with no uniformity over rare labels.

## 5. Opposite ends of the multiplicity distribution at the same start

We combine (7) with a covering argument for the record sequence. A strict record means $\Delta_t>0$, so $m(t)=t\delta_t$. At strict records let
$$
 R=-\log\delta_t,\quad \ell=\log L,\quad
 \tau=\frac{\delta_t}{(1+R)L\ell(\log\ell)^2}.
$$
Ignore bounded lengths. Write $R_j=-\log\delta_j$ for every $j$. For fixed $A>0$ omit strict records where some $1\le H<t$ has $\delta_H-\delta_t\le A\tau\log(t/H)$. Their total charge $\sum(1+R_t)\Delta_t/\delta_t$ is finite. Indeed charge the whole interval $(H,t]$ using the largest weight at its right end. It costs at most $A\int_H^t dx/(x\log x\log\log x(\log\log\log x)^2)$, with the denominator after $x$ extended by a positive constant below a sufficiently large threshold. Use disjoint intervals chosen greedily backwards up to an arbitrary endpoint. The integral converges. When $R_T\to\infty$, these omitted records account for a vanishing share of the **density drop** in $[R_T-1/R_T,R_T]$. Including the crossing jump, the total drop there is at least $e^{-R_T}(e^{1/R_T}-1)$. Multiplying by the least weight gives a lower bound tending to one. The weights in the band differ by a bounded factor, and the tail of the convergent exceptional series tends to zero.

Here and below any fixed choice of $A$ has its own exceptional set. On each retained record $\delta_x-\delta_t>A\tau\log(t/x)$ for $1\le x<t$ by rounding down. Hence, simultaneously at every minimizing start,
$$
 \boxed{\ \mathcal H\ge \tfrac12 A\tau L^2-\log(2+L)-O(1).\ } \tag{8}
$$
The sharper (7a) gives $\mathcal H\ge Q-\log(2+Q)-O(1)$ with $Q=A\tau L^2/2$. Suppose $A\tau L^2\to\infty$ on these records, in particular whenever $R\le(1-\epsilon)\ell$ for fixed $\epsilon>0$. Since $\log c_s\le L$, the sharper bound implies for all sufficiently large such records
$$
 \Pr\{\log c_{s_I}\ge A\tau L^2/6\}\ge A\tau L/6. \tag{9}
$$
This follows by bounding the mean above by the threshold plus $L$ times the indicated probability. Such rows have $s_i\le t\exp(-A\tau L^2/6)$.

### A direct estimate at the midpoint

A cut also forces a population with small multiplicity. For **every cut** into two pieces of lengths $j,t-j$ let $b_j$ count distinct full labels present on both sides. Before projection the sum of the two distinct counts is exactly $f+b_j$. Projecting each piece to the primes below its own length can only decrease its count. At any minimizing start of a strict record,
$$
 b_j\ \ge\ j(\delta_j-\delta_t)+(t-j)(\delta_{t-j}-\delta_t).
$$
Consequently, outside the same finite-charge exceptions, for $x=j/t$,
$$
 \boxed{\quad b_j>A t\tau\,[-x\log x-(1-x)\log(1-x)] .\quad} \tag{10}
$$
The binary entropy is simply the exact sum of the two prices. Equation (10) holds simultaneously for every cut. A single label can cross many cuts, so their costs must not be added as disjoint counts.

At the midpoint the right side is greater than $0.6 A t\tau$ eventually. At most $0.3 A t\tau$ different positive integers are below $0.3 A t\tau$. Thus more than $0.3 A t\tau$ **different** full labels have a pair straddling that cut, with
$$
 s\ge0.3 A t\tau,\qquad |i-i'|\ge 2s,\qquad
 c_s\le\frac{1}{0.3 A\tau}. \tag{11}
$$
These pairs have disjoint endpoints. In each pair $(n+i)/s,(n+i')/s$ are coprime odd integers with no prime factor below $t$. Indeed any common prime divides their positive difference, smaller than $t$. For a fixed $A$ even the difference of these cofactors is at most $1/(0.3 A\tau)$. Equation (10) applies to each interior cut, with the possibility of extensive reuse.

### Consequences at slow and fast records

On the records where $A\tau L^2/\ell\to\infty$ we have $1/\tau\le L^2$ eventually for fixed $A$. Thus (9) and (11) are disjoint populations at the same start. If $R_t=o(\log\log t)$ along retained records, $\tau=L^{-1-o(1)}$. At least $t L^{-o(1)}$ rows have multiplicity at least $\exp(L^{1-o(1)})$. At the midpoint more than $t/L^{1+o(1)}$ **distinct labels** have a repeated pair with label and distance at least $t/L^{1+o(1)}$ and multiplicity at most $L^{1+o(1)}$. The rate here is evaluated at the actual record. A small ratio $R_T/\log\log T$ at the end of a long plateau alone would not justify it for earlier records.

There is a further useful incompatibility with concentration of the repeated multiplicities on a single scale. Suppose $R_t\to\infty$ and $R_t=o(\ell)$ on these records. Write $w=\log(1/\tau)$. From (11) even the **excess** of repeats in $[0.3 A t\tau,t]$, divided by $t$, exceeds $0.3 A\tau$. In the other direction (9) puts many positions below $t\exp(-A\tau L^2/6)$. The ratio $\tau L^2/w$ tends to infinity. Thus no interval $[c_1 w,c_2 w]$ with fixed $0<c_1<c_2$ contains the entire logarithmic multiplicity distribution. This gives explicit populations at both ends even when there is no lower bound on the growth rate of $Y$. It does not assert a positive limiting proportion at either end.

At faster decreases we retain (5)–(7) and (10)–(11). When $\tau L^2$ is small the deduction of (9) from (8) is unavailable. Neither regime has been excluded. The class counts above still fit in a table of $t$ rows.

## 6. Which records must have many repeats?

For completeness here is the weighted record estimate from the VIII handoff with a relaxation of its persistence hypothesis. Fix $a,b>0$. At a strict record write $V=e^{aR^2}$ and $W=e^V$. Call it eligible if **some** minimizing start satisfies
$$
 B=\frac1t\sum_{t/W\le s\le t}(c_s-1)_+\le e^{-bR^2}.
$$
As $R\to\infty$ we have $W<t$ at eligible records, since otherwise $B=1-\delta_t$. Use $N=\lfloor W e^{-(b+1)R^2}\rfloor$ consecutive pieces as equal as possible with maximum length $H=\lceil t/N\rceil$. A full label occurs in at most $\min(N,c_s)$ pieces. Projecting on each piece, counting labels below $t/W$ at cost at most $N-1$ extra pieces each, and charging actual excess for the rest gives
$$
 \delta_H-\delta_t\le (N-1)/W+B\le (1+o(1))e^{-bR^2},
 \qquad \log(t/H)\ge(1-o(1))V .
$$
Thus the price of *all* drops on $(H,t]$ weighted by $e^{(a+b)R_j^2}$ is at most $(1+o(1))\log(t/H)$. With the same greedy procedure as in §5, sum over disjoint intervals. The error is uniform above a fixed large lower threshold on $R_t$, and the sum for bounded $R_t$ is bounded. Therefore
$$
 \limsup_{T\to\infty}\frac1{\log T}
 \sum_{\substack{j\le T\\ j\ {\rm eligible}}} e^{(a+b)R_j^2}\Delta_j\le1.
$$
Let $R=R_T\to\infty$ and $\beta_T$ be the fraction of the **drop** in the final band $[R-1/R,R]$ that is eligible. When $\beta_T>0$, the crossing estimate in §5 gives
$$
 (a+b)R^2\le\log\log T+R+\log R+\log(1/\beta_T)+O_{a,b}(1).
$$
In particular $a=.01,b=.03$ give $\limsup R_T^2/\log\log T\le25$ along any sequence where $\log(1/\beta_T)=o(R_T^2)$. This permits $\beta_T$ to vanish. Above $25+\epsilon$ for the squared ratio, the eligible share is exponentially small in $R_T^2$, allowing also zero. On the complementary records **every** minimizing start fails the displayed condition on $B$. This does not bound the squared ratio under a gap assumption at just one isolated record, nor does it imply a linear bound.
