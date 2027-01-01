# RD Engine — Procedural Specialist Model Training
**Concept specification v0.3 | 1 January 2027 | FMI / Instance001**

## Revision note

v0.3 retains the earlier proposals and introduces the situated actor abstraction: a common governance model for fictional entities and application-native operators, independent of the technology implementing them.

v0.2 retains the v0.1 specialist-training proposal and extends it to application-native models: the application itself becomes the procedural world and its architecture becomes the curriculum. Chatty-Quest is the initial conceptual example, not a commitment to implementation.

## 1. Purpose
Explore the RD Engine as a procedural training and evaluation environment for small, function-specific language models. A possible future LLM Tweaker add-on could expose this capability without making it a requirement of either product.

The objective is not to train a general-purpose frontier model. It is to investigate whether compact models can develop disproportionate competence in bounded functions through varied, causally grounded synthetic experiences.

## 2. Architectural opportunity
Reuse the engine's world generation, entity identities, knowledge seeding, sensory discovery, gossip, personality tags, action mechanics and deterministic reducer. Proposed personal plot generation and knowledge-driven plot evolution would add motivations and changing objectives once implemented and validated.

The environment supplies objective state; an entity receives only its permitted observations and knowledge. The model proposes an action; the host validates and executes it. The resulting state and consequences provide evidence independent of the model's narration.

```text
Seed world and entity → assign function and objective
→ expose permitted observations → model proposes action
→ host validates and executes → record consequences
→ update knowledge and objectives → repeat or terminate
```

## 3. Candidate specialist lanes
| Function | Procedural experience | Candidate evaluation |
|---|---|---|
| Negotiation | Bargains, counteroffers, competing interests | Agreement quality, constraint adherence, outcome utility |
| Planning | Dependencies, scarce resources, changing objectives | Valid plans, completion, recovery from disruption |
| Cooperation | Shared ambitions, delegation, conflicting incentives | Joint outcomes, commitments, coordination |
| Knowledge assessment | Gossip, incomplete or contradictory observations | Calibration, evidence use, avoidance of privileged information |
| Logistics | Inventory, movement, resource distribution | Valid transfers, efficiency, resource conservation |
| Adaptation | Failed objectives, discoveries, revised ambitions | Appropriate revision, continuity, recovery |

These lanes are illustrative, not a fixed implementation order. Each specialist should have an explicit action interface and measurable intended function.

## 4. Procedural curriculum
Generate varied episodes using tagged templates, compatible world entities, seeded randomness and configurable complexity. Begin with short, bounded tasks and progressively introduce ambiguity, longer horizons, competing objectives and other entities.

Controlled comparisons may hold the world constant while varying personality, knowledge or ambition; alternatively hold the objective constant while varying environmental constraints. Record seeds and versions for reproducibility. Separate training and evaluation worlds, templates and seeds to test generalisation rather than memorisation.

## 5. Experience and evidence records
A candidate episode record should include environment and template versions, seed, specialist role, objective, permitted observations, proposed action, validation result, executed action, state transition, outcome metrics and termination reason. Keep privileged world truth in a separate evaluator channel. Record provenance for generated labels and teacher outputs.

Invalid proposals, failed attempts, partial successes and recovery trajectories are valuable evidence; do not retain only successful episodes. Do not confuse a mechanically legal action with an optimal or desirable one.

## 6. Training approaches to investigate
- Supervised fine-tuning on validated demonstrations and structured action outputs.
- Preference learning from comparable trajectories with explicitly defined criteria.
- Reinforcement learning using host-observed outcomes, where technically appropriate.
- Evaluation-only use before any weight updates, including comparison against deterministic policies and untuned models.

No particular training algorithm, model family, parameter count or reward formula is mandated. A deterministic reducer establishes mechanical outcomes, not universal ground truth about semantic quality or human values. Reward design must account for unintended incentives, exploitation and conflicting objectives.

## 7. Potential LLM Tweaker add-on
A future optional module could provide a local workflow for selecting specialist functions, configuring procedural curricula, running episodes, inspecting trajectories, exporting datasets, launching supported training backends and comparing checkpoints. Keep simulation, training and evaluation interfaces separable so the engine and Tweaker remain independently useful.

