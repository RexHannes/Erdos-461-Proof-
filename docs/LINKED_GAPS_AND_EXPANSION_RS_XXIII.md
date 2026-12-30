# Erdős #461 · Rising Sea XXIII

## Part I. A repeat distance tested on its own label

31 December 2026 · PR_Huang research series · Proofs for independent review

### 1. The experiment

The [problem](https://www.erdosproblems.com/461) concerns
$$
 s_i=\prod_{p<T}p^{v_p(n+i)},\qquad f=|\{s_i:1\le i\le T\}|,
 \qquad X_i=\log\operatorname{rad}(s_i),\quad L=\log T,\quad R=\log(T/f).
$$
Here $n\ge0$ and $T\ge3$ are integers, $p$ denotes a prime, and the interval and prime cutoff are literal. A collapse is a sequence with $R\to\infty$. The uniform assertion $f\gg T$ is open in this paper. None of the results in Part I requires an upper bound on the height of $n$, a Poisson–Dirichlet approximation, or a rational exclusion assumption.

**Part I** tests an actual distance on a third member of the very same label. **Part II** proves the small-set estimate used in Part I and treats the two large rectangles, the unconditioned gap marginal, and near avoidance by mixtures of independent laws. Part II has its own notation and equation numbering. **Part III** uses the high prime factors of an unlocated distance to choose a group of matching labels. It forces excess at many scales, with the distinction between the generating pair and the query stated explicitly. The companion papers give the exact reconstruction from strict overflows and a stress test retaining two overlapping systems of joint prime counts.

Draw a uniform original row $x$. Put $s=s_x$, $F_s=\{i:s_i=s\}$, $m=m_s=|F_s|$,
$$
   H=T/s,\qquad D=\log H,\qquad
   \ell=\log D,\qquad w=(\log\ell)^2,\qquad \kappa=2\log 2-1.
$$
Use these iterated logs only at large $D$. Under collapse $D\to\infty$ in probability by the spacing bound $\Pr(D\le u)\le(1+e^u)f/T$ for $u\ge0$.

If $x$ is in the first half of its fibre, draw $y$ uniformly in its third quarter and $z$ uniformly in its last quarter, independently given $s$ and the half. Otherwise draw $y$ from the second quarter and $z$ from the first. Use rank boundaries $\lfloor jm/4\rfloor$ for $j=1,2,3$. Set
$$
                   h=|z-y|,\qquad j=x+z-y.                       \tag{I.1}
$$
Use the experiment only when $m\ge8$, losing $O(f/T)$ mass. There is no wrap. All three source rows have the same original label. In particular $s\mid n+j$, and $j$ lies between the two extreme source rows. The translated position can itself coincide with $y$.

Write $\nu_s$ for the gap law from a uniformly random unordered pair in $F_s$. Every probability of a specified set of gaps using (I.1) is at most $32$ times the corresponding probability under $\nu_s$, since the two quarters have size at least $m/8$. This is the **conditional** gap law of the original uniform-row, then uniform-partner experiment. We know which fibre supplied the gap. The experiment differs from returning a sampled gap to the precise endpoint which generated it.

At $x$ keep two statistics.

* $N_x$ is the number of **distinct** distances available from the prescribed two quarters for which $X_j>L+w$.
* $q_x$ is the probability under (I.1) that $|X_j-L|\le w$.

The first counts genuine singleton positions even with the full original threshold. The second permits both sides of that threshold. In the second test the full label obeys $s_j\ge Te^{-w}$ and its multiplicity is at most $1+e^w$.

### 2. Results for the linked experiment

**Theorem A.** There exists an absolute $\delta>0$ such that on every collapse
$$
       \Pr_x\left(N_x<H^{1/2+\delta},\ q_x<1/4\right)=o(1).       \tag{I.2}
$$
We may further require the distances counted in $N_x$ to have at least $m^2/(H D^{10})$ representations by the prescribed two quarters, with the same conclusion. The first alternative then gives at least $H^{-1/2+\delta/2}$ probability of exceeding $L+w$ under the actual law $\nu_s$ with the indicated orientation, for large $H$. Gaps outside the interval score zero. The second gives probability at least $1/128$ of reaching the indicated short band under that law.

**Theorem B.** For every fixed $\epsilon>0$ one has, along every collapse,
$$
 \Pr_x\big\{ R\ge(\kappa+\epsilon)\log D,\quad
                  N_x<H^{1/2+\delta}\big\}=o(1).                    \tag{I.3}
$$
There is no conditioning on a rare event in (I.3). In particular if
$$
                   f\le T/(\log T)^{\kappa+\epsilon},
$$
then the first alternative holds at $1-o(1)$ of the original rows. The absolute deficit $D$ at a row, rather than the maximum possible $\log T$, determines the more general test.

Let $V$ run over powers of two. For $V\le D<2V$ set $w_V=(\log\log(2V))^2$ and $A_V=\{i: |X_i-L|\le w_V\}$. For every $\epsilon>0$ and every collection of sufficiently late layers the probability of drawing one of these layers and entering its band is at most
$$
               o(1)+\sum_V V^{\kappa+\epsilon}\frac{|A_V|}{T}.          \tag{I.4}
$$
The error tends to zero as the first layer tends to infinity, uniformly in starts and lengths. This version tests arbitrarily slow collapse against the **observed** terminal population. Replacing $|A_V|/T$ by its crude upper bound $(1+e^{w_V})e^{-R}$ loses information.

### 3. Keeping typical fibres

For $s$ with $H$ large, all the cofactor values $(n+i)/s$, $i\in F_s$, lie in an interval of length $H$ and avoid every prime below $T$. Hence
$$
                     m_s\ll H/D                                   \tag{I.5}
$$
by the one-root upper sieve, for example [XXII, (6)](https://github.com/RexHannes/Erdos-461-Proof-/blob/99a21c1e08d76946191045b5f7cfe1c7647a9c57/docs/TWO_STARTS_AND_EXPANSION_RS_XXII.md) with dimension one. We keep the names satisfying
$$
             K_s=\max(1,H/(m_sD))\le \ell^2 .                      \tag{I.6}
$$
The probability omitted on layer $[V,2V)$ is $O(1/(\log V)^2)$, by summing $m_s/T\le 1/(sD(\log D)^2)$ over the omitted names and using $\sum 1/s\ll V$ on that layer. These errors are summable over dyadic layers.

We further require
$$
   \log(s/\operatorname{rad}s)\le w/16,\qquad
              \sum_{p\mid s}(\log p)/p\le w/16.                    \tag{I.7}
$$
Both variables are tight under uniform row sampling. For the first discard squares at primes above a large fixed constant $P$ at cost $O(1/P+\pi(T)/T)$, then truncate the valuations at finitely many primes by progression counts. For the second the mean is at most $\sum_{p<T}(\log p)(1/p+1/T)/p=O(1)$. As $D\to\infty$ in probability this suffices. For a bound on all layers $D\ge V_0$, use the threshold at $V_0$ and take $T\ge e^{V_0}$.


### 4. Three rough sources

Let $N=\lfloor(n+T)/s\rfloor-\lfloor n/s\rfloor=H+O(1)$ and $b=\lfloor n/s\rfloor$. The cofactor grid has coordinates $1\le r\le N$, with physical point $s(b+r)-n$. We identify subsets of $F_s$ with the corresponding coordinates. For $P$ a nonempty subset of this fibre write $\widehat\mu_P(t)=|P|^{-1}\sum_{r\in P}\exp(2\pi i rt)$. On the unit circle with probability measure,
$$
   \|\widehat\mu_P\|_3
        \ll N^{-1/3}\left(\frac{N}{|P|\log N}\right)^{1/2}.           \tag{I.8}
$$
We specify the height issue in the use of [Green–Tao, Restriction theory of the Selberg sieve, Propositions 3.1, 4.1, 4.2](https://arxiv.org/pdf/math/0405581). Apply Proposition 3.1 to the **unshifted** form $F(r)=r$, with sieve parameter $Q=\lfloor N^{1/20}\rfloor$. Translate its entire majorant to $\beta(r)=\beta_Q(b+r)$. This is nonnegative on all integers and is $\gg\log N$ on $P$ by the all-integers majorant property for the unshifted form, since $b+r$ has no prime factor through $Q$. Translation multiplies the rational coefficients in (3.3) by unit phases. One must still handle a pointwise bound used in their proof. Prove the restriction inequality (4.1) for the **smaller weight** $\beta_*(r)=c(\log N)1_P(r)$ with fixed small $c>0$. In the restricted test (4.2) at any fixed small $\epsilon>0$, if the frequency set $B$ has size $>Q^\epsilon$, Parseval for $\beta_*$ gives $O((\log N)|B|)\ll_\epsilon |B|^{1+\epsilon}$. For $|B|\le Q^\epsilon$ dominate the nonnegative test by the translated $\beta$. The rest of their restricted test proof, starting with the positive smooth cutoff on p.10, uses the Fourier expansion and absolute coefficient bound, both valid here. Thus the counting estimate after Poisson summation is unchanged. This proves (4.2) for $\beta_*$ and the dyadic summation gives (4.1) at exponent $3/2$. Dualize as in (4.7), applying it to $a_r=1_P(r)\exp(2\pi i r\tau)$, and integrate the grid shift $0\le\tau<1/N$. The $N$ shifted frequencies cover the circle once. Dividing the resulting $L^3$ bound by $c|P|\log N/N$ gives (I.8). Substituting the potentially unbounded constant coefficient $b$ into the original size hypotheses for the linear form would not be justified.

Take three independent uniform sources on ordered subsets $P_1,P_2,P_3$ of $F_s$, each of size at least $\rho m_s$ for fixed $\rho>0$, with the second between the first and third. The order may run in either direction. Write $\pi$ for the law of $r_1-r_2+r_3$ in $[1,N]$. By Fourier inversion, Hölder and (I.8),
$$
    \|\pi\|_\infty\le\int|\widehat\pi(t)|\,dt
                         \ll_\rho K_s^{3/2}/N.                     \tag{I.9}
$$
For $1\le u\le(\log N)/2$ define
$$
   Y(r)=\sum_{e^u<p\le N e^{-u},\ p\nmid s,\ p\mid b+r}\log p .
$$
The uniform real-frequency bound in [XXII §9, (8)](https://github.com/RexHannes/Erdos-461-Proof-/blob/99a21c1e08d76946191045b5f7cfe1c7647a9c57/docs/TWO_STARTS_AND_EXPANSION_RS_XXII.md) applied to this length, followed by (I.9), gives
$$
   \left|\mathbb E_\pi Y-\sum_{e^u<p\le N e^{-u},\ p\nmid s}\frac{\log p}p\right|
                \ll_\rho K_s^{3/2}(1+u)^4 e^{-u}.                 \tag{I.10}
$$
The centered sequence in the Fourier comparison is extended as zero off $[1,N]$. The conclusion uses the fact that the entire output of these ordered sources is in that interval. We have removed primes dividing $s$ to avoid crediting a radical twice. The discrepancy estimate permits this deletion since it bounds the sum of absolute discrepancies for the individual primes.

Take $u=w/16$. The right side of (I.10) is $o_\rho(1)$ since $K_s\le\ell^2$. At the corresponding physical output $j$,
$$
 W(r)=\log\operatorname{rad}s+Y(r)\le X_j,\qquad
                      \mathbb E_\pi(W-L)\ge-w/4-O(1).             \tag{I.11}
$$
Indeed the two losses in (I.7) are each at most $w/16$, the end bands cost $2u+O(1)$ and $\log N=D+O(1/H)$.

### 5. Proof of Theorem A

We prove that on every large grid satisfying (I.6)–(I.7) the fraction of violating source rows is $o(1)$. Otherwise take a fixed positive fraction in one half, take those rows as $P_1$ and the prescribed quarters as $P_2,P_3$. All estimates are uniform for each such fixed fraction.

Use Part II Theorem 1, (1) at length $N$ and $\theta=1/2$, with its $\delta_0>0$ reduced below $1/10$. On the largest $\lfloor N^{1/2+\delta_0}\rfloor$ values of $Y$ the total is $O(N e^{-u/2}+N^{1-\delta_0})$. By (I.9) the contribution of these positions to the average of $Y$ is $o(1)$. Elsewhere $Y\ll N^{1/2-\delta_0}$. For the moment include all distances in $N_x$. If each chosen $x$ has fewer than $H^{1/2+\delta}$ of them, with $0<\delta<\delta_0/3$, then the probability of $X_j>L+w$ given that $x$ is at most $O(H^{1/2+\delta}/m)$ since any one distance fixes at most one $z$ per $y$. On multiplying by the bound for the remaining $Y$ this costs $o(1)$ by (I.6).

For the strengthened version there are also distances of representation count below $m^2/(HD^{10})$. For each fixed $x$ these give probability at most $64/(HD^{10})$ at any output. Since $\sum_r Y(r)\ll ND$, their total cost is $O(D^{-9})$. In either case $(W-L)_+\le Y$. Thus the upper tail $X_j>L+w$ contributes at most $o(1)$ on the positive side. The rest has $W-L\le w$ in the band and $W-L<-w$ below it. The band has probability less than $1/4$ by the selection of $P_1$. Consequently the mean is at most $-w/2+o(1)$, contradicting (I.11). This proves (I.2) and its strengthened version. For each counted gap the probability under $\nu_s$ is at least $2/(HD^{10})$. The asserted probability bound follows.

This argument actually forces a remaining mean $\gg w$ of the positive part of $W-L$ on $X_j>L+w$ whenever the mean band probability is below $1/4$ on a fixed fraction of a half. Removing the same number of distances per row as above costs $o(1)$ there. The mean is over the chosen source fraction, prior to any renormalization.



### 6. How many source labels can use the same output?

We prove (I.4). Fix a small constant $\eta>0$. Let $\omega_y(v)$ count the distinct primes at most $y$ dividing $v$. Consider any dyadic layer $V\le D<2V$. On the event $j\in A_V$ we may require, except on probabilities summable in the layers,
$$
 \omega_{\exp(3V)}(s)\le(1+\eta)\log V,\qquad
 \omega_{\exp(3V)}(\operatorname{rad}s_j/\operatorname{rad}s)\le(1+\eta)\log V .                     \tag{I.12}
$$

For the first assertion, on any interval $(M/e,M]$ of label values the harmonic weight of the test $(1+\eta)^{\omega_y(s)}$ is
$$
   \le e\prod_{p\le y}(1+\eta/p)\ll_\eta V^\eta
     \quad(y=e^{3V}).
$$
Expand over squarefree divisors and use that the harmonic weight of multiples of $d$ in this interval is at most $e/d$. There are $O(V)$ such unit log intervals in the layer. Their weights transfer to the row law at cost $O(1/V)$ by (I.5). The failure probability is $O_\eta(V^{-I(1+\eta)})$, where $I(a)=a\log a-a+1>0$ at $a=1+\eta$.

For the second assertion, by (I.9) on either half the cofactor output law is dominated by $O((\log V)^3)$ times uniform on its actual $N$ slots. Put $k_0=\lfloor(\eta/4)\log V\rfloor$, for $0<\eta<1/4$ and $V$ large. Use it both as the moment order and to define the cutoff $P=N^{1/k_0}$. On the uniform grid the $k_0$th falling factorial moment of the count up to $P$ is at most $2(\sum_{p\le P}1/p)^{k_0}$ since every product of $k_0$ distinct such primes is at most $N$ and has at most twice its expected number of multiples. Since $\sum_{p\le P}1/p\le\log V+O(1)$, a count at least $(1+\eta/2)\log V$ has probability
$$
         \le 2\left(\frac{\log V+O(1)}{(1+\eta/4)\log V}\right)^{k_0}
                \ll_\eta V^{-c_\eta}.
$$
For arbitrary cofactor heights, primes beyond $P$ cannot simply be bounded by the logarithm of the cofactor. In (I.4) we need the second assertion **only on $j\in A_V$ and for primes not dividing $s$**. On such rows the product of all these distinct new primes is at most
$$
        \exp(X_j-\log\operatorname{rad}s)
               \le H\exp(w_V+w/16) .
$$
Hence at most $(1+o(1))k_0$ of them exceed $P$. Thus the second assertion of (I.12) follows with a summable error even after multiplying by $O((\log V)^3)$.

For fixed physical $j\in A_V$, all possible retained source radicals divide $\operatorname{rad}s_j$. Every prime above $e^{3V}$ in that radical must be included in the source, by the last product bound. By the two tests the remaining number of distinct primes to decide on is at most $(2+2\eta)\log V$. There are at most
$$
                2^{(2+2\eta)\log V}\exp(w_V/16)                  \tag{I.13}
$$
possible original source labels, since after the radical is given one can record the integer $s/\operatorname{rad}s$ by (I.7). Each such label supplies joint probability at most
$$
    \frac{m_s}{T}\,\frac{O(K_s^{3/2})}{N}
                      \ll \frac{(\log V)^3}{TV}.                  \tag{I.14}
$$
This is an upper bound, regardless of how the grids overlap. Multiply (I.13) and (I.14) and choose $\eta$ sufficiently small for the desired $\epsilon$ to prove (I.4).

Now restrict to layers with $R\ge(\kappa+\epsilon)\log D$ at the sampled row. Necessarily $V\le\exp(R/(\kappa+\epsilon))$. Use (I.4) with $\epsilon/3$ and the bound $|A_V|/T\le(1+e^{w_V})e^{-R}$. The sum of these dyadic contributions is $o(1)$ by geometric summation, as $w_V=o(\log V)$. Fixed initial layers have negligible source mass by spacing, so we can also send the start of the tail to infinity. Markov now bounds the fraction with $q_x\ge1/4$ on the specified event by $o(1)$. This and Theorem A prove Theorem B.

### 7. A wider band and a genuine stress test

**Corollary.** In (I.2) and (I.3) one may replace $1/2+\delta$ by $6/11-\xi$ for every fixed $0<\xi<6/11$ if the band and excess tests use $w=\sqrt{\ell}$. Formula (I.4) then holds with $w_V=\sqrt{\log(2V)}$. The requirement on the number of representations still applies.

To see this, sum only the dyadic terms with $j\ge u/\log 2-1$ in Part II §5. At length $N$, for $|A|\le N^{6/11-\xi/2}$ one obtains
$$
       \sum_{r\in A}Y(r)\ll_\xi N\exp(-c_\xi u^{1/12})+N^{1-c_\xi}
$$
with some $c_\xi>0$, absorbing the polynomial loss from summing the tail into the exponential. Here $u=w/16$. This beats the factor $\ell^3$ in (I.9). The remaining individual values are $O_\xi(N^{5/11+\xi/2})$ by averaging the largest terms. Multiplying this by $O(H^{6/11-\xi}/m)$ still gives $o(1)$. All arguments for the terminal band use only $w_V=o(\log V)$ and the earlier lower growth requirements. For an actual gap-law probability bound one may apply the result at $\xi/2$, giving at least $H^{-5/11-\xi}$ in the first alternative.

**An exact obstruction to a purely local proof.** Take even $T=2c$ tending to infinity. For every prime $p<T$ choose the least power $p^a>T$. Impose $n\equiv0\bmod p^a$ at $p\le c$ and $n\equiv-c\bmod p^a$ at $p>c$. Choose a positive CRT representative. Each upper prime hits only $c$. For large $T$ the labels are
$$
  s_c>T,\qquad F_1=\{1\}\cup\{p:c<p<T\},\qquad
  s_i=i\quad(i\notin F_1\cup\{c\}).
$$
In particular $|F_1|\sim T/(2\log T)$ and $f/T\to1$. At this fibre **no ordered test (I.1) has even $X_j>L$**. When all sources are upper primes, $j$ lies between two of them. If one source is 1 it is an outer source and $j$ is 1 plus a positive difference of upper primes, at most $c-1$. Both cases miss $c$.

Moreover for a uniform $x$ in this fibre, $q_x\to1$ in probability. The source 1 costs $O(1/m)$. Apart from it, $j>c$ and the output law is bounded by $O(1/T)$ per position by (I.9), applied on each half with $K_1=O(1)$. Thus hitting $F_1$ costs $o(1)$. On the remaining positions $s_j=j>c$ and $\log(j/\operatorname{rad} j)$ is tight under this bounded-density law, by the prime-power mean bound. This proves the assertion by averaging $1-q_x$. The example retains all progressions and all absences at a single start. It shows why the passage through the global label count in §6 cannot be replaced by an assertion solely about a large fibre.

### 8. What would close the argument?

For example, on a collapse, if a fixed positive source fraction satisfied $R\ge(\kappa+\epsilon)\log D$ and at each such row only $H^{1/2+o(1)}$ distances gave $X_j>L+w$, (I.3) would give a contradiction. There is no such upper bound proved here. For very slow collapse, (I.4) exposes a second issue. The same near-terminal parent row can have many divisors of the permitted sizes and receive many different incoming triples. Dropping the factor $V^\kappa$ would be unjustified. The proof counts the candidate primes on those actual rows and preserves that factor.

At a repeated label of size $m$, taking the exact sampled pair back to its own endpoint always hits that label, even when $m$ grows. In (I.1) there is a third occurrence and we never claim that the original pair, or the unlocated decoder of XXI, is given that occurrence. The tests here are arithmetical consequences of hypothetical collapse. They do not prove a positive lower bound for the unlocated posterior redraw.

The following part supplies a concentration estimate used in §5 and separate criteria for the two proposed rectangle extractions. References to XXII are to its pinned version. No external certification or priority claim is intended.

---

## Part II. How many distinct rows must pay?


31 December 2026 · Research proof submitted for independent checking

### 1. Overview

Let $T\ge 3$, $n\ge0$ be integers. Throughout $p$ denotes a prime. Write
$$
 s_i=\prod_{p<T}p^{v_p(n+i)},\quad f=\#\{s_i:1\le i\le T\},\quad
 L=\log T,\qquad R=\log(T/f).
$$
Use the radical only for the observable
$$
 X_i(u)=\sum_{\substack{p<T,\ p\le T e^{-u}\\p\mid n+i}}\log p,\qquad
 S_i(u)=(X_i(u)-L)_+,\quad E(u)=\{i:S_i(u)>0\},\quad
 U_i=(L-X_i(0))_+ .
$$
A row in $E(u)$ has a singleton **original** label. Calculate all values on the actual interval before using cyclic addition on $T$ rows. An assumption of collapse means $R\to\infty$ and places no restriction on its rate or on the size of $n$.

The main input here is a concentration bound for a small set of rows. Its proof uses additive relations among the indices of a progression, the growth of sets of reciprocal sums, and a finite projection argument. We give the details since the density at which the projection argument must work can be a power of the length of the progression. A three-term arithmetic progression need not exist at that density.

**Theorem 1 (concentration, unconditional).** The classes for the different primes may be assigned arbitrarily, with just one class per prime. Define $X_i(u)$ with those classes. For every fixed $0<\theta<1$ there is $\delta=\delta(\theta)>0$ such that
$$
 |A|\le T^{1/2+\delta}
 \quad\Longrightarrow\quad
 \sum_{i\in A}X_i(u)\ll_\theta
 T e^{-(1-\theta)u}+T^{1-\delta}\qquad(0\le u\le L).             \tag{1}
$$
For every fixed $0<\xi<6/11$ one also has
$$
 |A|\le T^{6/11-\xi}
 \quad\Longrightarrow\quad
 \sum_{i\in A}X_i(0)\ll_\xi T.                                    \tag{2}
$$
All sets may be chosen after the classes are fixed. The bound (1) is elementary. For (2) we use the Katz–Tao projection estimate and a quantitative three-term progression theorem.

Here are consequences using the analytic estimates of XXII. The entropy deficit of a law $\pi$ on the cyclic rows is $D(\pi)=\sum_j\pi(j)\log(T\pi(j))$, with zero terms omitted.

**Theorem 2 (rectangles, conditional on collapse).** Let $C,H$ be row and shift sets. In each case below, after deleting any $\lfloor T^{1/2+\delta}\rfloor$ shifts separately on each row, the number of ordered pairs in $C\times H$ that remain and whose sum lies in $E(u)$ is at least $T^{3/2+\delta}$, for a suitable fixed $\delta>0$ and $u$ as specified. The average remaining surplus on the rectangle, using the original denominator $|C||H|$, is $\gg R$. These conclusions continue to hold after removing any additional $\lfloor T^{1/2+\delta}\rfloor$ distinct **sum values** globally.

* For fixed $0\le a\le b$ with $3a+b<2$, take $|C|\ge T e^{-aR}$, $|H|\ge T e^{-bR}$ and any fixed $d$ strictly between $(a+b)/2$ and $1-a$. Use $u=dR$. For all but $o(|C|)$ rows of $C$ individually, at least $T^{1/2+\delta}$ shifts survive with sum in $E(u)$ and the average remaining surplus over $H$ is $\gg R$. The exceptional rows can be fixed before the deletions. This includes $a=1/4$, $b=1$.
* For any fixed $K<\infty$ there is $c_K>0$ such that the rectangle conclusions hold for $|C|,|H|\ge T e^{-(1+c_K)R}$ if the sum law $\pi$ of independent uniform points of $C,H$ satisfies $D(\pi)\le K$. Take $u=(1+2c_K)R$. This includes the proposed equal sizes $f,f$ with bounded normalized additive energy. Here the conclusion is on the rectangle as a whole.

Exponents and implied constants may depend on the fixed parameters. At the equal sizes the handoff's count is $f e^{\Omega_K(R)}$. The new bound is polynomially larger since $R=o(L)$.

**Theorem 3 (genuine distances, conditional on collapse).** Draw a uniform row and then a uniform different row of the same label. Write $\nu(h)$ for the unconditional probability of distance $h>0$, so singletons give no positive mass. For every fixed $\beta>0$ and $0<\xi<6/11$, outside at most $\beta T$ query rows $i$, the following hold with **either sign** after deleting any $\lfloor T^{6/11-\xi}\rfloor$ positive distances separately at $i$. With $D_i$ the deletion set, one has
$$
 \sum_{\substack{1\le h\le T/2\\ h\notin D_i}}\nu(h) S_{i\pm h}(0)\gg_\beta R,\qquad
 \sum_{\substack{1\le h\le T/2\\ h\notin D_i}}\nu(h)1_{E(0)}(i\pm h)
                  \ge T^{-5/11-\xi}.                              \tag{3}
$$
In particular there must be more than $T^{6/11-\xi}$ distinct such hitting distances initially, for most query rows. One may use the sign that avoids wrap. These are translated queries. The actual endpoint conditioned on its sampled gap is a different law.

The conclusions concern concentration under the stated hypotheses. Even the lower bound $T^{3/2+\delta}$ is compatible with sparse pseudorandom exceptional sets on a rectangle of area $T^{2-o(1)}$. We obtain a more permissive sufficient condition for contradiction. We have not constructed the required rectangle.

### 2. An elementary obstruction to reciprocal sums of low complexity

We start with a finite lemma. Fix $0<\theta<1$. For all sufficiently large integers $N$, let $B\subseteq[1,N]$ consist of at least $N^\theta/2$ integers. A balanced relation of order $m$ is an equality of two sums of $m$ members, allowing repetitions. Suppose $t$ is a complex number distinct from the members of $B$. Then
$$
          x\longmapsto \frac1{x-t}                                \tag{4}
$$
cannot preserve **all** balanced relations through a sufficiently large order depending only on $\theta$.

Indeed, choose a fixed integer $m_0>2/\theta$. Among the multisets of $m_0$ members there are two different ones with equal sum, by the count of possible sums. Cancelling shared terms leaves a nonzero combination of simple fractions with distinct poles and nonzero integer coefficients. Its numerator after clearing the denominators is a nonzero polynomial of degree $<2m_0$ and coefficients $O_{m_0}(N^{2m_0})$. If (4) preserves this relation, $t$ is algebraic. Its primitive minimal polynomial $P$ has bounded degree and
$$
               1\le |P(x)|\le N^{C}\quad(x\in B)                 \tag{5}
$$
for some $C=C(\theta)$. To see the upper bound, the modulus of every root of the first polynomial is bounded by one plus its maximum coefficient magnitude. Gauss's lemma bounds the leading coefficient of the primitive factor by that same magnitude. Expand its linear factors.

For a fixed larger $m$ consider **any** collision
$$
      \sum_{j=1}^m(x_j-t)^{-1}=\sum_{j=m+1}^{2m}(x_j-t)^{-1}
                        \qquad(x_j\in B).
$$
Writing $b_j=|P(x_j)|$, one has
$$
                     b_j\mid\prod_{k\ne j} b_k .                   \tag{6}
$$
For a repeated $x_j$ this is immediate. For a unique $x_j$, clear all denominators with their multiplicities. The resulting integer polynomial vanishes at $t$, so $P$ divides it over the integers. Evaluating at $x_j$ shows that $b_j$ divides $\prod_{k\ne j}(x_k-x_j)$. Reduce $P(x_k)$ modulo $b_j$. It is a multiple of $x_k-x_j$ in that ring. This proves (6). In the identically zero case a unique pole is impossible.

Randomly permute the $2m$ coordinates and put
$$
             d_j=b_j/\gcd(b_j,\prod_{k<j}b_k)
$$
in the new order. Condition on the identity of the entry in slot $j$. At a prime power valuation of $b_j$, distribute its exponent in integer units over the other entries, never assigning more units than each entry's valuation. This is possible by (6). The units assigned to earlier slots are covered. Consequently
$$
 \mathbb E\log d_j\le \frac{2m-j}{2m-1} C\log N.
$$
Fix $\eta=\min(1/8,\theta/(32C))$ and $r=\lfloor\eta m\rfloor$. For each of the last $r$ slots the chance of $d_j>N^{\theta/4}$ is at most $1/4$ for large fixed $m$. Some ordering therefore has at least $\lfloor r/2\rfloor$ slots satisfying $d_j\le N^{\theta/4}$. Record the permutation and these slots at bounded cost depending on $m$.

When decoding such a slot, the covered factor of $b_j$ divides the already known product, which is $\le N^{2mC}$ and has $N^{o(1)}$ divisors for fixed $m,C$. This uses the elementary divisor bound, obtained for example by bounding $e+1$ by $p^{\epsilon e}$ on sufficiently large primes and absorbing the finitely many other primes into a fixed constant. The small $d_j$ and a choice among at most $2\deg P$ preimages then specify $x_j$. There are at most $N^{\theta/4+o(1)}$ choices instead of $|B|$. Hence the total collision count is at most
$$
     O_m\big(|B|^{2m} N^{-(\theta/2)\lfloor r/2\rfloor}\big).
$$
Fix $m$ large enough for the saving exponent to exceed two. If all order-$m$ relations were preserved, the number of different sums of $m$ reciprocals would be at most $mN$. Cauchy gives at least $|B|^{2m}/(mN)$ collisions, a contradiction. This proves the lemma uniformly in the shift, including nonreal shifts.


### 3. From many indices to a bounded certificate for a direction

The following argument is motivated by [Tao, *Sum-difference exponents for boundedly many slopes, and rational complexity*](https://arxiv.org/abs/2511.15135). We give the needed projection estimate below and do not need a quantitative constant from that paper.

Let $B\subseteq[1,N]$, $|B|\ge N^\theta$. Fix three distinct indices $a,b,c$ in $B$. Use the normalized slopes
$$
         z_x=s\frac{x-a}{x-b},\quad
         s=\frac{c-b}{c-a},\qquad z_a=0,\ z_b=\infty,\ z_c=1 .
$$
The target $s=z_\infty$ has a rational expression involving at most $O_\theta(1)$ of the finite slopes, with a bounded number of additions, subtractions, products and divisions from $0,1$ and those slopes. All denominators used are nonzero. The number of expressions is also bounded in terms of $\theta$.

To prove this, work on $B'=B\setminus\{b\}$. For every nontrivial balanced relation through the order in §2 write its signed multiplicities $c_x$ after cancellation. Form the polynomial
$$
             F(Z)=\sum_{x:c_x\ne0}c_x
                        \prod_{\substack{y\ne x\\c_y\ne0}}(z_y-Z).
$$
This polynomial is nonzero by evaluating at any involved slope. It vanishes at $s$, since $(z_x-s)^{-1}=(x-b)/(s(b-a))$. If $w\ne s$ were another common complex root, remove the at most one index with $z_x=w$. On the remaining set all the relations imply the corresponding identities for $(z_x-w)^{-1}$. As a function of $x$ this is a constant plus a nonzero multiple of
$$
            \frac1{x-t},\qquad t=\frac{sa-wb}{s-w}.
$$
The remaining set has at least $N^\theta/2$ members and avoids $t$. Section 2 excludes this possibility. Thus the monic gcd over $\mathbb Q$ is $(Z-s)^e$ for some positive integer $e$.

Starting with any one polynomial, keep a new polynomial only when it strictly lowers the current gcd degree. The initial degree and number of retained polynomials are bounded in terms of $\theta$. The Euclidean algorithm on these bounded degrees, followed by extracting the coefficient $-es$ of the monic gcd, proves the claim. There are only finitely many arithmetic circuits here since the orders, coefficient sizes in the signed multiplicities and numbers of divisions are bounded. It is irrelevant that finding a good subfamily might take many inspections.

**Projection consequence.** Take a set $A$ of $k$ integers. Fix the bounded list of indices certifying $s$, including $a,b,c$. Consider all rational affine maps $x\mapsto y+xp$ taking each of these indices into $A$. Then the number of **distinct** $p$ is
$$
                           \ll_\theta k^{2-\sigma}                 \tag{7}
$$
for some $\sigma=\sigma(\theta)>0$. Translating all the indices together changes none of the normalized slopes or the number of directions.

Here is a proof to specify the uniformity. Choose one such map per direction. Form the graph of
$$
             u=y+ap,\qquad v=-(y+bp)/s .
$$
Each coordinate set has size at most $k$. For a finite certified slope $r=z_x$, the projection $u+rv=(a-b)(y+xp)/(x-b)$ also has size at most $k$. The target $u+sv=(a-b)p$ is injective on the graph. Suppose the graph has $\rho k^2$ edges with $\rho>0$.

We recall a short dense graph argument. Pad the two sides to size $k$ and iteratively discard vertices with degree below $\rho k/4$. At least $\rho k^2/2$ edges remain. Call a pair of left vertices bad if they have fewer than $\rho^5 k/10^5$ common neighbours. Summing bad ordered pairs inside the neighbourhoods of the right vertices gives at most $\rho^5 k^3/10^5$. At least $\rho k/2$ right vertices are present. Some such neighbourhood $A_0$, of size at least $\rho k/4$, thus contains at most $\rho |A_0|^2/1000$ bad pairs. Remove from $A_0$ any vertex with more than $\rho |A_0|/32$ bad partners in it. The remaining set $P$ has size at least $|A_0|/2$. Take $Q$ to be the right vertices with at least $\rho|A_0|/16$ neighbours in $P$. There are $\gg\rho^2 k^2$ edges between $P,Q$, since vertices in $P$ had degree at least $\rho k/4$. In particular each set has size $\gg \rho^2 k$.

Every $u\in P,v\in Q$ is linked by $\gg \rho^7 k^2$ three-edge walks $u,v',u',v$. Indeed there are at least $\rho |A_0|/32$ good choices of $u'$ next to $v$ and then at least $\rho^5 k/10^5$ choices of $v'$. For each nonzero finite certified $r$, including $1$, the triples
$$
                 (u+rv',\,u'+rv',\,u'+rv)
$$
are distinct for fixed endpoints. Their alternating sum gives $u+rv$. As there are at most $k^3$ triples,
$$
                      |P+rQ|\ll \rho^{-7} k .                      \tag{8}
$$

For completeness let $K(r)=|Q-rQ|/|Q|$. The triangle inequality for sets $|A-B|\le |A-C||C-B|/|C|$ follows by fixing a representation of each difference and inserting each member of $C$. By (8) with $C=-P$ we have $K(r)\ll \rho^{-O(1)}$ on the certified slopes, including $1$ and trivially $0$. Such bounds persist under arithmetic operations. Inversion of a nonzero scalar leaves $K$ unchanged, and multiplication costs at most the product by the triangle inequality. For additions and subtractions, $rQ$ is covered by $\le K(r)$ translates of $Q-Q$, by taking a maximal disjoint family of translates $Q-z$ with $z\in rQ$. Therefore $K(r\pm r')$ is at most $K(r)K(r')|3Q-2Q|/|Q|$, where multiples here denote iterated sumsets.

Here is the elementary bound $|3Q-2Q|\le K(1)^5|Q|$. Choose nonempty $D\subset Q$ minimizing $\kappa=|D-Q|/|D|$. For every finite set $B$, $|D+B-Q|\le\kappa |D+B|$. Add each translate $D+b$ in turn. If its intersection with the earlier union has size $l$, at least $\kappa l$ elements of $D+b-Q$ were already counted, by minimality applied to the translated intersection. The new contribution is thus at most $\kappa(|D|-l)$. Iterate to obtain $|D-jQ|\le\kappa^j |D|$ and apply the triangle inequality through $D$.

Consequently $K(s)\ll_\theta \rho^{-O_\theta(1)}$. Applying the triangle inequality through $-Q$ bounds $|P+sQ|\le |P+Q|K(s)$. Injectivity now gives $\rho^2 k^2\ll_\theta k\rho^{-O_\theta(1)}$, proving (7). This argument gives no attractive numerical value of $\sigma$. It does give a strict power saving independent of $N$ and the sizes of the rational slopes.

### 4. Proof of (1)

For each prime let $k_p$ count members of $A$ in its prescribed class. The first elementary saving, valid without any projection lemma, is
$$
       \sum_p k_p(k_p-1)\log p
              \le \sum_{i\ne j\in A}\log |i-j|\le |A|^2 L.          \tag{9}
$$
Each charged prime divides the difference. If $P\ge2$, the contribution from $p\le P$ is therefore
$$
              \ll P+|A|\sqrt{PL}.                                 \tag{10}
$$
Indeed separate the first hit and apply Cauchy–Schwarz to the remaining counts with weights $\log p$, using Chebyshev's estimate for the primes.

Choose a sufficiently small fixed $\kappa>0$ depending only on $\theta$ and use (10) at $P=T^{1-\kappa}$. This part is $\ll T^{1-\delta}$ if $\delta<\kappa/5$. At $p>P$ the prescribed progression in the interval has length $N_p$ equal to $\lfloor T/p\rfloor$ or $\lceil T/p\rceil$. Call it heavy if $k_p\ge N_p^\theta$ and $N_p$ is above the fixed minimum for §3. The indices of its hits in $A$ then contain a bounded certificate from §3. Since $N_p\le 2T^\kappa$, at most $O_\theta(T^{\kappa m})$ different lists of indices can occur, with $m=m(\theta)$ fixed. For each list use (7), counting directions $p$ only once per list. The heavy part, even allowing $2T^\kappa L$ for each such prime, costs
$$
                    \ll_\theta T^{\kappa(m+1)} L |A|^{2-\sigma}.
$$
Choose $\kappa(m+1)<\sigma/8$, then decrease $\delta$ so this is $\ll_\theta T^{1-\delta}$.

All other primes here have $k_p\ll_\theta(T/p)^\theta$. Summing over $p\le T e^{-u}$ with weights $\log p$ costs $\ll_\theta T e^{-(1-\theta)u}$ by partial summation. This proves (1). The proof uses the full interval of allowed progression indices even when $A$ was chosen retrospectively.

There is a simple obstruction to a much stronger decay rate in (1). Prescribe every prime progression through one common row. That single row carries log mass $\sim T e^{-u}$ when $T e^{-u}\to\infty$ by the prime number theorem. The factor $e^{\theta u}$ in (1) is available for arbitrarily small fixed $\theta$, at the cost of decreasing the power saving.

#### 4.1. An explicit certificate at the asymmetric benchmark

For $\theta=11/20$ one can bypass §2. Any set of at least $N^\theta$ indices contains three **disjoint** ordered pairs of the same positive difference for sufficiently large $N$. Indeed a difference is repeated $\gg N^{2\theta-1}$ times, and taking one edge excludes at most three edges of that difference. Write the indices
$$
           a,\ a+h,\ a+v,\ a+v+h,\ a+w,\ a+w+h,
$$
with $h>0$. In §3 take $b=a+h,c=a+v$ and put $r=z_{a+v+h}$, $m=z_{a+w}$, $l=z_{a+w+h}$. The normalized translation sends a slope $z$ to $2s-s^2/z$ on these pairs, so
$$
       r=2s-s^2,\qquad l=2s-s^2/m,\qquad s=(ml-r)/(2(m-1)).
$$
Disjointness gives $m\ne0,1$. Thus a single six-index pattern gives the certificate.

To record one explicit exponent, (8) and the bounds for $|P|,|Q|$ give $K(r),K(m),K(l),K(1)\ll \rho^{-18}$. Addition or subtraction costs an extra $90$ in the exponent beyond the sum of its two inputs. The numerator costs at most $144$, and the denominator at most $252$, forming $2$ as $1+1$. Hence $K(s)\ll\rho^{-396}$ and $\rho^2 k^2\ll \rho^{-403}k$. We can take $\sigma=1/405$ in (7). The choices $\kappa=1/25000$, $\delta=1/150000$ satisfy §4 with list length six. In §7, at $a=1/4,b=1,d=2/3$, we have $(1-\theta)d=3/10>1/4$. Thus Theorem 2 at these parameters permits e.g. $\delta=1/500000$ in both of its powers. These deliberately conservative values do not apply at the balanced entropy boundary.


### 5. Proof of (2)

Use the following two inputs.

1. By [Kelley–Meka](https://arxiv.org/abs/2302.05537), in the [Bloom–Sisask formulation](https://arxiv.org/abs/2302.07211), every three-term progression-free subset of $[1,M]$ has density at most $C\exp(-c(\log M)^{1/12})$.
2. By [Katz–Tao, Theorem 1.1](https://arxiv.org/pdf/math/9906097), if an integer set $A$ has size $k$, then the positive differences of three-term progressions contained in $A$ form a set of cardinality at most $k^{11/6}$. Apply their restricted sum and difference estimate to the endpoint pairs, whose sums lie in $2\cdot A=\{2a:a\in A\}$.

Let $0<\zeta<1/10$ be sufficiently small relative to $\xi$. In a progression of $N=N_p$ terms as above, put $M=\lfloor N^\zeta\rfloor$. For sufficiently large $N$ let $\rho_N=\exp(-c_\zeta(\log N)^{1/12})$ with $c_\zeta$ small enough that sets of density at least $\rho_N/2$ on $[1,M]$ necessarily contain a nontrivial three-term progression. If the indices of hits in $A$ have density at least $\rho_N$, then at least $\gg \rho_N N/M^2$ different step sizes of three-term progressions occur in those indices.

Indeed, for every integer $1\le d\le \rho_N N/(4M)$ split each residue class modulo $d$ into blocks of $M$ successive terms. The incomplete ends cost at most $dM$ indices, so some complete block has density at least $\rho_N/2$. It gives a step $j d$ with $1\le j\le M$. Any given step is produced at most $M$ times. Passing to $A$ multiplies the steps by $p$. Each resulting step at most $T$ is divisible by $O(L)$ different primes. Consequently the total $\sum N_p$ over such dense progressions is
$$
              \ll_\zeta L |A|^{11/6} T^{3\zeta},
$$
using $M^2/\rho_N\ll_\zeta T^{3\zeta}$. This is $o(T/L)$ on choosing $3\zeta<11\xi/6$.

For the remaining progressions the contribution of $2^j\le T/p<2^{j+1}$ is at most $O_\zeta(T\exp(-c'_\zeta j^{1/12}))$ by Chebyshev, absorbing bounded $N_p$ with a larger constant. Summation gives (2). In particular a set of $T^{6/11-\xi}$ rows cannot carry a fixed positive fraction of a diverging average surplus. The step-count argument here is useful because one difference per dense prime would lose the factor $N_p$.

### 6. Analytic inputs and the cap in the handoff

The concentration estimates (1) and (2) are independent of XXII. For the rectangle results we use [XXII §§7–9 and §10 after (26)](https://github.com/RexHannes/Erdos-461-Proof-/blob/99a21c1e08d76946191045b5f7cfe1c7647a9c57/docs/TWO_STARTS_AND_EXPANSION_RS_XXII.md). We state the transfer with its actual cutoff. If $u\to\infty$, $u=o(L)$, let $\alpha,\lambda$ be probability measures on rows and shifts, with squared norms relative to counting measure. Put $s=\log(T\|\alpha\|_2^2)+\log(T\|\lambda\|_2^2)$. For $s\le(2-\epsilon)u$ with any fixed $\epsilon>0$, the law $\pi=\alpha*\lambda$ of their independent cyclic sum satisfies
$$
            \mathbb E_\pi X(u)\ge L-u-o_\epsilon(u).               \tag{11}
$$
For the middle primes $e^u<p\le T e^{-u}$, XXII (19) and Cauchy give error $O((1+u)^4 e^{-u+s/2})$ about $L-2u+O(1)$. For the low primes use the lower floor $u-o(u)$ in the argument following XXII (26). Specifically, testing the two input laws individually by arbitrary centered signs on residue classes, the $2k$-th moment under uniform counting of the sum weighted by $\log p/p$ on $e^{\eta u}<p\le e^u$ is
$$
             O_k(u^{2k}(e^{-k\eta u}+e^{2ku}/T)).
$$
In an independent expansion every prime occurs at least twice in any surviving term. CRT rounding for a tuple costs at most its product modulus divided by $T$. Fixed $k>4/\eta$ suffices by Markov and Cauchy to make the weighted total variations $o(u)$. For a sum residue the probability is at least $(1-\mathrm{TV}_1-\mathrm{TV}_2)/p$ by capping both input vectors at $1/p$. The mixed wrap case is handled by quantile pieces of the row law of mass at most $2/J$, with $O(J)$ pieces for fixed $J$. At each shift only one piece can be mixed. Drop it and the pure subrectangles of product mass below $1/J^2$ at total mass cost $O(1/J)$. On the remainder the norm bounds change only by fixed factors in the squared norms before taking logs. Send $\eta$ down and $J$ up after taking the limit. This gives (11). Retaining the stated cutoff matters to the tail saving in (1).

We also use $R=o(L)$, $\sum_i e^{-U_i}\le2f$ and
$$
      T^{-1}\#\{i:U_i\le (1+\tau)R\}\ll\tau+1/R
                         \quad(0<\tau<1/2).                        \tag{12}
$$
XXII §7 obtains the first using the two falling factorial moments of fixed orders $k,k+1$ in a band $(T^a,T^b]$ with $ka>1-\eta$, $(k+1)b<1$, then sends $\eta$ to zero. Spacing by multiples of $s$ gives the second. For (12), when $s\le T$ a one-dimensional upper sieve on the rough cofactor interval gives $m_s\ll(T/s)/(1+\log(T/s))$. Thus the at most $f$ names of size at least $f$ cover $O(T/R)$ rows, including singleton names above $T$. Sum the sieve bound on $f e^{-\tau R}\le s<f$ for the rest. This also proves the same bound for $(\log(T/s_i))_+$ in place of $U_i$.

**Audit of the handoff.** Its cap lemma (5) is valid with the stated tolerance loss. For a uniform $m$-set the uncapped upper deviation of $U-S$ on any row set of mass at least $\exp(-a-\epsilon v/2)$ has mean at most $(t+a)/2+\epsilon v/4+o(v)$ there by (11) with a small extra slack in $u$, dropping the remaining nonnegative top primes. Here $t=\log(T/m)$, $a,t=O(v)$ and $v\to\infty$, $v=o(L)$. One saturated term of the cap $mA$ in the surplus already pays the entire average of $\min(U,A)$. Otherwise clipping can only decrease the deviation. Consequently the positive part above the handoff's intermediate threshold has mean at most $A\exp(-a-\epsilon v/2)$. Convexity transfers this **mean** to any mixture of uniform $m$-sets, including the uniform law on a larger set. Markov absorbs the constant in $A=O(v)$ using the extra tolerance. Passing directly to a union of exceptional sets would not be valid. The entropy-of-sum argument of the handoff at the balanced boundary is used below. Its independent-row proviso for the genuine gap law is necessary. Its Wyner-information step is compatible with these bounds because the normalized law avoiding $E$ has very small ordinary mutual information without supplying independent factors.

### 7. Deletions and the rectangle proof

Use
$$
                      S_i(u)\ge U_i+X_i(u)-L                      \tag{13}
$$
because $X_i(u)\le X_i(0)$. This avoids all loss from large positive spikes at the removed top primes, and the deficit still uses the actual original radical.

For the asymmetric case, take first any $C'\subseteq C$ with $|C'|\ge\beta |C|$ for arbitrary fixed $\beta>0$, and use the uniform laws on $C',H$. The convolution has maximum atom $\le1/|C'|$, so Jensen gives
$$
          \mathbb E_\pi U\ge R-\log(2T/|C'|)\ge(1-a)R-O_\beta(1).
$$
By $s\le(a+b)R+O_\beta(1)$, (11) applies at $u=dR$. Equations (11) and (13) give mean surplus at least $(1-a-d-o(1))R$.

For the balanced case use $C$ itself. If $D(\pi)\le K$, any event of uniform probability $q<1$ has $\pi$-probability at most $(K+\log 2)/\log(1/q)$ by binary relative entropy, with the natural convention at zero. Fix $\tau$ small enough in (12) that $U>(1+\tau)R$ has $\pi$-probability at least $3/4$. For fixed $\epsilon>0$ the event $U\le (1-\epsilon)R$ has uniform probability at most $2e^{-\epsilon R}$. Letting $\epsilon$ decrease gives $\mathbb E_\pi(R-U)_+=o(R)$. In particular $\mathbb E_\pi U\ge (1+\tau/2)R$. Choose $0<c_K<\tau/10$ and $u=(1+2c_K)R$. Then (11) applies and (13) gives mean surplus at least $(\tau/2-2c_K-o(1))R$.

We now remove the largest terms in a way common to the entire rectangle. In both cases let $a_0=a$ or $1+c_K$ respectively, so $\|\pi\|_\infty\ll_\beta e^{a_0R}/T$. We have $u=dR$ with $d>a_0$. Fix $0<\theta<1$ with $(1-\theta)d>a_0$ and take $\delta_0$ from (1). Put $\gamma=1/2+\delta_0$. The set of the largest $\lfloor T^\gamma\rfloor$ values of $S(u)$ has $\pi$-weighted contribution
$$
          \ll_{\beta,\theta}
          e^{(a_0-(1-\theta)d)R}+e^{a_0R}T^{-\delta_0}=o(1).
$$
All remaining values are at most $O_\theta(T^{1-\gamma})$ by (1). If an additional set of at most $T^{1/2+\delta}$ sum values is discarded, its cost is $O_\theta(T^{1-\gamma}T^{1/2+\delta}\|\pi\|_\infty)=o(1)$ for $0<\delta<\delta_0/3$. Deleting at most $T^{1/2+\delta}$ shifts separately on each row costs at most $O_\theta(T^{1-\gamma}T^{1/2+\delta}/|H|)=o(1)$. All these losses are measured on the original denominator. The positive mean left therefore forces at least
$$
                 \gg R |C'||H| T^{\gamma-1}
$$
ordered pairs in the asymmetric case and the same with $C$ in the balanced case. This is at least $T^{3/2+\delta}$ eventually.

In the asymmetric case the proof used arbitrary $C'$ with any fixed positive relative size, and the leading positive lower bound did not depend on $\beta$. Use the same trimming set of the largest values for every $C'$. Thus except on $o(|C|)$ rows the mean on $H$ of that trimmed surplus exceeds $(1-a-d)R/2$. At each such row removal of the allowed additional sum values or shifts costs $O_\theta(T^{1-\gamma}T^{1/2+\delta}/|H|)=o(1)$ since there is at most one shift to any fixed sum. Dividing the remaining total by the cap proves the individual count in Theorem 2. The entropy bound in its second part follows under bounded normalized additive energy since
$$
 D(\pi)\le\log(T\sum_j\pi(j)^2)
       =\log\frac{T\sum_j r(j)^2}{(|C||H|)^2},
 \qquad r(j)=\#\{(i,h)\in C\times H:i+h=j\}.
$$
This completes the rectangle proof.


### 8. Actual positive distances

Here are details for Theorem 3, including the order of quantifiers. Assume $0<\beta<1$, fix $0<\eta<\beta/100$ and let $Q$ be the lower $\eta$-quantile of $(\log(T/s_I))_+$ for a uniform original row $I$. Put $v=\min(Q,\sqrt{RL})$. Then $v\to\infty$, $v\ge R$ eventually by (12), $v=o(L)$, and the fraction with $U_i<v$ is $\le\eta$. The quantile can be an atom.

Keep $\eta$ of the original row mass at or below $Q$ with fractional selection at equality, using the same selection fraction throughout each label. Labels with multiplicity at most two have total mass at most $2f/T$. At a retained label of multiplicity at least three, at least one third of its unordered pairs have both endpoints in the same half, by minimizing the sum of the two binomial counts at a balanced split. Retaining gaps $\le T/2$ therefore leaves a sublaw $\rho$ of mass at least $\eta/4$ eventually. At a distance $h$ a label of multiplicity $m_s$ has at most $m_s-1$ unordered edges at that gap, as they are disjoint unions of paths. Each edge has unconditional probability $2/(T(m_s-1))$. Also $h=sd$ with $d\le e^Q$. Thus
$$
       \rho(h)\le (2/T)\#\{d\mid h:d\le e^Q\},\qquad
                  T\sum_h\rho(h)^2\ll(1+Q)^3 .
$$
The last inequality follows by summing $1/\operatorname{lcm}(d,d')$ and writing out the gcd and the two residual factors. Discarding atoms above $(1+Q)^5/T$ loses $O((1+Q)^{-2})$ by the last bound. Normalize what remains to a probability $\lambda$. Then $\nu 1_{(0,T/2]}\ge (\eta/5)\lambda$ and $\log(T\|\lambda\|_\infty)=o(v)$, since $Q\le L$ and either $v=Q$ or $v=\sqrt{RL}$. This checks the quantile extraction in the handoff.

For either sign use the indicated shifted law. On all but $4\eta T$ query rows the $\lambda$-average of $U$ is at least $3v/4$, by Markov on the fraction landing at $U<v$. At $u=v/4$ the $\lambda$-average of $X(u)$ is at least $L-v/3$ outside $o(T)$ query rows. Otherwise use the uniform law on a positive proportion of violating rows in (11). Hence the corresponding surplus average is at least $v/3$ off these exceptions by (13), even dropping all primes above $Te^{-u}$.

By (2), removing the largest $\lfloor T^{6/11-\xi/2}\rfloor$ values of $S(0)$ costs $O_\xi(1)$ in average over the cyclic query rows since the shift law is a probability. It costs at most $v/12$ except on $o(T)$ query rows. All remaining $S(0)$, and therefore all remaining $S(u)$, are at most $O_\xi(T^{5/11+\xi/2})$. Removing another $T^{6/11-\xi}$ distances at any single row costs at most
$$
     O_\xi(T^{6/11-\xi} T^{5/11+\xi/2} \|\lambda\|_\infty)=o(1).
$$
Thus the surviving $\lambda$-average is $\gg v$. Divide by the cap for the probability of hitting $E(u)$, and return to the original law by domination. Combining the exceptions for both signs proves (3). The proof actually allows $S(u),E(u)$ there. It preserves the genuine positive distance weights throughout the comparison.

### 9. Small leakage and the information cost of avoiding surplus

There is a further consequence of (1) for the handoff's conditional independence test. A finite latent variable $Z$ selects a product of two probability laws $\alpha_z,\lambda_z$ on the cyclic rows. Let $Y$ be the sum and $\pi$ its unconditional law. Put
$$
       J=\mathbb E_z[D(\alpha_z)+D(\lambda_z)].
$$
The two observations may be dependent after $Z$ is forgotten. The information cost here uses an actual representation by conditional independence.

**Theorem 4.** For every $v\to\infty$, $v=o(L)$, and any such sequence of laws,
$$
     \Pr(Y\in E(0))\le T^{-1/2+o(1)}
       \quad\Longrightarrow\quad J\ge 2\mathbb E\min(U_Y,v)-o(v).   \tag{14}
$$
No collapse is needed for (14). More precisely for each fixed $\epsilon>0$ there is $\delta_\epsilon>0$ such that leakage at most $T^{-1/2+\delta_\epsilon}$ permits the lower bound with error $2\epsilon v+o_\epsilon(v)$. In particular if $D(\pi)\le K$ on a collapse there exist $c_K,\delta_K>0$ for which leakage at most $T^{-1/2+\delta_K}$ requires $J\ge(2+c_K)R$. This last assertion follows from the shell argument in §7 with $v=(1+\tau)R$ and $\epsilon$ sufficiently small relative to $\tau$.

**Proof.** Assume $J\le 3v$, since larger cost suffices trivially. Within each component, split each input $q$ separately into bins of equal $j=\lfloor\log^+(Tq(i))\rfloor$, omitting zero masses. For the conditional law of a bin of mass $w_j$, its log cap $\log(T\|q_{\mathrm{bin}}\|_\infty)$ is at most $j+1+\log(1/w_j)$. The mean of $j$ is at most $D(q)+1/e$ by $x\log(1/x)\le1/e$ for $0<x\le1$. The entropy of the bin is $O(1+\log(2+D(q)))$ by comparing with a geometric law of equal mean. Thus after the refinement the sum $s$ of the two component log caps has mean at most $J+O(1+\log(2+J))$ by concavity.

On a refined component with $s>2v$ we have $2\min(U,v)\le s$ everywhere. On each remaining component put $u=s/2+\epsilon v$ and take $0<\epsilon<1$. Its sum law has maximum atom at most $e^{s/2}/T$, and (11) gives component mean $X(u)\ge L-u-o_\epsilon(v)$ uniformly. Fix $\theta<\epsilon/4$ and take $\delta=\delta(\theta)$ in (1), reducing $\delta$ to less than $1/4$ if needed. Remove the largest $\lfloor T^{1/2+\delta}\rfloor$ values of $S(u)$. They cost at most
$$
      O_\epsilon\big(e^{s/2-(1-\theta)u}+e^{s/2}T^{-\delta}\big)=o(1)
$$
in mean on this component. All remaining $S(u)$ are $O_\epsilon(T^{1/2-\delta})$ and vanish outside $E(0)$. Consequently their mean averaged over these components is $o(1)$ whenever the total leakage is at most $T^{-1/2+\delta/2}$. This uses only the unconditional leakage and allows different discarded sets in different components.

By (13) the component mean of $\min(U,v)$ is at most $s/2+\epsilon v+o_\epsilon(v)$ plus its component mean of $S(u)$. Averaging proves the quantitative statement with $\delta_\epsilon=\delta/2$. Now let $\epsilon$ decrease to zero to obtain (14).

For instance the exact uniform avoidance law on pairs $(i,h)$ with $i+h\notin E(0)$ has uniform marginals. If a generated law approximates this pair law within total variation $T^{-1/2+o(1)}$, it satisfies the leakage hypothesis and its sum law has $D(\pi)=o(1)$ on a collapse. Indeed conditioning the uniform reference sum to avoid $E(0)$ has entropy deficit $\log(T/(T-|E(0)|))=o(1)$, and a coupling with disagreement probability $p$ changes entropy by at most the binary entropy of $p$ plus $p\log T$. The joint entropy of the pair is also $2L-o(1)$ by the same argument on $T^2$ points. Conditional independence then yields $I((i,h);Z)=J-o(1)$. Thus the information obstruction survives this specified approximation rate. It does not rule out cheaper approximations at a slower rate.

### 10. Limits of the argument

The concentration lemmas use a single progression at each prime. Tables realized one fibre at a time need not have that property. They also show why a sparse set supporting the original surplus cannot put nearly all of it on a square-root number of very large singletons. On a collapsing sequence one can remove the largest $T^{6/11-\xi}$ radical values and still pay the diverging average deficit up to $O_\xi(1)$.

A contradiction at the proposed equal sizes would now follow from an arithmetic extraction of sets $|C|=|H|=f$ with bounded entropy deficit of the sum and at most $T^{3/2+o(1)}$ ordered hits of $E(0)$. Proving that independent extraction is still open in this argument. For example, the actual endpoint paired with its gap always avoids the surplus, but its gap law conditional on that endpoint can be supported on very few values. Equation (3) controls a different experiment. None of the concentration or projection estimates provides the missing conversion.

The finite checker tests the projection certificates, cancellation and clipping comparisons, and the passage from large deleted values to many incidences. It cannot verify the asymptotic exponents. No priority claim is made.

---

## Part III. Reading a shared divisor directly from the distance

### 1. A result without the speed condition

Here we force genuine excess, even for arbitrarily slow collapse, by disclosing less of the common label than in Part I. The pair generating the distance must still agree on **every prime power**. We use a third query row sharing the part of the label above a cutoff. We keep a lower bound on each relevant distance mass because the desired events can be very rare.

Fix $0<\rho<1$ and any $d\to\infty$ with $d\le L$. Write
$$
       A_d(v)=\prod_{p>e^d}p^{v_p(v)} \quad(v\ge1).
$$
For the query row $x$ take $a=A_d(s_x)$ and set
$$
 G_a=\{i:A_d(s_i)=a\},\quad M_a=|G_a|,\quad
 H_a=T/a,\quad N_a=\lfloor(n+T)/a\rfloor-\lfloor n/a\rfloor .
$$
Call the query eligible if $a$ is squarefree and
$$
                 1\le H_a\le e^{(1-\rho)d}.                         \tag{III.1}
$$
All quantities in this part use the original common start.

Draw a uniform row and then a uniform different partner of the **same full label**, assigning a flag at singletons. Let $\nu$ be the resulting subprobability of positive absolute distances. Consider two ways to supply a distance at the query.

* **Source group.** Restrict the first draw to $G_a$, and otherwise follow the original rule, retaining the flag. Call its positive sublaw $\nu_a$.
* **Observed group.** Use $\nu$ conditioned only on $A_d(h)=a$, for a positive distance $h$. Call this law $\widehat\nu_a$. This filter on the pool of distances needs no knowledge of which pair generated a distance. It still uses the query's value of $a$.

Choose the sign $\sigma_x$ leading into the longer half of the grid of multiples of $a$ in the interval, breaking ties arbitrarily. Thus $x+\sigma_x h$ is in the physical interval whenever $a\mid h$ and $1\le h/a\le N_a/2$. All tests below discard other distances.

**Theorem C.** On any collapse, fix $0<\xi<6/11$ and $\beta>0$. For all sufficiently large $T$, except at most $\beta T$ rows, every eligible query satisfies the following simultaneously for both laws. Write $N=N_a$ and
$$
 b_a=\tfrac15\min(R,\sqrt{\log N}).
$$
After deleting any set $\mathcal D_x$ of at most $N^{6/11-\xi}$ distances separately at this row, there is probability at least
$$
                       N^{-5/11-\xi}                              \tag{III.2}
$$
of a surviving tested distance with $X_{x+\sigma_x h}> L+b_a$. The mean of $(X_{x+\sigma_x h}-L)$ restricted to these successful outputs, **without renormalizing**, is $\gg_{\beta,\rho,\xi}\min(R,\sqrt{\log N})$. The observed law is defined on the rows in this conclusion. In particular the count of distinct genuine successful gaps before deletion exceeds $\lfloor N^{6/11-\xi}\rfloor$. The exceptional rows are chosen before the deletions. The probability and count conclusion alone has $o(T)$ exceptions since $\beta$ is arbitrary.

A cutoff may be chosen after seeing the whole table. The conclusion is for each choice, with its own exceptional set. Section 5 below gives a simultaneous version for several scales. This differs from Part II, Theorem 3, where all labels supply a single unconditional gap law. For instance $a$ here may be $T^{1-o(1)}$ in the sense $\log a/\log T\to1$, while the relevant physical shifts are restricted to multiples of $a$. Part I uses the finer condition $s_y=s_z=s_x$, and its possible near-threshold branch must still be retained there.

### 2. Quantiles and the source of the gap

We need no independence of different grids. The total number of grid slots, including all overlaps, is $O(T)$ over the eligible $a$. Indeed
$$
 \sum_{T e^{-d}\le a\le T,\ A_d(a)=a}\frac1a
     \sum_{1\le k\le e^d}\frac1k
             \le \sum_{T e^{-d}\le l\le T e^d}\frac1l\le 2d+O(1).
$$
The products $l=ak$ are all distinct by unique factorization. Also $N_a\le H_a+1\le2H_a$ on eligible grids. Hence dropping $M_a<\alpha N_a$ costs $O(\alpha T)$ queries, for any fixed small $\alpha>0$.

Crucially, at every true pair in $G_a$ we have $h=s k$ for its exact name $s$, with $a\mid s$, and $h/a<H_a< e^d$. Thus
$$
                         A_d(h)=a                                  \tag{III.3}
$$
exactly. Write $p_a=\nu\{h:A_d(h)=a\}$. Dropping groups with $p_a>M_a/(\alpha T)$ costs at most $\alpha T$ queries since $\sum p_a\le1$. In the other groups with $p_a>0$ there is pointwise domination
$$
                     \widehat\nu_a(h)\ \ge\ \alpha\,\nu_a(h).
$$
This step includes distances from other labels which happen to pass the same filter.

Choose $\alpha$ so these discards cost at most $\beta T/3$. Fix a small $\eta>0$ in terms of $\alpha,\beta$. For each retained group let $Q$ be the lower $\eta$-quantile in that group of $D_i^+=(\log(T/s_i))_+$. The total number of rows with $D_i^+\le R/2$ is at most $(1+e^{R/2})f$ by spacing. Thus $Q>R/2$ outside groups of total size $o(T)$, by Markov. In particular $\log H_a\ge Q$, $N\to\infty$ there. Discard also groups where labels of multiplicity 1 or 2 carry more than $\eta/10$ of their rows, costing at most $20f/\eta=o(T)$.

Use the quantile extraction of Part II §8 within $G_a$, keeping mass exactly $\eta$ including fractions at atoms. With the two halves of the $N$-grid we obtain a sublaw of $\nu_a$ of mass $\ge\eta/4$ on $h=a l$, $1\le l\le N/2$. In particular $p_a>0$. For each label $s$ contributing to this law write $l=(s/a)k$. Then $k\le e^Q$, and for fixed $l,k$ the label is fixed. The edges at that distance contribute at most $2/M_a$ for that label, by the path bound. The sublaw on $l$ has squared counting norm $\ll (1+Q)^3/(\alpha^2 N)$ by the same divisor sum as in Part II. Discarding atoms above $(1+Q)^5/N$ costs $o(1)$ uniformly. After normalization we obtain a probability $\lambda$ on the small positive grid shifts satisfying
$$
 \nu_a(a l)\ge(\eta/5)\lambda(l),\qquad
 \log(N\|\lambda\|_\infty)=o(v),\qquad
 v=\min(Q/2,\sqrt{\log N}).                                        \tag{III.4}
$$
Here $Q\le\log H_a=\log N+o(1)$, and $v\ge b_a$.

### 3. Excess on and off the source group

Write the grid as $i=a(b+r)-n$, $b=\lfloor n/a\rfloor$, $1\le r\le N$. At a physical output $i$ put
$$
  W_i=\log a+\sum_{\substack{p<N\\p\mid b+r}}\log p\le X_i .
$$
There is no prime overlap since $N\le H_a+1<e^d$ eventually and $a$ is squarefree. On any output outside $G_a$, a new prime $e^d<p<T$ dividing $s_i$ but absent from $a$ is present or the valuation of a prime already in $a$ has increased. The latter case requires care because it need not increase the radical.

In fact a fixed prime above $e^d$ divides $b+r$ at most once in this grid. Over **all retained groups**, the number of slots with an increased valuation at a prime already in $a$ **and no new prime** is $o(T)$ as follows. A slot of this type belongs to a physical row divisible by $p^2$ for some $p>e^d$. For its multiplicity over groups one cannot simply count physical rows. Instead, if there is **no new prime** above $e^d$ at the output, then $a$ is necessarily the radical of $A_d(s_i)$, so at most one such group can claim that row. The number of these rows is at most $\sum_{e^d<p<T}(T/p^2+1)=o(T)$. Slots also having a new prime are treated as successes regardless of their multiplicities.

Accordingly classify as bad the canonical slots $i\in G_a$ with $D_i^+<Q$ and the slots with a higher valuation but no new prime as just described. There are at most $\eta M_a$ of the first kind per group, and the second kind number at most $\eta M_a$ after dropping groups of total size $o(T)$. At every other slot either $X_i>L+v$ or $W_i-L\le-v$. Indeed a new prime gives $X_i\ge\log a+d\ge L+\rho d>L+v$ eventually. A canonical slot outside the bad set has $X_i\le\log s_i\le L-Q$.

This gives a useful clipped payment
$$
   B_i=(W_i-L)_+ +v\,1_{\{X_i>L+v\}},\qquad
   B_i\ge W_i-L+v\,1_{\{i\ \mathrm{not\ bad}\}} .
$$
The positive part of $W_i-L$ on a bad canonical slot could be positive even if $X_i\le L+v$. For the success test use instead
$$
   B_i'=1_{\{X_i>L+v\}}\big((W_i-L)_+ +v\big)
          \ \ge\ W_i-L+v-2v\,1_{\{i\ \mathrm{bad}\}}.              \tag{III.5}
$$
This follows by considering success, nonbad failure, and bad failure, in the last case using $W_i-L\le v$. On success $B_i'\le2(X_i-L)$.

Use (III.4) on the cyclic grid with each sign. Part II (11), applied to any positive fraction of putative exceptional query indices with $u=v/8$, shows that the $\lambda$-average of $W$ is at least $L-v/4$ except on $o(N)$ grid indices, since $\log a+\log N=L+o(1)$. The $\lambda$-average of the bad indicator is at most $1/8$ outside $16\eta N$ indices by the grid count and Markov. Thus (III.5) has average at least $v/2$ there. Take both signs and use the physical sign for each query so no retained output wraps.

Remove the $\lfloor N^{6/11-\xi/2}\rfloor$ largest local log radicals in this grid. By Part II (2) their total is $O_\xi(N)$, and their contribution to $B'$ costs $O_\xi(1)$ in average over query rows, since $B'\le v+\sum_{p<N,\ p\mid b+r}\log p$ and $v N^{6/11-\xi/2}=o(N)$. Off $o(N)$ indices their cost is at most $v/8$. All remaining payments are $\ll_\xi N^{5/11+\xi/2}$. Deleting $N^{6/11-\xi}$ additional distances at each query costs $o(1)$ by (III.4). Divide the remaining mean by this cap for the probability bound and return to both original laws by domination. Fixed factors are absorbed into the exponent slack of (III.2). Summing the exceptional row counts is legitimate by $\sum N_a=O(T)$ and uniformity as the minimum retained $N_a$ tends to infinity. Taking $\eta$ sufficiently small completes the proof.


### 4. Additional erasures by congruences

Theorem C also permits deleting **a total** of $\lfloor e^{b_a/32}\rfloor$ residue classes of the grid shift $l=h/a$, with arbitrary, possibly different integer moduli $(\log N)^8 e^{b_a/8}\le q\le N$. The classes can depend on the table and the query row. These erasures come in addition to the individual distances. The modulus bound and the budget use $b_a$ defined before (III.2).

Indeed truncate $W_i$ in §3 to local primes through $Ne^{-v/8}$. The mean estimate from Part II (11) holds at precisely this cutoff and (III.5) remains valid. On one deleted class at a fixed query, sum the resulting $B'$ over admissible $l$, always with the physical sign. For a prime $p\nmid q$ there are at most $N/(qp)+1$ simultaneous hits. The primes dividing $q$ together contribute at most $(N/q+1)\log q$. Thus the cost before applying the probability weights is
$$
                 O(N\log N/q + N e^{-v/8} +\log N).
$$
Multiplying by $\|\lambda\|_\infty\ll_{\eta}(1+Q)^5/N$ from (III.4) and by the class budget gives $o(1)$. Here $Q\le 2v+v^2+1$ and $v\ge b_a$. The modulus floor absorbs $(1+Q)^5\log N$ since $Q\le \log N+o(1)$.

### 5. Disjoint scales at the same query

**Theorem D.** Suppose in addition that the collapse is normalized, meaning $\log s_x/L\to1$ in probability. There exist a deterministic list of cutoffs for each table and integers $k(T)\to\infty$ sufficiently slowly along the sequence with the following property. At $1-o(1)$ of the original query rows there are at least $k(T)$ cutoffs in the list with
$$
             \tfrac14d\le\log H_a\le\tfrac34d,\qquad d=o(L).
$$
At all those cutoffs the count and probability conclusions of Theorem C hold for fixed $\xi$, with the following additional restrictions.

* For that query the successful distance sets can be taken disjoint and the corresponding successful outputs can be taken disjoint, even after excluding **the entire earlier grids** at each successive chosen scale. One may still delete up to $N^{6/11-\xi}$ additional distances per query and scale.
* The keys are nested by divisibility with strictly decreasing $a=T^{1-o(1)}$. At each retained success $j=x+\sigma_x h$ one can demand
$$
                      a\mid\gcd(s_x,s_j),\qquad
                      \gcd(s_x,s_j)\le a N^{o(1)}.                 \tag{III.6}
$$
* All contributing source pairs can be required to have the matching key. For $\widehat\nu_a$ the latter is a lower bound on the part contributed by genuine matching pairs in the mixture, without revealing their identities.

We give the details of scale selection so no unproved rate of normalization is implicit. For any fixed integer $k$ take $k$ scales
$$
             1\ll d_1\ll d_2\ll\cdots\ll d_k\ll L
$$
where each preceding term is little-oh of the next and $|\log(T/s_x)|=o_{\Pr}(d_1)$. This is possible by normalization, choosing $d_1$ slowly enough below $L$ and interpolating the remaining scales geometrically up to $L$. The variables
$$
        \frac1{d_j}\sum_{p\le e^{d_j},\ p\mid n+x}\log p
$$
converge jointly to independent copies of the sum of points of a Poisson process with intensity $dt/t$ on $(0,1]$. Here is an elementary verification. Omit $p\le e^{\epsilon d_j}$ at mean cost at most $\epsilon+O(1/d_j)$ by prime progression counts. On each of the remaining, eventually disjoint bands split $[\epsilon,1]$ into fixed intervals for $(\log p)/d_j$. Mixed falling factorial moments of fixed total order $l$ of the interval counts converge to products of powers of their respective log-ratio means. Distinct primes use CRT with total rounding at most $e^{l d_k}/T$, repetitions in products of reciprocal sums cost $o(1)$, and the means follow from Mertens. These moments determine independent Poisson counts by their exponential moments. Approximate the sums by refining the mesh and send $\epsilon$ down to zero. The repeated-power correction for the original names divided by $d_j$ tends to zero in probability by the tightness argument for (I.7).

Thus $\log H_{A_{d_j}(s_x)}/d_j$ have the same joint limit. The limiting probability of the open interval $(1/4,3/4)$ is positive. For example request one point between $1/3$ and $1/2$, no other points above a small fixed $\epsilon$, and sum of the points below $\epsilon$ less than $1/8$, the last by Markov and independence. Also, for each scale at the original pair, $h=s_x k$ with $k\le T/s_x$, so outside probability $o(1)$ we have $k<e^{d_1}$ and the observed key agrees with the source simultaneously at the fixed scales. The domination in §2 is still necessary for small probabilities. The chance of a repeated prime above $e^{d_1}$ is $o(1)$ by the square count. Hence for every fixed requested number of favorable scales and every fixed allowed failure probability, sufficiently large fixed $k$ suffices, by independence and weak convergence on open sets. Apply Theorem C at all $k$ scales with $\rho=1/4$ and $\xi/2$ in place of $\xi$. For any two favorable scales $i<j$ one has $N_i=N_j^{o(1)}$ (writing $N_i$ for the corresponding $N_a$). Excluding all earlier favorable output grids and all their possible distances costs $O(\sum_{i<j} N_i)$ deletions since each tested distance has only one output at the chosen sign. This and the further allowance fit within $N_j^{6/11-\xi/2}$. The matching-component bound follows directly from (III.4) and the pointwise domination before it.

To arrange (III.6), discard singleton queries at cost $o(T)$. For fixed small $\tau>0$, each $s_x/a\le H_a$ has $O(1/\tau)$ prime divisors above $N^\tau$. If one exceeds $N$, it cannot divide any tested $l$. For the others erase $l\equiv0$ at those primes by §4. This is allowed eventually, since $b_a\to\infty$ and $b_a\le\sqrt{\log N}/5$ on all favorable scales. Any common prime in the remaining cofactor divides $l$ since $j-x=\pm a l$ and $\gcd(a,s_x/a)=1$. Thus all remaining common factors beyond $a$ are supported through $N^\tau\le e^{\tau d}$ eventually. The average distinct-prime log through $e^{\tau d}$ is at most $\tau d+O(1)$ over all original rows, and repeated powers are tight. As $\log N\ge d/4+o(1)$, given any $\epsilon>0$ this bounds the probability of a violation of $\gcd(s_x,s_j)\le a N^\epsilon$ at some favorable scale by $O(k\tau/\epsilon)+o(1)$. Choose $\tau$ small after $k,\epsilon$ are fixed. Finally diagonalize by requesting $r$ successes with failure probability below $1/r$ and $\epsilon=1/r$ for successive fixed $r$. Impose $d_k/L<1/r$ and lower thresholds on the scales at the same stages.

Normalization is used only in this section of Part III. There is no fixed speed guaranteed for the number of successful scales. Disjointness concerns a **single** query. The same sparse collection of full-label singletons might still serve many different queries. The source pair agrees on the entire name, but the query may disagree with that name below the cutoff. Nor can one move the sampled gap back to its own first endpoint and retain a surplus. That operation always returns another copy of its original label. A lower bound for the unlocated $P_1$ still requires a new argument.
