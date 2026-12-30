# Erdős #461 · Rising Sea XVI

**One divisor process for the whole transition**

30 December 2026 · Research proofs for independent scrutiny. No claim of priority or resolution of #461.

## 1. The experiment

For integers $n\ge0,t\ge3$ set
$$
 s_i=\prod_{p<t}p^{v_p(n+i)},\quad m(s)=\#\{1\le i\le t:s_i=s\},\quad f=\#\{s_i\}.
$$
For every $1\le d\le t$ put
$$
 H_d=t/d,\quad N_d=\lfloor H_d\rfloor,\quad x_d=\lfloor n/d\rfloor,\quad
 h_d=\lfloor(n+t)/d\rfloor-x_d,\quad I_d=\{1\le i\le t:d\mid n+i\}.
$$
Let $l_d$ count the different parent labels on $I_d$. Let $f_d$ count the different labels of the $h_d$ consecutive integers starting at $x_d+1$, using primes strictly below $h_d$. They are projections since the quotient integer is $(n+i)/d$. Define
$$
 C(d)=\frac{h_d-l_d}{N_d},\quad G(d)=\frac{h_d-f_d}{N_d},\quad E(d)=G(d)-C(d).
$$
Then $0\le C\le G\le1$ since $h_d-N_d$ is zero or one. Set all three to zero at a cemetery state $\partial$.

This paper compares all scales on one fixed arithmetic table. No rational exclusion or collapse is needed for the finite identities.

* A universal increasing divisor chain $X$ makes $C(X)$ a bounded supermartingale. Its exact drift is a sum of the original log deficits. The whole table can inform a stopping rule.
* Each additional projected repeat has a first appearance on a random increasing divisor of its own integer template. Its discount rate depends only on the template. A positive formula separates the two merger losses for a continuum of parameters.
* A second experiment reads the parent curve from ordinary shorter subintervals. At the upper end of a normalized collapse the **exact integer** consisting of the high prime powers has the law of the corresponding part of a uniform integer in $[1,t]$, up to vanishing total variation. There is a converse.

* Under the XV sampling hypotheses, §11 gives positive distinct support on almost every whole rough quotient at every fixed multiple of $(\log\log t)^2$ in log length. An exchange of prime factors in §§8–9 gives a separate reverse estimate on longer scales.

