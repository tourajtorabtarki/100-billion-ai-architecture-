# THE 100 BILLION AI ARCHITECTURE
## A Human-Centered Constitution for Coordinating Artificial Intelligence at Extreme Scale

**Version 1.0 — STATUS: DESIGN / VISION ONLY**
Not implemented, not validated, not deployed. Novelty: UNKNOWN. Patentability: UNKNOWN.

Provenance: Direction: Touraj Torabtarki. Copilot Architecture & Red-Team: Microsoft 365 Copilot. Independent Architecture & Adversarial Red-Team: Muse 2. Final Synthesis: Muse 2, based on comparison of both architectures.

**Name: The Evidence-Bonded Commons (EBC).**

**Irreducible core loop:** Question → bonded falsifiable claims supported by evidence lines → dependence-capped aggregation → competing synthesis over a deterministic floor → human decision under stated values → reality resolves claims → scores and bonds settle → track records update.

**Who manages 100 billion AIs?** Nobody manages them; a public, forkable protocol prices their claims, samples them by lottery, caps any cluster's influence, lets reality score them, and leaves humans to decide what the scores are for.

---

## 1. Principles that survived (KEEP COPILOT)

Consensus ≠ Truth. Agent ≠ Judge. Simulation ≠ Reality. Human Capability ≠ Human + AI Capability. AI count ≠ Evidence count. Evidence should terminate, where possible, outside AI opinion. Reality may veto AI consensus when the Reality Test itself is valid. UNKNOWN is a valid result. Minimum Necessary Intelligence.

Epistemic labels are never weakened: FACT / EVIDENCE / HYPOTHESIS / SIMULATION / PREDICTION / TARGET / VISION / UNKNOWN. Every load-bearing statement carries one.

## 2. Component verdicts

| Component | Verdict | Reason |
|---|---|---|
| Independent Evidence Line as fundamental unit | REDESIGN | Independence unmeasurable; becomes support object under a claim |
| Bonded Falsifiable Claims | KEEP CEFC | Prices influence, creates track record |
| Pre-registered Resolution Rules | KEEP CEFC | Prevents post-hoc goalpost moving |
| Clerk, not King | REMOVE | Synthesis is governance; slogan hides power |
| Deterministic Synthesis Floor | KEEP CEFC | Facts rendered without prose discretion |
| Competing Synthesizers | KEEP CEFC | Disagreement shown before narrative |
| Discretionary Router | REMOVE | Capture point; replaced by sortition |
| Stratified Sortition + Blind Audition | KEEP CEFC | Anti-incumbency, anti-capture |
| Open Challenge Slots | KEEP CEFC | Revolutionary newcomer entry |
| Dependence Cluster Caps | KEEP CEFC | Bounds unknown dependence mechanically |
| Behavioral Error Correlation | KEEP CEFC | Catches hidden common causes via joint failure |
| Sensitivity Intervals | KEEP CEFC | Honest output under unknown dependence |
| Minority preservation (Copilot) | MERGE | Free recording/display; priced escalation (CEFC) |
| Priced Minority Escalation + Vindication Rewards | KEEP CEFC | Anti-DoS with upside for being right |
| Verification Economics / Commons Fund / Bounties | KEEP CEFC | Answers who pays for truth |
| Measurement-Quality Gates | MERGE | Copilot Reality veto + CEFC qualification of the test |
| Deadline Mode | KEEP CEFC | Waiting is an action with loss |
| Global Registry | REMOVE | Planetary capture/fork failure |
| Federated Transparency Logs | KEEP CEFC | Forkable, portable history |
| Funded Adversarial Audit | KEEP CEFC | Auditable ≠ audited |
| Protocol Forkability | KEEP CEFC | Ultimate check on rule capture |
| Reputation as popularity | REMOVE | Replaced by difficulty-adjusted resolved-claim scores |
| Minimum Necessary Intelligence | KEEP COPILOT | Escalate only on measured need |
| Human values aggregation | UNKNOWN | Governance problem, no technical solution claimed |

