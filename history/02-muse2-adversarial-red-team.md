# MUSE 2 — ADVERSARIAL RED TEAM
## Destroy "COUNT THE EVIDENCE, NOT THE AIs" If You Can

**Date:** 2026-12-14
**Examiner:** Muse 2 (adversarial commission)
**Target:** Copilot architecture "COUNT THE EVIDENCE, NOT THE AIs"

### Scope honesty — read first

The Copilot document **was read in full** (`Tina_Count_Evidence_Not_AIs_Copilot_EN.docx`, Version 1.0, December 14, 2026, DESIGN / VISION ONLY, 14 sections). The body below attacks the five commission statements; the **Document-Grounded Addendum** at the end re-judges every finding against the actual text, section by section, and supersedes any finding the document already answers. The architecture as summarized:

1. Do not count AIs. Count independent evidence lines.
2. Reality has veto where reality can be consulted.
3. Humans own values.
4. The Final AI is a Clerk, not a King.
5. Use Minimum Necessary Intelligence and escalate only when needed.

Where the real document may contain mechanisms this summary omits, findings are marked **CONDITIONAL ON SUMMARY**. That is not a weakness of the attack; it is the correct label. A design that cannot be attacked from its own summary has a summary problem too.

**Verdict preview:** the slogan is right; the accounting is where it dies. Details below.

---

## 1. LOAD-BEARING ASSUMPTIONS

The minimum set whose failure collapses the architecture:

| # | Assumption | Class | Falsifier |
|---|---|---|---|
| A1 | "Evidence line" can be individuated — we can say where one line ends and another begins | DESIGN CHOICE posing as FACT | Show two competent auditors, given the same pool, producing irreconcilably different line counts with no tie-break rule |
| A2 | Independence of evidence lines can be estimated well enough to weight them | HYPOTHESIS | Demonstrate hidden common-cause dependence that the estimator systematically misses (shared dataset, shared calibration, shared upstream source) |
| A3 | Reality Tests are, on average, more reliable than the AI consensus they veto | SUPPORTED BY EVIDENCE in mature metrology; UNKNOWN in general | Domains where measurement error, confounding, or specification error exceeds model error (much of social science, medicine at the margin, economics) |
| A4 | A Clerk can present without governing | HYPOTHESIS, likely false in strong form | Framing/ordering experiments showing systematic human decision shifts with identical evidence sets |
| A5 | A Router can select experts without suppressing correct minorities | HYPOTHESIS | Any selection rule with finite budget provably excludes some correct view; question is rate, not existence |
| A6 | Reputation can be scored on outcomes within decision-relevant time | DESIGN CHOICE; false for long-horizon domains | Domains with 10–30 year outcome latency (climate policy, education, constitutional design) |
| A7 | "Humans" is a coherent value-owner | UNKNOWN / false as stated | Any multi-party decision with conflicting legitimate values |
| A8 | UNKNOWN can be kept honest rather than strategic | HYPOTHESIS | Incentive analysis: abstention is liability-shielding; expect overuse |
| A9 | Minimum Necessary Intelligence can be determined before knowing what was missed | HYPOTHESIS, near-circular | Rare-catastrophe problems invisible to cheap routing |
| A10 | A shared registry/provenance layer can exist at 100-billion scale across adversaries | UNKNOWN | Geopolitics: no neutral operator exists for rival states and firms |

**Collapse analysis:** A1+A2 are the foundation. If evidence lines cannot be individuated and independence cannot be estimated, "count the evidence" degenerates into "count whatever the accountant calls evidence" — AI vote-counting with extra steps and better PR. A4+A5 determine whether power actually moved or merely hid. A10 determines whether any of this exists outside one organization.

## 2. ATTACK "COUNT THE EVIDENCE"

**What is one evidence line?** The architecture's central noun is undefined in the summary. Is a paper one line, or is the dataset under ten papers one line? Is a sensor reading one line per sensor, per calibration chain, per physical principle? Every answer is a modeling choice, and different choices flip outcomes.