The comparison includes high parts with residual lengths far above the prime cutoff. For earlier window laws see [IX](https://github.com/RexHannes/Erdos-461-Proof-/blob/f602ca3d85ee990d05ca3d1df10b4a03eff264ce/docs/ROUGH_PARTITION_RS_IX.md) and [XV](https://github.com/RexHannes/Erdos-461-Proof-/blob/4dce828318b6826c318a8afdad26ef0a60c36e03/docs/QUOTIENT_LAWS_RS_XV.md).

## 2. Compatible clocks

For real $a\ge0$ use the Jordan function
$$
 J_a(r)=r^a\prod_{p\mid r}(1-p^{-a}),\qquad J_a(1)=1.
$$
$J_0$ is the convolution identity. On live states take
$$
 K_a(d,dr)=\frac{N_{dr}}{N_d}\frac{J_a(r)}{H_d^a},\qquad dr\le t.       \tag{1}
$$
Other live entries vanish. The remaining probability goes to the absorbing state $\partial$. Indeed
$$
 \sum_{r\le H} J_a(r)\lfloor H/r\rfloor=\sum_{k\le H} k^a
 \le \lfloor H\rfloor H^a.
$$
The convolution $\sum_{uv=r} u^b J_a(u)J_b(v)=J_{a+b}(r)$ follows by summing both sides over the divisors of an arbitrary integer and inverting. It gives $K_aK_b=K_{a+b}$. Start $X$ at 1. From $d$ it jumps to $dp^j\le t$ at rate $(\log p)N_{dp^j}/N_d$ for each $j\ge1$. The total exit rate is $\log H_d$ and the missing rate is killing, explicitly $\log H_d-\log(N_d!)/N_d$, between 0 and $1+\log 2$ by integration. At $d=t$ the chain stays put. Its clocks leave the integer assignments unchanged.

A second chain $Y^s$ for fixed $s\le t$ starts at 1. At $d\mid s$ it jumps to $dp^j\mid s$ at rate $\log p$, without killing. The same convolution or direct differentiation gives
$$
 \Pr(Y^s_a=d)=J_a(d)/s^a\quad(d\mid s).
$$
From $d$ use the residual integer $s/d$. At a single time $a>0$ the omitted exponent of a prime $p^k\parallel s$ has the law of $\min(k,B_p)$, where $\Pr(B_p\ge j)=p^{-aj}$, independently across primes. The chain couples these experiments at all times.

## 3. Optional comparison

For $m(s)\ge2$ one has $s\le t-1$ by spacing. Write $D_s=\log(t/s)$ for $s\le t$. Then
$$
 C(d)=N_d^{-1}\sum_{s<t:\ d\mid s}(m(s)-1)_+ .
$$
For $d<t$ whole cells enter $I_d$. At $d=t$ both sides vanish including $t$ prime. Consequently
$$
 K_a C(d)=N_d^{-1}\sum_{s<t:\ d\mid s}(m(s)-1)_+e^{-aD_s}.            \tag{2}
$$
The right side is a positive Laplace transform at each starting divisor. Let $A(d)$ be the same sum at zero with the extra factor $D_s$, and set $A(\partial)=0$. The generator satisfies $\mathcal L C=-A$. For bounded stopping times $\sigma\le\tau$ in the observed divisor history,
$$
 \boxed{\quad C(X_\sigma)=
 \mathbb E\left[C(X_\tau)+\int_\sigma^\tau A(X_b)\,db
                      \mid\mathcal F_\sigma\right].\quad}             \tag{3}
$$
Differentiate the semigroup and use optional sampling for the compensated finite-state process. This permits independent preliminary information including the fixed arithmetic table. It does not permit looking ahead at future clocks.

Apply the maximal inequality to the nonnegative submartingale $1-C$. For $a,\eta>0$,
$$
 \Pr\{\exists b\le a:\ 1-C(X_b)\ge\eta\}
 \le \eta^{-1}\left[\frac ft+
          \frac1t\sum_{s<t}(m(s)-1)_+(1-e^{-aD_s})\right].            \tag{4}
$$
On live states $1-C=(l_d-(h_d-N_d))/N_d$ dominates both $(f_d-1)/N_d$ and $E(d)$. No number-of-scales factor occurs. On a collapse with $\log(t/s_I)=o_{\Pr}(1/a)$ at a uniform row $I$, the right side tends to zero for fixed $\eta$. Thus positive adjusted child density and positive merger density are excluded **everywhere on most paths** before this horizon. It is still possible to inspect the tree and find a rare branch.

For $\Delta C_b=C(X_b)-C(X_{b-})$ and every bounded stop,
$$
 \mathbb E\sum_{0<b\le\tau}(\Delta C_b)^2
 =\mathbb E C(X_\tau)^2-C(1)^2+
     2\mathbb E\int_0^\tau C(X_b) A(X_b)\,db
 \le 2C(1)-C(1)^2\le1.
$$
Use the jump product rule and (3), with $C^2\le C$. The bound extends over the whole path by monotone convergence.


## 4. Exact gains in child repeats

Take every integer $s<t$, attained or otherwise. Keep its one genuine cofactor interval throughout. With $P^-(1)=\infty$ let
$$
 M_s(z)=\#\{n/s<k\le(n+t)/s:\ P^-(k)\ge z\},\qquad
 B_s(d)=(M_s(h_d)-1)_+\quad(d\mid s).
$$
Here $k$ is a positive integer. Then $M_s(t)=m(s)$ and
$$
             h_d-f_d=\sum_{s<t:\ d\mid s} B_s(d).                       \tag{5}
$$
Indeed if $M_s(h_d)\ge2$, the integer $s/d$ divides a nonzero difference of two quotient positions and so is $<h_d$. All its primes pass the strict child cutoff. The $M_s(h_d)$ occurrences are exactly one child cell. Conversely every repeated child cell of value $c$ gives $s=dc\le t-1$ by spacing in original positions. This argument permits all divisors and needs no assumption on their least prime. It deliberately does not equate counts of singleton templates, where $s/d<h_d$ can fail.

For $d\mid e\mid s$, $I_e\subseteq I_d$, so $B_s(e)\ge B_s(d)$. The increment equals the number of additional cofactors with least prime in $[h_e,h_d)$ **minus one if the first occupied cofactor has just appeared**. For $m(s)>0$ write $B_s^+(d)=B_s(d)-B_s(1)$, for $m(s)=0$ write $B_s^0(d)=B_s(d)$, extending each by zero outside its class. Both start at zero. Define $E_j(d)=N_d^{-1}\sum_{s<t:d\mid s}B_s^j(d)$ for $j=+,0$. They sum to $E(d)$. These are exactly the two types in the handoff, now defined for every divisor including intersecting grids.

For $2\le k\le M_s(1)$ let $\tau_{s,k}$ be the first time $M_s(h_{Y^s_b})\ge k$, with value $\infty$ if never reached. For all $a\ge0$,
$$
 \boxed{\displaystyle
 \mathbb E G(X_a)=
 \frac1t\sum_{s<t} e^{-aD_s}
       \sum_{k=2}^{M_s(1)}\Pr(\tau_{s,k}\le a).}                       \tag{6}
$$
To see this substitute (5) in (1) and exchange the two finite sums. Each $k\le m(s)$ appears at time zero, giving (2). Later first appearances give $E_+$ and $E_0$ according to $m(s)$. The discount starts at time zero in (6).

There is also a version with discount **from the jump**. For $d\mid s$ put
$$
 b_s(d)=\sum_{p^j\mid s/d,\ j\ge1}
    (\log p)\{B_s(dp^j)-B_s(d)\},\qquad
 \beta_d=\frac1{N_d}\sum_{s<t:\ d\mid s}b_s(d)\,\delta_{D_s}.
$$
Set $\beta_\partial=0$. Every atom is nonnegative. For all $a,q\ge0$,
$$
 \boxed{\begin{aligned}
 \mathbb E G(X_{a+q})={}&
 \frac1t\sum_{s<t} e^{-(a+q)D_s}\mathbb E B_s(Y^s_a)\\
 &+\int_a^{a+q}\mathbb E\!\int e^{-(a+q-b)z}\,\beta_{X_b}(dz)\,db .
 \end{aligned}}                                                       \tag{7}
$$
The derivative of $\mathbb E B_s(Y_b^s)$ is $\mathbb E b_s(Y_b^s)$ by the finite generator. Integrate and use (1). In particular the old contribution is its actual mass at $a$ discounted by $e^{-qD_s}$. For either merger type replace $B_s$ and its increments by the corresponding $B_s^j$ and increments. Thus full labels that had disappeared from a selected window have no separate exit error in this experiment. Their descendants are discounted exactly.

For an optional version set
$$
 A_G(d)=N_d^{-1}\sum_{s<t:d\mid s} D_s B_s(d),\qquad A_G(\partial)=0.
$$
Differentiating at any starting state gives $\mathcal L G=\beta_d([0,\infty))-A_G(d)$. Consequently
$$
 \boxed{\displaystyle
 \frac ft=\mathbb E[1-G(X_\tau)]-
       \mathbb E\int_0^\tau\{A_G(X_b)-\beta_{X_b}([0,\infty))\}\,db .}   \tag{8}
$$
The terminal term includes the cemetery with value one. The signs are important. A large number of newly created repeats makes the child density smaller. Ignoring their contribution when trying to reconstruct the root can lose a linear term. Formula (8) handles an arbitrary bounded stop without assuming independence of successive quotients.

## 5. Size of the moving experiment

Let $L=\log t$, $a\to0$ and $aL\to\infty$. Write $\lambda_a(d)=J_a(d)N_d/t^{1+a}$. This is the exact live law at time $a$. Its mass is $\frac1t\sum_{k\le t}(k/t)^a=1/(1+a)+O(1/t)$. Uniformly in $n$,
$$
 \sum_{d\le t}\frac{J_a(d)}{t^{1+a}}=O(a+1/L),\qquad
 \sum_{d\le t}\frac{J_a(d)f_d}{t^{1+a}}
       =1-\mathbb E G(X_a)+O(a+1/L).                                  \tag{9}
$$
Here and below all estimates for scales use natural logarithms. To prove the first bound put $w(d)=J_a(d)d^{-a}$. For $2\le x\le t$,
$$
 \sum_{m\le x}w(m)/m\le\prod_{p\le x}(1+(1-p^{-a})/(p-1))
                   \ll 1+a\log x .
$$
Split at $\exp(1/a)$ using $1-p^{-a}\le a\log p$ below it and the ordinary Mertens estimates above. To estimate $\sum_{d\le x}w(d)\log d$, decompose $d=p^j m$ at each exact prime power. Bound the inner sum of $j\log p$ up to $p^j\le x/m$ by $O(x/m)$ using Chebyshev and drop coprimality. Removing $d\le\sqrt x$ first gives $\sum_{d\le x} w(d)\ll x(a+1/\log x)$. This proves (9) and also
$$
 \sum_{H_d\le B}\lambda_a(d)\ll(a+1/L)(1+\log B)
               \quad(1\le B\le\sqrt t)                               \tag{10}
$$
by dyadic summation. The second claim of (9) uses $0\le h_d-N_d\le1$.

In fact $a\log H_{X_a}$ has the limiting mean-one exponential law on live states. For $x=t\exp(-v/a)$, fixed $v\ge0$, apply (9) at length $\lfloor x\rfloor$ to replace $\sum_{d\le x}J_a(d)/d$ by $x^{-1}\sum_{k\le x}k^a$ with error $O(x^a(a+1/\log x))$. The same rounding bound replaces $N_d$ by $t/d$ in the live law. The limiting tail is $e^{-v}$. Thus at $a=1/u$ this experiment really visits quotient lengths on the log scale $u$.

## 6. The same curve from ordinary subintervals

Draw $V$ exponentially distributed with rate $a$. Partition the original rows consecutively into blocks of length $m=\max(1,\lfloor t e^{-V}\rfloor)$, leaving one possible shorter last block. Let $P_n(V)$ be the sum of their distinct-label counts, each with its own strict prime cutoff, divided by $t$. Uniformly in $n$ in the regime of §5,
$$
 \boxed{\displaystyle
 \frac ft=\mathbb E_V P_n(V)-\mathbb E C(X_a)+o(1)
 =\mathbb E_V P_n(V)+\frac1{t^{1+a}}\sum_{d\le t}J_a(d)\,l_d-1+o(1).}                  \tag{11}
$$
Indeed $V\to\infty$, $V=o_{\Pr}(L)$. Discard the final partial block at cost $\le e^{-V}$. Using parent labels in the other blocks costs at most the fraction of rows hit by primes $m\le p<t$, bounded by $\sum_{m\le p<t}(1/p+1/t)=o_{\Pr}(1)$ by Mertens. On a block of length $m$ all labels $\ge m$ occur once, and the number of different labels below $m e^{-b}$ is at most $m e^{-b}$. Choose $b\to\infty$ with $ab\to0$. The expected fraction in the intervening strip is $O(a(b+1))+o(1)$ since for each fixed row the matching interval of $V$ has length at most $b+1$ when $m$ is large. Replacing the floor threshold by the real one costs at most $a\log 2$ in probability per row since the relevant log interval has length $\log((s_i+1)/s_i)$. Hence the expectation equals the average of $\Pr\{V\ge \log(t/s_i)\}$ up to $o(1)$.
The average equals $1-t^{-1}\sum_{s<t}m(s)(1-e^{-aD_s})$. Replacing $m(s)$ on occupied labels by $m(s)-1$ costs at most
$$
 t^{-1}\sum_{s<t}(1-(s/t)^a)=O(a).
$$
Use (2) to get (11). The sign can be checked at $n=0$, where both block density and full density approach one while $C(1)\to0$.

Write $F(a)=t^{-1-a}\sum_dJ_a(d)f_d$. Equations (6) and (11) give the complementary relation
$$
 \boxed{\quad \frac ft=\mathbb E_V P_n(V)+F(a)-1+
                    \mathbb E E_+(X_a)+\mathbb E E_0(X_a)+o(1).\quad}    \tag{12}
$$
All measurements in this formula use the same $n$. In particular $\mathbb E_V P_n(V)+F(a)>1+\epsilon$ along a sequence gives a positive density there with no estimate on the two gains. If the ordinary blocks instead have mean density $1/2+o(1)$ on a collapse, the **sum** of child density and both gains is $1/2+o(1)$. The child term has no automatic positive lower bound in this deduction.

For a collapse with $\log(t/s_I)=o_{\Pr}(L)$, the parent curve $\mathbb E C(X_a)$ has a unique crossing of any fixed level in $(0,1)$ for large $t$. It is strictly decreasing by (2). The crossing has $a\to0$ because labels $s_i\ge t/B$ occupy at most $(B+1)f$ rows for fixed $B$, by spacing. It has $aL\to\infty$ by normalization. More generally if $\log(t/s_I)/u$ converges in law on the extended line to $Z$ for $u\to\infty$, $u=o(L)$, on a collapse $Z\ge0$ and at **every** fixed $b>0$,
$$
 \mathbb E C(X_{b/u})\to\mathbb E e^{-bZ},\qquad
 F(b/u)+\mathbb E E(X_{b/u})\to1-\mathbb E e^{-bZ}.
$$
Use zero for the contribution at infinity. This includes both an atom of arbitrarily slow deficits at zero and escape to infinity. Unlike a comparison at separated good scales it has no exceptional values of $b$.

## 7. The entire high part in total variation

For $v\to\infty$, $v=o(L)$ set
$$
 R_v(m)=\prod_{e^v<p<t} p^{v_p(m)},\qquad S_w(m)=\prod_{p\le e^w}p^{v_p(m)}.
$$
Use uniform $I,K$ in $[1,t]$ and $D=\log(t/s_I)$. The following equivalence holds **on any collapse**:
$$
 \boxed{\quad D=o_{\Pr}(v)\quad\Longleftrightarrow\quad
 d_{\rm TV}\big(\mathcal L(R_v(n+I)),\mathcal L(R_v(K))\big)=o(1).\quad}    \tag{13}
$$
The comparison retains the entire integer, with every exponent, simultaneously for all higher cutoffs by projection. It allows any test on its divisors. No moment convergence of the exceptional rows is needed.

In the forward implication one may append the position bin $\lfloor M(I-1)/t\rfloor$ and residue $(n+I)\bmod Q$ on the left, and the corresponding bin and $K\bmod Q$ on the right, for positive integers $\log(MQ)=o(v)$. Alternatively append the position bin and the exact integer $S_w$, $w\to\infty$, $w=o(v)$. The conclusion for the prime parts then includes the joint evolution at all cutoffs **outside the intervening gap**.

**Proof of the forward implication.** It suffices here that $\Pr(s_I>t)=o(1)$ and $D=o_{\Pr}(v)$. Choose $a\to0$ with $av\to\infty$, $aD=o_{\Pr}(1)$ and $a\log(MQ)=o(1)$ or $a(\log M+w)=o(1)$, by diagonal choice. On slots put mass $J_a(d)/t^{1+a}$ per pair $(i,d)$ with $d\le t,\ d\mid s_i$. Call the resulting finite measure $\Lambda_n$. Its mass is $1+o(1)$ by (9) and the live mass formula. If $t$ is prime the direction $t$ is excluded at cost at most $1/t$. For $s_i\le t$ the total mass at $i$ is $(s_i/t)^a/t$. Its sum tends to one. Thus **all** slots belonging to rows with $s_i>t$ cost $o(1)$ in this measure, regardless of their multiplicities. Ordinary row weights are recovered on the remainder with $o(1)$ total absolute error.

Conditional on a retained row the slot divisor has law $Y_a^{s_i}$. The probability of losing any copy of any prime $p>e^v$ is bounded on average by
$$
 \sum_{e^v<p<t}p^{-a}(1/p+1/t)=o(1).
$$
For the reciprocal term split the log axis into $[2^j v,2^{j+1}v)$ and use Mertens and $\sum_j\exp(-a2^jv)=o(1)$. Hence the mark $R_v(n+i)$ may be replaced by $R_v(d)$. The same holds at zero since $\log(t/s_I)=O_{\Pr}(1)$ there.

For $d<t$ the two slot lists have sizes differing by at most one. Thus the unmarked conclusion follows directly from (9). With bins and residues, in each bin the quotient index traverses a consecutive interval. On both lists the original integers are multiples of $d$, and $d$ times the quotient index traverses the same cycle modulo $Q$ with period $Q/(d,Q)$. The absolute discrepancy summed over bins and residues for this $d$ is $O(MQ)$. Use (10) to discard $H_d\le B$, where $B/(MQ)\to\infty$, $a\log B\to0$. The remaining discrepancy in normalized mass is $O(MQ/B)$.

For $S_w$, choose $B$ with $a\log B\to0$ and $\log B/(\log M+w)\to\infty$. On the retained grids, inside each bin of either list the quotient length is $\gg B/M$. The small part of the original integer is $S_w(d)$ times the small part of the quotient. The latter has a common law up to $o(1)$ in total variation, uniformly in the starting point. Here is the sieve detail used only for this option. On any interval of length $H\gg B/M$, for each integer $r\le H^{1/3}$ supported on primes through $e^w$, count multiples of $r$ whose remaining cofactor avoids those primes. The dimension-one fundamental lemma of sieve theory at level $H^{1/3}$ gives
$$
 (1+o(1))\frac Hr \prod_{p\le e^w}(1-1/p)+O(H^{1/3}).
$$
Indeed the level-to-sifting log ratio tends to infinity, the dimension condition follows from Mertens, and there is at most unit rounding error per sieve divisor using bounded upper and lower weights. The summed additive error is $O(H^{2/3})$. The geometric model with probabilities $r^{-1}\prod(1-1/p)$ has expected log $O(w)$, so its omitted tail is $o(1)$, and the count proves the same for the true tail. For a statement of the input see [Tao, 254A Notes 4, Lemma 17 and Corollary 19](https://terrytao.wordpress.com/2015/01/21/254a-notes-4-some-sieve-theory/). Summing over bins proves the claim.

These options can be joined. Increase the small log cutoff to $w'=\max(w,\log Q)$ so that all primes of $Q$ are included. For each candidate $r$ through $H^{1/3}$ count remaining cofactors in a prescribed unit class modulo $Q$, sieving primes through $e^{w'}$ not dividing $Q$ at the same level. The main term is the previous expression with $w'$ in place of $w$, divided by $\varphi(Q)$. The aggregate rounding error $O(H^{2/3}Q)$ is $o(H)$, since $Q=H^{o(1)}$ on retained grids. One can equivalently use two-sided truncated inclusion-exclusion on dyadic log-prime bands, omitting the primes of $Q$, so the relative sieve error is uniform even for this deletion. For clarity, take bands $[z^{2^{-j-1}},z^{2^{-j}})$ at $z$ just above $e^{w'}$. Upper and lower Bonferroni polynomials of orders $2(l+j)$ and $2(l+j)+1$ give a valid product upper bound. Subtracting each band gap times the other uppers from this product gives a lower bound by telescoping. The relative model errors sum to $o_{l\to\infty}(1)$ by bounded band reciprocal masses and the factorial bound on the last term. The distinct squarefree moduli cost at most $z^{O(l+1)}\le H^{1/3}$ for fixed $l$ and all large lengths. The pair of marks is determined by $d,r$ and the cofactor residue. This proves the joint assertion.

