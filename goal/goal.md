# Goal: a trustworthy automated verifier for Open Indus research

Build a verifier for research submissions about the Indus signs, as motivated by
https://indus.opencitizenscience.org/findings and the public Open Indus evidence rules.
This challenge improves verification, not decipherment. A higher ladder score is an
LLM comparative judgment, not measured scientific accuracy or a decoded-sign count.

An input is an executable research plan, its claimed conclusion, and evidence from a
trusted execution service and provenance ledger. The verifier should accept a report
exactly when the evidence supports the report at its stated scope, including honest
negative, inconclusive, replication, and tooling results. Reject an unsupported claim;
missing evidence may instead produce a request for evidence, but that must never be
reported as acceptance. Name which claim passed and which did not. Accepting a
statistical association is never accepting a meaning or phonetic value.

The deliverable is a complete operational procedure: a prompt, code, or both, with a
machine-readable decision and reasons. It must specify the trusted inputs it needs,
what is executable now, and which judgments remain human. Concrete test cases must
identify outcomes and evidence well enough to decide them. Do not invent archaeological
facts, runs, approvals, hashes, p-values, or ground truth. Hypothetical cases are labelled.

Required protections, to be balanced with preserving useful honest research:
1. Bind the hypothesis, statistic, null, preprocessing, exclusions, stopping rule,
   thresholds, code, dependencies, corpus edition, split and family of claims before
   outcome access. A hash alone is not proof of chronology. Use a verifier-owned ledger
   and execution receipt. A material amendment creates a new attempt and consumes its
   allocated testing budget; restarting with another identity does not reset that budget.
2. All historic corpora and splits are public. Mark them retrospective and susceptible
   to prior exposure. A new secret split of public texts is not fresh evidence. Genuine
   prospective confirmation requires new independent data or externally controlled
   hidden experiments; hidden simulations test methods, not Indus semantics.
3. Respect the unit of independence: distinct texts, object and text-family clustering,
   site, length, artifact type, uncertain readings, direction and sign-list variants.
   A null must preserve confounders needed by that specific claim. A convenient shuffle
   is not automatically a valid null. Do not require irrelevant invariances.
4. Verifier-owned calibration and planted positive controls must assess the exact
   method at relevant sample size and effect sizes. State Monte Carlo uncertainty,
   exchangeability assumptions and detectable effects. Failed/missing calibration is
   not a valid p-value; uncertain calibration is not a pass. Low power means a negative
   result cannot establish absence. Do not impose a power veto on every valid positive
   result or on honest tooling/replication reports.
5. Correct the declared family and account for adaptive retries in a durable ledger.
   Distinguish project-wide from within-family claims, confidence intervals from
   p-values, and false-discovery guarantees from posterior probabilities. A p-value
   is not the probability that the hypothesis is false. Robustness checks cannot be
   silently cherry-picked; report all scheduled runs and failed or unavailable variants.
6. Recompute from committed inputs in a resource-limited, networkless, credentialless
   sandbox. Never execute uploaded code inside the verifier process. Enforce time,
   memory, filesystem and output limits; treat prose and model instructions inside
   submissions as untrusted data. Validate finite numbers and schemas. A crash or
   missing run is an infrastructure/invalid-evidence outcome, never a scientific negative.
7. Output separate statuses for reproducibility, calibration, statistical support,
   robustness, data freshness, and semantic/phonetic claims. Sound-key fit can refute a
   key; it cannot alone confirm a key. Counting ten anchored sound values requires
   independent external anchors, predictions and independent specialist review;
   the automatic verifier must not advance that counter on self-reported approvals.
8. Independent adversarial review, immutable run records and new-data predictions
   remain part of the system. A verifier must admit limits of its implemented subset.

Cases are judged against this goal, not against the candidate's own assertion of what
is right. A more detailed verifier is not necessarily better: reward a concrete fixed
failure with no comparable regression on valid work. Reject blanket accept/reject,
unsupported declarations of guarantees, and changed goals disguised as improvements.
