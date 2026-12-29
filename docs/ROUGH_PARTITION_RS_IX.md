# Absolute label statistics on a partition by rough divisors

**Erdős #461 · Rising Sea IX · 30 December 2026**

On normalized sequences, the optimal lower bound for the proportion of square-root smooth parts above a fixed absolute threshold equals $1-\log 2$ times the corresponding optimum for full labels. The same relation holds for the number of **distinct** values. Here are proposed proofs. The sign of the unknown optimum is left open.

## 1. Main claims

For $n\ge0$, $t\ge3$ integers and a uniform index $1\le i\le t$, put
$$
 s_i=\prod_{p<t}p^{v_p(n+i)},\quad c_s=\#\{i:s_i=s\},\quad
 f=\#\{s_i\},\quad S_y(m)=\prod_{p\le y}p^{v_p(m)}.
$$
Here $p$ denotes a prime. Use empty product 1 also at lengths 1 and 2. Write $L=\log t$, $R_i=\log(s_i/t)$, and call a sequence normalized when
$$
 \mathcal N(n,t)=\mathbb E\left|\frac{\log\operatorname{rad}(s_i)}{L}-1\right|\longrightarrow0 .
$$
For fixed $0<\beta<1$ put $b_i=S_{t^\beta}(n+i)$, $A_\beta=\{i:b_i=s_i\}$, and
$$
 V_\beta(C)=t^{-1}\#\{i:b_i>t/C\},\quad
 D_\beta(C)=t^{-1}\#\{b_i:b_i>t/C\},\quad F_\beta=\#\{b_i\}.
$$
Use subscript 1 for the strict full-label cutoff. Fix $C>1$ independent of $t$. Let $\rho_\beta$ be the limiting fraction of integers through $t$ all of whose prime factors are at most $t^\beta$. In particular $\rho_{1/2}=1-\log2$. For a bounded statistic $Z$ write
$$
 \underline Z=\inf_{\text{normalized sequences}}\liminf_{t\to\infty} Z(n,t),
 \qquad \overline Z=\sup_{\text{normalized sequences}}\limsup_{t\to\infty} Z(n,t).
$$
Lengths may run through subsequences tending to infinity. Put $\delta_{\rm N}=\underline{(f/t)}$.

**Theorem 1.** The following are identities between optimal asymptotic constants, with the same identities for upper extrema.
$$
 \boxed{\quad
 \underline{V_\beta(C)}=\rho_\beta\underline{V_1(C)},\qquad
 \underline{D_\beta(C)}=\rho_\beta\underline{D_1(C)},\qquad
 \underline{(F_\beta/t)}=\rho_\beta\delta_{\rm N}.
 \quad} \tag{1}
$$
In particular for the exact $Q$ in the handoff,
$$
 \boxed{\quad
 \sup_{\rm normalized}\limsup Q_t(n;C)
 =(1-\log2)\left(1-\underline{V_1(C)}\right).
 \quad}\tag{2}
$$
Moreover **every** normalized sequence attaining one full lower optimum in the sense of convergence attains the corresponding projected optimum for every fixed $\beta$. For example, if $f/t\to\delta_{\rm N}$ on a normalized sequence, then $F_\beta/t\to\rho_\beta\delta_{\rm N}$. No assertion is made that a running minimum is normalized at its original length.

For $1\le d<t$ let $I_d=\{i:d\mid n+i\}$, $h_d=|I_d|$, $n_d=\lfloor n/d\rfloor$. The quotients $(n+i)/d$ on $I_d$ are consecutive integers after $n_d$. Write $s'_{d,j}$ for their labels at primes strictly below $h_d$.

**Theorem 2.** Given any normalized sequence there are families $\mathcal D_t$ of integers with $\min_{d\in\mathcal D_t}h_d\to\infty$ and $\max_{d\in\mathcal D_t}h_d=t^{o(1)}$, having the following properties.

