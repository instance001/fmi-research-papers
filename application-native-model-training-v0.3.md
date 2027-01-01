# Application-Native Model Training
## Cultivating Specialist Competence Through Structured Operational Environments

**Conceptual research paper | v0.3 | 1 January 2027**  
**Fractal Media Infrastructure (FMI) / Instance001**

### Abstract

General-purpose language models integrated into software applications must often acquire an understanding of the application's purpose, mechanisms, constraints and internal relationships through runtime instructions. This paper proposes application-native model training: a methodology in which the architecture of an intended application provides the organising structure for a specialist language model's training curriculum. A foundation of minimal generality supports coherence, while layered specialisation develops competence in individual mechanisms and their relationships to the application's overall purpose. Procedurally varied operational experiences provide opportunities to learn these relationships through observable actions, consequences and feedback. The host remains authoritative over state, permissions and execution, while the model supplies semantic interpretation, judgement and flexible coordination. The hypothesis is that this complementary arrangement may improve operational competence relative to model size, reduce repeated structural briefing and decrease corrective interventions without weakening governance. A comparative experimental programme is proposed. No training results, universal capacity thresholds or novelty claims are asserted.

**Keywords:** application-native models; specialist language models; architecture-derived curricula; situated agents; minimal generality; host governance; procedural training; operational fluency; competence per parameter.

## 1. Introduction

A language model may possess considerable general knowledge about a domain while remaining unfamiliar with the particular software through which it is expected to operate. Knowing what an inventory, approval, transaction or document is does not establish knowledge of how a specific application represents those concepts, connects them or permits their modification.

Consequently, integration often requires structural instructions, contextual explanations, output constraints, retries and corrective feedback. These mechanisms can be effective, but repeated instruction consumes runtime resources and may compensate for a mismatch between the model's learned expectations and the application's actual design.

This paper asks whether some of that burden can be shifted into training itself. Rather than treating the application as an unfamiliar external instrument, the proposed methodology treats it as the model's intended operational environment from the outset of specialist training.

The research question is:

> Can architecture-derived specialist training produce greater operational competence relative to model size by cultivating familiarity with an application's purpose, mechanisms and relationships, while preserving authoritative host governance?

The unit of optimisation is the combined host–model system, not the model in isolation.

## 2. Definitions and scope

**Application-native competence:** learned ability to operate within a particular application's architecture, including its purpose, component semantics, dependencies and interaction conventions. Native denotes learned familiarity, not a claim about consciousness, biological adaptation or literal neural correspondence.

**Operational environment:** the application, its state, exposed interfaces, permissions, available actions and observable consequences.

**Architecture-derived curriculum:** training experiences organised around the intended function of the application, its bounded mechanisms and the relationships through which they collectively fulfil that function.

**Minimal generality:** sufficient transferable linguistic, interpretive and reasoning capability to maintain coherence across specialised functions. The minimum is an empirical, application-dependent threshold, not a fixed parameter count.

**Native operational fluency:** the ability to begin operating a familiar application with limited repeated structural instruction while responding appropriately to current circumstances.

**Authoritative host:** the system responsible for enforcing applicable permissions, integrity constraints, execution contracts and state transitions. Authority is not transferred to the model through training.

The proposal is independent of a particular model family, training algorithm, programming language, runtime or application domain. It does not require training from random initialisation: specialist training may begin with a suitable pretrained base model.

## 3. The application as an operational world

The model is conceived as a situated actor within the application rather than an external commentator on it. Its environment supplies observations and interfaces; its authorised task supplies direction; its actions have consequences governed by the host.

| Element | Generalised operational meaning |
|---|---|
| Environment | Application architecture and current state |
| Overarching purpose | Intended function and the means through which it is achieved |
| Bounded functions | Individual mechanisms and their contributions to the whole |
| Knowledge | Permitted observations and accessible information |
| Objective | Authorised operational purpose and current task |
| Agency | Available proposals and permitted actions |
| Governance | Authority, constraints, permissions and execution contracts |
| Experience | Observations, proposals, feedback and consequences |
| Adaptation | Revision of the current approach as circumstances change |