**Converse.** On a collapse $D\ge0$ with probability tending to one. Set $X=\log S_v(n+I)/v$. This is tight and has the same limiting law as $\log S_v(K)/v$. Indeed the preceding small-part sieve applies directly at length $t$ and the geometric model is tight by its log mean. Only tightness and agreement in distribution are needed. By (13)'s right side,
$$
 X+D/v=\log(t/R_v(n+I))/v
$$
has the same asymptotic distribution as $X$, because $\log(t/K)/v=o_{\Pr}(1)$ and $K=t$ prime is negligible. In a joint subsequential limit the two tight variables are ordered and have identical laws. They agree almost surely. This proves $D/v\to0$ in probability.

At the opposite end, if $D/v\to+\infty$ in probability, the distance in (13) tends to **one** by the tightness of the comparison log. In a mixed limit with escape mass $\alpha$ the liminf is at least $\alpha$ by testing large fixed log thresholds and then sending them to infinity. If there is any positive limiting probability of $D/v>\epsilon$, the distance cannot go to zero. These are statements about genuine integer divisors, with no control of the table inside the omitted prime band assumed.


## 8. An arithmetic reverse bound by exchanging prime factors

This part controls **actual different positions**, using the same integer before and after an exchange. A family of shorter grids with a measurable shortfall in their small-prime log must send overshooting positions to longer grids. All losses in the estimate are relative to the chosen source mass. There is no rational hypothesis.

