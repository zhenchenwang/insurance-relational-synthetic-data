# Insurance Operational Synthesis Challenge

## Generating linked tables is not the same as generating a valid insurance business

Many synthetic data platforms now claim to support relational, linked or multi-table data.

In practice, this often means that they can:

- generate several related tables;
- preserve primary and foreign key references;
- approximate parent-child cardinalities;
- reproduce selected column distributions;
- maintain basic referential integrity;
- train models across a declared schema.

These capabilities are useful.

They are not sufficient for an operational insurance system.

An insurance database is not simply a collection of connected tables. It is a time-dependent network of contracts, parties, roles, product versions, underwriting decisions, payments, claims, financial balances, process states and auditable events.

A generated database may contain no broken foreign keys and still describe an impossible insurance portfolio.

This repository defines a deliberately reduced—but operationally demanding—insurance synthesis challenge.

It contains no production data and does not reproduce any specific commercial insurance platform. The domain model is synthetic, implementation-neutral and intentionally incomplete.

The entities, relationships, rule identifiers, volumes and lifecycle examples in this document are independently constructed abstractions. They do not correspond to the schema, configuration or processing logic of any existing insurance platform.

Its purpose is to establish what relational synthetic data must mean when applied to a serious insurance environment.

---

## The central question

Can a synthetic data system generate a connected insurance portfolio while preserving all of the following simultaneously?

- structural integrity;
- relational integrity;
- temporal consistency;
- valid party and policy roles;
- product and policy-version compatibility;
- underwriting decision logic;
- premium and payment reconciliation;
- mandate and payer validity;
- claim eligibility;
- claim financial limits;
- lifecycle state transitions;
- event ordering;
- historical traceability;
- portfolio-level statistical behaviour;
- evidence explaining why the generated state is valid.

The difficult part is not generating each table.

The difficult part is ensuring that the complete database still describes a business that could have existed.

---

## Indicative benchmark scale

The reduced reference model is designed to be complex enough to expose the limits of superficial relational synthesis without recreating an entire policy administration platform.

The figures below describe an illustrative challenge scale, not any source system.

| Dimension | Target complexity |
|---|---:|
| Core relational tables | 25–35 |
| Explicit relationships | 45–60 |
| Many-to-many relationships | 5–8 |
| Self-referencing relationships | 2–4 |
| Versioned entities | 4–7 |
| Temporal relationships | 20+ |
| Lifecycle states | 30+ |
| Cross-table business contracts | 100+ |
| High-volume transaction and event rows | 500,000+ |

The model spans six connected business areas:

1. parties and roles;
2. products and policies;
3. quotations and underwriting;
4. premiums and payments;
5. claims and benefits;
6. processes, events and audit history.

The exact implementation is intentionally not published.

The challenge is defined by the business behaviour that must be preserved, not by one preferred database schema.

---

# 1. Parties are not customers

A simplified synthetic dataset often represents a policy using direct identifier columns such as:

```text
policyholder_id
insured_person_id
beneficiary_id
payer_id
```

Operational insurance systems usually require a more flexible party-role model.

A single person or organisation may act as:

- applicant;
- policyholder;
- life assured;
- premium payer;
- beneficiary;
- claimant;
- adviser;
- trustee;
- agent;
- authorised representative;
- employer;
- servicing party.

These roles may overlap, change over time, apply to different policies, begin and end on different dates, be valid only for particular events, and depend on product, policy state or contractual context.

A synthetic system must therefore preserve more than identifiers. It must preserve the meaning, scope and validity period of each relationship.

A database can pass referential integrity checks while failing every operational question attached to those relationships.

---

# 2. Insurance contracts are versioned

Insurance records cannot always be treated as mutable rows representing only the latest state.

Products, policies, benefits, premiums, addresses and party relationships may all be versioned.

A reduced model may include concepts such as:

```text
Product
ProductVersion
Policy
PolicyVersion
Coverage
Benefit
PolicyRole
AddressHistory
PremiumBasis
```

A valid generated portfolio must preserve rules such as:

- a policy must reference a product version available on its issue date;
- policy versions must not overlap;
- an alteration must not erase the previous contractual state;
- benefits must be valid for the selected product version;
- coverage changes must take effect in the correct policy period;
- historical claims must be assessed against the coverage that existed at the event date;
- historical premium calculations must remain consistent with the version then in force.

Generating plausible values independently in these tables is not enough. The versions must form a coherent contractual history.

---