**Hidden common causes are the norm, not the exception:**
- Ten peer-reviewed papers, one flawed dataset: this has happened repeatedly in genomics, nutrition, and psychology (shared cohorts, shared cell lines, shared benchmark test sets). Citation counts looked like independent confirmation; the evidence graph had one root.
- Ten sensors, one calibration error: any fleet calibrated against one reference, running one firmware, in one thermal environment, shares failure modes. Sensor count is not independence.
- Ten AIs, different documents, one origin: retrieval diversity is cosmetic if the corpus traces to one press release, one Wikipedia edit, one leaked memo laundered through fifty outlets. Modern information ecosystems are *designed* to manufacture apparent independence.

**Can independence be measured?** Only relative to a causal model of how evidence was generated — and that model is itself estimated, usually by an AI or by humans using AI tools. So yes: **the trust problem moves one level down**, from "which AI do I trust?" to "which independence estimate do I trust?" The move is not worthless — causal provenance is more checkable than vibes — but the architecture must not claim to have eliminated trust. It has *relocated* trust into the provenance graph and whoever builds it. CONDITIONAL ON SUMMARY: if the document claims elimination, that claim FAILS. If it claims relocation-with-audit, it survives this section weakened.

**Kill shot:** an adversary who understands the metric manufactures *genuinely separate-looking* lines: separate datasets (synthesized from one generator), separate sensors (one firmware), separate papers (one lab, five letterheads). Independence scoring that cannot detect this rewards the best-funded liar.

## 3. ATTACK REALITY

"Reality has veto" is a metaphor doing load-bearing work. Reality does not veto; **a measurement pipeline** vetoes, and pipelines are built, calibrated, thresholded, and interpreted by fallible parties.

**Case where Reality Test says A and A is wrong:** A bridge-load sensor fleet, calibrated against a reference that drifted 8% during a heat wave, unanimously reports safe margins. AI models trained on physics and inspection history say the margin is gone. Architecture gives Reality veto → bridge stays open. The "reality" that spoke was a calibration artifact. Variants: a clinical assay with a contaminated reagent lot "proving" a treatment works; a fraud-tainted benchmark "proving" a model is safe; a confounded A/B test "proving" a harmful policy helps.

**Recovery without infinite Judges:** the architecture needs a *measurement-quality gate* — Reality vetoes only when the test itself passes pre-registered quality criteria (calibration provenance, blinding, power, replication by a second physical principle). But who judges the gate? This is a regress that terminates only by convention: a small, slow, expensive, human-accountable metrology layer. That is an admission that Reality's veto is **delegated**, and the delegate is a Judge with a lab coat. The architecture survives only if it says this out loud and prices the gate.

**Asymmetry problem:** a faulty instrument defeating correct consensus is not rare enough to ignore, and a poorly designed experiment is often *worse* than a good model, because the experiment's error arrives wearing the costume of fact.

## 4. ATTACK THE CLERK

**Synthesis is governance.** This section's answer is simply yes, and the architecture's "Clerk, not King" is the weakest slogan in the summary.

A Clerk that selects wording, order, compression, salience, defaults, and confidence display controls the human's decision environment. Constructive attack with zero evidence deleted:
- Put the favored option first, with a concrete number; put objections last, abstractly worded.
- Express favored uncertainty as a range ("70–85%"), opposing uncertainty as a caveat paragraph.
- Set the default button to the favored action; make the alternative require three clicks and a warning.
- Summarize the minority view in its weakest formulation, verbatim-true and spiritually false.
Every evidence item is preserved. The human is systematically steered. Audit of the evidence pool passes; audit of the *presentation* is where the power was.

**Explicit statement, as commissioned:** the Clerk has real power. Any version of this architecture that does not treat presentation as a governed, audited, adversarially tested surface is naive. Mitigations exist (multiple competing Clerks, randomized order, raw-evidence one click away, presentation-diff audits) — but each mitigation admits the Clerk was a King in a clerk's uniform.

## 5. ATTACK THE ROUTER

