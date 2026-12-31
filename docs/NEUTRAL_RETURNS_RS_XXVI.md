# Erdős #461 · Rising Sea XXVI
## Changing the returns while keeping the query and prime

Research note. All asymptotic statements below are proofs proposed for independent review. The unrestricted linear lower bound remains open in this work.

**Reading guide.** Sections 1–9 prove the paired replacement with the option to keep XXV pins. Sections 10–11 move the line lengths down to powers of the deficit. Section 13 charges the rank of the layer and extends to an all-input version with fewer rounds. Sections 14–15 give lower bounds on the radical and on the number of distinct high products at surviving singleton outputs. In particular, §15 removes the repeated-output case for the lowest positive layer of a bounded-layer collapse. That case still permits the large singletons in (24).

### 1. What can actually be changed

The [XXV note](https://github.com/RexHannes/Erdos-461-Proof-/blob/e547646d72a5a468cc01450e127863becd062b2b/docs/SHARED_RETURNS_RS_XXV.md) constructs pairs of genuine returns to the same physical output. Its diffuse construction forces very high multiplicity by the choice of its sampling law. Bounding that very multiplicity by a small power of the inverse label density would require an impossibility theorem. We give a different packing, coupled to the original one. It retains the common output **within each new pair**, the original query and its pinned prime. It can discard the original partner and change the physical output. This distinction makes a reverse estimate possible.

Let $n\ge0$ and $T\ge3$ be integers, $1\le i\le T$, and set
$$
 s_i=\prod_{p<T}p^{v_p(n+i)},\quad X_i=\log\operatorname{rad}(s_i),\quad
 f=\#\{s_i\},\quad L=\log T,\quad Y=T/f .
$$
Throughout $p,q$ denote primes. A collapse is a sequence with $Y\to\infty$. No normalization or restriction on $n$ is imposed in our main theorem. Write
$$
 F_s=\{i:s_i=s\},\quad m=|F_s|,\quad H=T/s,\quad D=\log H,\quad
 K=\max(1,H/(Dm)).
$$
Use only the diffuse input population $\mathcal A$ defined by
$$
 D>D_0=\exp(\sqrt Y/4),\qquad V\le D<2V,\qquad
 V\text{ dyadic},\quad b=\log V,\qquad k=\lfloor Y^{1/20000}\rfloor .
$$
Errors $o(T)$ or $o(kT)$ are absolute, so a negligible diffuse population yields no assertion about a typical member of that population.

Use the same quarters of each true $F_s$ as XXV, sizes differing by at most one. A triple $a_1<a_2<a_3$ from three different quarters has output $j=a_1-a_2+a_3$ and type the ordered list of quarters. The query is $x=a_1$ for types 134,234 and $x=a_3$ for 123,124. Require the signed difference $j-x$ to occur at least $m^2/(HD^{10})$ times between the two donor quarters. An exchange is an ordered pair of triples from distinct full labels $s,t$, same type, same output and same odd prime $p\nmid st$ with $sp,tp\mid n+j$. Its distinguished query belongs to the first triple. One use means one exchange. There are six genuine input rows.

Here are the parameters of the replacement. Put
$$
 \kappa=2\log2-1,\qquad d>\frac{1}{2\log2},\qquad
 J=\sqrt V\quad\text{or}\quad J=b^\tau\quad(\tau>1+d).
$$
In each layer use $\lfloor J/\log 2\rfloor$ consecutive factor-two prime blocks immediately below $H e^{-J}$, open at the lower end and closed at the upper end. Thus $W=H/p$ satisfies $e^J\le W\le e^{2J}$. The interval depends on the name. For $J=\sqrt V$ it is exactly the old diffuse window.

### 2. Main theorem

On every collapse there are $6k$ matchings on $\mathcal A$, indexed by six phases and $k$ rounds per phase. Each misses on average $o(T)$ rows of $\mathcal A$. Each input is used at most once within a matching. No input pair is used together twice. No output **label** is used by two matchings, hence neither is a physical output. A row has a single phase and a single pinned prime. Apart from $o(T)$ exceptions it is distinguished in $(1-o(1))k$ rounds of that phase. Its relative partners $t/(s,t)>1$ in those rounds are pairwise coprime. Inputs and outputs can be taken disjoint.

For a use in layer $V$, let $N_{j,V}$ count all uses there at that physical output, and $N_j=\sum_{V'}N_{j,V'}$ its entire load, including other primes and types. These are **same-matching loads**. Put
$$
 g=\sqrt{\log b},\quad z=\exp(J/g),\quad
 A=\exp(100b^{1+d}),\qquad d_{\rm hi}=(sp)_{>z},
$$
where high parts retain powers. The following bounds hold.

1. For **every output size**, each $(j,V,d_{\rm hi})$ supports at most
$$
                         k b^{\kappa d+o(1)}                       \tag{1}
$$
actual uses. Every paired source has the same high part as its partner. In fact $s,t$ agree at every prime power outside $(V^{100},A]$. Their relative factors exceed $V^{100}$.
2. On uses with $X_j\le L+CJ$ for any fixed $C>0$,
$$
             N_{j,V}\le k b^{\kappa d+o(1)},\qquad
             N_j\le k b^{1+\kappa d+o(1)} .                         \tag{2}
$$
The first bound holds throughout. The second allows $o(kT)$ exceptional uses. The same is true for $C=(\log b)^{1/4}$. All actual outputs satisfy $X_j\ge L-2J-\log\log b$. In particular the shorter choice of $J$ moves the absolute lower edge to within a fixed power of $\log V$ of $L$.
3. For any large $B$, all uses from layers $B\le b<2B$ land in a common set of at most
$$
                         T B^{-\kappa d+o(1)}                       \tag{3}
$$
positions, determined by the original table. Summing the geometric tail gives $T Y^{-\kappa d/2+o(1)}$ for the entire diffuse target. The same bound holds for all rows with any of its output labels. If $\kappa d>2$ this is $o(f)$.
4. When $J=\sqrt V$, this construction and the diffuse part of XXV can be made simultaneously on the same table with the same phases and **same prime for each distinguished query**, except for $o(kT)$ missing uses. Their output sets can be taken disjoint. The new output can be required to avoid the lines of up to $\lfloor V^{10}\rfloor$ old separated partners per distinguished use, chosen even after the old matchings. This includes any such sublist of partners from the old cell. The no-repeated-input-pair condition can be maintained across the two constructions together.

In all cross-layer estimates the unit for counting exceptions is an exchange. Here and below $b^{o(1)}$ means at most $b^\epsilon$ eventually for each fixed $\epsilon>0$, with a slowly growing common slack when needed. No rate in $Y$ is implicit.

**Consequences for the physical load.** For $d=3/4$ one has $1+\kappa d=1.28972077\ldots$. Thus on $b\le Y^{.77}$ the **full** physical load at moderate uses is $o(kY)$. The condition $b\gtrsim\sqrt Y/4$ defining the diffuse part allows this range. On $b\le Y^{77}$ the load at moderate uses is $o(kY^{100})$. For $d=6$ the target is $o(f)$ while the latter polynomial cap holds through $b\le Y^{30}$. These are new exchanges. The rare small-prime test used to force the old superpolynomial load has changed.

For example, if a fixed proportion of the inputs have $D>D_0$ and $b\le Y^{.77}$, take $d=3/4,\tau=2$. Among their new uses all but $o(kT)$ must obey one of
$$
 L-2b^2-\log\log b\le X_j\le L,\qquad
 X_j>L+b^2(\log b)^{1/4}.                                         \tag{4}
$$
Indeed every $X_j>L$ gives a singleton, since equal names differ in position by a multiple of the name, and $| \{X_j>L\}|\le f$. Equation (2) pays only $o(kY)f=o(kT)$ in the intervening strip. The same argument removes **all** singleton outputs within the moderate bound. We do not assert all the new outputs exceed $L$. Taking $d$ down towards $1/(2\log2)$ allows any fixed exponent below $1/(1+\kappa/(2\log2))$ in place of $.77$.

### 3. Ingredients and input deletions

Here is a proof. We detail the changes to the packing because the validity of a new sieve under conditioning on an actual input and a subsequently pinned prime is crucial. All logarithms are natural.

All deletions of whole input fibres specified in §§3–7 take place before group formation. Small probability marks are also removed before applying the group mass cutoff. The subsequent distinguished-slice trims use the original unrenormalized triple probabilities. The cofactor positions $(n+i)/s$ on a fibre lie in a translated interval of length $H$ and avoid every prime below $T$. The one-form upper sieve gives $m\ll H/D$ and hence $m\asymp H/(DK)$. This also follows from the Ramanujan square recalled below. Delete $K>b^2$ at cost $O(T/b^2)$ per layer, by summing $H/D$ over all possible integer names in that layer. The tail is summable over dyadic $V$. Delete $s/\operatorname{rad}s>\log b$ at cost $o(T)$ globally. Indeed squares above any fixed prime cutoff $M$ occur on a fraction at most $\sum_{q>M}q^{-2}+\pi(T)/T$, and finitely many valuations are tight by interval counts.

Put $Q=b^{20}$ and let
$$
 \mathcal U=\{q:V^{100}<q\le A\},\qquad
 \mathcal S=\{q: Q<q\le z,\ q\notin\mathcal U\},\qquad
 \alpha=\prod_{q\in\mathcal S}(1-1/q).
$$
Eventually $A<z$ and Mertens' formula gives $\alpha\asymp (\log Q)g b^d/J$. Impose on the **output cofactor** $u=(n+j)/s$ the test
$$
                  q\nmid u\quad(q\in\mathcal S).                    \tag{5}
$$
In particular the full source powers in $\mathcal S$ are fixed by the physical output.

Among input rows we may require
$$
 \omega_{\mathcal U}(s)=(d+o(1))\log b,\qquad
 \omega_{\mathcal L}(s)=o(\log b),                                 \tag{6}
$$
where $\omega$ counts distinct primes in the indicated set. The set $\mathcal L$ is the union of primes through $Q$, primes in $(z,\exp((C+4)J)]$, and primes in $(e^{V/2},e^{2V}]\cap(1,T)$. Use $C=(\log b)^{1/4}$. Its reciprocal sum is $O(\log\log b)$. The probability of $r$ or more hits from this union is at most $2(\sum 1/q)^r/r!$ on the input population measured in units of $T$. Indeed $s\le T$, so every tested product divides $n+i$ and is at most $T$. For $r=\lceil 30\log b/\log\log b\rceil$ this is $O(b^{-10})$.

For the first condition in (6) it would be wasteful to sum a deviation estimate over every dyadic $V$. Instead group $b$ in $[B,2B)$ with $B$ dyadic. The intersection and union envelopes for $\mathcal U$ have log endpoints $200B,100B^{1+d}$ and $100B,100(2B)^{1+d}$ respectively. Both have reciprocal mass $d\log B+O(1)$. Any fixed centered even moment of order $2a$ of the count in either envelope is $O_a((1+\log B)^a)$. Compare with independent prime indicators by expanding the moment, with rounding error at most $T^{-1}\exp(O_a(B^{1+d}))$ times a polynomial in $B$. Active layers have $L\ge e^B$. Singleton terms vanish in the independent centered moment. Taking $2a=24$ and deviation $(\log B)^{3/4}$ gives summable losses over dyadic $B$. This proves (6) at the row's own scale.

The union envelope gives (3) as soon as the source and the remaining cofactor contribute $(2d-o(1))\log B$ **distinct** primes to the union envelope. Indeed for $r=(2d-o(1))\log B$ rounded down, the indicator of at least $r$ hits is at most $2^{-r}\sum_{i=0}^r\binom{\omega}i$. Truncated products are below $T$, so the bound is $O(2^{-r}\exp(d\log B+O(1)))$. Only the union envelope is needed for this upper tail.


### 4. A sieve with one fixed input and a movable prime

For a uniform point from any one quarter let $G(\theta)$ be its exponential transform in cofactor coordinates, with an arbitrary common integer translation removed. We use
$$
 \int_0^1 |G|^v\ll_v K^{v/2}/H\qquad(v>2).                         \tag{7}
$$
This is the translated test of XXV §9. For clarity we include the proof in the appendix. For any separated set of frequencies with spacing $\ge1/H$ the corresponding discrete sum of $|G|^v$ is $\ll_v K^{v/2}$. Integrate on disjoint arcs of length $1/H$ and bound the integral of the derivative of $|G|^v$ by Hölder and the trigonometric Bernstein inequality. The length of the translated frequency support of $G$ is $H+O(1)$. In particular the unrestricted triple law $\pi$ for each type satisfies
$$
                 \max_j\pi(j)\ll_\epsilon K^{1+\epsilon}/H          \tag{8}
$$
for each fixed $\epsilon>0$. Use Fourier inversion, Hölder with three equal exponents and $|G|\le1$ to use (7) with an exponent arbitrarily close to 2.

**Sieve assertion.** Fix **any** one of the three inputs in its quarter. Draw the other two independently from their true quarters. Sum over the specified primes $p\nmid s$ for that name. Uniformly in the fixed row and role,
$$
 \sum_p\log p\left|\Pr(p\mid u,\ (5))-\alpha/p\right|
                  =o(J\alpha).                                     \tag{9}
$$
The sum of $(\log p)/p$ is $(1+o(1))J$ by the prime number theorem or Mertens' estimate for the logarithmic sum, with a negligible deletion by (6). For $q\in\mathcal U$ set $Z(u)=\sum_{q\nmid s}1_{q\mid u}$ with the sum restricted to that band. In (9) impose in addition $Z(u)=(d+o(1))\log b$. The same conclusion holds with a suitable tending-to-zero tolerance. This last statement will be proved before applying a peak estimate. Applying (8) alone to a small downward deviation in $Z$ could lose a factor $K$.

Split $\mathcal S$ into blocks $2^{-i-1}\log z<\log q\le2^{-i}\log z$, $i\ge0$. In each nonempty block let $N_i$ count hits of $u$. For $r_i=2\lfloor g/200\rfloor+2i$ form the even Bonferroni sum $U_i$ through $r_i$, and put $E_i=\binom{N_i}{r_i+1}$. With $U=\prod U_i$ use the pointwise bounds
$$
              U-\sum_i E_i\prod_{l\ne i}U_l\ \le 1_{(5)}\le U.
$$
Indeed $U_i$ is nonnegative and its excess is at most $E_i$. Both polynomials expand in divisibilities $[a\mid u]$ with coefficients $\lambda_a$ of absolute value at most 1. Blocks have disjoint prime sets and the corrections have exactly one overflowing block. The products $a$ are squarefree and at most $M=\exp(J/10)$, by $\sum_i(r_i+1)2^{-i}\log z<J/10$ eventually.

Under Haar measure on the product of prime residue rings, each block has reciprocal mass $\le 2$ and avoidance probability bounded below by an absolute constant. The mean of $E_i$ is at most $2^{r_i+1}/(r_i+1)!$. Summing over $i$ gives $o(1)$. Both polynomials thus have mean $\alpha(1+o(1))$. For each reduced nonconstant frequency $h/a_0$ the coefficient of either polynomial has absolute value
$$
          \left|\sum_{a_0\mid a}\lambda_a/a\right|
                    \le \alpha C_0^{\omega(a_0)}/a_0 .             \tag{10}
$$
On an untouched block use its mean. On a touched block sum the absolute reciprocal weights of all supersets of the prescribed primes, at most $e^2$ times their reciprocal product. This loses a constant per touched block after extracting its avoidance probability. For the correction sum an untouched error block costs the summable factorial tail, and there are at most $\omega(a_0)$ touched error choices. This proves (10).

We may also multiply these polynomials by $\binom{Z}{r}$ for $r=0,1,2$. Then $M$ may be increased to $M A^2\le\exp(J/8)$ and the coefficient bound (10) acquires a factor $O((1+\log b)^2)$, since prescribed band primes must appear, and the reciprocal sums for the remaining at most two primes are bounded by that factor. The constant terms are the previous means times the elementary reciprocal sums of degree $r$ over $\mathcal U$ with $q\mid s$ excluded. Their first sum is $\mu=d\log b+o(1)$ by (6), and their second is $\mu^2/2+o(1)$.

The expectation of a Fourier character of $u$ has absolute value $|G_1G_2|$ at that frequency, with signs immaterial. Use the discrete form of (7) and Hölder with $5/2,5/2,5$. All distinct nonzero fractions here are separated by at least $(MA^2)^{-2}>1/H$. Relative to $\alpha$, the contribution of nonzero frequencies is bounded by
$$
 C(1+\log b)^2 K
 \left(\sum_{a_0>Q}a_0(C_0^{\omega(a_0)}/a_0)^5\right)^{1/5}
   \ll (1+\log b)^2 K Q^{-1/2}=o(1).
$$
Here $C_0^{\omega(a)}\ll_\epsilon a^\epsilon$ follows by separating the finitely many small primes. This gives the unconditional polynomial means with the stated error for each choice of fixed input.

To impose $p\mid u$, for each term $a$ use Fourier inversion modulo $pa$. The frequencies whose numerators are divisible by $p$ give $1/p$ times the previous calculation. For each fixed $a$ the other fractions over a prime block $(P,2P]$ have spacing at least $(2Pa)^{-2}$ and no duplicates, since the reduced denominator retains $p>A,z$ and $p\nmid a$. By the $L^2$ large sieve or the same disjoint-arc argument, Cauchy gives an error, summed in absolute value with weights $\log p$, at most
$$
 \ll \frac{D}{P m}\sum_{a\le MA^2}\frac{(Pa)^2+H}{a}
 \ll D^2 K\left(e^{-J}(MA^2)^2+(1+J)/P\right)=o(\alpha).
$$
The estimate uses $J/b\to\infty$. The coefficients for band moments still have absolute value at most one. There are $O(J)$ blocks. Squeezing proves (9) and its factorial versions with errors $o(J\alpha(1+\log b)^r)$. In the probability measure proportional to $\log p$ times the actual sifted incidences, $Z/\mu$ has first and second moments tending to 1. Chebyshev and a slow choice of tolerance prove the last assertion of (9). No independence is assumed on a selected original fibre.

### 5. Mark weights and collisions forced within a cell

For each type give the triple probability at a marked prime satisfying the tests of §4 weight multiplier
$$
                          m\log p/(12J\alpha).                     \tag{11}
$$
Total input degree is $1+o(1)$ and degree in the query role $1/3+o(1)$ before any further deletions, by (9) and the quarter sizes. A single name at $(V,j,p,\text{type})$ has mass
$$
             \ll_\epsilon K^\epsilon/(J\alpha)\le b^{-d+o(1)}       \tag{12}
$$
by (8) for every fixed $\epsilon>0$. This is where it matters that the small factor $m$ is the true fibre size. All $o(1)$ exponents can be chosen uniformly by diagonalization in the lower bound for $b$.

We make two further deletions. For a fixed site an unpopular difference has at most $m^2/(HD^{10})$ donor pairs and determines the remaining query, for each of $O(m)$ possible queries. This costs $O(1/(HD^{10}))$ in type probability at that site. Summing over $O(H/p)$ sites and using (11) costs $o(m)$ per name, since $1/\alpha\ll J\le\sqrt V$ eventually. Also require at most $r=\lceil 30\log b/\log\log b\rceil$ distinct primes through $Q$ in $u$. Indeed on the line $p\mid u$ count in the $W+O(1)$ consecutive possible values of $u/p$. For any squarefree product $a$ of $r$ such primes, the upper polynomial in §4 gives
$$
         \#\{a\mid u,\ (5)\}\le(1+o(1))W\alpha/a+O(M).
$$
Coprimality with all sieve moduli gives this by direct counting. There are at most $Q^r=\exp(o(J))$ products. The resulting exceptional proportion is $O(\alpha b^{-10})$ by the same factorial tail as in (6). By (8) and $K\le b^2$ the cost is $o(m)$ per name. These losses are uniform estimates relative to the particular name. No sum of $o(T)$ over unboundedly many layers was taken.

At each surviving mark $n+j$ contains $(2d+o(1))\log b$ distinct primes in $\mathcal U$. The lower estimate follows from the source and $Z$, which have disjoint supports. The upper follows because they account for the union. This completes the proof of (3).

Group by $(V,j,p,\text{type})$ and also by
* the exact source part through $Q$ and the integer $s/\operatorname{rad}s$,
* the number of prime divisors in $\mathcal U$ and the number in $(z,e^{4J}]$.

At a physical point there are $b^{o(1)}$ additional colours by (6) and the deletion through $Q$. To count the first colour, choose a subset among $o(\log b)$ primes and use the power correction. The group fixes all source powers through $V^{100}$, since (5) fixes those in the sifted band. Distinct names are separated in both directions at $V^{100}$. Indeed if one divides the other, the quotient is at most $e^J$ by the common prime window. The two ranks, the fixed sieve part and the power correction prevent such a strict divisibility.

**An extra step is necessary here.** Equality of those two ranks by itself does not force the partners to agree above $z$. For arbitrary large $X_j$ we refine the grouping by the full high part, and have to pay for it. We give the count next.


### 6. Counting a refinement without an upper limit on the output

Write $D' = s_{>z}$ here, so $d_{\rm hi}=pD'$. Apart from $o(T)$ input rows we have $\log(s/D')\le 4J\log b$. Indeed below $\exp(J/b^2)$ the expected first-power log is $O(1+J/b^2)$ if the cutoff is nonempty, by interval counts. When $J<b^2$ and the cutoff is empty there is no cost at all. The probability of first-power log exceeding $J$ in this range is $O(b^{-2})$ when the cutoff is nonempty. Between that cutoff and $z$ the reciprocal prime sum is at most $2\log b+O(1)$. The factorial estimate of (6) permits $30\log b$ primes except for a summable tail. Their log cost is at most $30J\log b/g$, which is $o(J\log b)$. The correction for powers has already been bounded.

For fixed $p$ the eligible $D'$ are $z$-rough with
$$
               T e^{-6J\log b}/p\le D'\le T e^{-J}/p.
$$
Their reciprocal sum is $O(1+g\log b)=b^{o(1)}$. To see this, for $x\ge z$ sum $\log m$ over $z$-rough $m\le x$. Expanding into prime powers and using Chebyshev's estimate gives at most $C x$ times the harmonic sum of rough integers up to $x$. The Euler product bounds the latter by $O(\log x/\log z)$. Separate $m\le \sqrt x$ to get a count $O(x/\log z)$, and subdivide dyadically, adding 1 for the unit.

At fixed $p,D'$ put $M'=T/(pD')\ge e^J$. The possible quotients $(n+j)/(pD')$ lie in an interval of length $M'$. All the required $(2d-o(1))\log b$ primes from $\mathcal U$ divide that quotient because $pD'$ is coprime to them. The truncated binomial upper-tail argument of §3 on this **shorter** interval therefore gives at most $M'b^{-\kappa d+o(1)}$ choices of $j$. Its products have log size $O(b^{1+d}\log b)=o(J)$, also for the smaller choice of $J$. Finally $p$ belongs to the prime range of bounded reciprocal mass in (6). We have proved
$$
 \#\{(j,p,D',\text{type},\text{colours})\text{ present in layer }V\}
              \le T b^{-\kappa d+o(1)}.                             \tag{13}
$$
This argument is valid at a physical position whose full smooth label is larger than any prescribed power of $T$.

Refine by $D'$. Each group now has identical source powers outside $\mathcal U$. Two different names in it differ by primes in $\mathcal U$ in both directions. Choose fixed $0<\delta<(1+\kappa)d-1$ and discard groups with mass below $b^{-d+\delta}$. By (13) the discarded mass per layer is at most
$$
                    T b^{-(1+\kappa)d+\delta+o(1)}.
$$
This sums to $o(T)$ over **all** layers, including the diffuse tail of arbitrarily slow collapse. This summability is the origin of $1/(2\log2)$. By (12) the remaining groups have maximal relative name weight $b^{-\delta+o(1)}$. In particular they contain many alternatives. A genuine pair will be selected, without requiring this many different selected pairs in a group.

For later upper bounds fix $(j,V,d_{\rm hi})$. The prime $p$ has $b^{o(1)}$ possible choices. Indeed the number of its possible factors in the last band of (6) is bounded by the corresponding count for any one witnessing $s$, plus one. Once $p$ is given, $D'$ is known. The sieve parts of $s$ are fixed, its data through $Q$ and its correction have $b^{o(1)}$ choices. The remaining subset of the band has at most $2^{(2d+o(1))\log b}$ possibilities. Combining with (12) proves the weight cap
$$
                b^{(2\log2-1)d+o(1)}                                 \tag{14}
$$
for this tag. It includes all primes and types.

For a moderate output, $\log\operatorname{rad}(sp)\ge L-2J-\log\log b$ since $p\nmid s$. Every omitted prime above $z$ is at most $e^{(C+4)J}$ and there are at most $(C+4)g=o(\log b)$ such primes, since their log product is at most $(C+2)J+\log\log b$. By (6) there are in total $o(\log b)$ primes of $n+j$ between $z$ and $e^{(C+4)J}$. Here $p$ is above that interval. Thus the omitted primes can be specified by $b^{o(1)}$ choices. All powers above $z$ in $sp$ are first powers by the correction bound. This proves (14) also for $(j,V)$ at a moderate output, independent of how many factors or powers may have been present originally.

### 7. From groups to pinned rows

Within each group normalize its name masses to a probability distribution. Couple that distribution to itself without a diagonal, for example by translating an interval partition of the unit circle by $1/2$. All atoms are below $1/2$. Multiply by half the group mass and take independent actual triples conditional on their names and the mark. This yields ordered exchanges with the original endpoint marginals after forgetting order. The first query is distinguished. Write $d_x$ for total input degree and $a_x$ for distinguished degree. On $\mathcal A$,
$$
                \sum_x (|d_x-1|+|a_x-1/6|)=o(T).                   \tag{15}
$$
All degree statements on omitted rows use zero. On retained rows the original degrees before coupling are bounded by $1+o(1)$. Before group formation delete whole input fibres in the union of the prime-count target sets of §3. These tests are constant on a full fibre. The cost is $o(T)$ by (3) and the degree bound. In the joint experiment both systems can omit inputs in both preliminary targets, omitting whole names before grouping. The output position always has the required lower bound on $X_j$, regardless of output size.

Here are the additional local estimates needed for rounding. First discard individual name marks of type probability below $\alpha/(HD)$ before group deletion. This costs $O(m/D)$ per name by the number of slots and (11). The lower bound on surviving mark probability gives, for any particular input in the partner triple conditional on its name and mark, probability
$$
                       O(HD/(\alpha m^2)).
$$
Indeed at most $O(m)$ pairs complete that row. This bound holds for every allowed partner separately, so coupling need not have a pointwise product upper bound.

For a distinguished row $x$ and prime $p$, consider the mass of the first triple with $x$ fixed in its query quarter, measured as the original two independent donor probabilities before conditioning again. The symmetric coupling gives precisely these marginals with the factor $1/2$ accounted for in $a_x$. Discard slices if this probability lies outside $[\alpha/(2p),2\alpha/p]$. By (9) and the total mark loss this costs $o(T)$. Discard distinguished rows whose resulting $a_x$ is outside $[1/12,1]$, again at cost $o(T)$. Sampling the prime proportionally to its distinguished slice recovers the graph in expectation if we assign the selected slice the weight $a_x$. Denote the conditional probability by $\nu_{xp}$. With subprobabilities allowed after any subsequent erasures, we have
$$
 \max_j\nu_{xp}(j)\ll p/(\alpha m),\qquad
 \max_{y\ne x}\nu_{xp}(y\text{ used})\ll V^{-50}.                   \tag{16}
$$
The first claim uses at most one completion per donor at a slot. For the second, a fixed donor leaves $O(W)$ choices, at cost $O(H/(\alpha m^2))$ after division. On the partner side use the preceding bound at its own name. Here $V$ and $J$ are shared. All these estimates are uniform because $D\asymp V$, $K\le b^2$, $1/\alpha\ll J$ and $W\ge e^J$.

We need to colour **full output labels**. At an output $v=s_j$, the integer $v/(sp)$ contains a relative partner factor exceeding $V^{100}$. Its positions on a fixed $sp$ line number at most $1+W/V^{100}$. Thus (16) gives a bound $\ll V^{-50}$ also for any specified full output label. In the unpinned graph the weight through one input and one full output label is $\ll V^{-50}$ by summing the same slot count with $O(1/m)$ per slot and multipliers $O(\log p/(J\alpha))$. Here $\sum_p\log p\ll H e^{-J}$ and $\sum_p(\log p)/p\ll J$. Pair codegrees in the unpinned graph are $\ll V^{-50}$ as well. For two inputs with the same name sum $O(W)$ completions with (11) and the three quarter denominators. For different names condition on the first endpoint triple and use the partner estimate, interchanging endpoints if necessary. These estimates only decrease after erasure.

On average over the diffuse rows in units of $T$, the sampled prime law is within $o(1)$ in total variation of
$$
                    \frac{\log p}{p}\bigg/\sum_{q}\frac{\log q}{q} \tag{17}
$$
on the original window with factors of $s$ excluded. This follows from (9), the quarter sizes and the $o(T)$ mass of all deletions. The XXV law for $J=\sqrt V$ has exactly the same property by XXV (6)–(9). Arbitrary probability laws may be assigned at rows discarded on one side. Couple independently by row to obtain the same pin except on $o(T)$ rows in expectation. Phases can be identical, and each packing separately has its stated marginal distribution. No assertion is made for every pre-existing pinning.

In this coupling we can allocate disjoint output palettes before rounding. A new output from the same layer would have a different small-prime test, but that alone does not cover other layers. Instead, in the **old** diffuse construction retain the original test of XXV §4. Its total target size is $\ll T\exp(-c\sqrt Y)$. For the new construction an arbitrary small target need not have small incoming mass at very high output sizes. We explain the required disjointness step in §9.


### 8. Integer matchings with physical caps

Use independent pins over rows and uniform independent phases. For phase $i$ require the distinguished row to have that phase and the other five rows to avoid it. Multiply weights by $6(6/5)^5$. Independently colour each full output label uniformly with one of the $6k$ graphs. Keep only its prescribed colour and multiply by $6k$. In the two-construction version use a single palette of $12k$ colours with different colours for the two families, multiplying by $12k$. Thus positions with the same output name cannot be assigned to different matchings even in the joint experiment.

Write $\xi=Y^{-20}$ for the new system. The bounds of §7 on atoms, pairs and input-label incidences are $O(\xi)$ since $V>D_0/2$. For each tag in (14), or its moderate two-coordinate version, the weight $Z$ after pinning is a sum of independent terms at most $O(\xi)$ with mean sum bounded by (14). Each edge carries at most two such tags. Thus $\sum\operatorname{Var}Z\ll\xi T$. Delete edges on tags with $Z>2\mathbb EZ+\sqrt\xi$. Their expected mass costs $O(\sqrt\xi T)$ by summing $2\operatorname{Var}Z/\sqrt\xi$. These deletions are before phase and colour selection. The same argument with the tags $(s,p,j)$ on either side permits cap 1 after rounding, since $k b^{-d+o(1)}=o(1)$ by $b\gg\sqrt Y$.

For each graph the expected sum of absolute deviations of input degrees from 1 is $o(T)$ on $\mathcal A$, and the expected sum of squared pair codegrees is $O(k^2\xi T)$. Before the tag deletion each pair weight after pinning has mean $O(\xi)$ and is a sum of independent terms $O(\xi)$, hence the sum of second moments is $O(\xi T)$. Likewise for pairs consisting of an input and a full output label. Each nondistinguished degree has summed variance, over its vertices, $O(\xi T)$. Distinguished degrees are fixed up to the trims of expected mass $o(T)$. Conditional on the phase at a vertex, its average degree is 6 times its distinguished weight or $6/5$ times its remaining weight, respectively. Phase tests are conditionally independent unless a second vertex is shared. Squared pair codegrees bound the summed error variance by $O(\xi T)$. Colouring groups all contributions at the same full label before squaring, giving summed variance $O(k\xi T)$ by the input-label calculation. Cauchy–Schwarz and (15) prove the deviation bound. The pair claim follows by maximal rescaling. Expected tag trimming loss remains $o(T)$ after selection. In the old system use XXV §§6–7a with its own $\xi=Y^{-1/400}$, for which doubling the palette changes only absolute constants.

Discard edges on degrees above 2 and pairs of codegree above $Y^{-1/1000}$ in both systems. The summed degree error and squared-codegree bound show expected cost $o(T)$ per graph. In particular $k^2Y^{-1/400}Y^{1/1000}=o(1)$. Choose all random data so total degree error is $o(kT)$, with $o(T)$ pin disagreements in the joint experiment. This follows by adding the nonnegative normalized errors in expectation. Set aside a vanishing fraction of graphs to get uniform $o(T)$ degree errors. Use empty matchings there. In each remaining graph forbid every earlier input pair, costing $O(kTY^{-1/1000})=o(T)$.

The extra history rule for a distinguished $x$ forbids prime factors of all its earlier relative partners **in this new family**. Every such factor is above $V^{100}$. The number to forbid is $O(k\log b)$ by (6). Each removes at most $1+W/V^{100}$ slots on the fixed line. By (16), even after phase and colour factors the loss per distinguished input is
$$
              O\left(k^2(\log b)DK\,\alpha^{-1}
                                  (e^{-J}+V^{-100})\right)=o(1).
$$
Thus the selected relative factors are pairwise coprime. The cofactor at a true return is odd, since it is an alternating sum of three odd integers divided by an odd prime. In particular the cross-position divisibility in XXV (12) still holds.


The rounding argument for each resulting graph uses the following matching lemma. On $N\le T$ vertices, for fixed edge size $r$, let maximum degree be at most 2, maximum distinct-pair codegree $o(1)$ and summed absolute degree error $o(T)$. Suppose edges have boundedly many tags with initial tag totals $w_t$ and desired integer caps $A_t$ such that $\max w_t/A_t=o(1)$. A matching missing $o(T)$ vertices and obeying the caps exists. Activate independent Poisson edge copies of means $\theta$ times weight, accept isolated copies and retire every touched vertex. On surviving edges rescale by $e^{(r-1)\theta}$ and remove edges at degrees above 2. For a fixed number of iterations all codegrees stay $o(1)$. The probability of joint survival of at most $2r$ vertices is the exponential of $-\theta$ times their summed degrees up to a uniform $o(1)$ error, by the pair bound on double counting. Conditional on one vertex surviving the same statement omits its degree. Its incident surviving weight therefore has variance $o(1)$, since pairs sharing another vertex have total product $o(1)$ and remaining conditional covariances are uniformly small times the product. After rescaling, the summed conditional mean error is bounded by a constant times the previous summed error plus $o(T)$, by charging each neighbour's error at most its degree times. This also pays for the trims. These estimates induct in expectation. The expected number untouched after $r_0$ iterations is $N e^{-r_0\theta}+o(T)$. Conflicts cost $O_r(r_0\theta^2 T)$. All activations at a tag are dominated by a Poisson count of mean $O_{r_0,\theta}(w_t)$ by first proposing copies with maximal rescaling. The second factorial moment bounds the expected number deleted at overfull tags by $O_{r_0,\theta}(\sum_t w_t^2/A_t)=o(T)$. Take fixed $r_0=\lceil\log(1/\theta)/\theta\rceil$ before sending $\theta$ to zero. The statement is uniform along the sequence of graphs by applying the argument to any worst subsequence.

Choose integer caps for (14) exceeding their post-colour deterministic upper bounds by a slowly diverging factor, say $\log b$, rounding upwards. They remain $k b^{\kappa d+o(1)}$. Use also the endpoint caps above. After rounding, label colours ensure that the caps apply to all uses at that site. This proves (1) and the first assertion of (2). For its second assertion discard from the **estimate** those uses where
$$
                     N_j>b(\log b)^2 N_{j,V}.
$$
In each $V$ they number at most $\sum_j N_j/(b(\log b)^2)$. The tail over dyadic $V$ is summable and $\sum_j N_j\le kT$. No factor for the number of active layers is suppressed. Each covered vertex of the designated phase must be distinguished, which proves the assertion on the number of successes.

### 9. Joint use with the old assignments

For $J=\sqrt V$ run the old graphs first, respecting their own history and group conditions. The common colour palette gives disjoint chosen output labels. There is no claim that the two preliminary target sets are disjoint. To avoid an old partner $t$ at a new return from the same $x,p$, note that $t\mid n+j$ would require a specified residue of the line index modulo $t/(s,t)$, since $p\nmid t$. This integer exceeds $\exp(J^{.05})$ by old separation. The slot cost for $V^{10}$ such partner names per distinguished use is therefore at most
$$
             O\left(k V^{10} DK\,\alpha^{-1}
                         (e^{-J}+e^{-J^{.05}})\right)=o(1).
$$
The choices can use the finished old matchings. The same estimate covers the old cell's separated list when the queried name is one of its members and the query itself is excluded from the list. Delete before new rounding. This proves the joint assertion by (17) and the missing-use estimate in both systems. Distinguished rows at the same phase and round correspond literally, with their original quarter and hence their original sign.

At each old diffuse use the count in $(\exp(J^{.05}),\exp(J^{.95})]$ is at least $1.98\cdot .90\log J$ up to rounding. The truncated binomial estimate gives at most $O(TJ^{-.33})$ sites in each layer. Hence old uses with total load below $kJ^{.30}$ are $o(kT)$ on summing the geometric tail. The change to (2) is from a power of $J$ to a power of $\log V$ in an actual paired packing. The two prescriptions for the triple cannot be interchanged in a lower-bound argument.


### 10. A logarithmic quotient window

There is a further change useful for the absolute threshold. Fix
$$
      1/(2\log 2)<d<1,\qquad J=20b,\qquad
      \mathcal U=(b^{1000},\exp(1000 b^d\log b)]\cap\mathbb P .
$$
Use $\mathcal S$ as before with this changed free band. Then assertions 1–3 hold with $b^{1000}$ replacing $V^{100}$ in the separation, and the changed free band for the agreement. This is a distinct choice of the prime window, so we make no coupling assertion with the old primes here. The return line now has $V^{20}\le W\le V^{40}$. In particular the lower edge is
$$
                       X_j\ge L-40b-\log\log b.                     \tag{18}
$$
We give details since the crude pinning estimate for a forbidden prime would no longer work.

The reciprocal mass of $\mathcal U$ is still $d\log b+o(1)$, and both envelopes at $B\le b<2B$ retain $d\log B+O(1)$. Every $O(\log b)$-fold product from the band has log $O(b^d\log^2 b)=o(J)$. The error of the prime-block calculation in §4 now has first term $O(D^2 K e^{-3J/4})\ll V^{-12}$ and the other term decays faster. This still pays for all the factors $b^{O(1)}$ there. The lower endpoint $Q$ remains $b^{20}$. All steps through the weighted group proof (14) follow unchanged. In §6 the first-power log up to the smallest cutoff is zero for large $b$.

For each $q\in\mathcal U$ test $q\mid u$ as well as (5), using only the upper sieve polynomial. Before the $p$ condition the constant term is $O(\alpha/q)$. Every other frequency now has reduced denominator divisible by $q$, and carries the bound (10) with a changed absolute constant. The nonconstant sum therefore costs $O(\alpha K q^{-1/2})$. After imposing $p$ the nonprincipal errors, **summed over $q$** and all prime blocks with weights $\log p$, are $O(V^{-12+o(1)})$, since $|\mathcal U|\le V^{o(1)}$. The bounds on the prime errors for each $p$ can be taken uniform in the fixed input by summing the absolute products of the other two quarter transforms. Delete primes with total error for that $p$ exceeding $\alpha b^{-200}/p$ in any role or type. This costs $o(J)$ in $(\log p)/p$ mass per name and hence $o(m)$ in triple weight by (9). Delete before grouping.

For remaining $p$, any fixed input and any one band prime,
$$
      \Pr(pq\mid u,\ (5))\ll (\alpha/p)b^{-200}.                    \tag{19}
$$
After the slice lower trim this bounds the chance of a prescribed relative prime at a distinguished return by $O(b^{-200})$. For a prescribed output label $v$ and fixed input name $s$ there must be a band prime dividing $v/s$ if this label occurs in an exchange. Choose one by a deterministic rule on $v,s$. It is distinct from $p$. Equation (19) applies both to the pinned distinguished slice and, summing with (11), to the unpinned incidence of any input and $v$. These bounds are $\ll Y^{-20}$ in the diffuse range. Individual slot bounds are $O(DK/(\alpha W))\ll V^{-18}$, still $\ll Y^{-20}$. A tag $(s,p,j)$ or a physical tag is also bounded by the output-label estimate. All other input-pair estimates have exponential slack in $D$. Finally the history deletion costs $O(k^2\log b\, b^{-200})=o(1)$ per input by (19). This proves the variant.

### 11. A choice between returning to a smaller deficit and changing high factors

The following alternative treats unbounded radical sizes without silently putting a cap on them. For $d=3/4$ suppose a positive fraction of inputs satisfy the diffuse condition with $b\le Y^{.77}$. Use §10. For a distinguished use let $P_{j,V}$ count different high products $(sp)_{>z}$ in actual selected exchanges at the output in its layer. Apart from $o(kT)$ uses from these inputs, one of the following holds.

* The output has a genuine **repeated** full label with
$$
       0<\log(T/s_j)\le40b+\log\log b .
$$
* The output is a singleton with $X_j>L+20b(\log b)^{1/4}$ and
$$
     P_{j,V}\ge \frac{Y^{1-o(1)}}{b^{1+\kappa d+o(1)}}
                       \ge Y^{.006}                                \tag{20}
$$
eventually.

Indeed on the at most $f$ singleton sites an aggregate load below $kY/\log Y$ costs only $o(kT)$. Apply the cross-layer charge of §8 and then (1). The numerical margin is $1-.77(1+.75\kappa)>.006$. Equation (2) excludes moderate singleton sites at this load. Equation (18) and $X_j\le\log s_j$ give the assertion at repeated outputs. The latter are full physical returns. Their new deficit can be below $.9\log Y$ because their sampling weights are proportional to the number of uses.

For example, if the second alternative carries $o(kT)$ uses, there must be at least
$$
        T Y^{-.77(1+.75\kappa)-o(1)}
$$
**distinct repeated positions** of deficit at most $41Y^{.77}$. This exceeds the available singleton population by a power of $Y$. In this statement the exponent notation absorbs a fixed positive input proportion. Divide the surviving number of uses by (2). It does not count these positions as distinct names. Conversely an independent upper bound below this supply forces many actual high-profile changes at extremely large outputs. Either alternative needs further analysis.

For $J=\sqrt V$ the control supplement, §8, attains the exponent of the high-part cap (1) on an actual positive proportion of rows of a healthy table. Its $Y$ tends to 2. Consequently the distinction between a selected positive population and the demand on nearly all original rows is essential. The separate diffuse supplement shows a second phenomenon in the original sampling law. Even the actual source subsets at a fixed old output and prime may carry almost the entire entropy of the low prime choices, regardless of how large $X_j$ is. None of these claims replaces the missing bound for the number of different high parts at a physical singleton.

### 12. Scope of the first result and audit

We used the fixed XXV text at commit e547646d72a5a468cc01450e127863becd062b2b. The archive checks include the old manifest and five exact program replays. The audit supplement reviews the translated restriction input, small arcs, conditioning order and matching proof, and derives reverse bounds on the actual old load. The new paired construction uses the diffuse estimates directly. The assertion about keeping old pins also uses XXV's diffuse matching. No theorem here requires a claimed logarithmic gap for normalized failures. Finite replays certify identities and reproducibility only.

The proof does not yield $o(kY)$ for unrestricted physical outputs. In the window $b\le Y^{.77}$ the difficulty survives through (20) or many small-deficit repeats. For arbitrarily larger $b$ the layer charge and even the within-profile cap can exceed the available power of $Y$. The original short-line population could also carry almost all the demand. An unconditional proof would have to handle these possibilities or bypass this incidence model. The reverse bound applies to a changed measure. Imposing the old rare cofactor population and the new cap on the same sample would be invalid.


### 13. Replacing the absolute scale by the number of populated layers

Here is a stronger version, including an extension beyond the diffuse population. It uses the logarithmic window and $d=3/4$. Arrange the active dyadic layers in **any** order, possibly after inspecting the table, and let $r(V)$ be the rank starting at 1. A useful choice orders by decreasing original population. Define
$$
 w=w_*+\min(b,r(V)).
$$
Use one of the following two conventions.

* On the original diffuse population use $w_*=Y^{.01}$ and the original $k$.
* On the whole interval use $R=\log Y$, $w_*=\tfrac12\log R$ and $k'=\lfloor w_*^{.01}\rfloor$ in place of $k$. Discard $D<.9R$ and singletons. This loses $o(T)$ rows because any name $s>T e^{-.9R}$ has at most $1+e^{.9R}$ positions and there are $f$ names. The fact that a nonsingleton has $s<T$ is used here.

In this section denote the applicable round count by $k_1$. In either convention $w\to\infty$, $w\ll b$ and
$$
                  \#\{V:w\le x\}=O(x)                              \tag{21}
$$
since either the rank is at most $x$ or $V\le e^x$. In particular $\sum_V w^{-1-\delta}=o(1)$ for every fixed $\delta>0$, and $\sum_V 1/(w\log^2 w)=o(1)$. This single counting property removes a potentially enormous charge for the numerical sizes of a few layers.

In §§3–8 and §10 retain $b=\log V$ in $J=20b$, but replace all auxiliary complexity cutoffs by
$$
 K\le w^2,\quad s/\operatorname{rad}s\le\log w,\quad
 g=\sqrt{\log w},\quad Q=w^{20},\quad
 \mathcal U=(w^{1000},\exp(1000 w^d\log w)],\quad z=\exp(J/g).
$$
The results (1) and (2) now hold with $w$ in place of $b$ on their right sides, and with $k_1$ in place of $k$. The moving moderate test uses $C=(\log w)^{1/4}$. Equation (3) holds on blocks $B\le w<2B$. Its total bound is $O(Tw_*^{-\kappa d+o(1)})$. The matched names agree outside the new $\mathcal U$ and are separated at $w^{1000}$. The lower edge is $L-40b-\log\log w$. No agreement with the old $\sqrt V$ pins is asserted for this variant.

We detail the uniformity checks.

* The harmonic cost in any individual layer is $O(T/w^2)$, even for a layer chosen after seeing all the labels. The factorial bound of (6) costs $O(T/w^{10})$. For (6) on $\mathcal U$ use dyadic blocks of $w$ and their two deterministic envelopes as in §10. On active blocks $L\ge e^{cB}$ for some absolute $c>0$. Thus the moment rounding remains negligible. No conditioning on a row having a particular rank is used. In §6 the lowest first-power cutoff is $\exp(J/w^2)$, and the remaining reciprocal mass is at most $2\log w+O(1)$. This gives the rough harmonic bound $O(1+g\log w)$.
* Here $\alpha\asymp (\log Q)g w^d/J$. The nonconstant sieve contribution relative to $\alpha$ is $O((1+\log w)^2 K Q^{-1/2})$. All additional $O(\log w)$-fold free-band products are $\exp(o(J))$, uniformly for $w\ll b$. The post-inversion error $V^{-12+o(1)}$ beats $\alpha w^{-200}$ even when $J$ is arbitrarily large compared with $w$. The peak cost after division by $J\alpha$ is $w^{-d+o(1)}$. The count (13) is $T w^{-\kappa d+o(1)}$ per layer. The loss after grouping is summable by (21) and the strict choice of $d$.
* For clarity, in (16) use the $V^{-18}$ slot estimate and (19) with $w^{-200}$. For the common variance parameter in §8 one can take $w_*^{-60}$ and trim codegrees above $w_*^{-10}$. Both round counts satisfy $k_1\le w_*^{.01}$. The endpoint cap, forbidden-pair and history losses still tend to zero. The final full-load charge is now $w\log^2 w$, summable in reciprocal by (21).

These arguments prove a simultaneous result on the original interval. In the second convention there is no preliminary normalization, no population split left in the service guarantee and no requirement that $Y$ grow at a specified rate. Its smaller round count is essential to the argument given here.

**Consequence.** For either system, at all but $o(k_1T)$ uses drawn from the first $\lfloor Y^{.77}\rfloor$ layers in the chosen ordering, or from any layers with $b\le Y^{.77}$, the moderate load is $o(k_1Y)$. This holds even if the numerical sizes of the first layers exceed every fixed function of $Y$. In (20) replace $b$ in the denominator by $w$, preserving the factor $40b$ in the deficit threshold. The proof is the same singleton count and the same summable cross-layer charge. Consequently, if there is no positive mass of either alternative on these layers, a positive mass of the original population cannot be carried on any $Y^{.77}$ layers. This last implication requires both alternatives to be ruled out separately.

### 14. How high must the unresolved singleton be?

A further quantitative consequence is available on the layers with $b\le Y^{.77}$ in §13. For those uses the second alternative in (20) can be strengthened to
$$
                  X_j>L+20b\exp(.01\sqrt{\log Y}).                  \tag{22}
$$
The proof needs an extra source trim before grouping, which we now justify. Let $v=.01\sqrt R$. For $b$ in a dyadic block $[B,2B)$ up to $Y^{.77}$, all primes above $z$ with log at most $J(e^v+4)$ are contained in the deterministic log interval
$$
            [20 B/\sqrt{2R},\ 40 B(e^v+4)] .
$$
For large $Y$ its reciprocal prime mass is at most $v+O(\log R)$, with the usual truncation below $\log 2$ and above $L$. On source names $s\le T$ the probability of at least $r=\lceil 5v\rceil$ such primes is at most $2(v+O(\log R))^r/r!=\exp(-\Omega(v))$ by the product truncation in (6). There are only $O(R)$ dyadic **blocks of $b$**. This pays for the trim simultaneously and costs $o(T)$, regardless of how many different layers are in each block.

Suppose $X_j\le L+J e^v$. Every prime absent from $\operatorname{rad}(sp)$ in $\operatorname{rad}(s_j)$ has log at most $J(e^v+4)$. Among those above $z$ at most $g(e^v+4)$ can be absent. All high primes above the log interval are forced. Inside it there are at most $5v+2+g(e^v+4)$ available high primes and at most $5v+2$ are selected, including the possible extension prime. Each selected prime is used only once in $sp$. Therefore the number of high products at the site in this layer has logarithm at most
$$
             (5v+2)(v+O(\log R)) \le (.0005+o(1))R.
$$
This contradicts the lower bound $Y^{.006}$ in (20) on the surviving singleton uses. This argument does not require the extension prime to lie outside the log interval, and it does not assume an upper bound on powers in $s_j$.

Equations (18), (20) and (22) give a separation on the actual table. Most uses in this range must go to repeated positions of much smaller deficit or to singletons simultaneously carrying large radical excess and many different high products. In particular if a positive population has $D\le Y^{.02}$, then $40b+\log\log w\le .81R$ there. All rows at deficit at most $.81R$ number at most $f(1+e^{.81R})$. On these source layers $w=O(R)$, so (2) bounds the number of uses carried by all such repeated rows by $k_1 T e^{-.19R}R^{1+\kappa d+o(1)}=o(k_1T)$. Thus **only the extreme singleton alternative remains on these sources**. There is no claim that every collapse puts positive mass in this last range.


### 15. A layer with no substantial population below it

The following conclusion is useful even for arbitrarily slow collapse. Suppose a dyadic layer $V$ contains a positive fraction of all original rows with $D\ge .9R$. Suppose also
$$
             \#\{i:0<D_i\le 41\log V\}=o(T).                        \tag{23}
$$
The layer may move without any restriction on its size relative to $Y$. Under these hypotheses the repeated-output alternative **can be removed** for this layer. For a suitable logarithmic-window matching system, almost every distinguished use from the layer, in units of its own number of uses, has
$$
 P_{j,V}\ge Y^{1-o(1)},\qquad
 X_j>L+20\log V\,\exp((\sqrt2-o(1))\sqrt R).                         \tag{24}
$$
Here the first bound counts actually used high products in that matching. The second is a lower bound on the additive excess of the logarithm of the radical. A slowly diverging number of rounds, chosen below, replaces the original value of $k$.

Apply the whole-interval proof of §13 with the specified layer ranked first. In place of $\tfrac12\log R$ use any $w_*\to\infty$ no larger than that quantity, and $k_1=\lfloor w_*^{.01}\rfloor$. Choose $w_*$ so slowly that the fraction in (23) times $w_*^2$ tends to zero. The proof of (21) and every summable error still apply. On the first layer $w=w_*+1$. Repeated outputs have $X_j<L$ and go into (23) by (18). Their total contribution is $o(k_1 T)$ by the **within-layer** physical cap. Among the singletons discard uses with $N_{j,V}<k_1Y/\log Y$ at cost $o(k_1T)$. Dividing the remaining load by the cap (1) proves the first part of (24).

Here is a sharper argument for the second part, using the counting idea of the audit supplement with a different error estimate. Fix $0<c<\sqrt2$ and put
$$
       J=20b,\quad U=J(\exp(c\sqrt R)+4),\qquad
       \psi(s)=\sum_{\substack{q\mid s\\J/g<\log q\le U}}
                              \log(1+U/\log q).
$$
On all but $o(T)$ source rows in this one layer we have
$$
                         \psi(s)\le (c^2/2+o(1))R.                 \tag{25}
$$
To check this, split at $T^{1/4}$. Higher primes in $s\le T$ contribute at most four terms of size $O(\sqrt R+\log g)$. On lower primes use the entire original interval for the first and second moments, with no conditioning. Each product of two distinct primes tested is at most $\sqrt T$, and interval rounding contributes $o(1)$ even to the second moment since $R\le L$. For the mean, partial summation of Mertens' reciprocal-prime estimate gives the upper bound
$$
 \int_{J/g}^{U}\log(1+U/t)\,\frac{dt}{t}
       +O(1+\log(Ug/J))
         \le (c^2/2+o(1))R.
$$
Truncation at $T^{1/4}$ only reduces the mean. The variance is $O((1+\log(Ug/J))^3)=O(R^{3/2})$ by the squared-weight sum and the pair estimate. Chebyshev with deviation $R^{.9}$ proves (25). This exceptional set may be deleted as whole source names in that layer **before grouping**. Its cost tends to zero in units of $T$.

If $X_j\le L+Je^{c\sqrt R}$ then all primes above $e^U$ in $\operatorname{rad}(s_j)$ are forced in $sp$, and the sum of logs of omitted primes is at most $U$. On primes of that radical with $J/g<\log q\le U$, assign independent inclusion probabilities $\log q/(U+\log q)$. Each admissible high product gives a different subset on this interval, since higher primes are forced and the high part has no powers. The negative log probability of that subset is at most
$$
              \psi(s)+\log(1+Ug/J)+
                  \sum_{\rm omitted}\log(1+\log q/U)
                    \le(c^2/2+o(1))R.
$$
The middle term pays for the possible extension prime and the final sum is at most 1. Summing the probabilities of distinct subsets contradicts the first part of (24). This is a counting distribution on a fixed output, without an independence hypothesis on the actual start. Taking $c$ to $\sqrt2$ slowly by diagonalization proves (24).

In particular, if all but $o(T)$ rows lie in a bounded number of moving dyadic deficit layers, one can pass to a subsequence on which their ordered masses converge. Choose the smallest layer of positive limiting mass. Since $41\log V<V$ eventually, (23) follows. Thus in this branch genuine returns cannot all be accounted for by smaller-deficit repeats or by singletons with modest high products. The proof still allows the extreme singleton configuration of (24). It does not require that every collapse has such a first layer of positive limiting mass.


### Appendix. The translated restriction estimate

We rederive (7) to specify the restriction input into the new sampler. The argument follows the restricted-test method of [Green and Tao, Restriction theory of the Selberg sieve](https://arxiv.org/abs/math/0405581) in the one-form version of XXV §9.

Translate to $P\subset[1,N]$, $N=H+O(1)$, such that $a+x$ on $P$ avoids primes up to $Q_0=\lfloor N^{1/20}\rfloor$. Write $e(t)=\exp(2\pi i t)$ and $c_d(t)=\sum_{u\bmod d}^* e(ut/d)$. With the Möbius function $\mu$, take
$$
 G_0=\sum_{d\le Q_0}\frac{\mu^2(d)}{\varphi(d)}\gg\log N,\qquad
 \beta(t)=G_0^{-1}\left|\sum_{d\le Q_0}\mu(d)c_d(t)/\varphi(d)\right|^2.
$$
On the required points $\beta(a+x)=G_0$. Its zero coefficient is 1. Nonzero reduced frequencies have squarefree denominator $q\le Q_0^2$, with coefficient bounded by
$$
 \prod_{\ell\mid q}\left(\frac{2}{\ell-1}+\frac{\ell-2}{(\ell-1)^2}\right)
       \ll_\epsilon q^{-1+\epsilon}.
$$
At a prime of $q$ use one nonzero component, on either side of the square, or two nonzero components with prescribed difference. An outside prime must occur on both sides with coincident frequencies or on neither side. The sum of common outside factors contributes at most $G_0$ before division. Translation changes only phases.

For $S\subset\mathbb Z/N$ of size $m_0$ and $|u_h|\le1$ put $F(x)=\sum_{h\in S}u_h e(hx/N)$. We need
$$
      \frac{\log N}{N}\sum_{x\in P}|F(x)|^2\ll_\epsilon m_0^{1+\epsilon}.
$$
For $m_0>N^{1/10}$ use Parseval. Otherwise majorize by the sum over integers weighted by $\beta(a+x)$ times a nonnegative rapidly decreasing function of $x/N$, at least 1 on $[0,1]$ and Fourier supported in $[-1/4,1/4]$. Square the modulus of a suitably dilated inverse transform of a smooth bump to obtain one. Poisson summation leaves only pairs $h,h'$ whose difference divided by $N$ lies within $1/(4N)$ modulo 1 of a reduced frequency. For each pair at most one qualifies by spacing $Q_0^{-4}$. Terms with $q>m_0$ thus cost $O_\epsilon(m_0^{1+\epsilon})$.

For smaller denominators, take absolute values, bound the coefficients by $O_\eta(m_0^\eta/q)$ and extend to all residues. Majorize the short arc by a constant times the Fejér kernel of order $\lfloor N/2\rfloor$ divided by $N$. Summing over residues leaves, up to $O_\eta(m_0^\eta)$, at most
$$
 \frac1N\sum_{|v|\le N/2}
    \left|\sum_{h\in S}e(hv/N)\right|^2
                       \sum_{\substack{q\le m_0\\q\mid v}}1.
$$
The zero term is $O(m_0^3/N)$. Away from zero the normalized $l$-th moment of the divisor count is bounded by
$\sum_{q_1,\ldots,q_l\le m_0}1/[q_1,\ldots,q_l]\ll_l(1+\log m_0)^{2^l-1}$.
Indeed extend the lcm sum to all prime powers at primes through $m_0$. The local factor is $1+(2^l-1)/p+O_l(p^{-2})$. Hölder, Parseval and the trivial supremum bound give $O_l(m_0^{1+1/l}(1+\log m_0)^{(2^l-1)/l})$. Take $l$ large and $\eta$ small. This proves the test, which also gives the upper sieve by taking $S=\{0\}$.

For $v>2$ use dyadic levels of a coefficient sequence of $\ell^{v/(v-1)}$ norm 1. A level of size $2^{-i}$ contains at most $2^{(i+1)v/(v-1)}$ coefficients. The square-root test bounds times the level sizes sum geometrically for sufficiently small $\epsilon$. Duality now gives an $\ell^v$ bound on the transform of a function in $L^2$ of the measure $(\log N/N)1_P$. Take the density of uniform probability on $P$, twisted by $e(\theta x/N)$. Its norm is $(N/(|P|\log N))^{1/2}$. Integrate over $0\le\theta<1$ and divide by $N$. This proves (7) with a constant depending only on the fixed $v$, uniformly in the translate.

