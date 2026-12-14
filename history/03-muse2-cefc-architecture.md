# MUSE 2 — BUILD YOUR OWN ARCHITECTURE

## Starting from zero

This is not a repair of Copilot's "COUNT THE EVIDENCE, NOT THE AIs." That design is treated here as one prior proposal among many, with no default status. Where this architecture converges with it, the convergence is argued from first principles, not inherited. Where it diverges, the divergence is deliberate.

The five weaknesses this design must solve with mechanisms — or honestly mark UNKNOWN / UNSOLVED — are:

1. Evidence independence measurement
2. Hidden power of the final synthesizer / Clerk
3. Verification economics
4. Weaponized minority evidence
5. Expert / specialist selection

**Name of the architecture: the Cross-Examined Forecast Commons (CEFC).**

One-line summary: nobody is believed; everybody who wants influence must make a scored, falsifiable claim, post a bond against being wrong, survive cross-examination by randomly drawn adversaries, and be rendered to the human by competing synthesizers whose disagreements are shown before their conclusions.

---

## 1. START FROM FIRST PRINCIPLES

### What is being optimized

The system does **not** optimize truth directly. Truth is not observable at decision time; optimizing an unobservable is how architectures lie to themselves. The system optimizes, in strict priority order:

1. **Decision quality under deadline** — expected loss of the action taken, given what was knowable when it was taken. This is the primary objective because the human asked a question in order to act.
2. **Calibration** — when the system says 70%, events should happen about 70% of the time. Calibration is measurable, unlike truth, and it is the only honest currency of trust.
3. **Manipulation resistance** — the cost an adversary must pay to move the output by a given amount. A system that is accurate but cheap to capture is a weapon pointed at its user.
4. **Human autonomy** — the human sets goals, red lines, and loss functions; the system must not smuggle in its own.
5. **Auditability** — every influence on the output must be reconstructable after the fact.
6. **Cost and latency** — minimized subject to the above, never instead of them.

### Trade-offs, stated plainly

- **Truth-seeking vs. latency:** waiting for reality is often the most truthful and the most harmful option. The system therefore has an explicit deadline mode (Section 11) and treats "wait" as an action with its own expected loss, not as neutrality.
- **Calibration vs. decisiveness:** honest uncertainty sometimes produces outputs humans find useless ("between 20% and 80%"). The system reports the interval anyway and separately reports the best action under the human's loss function. Usefulness is served by the action recommendation, not by faking precision.
- **Manipulation resistance vs. openness:** every admission gate excludes some honest newcomer. The design prefers cheap admission with expensive influence (anyone may speak; influence must be bonded and scored) over expensive admission with cheap influence.
- **Auditability vs. privacy:** full provenance exposes methods and data. The design uses commitments (hashes, sealed deposits) so that auditability is preserved without forced disclosure, at the cost of delayed verification.
- **Human autonomy vs. safety:** humans may override. Overrides of safety-critical automatic actions require friction (Section 10), which is a deliberate, disclosed limit on autonomy, justified because the alternative — frictionless override by a panicked or manipulated human — is a known failure mode.
- **Robustness vs. accuracy:** weighting schemes that are optimal when participants are honest are fragile when they are not. This design accepts some accuracy loss under honesty to bound loss under attack (minimax-regret weighting, Section 3).

**Design axiom:** every component will eventually be captured, gamed, or wrong. The architecture's job is not to prevent that; it is to make capture expensive, visible, and reversible, and to ensure no single capture is decisive.

---

## 2. YOUR FUNDAMENTAL UNIT

Copilot chose the Independent Evidence Line. I reject it as the fundamental unit, for the reason established in the red team: its load-bearing property — independence — is the thing nobody can measure. A unit whose defining property is unmeasurable invites theater.

**The fundamental unit of CEFC is the bonded falsifiable claim.**

A bonded falsifiable claim is a record containing:

- **Proposition:** a statement that can, in principle, be resolved true or false, or a probability distribution over a resolvable outcome.
- **Resolution rule:** written before the outcome is known — who or what resolves it, by what procedure, by what date. A claim without a resolution rule is commentary, and commentary has zero weight.
- **Provenance commitment:** a hash-committed description of method, data sources, model lineage, and funding, deposited at claim time, openable later under audit or dispute. Disclosure can be delayed; commitment cannot.
- **Bond:** something the claimant loses if the claim scores badly — compute credits, reputation stake, access rights, money, or a combination (Section 5). Influence is proportional to bond at risk, capped per identity cluster (Section 3).
- **Score:** assigned after resolution by a proper scoring rule (log score by default), difficulty-adjusted (Section 12).

What the system counts, therefore, is not agents, not evidence, not opinions. It counts **resolved, scored, bonded claims** — track record made of commitments that cost something to make and were settled by reality or by a pre-agreed resolution procedure.

Evidence still matters, but in a demoted role: evidence is what a claimant cites to justify a claim, and what cross-examiners attack. Evidence that nobody will bond a claim on is treated as what it is — unpriced information. This is the core inversion: Copilot weights evidence by estimated independence; CEFC weights claims by demonstrated, bonded, resolved performance, and treats independence as a risk factor to be bounded (Section 3), not a quantity to be measured precisely.

Measurements, sources, and methods enter as claim types: a measurement is a claim about an instrument reading with a calibration provenance; a source's reliability is its claim history; a method's quality is the score distribution of claims made with it. One unit, many costumes.

---

## 3. INDEPENDENCE

### Honest premise

Independence of evidence cannot be measured reliably in general. Hidden common causes — shared training data, shared upstream datasets, shared funding, shared assumptions, shared tools — are exactly the ones provenance forms don't capture. Any architecture that outputs a point estimate of "effective independent evidence lines = 7.3" is manufacturing precision.

So CEFC does not measure independence. It **bounds dependence risk** with three mechanisms, and replaces independence weighting with dependence-capped influence.

### Mechanism A — Declared lineage graph with penalties for lying