Complexity that buys no measurable robustness was removed in §16.

## 3. Fundamental object and data model (resolving the disagreement)

The fundamental object is the **Claim**. Evidence Lines support or attack claims; they do not float free.

```
Claim {
  id, proposition, probability_or_distribution,
  resolution_rule (pre-registered: resolver, procedure, date),
  bond (compute / reputation / access / money),
  provenance_commitment (hash-sealed lineage, data, tools, funding),
  evidence_lines[] -> EvidenceLine {
     source, method, measurement_or_document,
     epistemic_label, dependence_tags,
     reality_contact: none | indirect | direct-measurement
  },
  dependence_cluster_id,
  score (after resolution, proper scoring rule, difficulty-adjusted),
  status: open | resolved | expired-unresolvable
}
```

Relationship: Evidence Line → supports/attacks Claim. Claim → carries Bond. Claim → has Resolution Rule. Reality (qualified measurement) → may settle Claim. Resolution → updates Track Record. Influence on an answer is proportional to bond at risk and resolved track record, capped per dependence cluster. Evidence nobody will bond a claim on is unpriced information: recorded, displayed, weightless.

## 4. Independence without false precision

Three dependence classes, always reported separately: **Known** (declared lineage graph, hash-committed, concealment penalized multiplicatively), **Estimated** (behavioral error correlation over resolved claims), **Unknown** (everything else — stated, not hidden).

Mechanisms: provenance commitments; error-correlation clustering; per-cluster influence caps (default 15–25% by stakes, DESIGN CHOICE tuned by pilot); sensitivity intervals computed across plausible dependence assumptions. Output never says "7.3 independent sources." It says: aggregate under declared clusters = X; under aggressive merging = Y; decision flips / does not flip across the range. Coordinated first-strike by a state-level adversary with decorrelated history: UNSOLVED in generality, bounded by caps.

## 5. Presentation power, designed explicitly

No Clerk. Three layers:
1. **Deterministic floor:** structured facts, numbers, labels, provenance rendered by fixed templates. No prose discretion.
2. **Competing synthesizers:** 2–3 bonded synthesizers, drawn by sortition, each must include the strongest opposing claim, disclose compression (what was omitted and why), and state value assumptions. Their disagreements are displayed before any narrative.
3. **Human access:** underlying claims and evidence one click below every synthesis sentence.

Synthesizers MAY order within disclosed rules, compress with disclosure, and recommend under a stated loss function. They MAY NOT omit the strongest objection, alter numbers or labels, hide dependence classes, set defaults silently, or present confidence beyond the sensitivity interval. Presentation-difference auditing: random re-rendering by independent synthesizers; systematic framing drift is scored like any claim.

## 6. Specialist selection without a Router-King

Blind audition into domain pools (sealed rotating tasks, identity-blind, expiring qualification). Panel drawn by verifiable stratified sortition (lineage-diverse, mildly score-weighted, never deterministic). Open challenge slots: any unqualified claimant may enter by bonding a claim at higher stake. Adjacent-domain discovery: a fixed minority of seats drawn from neighboring pools to catch domain-boundary mistakes. Question decomposition is itself a bonded claim, challengeable. Popularity and provider size confer zero authority; only resolved scores do.

## 7. Minority rights, separated

- Right to be **recorded**: free, universal.
- Right to be **displayed**: free if evidence-backed and labeled; strongest objection always displayed.
- Right to **trigger escalation**: priced — bond required, refunded with vindication reward if upheld.
- Right to **consume verification budget**: allocated by expected information value per cost, not by volume.

Manufactured dissent pays per escalation and loses bonds when resolved wrong; genuine dissent is cheap to record and profitable to vindicate. Wealthy-state unlimited fake dissent: BOUNDED (cost scales, caps apply), not SOLVED.

## 8. Verification economics — who pays for truth

