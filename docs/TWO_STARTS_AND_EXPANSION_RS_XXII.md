# Erdős #461 · Rising Sea XXII

## Two integer starts, one missing prime count, and prediction from a distance

31 December 2026 · PR_Huang research series · Manuscript for independent review

Let $T\ge 3$ and $n\ge0$ be integers. Write
$$
 S_n(i)=\prod_{p<T}p^{v_p(n+i)},\quad 1\le i\le T,\qquad
 f(n,T)=|\{S_n(i):1\le i\le T\}|.
$$
Throughout, $p$ denotes a prime. The [original problem](https://www.erdosproblems.com/461) asks for a positive uniform lower bound for $f(n,T)/T$. This work leaves that question open. All logarithms without subscripts are natural. Put $L=\log T$ and $\ell=\log L$.

### 1. The quantifier that matters

Call $a=(a_i)_{1\le i\le T}$ a table, $F_s=\{i:a_i=s\}$, $m_s=|F_s|$, $f=|\{s:m_s>0\}|$. Suppose for every attained name $s$ there is some $n_s$ with
$$
        F_s=\{1\le i\le T:S_{n_s}(i)=s\}.                           \tag{1}
$$
This requires every occurrence and every absence of the name to be correct. The original problem requires one $n$ to work simultaneously for every name.

In the [XXI experiment](https://github.com/RexHannes/Erdos-461-Proof-/blob/0cd4c46a10e0d18d02d395e89f4c92e8e130e06f/docs/REPEAT_PREDICTION_RS_XXI.md), draw a uniform row, then a uniform different row in the same fibre. The decoder sees the whole table and only the distance $h$ between the two sampled rows. At singletons the experiment reports a flag and scores it as a success. Let $P_1$ be the optimal success and $B_2$ the probability of guessing correctly by one independent posterior redraw. Use $r_{s,h}$ for the number of unordered pairs with name $s$ and positive distance $h$. The joint mass away from the flag is
$$
 p_{s,h}=\frac{2r_{s,h}}{T(m_s-1)},\qquad
 P_1=\Pr(\mathrm{flag})+\sum_{0<h<T}\max_s p_{s,h},\qquad
 P_1^2\le B_2\le P_1 .                                             \tag{2}
$$
Use zero for an empty maximum and omit singleton names in the sum. The inequalities follow by conditioning and Jensen. The experiment samples rows before partners.

**Theorem 1 (two starts suffice in (1)).** For all sufficiently large $T$ there are two actual nonnegative integer starts $n_1,n_2$ and a table satisfying (1) with $n_s\in\{n_1,n_2\}$ such that
$$
 \frac{f}{T}\ll\frac{\ell^3}{L},\qquad
 \frac{f(n_1,T)}T,\ \frac{f(n_2,T)}T\longrightarrow\frac12,\qquad
 P_1,\ B_2\longrightarrow0.                                       \tag{3}
$$
All three tables are normalized in the sense that the log label at a uniform row divided by $L$ tends to one in probability. Each start supplies asymptotically half the rows. Even one bit **per name** for choosing the witness start has significant consequences. Proving that two starts are necessary without extra hypotheses would solve the problem.

Here is a reverse theorem. Say that a start $n_j$ admits an affine reference when there exist coprime integers $A_j,B_j$ with
$$
 1\le B_j\le T^{o(1)},\quad |A_j|\le T^{1+o(1)},\quad
 \sum_{\substack{T^\epsilon<p<T\\p\nmid B_jn_j-A_j}}\frac1p=o(1)
                    \quad\text{for every fixed }\epsilon>0.          \tag{4}
$$
The starts in (3) both satisfy (4). All data, including the fractions, may vary with $T$.

**Theorem 2 (two references and one marginal test).** Suppose (4) holds for $j=1,2$. A selector can choose either of the two names **separately on each row**, after inspecting the entire pair of tables. If $f/T\to0$ then, for **each** $j$, there is a set $\mathcal P_j$ of primes with
$$
 \min\mathcal P_j\to\infty,\quad \max\mathcal P_j=T^{o(1)},\quad
 \sum_{p\in\mathcal P_j}1/p=1+o(1),\qquad
 \sum_{p\in\mathcal P_j}
       \left(\frac1p-\frac{\#\{i:p\mid a_i\}}{T}\right)\ge c>0        \tag{5}
$$
for an absolute $c$. If arbitrary positive numbers are assigned to an additional $o(T)$ rows, the conclusion still holds when counting hits only on the remaining rows, divided by $T$. If the entire table is genuine, the same conclusion persists on counting all rows, contradicting exact progression counts. In particular a genuine collapse cannot even be approximated in row probability by two such starts.

For each reference separately choose by (4) a cutoff $z_j=T^{o(1)}$ tending to infinity, at least $B_j$, with unmatched reciprocal mass $o(1)$ above it. Take for the test set the largest primes through $z_j$ where $p\nmid B_j$ and $p\nmid B_jn_j-A_j$ until reciprocal mass one has been reached. Thus the set uses data of **one** reference and can be fixed before inspecting the selector or the other reference. If this set cannot be formed, the proof already rules out collapse. For exact two-choice tables, having only the lower counts $\#\{i:p\mid a_i\}\ge\lfloor T/p\rfloor$ at all primes rules out collapse under (4). By subsequences $\liminf f/T>0$ under these hypotheses.

The compatibility companion constructs tables with exact counts at every prime power when more starts are allowed. Thus both the number of starts and their arithmetic relation matter.

### 2. Two elementary comparisons

**Low primes.** For a fixed finite number of primitive integer linear forms, examine their valuation vectors at a uniform row through $z=T^{o(1)}$, $z\to\infty$. A form whose slope is zero modulo $p$ and constant term is a unit has valuation zero there. Apart from possible zero rows, the joint law is within $o(1)$ in total variation of the model with an independent uniform $p$-adic row at each $p$, shared by all forms at that $p$.

Here is a quantitative version used in §3. For $z=\exp(L/(10^6\ell))$ and at most four forms the error is $O(L^{-5})$. Discard valuations with hit power $p^a>z^2$ at their first such power. Their total probability in both models is $O(1/z+z/T)$ by counting. A hit means some form is divisible by $p$. Let $r=\lceil1000\ell\rceil$. The chance of at least $r$ distinct hit primes is bounded by
$$
       (4\ell+O(1))^r/r!+(4z)^r/T
$$
by expanding the factorial moment and using CRT. For fewer hits prescribe exact valuations at those primes and use the two consecutive Bonferroni truncations at orders $r,r+1$ on the other primes. For each prescription the independent error is at most its probability times $(4\ell+O(1))^{r+1}/(r+1)!$. At a hit prime every valuation vector can be specified using residues through the first power above $z^2$, at most $z^3$ choices including all vectors. At a sieve prime use at most four choices. Even summing absolute rounding errors over the sets and all residue choices costs $O((5z)^{6r+8}/T)$, negligible. This proves the estimate.

For general subpower $z$ fix a large prime cutoff $P$ and a large valuation depth there. Below $P$ deeper valuations have arbitrarily small total probability. Record only first powers above $P$ as squares cost $O(1/P+z/T)$. The product of hit primes is $\le T^{1/4}$ off $o(1)$ probability by the expectation of its logarithm. Prescribe the hit pattern subject to this bound, an individual progression for each combined choice of hit roots. On its residual interval of length $\gg T^{3/4}$ with constant depending on the initial cutoffs, apply the relative sieve for avoiding the other roots through $z$. To recall the proof, group primes by
$2^{-j-1}\log z<\log p\le2^{-j}\log z$. The total root mass in a group is bounded in terms of the number $b$ of forms, so each independent avoidance product above $P>2b$ is bounded below. Multiply the even Bonferroni bounds of orders $2(R+j)$ in all groups. Telescoping bounds the upper excess by replacing one factor at a time by its next elementary symmetric sum. In the independent model the total relative error is
$O_b(\sum_{j\ge0} C_b^{2(R+j)+1}/(2(R+j)+1)!)=o(1)$
as $R\to\infty$. Choose $R$ slowly enough that all moduli are $\le z^{4R+8}\le T^{1/4}$. Rounding is negligible by $\sum_{m\le X} b^{\omega(m)}\ll_b X(1+\log X)^b$, with at most $O(1+\log\log z)$ expansions. Thus the comparison is uniform relative to each retained independent probability. Sum and then remove the initial cutoffs.

**Upper sieve.** We record a growing-dimension proof since it is also needed in §6. On an interval of length $H$ set $D=\log H$. At each selected prime $p\le z=H^{1/(1000 b)}$ forbid $b$ distinct classes, with $p>2b$ and $1\le b\le 3+2\log D$. Then the surviving count is
$$
       \ll H\prod_{p\ \mathrm{selected}}(1-b/p)+O(H^{3/10}).         \tag{6}
$$
On the squarefree products of selected primes put $g(p)=b/p$, $v(p)=g(p)/(1-g(p))$, using multiplicative extension, $U=H^{1/20}$ and $G=\sum_{d\le U}v(d)$. In the full product measure with hit probabilities $g(p)$ the expected log product is at most $D/1000+O(b)$ by Mertens. Markov gives $G\ge\frac12\prod(1-g(p))^{-1}$. Choose weights by upper-divisibility inversion from
$$
    \sum_{\substack{d\le U\\ l\mid d}}\lambda_d g(d)=\mu(l)v(l)/G .
$$
Then $\lambda_1=1$ and $|\lambda_d|\le1/g(d)\le d$ by inversion and absolute summation. Square the sum of the weights on products of hit primes. Every survivor contributes one. The main term is $H/G$ by $1/g((d,e))=\sum_{l\mid(d,e)}1/v(l)$ and the defining equations. Rounding costs at most $O(U^6)$ since each pair of moduli contributes at most $de$ root choices with weights bounded by $de$. This gives (6). We use $\omega$ for the count of distinct prime factors and $\mu$ for the Möbius function.

### 3. Complementary choices with disjoint names

Put $z=\exp(L/(10^6\ell))$ and
$$
 \mathcal Q=\{p\le z:p\equiv 1\bmod 3\},\qquad
 F_i=3(\lceil T/3\rceil+i)+1,\quad G_i=3(A+i)+2,\qquad \lceil T/3\rceil\le A\le T/2.
$$
We will choose $A$. Write $q(x)$ for the full $\mathcal Q$-part of $x$, and $c(x)$ for $x$ stripped of its $\mathcal Q$-part and its 3-part. For $p<T$, $p\ne3$, choose $3n_1$ congruent to $F_0$ off $\mathcal Q$ and to $G_0$ on $\mathcal Q$, and make the opposite choices for $3n_2$. Use powers strictly above $14T$. At 3 put both starts congruent to zero to the same depth. All prescriptions are simultaneous by CRT. We will adjust a small number of the first start's top primes in §4.

Call the $F$ side good if $c(S_{n_1}(i))>T^{1/2}$ and the $G$ side good if $c(S_{n_2}(i))>T^{1/2}$ before any adjustment. In fact, if $F_i$ has a prime $\ge T$, its available part after removing that prime is $\le 14$. Otherwise the first core is exactly $F_i/q(F_i)$, which is 1 modulo 3. Likewise the second good core is $G_i/q(G_i)$, which is 2 modulo 3. On the respective good sides we have
$$
      S_{n_1}(i)=3^{v_3(i)} F_i e^{W_i},\qquad
      S_{n_2}(i)=3^{v_3(i)} G_i e^{-W_i},\qquad
      W_i=\log q(G_i)-\log q(F_i).                                 \tag{7}
$$
In particular two good names cannot both be $\le T$ at a row. The residues of the stripped cores prevent **any** equality of good names across sides, even at different rows.

There are $O(T/L)$ bad rows per side uniformly in $A$. Indeed the underlying number is either a prime $\ge T$ times a factor at most 14, or has $q(x)>T^{1/2}$. The latter alternative costs $O(T L^{-10})$ even on all $x\le14T$. To see this put $\sigma=1/\log z$ and expand $q(x)^\sigma$ as a sum of nonnegative divisor weights on $\mathcal Q$-numbers, using increments $p^{j\sigma}-p^{(j-1)\sigma}$. The mean is at most
$$
 \prod_{p\in\mathcal Q}\frac{1-1/p}{1-p^{\sigma-1}}\ll 1
$$
by $\sum_{p\le z}(\log p)/p\ll\log z$, and Markov suffices.

We will also require
$$
 \sum_{\substack{p\in\mathcal Q\\p\mid G_0-F_0}}\frac1p\le C_0          \tag{8}
$$
for a large fixed constant. This holds for at least nine tenths of the choices of $A$ by the mean bound $\sum_{p\le z}(1/p^2+1/(Tp))\ll1$. In particular the reciprocal mass of active primes, those not dividing this difference, tends to infinity.

On the independent model in §2, $W$ is symmetric by swapping the two roots locally. For $b\ge1$ we have
$$
           \Pr(|W|\le b)\ll_{C_0}\frac{(1+b)(1+\log\log z)}{\log z}.
                                                                    \tag{9}
$$
For proof group active primes by $u<\log p\le 2u$ with $u$ running down dyadically from $(\log z)/2$ to a fixed constant. If the largest active prime with a hit is in this group, the probability of no larger-group hits is $\ll_{C_0}u/\log z$ by (8) and Mertens' theorem in the progression $1\bmod3$. A hit of valuation at least two in the group costs $O(e^{-u})$. For a first-power hit at $p$, the sum on primes through the group with this prime removed must be in an interval of length $2b$ about $\log p$ or $-\log p$. Its law is dominated by twice the law including that prime, since its no-hit probability is $1-2/p\ge1/2$. Summing the probability $1/p$ over primes with log in such an interval costs $O((1+b)/u)$ by the prime upper bound in unit log bins. Multiply by the no-larger-group probability and sum. Absence of hits above the fixed bottom range costs $O_{C_0}(1/\log z)$. This proves (9).

The quantitative transfer in §2 applies. Outside $O(T\ell^3/L)$ rows we can require both sides good, $3^{v_3(i)}\le L^2$ and $|W_i|>6\ell$. Thus one name is $\le T/L^2$ and the other exceeds $T$. Each side wins the smaller name on a fraction $1/2+o(1)$. Also $W_i=o_{\Pr}(L)$ by the mean log of the two small parts. This gives normalization. To turn these facts into complete fibres we must still resolve all bad rows.

### 4. Completing every fibre with only two starts

Let $\mathcal R$ be the primes in $(T/2,T)$, of size $\asymp T/L$. Call a prime of $\mathcal R$ unsafe for reassignment when some original $F$ hit at that prime is a bad $G$ row. The total number of original $F$ hits there is $O(T/L)$. At any fixed row the probability over $A$ of a bad $G$ row is $O(1/L)$ by the integer count in §3. The expected number of unsafe primes and the expected number of rows bad on both sides are therefore both $O(T/L^2)$. Choose $A$ satisfying (8) with both counts $O(T/L^2)$ by Markov.

For every double-bad row $i$, allocate **one** fresh safe prime $r$ of $\mathcal R$. For the first power $r^a>14T$ set $n_1\equiv r^a-i\pmod{r^{a+1}}$ instead of the original choice. In particular $r^2\mid n_1+i$. Require all other positions in that new class to be good on the $G$ side. There are enough choices even in the worst case. The other possible positions are $i\pm r$ in the interval. If $G_{i\pm r}$ is bad due to a large $\mathcal Q$-part this excludes $O(TL^{-10})$ primes by injectivity for each sign. Otherwise
$$
                G_i\pm 3r=a p,\qquad 1\le a\le14,\quad p\ge T.
$$
Both $r$ and $p$ are prime. Sieve $r$ through $T^{1/2000}$ outside prime divisors of $6aG_i$ using (6) with two forbidden classes. By Mertens the count is $O(T(1+\ell)^2/L^2)$ for each sign and $a$. Indeed the product of $(1-1/q)^{-1}$ on omitted primes $q$ is $O(1+\ell)$ by taking those through $L^2$ first and using the size of $6aG_i$ for the others. This excludes $o(|\mathcal R|)$ choices. Used primes and unsafe ones together remove only $O(T/L^2)$ more. The allocation succeeds greedily.

Write $\mathcal A$ for the allocated primes. Use the final starts from now on. Call a name on the first side eligible if
$$
             c(s)>T^{1/2}\quad\text{and}\quad r\nmid s\ (r\in\mathcal A).
$$
Every eligible first name still satisfies (7). If an original allocated hit has disappeared and there is no new allocated hit, the remaining core is at most $14T/r\le28$. Thus a name passing the test is unchanged at its row. Second-side eligibility means $c(s)>T^{1/2}$. All rows except possibly double-bad rows now have at least one eligible name. Indeed on a bad $G$ row that was originally good for $F$, neither deleting an old hit nor creating a new one is allowed by our choice of primes.

Select every eligible name at most $T$ in both tables, with its entire fibre. This is consistent by (7) and the core residues. On every still uncovered row with an eligible name, pick the smallest eligible name, necessarily larger than $T$ and thus a singleton in its own table. On double-bad rows use the assigned first name. Its core is divisible by the square of the allocated prime and exceeds $T^2/4$, so it cannot equal any eligible name in either table, and it too is a singleton. The procedure proves (1) exactly.

At most $O(T/L^2)$ rows are affected by the change, since each reassigned prime has at most two old and two new hits. Except on the previously bounded exceptional population, every selected name is at most $T/L^2$. The two actual tables each have $(1/2+o(1))T$ singletons above $T$ and at most $T/L^2+o(T)$ other names. This proves (3) except for the probability assertion, supplied by §6. The final starts satisfy (4) with respective references $F_0/3,G_0/3$, since $\sum_{r\in\mathcal A}1/r=o(1)$.

**Why the repair is needed.** Discarding $o(T)$ rows at the outset would have proved a different claim. An unassigned row cannot generally be assigned its original zero-start name, since that name may already have an assigned witness elsewhere. Here the tests for assigning a short name are tests on the name itself. Every other assignment has a singleton certificate.

### 5. Why one aggregate test detects any such two-way choice

We prove Theorem 2. Let the assigned domains be $J_1,J_2$, disjoint except that ties have been resolved, with $o(T)$ possible unassigned rows. Let $I$ denote a uniform row. On $J_j$, $S_{n_j}(I)/T$ tends to zero in the sense that for any fixed $\eta>0$ the event of exceeding $\eta$ has unconditional probability $o(1)$. Indeed each name $\ge\eta T$ has at most $1+1/\eta$ occurrences in that table by spacing. There are at most $f$ selected names. Put $F_{j,i}=A_j+B_j i$. Since $|F_{j,i}|<\eta T$ on at most $2\eta T+1$ rows, the log ratio $\log(S_{n_j}(I)/|F_{j,I}|)$ escapes to $-\infty$ on $J_j$. Omit possible zero rows.

Use $z=\max(z_1,z_2)$ for the comparison, so both unmatched tails are $o(1)$. The log of the radical of $F_{j,I}$ below $T$ has mean $L+o(L)$ by progression counting and $\log B_j=o(L)$, and is bounded above by $L+o(L)$. Hence it divided by $L$ tends to one in probability. A prime $\ge T$ in $F_{j,I}$ is negligible, since it would leave a radical below $T$ of size $T^{o(1)}$. Disagreements and squares above $z$ and below $T$ cost $o(1)$ by counting. The logs beyond the first powers below $z$ are tight for both forms. Indeed discard squares above any large fixed prime, then bound the valuations of the finitely many remaining primes, using a union bound on their progressions. Thus, off a vanishing event,
$$
 \log(S_{n_j}(I)/|F_{j,I}|)=Z_j+G_j+O_{\Pr}(1),\qquad G_j\ge0,
$$
where $G_j$ accounts for the first powers dividing $B_j$ on the integer side and
$$
 Z_j=\sum_{p\in\mathcal M_j}(\log p)
   \big(\mathbf1_{p\mid n_j+I}-\mathbf1_{p\mid F_{j,I}}\big),\qquad
 \mathcal M_j=\{p\le z:p\nmid B_j,\ p\nmid B_j n_j-A_j\}.
$$
In particular $Z_j$ escapes to $-\infty$ on $J_j$.

Under the independent law of §2, $Z_j$ is symmetric, each increment taking the signs $\pm1$ with probability $1/p$ each, before multiplying by $\log p$. Consequently $\Pr(J_j)\le 1/2+o(1)$ and coverage forces equality on both sides. For either $j$,
$$
    \Pr(J_j\ \triangle\ \{Z_j<0\})=o(1),\qquad
    \Pr(|Z_j|\le C)=o(1)\quad\text{for every fixed }C.              \tag{10}
$$
For the second assertion use $\Pr(Z_j<-C)\ge1/2-o(1)$ and symmetry. Thus $\sum_{p\in\mathcal M_j}1/p\to\infty$. Otherwise the event of zero increments at all odd primes has model probability bounded below and the contribution of 2 is bounded. The sets in (5) can now be formed as specified, using the respective cutoffs $z_j$, since the additional mass up to $z$ is $o(1)$. Their least primes tend to infinity by divergence of the active mass and boundedness on each fixed initial segment.

Fix a test set $\mathcal P=\mathcal P_1\cap[2,z]$ and $\lambda=\sum_{p\in\mathcal P}1/p$. Write $N_j=\sum_{p\in\mathcal P}\mathbf1_{p\mid n_j+I}$. Both $N_j$ have bounded second moments on the real interval by CRT since $z^2=T^{o(1)}$. Hence by (10) the mean selected hit count equals
$$
      \sum_{j=1,2}\mathbb E\big[N_j\mathbf1_{Z_j<0}\big]+o(1)          \tag{11}
$$
with expectations in the independent law. Cauchy controls replacing the domains and truncation of the counts allows total variation transfer. No independence of the selector from any prime is assumed.

For the second reference, conditional on a hit of any given $p\in\mathcal P$, its own sign sum either has the unchanged symmetric law or has a positive increment plus a symmetric remainder. Its probability of being negative is at most half. For the first reference the conditional probability is
$$
 \Pr(Z_1^{(p)}<-\log p)=
      \tfrac12\big(1-\Pr(|Z_1^{(p)}|\le\log p)\big),                 \tag{12}
$$
where the superscript means deleting that prime. There is an absolute positive lower bound on the probability subtracted here. To see this take a fixed sufficiently small $\delta>0$. The other active primes larger than $p^\delta$ have mass at most $1+\log(1/\delta)+o(1)$, since above $p$ we pay at most the top unit of mass plus $o(1)$ from above the individual cutoff. Their increments vanish simultaneously with probability bounded below, by independence and $\min\mathcal P\to\infty$. Independently, the expected absolute sum through $p^\delta$ is at most $2\delta\log p+O(1)$, so it is at most $\log p$ with probability at least half. Insert (12) in (11). This proves the strict shortfall in (5). Interchange the references for the other test.

At a common genuine start the hit count on the same set has bounded second moment again by the subpower maximum. The $o(T)$ exceptional rows therefore contribute $o(1)$ in mean. The mean on all rows is $\sum_{p\in\mathcal P_1}1/p+o(1)$ by progression counts, impossible. This completes the proof.

**Scope.** The arithmetic data needed by (5) can be checked without guessing a label. The two-reference step uses saturation of *both* half-populations in (10). It cannot simply be iterated over a growing list, and arbitrary common starts need not have (4).

### 6. Auditing the distance bounds and handling growing sieve dimension

This section verifies the XXII handoff's bounds under the more permissive assumption (1). Put $R=\log(T/f)$. Then
$$
 \exp[-R-O(1+R/\log(2+R))]\le P_1\ll\frac{\log^2(2+R)}{1+R}.        \tag{13}
$$
This includes the two-start example and proves the remaining assertions of Theorem 1.

For the lower bound put $y=2e^R$, $\tau_y(h)=\#\{d\mid h:d\le y\}$. At least $f/2$ names are $\ge f/2$. At each positive gap, every such possible name consumes a different divisor $h/s$ through $y$. With $b_h=T\max_s p_{s,h}$, $b_0=T\Pr(\mathrm{flag})$, use $b_h\le2$ for $h>0$ since a fibre has at most $m_s-1$ edges at a given positive distance. Thus
$$
 \frac f{2T}\le \frac{b_0}T+\frac1T\sum_{h>0} b_h \tau_y(h).
$$
All gap sums range below $T$. For integer $a\ge2$, expanding the $a$th moment of $\tau_y$ under $1/T$ gives at most the sum of reciprocal least common multiples of $a$ integers through $y$. At a prime, record at every exponent level the nonempty set of coordinates reaching that level. The multiplicities of these subsets determine the exponents. Dropping nesting gives at most $(1-1/p)^{-(2^a-1)}$. Mertens and Hölder for weights $b_h/T$ (value one at the flag) give
$$
 e^{-R}/2\le P_1^{1-1/a}\big(1+2(C\log(2y))^{2^a-1}\big)^{1/a}.
$$
Taking $a=\max(2,\lfloor\log(2+R)/(2\log 2)\rfloor)$ suffices.

For the upper bound fix a fibre. Set $H=T/s$, $D=\log H$ large and let $F$ be the set of $m=m_s$ cofactor values $(n_s+i)/s$ on it. All avoid primes below $T$. Let $A$ be any set of distinct positive shifts below $H$ and $E_A$ the number of $(x,d)$ with $d\in A$, $x,x+d\in F$. For $m\ge H/D^2$,
$$
         E_A/m\ll\log D+|A|\log^2 D/D .                              \tag{14}
$$
To verify this, let $k=\lceil\log D\rceil$, $b=k+1$. For an ordered distinct $k$-tuple in $A$ append zero and omit primes through $2b$ and those dividing the nonzero product of differences. This product is $\le H^{b^2}$. The omitted Euler factors $\prod(1-1/p)^{-1}$ cost $O(\log D)$ by Mertens through $D^2$ and the size bound beyond. By (6) and $1-b/p\le(1-1/p)^b$, the number of common left endpoints is at most
$C H(C b\log D/D)^b$. The rounding error is absorbed since $b=O(\log D)$. With $t_x$ the outgoing degree, the falling factorial $(t_x)_k$ counts all such tuples. Jensen gives
$$
 m(E_A/m-k)_+^k\le\sum_{x\in F}(t_x)_k\le |A|^k C H(Cb\log D/D)^{k+1}.
$$
Taking roots costs $(H/m)^{1/k}\le e^2$. This proves (14).

For any list at each $h$, with total size $QT$ summed over possible positive gaps, take $A_s=\{d:s\text{ listed at }sd,\ 1\le d<T/s\}$. Then $\sum_s|A_s|\le QT$. On $D\ge w$ for large $w$, the mass of $m<H/D^2$ is $\ll1/w$ by summing $1/(sD^2)$ in unit log intervals. Other names contribute at most $4 E_{A_s}/(T m_s)$ each. The first term of (14) sums to $O(e^{-w}\log w)$, giving
$$
      \Pr(\mathrm{listed},\ D\ge w)\ll (1+Q\log^2 w)/w .              \tag{15}
$$
Here $D=\log(T/a_I)$, and the flag is always accepted. Take $Q\le1$, $w=R/2$ and bound the complementary population by $(1+e^w)f/T$ by spacing. This proves (13).

For comparison, XXI §13 uses a two-root upper estimate in a physical cell, with the odd-prime singular factor for $h/s$ bounded above by the one for $h$. Squaring the joint masses leaves just $m_s/(m_s-1)\le2$ after the single counting identity $\sum_{h,c}r_{s,h,c}=m_s(m_s-1)/2$. The larger-name displacement in the reverse direction is a nonzero multiple of $\gcd(s,s')$ and a fixed displacement fixes the first cofactor modulo $s'/\gcd(s,s')$. These justify the two finite estimates used there. The rank argument in XXI §14.1 concerns the first depth with a correct answer. The stopping companion here accounts for the extra cost of issuing an answer without knowing that depth.

### 7. A global restriction at a genuine start

The rest of the proof concerns only a common start. Use $s_i=S_n(i)$,
$$
 X_i=\sum_{p<T,\ p\mid n+i}\log p,\quad
 U_i=(L-X_i)_+,\quad S_i^+=(X_i-L)_+,\quad E=\{i:X_i>L\}.
$$
Thus $X$ counts the log radical and the label budget still uses full powers. Every row of $E$ is a singleton, so $|E|\le f$. Write $K_\lambda F(i)=\sum_{h=0}^{T-1}\lambda(h)F(i+h)$ with **cyclic** addition on the original interval. Norms of row functions use the uniform probability measure. Norms of shift masses use counting measure. The physical integer hits are always calculated before wrapping.

**Theorem 3 (expansion on the scale $f^2/T$).** Suppose $R=\log(T/f)\to\infty$. For every fixed $0<\beta<1$ there is $c_\beta>0$ such that eventually, simultaneously for all probabilities $\lambda$ on cyclic shifts with
$$
            T\sum_h\lambda(h)^2\le\exp((2+c_\beta)R),               \tag{16}
$$
one has
$$
       \#\{i:K_\lambda S^+(i)<c_\beta R\}\le\beta T.                 \tag{17}
$$
In particular
$$
     |E-H|=(1-o(1))T
       \quad\text{for every }H\text{ with } |H|\ge(f^2/T)e^{-o(R)}. \tag{18}
$$
All tests can be chosen after the table is known. This also holds using just the retained excess of the handoff, with a possibly smaller $c_\beta$. The Energy companion gives a weaker size threshold by a different argument and treats the actual XXI gap weights, including retrospective selection. Here we obtain the larger exponent by controlling the low primes in the shifted average.

First, $R=o(L)$ at every start. For fixed $0<\epsilon<1$ choose a fixed integer $k$ and a narrow interval $(a,b)$ with $ka>1-\epsilon$ and $(k+1)b<1$. The prime count at one row on $(T^a,T^b]$ has falling factorial moments at orders $k,k+1$ tending to $(\log(b/a))^k,(\log(b/a))^{k+1}$ by counting progressions with total rounding $o(1)$. Truncate at a large constant using the higher moment. Thus a fixed positive fraction of rows have $s_i\ge T^{1-\epsilon}$. Spacing bounds their multiplicity by $1+T^\epsilon$. Send $\epsilon$ to zero.

We use one analytic estimate. For $1\le u\le L/2$ set
$$
 Z_i=\sum_{p\le e^u,\ p\mid n+i}\log p,\quad
 Y_i=\sum_{e^u<p\le T e^{-u},\ p\mid n+i}\log p,\quad
 M=\sum_{e^u<p\le T e^{-u}}(\log p)/p=L-2u+O(1).
$$
Then
$$
 \|K_\lambda(Y-M)\|_2\ll (1+u)^4 e^{-u}\sqrt T\,\|\lambda\|_2 .       \tag{19}
$$
A proof at every real frequency including the slowly growing case is in the Energy companion, §2. For self-containment at the subpower scales $u=o(L)$ used here, the essential counting details are given in §9.

**Low-prime lemma.** For $u\to\infty$, $u=o(L)$, and any fixed $C>0$,
$$
 \sup_{\lambda:\ T\|\lambda\|_2^2\le e^{Cu}}
                    \|K_\lambda Z-u\|_1=o(u).                      \tag{20}
$$
The supremum is over probabilities. The same estimate holds for a specified subset of the low primes with its own Mertens mean.

Fix $0<\delta<1$. For any submeasure $\rho\le\lambda$ let $\rho_p$ be its reduction modulo $p$ and $m=\sum_h\rho(h)$. We claim
$$
    \sum_{e^{\delta u}<p\le e^u}\frac{\log p}{p}
        \sum_{a\bmod p}|\rho_p(a)-m/p|=o_\delta(u).                  \tag{21}
$$
Take signs realizing the absolute values and center their functions at their respective uniform means. For the resulting functions $b_p$, put $F(h)=\sum_p(\log p)b_p(h)/p$ on the indicated band. Under uniform $h\in[0,T)$, for each fixed integer $k$,
$$
    \mathbb E|F|^{2k}\ll_k u^{2k}\left(e^{-k\delta u}+e^{2ku}/T\right).
$$
Indeed in the independent expansion only patterns using each prime at least twice survive, of cost at most a constant times $(\max_p(\log p)/p)^k(\sum_p(\log p)/p)^k$. Each CRT product has modulus at most $e^{2ku}$, so comparison with the uniform product law for that term costs $O_k(e^{2ku}/T)$ before summing weights. The bound holds for **all** choices of the signs. The mass under $\rho$ of $|F|>\epsilon u$ is $o(1)$ by Cauchy and Markov on choosing fixed $k\delta>C+1$. Since $\|F\|_\infty=O(u)$ and the left of (21) equals $\sum_h\rho(h)F(h)$, this proves (21).

For ordinary addition without wrap, replacing the residues of such a submeasure by their uniform masses in the shifted log sum costs $o(u)$ in row $L^1$. Indeed each class is seen with probability $\le 1/p+1/T$, so this follows by (21) and then letting $\delta\downarrow0$. Primes below $e^{\delta u}$ cost $O(\delta u+1)$ using just the total mass. This remains true with a fixed additional shift of $-T$.

To handle cyclic addition, split the shifts into a fixed number $O(J)$ of consecutive pieces of individual mass $\le 2/J$ for fixed $J$, using $\max_h\lambda(h)=o(1)$. For each row all pieces except possibly one use a single wrap convention. The pure pieces cost $o_J(u)$ in total by applying the preceding comparison for both conventions to every piece on the full interval. For the piece straddling the cut, its nonnegative contribution is bounded by the sum of its full contributions under both conventions. These are each its mass times the low-prime mean plus errors whose summed absolute row means are $o_J(u)$. Thus the mixed piece costs $O(u/J)+o_J(u)$ even when its index depends on the row. Send $J$ to infinity to prove (20).

### 8. Proof of expansion and the real energy cost

In the no-wrap argument in (20) the summands are prime congruence indicators defined at all integers before restriction to a piece. This does not require labels to be supplied outside the interval.

Uniformly for fixed $0<\delta<1/2$,
$$
  \Pr(U_i\le(1+\delta)R)\ll\delta+1/R,\qquad
  \mathbb E(R-U_i)_+=O(1).                                         \tag{22}
$$
Indeed $U_i\ge (\log(T/s_i))_+$. For any $a\ge0$ the mass of names at least $Te^{-a}$ is at most $(1+e^a)e^{-R}$ by spacing. Integration up to $R$ gives the second assertion. For the first, at $s>T$ use the singleton bound. At $s\le T$, (6) with one forbidden root on the cofactor interval gives $m_s\ll (T/s)/(1+\log(T/s))$ including bounded lengths. For $s\ge f$ use monotonicity in $T/s$ and the number $f$ of names to get $O(1/R)$ in row mass. Below $f$ sum $1/(sR)$ in $fe^{-\delta R}\le s<f$ to finish.

Fix $\beta$ and take $\delta>0$ sufficiently small relative to it. For every probability on the shifts,
$$
 K_\lambda U\ge R+\delta R\big(1-K_\lambda1_{\{U\le(1+\delta)R\}}\big)
                       -K_\lambda(R-U)_+.
$$
Cyclic averaging preserves the means. By (22) and Markov the indicator average is $\le1/3$ outside at most $\beta T/3$ rows and the last term is at most $\delta R/12$ outside $o(T)$ rows. These bounds on numbers of rows are uniform in the measure. For $u=(1+\delta/3)R$ and $c_\beta\le\delta/16$, (16) and (19) give vanishing mean square error for the middle band. By (20) the mean absolute low band error is $o(R)$. The top band is nonnegative, so
$$
      K_\lambda(X-L)\ge -u-\delta R/12
$$
off $o(T)$ rows by Markov. Use $S^+=U+X-L$. Together the last three estimates give at least $\delta R/6$ on the remaining rows. This proves (17). Apply it at arbitrary fixed $\beta$ to the uniform law on $H$ to obtain (18). The assertion is simultaneous in the sense that **each** allowed law has a small exceptional population, which may depend on that law.

**Keeping the exact clipped cost.** In the handoff let $r=\lceil1+R\rceil$, $u_0=\min(e^R,L/r)$ and $w_0=\sqrt{1+R}$. Retain only $e^{u_0}<p\le Te^{-w_0}$ and define $Y_i'$ by summing their log hits. The loss
$$
       \mathbb E\big(S_i^+-(Y_i'-L)_+\big)
                \ll 1+w_0+r/\log(2+r)=o(R)                         \tag{23}
$$
follows as proposed. The top deletion costs $w_0+O(1)$ by counting. For the bottom, $Z(u_0)$ has $r$th moment at most twice that in the independent hit model by expanding over prime tuples. Their distinct products are at most $T$ even for growing $r$. The model log moment generating function for $Z(u_0)/u_0$ at $a>0$ is at most $C(e^a-1)$ by convexity and Mertens. Use $a=\log(2+r)$ and $x^r\le (r/(ea))^r e^{ax}$ to get $\|Z(u_0)\|_r\ll u_0r/\log(2+r)$. Charge only $E$ and use Hölder with $|E|/T\le e^{-R}$. This gives (23). After translation the nonnegative loss has the same mean. Thus (17) holds also for the retained excess.

In any order of exposure, at the current log total $x_i$ the next hit at prime $p$ pays $\min(\log p,(x_i+\log p-L)_+)$. Its sum over the actual hit class telescopes over primes to precisely the retained excess summed over rows. This verifies the handoff's clipped progression identity, including the fractional first crossing. It also shows that (17) is a lower bound for averages of that very payment. A further common-start restriction is needed to obtain a contradictory upper bound.

For a control, the two-choice construction in §4 violates (17) even for uniform averaging over all shifts. Its mean positive radical excess is $O(1)$ when we use the smaller eligible name in the final tie rule. On two good unaffected sides the log excess is $\le\log 14+v_3(i)\log 3$ by (7). The remaining $O(T/L)$ rows cost $O(L)$ each except for allocated prime contributions. The unedited radicals are bounded by a constant times $T^2$, and each allocated prime adds at most $L$ on at most two rows. This proves the claim. Using full untruncated powers on those exceptional rows instead would need additional care.

### 9. Proof of (19) at slowly growing scales

We include the discrepancy argument from the Energy companion to keep the hypotheses on common starts visible. Equation numbering here is local to this section.


Use $\mathrm e(x)=e^{2\pi i x}$. For $1\le u\le L/2$ put
$$
 \mathcal P(u)=\{p:e^u<p\le T e^{-u}\},\quad
 Y_i=\sum_{p\in\mathcal P(u),\ p\mid n+i}\log p,\quad
 M=\sum_{p\in\mathcal P(u)}(\log p)/p=L-2u+O(1).
$$
All endpoint conventions here change the error in the mean by at most a constant. Then
$$
 \sup_{\theta\in\mathbb R}
 \frac1T\left|\sum_{i=1}^T(Y_i-M)\mathrm e(\theta i)\right|
                       \ \ll\ (1+u)^4e^{-u}.                     \tag{8}
$$
One can take the absolute value **before** summing the separate prime discrepancies, even with an arbitrary class at each prime. This last fact permits arbitrary prime deletions with the corresponding change in $M$.

Here are details, including the uniformity when $u$ grows more slowly than $\log\log T$. For one $p$ the unweighted progression discrepancy is at most
$$
  O(1)+O\left(1_{\text{nearest integer to }p\theta\ \notin p\mathbb Z}
                 \min(T/p,\|p\theta\|^{-1})\right).              \tag{9}
$$
Take $\theta$ reduced modulo one. If its distance to an integer is at most $1/(2p)$, compare both geometric progressions with the integral divided by $p$ using the bounded difference between $(\mathrm e(z)-1)^{-1}$ and $(2\pi i z)^{-1}$ for $0<|z|\le1/2$. Adjusting the endpoints costs $O(1)$ and the zero case follows by counting. Otherwise the comparator divided by $p$ is $O(1)$ and the geometric bound proves (9). The constant terms after weighting sum to $O(e^{-u})$ by Chebyshev.

For a dyadic block $P\le p<2P$ the relevant nearest fractions with denominator $p$ are distinct reduced fractions separated by $\gg P^{-2}$. Their distances from $\theta$, except for at most two of them, are therefore bounded below in sorted order by a constant times rank divided by $P^2$. The contribution of the nonconstant terms in (9), after weighting by $\log p/T$, is
$$
                 \ll \frac{\log(2P)}P+\frac{P\log^2(2P)}T.        \tag{10}
$$
This already suffices on summing if $u\ge\sqrt L$, or for all blocks $P\le \sqrt T$ when $u<\sqrt L$. To avoid the loss on the remaining blocks we need the following elementary local count.


For $P^{-1/10}\le \eta\le 1/2$ we claim
$$
 \sum_{\substack{P\le p<2P,\ \|p\theta\|\le\eta\\
        \text{nearest integer to }p\theta\ \notin p\mathbb Z}}\log p
                  \ll P\eta\log(2/\eta).                          \tag{11}
$$
We use the classical Brun–Titchmarsh inequality in the form that for a reduced residue class modulo $q$, in an interval of length $N>q$, the prime count is $\ll N/(\varphi(q)\log(N/q))$. Here it is applied only at $N/q\ge P^{1/3}$ and to primes $\asymp P$. Small $P$ and $\eta>1/10$ are absorbed by adjusting constants.

By Dirichlet, $\theta=a/q+\xi$, $(a,q)=1$, $q\le\sqrt P$, $|\xi|\le 2/(q\sqrt P)$. The primes of the block are coprime to $q$.

* If $\eta q\ge 1/4$, divide the block into pieces of lengths comparable to $N=\min(P,\eta q\sqrt P/10)$, taking one piece if the minimum is $P$. In each piece $\xi p$ moves by $O(\eta)$. The possible reduced residues of $ap$ lie in an arc of length $O(\eta q)$ on a circle of circumference $q$. Their number is $\ll\eta\varphi(q)+2^{\omega(q)}$ by inclusion-exclusion and also $\ll\eta q$. For $q\ge\eta^{-2}$ use $2^{\omega(q)}/\varphi(q)\ll q^{-1/2}$, immediate by the prime factors after adjusting small primes. Otherwise use $q/\varphi(q)\ll\log(2q)$ from Mertens. In both cases their number is $\ll\eta\log(2/\eta)\varphi(q)$. Apply Brun–Titchmarsh in each piece since $N/q\gg P^{2/5}$.
* If $\eta q<1/4$ and $s=|\xi|P<1/(4q)$ there are no hits. For $q>1$ the nonzero residue costs at least $1/q$ before perturbation. For $q=1$ the nearest multiple of $p$ is excluded. In the remaining case $s\ge1/(4q)$ and $\eta\le s$. At most $O(q\min(1,s))$ residues can be used, by following the interval traced by $\xi p$ and enlarging by $\eta$ on each side. On each such residue there are $O(1+s)$ intervals of length at most $2\eta P/s$ for the prime. Pad them to that length or use the entire block if it is shorter. Again the length divided by $q$ is $\gg P^{2/5}$ since $s\le 2\sqrt P/q$. Brun–Titchmarsh now gives total log weight
$$
 \ll q\min(1,s)(1+s)\frac{\eta P}{s\varphi(q)}
 \ll P\eta\log(2/\eta).
$$
This proves (11).

For the large blocks set $v=\log(T/P)$. The sum of (9)'s nonconstant terms in the block after weighting is at most
$$
 \ll (1+v)^2 e^{-v} + P^{-1/10}\log(2P).                          \tag{12}
$$
Indeed for distances below $\max(e^{-v},P^{-1/10})$ use the trivial cap $T/P$ and (11). For each doubled distance level above this, apply the inverse distance bound with (11), paying $O(e^{-v}\log(2/\eta))$ per level, including a last bounded-distance level. Sum (12) over $P>\sqrt T$ with $P\le Te^{-u}$ when $u<\sqrt L$. Its second term costs $O(L e^{-L/20})$, harmless here. This proves (8) with absolute constants for every real frequency. The same argument works on incomplete dyadic blocks by positivity.

The key transfer from (8), for any finite signed measure $\lambda$ on integer shifts with $|\lambda|_1=\sum_h|\lambda(h)|$ and $|\lambda|_2^2=\sum_h|\lambda(h)|^2$, is
$$
 \|K_\lambda(Y-M)\|_1\le \|K_\lambda(Y-M)\|_2
       \ll (1+u)^4 e^{-u}\sqrt T\,|\lambda|_2.                     \tag{13}
$$
For cyclic shifts the masses are indexed by residues. Use Plancherel on the cyclic group, or for integer shifts use Plancherel on the circle with $Y-M$ extended by zero outside the original interval. The right side bounds the unnormalized output sequence norm divided by $\sqrt T$, sufficient for the original $T$ destinations. We extend $Y-M$ as a single function.

### 10. A test using the distribution of all actual distances

Here is a further application of (21). For normalized collapse it removes the sparse-decision restriction in the leading constant of the interactive bound in the Energy companion, §6. Use cyclic addition. Put
$$
 B=\mathbb E_i U_i,\qquad \nu(h)=\sum_s p_{s,h}\quad(h>0),\quad\nu(0)=0 .
$$
We have $R-O(1)\le B$ by (22), $\mathbb E_i S_i^+=B+O(1)$ by progression counting, and $\sum_h\nu(h)=1-o(1)$ by spacing. Normalization implies $B=o(L)$ since $0\le U_i\le L$ and the extra prime-power log is tight by the square argument of §5.

Begin with a uniform **new** row $i$ and independently a real repeat distance of law proportional to $\nu$. Multiply this measure by $S^+_{i+h}$ or $U_{i+h}$ and normalize separately. Give the two resulting laws equal prior probabilities. The first party sees $i$, the second $h$, and both know the full table. They may communicate adaptively, with at most $K$ transcripts including the final decision for each setting of the coins.

**Theorem 4.** Under normalized collapse, their success probability $P$ in identifying the law satisfies
$$
               2P-1\le\frac{\log K}{2B}+o(1).                      \tag{25}
$$
No condition on the density of positive decisions is required. In particular, vanishing error requires at least $(2-o(1))B$ nats of worst-case transcript budget even though the final decision is just one bit. This is an information bound for the stated translated query. The sampled left endpoint of the original pair is dependent on $h$, and is not the new row in this experiment.

**Proof.** It suffices to consider $\log K\le2B$. Restrict $\nu$ to the contribution from $D_I=\log(T/s_I)\le B^2$ and call the resulting submeasure $\nu_0$. This deletes at most $1/B$ by Markov since $(D_I)_+\le U_I$. The loss against any test of the signed log is $O(1)$ before dividing by $B$ by cyclic invariance and the mean absolute log discrepancy $2B+O(1)$. For each $h>0$,
$$
 \nu_0(h)\le\frac2T\#\{d\mid h:d\le\exp(B^2)\},\qquad
 \sqrt T\|\nu_0\|_2\ll(1+B)^3.                                     \tag{26}
$$
Indeed $d=h/s$ and $r_{s,h}\le m_s-1$. For the second moment, sum $1/[d,e]$ over $d,e\le\exp(B^2)$ by their gcd, obtaining $O((1+B^2)^3)$.

Fix the coins. Each transcript is a product of a row set and a distance set, since each message restricts only one side at a time. Let $g(i,h)$ indicate the surplus decision. Then
$$
   2P-1=B^{-1}\mathbb E_i\sum_h\nu_0(h)g(i,h)(X_{i+h}-L)+o(1)
$$
with an additional average for randomized coins. Take $u=\frac12\log K+\epsilon B$ at fixed $0<\epsilon<1$. The middle prime contribution after centering is $o(1)$ even before division. Indeed by (19) and Cauchy, its absolute integral on a rectangle $C\times H$ is at most
$$
 C_1(1+u)^4e^{-u} \sqrt{|C|/T}\sqrt{T}\|\nu_0 1_H\|_2 .
$$
Sum over the disjoint rectangles by Cauchy. The sum of $(|C|/T)\|\nu_0 1_H\|_2^2$ is at most $\|\nu_0\|_2^2$. This gives $O((1+u)^4e^{-u}\sqrt K(1+B)^3)$.

We claim the centered low part $Z-u$ has signed integral $o(B)$ against the same test. It suffices to bound **from below** the integral of $Z$ on each decision by $u$ times the corresponding product mass up to $o(B)$, since the two decisions partition the inputs and the unconditional low mean is $u+O(1)$. Discard rectangles of product mass below $e^{-4B}$ at total mass cost $\le K e^{-4B}$. In any remaining rectangle the conditional row and gap laws $\alpha,\lambda$ are independent, with $T\|\alpha\|_2^2,T\|\lambda\|_2^2\le e^{10B}$ eventually by (26). For ordinary addition with either fixed wrap convention, the probability of a given sum residue modulo $p$ is at least
$$
 \frac1p\big(1-\operatorname{TV}(\alpha_p,\mathrm{unif})
                   -\operatorname{TV}(\lambda_p,\mathrm{unif})\big).
$$
To see this cap both probability vectors at $1/p$ before taking their reflected inner product, then expand around $1/p$. Apply (21) to each conditional law with constant depending on $\epsilon$, and discard primes below $e^{\delta u}$ before sending $\delta$ to zero. Thus the mean is at least $u-o_\epsilon(B)$ uniformly.

For cyclic addition partition the conditional rows into at most $2J$ successive quantile intervals of mass at most $2/J$ for fixed $J$, possible since their maximal atom vanishes. For each interval the gaps split into all wrapping, none wrapping, and mixed. The total mixed mass is at most $2/J$ since at any gap at most one row interval crosses the boundary. Discard also pure subrectangles of conditional mass below $1/J^2$, costing $O(1/J)$. The remaining factors still satisfy the squared norm bounds with constant $11$ in place of $10$. Apply the fixed-convention estimate, let $T$ tend to infinity and then increase $J$. This proves the claim, uniformly over transcripts.

The entire positive top contribution is at most $u+O(1)$ by counting. With the middle centering $M=L-2u+O(1)$, the remaining constant contribution after low centering is nonpositive for large $T$. Divide by $B$ and let $\epsilon\downarrow0$. This proves (25).

### 11. Sparse sets on both sides and a price for adapting to the row

The small exceptional set in (17) can in part be quantified. The following version uses the original $S^+$ and $E$, **before** clipping. It applies to every genuine collapse, with no normalization. Both the set of query rows and the set of translations may be sparse.

**Theorem 5.** Fix $a,b\ge0$ with
$$
        \gamma=1-\min(a,b)-(a+b)/2>0.
$$
On the cyclic interval, let $\alpha,\lambda$ be any two probability laws with
$$
 T\|\alpha\|_\infty\le e^{aR},\qquad T\|\lambda\|_\infty\le e^{bR}.
$$
Then, simultaneously for all such laws,
$$
          \sum_{i,h}\alpha(i)\lambda(h)S^+_{i+h}
                          \ge(\gamma-o(1))R.                       \tag{27}
$$
In particular, for any sets $C,H$ with $|C|\ge Te^{-aR}$ and $|H|\ge Te^{-bR}$ one has $(C+H)\cap E\ne\varnothing$. If $\lambda$ alone obeys the stated cap, fewer than $Te^{-aR}$ rows have $K_\lambda S^+<\gamma R/2$ eventually. This last conclusion holds by taking the uniform law on the putative bad set.

**Proof.** For a fixed sufficiently small $\epsilon>0$ put $u=((a+b)/2+\epsilon)R=o(L)$. The law of the sum has point masses at most $T^{-1}\exp(\min(a,b)R)$ because convolution cannot increase a maximum atom. The spacing bound gives $\sum_i e^{-U_i}\le 2f$. Thus Jensen at the sum gives mean $U$ at least $(1-\min(a,b))R-\log 2$. By (19) and Cauchy the error for the middle band is
$$
      O\left((1+u)^4 e^{-u}
        \sqrt{T\sum_i\alpha(i)^2}\sqrt{T\sum_h\lambda(h)^2}\right)=o(1).
$$
The mean of $Z$ at the sum is at least $u-o_\epsilon(R)$ by exactly the capped-residue argument following (26). In detail, the squared norms after multiplication by $T$ are at most $\exp(O_{a,b,\epsilon}(u))$, also after conditioning on any fixed positive mass. For each fixed wrap convention (21) thus loses $o(u)$ on the band above $e^{\delta u}$ for fixed $\delta>0$ and we may ignore the smaller primes at cost $\delta u+O(1)$. Use the same $2J$ row intervals, dropping mixed and tiny rectangles of total mass $O(1/J)$. First let $T$ tend to infinity, then $\delta$ decrease and $J$ increase. The maximal atoms vanish since $R=o(L)$. Dropping the nonnegative top band leaves the mean of $X-L$ at least $-u-o_\epsilon(R)$. Add the mean of $U$ and let $\epsilon$ decrease to zero. All errors were uniform. This proves (27).

For a fixed $0\le b<2$ define
$$
             a_*(b)=
    \begin{cases}2-3b,&0\le b\le1/2,\\
                  (2-b)/3,&1/2\le b<2 .
    \end{cases}
$$
Solving $\gamma>0$ gives, uniformly for $|H|\ge Te^{-bR}$,
$$
      |(\mathbb Z/T)\setminus(E-H)|
               \le T\exp\big(-(a_*(b)-o(1))R\big).                 \tag{28}
$$
In particular **every** $f$ shifts leave at most $T(f/T)^{1/3-o(1)}$ rows uncovered. At the exact boundary $b=2$ the positive shell improvement in (22) still gives the qualitative (18).

Here is a form allowing partial dependence between the query and the translation. The table may be used to design a menu of at most $\exp(cR)$ laws, each capped as in (27) for $b$. After seeing the query row, select any law in that menu. If $c<a_*(b)$, choose $c<a<a_*(b)$. Outside at most $T\exp(-(a-c)R)$ rows **every choice** still gives mean excess at least $\gamma R/2$ at that row. This is the union bound applied to (27). It works also when the query is the actual left endpoint of the repeat experiment, which has mass at most $2/T$ per row. In particular any attempt to reproduce the actual conditional gap laws on a positive fraction of endpoints by a menu of this kind must fail. An actual repeat ends at another nonsingleton, with zero excess. The hypotheses here are essential. In particular, the true gap law conditional on an endpoint is supported on at most $m_s-1$ shifts and can violate the cap. Small positive mass at very high excess can change a mean, so the conclusion concerns exact reproduction and gives no uniform total variation gap.


### 12. What would still be needed

Theorem 1 gives a precise failure of a relaxation of the start quantifier. Theorem 2 shows how a true progression count rules out that mechanism. Condition (4) is a real restriction. Theorem 3 works with all starts and forces the actual clipped payment to spread under every sufficiently broad shift law. Theorem 4 gives a lower bound on what a two-party protocol must pay to recognize which sign was used. Neither theorem forces a sufficiently cheap protocol, and neither permits replacing an independent query by the actual sampled endpoint. In particular this work does not prove $\inf P_1>0$ or $\inf B_2>0$.

The direct prior inputs are the [XXI core](https://github.com/RexHannes/Erdos-461-Proof-/blob/0cd4c46a10e0d18d02d395e89f4c92e8e130e06f/docs/REPEAT_PREDICTION_RS_XXI.md), the [XX affine comparison](https://github.com/RexHannes/Erdos-461-Proof-/blob/478a23dec9c8110f41d366995e047167b15f6e88/docs/DIVISOR_PREDICTION_RS_XX.md), and the XXII handoff on whole fibres, clipped payments and growing-order bounds. The arguments needed here are given above. Classical inputs include Mertens' theorems (also for the fixed modulus 3), the prime number theorem, elementary CRT, Dirichlet approximation, Brun–Titchmarsh and Plancherel. No claim is made here of external verification or priority.