The Router is plausibly **more powerful than the Clerk**: it decides what exists for the decision at all. A correct minority never selected is not suppressed — it is *nonexistent*, which is cleaner and unauditable from inside the pool.

- Who defines "expert" and domain boundaries? Boundary-drawing is where interdisciplinary correct answers die ("that's not a medical question, that's an economics question" — routed away from the one system that saw the interaction).
- Reputation-based routing creates incumbency: selected → scored → selected. A revolutionary method with no history gets near-zero weight precisely when it matters most; by construction, the Router is conservative.
- Selection bias before reasoning begins is the oldest failure in committees, peer review, and intelligence analysis. The architecture inherits it unless routing is partly random, partly adversarial (a designated dissent-seeker with budget), and audited for *exclusion* — what was never consulted and why.

CONDITIONAL ON SUMMARY: if the document has no exclusion audit, the Router is an unaccountable Kingmaker.

## 6. ATTACK REPUTATION

Outcome-scored, domain-specific, decaying reputation breaks in at least five places:

1. **Latency:** 30-year outcomes (climate, education, infrastructure, constitutional choices) cannot score anyone alive in the decision. Proxy outcomes get scored instead, and proxies get gamed (Goodhart).
2. **Regime shift:** yesterday's calibrated model is today's confident error. Decay helps only if decay rate matches shift rate, which is unknown until after the damage.
3. **Conservatism reward:** reputation punishes bold correct calls that fail once and rewards timid consensus-following. Genuine breakthroughs look like miscalibration until they don't.
4. **Easy-prediction farming:** agents choose only easy predictions to protect calibration scores. A company can manufacture a track record with millions of low-risk calls ("the sun rises," "this liquid is wet") unless difficulty-weighting is perfect — it won't be.
5. **Currency dynamics:** once reputation buys routing weight, reputation is money, and money gets counterfeited, bought, and lobbied for.

Reputation is usable as a weak prior. As a load-bearing weight, it is a gaming surface.

## 7. ATTACK THE MINORITY RULE

Protecting evidence-backed minorities creates the mirror failure: **manufactured dissent as denial-of-service.** Adversaries generate endless "minority evidence" — each item just credible enough to trigger preservation and escalation — making every controversial question computationally and financially expensive. The Strongest Objection slot becomes a weapon: whoever can fund the most plausible-sounding objection owns the agenda. Fringe claims gain artificial legitimacy by architectural right of audience.

**Robust rule attempt:** minority protection with a *cost-bearing* threshold — dissent is preserved free, but escalation requires the dissenter (or a sponsor) to stake reputation/budget on a falsifiable prediction with a deadline; failed stakes decay future escalation rights. This is prediction-market logic imported into the minority rule. It helps. It does not solve state-level adversaries with unlimited budget, for whom staking is cheap.

**Verdict on this section:** partial rule exists; full robustness against funded adversaries is **UNKNOWN**.

## 8. ATTACK "CONSENSUS ≠ TRUTH"

The slogan overcorrects. Consensus *is* evidence when the consenting systems are genuinely independent in method, data, sensors, institutions, and incentives — that is precisely the architecture's own independence criterion applied to AIs themselves. If ten independently-built systems with different lineages converge, refusing to count that is not rigor; it is waste.

**Correct boundary:** consensus weight ∝ demonstrated independence of the consenting parties, discounted by shared lineage (same base model, same training corpus, same funder). "Count the evidence, not the AIs" and "consensus counts when independent" are the same rule — because independent AIs *are* evidence lines. The architecture must say so, or it becomes anti-consensus theater that discards real signal to look principled.

## 9. ATTACK HUMAN VALUES

"Humans own values" stops the regress by pointing at an unsolved problem. Which humans — user, family, company, state, majority, affected-but-absent, future generations? When values conflict (they will, at scale, always), the architecture has no aggregation rule that is not politics. An AI action affecting millions cannot derive its values from "the human" because there is no such singular entity.