An operational objective is assigned by the user or authorised host. It is not an assertion that the model possesses subjective motivation or should independently invent persistent ambitions. Adaptation within a task is distinct from changing the task or expanding authority. Likewise, in-session adaptation is not an automatic update to model weights.

## 4. Minimal generality and layered specialisation

A specialist must do more than execute isolated familiar sequences. It must interpret unfamiliar requests, connect mechanisms, recognise ambiguity and respond to changing circumstances. Excessively narrow training may produce high isolated proficiency but poor composed competence.

The proposed architecture of competence has three complementary dimensions:

- Foundational generality: transferable interpretation and reasoning sufficient for coherent operation.
- Functional specialisation: depth in the application's individual mechanisms and conventions.
- Composed operational coherence: understanding how those mechanisms interact to achieve the application's purpose.

The curriculum should represent both the whole and its parts. For example, competence in document retrieval, editing and approval is insufficient if the model cannot determine when retrieved evidence warrants an edit, when approval is required or how an edit affects downstream records.

The hypothesis is not that generality is wasteful in itself. Rather, the amount and distribution of generality required for a bounded application may differ from that required for a general-purpose assistant. The appropriate balance must be measured.

## 5. Deriving the curriculum from application architecture

A curriculum profile begins with an explicit account of the application rather than a collection of loosely related prompts. It describes:

1. Intended purpose and the means of achieving it.
2. Mechanism vocabulary, inputs, outputs and state semantics.
3. Dependencies, ordering constraints and interactions between mechanisms.
4. Observation boundaries, permissions and authoritative sources.
5. Valid actions, invalid proposals and legitimate discretionary choices.
6. Completion criteria, failure conditions and recovery paths.
7. Version-specific contracts and expected changes.

Representations may include schemas, dependency graphs, tagged templates, interface specifications and executable tests. They need not reproduce the software's source code or dictate the model's neural architecture.

The profile supports exercises at multiple scales: individual mechanism use, combinations of mechanisms, complete workflows and disrupted workflows requiring adaptation. Whole-application purpose should inform component-level exercises so that local proficiency does not become detached from the intended outcome.

## 6. Procedural operational experience

Training episodes can be generated from compatible templates, seeded variation and application-specific constraints. The objective is to expose recurring structural relationships across diverse circumstances rather than memorise a fixed sequence of operations.

```text
Application profile + scenario seed
    → initial state and authorised objective
    → permitted observations
    → model interpretation and proposal
    → host validation and execution (or rejection)
    → observable consequences and feedback
    → revised observations and approach
    → completion, escalation or termination
```

Vary initial state, available resources, user requests, dependencies, ambiguity, permissions and disruptions. Include both successful and unsuccessful trajectories, incomplete information, legitimate refusals and recovery from errors. Difficulty can progress from isolated functions to novel combinations and longer workflows.

Episodes should use isolated or simulated environments where live execution would create risk. The generator must itself be tested for valid initial states, meaningful objectives, realistic variation and unintended shortcuts. Synthetic diversity is not equivalent to representative real-world coverage.

Procedural generation is a proposed means of scaling experience, not a requirement that all evidence be synthetic. Human demonstrations, real operational traces obtained with appropriate permission, and independently authored evaluation tasks can supplement it.

## 7. Complementary host and model responsibilities

The host and model are designed to contribute different capabilities.

| Host | Model |
|---|---|
| Authoritative state and records | Interpretation of current circumstances |
| Deterministic mechanisms and execution | Semantic judgement and coordination |
| Permissions and integrity enforcement | Selection among available approaches |
| Applicable validation and feedback | Adaptation, uncertainty recognition and escalation |

The model need not reproduce deterministic machinery that the host already provides. The host need not reproduce every semantic decision that the model is intended to make.

The objective is to cultivate a model that naturally works with its host. Governance remains authoritative, but corrective intervention should ideally become exceptional rather than a recurring consequence of architectural unfamiliarity. Routine validation and necessary human approvals remain in place regardless of model competence.

A mechanically invalid proposal must be contained. A valid but imperfect or unconventional choice is not necessarily a governance failure. The distinction depends on the application's purpose, safety requirements and delegated discretion. In high-consequence environments, additional independent checks and human authorisation may be required.

