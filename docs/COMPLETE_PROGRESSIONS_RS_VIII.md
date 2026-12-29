# Complete progressions with large least common multiples after deletions

**Erdős #461 · Rising Sea VIII · 30 December 2026**

This note gives a necessary condition for every collapse, at its original length and start. It uses neither a record hypothesis nor the moment or normalization arguments. The uniform linear bound remains open here.

For $n\ge0$, $t\ge3$ integers, $1\le i\le t$, put
$$
 s_i=\prod_{p<t}p^{v_p(n+i)},\qquad f=\#\{s_i\},\qquad
 Y=t/f,\qquad R=\log Y.
$$
Suppose $Y\to\infty$ at any rate. A direction $d$ supplies the **entire** progression $I_d=\{i:d\mid n+i\}$ in the interval. Write $\operatorname{rad}(d)$ for the product of its distinct prime factors. All logarithms are natural.

## 1. The conclusion

Fix $0<\alpha<1$, $0<c<\sqrt{2(1-\alpha)}$ and $0<\gamma<1-\alpha$. Set
$$
 X=Y^\alpha,\qquad B=\exp(\exp(c\sqrt R)),\qquad
 K=\lfloor Y^\gamma\rfloor,\qquad D=t/X .
$$
Among **all integers** $D/2<d\le D$, a subfamily $\mathcal D$ containing all but $o(D)$ satisfies the following properties together.

1. The union $U=\bigcup_{d\in\mathcal D}I_d$ contains at most $t/Y$ positions. Every member is a singleton and retains a squarefree product exceeding $tB$.
2. At **each** $i\in U$, let $\mathcal D_i=\{d\in\mathcal D:i\in I_d\}$. For **every** subset $E\subseteq\mathcal D_i$ of size at most $K$,
$$
 L_i(E)=\operatorname{lcm}_{d\in\mathcal D_i\setminus E}\operatorname{rad}(d)>tB . \tag{1}
$$
Use 1 for an empty lcm. This is an assertion about the other retained directions themselves. It cannot be supplied by an unrelated prime, or a large prime power placed on that row. In particular every occupied position has degree greater than $K$.
3. On each retained progression, at all but $o(X)$ of its $h$ slots, where $X\le h\le 2X+1$, there are pairwise coprime supplementary products larger than $B^{1-o(1)}$ made of primes above $2X$. They can be obtained even after the deletions in (1), with $d$ itself among the deletions. The exceptional-slot bound is uniform over the retained progressions.

For example take $\alpha=1/4$, $c=1$ and $\gamma=2/3$. Then nearly all directions in the displayed interval survive **with every slot kept**, and each occupied position still carries the required lcm after any $\lfloor Y^{2/3}\rfloor$ incident directions are removed. The directions may have many prime factors and all are specified by the same genuine start.

The union, the least common multiples and the complete progressions in this assertion are simultaneous. The quantitative margin in the theorem concerns $R=\log(t/f)$ itself. Choosing an unrelated slowly growing parameter in a dense example is insufficient.

## 2. How many ordinary divisors can fit under one cap?