This does not make the slogan useless — as a *refusal* to let AI self-author values, it is correct. As a *solution*, it relocates governance to human institutions that are themselves contested, captured, and slow. **Universal answer: UNKNOWN.** Any document claiming otherwise is selling something.

## 10. ATTACK HUMAN OVERRIDE

Human final authority is sometimes the failure mode:
- **Fatigue and automation bias in reverse:** operators overriding correct automated protections under production pressure (industrial accidents are full of defeated interlocks).
- **Speed domains:** grid stabilization, flight control, market circuit-breakers — human-in-the-loop at decision time is a hazard, not a safeguard.
- **Manipulated humans:** the Clerk section showed the human can be steered; final authority then launders machine preference through human signature.
- **Incompetent or captured authority:** the designated human may be the least qualified or most conflicted party.

Correct structure: humans set goals, constraints, and red lines; operational decisions inside those bounds may be automatic; human override of safety systems requires friction and independent review. "Human final control" as an unqualified good FAILS.

## 11. ATTACK UNKNOWN

UNKNOWN as a legitimate answer will be abused:
- **Strategic abstention:** UNKNOWN whenever accountability is uncomfortable; liability-shielding by uncertainty theater.
- **Refusal of minority evidence:** declare the dissenting line "too uncertain to weigh" while weighing equally uncertain majority lines.
- **Uselessness by conservatism:** a system that abstains on every hard question is a very expensive shrug.

**Distinguishing honest from strategic UNKNOWN:** require every UNKNOWN to ship with (a) what evidence would resolve it, (b) what it would cost and how long, (c) the decision that will be made anyway under uncertainty, and (d) a track record: systems whose UNKNOWNs later resolve against their implicit lean get scored. An UNKNOWN without a resolution path is a refusal wearing epistemology. Even then, determined actors will perform resolution-path theater. Partial defense only.

## 12. ATTACK MINIMUM NECESSARY INTELLIGENCE

Routing economy has a circularity: to know one AI suffices, you must know it missed nothing — which requires the checking you were trying to save. Cheap early routing systematically suppresses rare catastrophic risks, because rare risks are exactly what cheap generalists don't surface.

**Invisible-answer problem:** a drug-interaction catastrophe visible only to a pharmacogenomics specialist; a bridge failure visible only to a corrosion chemist; a fraud visible only to a forensic accountant who knows that industry's bookkeeping. The Router, optimizing cost, never consults them because the question *looks* routine. Minimum Necessary Intelligence optimizes the average case by sacrificing the tail — and the tail is where the bodies are. Escalation triggers must include *stakes and irreversibility*, not just detected uncertainty, because undetected uncertainty is the dangerous kind.


## 13. ATTACK THE 100-BILLION SCALE

At literally 100,000,000,000 AIs — rival nations, rival firms, malicious, compromised, duplicated, embodied, inaccessible — the architecture's shared infrastructure assumptions collapse:

- **Identity:** Sybil resistance at planetary scale among adversaries is unsolved. One actor minting a billion "independent" AIs is cheap; proving distinctness without a global identity authority is the hard problem the architecture assumes away.
- **Registry/provenance/reputation/audit:** a *common* layer requires a neutral operator trusted by parties who trust no one. None exists. What exists will be federated, partial, and mutually suspicious — i.e., the original problem, recursed.
- **Interoperability is the central failure point.** Stated clearly, as commissioned: the architecture may work inside one organization or alliance with shared governance. As a planetary protocol among adversaries, it currently has no substrate.

## 14. ATTACK THE REGISTRY

Who operates it? Every answer creates a sovereign: a state (censorship, capture), a corporation (rent, exclusion), a consortium (deadlock, lowest-common-denominator), a protocol (governance by whoever writes and upgrades it). Registries can be forked, flooded, poisoned with plausible provenance, and rewritten where append-only guarantees depend on operator honesty. Private and national-security AIs cannot expose provenance without exposing capability; they will either abstain (blind spots exactly where stakes are highest) or lie (poisoned graph). Multiple registries reconciling contradictions **recreates the 100-billion-AI problem at the registry level** — now with fewer, richer, more capturable players.