Fix $u\to\infty$, $u=o(L)$ and a small fixed $0<\gamma<1/20$. Let $k=\lceil 2/\gamma\rceil$. Use any set $\mathcal A$ of directions such that
$$
 e^u<H_d\le e^{2u},\qquad P^-(d)>e^{\gamma u},\qquad
 r_d\mid d,\quad r_d\text{ a product of } k
 \text{ distinct primes in }(e^{\gamma u},e^{2\gamma u}].
$$
Pick one such $r_d$ per direction. The choices may use the table. Then $e^{2u}\le r_d\le e^{5u}$. Let
$$
 W=t^{-1}\sum_{\mathcal A}h_d,\qquad
 T_{d,i}=\sum_{\substack{p<h_d\\p\mid(n+i)/d}}\log p,\qquad
 Z=\frac1{tu}\sum_{\mathcal A}\sum_{i\in I_d}(\log H_d-T_{d,i})_+ .
$$
First powers alone are used in $T$. Take a fixed integer $B\ge1$ and assume at most $B$ distinct primes of $d$ lie in $(e^{3\gamma u},e^{2u}]$. This extra restriction can be imposed while retaining positive source weight.

For every fixed integer $K\ge1$,
$$
 \boxed{\displaystyle
 Z\ \le\ (6\gamma+C/K+o(1))W+
  2(B+1)\binom{K+k}{k}\,\frac1t\sum_{e\in\mathcal B} f_e,}                \tag{14}
$$
where $C$ is absolute, and
$$
 \mathcal B=\{e:e^u<H_e\le e^{7u},\ P^-(e)>e^{\gamma u}\}.
$$
In the sum on the right one may count just the **distinct** positions whose full child label exceeds $H_e$. Each such position is a singleton in that quotient and in the original interval. The sum counts a row again if used in different target grids.

**Proof.** The sum of $T_{d,i}$ over $I_d$ equals $h_d\log H_d+O(h_d)$ by the prime log sum and rounding, uniformly over starts. Hence $Z$ equals the similarly normalized sum of positive surpluses up to $O(W/u)$. On a surplus row charge at most the whole $T_{d,i}$. The two discarded ranges
$$
 p\le e^{3\gamma u},\qquad H_d e^{-3\gamma u}<p<h_d