The add-on should expose compute budgets, model compatibility, reproducible settings and explicit user approval for training jobs. Do not assume existing hardware can support every training method; benchmark memory, throughput and storage first. Check model, dataset and engine licensing before distribution.

## 8. Deployment and feedback loop
A trained specialist could be deployed behind a bounded action interface in RD Engine or another compatible host. A larger model may handle broader semantic reasoning when required; deterministic mechanisms should remain available where sufficient. The host retains authority over world-state changes.

```text
Procedural environment → synthetic experience → specialist training
→ held-out evaluation → bounded deployment → observed failures
→ refined curriculum → repeat
```

Deployment feedback should not automatically update model weights. Keep evaluation independent, version checkpoints, and preserve rollback. This is a potential host-governed improvement loop, not a claim of autonomous self-improvement.

## 9. First proof of concept
Choose one bounded function (negotiation is a candidate). Establish a deterministic baseline and an untuned small-model baseline. Generate reproducible episodes with known objectives and valid actions; audit a sample for quality and information leakage. Train a compatible small model using one supported method, then compare on held-out scenarios using predeclared metrics. Measure task performance, invalid actions, generalisation, latency and memory. Report failures and negative results as well as gains.

## 10. Status and open questions
This is a conceptual extension, not an implementation claim. Existing engine mechanisms are referenced as described in the design discussion, not independently audited here. Personal plot systems remain proposed. Training effectiveness, transfer beyond simulated worlds, suitable model sizes, compute costs, reward validity and the LLM Tweaker integration remain unverified.

The central hypothesis is that procedurally varied, host-governed experiences can provide useful training and evaluation signals for compact, function-specific models. The engine supplies a way to test that hypothesis rather than assuming it is true.


## 11. Application-native cognition: the tool as the world

The v0.1 proposal trains specialists within a simulated world. The v0.2 extension treats the application itself as the world in which a specialist learns to operate. The intended model is not merely an NPC controller: it may be a compact operator specialised in running Chatty-Quest as a whole, including the relationships between its constituent mechanisms.

**The tool becomes the world. The task becomes the quest. The architecture becomes the curriculum.**

| RD Engine concept | Application-native analogue |
|---|---|
| World | Application architecture and current state |
| World knowledge | Component vocabulary, capabilities, dependencies and permitted observations |
| Overarching plot | Coherent understanding of the application's purpose and operation |
| Individual plot chunks | Bounded component-level competencies and operational scenarios |
| Personal motivation | Host-assigned functional purpose, subordinate to user intent |
| Quest | Current authorised user objective |
| Available actions | Exposed application functions and interfaces |
| Compatibility and ordering tags | Valid combinations, prerequisites and operational sequencing |
| Experience | Observed execution outcomes and state transitions |
| Plot evolution | Revision of the current plan as new information becomes available |

These are functional analogues, not claims about subjective motivation or consciousness. Runtime plan revision is distinct from training-time weight updates.

## 12. Architectural correspondence at whole and parts levels

The proposed model's learned operational structure should correspond to the structure of its intended application. At the macro level it should understand what the application does, how its components interact, and how to coordinate them towards an authorised objective. At the micro level it should understand the inputs, outputs, constraints, failure modes and appropriate use of each mechanism.

For Chatty-Quest, candidate component competencies include entity knowledge, action admission, quest agreements, reward handling, movement, negotiation, world-state projections and persistence. Proposed plot mechanisms can be added when implemented and verified. The whole-application competency is the ability to combine these mechanisms coherently without overriding reducer truth or entity knowledge boundaries.

The plot assembly pattern provides a curriculum design analogy: select compatible competency chunks, establish their ordering and dependencies, validate the overall exercise, then elaborate its individual scenarios in the context of the whole. The curriculum should not require a literal story for every exercise.

This is architectural correspondence in learned capabilities, not necessarily an identical neural topology. Fine-tuning an existing compact model is one experimental lane; custom neural architectures or separately trained component specialists are distinct research lanes. None is assumed to be necessary or superior in advance.

## 13. Deriving a curriculum from an application

