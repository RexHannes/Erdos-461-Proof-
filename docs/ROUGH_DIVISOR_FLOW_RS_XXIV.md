# Erdős #461 · Rising Sea XXIV
## Routing repeated queries through complete arithmetic progressions

Candidate proofs for review. The uniform linear bound remains open here. Sections 1–5 require no earlier Rising Sea theorem.

### 1. Main result

For $T\ge3$, $n\ge0$ integers put
$$
 s_x=\prod_{p<T}p^{v_p(n+x)},\quad X_x=\log\operatorname{rad}s_x,\quad
 f=\#\{s_x:1\le x\le T\},\quad L=\log T,\quad Y=T/f,\quad R=\log Y.
$$
A collapse means $Y\to\infty$. Equal full names $s$ have spacing divisible by $2s$, since the remaining cofactors are odd. Thus
$$
 E=\{x:X_x>L\},\qquad |E|\le f,\qquad
 \#\{x:s_x\ge T/U\}\le (1+U) f\quad(U\ge1).                     \tag{1}
$$
A single interval supplies complete progressions with steps prescribed independently of the start. We will give almost every original query a separate slot. Different slots can represent the same physical position.

Take $1<B<W$ with
$$
 B\to\infty,\quad \log B=o(\log W),\quad\log W=o(R).              \tag{2}
$$
Thus $W$ may diverge arbitrarily slowly. Write $H_d=T/d$, $I_d=\{1\le j\le T:d\mid n+j\}$ and $N_d=|I_d|$. Form a tree with root 1 and nodes
$$
       d>1\text{ squarefree},\qquad B\le H_d<P^-(d),              \tag{3}
$$
ordered by divisibility. Here $P^-$ denotes the least prime factor. Stop at the first node $c$ with $H_c\le W$ on each path. Write $\mathcal C$ for these boundary integers. Some paths may end without reaching the boundary.

**Theorem 1.** On any collapse choose any positive integer $Q=o(B)$ and any prime set $\mathcal P$ even from the completed table, with
$$
                \sum_{p\in\mathcal P,\ B<p<T}1/p=o(1).            \tag{4}
$$
Put $Z_j=\prod_{B<p<T,\ p\notin\mathcal P,\ p\mid n+j}p$. There exists a subfamily $\mathcal C'$ using none of the specified primes with the following properties.

* $\sum_{c\in\mathcal C'}N_c=(1-o(1))T$ and $B-1\le N_c\le W+1$. Keep **every** point of every retained progression. With $r_j=\#\{c\in\mathcal C':j\in I_c\}$, at each covered point
$$
              r_j\ge Y/W^2,\qquad Z_j\ge (T/W)r_j\ge TY/W^3.      \tag{5}
$$
Consequently these points stay singletons even if we change the coordinates at primes through $B$ and those in $\mathcal P$ arbitrarily by CRT.
* All but $o(T)$ original queries $x$ can be sent injectively to slots $(c,j)$, $c\in\mathcal C'$, $j\in I_c$. Keep only genuine repeated queries. Let $d_x$ be the largest node, including the default 1, dividing the full name $s_x$. Then
$$
        d_x\mid c,\qquad Qd_x\mid x-j .                            \tag{6}
$$
The same $d_x$ applies to the entire fibre. The allocation and exceptions may depend on $Q$ and the deletion.
* At least $(1-o(1))TY/2$ **different unordered pairs of directions** meet, already counting only injected slots. Each such pair determines a unique meeting point. Along any one retained progression the lists of other directions met at its different positions are disjoint.

No normalization is assumed. The offset $|x-j|$ in (6) need not be a genuine repeat distance. Section 5 relates the construction to actual repeats separately.

### 2. Zero start and the tree

For two nodes $d<e$ with $d\nmid e$, a prime of $d/\gcd(d,e)$ exceeds $T/d$. Hence $\operatorname{lcm}(d,e)>T$. This proves uniqueness of the parent and disjointness in $[1,T]$ of ordinary multiples of incomparable nodes. At the actual start their progressions can meet in at most one place. Also $d\mid e$, $d<e$ implies $H_d>H_e^2$ by applying (3) to a prime of $e/d$. There are at most $T/B$ nonroot nodes.

Let $N_d^0=\lfloor T/d\rfloor$ and $D_0=T-\sum_{c\in\mathcal C}N_c^0$. This is nonnegative. It counts exactly the ordinary rows terminating without reaching the boundary. We claim $D_0=o(T)$. Here only $B\to\infty,\ \log B=o(\log W)$ and $W\le T$ are needed.

For a uniform ordinary integer $a\in[1,T]$, fix $k$ and choose $k$ numbers $u_i$ between $\log B$ and $\log W$ with every successive ratio (including the endpoints) tending to infinity. The variables
$$
          u_i^{-1}\sum_{p\le e^{u_i}}v_p(a)\log p
$$
converge jointly to independent copies of the sum of the points of a Poisson process on $(0,1]$ of intensity $dz/z$. First restrict $\log p/u_i$ to $[\delta,1]$ and count distinct primes on a fixed partition there. These prime intervals are eventually disjoint. Joint factorial moments of any fixed total order $m$ have rounding error at most $e^{m u_k}/T=o(1)$ by counting multiples of products of distinct primes. Repeated indices in the factorized reciprocal sums cost $o(1)$, and Mertens' theorem gives the required means. The Poisson moments determine the law. Approximate the weight by step functions, use the mean bound $\delta+O(1/u_i)$ for the omitted small primes and $\sum_p(\log p)/(p(p-1))<\infty$ for powers beyond the first.

The limit has positive probability in $(1/3,2/3)$, by requiring one jump in $(.4,.5)$ above a small cutoff and no other jump above it, then using Markov below the cutoff. Also $\log(T/a)=O_{\Pr}(1)$ and the chance of any squared prime above $e^{u_1}$ dividing $a$ tends to zero. On a successful scale the high part $d$ of $a$ on primes $>e^{u_i}$ thus satisfies $\log B<\log H_d<u_i<\log W$ outside the exceptional events just estimated. In particular it is a node of (3) on or below the boundary. Its ancestors divide $a$. Taking the length limit first and then $k\to\infty$ proves the claim. This calculation is on the reference interval and does not posit a random-residue law on actual outputs.