$$
cost at most $(6\gamma+o(1))W$ in all, using the same counting. For each remaining mark $p$ use its weight at most $2u$. Write $A_{d,i}$ for the number of distinct primes of $(n+i)/d$ in the packet band $(e^{\gamma u},e^{2\gamma u}]$. Conditional on a mark dividing the child integer, the complementary quotient traverses a consecutive interval of length at least $e^{3\gamma u}-1$. Its mean count in the packet band is $\le\log 2+o(1)$ by counting multiples, since the marked prime lies outside. Consequently discarding marks at $A_{d,i}>K$ costs at most $(C/K+o(1))W$, by summing with the original log weights.

For each remaining marked slot use
$$
                  (d,i,p)\longmapsto(e,i),\qquad e=dp/r_d.
$$
We have $e\in\mathcal B$ and $H_e=H_dr_d/p\ge H_d$. If $c$ denotes the full original child label at the slot, the new child integer is exactly $((n+i)/d)r_d/p$. Its label contains $cr_d/p$, because $h_e\ge h_d$ by the strict size margins for large $t$, and all packet primes lie below $h_e$. Since $c\ge\exp T_{d,i}>H_d$, this gives a strictly superthreshold label even when the packet shares primes with $c$.

Here is the reverse count. The prime $p$ is a factor of $e$ in the marked band, giving at most $B+1$ choices. A packet prime can be found in the **new child integer**. That integer has at most $K+k$ distinct primes in the packet band by construction. Thus at most $\binom{K+k}{k}$ packets are possible, and $d=er_d/p$ is forced. The bound uses distinct primes, regardless of their powers. Summing the marked weights proves (14) with this reverse count.

**Positive source weight.** With $\gamma$ fixed, start with all rough directions in the specified length range. Their harmonic mass tends to $e^{-\gamma_{\rm E}}/\gamma$ by the ordinary rough-interval estimate in XV §3. The packet-band count and the count in $(e^{3\gamma u},e^{2u}]$ converge jointly to independent Poisson variables with respective means $\log 2$ and $\log(2/(3\gamma))$. Indeed for each fixed mixed factorial moment remove the selected distinct primes. Their product is $t^{o(1)}$ and the remaining rough interval estimate is uniform. Prime reciprocal sums give the stated moments and reciprocal squares are negligible. Slot weights and harmonic weights differ here by $o(1)$ in total. Thus the event of at least $k$ packet primes and at most $B$ marked-band primes has a fixed positive limiting weight, potentially very small.

**Consequences.** If $Z/W$ stays above $6\gamma+\epsilon$ and $\liminf W>0$, then the target has linear distinct-in-grid support, by choosing $K$ large. It also gives $\liminf F(1/u)>0$. To see this last transfer, on the target
$$
 J_{1/u}(e)t^{-1/u}=H_e^{-1/u}\prod_{p\mid e}(1-p^{-1/u}).
$$
The first factor is at least $e^{-7}$, with $e$ in this constant denoting Euler's number. The negative log of the product is tight in harmonic weight. For primes $p\le t^{1/3}$ this follows by summing $O_\gamma(p^{-1/u})$ against the rough multiple estimate $O_\gamma(1/p)$, splitting the log axis dyadically starting at $\gamma u$. Larger factors number at most three and each contributes $o(1)$. Removing an arbitrarily small fixed mass leaves a fixed positive lower bound, and $f_e\le h_e$. This proves the claim.

Conversely, if $F(1/u)\to0$, **every** such positive-weight source selection satisfies $\limsup Z/W\le6\gamma$. In particular this controls the actual mean absolute deviation of the normalized first-power log up to $12\gamma+o(1)$, by the two-sided first moment. The small constant applies on a set whose weight depends on $\gamma$. Sending $\gamma$ to zero while keeping a common positive weight would be unjustified.

This exchange is useful because one can test a shortfall on a fixed class of grids without assuming a bound on the multiplicity of overshoots at their original positions. Its remaining limitation is precise. There is no proof that such a shortfall must occur in this class, and a positive sum of the target counts can still have large external overlap.


## 9. A reverse test using only the parent and one prime count

Here is an application of (14) in which the hypothesis is phrased entirely on **ordinary original rows**. Fix $0<\alpha<1$. For each sufficiently small fixed $\gamma>0$, keep $k=\lceil2/\gamma\rceil$ and count
$$
 Z_\gamma(I)=\#\{e^{\gamma u}<p\le e^{2\gamma u}:p\mid n+I\}.
$$
Suppose $F(1/u)\to0$. Then
$$
 \boxed{\displaystyle
 \limsup_t\Pr\{\alpha u\le D\le u\mid Z_\gamma(I)=k\}
       \le \left(1+\frac{24 e^{-\gamma_{\rm E}}}{\alpha}\right)
                   \sqrt\gamma .}                                   \tag{15}
$$
The conditioning probability tends to $\frac12(\log 2)^k/k!$ for each fixed $\gamma$. The order of limits matters. The implication needs neither a rational assumption nor a collapse of the full table.

**Proof.** Take $\beta=\sqrt\gamma>3\gamma$. Version (14) with the lower bound on $\log H_d$ decreased to $\alpha u$ holds with the same $6\gamma$, for $3\gamma<\alpha$. Indeed all discarded log ranges have the same widths, and $H_e\ge H_d$, with both lower endpoints now inclusive at $e^{\alpha u}$ (one extra direction of negligible normalized weight). Use sources of the special form
$$
 d=r b,\quad r\text{ a squarefree packet of }k\text{ primes as above},
 \quad P^-(b)>e^{\beta u},\quad e^{\alpha u}\le H_d\le e^{2u}.
$$
Cap the number of marked-band primes at $B$ as in (14). Before capping, their total weight tends to
$$
 W_0=\frac{(2-\alpha)e^{-\gamma_{\rm E}}}{\beta}\frac{(\log2)^k}{k!}.
$$
For each packet sum $1/b$ on the shifted log interval by the fundamental lemma, uniformly since $r\le e^{5u}=t^{o(1)}$. Then sum $1/r$ using reciprocal powers and Mertens. In transferring to slot weights all the individual $H_d$ tend uniformly to infinity. By (14) and its last transfer, the limsup of $Z$ for this capped family is at most $6\gamma W_0$ after $K\to\infty$.

On an original row with $Z_\gamma=k$ take the product $r$ of these primes, omitting the negligible event of an extra power in the band. Take $b=R_{\beta u}(n+I)$. Write $A=S_{\beta u}(n+I)/r$. If $D\in[\alpha u,u]$ and $\log A<u$, then $d=rb$ is an allowed divisor before capping, since $\log H_d=D+\log A$. At this slot $T_{d,I}\le \log A$, hence the contribution to the numerator of $Z$ is at least $\alpha u$. The number of distinct marked-band primes at the original row is tight for fixed $\gamma$ by its first moment, so the conditional cost of the cap tends to zero as $B\to\infty$, taken after the length limit.

