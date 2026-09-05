# Erdős #461 proof-route graveyard

**Status:** research-history / obstruction atlas.  
**Purpose:** prevent future proof-search runs from rediscovering already-refuted, circular, over-strong, or nonclosing architectures.

This file is **not a proof of Erdős #461**. It records architecture-level failures and surviving open routes recovered from the historical proof-search archive. The list is intended to be conservative: a route is marked **DEAD** only when there is a concrete counterexample/no-go; **RETIRED** means too strong, circular, wrong-population, or structurally nonclosing; **SUPERSEDED** means a better formulation replaced it; **OPEN** means genuine surviving mathematics and must not be blacklisted merely because a previous model failed to prove it.

The official target remains

\[
f(n,t)=\#\{s_t(n+1),\ldots,s_t(n+t)\}\gg t,
\]

i.e. prove \(f(n,t)\ge c t\) for some absolute constant \(c>0\). Any stronger target must be justified separately.

---

## Non-negotiable starting ontology

Future research runs should begin from the following firewall.

- **Official target:** \(f(n,t)\ge c t\) for some fixed \(c>0\).
- **The global \(t/2\) target is dead** as a universal theorem.
- **Woett-style Hall matching is dead** as a sufficient global mechanism.
- **Parity / spacing / 2-adic-only abstractions are dead** as complete models.
- **Global weighted `splitLedger ≥ 0` is false.**
- **A fixed finite p-adic wall set is insufficient.**
- **Dilated-span / collapse-top-band routes are retired.**
- **Exact rough cofactors, exact smooth fibres, CRT/p-adic ruler consistency, and source-faithful label-count identities remain valid structural assets.**
- **Graded prime-wall cascades, true Hall/capacity theorems, aggregate rough-number bounds, and the reciprocal-sieve remainder remain OPEN, not refuted.**
- A model saying “failed to prove” is **not** a mathematical refutation.

---

# Graveyard and obstruction atlas

## 1. Universal half-bound \(f(n,t)\ge \lceil t/2\rceil\)

**Status: DEAD as a global target.**

A large portion of the early programme targeted the stronger statement \(f(n,t)\ge t/2\), equivalently variants of \(S-\sigma\ge0\). Later averaging constructions give an asymptotic upper calibration below \(1/2\) (approximately \(1-e^{-\gamma}\)). Therefore #461 may still satisfy \(f\ge c t\), but any architecture whose final obligation is exactly the half-bound is globally over-strong.

**Future rule:** do not silently revert from the official \(ct\) target to \(t/2\).

---

## 2. Woett-style Hall matching

**Status: DEAD as a sufficient global mechanism.**

For \((n,t)=(1407302,38)\), the Hall set

\[
D=\{13,15,16,17,18,19\}
\]

has only five neighbours, so the proposed Hall matching fails. Yet the actual smooth-component count is

\[
f(1407302,38)=27>19.
\]

Thus Hall failure is not extremality of #461; the graph was too local/strong.

---

## 3. Naive collision abstraction

**Status: DEAD.**

The abstract condition

\[
g(i)=g(j)\Rightarrow g(i)\mid(j-i)
\]

does not force the desired lower bound. Adding the condition \(g(i)\mid n+i\) is still insufficient.

**Lesson:** exact rough-cofactor / p-adic realizability data cannot be discarded.

---

## 4. Parity-collision abstraction alone

**Status: DEAD.**

Even the stronger abstract rule

\[
g(i)=g(j)\Rightarrow 2g(i)\mid(j-i)
\]

is insufficient. The pattern

\[
[1,2,1,4,1,2,1]
\]

at \(t=7\) has only three distinct values. Hence the full rough-quotient condition is essential.

---

## 5. Simple sub-window induction

**Status: DEAD.**

The proposed induction step

\[
f(n,2r+1)\ge f(n+1,2r)+1
\]

already fails at \(n=0,r=2\). Even-only induction is therefore not self-contained.

---

## 6. Independent half-bound on every 2-adic level

**Status: DEAD.**

The decomposition by \(v_2\) is exact and useful, but individual levels can collapse. At \(n=10,t=9\), the odd stratum has only two distinct values where a local half-bound would require three, while higher 2-adic strata compensate globally.

**Keep:** the identity \(f=\sum_k D_k\).  
**Discard:** any theorem requiring \(D_k\ge\lceil |L_k|/2\rceil\) for each \(k\).

---

## 7. Old cross-level compensation targeting exact half-density

**Status: RETIRED / OVER-STRONG.**

Cross-level compensation may still be useful, but formulations whose purpose is exactly \(S\ge\sigma\) inherit the dead \(t/2\) target. Any replacement must be calibrated to an arbitrary fixed positive \(c\).