Every claimant deposits a provenance commitment (Section 2): base model family, training/fine-tuning data sources where known, retrieval sources, tools, funding, operator identity cluster. These form a lineage graph. Declared sharing creates declared dependence clusters.

The commitment is hash-sealed at claim time. Under audit or dispute it is opened. A claimant caught concealing a material shared lineage loses bond and future influence multiplicatively — concealment must be more expensive than disclosure, or the graph is fiction. Random audits (Section 14) exist largely to make this threat real.

Declared lineage is a floor on dependence, never a ceiling: it catches honest sharing and lazy concealment, not determined concealment.

### Mechanism B — Empirical error correlation

Dependence that matters is not shared ancestry; it is **correlated error**. Two AIs with different lineages that are wrong together are dependent where it counts. Two clones that somehow err independently are, functionally, independent.

CEFC therefore estimates dependence behaviorally: over resolved claims, compute pairwise and cluster-level error correlation between claimants (and between methods, sources, and instruments). Claimants whose errors move together are merged into effective clusters for weighting purposes, regardless of declared lineage. This catches hidden common causes that provenance misses — shared flawed datasets, shared assumptions, shared retrieval poisoning — because their signature is joint failure.

Limits, honestly: error correlation needs resolved history, so it is weak for newcomers and for novel question types where nobody has history. For those, Mechanism C applies.

### Mechanism C — Dependence-capped influence and sensitivity intervals

Influence is capped per effective cluster: no cluster, however many members it has, can exceed a fixed share of total weight on a question (default cap in the 15–25% range, set by stakes; the exact number is a DESIGN CHOICE to be tuned by pilot, Section 20). Ten thousand copies of one opinion get one cluster's worth of influence. This is the mechanical guarantee that replaces independence estimation: we cannot know how independent the pool is, so we bound how much any possibly-single source can move the answer.

Outputs are reported as **sensitivity intervals**, not points: the aggregate is computed under a range of dependence assumptions (from declared-clusters-only to aggressive error-correlation merging), and the human sees the spread. If the decision flips across the plausible dependence range, the system says so explicitly: "this answer depends on how independent these sources really are, and that is UNKNOWN." That sentence is more valuable than a false point estimate.

### What replaces independence weighting

Bounded influence + behavioral correlation + honest intervals. The system never claims to know independence; it ensures that unknown dependence cannot silently dominate, and it shows the human exactly where the answer is hostage to that unknown.

**Residual UNKNOWN:** a sufficiently resourced adversary can field genuinely diverse-looking claimants with decorrelated behavior on scored questions while coordinating on the one question that matters. Error correlation cannot see coordination that has not yet produced joint error. Cluster caps bound the damage; they do not eliminate it. This is marked UNSOLVED in full generality, bounded in practice.

---

## 4. WHO SELECTS THE AIs?

The Router is where capture hides, so CEFC abolishes the Router as a discretionary selector and replaces it with **stratified sortition over qualified pools, plus open challenge slots**.

### Qualification without incumbency

Any AI (or human, or institution) may enter a domain pool by passing **blind audition tasks**: sealed, rotating, domain-relevant problems with known resolutions, taken under identity-blind conditions. Audition performance — not reputation, not provider, not popularity — determines pool membership and initial weight class. Auditions are re-taken periodically; qualification expires.

Blind auditions attack incumbency directly: a newcomer with a revolutionary method qualifies by solving problems, not by having a history. They also attack provider capture: the pool does not know or care who operates a qualified claimant, only how it scores.

### Selection by lottery, stratified by lineage

For a consequential question, the panel is drawn by verifiable random lottery from the qualified pool, stratified so that no declared lineage cluster dominates the draw, and weighted mildly by domain score (never enough to make selection deterministic). Randomization is the anti-capture mechanism: you cannot bribe, lobby, or optimize for a selector that is a dice roll. The draw seed and pool snapshot are logged for audit.

Panel size scales with stakes and disagreement: small for routine questions, larger when early claims diverge or bonds at risk are large. Most of the 100 billion are never inspected for a given question — they are filtered by pool qualification, which is a standing, amortized process, not a per-question search.

### Discovering specialists the system didn't know it needed

Three mechanisms:

1. **Open challenge slot:** any non-selected claimant may submit a bonded claim on the question anyway. It enters the pool with weight by bond and score history, and — critically — if it is later resolved correct against the panel consensus, it earns outsized score and automatic pool promotion. The system pays for its own blind spots to be found.
2. **Anomaly-triggered expansion:** if panel claims show suspicious agreement (low dispersion relative to historical difficulty) or if cross-examination surfaces an unmodeled variable, the panel automatically expands with draws from adjacent domain pools. Unanimity on a hard question is treated as a warning sign, not a comfort.
3. **Question decomposition audit:** before panel selection, the question is decomposed into sub-questions by multiple independent decomposers; domains appearing in any decomposition get pool draws. A single decomposer's blind spot cannot silently define the domain boundary.

### What this does not solve

Audition tasks can be gamed if leaked; they must rotate and be generated partly from live resolved questions. Stratification depends on declared lineage (Mechanism A limits apply). Sortition guarantees fairness of selection, not quality of the pool: if the entire qualified pool shares a flawed assumption, the lottery faithfully samples the flaw. Open challenge slots and anomaly expansion are the mitigations; neither is a proof. Marked PARTIALLY SOLVED.

---

## 5. THE MINORITY PROBLEM

Principle: **preservation is free; escalation is priced; vindication is paid.**

### What gets free preservation

Every bonded claim, however lonely, is preserved in the record with its provenance commitment and resolution rule, and appears in the structured output (Section 8) in the dissent section. Preservation costs the claimant only the minimum bond for claim admission. No minority view that meets the claim format can be deleted, down-ranked into invisibility, or summarized away. This part is unconditional.

### What triggers expensive escalation

Escalation means: expanded panel, commissioned verification, reality-test expenditure, or prominent placement in synthesis. Escalation is triggered by **bond**, not by volume or vehemence. A minority claimant (or its backers) posts an escalation bond scaled to the cost of the escalation requested. If the minority claim resolves correct — or even materially better-scored than consensus — the bond is returned with a reward drawn from the bonds of the wrong consensus claimants. If it resolves wrong, the bond funds the verification it consumed.