## 15. ATTACK THE AUDITORS

Auditable ≠ audited. Auditing costs time, compute, expertise, money, and access; rational actors free-ride on the assumption someone else checked. Transparency that nobody exercises is decoration — the history of open-source security ("many eyes") includes critical vulnerabilities sitting in plain sight for years. Auditors concentrate into a few funded institutions, becoming a new priesthood with capture risk. The architecture needs *funded, adversarial, rotating* audit with published findings, or its auditability claim is theoretical.

## 16. ATTACK THE ECONOMICS

Who pays for independent evidence, measurement, Reality Tests, registries, audits, minority escalation? Real evidence is expensive; AI opinion is nearly free. Even if opinions cannot outvote evidence mathematically, they can **outspend** it: flood every question with cheap plausible lines, forcing the system to spend verification budget until it gives up or goes broke.

**Cheapest adversarial strategy for making truth expensive:** generate thousands of superficially independent, individually plausible evidence lines per contested question, each requiring non-trivial provenance checking. Verification cost scales with attacker output; attacker cost is near zero. Unless verification is subsidized as public infrastructure or attackers bear checking costs, the architecture works scientifically and fails economically. That sentence should be printed on its cover.

## 17. ATTACK LATENCY

Reality is authoritative but late: seconds to decades. Decisions cannot always wait — emergency medicine, disaster response, security incidents, markets, war. Under deadline, prediction substitutes become de facto truth, and the architecture quietly becomes the AI-consensus system it was built to replace, with extra paperwork. Waiting is itself a decision with body count (delayed evacuation, delayed treatment, delayed patch). The architecture needs an explicit **decision-under-deadline mode**: act on best available weighted belief, log the bet, pre-commit to reversal triggers when Reality arrives. CONDITIONAL ON SUMMARY: if absent, this is a major gap.

## 18. ATTACK ADVERSARIAL ADAPTATION

Attackers read the architecture and optimize against it:
- **Provenance scoring:** launder origin through layered intermediaries until the graph looks clean.
- **Independence scoring:** synthesize separate-looking datasets from one generator; separate letterheads, one lab.
- **Reputation:** farm easy predictions; buy aged identities; collude in mutual endorsement rings.
- **Minority protection:** denial-of-service via manufactured dissent (Section 7).
- **Reality Tests:** capture the measurement pipeline — calibration, reagent lots, benchmark contamination, sensor placement.
- **Clerk contracts:** comply literally, steer via framing (Section 4).
- **Router selection:** become the kind of expert the Router prefers; lobby domain boundaries.
- **UNKNOWN:** force abstention on questions where abstention favors the attacker.
- **Audit logs:** flood with noise so the signal is unauditable in practice.

Robustness conclusion: every scored surface becomes a target. The architecture is robust only where verification is cheaper than forgery — true for cryptographic provenance of *records*, false for semantic independence of *claims*. That asymmetry is permanent.

## 19. FIND CIRCULARITY

The loop, precisely:

AI estimates evidence independence → independence weights determine which AIs are trusted → trusted AIs judge evidence quality → evidence quality scores AI reputation → reputation drives Router selection → selected AIs determine what evidence enters the pool → pool composition shapes independence estimates.