---

## 8. Pure multiplicity / spacing counting

**Status: RETIRED / NONCLOSING.**

Multiplicity and fibre-spacing constraints alone were too weak to produce a uniform linear bound. Crude rough-number counting similarly gave only sublinear-type information in the attempted form.

---

## 9. Rich-residue / \(B_{t/2}\) union-coverage route

**Status: DEAD.**

A CRT absorber can force the auxiliary union \(R(n,t)\) down to one point while the actual \(f(n,t)\) remains roughly half the interval. Hence proving \(R(n,t)\gg t\) is false and cannot be a route to #461.

---

## 10. Strict small-absorber design below the square-root scale

**Status: DEAD in its broad form.**

Trying to concentrate all medium-prime hits into a garbage set \(G=o(t)\) breaks down below the \(\sqrt t\) scale: the absorber becomes linear-sized. The residual design problem for primes above \(\sqrt t\) was not fully killed, but the philosophy “keep lowering the cutoff while \(G\) remains tiny” is nonclosing.

---

## 11. Brute CRT-phase enumeration as a proof strategy

**Status: RETIRED.**

For fixed \(t\), CRT phase data are a complete parametrization, so there is no hidden information “outside CRT”. The obstruction is the size/complexity of the phase optimizer. Uniform proof must compress the objective or prove structural restrictions; raw enumeration is not a global theorem.

---

## 12. Localized dilated-span theorem

**Status: RETIRED / TOO STRONG / CIRCULAR.**

The theorem `relevantSingletons_in_dilatedSpan_lower_bound` was found to be stronger than the central open relevant-charging input; on the full relevant set it essentially reproduces the conjectural inequality in disguise.

Keep these names out of future proof consumers:

- `relevantSingletons_in_dilatedSpan_lower_bound`
- `relevantSmoothExcess_le_two_mul_relevantSmoothSingleton_from_dilatedSpan`
- `LabelHallCondition_maximal_from_dilatedSpan`
- `HallCondition_maximal_from_dilatedSpan`

---

## 13. `globalSmoothDeficit` and collapse/top-band bridge

**Status: RETIRED.**

Later audits explicitly blacklisted these routes. The collapse/top-band bridge controlled the wrong population; global deficit formulations risked importing the desired inequality through an equivalent reserve.

---

## 14. “Each singleton has at most two immediate side incidences”

**Status: DEAD.**

Immediate singleton congestion can exceed two (explicit diagnostics were found around \(n=1431,t=17\)). Any valid capacity proof must use global free-slot / closed-set accounting, not a pointwise degree-two assertion.

---

## 15. Delete only the maximal gap layer

**Status: SUPERSEDED.**

Removing only `MaxGapLabelLayer` can break `GapSideClosed`, because lower tokens may depend on the removed layer. The repaired architecture removes the whole maximal-layer dependency shadow and asks for a robust delta-charge theorem.

---

## 16. Gap/free-slot Hall capacity

**Status: OPEN — DO NOT BLACKLIST.**

Strict growth gives an acyclic dependency graph, hence termination, but termination does not imply capacity: many lower gaps can still funnel into one singleton boundary. The honest surviving theorem is of the form

- `strictGrowthGapClosure_freeSlot_boundary_capacity`, or
- `relevantGapToken_payment_hall`.

A previous model failing to prove this is not evidence that it is false.

---

## 17. False CRT Core-A endpoint bridge

**Status: DEAD.**

`FullFibreContributes_endpointValue_eq_label` was abandoned. A direct bridge from CRT residue-consistency counts to exact smooth-fibre counts is false because CRT-compatible pair counts are not the same as exact fibre counts.

---

## 18. Extract exact rank-2 fibres directly from `labelledShortDiffs`

**Status: DEAD.**

Counterexample: at \(t=12,P=12\), a labelled short difference \(6\) exists while the corresponding exact smooth fibre has cardinality one rather than two. This refutes `labelledShortDiffs_extract_exactRank2Edges` and direct graph refinements built on it.

---

## 19. One-pair / raw rank-2 charging without full-fibre control

**Status: RETIRED.**

Several rank-2 attempts detected CRT-compatible pairs or differences but did not ensure that they represented the entire exact smooth fibre. This motivated the later exact-fibre/Core-A layer.

---

## 20. Raw unweighted long-fibre multiplicity / Carleson bound

**Status: DEAD / NONCLOSING in the attempted form.**

Unweighted long-fibre accumulation can grow at roughly \(t\log\log t\)-scale in maximal blocks. A raw multiplicity/Carleson statement cannot provide the needed uniform linear budget.

