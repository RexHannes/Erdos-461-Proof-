# Erdős #461 · Rising Sea XXXVI
## Phase mixtures, terminal compression and the cost of keeping real repeats

Research proofs for review · 1 January 2027 · PR_Huang research series

**Status.** The main inverse theorem is in §§13–15. Positive-probability collapse under independent phase laws forces simultaneous collapse of all mixtures of any fixed number of samples, and vanishing uncertainty on specified bands. Sections 2, 5 and 11 concern deterministic starts. Section 12 gives a sharp density-retention law. The uniform linear lower bound remains unresolved. There is no claim of historical priority, independent refereeing or formal certification.

### What a complete proof of each intermediate target would buy

Let $s_i=[n+i]_{<T}$ be the product with multiplicities over prime bases strictly below $T$, $1\le i\le T$, $n\ge0$. Let $f$ count the different labels, $m(T)=\min_n f(n,T)$, and $b=f-m(T)$. Write
$$
 L=\log T,\quad \ell=\log L,\quad V=L/\ell,\quad
 \lambda=\log 2,\quad D_i=\log(T/s_i).
$$
All limiting assertions use integers $T\to\infty$. Congruence prescriptions through the first prime power exceeding $T$ retain the equality partition and can all be realized by a single nonnegative start. A collapse means $f/T\to0$.

