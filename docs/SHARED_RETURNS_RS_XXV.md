# Erdős #461 · Rising Sea XXV
## Disjoint sets of physical outputs with a fixed prime for each query

Research manuscript. We prove a constraint on reuse **between** assignments and on the simultaneous use of actual input rows. The uniform linear bound remains open in this work.

### 1. A packing on the original interval

Take integers $n\ge0,T\ge3$. Use $1\le i\le T$ and put
$$
 s_i=\prod_{p<T}p^{v_p(n+i)},\qquad X_i=\log\operatorname{rad}(s_i),
 \qquad f=\#\{s_i\},\quad L=\log T,\quad Y=T/f,\quad R=\log Y.
$$
A collapse means $Y\to\infty$. Normalized means $\log s_i/L\to1$ in probability at a uniform row. The quotient reduction in [XXIV §13](https://github.com/RexHannes/Erdos-461-Proof-/blob/3468c3d05d581cbf3627f9fe73b2a67e998c664d/docs/ROUGH_DIVISOR_FLOW_RS_XXIV.md) passes from collapse to normalized collapse. The new $T,n,Y$ are measured on the resulting interval. No preservation of a rate is needed below.

For a repeated full label $s$, write
$$
 F_s=\{x:s_x=s\},\quad m_s=|F_s|,\quad H_s=T/s,\quad D_s=\log H_s,
 \quad K_s=\max(1,H_s/(D_s m_s)),\quad I_d=\{j:d\mid n+j\}.
$$
Two occurrences differ by a multiple of $2s$ since the remaining cofactors are odd. In particular $E=\{j:X_j>L\}$ consists of singletons and $|E|\le f$. Use
$$
 \gamma=1/2,\quad\lambda=\gamma/100,\quad
 D_0=\exp(\sqrt Y/4),\quad k=\lfloor Y^{\lambda/100}\rfloor .
$$
The small exponent allows a direct proof even for polynomially many assignments. We do not optimize it.

Divide each $F_s$ in increasing order into four consecutive quarters, rounding sizes by at most one. At a triple of increasing rows $a<b<c$ from three distinct quarters, the physical output is $j=a-b+c$. Its type lists the three quarters. For types $134,234$ the query is $x=a$ and the shift is $c-b$. For $123,124$ it is $x=c$ and the shift is $a-b$. A shift is popular if its oriented difference occurs at least $m_s^2/(H_sD_s^{10})$ times between the designated quarters. An exchange consists of two such triples of the same type and different names $s,t$, with popular shifts and the **same** $j$ and odd prime $p\nmid st$ such that $j\in I_{sp}\cap I_{tp}$. One triple is designated first. Its query is the distinguished input of the exchange.

**Theorem 1 (simultaneous assignments).** On any normalized collapse there is a set of physical positions
$$
              \mathcal O\subset E\cup B,\qquad
              |B|\ll T\exp(-c\sqrt Y)=o(f)                         \tag{1}
$$
with $c>0$ absolute. There are $6k$ matchings indexed by $(i,h)$, $1\le i\le6$, $1\le h\le k$. All use the same arithmetic table.

* Within each matching every input row is used at most once, in any of the six roles. The mean number of unused rows per matching is $o(T)$. No unordered pair of input rows occurs together twice in the entire construction.
* All outputs belong to $\mathcal O$. **No physical position used by one matching is used as output by any other matching**, even for different labels and different primes. In fact no **full output label** can be used by two different matchings. Inputs can be taken outside $\mathcal O$.
* Each original row has a phase $i$. Apart from $o(T)$ rows, $x$ is the distinguished input in $(1-o(1))k$ matchings of its phase, with the same extension prime $p_x$ throughout. Its own full name $s=s_x$, quarter and sign are fixed. This supplies that many different true distances. If $t$ ranges over its matched partners, the integers $t/(s,t)$ exceed 1 and are **pairwise coprime**. Thus even after all choices have been made, a fractional divisor cover by divisors $d>1$ of these integers has weight at least the number of successes of $x$.
* At the $(j,p,\mathrm{type})$ of each exchange there is a list of full names containing both names, each realized by genuine triples of that type with that output and prime. In fact we can insist that at every used cell there are at least the stated list size in **actual exchanges of that same matching**, including a prescribed one, all names of those exchanges mutually separated and with the common low part. Section 7a proves this extra assertion. In particular all their input rows are distinct.

Here are the sizes and absolute product guarantees. In the short-line part $D_s\le D_0$ the list can have $\lfloor Y^{.45}\rfloor$ names with common full low part through $Z$ defined in §3, pairwise separated as in (3) below. Every position on the entire retained line belongs to $E$. This part uses the translated restriction estimate from XXIV §11, rederived in §9. The large-$D$ part $D_s>D_0$ uses neither normalization nor the translated restriction bound. It works on this population of **any** collapse. For $V\le D_s<2V$ dyadic put $J=\sqrt V$. The list can have $\lfloor J^{1/4}\rfloor$ names with common low part through $\exp(J^{.05})$. Its actual output satisfies
$$
              X_j\ge L-2J+J^{.05}-O(\log\log D_s).                 \tag{2}
$$
These positions lie in $B$. We do not assert $X_j>L$ here. Section 8 quantifies the required reuse and gives a separate exact singleton statement.

### 2. How the proof works

First construct a symmetric weighted exchange law. Degrees will be measured in units of one use of an original row. At almost every row the distinguished role has weight close to $1/6$, and the other roles together have weight close to $5/6$. We need control of the mass at one output even **conditional on a particular distinguished row and a particular prime**.

We then fix the phases of the rows, a prime for each distinguished row, and a partition of the physical outputs. These choices could upset the five other degrees. A second-moment argument in §6 allows all three at once. Only afterwards do we pack actual exchanges, forbidding every previously used input pair. In the diffuse part we additionally forbid reuse of the relative prime supports selected in earlier rounds. The proof keeps the physical position as a label on an edge. We cannot impose unit capacity at that label within a matching.

### 3. Short lines and the audit of the simultaneous-prime argument

Here are details of the inputs, including which earlier results we use. We abbreviate $H_s,D_s,K_s,m_s$ by $H,D,K,m$. In either part discard singleton inputs and $D<.9R$, losing at most $(2+e^{.9R})f=o(T)$ rows. The one-dimensional upper sieve gives $m\ll H/D$ on the consecutive cofactor interval, so $m\asymp H/(DK)$. Also $s/\operatorname{rad}s$ is tight in probability. The proportion with a square above a fixed prime cutoff $M$ is at most $\sum_{p>M}p^{-2}+\pi(T)/T$, and individual valuations at finitely many primes are tight by interval counts. No untruncated first moment of those valuations is needed.

For $D\le D_0$ set
$$
 r=\lceil100/\gamma\rceil,\quad \kappa=\gamma/(100\cdot 2^{4r}),\quad
 A=\min(Y^\kappa,L/(100r)),\quad U=e^A,\quad
 Z=\exp\big(\min(Y^{\kappa/2},\sqrt{LR})\big).
$$
Normalized collapse gives $R=o(L)$ by the spacing estimate. Thus $R=o(\log Z)$ and $\log Z=o(A)$. Separation at $U$ means
$$
             \min(s/(s,t),t/(s,t))>U.                              \tag{3}
$$
Discard $D>L/(100r)$, $s/\operatorname{rad}s>1+R$, $s_{\le Z}>U$ and $K>\min(Y,(\log D)^2)$. Here $s_{\le Z}$ includes powers. The first three omissions cost $o(T)$ by normalization, tightness and the expected first-power log $O(1+\log Z)$ through $Z$. On $V\le D<2V$ the harmonic sum of all possible $1/s$ is at most $1+V$. The mass with $K>C>1$ is $O(T/C)$ there. There are $O(1+\sqrt Y)$ dyadic layers and the $(\log V)^{-2}$ tail is summable. Thus the last omission also costs $o(T)$. This choice uses a contiguous subset of the handoff's harmonic budget.

Use primes $H/(2W)<p\le H/W$, $W=Y^\lambda K^{1+\lambda}$, writing $P\asymp H/(WD)$ for their count and $w$ for the dyadic floor of $W$. We have $W\le H^{.02}$ eventually, $Y^\lambda\le W/K\le Y^{2\lambda}$. The fraction dividing $s$ is negligible on deleting $o(T)$ rows. In a layer they exceed $e^{.8V}$, and the expected count of factors in $(e^{.8V},e^{2V}]$ below $T$ is bounded by interval counts. Discarding counts above $e^{V/4}$ costs a summable tail. Denote the union of candidate prime sets by $\mathcal P$. It has reciprocal mass $O(1+\sqrt Y)$ by Mertens.

For $M_j=\#\{p\mid n+j:p\in\mathcal P\}$ and $T_j^*=\#\{d\mid n+j:d\le4U\}$ any set of size at most $f$ satisfies
$$
                  \sum_j M_j(T_j^*)^3\ll T Y^{-.98\gamma}.          \tag{4}
$$
Indeed $\|M\|_{4r}\ll_r 1+\sqrt Y$ in probability normalization by expansion, since every product of $4r$ relevant primes is below $T$. Also
$$
 \mathbb E(T_j^*)^{4r}
 \le 2\sum_{d_i\le4U}1/[d_1,\ldots,d_{4r}]
 \ll_r(1+A)^{2^{4r}-1}
$$
by the lcm Euler product, as $(4U)^{4r}<T$. Apply Hölder to the set indicator and the four factors, losing $1/r+3\kappa(2^{4r}-1)/(4r)<.02\gamma$ in the exponent. This extra third power pays for requiring an identical low part.

At first take one representative per occurring full name $v$. Group the directions $sp\mid v$ by $(v,p,w,s_{\le Z})$. For fixed $s$ at most $(T_j^*)^2$ members fail (3), since the two reduced ratio components are then both at most $4U$ and divide $n+j$ at the representative. Erase any group of fewer than $4q(T_j^*)^2$ names, $q=\lfloor Y^{.45}\rfloor$, removing all its pairs $(s,p)$ at all their positions. Repeat to exhaustion. Each group empties permanently. The charge per pair is $m/P\ll Y^{2\lambda}$. There are at most $T_j^*$ low parts and $O(1+R)$ width bins. By (4) the total charge is $o(T)$, even allowing another $O(1+R)$ factor. Whenever a name loses more than a slowly vanishing fraction of primes, drop it, charging only its own earlier primary failures. The threshold can tend to zero slowly enough that the discarded row mass is $o(T)$. Later failures of groups are still charged just once.

At each slot of each remaining line a separated partner $t$ exists. Since $p\nmid st$,
$$
 \operatorname{rad}s_j\ge\operatorname{rad}[sp,tp]\ge
       sp\frac{t}{(s,t)}(1+R)^{-2}> T e^{A/2}.
$$
Thus **now** these slots are singletons. Counting slots as if this were known at the start would leave a gap.

For each type use independent uniform draws from its three quarters. Write $\pi_s(j)$ for their output law in physical coordinates. Below we take sublaws by deleting triples without renormalizing. The short-line Fourier estimates are recorded with their proofs in the appendix and in the Returns companion §§2–3. In brief, for $v_0=2+\lambda$, $B_0=K^{v_0/2}$, the quotient-coordinate law $\mu$ of each quarter satisfies $\int|\widehat\mu|^{v_0}\ll B_0/H$. Sampling at the nonzero fractions modulo the candidate primes costs $O(H\log(2W)/W)$ times that integral on average over $p$. The resulting mean $O(B_0\log(2W)/W)$ tends to zero. Finite Fourier inversion and Young's inequality give the following facts after dropping $o(P)$ primes per name.

1. For each role, conditional on its input row, $p$ times the return probability to that line is $1+o(1)$ in mean absolute error over the role.
2. We may clip triples so that each two-role probability at its specified sum or difference is at most $B_0Y^{\lambda/4}/H$. The lost line mass is $o(1/p)$. The proof samples the convolution of the first role with $H$ times the square of the two-role law. Its nontrivial frequency contribution on average is $O(B_0^2\log(2W)/W)=o(B_0)$. First clip in the mean, then discard the exceptional primes.
3. Retain popular shifts and slots of remaining type mass at least $3/(HR)$. These deletions cost $O((D^{-10}+1/R)/p)$. The peak is $O(B_0/H)$ by Hölder. The preceding conditional mean statement still holds.

Give each surviving triple its original probability multiplied by
$$
                           m p/(12P).                               \tag{5}
$$
Split the marked groups by $(j,p,w,s_{\le Z},\mathrm{type})$ and dyadic bin of the slot's total type weight for that name. The latter lies between $c/(KR)$ and $C K^{\lambda/2}$ by (5), giving $O(1+R)$ choices. Repeat the previous erasures interleaved with the complete-line test. The marked charges use (4) on the singleton set. All the charge bounds remain $o(T)$. Every surviving group admits a separated list of size $q$ containing **any two already separated** members, by greedy extension. Under its normalized weights, the forbidden neighborhood of a member has mass at most $1/q$. The point of the weight bins is to obtain this last fact.

### 4. A small physical target for the entire diffuse remainder

Now use $D>D_0$ with $V\le D<2V$ dyadic, $J=\sqrt V$, and **in this part only** $U=\exp(J^{.05})$. Use $\lfloor J/\log 2\rfloor$ adjacent factor-two prime intervals below $H e^{-J}$, so
$$
             e^J\le H/p\le e^{2J},\quad
             \sum_p(\log p)/p=(1+o(1))J .
$$
The following details justify simultaneity over any number of layers. Discard $K>(\log D)^2$, $s/\operatorname{rad}s>\log V$, $s_{\le U}>\exp(J^{.075})$, and more than $(\log V)^3$ prime factors in $(U,\exp(4J)]$. They cost $o(T)$ by the harmonic estimate, tightness and first-moment bounds $O(J^{.05})$ and $O(\log V)$ for the respective first-power log and count. For the power correction use tightness once at the smallest cutoff. The other per-layer tails are summable over dyadic $V$. We may discard names with more than $(\log V)^2$ prime factors in the candidate union $(e^{V/2},e^{2V}]\cap(1,Te^{-J}]$ by its bounded reciprocal mass and interval counts, then exclude $p\mid s$.

Two estimates are useful here. For each type the output law has peak $O(K^3/H)$. Indeed at a fixed quotient output $u$ the three cofactor forms on a two-dimensional box are $x,y,u-x+y$. They exclude $3\ell+O(1)$ residue pairs at each prime $\ell$, uniformly in $u$, by transversality of the three lines. The dimension-three upper sieve, ignoring primes through 5, gives $O(H^2/D^3)$ choices. At squarefree modulus $d$ the remainder is $O(3^{\omega(d)}(H+d))$ by counting residue pairs, sufficient at level $H^{1/4}$. Divide by the three quarter sizes. This uses only actual full inputs.

For any one fixed input in any role the remaining two independent quarters give probability $P_x(p)$ of the output lying on the line. In a block $(P,2P]$,
$$
 \sum_{P<p\le2P}\log p\,|P_x(p)-1/p|
       \ll D(P^2+H)/(P m)\ll D^2 K(e^{-J}+e^{2J}/H)=o(1).         \tag{6}
$$
To see this, in quotient coordinates the nonzero fractions $h/p$ are $1/(4P^2)$ separated. For a quarter transform $G$, summing its square modulus on those fractions costs $O((P^2+H)/m)$ by integration on disjoint arcs and the derivative bound $\|G'\|_2\ll H\|G\|_2$ after translation. Apply Cauchy to the two transforms in finite Fourier inversion. This works for the actual translated line and uniformly in the fixed input.

Weight each triple per prime by its probability times
$$
                          m\log p/(12J).                            \tag{7}
$$
Remove unpopular shifts and sites below $1/(HD)$ in remaining type probability, at cost $o(T)$ by the same slot argument as in §3. Here is the additional restriction that gives (1). In each layer let
$$
 \mathcal Q_V=\{\ell\text{ prime}:U<\ell\le\exp(J^{.95})\},
 \qquad \mu=.90\log J,\quad h_0=\lceil1.98\mu\rceil .
$$
Require the source and quotient counts detailed below separately. Thus at least $h_0$ of these primes divide $n+j$ at every retained mark. Let $B$ be the union of these tests over all $V>D_0/2$ in range, including all rows passing even one test. Here only layers meeting the large-$D$ range are used. Indeed at least $.99\mu$ primes come from the source and at least $.99\mu$ further primes from $(n+j)/(sp)$, up to losses estimated as follows.

On any interval of length at least $e^J/2$ the twentieth centered moment for the count in any subset of $\mathcal Q_V$, centered at its reciprocal sum, is $O((1+\mu)^{10})$. Compare to independent divisibility indicators. The error is $O((1+\mu)^{20}\exp(20J^{.95}-J))$ by counting each product. Every surviving centered independent term has at most ten different primes. Thus the source failures have proportion $O((\log J)^{-10})$ per layer. The same estimate applies on each line to the cofactor after excluding primes already in the source, whose reciprocal mass is $\le(\log V)^3/U$. The peak bound costs $K^3\ll(\log D)^6$ on that line, still giving $o(1/p)$ lost probability. Initial low-mass trimming can equivalently be done after this test.

On the original interval let $b_j$ count these primes. The truncated inequality
$$
 1_{b_j\ge h_0}\le 2^{-h_0}\sum_{i=0}^{h_0}\binom{b_j}{i}
$$
and the reciprocal mass $\mu+o(1)$ give $\Pr(b_j\ge h_0)\ll 2^{-h_0}\exp(\mu+o(1))\ll J^{-.33}$. Products in this expansion are $\le\exp(h_0J^{.95})<T$. Summing $V^{-.165}$ over the dyadic tail proves (1). The test for membership in $B$ is constant on every full fibre.

Group marks by $V,p,j,\mathrm{type}$, exact $s_{\le U}$, $s/\operatorname{rad}s$ and number of distinct prime factors in $(U,e^{4J}]$. Distinct members are separated at $U$. Indeed if one reduced quotient is at most $U$, equality of the low parts forces that quotient to equal 1. The other is then $\le e^J$ by the common prime window. A new prime would increase the rank, and extra powers change the power correction. Each individual weight is at most $C(1+\log V)^4/J=:B_V$ by (7) and the peak estimate. Erase groups of total weight below $\lfloor J^{1/4}\rfloor B_V$. Their summed cost is
$$
 \ll T\sum_{V>D_0/2} (1+\log V)^8 J^{1/4+.075-1}=o(T)               \tag{8}
$$
over dyadic $V$. Indeed the number of low colours at $j$ is at most the number of divisors of $n+j$ up to $\exp(J^{.075})$. Pair each such divisor with the candidate prime $p$. They are coprime with product below $T$, so their mean joint count is $O(J^{.075})$. This proof of (8) does not even use rarity. Every remaining group has normalized weights at most $1/\lfloor J^{1/4}\rfloor$. The lcm argument from §3 gives (2). We have erased **marks** here, not the remaining portions of whole lines. The Diffuse companion gives separate statements for pruning lines and for shorter windows.

### 5. Symmetric exchange and the bounds needed for pinning

In each surviving group normalize its name weights to $\rho_s$. Couple two names with both marginals $\rho$, supported on separated pairs, with joint weights at most $4\rho_s\rho_t$. To verify this, for sets of masses $a,b$ with $a+b>1$, suppose $b\ge1/2$ by symmetry. The permitted capacity across the two sets is at least $4a(b-o(1))\ge a+b-1$, since each name forbids $o(1)$ mass. These are the max-flow cuts. Symmetrize the coupling. Multiply by **half** the group weight, draw the two triples independently conditional on their names and mark, and distinguish the query in the first triple. This gives nonnegative weights on ordered exchanges. Forgetting the order recovers the original triple weights as endpoint marginals. Every allowed pair extends to the stated list by §§3–4.

Write $d_x$ for total weight through $x$, and $a_x$ for weight distinguishing $x$. Then
$$
                \sum_x(|d_x-1|+|a_x-1/6|)=o(T).                    \tag{9}
$$
Each row belongs to three types and is the query for exactly one type. Each type gives degree $1/3$ in its role, up to summed error $o(T)$, by quarter sizes, (5) and §3, or (6)–(7). Orienting halves the query weight. All erasures above have total cost $o(T)$ or omit $o(T)$ rows before forming these laws.

Set $\xi=Y^{-\lambda/2}$. Below absolute constant factors in $O(\xi)$ are harmless. We give details of the pointwise bounds because small codegrees before revealing the prime would be insufficient afterwards.

* Discard a distinguished $(x,p)$ slice if its conditional type probability on the line after the preceding deletions, multiplied by $p$, is below $1/2$. Its **original** conditional probability means the sum over the other two independent rows with $x$ fixed, without renormalizing after erasures. For the diffuse part also discard if $p$ times the pre-erasure probability exceeds 2. The total weight removed is $o(T)$ by the mean absolute error in §3 and (6) averaged with $(\log p)/(Jp)$, including all lost mark mass. Retain only distinguished rows with remaining $a_x\in[1/12,1]$, costing $o(T)$ by (9).
* Before any further trim, write $\nu_{xp}$ for the probability law in such a distinguished slice. For each output $j$ and each other specified input $y$,
$$
       \nu_{xp}(\mathrm{output}=j)\ll\xi,\qquad
       \nu_{xp}(y\text{ used})\ll\xi.                              \tag{10}
$$
  For a short line the first bound is at most $2p B_0Y^{\lambda/4}/H\le2Y^{-3\lambda/4}$ by clipping. For a diffuse line it is $O(p/m)\ll D K e^{-J}$. In the first triple a prescribed second input allows at most $O(H/p)$ choices of the third, hence probability $O(H/m^2)$. In the partner triple a fixed row conditional on name $t$ and output has probability $O(H_t R/m_t^2)$ or $O(H_t D_t/m_t^2)$, respectively, by the mark thresholds and at most $O(m_t)$ completions. These bounds are $O(\xi)$ since $D_t\ge .9R$ and $K_t\le(\log D_t)^2$. Only conditioning on the first distinguished row and prime was used.
* In the full unpinned graph, weight at any given input and output together is $O(\xi)$. In any type and role, the per-slot bound on a conditional two-input sum in §3, multiplied by $O(p/P)$ and summed over its primes, gives this for short lines. For diffuse lines use $O(1/m)$ times $\sum_p O(\log p/J)\ll H D e^{-J}/J$. All are uniform. The total weight through any two distinct inputs is $O(\xi)$ after trimming degrees above 2. For the same name it is $O(H/m^2)$ by summing the $(H/p)+O(1)$ completions over primes in (5) or (7). For different names, conditional on one triple in the original coupling, the specified row on the other side has the partner bound just proved. For this argument trim vertices of degree above 2 in the **original** graph, so subsequent deletions can only decrease the bound.

Delete all edges touching such high-degree vertices or touching $\mathcal O=E\cup B$ as an input. This costs $o(T)$ by (9) and (1). The order of this last operation is important. Sample the prime according to its relative mass at the distinguished row **before** this last operation, and use $\nu_{xp}$ with the deleted edges zeroed, without conditioning again. The resulting subprobability still satisfies (10). The expected weights still satisfy (9). In particular the trimming cannot create a heavy atom.

**Keeping all occurrences of a full output label together.** The first part of (10), and the unpinned input-output bound, also hold with a prescribed full output label $v$ in place of a prescribed position. On the short side this is immediate by the singleton assertion. On a diffuse line supporting such a marked label put $d=v/(sp)$. The cofactor test of §4 requires at least one prime above $U$ not in $sp$, so $d>U$. Every position of this label on the line has index in one residue class modulo $d$, giving at most $1+H/(pU)$ possible sites. Thus (10) costs at most $O(DK(e^{-J}+1/U))$ there. For the unpinned bound sum the same site counts times $O(1/m)$ with weights $O(\log p/J)$ over candidate primes. Since $\sum_p(\log p)/p\ll J$ and $\sum_p\log p\ll H D e^{-J}$, this costs $O(D^2K(e^{-J}+1/U))$. Both are $O(\xi)$, also for the alternate diffuse parameters of §8a. This step is specific to actual integer labels and the **separate** cofactor test.

### 6. Simultaneously fixing primes, phases and physical outputs

For every eligible $x$ independently pick its prime from §5. Give its sampled slice total multiplier $a_x$ from before the last trim, retaining the zeroed entries. This recovers the trimmed exchange weights in expectation. Give every row an independent uniform phase in $\{1,\ldots,6\}$. For phase $i$, keep ordered edges whose distinguished row has phase $i$ and whose other five rows have other phases, multiplying by
$$
                        c_* =6(6/5)^5 .
$$
Finally colour each **distinct full output label** of positions in $\mathcal O$ independently and uniformly with a pair $(i,h)$ among the $6k$ possibilities, giving every position of that label the same colour. In graph $(i,h)$ retain only that colour and multiply by $6k$. Choices are made once. In particular there is no fresh colour draw for another name at $j$.

For each of the $6k$ resulting weighted graphs let $d(u)$ and $d(u,v)$ denote degree and distinct-pair codegree. We claim, uniformly in the graph index,
$$
        \mathbb E\sum_u |d(u)-1|=o(T),\qquad
        \mathbb E\sum_{u<v}d(u,v)^2=O(k^2\xi T).                   \tag{11}
$$
For clarity here are the variance details.

1. Before phases, the expected total weight is $O(T)$. For each fixed pair of inputs, its weight is a sum of independent contributions indexed by the distinguished row. Each is at most $O(\xi)$ by (10), since at least one of the two inputs is different from that row. Its mean **in total** is also $O(\xi)$ by §5. Thus the sum of second moments over pairs is $O(\xi T)$, since the sum of their means is $O(T)$. The identical reasoning applies to input-output-label pairs by the strengthened form of (10) below. Taking subsets and multiplying by $c_*6k$ proves the second assertion of (11).
2. Before phases, the weights at an input in the other role have summed variances $O(\xi T)$ by (10) and independence across distinguished rows. The distinguished weight was deterministic until the final trim, whose total expected cost is $o(T)$. Thus each of the two role profiles has expected summed absolute error $o(T)$ from $5/6,1/6$, respectively.
3. Condition on the prime choices and the phase of a single input $u$. If that phase is $i$, the expected degree after phase selection is $6$ times its distinguished weight. Otherwise it is $6/5$ times its other weight, since one of the five other rows must be distinguished and the four remaining ones must avoid phase $i$ as well. Two incident edges have independent phase tests given this conditioning unless they share another input. The conditional variance is bounded by $C\sum_{v\ne u}d_{\rm pre}(u,v)^2$ using the before-phase codegrees. This costs $O(\xi T)$ in summed expectation.
4. Conditional on phases and primes the colour step has mean the phase graph degree. Its summed variance costs $O(k\xi T)$ in expectation, by grouping all contributions with the **same** full output label before squaring and using the input-output estimate of step 1. Cauchy–Schwarz proves (11).

Delete edges incident to degrees above 2, and those containing any distinct pair of codegree greater than $\delta=Y^{-\lambda/5}$. The expected weight lost per graph is $o(T)$ since $k^2\xi/\delta=o(1)$. Consequently choices exist for which the mean summed degree error over the graphs is $o(T)$ and every resulting graph has maximum degree at most 2 and codegree at most $\delta$. Only a vanishing fraction of graphs need be set aside to make the degree errors uniformly $o(T)$ on the rest. An unused graph is an empty matching. We did not take a union bound over $T$ rows or demand a rate in (9).

### 7. Packing with the whole previous history forbidden

Run through the graphs in any order. Before each matching forbid all pairs of inputs used together in any earlier selected exchange. There are $O(kT)$ of them. This costs $O(kT\delta)=o(T)$ in the current graph, irrespective of history.

Write $a_t=t/(s,t)$ for a partner relative to $s$. At an actual marked position $j$,
$$
                  a_t\mid (n+j)/(sp)
$$
because $t\mid n+j$, $p\nmid t$. The quotient on the right is odd, by the three odd input cofactors and odd $p$. Hence for two positions $j,j'$ from the same $s,p$ with partners $t,u$,
$$
               2(a_t,a_u)\mid |j-j'|/(sp).                         \tag{12}
$$
This verifies the proposed extra factor 2. It does not follow from full-line divisibility alone. In the short-line case every prime dividing $a_t$ exceeds $Z$, which eventually exceeds $2W+1$. Different colours force distinct outputs, so (12) already gives the desired coprimality. In fact it holds for all partner lists at distinct sites on such a line.

In the diffuse case the outputs for one distinguished $x$ still lie on a fixed line, by prime pinning. Every earlier partner for $x$ has at most $(\log V)^3$ distinct relative prime divisors up through $e^{4J}$, and these are all above $U$. A larger prime cannot recur at a different position. To avoid repeating even one smaller prime, forbid the corresponding congruence classes in the line index. The number of forbidden slots for this $x$ is at most
$$
                 k(\log V)^3(1+H/(pU)).
$$
Each slot, **before** phase and colour factors, costs $O(p/m)$ by (10). After both factors the total per distinguished row is at most
$$
               O(k^2(\log V)^3 D K(e^{-J}+1/U))=o(1)
$$
uniformly, since $V>D_0/2$. Thus this further adaptive deletion costs $o(T)$ per graph. Such a calculation would be invalid if the prime were resampled at each success.

For completeness the rounding fact used now is this. A weighted fixed-uniformity hypergraph on $T$ vertices with maximum degree 2, distinct-pair codegrees $o(1)$ and summed absolute degree error $o(T)$ from 1 admits a matching missing $o(T)$ vertices. One direct proof activates independent Poisson copies of edges with means $\theta$ times their weights. Keep isolated copies and retire all vertices touched. For edge size $l$ multiply weights on surviving edges by $\exp((l-1)\theta)$ and trim degrees over 2. For fixed $\theta$ and fixed round count the codegrees remain $o(1)$. The survival probability of any fixed set of at most $2l$ vertices is the exponential of $-\theta$ times the sum of their degrees up to a uniform $o(1)$ error, by inclusion-exclusion on incident weights. Conditional on one vertex surviving, the analogous formula omits it. The conditional variance of its surviving incident weight is $o(1)$ because pairs sharing a further vertex have weight product sum $o(1)$ and all other conditional covariances are $o(1)$ times the weight product. The conditional mean error after rescaling costs $o(T)$ in sum, since each neighbor's degree error is weighted in this sum by at most a constant times its degree. Trimming also costs $o(T)$. This proves the induction in expectation. Each round loses $O_l(\theta^2 T)$ touched vertices to conflicts, and the expected number untouched after $b$ rounds is $e^{-b\theta}T+o(T)$. Use $b=\lceil\log(1/\theta)/\theta\rceil$ and then let $\theta\downarrow0$. The Returns companion §5 gives the full version with tag counts. Uniformity over the graphs follows by contradiction along a worst sequence.

Apply this fact to each surviving graph after the history deletions. In phase $i$ every covered row of phase $i$ must be distinguished. The total number of missed distinguished uses is $o(kT)$, and Markov gives the assertion for all but $o(T)$ rows. No orientation changes for a fixed query. Distinct outputs thus give distinct absolute distances. Each $d>1$ can cover at most one of the resulting pairwise coprime relative factors, which proves the fractional assertion. This proves the packing up to the assertion about simultaneously matched lists.

### 7a. Many separated exchanges actually used at each output and prime

The following extra trimming and rounding conditions can be imposed in §§6–7. An endpoint tag is $(s,p,j)$ on either side of an exchange. At most two such tags are carried per edge. Before phase and colour selection, the total random weight $Z_e$ of tag $e$ is a sum over independently pinned distinguished inputs. Each contribution is at most $C\xi$ by the output bound of (10). Hence
$$
 \sum_e\operatorname{Var} Z_e\ll\xi T,\quad
 \mathbb E Z_e\ll
 \begin{cases}
      Y^{\lambda/2}&\text{short},\\
      (1+\log V)^4/J&\text{diffuse}.
 \end{cases}                                                       \tag{13}
$$
The second bounds follow from the original endpoint marginals in (5) and (7), summed over types. Drop edges on tags with $Z_e>2\mathbb E Z_e+\sqrt\xi$. The expected lost weight is $O(\sqrt\xi T)$, since on the offending event $Z_e\le 2(Z_e-\mathbb E Z_e)^2/\sqrt\xi$. This is before the random phase and colour steps, so the expected loss in each final graph is the same. Add this loss to the selection criterion of (11).

After the bounded phase multiplier and the $6k$ colour multiplier the maximum tag weights are $o(A_e)$ for the integer caps
$$
              A_e=\lceil kY^\lambda\rceil\quad\text{short},\qquad
              A_e=1\quad\text{diffuse}.
$$
For the latter use $J\gg\exp(\sqrt Y/8)$ and $k\sqrt\xi=o(1)$. These caps can be imposed in the matching in §7. Indeed over any fixed number of rounds the activations of a tag of initial weight $b_e$ are dominated by a Poisson variable of mean $O_{\theta,b}(b_e)$ by generating every possible activation at the maximal prescribed rescaling before any thinning. Drop all matching edges on tags exceeding their cap. The second factorial moment bounds the expected loss by $O_{\theta,b}(\sum_e b_e^2/A_e)=o(T)$ since $\sum_e b_e=O(T)$. This also holds at cap 1. Take the limits in the order in §7.

For a short-line matching, at fixed $(j,p,w,\mathrm{type},s_{\le Z})$ erase all exchanges if their count is below $4q A_e(T_j^*)^2$. The total loss is
$$
 \ll (1+R) q\lceil kY^\lambda\rceil T Y^{-.98\gamma}=o(T)
$$
by (4). Each chosen exchange excludes at most $2A_e(T_j^*)^2$ by proximity to its two names. Greedy selection starting with any one therefore gives the asserted $q$ exchanges, all $2q$ names separated.

For a diffuse matching, take the exact groups of §4 and erase groups with fewer than $\lfloor J^{1/4}\rfloor$ exchanges. A crucial extra saving now comes from charging groups only at the rare outputs. Write $\tau'_j$ for the number of divisors through $\exp(J^{.075})$ having all prime factors $\le U$, including 1, of $n+j$. Write $M_{j,V}$ for the number of prime factors from the allowed union in $(e^{V/2},e^{2V}]\cap(1,Te^{-J}]$. Then
$$
 \sum_j1_{b_j\ge h_0}\tau'_j M_{j,V}\ll T J^{.075-.33}.             \tag{14}
$$
Use the same positive binomial expansion as in §4. The low divisor, the at most $h_0$ intermediate primes, and the extension prime are coprime across the three ranges. Their product is at most $Te^{-J}\exp(J^{.075}+h_0J^{.95})<T$ eventually. Thus the number of hits is at most twice $T$ divided by this product. The three reciprocal sums cost $O(J^{.075})$, $O(J^{-.33})$ including the binomial prefactor, and $O(1)$ respectively. This is where an estimate on ordinary physical rows is used **after** controlling the tag loads.

Summed over dyadic layers, the cost is
$$
 O\left(T\sum_{V>D_0/2}(1+\log V)^4 J^{.25+.075-.33}\right)=o(T).
$$
The slack is positive because $.90(1.98\log2-1)>.33$. The tag cap 1 makes all the names different at the cell, hence they are mutually separated. These last group deletions are disjoint and leave the required number of covered vertices in the mean. This proves the stronger assertion of Theorem 1.


### 8. Consequences and an obstruction to the last inference

**A required lower bound on one-shot congestion.** Over the $6k$ matchings the total number of exchanges is $(1-o(1))kT$. Their combined output set has size at most $f+o(f)$. An output appears in only one matching. Even after inspecting all matchings, for any $b=o(kY)$ the exchanges at positions of load at most $b$ number at most $b(f+o(f))=o(kT)$. If both source populations are counted separately the same conclusion holds for the small-$D$ outputs alone, in absolute error. For large-$D$ outputs the stronger threshold $b=k\exp(c\sqrt Y/2)$ is permitted by (1). For each fixed $0<\varepsilon<1$, at most an $\varepsilon+o(1)$ fraction of all exchanges can be at outputs with load $\le\varepsilon kY$.

Thus the label budget has to be met repeatedly on disjoint physical sets, with a full matching of the six input roles on almost every round. There is a direct reverse test. On these tables an upper bound $o(kY)$ on the load seen by a positive fraction of the exchanges, uniformly for the systems in Theorem 1, would be inconsistent with collapse. A bound only for arbitrary independent prime assignments does not answer this test.

**Genuine singleton above a diffuse return.** For an actual output with full name $v$, either it is a singleton or $H_v=T/v>2$. In the latter case choose a prime $H_v/2<r\le H_v$ by Bertrand's postulate (use 2 for $2<H_v<4$ and apply the integer version at $\lfloor H_v/2\rfloor$ otherwise). Here $v>1$ for these outputs. A position on $I_{vr}$ exists, has full name at least $vr>T/2$, and hence is a singleton. It belongs to **all** the lines through the original output whose steps divide $v$, including the two paired steps. This does not relocate either triple. The common singleton above the mark need not be the mark, and this map can identify many different outputs. In (1) the rare extra set refers to physical positions, even when their labels repeat.

**Healthy control.** Take $T=2N+1$, $j=N+1$ and $n+j$ the odd part of $(T!)^2$. For even nonzero displacement the label is the odd part of the absolute displacement. On opposite odd displacements the odd parts are the same, but the 2-adic valuations are different. Thus $f/T\to5/8$. For odd $T/14<s<T/10$ coprime to 7 the four rows are $j-4s,j-2s,j+2s,j+4s$. Their last three have output $j$. Pair neighboring such names. There are linearly many disjoint sextuples, all with prime 7 and a single output. These lines have length one. This example excludes an argument using disjoint inputs, large separation and common prime alone. It does not realize the pinned many-round result.

**No closure claim.** Disjointness of output sets between rounds and disjointness of new relative prime supports for a given query do not imply bounded output load inside a round. The relative factors of *different* sources meeting at one position may share large prime supports. Nor do we know how to force the absolute threshold on the diffuse marks. In particular the bound on low-load exchanges above is a necessary condition in the direction of **more** congestion under collapse. It is not a reverse upper estimate on congestion.

### 8a. A physical list bound independent of the extension prime

There is a stronger way to see the cross-label content of this result. At every physical $j$ allow a list of $\lfloor Y^{.98}\rfloor$ **high parts** of distinguished full names, after seeing all the matchings. On the short side this means $s_{>Z}$, retaining powers. On the diffuse side use $s_{>\exp(J^{.05})}$ and allow a separate list at each layer. None of the lists can depend on the chosen prime or the matching at that position. Then in total they capture
$$
                                 o(kT)                              \tag{17}
$$
of the actual distinguished uses. This is a bound on the integral construction and already sums over all the palettes. In particular, all but a vanishing fraction of uses occur at positions where more than $Y^{.98}$ distinct full source labels are actually used as distinguished sources.

Here are the accounting details. For the short side write $M_j^*$ for the maximum number of primes dividing $n+j$ in any one dyadic interval of primes through $T^{1/(100r)}$. Then $\|M^*\|_{4r}=O_r(1)$ on uniform physical rows. In dyadic interval $i$ the reciprocal prime mass is $O(1/(i+1))$. The mean falling factorial of order $l\le4r$ of its divisor count is bounded by twice this mass to power $l$ by progression counting. The $4r$-th power at counts of at least two is bounded by a constant times the sum of the falling factorials from order two through $4r$. Taking the maximum costs at most 1 plus that sum over all intervals, whose means are summable. At one $j$ a high part allows at most $T_j^*$ full names. Each such name has at most $2M_j^*$ choices of prime. Since this physical $j$ is used in only one matching, each choice costs at most $\lceil kY^\lambda\rceil$ by the endpoint cap. Hölder and (4)'s moment calculation give an upper bound
$$
 \ll k Y^{.98+\lambda} T Y^{-1+1/r}(1+A)^{(2^{4r}-1)/(4r)}
 =o(kT).
$$
In the diffuse part the tag cap is 1. The cost is at most $Y^{.98}$ times the sum of (14) over $V>D_0/2$, which is $o(T)$. This proves (17). Nothing here restricts the total number of unrelated high parts at a single enormous output.

**A second amplification confined to the diffuse part.** Let $J_*=\sqrt{D_0/2}$. On the large-$D$ population alone one can replace $k$ by $\lfloor J_*^{1/2}\rfloor$, measuring unused vertices in this population with absolute error $o(T)$ per matching on average. Use $\xi=J_*^{-6}$ and $\delta=J_*^{-2}$ in §§5–7. The diffuse pointwise estimates are exponentially small in $J$ up to factors polynomial in $D$, and $D\asymp J^2$. Thus (10) still holds, $k^2\xi/\delta=o(1)$, $k\delta=o(1)$ and the new multiplier times $(1+\log V)^4/J+\sqrt\xi$ is uniformly $o(1)$. The history charge is still negligible. The group count (14) is unchanged. This separate family need not avoid the outputs used by Theorem 1. It requires no normalization.

**A small actual example.** For $n=10000019$, $T=750$ the distinguished row $750$ has name 1. Fix $p=5$. Four actual exchanges of type $124$ sharing only this one input are as follows.

| Output | First triple | Other name | Second triple |
|---:|:---|---:|:---|
| 496 | 24, 278, 750 | 3 | 154, 172, 514 |
| 576 | 60, 234, 750 | 11 | 158, 290, 708 |
| 636 | 98, 212, 750 | 7 | 132, 188, 692 |
| 656 | 134, 228, 750 | 17 | 44, 78, 690 |

All four outputs are singletons. The last two have full labels 245 and 425, so neither is in $E$. This exhibits the difference between a singleton and radical excess on the same pinned query. Here $f=499$. Only the finite relations are being illustrated.


### 9. Independent verification of the restriction input and audit of XXIV

Here is a self-contained version of the translated restriction step. It follows the restricted-test strategy of [Green and Tao, §§3–4](https://arxiv.org/pdf/math/0405581) with a direct one-form Ramanujan square. This supplies the input to §3 and the Returns companion.

Let $N=H+O(1)$ and $P\subset[1,N]$ with all $b+x$ for $x\in P$ avoiding primes through $Q=\lfloor N^{1/20}\rfloor$, for any integer $b$. Write $e(u)=\exp(2\pi i u)$, $c_d(y)=\sum_{a\bmod d}^*e(ay/d)$, summing over units, and let $\mu_{\rm M}$ denote the Möbius function. Set
$$
 G=\sum_{d\le Q}\frac{\mu_{\rm M}^2(d)}{\varphi(d)},\qquad
 \beta(y)=G^{-1}\left|\sum_{d\le Q}
                 \frac{\mu_{\rm M}(d)c_d(y)}{\varphi(d)}\right|^2 .
$$
Here $G\gg\log Q$ by comparison with the squarefree harmonic sum, and $\beta(b+x)=G$ on $P$. Every reduced frequency of the square has denominator $q\le Q^2$. Its coefficient in absolute value is at most
$$
        \prod_{\ell\mid q}\left(\frac2{\ell-1}+
                   \frac{\ell-2}{(\ell-1)^2}\right)
             \ll_\epsilon q^{-1+\epsilon}.                        \tag{15}
$$
Indeed expand in squarefree denominators $d,d'$. At a prime of $q$ the nonzero local frequency comes from one side or from two nonzero frequencies with prescribed difference. Primes outside $q$ must occur on both sides with equal local frequency, giving $1/(\ell-1)$ each. Summing their common squarefree product up to $Q$ costs at most $G$. The local decomposition is bijective by CRT. The coefficient at zero is 1. Translation affects phases only.

For a set $S\subset\mathbb Z/N$ of size $m\ge1$ and coefficients $|u_h|\le1$ put $F(x)=\sum_{h\in S}u_h e(hx/N)$. We claim
$$
   \frac{\log N}{N}\sum_{x\in P}|F(x)|^2\ll_\epsilon m^{1+\epsilon}. \tag{16}
$$
For $m>N^{1/10}$ use Parseval. Otherwise majorize by the full sum weighted with $\beta(b+x)$ and a nonnegative smooth cutoff on $x/N$, at least 1 on $[0,1]$, Fourier support in $[-1/4,1/4]$. Such a rapidly decreasing cutoff follows by squaring a suitably rescaled inverse transform of a smooth bump. Poisson summation and (15) leave triples of frequencies with
$\|(h-h')/N-a/q\|\le1/(4N)$ for each $h,h'$. At most one reduced fraction qualifies, by spacing $Q^{-4}$. Denominators $q>m$ therefore cost $O_\epsilon(m^{1+\epsilon})$.

For $q\le m$ take out $O_\eta(m^\eta)$ and use weight $1/q$, allowing all residues. Majorize the arc indicator by a constant times the Fejér kernel of order $\lfloor N/2\rfloor$ divided by $N$. Summing over residues first leaves the bound, up to that constant and $m^\eta$,
$$
 \frac1N\sum_{|v|\le N/2}
  \left|\sum_{h\in S}e(hv/N)\right|^2 \sum_{\substack{q\le m\\q\mid v}}1.
$$
The zero term is $O(m^3/N)$. Off zero the $l$-th moment of the divisor count is $O_l((1+\log m)^{2^l-1})$ by expansion and the same lcm product as in (4), with no rounding loss since zero is excluded. Hölder, Parseval and the trivial maximum $m$ for the exponential sum give $O_l(m^{1+1/l}(1+\log m)^{(2^l-1)/l})$. Choose $l$ large, $\eta$ small. This proves (16).

For fixed $v_0>2$, use (16) on the dyadic level sets of a sequence in $\ell^{v_0/(v_0-1)}$ of norm 1. A level of size $2^{-i}$ has at most $2^{(i+1)v_0/(v_0-1)}$ members. The square-root bounds sum geometrically with $\epsilon$ small. Dualizing in the measure $(\log N/N)1_P$ and twisting by $e(\theta x/N)$ gives the same bound at every shifted frequency grid. Integrate $0\le\theta<1$ and divide by the mass to obtain for uniform $\mu$ on $P$
$$
        \int|\widehat\mu|^{v_0}
        \ll_{v_0} N^{-1}(N/(|P|\log N))^{v_0/2}.
$$
This is (R) in the appendix and the Returns companion, since $|P|\asymp H/(DK)$ for a quarter. It avoids any growth condition on $b$.

**Further audit.** I used the following checks in deciding which parts of XXIV to build on.

* In the rough divisor tree, incomparable ordinary grids are disjoint since the lcm exceeds $T$. At a common actual start they can meet once. For $Q=o(B)$ the residue cells of a retained direction are equidistributed up to one slot because the step has least prime above $B$. Summing the parent deficits telescopes, while rounding is $O(QT/B)$. The ordinary reference law follows from disjoint logarithmic prime ranges at finitely many separated scales before sending their number to infinity. No random-start law is needed there.
* For XXIV Theorem 3 the growing factorial moment only uses $u\le 3(.45R)$, so $z^u\le T^{.135}$ with its stated cutoff. The two exponents in (15) there are bounded by $-1+.45\cdot2.177$ and $.45(2.177-2.206)$, both below $-.010$. This is adequate for whole-grid peeling. Its direction $c$ need not equal $sp$. We transferred the high-product argument's purpose to actual full labels by charging cells, not by making that identification.
* For Theorem 5 the quotient must be translated before restricting, and the true order of the quarters is what prevents wraparound. Equation (16) and the local prime sampling proof in Returns §§2–3 recover the needed transfer. The small-set projection upgrade of XXIII, used for the precise $H^{1/2+\delta}$ distance claim in XXIV, is not needed for Theorem 1 here. I do not claim a new independent proof of that external projection estimate.
* In the normalization step the grid count $C$ uses moments through $2+1/h$, paired with a second moment for the small-prime log $Z$ in the notation of XXIV §13. Since $1/(2+1/h)+1/2<1$, even $CZ$ on an exceptional $o(T)$ set costs $o(T)$ in sum. The child label divides the quotient of the parent label by the grid denominator. The child mean lower bound from the primes through $\sqrt T$ is valid because the child length is $\gg T^{1/2+\epsilon}$. These checks give a reduction by a diagonal choice and no relation of speeds.
* The prior archive and the XXV handoff have separate replay logs. Replaying finite computations checks the files and the finite comparisons, not these limiting arguments. The independent examples in the three companions serve as controls.

### 10. What remains to be contradicted

Theorem 1 forces an actual matching with many simultaneously used names in each retained cell. On a fixed source line the new factors at different short-line outputs have disjoint prime supports. The diffuse argument achieves this disjointness along each pinned query even though the line can be longer than the prime cutoff. At one physical output, **different** source labels can still finance multiple exchanges. The most direct unresolved estimate is an upper bound for the load at a positive proportion of the packed exchanges using the many disjoint assignments and exact common-start congruences together. Neither a uniform positive redraw probability nor a uniform linear bound has been established.


### Appendix. The short-line transfer used in §3

For independent reading we include the relevant argument of the Returns companion here. Equation numbers in the appendix are local. Its $B$ and $v$ are $B_0$ and $v_0$ of §3.

Identify the slots of $I_s$ with a quotient interval $1,\dots,N$, $N=H+O(1)$, by $n+j=s(b_0+r)$ with $b_0=\lfloor n/s\rfloor$. The extension test is $b_0+r\equiv0\bmod p$. For the uniform law $\mu$ on any of the four quarter sets in these coordinates, let $\widehat\mu(\alpha)=\sum_r\mu(r)e^{2\pi i r\alpha}$. Put $v=2+\lambda$, $B=K^{v/2}$. The input is
$$
\int_{\mathbb T}|\widehat\mu|^v\ll B/H. \tag{R}
$$
The estimate (R) was proved in §9 for arbitrary translated cofactor intervals.

We record the local sampling fact from [XXII §9 (11)](https://github.com/RexHannes/Erdos-461-Proof-/blob/99a21c1e08d76946191045b5f7cfe1c7647a9c57/docs/TWO_STARTS_AND_EXPANSION_RS_XXII.md) and its use. Write $P_0=H/(2W)$, so there are $P$ primes in $(P_0,2P_0]$. In any arc of length $1/H$, the number of fractions $a/p$, $1\le a<p$, in this prime family is
$$
\ll P\,\frac{\log(2W)}{W}. \tag{1}
$$
Indeed a hit requires $\|p\alpha\|\le 2/W=:\eta$ at the centre, with nearest integer not in $p\mathbb Z$. There is at most one such numerator per prime. Here $\eta>P_0^{-1/10}$. To check the short-arc estimate, write $\alpha=a_0/d+\xi$ by Dirichlet approximation with $d\le\sqrt{P_0}$ and $|\xi|\le 2/(d\sqrt{P_0})$, $(a_0,d)=1$. If $\eta d\ge1/4$, take pieces of length comparable to $\min(P_0,\eta d\sqrt{P_0}/10)$. On one piece the admissible reduced residues are in an arc of length $O(\eta d)$ modulo $d$. They number $O(\eta\log(2/\eta)\varphi(d))$, by $d/\varphi(d)\ll\log(2d)$ for $d<\eta^{-2}$, or inclusion-exclusion with $2^{\omega(d)}/\varphi(d)\ll d^{-1/2}$ otherwise. Brun–Titchmarsh applies as piece length divided by $d$ is $\gg P_0^{2/5}$. If $\eta d<1/4$, set $b_1=P_0|\xi|$. No nontrivial hit is possible for $b_1<1/(4d)$, including the excluded numerator when $d=1$. Otherwise $O(d\min(1,b_1))$ residues suffice, each on $O(1+b_1)$ intervals of length at most $2\eta P_0/b_1$. Pad short pieces to that length, or take the whole block if shorter. Again the length divided by $d$ is $\gg P_0^{2/5}$. The bound follows since $d/\varphi(d)\ll\log(2/\eta)$ in this case.

For a trigonometric polynomial $G$ of degree $O(H)$ and fixed $a\ge1$, it follows that
$$
\frac1P\sum_p\sum_{h=1}^{p-1}|G(h/p)|^a
 \ll_a \frac{H\log(2W)}{W}\int |G|^a. \tag{2}
$$
Partition into arcs of length $\asymp1/H$. The sum of suprema of $|G|^a$ is bounded by $O(H)\int|G|^a+\int|(|G|^a)'|$. Hölder and Bernstein's trigonometric derivative inequality bound the derivative integral by $O_a(H)\int|G|^a$. Equivalently reproduce $G$ by a smooth multiplier equal to one on its frequencies, whose differentiated kernel has $L^1$ norm $O(H)$.

Equations (R) and (2) give
$$
\mathbb E_p \sum_{h\ne0\bmod p}|\widehat\mu(h/p)|^v
 \ll B\log(2W)/W=o(1). \tag{3}
$$
The mean here is uniform over the entire prime interval. Discard $o(P)$ primes so that each of the four sums is $o(1)$ on every remaining prime. Every subsequent deletion of lines preserves this property.

**From averaged return mass to individual row degrees.**

Fix one type and any one of its three roles. Call the uniform input laws $\mu_1,\mu_2,\mu_3$, with the chosen role first, and denote the independent rows by $x,y,z'$. The coefficients of the three inputs in the output are signs. Let $g_p(x)$ be $p$ times the conditional probability of hitting the line, given $x$. Then
$$
\mathbb E_{x\sim\mu_1}|g_p(x)-1|^2=o(1). \tag{4}
$$
To prove this, expand the congruence in additive characters modulo $p$ and subtract the trivial character. Put $A(0)=0$ and $A(h)=|\widehat\mu_2(h/p)\widehat\mu_3(h/p)|$ for $h\ne0$. With counting measure on the finite frequency group, the second moment is at most
$$
\sum_{h,k} A(h)A(k)|\widehat\mu_1((h-k)/p)|
 \le \|A\|_{\ell^b}^2\|\widehat\mu_1(\cdot/p)\|_{\ell^v},
\quad b=\frac{2v}{2v-1}.
$$
This is Young followed by Hölder. The last factor is $1+o(1)$ and $2b\ge v$ since $v\le5/2$. Thus (3) implies $\|A\|_b=o(1)$. The quotient origin and the signs only introduce phases and reflections.

We also need to rule out near-total concentration on one slot for a given $x,p$. Write $c$ for the probability mass function of the signed sum of the other two independent roles on the integers. For any sign of the first role,
$$
\mathbb E_p\, p\,\mathbb E_x
 \sum_{j\text{ on line }p} H\,c(j\mp x)^2 \ll B. \tag{5}
$$
Here $j,x$ in the formula are quotient coordinates. In fact define $d(r)=Hc(r)^2$. Since $|\widehat\mu|\le1$, (R) gives $\sum d=H\int|\widehat c|^2\ll B$. For the nontrivial frequencies let $u=v/2$ and $1/a=2/u-1$. Then $\|\widehat c\|_u\ll(B/H)^{1/u}$ and $\|\widehat d\|_a\le H\|\widehat c\|_u^2$ by Young on the circle. The conjugate $a'$ satisfies $a'\ge v$, so
$$
\int|\widehat d\,\widehat\mu_1|\ll H(B/H)^{2/u+1/a'}=B^2/H.
$$
Apply (2) with first power to this product, reflecting when needed. The mean absolute nontrivial contribution is $O(B^2\log(2W)/W)=o(B)$. Orthogonality proves (5). The function $d$ need not itself be a probability law.

**Intrinsic clipping.** For each type, discard a triple if for any role the corresponding two-input probability $c$ at its actual sum exceeds $B Y^{\lambda/4}/H$. By (5) its mean lost mass multiplied by $p$ is $O(Y^{-\lambda/4})$, summed over the three tests. Thus only $o(P)$ primes need be removed to make this mass $o(1)$ on each line simultaneously for every type. This operation is on triples, prior to any partner selection.

Remove unpopular oriented differences. At a fixed output each possible query fixes the difference, so the lost probability is $O(1/(H D^{10}))$ per slot. Now mark a slot if its remaining **unconditioned** type probability $\pi(j)$ is at least $3/(HR)$, dropping the rest. The $O(W)$ slots on a line make these last two losses $o(1/p)$. The new $p$-scaled role densities, denoted by $g'_p$, are bounded by $g_p$ and satisfy $\mathbb E|g'_p-1|=o(1)$, uniformly on retained lines by (4). Their second moments stay bounded. Every marked slot has
$$
  \pi(j)\le C B/H,\qquad
  \#\{\text{possible rows in each role there}\}
      \gg m/(R B Y^{\lambda/4}). \tag{6}
$$
The first assertion uses Hölder at exponent 3 and (R) for the original triple law. The second uses the clipping bound per fixed role. The factor 3 allows for the other quarter of the original query half.