---

## 21. Naive Carleson/tree packing

**Status: OPEN ONLY AFTER REPAIR.**

A Carleson condition is not automatic because child nodes created by distinct primes overlap. Any future tree argument needs genuine CRT-Carleson / canonical-core packing; summing branch estimates as if descendants were disjoint is invalid.

---

## 22. Early sliding-window interior determinant argument

**Status: SUPERSEDED / BOUNDARY-REPAIRED.**

The first interior formulation mishandled boundary windows and had to be replaced by correctly anchored windows. The boundary repair did not by itself prove the dyadic long-mass / bin-glue theorem.

---

## 23. Global weighted `splitLedger ≥ 0`

**Status: DEAD — FORMAL COUNTEREXAMPLES.**

For \(S=[3,5]\), \(t=50\), `win 199 50`:

\[
fLedger=-7,\qquad fLedger(\text{strippedCore})=-5,
\]

so

\[
splitLedger=-2<0.
\]

Additional windows give \(-12\) and \(-6\).

The correct unconditional invariant is the **unweighted label-count split** `fCnt_split_identity`; on the smallest counterexample it equals \(+14\).

**Future rule:** never resurrect weighted split-ledger monotonicity under another name.

---

## 24. Incorrect q=7 bookkeeping target

**Status: CORRECTED.**

The stripped label count in the certified representative was \(36\), not \(71\). The honest target was \(37\), not \(72\). The local q=7 split itself was strong: minimum raw gain \(8\), cut-restricted gain \(3\), against deficit \(1\).

---

## 25. “q=7 local certificate ⇒ global Route-D”

**Status: RETIRED / CONSUMER MISMATCH.**

The q=7 certificate lived in a synthetic/exact-representative/single-cut setting. The final theorem needs real windows, all \(n,t\), all cuts, and the real relevance predicate. The local certificate is bankable, but it does not globalize automatically.

---

## 26. Divisibility reach in place of actual reach; related blacklisted Route-D helpers

**Status: RETIRED / FORBIDDEN WITHOUT REBUILD.**

Do not silently use divisibility reach as the actual reach relation. Historical prompts also blacklisted the following as inherited proof owners unless independently rebuilt:

- `dyadicCharge_expansion`
- `no_minimalDeficient_routeD_cut`
- first-layer private bounds
- same-pval divisor arguments
- `oddCluster_stackSupply`
- divisibility reach in place of actual reach
- weighted `splitLedger`
- Mertens/global prime-sum chaining
- collision-energy closures

---

## 27. Global `liftChain_ledger`

**Status: OPEN / FATAL IF IT REQUIRES DEAD MACHINERY.**

The local Route-D repairs never established the exact global chaining theorem. If a proposed chain needs fibre-dependent weights, it resurrects the false weighted split ledger. If it needs an ever-growing family of wall primes only through uncontrolled global prime sums, it degenerates into another nonclosing architecture.

---

## 28. Fixed finite p-adic wall certificate \(\{3,5,7\}\)

**Status: DEAD.**

Countermodel:

\[
L(i)=\prod_{p\le 7}p^{v_p(i)},
\]

the 7-smooth part of \(i\). It satisfies the shifted ruler constraints for \(2,3,5,7\), satisfies the required fibre spacing, and has only \(O((\log t)^4)=o(t)\) distinct labels. It is killed only when a new prime (e.g. \(11\)) enters.

**Consequence:** any p-adic wall uniformization needs a growing prime cascade, not a fixed certificate list.

---

## 29. 2-adic ruler alone

**Status: DEAD.**

The model

\[
L(i)=2^{v_2(i)}
\]

is perfectly 2-ruler-consistent but has only \(\lfloor\log_2 t\rfloor+1=o(t)\) fibres. Odd-prime walls carry the real content.

---

## 30. `realizable_iff_ruler_consistent`

**Status: CORRECTED STRUCTURAL ROUTE, NOT A CLOSURE.**

The early statement omitted the requirement that labels themselves are \(t\)-smooth and incorrectly treated cross-prime CRT compatibility as an extra hypothesis. The corrected formulation uses:

1. every label is \(t\)-smooth; and
2. for every prime \(p<t\), the valuation profile is a shifted p-adic ruler.

CRT compatibility across different primes is then automatic after truncating to finite prime-power moduli.

---

## 31. Graded p-adic prime cascade

**Status: OPEN — DO NOT BLACKLIST.**

After the fixed \(\{3,5,7\}\) wall failed, the honest p-adic survivor became a growing-prime cascade. This is hard mathematics, not a refuted branch.

