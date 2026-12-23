# Beyond the Training Envelope — Addendum 01

## The Developmental Governance Spine: Emergent Occupational Specialisation Through Ordinary Use

**Fractal Media Infrastructure (FMI) · Instance001**  
**24 December 2026 · Addendum 01 · v0.1**  
**Companion to Beyond the Training Envelope v0.1**  
**Architectural proposition and research framework**

### Abstract

The parent paper proposes a locally governed developmental lifecycle for deployed language models, distinguishing incremental knowledge acquisition from progressive capacity expansion. This addendum extends sections 5–10 of that proposition by outlining a Developmental Governance Spine: a host-managed mechanism that extracts pertinent candidate training material from authorised human–model undertakings, separates useful learning signals from operational noise, accumulates a curated corpus over time and periodically initiates bounded, validated model development. The objective is to enable a small generalist model to develop occupational depth as the user's activities evolve, without requiring a complete specialist curriculum or the model's eventual capacity to be specified at inception. Existing FMI governance, semantic dataset sorting and adaptation tooling provide architectural antecedents. Their integration and the effectiveness of the proposed lifecycle remain research questions.

### 1. Specialisation as a consequence of the journey

A user seeking a specialist language model may not yet know the full extent of their future requirements. Occupations, projects, interests and competencies evolve. A specialist corpus assembled at the beginning of an undertaking may therefore reflect a temporary description of the user's needs rather than their eventual requirements.

An alternative starting point is a small generalist model with sufficient foundational literacy to participate in ordinary work. As the user and model undertake projects together, they encounter terminology, methods, corrections, verified discoveries and recurring problems. Selected material from those encounters may become the basis of successive developmental increments.

The intended outcome is not merely a model that remembers its user's preferences, but a model that potentially develops competencies relevant to the user's changing activities.

**Rather than finding a model that fits what the user does, investigate developing a model that grows with what the user does.**

### 2. The Developmental Governance Spine

The proposed spine is a host-owned developmental subsystem analogous in governance philosophy to Chatty-Cog. It operates alongside ordinary work, not as an authority over that work. Its responsibility is to manage the transition from authorised operational evidence to candidate learning material and, eventually, validated model adaptations.

```text
Ordinary authorised undertakings
             |
       Eligibility gate
             |
    Candidate signal extraction
             |
   Semantic dataset sorting
             |
  Provenance / quality / privacy review
             |
     Accumulating candidate corpus
             |
     Approved frozen training batch
             |
      Isolated adaptation run
             |
       Independent evaluation
          /              \
    Reject / hold       Approve
         |                 |
   Preserve baseline    Promote derivative
                           |
                  Resume ordinary work
```

The host controls permissions, state transitions, resource budgets, artifact identities and promotion. Models may propose material or assist with classification, but cannot grant themselves training permissions, bypass validation or promote their own adaptations. A rejected or interrupted developmental cycle must leave the active model intact.

### 3. Extracting pertinent material from noise

Ordinary interaction records contain a mixture of useful evidence, repetition, provisional reasoning, irrelevant conversation, failed attempts, private information and unsupported assertions. The complete transcript is not a training dataset.

Candidate signals may include:

- Verified solutions to recurring occupational problems.
- Human corrections supported by appropriate evidence.
- Successful methods and their applicable conditions.
- Domain terminology and relationships grounded in reliable sources.
- Failed approaches paired with verified corrective outcomes.
- Transferable abstractions demonstrated across multiple undertakings.

The semantic dataset sorter machinery could assist with segmentation, classification, relevance weighting, deduplication, contradiction detection and corpus balancing. These are proposed responsibilities; their effectiveness and implementation compatibility require verification.

Extraction should preserve the conditions under which a lesson is valid. For example, a successful software repair should retain its relevant environment, observed failure, corrective action and verification evidence rather than convert a context-specific fix into an unconditional rule.

Frequency alone must not determine importance. Repeated mistakes are not positive examples, and a rare but consequential correction may deserve greater weight than hundreds of routine interactions. The model's own confident assertions are not independent evidence of correctness.

### 4. Developmental eligibility and consent