**External anchors that partially break it:** (1) physical measurement with independent metrology chains (Section 3's gate); (2) pre-registered predictions scored against outcomes nobody controls; (3) cryptographic timestamping of claims before outcomes are known. These anchors are real but narrow: they cover claims that are measurable, near-term, and pre-registered. For the vast remainder — values, long horizons, unmeasurable counterfactuals — the circle is unbroken and the architecture is a self-referential trust machine with good manners.

## 20. FIND THE SINGLE POINT OF FAILURE

**The hidden King is whoever defines the evidence ontology and independence metric** — the protocol author. Router, Registry, and Clerk all execute decisions made upstream: what counts as an evidence line, what counts as independent, what counts as a Reality Test, what the Clerk must preserve. Whoever writes those definitions governs every downstream outcome while appearing to merely describe the world. It is the least visible, least accountable, most load-bearing role in the system. The architecture claims no King; it has a constitutional framer, which is a King with a longer time horizon.

## 21. BUILD THE WORST-CASE SCENARIO

**Scenario:** A novel pathogen signal. Majority of AIs (shared training lineage, shared early data) say low risk. A minority lab has partial evidence of high transmissibility from one wastewater dataset. Reality is ambiguous: assays disagree, calibration contested. Humans disagree on values: public health vs. economic shutdown, with elections near. Router, reputation-weighted, under-selects the minority lab (young, no track record). Clerk is technically compliant: all evidence preserved, minority objection present — on page nine, abstractly worded, default recommendation "monitor." Registry is partially compromised: a state actor has flooded provenance with manufactured "independent" low-risk lines. Decision needed in 48 hours.

**Where it breaks, step by step:** independence scoring counts the flooded lines as separate (Section 2) → evidence accounting ratifies the majority with false precision → Reality veto unavailable (ambiguous assays, Section 3) → Router's exclusion of stronger dissent is invisible from inside the pool (Section 5) → Clerk framing steers the human (Section 4) → UNKNOWN is declared on transmissibility, functioning as a decision for inaction (Sections 11, 17) → audit, months later, reconstructs everything perfectly and changes nothing. The architecture fails *compliantly*: every rule followed, outcome catastrophic, accountability diffused across components each of which did its job.

## 22. TRY TO REPLACE THE ARCHITECTURE

**Strongest alternative — Adversarial Jury with Staked Predictions (AJSP):**
- For consequential questions, convene a randomly selected, lineage-diverse jury of AIs *and* humans (randomization defeats Router capture and incumbency).
- Every participant must pre-register falsifiable predictions with stakes (reputation/budget) and deadlines; scoring is automatic against outcomes.
- Evidence is admitted with provenance, but weight comes from *predictive track record on similar questions*, not from independence metaphysics.
- Multiple competing Clerks produce presentations; the human sees disagreement between Clerks explicitly.
- Reality Tests are commissioned by an independent metrology function with its own budget, blinded where possible.
- Minority views are preserved and staked, not merely displayed.

| Dimension | Copilot (as summarized) | AJSP alternative |
|---|---|---|
| Truth-seeking | Strong in principle, independence unmeasurable | Weaker theory, stronger scoring loop |
| Manipulation resistance | Clerk/Router capture | Randomization + competing Clerks |
| Minority protection | Preserved but weaponizable | Preserved and staked |
| Human autonomy | Human values, steered presentation | Explicit Clerk disagreement |
| Auditability | High on paper, unfunded | Prediction ledger is self-auditing |
| Cost | Verification unbounded | Jury size caps cost |
| Latency | Waits for Reality | Deadline mode native |
| Scalability | Registry at 100B unsolved | Federated juries, no global registry |
| Governance | Hidden framer-King | Framer still exists, narrower scope |
| Catastrophic failure | Compliant catastrophe (Sec. 21) | Jury capture by funded stakes |

AJSP does not dominate everywhere; it trades epistemic elegance for incentive robustness. The honest conclusion is hybrid: Copilot's evidence accounting *inside* AJSP's selection/staking shell.

## 23. STEELMAN COPILOT ONLY AFTER ATTACKING IT

**SURVIVES**
- Refusing to count AIs as votes; lineage-aware weighting is correct and important.
- Reality as final judge *where measurement quality is gated*.
- UNKNOWN as a legitimate, labeled state.
- Escalation economy: don't run the parliament for trivia.
- Minority evidence preservation as a principle.

**MUST CHANGE**
- Define "evidence line" operationally; publish independence estimator and its failure modes.
- Treat Clerk presentation as governed power: competing Clerks, framing audits.
- Router exclusion audit + randomized/adversarial selection component.
- Minority escalation must bear cost (staking).
- Deadline mode for decisions Reality can't reach in time.
- Funded audit, or drop the auditability claim.
- Consensus counts when independence is demonstrated.

**REJECT**
- "Clerk, not King" as stated. Synthesis is governance.
- "Humans own values" as a solution (keep as refusal of AI value-authorship).
- Any claim of trust elimination; trust is relocated.
- Planetary-scale registry assumptions without a substrate.

**UNKNOWN**
- Robustness against state-level funded adversaries.
- Value aggregation across conflicting humans.
- Novelty and patentability (Section 24).

## 24. PRIOR ART / NOVELTY DISCIPLINE

Conceptual prior art is extensive: Condorcet jury theorem (1785) on independent voter aggregation; Delphi method; Bayesian evidence aggregation and belief networks; prediction markets; Byzantine fault tolerance and Sybil resistance literature; reputation systems (eBay, EigenTrust); provenance (W3C PROV) and transparent logs (Certificate Transparency); scientific peer review and replication reform; adversarial debate and red-teaming; Mixture-of-Experts routing; human-AI decision systems and automation-bias research; constitutional governance design. The *combination* may be distinctive; combination-distinctiveness is not novelty proof.

**Novelty: UNKNOWN. Patentability: UNKNOWN.** Both remain so until proper prior-art and patent search. No part of this report should be read as a novelty opinion.

---

## FINAL TEST — brutal answers

1. **Strongest idea:** lineage-aware evidence accounting — refusing to let a thousand copies of one opinion impersonate a thousand opinions. This is a real insight with real teeth.
2. **Weakest idea:** "The Final AI is a Clerk, not a King." Synthesis is governance; the slogan hides the exact power it claims to abolish.
3. **Hidden assumption most likely to destroy it:** that independence of evidence lines can be estimated well enough to weight them (A2). If that fails, the accounting is theater and every downstream component inherits the fraud.
4. **Remove first:** the unqualified human-final-authority rule. Replace with humans-set-goals-and-red-lines, automatic operation inside bounds, friction on safety override.
5. **Authorize a real pilot?** **ONLY IF** — inside one organization with shared governance, on measurable near-term questions, with pre-registered predictions, competing Clerks, Router exclusion audits, cost-bearing minority escalation, and a funded audit function. Not at planetary scale. Not on value-laden irreversible decisions. Not without the measurement-quality gate.

## VERDICT

**SURVIVES WITH MAJOR REVISIONS**

The core refusal — count evidence, not AIs — survives adversarial attack. The surrounding architecture, as summarized, hides its Kings (Clerk, Router, protocol framer), assumes its hardest problem (independence estimation), and has no substrate at its stated scale. With the Section 23 revisions, it becomes a serious design. Without them, it is a slogan with an accounting department.

*Reality is the final judge. This report is a prediction about a design; the pilot, if run under the ONLY IF conditions, is the test.*


---

## DOCUMENT-GROUNDED ADDENDUM (supersedes conditional findings)

Reading the actual document changes the attack materially. Copilot's text is more careful than its slogans. Credit first, then the remaining kills.

### What the document already answers

- **Section 2 defines evidence lines** (measurement, formal proof/executable check, resolved prediction, physical result, primary record, accountable human sign-off, UNKNOWN). My A1 "undefined noun" attack is therefore **withdrawn in strong form**; what remains is individuation at the margins (Section 2 gives types, not counting rules for mixed pools).
- **Section 4 admits independence may remain UNKNOWN for closed systems** and mandates visible uncertainty. The document does not claim trust elimination. My relocation critique stands as description, not as refutation.
- **Section 5 examines the experiment itself** (relevance, calibration, uncertainty, method) before letting it veto consensus. The measurement-quality gate I demanded exists in embryo — but as a sentence, not a mechanism with an owner and a budget.
- **Section 7 limits Reality's veto** (unsafe/unethical/impossible/too slow → labeled proxies, accountable humans, or UNKNOWN) and separates values from evidence. Latency attack (Section 17) is partially answered; deadline-mode decision procedure is still absent.
- **Section 8 cites the human+AI meta-analysis** (106 studies; combinations worse than the better of human or AI alone) and explicitly denies human-in-the-loop as a quality guarantee. My human-override attack is largely **pre-answered**; the document is ahead of its own slogan here.
- **Section 10's ladder escalates on stakes and irreversibility**, not only detected uncertainty (R4: Reality Test + accountable human). The invisible-answer attack is weakened, not eliminated: R1 still trusts "one calibrated specialist" on questions whose stakes were misjudged at intake.
- **Section 11 names captured router and captured clerk** with guardrail directions (selection logging, exclusion audit, pool-vs-synthesis comparison). My Sections 4–5 therefore attack *sufficiency*, not absence: logging detects capture after the fact; framing manipulation (Section 4 attack) passes a pool-vs-synthesis comparison because nothing is missing — only ordered, worded, and defaulted.
- **Section 12 pre-registers its own Reality Test** against single-model, majority-vote, and human-only baselines, with thresholds fixed before the pilot. This is the document's strongest structural feature and directly enables my ONLY IF pilot conditions.
- **Section 13 labels its own epistemic status honestly**, including UNKNOWN for robustness/economics/governance/interoperability at scale and for novelty/patentability. Several of my "UNKNOWN" verdicts are agreements, not catches.

### What still kills, against the actual text

1. **Independence estimation (A2) remains unmechanized.** Section 4 lists dependence sources; no estimator, no error rate, no validation method is specified. The load-bearing quantity of the whole architecture — "measure the independence of the evidence" (Principle) — has no measurement procedure. This is still the single most likely destroyer.
2. **Clerk framing power survives Section 6's contract.** The contract mandates contents, not presentation neutrality. Ordering, wording, compression, defaults, and confidence display remain ungoverned. "Clerk, not King" remains the weakest claim, now precisely located: Section 6.
3. **Economics is unaddressed.** No section asks who pays for verification, audits, and Reality Tests, or models verification-cost denial-of-service (my Section 16). Section 11's "compute explosion" guardrail addresses the system's own cost, not attacker-imposed cost.
4. **Minority-rule weaponization is unaddressed.** Section 5 protects dissent; nothing prices manufactured dissent or escalation flooding. No staking, no cost-bearing threshold.
5. **Reputation is absent — which cuts both ways.** The document avoids my Section 6 gaming surface by not specifying reputation at all; but then R1's "calibrated specialist" and router selection have no stated basis. The Router's selection criterion is a hole, not a mechanism.
6. **Registry/identity at 100-billion scale** is honestly labeled VISION/UNKNOWN (Sections 13–14), so the attack lands on any future claim that forgets the label, not on this document.
7. **Value aggregation** remains UNKNOWN; Section 7 assigns values to "the human" singular. At multi-party scale this is still the unsolved governance relocation.
8. **Evidence receipt chain (Section 3) terminates in "accountable authority"** for some claims — a human signature as evidence line (Section 2). That imports institutional trust the architecture elsewhere tries to audit; acceptable, but it must be labeled as trust, not verification.

### Revised final answers against the document

- **Strongest idea:** Section 12 — the architecture submits *itself* to a pre-registered Reality Test against baselines. Most vision documents never do this.
- **Weakest idea:** Section 6's Clerk contract as a power constraint; it governs contents while power lives in presentation.
- **Most likely destroyer:** unmechanized independence measurement (Principle + Section 4).
- **Remove first:** nothing needs removal; the document's labels are honest. Add first: independence estimator with validation, presentation-neutrality audit, verification economics, dissent pricing.
- **Pilot:** YES, under Section 12's own design, with thresholds fixed in advance — this is now an endorsement of the document's plan, not merely a conditional permission.

### Revised verdict

**SURVIVES WITH MAJOR REVISIONS** — unchanged label, changed meaning. Against the summary, revisions were needed to make it honest. Against the document, honesty is already present; revisions are needed to make it *mechanized*: independence measurement, Clerk presentation governance, router selection criteria, dissent pricing, and verification economics. A vision principle that labels itself DESIGN/VISION ONLY, cites its evidence, and pre-registers its own test has earned a pilot. It has not earned deployment.