# 3. Underwriting is a decision process

A quotation is not a policy. An application is not guaranteed to become a policy. An underwriting result is not an isolated categorical value.

A reduced underwriting domain may contain:

```text
Quote
Application
ApplicationAnswer
RiskAssessment
UnderwritingCase
UnderwritingDecision
Loading
Exclusion
Requirement
MedicalEvidence
```

A valid synthetic portfolio must preserve relationships between applicant characteristics, product eligibility, risk, evidence, referrals, decisions, loadings, exclusions, policy terms and eventual policy status.

Examples of invalid outcomes include:

```text
Underwriting decision: Declined
Policy status: Active
```

```text
Application submitted: 12 March
Underwriting decision: 8 March
```

```text
Medical evidence requested
Decision completed before evidence received
```

These records may be statistically plausible at column level. They are operationally impossible.

---

# 4. Premiums are financial histories

A premium is not simply a numeric column on a policy.

Insurance payment data can involve:

```text
PremiumSchedule
PremiumTransaction
PaymentMethod
DirectDebitMandate
PaymentAttempt
PaymentRejection
Refund
Arrears
WriteOff
Adjustment
ReinstatementPayment
```

The synthetic data system may need to preserve expected schedules, collection frequency, successful and rejected attempts, retries, mandate validity, payer responsibility, arrears progression, lapse, reinstatement, refunds, alterations, write-offs and reconciliation.

The challenge is not to generate realistic individual payment amounts. The challenge is to generate a complete payment history that reconciles.

---

# 5. Claims depend on historical coverage

Claims synthesis exposes the limits of superficial relational generation.

A reduced claims domain may include:

```text
Claim
Claimant
ClaimEvent
ClaimAssessment
ClaimDecision
ClaimReserve
ClaimPayment
ClaimDocument
ClaimRole
ClaimStatusHistory
```

A valid generated claim must be compatible with the insured party, claimant role, applicable policy version, coverage in force, event date, benefit definition, exclusions, policy status, underwriting terms, authorised amount, prior payments, reserves and beneficiary history.

A claim row with a valid `policy_id` is not necessarily a valid claim.

---

# 6. States cannot appear without histories

Operational systems frequently maintain both a current status and an event history explaining how that status was reached.

A synthetic record should not simply be assigned:

```text
PolicyStatus = LAPSED
```

It should contain a valid path such as:

```text
APPLICATION_SUBMITTED
UNDERWRITING_ACCEPTED
POLICY_ISSUED
POLICY_ACTIVE
PAYMENT_REJECTED
PAYMENT_RETRY_FAILED
POLICY_IN_ARREARS
LAPSE_NOTICE_ISSUED
POLICY_LAPSED
```

A generated current state is only credible when its history supports it.

---

# 7. Time is a cross-table constraint

Date generation is often evaluated one column at a time. Insurance timelines cross multiple tables.

```text
product release
    ≤ quotation
    ≤ application
    ≤ underwriting decision
    ≤ policy issue
    ≤ policy commencement
```

```text
coverage commencement
    ≤ insured event
    ≤ claim notification
    ≤ claim assessment
    ≤ claim decision
    ≤ claim payment
```

Real processes also contain optional stages, reopened cases, backdated alterations, cooling-off periods, grace periods, reinstatements, delayed notifications, corrections and overlapping administrative and contractual dates.

Temporal validity therefore depends on business context, not global timestamp sorting.

---

# 8. Relationships are conditional

In operational systems, the existence of one record may depend on the state of another.

```text
PaymentRejection
only if PaymentAttempt.status = REJECTED
```

```text
Loading
only if underwriting terms are non-standard
```

```text
ClaimPayment
only if ClaimDecision permits payment
```

These are conditional existence rules, not ordinary foreign-key constraints.

---

# 9. Aggregate constraints matter

Many important insurance rules operate across groups of transactions, versions or events.

```text
expected premium
=
collected premium
+ outstanding premium
+ written-off premium
- refunded premium
± authorised adjustments
```

```text
approved claim amount
≥ total claim payments
```

A record can look plausible in isolation while causing the portfolio to fail reconciliation.

---

# 10. Current state and historical state must agree

Operational databases often contain multiple representations of the same truth:

- current status;
- status history;
- process events;
- financial transactions;
- audit records;
- effective-dated versions;
- summary balances.

These representations must agree.

Generating each representation independently is likely to create contradiction.

---

# 11. Referential integrity is only the first gate

The challenge distinguishes several levels of relational quality.