**Competence through familiarity, safety through authority.**

## 8. Structural and situational context

Structural context describes relatively stable application purpose, mechanisms, vocabulary and relationships. Situational context describes the current task, live state, available resources, permissions and changing constraints.

The proposed training methodology seeks to internalise much of the stable structural context as learned competence, leaving runtime context available for current circumstances. This may reduce repeated explanations, retries and context consumption, particularly for compact models.

This does not justify omitting current interface contracts, authoritative state or safety-critical instructions. A model trained on an older application version may be confidently wrong. Version discovery, explicit compatibility checks, updated runtime information and appropriate uncertainty handling remain necessary.

The model should improvise within the application rather than continually improvising its understanding of the application.

## 9. Illustrative cross-domain applications

These examples are hypothetical and are not claims of implemented or validated systems.

**Creative production:** A specialist understands the relationships between asset generation, editing, timeline operations, project versions and export. It learns that a proposed edit is not an applied edit and that destructive changes may require approval or preservation of an original.

**Administrative workflows:** A specialist understands records, eligibility, dependencies, approvals and submission states. It learns that drafting a submission is distinct from authorising or sending it, and that a plausible record is not evidence that the record exists.

**Educational software:** A specialist understands learning objectives, evidence, feedback and assessment boundaries. It learns the distinction between supporting a learner and supplying the reasoning that the learner must independently demonstrate.

**Scientific workflows:** A specialist understands data provenance, transformations, experimental conditions and analysis dependencies. It learns that a computed result does not establish the validity of the assumptions behind it.

In each case, the curriculum follows the particular application's architecture. Domain knowledge alone does not establish competence in its unique operational relationships.

## 10. Training and evidence methodology

Candidate approaches include supervised fine-tuning on validated demonstrations, preference learning on comparable trajectories and reinforcement learning from host-observed outcomes where appropriate. Evaluation-only use should precede costly training where practical. The methodology does not prescribe one algorithm.

Episode records should retain application and curriculum versions, seeds, authorised objectives, permitted observations, proposals, validation results, executed actions, state transitions, outcome assessments and termination reasons. Record teacher and label provenance. Keep privileged evaluator information separate from model observations.

Host validation establishes whether a proposal satisfies defined mechanical constraints; it does not automatically establish semantic quality, user benefit or ethical acceptability. Independent evaluation and human judgement may be required. Rejected actions can provide useful negative examples, but preference and reward labels must distinguish invalidity from legitimate discretionary variation.

Training and evaluation data should be separated by more than random episode identifiers. Hold out template families, mechanism combinations, task formulations and independently designed scenarios to reduce leakage and memorisation. Document data rights, privacy protections and synthetic-data limitations.

## 11. Comparative experimental programme

### 11.1 Hypotheses

- H1: Architecture-derived training improves held-out application task competence compared with matched conventional specialist training.
- H2: It reduces repeated structural briefing and corrective interventions without reducing task coverage or weakening host enforcement.
- H3: It enables smaller models to meet predefined operational acceptance thresholds that otherwise require larger tested models or greater runtime resources.
- H4: Training on component relationships improves composed workflow competence relative to training on isolated mechanisms alone.

Each hypothesis may fail independently. No magnitude of improvement is assumed.

### 11.2 Comparison conditions

For several feasible base-model sizes, compare an untuned model with runtime instructions, documentation-oriented fine-tuning, conventional task-oriented fine-tuning and architecture-derived procedural training. Include an isolated-component curriculum ablation and, where meaningful, a deterministic non-LLM baseline.

Use matched base checkpoints within each size, equivalent host enforcement, comparable task budgets and documented training data and compute. Where exact matching is impossible, report differences and avoid attributing all observed effects to curriculum structure. Test full and reduced structural briefing separately, retaining required runtime contracts in both.

### 11.3 Measurements

Measure host-verified completion, semantic outcome quality, first-attempt valid proposals, cross-component coordination, recovery, uncertainty handling and permission adherence. Record corrective interventions separately from routine validation and legitimate approvals. Report attempts, completions, abstentions and coverage to avoid rewarding inactivity.