### 3. A finite matching across all scales

At each internal node $d$ (by convention including nodes with no children and $H_d>W$), let
$$
            \delta_d=N_d^0-\sum_{e\text{ child of }d}N_e^0\ge0 .
$$
Telescoping gives $\sum_d\delta_d=D_0$. This identity pays the cost of every scale at once.

Partition the actual slots at $d$ by $j\bmod Q$. In each cell match parent slots to child slots $(e,j)$, first keeping one child at the same position wherever possible. Then match unused parents to remaining children in the cell arbitrarily until one side is exhausted. The sum of unmatched parent counts at $d$ is at most
$$
              \delta_d+2Q(1+\#\{\text{children of }d\}).            \tag{7}
$$
Indeed all keys are coprime to $Q$ for large $T$, and each cell at each key differs from $N_e^0/Q$ by at most two, by counting one residue class modulo $Qe$. Take the positive part of the difference cell by cell. Thus at most $D_0+2Q(1+2T/B)=o(T)$ root tokens fail to reach a boundary slot. The paths are injective at every slot by construction.

A change of position lands at a point belonging to two incomparable child grids. Their lcm is squarefree and $>T$, so this is an actual member of $E$. For a true repeated source $x$ outside the exceptional rows of (1) with $U=W$, the nodes dividing $s_x$ form a single chain and none is on or below the boundary. The first matches preserve its exact position all the way to $d_x$. Any switch there or later stays within $I_{d_x}$ and the same residue modulo $Q$. This proves (6) prior to trimming. Arbitrary local matchings need not preserve $d_x$.

With $k_d(j)$ the number of children at $j$ in grid $d$ we have
$$
 \sum_{j\in I_d}(k_d(j)-1)_+
  =\#\{j\in I_d:k_d(j)=0\}+\sum_{e\text{ child}}N_e-N_d .
$$
The sum over internal nodes of the absolute values of the final differences is at most $D_0+2T/B$, by comparison with zero. Thus missing children must be balanced in aggregate, even though the same physical singleton can supply branches in more than one grid. Following the matches prevents counting the same final slot twice.

### 4. Whole-grid deletion and the true reuse scale

First $\sum_{c\in\mathcal C}N_c=T-D_0+O(T/B)$. Removing every direction touched by (4) costs at most
$$
                T\sum_{p\in\mathcal P,\ B<p<T}1/p+T/B                 \tag{8}
$$
slots. The ordinary multiples of boundary keys are disjoint and each discarded ordinary multiple is divisible by one of these primes. Charge rounding only once per key. This bound has no logarithmic weights.

Next discard the whole of any grid containing even one point outside $E$. Each such point has a full label divisible by $c$. A single such **name** cannot witness two different boundary keys, since its radical would then exceed $T$. Thus the cost is at most $(W+1)f$. Repeatedly remove all directions through any point of current positive degree $<Y/W^2$, until none remains. Each chosen point disappears forever, so this costs at most $(W+1)fY/W^2=o(T)$. For a surviving point $j$, the integers $Z_j/c$ for its $r_j$ incident directions are distinct positive integers, all at most $WZ_j/T$. This proves (5), including simultaneous removal of the entire low range through $B$.

Discard paths ending in deleted slots, at most one per slot. Discard singleton sources and the at most $(1+W)f$ rows from (1). Denote by $a_j$ the number of remaining paths ending at $j$. Then $\sum a_j=(1-o(1))T$ on at most $f$ points. The number of distinct colliding pairs is
$$
                \sum_j\binom{a_j}{2}
              \ge\frac12\left(\frac{(\sum a_j)^2}{f}-\sum a_j\right).
$$
Here we used the single-meeting property. This proves the theorem. More generally one may take $W=o(Y)$ and any degree threshold $k$ with $k(W+1)=o(Y)$ to get $Z_j\ge (T/W)k$. The argument works even if the prescribed prime deletion contains almost all the signed excess in a separate test, provided (4) holds. It does not give a lower bound of order $RT$ on the sum of the remaining logarithmic excess.

### 5. Exactly which distances have the stronger anchors?

A consequence of the proof is
$$
 \#\{1\le h<T:\ c\mid h\text{ for some }c\in\mathcal C'\}
                    =(1-o(1))T.                                   \tag{9}
$$
Indeed these disjoint sets have sizes $N_c^0$ up to the one possible endpoint. For each such $h$, **every** position with $h\mid n+j$ is on the complete progression $I_c$ and satisfies (5). At least one exists. If $s_x=s_{x+h}=s$ the true label is exactly $\gcd(h,x-j)$, since $s\mid h$ and $(n+x)/s$ is coprime to $h$. Thus any such $j$ works simultaneously for all pairs at that distance. A physical anchor in (9) works on at least $r_j$ distinct distances (take $h=c$), and at most $(W+1)r_j$ of the displayed distances. This counts available distance classes including classes that might contain no repeat.

The qualifier on (9) matters. It is an ordinary counting statement. A gap drawn from the equal-label law can be concentrated on a very small set. It would be circular to use (9) to transfer a positive mass of that law without a separate estimate.

**A partial converse for concentrated clusters.** For any nonempty set $A$ of physical positions, put $u_c=|I_c\cap A|$. Then $\sum_{c\in\mathcal C}\binom{u_c}2\le\binom{|A|}2$, since two positions determine at most one step of this family. Conversely, two steps meet at most once. For any subfamily confined to $A$, of total slot mass $M$ and $m$ directions,
$$
                        M^2/|A|-M\le m(m-1).                      \tag{10}
$$
This is elementary double counting in the other order. Even the large pair requirement of Theorem 1 is compatible with (10) for slowly growing $Y$.

### 6. A stronger pointwise bound by counting the possible complements

The threshold (5) can be raised far beyond a constant times $R$ on the log scale. Fix $0<b<\sqrt2$. Write
$$
            A=\exp(b\sqrt R),\qquad U=2A,\qquad t=\log U .
$$

**Theorem 2.** Theorem 1 including (9) holds with the simultaneous additional conclusion
$$
                     \log Z_j>L+A                                 \tag{11}
$$
at **every** point of every surviving progression. In particular a thin prime band cannot be the only source of the extreme physical outputs in this theorem, no matter how large its logarithmic weight.

Here is a counting argument useful also for the exact names below. Put
$$
 \psi_U(d)=\sum_{p\mid d,\ \log p\le U}\log\left(1+\frac{U}{\log p}\right).
$$
For uniform $d\in[1,T]$, and also for the actual $d=s_x$ with $x$ uniform, one has for each fixed $\eta>0$
$$
       \Pr\big\{\psi_U(d)>(1/2+\eta)t^2\big\}=o(1).                \tag{12}
$$
We give the details since second moments can fail if the prime range is allowed to grow too rapidly. The full harmonic mean of the weights through $e^U$ is at most $t^2/2+O(t+1)$ by Mertens and partial summation. Indeed the extra $\log(1+\log p/U)$ costs $O(1)$, and the main integral is that of $t-\log\log p$ against reciprocal prime mass. The sum of squared weights divided by $p$ is $O(t^3)$. Up to $T^{1/4}$, expanding the variance incurs at most $O((t+1)^2 T^{-1/2})$ in CRT rounding, by counting the multiples of each prime and each pair. For the omitted primes below or at $T$ the expected count is $O(1)$ including rounding, so their expected weighted sum is $O(t+1)$. Chebyshev and Markov prove (12), even if $e^U>T$.

For a fixed squarefree $v$ consider divisors $c$ with
$$
                v/c\le e^U,\qquad \psi_U(c)\le (1/2+\eta)t^2.
$$
Every prime of $v$ above $e^U$ belongs to $c$. At smaller primes, encode the subset of included primes by independent choices with inclusion probabilities $\log p/(U+\log p)$. The negative log probability of its exact choices is
$$
          \psi_U(c)+\sum_{p\mid v/c}\log(1+\log p/U)
          \le(1/2+\eta)t^2+1 .
$$
Different divisors give disjoint events. Hence there are at most $\exp((1/2+\eta)t^2+1)$ possibilities. This is a deterministic bound using a probability measure chosen just for the count. It imposes no independence on the integer table.

Discard entire boundary progressions whose key fails (12). Their ordinary multiples all fail the same test, so their total actual cost is $o(T)+O(T/B)$ by disjointness and rounding. Do this before the removals and peeling in §4. At any surviving point with $\log Z_j\le L+A$, each incident direction $c$ divides $Z_j$ with $Z_j/c\le W e^A\le e^U$. The count just proved with $v=Z_j$ contradicts $r_j\ge Y/W^2$ on taking $(1/2+\eta)b^2<1$. This proves (11).

**Why this does not close the problem.** The count controls the number of different directions fitting in a row of limited excess. If the row already exceeds the new threshold the argument leaves its capacity unrestricted. For instance $\operatorname{rad}s_j$ can contain every prime below $T$ at one prescribed row. The remaining issue involves simultaneous capacity at many different rows.

### 7. Different large products at every point of the retained progressions

A further improvement imposes diversity without assuming an upper bound on $Z_j$. Put
$$
 z=\exp\left(\min\{Y^{.45},L/(10R)\}\right),\qquad
 c_{>z}=\prod_{p\mid c,\ p>z}p.
$$
If $z<B$ this equals $c$. 

**Theorem 3.** In Theorems 1–2 one may require that at **every** covered point the surviving directions have at least $Y^{.005}$ distinct values of $c_{>z}$. In particular
$$
                    Z_j> (T/W) z                                 \tag{13}
$$
for every such point. The small positive power is for definiteness.

**Proof.** Set $\mu=.45R$, $\ell=\lfloor 1.001\mu\rfloor$ and $m_0=\lceil3.75\mu\rceil$. For $m_j=\#\{p\le z:p<T,\ p\mid n+j\}$ and any integer $u\le 3\mu$,
$$
        \sum_{j=1}^T\binom{m_j}{u}\le 2T\,(\mu+C)^u/u!.             \tag{14}
$$
Indeed $z^u\le T$ so this is just counting multiples. Mertens bounds the mean parameter by $\mu+C$ even if $z$ stays small. For the reference interval the mean and variance of the count are at most $\mu+O(1)$ by the first two moment calculation. Discard all boundary directions with more than $\ell$ primes through $z$. All their ordinary multiples fail the same test, so this costs $o(T)$ slots.

We claim the deterministic estimate
$$
                 \sum_{j\in E} \sum_{i=0}^{\ell}\binom{m_j}i
                      \le T\exp(-.010R)                           \tag{15}
$$
eventually. For $m_j<m_0$ this is at most
$$
 f(\ell+1)\binom{m_0}{\ell}
 \le T\exp\{-R+\mu\,h(3.75,1.001)+o(R)\},
$$
where $h(x,y)=x\log x-y\log y-(x-y)\log(x-y)$. For $m_j\ge m_0$ bound the inner sum by $(\ell+1)\binom{m_j}\ell$. With $u=\lfloor 2.75\mu\rfloor$, the ratio $\binom{m_j}\ell/\binom{m_j}u$ decreases in $m_j$. Apply (14) and bound this ratio by its value at $m_0$. Stirling gives the bound
$$
 T\exp\left\{\mu\left[h(3.75,1.001)-I(3.75)\right]+o(R)\right\},
                 \qquad I(x)=x\log x-x+1 .
$$
Here $h(3.75,2.75)-2.75(1-\log2.75)=I(3.75)$. Since $h(3.75,1.001)<2.177$ and $I(3.75)>2.206$, both estimates have strict slack for (15). In particular this argument never assumes a high moment with product of moduli greater than $T$.

During the peeling in §4 also delete all directions through a point whenever the positive number of different high products there is less than $Y^{.005}$. At a given high product there are at most $\sum_{i\le\ell}\binom{m_j}i$ choices for the low part. Each chosen point is charged at most once. Thus the extra loss in entire progressions is at most
$$
              (W+1)Y^{.005} T\exp(-.010R)=o(T).
$$
The previous pruning estimate remains valid when the two procedures are interleaved. Two distinct high products imply that some incident $c$ omits a prime $>z$ of another incident key. Then $Z_j/c>z$. This proves (13).

The same argument before peeling bounds the total slots captured by any postselected list of at most $Y^{.005}$ high products per point in $E$, after the reference trimming. The passage to whole progressions is important. A statement only for a random slot would allow one exceptional position to break a required progression.

### 8. Distinct positions and the role of the direction theorem

Let $\alpha$ solve $\alpha^3-4\alpha+2=0$ in $(1,2)$ and $\sigma=1/\alpha$. For each $\epsilon>0$, **any** postselected set of $\le T^{\sigma-\epsilon}$ positions receives $o(T)$ slots in the boundary family. Here the conclusion applies to slots in the set. Deleting every direction touching the set would require an additional estimate.

For each fixed density $\delta>0$ use Szemerédi's theorem with fixed progression length $k$ large enough for the direction bound below. A boundary grid of density at least $\delta$ on the set supplies a $k$-term progression for large $T$. Distinct grids supply distinct steps since a common step is less than $T$ and is divisible by both directions. By the finite-slope Katz–Tao bound the number of such grids is $O_\eta(|A|^{\alpha+\eta})$ with $A$ the selected set. Choose $\eta$ small. The sparse grids cost at most $\delta\sum_c N_c$ before $\delta\downarrow0$. For the dense grids $W=T^{o(1)}$ absorbs the power saving.

Here and below the reduction to slopes uses [Katz–Tao, §§3–4](https://arxiv.org/pdf/math/0102135) in the rational-slope formulation of [Tao, §1](https://arxiv.org/pdf/2511.15135). Clear denominators of $1/(1+r)$ on the finite slope set, with value zero at infinity, by an integer $D$. Shift the indices by $a$ so they lie in $[0,k-1]$. For a progression $b+jh$ use $y=b+ah,\ x=y+Dh$. Each projection after rescaling is a selected term, and $x-y$ distinguishes steps. This gives the bound just used. There is a three-term version with $\sigma=6/11$.

Consequently the deep output set in (11)–(13) has size at least $T^{\sigma-o(1)}$, and discarding $o(T)$ more *queries* gives output load at most $T^{1-\sigma+o(1)}$ in (6). Indeed the heavily loaded positions form a list of the allowed size at each fixed exponent slack. This last deletion concerns the assignment and leaves the complete progression system unchanged.

### 9. Keeping the entire repeated name

Here is a second construction. It sacrifices the all-speed, all-row quantifier in exchange for preserving the **entire** $s_x$ and returning a true repeat displacement to a query of precisely that name. The exact exception is given in terms of the spread of the deficits, as opposed to a normalization hypothesis.

For a repeated name $s$ put $F_s=\{x:s_x=s\}$, $m_s=|F_s|$, $H=T/s$ and $D=\log H$. Consider any postselected union of $k$ dyadic layers $V\le D<2V$, $V$ a power of two. Assume for a fixed $0<\gamma<1$ that
$$
                              k\le Y^{1-\gamma}.                   \tag{16}
$$
All exceptional counts below are absolute $o(T)$, with no division by the mass of the selected layers. For example all typical rows are covered if $Y\ge(\log\log T)^{1+\epsilon}$ for fixed $\epsilon>0$, by choosing $0<\gamma<\epsilon/(1+\epsilon)$, since $D\le L$ and $D\ge .9R$ except for $o(T)$ rows by (1). For arbitrarily slow collapse, (16) is available for any such selection. Tightness on this many layers has not been proved.

**Theorem 4 (prime extensions).** Put $\lambda=\gamma/100$, $K_s=\max(1,H/(Dm_s))$, $W_s=Y^\lambda K_s^{1+\lambda}$. There is a constant $\eta>0$ depending only on $\gamma$ such that for every fixed $A_0>0$ we may take
$$
               a=\max\{A_0 R,\min(Y^\eta,\eta L)\}.
$$
Outside $o(T)$ rows of the selected population, for the query's exact name $s$, all but a vanishing fraction of primes
$$
                     H/(2W_s)<p\le H/W_s                           \tag{17}
$$
are coprime to $s$ and give a complete progression $I_{sp}$ with
$$
    X_j>L+a,\quad s\mid s_j\quad\text{for every }j\in I_{sp}.        \tag{18}
$$
Moreover each of these points lies on at least $Y^\lambda$ distinct retained directions. The lengths are between $W_s-1$ and $2W_s+1$. Within a fixed fibre any two points determine at most one of its directions.

**Theorem 5 (genuine linked gaps).** Using the Fourier and sparse concentration inputs specified in §11, there exists $\delta=\delta(\gamma)>0$ such that outside $o(T)$ rows in (16), each query $x$ has at least $H^{1/2+\delta}$ different positive distances $|z-y|$ with $s_y=s_z=s_x$ and $j=x-y+z$ on a retained progression of Theorem 4 for that very name. For $x$ in the first half by rank in $F_s$ take $y,z$ in the third and fourth quarters, respectively. For $x$ in the second half take them in the second and first quarters. Each counted distance has at least $m_s^2/(HD^{10})$ representations by these quarters. Rounding at most a bounded number of ranks in making the quarters does not matter. The order keeps the translated position inside the real interval.

The result gives many distinct distances escaping the near-threshold band. Their proportion in the unweighted repeat law could still vanish. They do not bound the number of *different* directions through a point with very large $X_j$ from above.

### 10. Proof of Theorem 4

Omit rows with $D<.9R$, and retain just layers meeting $[.9R,L]$. Put $M=1+k+R$. The one-root upper sieve on the interval of $H+O(1)$ consecutive cofactors gives $m_s\ll H/D$, since the cofactors of a true name avoid all primes below $T$. The bound follows, for example, by sieving through $H^{c}$ for a sufficiently small fixed $c$ by the ordinary linear sieve. We may require
$$
       s/\operatorname{rad}s\le1+R,\qquad
       K_s\le\min(Y,(\log D)^2).
$$
For the first assertion the ratio is tight by discarding squares at primes above $P$ at cost $\sum_{p>P}p^{-2}+\pi(T)/T$, then using tightness at the finitely many remaining primes by progression counts. For the other assertions, on a layer the harmonic sum of possible $s$ is at most $1+V$, so the row fraction with $K_s>U>1$ is $O(1/U)$. Sum $O(k/Y)$ globally and $O((\log V)^{-2})$ over dyadic $V>.45R$. The costs vanish. In particular $W_s\le e^{D/10}$ eventually and $W_s/K_s\le Y^{2\lambda}$.

Let $\mathcal B$ be the union of prime bands $(e^{.8V},e^{2V}]$ over the layers, restricted to primes below $T$. It contains (17) and has harmonic mass $O(k)$. Write $\omega(v)$ for the number of distinct divisors from $\mathcal B$. We may require $\omega(s)\ll M$, since expanding $2^{\omega(s_x)}$ on $s_x\le T$ gives total $\le 2T\prod_{p\in\mathcal B}(1+1/p)$ by counting multiples. For excluding primes dividing $s$ inside (17) use the finer fact that the row-weighted count of prime factors from the single enlarged band on layer $V$ is $O(1)$ in units of $T$. Indeed sum $O(1/(sV))$ over these $s$, first over multiples of each prime, whose harmonic mass is $\le(1+V)/p$. Thus having more than $e^{V/4}$ such factors costs a summable tail. By the prime number theorem there are $\asymp H/(W_s D)$ primes in (17), at least a constant times $e^{.9V}/V$. Hence the fraction excluded tends uniformly to zero.

Among candidate primes not dividing $s$, call $(s,p)$ bad if even one point on its progression violates the strict inequality in (18). For each bad pair record just **one name** $v=s_j$ at such a point. In addition record
$$
 c=s/\operatorname{rad}s\le 1+R,\qquad
 q=\operatorname{rad}v/\operatorname{rad}(sp)\le 2(1+R)Y^{1+2\lambda}e^a=:Z_0,
 \qquad p.
$$
Then $sp=c\operatorname{rad}v/q$. For fixed $v,c,q$, there are at most $O(M)$ choices of $p$, since $\omega(sp)=\omega(s)+1$ for every admitted representation of that direction. This avoids paying for all the extra prime factors of the output. In particular **no** bound on the number of repetitions of $v$ is needed.

Write $\tau_0(v)$ for the number of squarefree divisors of $v$ up to $Z_0$. For each fixed integer $r\ge2$,
$$
 \sum_{v:\operatorname{rad}v\le Te^a}\tau_0(v)^r
 \ll_r T(1+\min(e^a,Z_0^r/T))(1+\log Z_0)^{2^r-1}.              \tag{19}
$$
The sum is over distinct occurring names. Select one physical representative per name, expand the $r$ divisors and take their squarefree lcm $d$. It is at most $\min(Te^a,Z_0^r)$, so the number of representatives is bounded by $T/d+1$ for that tuple. Each prime of $d$ has $2^r-1$ possible membership patterns. The bound follows by the Euler product over primes through $Z_0$ and Mertens.

For $a=A_0R$ take $r>2(1+A_0)/\lambda$ and use the first bound in the minimum in (19). Hölder gives $\sum_v\tau_0(v)\ll f Y^\lambda$ on the indicated names, absorbing fixed powers of $1+R$. For the second choice $a=\min(Y^\eta,\eta L)$, we need only the case $a>A_0 R$. We may first enlarge $A_0$ to at least 1. Choose $r>4/\lambda$ fixed, then choose $\eta>0$ so small that $6r\eta<1$ and $\eta 2^r/r<\lambda/4$. Then $\log Z_0\le 5a$ eventually, so $Z_0^r\le T$ and the same Hölder bound follows. These choices leave $\eta$ independent of $A_0$.

A failed pair costs at most $O(W_s/K_s)$ in the sum of failed fractions weighted by $m_s$, by the prime count and the one-root bound. Thus the total cost, across **all** layers, is
$$
           O((1+R)M f Y^{3\lambda})=o(T).                          \tag{20}
$$
Apply the pruning of §4 to the remaining distinct directions with degree threshold $Y^\lambda$. At most $fY^\lambda$ directions are deleted, each invalidating $O(M)$ pairs of weight $O(Y^{2\lambda})$ apiece. The same budget pays this cost. Markov proves the desired assertion. The retained family can include directions generated by names whose *fraction* of successes is later deemed too small. All these directions still have the required pointwise properties. Finally $sp_1p_2>T$ for distinct primes in (17) since $H>4W_s^2$. This proves the last claim about a fixed fibre.

### 11. Proof of Theorem 5 and analytic dependencies

We specify which inputs have to survive independent review. They are [XXIII Part I §4 and Part II Theorem 1 (1)](https://github.com/RexHannes/Erdos-461-Proof-/blob/a27eac283e555f53fc4a9fc31b2cbdcf3eae67bf/docs/LINKED_GAPS_AND_EXPANSION_RS_XXIII.md), with the real-frequency bound [XXII §9 (8)](https://github.com/RexHannes/Erdos-461-Proof-/blob/99a21c1e08d76946191045b5f7cfe1c7647a9c57/docs/TWO_STARTS_AND_EXPANSION_RS_XXII.md). The first amplification here is to keep the full range of restriction exponents. The second is to choose the progression length separately for each full name and charge failed directions in units of original queries.

Write $N=H+O(1)$ for the actual grid length at $s$, with $n+j=s(b+r)$, $b=\lfloor n/s\rfloor$ and $1\le r\le N$. Suppose a fixed positive fraction of a half of the queries violates Theorem 5. Draw independently a violating query from that part and two sources from the prescribed quarters. Let $\pi$ be the law of the resulting $r_1-r_2+r_3$ in $[1,N]$.

For each of the three uniform source laws $\mu_i$ the translated [Green–Tao restriction argument, Propositions 3.1, 4.1–4.2](https://arxiv.org/pdf/math/0405581) gives for fixed $2<p_0<3$
$$
            \int_0^1|\widehat\mu_i(\theta)|^{p_0}d\theta
                     \ll_{p_0} K_s^{p_0/2}/N.                     \tag{21}
$$
Constants may also depend on the fixed violating fraction. To clarify the uniformity, use the enveloping sieve for the form $r$, translated afterwards by $b$, with sieve parameter $Q_0=\lfloor N^{1/20}\rfloor$. Its rational Fourier coefficients change only by phases. On the support $P$ of a source it dominates $\beta_*=c\log N\,1_P$ by the all-integers lower bound, as the cofactors avoid all primes up to $Q_0$. In the restricted test (4.2) of Green–Tao for $\beta_*$, frequency sets of size $m>Q_0^\xi$ are handled by Parseval, $O(m\log N)\ll_\xi m^{1+\xi}$. For $m\le Q_0^\xi$ majorize the nonnegative test by the translated envelope, then apply the smooth cutoff and absolute Fourier coefficient estimate in their small-set proof. These use no pointwise bound at the translated height. This gives the test for each fixed small $\xi>0$. Dyadic summation allows every fixed dual exponent $p_0/(p_0-1)<2$ by taking $\xi$ sufficiently small. Dualize and integrate the grid shift as in their (4.8). Division by $(c|P|\log N/N)^{p_0}$ gives (21). No uniform constant as $p_0\downarrow2$ is assumed.

Use $p_0=2+\lambda$ and $|\widehat\mu_i|\le1$. By Hölder and inversion,
$$
         \|\pi\|_\infty\le\int|\widehat\pi|
                    \ll K_s^{1+\lambda/2}/N .                     \tag{22}
$$
Using $p_0=3$ alone would lose an extra factor nearly $\sqrt{K_s}$. That factor matters in (20).

Set $Z(r)=\sum_{p\ {\rm good},\ p\mid b+r}\log p$ over the primes of (17) whose complete directions remain. Take $u=\log(W_s/2)$. They lie in $(e^u,N e^{-u}]$ for large $T$. The sum of $\log p/p$ on these primes is $\log2+o(1)$ by the prime number theorem and the vanishing fraction of omissions. XXII (8) bounds the Fourier transform of the centered sequence, extended by zero outside the grid, by $O(N(1+u)^4 e^{-u})$. Its proof takes absolute values on individual primes, hence allows the postselected subset. Together with (22) this gives
$$
     \mathbb E_\pi Z=\log2+o(1)+O(K_s^{1+\lambda/2}(1+u)^4/W_s)
                      =\log2+o(1).                               \tag{23}
$$
Indeed $u=O(R)$ and $W_s=Y^\lambda K_s^{1+\lambda}$.

Choose a fixed $\theta>0$ with $(1+\lambda)(1-\theta)>1+\lambda/2$. By XXIII Part II (1), for some $\delta_0>0$ the largest $\lfloor N^{1/2+\delta_0}\rfloor$ values of $Z$ have sum
$$
             O_\theta(N W_s^{-(1-\theta)}+N^{1-\delta_0}).
$$
They contribute $o(1)$ to (23) by (22), the choice of $\theta$ and $K_s\le(\log D)^2$. Decrease $\delta_0$ below $1/10$ if necessary. All remaining values are $O(N^{1/2-\delta_0})$. At each violating query the counted distances have probability $O(H^{1/2+\delta}/m_s)$ since each $y$ fixes at most one $z$ at a given oriented distance. Their contribution off the largest entries is $o(1)$ for $\delta=\delta_0/4$. Distances with too few representations have mass $\le 64/(HD^{10})$ at each output conditional on that query. Their total payment is $o(1)$ since $\sum_r Z(r)\ll H$ by progression counts. These exhaust the positive values, contradicting (23). Uniformity for every fixed violating fraction and averaging over retained names prove Theorem 5.

For a selection-independent meaning of failure, form all directions (17) satisfying (18) for all repeated names with $D\ge .9R$, $p\nmid s$ and $K_s\le\min(Y,(\log D)^2)$, before choosing layers. Take the maximal subfamily with minimum positive degree $Y^\lambda$ or more, by peeling. Every locally retained family is contained in this global family, since no first deletion from such a family is possible. Test Theorem 5 against this global family.

**An implication at arbitrarily slow speed.** Apart from $o(T)$ rows, a failure of this linked conclusion cannot be captured by *any* $Y^{1-\gamma}$ dyadic deficit bands. For example choose the bands after counting failures, in decreasing order of failure mass. If failure has a fixed positive mass, the conditional probability of falling outside the leading bands tends to one. In particular for any $\gamma'>\gamma$, even all layers with $D\le\exp(Y^{1-\gamma'})$ and $D\ge .9R$ fit inside the allowance eventually. Extraordinary dispersion is a live possibility. Theorem 1 applies even then.

### 12. Audit notes and the proposed signed estimate

**XXIII.** I used the [fixed version](https://github.com/RexHannes/Erdos-461-Proof-/blob/a27eac283e555f53fc4a9fc31b2cbdcf3eae67bf/docs/LINKED_GAPS_AND_EXPANSION_RS_XXIII.md). The points of greatest relevance for this note are as follows.

* For the reciprocal certificate in Part II §2, testing a unique pole after clearing the denominators gives divisibility by a product of differences. To pass to the product of the other polynomial values, each other value is congruent modulo the tested value to a multiple of its corresponding difference. Multiplication works even for prime powers. The random ordering counts uncovered valuation units in the last fixed fraction of slots. Recording their permutation costs a constant only because the relation order is fixed before the interval grows.
* For the projection step one may remove the single index mapping to a proposed extra common root. All remaining balanced relations still occur in the original family. The bounded-degree gcd thus recovers the desired slope. Three-edge walks in the dense subgraph cost a factor $\rho^{-7}$, and the Ruzsa covering argument uses the difference set of the same right-side set. In applying this to Part II (1), first fix $\theta$, then the size of the certificate and its saving. Only then choose $\kappa$, then the smaller final exponent. The sparse grids pay $O(N e^{-(1-\theta)u})$ by partial summation. The tiny exponent obtained need not be uniform in $\gamma$ in Theorem 5.
* The ordered-quarter test requires a *common* set of eligible primes throughout the fibre. The pruning in §10 meets this condition. For the real-frequency estimate, the independent-prime absolute sum in XXII §9 is essential. The difficult blocks have length of order $P>\sqrt N$. Dirichlet approximation with denominator $q\le\sqrt P$ and splitting according as the distance tolerance $v$ has $vq\ge1/4$ give the local mass $O(Pv\log(2/v))$ for $v\ge P^{-1/10}$ by Brun–Titchmarsh. The short pieces have length divided by $q$ at least a constant times $P^{2/5}$. In the small-$vq$ case the perturbation size $s$ on the block must be at least $1/(4q)$ for a nontrivial hit, and the count of possible residues is $O(q\min(s,1))$. This cancels the apparent $1/s$ loss in the narrow pieces. Taking absolute values subgroup by subgroup is thus licensed. The orders of magnitude in (22)–(23) use the unnormalized Fourier bound multiplied by the integral on the circle.
* For Part III, the unknown query need only share the high part of a name with the pair. Repeated powers alone can account for at most $\sum_{p>e^d,\ p<T}(T/p^2+1)=o(T)$ offending slots, since in this case the squarefree key is determined. The two signs of translation cost a factor of two. Prime-power logarithms at unbounded height must be treated by truncation in **probability**. No uniform bound for the untruncated mean of a single valuation is valid. The independent appendix on anchors gives the exact histogram proof for the Fibre companion, including the prime endpoint exception.

**Handoff, joint concentration and allocation.** Its exponent $\sigma$ follows from §8. For the weighted version, $r_k(N)$ denotes the largest size avoiding $k$ consecutive terms of an arithmetic progression. One needs $\sum_{t\ge0}r_k(2^t)/2^t<\infty$. This uses the reciprocal-sum theorem, see the [scope of the formalization](https://github.com/openai/math/blob/main/lean/docs/159.md). Indeed divergence on one parity lets one translate the extremizers into $(10\cdot 2^t,11\cdot 2^t]$ there. A crossing triple would have either one large term bounded by $11\cdot2^t/2$, or two large terms forcing the third to exceed the preceding blocks. The resulting forbidden set has divergent reciprocal sum. For the $6/11$ fallback one needs only the three-term case, obtainable from the [Kelley–Meka bound as presented by Bloom and Sisask](https://arxiv.org/abs/2302.07211) and [Katz–Tao's three-index estimate](https://arxiv.org/abs/math/9906097).

On a family of squarefree grid keys above one cutoff, each larger in its least prime than its grid scale, a physical step identifies the unique high key. A step in a prime subgrid then has at most logarithmically many candidate local primes. For length in $[2^t,2^{t+1})$ subdivide the index progression with strides up to $N r_k(m)/m^2$, $m=2^{\lfloor\zeta t\rfloor}$. At density at least $4r_k(m)/m$, a full block along each stride supplies a progression, hence $\gg N/m^3$ distinct steps. The powers $m^3$ and two logarithms fit inside the fixed exponent slack. Light subgrids in each length class cost $O(\sum_a N_a)$ times the density threshold, by summing $\log p$ for $p\asymp N_a/2^t$. This checks the weighted bound, including the summability requirement absent from the unweighted result in §8. In a maximal assignment the saturated sets must be formed **once at termination**, with the exceptional queries allowed to depend on these final sets. For a fixed number of levels the constants can be absorbed in the exponent slack. Taking a diagonal limit afterwards gives the claimed separation. The packing companion gives the argument for a different, deliberately sparse supply. Its source weights are not the ordinary repeat law.

**Handoff (12)–(13).** On a grid of length $N$ with squarefree high key $a$ put $B'=\log(T/a)$ and $Z'_j=\sum_{p<N,\ ap\mid n+j}\log p$. We have $Z'_j+\log a\le X_j$ and $\sum(Z'_j-B')=O(N)$. For $m=N^{-1}\sum(L-X_j)_+$ and $F$ the excess rows left after deleting $o(mN)$ in $Z'$ mass, $w=|F|/N$, the full centered prime sum is at least $mN-o(mN)-O(N)$. Indeed the deficit off $E$ is at least $mN$ and removing a row loses at most $Z'_j$. The centering costs $O(N)$, even when $m$ is much smaller than $B'$. The low contribution through $y\le N^{1/r}$ for fixed integer $r\ge2$ is bounded above by $O_r(Nw^{1-1/r}\log y)$ by Hölder, expanding the moment with all products at most $N$. The range above $Ne^{-m/8}$ costs at most $(m/8+O(1))N$ without centering. This proves the proposed $mN/2$ estimate for $m\to\infty$ and a sufficiently small coefficient in the low cutoff.

Globally (1) gives $m\ge(1-o(1))R/2$. In fact $m\ge R-O(1)$ by integrating $\Pr(\log(T/s_x)\le R-v)\le 1/Y+e^{-v}$ for $0\le v\le R$. Taking the low logarithmic cutoff $\min(L/r,c_r RY^{1-1/r})$ with $c_r$ small and the upper cutoff $Te^{-R/16}$ leaves at least $RT/3$. This verifies the direction of the proposed inequality. Small position deletions are justified by the weighted bound just checked. The opposite-direction companion shows why reversing this argument through a total excess estimate alone is problematic. A thin prime band can dominate a mean. Theorems 1–3 instead remain applicable after the simultaneous removal of any such band satisfying (4).

### 13. Normalization and what a contradiction would require

Here is an independent check of the reduction for the companions using normalized collapse. Compare [McKenna, Logarithmic gaps for distinct smooth components in short intervals](https://aixiv.online/abs/2612.11489). Starting from any collapse fix a small $\epsilon>0$. Choose a large fixed $h$ and $0<u<v$ with
$$
       1/2-2\epsilon<hu<hv<1/2-\epsilon,\qquad (2h+1)v<1 .
$$
Take all products $d$ of $h$ distinct primes in $(T^u,T^v]$. The slot mass $\sum_d N_d$ is asymptotic to $T(\log(v/u))^h/h!$. On a uniform original row let $C$ be its number of these grids, and put $Z=L^{-1}\sum_{p\le\sqrt T,\ p\mid n+x}\log p$. Then $\mathbb E C^{2+1/h}=O_{\epsilon,h}(1)$ by expanding the $(2h+1)$st moment of the band count, and $\mathbb E Z^2=O(1)$ by the same two-factor calculation. Hence any $o(T)$ rows contribute $o(T)$ to both $\sum C$ over these rows and $\sum CZ$ there by Hölder. Keeping the extra moment beyond two is essential.

Use the child interval with start $\lfloor n/d\rfloor$ and length $N_d$. The child full name divides $s_x/d$ at every slot. For any fixed $\tau>0$ a child name $\ge\tau N_d$ forces $s_x\ge \tau T/2$, on $o(T)$ rows by spacing. Counting the smaller child names by size, then sending $\tau$ to zero, proves $\sum_d f_d=o(T)$ for fixed $\epsilon,h$. For the logarithmic estimate use
$$
 Z^{(d)}=L^{-1}\sum_{p\le\sqrt T,\ p\nmid d,\ p\mid n+x}\log p.
$$
Its mean is at least $1/2-o(1)$ on each grid by counting multiples of the primes coprime to $d$ in the quotient. We have $N_d\gg T^{1/2+\epsilon}$, and omitting the $h$ prime factors of $d$ from the expected harmonic sum costs $o(1)$. The normalized child log is at least $Z^{(d)}$ in units of $L$. Off $s_x>T/2$ it is at most $\log N_d/L$, since $s_x/d\le H_d/2$. The excluded rows have total slot weight and total $Z$ weight $o(T)$. Thus the slot mean of
$$
             \min(1,|\log s' /\log N_d-1|)
$$
with $s'$ the child name is $O(\epsilon)+o(1)$, as $\log N_d/L\le1/2+2\epsilon+o(1)$. Choose a grid minimizing the sum of its mean error and its label density, and diagonalize as $\epsilon\downarrow0$. This gives a normalized collapse if there is any collapse. It does not preserve the original value of $Y$.

**The obstruction left by this work.** Even at arbitrarily slow speed the same true table must arrange almost the entire prescribed boundary family on a sparse set of positions. This persists after any admissible removal of prime coordinates. Each position in the surviving union has high degree and many different large-prime products. The linked result recovers the exact repeated name and true distances on the selected deficit layers. The missing reverse estimate is a positive lower bound for the union using the actual repeat supply, or a contradiction with the capacities of the positions receiving many distinct large products. The last section shows why common starts alone are insufficient. Neither a positive unlocated redraw probability nor the original uniform linear lower bound has been proved.

### 14. A control that rules out the pure progression-union route

There is a genuine common-start construction showing why the last question must keep the **repeated** sources or an equivalent arithmetic restriction. Even the new large-product conditions can be reproduced with an external parameter. This develops the multiplication-table obstruction discussed in the earlier research. Here the proof uses just second moments.

Put $A=\lfloor\exp(\sqrt L)\rfloor$, $t=\log\log A$, $Y_0=t^{1/2}$, $R_0=\log Y_0$, $W=\exp(\sqrt{R_0})$, $B=\exp(R_0^{1/4})$. There exist starts $n\in[TA,2TA)$ for which
$$
   f/T\longrightarrow1,\qquad \log s_x/L\longrightarrow1
   \text{ in probability},\qquad
   \left|\bigcup_{T/W\le d\le T/B} I_d\right|\le T/Y_0.             \tag{24}
$$
The union here includes **all integer** steps in the interval. Its small size is compatible with the almost full slot count of the boundary family.

To see this, draw $n$ uniformly there and fix any $x$. For $m=n+x$ the chance of any prime factor at least $T$ is bounded by
$$
       \sum_{T\le p\le 3TA}(1/p+1/(TA))=o(1)
$$
by Mertens and Chebyshev. Otherwise $s_x=m$. On the other hand membership in the displayed union implies $m=kd$ with $AB\le k\le3AW$. Put $z_0=A^{1/5}$, and write $\omega_0$ for the number of distinct primes through $z_0$. On any interval of length at least $A/2$ the mean and variance are $t+O(1)$ by CRT, since the pair rounding cost is $O(z_0^2/A)$ and the mean rounding is $O(z_0/A)$. Thus $\omega_0(m)>1.4t$ has probability $O(1/t)$.

Cover the $k$ range by $O(1+\log W)$ dyadic intervals $K\le k<2K$, with $K\ge A/2$. Count all pairs in the larger box with $TA/(2K)\le d\le3TA/K$ independently of $k$. Its size is $O(TA)$ and both sides have length at least $A/2$ eventually. For uniform independent coordinates the expected number of shared small primes is bounded by $\sum_{p\le z_0}(1/p+O(1/A))^2=O(1)$. Except for $O(1/t)$ of these pairs, each coordinate has at least $.8t$ small primes and they share fewer than $.19t$, by Chebyshev and Markov. Then $\omega_0(kd)>1.4t$. Counting all exceptional pairs in these boxes bounds the remaining probability by $O((1+\log W)/t)=o(1/Y_0)$. Average over $x$ and use Markov for both assertions to select one common start. This proves (24).

The previous proofs now give a stronger warning. In §4 the directions containing a point outside $E$ can be paid for by the size of the union in (24), since every such point belongs to at most one boundary grid. The same union pays for peeling and bounds the number of points in the analogue of (15). Thus with $Y_0,R_0$ in place of $Y,R$ the complete progression, large-product, deep-excess and ordinary-distance conclusions of §§1–7 all hold, with the same robustness to (4). The finite matching in §3 still runs. It cannot provide a linear population of genuinely repeated sources, since those have size $o(T)$ here. In particular $Y$ itself tends to one. A universal lower bound on the union of the prescribed directions alone is false, even for normalized tables.

The conclusion for further work is specific. It is essential to couple reuse to the actual fibre weights $m_s$ or another input which (24) violates. A promising test is to ask how many different originating full names can share the same heavily used directions near a single output in Theorem 5, and how that number changes when the layer selection is varied. Counting the directions without their sources loses this distinction.