## Level 1 — Structural validity

- correct tables and columns;
- valid data types;
- primary key uniqueness;
- non-broken foreign keys.

## Level 2 — Relational validity

- realistic parent-child counts;
- valid optional relationships;
- valid many-to-many combinations;
- preserved role and subtype patterns;
- valid self-referencing structures.

## Level 3 — Temporal validity

- valid effective periods;
- valid event ordering;
- non-overlapping versions;
- event-time relationship validity;
- consistent historical sequencing.

## Level 4 — Operational validity

- permitted lifecycle transitions;
- valid underwriting outcomes;
- payment and mandate logic;
- valid claim eligibility;
- contractually coherent policy histories;
- valid conditional record existence.

## Level 5 — Financial validity

- premium reconciliation;
- claim-payment limits;
- reserve consistency;
- refund and write-off logic;
- transaction-level and portfolio-level balancing.

## Level 6 — Statistical and analytical utility

- realistic incidence and frequency;
- realistic dependency patterns;
- preserved segmentation;
- realistic longitudinal behaviour;
- useful downstream model performance;
- controlled privacy risk.

## Level 7 — Evidential validity

- traceable rule evaluation;
- explainable failures;
- reproducible validation;
- distinction between inherited and generated defects;
- evidence that the final synthetic state is admissible.

A serious relational synthetic data service must address all seven levels.

Passing Level 1 does not imply that Levels 2–7 have been solved.

---

# Illustrative contract catalogue

The following examples are intentionally expressed as business contracts rather than implementation code.

## Temporal contracts

**INS-T001**  
A policy commencement date must not precede the availability date of its referenced product version.

**INS-T004**  
Policy versions belonging to the same policy must not have overlapping effective periods.

**INS-T009**  
An underwriting decision must not precede submission of the associated application.

**INS-T014**  
A claim event must fall within a period in which the claimed coverage was effective.

**INS-T021**  
A claim payment must not precede the corresponding claim decision unless explicitly classified as an interim payment.

## Role contracts

**INS-R002**  
Every policy must have at least one valid policyholder role at policy commencement.

**INS-R006**  
A beneficiary used to determine claim entitlement must hold a valid beneficiary role at the relevant contractual date.

**INS-R011**  
A direct-debit mandate must belong to a party authorised to pay premiums for the policy.

**INS-R015**  
A claimant must be the insured party, a valid beneficiary or another explicitly authorised party.

## Underwriting contracts

**INS-U003**  
A declined application must not create an active policy.

**INS-U008**  
A referred application must contain a review or decision event before policy issue.

**INS-U012**  
A non-standard underwriting decision requiring a loading must generate compatible policy terms.

**INS-U017**  
An exclusion applied during underwriting must reference a benefit or risk category supported by the selected product.

## Payment contracts

**INS-P004**  
A successful collection must reference a payment method valid on the collection date.

**INS-P009**  
A cancelled direct-debit mandate must not support later successful collections unless reinstated.

**INS-P013**  
A rejected payment attempt must not be classified as settled.

**INS-P021**  
The cumulative refunded amount must not exceed the cumulative collected amount without a documented adjustment.

**INS-P028**  
A policy classified as fully paid must reconcile with expected premium, collection, refund, write-off and adjustment records.

## Claim contracts

**INS-C003**  
A claim type must be supported by the coverage against which the claim is submitted.

**INS-C007**  
A declined claim must not have an ordinary approved claim payment.

**INS-C011**  
Cumulative claim payments must not exceed the currently authorised claim amount.

**INS-C017**  
A claim closed as paid must reconcile its decision, payment and outstanding reserve values.

**INS-C024**  
A reopened claim must have a previous closed state and a valid reopening event.

## Lifecycle contracts

**INS-L005**  
A lapsed policy must have a permitted preceding state and supporting lapse process.

**INS-L009**  
A cancelled policy must not return to active status without a reinstatement or reversal event.

**INS-L014**  
A closed claim cannot receive a new assessment without first being reopened.

**INS-L019**  
The current status stored on an entity must agree with its latest valid lifecycle event.

## Aggregate contracts

**INS-A003**  
The policy-level outstanding premium must reconcile with expected premium, collections, refunds, write-offs and authorised adjustments.

**INS-A008**  
Total claim payments must not exceed the authorised payable amount.

**INS-A012**  
The closing claim reserve must reconcile with opening reserve, reserve movements and payments.

---

# Deliberate failure scenarios