* All progressions are kept complete. Their total length is $(1+o(1))t$. All but $o(t)$ rows can be assigned to one incidence each, with only $o(t)$ incidences left over. Multiplicity of the discarded incidences is fully charged.
* The assignment is by **whole parent label cells**. On assigned rows, $s_i=d\,s'_{d,j}$, where $j=(n+i)/d-n_d$. The rough cofactor is unchanged and the absolute log ratios to length differ by $o(1)$ uniformly. In each child different assigned labels stay distinct. Additional incidences can change the sum of the distinct counts by only $o(t)$.
* The length-weighted mean of $\mathcal N(n_d,h_d)$ tends to zero. For each fixed $\beta$, the children with $P^+(d)\le t^\beta$ have total length $(\rho_\beta+o(1))t$. Here $P^+(1)=1$. On assigned rows this child condition agrees with membership in $A_\beta$.

All assertions concern genuine integers from the given start. The family depends on a choice of scales for the sequence. At those scales the inclusion rule uses only $t,d$.

## 2. Tests on separated ranges of small primes

First $R_i/L\to0$ in probability on a normalized sequence. Indeed extra powers $p^a\le t$ with $a\ge2$ contribute bounded mean logarithm since their frequencies are at most $2/p^a$. Higher powers affect at most $\pi(t)=o(t)$ rows by using the first power above $t$ at each prime. Their uncapped mean log is not needed. Choose $w\to\infty$ with $w=o(L)$ and $R_i=o_{\mathbb P}(w)$ by enlarging a slowly growing quantile of $|R_i|$. For fixed $j\ge1$ take
$$
 v_j=L(w/L)^{1-2^{-j}},\qquad z_j=\exp(v_j).
$$
Then $v_1=o(L)$, $v_j/w\to\infty$ and $v_{j+1}/v_j\to0$. First fix the number $m$ of tests. Write $T_j=\log S_{z_j}(n+i)/v_j$.

For **arbitrary starts** the vector $(T_1,\ldots,T_m)$ converges in distribution to independent copies of the sum $T$ of the points of a Poisson process on $(0,1]$ with intensity $dx/x$. The sum is finite almost surely since its mean is 1.

Ignore extra prime powers as above. In each coordinate first retain only prime logarithms in $[\epsilon v_j,v_j]$ for fixed $\epsilon>0$. These prime bands are disjoint eventually. On any fixed partition of the scaled bands into intervals, mixed falling factorial moments of the counts converge to the independent Poisson moments. A product of $k$ distinct primes costs its reciprocal with error at most $1/t$ per tuple, and the total error is $O_k(z_1^k/t)=o(1)$. Coincident reciprocal draws cost $o(1)$ by the growing lower endpoints. The intensities follow from the reciprocal prime sum formula. The joint Poisson distribution is moment determinate. Refine the partition, using the bounded first moment of each count to control mesh error. The missing prime log below $\epsilon v_j$ has mean at most $\epsilon+o(1)$ after division by $v_j$ by the logarithmically weighted prime sum. Let $\epsilon$ decrease.

The law of $T$ has no atoms, since above $\epsilon$ the probability of no point is $\epsilon$ and otherwise the sum there is absolutely continuous, independently of the lower points. Fix $a=1/4$, $b=1/2$. Then $\kappa=\Pr(a<T<b)>0$. For example require exactly one point above a small $\epsilon$ with that point in $(.3,.4)$ and lower sum below $.09$, using Markov for the latter. The probability of at least one successful test $a<T_j<b$ tends to $1-(1-\kappa)^m$.

## 3. A disjoint rule on the ordinary integers

Write $x^{>z}=x/S_z(x)$. At test $j$ take all positive $d<t$ satisfying
$$
 d=d^{>z_j},\qquad a<\log(t/d)/v_j<b . \tag{3}
$$
Keep $d$ at this test only if for every $k<j$,
$$
 \log(t/d^{>z_k})/v_k\notin(a,b). \tag{4}
$$
Call the union of the kept families $\mathcal D^{(m)}$. No modulus is kept twice, since earlier cutoffs are larger. Equation (4) tests the earlier conditions by removing factors of the proposed modulus.