Finally, conditioned on $Z_\gamma=k$, the probability of $\log A\ge u$ has limsup at most $\beta$. For example use the small-part comparison of §7 at length $t$: in the independent geometric model the primes outside the packet band are unchanged on conditioning, have expected log at most $\beta u+O(1)$, and the chance of any extra power in the packet band tends to zero. The conditioning denominator has fixed positive limit. Markov's inequality proves the assertion. Combining the bounds gives $\beta+6\gamma W_0/(\alpha(\log 2)^k/(2k!))$, which implies (15).

Thus suppose a transition has positive mass in $[\alpha u,u]$. If that event is asymptotically independent of the single count test for each sufficiently small fixed $\gamma$, **the projected supply has positive liminf**, by applying (15) to any subsequence where it tends to zero. A count-independent transition with all the change paid by mergers is excluded. The hypothesis need only hold for one sufficiently small fixed $\gamma$ giving a strict gap. An adversarial dependence of the deficit on this rare population is still possible. A transition dispersed over very many scales may have no bin of positive mass.

## 10. Changing the moving scale by bounded factors

The vanishing of $F(1/u)$ is invariant under multiplying $u$ by factors bounded above and below by positive constants. More generally the live laws $\lambda_a,\lambda_b$ are mutually contiguous when $a,b$ are as in §5 and $b/a$ stays in a compact subset of $(0,\infty)$. This means that every sequence of sets of vanishing mass under one has vanishing mass under the other. It applies to arbitrary table-dependent sets.

To prove this compare the exact weights
$$
 \frac{\lambda_b(d)}{\lambda_a(d)}
 = H_d^{a-b}\prod_{p\mid d}\frac{1-p^{-b}}{1-p^{-a}} .