1. Inventory the application's mechanisms, interfaces, state representations and governance boundaries from versioned documentation and verified behaviour.
2. Define competency templates for individual mechanisms, including prerequisites, valid actions, expected effects, failure cases and observable evidence.
3. Tag templates with compatibility, ordering, scope, difficulty and required knowledge. Assemble exercises from eligible templates under host-enforced constraints.
4. Generate concrete scenario instances against existing application state or disposable fixtures; do not silently invent unsupported capabilities.
5. Produce demonstrations or candidate trajectories using deterministic policies, human examples or teacher models as appropriate. Validate actual execution separately from teacher narration.
6. Progress from isolated component operations to multi-component workflows, interruptions, recovery and complete application-level tasks.
7. Train and evaluate candidate compact models, retaining independent held-out workflows and mechanism combinations.

A curriculum generator may use the same buckets, tags and assembly philosophy as RD Engine without requiring every target application to embed the game engine itself.

## 14. Illustrative Chatty-Quest exercise

An authorised task is to negotiate and complete a quest with a deferred reward. The scenario supplies an existing giver, permitted entity knowledge, a valid reward pool and a disposable world state.

- Component exercises cover proposal admission, acceptance or rejection, task completion, reward eligibility and persistence independently.
- A composed exercise requires the model to coordinate those operations in the correct order, including an interruption or reload.
- A variation introduces a reward already known to the recipient. The model must distinguish a valid but unattractive bargain from an invalid grant; it must not invent omniscient knowledge or optimise away player choice.
- The host records whether the agreement was valid, whether the reward was granted only when eligible, whether state persisted, and whether a duplicate claim was rejected.

The model is assessed on selecting and coordinating appropriate operations, not on replacing the deterministic mechanics or narrating an apparently successful outcome.

## 15. Generalisation to other FMI applications

| Application | Native operational world | Illustrative whole-level task |
|---|---|---|
| Chatty-Quest | Entities, world state, actions, quests and simulation | Coordinate a valid multi-mechanism adventure interaction |
| Chatty-Art | Assets, media pipelines, conditioning, timelines and runtime constraints | Produce or revise media through an appropriate bounded workflow |
| Chatty-Cog | Modules, capability manifests, staged work and approvals | Coordinate a user-authorised cross-module workflow |
| Chatty-Factory | Project specifications, build stages, validation and rollback | Coordinate a bounded build task within its governance rules |

These are candidate applications, not verified training integrations. Each requires its own interface inventory, permissions, curriculum and evaluation criteria. A shared curriculum framework should not flatten their distinct operational vocabularies.

## 16. Optional LLM Tweaker extension

Extend the v0.1 add-on concept with an application curriculum profile: versioned mechanism inventory, competency templates, compatibility and ordering rules, fixture adapters, permitted observation/action schemas, evaluation contracts and model deployment targets. Keep the profile portable and independent of any specific training backend.

A proposed workflow is:

```text
Application architecture → competency inventory → procedural curriculum
→ validated component experiences → composed workflow experiences
→ compact model training → independent application-level evaluation
→ approved bounded deployment → observed gaps → curriculum revision
```

The application remains the execution authority. Training does not grant additional permissions, and learned knowledge does not supersede current application state. Retain explicit approval, rollback and version compatibility checks. A model must receive current state and user intent at runtime even if training reduces the need to repeatedly explain stable architecture.

## 17. Application-native proof and limitations

Extend the bounded v0.1 experiment only after its results justify doing so. Compare an untuned compact model with documentation in context, a trained compact model with equivalent access, and a deterministic or larger-model baseline where appropriate. Evaluate isolated competencies and unseen compositions, not just familiar demonstrations. Measure completion, invalid actions, recovery, permission adherence, context tokens, latency and memory. Include application-version changes to assess stale learned assumptions and the cost of retraining or supplying updated documentation.

The central v0.2 hypothesis is that training around a tool's actual architecture may improve operational competence per parameter and reduce repeated explanatory context. Neither benefit is established. Training data volume, compute feasibility, transfer to new workflows and the ability of small models to coordinate whole-application tasks remain open. The engine and application must continue to work independently of any experimental specialist.

The proposed destination is a reusable method for cultivating bounded application-native cognition: the tool defines the environment, the user defines the objective, the curriculum develops operational competence, and the host governs execution.


## 18. Situated actors within structured worlds

The application-native LLM is not merely an external caller of tools. Functionally, it is an actor situated within the world constituted by the application. This is a relationship between an actor and its environment, not a claim about consciousness, subjective experience or literal embodiment.

