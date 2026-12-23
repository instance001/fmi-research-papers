# Beyond the Training Envelope

## Incremental knowledge acquisition and progressive capacity expansion in deployed language models

**Fractal Media Infrastructure (FMI) · Instance001**\
**24 December 2026 · v0.1**\
**Architectural proposition and research framework**

### Abstract

The prevailing lifecycle of a language model separates training from deployment. A model is trained within a bounded computational undertaking, its parameters are frozen, and subsequent development is generally delivered through another training event or replacement model. Although this arrangement offers substantial practical benefits, it need not constitute a permanent architectural requirement. This paper proposes investigating a locally governed developmental lifecycle in which a deployed language model may acquire knowledge and competencies through successive, validated adaptations and, separately, undergo progressive expansion of its computational capacity. Candidate learning material may originate in authorised encounters with external information, internal undertakings, human corrections and documented failures. The host, rather than the model, governs selection, training, validation, promotion and rollback. The proposition extends the temporal resource allocation argument advanced in FMI's *Beyond the Inference Envelope* from inference to model development. Its objective is not uncontrolled self-modification or artificial general intelligence, but an accessible pathway through which a modest initial model might develop over time without requiring its entire future capacity to be funded or trained at inception. This paper presents a research direction, not a demonstrated training method or empirical result.

### 1. The frozen-model convention

A deployed language model ordinarily operates with parameters fixed for the duration of inference. Its learned representation reflects the material and training processes available during its development. External retrieval, memory and tools can supply contemporary information, but do not by themselves alter those parameters.

Freezing parameters provides reproducibility, predictable deployment, a stable validation target and separation between ordinary use and computationally expensive training. These are valuable properties. The question is whether stability during operation must imply immutability throughout the operational lifetime of a model.

A training cutoff describes a boundary in the model's development history. It need not determine the final boundary of that history.

### 2. Encounter, retention and integration

A model with access to a live informational environment can participate in undertakings involving material unavailable during its original training. A browser, for example, allows a human and a model to examine contemporary sources together and revisit those sources as they change.

Three distinct informational layers become available:

-   **Inherited knowledge:** the learned representation embodied in the model's parameters.
-   **Recorded history:** externally retained observations, source material, corrections and outcomes.
-   **Contemporary information:** material made available through current, authorised encounters.

A fourth operation, integration, would attempt to convert selected material from the latter two layers into durable changes in model behaviour or knowledge through training.

External retention and intrinsic adaptation are complementary rather than interchangeable. A record preserves evidence of an encounter; an adaptation may alter how the model approaches subsequent undertakings. Neither implies subjective experience or consciousness.

### 3. Two developmental axes

The proposition distinguishes two independent research problems.

**Knowledge development** concerns acquiring or improving knowledge and competencies within an existing parameter envelope. Candidate mechanisms include parameter-efficient fine-tuning, adapters and controlled updates to existing parameters.

**Capacity development** concerns expanding the parameter envelope or computational architecture itself. Candidate mechanisms include widening, deepening, adding specialist components or other forms of model expansion. Adding parameters alone does not establish useful additional capacity; the new components must be trained and evaluated, and previously acquired capabilities must be preserved to an acceptable degree.

A model may develop along either axis without immediately developing along the other. Many small adaptations might precede a less frequent capacity expansion. Conversely, an expanded architecture may require substantial training before any improvement becomes observable.

The initial model is therefore a possible starting point for a developmental lineage rather than necessarily its final form.

### 4. Temporal resource allocation

FMI's *Beyond the Inference Envelope* proposes investigating whether an undertaking can be distributed across multiple bounded inference events rather than constrained to the resources available to a single inference. The present proposition extends that question to model development.

A user may possess enough resources to train or adapt a small model today, but not enough to train a substantially larger model. If development can be divided into useful, recoverable increments, the user's available resources over time may become relevant alongside their instantaneous capacity.

This is not a claim that time can eliminate irreducible memory requirements, or that repeated small training runs necessarily cost less than one large run. Training state, activations, optimizer state, data movement and architectural dependencies may impose hard limits. Incremental development may introduce substantial additional computational cost and interference.

The research question is whether suitable training and expansion mechanisms can redistribute some of that demand across time while preserving useful outcomes. Peak resource demand, total compute, elapsed time and quality must be measured independently.

### 5. Learning material derived from undertakings