The spine must distinguish permission to access, retain, analyse and train upon information. These are separate permissions. A user may authorise assistance with a document without authorising its inclusion in a corpus.

Ordinary browsing, downloads outside the sandbox, protected ephemeral inputs, credentials and other excluded material must not enter the developmental pipeline. Source eligibility must be enforced by the host before candidate extraction, rather than relying on a model to discard sensitive content after exposure. Derived material inherits relevant source restrictions. Uncertain eligibility blocks collection.

The user may establish explicit standing policies for bounded categories of work, inspect and amend pending material, pause collection or revoke future eligibility. Batch review can reduce approval fatigue without eliminating meaningful consent. Training authorisation and promotion remain distinct from permission to collect candidates.

Source rights, model licenses and third-party confidentiality obligations also constrain eligibility. Local storage alone does not establish lawful or appropriate training use.

### 5. The accumulating developmental corpus

The corpus is a persistent, inspectable collection of candidate learning records, not an unbounded transcript archive. A record should minimally identify:

| Field | Purpose |
|---|---|
| Candidate ID and revision | Stable identity and amendment history |
| Authorised source reference | Traceable origin and permitted scope |
| Learning objective | What capability or knowledge the example targets |
| Candidate example | Curated input, expected output or other training representation |
| Evidence and conditions | Verification, applicability and uncertainty |
| Domain and relevance | Occupational classification and weighting |
| Permission status | Eligibility, restrictions and review decision |
| Conflict and duplication status | Relationship to existing material |
| Lifecycle state | Pending, quarantined, approved, rejected or consumed by a batch |

Candidate records should be revisable before inclusion in an immutable training manifest. Contradictory, stale or unsupported material should be quarantined or corrected rather than silently accumulated. Time-sensitive facts may be better served by retrieval with provenance than parameter adaptation.

The corpus should preserve foundational competencies through appropriately licensed, representative retention or replay material where feasible. The most recent occupation must not automatically erase earlier competencies or general literacy.

### 6. Periodic application rather than continuous weight mutation

Collection and training operate at different cadences. The spine may accumulate material during authorised work without modifying the active model. A developmental cycle may be proposed when sufficient coherent material has accumulated, a defined competency gap is identified or the user requests an update.

A proposed cycle specifies its learning objectives, exact dataset manifest, parent model identity, training method, resource budget, evaluation criteria and expected artifacts. The user may approve, defer or decline it.

Training runs against an isolated candidate, using a compatible trainable checkpoint or adapter workflow. A quantised inference artifact is not assumed to be directly trainable. The host may schedule work during available compute windows, checkpoint where supported, pause or cancel within backend limits, and avoid competing with foreground work beyond the approved resource allocation.

Training completion does not establish learning success. Only a validated and authorised candidate becomes the next active derivative. Failed attempts retain useful diagnostics without silently changing the deployed model.

A button labelled 'Develop model' could initiate this process. It must not promise comprehensive knowledge through the date pressed; the resulting lineage records the actual approved corpus and measured outcomes.

### 7. Knowledge adaptation and capacity expansion

The parent paper's two developmental axes remain distinct. Early increments may use adapters or other controlled updates within the existing architecture. Capacity expansion may be considered separately when evidence suggests that the present envelope constrains useful development and an accessible expansion method is available.

A larger corpus does not automatically justify a larger model. Additional parameters do not automatically create useful knowledge. Expansion must have its own training, compatibility, retention and resource criteria. Repeated adapters may also interfere or require consolidation.

The intended lifecycle therefore supports memory, adaptation and expansion as complementary operations. The choice between them depends on evidence, cost and the nature of the material, not a requirement that every encounter become a parameter update.

### 8. Validation and protection against recursive drift

A model involved in extracting learning signals may reproduce its own errors in candidate examples. Successive adaptations can amplify those errors if later candidates are generated from earlier unverified outputs.

Validation should therefore separate extraction, evidence review, training and promotion. Independent inference passes, human review and deterministic checks may contribute where appropriate, but agreement between models is not proof of truth. Held-out tasks and independently grounded evidence are necessary to assess actual competence.

Promotion criteria should include targeted gains, generalisation beyond training examples, retention of general and previously acquired occupational capabilities, calibration, privacy leakage and resource tolerances. Evaluation material must be protected against training contamination. Criteria should be frozen before the candidate is evaluated. Inconclusive results do not pass the gate.