---

## 32. Local spacing/parity proof of 461B fourth-excess

**Status: RETIRED / ELEMENTARY SIDE EXHAUSTED.**

The non-relevant side was reduced to an aggregate rough-number problem. Elementary fibre algebra and support pruning are already proved and do not by themselves prove the required fourth-excess bound.

---

## 33. Aggregate rough-count / prime fourth-excess theorem

**Status: OPEN — DO NOT BLACKLIST.**

Honest surviving analytic inputs include formulations such as

- `aggregatePrimeRoughFourthExcess_bound`,
- `aggregate_roughCount_sub_three_bound`, or
- a weaker fixed-constant theorem sufficient for the final \(ct\) conclusion.

The current rough majorant may be lossy; that is an analytic question, not a formal failure.

---

## 34. Direct landing of modular-inverse Kloosterman theorems on the reciprocal-sieve remainder

**Status: RETIRED / DICTIONARY MISMATCH.**

The reciprocal-sieve formulation produces real reciprocal sawtooth phases such as

\[
e(hn/(du)),
\]

not the same modular-inverse coefficient/modulus class as the modern Kloosterman estimates previously considered. Direct citation/landing is therefore invalid without a new source-specific transform.

---

## 35. Short-interval smooth-number branch

**Status: SCOPE-LIMITED, NOT DEAD.**

A restricted branch using modern short-interval smooth-number input handles a range comparable to \(n\le t^{30/17-\delta}\), but not arbitrary \(n\). It remains bankable as a local theorem, not a global solution.

---

## 36. Weighted reciprocal remainder / `RLD(s)`, \(s>2\)

**Status: OPEN — DO NOT BLACKLIST.**

This later architecture bypasses Hall/Route-D and reduces the problem to a weighted reciprocal sawtooth remainder. It was not refuted; the remaining theorem is genuinely analytic. A future model may legitimately revisit it, but must respect the exact coefficient/kernel dictionary.

---

## 37. “Prover failed” ≠ “theorem false”

**Status: PERMANENT META-FIREWALL.**

Historical logs contain many lines of the form `Proving ... failed`. Such events enter the graveyard **only** when accompanied by one of:

- a concrete counterexample;
- circular dependency / equivalent conjecture in disguise;
- wrong source population;
- theorem-dictionary mismatch;
- explicit quantitative capacity no-go.

Otherwise the theorem remains OPEN.

---

# Surviving structural assets

The following should be treated as useful bank, not graveyard material:

- exact smooth-fibre formulation;
- exact fibre-spacing and rough-cofactor restrictions;
- fixed-\(t\) CRT/p-adic phase parametrization;
- corrected p-adic ruler realizability framework;
- exact label-count split `fCnt_split_identity`;
- exact local q=7 repaired certificate (scope-limited);
- gap accounting / strict-growth / acyclicity infrastructure;
- source-faithful exact rank-2 / Core-A work;
- short-interval smooth-number restricted branch;
- aggregate rough-number / fourth-excess analytic frontier;
- graded prime-wall cascade;
- weighted reciprocal-sieve remainder `RLD(s)`.

---

# Mandatory parent-node necessity check for future GPT-6 / GOLD GREEDY runs

Before spending substantial effort on any inherited survivor \(Y\):

1. Inspect its immediate physical parent \(X\).
2. Ask whether \(Y\) genuinely must close independently or is an artefact of a decomposition.
3. Test whether sibling sectors cancel jointly, whether an earlier exact chart exposes a simpler invariant, or whether an irreversible Cauchy/triangle/Hall split created the frontier.
4. Reopen only the immediate parent boundary needed for this test; do not restart the entire historical programme.
5. If a better compiler \(X\to Z\) is found, retire \(Y\) as controlling frontier, prove exact source equivalence, and continue on \(Z\).

The physical parent node, not the inherited child theorem, is authoritative.

---

# Recommended machine-readable status vocabulary

Future reports should tag every route with exactly one of:

- `CLOSED`
- `OPEN`
- `CONDITIONAL`
- `SUPERSEDED`
- `RETIRED`
- `DEAD_COUNTEREXAMPLE`
- `DEAD_CAPACITY`
- `DEAD_DICTIONARY`
- `DEAD_CIRCULAR`

A dead node invalidates only its descendants, not independent banked results.

---

# Current research posture

The repository should not present any of the above as a solution of #461. The purpose of this atlas is operational: **reduce mathematical debt and prevent repeated rediscovery of known failures**. A fresh full-picture run should be allowed to invent a new parent-level architecture, but it must explicitly demonstrate why it is not equivalent to one of the dead routes above.