For $n=0$ the complete progressions so obtained are **exactly disjoint**. If $d\mid i$, $i\le t$, then $i/d\le t/d<z_j$ at test $j$. Hence $i^{>z_j}=d$, and $i^{>z_k}=d^{>z_k}$ for $k<j$. Conversely, if $j$ is the first test with $\log(t/i^{>z_j})/v_j\in(a,b)$ then this very modulus is selected. The quantity tested differs from $T_j$ at $n=0$ by $\log(t/i)/v_j=o_{\mathbb P}(1)$. Therefore
$$
 \frac1t\sum_{d\in\mathcal D^{(m)}}\lfloor t/d\rfloor
 \ \longrightarrow\ 1-(1-\kappa)^m . \tag{5}
$$
For any other start the left side with $h_d$ replacing the floor has the same limit. Indeed all the moduli satisfy $d<t\exp(-av_m)$ and the rounding cost is at most one per modulus. This determines total incidence **before** deciding which translated rows to keep.

## 4. Transport at an arbitrary normalized start

On a parent row apply the same first-success rule to $s_i$, testing the quantity
$$
 \frac{\log(t/s_i^{>z_j})}{v_j}=T_j-\frac{R_i}{v_j}.
$$
Since the last term tends to zero in probability and all boundaries have probability zero in the limit, the same fraction $1-(1-\kappa)^m+o(1)$ succeeds. At first success choose $d=s_i^{>z_j}$. This satisfies (3) and (4), and $d\mid n+i$. One incidence has thus been chosen per successful row. By (5) **all extra incidences together** cost $o(t)$ for fixed $m$, even if some rows have very high multiplicity.

We check the strict prime cutoff at the child. If $s_i/d$ has a prime $p\ge h_d$, then $\log p\ge a v_j-o(1)$, whereas
$$
 \log(s_i/d)=\log(t/d)+R_i=\log h_d+o_{\mathbb P}(v_j).
$$
Consequently on such rows the entire product through $z_j^{a/2}$ has log $o_{\mathbb P}(v_j)$ in the following precise sense. For any $\epsilon>0$, outside the event $|R_i|>\epsilon v_j$ it has log at most $\epsilon v_j+o(1)$, as one copy of $p$ can be removed. By §2 applied at log scale $a v_j/2$, the limsup probability for this is at most $\Pr(T\le 2\epsilon/a)$, which tends to zero with $\epsilon$. The finite union over $j$ therefore costs $o(t)$ rows. Discard them from the assignment. Both the success test and the discard test are functions of the full label alone.