A deployed model's authorised work may provide candidate learning material from several sources:

-   External journeys: contemporary sources, verified discoveries and documented changes.
-   Internal undertakings: completed projects, successful workflows and demonstrated competencies.
-   Human collaboration: corrections, explanations and explicitly contributed domain knowledge.
-   Failures: observed mistakes, their causes, corrective interventions and verified outcomes.

An encounter is not automatically a training example. Repetition is not evidence of correctness, and model-generated assertions must not become self-validating labels. Candidate material requires provenance, appropriate permissions, quality assessment and selection. Sensitive information, protected inputs and ordinary private activity must remain excluded unless separately and explicitly authorised for training.

The resulting corpus should reflect useful evidence rather than an indiscriminate transcript of the user's life.

### 6. A host-governed developmental lifecycle

The proposed lifecycle separates ordinary operation from developmental authority. The model may assist with identifying candidate material, but cannot independently authorise its own modification.

``` text
Authorised encounter or undertaking
              |
              v
      Candidate learning material
              |
              v
    Provenance, permission and quality review
              |
              v
       Approved training dataset
              |
              v
      Isolated candidate adaptation
              |
              v
       Independent validation
          /             \\
      Reject          Approve
        |                |
  Preserve baseline   Promote candidate
                         |
                 Resume ordinary use
```

The host owns the lifecycle state, resource budgets, permissions, artifact identities and promotion gates. Training may run as a bounded background undertaking, subject to explicit resource allocation and cancellation. The active model remains unchanged until an authorised candidate is validated and promoted. Failed or interrupted training must not silently replace the active model.

A user-facing update button could eventually initiate an approved developmental cycle. It must not imply that every encounter has been learned, that knowledge is current through a particular date, or that an adaptation has succeeded merely because training completed.

### 7. Incremental adaptation and progressive expansion

Small adaptations are a candidate mechanism for making development accessible. They may permit targeted changes without immediately retraining all parameters. Adapters can also preserve an immutable foundation and support reversible experiments.

However, adapter accumulation may produce interference, excessive runtime overhead or dependencies that complicate consolidation. Fine-tuning may improve task behaviour without reliably encoding new factual knowledge. Retrieval may remain preferable for volatile facts and material requiring exact provenance.

Capacity expansion introduces a separate set of challenges: preserving existing functions, initializing new parameters, allocating training resources, maintaining runtime compatibility and determining whether added capacity produces useful gains. Expansion may require revisiting earlier data and substantial training. An expansion that preserves behaviour at initialization does not establish that subsequent learning will preserve it.

The architecture should therefore support several possible developmental paths rather than assume one universal method. Adaptation, consolidation, expansion and replacement are distinct operations with distinct acceptance criteria.

### 8. Divergent developmental lineages

Two users may begin with identical model artifacts and subsequently undertake different activities. If selected learning material can be incorporated reliably, their derivatives may develop different competencies while retaining a traceable common foundation.

A conceptual precedent exists within FMI's Chatty-Quest architecture: identical starting gamepacks may diverge through successive validated proposals and persistent world-state additions. The governing pattern is propose, validate, commit and persist.

The analogy concerns governance, not equivalence between game-state changes and neural parameter updates. Neural changes can have diffuse effects that are considerably harder to validate than bounded changes to a deterministic game world.

A developmental lineage should record parent model identity, approved corpus versions, adaptation or expansion method, configuration, evaluation results and promotion history. This permits comparison, rollback and investigation of how a derivative came to differ from its foundation.

### 9. Relationship to existing FMI capabilities

FMI's existing projects provide candidate components for investigating this lifecycle:

-   Chatty-Cog: authorised encounters, persistent work records and host-managed orchestration.
-   Semantic dataset sorting tools: corpus preparation and selection.
-   Chatty-LoRA: parameter-efficient adaptation workflows.
-   LLM Tweaker: model configuration and experimentation.
-   Mímir: independent comparative assessment patterns.
-   Chatty-Quest: a precedent for governed, persistent divergence from a shared starting state.

These components are not evidence that an integrated developmental lifecycle already works. Their compatibility, training support, evaluation adequacy and resource requirements remain to be established. The proposed synthesis is a research direction, not a new implementation commitment for any existing project.

### 10. Governance, privacy and ownership