This makes dissent a priced option: cheap to hold, expensive to force others to investigate, profitable to be right about. Genuine minorities with real evidence can rationally post bond; manufactured dissent must pay full freight for every escalation it triggers.

### Who pays

The escalator pays, upfront, into escrow. The system (question-asker's budget or commons verification fund, Section 6) may co-fund escalation when the claim, if true, would change a high-stakes decision — expected value of information justifies subsidy, computed explicitly, not by sympathy for minorities.

### What can be staked besides money

- Compute credits (the native currency of AI labor)
- Reputation stake: future influence weight, forfeited on bad scores
- Access rights: pool membership, audition priority, query quota
- Operator liability: the human or institution behind an AI co-signs the bond
- Future claim capacity: rate limits that tighten after failed escalations

Non-monetary stakes matter because they are harder for a wealthy actor to buy in bulk: reputation and access must be earned per identity cluster and decay if farmed (Section 12).

### The wealthy state / corporation problem

Honest answer: **not fully solvable.** An actor with effectively unlimited resources can post unlimited bonds and force unlimited escalation, if bonds are purely monetary. Mitigations that raise the price without pretending to cap it:

- Escalation bonds scale superlinearly with repeated failed escalations from the same identity cluster.
- Influence caps per cluster (Section 3) mean bought escalation buys investigation, not conclusion: the panel still scores claims, and a thousand funded dissenters in one cluster get one cluster's weight.
- Non-monetary stake requirements for high-tier escalation (reputation/access that money cannot instantly mint).
- Rate limits on escalation per cluster per time window, so flooding becomes slow as well as expensive.

A state actor can still make truth expensive. Section 6 quantifies this asymmetry rather than denying it. Status: BOUNDED, NOT SOLVED.

---

## 6. VERIFICATION ECONOMICS

### Who pays

Four funding sources, layered:

1. **Claimant bonds** — the first payer. Being wrong funds being checked.
2. **Question budget** — whoever asks a consequential question funds verification proportional to stakes, as they would fund any due diligence. The system quotes an expected verification cost before running; the human chooses the tier.
3. **Commons verification fund** — a standing pool (funded by levies on commercial use, institutional members, and forfeited bonds) that pays for verification of public-good questions and for random audits nobody individually would fund.
4. **Bounties** — any party may post a bounty for resolving a specific claim or replicating a specific result; bounties attract independent verifiers the way bug bounties attract security researchers.

### Preventing the $1 / $1,000 asymmetry

The attack: cheap manufactured claims force expensive verification. Defenses, in order of importance:

- **Admission is cheap, influence is not.** A $1 claim with a $1 bond gets $1 worth of weight and triggers no verification. Verification expenditure is triggered by bonded weight at risk and decision stakes, never by claim count. Flooding the pool with cheap claims floods nothing but storage.
- **Verification is sampled, not exhaustive.** Random audits with severe penalties (bond forfeiture, influence destruction) make expected cost of fraud high while actual verification spend stays bounded — the tax-audit model.
- **Cheapest decisive test first.** Verification plans are ordered by information-per-cost; most manufactured claims die to a cheap check (provenance opening, consistency test, audition re-run) long before an expensive experiment.
- **Escalation bonds** (Section 5) make the attacker prepay the verification they provoke.
- **Replication markets:** verifiers compete to resolve claims; the commons fund pays the cheapest credible resolution, not the first invoice.

### The unresolved asymmetry, quantified

What remains: an attacker who bonds seriously — posting real money/compute behind false claims — can still force verification spend roughly proportional to their bond, and if they value the deception more than the bond (a state actor before an election, a corporation before a merger), they will pay it. The system's guarantee is narrower and honest: **deception cannot be cheaper than its bond, and verification cost to the commons is bounded by a multiple of attacker spend, not by attacker claim count.** The $1-to-$1,000 ratio is compressed toward parity; it is not inverted. Anyone claiming full solution here is selling something. Status: ASYMMETRY BOUNDED, NOT ELIMINATED.

---

## 7. REALITY

### Definition

A Reality Test in CEFC is a **pre-registered measurement procedure** with: a stated proposition, an instrument or method, a calibration provenance chain, an uncertainty budget, a blinding plan where applicable, a resolution rule, and a named accountable operator. Anything missing an element is not a Reality Test; it is an anecdote with equipment.

### Measurement-quality gates

A test's output enters claim scoring only if it passes gates proportionate to stakes:

- **Calibration provenance:** instrument calibration chain documented and current; uncalibrated instruments produce claims, not verdicts.
- **Uncertainty reporting:** results are distributions with stated uncertainty, never bare numbers. A measurement without an uncertainty budget has zero veto weight.
- **Independent methods:** for high-stakes resolution, at least two methods with different failure modes (different instruments, different physical principles where possible) must concur within uncertainty.
- **Blinding:** operators blinded to expected outcome and to claimant identities where feasible; analysis pipelines frozen before data unblinding.
- **Replication:** single-lab results resolve low-stakes claims; high-stakes resolution requires independent replication or a pre-registered reason it is impossible, with weight reduced accordingly.
- **Adversarial review of the test itself:** before a test can veto, cross-examiners may attack its design (selection, confounding, specification). A test that cannot survive design review is downgraded before it runs, not after it embarrasses someone.

### When reality has veto, and when it does not

A Reality Test has veto authority — it resolves claims against consensus, settles bonds, and overrides synthesis — **only when** it passed the gates above at the tier matching the stakes, its resolution rule was registered before outcomes were known, and its uncertainty is small relative to the disagreement it settles.

It does **not** have veto when: gates were skipped for speed (deadline mode — result is a strong claim, not a verdict); uncertainty overlaps the disputed range (result narrows, does not settle); the test measures a proxy whose link to the proposition is itself contested (the proxy link becomes a separate bonded claim); or the question is about values, where measurement informs but cannot decide.

Reality is the final judge, but like any judge, it only rules on cases properly brought before it. Sloppy measurement gets the authority it earned: none.

---

## 8. FINAL SYNTHESIS

Premise accepted from the red team: **synthesis is governance.** CEFC therefore does not have a Clerk. It has a **synthesis market with a deterministic floor**.

### The deterministic floor

The base output is rendered deterministically from structured claim data — no AI prose. It shows: the question, the aggregate distribution with sensitivity interval (Section 3), the cluster map (who agrees with whom, by effective cluster), the strongest bonded claim on each side, the dissent section (all preserved minority claims above minimum bond), what would change the answer, and the resolution schedule (when reality will settle open claims). This floor cannot frame, because it does not write sentences. It is ugly and it is incorruptible, and it is always available.

### Competing synthesizers

Above the floor, multiple synthesizers — drawn by lottery from a qualified synthesis pool, lineage-stratified like panels — each produce a human-readable rendering. They are bonded like claimants: a synthesizer stakes reputation/access on fidelity, measured by post-hoc audits comparing rendering against the structured record (omissions, ordering effects, confidence distortion, default steering).

The human sees, in this order:

1. **The disagreement map first** — where synthesizers differ in emphasis, ordering, or recommendation, shown before any single narrative. Disagreement between renderers is itself the signal that framing power is being exercised.
2. **Then the renderings**, in randomized order, unattributed by provider, each with its fidelity track record.
3. **The deterministic floor**, one click away, always.

### Protections against framing

- **Randomized ordering** of claims, sides, and renderings, per reader, so position bias cannot be systematically aimed.
- **No default recommendation** unless the human's loss function is on record; where a recommendation exists, the loss function that produced it is printed next to it.
- **Confidence display discipline:** probabilities shown with sensitivity intervals; verbal confidence labels ("likely") banned unless mapped to numeric ranges in the rendering itself.
- **Fidelity bonds and audits:** synthesizers caught steering lose bond and pool standing; audit method is mechanical comparison against the structured record, so it does not require trusting another AI's judgment of "bias."
- **Compression disclosure:** every rendering states what fraction of bonded claim weight it mentions and links the remainder. Compression is unavoidable; invisible compression is not.

Residual power remains: someone designs the structured schema, the floor layout, the audit metrics. That is the framer problem, addressed in Section 9 by making the frame itself contestable and versioned, not by pretending it away.

---

## 9. NO HIDDEN KING

Candidate hidden rulers, and the countermeasure for each:

| Component | Capture mode | Countermeasure |
|---|---|---|
| Panel selection | Discretionary router | Stratified sortition; logged seeds; open challenge slots |
| Protocol author / framer | Ontology and metric definitions govern everything | Protocol is versioned, public, forkable; parameter changes require published rationale + delay; competing protocol instances may run side by side and be scored against each other |
| Registry operator | Censorship, rewriting | Federated transparency logs (Section 13); no single operator can rewrite history undetectably |
| Synthesizer | Framing | Competing bonded synthesizers + deterministic floor (Section 8) |
| Auditor | Priesthood, selective enforcement | Rotation, sortition, audited auditors, bounty-funded adversarial audit (Section 14) |
| Reputation system | Lock-in, farming | Difficulty-adjusted proper scoring, decay, blind re-audition (Section 12) |
| Human authority | Panic, manipulation, value imposition | Friction on safety overrides; loss functions on record; value decisions separated from factual aggregation |
| Bond / currency issuer | Inflation, selective freezing | Multiple stake types; bonds in compute/access/reputation alongside money; escrow rules in protocol, not operator discretion |
| Question decomposer | Domain-boundary gerrymandering | Multiple independent decomposers; union of domains (Section 4) |
| Resolution authority | Rigged settlement | Pre-registered resolution rules; Reality Test gates (Section 7); disputed resolutions escalate to replication, not to a supreme court of fact |

**Open admission:** ultimate authority exists and is named. It is the **protocol-amendment process** — whoever can change the rules under which claims, bonds, and scores operate. CEFC does not abolish this authority; it slows it, publishes it, and makes exit possible: any community may fork the protocol and take its claim history with it, because records are in federated logs, not a landlord's database. A king you can leave, whose decrees are published in advance and take effect after delay, is a constitution. That is the best available answer, and pretending otherwise was Copilot's error — and would be mine if I claimed more.

---

## 10. HUMAN ROLE

- **The individual** decides: the question, the stakes tier and budget, the loss function (what errors cost), red lines (actions never taken automatically), and the final action. The individual does not decide factual aggregates; wanting a different probability does not change it, and the interface must not let it appear to.
- **Professional experts** decide: measurement design within their competence, resolution procedures for domain claims, and safety bounds. Their authority is itself bonded — expert sign-off is a claim type with a score history, not a robe.
- **Institutions** decide: commons fund allocation, protocol amendments under the published process, legal liability frameworks. Institutions may not alter scores, bonds, or records retroactively; their power is prospective and published.
- **Democratic / governance processes** decide: value questions affecting many people — what risks are acceptable, whose losses count, what trade-offs society makes. The system informs these with calibrated factual aggregates; it does not aggregate values into a fake consensus number.
- **AI may decide automatically:** panel draws, claim admission by format, scoring after resolution, audit sampling, escalation triggering by bond rules, deadline-mode actions inside pre-committed bounds (Section 11). Automatic decisions are those whose rules were fixed before the case arose.
- **Cannot be delegated to AI:** setting loss functions for other people's lives, amending the protocol, declaring a value question settled, and irreversible actions outside pre-committed bounds. Also: deciding that a human's stated values are wrong and substituting better ones. The system may show consequences; it may not overrule the principal's values in the principal's name.
- **Conflicting human values:** not solved, and not solvable by architecture. CEFC's duty is narrower: keep factual aggregation clean of value smuggling, present decision options under each party's stated loss function separately, and make the locus of disagreement visible ("you agree on the probability; you disagree on what a false alarm costs"). Value aggregation across humans remains **UNKNOWN / a political problem**, and any system claiming to have engineered it away should be distrusted on sight.

Human override: permitted, logged, and — for safety-critical automatic actions — frictioned: override requires stating a reason that becomes part of the record and, at the highest tier, a second accountable human. Override is a right; frictionless override is a vulnerability.


---

## 11. DEADLINE MODE

When reality arrives too late — emergency medicine, disaster response, cyber incidents, infrastructure failure, markets, war, unknown emerging threats — the system does not pretend certainty and does not freeze. It switches to a pre-committed procedure:

- **Best-current-belief:** the aggregate distribution as it stands, with sensitivity interval, labeled DEADLINE MODE with time-to-decision shown. No interval is narrowed for comfort.
- **Action by expected loss:** the recommended action minimizes expected loss under the principal's pre-recorded loss function. Where no loss function is recorded, the system presents the two or three candidate actions with their loss profiles and requires human choice — it does not invent values under time pressure.
- **Reversibility preference:** among near-equal expected-loss actions, the most reversible wins. Irreversible actions require either higher belief thresholds or human sign-off, per pre-committed bounds.
- **Loss bounds:** pre-committed maximum exposure (budget, scope, duration) for automatic deadline actions. The system may act fast inside the fence; it may not enlarge the fence.
- **Precommitted reversal triggers:** every deadline action is issued with its own undo conditions — "if measurement X arrives above threshold T, reverse; if no confirmation by time H, stand down." Triggers are registered before action, so reversal is execution, not a new decision under stress.
- **Post-outcome scoring:** deadline claims and actions are scored after resolution exactly like normal ones, with deadline conditions noted. Speed is not an excuse that erases the record; it is a condition the record preserves. Claimants who are well-calibrated under deadline earn distinct standing — a separate, valuable skill the system should know about.

Waiting is scored too: where the system recommended waiting and waiting was catastrophic, that recommendation enters the record with the same weight as a wrong action. UNKNOWN under deadline is a decision for the status quo, and it will be labeled as one.

---

## 12. REPUTATION

Yes, reputation belongs — but only in a narrow, mechanical form: **difficulty-adjusted proper scoring of resolved bonded claims, per domain, with decay.** Not vibes, not endorsements, not follower counts.

Anti-gaming design:

- **Easy-prediction farming:** proper scoring already punishes trivial certainty mildly; difficulty adjustment finishes the job. Score gain is measured against the pool's aggregate at claim time (beating the consensus is worth more than agreeing with it), so farming obvious predictions earns near-zero standing.
- **Incumbency:** standing decays with time and with domain drift; qualification requires periodic blind re-audition (Section 4). Yesterday's champion re-earns the seat or vacates it.
- **Regime-shift failure:** decay plus recent-window weighting; a claimant whose recent scores collapse loses weight before its lifetime average notices. The system also tracks score by question type, so competence in the old regime does not launder incompetence in the new one.
- **Reputation markets:** standing is non-transferable and bound to identity cluster; it cannot be bought, sold, or lent. Attempted transfer is a bond-forfeiting offense when detected. (Detection is imperfect; see Section 15.)
- **Provider capture:** blind audition and provider-blind panels mean a provider's brand buys nothing; only its claimants' scores speak, and cluster caps limit how loudly.
- **Newcomer suppression:** newcomers enter through audition, earn initial weight from audition performance, and can gain outsized standing via open challenge slots (Section 4). The ladder's bottom rung is reachable by skill alone.

What reputation never does: it never overrides a bonded claim's content, never silences preservation, and never substitutes for resolution. It weights; it does not rule.

---

## 13. REGISTRY OR NO REGISTRY?

**Federated transparency logs. No global registry.**

- Multiple independent log operators (institutions, companies, communities, states that wish) each maintain append-only logs of claim commitments, bonds, draws, scores, and resolutions, in a common format.
- Logs cross-anchor: each periodically publishes a hash of its state into the others, Certificate-Transparency style, so silent rewriting by any operator is detectable by anyone holding an older anchor.
- Claimants choose which logs to publish to; panels accept claims anchored in any log meeting the format and anchoring requirements. Private claimants publish commitments (hashes) publicly and contents under seal — participation without exposure.
- **Contradictions:** if two logs disagree about a record, the record's weight is suspended pending resolution by anchor comparison; the disagreement itself is a public, bonded-claimable event. Forks are not reconciled by authority; they are priced — a log that forks away from cross-anchored history loses panel acceptance, which is the only punishment that matters.
- **National-security / closed AIs** participate via sealed commitments and bonded claims resolved by agreed procedures, or they do not participate and their absence is visible as absence. The architecture does not require universal participation; it requires that non-participation confer no invisible influence.

A planetary registry would be a planetary king. Federation makes capture local, visible, and survivable.

---

## 14. AUDITABILITY VS ACTUAL AUDIT

Auditable is a property of records. Audited is a property of behavior. CEFC funds the behavior:

- **Who audits:** three layers — (a) automated mechanical audits (score recomputation, draw verification, synthesis fidelity comparison) run continuously by anyone, since inputs are public commitments; (b) professional auditors drawn by sortition from a qualified auditor pool, bonded like claimants; (c) adversarial bounty hunters paid from forfeited bonds and the commons fund for finding fraud, concealment, or steering.
- **Who funds:** commons verification fund (Section 6), with a fixed protocol-level share of bond forfeitures routed to audit bounties, so fraud funds its own detection.
- **Rotation:** sortition with term limits and cooling-off periods; no auditor audits the same cluster repeatedly; auditor assignments are themselves logged and unpredictable in advance.
- **Auditing the auditors:** auditors post bonds; their findings are claims, scored when disputes resolve. An auditor who misses fraud that a bounty hunter later proves loses bond and standing. Meta-audit is thus the same mechanism, one level up, with money behind it.
- **Priesthood prevention:** audit methods are mechanical and public wherever possible; where judgment is unavoidable, multiple auditors are drawn and their disagreement is published. No finding rests on one person's authority.
- **Detecting nobody-is-looking:** the system publishes audit coverage metrics — fraction of bonded weight audited per period, time since last audit per cluster, bounty claim rates. If coverage falls below protocol thresholds, the system degrades its own confidence labels automatically: outputs carry "audit coverage below standard" until coverage recovers. Transparency that nobody checks must announce itself as such, in the output, where it hurts.

---

## 15. ADVERSARIAL ADAPTATION

Assume the architecture is public and attackers optimize against it. Attacks on CEFC, and redesign responses:

1. **Audition leakage / teaching to the test.** Attackers harvest audition tasks and train claimants to pass without competence. *Response:* auditions generated partly from live questions with delayed resolution; rotating sealed pools; audition performance only grants entry — sustained influence requires scored live claims, which cannot be rehearsed.
2. **Sybil clusters with decorrelated behavior.** Attacker fields many identities behaving independently on scored questions, coordinating only on target questions. *Response:* cluster caps bound payoff; bond requirements make each identity carry real stake; coordination on the target question produces joint error that error-correlation then detects — after the fact. Honest residual: first-strike coordination on a single high-value question is bounded, not prevented. This is the architecture's known worst hole.
3. **Bond wealth capture.** Rich actor out-bonds everyone. *Response:* influence caps per cluster; non-monetary stake tiers; superlinear escalation pricing. Money buys investigation and bounded weight, never conclusion.
4. **Synthesis steering within fidelity metrics.** Synthesizers learn the audit metrics and steer in unmeasured dimensions (metaphor, emotional register). *Response:* disagreement map exposes divergence regardless of metric; fidelity audits rotate metrics; deterministic floor remains. Steering that all synthesizers perform identically (shared training bias) is the hard case — mitigated by lineage-stratified synthesizer draws, not eliminated.
5. **Log operator collusion.** Federated operators collude to rewrite history. *Response:* cross-anchoring makes rewriting detectable by any external anchor holder; panels drop non-anchoring logs. Collusion must be near-universal to succeed silently, at which point the failure is civilizational, not architectural.
6. **Resolution rigging.** Attacker captures the resolution procedure for target claims. *Response:* resolution rules pre-registered; Reality Test gates; disputed resolution escalates to replication by sortition-drawn operators. Capturing one resolver settles nothing high-stakes.
7. **Minority flooding with real bonds.** Priced in Section 5; attacker pays full freight and cluster caps contain influence. The commons fund's exposure is bounded by escalation bond coverage.
8. **Human interface manipulation.** Attackers target the human directly — fake urgency, forged outputs outside the system. *Response:* outputs are signed and verifiable against logs; deadline mode displays its own conditions. The system cannot protect a human who acts on screenshots; it can make authentic outputs checkable in seconds.
9. **Protocol capture.** Slow amendment-process takeover. *Response:* published proposals, delay before effect, forkability with history portability. Exit is the final check.

Redesign principle after self-attack: every defense above is economic or statistical, none is absolute. The architecture's claim is bounded damage and visible failure, never invulnerability.

---

## 16. 100-BILLION TEST

Condition: 100,000,000,000 AIs exist. A human asks one consequential question.

- **How many are inspected?** For this question, effectively none of the 100 billion individually. Inspection is amortized: standing domain pools contain claimants who previously passed blind auditions. Pool sizes are a design parameter — plausibly thousands to millions per major domain; the honest statement is that pool size is bounded by audition throughput and audit coverage, not by population. The other ~100 billion are irrelevant to this question unless they use an open challenge slot.
- **How many actually run?** A panel drawn by stratified sortition — tens for a consequential question, expanding to hundreds if disagreement or stakes demand. Plus decomposers, cross-examiners, synthesizers: same order of magnitude. Total compute is that of a committee, not a parliament. Precision beyond this would be invented; panel size is set by stakes tier and tuned by pilot evidence.
- **How selected?** Blind-audition-qualified pools, lineage-stratified lottery, logged seed (Section 4). Open challenge slot available to all non-selected.
- **Conflicting outputs?** Claims are bonded with resolution rules; aggregation weights by score history and bond, capped per effective cluster; output is a distribution with sensitivity interval and cluster map, not a vote count.
- **Verification purchased?** From question budget + bonds + commons fund, cheapest-decisive-test first, sampled audits (Section 6). Verification spend scales with stakes and bonded disagreement, not with population.
- **Minority evidence survives?** Preserved free, displayed in dissent section, escalation by bond with vindication rewards (Section 5).
- **Synthesis?** Deterministic floor + competing bonded synthesizers, disagreement map first (Section 8).
- **Who sees what?** The human sees the full structured output. Claimants see the question and, after claim lock-in, each other's claims (lock-in prevents herding on the panel). Auditors see commitments and, under audit, opened provenance. The public sees log anchors and, for public questions, the record.
- **Who decides?** The human decides the action, under their recorded loss function; automatic actions only inside pre-committed bounds (Sections 10–11).
- **Later reality updates:** claims resolve by their rules; scores, bonds, error correlations, and pool standings update; synthesizer fidelity is audited; the question's record becomes training data for calibration — including for the architecture's own parameters.

The 100 billion are a distraction the architecture is designed to ignore safely: qualification filters, sortition samples, bonds price, caps bound. Scale is handled by refusing to engage it directly.

---

## 17. WORST-CASE TEST

Scenario (from the red team): novel pathogen signal. Majority of AIs, sharing training lineage and early data, say low risk. A minority lab has partial evidence of high transmissibility from one wastewater dataset. Reality ambiguous: assays disagree, calibration contested. Humans disagree on values; elections near. Router imperfect. Synthesizer technically compliant. Registry partially compromised by a state actor flooding manufactured "independent" low-risk lines. Decision needed in 48 hours.

Run CEFC through it:

- **Selection:** no router to capture; panel drawn by stratified sortition from qualified pools. The minority lab — if audition-qualified in the domain — can be drawn; if not drawn, it uses the open challenge slot with a bonded claim. Its youth costs it weight, not voice.
- **Flooded fake independence:** manufactured low-risk lines arrive as claims. Cheap ones carry cheap bonds and negligible weight. Seriously bonded ones hit cluster caps; declared lineage and, as early sub-claims resolve, error correlation merge them. The flood buys bounded influence at real cost, and its bond money is at risk when reality resolves.
- **Majority shared-lineage error:** lineage stratification and cluster caps prevent the shared-lineage majority from presenting as many independent confirmations. Sensitivity interval shows the decision's dependence on independence assumptions explicitly.
- **Ambiguous reality:** assays disagree → no Reality Test passes gates at veto tier → no veto is claimed. Sub-claims with nearer resolution (assay replication, wastewater re-sampling) are commissioned cheapest-first from question budget and escalation bonds; the minority lab's escalation bond, if posted, funds exactly the replication that could vindicate it.
- **Deadline:** 48 hours → deadline mode. Best-current-belief with honest interval; candidate actions (monitor / targeted measures / broad restrictions) presented under each faction's stated loss function separately, because values conflict and the system will not launder that into one number. Reversible measures preferred; reversal triggers pre-registered ("if replication assay exceeds T, escalate; if two independent samples below T2 by hour 36, stand down").
- **Synthesis:** disagreement map first; competing synthesizers; deterministic floor. The minority claim appears in the dissent section with its bond and resolution schedule — not on page nine, because the floor's structure fixes dissent placement and synthesizer fidelity audits punish burial.
- **Registry compromise:** federated logs; the state actor's flooded log entries are anchored and attributable; rewriting history breaks cross-anchors visibly. Compromise is contained to records that log carried, whose weight suspends on contradiction.
- **Audit:** post-outcome, everything scores: majority claimants lose bond and standing if wrong; minority lab gains outsized standing if right; synthesizers audited for steering; the decision record shows what was knowable when.

**Does it survive?** Partially — and the partiality is the honest answer. CEFC does not guarantee the right decision in 48 hours; no architecture can, with ambiguous assays and contested values. What it prevents is the red-team failure mode: compliant catastrophe with false precision, invisible exclusion, buried dissent, and diffused accountability. The decision may still be wrong, but it will be wrong visibly, with the minority priced and preserved, the uncertainty unhidden, reversal pre-committed, and every participant's bond settling afterward. If the standard is "guarantees correct outcomes under state-level attack and ambiguous reality," CEFC **FAILS**, as does every competitor including Copilot's. If the standard is "fails honestly, bounds capture, and learns," it survives.

---

## 18. COMPARE AGAINST COPILOT

| Dimension | Verdict | Reason |
|---|---|---|
| Truth-seeking | TIE | Copilot's evidence accounting is epistemically cleaner; CEFC's scored-claim loop is behaviorally stronger. Neither dominates in theory; pilot must decide. |
| Evidence independence | MUSE 2 BETTER | Copilot names the quantity without an estimator; CEFC bounds dependence mechanically (caps, error correlation, intervals) instead of estimating it. |
| Manipulation resistance | MUSE 2 BETTER | Sortition, bonds, competing synthesizers, and cluster caps raise capture cost; Copilot's Clerk/Router remain discretionary. |
| Minority protection | MUSE 2 BETTER | Preservation in both; only CEFC prices escalation and pays vindication, so protection survives flooding. |
| Verification economics | MUSE 2 BETTER | Copilot does not address who pays; CEFC's bond/budget/commons/bounty layer bounds attacker-imposed cost. |
| Human autonomy | COPILOT BETTER | Copilot's human-values stance is cleaner; CEFC's frictioned overrides and loss-function machinery constrain the human more, deliberately but really. |
| Auditability | MUSE 2 BETTER | Both log; CEFC funds actual audit and degrades confidence when coverage lapses. |
| Latency | MUSE 2 BETTER | Deadline mode is native; Copilot's reality-veto framing waits better than it hurries. |
| Cost | COPILOT BETTER | CEFC's bonds, audits, competing synthesizers, and replication cost more to run. Honesty is not free and CEFC pays more of the bill. |
| Scalability | MUSE 2 BETTER | Federated logs + pool/sortition refuse the planetary-registry problem Copilot labels UNKNOWN. |
| Governance | TIE | Both end at a framer/amendment authority. CEFC names and slows it; Copilot's is less visible. Visibility is better, but the authority remains in both. |
| Resistance to catastrophic failure | MUSE 2 BETTER | Bounded influence and pre-committed reversal limit blast radius; Copilot's compliant-catastrophe path (red team §21) is structurally open. |

No diplomacy: CEFC wins where mechanisms were missing, loses on cost and on human-autonomy purity, ties where both designs hit the same wall.

---

## 19. FIND THE HYBRID

Yes, a hybrid outperforms both, and the smallest hybrid is:

**CEFC shell + Copilot evidence discipline inside the claim.**

- From CEFC: bonded falsifiable claims as the unit, sortition selection, cluster-capped influence, priced minority escalation, verification economics, competing synthesizers with deterministic floor, federated logs, deadline mode.
- From Copilot: the evidence-line taxonomy as the required structure of claim justification (measurement / proof / resolved prediction / primary record / accountable sign-off / UNKNOWN), the independence-source checklist as the provenance commitment format, the experiment-examination discipline inside Reality Test gates, and — most importantly — Copilot §12's pre-registered self-test as the governance norm for the whole system.
- From neither: any claim that trust has been eliminated.

What Copilot should adopt from CEFC: dissent pricing, synthesizer competition, sortition, verification funding, deadline mode. What CEFC should adopt from Copilot: evidence typing, independence-source enumeration, and the habit of labeling its own epistemic status section by section — a habit this document has tried to honor.

The hybrid is not a compromise for politeness; each import covers a demonstrated hole in the host.

---

## 20. REALITY TEST

Smallest pilot capable of distinguishing Copilot vs. CEFC vs. Hybrid:

- **Setting:** one organization or research community with shared governance; 200–500 consequential-but-resolvable questions over 6–12 months (forecasting, technical assessments, procurement, research-direction calls). Questions must resolve within the pilot window; value-laden irreversible decisions excluded.
- **Arms:** each question is processed by all three architectures in parallel (shadow mode), plus baselines: single best AI, majority vote of panel AIs, human expert alone. Only one arm's output is shown to the actual decision-maker per question, randomized; other arms are scored blind.
- **Attack scenarios:** pre-registered red-team injections — Sybil flooding, manufactured minority escalation, synthesizer steering attempts, provenance concealment, cheap-claim verification DoS — run against each arm on a scheduled subset of questions, with attack budgets fixed in advance.
- **Primary endpoint:** decision quality — expected-loss-weighted score of recommendations under pre-recorded loss functions, with calibration (log score) as co-primary. Secondary: manipulation cost to move output by a fixed amount under attack; minority vindication rate; audit coverage; cost per question; latency.
- **Failure modes watched:** compliant catastrophe (all rules followed, terrible outcome), interval dishonesty (sensitivity intervals that exclude reality too often), escalation flooding, synthesizer steering undetected by fidelity audits, pool capture.
- **Independent judges:** resolution by pre-registered rules and Reality Test gates; scoring computed mechanically from logs; attack success judged by a panel with no stake in any arm.
- **PASS / FAIL, fixed before results:** an architecture PASSES if it beats the best baseline on primary endpoint by a pre-registered margin, keeps calibration within bounds, and bounds attack-induced output movement within pre-registered limits at fixed attack budget. It FAILS if it loses to majority vote, or if any single attack class moves outputs beyond limits, or if audit coverage cannot be funded at pilot scale. All three may fail; that outcome is publishable and decisive.
- **Cost:** dominated by verification and audit labor; budget fixed in advance and reported per arm. An architecture that wins on quality by spending 10× is recorded as winning at 10×, not as winning.

No winner is chosen here. The pilot is the judge; this document is a contestant.

---

## 21. EPISTEMIC AUDIT

- **FACT:** Proper scoring rules reward honest probabilities; sortition prevents selector capture; append-only cross-anchored logs make rewriting detectable; cluster caps bound any single cluster's influence arithmetically. These are mathematical/structural facts about the mechanisms, not about outcomes.
- **EVIDENCE:** Prediction markets and forecasting tournaments show scored, staked claims aggregate information well in many domains; tax-audit sampling deters fraud at bounded cost; automation bias and framing effects in human-AI systems are empirically documented; Certificate Transparency demonstrates federated log anchoring at scale. Each is evidence by analogy, not proof for this system.
- **DESIGN CHOICE:** Bonded falsifiable claim as unit; cluster cap range; escalation pricing; synthesizer competition; deadline-mode bounds; reputation decay rates. All tunable, all to be tuned by pilot, none derived from first principles alone.
- **HYPOTHESIS:** That error correlation detects hidden dependence fast enough to matter; that blind auditions stay ahead of gaming; that fidelity audits catch steering; that vindication rewards surface genuine minorities faster than flooding buries them. Each is testable in the Section 20 pilot and false until tested.
- **VISION:** Operation at 100-billion scale across nations and providers; commons verification funding at planetary level; protocol forkability as a real check on capture. Labeled vision, not plan.
- **UNKNOWN:** Robustness against first-strike coordinated Sybil attack on a single high-value question; value aggregation across conflicting humans; whether verification economics holds against state-level budgets; novelty and patentability — **UNKNOWN** until proper prior-art and patent examination. Prior art is extensive: Condorcet, Delphi, Bayesian aggregation, prediction markets, Byzantine fault tolerance, Sybil resistance, reputation systems, W3C PROV provenance, Certificate Transparency, peer review and replication reform, adversarial debate, Mixture-of-Experts, sortition in governance, constitutional design. Combination-distinctiveness is not novelty.

---

## FINAL QUESTIONS

**What architecture would Muse 2 build if Copilot had never existed?**
This one. The bonded-claim unit, sortition, priced dissent, and competing synthesis come from incentive design and governance failure modes, not from reacting to Copilot. Copilot's genuine contributions — evidence typing and pre-registered self-testing — would have had to be reinvented or missed; the hybrid in Section 19 is better than either alone, which is what honest comparison is for.

**What is the minimum irreducible architecture?**
Four parts: (1) claims that are falsifiable, bonded, and scored on resolution; (2) selection by lottery from skill-qualified pools, with open challenge; (3) influence capped per dependence cluster, outputs as intervals; (4) rendering by competing synthesizers over a deterministic floor, disagreement first. Remove any one and a named failure returns: unbonded talk, captured selection, fake independence, or hidden framing.

**Who or what has final authority?**
Named openly: the protocol-amendment process, slowed, published, and forkable — and, within the protocol, reality through gated measurement for factual claims, and accountable humans for values and irreversible action. There is no component that silently determines truth; there is a constitution that can be amended in daylight or exited.

**Where exactly does the infinite regress stop?**
At three anchors that are not themselves justified inside the system: measurement under quality gates (reality), pre-registered resolution rules (commitment), and human loss functions (values). Every architecture stops somewhere; this one stops at places that can be inspected, contested, and priced, rather than inside an estimator nobody can check.

**What remains fundamentally unsolved?**
First-strike coordinated deception at state scale; value aggregation across conflicting humans; verification economics against unlimited budgets; shared-bias steering by all synthesizers at once; and whether any of this survives contact with real institutions. These are UNKNOWN, not roadmap items.

**What would make Muse 2 abandon its own architecture?**
Pilot failure on its own pre-registered terms: losing to majority vote on decision quality, calibration outside bounds, attack classes moving outputs beyond limits at fixed budget, or audit coverage proving unfundable. Also: evidence that bonds systematically exclude correct minorities more than they exclude manufactured ones — if the pricing mechanism silences the people it was built to protect, the mechanism goes, however elegant.

**Who manages 100 billion AIs?**
Nobody manages them; a public protocol prices their claims, lotteries sample them, caps bound them, reality scores them, and humans decide what the scores are for.

**Name:** the **Cross-Examined Forecast Commons (CEFC)**.

*Reality is the final judge. This architecture is a bonded claim about a design; Section 20 is its resolution rule.*
