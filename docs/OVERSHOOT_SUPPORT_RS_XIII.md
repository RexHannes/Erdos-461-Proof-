# Erdős #461 · Rising Sea XIII

**Distinct positions above the interval length and inside marked quotient grids**  
30 December 2026 · Research arguments for independent scrutiny

The uniform linear bound remains open here. We give positive lower bounds for the number of different positions, including for the exact marked population of [XII, Theorem C](https://github.com/RexHannes/Erdos-461-Proof-/blob/99feb67809183209f6598eddcd29d4f0a405c68d/docs/TERMINAL_SAMPLING_RS_XII.md). There is no hypothesis on the maximum number of divisors of a row, its giant primes or the size of the start. The bounds are sublinear. Section 7 gives a matching pair of exponents for a different question, the typical size of the marked support under random prime assignments. This identifies an obstruction to improving the deterministic bound to a positive fraction using (R) alone. No priority claim is intended.

## 1. Statements

Take integers $t\to\infty$, $n\ge0$, $1\le i\le t$. Put
$$
 L=\log t,\qquad \ell=\log L,\qquad
 s_i=\prod_{p<t}p^{v_p(n+i)},\qquad f=\#\{s_i\}.
$$
All logarithms are natural. Throughout the paper assume the following arithmetic hypothesis for every fixed $\delta>0$ and every sequence of coprime integers $a,b$ with $1\le b=t^{o(1)}$ and $|a|\le t^{1+o(1)}$,
$$
 \sum_{\substack{t^\delta<p<t\\p\mid bn-a}}1/p=o(1). \tag{R}
$$
The argument of XII §10 gives (R) on every hypothetical collapse $f/t\to0$. The results stated under (R) can be checked independently of that implication. They apply to both fast and arbitrarily slow collapse if the implication holds. They would be false for unrestricted starts such as $n=0$.

**Theorem 1.** For $0<\zeta<1$ put
$$
   W_i=\prod_{\substack{\exp(L^\zeta)<p\le t^{.31}\\p\mid n+i}}p.
$$
For each $\epsilon>0$ there is $c=c(\epsilon,\zeta)>0$ such that
$$
 \boxed{\#\{i:W_i>t\exp(c\ell^2)\}\gg_{\epsilon,\zeta} t/L^{8+\epsilon}.} \tag{1}
$$
More generally for any fixed $0<\alpha<1-\zeta$ and $\epsilon>0$,
$$
 \boxed{\#\{i:W_i>t\exp(L^\alpha)\}
 \ \ge\ t\exp\!\left[-\left(\frac{\alpha}{1-\alpha-\zeta}+\epsilon\right)L^\alpha\right]} \tag{2}
$$
eventually. In both estimates every counted row has its own value of $W_i$ and its own full label, since either product divides $n+i$ and exceeds the interval length. We count no prime powers. The content is the overshoot and the restricted prime support. The bare exponent 8 is not a claimed record for the unrestricted $f$.

**Theorem 2.** Fix $0<A<B<1$, $0<\tau<1$, $C>1$. Put $u=L^\tau$, $Y_0=e^u$, $Z=e^w$. Use the complete marked test
$$
 \begin{gathered}
 e=dr\text{ squarefree},\quad H_d=t/d,\quad Y_0^A<H_d\le Y_0^B,\quad P^-(d)>Y_0,\\
 h_d=\lfloor(n+t)/d\rfloor-\lfloor n/d\rfloor,\quad
 H_d/Z^{1/2}\le r<H_d/Z^{1/4},\quad
 P^-(r)> Z,\quad P^+(r)\le\sqrt{h_d},\\
 e\mid n+i,\qquad
 \{p:Z^{3/4}<p\le Z^C,\ p\mid(n+i)/e\}=\{q\},\qquad q\le Z.
 \end{gathered} \tag{3}
$$
Here $P^-,P^+$ denote the smallest and largest prime factors. Write $U(w)$ for the number of **different parent rows** with at least one such proof. For any fixed $c>0$ and $\epsilon>0$ we obtain
$$
 \boxed{
 \begin{aligned}
 U(c\ell^2)&\ge t\exp(-O_{A,B,\tau,C,c}(\ell^2)),\\
 U(c_1\ell\log\ell)&\gg t/L^{8+\epsilon}
                  \quad\text{for some }c_1=c_1(A,B,\tau,C,\epsilon)>0.
 \end{aligned}} \tag{4}
$$
If the requirement of no other prime in the displayed set is relaxed, keeping a mark $q\in(Z^{3/4},Z]$, the second bound holds at $w=c_2\ell^2$ for some $c_2>0$. All our constructed denominators in these three cases have $P^-(e)>\exp(L^\zeta)$ for any **prescribed** $0<\zeta<\tau$ with constants allowed to depend on it. For the version without a prescribed $\zeta$ use $\tau/4$. Section 5.1 extends the three support bounds to every moving scale $u/\ell^2\to\infty$, $u=o(L)$ without the optional prescribed cutoff.

For $j=(n+i)/d-\lfloor n/d\rfloor$ the mark and $r$ give an actual product $qr>H_d Z^{1/4}$ dividing $\lfloor n/d\rfloor+j$, supported below $\sqrt{h_d}$. It exceeds $h_d$ eventually. Also $s_i>tZ^{1/4}$. Thus there are distinct projected labels within each fixed grid, and the count in (4) has already paid for all reuse between grids.

The proof places four further primes at the boundary of a product already containing several smaller primes. We sample many small-prime products at once. This gives high precision for **factorial** moments slightly beyond the rounding range. A comparison of adjacent bands turns those moments into support on the actual slots. Finally we remove the weights of the auxiliary progressions.

## 2. Anchor pairs and scales

Take a small fixed $\xi>0$, initially below $10^{-4}$, decreased later. Among primes in $(t^\xi,t^{2\xi}]$ choose products $a$ of two distinct primes, retaining the following pairs. Set $m_c=\lfloor n/c\rfloor$, $r_c=n-cm_c$. A line is rich if it contains at least $t\exp(-L^{d_1})$ points $(c,r_c)$, $1\le c\le t$, for a fixed $d_1<1$ to be specified. Discard a pair if both primes agree with any one rich intercept $v/w'$ in the sense $p\mid w'n-v$. Then **no** multiple $c\le t$ of a retained pair lies on a rich line.

Indeed the slope in lowest terms has numerator in absolute value and denominator $O(\exp(L^{d_1}))$ by lattice spacing. The reduced denominator of the intercept divides the slope denominator, and $|v|\le t^{1+o(1)}$. Reducing the line equation proves the claim. The number of rich lines is $t^{o(1)}$ by counting pairs of points. The primes agreeing with two distinct intercepts have total reciprocal mass $t^{-\xi+o(1)}$ by their nonzero cross-differences. Off those primes the agreement sets are disjoint. Their maximal reciprocal mass tends to zero by (R) applied to a maximizing sequence, and their sum is bounded. Their squared masses therefore sum to $o(1)$. In particular
$$
                \sum_{a\ {\rm retained}}1/a\sim(\log2)^2/2. \tag{5}
$$
No rate in (R) is multiplied by a growing loss below.

Here are the two choices of auxiliary factors.

* For Theorem 1 choose $\zeta<a_1<a_2$, $a_2+\alpha<\tau<1$, and $\alpha<b<1-a_2$. For (1) use $\alpha=0$ in these choices. Use all primes $\mathcal S$ in $(\exp L^{a_1},\exp L^{a_2}]$ and an unordered product $S$ of $k$ distinct such primes. Take a prime $p$ from all complete dyadic blocks with $\log p\in[u,2u]$, $u=L^\tau$. Put $P_*=1$, $q=1$.
* For Theorem 2 choose $\zeta<a_1<a_2<\tau$ and $0<b<1-a_2$. Use the same $\mathcal S$. Choose three disjoint fixed open subintervals of $(0,1)$ very near $(A+B)/6$ so that sums of one point in each lie strictly in $(A,B)$ with fixed slack and each point is less than half the sum with fixed slack. Use all complete dyadic prime blocks in each range of $\log p_j/u$. Put $p=p_1$, $P_*=p_2p_3$. Take a distinguished prime $q\in(Z^{3/4},Z]$.

Choose $\max(\tau,b+a_2)<d_0<d_1<1$. Put
$$
 \sigma=\sum_{s\in\mathcal S}1/s\sim(a_2-a_1)\ell,\qquad
 M_0=\lfloor L^b\rfloor,\qquad N=\binom{M_0}{k}.
$$
Use $k=\lfloor\rho\ell\rfloor$ for (1), the second line of (4) and its relaxed version, with fixed $\rho>0$ sufficiently small. For (2) set
$$
 k=\left\lceil\frac{L^\alpha}{\lambda\ell}\right\rceil,\qquad 0<\lambda<b-\alpha .
$$
For the first line of (4) take $k=\lceil K\ell^2/\log\ell\rceil$ with $K$ a sufficiently large fixed number. In all cases $kL^{a_2}=o(u)$, $\log k\le(\alpha+o(1))\ell$ (using $\alpha=0$ for Theorem 2) and
$$
                   \log N\ge (b-\alpha-o(1)) k\ell. \tag{6}
$$

Form base products $B_0=aP_*pSq$ with these choices. In §§2–5 the subscript distinguishes this product from the fixed endpoint $B$. A slot is a pair $(B_0,i)$ with $B_0\mid n+i$. There are
$$
 J=\sum_{B_0}h_{B_0}=(1+O(t^{-.9}))t\sum_{B_0}1/B_0
                 \asymp t\sigma^k/k! \tag{7}
$$
such slots. Indeed $B_0\le t^{4\xi+o(1)}$, all factor ranges in each product are disjoint, the harmonic masses of the additional prime ranges are bounded above and below by constants, and $k$ independent harmonic draws from $\mathcal S$ repeat with probability $O(k^2 e^{-L^{a_1}})$. This is a relative estimate even when $\sigma^k/k!$ tends rapidly to zero.

For the exact test in Theorem 2 retain only slots with no further distinct prime of $\mathcal B=(Z^{3/4},Z^C]$ besides $q$. This condition is on $n+i$ since the other factors of $B_0$ are outside the band. Call the surviving population $\mathcal J$. Otherwise take all slots as $\mathcal J$. For exact sieving put
$$
 J_0=\lceil 300\ell/\log\ell\rceil+2,\quad
 \pi(q)=\prod_{\substack{l\in\mathcal B\ {\rm prime}\\l\ne q}}(1-1/l)\asymp_C1 .
$$
For no sieve set $J_0=0$, $\pi(q)=1$. Two consecutive Bonferroni bounds at $J_0-1,J_0$ approximate the independent probability to within $L^{-200}$, since the reciprocal sum is bounded and $(O_C(1))^{J_0-1}/(J_0-1)!\le L^{-200}$. In the ordinary base counts, rounding costs $t^{-.9+o(1)}$ relatively since $Z^{CJ_0}=t^{o(1)}$. Hence
$$
   |\mathcal J|=t\sum_{B_0}\pi(q)/B_0+O(J L^{-190})\asymp J. \tag{8}
$$

## 3. Four moving bands

Write $H=t/B_0$. For Theorem 1 choose constants $0<\lambda<\lambda'<\lambda''< b-\alpha$, using the same $\lambda$ as in the choice of $k$ for (2). Take
$$
     X=(\log H+\lambda' k\ell)/4,\quad W=k\ell,\quad Q=\exp(\lambda'' k\ell).
$$
For Theorem 2 take
$$
     X=(\log H+\log q-3w/8)/4,\quad W=w,\quad Q=\exp((1+CJ_0)w).
$$
Choose the constants in $k,w$ so that in both cases
$$
              Q/N\le \exp(-\nu k\ell) \tag{9}
$$
for a fixed $\nu>0$. In the exact $\ell^2$ case this follows by taking $bK>400Cc$. At the other two marked scales first choose $\rho$, then take $c_1$ or $c_2$ sufficiently small. Notice $\log Q=o(kL^{a_1})$ even if it exceeds $L^{a_1}$.

Let $M=L/W$, $m=2^{\lceil\log_2(C_*M)\rceil}$, $h=.052L/m$ with a large fixed $C_*$ so that $6h<(\lambda'-\lambda)k\ell$ or $6h<w/16$, respectively. For $|j|\le m+1$ count distinct prime divisors of $n+i$ in
$$
             X+(j-1)h<\log l\le X+jh.
$$
Write $N_j$ for the count and $A_j=N_j/\mu_j$, where $\mu_j$ is the reciprocal prime sum in this slot's band. All these bands lie inside $(t^{.19},t^{.31})$ on the prime scale, and $\mu_j\asymp 1/M$ uniformly by Mertens' estimate with error $O(1/L)$, since $h\to\infty$.

Write $F$ for any product of four **distinct** primes in four specified bands (indices may coincide). If their index sum is $-2,-1,0$ then
$$
 \begin{array}{ll}
 t\exp(\lambda k\ell)<B_0 F\le tQ &\text{in Theorem 1},\\
 t/Z^{1/2}<B_0F/q<t/Z^{1/4}&\text{in Theorem 2}.
 \end{array} \tag{10}
$$
In the second line take $d=aF$, $r=P_*pS$, so $e=B_0F/q$. Then $\log H_d=\log(P_*p)+o(u)$ by (10). The three subintervals chosen in §2 give exactly the requirements on $d$ and $r$ in (3), with ample slack for rounding $h_d$. In either case $t<B_0F\le tQ$, still with upper bound $tQ$ if in Theorem 2 we insert any product $v$ of at most $J_0$ distinct sieve primes other than $q$.

On uniform slots of $\mathcal J$ we claim that the expectation of the factorial version of $A_{j_1}A_{j_2}A_{j_3}A_{j_4}$ is
$$
               1+O(M^{-100})\qquad(j_1+j_2+j_3+j_4=-2,-1,0). \tag{11}
$$
The factorial version replaces each $N_j^s$ by the falling factorial $(N_j)_s$ without changing the denominator. We also need bounded expectations in degrees at most three, degree four with negative index sum, and the fifth factorial moment at $-m$. The first and last follow by counting all slots before sieving, using (8) and $B_0 F\le t$ for the corresponding products. In the fifth case the log of that modulus is at most $L+\frac14\log H-.26L+o(L)$. In the fourth case the same reasoning applies to $B_0F\le t$, and we use the following proof on the rest without any sieve. No small error is needed for these upper bounds.

## 4. A sampling calculation for the factorial moments

We supply details of the needed change to XII §§2–5. The available estimates there have absolute errors. Our new sample can have harmonic mass far smaller than any power of $1/L$.

Fix one quadruple of indices and one order $j$ of the sieve, with $j=0$ allowed. Let $v$ range over products of $j$ distinct primes as above. On tuples with $t<B_0 F v\le tQ$, replace the actual count of multiples of $B_0 F v$ by $t/(B_0 F v)$ in the sum, weighted by the reciprocal of the four $\mu$'s. We allow an additional restriction $B_0 F>t$. We will get total error $O(J L^{-150})$ for this replacement. We use it on the whole sum for (11), and only at $j=0$ on the part above $t$ for the additional fourth-moment bounds.

Retain the integer
$$
                c=aP_*qv F,\qquad B_0 Fv=cpS .
$$
For a given $c$ the prime ranges identify its components, except for the choice of $q$ among at most $j+1$ eligible factors and the ordering of the four primes. Separate by the rank of $q$ and by the permutation of the four sorted factors. Thus within a piece every $c$ occurs once before choosing $p,S$. In particular all remaining band conditions are interval tests on $pS$ for each $c$, because $X$ is affine in $\log(pS)$. There is no restriction on the unrecorded part of $n+i$ in this counting step.

Split $p$ into dyadic blocks $(P,2P]$, $S$ into **product** bins $(S_0,2S_0]$ and $c$ into $[X_0,2X_0)$. We have $\log P\asymp u$, $\log S_0=o(u)$, $t\exp(-O(u))\le X_0\le t$, and $c<t$ since $\log Q=o(u)$. Freeze the four reciprocal-sum normalizers in additional bins of width $L^{-300}$ for $\log(B_0/q)$. Relative error is $O(M L^{-300})$ by bounding the changed reciprocal sums even over integers at the endpoints. This estimate applies to both nonnegative sums before taking differences. All these splittings together have only polynomially many pieces in $L$.

Draw $M_0$ primes independently from $\mathcal S$ with probabilities $1/(s\sigma)$, conditioning the **entire** sample to be distinct. For each of its $N$ subsets of size $k$ give the product $S$ weight $S/S_0$ if it is in the chosen bin. To reverse the sampling multiply by
$$
                      \frac{\sigma^k S_0}{k! N}. \tag{12}
$$
Indeed before conditioning, the probability for a particular unordered distinct product on one subset is $k!/(\sigma^k S)$. Given those $k$ distinct draws, the probability of any collision in the sample is $O(M_0^2 e^{-L^{a_1}})$ uniformly, by the union bound. Thus (12) recovers each nonnegative sum up to that relative error. This argument does not require $e^{-L^{a_1}}$ to be smaller than the mass of the rare population.

Fix a sample. Before specifying $p$, group the distinct $c$'s by $h_c$, the rounded endpoints for $pS$ including the normalizer bin for $\log(B_0/q)$ and clipped to the block range, and $m_c$ modulo each sampled prime. The log of the number of groups is $O(u+M_0 L^{a_2}+\ell)=o(L^{d_0})$. For a group of size $N_c\ge X_0\exp(-L^{d_0})$ apply [XII, (6)](https://github.com/RexHannes/Erdos-461-Proof-/blob/99feb67809183209f6598eddcd29d4f0a405c68d/docs/TERMINAL_SAMPLING_RS_XII.md) to its distribution $\mu_p^*(x)$ of $m_c\bmod p$,
$$
           \sum_{P<p\le2P}\log p\sum_x\mu_p^*(x)^2\ll L . \tag{13}
$$
Indeed $N_c=t^{1-o(1)}$ and a line with $N_c/\lceil2P\rceil^{10}$ points would be rich, impossible by (5). The group was chosen for the full block, before specifying $p$. This is the only determinant input.


For one such group and a fixed $p$ write $T=h_c/p$. For uniform $x\bmod p$ let $G_p(x)$ be the sum over eligible sampled subsets with their weights of
$$
     \#\{1\le l\le h_c:\ l\equiv -x\bmod p,\quad l\equiv -m_c\bmod S\}.
$$
At $x=m_c\bmod p$ these are exactly the desired counts. The uniform mean is the sum with the same weights of $T/S+O(1/p)$. If there is an eligible tuple $S_0/(2Q)\le T\le4S_0$ eventually. Otherwise take zero error. With $D=NT/S_0$ we claim
$$
                   {\rm Var}_x G_p\ll D^2\exp(-\nu' k\ell) \tag{14}
$$
for a constant $\nu'>0$. In particular the normalization uses **all** potential subsets.

Write $l=l_0+pa$, with $1\le l_0\le p$. Use $0\le a<\lfloor T\rfloor$ first. Omitting the last possible slot costs $O(N^2(1/S_0+1/p))$ in mean square by Cauchy. For a pair of subsets replace uniform $l_0$ on $[1,p]$ by uniform modulo $[S,S']$, their lcm. Total variation is at most $SS'/p$, costing $O((1+T)^2 SS'/p)$ for each second moment and product of means. Both errors after summation and division by $D^2$ are negligible against any fixed $\exp(-C'k\ell)$ since $\log S_0\ge k L^{a_1}-O(1)$ and $\log p\gg u\gg\log S_0$ with $\log S_0=o(u)$.

For $g=(S,S')$ the two prescriptions on $l_0$ are consistent exactly when $g\mid a-a'$. The residues come from one common $m_c$. With $T_0=\lfloor T\rfloor$, there are $T_0^2/g+O(\min(g,T_0))$ such ordered pairs by the sizes of the classes. Thus the uniform covariance is $O(g\min(g,T_0)/(SS'))$. After normalization and bounded weights it suffices to bound the average of $g/T$ on eligible pairs, with denominator $N^2$. A pair differing by $a$ replaced primes satisfies $g/S\le\exp(-aL^{a_1})$. Hence
$$
 \frac1{N^2}\sum_{\rm eligible\ pairs}\frac gT
 \ \ll\ \frac QN\sum_{a=0}^k
     \binom ka\binom{M_0-k}a e^{-aL^{a_1}}
 \ \le\ (1+o(1))\,O(Q/N).
$$
The last sum before its prefactor is bounded by $\exp(kM_0 e^{-L^{a_1}})$. This proves (14) by (9). A worst-pair bound would lose the moving tail (2).

Returning to actual residues, Cauchy costs a factor $\sqrt{p\sum_x\mu_p^*(x)^2}$ on the standard deviation. Its average over the whole block is $O(\sqrt L)$ by (13) and the prime count. Use $T\ll t/(X_0P)$ also when the group contributes only at some primes. After summing over primes and over the members of all large groups, the error before (12) and before the frozen weight is
$$
            \ll e^{-\nu'' k\ell}\frac{Nt}{S_0\log P}
$$
for some $\nu''>0$. The $O(N/p)$ mean error and replacing $h_c$ by $t/c$ cost less by the same scale comparisons. The small groups have at most $X_0\exp(-L^{d_0}+o(L^{d_0}))$ members in total. Each eligible tuple costs $O(1+t/(X_0PS_0))\ll Q t/(X_0PS_0)$, so their error is absorbed since $k\ell=o(u)$.

Now multiply by (12), average, and restore the frozen weights $O(M^4)$. Even summing over all pieces costs at most
$$
            L^{O(1)} e^{-\nu'' k\ell}\,t\sigma^k/k!
                    \ll J L^{-200}.
$$
The ideal sum at each sieve order before truncation is $O(J)$, by summing reciprocals of the four primes with their normalizers and bounding the sieve factor by $(\sum_{l\in\mathcal B}1/l)^j/j!$ (use 1 for $j=0$). Hence the uniform relative errors in freezing and sampling are harmless, by positivity on each side. This proves the claimed replacement.

Repeated independent draws of one of the four primes in the ideal sum cost $O(M t^{-.19})$ relatively by the largest atom. The two Bonferroni bounds now give (11) on dividing by (8). They apply to nonnegative factorial monomials. In particular no signed approximation is used as a probability law in the support argument.

## 5. From slots to distinct labels

Apply the appendix with the slot-dependent normalizers of §3. The union of the three tested index sums has at least $|\mathcal J| M^{-8-\epsilon'}$ slots for any fixed small $\epsilon'>0$. At this point no matter how many quadruples certify a single slot it is counted once.

We must still remove repeated $B_0$ at a row. For a fixed $B_0$ first take uniform slots before sieving. In each of the ranges for $\mathcal S,p,p_2,p_3,q$ the number of **additional** distinct primes has factorial moment of order $r=\lceil D_1\ell\rceil$ at most $2(C_0\ell)^r$ for fixed large $D_1$. Indeed the product of any $r$ of these primes is $t^{o(1)}$ and they are coprime to $B_0$, so rounding in the progression of length $h_{B_0}$ costs at most a factor 2. Mertens gives the indicated sum. Consequently outside fraction $O(L^{-30})$ all these counts are $\le D_2\ell$ by choosing $D_1,D_2$ sufficiently large. The same proof for the anchor band works at any sufficiently large **fixed** order $r_0$ by taking $2\xi r_0<.8$. Its factorial moment is $O_{r_0}(1)$. Thus for any fixed small $\epsilon'>0$ take $r_0$ sufficiently large and then $\xi$ small so that off fraction $O(L^{-30})$ at most $M^{\epsilon'}$ anchor primes occur, including the two fixed ones. Here $\log M\ge c_3\ell$ for some fixed $c_3>0$ in every case. These exceptional fractions remain negligible after (8). One can take $D_2$ independent of $\rho$.

At a remaining row there are at most
$$
           O(M^{2\epsilon'}\ell^4)\binom{k+\lceil D_2\ell\rceil}{k}
$$
possible base products, by choosing the two anchors, the other single primes and the subset forming $S$. Combining this with (7) and (8) yields the lower bound for different positions
$$
  \boxed{\displaystyle
       \gg t M^{-8-3\epsilon'}\ell^{-4}
             \left(\frac{c_4\ell}{k+\lceil D_2\ell\rceil}\right)^k} \tag{15}
$$
with fixed $c_4>0$. It is essential here that the progression costs used to remove multiplicity were estimated **per slot**, even when $J/t$ is tiny.

For $k=\lfloor\rho\ell\rfloor$ the parenthesis to the power $k$ is at least $L^{-O(\rho)}$. Choose $\epsilon'$ and $\rho$ sufficiently small. This proves (1) and the two polylogarithmic assertions in Theorem 2. For $k=\lceil K\ell^2/\log\ell\rceil$ the logarithmic loss from this power is $O_K(\ell^2)$, as in (4). For (2) the loss is $(\alpha/\lambda+o(1))L^\alpha$. We may take $a_2$ arbitrarily close to $\zeta$ from above, $b$ arbitrarily close to $1-a_2$ from below, and $\lambda$ arbitrarily close to $b-\alpha$ from below. All these choices are fixed before the limit. This proves (2) using (10). The step from distinct positions to distinct full labels uses only divisibility and the strict threshold.

### 5.1 Moving lengths, including slow escape

All three marked support conclusions, without the optional prescribed $\zeta$, persist on **every** sequence
$$
                 u/\ell^2\to\infty,\qquad u=o(L).
$$
This includes a scale chosen using the entire original table. Here is the adjustment. Keep the same $M_0,k$ rules with $b=.4$ and $\alpha=0$. Use three *retained* primes for $P_*$ with logs in the three fixed subintervals times $u$ from §2. Use an additional prime $p$ for the averaging step. Fix the ranges as follows.

| Scale | Exponents $a_1,a_2$ | Range for $\log p$ | $d$ | $r$ |
|---|---|---|---|---|
| $u>L^{.30}$ | $.10,.16$ | $[L^{.23},2L^{.23}]$ | $aF$ | $P_*pS$ |
| $u\le L^{.30}$ | $.31,.36$ | $[L^{.50},2L^{.50}]$ | $aFpS$ | $P_*$ |

Again use complete dyadic blocks. The ranges are disjoint eventually. In the first case $\log(pS)=o(u)$, whereas in the second case all these primes exceed $e^u$. Now $\log H_d=\log P_*+o(u)$ in both cases, and every factor of $r$ is below $\sqrt{h_d}$ with a fixed margin in log scale. All primes of $e$ exceed $Z^C$. No condition involving a discontinuous child length is needed in the sampling calculation.

In §4 replace $u$ in the **group and variance estimates only** by $L^{.23}$ or $L^{.50}$ respectively. Indeed the entire product $P_*$ stays in $c$ and the size of $c$ is controlled by $t<cpS\le tQ$, regardless of the size of $P_*$. Thus $d_0=.85,d_1=.90$ work in both cases. The total $B_0$ is still at most $t^{4\xi+o(1)}$. In §5 use the fixed order $r_0$ argument separately on each of the three ranges of $P_*$, since each has bounded reciprocal mass and their primes are $t^{o(1)}$ but their products at order $\asymp\ell$ need not be. This costs at most another $M^{3\epsilon'}$ in (15), absorbed by taking $\epsilon'$ smaller. This proves the extension with constants uniform over the two alternatives.

A second consequence concerns the loss of proofs on a small set of rows. The nonnegative counts $m_i$ of §6 obey, for any fixed $A_0\ge1$, $\sum_i\min(m_i,A_0)\ge U(w)$. This is a lower bound on the actual parent population, with no subtraction of an outer $o(t)$ error that might exceed it.


## 6. What this proves about redraws

Let $m_i$ count **all** proofs (3) at row $i$, $m_{iP}$ count those with profile $P$ for any map of proofs to profiles, and $W=\sum m_i$. Take only occupied rows in fractions. The probability of a matching profile on one same-row redraw is
$$
 T_1=\frac1W\sum_i\frac{\sum_P m_{iP}^2}{m_i}
           \ \ge\ \frac{U(w)}W .
$$
There is a unique split into $d,r$ by the $Y_0$ cutoff and a unique mark. In particular $W\ll t$ by counting all $Z$-rough denominators between $t/Z^{1/2}$ and $t/Z^{1/4}$ with their multiples. The elementary upper sieve gives $O(1/\log Z)$ harmonic mass per dyadic block there, and rounding costs at most a constant factor. Thus (4) gives a deterministic lower bound for the normalized redraw on the **full** population for any profile, including the exact denominator. For the relaxed test count pairs $(e,i)$ once irrespective of the choice of mark.

These lower bounds vanish. For a linear supply on collapse, put $R=\log(t/f)$ and $y=Z^{\exp D_*}$ with $D_*=\max(0,\lfloor\min(R,\log((L/w)/R^2))\rfloor)$. The high-product profile is the product of primes of $e$ above $y$. A fixed positive lower bound for its $T_1$ would contradict the list theorem in the Profiles companion, since $T_1$ is at most the best one-entry list coverage. Nothing above supplies it. In particular (15) still pays for fourth-moment concentration, while at the exact $\ell^2$ mark the high-precision exclusion of other primes also requires rare auxiliary products. Neither the incidence supply nor a redraw theorem after random reassignment controls an arbitrary exceptional assignment.

The two upstream inputs used here are the determinant collision estimate XII (6) and, only for the application to collapse, XII §10. The dyadic subset sampling, moment argument and both multiplicity deductions are given here to make the claimed gains independently testable.

## 7. An exact support exponent for a contrary example

The following establishes a limit for the **whole** test (3), including its genuine integer quotient and its exclusion of other marks. It is useful when deciding how much more one can demand from (4). No collapse is assumed in this section. All constants are fixed. Take $w=c\ell^2$ for any $c>0$ and
$$
 u/\ell^2\to\infty,\qquad u=o(L),\qquad
 V=L/w,\quad D=\log V,\quad \beta=1/(2\log 2),\quad a=2\beta,\quad
 I(x)=1-x+x\log x,\quad \delta_F=I(a)=2I(\beta).
$$
In particular $\delta_F=1-(1+\log\log 2)/\log 2=0.08607\ldots$. Choose independent uniform residues at the primes below $t$, realized by the same integer $n$ by CRT, for instance the least nonnegative representative. Then in probability
$$
  \boxed{\displaystyle
          U(w)=t V^{-\delta_F+o(1)}.} \tag{16}
$$
The same limit holds if one requires in addition a prime in $(t^{.998},t^{.999}]$ dividing $d$. The upper bound holds even for the support of the entire unmarked squarefree terminal family before imposing any projection. The same exponent occurs in the multiplication table problem, see [Ford, The distribution of integers with a divisor in a given interval](https://arxiv.org/pdf/math/0401223). We give the proof for this population directly.

With probability tending to one, $f\gg t$, and there is linear **incidence** supply even for the marked projection with the giant. The tables can simultaneously satisfy (R) along a sequence. Thus a general theorem giving a constant support fraction for (3) under (R) alone would be false. These tables do not have normalized log labels, nor is $D$ the deficit $\log(t/f)$.

### 7.1 Upper bound at one random row

Write $\mathcal E$ for all squarefree $Z$-rough $e\in[t/Z^{1/2},t/Z^{1/4})$, where rough means every factor prime exceeds $Z$. At one fixed row let $N$ count the active primes $Z<p<t$, i.e. the primes dividing $n+i$. The indicators are independent with parameters $1/p$. Mertens and the moment with base $a>1$ give
$$
           \Pr(N\ge aD)\le\exp(-I(a)D+O(1)).
$$
Given $e\mid n+i$ the other primes remain independent. Uniformly $\sum_{p\mid e}1/p=o(1)$ since $\omega(e)\le L/w$. Thus
$$
 E[\beta^N1_{e\mid n+i}]\ll e^{(\beta-1)D}\beta^{\omega(e)}/e .
$$
For $z=\beta$ or $1$ we have the elementary estimate
$$
           \sum_{e\in\mathcal E}\frac{z^{\omega(e)}}e\ll e^{(z-1)D}. \tag{17}
$$
Indeed insert $1\ll L^{-1}\sum_{p\mid e}\log p$ and write $e=pb$. At fixed $b$ the inner sum of $(\log p)/p$ is $O(w)$ by the log width and the prime sum formula. The remaining sum is bounded by $\prod_{Z<p<t}(1+z/p)\ll e^{zD}$. On $N<aD$ the union bound and $\beta^N\ge\beta^{aD}$ therefore give at most $O(\exp((2\beta-2-a\log\beta)D))=O(e^{-\delta_F D})$. This proves the upper estimate in expectation.

### 7.2 Producing the rare incidences

Partition $(Z,t)$ into bands in the coordinate $s(p)=\log(\log p/w)$, from 0 to $D$, of unit lengths with the final fraction merged into the preceding band. Let $s_j$ be the right endpoints. We will count incidences for which the cumulative number of active primes through every endpoint is
$$
                        N_j=a s_j+o(D) \tag{18}
$$
uniformly. The errors can be taken within a constant times $D^{3/4}+\log D$. We first build denominators with the same cumulative counts at rate $\beta$, then require the unused primes to have rate $\beta$ as well.

Here is a convenient harmonic construction, valid even if one of the two log spans is short. Use two disjoint pools
$$
           Z^C<p\le\exp(u/D^2),\qquad
           \exp u<p\le\exp(L/D^2),
$$
taking an inverted range to be empty. Their union misses only $O_C(1+\log D)$ in reciprocal prime mass between $Z$ and $t$. Let $b_1,b_2$ be the products of selected primes from the first and second pools. Under the measure proportional to $\beta^{\omega(b_1b_2)}/(b_1 b_2)$ choices are independent with probabilities $\beta/(p+\beta)$. Its normalizer is $\exp(\beta D+o(D))$. With probability tending to one,

* $\log b_1=o(u)$ and $\log b_2=o(L)$, for example using thresholds $u/D$ and $L/D$ by the prime log sum and Markov,
* the cumulative counts are $\beta s_j+O_C(D^{3/4}+\log D)$ by the bound for missing bands and the maximal inequality for independent centered sums with total variance $O(D)$.

For the latter inequality, stop at the first deviation greater than $D^{3/4}$. On the stopped event the final second moment is at least the squared threshold times the stopping probability, by independence of the remaining increments. Thus the probability is $O(D^{-1/2})$. Removing the weight $\beta^{\omega(b_1b_2)}$ on the retained pairs shows that their harmonic mass is at least
$$
                   \exp((\beta-\beta\log\beta)D-o(D)).
$$

Complete $d=b_2 p_0 p_g$ by taking a prime $p_0$ with $\log p_0/L\in(.00125,.0015)$ and a prime $p_g$ so that $\log H_d$ lies in a fixed strictly interior subinterval of $(Au,Bu)$ of length comparable to $u$. Then $p_g$ lies in the required giant band and $P^-(d)>Y_0$. The cost in reciprocal sums of the two choices is $\gg u/L$, uniformly, by Mertens with error $O(1/L)$.

Next complete $r=b_1 l_1 l_2 l_3$. For $l_1,l_2$ take primes with log divided by $\log H_d$ in $(.29,.30)$ and $(.32,.33)$, respectively. For $l_3$ take the log interval making $r$ lie in $[H_d/Z^{1/2},H_d/Z^{1/4})$. This prime is eventually in the range $(.35,.41)$ on the same log scale since $\log b_1=o(u)$ and $w=o(u)$. The combined reciprocal sum is $\gg w/u$, by the same formula with error $O(1/u)$. The square-root cutoff holds for **every** possible rounding of $h_d$. All five added primes have disjoint roles. In particular the first three child primes are below $Y_0$, the pool factors are recoverable, and no denominator is counted twice. All factors exceed $Z^C$.

The two completions cost a combined factor $\gg w/L=e^{-D}$ and add at most five to any cumulative error. Thus such denominators have total reciprocal mass at least $\exp(-I(\beta)D-o(D))$. For each such denominator the probability of the hit is $1/e$. Independently of that hit require exactly one prime from $(Z^{3/4},Z]$ and no primes from $(Z,Z^C]$ to be active. This costs a factor bounded below by a positive constant by Mertens and independence.

At the remaining primes above $Z^C$ outside $e$, use an auxiliary independent measure with odds $\beta/(p-1)$ instead of $1/(p-1)$. The total reciprocal mass removed from $(Z,t)$ is $O_C(1)$, so the cumulative counts for this last group have the stated rate $\beta$ with probability tending to one as before. On this event the likelihood of the original law relative to the auxiliary one is
$$
          \beta^{-N_{\rm free}}\prod_{\rm free}(1+(\beta-1)/p)
                       =\exp(-I(\beta)D+o(D)).
$$
The expected number of actual marked incidences at the row with (18) is consequently at least $\exp(-\delta_F D-o(D))$. We next show how to count the row just once.


### 7.3 Multiplicity at the critical counts

Let $\Delta$ be the largest number of subsets of the active primes $Z<p<t$ whose log products divided by $w$ lie in any one interval of length 1. This bounds the entire row multiplicity from $\mathcal E$. The ordinary row law on simple sets is dominated by a constant times the law of independent Poisson counts of means $1/(p-1)$ at each prime. Indeed the ratio on simple sets is $\prod_p (1-1/p)\exp(1/(p-1))=O(1)$. For upper bounds allow repeated draws and give each its own index.

Condition on the band counts in this comparison model. For any fixed positive integer $k$,
$$
 E[\Delta^k\mid\text{counts}]
    \ll_k (N+1)^k 2^N
       \left(\max(1,\max_j 2^{N_j}e^{-s_j})\right)^{k-1}. \tag{19}
$$
To verify this, majorize by the number of ordered $k$-tuples of subsets whose sums all differ from the first by at most one. Their columns are binary membership vectors. Subtract the first entry in each column from the others. Scanning the bands from the largest down, designate as pivots those columns that raise the rank of the differences. There are at most $k-1$. Specifying them and their patterns costs $O_k((N+1)^k)$. At current rank $r$ the nonpivots are in a linear space of dimension at most $r+1$, hence have at most $2^{r+1}$ choices by injective coordinate projection. A pivot at band $j$ increases this bound by a factor 2 on at most $N_j$ subsequent columns. Conditional on the other prime draws the pivot scaled logs must lie in intervals of lengths $O_k(1)$ by inverting a nonsingular integer minor. Each such interval costs $O_k(e^{-s_j})$ by reciprocal prime sums on dyadic blocks, since the band has length at most two and reciprocal mass bounded below. Independence of the pivot draws proves (19).

On (18), $a\log 2=1$ makes the maximum factor in (19) at most $\exp(o(D))$. Hence for any fixed $\eta>0$ the ordinary expected number of proofs lost to $\Delta>e^{\eta D}$ on (18) is
$$
            \ll_k \exp\{(1-(k-1)\eta+o(1))D\}.
$$
Take $k$ fixed large enough to make this negligible relative to the mass just obtained. The remaining multiplicity at this row is at most $e^{\eta D}$. Dividing and then letting $\eta$ decrease gives the lower probability $\exp(-\delta_F D-o(D))$. In particular the comparison uses a bound on the contribution of discarded **proofs**. A tail estimate restricted to ordinary rows would leave that contribution unbounded.

### 7.4 One integer for all rows

Use the deterministic subfamily constructed in §7.2 with full activation and the mark, now dropping the free-count requirement. Its support has expected proportion at least the lower bound proved above. This subfamily uses the conservative square-root cutoff, so its membership is a function only of first-power hits on that row. The same is true of the upper unmarked family. Changing one prime class alters either support count by at most $2(t/p+1)$ and no prime below or equal to $Z^{3/4}$ matters. The sum of squared changes divided by $t^2$ is $O(Z^{-3/4})$. Revealing coordinates independently and summing variances of the martingale differences proves concentration on a scale $o(V^{-K})$ for any fixed $K$ in proportion. Sandwich the actual support between these two counts to obtain (16). No independence of distinct rows is needed.

For linear incidence supply repeat the denominator construction with $\beta=1$ and use **all** primes in the two pools up to $\exp(\eta_0 u)$ and $\exp(\eta_0 L)$ respectively in place of the cutoffs with $D^2$, where $0<\eta_0<\min(.0001,.001A)/10$ is fixed. The lost reciprocal mass is now $O(1)$ and the normalizer is $\gg e^D$. By Markov, with probability bounded below we have $\log b_1<.001 A u$ and $\log b_2<.0001L$, sufficient for the same completions. Impose no cumulative count conditions. This gives a deterministic denominator set of reciprocal mass $\gg1$. Count its **unmarked** hits on all rows first, getting $\gg t$ deterministically by rounding. To see high probability after marking, use the following truncation. Fix the assignments of all primes above $Z^C$. At a row with $m_i$ unmarked hits the mark has probability bounded below independently of those primes. A direct bounded differences bound weighted by $m_i$ need not concentrate if some $m_i$ are large. Instead discard mass with more than $K_0 D$ active primes above $Z^C$ for a sufficiently large fixed $K_0$. Under an incidence the count of unused primes has mean $O(D)$. For the prescribed primes, the pool harmonic normalizer is $O(e^D)$ and the total harmonic weight of completions of each pool choice is $O(e^{-D})$ by the same prime sums. Hence the prescribed-count tail is bounded by a constant times the corresponding tail in the independent pools, allowing five extra primes. Both tails above $K_0D/2$ are $o(1)$ by the exponential moment of independent Bernoulli sums of mean $O(D)$. Thus this deletion loses $o(t)$ in expectation and with high probability. The remaining multiplicities are at most $2^{K_0D}$. Conditional on the high table, concentration for the mark now follows as for the support, multiplying the squared-change bound by $2^{2K_0D}$. This proves linear marked supply with high probability.

Finally the rows with two or more first-power hits in $(t^{.6},t^{.7}]$ have positive limiting density in probability by independent activations at a fixed row and the same bounded differences estimate. Each has a distinct label and $\log s_i\ge1.2L$. For any fixed $\delta,\eta>0$ and fixed reduced $a/b$ with $|a|\le t^2,b\le t$, the number of agreements at primes above $t^\delta$ has bounded exponential moment by independence. Reciprocal mass at least $\eta$ requires at least $\eta t^\delta$ agreements. A polynomial union bound and diagonal choice give (R) along a sequence together with all preceding properties. This gives genuine common-integer controls for both the presence of a giant and the complete projection in (3).



### 7.5 The same exponent with normalized labels and a fixed higher table

There is a stronger control for distinguishing the conjecture from a support assertion. Start with **any** sequence $n_0$ satisfying $\log(t/s_I^0)=o_{\mathbb P}(L)$ for a uniform row $I$, where the superscript denotes the reference. This includes $n_0=0$. Choose $v=o(L)$ so slowly below $L$ that
$$
 u=o(v),\qquad \log(L/v)=o(D),\qquad
                    \log(t/s_I^0)=o_{\mathbb P}(v).
$$
For instance take $v=L/\Psi$ with $\Psi\to\infty$ sufficiently slowly. Put $x=e^v$. Keep every prime assignment above $x$ fixed and reassign the primes through $x$ independently and uniformly. Then (16), with or without the giant, still holds in probability, as do linear marked incidence supply and $f\gg t$. Every completion remains normalized in the sense just defined. If the reference obeys (R) then so does every completion, since no fixed positive exponent band changed. The example from reference 0 alone does **not** have (R).

Here are details. For the upper bound count active primes only in $(Z,x]$, of reciprocal mass $D'= \log(v/w)=D-o(D)$ up to $o(1)$. If $b$ is the part of $e$ above $x$, first sum over the $t/b+O(1)$ eligible high rows, then impose the lower prime hits at cost $b/e$. This rounding is uniformly relative $o(1)$ since $t/b\ge Z^{1/4}$. The analog of (17) weights only the primes through $x$ by $\beta$ and loses a factor at most $\exp((1-\beta)(D-D')+O(1))$ by the same Euler product. Thus §7.1 gives the asserted exponent for the **average** row with $D'$ in the count threshold. The support upper bound concentrates as before.

For the lower bound define on the unchanged higher table
$$
                   b_i=\prod_{x<p<t,\ p\mid n_0+i}p .
$$
A positive fraction of rows have both a giant in this product and $.3v<\log(t/b_i)<.4v$. To prove this, excess log from prime powers is $o_{\mathbb P}(v)$, since second and higher powers through $t$ have bounded expected extra log and for each prime its first power above $t$ touches at most one row. Hence
$$
  \log(t/b_I)/v=
       v^{-1}\sum_{p\le x,\ p\mid n_0+I}\log p+o_{\mathbb P}(1).
$$
The sum on the right has a limiting law assigning positive mass to $(.3,.4)$. Indeed for fixed $\eta>0$ on $\eta<\log p/v\le1$ the counts in disjoint subintervals tend to independent Poisson counts with intensity $ds/s$ by joint factorial moments and rounding, since $x^k=t^{o(1)}$ for fixed $k$. The part through $x^\eta$ has normalized mean $\le\eta+o(1)$. The limiting sum is nonatomic by first conditioning on at least one point above $\eta$ and then sending $\eta$ to zero. Positive mass follows by requiring one point near $.35$, no other points above a small cutoff, and using Markov on the independent lower part. This argument holds uniformly on each giant progression of length at least $t^{.001}-1$, with the sum taken at the reference integer. The giant count is uniformly integrable on ordinary rows because it is bounded by the full radical log divided by $.998L$, and the radical log divided by $L$ tends to 1 in probability and has mean $1+o(1)$ by first-power counting. Thus summing the progression test against the positive giant reciprocal mass allows replacement of the sum by $\log(t/b_I)/v$, with vanishing error. Two giants are impossible in the indicated window. This proves the positive fraction assertion.

Fix just these rows and at each keep its **one fixed** higher part $b_i$. In §7.2 replace $L,D$ for the two pools by $v,D'$ and work entirely through $x$. Write $d=b_i b_2 p_0$, where now the single completing prime $p_0$ makes $\log(t/d)$ lie in the specified interior subinterval. Its log is between $.25v$ and $.45v$ eventually, giving reciprocal cost $\gg u/v$. The child completion is unchanged. These choices are uniquely recoverable at the row. The fixed higher part is already active. The harmonic costs for divisibility use only the remaining factors, and the two completions now cost $\gg w/v$. The free-prime calculation and (19) on this shorter span yield the lower probability $\exp(-\delta_F D'-o(D'))$ uniformly at each such row. Only the selected fixed higher part is needed in the multiplicity bound. As before concentration gives (16).

For the linear incidence assertion use the enlarged pools with $\beta=1$ as in §7.4 on the reduced span, with the upper pool endpoint $\exp(\eta_0 v)$. This gives a bounded-below expected number of marked proofs on each retained row, even after discarding rows with more than $K_0D'$ active primes in $(Z,x]$ by the same two tail bounds. The resulting count is a function only of the first-power activations of the fresh primes above $Z^{3/4}$ on these rows. Its change upon altering one such class is bounded by $2(t/p+1)2^{K_0D'}$. Thus the normalized count concentrates. For linear label density it is enough to hit these rows with a fresh prime in $(x^{1/2},x]$, an event with probability tending to $1/2$ per row, again with concentration. Its product with $b_i$ exceeds $t$. Finally the fresh first powers through $x$ have normalized mean log $O(v/L)$ in any completion by rounding, and the same exceptional-power argument applies. This proves normalization and completes the control.

In particular, if a normalized collapse existed, its very same higher table would allow normalized completions satisfying (R) with linear label count, linear marked supply and the sparse support (16). Any proof of linear marked support on collapse must therefore use information lost under this specific reassignment, or exploit the distinction between the true label budget and an external sparsity scale.


## Appendix. A fourth moment lemma for the actual support

Here is a shorter version of the argument of Rising Sea VII for the case with no deleted factorial terms. All symbols in this appendix are local. Let $M\to\infty$, let $m\asymp M$ be a power of two, and let $N_j$ be nonnegative integer counts for $|j|\le m+1$ on a uniform finite set of slots. Set $A_j=N_j/\mu_j$ with positive, possibly slot-dependent $\mu_j\asymp M^{-1}$. A factorial monomial replaces each $N_j^r$ by $(N_j)_r$ without changing the denominator. Assume the following bounds on the expectations of factorial monomials, uniformly in their indices.

* In degree four for index sums $-2,-1,0$ the expectation is $1+O(M^{-100})$.
* All degrees through three, degree four with negative index sum, and the fifth factorial moment at $-m$ have expectation $O(1)$.

Let $S$ contain the support of every factorial monomial in the first bullet. Then for every fixed $\varepsilon>0$,
$$
                     \Pr(S)>M^{-8-\varepsilon}
$$
for all sufficiently large $M$. In particular one may take the union of the actual quadruple hits.

### Pair products

Suppose $\delta=\Pr(S)\le M^{-8-\varepsilon}$, reducing $\varepsilon$ to at most 1 if needed. Write $E_S F=E[1_S F]$ and use the corresponding unnormalized norms and inner products. Whenever a single-index factorial moment of order $k\le5$ is bounded, so is $E_S A_j^k$, by separating $N_j<k$ at cost $O(M^k\delta)$. Consequently
$$
 \|A_j\|_S\ll\delta^{1/6},\qquad
 \|A_j\|_S\ll\delta^{1/4}\ (j\le0),\qquad E_S A_{-m}^4\ll\delta^{1/5}.
$$
Here $\|\cdot\|_S$ is the $L^2$ norm. Put $\eta=M^{-100}$,
$$
 B_0=A_0^2,\qquad B_j=A_jA_{-j},\quad C_j=A_{j-1}A_{-j}
                    \quad(1\le j\le m+1).
$$
Any two family members have inner product at least $1-O(\eta)$, with equality up to $O(\eta)$ for disjoint pairs of distinct indices. For $U=A_lA_{-j}$ from either list at $j\ge1$ the square exceeds its factorial version by at most $O(M)U(A_l+A_{-j})$. The correction for $B_0^2$ is at most $O(M)A_0^3$. Cauchy and the preceding bounds give $\|U\|_S=O(1)$ by solving the resulting quadratic, and then
$$
 Z_0=\|B_0\|_S^2=1+O(d_0),\qquad
 d_0=M^{-1-\varepsilon/4},\qquad
 e(U)=\|U-B_0\|_S^2\ll M^{-1/3}.
$$
Indeed $M E_S A_0^3\ll M\delta^{1/4}$ by the fourth moment at zero. Furthermore
$$
 |\langle U,B_0\rangle_S-1|\ll d_0,\qquad
 \|U\|_S^2=1+e(U)+O(d_0).
$$
The double zero, or triple zero for $C_1$, costs $O(M) E_S U A_0\ll M\delta^{1/4}$. Write
$$
 D(b)=d_0+b^{-1}\sum_{j=1}^b(e(B_j)+e(C_j)).
$$
Thus $D(m)\ll M^{-1/3}$.

### Approximate doubling

Tilt by $1_S B_0^2/Z_0$ to a probability $\mathbb Q$. Set $w=1/A_0$, $x_j=A_j/A_0$, $y_j=A_{-j}/A_0$, $u_j=x_j y_j$ on that support. Then
$$
 E_{\mathbb Q}(u_j-1)^2\le e(B_j)/Z_0,\quad
 E_{\mathbb Q}u_j=1+O(d_0),\quad
 E_{\mathbb Q}w^4\ll\delta,\quad E_{\mathbb Q}w x_j^3\ll1.
$$
For distinct positive $j,k$ with $l=j+k\le m+1$, put $P_1=x_jx_k y_l$ and $P_2=y_jy_k x_l$. Each has expectation $1+O(d_0)$ by the four distinct indices including zero. Their product is $u_ju_ku_l$. For nonnegative $a,b,c$ one has
$$
 \sqrt{abc}\ge1+\tfrac12\sum_{v=a,b,c}(v-1)-C\sum_{v=a,b,c}(v-1)^2
$$
by Taylor's formula near $(1,1,1)$ and enlarging $C$ elsewhere. Thus $E_{\mathbb Q}(\sqrt{P_1}-\sqrt{P_2})^2\ll d_0+\sum_{r=j,k,l}e(B_r)$. At fixed sufficiently small tolerance $\lambda>0$, outside probability $O((d_0+\sum e(B_r))/\lambda^2)$ the three $u$'s differ from 1 by at most $\lambda$ and the two roots differ by at most $\lambda$. Their product then gives $P_1=1+O(\lambda)$, implying
$$
             |\log x_l-\log x_j-\log x_k|\ll\lambda.
$$
The logarithms are defined on these events. Use the pairs $(j,2j),(j,3j),(j,4j),(2j,3j)$ to compare the two expressions for $\log x_{5j}$, obtaining $\log x_{2j}=2\log x_j+O(\lambda)$. For $j\ge2$ the alternative pairs $(j,j+1),(1,j),(1,2j)$ suffice when only $2j+1\le m+1$ is available.

### A fixed-scale improvement

Take a fixed power of two $P\ge2$, and $b'=4Pb\le m$ with $b\asymp M$ throughout this step. Constants may depend on the fixed scale ratios. Write $D'=D(b')$. For either list $U_j=B_j$ or $C_j$, $1\le j\le b$, write $l=j$ or $j-1$ respectively and $H_j=A_l1_{l>0}$. Bars denote averages over these indices. By the square corrections and the nonpositive-index norms,
$$
                 D(b)\ll d_0+ M\sum_{\rm lists} E_S\overline{U_j H_j}.
$$
Let $Z,V$ be the averages of $A_{-k},B_k$ respectively over $3b<k\le4b$. We have
$$
          E_S H_j^3(1+Z)\ll1,\qquad
          \|\bar U-V\|_S^2\ll D'/b .
$$
The first estimate uses $3l-k<0$ on $N_l\ge3$, and $O(M^3\delta^{3/4})$ for the mixed term on $N_l<3$. For the second, all off-diagonal and cross terms have four distinct indices, so their errors total $O(\eta)$. The diagonal deviations from 1 cost $O(D'/b)$ by the norm identities.

On $E=\{Z<cM\}$, with $c$ sufficiently small, at most half the distant $B_k$ are nonzero, since each active $A_{-k}$ is $\gg M$. Thus $E_S1_E B_0^2\ll D'$ by averaging the squared deviations from $B_0$ over the distant indices. Adding the squared deviations gives $E_S1_E\overline{U_j^2}\ll D'$ and the same estimate for the distant mean of squares. Split $E$ into $Z<1$ and dyadic pieces $s\le Z<2s$ for $s\ge1$, giving the first piece also $s=1$. On each piece $E_s$ only an $O(s/M)$ fraction of distant indices are active. Cauchy over those indices, followed by the bound for $\bar U-V$, gives
$$
 E_S1_{E_s}\bar U^2\ll sD'/M .
$$
Hölder on the product of slots and list indices, with factors $(U_j^2)^{1/3}, U_j^{1/3}, (H_j^3)^{1/3}$, now gives
$$
 M E_S1_{E_s}\overline{U_jH_j}
 \ll M(D')^{1/3}\big(\delta^{1/2}(sD'/M)^{1/2}\big)^{1/3}s^{-1/3}
 = M^{5/6}\delta^{1/6}(D')^{1/2}s^{-1/6}.
$$
The sum over dyadic pieces is bounded by a constant times its first term.

On $G=E^c$ we have $E_S1_G H_j^3\ll1/M$. Replacing $U_j$ by $B_0$ in the contribution costs $O(M^{2/3}\delta^{1/6}\sqrt{D'})$ by Cauchy and Hölder. For $l>0$ the remaining term is $M Z_0$ times the tilted average of $1_G w x_l$. Apply the four-pair doubling successively up to $Pl$ at fixed small tolerance. The average failure probability is $O_P(D')$ since the needed indices are fixed multiples of $l$ no larger than $b'$, each multiple map injective. On success $x_l\ll_P x_{Pl}^{1/P}$ and
$$
 E_{\mathbb Q} w x_{Pl}^{1/P}
   \le(E_{\mathbb Q} w x_{Pl}^3)^{1/(3P)}
                   (E_{\mathbb Q} w)^{1-1/(3P)}
   \ll\delta^{(1-1/(3P))/4}.
$$
For failure use Hölder with exponents $3,6,2$ on $(1_G w x_l^3)^{1/3},(w^4)^{1/6}$ and the failure indicator, averaging over the indices as well. The cubed first factor has expectation $O(1/M)$ by cancelling the tilt. Thus including $M Z_0$ the failure cost is $O_P(M^{2/3}\delta^{1/6}\sqrt{D'})$.

Choose $P$ large enough that $M\delta^{(1-1/(3P))/4}\le M^{-1-\varepsilon/8}$. The combined estimate is
$$
        D(b)\ll M^{-1-\varepsilon/8}
                       +M^{-1/2-\varepsilon/6}\sqrt{D(4Pb)}.
$$
Starting at $m$ and shrinking by $4P$ a fixed number of times gives $a=m/(4P)^s$ with $aD(a)=o(1)$. Indeed an exponent $v$ in $D\ll M^{-v}$ improves to $\min(1+\varepsilon/8,1/2+\varepsilon/6+v/2)$ until it exceeds 1. The power-of-two convention makes all these indices integral eventually.

### Telescoping

Put $F_j=C_j-B_{j-1}$ for $1\le j\le a$. Their squared norms sum to $O(aD(a))$. Separate $F_1$ by the triangle inequality. Neighboring products cost $O(aD(a))$ by Cauchy, and the four terms of $\langle F_j,F_k\rangle_S$ for $j,k\ge2$, $|j-k|>1$ cancel up to $O(\eta)$ by distinctness of the four indices. Thus $\|\sum_{j\le a}F_j\|_S^2=o(1)$. Under $\mathbb Q$ the sum of the squared deviations from 1 of $C_j/B_0$ and $u_j$ for $1\le j\le a$ tends to zero in mean. Also $\sum_{j\le a}(C_j/B_0-u_{j-1})$ tends to zero in mean square. With probability tending to one all ratios are in $[1/2,3/2]$. Taylor expansion of their logs has total remainder tending to zero in probability. Since $(C_j/B_0)/u_{j-1}=y_j/y_{j-1}$ and $y_0=1$, this gives $y_a\to1$ and then $x_a\to1$ in tilted probability.

Only a fixed number of doublings from $a$ to $m$ remain. Use the endpoint pairs and $\lambda=M^{-1/12}$, with total failure $o(1)$ by the initial $O(M^{-1/3})$ estimate. Thus $x_m\to1$, and $u_m\to1$ gives $y_m\to1$ in tilted probability. This is impossible since $E_{\mathbb Q} y_m^4\le E_S A_{-m}^4/Z_0\ll\delta^{1/5}$. The lemma follows.