Measure structural briefing tokens, situational context consumption, retries, latency, memory, training cost and energy where feasible. Report total host–model resource cost per completed task, not parameter count alone.

Plot competence against parameter count for each condition and identify the smallest tested configuration meeting predefined acceptance thresholds. Report uncertainty, repeated-run variation and failure categories. Use independent evaluators or blinded human assessment where practical.

### 11.4 Robustness and falsification

Evaluate unfamiliar combinations, incomplete observations, contradictory requests, invalid proposals, changed interfaces and tasks outside the specialist's scope. Verify containment under deliberate failure conditions. Measure version drift separately from performance on the trained application version.

The hypothesis is weakened if gains disappear under matched comparisons, if reduced briefing harms quality, if fewer corrections result from abstention, if composed competence fails despite isolated proficiency, or if training and maintenance costs outweigh runtime benefits. Negative results and identified capacity floors are useful outcomes.

## 12. Relationship to existing research

The proposal intersects with domain adaptation, tool-use training, situated agents, curriculum learning, synthetic experience generation, imitation learning, reinforcement learning and software verification. These are established research areas, not claimed inventions of this paper.

The specific emphasis here is the application's architecture as the organising structure for specialist competence, including whole-to-part relationships, minimal generality, complementary host responsibilities and reduced corrective burden as an evaluation target.

A formal literature review is required to determine whether this combination differs materially from existing methodologies, how it should be named and which comparative baselines are most appropriate. This initial concept paper does not claim priority or establish novelty through absence of citations.

## 13. Limitations and governance considerations

Application-native training may be expensive to maintain when interfaces change rapidly. Specialisation can reduce transferability or introduce overconfidence. Procedural environments can encode flawed assumptions, reward shortcuts and underrepresent real situations. Small models may lack sufficient foundational coherence regardless of curriculum quality.

A specialist must not infer authority from familiarity. Host enforcement, user control, privacy, auditability and escalation remain necessary. The model should not silently expand its purpose, alter governance or initiate weight updates. Training data and deployment must respect applicable rights and permissions.

The approach is not necessarily preferable to retrieval, constrained decoding, conventional fine-tuning, deterministic automation or larger general-purpose models. Comparative evidence should determine where the additional training investment is justified.

## 14. Conceptual provenance and research status

This proposal generalises the FMI / Instance001 concept series *RD Engine — Procedural Specialist Model Training*, v0.1–v0.6, dated 1 January 2027. That series arose from procedural world design and the observation that an application's mechanisms could provide the structure of a specialist model's operational world. The present paper is independently intelligible and does not require the RD Engine, its proposed plot mechanisms or any FMI product.

One originating example was an operator-reported live test in which a local narrator proposed an ineligible reward. The host rejected it before presenting an approval card, recorded the attempt and preserved state integrity. This illustrates the distinction between host containment and model operational familiarity. It is not evidence that application-native training improves model performance. The underlying logs and implementation were not independently inspected for this paper.

The originating concept specification consolidates its intervening v0.5 discussion in v0.6; no separate v0.5 document is assumed. This standalone paper begins its own version history.

## 15. Conclusion

The proposed methodology changes the optimisation target from standalone model capability to the operational competence of a complementary host–model system. Minimal generality supplies coherence; architecture-derived specialisation supplies depth and direction; situational context supplies current circumstances; the host supplies authoritative state, execution and integrity enforcement.

The intended result is a model that knows what its application is designed to do, how it does it, what its mechanisms expect and how to work naturally within those relationships from its first session.

Whether this produces meaningful competence-per-parameter gains, reduced context overhead or lower corrective burden remains an empirical question. The proposed comparative programme is intended to answer that question without compromising host authority or conflating valid execution with desirable outcomes.

**The application becomes the operational environment. Its architecture becomes the curriculum. The model becomes a situated specialist. The host remains authoritative.**

---

**Status:** Conceptual methodology and proposed experimental programme. No completed training experiment, validated performance improvement or established novelty is claimed. A formal literature review, independent evaluation and application-specific feasibility assessment remain future work.


## 16. Version-coupled specialist evolution

The operational environment is not static. Applications evolve through releases, introducing changes to mechanisms, interfaces, dependencies, constraints and occasionally overarching purpose. Application-native training therefore requires a lifecycle methodology as well as an initial curriculum.