A credible system should detect deliberately introduced business failures such as:

1. a declined application producing an active policy;
2. a beneficiary becoming effective only after the insured event;
3. overlapping policy versions;
4. a successful payment using a cancelled mandate;
5. a policy remaining fully active after prolonged unreconciled arrears;
6. a claim against a benefit absent from the applicable policy version;
7. claim payments exceeding the approved amount;
8. an insured event occurring before coverage commencement;
9. a claim moving directly from notification to paid without a permitted decision;
10. a current entity status inconsistent with its event history;
11. an underwriting decision completed before required evidence was received;
12. a refund exceeding collected premium;
13. a reinstatement without a valid prior lapse or cancellation;
14. a claimant with no valid relationship to the policy;
15. a policy marked fully paid despite unresolved scheduled premiums;
16. a reserve balance inconsistent with its movement history;
17. an active role whose effective period has expired;
18. a premium transaction linked to the wrong payer;
19. a policy alteration using a product option unavailable at that date;
20. an ordinary claim payment recorded after a final decline.

These tests are not edge-case decoration.

They represent common failure modes when connected tables are generated without a domain-governed synthesis process.

---

# Expected evidence

A relational synthetic data provider should be able to produce evidence covering more than visual similarity or a foreign-key report.

| Evidence area | Example measure |
|---|---|
| Referential integrity | Valid and intentionally nullable foreign-key relationships |
| Relationship fidelity | Parent-child and role cardinality distributions |
| Temporal validity | Effective-date and event-order compliance |
| Lifecycle validity | Permitted transition compliance |
| Underwriting coherence | Application-risk-decision-policy consistency |
| Payment validity | Schedule, collection, rejection and arrears reconciliation |
| Claims validity | Eligibility, decision, reserve and payment consistency |
| Financial reconciliation | Entity and portfolio-level balancing |
| Statistical fidelity | Marginal and multivariate similarity |
| Longitudinal fidelity | Sequence, duration and recurrence similarity |
| Privacy evidence | Disclosure-risk and memorisation assessment |
| Traceability | Rule-level evidence for detected or repaired failures |
| Reproducibility | Repeatable generation and validation outcomes |

A single aggregate quality score is not sufficient.

---

# Questions for relational synthetic data providers

Before accepting a claim of relational synthesis, ask:

1. Do you generate related tables jointly, sequentially or independently?
2. How do you preserve relationships valid only during particular time periods?
3. How do you represent one party holding several roles across different contracts?
4. How do you prevent invalid lifecycle transitions?
5. How do you maintain historical versions without overlap or contradiction?
6. How do you reconcile premiums, payments, refunds, arrears and write-offs?
7. How do you ensure claims are compatible with historical coverage?
8. How do you enforce cross-table aggregate constraints?
9. Can your validation explain exactly why a generated record is invalid?
10. Can domain rules be reviewed independently of model implementation?
11. Can the same rules be executed against both real and synthetic data?
12. Can you demonstrate operational validity rather than only statistical similarity?
13. How do you distinguish an unusual record from an impossible record?
14. How do you prevent a repair in one table from invalidating another process?
15. What evidence shows an admissible operational history rather than merely linked records?

Answers such as “we preserve foreign keys”, “our model learns complex relationships” or “we support multi-table schemas” do not, by themselves, address these questions.

---

# What this challenge is not

This repository is not:

- a complete insurance administration platform;
- a reproduction of any existing commercial system;
- a public release of proprietary insurance schemas;
- a collection of production business rules;
- a benchmark optimised for one model;
- a claim that every insurer follows an identical process;
- a tutorial for building an insurance generator;
- an open implementation of the underlying synthesis architecture.

The point is not that every provider must use the same schema.

The point is that a serious relational synthesis system must be capable of representing and enforcing this class of complexity.

---

# The Architecture Is Not the Benchmark

This repository intentionally does not publish a reference generator.

That decision is not based solely on conventional source-code protection. It reflects a more fundamental distinction.

Most synthetic data systems treat generation as a modelling problem:

```text
source data
    → fitted model
    → synthetic records
```

Relational insurance synthesis exists in a different problem space.

The object being generated is no longer a collection of statistically similar records. It is a constrained, evolving and internally accountable representation of an operational system.

The target is therefore not merely data.

It is a valid business state space.

Within that state space:

- identities acquire meaning through roles;
- roles are valid only within contractual and temporal contexts;
- policies exist through successive versions;
- financial events alter future permissible states;
- claims are evaluated against historical—not merely current—coverage;
- lifecycle events determine which records may legitimately exist next;
- aggregate balances constrain individual transactions;
- apparently plausible records may be impossible within the wider system.

The central problem is no longer:

> Can a model reproduce the observed distribution?

It becomes:

> Can a new operational history be constructed without leaving the space of permitted business realities?

The relevant system exists across several interacting layers:

```text
observed data
    → structural interpretation
    → relationship qualification
    → temporal reconstruction
    → domain contract formation
    → constrained state generation
    → cross-entity reconciliation
    → lifecycle validation
    → evidence production
```

The intelligence lies not in any single stage, but in the controlled passage between them.

A relationship inferred statistically may not be valid operationally. A rule valid at row level may become invalid at portfolio level. A locally plausible repair may corrupt a downstream lifecycle. A statistically accurate event may be impossible at the time it occurs.

A generated state may satisfy every declared foreign key while violating the latent grammar of the business.

Relational synthesis therefore cannot be reduced to multi-table training, conditional sampling, foreign-key preservation, post-generation repair, schema-aware orchestration, graph generation or independent table synthesis followed by reconciliation.

Each may be a component. None is the complete system.

The deeper capability is the construction and navigation of a domain-specific possibility space: the set of states, histories and relationships that the business can legitimately permit.

Business rules are not merely validation checks applied after generation. They define the geometry of the generative space itself.

Temporal rules determine which histories are reachable. Role rules determine which relationships are meaningful. Lifecycle rules determine which transitions exist. Financial rules create conservation boundaries. Product and underwriting rules determine which contractual configurations are admissible.

The resulting synthetic database is therefore not simply sampled.

It is admitted into existence only when its connected state can be justified.

A small public generator would be misleading. It could demonstrate how to create linked rows while concealing the harder problem: how to determine whether the resulting world is internally possible.

It could reproduce surface mechanics while omitting:

- the derivation of executable domain knowledge;
- the distinction between observed patterns and permitted behaviour;
- the handling of incomplete, contradictory or historically contaminated source systems;
- the resolution of rules operating at different levels of granularity;
- the propagation of decisions across time and entity boundaries;
- the reconciliation of local generation with global validity;
- the preservation of uncertainty without permitting impossibility;
- the production of evidence explaining why a synthetic state should be trusted;
- the prevention of local corrections from causing system-level contradictions.

These are not implementation details around a synthetic data model.

They represent a different abstraction of synthetic data.

Under the conventional abstraction, the goal is to generate data that resembles a source.

Under the operational abstraction, the goal is to generate an alternative but admissible reality governed by the same structural, temporal and domain logic.

An insurance database is an encoded account of obligations, entitlements, decisions, risks and financial consequences over time.

To synthesise it credibly is to reconstruct the logic that allows those obligations and consequences to coexist.

This repository publishes the boundary of the problem. It exposes the classes of invariants that must survive, identifies the evidence a credible system must produce, and defines failure conditions that cannot be dismissed through statistical similarity.

The underlying synthesis architecture remains deliberately undisclosed.

Not because relational generation is secret.

Because relational generation is only the visible surface of the problem.

The deeper system concerns how a synthetic operational reality is represented, constrained, constructed, reconciled and justified.

That is the capability being evaluated here.

---

# Core position

> Relational integrity is necessary, but it is not operational validity.

> A database can contain perfectly valid foreign keys and still represent an impossible insurance business.

> Synthetic insurance data must preserve contracts, roles, time, state, money and history—not merely tables.

> Business rules are not only checks applied after generation. They define the space in which valid generation is allowed to occur.

> The objective is not merely to reproduce observed data. It is to construct an alternative but admissible operational reality.

---

# The challenge to the market

Many platforms can generate several linked datasets.

The harder question is whether they can:

- stop a declined application becoming an active policy;
- preserve the correct policy version at the date of a claim;
- verify that a claimant or beneficiary was valid at the insured event;
- maintain the payer-mandate-premium chain;
- reconcile expected and collected premiums;
- prevent payment after an invalid mandate;
- prevent claims exceeding authorised amounts;
- preserve complete lifecycle histories;
- reconcile reserves, payments and decisions;
- distinguish unusual behaviour from impossible behaviour;
- explain every detected business violation;
- demonstrate that the complete generated portfolio remains operationally admissible.

This is the difference between multi-table generation and operational relational synthesis.

## Ask your synthetic data provider to run this test.