The host records parent and candidate identities, dataset hashes, training configuration, evaluation outcomes and approval history. A clean ancestor must remain recoverable. Removing a source record after training does not reliably remove its influence from weights; rollback and reconstruction from eligible material may be required.

### 9. Divergent occupational lineages

Two users may begin with identical generalist models. One undertakes woodworking and furniture restoration; the other undertakes electronics and software repair. Their authorised work yields different candidate corpora. If successive adaptations are effective, the resulting derivatives may acquire different occupational competencies while retaining a common foundation.

This extends the Chatty-Quest precedent described in the parent paper: identical starting artifacts diverge through successive governed proposals and persistent commits. The analogy is architectural, not a claim that neural updates are as predictable as deterministic world-state changes.

The user's future occupation need not be specified at inception. The developmental direction emerges from the actual undertaking, subject to selection, validation and the user's authority. If the user's needs change, the spine can propose new developmental objectives while testing retention of earlier capabilities.

### 10. Existing FMI infrastructure and proposed responsibilities

| Component | Candidate responsibility |
|---|---|
| Chatty-Cog | Authorised work records, orchestration, permissions and developmental state |
| Semantic dataset sorter | Extraction support, classification, curation and corpus balancing |
| Chatty-LoRA | Bounded candidate adaptation workflows |
| LLM Tweaker | Model experimentation and investigation of compatible developmental configurations |
| Project Mímir | Independent comparative assessment patterns |
| Chatty-Quest | Governance precedent for persistent divergence through accepted proposals |

These are proposed integration roles, not a statement that the current tools already support an end-to-end developmental spine. A narrow initial proof should establish the handoffs and authority boundaries before expanding scope.

### 11. Proposed initial experiment

Begin with one reproducible small generalist foundation and two distinct, controlled occupational work streams. Collect authorised work records with independently verifiable outcomes. Construct separate candidate corpora through the proposed spine, and preserve held-out evaluations for both domains and general competencies.

Compare a frozen baseline, a retrieval-only baseline, a manually curated adaptation baseline and successive spine-curated adaptations. Where feasible, include a single adaptation using equivalent cumulative material to distinguish the effects of incremental training from those of corpus quality. Record comparable compute and data budgets, and report fixed-hardware comparisons separately when resource matching is impractical.

Measure candidate extraction precision and coverage against human-reviewed examples, review burden, corpus duplication, targeted competence, transfer, forgetting, calibration, privacy leakage, peak resource use, total compute, elapsed time and interruption recovery. Test rejection, permission revocation before training, contaminated candidate material and failed promotion. Investigate capacity expansion only after the initial adaptation pathway is characterised.

The proposition is weakened if the spine cannot reliably distinguish useful learning signals from noise, if review overhead outweighs the practical benefit, if successive updates cause unacceptable drift, or if retrieval and ordinary manual adaptation consistently achieve equivalent outcomes at lower cost. No positive result is assumed.

### 12. Conclusion

Ordinary human–model work currently produces immediate outputs and, where supported, externally retained history. The proposed Developmental Governance Spine investigates whether a further return can be obtained from that same undertaking: a progressively developed, user-owned model whose occupational competencies follow the user's changing needs.

The spine extracts rather than indiscriminately records, curates rather than blindly accumulates, and validates rather than automatically promotes. It separates the ongoing collection of authorised learning material from periodic model modification and treats capacity expansion as a distinct developmental decision.

The more useful work a user undertakes, the greater the potential pool of relevant learning material. Whether that pool produces compounding improvements is an empirical question, not a guaranteed consequence of usage.

**Train the foundation. Let the undertaking inform the development. Let evidence determine what becomes permanent.**

The work may help develop the model, and the developed model may help advance the work.

---

*Status: conceptual addendum to Beyond the Training Envelope v0.1. No integrated implementation, longitudinal learning result or formal literature review is reported. Continual learning, data curation and parameter-efficient adaptation are established research areas; the proposed contribution is their organisation into a host-governed developmental lifecycle driven by ordinary authorised undertakings.*