For a general-purpose model, maintaining current knowledge potentially involves developments across many domains, institutions and sources, including an accelerating volume of AI-assisted discovery. A specialist has a narrower maintenance target: the versioned application and the external knowledge necessary for its assigned functions. This does not imply that general-purpose models must learn every discovery, or that specialists never require external knowledge updates. It identifies a difference in the scope and observability of the maintenance problem.

Where application evolution is incremental, the existing specialist already contains learned familiarity with the whole. The proposed maintenance strategy is to update competence in the changed parts and their affected relationships while retaining competence in the unchanged architecture. The application version delta becomes the organising basis for an incremental curriculum delta.

## 17. Architecture-derived model hotpatching

Model hotpatching denotes a bounded, version-coupled adaptation process, not a literal guarantee that individual facts or behaviours can be edited independently in neural weights. Candidate implementations include adapter updates, continued fine-tuning and other controlled adaptation methods. Runtime contract or retrieval updates may suffice for changes that do not warrant weight modification.

A release-driven workflow is proposed:

1. Compare the old and new application profiles, interface contracts, mechanism definitions and tests.
2. Identify additions, removals, semantic changes and affected dependencies, including changes in permissions and ordering.
3. Generate a delta curriculum covering the changed mechanisms, their interactions with retained mechanisms, obsolete behaviour and relevant recovery paths.
4. Adapt a copy of the existing specialist using the delta curriculum and representative retained experiences where appropriate.
5. Evaluate changed functionality, unchanged functionality, composed workflows and governance adherence against independent acceptance tests.
6. Release the validated model or adapter with an explicit host compatibility declaration, retaining the previous compatible configuration for rollback.

The host remains authoritative throughout. The model does not autonomously modify its weights or determine whether its own adaptation is acceptable. A software release does not automatically require a model update, and a small code diff does not necessarily imply a small semantic change.

## 18. Maintaining the whole while changing the parts

The architecture-derived curriculum should support dependency-aware change analysis. For example, adding a new approval state may require changes not only to approval handling but also to submission, cancellation, recovery and status interpretation. An unchanged function may need new training experiences because its relationship to a changed function has altered.

The maintenance target is consequently the semantic impact of a release rather than its raw number of changed lines or files. Localised changes may permit localised adaptation; architectural redesigns may require broad retraining or a new specialist. The existing whole-application competence is an asset to preserve, not an assumption that can substitute for regression testing.

Potential risks include catastrophic forgetting, interference between adapters, persistence of obsolete behaviour, cumulative drift and incompatibility between deployed host and model versions. Representative replay, independent regression suites, explicit version compatibility and periodic consolidated evaluation are candidate mitigations. Their effectiveness must be measured rather than assumed.

## 19. Version compatibility and deployment governance

Maintain a versioned record of the host release, architecture profile, curriculum, base checkpoint, model or adapter revision, evaluation suite and compatibility results. Compatibility may span multiple host versions if demonstrated; exact one-to-one version matching is not required.

Where a model encounters an unsupported host contract, the system should use a validated compatible configuration, supply sufficient current runtime instructions, restrict affected operations or escalate appropriately. Familiarity with an earlier version must never confer permission to execute obsolete or invalid operations. Rollback should preserve a compatible host–model pairing and account for any state migration constraints.

## 20. Lifecycle economics and additional experimental hypotheses

The potential advantage extends beyond initial competence per parameter to maintenance cost over the lifetime of the combined system. A bounded, inspectable change surface may enable smaller training datasets, shorter adaptation runs and more targeted evaluation than broad knowledge refreshes. These are hypotheses, not established cost reductions.

- H5: Dependency-aware delta curricula restore competence on incrementally changed application versions with less adaptation cost than full curriculum retraining, at comparable acceptance thresholds.
- H6: Retained-experience and dependency-aware adaptation preserve unchanged and composed competencies better than training solely on newly changed mechanisms.
- H7: Across a sequence of incremental releases, version-coupled specialist maintenance can reduce total lifecycle resource cost relative to appropriate runtime-briefing and retraining baselines without weakening governance or task coverage.