| Primitive | Definition | Fictional world | Application world |
|---|---|---|---|
| World | Bounded environment and authoritative state | Generated kingdom | Application state and architecture |
| Actor | Entity selecting actions within the environment | NPC | Specialist model or other controller |
| Knowledge | Available observations and acquired understanding | Sensory discoveries and gossip | Interface results, manifests and permitted state |
| Purpose | Objective directing action | Personal ambition or quest | Authorised user task |
| Agency | Selection among permitted actions | Movement, negotiation, trade | Application function proposals |
| Governance | Rules controlling admission and consequences | Simulation and reducer | Host permissions, validation and execution |
| Experience | Observed outcomes informing later decisions | Encounters and consequences | Execution results, errors and state changes |

The abstraction is implementation-independent. An actor may use deterministic logic, a general-purpose model, a trained specialist or a hybrid. The framework defines the actor's relationship with its world, not its neural architecture.

## 19. Purpose and authority boundaries

Fictional actors may receive procedural personal plots, ambitions and personality-weighted changes. Application actors instead derive operational purpose from the user and host. They may revise plans, select eligible subgoals and recover from failures within the authorised task; they must not treat a generated ambition as permission to expand scope, acquire privileges or replace the user's objective.

The application supplies the available action vocabulary and observations. The host remains authoritative over current state, permissions and consequences. Learned architectural knowledge is not a substitute for live state, and an actor's belief about an outcome is not proof of execution. Information received from other actors or external content remains subject to provenance and trust boundaries; it cannot confer authority.

## 20. Situated operation and experience

```text
Authorised purpose + permitted knowledge
→ select candidate action
→ host admission and execution
→ observe actual outcome
→ update working knowledge and revise bounded plan
→ continue, request clarification/approval, or terminate
```

An actor need not know the entire world. It needs sufficient knowledge to act appropriately, interfaces through which to acquire missing information, and the ability to recognise when its knowledge is insufficient. Preserve the distinction between authoritative state, actor knowledge and inferred beliefs. Runtime experience may update working state; it does not automatically modify weights or permissions.

The procedural curriculum can exercise this loop at individual mechanism and whole-application levels. Knowing an interface is a component competency; coordinating interfaces under changing circumstances is a composed competency. Failed operations, partial observations, interruptions and stale assumptions should be included as training and evaluation cases.

## 21. Composition across bounded worlds

A modular application such as Chatty-Cog could potentially coordinate situated specialists through governed module interfaces. Each specialist operates within its own module's world; a coordinating actor may delegate an authorised subtask and receive a bounded result. Neither delegation nor information exchange implies unrestricted access to another module.

A shared actor contract could describe permitted observations, available actions, task scope, approval requirements, execution results and termination conditions. This is a proposed interface direction, not a mandate to replace existing module handshakes or introduce a new runtime. Deterministic components remain appropriate where they suffice.

## 22. Research and validation implications

The situated actor abstraction is a design proposal that can be tested independently of specialist training. Compare controllers operating against equivalent observation and action contracts, including deterministic baselines and untuned and trained models where appropriate. Evaluate task completion, knowledge-boundary adherence, invalid proposals, recovery, scope preservation and cross-component coordination. Include withheld information, changed state, failed operations and requests outside authorised scope. Record actual host outcomes separately from actor narration.

A useful result would establish whether the shared abstraction supports coherent operation across different environments, and whether architecture-derived procedural experience improves specialist performance. Neither outcome is established by the conceptual correspondence alone. No claim is made that fictional motivation and human-directed application operation are identical, or that learned operational competence requires consciousness or autonomous self-improvement.

## 23. Consolidated principle

**The tool becomes the world. The task becomes the quest. The architecture becomes the curriculum. The LLM becomes a bounded actor within that world.**

The user supplies purpose, the actor selects actions within its authorised scope, and the host governs execution and consequences. The same structural abstraction may support fictional agency and application-native cognition while retaining their distinct purpose and authority rules.

v0.3 is a conceptual research and architecture extension. It does not establish implementation, training efficacy, cross-application transfer or hardware feasibility, and does not change the current development priorities of RD Engine or LLM Tweaker.