1. A positive probability result for a family of independent draws forces an entire product of alternatives to be cheap, including adverse mixtures that might have tiny individual probability. Purely deterministic assignments have no uncertainty, so the inverse theorem cannot rule them out.
2. If collapse exists, one can take **exact minimizers** on the same lengths. One may separately obtain normalized intervals, potentially at other lengths. One cannot simply require both at once. Our extremal theorem needs no normalization. Its strongest version excludes a whole class of proposed minima, including a specified moving-scale extension of near-perfect coverage. Minima with a deeper deficit and with the terminal incidences on existing singleton classes remain possible.
3. Making the last primes free for every possible lower table reduces the minimization problem to a shorter prime range with controlled error. Even exact zero cost leaves the lower table. Section 4 quantifies this reduction on random middle data. The explicit limit is worse than the existing Pr_Huang and McKenna constructions for the global minimum.
4. The moving inverse estimate excludes simultaneous inexpensive completions with specified disagreements, even if all giant phases are reoptimized. An isolated aligned word could pass it. Additional results below retain the original label multiplicities and require actual positive surplus on the original table.
5. In the notation of [XXXV, §9](https://github.com/RexHannes/Erdos-461-Proof-/blob/eefcabf4afc1c660a7a135fd542f43e97f2ccf6c/docs/SIGNED_ROW_CORRECTION_RS_XXXV.md), cancellation on all normalized collapses, or a fixed coverage deficit against (16) on those same tables, would suffice via the quotient normalization reduction. Our moving band has reciprocal weight tending to zero. A deficit here cannot be substituted into that fixed-band argument.

## 1. Cutting the last primes on every fibre

Fix $0<c<\lambda$, put $H=\exp(cV)$, $y=T/H$, and let $b_i=[n+i]_{\le y}$, with $f_y$ the number of these projected labels. The scalar $b$ above denotes slack, never a row label.

**Theorem 1.** There is one choice of phases for all $y<p<T$, independent of all lower data, for which
$$
 0\le f-f_y\le B_T,\qquad B_T\le T\exp[-(\lambda-c-o(1))V]. \tag{1}
$$
It works also for inserting any subset of those primes. Consequently
$$
 0\le m(T)-\min_n f_y(n,T)\le B_T.
$$

This upper assignment is prior machinery. See [Adam McKenna, upper-bound note, Lemma 4](https://github.com/mysticflounder/erdos-461-gap/blob/main/notes/upper-bound.md), which even permits both signs of the progression index. We give the variant used here to extract restrictions on the **original** optimal table. Use the quadratic progression construction of [Green and Ruzsa, §5](https://arxiv.org/pdf/1712.02108#page=16). Take the largest initial odd primorial $Q\le y/2$. By the prime number theorem the last prime is asymptotic to $L$, and $\omega(Q)=(1+o(1))V$. For $0\le b_0<Q$ prescribe the least representative
$$
 a_p=(p^2+b_0)\bmod Q,\qquad -n\equiv a_p\pmod p.
$$
Since $0\le a_p<Q<p$, every hit has $i=a_p+jp$, $0\le j\le H$. Hence
$$
 4(i-b_0)+j^2\equiv(2p+j)^2\pmod Q.
$$
For fixed $j$ this admits $(q+1)/2$ residue classes modulo every $q\mid Q$. The union $W_{b_0}$ given by these tests over all $j$ has size at most
$$
 B_T=(1+\lfloor H\rfloor)(T+Q)\prod_{q\mid Q}(1+1/q)/2^{\omega(Q)}.
$$
Here the product is over the numerator factors only, followed by one division by $2^{\omega(Q)}$. This proves (1) because no other row changes and the projection is a function of the full label. For arbitrary nonnegative weights fixed before choosing $b_0$, averaging the translate gives a choice covering at most $(1+\lfloor H\rfloor)2^{-\omega(Q)}\prod_{q\mid Q}(1+1/q)$ of their total weight. This part uses no equidistribution of the upper primes.

The total number of upper hits, counted with repetitions, on **any** table is
$$
 J=\sum_{y<p<T}(T/p+O(1))=(c+o(1))T/\ell. \tag{2}
$$
In the construction, for any fixed $\alpha<\lambda-c$, all but $o(J)$ hits occur on rows carrying at least $\exp(\alpha V)$ of these primes, directly by (1). Thus the reciprocal mass of the edited band alone greatly overestimates its possible cost.

## 2. An incompatibility on the original table

Take *any* start, with no changes to its residues. Write $K=f-f_y$. Comparing with the allowed completion of its own lower phases gives
$$
                     K\le B_T+b.                                  \tag{3}
$$
For an arithmetic progression $I\subset[1,T]$ of $N$ terms and step $d<y$, let $Z_I$ count positions in $I$ carrying an upper prime and lying in a **globally repeated projected class**. Then
$$
 Z_I\le (1+N/y)(2K+H).                                             \tag{4}
$$
Indeed, a projected class split into $j\ge2$ full classes contributes $j-1$ to $K$ and $j\le2(j-1)$. A full class with an upper prime $p$ lies on just one residue modulo $p$, so has at most $1+N/y$ positions on $I$. For an unsplit repeated projected class with such a prime, two positions differ by a nonzero multiple of $p b_i$, hence $b_i<H$. There are at most $H$ possible names. This proves (4) including the unsplit case. In the estimate on a progression it matters that the bound is $1+N/y$, rather than the global $1+T/y$.

### A moving coverage and cost gap

Let $N_i$ count upper hits at $i$. On a set of rows with $b_i\le H$ a projected singleton can contribute at most one **position per integer value**. Therefore
$$
 \#\{i:N_i>0,\ b_i\le H\}\le H+(1+H)(2K+H).                      \tag{5}
$$
In particular, if $0<c<\lambda/2$ and $b\le T\exp[-(c+\epsilon)V]$ for fixed $\epsilon>0$, the right side is $T\exp(-\Omega(V))$. This holds for every exact minimizer and every such near-minimizer. All upper hits on globally repeated **full** labels have total incidence bounded by this same expression, since a repeat cannot contain two primes above $\sqrt T$ and must have $b_i<T/p$.

Write $l_i=[n+i]_{\le\sqrt T}$. For a claim about the prescribed population at this new endpoint put $A=\{i:l_i\le H\}$. Any hit in $A$ where $b_i>H$ necessarily has an additional prime $>\sqrt T$ in $b_i$. Such a row is a full singleton. We obtain, uniformly for exact minima,
$$
 \sum_i |N_i-1_A(i)|\ \ge\ J+|A|-2\min(|A|,f+T e^{-\Omega(V)}).
                                                                    \tag{6}
$$
In fact the left side equals $J+|A|-2\#\{N_i>0,i\in A\}$. For the more precise prescription $A'=\{i:b_i\le H\}$ the $f$ term can be dropped. The same arguments apply to subsets of the upper primes with the same cutoff in $A,A'$ and with their own total incidence.

Consequently **no exact minimizing sequence with $f=o(T/\ell)$ can have even $o(J)$ error against any Boolean population**. The number of positions hit at all is at most $f+T e^{-\Omega(V)}$, by (4). If one insists on near-disjoint coverage, the minimum would instead have to be at least $(c-o(1))T/\ell$ on those lengths. If the prescribed population is $A'$, near-perfect coverage at relative error $o(J)$ is impossible at exact minima regardless of density. The absolute $o(T)$ coverage conditions from fixed power bands permit an error larger than this entire band. This distinction prevents a false proof of #461.

## 3. Simultaneous local entropy loss

Let $m_I(i)$ count occurrences of the **full original label** of $i$ inside $I$. For any constants $0<a<c<\lambda/2$, all arithmetic progressions $I$ with $N\ge T\exp(-aV)$ obey, on every exact minimizer,
$$
 \boxed{\quad
 \frac1N\sum_{i\in I}\log m_I(i)\ \ge\ \log(N/y)-O(\ell).
 \quad}                                                           \tag{7}
$$
The same assertion holds with the slack in §2. In particular the lower bound is at least $(c-a-o(1))V$ simultaneously. Since $m_I(i)\le1+T/s_i$, the same lower bound with $O(1)$ further loss holds for the average of $(D_i)_+$ even if only labels repeated in $I$ are charged. On the entire interval the coefficient in the limiting lower bound is at least $(\log 2)/2$, by taking fixed $c$ up to this limit.

**Proof.** Sample the position uniformly on $I$, starting at $i_0$. The step $d$ is at most $T/(N-1)<y$. Put $g=(n+i_0,d)$ and write the normalized integers on $I$ as $w+j d/g$ where $w=(n+i_0)/g$. The new origin and step are coprime. All prime factors of $g$ are at most $y$. The lower labels have the same equality partition as the products through $y$ on the normalized integers. Truncate the latter valuations at the first power exceeding $N$. At primes dividing the new step there is never a hit, and at other primes a capped hit is unique on $I$. Thus the partition is still exact.

If $U$ is the resulting positive integer, counting each prime power on this progression gives
$$
 \mathbb E\log U\le\sum_{q\le y}\frac{\log q}{q-1}
           +O\left(\frac{\pi(y)\log T}{N}\right)
      \le\log y+O(1).
$$
The entropy of this projected name is at most $(1+1/L)\mathbb E\log U+\log\sum_{j\ge1}j^{-1-1/L}\le\log y+O(\ell)$, by nonnegativity of relative entropy.

To pass from the projected label to the original, send a flag for the $Z_I$ positions in (4). On a flagged position one may send the exact index. Otherwise the full label is determined by the projected label and the flag. Indeed a projected singleton has a unique index, while an unflagged repeated projection has no upper prime. Thus the conditional entropy is at most $\log 2+(Z_I/N)\log N$. By (3)–(4), since $N\ge y$, we have $Z_I/N\le 2(2K+H)/y=\exp(-\Omega(V))$. The full entropy is $\log N-\mathbb E\log m_I(i)$. This proves (7). All bounds are deterministic and uniform over the progressions, with no union over their number.

**A test on actual repeats.** For $0<\theta<c-a$ the fraction of positions in every such $I$ with $m_I(i)>\exp(\theta V)$ is at least $(c-a-\theta-o(1))/\ell$, by the bound $\log m_I\le L$. A bound in probability alone could lose this entire population. In particular (7) rules out extremizing configurations with mean log deficit $o(V)$ on even one eligible progression. It permits a normalized collapse with a sufficiently large local mean deficit.

### A genuine control for (4)

For $c<\lambda/2$ reserve primes $y/2<p\le y$. Their number $\gg y/L$ exceeds $2|W_{b_0}|$ for large $T$. Assign two different reserve primes to each row of $W_{b_0}$, all distinct across rows, with that position as their phase. The product of each pair exceeds $T$. These rows are now projected singletons. Changing the indicated lower phases affects at most $4|W_{b_0}|(2H+1)$ positions including the old hits. Insert the upper phases of §1. They cost **exactly zero additional labels**, even for every subfamily. Starting with the lower projection of an exact minimizer gives a genuine integer with $b/T\le\exp[-(\lambda-2c-o(1))V]$. This is not an assertion of exact minimality. It shows how completely the last primes can hide in existing singleton rows. The lower data below $y/2$ are unchanged.


## 4. What random middle data cost, even under optimal exterior completion

Write $\gamma$ for Euler's constant. There are genuine starts giving
$$
 \boxed{\limsup_{T\to\infty}\ell\left(\frac{m(T)}T-(1-e^{-\gamma})\right)
 \le -e^{-\gamma}\log 2.}                                         \tag{8}
$$
This is only a corollary of the model calculation below. It is strictly weaker than the [Pr_Huang construction](https://www.erdosproblems.com/forum/thread/461#post-8948) at $1-\log2$ and the [McKenna sharpening](https://github.com/mysticflounder/erdos-461-gap/blob/main/notes/upper-bound.md) at $1-\log2-(\log 2)/(2\ell)+O(\ell^{-2})$. It is included to quantify the failure of an approach, with no record claim. Here the compression can use any fixed $c<\log2$.

Fix only the middle data on primes $z<q\le y$, where $z=\exp(\sqrt L)$. Let $F_{\min}$ be the minimum of $f/T$ over choices of both remaining ranges. With independent uniform phases and compatible uniform lifts in the middle, put $A=L/\log y$. Then
$$
 F_{\min}=1-e^{-\gamma}(2A-1-A\log A)+o_{\Pr}(\ell^{-2}).           \tag{9}
$$
The lower side holds for every choice of the exterior after seeing the middle. The upper side permits any adaptive choice through $z$ and uses the single explicit upper assignment of §1.

**Proof.** First complete all primes through $y$ independently and uniformly, including the lifts. At a given row the projected label $U$ has
$$
 \Pr(U=d)=\Pi_y/d,\qquad \Pi_y=\prod_{q\le y}(1-1/q)
$$
for any positive $y$-smooth $d$. One may use independent uniform $p$-adic coordinates and then truncate at the first powers exceeding $T$. The latter preserves the equality partition and every comparison with a threshold at most $T$. With $\mathsf H_k=\sum_{j=1}^k1/j$,
$$
 \Pr(U\le T)=\Pi_y\left(\mathsf H_T-
       \sum_{y<p\le T}\frac{\mathsf H_{\lfloor T/p\rfloor}}p\right).
$$
Only one prime above $y>\sqrt T$ can divide a candidate $d\le T$. The sum includes $p=T$ when prime, solely to subtract it from the harmonic count. Since $\mathsf H_{\lfloor T/p\rfloor}=\log(T/p)+O(1)$ and $\sum_{p\le x}\log p/p=\log x+O(1)$, partial summation gives
$$
 \sum_{y<p\le T}\frac{\mathsf H_{\lfloor T/p\rfloor}}p
     =L\log A-L+\log y+O(1).
$$
The classical Mertens estimate $\Pi_y=e^{-\gamma}(1+O(1/\log y))/\log y$ gives the expression in (9) for the complementary probability up to $O(1/L)$. The probability of a log price within $3w$ of $L$ is $O(w/L)$ for $w=L^{3/4}$, by the harmonic upper bound on that interval, using uncapped valuations.

At any fixed word, the mean log contribution through $z$ with capped valuations is $O(\sqrt L)$ by counting prime powers. Removing these primes changes the price by at most $w$ outside $O(T L^{-1/4})$ rows uniformly over the lower word, including the at most $\pi(z)$ rows affected by capping. By the random coupling just used, the expected middle-only tail fractions at $L$ and $L-2w$ both equal the displayed full lower-word tail at $L$ up to $O(L^{-1/4})$. The two middle-only fractions concentrate about their means since changing all lifts of one prime $q$ affects at most $2(T/q+1)$ rows. The sum of squared fractional sensitivities is $O(1/z)$, so independent resampling bounds the variance by $O(1/z)$. With probability tending to one the errors are $o(\ell^{-2})$.

All middle-only products above $T$ give different labels in every completion. On the other side add any lower word. Apart from the indicated exceptions, every middle price at most $L-2w$ still gives a projected label at most $T e^{-w}$, of which there are at most $T e^{-w}$. Now use (1). This proves (9) without a union bound over lower responses. Since $2A-1-A\log A=1+c/\ell+O_c(\ell^{-2})$, first fix $c$ and then take the supremum over $c<\log2$ to obtain (8).

Even the best exterior response cannot collapse the typical middle word. The same argument constructs a saving of order $T/\ell$ against elementary random averaging. This saving in density still vanishes.


## 5. How much of the next band can still return?

The point here is to charge the **full** returns, including returns with small cofactor. The unweighted support bound (4) alone stops at $\lambda/2$. Beyond it one can continue by imposing a minimum log gap, and only then using the quotient sieve. This argument does not assume a smooth-number limit for very short quotients.

Define $x_p=\log(T/p)/V$ and, for $0<x<\lambda$,
$$
 r(x)=\min\{1,\max\{0,2\log(x/(\lambda-x))\}\}.
$$
Set $r(0)=0$. On every exact minimizer, for fixed $0\le a<c<\lambda$,
$$
 \limsup\frac{\ell}{T}
   \sum_{a\le x_p<c}\#\{i:p\mid n+i,\ s_i\text{ repeated}\}
       \le\int_a^c r(x)\,dx .                                      \tag{10}
$$
A stronger statement controls entropy lost **between** successive projections. In particular, with $m_i$ the multiplicity of the full label,
$$
 \liminf\frac{1}{TV}\sum_i\log m_i
 \ge \int_0^{c_*}(1-r(x))\,dx
 =0.3894514\ldots,\qquad c_*=\frac{\lambda\sqrt e}{1+\sqrt e}.       \tag{11}
$$
This is a lower bound on the mean log multiplicity of an exact minimizer. It is **not** a lower bound on the number of labels.

### Proof of both statements

Always take $p<T$, including in the first bin. Use a fixed bin $[v,u)$ with $0\le v<u<\lambda$. In this bin count a row if it is hit and repeated in the projection through $y(u)=T e^{-uV}$. The number of its possible **full names** is at most $2B_T(u)+e^{uV}$ by the name count in (4), using the cutoff at $u$. Of these rows the ones with
$$
                 D_i<(\lambda-u-\epsilon)V
$$
have total size $O(T\exp[-(\epsilon-o(1))V])$ for $0<\epsilon<\lambda-u$, since a name occurs at most $1+e^{D_i}$ times. This is a bound for positions. For the remaining rows $s_i<T$ and there is a unique upper prime $p$ appearing to the first power. Write $s_i=p d$, $h=T/p$, $w=\lambda-u-\epsilon$. Necessarily
$$
                     d\le h e^{-wV}.                              \tag{12}
$$
Thus even if the giant phase has been chosen after the entire lower word, there are at most
$$
 (2+o(1)) h\sum_{1\le d\le h e^{-wV}}\frac{1}{d\log(h/d)}
 \le h\left(2\max\{0,\log(x_p/w)\}+o(1)\right)
$$
such rows for that prime, also at most $h+1$. Indeed for each proposed full name $pd$, the consecutive quotients after division by $pd$ avoid all primes below $T$ and have interval length $h/d+O(1)\ge e^{wV}-1$. Integrating the decreasing summand costs an additive $O(1/V)$ when the range is nonempty.

For clarity the elementary sieve used here is the one in the XXXIII hidden-prime supplement. On $N$ consecutive integers use reduced fractions $a/j$ through $Q=\lfloor\sqrt N/\log^2 N\rfloor$ with coefficients $\mu(j)/\varphi(j)$. The exponential sum with these coefficients equals $A=\sum_{j\le Q}\mu(j)^2/\varphi(j)$ on each row coprime to all primes through $Q$, by inclusion-exclusion. Grouping the harmonic sum through $Q$ by radical gives $A\ge\log Q$. The frequencies have circular separation at least $1/Q^2$, so the sum of absolute off-diagonal geometric sums in each Gram row is $O(Q^2\log(2Q))$. Using twice the product bounded by the sum of squares and coefficient square sum $A$, the interval square norm is at most $(N+o(N))A$. This gives at most $(2+o(1))N/\log N$ sifted rows, uniformly in the origin.

With $\epsilon\downarrow0$ after the length limit, the bin therefore has at most
$$
 (T/\ell)\left((u-v)\,r(u)+o(1)\right)
$$
flagged **positions**, in the limsup sense. In the full-repeat version there is at most one hit per such row even before discarding exceptions. Equivalently, on true repeated hits one has $D_i/V\ge\lambda-x_p-\eta$ for any fixed $\eta>0$ apart from exponentially few, by a sufficiently fine fixed partition. Summing the bin estimates and then refining proves (10).

For (11) use uniform sampling on $[1,T]$. In each bin the extra information for recovering the finer projection through $y(v)$ given the coarser one through $y(u)$ costs at most $\log 2+L\Pr(\text{flag})$. The flag refers to hits in this bin on repeated **coarser** classes. The first bin ends at the full label on its fine side, excluding the base $T$ if prime. The coarsest entropy is at most $L-c_* V+O(\ell)$ by §3. Apply the chain rule with a fixed partition of $[0,c_*]$, divide by $V$, then refine. It is essential to use the projection at each bin separately. Charging repetitions in the final coarsest projection to all the earlier bins would be invalid. This proves (11).

## 6. A barrier to direct iteration on two-prime directions

Can the saving in §4 be iterated on products $pq$ near $T$? Independent choices of phases for composite directions would change the problem. The following obstruction holds even if only one successful row is requested on a composite direction.

Take $X=T^{1/2-o(1)}$, $2X\le\sqrt T$, and $Q=X^{2+o(1)}$ a positive integer. Fix a prime $p\in[X,2X)$ with $p\nmid Q$ and an arbitrary phase $a_p$. For that $p$ preselect at most $X^{o(1)}$ pairs of integers $(B,b_0)$ with $1\le B\le X^{o(1)}$. Among all integers $q\in[X,2X)$ at most $X^{2/3+o(1)}$ admit even one $1\le i\le T$ with
$$
 i\equiv a_p\pmod p,\qquad
 i\equiv Bp^2 q^2+b_0+jpq\pmod Q,\qquad |j|\le T/(pq) .             \tag{13}
$$
This includes the direct substitution of $pq$ for $p$ in §1, where even the phase modulo $q$ still has to be respected. It is an obstruction to that specific parametrization, not to membership in a union of arbitrary quadratic-residue tests with free square roots.

Indeed fix $j,B,b_0$ in the indicated ranges. Here $j$ is an integer. Writing the integer on the right minus $i$ as $kQ$ fixes $k\bmod p$. Divide by $pQ$. The numbers $\theta q^2+jq/Q$ with $\theta=Bp/Q=X^{-1+o(1)}$ must lie modulo one in a prescribed arc of length $\Delta=T/(pQ)=X^{-1+o(1)}$. For two solutions $q,q+r$ the difference gives
$$
 \|2\theta r q+\theta r^2+jr/Q\|_{\mathbb R/\mathbb Z}\le\Delta .
$$
For $1\le r\le J=\lfloor X^{1/3}\rfloor$ the number of possible $q$ is at most
$O((1+\theta r X)(1+\Delta/(\theta r)))\le X^{o(1)}(1+r)$, by counting the integers crossed and the length per integer. If there are $N$ solutions, grouping into intervals of length $J$ and applying Cauchy gives
$$
 N^2 J/O(X)\le N+X^{o(1)}J^2 .
$$
This proves the bound after union over $X^{o(1)}$ choices, including $j$. A saving for a single prime cannot simply be replicated on all composite grids sharing it.


---

## 7. Moving gaps and the price of every upper completion

Notation resets here. The roman letters in parentheses label the moving-gap estimates, separate from prior rounds. Each subsequent section declares its own local parameters.

All logarithms are natural. Write $L=\log T$. Use the radical
$R_i=\prod_{q<T, q\mid n+i}q$, the old low radical
$C_i=\prod_{q\le\sqrt T, q\mid n+i}q$, its analogue $C_i'$ on an arbitrary trial low word, and the old positive gap $G_i=(L-\log R_i)_+$. Primes are denoted by $q,p$. Assume initially only that the reference is normalized, i.e. $\mathbb E G=o(L)$ for a uniform physical row. This is equivalent to normalization with powers, since extra powers through $T$ cost $O(1)$ on average, larger powers affect only $o(T)$ rows, and the normalized positive deficit is bounded by one. Put
$$
 \mathcal A=\{i: p\nmid n+i\text{ for all }\sqrt T<p<T\},\quad c_0=1-\log 2 .
$$
The trial may reoptimize **every** prime above $\sqrt T$. The price we will force is already in the trial radical through $\sqrt T$, so its size lower bounds the distinct full density of *every* completion. Assume the two low words disagree on a prime set $D$ with
$$
 \sum_{q\in D}\frac{\log q}{qL}=o(1).                                      \tag{A}
$$
Here (A) is a hypothesis. In particular it holds if the two low words agree above a subpower cutoff. The following bounds given (A) need no such upstream theorem.

Select $z=T^{o(1)}$ so $\sum_{q\in D,q>z}1/q=o(1)$, possible by (A). It can be taken above any specified subpower cutoff. Define independent symmetric variables $U_q$ for $q\in D,q\le z$, taking $+\log q,-\log q$ each with probability $1/q$ and zero otherwise. Set $S=\sum U_q$.

### A transfer at every threshold

Uniformly in all sets $J\subset\mathbb R$,
$$
 T^{-1}\#\{i\in\mathcal A:\log(C_i'/C_i)\in J\}=c_0\Pr(S\in J)+o(1).       \tag{B}
$$
First, on the whole interval, the law of the hits at the two assigned residues at all $q\in D,q\le z$ is within $o(1)$ total variation of the independent law. This holds uniformly also on the true progression of any $p\in(\sqrt T,T^{1-\eta}]$ for fixed $\eta>0$. Here is an elementary verification. In either model the expected log product of the hit primes is $O(\log(2z))$, by counting on the progression of length $N\gg T^\eta$ and Mertens. Drop patterns of product above $N^{1/4}$. For a fixed remaining pattern impose its hits by CRT. On the resulting interval of length $N' = N/\prod q + O(1)$, coprime to the remaining testing steps in the sense that every step is invertible, avoid the other two classes at each unhit prime. If 2 is unhit and tested the probability is zero in either model. Otherwise the avoidance probability is uniformly $(1+o(1))\prod(1-2/q)$. For details, group primes in $(z^{2^{-j-1}},z^{2^{-j}}]$, $j\ge0$. Each group has bounded total local mass by Mertens. Upper truncate inclusion-exclusion at $2(m+j)$ terms per group with $m\to\infty$ sufficiently slowly. The product of upper bounds dominates the joint avoidance pointwise. Its error is bounded by summing the next elementary symmetric sum in each group times the other upper bounds. In the independent model the summed relative error is $o(1)$ by $\sum_j O(C^{2(m+j)+1}/(2(m+j)+1)!)$ and a positive lower bound on each group product. In the actual interval the combined moduli are at most $z^{4m+6}\le N^{1/4}$. The total rounding error is at most $(1+O(\log\log(3z)))\sum_{d\le N^{1/4}}2^{\omega(d)}/N'=o((\log(2z))^{-2})$, using the divisor bound or summing divisors directly. This proves the comparison. Summing the relative error over exact patterns proves the total variation claim. A bounded $z$ can instead use CRT directly.

Write $N_i$ for the number of old giant hits above the square root. The full log radical divided by $L$ tends to 1 in $L^1$, since its mean tends to 1 by counting and the negative part of the deviation vanishes. The total multiplicity of rows with $N_i>1$ is $o(T)$. Indeed discard the band $(\sqrt T,T^{1/2+\eta}]$ at cost $O(\eta T)+o(T)$ rows. All remaining multiple hits have a fixed positive price excess, and $N_i\le 2\log R_i/L$ is uniformly integrable. Now let $\eta\downarrow0$. Hence summing the total variation comparisons on the true progressions costs $o(T)$ for fixed $\eta$. The missing prime interval $(T^{1-\eta},T)$ costs $O(\eta T)+o(T)$ slots. Subtract the giant contribution from the ambient law and let $\eta\downarrow0$. Dropping hits above $z$ costs $o(T)$ rows on the parent interval by the choice of $z$, even for the two words together. This proves (B).

On $\mathcal A$ we have $C_i=R_i$ exactly. Thus simultaneously at every real $v\ge0$,
$$
 \frac{\#\{i:C'_i>T\}}T
 \ \ge\ c_0\Pr(S>v)-\frac{\#\{i\in\mathcal A:G_i>v\}}T-o(1).                  \tag{C}
$$
In particular there is no independence assumption between the old deficit and the trial displacement. The upper tail of the deficit is charged on the same old population.

### Consequences on moving bands

Let $u\to\infty$, $u=o(L)$, take $z\ge e^u$ as above, put $\Lambda=\sum_{q\in D,q>e^u}1/q$, and let $K$ count the nonzero $U_q$ above $e^u$. If $v=o(u)$, then
$$
 \Pr(S>v)\ge(1-e^{-2\Lambda})/2-o(1).
$$
Indeed $\Pr(K=0)=e^{-2\Lambda}+o(1)$. On $K>0$ the small-ball probability $\Pr(|S|\le v,K>0)$ is $O((v+1)/u)$. For each participating $q$ condition on the other summands. For a positive or negative hit the test on their sum places it within $v$ of $\mp\log q$. Its probability is bounded by twice the probability of the same test on the full $S$, by requiring the independent summand at $q$ to vanish. Sum these bounds with weights $1/q$ and interchange expectation and summation. For each value of the full sum the primes have log in an interval of width $2v$ above $u$, giving the bound by $\sum_{p\le x}\log p/p=\log x+O(1)$. Use symmetry to conclude.

Consequently, whenever $G_i=o_{\Pr}(u)$ on $\mathcal A$,
$$
 \boxed{\quad
 \inf_{\text{all upper completions}}\frac{f'}T\ge
 \frac{\#\{i:C'_i>T\}}T\ge
 (1-\log2)\frac{1-e^{-2\Lambda}}2-o(1).\quad}                              \tag{D}
$$
It suffices to choose $v=o(u)$ with exceptional tail tending to zero.

A sharper scale implication holds even if $G_i\le C u$ outside $o(T)$ old non-giant rows, for any **fixed** $C\ge0$. If $\liminf\Lambda>0$, every upper completion pays a fixed positive density. Indeed take $m=\lfloor C\rfloor+1$. On $K\ge m$, force the first $m$ such hits positive and the sum of the others nonnegative, conditioning on the absolute values first. This has probability at least $2^{-m-1}$. The hit count is within $o(1)$ total variation of a Poisson variable of mean $2\Lambda$ by summing the elementary Bernoulli–Poisson coupling errors $O(\sum_{q>e^u}q^{-2})$. Thus (C) gives the simultaneous quantile bound for fixed $C$
$$
 \frac{\#\{i:C'_i>T\}}T + \frac{\#\{i\in\mathcal A:G_i>C u\}}T
 \ge c_0 2^{-m-1}\Pr(\mathrm{Pois}(2\Lambda)\ge m)-o(1).                    \tag{E}
$$
For example two cheap words with (A) must have $\sum_{q\in D,q>e^u}1/q=o(1)$ whenever the old gap divided by $u$ is bounded by a fixed constant with probability tending to one on the old non-giant rows. Tightness alone does not imply that hypothesis.

At the other extreme if $\Lambda\to\infty$ and $G_i/u$ is merely tight on the old non-giant rows, (C) gives the lower bound $c_0/2-o(1)$. Indeed for fixed $C$, $\Pr(|S|\le C u)=o(1)$ by the preceding short-interval calculation applied above $e^{A u}$ for fixed $A>C$, then $A\to\infty$. The removed band costs at most $\log A+o(1)$ reciprocal mass. Use (C), then let $C\to\infty$.

These statements allow the discrepancy threshold to track the old gap on one specified population, and they allow the trial's upper phases to depend on its entire low word. A cheap reference with no competing completion is consistent with them. Pure edits above the square root, and the unchanged word itself, have $S=0$. No closure follows from comparing two words alone.

### Arbitrary upper reoptimization down to any fixed positive exponent

The argument has a stronger form. Fix any $0<a<1$. Use the weighted hypothesis (A) **only through $T^a$**. Above $T^a$, allow any set $\mathcal U$ of primes to be changed, freezing the others at their reference phase. The set $\mathcal U$ may be chosen after seeing both tables. Put
$$
 \mathcal A_{\mathcal U}=\{i:q\nmid n+i\ \forall q\in\mathcal U\},
 \qquad \gamma_{\mathcal U}=|\mathcal A_{\mathcal U}|/T.
$$
Take $D$ to be the set of disagreements only through $T^a$. Replace $\mathcal A,c_0$ by $\mathcal A_{\mathcal U},\gamma_{\mathcal U}$ in (B)–(E), use radicals through $T^a$ for the ratio in (B), and in (C)–(E) count overshoots of the **trial radical on all frozen and low primes together**. All conclusions hold, and
$$
 \gamma_{\mathcal U}=
 \sum_{0\le k\le1/a}\frac{(-1)^k}{k!}
 \sum_{\substack{p_1,\ldots,p_k\in\mathcal U\ \mathrm{distinct}\\p_1\cdots p_k\le T}}
 \frac1{p_1\cdots p_k}+o(1)
 \quad\ge\quad \rho(1/a)-o(1),                                      \tag{F}
$$
where $\rho$ is the Dickman function. Thus *every* reassignment above $T^a$ is allowed at the cost of just the fixed factor $\rho(1/a)$. For $a\ge1/2$ the sharper coefficient for a prescribed $\mathcal U$ is $1-\sum_{q\in\mathcal U}1/q+o(1)$.

Here are details avoiding any independence hypothesis on macroscopic prime assignments. Write $x_p=\log p/L$, $Z=\log R_i/L$. For each fixed $k$ put
$$
 W_k(i)=\sum_{\substack{p_1,\ldots,p_k\mid R_i\ \mathrm{distinct}\\p_1\cdots p_k\le T}}\prod_{j=1}^k x_{p_j},\qquad W_0=1 .
$$
As in XXXII §4, these scores are uniformly integrable on a normalized reference. Indeed, their full tuple measures converge to ordinary Lebesgue measure on the positive unit simplex of total price at most one. For the reciprocal main terms this follows from Mertens and vanishing diagonal mass. For rounding, sum the last prime with $\sum_{p\le y} x_p\ll y/L$ and the preceding primes with reciprocal weights, costing $O_k(1/L)$. To see that no mass is on any prescribed $o(T)$ exceptional rows, remove them and also the exceptional rows where $|Z-1|>\epsilon_T$ or fewer than $k+1$ hits occur at primes priced in $(2\epsilon_T,1/4]$. Take $\epsilon_T\downarrow0$ slowly. The latter exception is negligible by the first two moments from CRT counting. On the remaining rows all tuples through order $k$ fit under $T$ since they omit at least one such hit. Starting at order zero, extending a retained tuple by one letter adds total weight $Z-\sum x_{p_j}$. Inductively the retained next-order total mass tends to the simplex volume by integrating $1-\sum x_{p_j}$ against the preceding retained measure. Since this is the entire mass, domination recovers the next-order measure too.

On these good rows, inclusion-exclusion for avoiding $\mathcal U$ only uses tuples of product $\le T$. One can include the other rows back in each term at cost $o(1)$ by the preceding integrability, since each tuple has weight at least $a^k$. Tuples in the strip $T^{1-\eta}<d\le T$ contribute $O_a(\eta)+o(1)$ by the same simplex estimate. Every other tuple gives a progression of length $\gg T^\eta$ on which the independent subpower model holds in total variation. The total tuple mass is bounded in terms of $a$, so summing costs $o(1)$ for fixed $\eta$. Let $\eta\downarrow0$. This proves both the formula for $\gamma_{\mathcal U}$ and (B) in the new form. The lower bound follows by taking all primes above the cutoff, the minimum by literal inclusion. For that full set the main sum is independent of the reference, hence equals the corresponding proportion at zero up to $o(1)$. This limit equals $\rho(1/a)>0$ by the ordinary smooth-number count, also obtainable from the displayed finite integrals. On $\mathcal A_{\mathcal U}$, multiplying the trial low radical by the retained upper prime hits gives exactly the old radical times the low change ratio. This is sufficient for the overshoot bounds.

More generally the total variation argument permits **any** bounded weight depending on the entire tuple of hit primes above $T^a$. To see this expand it by inclusion-exclusion on the Boolean lattice of the hit set. The coefficient on a subset of size $k$ has absolute value at most $2^k$ times the bound, and only bounded orders occur on good rows. All errors are uniform over these choices. In particular one may price a family of old prime profiles after inspecting the table and force the displacement cost separately on the classes where those primes are retained.

### An exact existence criterion for a family of moving gaps

For the original square-root formulation suppose in addition that the reference collapses. Let $u\to\infty$, $u=o(L)$, and assume
$$
 \lim_{c\downarrow0}\limsup_T\Pr(G_i<c u)=0,\qquad
 \Pr(i\in\mathcal A,\ G_i>C u)=o(1)
$$
for some **fixed** finite $C$. For instance the gap may lie between two constant multiples of $u$ with probability tending to one. For trial low words satisfying (A),
$$
 \boxed{\quad
 \inf_{\text{upper completions}} f'/T\to0
 \quad\Longleftrightarrow\quad
 \forall\epsilon>0,\ \sum_{q\in D,\ q>e^{\epsilon u}}1/q\to0 .
 \quad}                                                               \tag{G}
$$
This is a test of actual feasibility where every prime above the square root may be chosen adversarially. For necessity apply (E) at $\epsilon u$ with constant $C/\epsilon$. For sufficiency retain the original giant phases. For each fixed $\epsilon$, the rows affected by the changed low primes above $e^{\epsilon u}$ have density $o(1)$. The expected absolute log change below it is at most $2\epsilon u+O(1)$, by direct counting. Thus the change of radical log is $o_{\Pr}(u)$. The trial's extra powers cost $o_{\Pr}(u)$, since $q^k\le T, k\ge2$ cost $O(1)$ in mean, while higher powers affect at most $\pi(T)=o(T)$ rows. The first gap condition now gives $\log(T/s'_i)\to+\infty$ in probability. This implies collapse since at most $T e^{-v}$ labels below that threshold are possible for any fixed $v$ and only $o(T)$ rows remain. This proves (G). It does not exclude the possibility that the reference itself collapses, or classify every possible assignment of upper primes.

### Exact price of a separated edit on the low table itself

Suppose the old word collapses, $G_i=o_{\Pr}(u)$ on $\mathcal A$, and all low phase edits are in $e^u<q\le z=T^{o(1)}$. Let $f'_{\mathrm{low}}$ count the distinct trial products through $\sqrt T$, either radicals or with powers. Then
$$
 \frac{f'_{\mathrm{low}}}T=(1-\log2)\frac{1-e^{-2\Lambda}}2+o(1).             \tag{H}
$$
Indeed in (B) the signed sum is exactly zero with probability $e^{-2\Lambda}+o(1)$, by unique factorization. All other values, outside probability $o(1)$, have absolute size larger than any $v\to\infty$ with $v=o(u)$, by the same short-interval estimate. Choose such $v$ dominating $G_i$ in probability on $\mathcal A$. On those rows a positive displacement larger than $v$ gives a singleton apart from negligible errors. Negative displacements below $-v$ give products with log gap tending to infinity in probability, since $\Pr(R_i>T)=o(1)$ and power costs are tight. At zero displacement the same is true by old collapse. Indeed for fixed $w$, at most $(1+e^w)f=o(T)$ old rows have label above $T e^{-w}$ by the spacing of equal labels. Outside $\mathcal A$ the old low radical has log at most $L/2+o_{\Pr}(L)$ by normalization, and its change is $o_{\Pr}(L)$ by Mertens. These other populations jointly cost $o(T)$ labels by counting the possible integers through $T e^{-w}$ and sending $w\to\infty$. This proves (H). Equality is asserted for the low table, not the upper completion problem.


## 8. A downward test on a single unedited word

Equation numbers in this section are local.

This result does not need a second cheap word or a bound on the number of possible high completions. A fixed positive-price band of the old low table determines its whole lower word down to near the deficit scale, in **total reciprocal error**, by a descending calculation. The protected interval may have divergent reciprocal mass. No giant phase, choice of owner, locations of singletons, or actual deficit is used by the calculation.

Use primes $q,p,r$, $L=\log T$, $R_i=\prod_{q<T, q\mid n+i}q$, $G_i=(L-\log R_i)_+$ and $\mathcal A=\{i:p\nmid n+i\ \forall \sqrt T<p<T\}$. Assume a normalized original word, so $\log R_i/L\to1$ in probability. Let $u\to\infty, u=o(L)$, with
$$
 \Pr(i\in\mathcal A,\ G_i>u/8)+\Pr(\log R_i>L+u/3)=o(1).                                \tag{1}
$$
The second term is automatic for collapse since each such row is a singleton. No rate for the positive gap outside $\mathcal A$ is required. In particular some such $u$ always exists by diagonal choice. Write $a_q=-n\bmod q$.

There is an absolute $a>0$. Supply just the array
$$
 W(i)=\prod_{T^a<r\le\sqrt T,\ r\mid n+i}r,\qquad 1\le i\le T ,
$$
even corrupted at $o(T)$ arbitrary rows. In descending prime order from $T^a$ choose
$$
 \widehat a_q\in\operatorname{argmin}_{b\bmod q}
 \#\{i\equiv b\pmod q: W(i)>T/\sqrt q\}.
$$
Multiply the current $W(i)$ by $q$ on its selected class and proceed. The computation can run through all primes without knowing $u$. Ties are arbitrary. Then
$$
 \boxed{\quad\sum_{e^u<q\le T^a,\ \widehat a_q\ne a_q}1/q=o(1).\quad}    \tag{2}
$$
This is a one-sided test on the old word. Its output need not reconstruct the individual prime-power lifts.

### An elementary avoidance estimate

For any fixed tolerance, say $.01$, there is a fixed $B>2$ such that on an interval of $N\to\infty$ consecutive integers, avoiding one prescribed residue at each prime in any subset through $N^{1/B}$ has density within relative error $.01$ of the product of local factors $1-1/r$. It holds also on any progression of invertible step at the tested primes. For a direct proof split at $z=N^{1/B}$ into groups $(z^{2^{-j-1}},z^{2^{-j}}]$. Their reciprocal sums are bounded absolutely by some $C$. Each independent avoidance probability is bounded below by a fixed positive constant. In each group upper truncate inclusion-exclusion at $2(m+j)$, with fixed $m$ large. The product dominates joint avoidance. Its pointwise error is bounded by summing one next elementary symmetric sum times the other upper factors. Under independent residues the corresponding relative errors are bounded by a constant times $\sum_j C^{2(m+j)+1}/(2(m+j)+1)!$, as small as desired. All moduli in the expansions are at most $z^{4m+6}$. Taking $B>2(4m+6)$ makes the rounding error $O((1+\log\log(3N))N^{-1/2})$, negligible relative to the Mertens lower bound $\gg1/\log N$. This proves the estimate.

### Separation for ideal tests

Take $b=3B a$ and $a$ sufficiently small that $200b<1/(2B)$. Put $\delta=.02$. For an ideal test let
$$
 V_q(i)=\prod_{q<r\le\sqrt T,\ r\mid n+i}r,\qquad
 E_q=\{i:V_q(i)> T/\sqrt q\}.
$$
Take any family $\mathcal Q\subset(e^u,T^a]$ of primes of bounded harmonic mass $\lambda=\sum_{q\in\mathcal Q}1/q$ and one **wrong** residue $c_q$ per prime. We claim uniformly
$$
 \begin{split}
 T^{-1}\sum_{q\in\mathcal Q}|E_q\cap\{i\equiv a_q\pmod q\}|&=o(1),\\
 T^{-1}\sum_{q\in\mathcal Q}|E_q\cap\{i\equiv c_q\pmod q\}|&\ge .003\lambda-o(1).
 \end{split}                                                        \tag{3}
$$
In either family all $o(T)$ exceptional rows contribute $o(T)$ incidences. Indeed the row count has bounded second moment by counting pairs, at most $\lambda+\lambda^2+O(T^{2a-1})$. On the true class the ideal test implies $R_i>T\sqrt q$, which is inside the second exceptional set in (1).

On the wrong residue modulo $q$, retain rows avoiding every old hit at $q^\delta<r<q$, a fraction at least $.99\delta-o(1)$ by the avoidance estimate and Mertens. All proportions in the next bounds are relative to the entire wrong class. The following deletions suffice.

* Giant hits $\sqrt T<p\le T^{1-b}$ cost at most $(1.01\delta+o(1))\log 2+o(1)$. Once $p$ and the wrong $q$ class are fixed, the joint progression has length at least $T^{b-a}-1$, so the same sieve applies. Indeed $b-a>Ba$, and the reciprocal main terms sum to at most $\log2+o(1)$. All rounding costs here are uniform, since $pq/T\le T^{a-b}$.
* If a larger giant occurs, the old hits at primes $T^{2b}<r\le T^{200b}$ must all be absent, except on the common exceptional set $\log_T R_i>1+b$ of $o(T)$ rows. This extra absence jointly with the first avoidance costs at most $1.01\delta/100+o(1)$ by one use of the estimate on the wrong class. The two tested bands are disjoint.
* A log product above $.30\log q$ of the old hit primes through $q^\delta$ costs at most $1.01\delta^2/.30+o(1)$ among rows passing the avoidance, as a fraction of the whole wrong class. For each $r\le q^\delta$ impose that hit, apply the same avoidance upper bound on the joint progression, then sum $\log r/r$ and apply Markov.
* Finally remove the rows of $\mathcal A$ with $G_i>u/8$, a common exceptional population of size $o(T)$.

The remaining rows have no giant, no hit at $q$, and log product through $q$ at most $.30\log q$. Their $V_q$ exceeds the required threshold since $.30+1/8<.50$. The numerical fraction left before common exceptional sets is at least
$$
 .99\delta-1.01\delta(\log2+.01+\delta/.30)>.003 .
$$
Summing and using the second moment for the common exceptions proves (3).

### Propagation costs

Suppose (2) fails. Along a subsequence, stop at the first descending prefix whose mistakes in the protected interval have harmonic mass at least a sufficiently small fixed $\lambda_0>0$. Choose this threshold below the subsequential lower bound. The final mass $\lambda$ of these mistaken primes $\mathcal Q$ is $\lambda_0+o(1)$. Use $c_q=\widehat a_q$. On each such test the measured wrong-class count does not exceed the measured true-class count. The initial bad rows cost $o(T)$ in these comparisons by the same second moment. Elsewhere the ideal and measured tests can differ only on a true or chosen class of an earlier mistaken prime $r>q$. Intersect the two possible classes at each prime. The aggregate price for both sides of all comparisons is bounded by
$$
 \sum_{q<r\in\mathcal Q}4\left(\frac{T}{qr}+1\right)
 \le 2\lambda^2 T+o(T).
$$
This contradicts (3) for $2\lambda_0<.003$. Thus (2) holds. In particular trial completions may not disagree on positive reciprocal mass in the moving band while retaining the supplied array up to $o(T)$ errors and satisfying the same gap conditions. The proof does not address a correct single reference whose own levels all decode successfully.


## 9. What happens to the actual copies of one name

**Sufficiency check.** An exact formula for the response of the density to editing would by itself only measure a different word. Here one can compute more. The computation uses the real positions of every copy of each original label. It gives a necessary and sufficient condition for cheap edits at a diverging range of scales and a law for which members of a true repeated class turn into singletons together. It still cannot force that the original word has high cost. Its restriction concerns joint cheap completions, with the new phases prescribed before sampling the edited set.

Let a sequence of actual tables satisfy $f/T\to0$. No normalization is required for the first result. For a label $s$, let $C_s$ be its original class, $b_s=|C_s|$, $D_s=\log(T/s)$. Choose **any** set $S\subset\{q<T:q\text{ prime}\}$ with $m=\sum_{q\in S}1/q\to\infty$, and any alternative residue different from the actual one at each of these primes. Both choices can use the entire original table. Independent switches at the primes of $S$ have success probability $\lambda/m$ for fixed $\lambda>0$, eventually below one. Switch the successful primes to their alternative phases. All prime-power lifts are allowed. The resulting word is a single genuine integer start by CRT. Define
$$
 \theta_s=\frac1m\sum_{q\in S,\ \log q>D_s}\frac1q,\qquad
 G_s=\frac1{b_s}\#\{i\in C_s:s'_i>T\}.
$$
The same law holds with the numerator counting rows whose **new label occurs exactly once**.

For every bounded continuous $g:[0,1]^2\to\mathbb R$, in probability over the switches,
$$
 \sum_s\frac{b_s}T g(\theta_s,G_s)
 =\sum_s\frac{b_s}T\,\mathbb E\,g\big(\theta_s,1-e^{-\min(U,\lambda\theta_s)}\big)+o_{\mathbb P}(1),
 \qquad U\sim{\rm Exp}(1).                                      \tag{S1}
$$
At fixed $\theta_s=t$ the comparison law is uniform on $[0,1-e^{-\lambda t}]$ with the remaining mass $e^{-\lambda t}$ at its right endpoint. The display is a weighted comparison of distributions, with no pointwise assertion for a chosen rare class. In particular
$$
 \frac{f'}T=\frac1{2T}\sum_s b_s(1-e^{-2\lambda\theta_s})+o_{\mathbb P}(1). \tag{S2}
$$
Thus the density tends to zero in probability if and only if $\mathbb E_{i}\theta_{s_i}\to0$. For example if $S$ consists of all primes below $T$, then on repeated rows
$$
 \theta_s=1-\frac{\log\max(1,D_s)}{\log\log T}+o(1).
$$
The full response curve determines every subsequential limiting law of the scaled log gaps by uniqueness of the Laplace transform on a compact interval. Choosing subpower $S$ allows genuinely unchanged data at every fixed power.

### Proof

1. **Uniform rank counts.** Order $S$ by decreasing prime, assigning $q$ rank $t_q=m^{-1}\sum_{p\in S,p>q}1/p$. For a uniform row $i$, let $A_i^+$ count hits of the alternative phases and $A_i^-$ those of the original phases. Then for both signs
$$
 \sup_{0\le t\le1}\left|m^{-1}A_i^\pm\{t_q<t\}-t\right|\to0
 \quad\text{in row probability}.                               \tag{S3}
$$
Indeed the entire range $q>T^{1/3}$ has bounded expected hits by the prime reciprocal estimate and rounding. Below this cutoff any initial segment has variance $O(1+m)$ by pair counting with total rounding $O(T^{-1/3})$, for any choices of phases. Use Chebyshev at a fixed finite mesh, monotonicity, then refine the mesh. The possible boundary atom of the rank reference measure is $O(1/m)$. The same proof applies on any fixed positive-density row subpopulation by restriction of the exceptional set.

2. **The class clock.** Sample a class with probability $b_s/T$ and any fixed number $j$ of its rows uniformly with replacement. Their marginal distributions on positions are uniform. The chance of any coincidence is at most $\binom j2 f/T=o(1)$. Also $D_s\to+\infty$ in this sampling, since the number of positions with $s\ge T e^{-B}$ is at most $(1+e^B)f$ for every fixed $B$. Work on the typical rows where (S3) holds. Call a prime active if $\log q>D_s$. Old active hits are common to all rows. Any alternative active hit is disjoint from those old hits and from the alternative active hits at every other sampled position. In fact an alternative prime hitting two rows must divide their difference $ks$, $0<|k|<T/s$. It cannot divide $s$, since that gives the old residue, and it exceeds $|k|$. Thus the shared old clock and the $j$ alternative clocks use disjoint sets of switch variables.

On each such clock the probability of no selected hit up to rank $t\le\theta_s$ is
$(1-\lambda/m)^{m(t+o(1))}=e^{-\lambda t}+o(1)$, uniformly by (S3), interpreting the endpoint as a strict active cut. These independent first-arrival laws may therefore be replaced by independent rate-$\lambda$ exponential variables up to the moving stop $\theta_s$. To justify comparisons even at varying stops, use a finite mesh. The chance of an arrival within one mesh width of the stop or of two competing arrivals within this width is $O_{j,\lambda}(\text{mesh width})+o(1)$, by (S3) and independence. The bound for competing selected hits of the same sign at a single row follows by the second factorial moment of independent switches on each pair of neighboring mesh intervals.

3. **Why the first switch decides absolute cost.** The selected hits at each row, over both signs and all ranks, have bounded expected count on typical rows. Outside a set of probability tending to zero after the mesh is refined, one can suppose the count is bounded by an arbitrarily large fixed constant, all selected ranks on each row are separated by at least one mesh width, and all lie away from the stop. For a fixed positive rank separation the larger prime has log exceeding the smaller log by a factor tending to infinity, by $\sum_{a<q\le b}1/q\le\log(\log b/\log a)+O(1)$ for $2\le a\le b$. The same comparison holds with $a$ or $b$ replaced by $e^{D_s}$. Higher powers can be ignored at additive cost tight in probability on a uniform row of either table. Indeed up to powers $q^k\le T$, $k\ge2$, the mean extra price is bounded by $2\sum\log(q)/q^k$ summed over those powers, and larger powers can affect at most $\pi(T)=o(T)$ rows. These estimates are uniform in the lifts.

Consequently if no active switch occurs, the new gap still tends to $+\infty$. Otherwise its sign is determined by the first active switch, and its absolute value tends to infinity. A positive log surplus occurs exactly when the alternative clock beats the old clock and the stop, up to vanishing probability. Conditional on the old clock of time $U/\lambda$, the limiting chance all $j$ rows do so is $(1-e^{-\min(U,\lambda\theta_s)})^j$. Thus (S1) holds in expectation for tests polynomial in the second coordinate with continuous coefficients in the first. Compact polynomial approximation gives all the stated tests.

4. **A single table.** First use only radical prices for declaring the new surplus. Changing one switch changes the indicator on at most $2(T/q+1)$ positions. For Lipschitz $g$ the weighted empirical test in (S1) therefore has variance $O_g((\lambda/m)\sum_{q\in S}(1/q+1/T)^2)=o(1)$ by independent resampling. Approximation gives the same convergence for continuous $g$. Restoring powers and replacing the surplus event by actual singleton status costs $o_{\mathbb P}(T)$ rows. Indeed the radical gap has vanishing probability of lying in any bounded interval by step 3, the power error is tight, and at most $T e^{-B}$ singleton rows can have labels $\le T e^{-B}$. The count of distinct labels below this same cutoff obeys the same bound, while every surplus row has its own distinct label. Let $B\to\infty$. Integration gives (S2).

### What remains

The disjointness used in step 2 comes from actual repeated positions and holds on the unedited table. It is stronger than independence of two arbitrarily sampled CRT words. Nevertheless the formula has a zero-response branch when active harmonic mass is negligible. Even on a positive-response branch it does not force the original configuration to be expensive. It proves an obstruction to robustness under random alternatives, not a contradiction for a single exceptional completion.

### A deterministic packing inequality for different completions

The same threshold can be used with no random editing. Let a fixed number $k$ of actual starts $n_a$ be given, a subpower cutoff $z$, and a positive $u=o(\log T)$ with $u\to\infty$. Suppose for every pair $a\ne b$
$$
 \sum_{e^u<q\le z:\ n_a\not\equiv n_b\bmod q}1/q\longrightarrow\infty .             \tag{S3a}
$$
Use full labels, and let $K_a(i)$ denote the product of all their primes above $z$, with powers. For every fixed $C$,
$$
 \#\{i:K_a(i)=K_b(i),\quad
 |\log(s_i^{(a)}/s_i^{(b)})|\le C u\}=o(T).                         \tag{S4}
$$
Thus on a set of $T-o(T)$ physical rows, **simultaneously at every moving real centre even chosen separately at each row and separately at each common high product**, at most one completion at that product has log label within $C u$ of that centre. This is a separation for the actual values, not an estimate averaged over choices.

Indeed the log ratio of the radicals through $z$ has up to vanishing total variation the law of the sum of the independent signed variables in the two-residue comparison in the bridge proof. Below $e^u$ no disagreement assumption is required. Fix $A>1$. The probability there is no hit above $e^{A u}$ among the disagreements tends to zero by (S3a), after removing at most $\log A+o(1)$ reciprocal mass. With such a hit, probability that the **whole signed sum** falls in an interval of length $4Cu$ is $O((Cu+1)/(Au))$. To see this, charge each candidate hit $\pm\log q$ against the probability of the complementary sum lying in the translated interval, using weight $1/q$. This probability is at most twice that for the whole sum in the same translated interval by insisting the independent term at $q$ be zero. Interchange expectation and summation. For each fixed value of the whole sum the possible log primes exceed $Au$ and lie in two intervals of length $4Cu$, so the bound follows from the logarithmically weighted prime sum. Let $A\to\infty$. The cost in powers divided by $u$ vanishes in probability by the elementary bound of step 3. Where the two high products agree no extra factor remains. For the moving-centre conclusion apply (S4) with $2C$ and discard the union of the finitely many pairwise exceptional sets.

For example if all high products are identical across the completions, their total fraction of original rows with absolute deficits $\le Cu$, summed over completions, is at most $1+o(1)$. Even arbitrarily large sets of completions with a common positive fraction $\eta$ of such rows can thus have at most $\lfloor1/\eta\rfloor$ pairwise separated members, when the minimum in (S3a) diverges. A common upper-band population suffices in place of full high agreement, with the population size replacing 1 and counting only those rows. This estimate leaves open a single low-cost table.


## 10. A positive transfer from actual source labels

The goal here is to remove a frequent additive error in summing genuine classes. A mean price of $\log H+O(1)$ on a quotient of length $H$ need not give a useful lower bound for the surplus over $\log H$. The missing constant can exceed the contribution from the whole source class. There are two ways around this, paying different costs. Neither assumes normalization.

### Every full class individually

For a full name $d$ put $H=T/d$, $h=\log H$, $J_d=\{i:d\mid n+i\}$, $m_d=\#\{i:s_i=d\}$. Take $H$ larger than an absolute constant. On $J_d$ write $k=(n+i)/d$ and use the score
$$
 W_d(i)=\sum_{q^a\le H,\ q<T,\ q^a\mid k}\log q
    +4\sum_{H/2<q\le H,\ q<T,\ q\mid k}\log q ,
$$
where $q$ runs over primes and $a\ge1$. Then
$$
 \sum_{i\in J_d:\ s_i>T/2}(W_d(i)/h-1)_+\ \ge\ m_d.              \tag{14}
$$
Indeed $J_d$ gives $N=\lfloor H\rfloor$ or $\lceil H\rceil$ consecutive quotients. For the first sum, each prime power has at least $\lfloor N/q^a\rfloor$ multiples. Thus the total is at least $\log(N!)-O(\log N)$, losing at most the possible power at $N>H$ and the strictly excluded prime $T$. For the second sum the prime number theorem gives at least $(2+o(1))H$ in total, since every indicated prime occurs at least once. Hence the mean exceeds $h$ for all large $H$. On the original $d$-class both sums are zero. For $s_i\le T/2$ the second sum is zero and the first is bounded by $\log(s_i/d)$. Sum positive and negative parts about $h$ to obtain (14). A label greater than $T/2$ occurs only once because two quotients left after removing it would both be odd and differ by at least two.

In particular put $R=\log(T/f)$ on any collapse and take **all** actual labels with $H\ge e^{R/2}$. The discarded labels occupy at most $(1+e^{R/2})f=o(T)$ positions. Summing (14) forces $(1-o(1))T$ units on the actual singleton rows, with an exact lower bound for every subset of sources selected after seeing the table. This uses a boost precisely at the largest extensions. It would be a mistake to infer the same bound after simply deleting them.

### Removing every near-terminal extension

Now the price is that a source may be stripped of its smallest factors. Take dyadic $v=2^j R/2$, $j\ge0$, $v\le L$. At a row with $v\le D_i<2v$, require
$$
 X_v(i)=\log [n+i]_{\le e^{\sqrt v}}\le v^{3/4}
$$
and use the stripped denominator $d=s_i\exp(-X_v(i))$. Write $\mathcal D$ for the union of actual denominators, $m_d^\circ$ for the number of assigned rows and $h_d=\log(T/d)$. Count each denominator only once, assigning it one of its originating levels for error estimates. The new score on $J_d$ is
$$
 W_d^\circ(i)=\sum_{q\le\exp(h_d-h_d^{1/4}),\ q\mid(n+i)/d}\log q.
$$
For any $\mathcal F\subset\mathcal D$,
$$
 \sum_{i:s_i>T}\sum_{d\in\mathcal F:\ i\in J_d}
    (W_d^\circ(i)/h_d-1)_+
 \ \ge\ (1-O(R^{-1/4}))\sum_{d\in\mathcal F}m_d^\circ-O(T R^{-1/4}). \tag{15}
$$
All but $o(T)$ rows are assigned. Each extension now has $dq\le T e^{-h_d^{1/4}}$. There is no boost, no extension beyond the stated cutoff, and no loss depending on how many scales are populated.

To prove this, the rows with $D_i<R/2$ already cost $o(T)$. On the other rows $s_i<T$, so powers in $X_v$ may be restricted to powers $\le T$. For that restricted sum on the whole parent interval the mean is at most $2\sum_{q\le e^{\sqrt v}}\sum_{a\ge1}(\log q)/q^a\ll\sqrt v$. Markov and summation give a discarded fraction $O(R^{-1/4})$. On each assigned row $v\le h_d\le 3v$ and $W_d^\circ\le X_v\le v^{3/4}$. On any row with $s_i\le T$ the score is at most $h_d$ since $d\exp W_d^\circ(i)\mid s_i$, including a further power when $q\mid d$. The mean over $J_d$ is $h_d-h_d^{1/4}+O(1)$ by counting prime hits. Thus the error for $d$ is $O(|J_d| h_d^{-3/4})$.

At level $v$ every $d>1$ lies in $[Te^{-3v},Te^{-v}]$ and avoids all primes through $e^{\sqrt v}$. Each dyadic interval of upper end $x\ge e^{\sqrt v}$ has $O(x/\sqrt v)$ such names by the sieve in §5 with $Q$ reduced to $\lfloor e^{\sqrt v/4}\rfloor$. There are $O(v)$ intervals. Their total reciprocal mass is $O(\sqrt v)$, also allowing $d=1$. Since $|J_d|\le 2T/d$, the errors are $O(T v^{-1/4})$ at this level. Sum the geometric series to get (15).

### The unpaid cost

For example let $B_i=\#\{d\in\mathcal D:i\in J_d\}$. Each score ratio is at most
$$
 U_i=\sup_{R/2\le h\le L}\frac1h\sum_{q\le e^h,\ q\mid n+i}\log q .
$$
On a normalized collapse restrict to $h_d=o(L)$ uniformly, losing only $o(T)$ sources by a diagonal choice. For any fixed $m\ge2$, each fixed normalized sum in this shortened range has bounded $m$th moment, by expansion into products at most $T^{o(1)}$ and comparison with independent Bernoulli hits of means $1/q$. In the independent model the exponential moment at 1 is bounded by the chord bound for the exponential and Mertens. A dyadic net therefore gives an $m$th moment $O_m(1+\log(L/R))$ for the shortened maximum. For $0<\eta<1$, the portion of (15) for this shortened subfamily from $B_i\le e^{(1-\eta)R}$ is at most
$$
 O_m(T e^{(1/m-\eta)R}(1+\log(L/R))^{1/m})
$$
by Hölder and $|\{i:s_i>T\}|\le f$. If $\log\log(2L/R)=O(R)$ this is $o(T)$ for sufficiently large fixed $m$. For arbitrary slow collapse one cannot discard the scale factor this way. Here is a test independent of the active denominators.

**A real obstruction to discarding the maximum cost.** For every fixed $\epsilon>0$, on every genuine word, the unconditioned physical row satisfies
$$
 \sup_{\ell^2\le h\le\sqrt L}\frac1h\sum_{q\le e^h,\ q\mid n+i}\log q
 \ \ge\ (1-\epsilon)\frac{\log\ell}{\log\log\ell}
$$
with probability tending to 1, where $\ell=\log L$. Take $h_j$ in a geometric sequence of ratio $1/(1-\epsilon/3)$ across this range and use disjoint prime bands with $(1-\epsilon/3)h_j<\log q\le h_j$. Their number $N\asymp_\epsilon\ell$. Put $k=\lfloor(1-\epsilon/3)\log N/\log\log N\rfloor$, let $Z_j$ count hits in the band and $V_j=\binom{Z_j}k$. For $0<\epsilon<1$ the following second moment argument suffices. In expansions of all first and second moments of the $V_j$, every product tested is at most $\exp(2k\sqrt L)=T^{o(1)}$. Thus interval counting compares these moments to the independent Bernoulli model within relative $O(T^{-1+o(1)})$, uniformly across the levels. In that model the band intensities $\lambda_j$ stay bounded away from zero and infinity. Then $\mathbb E V_j=(1+o(1))\lambda_j^k/k!=N^{-1+\epsilon/3+o(1)}$ since the chance of a collision in $k$ reciprocal-weighted draws is $O_\epsilon(k^2 e^{-c_\epsilon\ell^2})$. Moreover
$$
 \mathbb E V_j^2\le \frac{\lambda_j^k}{k!}
 \sum_{m=0}^k \binom km\frac{\lambda_j^m}{m!}
 \le \frac{\lambda_j^k}{k!}\exp(O_\epsilon(k)).
$$
This follows by fixing the first $k$ hits and grouping the second $k$ by how many new hits are needed. Different bands are independent in the model. Returning to the interval gives $\operatorname{Var}(\sum V_j)=o((\mathbb E\sum V_j)^2)$. Thus some $Z_j\ge k$ with probability tending to one and the displayed lower bound follows. The claim concerns an unconstrained maximum. The peak may fail to correspond to any active source denominator.

## 11. Returning to the unedited word

Here is a more general way to see the incompatibility. Use any sequence $w=w(T)$ with $\ell=o(w)$ and $w=o(L)$. For this section alone put $y=T e^{-w}$, $U=\{i:\exists p\in(y,T),\ p\mid n+i\}$, $J$ the incidence count with multiplicity, $b_i=[n+i]_{\le y}$ and $b_i^*$ the same name with every valuation capped at the first power exceeding $T$. Write
$$
 \mathcal H=\frac1T\sum_i\log m_i,\qquad
 \mathcal E_y=\frac1T\sum_i(\log b_i^*-L)_+ ,
$$
where $m_i$ is the multiplicity of the original full label.

**Price identity for arbitrary starts.** Uniformly, even with unbounded prime congestion,
$$
 \boxed{\quad\mathcal H
 =\mathcal E_y+\frac{L}{T}(J-|U|)
     +\frac1T\sum_{i\in U}\min(L,\log b_i)
     +O(\ell+w^2/L).\quad}                                        \tag{16a}
$$
All three main contributions are nonnegative. In particular $\mathcal H=o(w)$ holds **if and only if** the lower excess is $o(w)$, the number of redundant hits is $o(J)$ and the projected log price is $o_{\Pr}(L)$ on a uniformly sampled distinct hit. This is separate from (16) of XXXV.

For the proof, every equality partition by labels $s_i$ as in this paper satisfies
$$
 \mathcal H=\frac1T\sum_i(\log(T/s_i))_++O(\ell).
$$
The upper side is spacing. For the lower side, let $P_s=m_s/T$ be the probability of the name $s$, and keep only names $s\le T$. The mean difference on these rows of the log gap minus log multiplicity, with denominator $T$, is $\sum_{s\le T}P_s\log(1/(sP_s))$. If their mass is $\xi$, Jensen bounds this by $\xi\log((1+L)/\xi)=O(\ell)$, also valid at zero. Larger names have multiplicity one. The same proof applies to projected labels.

Now $\mathbb E\log b_i^*=\log y+O(1)$ by prime-power counting, with rounding $O(\pi(y)L/T)$ and negligible tails. Capping does not alter positive deficits or clipped log prices. Consequently the mean positive projected gap equals $w+\mathcal E_y+O(1)$. On $U$ the full positive gap is $\le w$, and off $U$ it is unchanged. Subtract the projected gaps on $U$ and use $JL/T=w+O(1+w^2/L)$ by prime Mertens. This proves (16a).

For example if the full repeats have $\mathcal H=o(w)$, then for every fixed $\epsilon>0$ almost every incidence must be on a different row with $b_i\le T^\epsilon$. At $w=cV$, $c<\lambda/2$, §2 rules out $\mathcal H=o(w)$ at exact minima. In general a low distinct density alone gives a **lower** bound $\mathcal H\ge\log(T/f)$ by entropy. It does not give the small upper bound needed to force that coverage.

### The entire first-order cost range on a fixed lower table

Now use any fixed $0<c<\lambda$ and $w=cV$. Fix any sequence of lower tables with $f_y=o(T)$. Let $K=f-f_y$ vary over completions. Then
$$
 \min K=o(T/\ell),\qquad \max K=(c+o(1))T/\ell.                  \tag{17a}
$$
In units $T/\ell$ the possible prices approximate the entire interval $[0,c]$. If the lower table has mean positive projected gap $o(L)$, all these prices can be achieved with
$$
 \mathcal H=\mathcal H_y+o(V),\qquad
 \mathcal H_y=T^{-1}\sum_i\log m_i^y ,
                                                                    \tag{18a}
$$
where $m_i^y$ denotes the projected multiplicity. Thus a near-maximal increase in distinct cost and a negligible change in repeat entropy can occur together, on precisely the same lower word.

The minimum follows from (1) and $K\le J$ gives the upper bound. For the maximum choose independent uniform upper phases. Write $s=\sum_{y<p<T}1/p\sim c/\ell$. Multiple incidences beyond the first cost $O(Ts^2)$ in expectation. The projected singleton rows cost at most $s f_y=o(Ts)$ in expected hits. Projected names $d\le e^w$ occupy $o(T)$ rows even without normalization. Indeed for each $d$ the quotients run over $T/d+O(1)$ consecutive integers avoiding all primes through $y>\sqrt T$. The sieve in §5 gives a total fraction $O((1+w)/(L-w))$. Their expected hits are therefore negligible too. Each remaining hit row gives a distinct full singleton since $p b_i>T$.

When a projected repeated class is entirely hit, one must deduct one for its disappearing unhit name. Fix two rows of that class before sampling. Both are hit with probability at most $s^2+1/y$, by independence across primes and because their nonzero difference below $T$ has at most one prime divisor above $y$. This costs $o(Ts)$ in total expectation. For a class not entirely hit its unhit name survives, and projections of different names cannot merge. Thus $\mathbb E K\ge Ts-o(Ts)$. This proves (17a).

For (18a), the decrease $\mathcal H_y-\mathcal H$ is conditional entropy. Sending a hit flag and only then an index inside the projected class bounds it by
$$
                  \log2+T^{-1}\sum_{i\in U}\log m_i^y .
$$
In expectation this is at most $\log2+s\mathcal H_y=o(V)$ under the hypothesis. Since the deficiency from $J$ and the entropy decrease are nonnegative, a single sampled word realizes both conclusions. Interpolate from §1 to this word one prime at a time. Each change can alter $f$ by at most $2(e^w+1)$, negligible on the price scale. All intermediate hit sets lie in the union of the two endpoint sets. The compressed end costs at most $LB_T/T=o(V)$ in the last display. This proves the assertion for the entire path.

### Coupling minimization with normalization without conflating the starts

Suppose a normalized collapse exists. Keep all its prime powers through $y=T e^{-cV}$, where $c$ is any fixed number below $\lambda$. Among completions choose one minimizing $f$. For every $0<u\le c$ the chosen word is again minimal subject to its data through $T e^{-uV}$, by inclusion of the admissible sets. Hence (3) has zero slack for all these cutoffs simultaneously. The new word is a normalized collapse since its density cannot increase, and the altered rows have density $O(1/\ell)$ with normalized positive deficit bounded by one. In particular §§2, 3 and 5 apply together on this selected normalized sequence if $c>c_*$. This does not make the preceding start globally minimal. All fixed-power data bounded away from exponent one, including the phases used by XXXV (16), are exactly frozen.

Alternatively use the explicit compression rather than minimize. For the same normalized reference it gives, on every progression of length $N\ge T e^{-aV}$ with $0<a<\min(c,\lambda-c)$, the stronger bound $\log(N/y)-O(\ell)$ for mean log multiplicity. In §3 simply flag the entire compressed set of size $\le B_T$ and use $B_T/N=\exp(-\Omega(V))$. Globally the coefficient in units $V$ can approach $\lambda$. This version requires a selected representative and does not assert that coefficient on every exact minimum.

**Sufficiency check at full strength.** The two endpoints of (17a) would both be normalized collapses if the reference were one. They share the fixed-power data below the moving cut and their genuine costs differ by essentially the whole terminal incidence budget. Even knowing the leading repeat entropy to additive $o(V)$ fails to select the cheap endpoint. Conversely the genuine incompatibility in (16a) rules out near-maximal physical collisions together with small mean log repeat, uniformly on unedited starts. It leaves configurations with enough log repeat. In particular one cannot silently assume an $o(w)$ upper bound on that mean by citing normalization, which gives only $o(L)$.


## 12. A sharp obstruction to a class of counterexample mechanisms

This result starts from **any** actual word, including healthy controls. It concerns independent perturbations of phases. The alternative phases can be picked adversarially using the whole original table.

For each prime $q<T$ preselect a different phase and a probability $\pi_q\in[0,1]$. Independently switch each prime with that probability. Keep the lifts on all unswitched primes through the first power exceeding $T$. Alternative lifts can be arbitrary. Suppose only
$$
 \delta_*=\max_q\pi_q\ \longrightarrow0,\quad
 \Lambda=\sum_{q<T}\frac{\pi_q}q,\quad
 t_q=\sum_{q<p<T}\frac{\pi_p}p.
$$
There is **no upper bound** on $\Lambda$. Put $a=e^{-\Lambda}$, and for each actual name $s$, of multiplicity $m_s$, put
$$
 D_s=\log(T/s),\quad t(s)=\sum_{\log q>|D_s|,\ q<T}\pi_q/q,\qquad
 \beta_s=(1-e^{-2t(s)})/2 .
$$

**Response formula.** In probability, for the new distinct count $f'$,
$$
 \boxed{\displaystyle
 \frac{f'}T=
 \frac1T\sum_{s>T}(1-\beta_s)
 +\frac1T\sum_{s\le T}
   \left[m_s\beta_s+a\{1-(1-a)^{m_s}\}\right]+o_{\Pr}(1).}          \tag{19}
$$
Both sums run over old names actually present. In particular, uniformly in the sense of sequences,
$$
 \boxed{\displaystyle
 \frac{f'}T\ge\frac{1+e^{-2\Lambda}}2\,\frac fT-o_{\Pr}(1).}          \tag{20}
$$
The comparison is sharp for every finite limiting $\Lambda$ and for $\Lambda\to\infty$. Use $n=0$ with any such probabilities, for example constant probabilities across the primes chosen to give the prescribed intensity. Except for at most two rows, $s_i=i$, $m_{s_i}=1$ and the gap is tight under row sampling. The formula gives equality to vanishing error.

Thus even an unbounded number of individually weak independent edits cannot typically turn a positive-density table into a collapsing one. This includes pre-randomized alternatives independent of the switches, by conditioning. The result gives no protection against coordinated phase choices made after seeing the switches, or against selecting a very rare realization. The preselection of a different phase is essential to the expression for the intensity. It is also essential to retain the unswitched lifts. Changing a lift at a small prime can change a positive fraction of the rows.

### Proof of the original-row calculation

Take a uniform physical row before sampling switches. For either the old or alternative phases the cumulative weighted hit counts through time $t$ are
$$
        \sum_{q:\ t_q<t}\pi_q\,1_{\text{hit at }q}.
$$
Uniformly for $0\le t\le K$ with $K$ fixed they differ from $\min(t,\Lambda)$ by $o_{\Pr}(1)$ in row probability. Indeed primes above $T^{1/3}$ contribute $O(\delta_*)$ in expectation. On a fixed prefix through the other primes the variance is $O(\delta_*(K+1)+T^{-1/3})$ by CRT pair counting and the mean has rounding error $o(1)$. The time mesh has jumps at most $\delta_*$, so monotonicity on a fixed fine mesh proves the assertion. This controls a stop depending arbitrarily on the row.

At one row the old and alternative hits use disjoint switch variables. Up to the earlier of $K$ and the end of the list the two first arrival times hence have the independent rate-one exponential law with a stop, up to vanishing error. In detail on a typical row multiply the no-arrival probabilities and use $\sum_{\rm hits}\pi_q^2\le\delta_*\sum_{\rm hits}\pi_q$. On a time mesh the probability of two selected hits in the same or neighboring cells is $O_K(\text{mesh width})+o(1)$ by the second factorial moment. The chance of any selection within one cell of the moving stop $t(s)$ has the same bound. The number of selected hits in the prefix is tight.

For two ordered log sizes separated by positive time, the ratio of the larger to the smaller log size tends to infinity. Indeed the time difference is at most $\delta_*$ times a prime reciprocal sum, and that sum is bounded by the log of the ratio of log sizes plus $O(1)$. This works also with the boundary $|D_s|$ using $\max(1,|D_s|)$ for a bounded boundary. A selected hit at a bounded prime has probability tending to zero. For a nonempty tail beyond $K$ let $z$ be its largest prime. The mean absolute change of radical log in this tail is at most
$$
 2\delta_*\sum_{q\le z}(\log q)(1/q+1/T)\ll\delta_*\log(2z).
$$
This is negligible in probability on the scale of any selected prefix log size, since each is at least $\log z$. If neither sign arrives before $K$ and there is a tail, discard the event at cost at most $e^{-2K}+o(1)$. Without a tail the no-arrival case means no change. Extra powers on both tables cost $O_{\Pr}(1)$ on a uniform row by the prime-power bound of §9. One can take the length limit, refine the mesh and let $K$ increase.

Consequently, when at least one active hit arrives, meaning $\log q>|D_s|$, the largest selected log decides the new side of $T$, with new absolute gap tending to infinity outside negligible exceptions. The alternative wins with probability $\beta_s$ and the old wins with the same probability, in the averaged sense above. With no active hit the old side persists. If there was an inactive hit only, the old absolute gap dominates and diverges. With no hits at either phase the old name is unchanged, except for an immaterial choice of lifts beyond caps on at most $\pi(T)$ rows. In particular, the expected new singleton count with new name strictly above $T$, divided by $T$, equals the first sum of (19) divided by $T$ plus the contributions $m_s\beta_s/T$ from $s\le T$, up to $o(1)$. We used $m_s=1$ for $s>T$. New names at most $T$ on changed rows account for only $o(T)$ additional distinct labels in expectation. Apart from negligible exceptions they lie below $Te^{-A}$ for every fixed $A$, so one can let $A$ increase.

### Why the unchanged term counts names rather than positions

It remains to count old names $\le T$ with at least one unchanged copy. Restrict first to $T e^{-A}\le s\le T$ for fixed $A$. The omitted count is at most $T e^{-A}$. Each retained class has at most $1+e^A$ rows, so classes meeting an exceptional set of $o(T)$ rows can be discarded at this stage. For bounded $\Lambda$ the common old hits have probability $a+o(1)$ of no switch on typical classes. At primes $q>e^A$ the alternative hits at distinct copies are disjoint, by the difference argument in §9. They are also disjoint from all the common old hits. Primes up to $e^A$ switch with probability $o(1)$ in total. The chance that at least one of the $m_s$ alternative clocks sees no switch is $1-(1-a)^{m_s}+o(1)$. Multiply by the common old probability, then remove the cutoff. If $\Lambda\to\infty$, the fraction of unchanged rows tends to zero by the fixed-prefix argument, and so does the asserted unchanged term. Subsequences cover oscillating intensities.

For concentration fix any trial lifts in advance. Resampling a switch changes $f'/T$ by at most $2(1/q+1/T)$ and the two switch values differ with probability at most $2\pi_q$. The independent resampling variance bound is $O(\delta_*)$. Even if the changed lifts are picked later, the expected fraction hit by any switched prime at its new phase **and also subject to a possible lift change** must be treated with care. A chosen lift only affects rows in a class modulo $q^2$ at the next level. On each changed prime the union of the first such classes for two sets of lifts has size at most $2(T/q^2+1)$. The expected total fraction is $O(\delta_*)$, uniformly. This proves (19).

For $s>T$ the term is at least $(1+a^2)/2$. For $Te^{-A}\le s\le T$, $t(s)=\Lambda+o(1)$ uniformly at fixed $A$. Each summand is bounded below by $\beta_s+a^2\ge(1+a^2)/2-o(1)$, and we again lose at most $Te^{-A}$ names outside the range. This proves (20).

### An inverse inequality from exact global minimality

Write $F_{\le}=\#\{s\le T:m_s>0\}$ and $F_1=\#\{s\le T:m_s=1\}$. On **any exact minimizer**, for $1\le u_-<u_+\le L$ with $u_+/u_-\to\infty$,
$$
 \boxed{\displaystyle
 \#\{i:0\le D_i\le u_+\}
 \ \ge\ \#\{i:-u_-\le D_i<0\}+ F_{\le}+F_1-o(T).}                 \tag{21}
$$
The same holds at slack $o(T)$. To see this, fix $\theta>0$ and put equal probabilities on primes in $u_-<\log q\le u_+$, normalized to total intensity $\theta$. These probabilities vanish by Mertens. Subtract $f/T$ from (19). On names above $T$ the loss is at least $(1-e^{-2\theta})/2$ per row in the indicated window. The upward term below or at $T$ is at most that much per row in the larger window and zero outside. Each name $\le T$ loses at least $1-e^{-\theta}$ from the unchanged count, and a singleton loses an additional $e^{-\theta}(1-e^{-\theta})$. Minimality bounds the total expected change from below by $-o(T)$ in counts. Divide by $(1-e^{-2\theta})/2$ and then let $\theta\downarrow0$. This proves (21). It is an original-table sign constraint with a name correction. Under collapse its name correction is itself $o(T)$, a limitation that cannot be suppressed.


## 13. From a positive chance of collapse to simultaneous collapse of every mixture

This section gives a stronger inverse theorem in a different direction. Independent choices here can have arbitrary laws, including large atoms, deterministic coordinates or very diffuse supports. Each realization is an actual CRT word, not a model of independent positions. No claim about an individual exceptional start follows by assigning a diffuse prior to all starts.

### A retention lemma with no small-switch hypothesis

Fix $d,\epsilon>0$. Suppose a deterministic reference has $f\ge dT$. Choose independent phases at the primes, with probability at least $\epsilon$ of the reference phase at **each** prime. Even arbitrary compatible lifts chosen after seeing the phase vector are allowed. For every deterministic $\eta_T\downarrow0$,
$$
                         \Pr(f'\le \eta_T T)=o(1).                 \tag{22}
$$
This is uniform over the references and the laws. It is not necessary that the reference word itself have appreciable probability.

**Proof.** Condition in advance on one alternative at each prime drawn according to the conditional nonreference law, choosing any alternative when the switch probability is zero. The switch probabilities $v_q$ are deterministic and at most $1-\epsilon$. It is enough to prove the result uniformly for those alternatives. Use only the old radical $R_i$ and the new radical. There is a set $P$ of at least $dT/2$ rows with $R_i\ge T e^{-A}$ for a constant $A=A(d)$. Indeed names below $dT/4$ account for at most $dT/4$ different names. Discard a further $dT/4$ positions at most by the tight extra-power estimate. A new radical above $T e^{-B}$ on $M$ rows forces $f'\ge M/(1+e^B)$ by spacing.

First consider a subsequence with $\sum v_q/q$ bounded. Take $z\to\infty$ so slowly that $\log z=o(\log(1/\eta_T))$, with $z\le T^{1/3}$. On all but $o(T)$ rows the old log price through $z$ is at most $\tfrac12\log(1/\eta_T)$, by counting and Markov. On a fixed positive proportion of $P$ also the sum of $v_q$ over old hits is bounded by a constant $M_0$, since its parent mean is bounded. The probability of no old hit switching above $z$ on such a row is at least $e^{-M_0/\epsilon}$ by $-\log(1-v)\le v/\epsilon$. The fraction of successful rows concentrates by the independent resampling variance bound $O(\sum_{q>z}(1/q+1/T)^2)=o(1)$. On each, even total loss of the lower part leaves radical at least $Te^{-A}\sqrt{\eta_T}$. The resulting density is bounded below by a constant times $\sqrt{\eta_T}$ with probability tending to one, proving (22) on this subsequence.

It remains to handle $\sum v_q/q\to\infty$. Fix a sufficiently large constant $K=K(d)$ and take the shortest descending prime prefix through $y$ with $\sum_{q\ge y}v_q/q\ge K$. Then $y\to\infty$ and the sum is $K+o(1)$. On a uniform row the sum of $v_q$ over alternative hits in $[y,T^{1/3}]$ has mean at least $K-O(1)$ and variance at most $K+O(1)$, by the prime reciprocal estimate and CRT pair counting. Choose $K$ large enough that this sum exceeds $K/2$ off at most $dT/10$ rows. For sufficiently small fixed $b>0$ the old radical price through $y^b$ is at most $\tfrac12\log y$ off at most $dT/10$ rows, by Markov. The sum of $v_q$ over old hits above $y^b$ has mean at most $K+\log(1/b)+O(1)$, so outside another $dT/10$ rows it is at most a constant $M_1$. At least $dT/5$ original rows in $P$ pass all three tests.

At each such row insist on an alternative hit switching in the prefix and no old hit switching above $y^b$. These are disjoint sets of switches at the given row, so success has probability at least $(1-e^{-K/2})e^{-M_1/\epsilon}$. Success gives a new radical at least $T e^{-A}\sqrt y>T$. Again the count concentrates, now with variance for the fraction $O(\sum_{q>y^b}(1/q+1/T)^2)=o(1)$. This proves the divergent case. Every subsequence has a further subsequence of one of the two kinds. The proof by sequences gives the stated uniformity.

### An inverse theorem for the whole Cartesian product of observed phases

For clarity let $f_{\rm rad}$ count different radical names. If $f_{\rm rad}=o(T)$ then $f=o(T)$ for every choice of lifts. Indeed for fixed $B$, all but at most $(1+e^{2B}) f_{\rm rad}$ rows have radical below $Te^{-2B}$. Outside $O(T/B)+o(T)$ rows the extra log price is at most $B$. Count possible integers below $T e^{-B}$ and then let $B\to\infty$. This proof is uniform. The reverse inequality $f_{\rm rad}\le f$ is immediate.

Suppose a product law on phases has
$$
 \liminf_T\Pr(f\le\eta_T T)>0,\qquad\eta_T\to0.                     \tag{23}
$$
For each fixed $k$ take $k$ independent samples of the entire phase vector. Allow an adversary to see them and then pick at each prime any of the $k$ observed residues, and choose all lifts. Then
$$
       \max_{\text{all these simultaneous completions}} f/T
                       \ \longrightarrow 0\quad\text{in probability}.   \tag{24}
$$
In particular all admissible choices in a product of lists of uniformly bounded size must collapse if uniform independent sampling of those lists has even a positive limiting chance of collapse. For that last conclusion apply (22) directly to a putative expensive choice, with $\epsilon$ the reciprocal of the size bound.

For the general assertion use (23) for radicals. First the probability of any fixed positive radical density tends to zero. Otherwise, for every fixed $j$ sample $j$ words. With probability at least $1-(1-\xi)^j$ their list product contains a word of density at least $d$ along a subsequence, for some $\xi,d>0$. Conditional on the array, pick one entry uniformly and independently in each column. The selected word has the original product law unconditionally. On the event just described, (22) with retention $1/j$ makes its probability of radical density at most $\eta_T$ negligible. The proof of (22) used radical thresholds throughout and applies to the count of radicals itself. Taking $j$ large contradicts (23). Thus the radical density converges to zero in probability. Choose a new vanishing threshold at which its lower-tail probability tends to one. Repeat the column argument with the specified $k$ and a maximizing reference chosen after inspection. Now any positive probability of an expensive choice would contradict this probability tending to one. Use the uniform lift comparison to obtain (24).

Neither simultaneous agreement nor macroscopic overlap was assumed. In particular a procedure in which a hidden collection of individually rare high-prime options ruins the optimum whenever they are chosen together has to evade (24). The argument does not permit $k$ to grow at an arbitrary prescribed rate.

## 14. Collapse with independent phases forces a deterministic prediction at the gap scale

There is a sharper consequence even for arbitrarily large lists. The following inverse theorem needs no weighted agreement hypothesis (A). Write $\nu_q$ for the distribution of the phase at $q$, and $\widehat a_q$ for a most probable phase with ties resolved deterministically. Let $G_i=(L-\log R_i)_+$ as in §7.

Fix $u\to\infty$, $u=o(L)$, and $C<\infty$. Suppose with probability bounded below the sampled word satisfies simultaneously
$$
      f/T=o(1),\qquad T^{-1}\#\{i:G_i>Cu\}=o(1).                   \tag{25}
$$
The two little-oh tolerances here mean deterministic vanishing sequences on an event of probability at least a fixed positive number. Then for every fixed $\alpha>0$,
$$
 \boxed{\displaystyle
       \sum_{e^{\alpha u}<q<T}\frac{1-\max_a\nu_q(a)}{q}=o(1).}      \tag{26}
$$
This runs up to the very last prime. In particular independence is compatible with a positive chance of (25) only if the modes predict **all** these moving ranges in total reciprocal error.

**Proof.** Take two independent samples, both satisfying (25), an event of probability bounded below. By (24), except on a set of probability $o(1)$ **every** mixture of these two samples costs $o(T)$ labels. Both words are normalized. Indeed $\mathbb E_i\log R_i/L=1+O(1/L)$ for every word and the mean relative positive gap vanishes. Thus the normalized radical prices are uniformly integrable on each sequence of these words.

If (26) fails along a subsequence, the reciprocal mass of disagreements above $e^{\alpha u}$ is bounded below with probability tending to one. Its expectation is $\sum_q(1-\sum_a\nu_q(a)^2)/q$, over the stated range, at least the left side of (26), and the variance is $O(\sum_{q>e^{\alpha u}}q^{-2})=o(1)$. We can therefore select pairs of actual words satisfying all the preceding conditions including positive disagreement.

First suppose positive disagreement mass occurs above $T^\delta$ for some fixed $\delta>0$. Take a subfamily there of bounded positive reciprocal mass. Its hits on the second word occupy a fixed positive fraction of the parent. Their mean count is bounded below by interval counting, and the count is dominated by the uniformly integrable normalized radical price divided by $\delta$. On all but $o(T)$ rows the first radical is at least $Te^{-Cu}$. The count of old hits from the subfamily is at most a fixed $M$ off a set as small as desired by its bounded mean. On a fixed positive fraction of rows, keep all such old hits and insert at least one of the second hits. An independent fair mixture on the subfamily, retaining the first word elsewhere, does this on each eligible row with probability at least $2^{-M-1}$, since the two sets of hits are disjoint there. Every success gives a radical above $T$. The expected fraction is positive, contradicting the maximum over mixtures. Here no concentration of the mixture is necessary.

Otherwise a subpower cutoff $z$ captures a positive disagreement mass above $e^{\alpha u}$ by diagonal choice. Select a subfamily there with reciprocal mass tending to a constant $b>0$. On uniform rows the count of second hits converges to $\mathrm{Pois}(b)$ by CRT factorial moments of every fixed order, as $z=T^{o(1)}$ and the primes in the family tend to infinity. A fixed positive fraction have at least $m=\lfloor C/\alpha\rfloor+1$ second hits. Retain this fraction up to a factor two after discarding the bad first gaps and rows with too many first hits as before. Keeping all first hits and inserting $m$ specified second hits has probability at least $2^{-M-m}$. This again forces a positive density of radical overshoots in some actual mixture. This proves (26).

### When the gap scale also has a lower edge

Suppose in (25) the sampled words on the positive-probability event also obey
$$
 \lim_{\epsilon\downarrow0}\limsup_{T\to\infty}
        T^{-1}\#\{i:G_i<\epsilon u\}=0
$$
uniformly on the event. Then **the deterministic word of most probable phases itself collapses**, regardless of ties or lifts. Indeed (26) and Markov bound the fraction of different hits above $e^{\alpha u}$ by $o_{\Pr}(1)$ for each fixed $\alpha$, counting old and new residues and an $O(\pi(T)/T)$ rounding cost. The mean absolute radical log change below it is at most $2\alpha u+O(1)$ by interval counting. Thus the change is $o_{\Pr}(u)$ on uniform rows in the joint sampling. Intersect this good comparison with the positive-probability event and use the lower edge of the gap. The deterministic mode radical consequently has gap tending to infinity in row probability, implying collapse, also with powers. Conversely if the mode gap is bounded away from zero on this scale in the same sense and (26) holds, the same comparison gives collapse of the random word in probability. A strict upper edge transfers with any fixed positive enlargement of $C$.

Even without a specified gap scale, positive probability of **normalized** collapse implies (26) through every fixed-power band by diagonal choice of $u$. The result excludes a genuine stochastic mechanism with independent nonvanishing phase uncertainty on such a band. It allows the exceptional deterministic branch. A single counterexample, if it exists, is a product law with a point mass at every prime. There is no deduction of #461 from (26).


## 15. Removing normalization through the square root

The following argument makes the connection between the old quotient descent, full label cost and the product inverse theorem without invoking the bilinear inverse estimates. It also isolates the precise loss that would result from using the same proof above the square root.

Suppose two words have the property that **every** mixture picking either phase in each column has $o(T)$ distinct labels, uniformly over mixtures. Then
$$
 \sum_{\substack{T^\alpha<q\le\sqrt T\\ a_q^{(1)}\ne a_q^{(2)}}}1/q=o(1)
                        \qquad(0<\alpha<1/2\ \text{fixed}).        \tag{27}
$$
This assertion for the square root is also consistent with the menu packing result of XXXII. The proof here is elementary and self-contained. By (24) and the independent two-sample variance argument for (26), condition (23) alone implies
$$
 \sum_{T^\alpha<q\le\sqrt T}
       \frac{1-\max_a\nu_q(a)}q=o(1) .                              \tag{28}
$$
No preassigned common phases are needed. In particular this excludes positive-probability collapse for any independent laws with nonvanishing uncertainty there, however uneven the lists. All these statements treat asymptotic zero density, not an exponential bound on the probability of an individual exceptional table.

**Proof of (27).** Freeze all choices outside the indicated differing set $\mathcal Q$ at the first word. Use $x_q=\log_T q$. Suppose along a subsequence $\sum_{\mathcal Q}1/q\ge\eta>0$. Fix a sufficiently small $w>0$ with $w<\alpha/5$. Take $k=\lfloor 1/(2w)\rfloor-1$ and all products $D$ of $k$ distinct primes with prices in $[w(1-w),w]$. Set $Z_i=\#\{D:D\mid n+i\}$ using the frozen data and $z_0=\sum_D1/D$. For each fixed $w$ the last sum tends to a positive constant by prime Mertens and negligible diagonal mass. There are $O(T^{1/2-w})$ such products. Their prices lie between $1/2-3w$ and $1/2-w$.

For each fixed mixture let $V_i$ count the log price in base $T$ of its distinct prime hits through the square root. On rows with $Z_i>0$ we have $V_i\ge1/2-3w$. Furthermore
$$
 \mathbb E_i Z_i=z_0+o(1),\qquad
 \mathbb E_i Z_i V_i \ge (1-3w-o(1))z_0 .
$$
For each $D$, the hits of its own primes are compulsory. All other primes through $\sqrt T$ contribute $1/2-o(1)$ on average on that genuine grid, by counting since $T/D\ge T^{1/2+w}$. Removing the $k$ primes of $D$ from the reciprocal main term costs $o(1)$. On *every* mixture
$$
               \mathbb E_i Z_i(V_i-1)_+=o(1)
$$
uniformly for fixed $w$. Indeed $\mathbb E Z_i^{2+1/k}=O_w(1)$ by counting the hits of the underlying small primes up to order $2k+1$ with $(2k+1)w<1$, while $\mathbb E V_i^2=O(1)$ by pair counting through the square root. The excess occurs only at singleton positions, of density $o(1)$ uniformly, so Hölder applies. It follows that
$$
                    \mathbb E_i Z_i |V_i-1|\le (3w+o(1))z_0.
$$
Now toss fair independent coins at the differing primes in $\mathcal Q$. At a row with any hit from the first phases there, conditioning on all other coins leaves two values of $V_i$ separated by at least $\alpha$. Thus the expected absolute deviation from 1 on this row is at least $\alpha/2$. If $N_i$ counts those first hits, averaging gives
$$
            \mathbb E_i Z_i 1_{\{N_i>0\}}\le (6w/\alpha+o(1))z_0 .
$$
On the other hand $\mathbb E_i Z_i N_i\ge(\eta-o(1))z_0$ by the same $D$-grid counting. Since $\alpha N_i\le 1_{\{N_i>0\}}+(V_i^{(1)}-1)_+$, the left side is at least $(\alpha\eta-o(1))z_0$ by the excess bound for the first word. Taking $6w<\alpha^2\eta$ contradicts these two estimates. This order of limits avoids any assumption of uniform constants as $w$ goes to zero.

The use of the first word's **own** hits in the last step matters. Treating an unrelated query count merely by its ambient second moment need not preserve the small factor $z_0$. Above $\sqrt T$ the prices need not have uniformly bounded second moment. Normalization in §14 supplies the missing control in that setting. Even perfect determinism through every prime does not contradict the original problem.

## 16. Audit and remaining logical gap

* **Dependence on earlier rounds.** The quadratic assignment is existing machinery. Sections 2–6 use it for new questions on the unedited extremum or on its limits. Sections 7–15 give the arguments needed here, including the quotient counting and the price comparison. The simultaneous-selection corollary uses only the definition of normalization. The reduction from arbitrary collapse to existence of a normalized collapse can be checked in XXXV §1 by choosing the $D$ of §15, weighting one representative of each label by $Z_i(1+V_i)$ and using the same Hölder estimate. The representative of a parent label on $J_D$ stays on $J_D$, so the quotient distinct count is bounded by that representative count. Off the representatives the price through the square root after division, excluding primes of $D$, is at most $1-\log_T D$ and has mean $1/2+o(1)$ on the quotient. The lost price on representatives is $o(1)$ on a selected grid. Its relative positive deficit is $O(w)+o(1)$. Diagonal choice of $w$ gives normalization. None of the main inequalities assumes that an unchanged global minimizer is automatically normalized.
* **XXXV Theorem E.** The fixed-power warning is valid in its stated normalized setting. For a fixed finite family of distinct shifts, choose a subpower price unit dominating the original absolute error in row and giant-incidence probability. On each polynomial-length progression with step coprime to the tested primes, joint factorial moments for shift hits in a fixed positive fraction of this unit have negligible rounding and vanishing prime diagonals. Removing the bottom fraction costs that fraction in normalized first moment. The limiting independent Poisson sums have no atoms, giving the symmetric sign comparison and half density. The choice of the price unit and the incidence weighting are needed. There is no such conclusion for arbitrary shifts at a prescribed microscopic scale. Sections 9 and 12 work differently, by retaining which old copies share a switch. They do not assume that arbitrary new low phases are statistically independent of the reference.
* **Maximum-strength test.** Even (24) plus perfect phase concentration (26) allows a point mass on a deterministic collapsing word. Even optimal completion of the last band leaves the lower table, and (17a) shows that this band's full price range is $o(T)$. The transferable positive supply in (15) charges actual singleton outputs but can charge the same one for many different $d$. The missing upper bound is on this joint weighted sum on a single selected word. A bound strictly below $T$ by a fixed fraction on the family serving $1-o(1)$ of the rows would contradict (15). A bound on a single summand or a fixed collection of scales would not.
* **Status.** There are incompatibilities for specified classes and an obstruction to independent counterexample search. There is no derivation of an already forbidden structure from every collapse, no improved all-start lower bound for $f$ and no vanishing-density construction. Independent scrutiny of these proofs is still required.

### References and reproducibility

1. [Erdős Problems, #461](https://www.erdosproblems.com/461) and the [discussion](https://www.erdosproblems.com/forum/thread/461). The original question uses the strict prime cutoff.
2. Green and Ruzsa, [On the arithmetic Kakeya conjecture of Katz and Tao](https://arxiv.org/abs/1712.02108), §5. Adam McKenna, [upper-bound note](https://github.com/mysticflounder/erdos-461-gap/blob/main/notes/upper-bound.md), especially Lemma 4. The latter explicitly credits Pr_Huang and Green–Ruzsa. Its upper bound is stronger than the averaging comparison in §4.
3. [McKenna, Logarithmic gaps for distinct smooth components in short intervals](https://aixiv.online/abs/2612.11489) for related context. Its logarithmic gap estimates are not assumed here.
4. [Rising Sea XXXV, pinned text](https://github.com/RexHannes/Erdos-461-Proof-/blob/eefcabf4afc1c660a7a135fd542f43e97f2ccf6c/docs/SIGNED_ROW_CORRECTION_RS_XXXV.md). The accompanying archive includes the comparison copy and its finite checks. No numerical replay certifies a limiting theorem.