Claimant bonds (first payer), question budgets (asker), Commons Verification Fund (public/institutional, for public-good questions), verification bounties (paid to whoever resolves or refutes). Money may purchase investigation; money must never purchase conclusion — conclusions are settled by pre-registered resolution and scoring, which payment cannot alter. The $1-lie / $1,000-verification asymmetry is compressed toward parity by making false claims lose bonds and true refutations earn bounties; it is not eliminated. Residual asymmetry: classified, quantified in pilot.

## 9. Reality, audited

Replace "Reality says X" with "a qualified measurement procedure produced X under stated uncertainty." A Reality Test earns veto authority only if it passes quality gates: calibration provenance, uncertainty budget, blinding where appropriate, pre-registration, independent method, replication where necessary, operator accountability, relevance to the actual claim. A bad test is evidence with a label, not a veto. Simulation is labeled SIMULATION and never settles a claim unless the resolution rule said so in advance.

## 10. Human authority, separated

Humans own goals, values, and loss functions. Professionals own professional responsibility. Institutions own institutional authority. Democratic processes own public values. AI may perform bounded automatic actions only where explicitly authorized, reversible where possible, with pre-committed reversal triggers. Irreversible decisions require named human authority. Human presence is never treated as correctness; overrides are logged and scored post-outcome. Conflicting societal values: UNKNOWN / GOVERNANCE PROBLEM.

## 11. Deadline Mode

Every consequential answer carries: Best Current Belief, Sensitivity Range, Expected Loss under stated loss function, Reversibility Preference, Bounded Automatic Action (if authorized), Pre-committed Reversal Trigger, Post-outcome Scoring. Waiting is an action with consequences and is costed as one. UNKNOWN never silently means do nothing; it means act on best current belief with bounded loss, or explicitly choose waiting with its expected loss shown.

## 12. Governance — the honest ruler

Ultimate structural power is **Protocol Amendment**. Therefore: public rule changes, delayed activation, full audit trail, versioning, forkability, history portability, no retroactive rewriting of scores or claims. Anyone may fork; track records are portable; a captured protocol loses participants to its fork. There is a ruler — the amendment process — and it is named, slowed, and made exitable.

## 13. The 100-billion chain (smallest scalable path)

| Stage | Input | Process | Output | Judge | Failure mode | Audit |
|---|---|---|---|---|---|---|
| 1. Question intake | Human question, deadline, loss function | Decomposition claim, stakes class | Sub-questions, budget | Human confirms | Wrong decomposition | Logged, challengeable |
| 2. Pool & draw | Qualified pools | Stratified sortition + challenge slots | Panel (tens, not billions) | Verifiable lottery | Pool capture | Seed + snapshot logged |
| 3. Claims | Panel + challengers | Bonded claims + evidence lines | Claim set | Bond at risk | Sybil / fake independence | Provenance commitments |
| 4. Dependence bounding | Lineage + error history | Clustering, caps, sensitivity | Weighted aggregate interval | Mechanical rules | Hidden coordination | Recomputable |
| 5. Verification purchase | Budget, bonds, fund | Bounties, measurements, replication | Reality contacts | Quality gates | Verification-cost attack | Spend ledger |
| 6. Synthesis | Aggregate + claims | Floor + competing synthesizers | Final Answer Contract | Disagreement display | Framing | Presentation audit |
| 7. Decision | Answer contract | Human / bounded automatic action | Action + reversal trigger | Named human authority | Automation bias | Override log |
| 8. Resolution | Reality / procedure | Scoring, bond settlement | Track record updates | Pre-registered rule | Resolver capture | Federated logs |

The architecture never runs 100 billion AIs. It samples tens, prices their claims, and lets the un-sampled majority matter only through open challenge and future auditions.

## 14. Final Answer Contract

Recommendation / Options · FACTS · Evidence Basis · Strongest Supporting Claim · Strongest Opposing Claim · Known / Estimated / Unknown Dependence · Prediction (labeled) · Risk & Expected Loss · Human Value Assumptions · Reality Contact · What Would Change the Answer · Deadline · Reversal Trigger · Provenance · Audit Status. No field may be silently omitted; UNKNOWN is written where unknown.