Permission to access information for an undertaking is not permission to retain it indefinitely or incorporate it into weights. Training consent must be distinct from inference consent. The user must retain authority over candidate selection, resource allocation and promotion.

This distinction is especially important because information incorporated into parameters may be difficult to identify or remove reliably. Deleting a source document does not necessarily remove its influence from a trained derivative. Protected information should be excluded before training rather than relying on later deletion. Where removal is required, reverting to a clean ancestor and rebuilding subsequent authorised adaptations may be necessary, and even that requires reliable provenance.

Model artifacts, datasets and evaluation records should remain under user control, subject to applicable licenses and source rights. Local operation is a preferred deployment option, not a guarantee of privacy or safety in the absence of appropriate host controls.

The model's sphere of participation may expand without granting it unilateral authority over its own development.

### 11. Research methodology

Initial experiments should separate adaptation from capacity expansion and use a small, reproducible foundation model with documented training data and evaluation procedures where available.

A staged comparison could examine:

  ----------------------------------------------------------------------------------------------------------------
  Condition                           Development method
  ----------------------------------- ----------------------------------------------------------------------------
  A                                   Frozen model with no new external material

  B                                   Frozen model with retrieval or external memory

  C                                   Single controlled adaptation using an approved corpus

  D                                   Successive small adaptations using equivalent cumulative material

  E                                   Progressive capacity expansion with controlled training

  F                                   Conventional larger-model training or replacement baseline, where feasible
  ----------------------------------------------------------------------------------------------------------------

Conditions should use comparable source material and task sets. Where total compute cannot be matched, results should explicitly distinguish matched-resource comparisons from comparisons under a fixed hardware ceiling or quality target. Repeated trials and held-out evaluations should reduce dependence on individual training runs.

Evaluation should include factual acquisition, task competence, generalisation, retention of earlier capabilities, calibration, interference, privacy leakage, peak RAM and VRAM, storage, total compute, elapsed time, energy where measurable, and recovery from interruption. Training and evaluation data must be separated to reduce contamination. Promotion criteria should be established before evaluating a candidate.

A successful update should demonstrate measurable improvement on its intended target while remaining within predefined regression and resource tolerances. Inconclusive results should remain inconclusive, not be treated as permission to promote.

### 12. Failure conditions and falsifiability

The proposition would be weakened if incremental adaptation consistently produces unacceptable forgetting, if accumulated updates cost substantially more than accessible alternatives without compensating benefits, or if meaningful capacity expansion requires effectively restarting training at each stage.

It would also be weakened if external retrieval provides equivalent or better outcomes at materially lower cost for the intended tasks. Not every type of information needs to enter model parameters.

Negative results are useful: they can establish which kinds of learning belong in external memory, which are suitable for adapters, and which require more substantial training or architectural changes.

### 13. Research positioning and limitations

Continual learning, lifelong learning, parameter-efficient fine-tuning, progressive neural networks, dynamic architectures and function-preserving model transformations are established research areas. This paper does not claim to originate those mechanisms. Its proposed contribution is their potential organisation into a locally owned, host-governed developmental lifecycle linked to ordinary human--model undertakings and temporally distributed resource allocation.

A formal literature review and comparative engagement with existing implementations remain necessary. No controlled experiments, successful progressive expansions or validated longitudinal learning results are reported here. The feasibility of the proposed synthesis, particularly on consumer hardware, remains open.

### 14. Conclusion

A language model's initial training event need not be treated as the inevitable endpoint of its development. The stability of a deployed model can be preserved during ordinary operation while separate, governed processes investigate incremental knowledge acquisition and progressive capacity expansion.

A small model trained within today's means may potentially become the foundation of a longer developmental undertaking. Its future capacity need not be purchased, allocated or trained in one giant push. Whether such a lineage can develop reliably and economically is a question for experimentation, not an assumption of this paper.

The objective is to investigate a shift from centrally delivered, permanently fixed model artifacts toward user-owned developmental lineages, without sacrificing provenance, validation, privacy or human authority.

**Start with what is accessible. Develop what is available. Expand when resources and evidence permit.**

------------------------------------------------------------------------

*Related FMI work: Beyond the Inference Envelope (v0.1--v0.2); Chatty-Cog; Chatty-Quest; Chatty-LoRA; LLM Tweaker; semantic dataset sorting; Project Mímir. These are conceptual and architectural antecedents, not independent empirical validation of this proposition.*