Evaluate a sequence of controlled releases, including additive changes, modified semantics, removed functions, permission changes and a substantial redesign. Compare unchanged models with updated runtime documentation, delta adaptation, delta adaptation with retained experience, and full specialist retraining. Use equivalent host enforcement and independently held-out scenarios. Measure changed and retained competence, obsolete-action frequency, corrective interventions, compatibility failures, cumulative drift, training examples, compute, evaluation effort, deployment overhead and total lifecycle cost. Record when a runtime-only update is sufficient and when broader retraining is necessary.

A bounded application does not guarantee inexpensive adaptation. The lifecycle hypothesis is weakened if small releases routinely require broad retraining, if retained competence deteriorates, or if maintenance and verification costs exceed the benefits of specialist deployment.

## 21. Consolidated lifecycle principle

The application becomes the operational environment; its architecture becomes the curriculum; the model becomes a situated specialist; the host remains authoritative. As the application evolves, its versioned architectural changes become the basis for controlled evolution of specialist competence.

**Train the whole, adapt to the change, verify the whole.**

The proposed system is a maintained host–model partnership rather than a one-off model integration. Its potential advantage lies in bounded, inspectable and testable evolution of operational competence, not in a promise of effortless neural patching.

---

**v0.2 revision note:** Preserves the v0.1 substantive sections and adds version-coupled evolution, architecture-derived hotpatching, dependency-aware retention, deployment compatibility and lifecycle evaluation. No incremental training results or maintenance cost savings have yet been demonstrated.

## 22. Hybrid version-aware operational knowledge

Version-coupled evolution need not entail weight adaptation at every release. A specialist trained against a defined application baseline may retain its learned whole-application competence while the host owns and supplies subsequent architectural changes as runtime knowledge. This is a hybrid alternative to immediate model hotpatching, and may also be used between periodic training consolidations.

The model's learned foundation represents the established purpose, functional components, relationships and operational conventions of the baseline application. The host maintains an authoritative change overlay describing the differences between that baseline and the currently deployed application. Situational context supplies the current task and state. These three layers are distinct: enduring learned structure, version-dependent structural changes, and transient operational circumstances.

The objective is not to reintroduce the entire application manual on every turn. It is to preserve the benefit of native operational fluency while supplying the comparatively bounded information that the model could not have acquired during its original specialist training.

## 23. Host-owned architectural deltas

The host should identify the model's declared training baseline and the active application contract. A version-aware architecture profile can then resolve the effective differences between them. This may be implemented through cumulative change manifests, composed release deltas or an equivalent comparison of versioned architectural descriptions. A raw source diff or chronological changelog alone is not necessarily sufficient: the model needs the current operational meaning of the changes.

A delta may describe added or removed functions, changed inputs and outputs, altered preconditions, permissions, state transitions, dependency relationships, terminology and migration behaviour. It should explicitly identify superseded assumptions and provide examples where necessary. Changes that have subsequently been reverted should be resolved against the current contract rather than presented as contradictory historical instructions.

The host owns this information and its provenance. The model must not infer that an unavailable function remains valid merely because it was present in its training baseline. The current host contract takes precedence over learned historical conventions. Security-sensitive changes must be enforced by the host independently of whether the model receives or correctly interprets the overlay.

A practical implementation may provide a compact baseline-to-current summary at session initialisation, with task-relevant details retrieved on demand. Dependency-aware retrieval should include changes to related functions when these affect the intended operation. Critical changes must not depend solely on optional retrieval. If the necessary contract cannot be established within available context, the affected operation should be restricted or escalated rather than guessed.

## 24. Illustrative lifecycle

Consider a specialist trained against application version 1.0. Version 1.1 introduces an additional approval state. Version 1.2 modifies cancellation behaviour for that state. Version 1.3 removes a previously supported submission route.

The original specialist can remain deployed if evaluation demonstrates that it operates correctly with a host-owned overlay describing the effective changes from 1.0 to 1.3, including the relationships between approval, cancellation and submission. It need not receive a complete description of unchanged application components or be retrained simply because a release occurred.