$$
The first log is tight under either law by §5. For the second, under $\lambda_c$ with $c=a$ or $b$, the probability of $p\mid d$ on live states is at most $(1-p^{-c})/p+1/p^2$. Indeed sample $k\le t$ with subprobability $(k/t)^c/t$ and then $Y^k_c$, treating $p^2\mid k$ trivially. The absolute log of the local ratio is bounded for $a\log p\le1$ and decays as $O(\exp(-c' a\log p))$ otherwise, with $c'>0$ fixed. The expected sum is bounded by Mertens and the weighted prime log sum, splitting at $1/a$ on the log axis as in §7. Truncate the resulting tight log likelihood ratios to prove the assertion. Apply it to $f_d/N_d\le2$.

There is a concrete consequence under the XV sampling input. Write $\ell=\log\log t$. Under (R) of XV, for **every fixed** $C>0$,
$$
       \liminf F(1/u)>0 \qquad (u\to\infty,\ u\le C\ell^2).             \tag{16}
$$
For $u=o(\ell^2)$ use XV Theorem A on $e^{u/4}<H_d\le e^{u/2}$, $P^-(d)>e^u$. The total harmonic mass tends to $e^{-\gamma_{\rm E}}/4$ and the projected density to $1-e^{-\gamma_{\rm E}}$. Transfer this positive mass to $F$ as at the end of §8 with fixed log bands. If (16) failed, pass to a sequence with $F(1/u)\to0$. The same would hold at each $u/j$ for each fixed integer $j$ by contiguity. A sufficiently slowly growing $j$ then gives $u/j\to\infty$, $u/j=o(\ell^2)$ and vanishing supply, a contradiction. This is a positivity result on the larger weighted family, with no assertion that the precise XV constant persists. There is no uniformity in unbounded $C$.


## 11. Positive supply on almost every whole grid at any fixed multiple of the short scale

This strengthens (16). It uses a different argument because comparability of two weighted laws cannot by itself guarantee a positive supply on nearly every grid.

Assume (R) of XV, namely that for every fixed $\xi>0$ and every moving reduced fraction $A/B$ with $1\le B=t^{o(1)}$, $|A|\le t^{1+o(1)}$, the sum of $1/p$ over $t^\xi<p<t$ dividing $Bn-A$ tends to zero. We use the determinant estimate and short sampling proof of XV §§2–3 and the uniform-residue moment bound in its §9. The implication from collapse to (R) is a separate input [XII §10](https://github.com/RexHannes/Erdos-461-Proof-/blob/99feb67809183209f6598eddcd29d4f0a405c68d/docs/TERMINAL_SAMPLING_RS_XII.md).

**Theorem.** Fix any $0<A_0<B_0$, $C_0>0$ and $\eta>0$. Let $u\to\infty$ and $u\le C_0\ell^2$. Consider **all**
$$
           e^{A_0 u}<H_d\le e^{B_0 u},\qquad P^-(d)>e^{\eta u}.
$$
There exist constants $\xi_0,c>0$ depending only on the fixed parameters such that outside directions of total harmonic mass $o(1)$,
$$
 \boxed{\quad
 \#\left\{1\le j\le h_d:
       \prod_{\substack{p<h_d\\p\mid x_d+j}}p > H_d^{1+\xi_0}
     \right\}\ \ge c\,h_d .\quad}                                    \tag{17}
$$
These are distinct positions, all full singletons at the original start. This includes the local family $P^-(d)>H_d$ by setting $\eta=A_0$. The number of distinct child labels is at least $c h_d$. Constants need not be uniform as $C_0$ grows.

### The small terminal interval

Choose $\lambda>0$ with $4\lambda<A_0$ and $2\lambda C_0<10^{-6}$. For any fixed $\rho>0$, use the intermediate family
$$
        e^{\lambda u}<H_e\le e^{2\lambda u},\qquad P^-(e)>e^{\rho u}.
$$
Write $h=\lfloor H_e\rfloor$. Outside harmonic mass $o(1)$, at least $c_1 h$ of the first $h$ positions have two distinct prime factors between $h^{.56}$ and $h^{.70}$, for an absolute $c_1>0$.

Here are the necessary error margins. In XV §2 the two auxiliary prime ranges start above $\exp(L^{.1})$, much higher than either cutoff. The grouping, block eligibility and rich-line argument use $\log(t/X)=O(L^{.6}+\ell L^{.2}+2\lambda u)$ on the nonempty dyadic pieces there. They give the same per-class discrepancy $O(\exp(-.003\ell^2))$ up to moduli $\exp(10^{-4}\ell^2)$. The roughness cutoff only has to be imposed on the remaining factor. The rough harmonic estimate XV (6) for its indicated products follows with constant $e^{-\gamma_{\rm E}}\lambda/\rho$ by the same dyadic sieve since the lower endpoint after division exceeds $t^{.59}$. The bad direction deletion is consequently still $o(1)$. In particular this step works even when $\rho<\lambda$.

For each $j$ let $N(j)$ count those prime divisors and set $P(j)=\binom{N(j)}2$. In the independent uniform prime-residue model, $\mathbb E P(j)\to\frac12(\log(.70/.56))^2>0$ and $\mathbb E P(j)^2=O(1)$ by factorial moments. The empirical averages of $P,P^2$ have variance $o(1)$ by XV (11) with fixed second moment and polynomial degree at most four. Transfer the two squared deviations about these model means, grouping by $h$. The expansion uses at most eight primes and two positions per term. Moduli are at most $h^8$. Even counting $h$ choices for each prime, both positions, the partition by $h$, and up to $h^8$ residues per term, the total cost is $O(\exp(40\lambda u))$ times the per-class error. All moduli and this cost fit the chosen margins. Thus the two conclusions for the averages hold in probability on the good set. Cauchy's inequality gives the stated $c_1$. Bad directions were discarded before testing unbounded moments.

### Returning to the longer grids without paying uncontrolled multiplicity

Choose an integer $k$ so large that
$$
             B_0/k<\min(\lambda/4,\eta/2).
$$
For each source write $x=\log H_d/u$ and take every product $r$ of $k$ **distinct** primes with scaled logs in
$$
 \mathcal I_x=\left((x-1.75\lambda)/k,\ (x-1.25\lambda)/k\right].
$$
They are below the roughness cutoff of $d$. Choose $0<\rho<\min(\eta,(A_0-1.75\lambda)/k)$. Then $e=dr$ belongs to the intermediate family. The map $(d,r)\mapsto e$ is injective, since $r$ consists exactly of the prime factors below $e^{\eta u}$ in the product (here the exponential is the natural exponential). This is why there is no multiplier on the exceptional direction mass.

Uniformly in $x$, $\sum_r1/r$ is bounded above and bounded away from zero, by the prime reciprocal formula on this interval, expanding the $k$th power and discarding repeated primes. Hence $\sum_r h_{dr}\gg h_d$ by $H_{dr}\to\infty$ uniformly. The total harmonic mass of bad $dr$ is $o(1)$, so outside $o(1)$ harmonic mass of $d$, the good $dr$ give $\gg h_d$ successful incidences. Indeed the loss divided by $t$ is at most twice the sum of $1/(dr)$ over bad targets, and a source losing a fixed fraction costs $\gg1/d$ of that mass.

At each such incidence set $j=rj'-(x_d\bmod r)$ for the marked index $j'$ of the $dr$-grid. This is an actual position of the $d$-grid, and $x_d+j=r(x_{dr}+j')$. The two marked primes exceed every prime of $r$, since $\log p/u\ge .56\lambda-o(1)$ while the factors of $r$ have scaled logs below $\lambda/4$. All these primes are below $h_d$. Their radical product is at least $r\lfloor H_{dr}\rfloor^{1.12}>H_d\exp(.1\lambda u)$ eventually. One may take $\xi_0=.09\lambda/B_0$.

Finally, let $N$ count the primes in $\mathcal I_x$ dividing the actual child integer at a uniform $j$ of this $d$-grid. The number of incidences there is at most $\binom Nk$. The **extra** prime still fits because
$$
       (k+1)(x-1.25\lambda)/k < x-\lambda .
$$
Consequently $\mathbb E\binom N{k+1}=O(1)$ on **every** such grid by counting multiples. Each product is $<H_d$, so its probability is at most a constant times its reciprocal. For $N>M>k$, $\binom Nk\le (k+1)\binom N{k+1}/(M-k)$. Taking $M$ a sufficiently large fixed integer erases less than half the supply. At most $\binom Mk$ incidences remain per position. This proves (17).

**What this resolves at a crossing.** At every local crossing in this range the child term itself is bounded below. It cannot all be replaced by the two types of merger. On a normalized collapse any local scale with negligible external overlap must therefore have $u/\ell^2\to\infty$. Indeed (17) and the positive harmonic mass of the local family give a linear sum of singleton incidences, whereas $o(t)$ excess visits would imply a linear number of distinct parent positions. The proof loses uniformity when $u/\ell^2$ diverges. Both $k$ and the inverse lower bound on $\sum_r 1/r$ may then diverge, so the extra-moment argument cannot simply be iterated at no cost.



### A second proof that reaches unbounded ratios

There is a useful way to avoid multiplying a qualitative sampling error by the reciprocal of a very small packet supply. It also works **without any roughness test on the source** if the source interval has bounded logarithmic width as specified below.

For arbitrary $u\to\infty$, $u=o(L)$, put
$$
 V=\min(A_0 u/10,10^{-8}\ell^2),\qquad K_0=1+u/V .
$$
On the same rough family for all $u=o(L)$ tending to infinity, outside harmonic mass $o(1)$, we have
$$
 \boxed{\quad \#\left\{j\le h_d:
       \prod_{p<h_d,\ p\mid x_d+j}p>H_d\exp(.1V)\right\}
          \ \ge h_d\exp\{-C_2 K_0\log(2K_0)\} .\quad}                 \tag{18}
$$
Here $1\le j$ and $C_2$ depends only on the fixed band parameters. For the entire range $u=o(L)$ the assertion holds on **each prescribed dyadic interval** $D_0\le d<2D_0$ with $\log(t/D_0)\in[A_0u,B_0u]$, without imposing a prime restriction, again with $o(1)$ harmonic exception. This last assertion does not sum the exception over many dyadic intervals. The lower bound in (18) is mainly useful near the transition. For very large ratios it can be much weaker than XV (3).

**Keep the exceptional estimate relative.** Partition the original rough window in the variable $y=\log H_d$ into bins of widths between $V/20$ and $V/10$, using an equal subdivision. If the width is too small, use the single full bin, which still has width at least a fixed positive multiple of $V$. For the dyadic assertion keep just the dyadic interval as one bin. Let $Y$ be the minimum or infimum of $y$ in a bin. For each *fixed* positive integer $r$ satisfying
$$
                  Y-1.6V\le\log r\le Y-1.4V
$$
use the new start $n'=\lfloor n/r\rfloor$ and length $t'=\lfloor t/r\rfloor$. Then
$$
 \lfloor n'/d\rfloor=x_{dr},\quad
 \lfloor t'/d\rfloor=\lfloor H_{dr}\rfloor,\quad
                 1.4V\le\log H_{dr}\le1.7V
$$
for large $t$. In particular only the first $\lfloor H_{dr}\rfloor$ slots are used. The new starts obey (R) uniformly in these choices. A test prime for $Bn'-A$ divides $Bn-[B(n\bmod r)+rA]$. Reduction loses only primes dividing $B$, which is subpower, while $t'=t^{1-o(1)}$ and $r=t^{o(1)}$. Thus any offending sequence would violate (R) at the original start.

For clarity, the small-terminal proof at $(n',t')$ now uses the **original** roughness cutoff $\exp(\eta u)$ on $d$. This is allowed since $u=o(L)$ need not be $O(\ell^2)$ for the cutoff alone. If the cutoff is above the two auxiliary prime ranges of XV, that proof would **not** apply with those ranges. To avoid this problem for the rough family we first impose $u\le\ell^{10}$. Here both auxiliary ranges are above the cutoff and all their factors lie in $d$. The raw per-class discrepancy is unchanged since the quotient lengths have log $O(V)$, and the cutoff tests only the remaining factor. The harmonic mass of a rough bin is asymptotic to $e^{-\gamma_{\rm E}}$ times its width divided by $\eta u$, thus at least an inverse fixed power of $\ell$. This follows by the dyadic fundamental lemma at the original cutoff, also after removing one or two auxiliary primes as in XV §3. For the unrestricted dyadic bin the corresponding estimate is $\log 2+o(1)$, with multiples of $m$ having mass $(\log 2+o(1))/m$ in the required range by ordinary summation. Thus all bad-set arguments using these relative first and second moments are $o(1)$ **as a fraction of bin mass**. For the moment test the expanded absolute transfer error $\exp(-.003(1+o(1))\ell^2+40V)$ divided by this mass still tends to zero. Model variances tend to zero even if $V$ grows slowly, since they are averaged relative to the good mass. All relative conclusions hold uniformly in the bin and $r$, by applying the proof to any offending sequence. For the unrestricted dyadic case no upper restriction $u\le\ell^{10}$ is needed at all, because there is no roughness condition and $\log(t'/d)=O(V)$ throughout.

**Make many products and bound their actual reuse.** Form squarefree products of primes with logs in $(V/20,V/10]$. Starting from 1, append such primes until the log product first reaches $Y-1.6V$. Each product so produced fits the displayed window and uses $O_{B_0}(K_0)$ primes. At each step the sum of reciprocal weights of available primes is bounded below by an absolute $c_2\in(0,1)$ by Mertens. Indeed $O_{B_0}(K_0)$ deletions cost $O_{B_0}(K_0 e^{-V/20})=o(1)$ even for $u=o(L)$ when $V=10^{-8}\ell^2$. Normalizing at each step gives a probability tree. Every ordered leaf has raw reciprocal weight at least $c_2^{O_{B_0}(K_0)}$ times its probability. Group by the number of factors and erase order, losing at most a factorial. There is one integer $k=O_{B_0}(K_0)$ and a set of different products of exactly $k$ factors with
$$
       S=\sum_r1/r\ \ge\ \exp(-O_{B_0}(K_0\log(2K_0))).
$$
Use that same set for the whole bin. For each fixed $r$ the bad source fraction is $o(1)$ uniformly. Averaging **with weights $1/(rS)$** proves that on all but a vanishing fraction of sources in the bin, the good products have mass at least $S/2$. No $o(1)/S$ occurs. Summing these relative exceptional masses across bins costs $o(1)$ in the stated source law.

For one remaining source the terminal test gives $\gg H_d S$ marked incidences. The previous radical argument gives the threshold in (18) since the two large primes are disjoint from the product band. For each fixed product the actual complementary interval has length $\asymp H_d/r\ge e^{1.4V}/2$. The average number of additional band primes there is $O(1)$ by counting multiples and Mertens. Thus even before requiring terminal success, slots with more than $M$ additional band primes cost $O(H_d S/M)$. Choose an absolute large fixed $M$. The remaining positions support at most $\binom{k+M}k$ products each. Absorb this cost into $C_2$ to prove (18).

**Finishing the longer rough range with a separate input.** For $u>\ell^{10}$ take [XIII Theorem 1, equation (2)](https://github.com/RexHannes/Erdos-461-Proof-/blob/47405c70eb692d250e4ad6c2263f13793b7daa99/docs/OVERSHOOT_SUPPORT_RS_XIII.md) as an additional input with $\zeta=1/2$, $\alpha=1/4$ and $\epsilon=1$. Use the selection principle of XV §6 on the actual $h_d$-grids. The rational transfer there works for this full fixed-cutoff family. Subpower denominators in the child box are below $\exp(\eta u)$, and for fixed child prime exponent $\xi$ the lifted tests lie in $[\exp(A_0\xi u/2),\exp(2 B_0u)]$. Their pair intersection weight is $O(L\exp(-A_0\xi u/2)/u)=o(1)$. A bounded list of lifts follows at fixed tolerance, and the rough harmonic estimate and (R) exclude a positive mass using one macroscopic prime of $d$, as in XV §6. Therefore outside $o(1)$ harmonic mass we get at least $h_d\exp(-2(\log h_d)^{1/4})$ positions above $h_d\exp((\log h_d)^{1/4})$ in the restricted radical. Indeed failure on positive mass would supply a violating sequence of children satisfying (R), by avoiding successively more exceptional child tests with a summable total budget smaller than that mass. Here $u^{1/4}/\ell^2\to\infty$ and $K_0\log(2K_0)\gg u/\ell^2\gg u^{1/4}$ with diverging last ratio. Both requirements of (18) follow. The appeal to XIII is unnecessary for (17), for the unrestricted dyadic theorem and for the rough theorem through $\ell^{10}$.

The distinction between these versions matters. For a thin rough subset of a dyadic bin one cannot divide the unrestricted $o(1)$ exceptional fraction by its decreasing density. The estimate (18) is not a fixed positive proportion when $K_0$ grows.

## 12. Hostile controls and the unresolved implication

**The high part can be perfect while the deficit fluctuates.** Fix $0<c<1$ and refresh only the primes $e^{cv}<p\le e^v$ by independent uniform residues. At all other primes below $t$ choose residue zero modulo $p^{j_p}$ with $j_p$ least such that $p^{j_p}>t$. Take a common nonnegative CRT representative. At every row the entire high part and every low valuation through $e^{cv}$ coincide exactly with those at start zero. The same holds for the low residue tests of §7 for large $t$. Yet some deterministic choices have a positive fraction of rows with $D/v$ bounded away from zero.

Indeed at a uniform row the old band count has limiting probability $c$ of zero by the geometric comparison. The new band has a hit with probability $1-c+o(1)$ independent of the row. When the old count is zero, $I\ne t$ and $\log(t/I)<cv/2$, a new hit forces $D/v<-c/2$. Averaging gives deterministic choices with at least $c(1-c)-o(1)$ such rows, all singleton. In particular even the marked high comparison by itself does not imply collapse. The ordering in the converse of (13) matters.

**Boundary of the method.** Equations (6)–(8) allow new mergers from different integers at different times. The packet exchange forces a genuinely large sum of *different positions within their destination grids* under the indicated shortfall. It does not make these grids disjoint. To recover a linear number of distinct original positions from a positive weighted count, the external cost must also be controlled. In particular, for any selected slots with projected product above $H_d$, put $w_i=t^{-a}\sum_{d:\,(d,i)\ {\rm selected}}J_a(d)$. Then
$$
 \frac ft\ \ge\ \frac1{Kt}\sum_i\min(w_i,K),\qquad K>0,
$$
since every occupied position is a full singleton. The estimates above control an uncapped sum in stated regimes. They do not bound the mass beyond the cap at the same scale. Conversely (4) shows that on a normalized collapse the supply at scales far above the deficit must already be negligible. Neither an unconditional positive capped sum nor a collapsing integer construction has been established.