Choose a fixed $c'$ strictly between $c$ and $\sqrt{2(1-\alpha)}$. Write
$$
 J=c'\sqrt R,\qquad B'=\exp(e^J),\qquad
 j(p)=\lfloor\log\log p\rfloor,\qquad
 W(d)=\sum_{\substack{p\mid d\\p\le B'}}(J-j(p)).
$$
The sum is over distinct primes. In particular $j(2)=-1$. Outside $o(D)$ exceptions in the direction interval we have
$$
 W(d)\le J^2/2+o(J^2),\qquad
 \#\{p\mid d:p\le B'\}\le J\log J,\qquad
 d/\operatorname{rad}(d)\le e^J . \tag{2}
$$
Here all the error bounds can be chosen uniformly. Call these directions regular.

For the first inequality use the uniform measure on integers up to $\lfloor D\rfloor$. For nonnegative multiplicative weights obtained by expanding products of $1+a_p1_{p\mid d}$ with $a_p\ge0$, every squarefree modulus $q$ has probability at most $1/q$. Thus for $b=J^{-3/2}$,
$$
 \log\mathbb E e^{bW}\le
 b\sum_{p\le B'}\frac{J-j(p)}p+
 O\left(b^2\sum_{p\le B'}\frac{(J-j(p))^2}p\right)
 \le b(J^2/2+O(J))+O(b^2J^3).
$$
The first sum follows by integrating $\sum_{p\le\exp(e^v)}1/p=v+O(1)$ from $0$ to $J$, with the bounded initial range and the rounding of $j(p)$ adding $O(J)$. The second follows from the same reciprocal estimate. A threshold $J^2/2+J^{7/4}$ therefore loses $o(1)$ by Markov. The count of the indicated prime divisors has mean $\le J+O(1)$. The logarithm of the last ratio in (2) has mean at most $\sum_p(\log p)/(p(p-1))<\infty$. Markov proves both remaining claims. Passing to the top half interval costs a bounded factor. This proof permits $B'>D$.

**Packing bound.** For any squarefree integer $S\le tB$, the number of regular directions $d$ such that $\operatorname{rad}(d)\mid S$ is at most
$$
 \exp(J^2/2+o(J^2)) . \tag{3}
$$
The error is independent of $S$.

Indeed for any such $d$,
$$
 S/\operatorname{rad}(d)\le 2XB e^J<B'
$$
eventually. Every prime of $S$ above $B'$ must be retained. In bin $j$ with $-1\le j\le\lfloor J\rfloor$ and prime restricted to $p\le B'$, the number $N_j$ of available primes in $S$ is at most
$$
 J\log J+ e^{J-j}.
$$
At most $J\log J$ were retained and each omitted one costs $\log p\ge e^j$ from the log budget $e^J$. If there is no such direction the bound is vacuous.

Encode a possible radical by its retained counts $k_j$ and choices of $k_j$ primes in each bin. The vector costs $O(J\log J)$ natural log units. Given the vector, the logarithm of the number of possible choices is at most
$$
 \sum_j k_j\log(1+N_j)
 \le W(d)+O(J(\log J)^2)\le J^2/2+o(J^2).
$$
Finally encode $d/\operatorname{rad}(d)$ at cost at most $J+O(1)$. This proves (3). The coefficient $1/2$ comes from the area under the line $J-v$ on $[0,J]$. Bounding the number of arbitrary divisors of the cofactor instead would lose this estimate.

## 3. Deleting whole directions

First remove the irregular directions. For each distinct full label $s_i\le t$ remove every remaining direction dividing it. By (3), with $S=\operatorname{rad}(s_i)$, this removes at most $f\exp(J^2/2+o(J^2))$ directions. A retained direction has no slot on such a label since $d<t$ and $d\mid n+i$ implies $d\mid s_i$. Every remaining occupied row has $s_i>t$ and is a singleton, so there are at most $f$ of them.

While a nonempty row violates (1), choose a witnessing deletion set $E$. Remove **all** current directions on that row from the entire family. There are at most $K+\exp(J^2/2+o(J^2))$ of them by (3) applied to the lcm after the proposed deletions. No row processed once can be processed again. This procedure accounts for every further violation it causes elsewhere. The total number removed after the regularity step is at most
$$
 f\left(K+2\exp(J^2/2+o(J^2))\right)
 \le t\exp\left((-1+\max(\gamma,c'^2/2)+o(1))R\right)=o(D).
$$
The surviving family has (1) simultaneously. Since $L_i(E)\mid\operatorname{rad}(s_i)$, it has the asserted squarefree size. There is no truncation of any surviving progression. The incidence sum $\sum_{d\in\mathcal D}|I_d|=(\log 2+o(1))t$ follows from the harmonic sum, the $o(D)$ lost directions each costing at most $2X+1$, and rounding $O(D)=o(t)$.

## 4. Supplementary factors on the same progression

Fix $d\in\mathcal D$, write $h=|I_d|=t/d+O(1)$, and let $q_i=(n+i)/d$ on this progression. These are consecutive integers. For any allowed choices of $E_i$ let
$$
 Q_i=\frac{L_i(E_i)}{\gcd(L_i(E_i),d)}.
$$
Then $Q_i\mid q_i$ and $Q_i>tB/d\ge XB$. Its small-prime log cost is bounded by $\sum_{p\le2X,\ p\mid q_i}\log p$. Summing the latter over $i\in I_d$ costs $O(h\log X+X)$ by the count $h/p+1$ and the elementary prime estimates. This applies uniformly regardless of $E_i$. On all but $o(h)$ rows the cost is at most $\sqrt{(\log B)\log(2X)}=o(\log B)$. Remove those small prime factors from each $Q_i$ at the other rows. The remaining squarefree products exceed $B^{1-o(1)}$. No prime above $2X$ can divide two of the $q_i$, since their differences are at most $h-1<2X$. This proves assertion 3.

## 5. What the packing estimate cannot decide

For the isolated counting step (3), the leading constant cannot be reduced using just the three regularity tests (2) and an lcm budget of this order. Here is a local example. Use a large independent parameter $H$ and bins $\lceil2\log H\rceil\le j\le\lfloor H\rfloor-2$. In each such bin take $\max(1,\lfloor e^{H-j}/(10H)\rfloor)$ distinct primes with $\log p\in[e^j,2e^j]$. Enough exist by the prime number theorem. Form $S$ as their squarefree product. Its logarithm is $O(e^H)$ by summing over the bins including the rounded terms. Select one prime per bin to form an integer $d$. The number of choices has logarithm $H^2/2+o(H^2)$ by summing $H-j-O(\log H)$ over the bins where this is positive. Every such $d$ has $W(d)\le H^2/2+O(H)$ with $J=H$, satisfies the other tests (2), and divides $S$. Sorting by dyadic size loses at most a factor $O(e^H)$ because $\log S=O(e^H)$. This costs only $O(H)$ on the logarithmic scale. This example tests the leading exponent of the local argument, with a log budget $O(e^H)$. It does not give a common start with a small value of $f$ or a dense set of directions.

The global restrictions include $\gcd(L_i(\varnothing),L_j(\varnothing))\mid |i-j|$ for distinct rows, and $n\equiv-i\pmod{L_i(\varnothing)}$ simultaneously. A possible sufficient next step is to bound the cardinality of the union of the complete progressions under (1) using these restrictions. Any lower bound greater than $t/Y$ for one admissible fixed triple of parameters would contradict collapse. A mere assertion of linear total incidence is already accounted for in §3.

## 6. Many pairs with the exact prescribed gcd

One can extract an additional structure **inside** the complete progressions. Fix a sufficiently large absolute $u$ and put $z=X^{1/u}$. On $I_d$ keep the marks whose quotient $q_i=(n+i)/d$ has no prime divisor at most $z$. The number retained on each progression is $\gg X/\log X$. This follows from the [fundamental lemma of sieve theory, Theorem 1.4.2](https://dms.umontreal.ca/~andrew/PDF/Book.To1.4.pdf#page=42) at modulus 1 on the consecutive quotients of length $h\ge X$. The sieving primes are at most $h^{1/u}$. The relative error can be made less than one half by fixing $u$ sufficiently large, the additive error $O(h^{3/4+o(1)})$ is negligible, and Mertens gives the asserted size. This is the only extra sieve input here.

Divide each progression in quotient order into successive blocks of $\lfloor z\rfloor$ slots, allowing an incomplete last block. The total number of blocks is $O(t/z)$. In any one block distinct kept marks $i,j$ satisfy
$$
 \gcd(n+i,n+j)=d
$$
since any common prime in their quotients would divide a difference less than $z$. Thus different blocks have at most one common vertex. In particular an unordered pair is never used twice.

The following simultaneous extraction is useful. Take any fixed $0<\nu<1$. Repeatedly remove all the remaining incidences of a nonempty block with less than $\eta z/\log X$ marks or of a nonempty row with fewer than $Y^\nu$ blocks. Each block is removed at most once so its total loss over all blocks is $O(\eta t/\log X)$. Each row is removed at most once and the total row loss is bounded by $(t/Y)Y^\nu=o(t/\log X)$. Taking $\eta>0$ sufficiently small leaves $\gg t/\log X$ incidences. Every surviving block has at least $\eta z/\log X$ rows and every surviving row is in at least $Y^\nu$ blocks. This second extraction concerns marked subsets. The original family in §1 still has its complete progressions.

In particular the graph on $U$ joining pairs in these blocks has at least a constant times $tz/(\log X)^2$ **distinct edges**, and its edges are partitioned into complete graphs with a known arithmetic gcd on each. The gcd at a pair is determined by the endpoints themselves. The same direction can label several disjoint blocks. This excludes explanations in which the entire count comes from reusing the same pairs. The crude pair capacity $|U|^2/2$ can still be much larger.

## 7. A finite obstruction to purely local pruning

Take $t=2000$ and $n=238303558960491192332222012$. For each $a\in\{0,2,6\}$ and $b\in\{829,859,883\}$ use the prime $d=b-a$. These nine distinct directions have exactly the slots $500+a,500+b$. This can also be realized by prescribing $n\equiv-500-a\pmod{b-a}$ for the nine primes. They give the complete bipartite graph with three vertices in each part. Each row still has a squarefree lcm above $4000$ after any one direction is removed there. The checker starts with the entire integer interval $500<d\le1000$, deletes as in §3 with the rescaled values $B=2,K=1$ and retains exactly those nine directions. No asymptotic regularity filter is imposed in this finite experiment.

This is a nonempty control for the deletion procedure. It is sparse in the direction interval and says nothing about collapse. The difficult extra condition in §1 is that **almost every integer direction** survives, across every eligible choice of the parameters.