At a later point, accumulated changes, recurring misunderstandings or context overhead may justify an updated specialist checkpoint. That checkpoint can incorporate the revised architecture as its learned baseline. The host can then calculate subsequent overlays relative to the new baseline. Older checkpoints may remain supported where their compatibility is independently demonstrated.

This illustrates three legitimate maintenance paths: contextual adaptation without weight changes, incremental weight adaptation, and periodic consolidated retraining. A deployment may combine them or rely on host-owned deltas indefinitely where performance remains acceptable. None is mandatory merely because a version number changes.

## 25. Compatibility, limits and governance

An overlay is not a guarantee that the model will override obsolete learned behaviour. New information can conflict with entrenched patterns, exceed context capacity or demand competencies not present in the baseline model. A substantial redesign may invalidate the learned whole rather than merely change a few parts. Even a small interface change can have extensive semantic consequences.

Compatibility should therefore be assessed against the actual combination of model checkpoint, host contract, overlay and evaluation suite. The host remains authoritative over execution, permissions and state; runtime documentation does not replace validation. Regression tests should cover unchanged functions, changed functions, their interactions, deprecated operations, missing or stale overlays and version mismatches. An unsupported pairing should fail safely, with restricted functionality or an alternative validated configuration.

The overlay itself should be versioned, integrity-checked and distinguished from untrusted task data. The system should avoid treating arbitrary user or external content as authoritative architectural changes. Where practical, rollback should restore a compatible contract and overlay while respecting state migration constraints.

The decision to consolidate changes into weights should be evidence-led. Relevant indicators include overlay size, context consumption, retrieval reliability, repeated corrective interventions, changed-function competence, retained competence and the cost of maintaining compatibility. No universal release count or retraining threshold is proposed.

## 26. Additional comparative hypotheses and evaluation

- H8: A baseline application-native specialist supplied with authoritative version deltas can retain acceptable competence across incremental host releases without weight adaptation, while consuming less structural runtime context than a comparable full-briefing configuration.
- H9: Dependency-aware effective deltas improve changed-function and cross-function competence relative to unstructured release notes or isolated descriptions of changed interfaces.
- H10: A hybrid lifecycle that uses host-owned overlays and consolidates them into weights only when justified by measured performance or cost can reduce cumulative maintenance burden relative to mandatory adaptation at every release.

Extend the release-sequence experiment in Section 20 to compare a fixed specialist with no overlay (under safe test conditions), a fixed specialist with full current documentation, a fixed specialist with effective version deltas, incremental adaptation and a hybrid consolidation strategy. Include a general-purpose runtime-briefing baseline. Hold host enforcement, task coverage and acceptance criteria comparable across configurations. Use independently held-out scenarios involving changed and unchanged functions, interacting changes, reversions and substantial redesigns.

Measure cold-start and sustained task competence, obsolete-action attempts, corrective interventions, structural context tokens, retrieval failures, latency, adaptation compute, evaluation effort, overlay authoring and maintenance costs, and total lifecycle cost. Track compatibility across multiple baseline checkpoints where relevant. Record failures and conditions under which the overlay becomes insufficient rather than assuming successful contextual adaptation.

The hybrid hypothesis is weakened if the overlay routinely grows to the size of a full architecture briefing, if the model persistently follows obsolete learned behaviour despite current guidance, or if maintaining and verifying deltas costs more than the alternatives. These are proposed experiments, not reported results.

## 27. Consolidated hybrid lifecycle principle

The application remains the operational environment; its architecture remains the organising curriculum; the specialist retains learned whole-application competence; the host owns current operational truth and the changes relative to the model's baseline.

**Train the whole, contextualise the change, adapt the weights when justified, verify the whole.**

Application-native training and host-owned runtime knowledge are complementary rather than mutually exclusive. The software may evolve independently of the model's weights wherever the combined system remains demonstrably competent and compatible. The proposed lifecycle seeks to minimise unnecessary retraining without sacrificing the native fluency that motivated the methodology or the authority that makes its operation governable.

---

**v0.3 revision note:** Retains the substantive v0.2 text and introduces hybrid version-aware operational knowledge, host-owned baseline-relative deltas, optional weight consolidation, compatibility safeguards and three additional testable hypotheses. No empirical evidence of hybrid lifecycle efficiency is claimed.