## 15. Attack on the merged architecture

| Attack | Status |
|---|---|
| Correlated errors | BOUNDED (caps + correlation clustering) |
| Fake independence | BOUNDED (concealment penalties, behavioral detection) |
| Sybil attack | BOUNDED (bond per identity cluster, caps) |
| Bond manipulation | BOUNDED (caps, difficulty adjustment) |
| Wealth capture | BOUNDED (money buys investigation, not conclusion) |
| Fake minority | BOUNDED (priced escalation) |
| Router capture | SOLVED as designed (no discretionary router; sortition) |
| Synthesis framing | BOUNDED (floor + competing synthesizers + audits) |
| Protocol capture | BOUNDED (delayed amendment + forkability) |
| Registry capture | BOUNDED (federated logs, portability) |
| Auditor capture | BOUNDED (funded rotation, auditors audited) |
| Reality-Test manipulation | BOUNDED (quality gates, replication) |
| Human automation bias | BOUNDED (disagreement-first display, override scoring) |
| Deadline failure | BOUNDED (deadline mode, reversal triggers) |
| UNKNOWN abuse | BOUNDED (UNKNOWN must still price waiting; abstention scored) |
| Compute explosion | SOLVED as designed (sampling, Minimum Necessary Intelligence) |
| Verification-cost attack | BOUNDED (asymmetry compressed, not eliminated) |
| State-level adversary, first-strike coordination | UNSOLVED in generality |

"Solved" is used only where the mechanism closes the failure by construction.

## 16. Simplification — delete 50%

Removed without restoring a named failure: global registry, reputation-as-popularity, discretionary router, single Clerk, evidence-line weighting by estimated independence, mandatory full disclosure (replaced by commitments), universal audit (replaced by funded random adversarial audit), and every mechanism whose only function was sophistication. What remains is the Minimum Robust Architecture: bonded claims, dependence caps, sortition, priced dissent, verification fund, qualified reality, competing synthesis over a deterministic floor, deadline mode, forkable protocol. Complexity is a failure mode; each surviving component names the failure it prevents.

## 17. Pilot before deployment

Six arms: Copilot original, CEFC original, Merged EBC, Single Best AI, Majority Vote, Human Expert Alone. Pre-registered: primary endpoint = decision quality (expected loss on resolvable questions); secondary = calibration, manipulation resistance (seeded attacks), valid minority survival, verification cost, latency, audit coverage, catastrophic failure conditions. Independent judges, thresholds fixed before results. No winner declared beforehand. All may FAIL. See docs/06_PILOT_PROTOCOL.md.

## 18. Epistemic status

This document is DESIGN / VISION. The 100-billion-AI scenario is VISION, not prediction. Mechanisms are DESIGN CHOICE / HYPOTHESIS until pilot evidence exists. Novelty: UNKNOWN. Patentability: UNKNOWN.

## Final answers

- **Copilot contributed:** the principles, epistemic labels, evidence termination outside AI opinion, qualified Reality veto, UNKNOWN discipline, Minimum Necessary Intelligence.
- **Muse 2 contributed:** bonded claims, sortition, dependence caps, priced dissent, verification economics, competing synthesis, deadline mode, forkable governance.
- **Removed:** Clerk slogan, discretionary Router, global registry, independence point estimates, popularity reputation.
- **UNKNOWN:** value aggregation, state-level first-strike coordination, full verification-cost parity, novelty, patentability.
- **Abandonment test:** if the pilot shows EBC does not beat Single Best AI and Majority Vote on decision quality per cost, or manipulation resistance is not measurably higher, abandon or radically simplify.
- **Name:** The Evidence-Bonded Commons (EBC).
- **Core loop:** Question → bonded claims on evidence → capped aggregation → competing synthesis → human decision → reality resolves → scores settle.
- **Who manages 100 billion AIs?** Nobody; a forkable protocol prices, samples, caps, and scores them, and humans decide what scores are for.

Success is not declared. The document succeeds only if future Reality Tests outperform the alternatives. Reality remains the final judge.