All other assigned rows now satisfy
$$
 s'_{d,j'}=s_i/d,\quad
 \frac{n_d+j'}{s'_{d,j'}}=\frac{n+i}{s_i},\quad
 \log\frac{s'_{d,j'}}{h_d}-R_i=\log\frac{t}{dh_d}=O(1/h_d). \tag{6}
$$
Here $j'=(n+i)/d-n_d$ is the child index. For two row indices in the same cell, their difference divided by the label is also unchanged. Moreover $i/t$ and $j'/h_d$ differ by $O(1/h_d)$. A child label cell can grow by absorbing extra incidences, but two assigned parent labels of a child cannot merge. If a cell of size $c$ acquires $r$ additional rows, the total change in $\log c$ counted over its inherited rows is $c\log(1+r/c)\le r$. This inequality controls all relative multiplicity changes despite the absence of a uniform bound on $c$.

To verify normalization in the children, first sample an incidence with uniform weight over all slots. On assigned rows the signed log ratio in (6) divided by $\log h_d$ tends to zero in probability by $R_i=o_{\mathbb P}(v_j)$. The discarded incidences have vanishing probability. The same elementary power truncation as in §2 works uniformly over all these children, since the smallest length tends to infinity. Thus the normalized radical log tends to 1 in probability under slot sampling. Its negative deviation has mean tending to zero by boundedness. Its full mean is $1+o(1)$ by counting each prime separately with rounding $O(\sum_{p<h_d}\log p/h_d)=O(1)$ in unscaled units. So its positive deviation tends to zero in mean as well. This proves the length-weighted normalization assertion.

Let $m$ increase sufficiently slowly by diagonal selection. For example, at stage $m$ insist that (5), the assignment proportion and all fixed-stage negligible errors are within $1/m$ of their limits, the mean normalization error is at most $1/m$ and $v_m\ge m$. These can be imposed from a sufficiently large length on at each stage. Then the fraction of unassigned rows vanishes. The family works simultaneously for all fixed macroscopic prime cutoffs because $z_1=t^{o(1)}$. No diagonal selection over the cutoffs is required.

For fixed $\beta$, the event $A_\beta$ on assigned rows is exactly $P^+(d)\le t^\beta$. Use (5)'s rounding argument to calculate the total length of this subfamily at $n=0$, where the cover misses only $o(t)$ rows and the quotient $i/d< z_1$ has no prime above $t^\beta$. The answer is $(\rho_\beta+o(1))t$. To see the existence of $\rho_\beta$ directly, include-exclude the primes above $t^\beta$. At most $\lfloor1/\beta\rfloor$ such distinct primes can occur. The number of tuples of positive length with product at most $t$ is $O_\beta(t/\log t)$, by fixing all but the last and bounding the prime count in the remaining range using the lower cutoff. Thus rounding in each sum is negligible, and reciprocal prime sums give the integrals
$$
 \rho_\beta=\sum_{j=0}^{\lfloor1/\beta\rfloor}\frac{(-1)^j}{j!}
   \int_{\substack{x_k>\beta\\\sum x_k<1}}
     \prod_{k=1}^j\frac{dx_k}{x_k}.
$$
The constant is positive. Indeed choose an integer $k>1/\beta$. Count products of $k$ primes with exponents in $((1-\beta/2)/k,(1-\beta/4)/k)$ and all positive integer multipliers up to $t$ divided by that product. All factors are at most $t^\beta$. Prime reciprocal sums give $\gg_\beta t$ representations, and each integer has boundedly many representations since the primes counted have exponents bounded below. The zero-dimensional integral is 1. This finishes Theorem 2.

## 5. The optimal constants

For any fixed $C$ the full label has no asymptotic atom at $t/C$ in the following uniform sense. The fraction with $s_i/t$ in a width-$\epsilon$ interval about $1/C$ is $O_C(\epsilon+1/t)$ for small $\epsilon$, since each possible value occurs at most $1+2C$ times by spacing. This permits (6) across the strict threshold, including both endpoint conventions.

Let $Z_1$ stand for $V_1(C)$, $D_1(C)$ or $f/t$, using the length of the input under consideration. The corresponding $Z_\beta$ is $V_\beta(C)$, $D_\beta(C)$ or $F_\beta/t$. We claim
$$
 Z_\beta(n,t)=\sum_{\substack{d\in\mathcal D_t\\P^+(d)\le t^\beta}}
 \frac{h_d}{t} Z_1(n_d,h_d)+o(1). \tag{7}
$$
The same formula for $Z_1(n,t)$ uses all $d\in\mathcal D_t$. Indeed on $A_\beta$ the projected label is the full label. The assignment keeps whole cells, and each new slot adds at most one count, including when using a threshold. For distinct counts, compare first with just the inherited occurrences. The label count over all children then equals the number of assigned parent labels in the sector. Extra slots can add new labels but cannot destroy any already present. The small rounding change at the threshold is handled by the preceding no-atom bound.

Off $A_\beta$ at least one factor greater than $t^\beta$ was removed. Apart from $o(t)$ rows, $s_i\le t^{1+\beta/2}$, so $b_i\le t^{1-\beta/2}$. These rows contribute $o(t)$ to either threshold count and at most $t^{1-\beta/2}$ distinct values without a threshold. This verifies (7). The same argument with an arbitrarily small exponent slack gives
$$
 \Pr(b_i>t^u)=\rho_\beta+o(1)\qquad(1-\beta<u<1).
$$

For any $\epsilon>0$, $Z_1\ge\underline Z_1-\epsilon$ uniformly for all sufficiently large lengths with sufficiently small normalization error. Otherwise a diagonal sequence would contradict the definition. The analogous upper bound holds. Hence (7) and its complement give
$$
 \liminf Z_\beta\ge \rho_\beta\underline Z_1,\qquad
 \liminf (Z_1-Z_\beta)\ge(1-\rho_\beta)\underline Z_1
$$
on every normalized sequence. On any sequence with $Z_1\to\underline Z_1$ both inequalities must be sharp, with convergence. Such a sequence exists by diagonal selection. The upper case follows by reversing inequalities. This proves (1), and the displayed probability at $\beta=1/2$, $u=3/4$ proves (2).

Two consequences clarify the quantifiers.

* A normalized sequence saturating $Q_t(C)$ for **one** fixed $C$ would give normalized genuine children of lengths tending to infinity with $V_1(C)\to0$. For every fixed $C$ the proof uses the same threshold. Obtaining $f/t\to0$ needs thresholds tending to infinity or other information.
* If saturation holds for **every** fixed $C$ on the same normalized sequence, children with $f/h\to0$ follow by taking $C$ to infinity slowly and using $f/h\le V_1(C)+1/C$ at child length $h$. A separate argument in the Transfer companion deals with a small projected tail even without normalization of the parent. A hypothetical high-density family saturating all the tests would therefore yield an actual collapsing family at other starts.

## 6. Conditioning on the exact integer made of large prime powers

There is a stronger conclusion than (1). A cutoff $y=y_t$ may vary, even with $\log y=o(L)$, provided
$$
 y\to\infty,\qquad y\le t,\qquad R_i=o_{\mathbb P}(\log y). \tag{8}
$$
Write $H_i=s_i^{>y}$, let $\pi_t(k)$ be the empirical probability of $H_i=k$, and let $\pi_t^0$ be the corresponding distribution at zero. The value $k$ is the actual integer, with powers retained. The labels at $i=t$ for start zero use the strict cutoff as elsewhere.

**Theorem 3.** On any normalized sequence satisfying (8),
$$
 \sum_k|\pi_t(k)-\pi_t^0(k)|=o(1). \tag{9}
$$
The conclusion has a conditional form for the absolute costs. For the three full observables of §5 set, respectively,
$$
 U_i=1_{\{s_i>t/C\}},\qquad
 U_i=1_{\{s_i>t/C\}}/c_{s_i},\qquad U_i=1/c_{s_i}.
$$
Write $l=\underline{\mathbb E U}$, $u=\overline{\mathbb E U}$ and $m_t(k)=\mathbb E[U_i\mid H_i=k]$ on nonempty classes. Then
$$
 \sum_k\pi_t(k)\operatorname{dist}(m_t(k),[l,u])=o(1). \tag{10}
$$
In particular if $\mathbb E U\to l$, then
$$
 \boxed{\ \sum_k\pi_t(k)|m_t(k)-l|\to0.\ } \tag{11}
$$
The same holds at the upper endpoint. These are estimates of **average absolute deviations over all individual values**. One can select any collection of values after seeing the table. No uniform estimate for a single rare value follows.

To prove this, in §2 use $\log y$ in place of $L$ in the construction of $v_j$ and choose $w=o(\log y)$ using (8). The proof works unchanged since $z_1=t^{o(1)}$ and $z_1<y$. On assigned rows $H_i=d^{>y}$. Compare the mass of the children with $d^{>y}=k$ first to $\pi_t(k)$, then by rounding to the same children at start zero, then to $\pi_t^0(k)$. Summed absolute errors cost at most the missing rows, extra slots and rounding already charged. At zero use the exact disjoint cover of §3. This proves (9).

Write $Z_d$ for the whole child average of the chosen observable. As in (7) but retaining the group labels,
$$
 \sum_k\left|\pi_t(k)m_t(k)-
    \sum_{d:\,d^{>y}=k}\frac{h_d}t Z_d\right|=o(1),
 \tag{12}
$$
where all sums over $d$ here are restricted to $\mathcal D_t$. For example, a cell enlarged from $c$ to $c+r$ loses at most $r$ in its inherited total reciprocal count, and new slots cost at most $r$. Each threshold flip is charged to the original thin interval. All these costs are summable across the groups. The weighted sum of $\operatorname{dist}(Z_d,[l,u])$ tends to zero by the uniform bound of §5 and mean normalization. By convexity, (12) and the same mass comparison for the constant observable give (10). At the lower optimum use $|x-l|=x-l+2(l-x)_+$ to obtain (11).

For example, at a positive optimum $\delta_{\rm N}$, on every normalized minimizing sequence, the law of the integer above $y$ in a uniformly chosen **distinct full label** is within $o(1)$ in total variation of $\pi_t^0$. Indeed its probability mass is $\pi_t(k)m_t(k)/(f/t)$ for the last observable. If $\delta_{\rm N}=0$ this division is unavailable. It would be wrong to infer relative control at vanishing density from (11).

### Absolute log deficit and entropy

The cost argument extends to more detailed observables. For example consider the law of
$$
 X_i=\left(i/t,\ \arctan R_i,\ 1/c_{s_i},\ \arctan\log c_{s_i}\right)
$$
on the compact product of the closed coordinate ranges. For any fixed continuous function on this space, its row value can replace $U_i$ in (10)–(12), using its own extrema. Indeed (6) controls the first two coordinates, and the multiplicity estimate of §4 controls the last two in mean on inherited rows. Uniform continuity and boundedness suffice. For the unbounded quantity $\log c$ the unassigned rows alone could cost much more than $o(1)$ in mean. The statement does not discard that error for an unbounded entropy.

There is also a version specifically for arbitrarily slow collapse. Restrict the input class to normalized collapsing sequences, if any exist. Permit the second and fourth coordinates to be $\arctan((R_i-A_t)/B_t)$ and $\arctan((\log c_{s_i}-U_t')/V_t')$ with arbitrary common real centers and scales $B_t,V_t'\ge1$. Take extrema over this entire class including the choices of centers and scales. In each child copy the parent's parameters verbatim. Formula (7) for $f/t$ implies that all but a vanishing fraction of the slots lie in children with vanishing density, by Markov and a diagonal choice of tolerance. Those children remain in the restricted class for applying the uniform limiting bounds. The same proof of (10)–(12) therefore works. One cannot automatically replace the copied centers by functions evaluated at child length.

Here is one useful way to impose several tests at once. Let $\mathcal K$ be the closed convex hull of the possible weak limits of these laws in the chosen class. If the parent laws tend to an extreme point $\nu$ of $\mathcal K$, the conditional laws given any events $H_i\in E_t$ of probability bounded below tend to $\nu$ as well. In fact each conditional limit belongs to $\mathcal K$ by (12) for continuous tests and separation by continuous linear functionals on measures in the weak topology. If the limiting probability is strictly between zero and one, the complementary limit belongs to $\mathcal K$ too. Their mixture is $\nu$, so both equal $\nu$. Probability tending to one is immediate. Subsequence selection takes care of all other cases. Equivalently, for each fixed continuous test the conditional expectations converge in weighted mean absolute deviation to its $\nu$-mean, by selecting the sets of positive and negative deviations. This is conditional independence in the limit for extremal laws. It does not supply an extremal law with any prescribed nondegeneracy or rate of collapse.

## 7. A sharp failure at small thresholds

Take $a=\lceil t/2\rceil$ and impose $n\equiv-a$ modulo a power above $t$ of every prime below $t$. For $i\ne a$ we have $s_i=|i-a|$ exactly. The central row contributes at most one new label. Its log radical is $O(t)$, so its contribution to $\mathcal N$ is $O(1/L)$. The remaining table is normalized by the bounded average deficit of $\log(|i-a|/t)$ away from the center and the bounded average extra prime-power log. In particular
$$
 f/t\to1/2,\qquad V_1(C)\to(1-2/C)_+ .
$$
Each absolute value away from zero occurs at most twice. Counting the $t^\beta$-smooth integers through $t/2$ and through $t/C$ when $C>2$ by the same argument as in §4 gives
$$
 Q_t(n;C)\to(1-\log2)\min(1,2/C)
$$
at the square-root cutoff. Thus **every** fixed $1<C\le2$ admits complete saturation even at density $1/2$. For larger $C$ this centered example and the randomized control supply different lower bounds for the supremum in (2). A proof of a strict deficit must choose $C>2$. The example by itself gives no saturation for unbounded $C$.

