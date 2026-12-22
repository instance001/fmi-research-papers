# Beyond the Inference Envelope

## Host-Managed Cognitive Decomposition as an Alternative to Model-Centric Resource Scaling

**Fractal Media Infrastructure — Instance001**  
**Architectural proposition and research framework**  
22 December 2026

## Abstract

Contemporary large language model (LLM) systems frequently assign multiple cognitive responsibilities to a single inference, requiring interpretation, information extraction, reasoning, verification and output construction to compete within a shared computational envelope. When this envelope proves insufficient, common responses include increasing model capacity, expanding context windows, compressing information, reducing output allocations or narrowing the intended task.

This paper proposes an alternative architectural approach: host-managed cognitive decomposition, in which individual inferences constitute bounded contributions to a larger, persistent cognitive undertaking. Through durable intermediate artifacts, explicit task dependencies, resource-aware execution and recoverable checkpoints, computational limitations at the individual inference level need not automatically become limitations on the scope of the overall task.

The proposed architecture supports full decomposition, partial decomposition and graceful fallback to conventional single-inference execution. It is intended to operate independently of model family, hardware configuration and inference provider, with potential applications across local, cloud and hybrid computing environments.

The central proposition is that computational efficiency should be evaluated not solely through the resource consumption of individual inferences, but through the total resources required to achieve satisfactory task outcomes. Potential benefits include expanded model participation, improved utilisation of available inference capacity, targeted failure recovery and increased accessibility on resource-constrained hardware.

These benefits remain hypotheses requiring empirical evaluation. The paper establishes an architectural framework and proposed methodology through which such evaluation may be undertaken.

## 1. Introduction

The development of contemporary LLM systems has largely concentrated on improving the capabilities and computational efficiency of individual models. Larger context windows, improved reasoning performance, quantisation, architectural refinements and inference optimisation have expanded the range of tasks these systems can undertake.

However, the organisation of cognitive work surrounding individual inferences presents an additional opportunity for improvement.

A conventional inference may be assigned several distinct responsibilities simultaneously. A coding request, for example, may require a model to interpret human intent, examine existing source material, identify architectural constraints, formulate an implementation strategy, construct code and evaluate its own proposed changes.

These responsibilities compete for finite context capacity, generation capacity and model attention.

When the resulting output is inadequate, the failure may be attributed to insufficient model capability. While this attribution may be correct, it does not necessarily distinguish between an inability to perform a particular cognitive operation and an inability to perform several such operations within a single inference envelope.

This distinction motivates the present proposition.

Rather than treating the inference as the indivisible unit of cognitive work, it may be treated as the unit of computational execution within a larger host-managed undertaking.

**The inference should be the unit of execution, not necessarily the unit of work.**

## 2. The Inference Envelope Problem

An inference envelope describes the practical computational boundaries surrounding an individual model invocation.

These boundaries may include:

- Available context-window capacity.
- Configured generation or completion limits.
- Runtime and hardware memory constraints.
- Reasoning-token allocations where applicable.
- Execution timeouts.
- Provider-imposed resource limits.
- The overhead associated with system instructions, conversation history and task metadata.

The practical inference envelope may be considerably smaller than the theoretical capacity advertised for a model.

For example, a model supporting a large context window may be operated with a substantially smaller practical allocation due to available system memory, runtime configuration or competing computational workloads.

The problem emerges when the boundaries of this individual invocation become the effective boundaries of the entire cognitive undertaking.

Common responses include compressing source material, reducing output detail, truncating contextual information or substituting a more capable model.

Such responses may be appropriate in particular circumstances. However, they can also introduce unnecessary compromises when the underlying work could instead be distributed across multiple adequately provisioned inferences.

The proposed alternative is to distinguish between:

1. Resources available to an individual inference.
2. Resources available to the complete cognitive undertaking.

The former need not constitute an arbitrary ceiling on the latter.

## 3. Cognitive Decomposition Across Inferences

Host-managed cognitive decomposition involves distributing distinct cognitive responsibilities across sequential or dependency-linked model invocations.

A conventional inference might be assigned the combined responsibility of reading, interpreting, reasoning over, verifying and responding to a body of information.

A decomposed workflow might instead assign these responsibilities to separate stages:

| Stage | Assigned responsibility | Persistent output |
|---|---|---|
| Information examination | Identify relevant source material | Source references and extracted information |
| Interpretation | Establish meaning and relationships | Interpretive notes |
| Reasoning | Examine implications, contradictions and possibilities | Analytical findings |
| Verification | Evaluate findings against available evidence | Validation results |
| Output construction | Produce the intended deliverable | Final artifact |

Each stage receives an independently calculated inference allocation, together with the relevant source material and intermediate artifacts required for its assigned responsibility.

This does not imply that the internal neural processes associated with reading, interpretation or reasoning can be cleanly isolated. Rather, the architecture separates externally assigned responsibilities and expected deliverables.

The model remains free to perform whatever internal processing is necessary to satisfy the bounded objective of its current invocation.

The granularity of decomposition becomes a configurable architectural variable. Some responsibilities may be separated individually, while others may be grouped where their interdependence makes separation undesirable.

## 4. A Functional Analogy to Human Cognitive Work

Human cognitive undertakings are frequently distributed across distinct episodes.

An individual may examine and interpret a document in the morning, return to its implications during the afternoon, record the resulting thoughts and act upon those conclusions later in the evening.

The individual is not required to maintain the entire undertaking within active working memory throughout the day.

Instead, continuity is supported through retained knowledge, external notes, environmental cues and the persistence of the underlying objective.

A host-managed inference workflow provides a functional, rather than biological, analogue to this arrangement.

The initial inference examines source material and persists relevant findings. A subsequent inference reasons over those findings, retaining access to original evidence where necessary. Further inferences may verify conclusions or construct the intended output.

External artifacts provide continuity between otherwise bounded computational episodes.

This analogy does not assert equivalence between biological memory and computational scratchpads, nor does it imply consciousness or subjective experience within LLM systems.

Its relevance lies in the organisation of cognitive work across time.

**Continuity belongs to the undertaking, rather than to the individual inference.**

## 5. Proposed Host Architecture

The architecture assigns responsibility for workflow continuity to deterministic host software rather than relying exclusively upon model-generated representations of progress.

Four foundational objects are proposed.

### 5.1 WorkItem

A WorkItem represents the human-visible parent undertaking.

It contains the intended objective, execution state, resource policy, progress information and relevant pause or cancellation controls.

The WorkItem remains persistent independently of individual model invocations.

### 5.2 InferenceStep

An InferenceStep represents a bounded model invocation with an explicit responsibility.

Its associated metadata may include:

- Objective and expected deliverable.
- Required inputs and source references.
- Dependencies upon preceding steps.
- Model and resource-budget configuration.
- Validation and completion criteria.
- Execution attempts and failure state.

Logical steps remain distinct from individual execution attempts, allowing retries without duplicating the underlying task.

### 5.3 Artifact

An Artifact represents a persisted intermediate or final contribution to the undertaking.

Artifacts may contain extracted claims, interpretive notes, analytical findings, structured data, candidate code changes or other task-relevant outputs.

Committed artifacts should retain provenance and remain independently inspectable. Corrections should create identifiable replacement or superseding artifacts rather than silently rewriting historical contributions.

Where an artifact changes, dependent outputs must be reconsidered or invalidated as appropriate.

### 5.4 Checkpoint

A Checkpoint represents a confirmed advancement in workflow progress.

A returned model response does not independently constitute successful task completion.

Progress advances only when the required artifact has been persisted and applicable validation and approval conditions have been satisfied.

Checkpoint persistence and recovery should be transactional or otherwise safely reconcilable, preventing duplicated work or silent omission following interruption.

### 5.5 Host Responsibilities

The host maintains the dependency structure, resource allocation, execution sequencing, durable state and authoritative completion records.

It also maintains bounded retry policies, no-progress detection, interruption recovery and resource accounting.

The model contributes cognition within assigned responsibilities. It does not become the authoritative keeper of workflow state merely by participating in the workflow.

## 6. Resource-Aware Inference Allocation

Each inference step receives an allocation based on the practical computational envelope of the selected model and runtime.

Where supported, the host should measure the actual rendered prompt using the relevant tokenizer, including system instructions, chat-template overhead, source material, task metadata and required intermediate artifacts.

Configured completion capacity and an appropriate safety margin are then reserved.

Where exact token measurement is unavailable, conservative estimation may be used, with the estimation method made visible to the operator.

The purpose of this calculation is not to maximise context-window occupancy.

Rather, it is to provide sufficient computational room for the assigned cognitive operation and its expected output.

When a proposed step cannot reasonably fit within the available envelope, the host may:

1. Reduce the amount of source material assigned to that step.
2. Decompose its responsibilities further where meaningful.
3. Substitute an appropriate model or runtime with human authorisation.
4. Report that the task cannot proceed under the current constraints.

Required information and output quality should not be silently sacrificed merely to satisfy an arbitrary allocation.

**When a task exceeds the available inference envelope, extend the workflow before compromising the task.**

## 7. Graceful Degradation and Conventional Inference

The proposed architecture is not intended to replace conventional inference in all circumstances.

Three execution modes are envisaged.

| Mode | Description |
|---|---|
| Full decomposition | Distinct responsibilities are assigned to separate inference stages. |
| Partial decomposition | Related responsibilities are grouped into appropriately bounded stages. |
| Conventional inference | The undertaking is executed through a single model invocation. |

A conventional inference can be represented as a workflow containing one inference step.

This permits all three execution strategies to coexist within a common host architecture.

Where a model performs poorly under a decomposed arrangement, responsibilities may be regrouped or the workflow may fall back to conventional execution, provided the resulting allocation remains feasible.

Fallback may occur at the individual stage level rather than requiring abandonment of the entire undertaking.

This approach recognises that cognitive decomposition is not universally beneficial. Some tasks are inherently coupled, some models may respond poorly to intermediate artifacts, and some undertakings are sufficiently simple that additional orchestration would introduce unnecessary overhead.

The objective is to expand available execution strategies without removing existing ones.

## 8. Model Inclusion and the Accessibility Threshold

A model's suitability for a particular domain is frequently evaluated through its ability to complete representative end-to-end tasks.

However, failure at the complete undertaking does not necessarily establish failure at every constituent operation.

A small model may struggle to independently implement a complex software feature while remaining capable of interpreting a compiler diagnostic, modifying a bounded function or extracting relevant information from a source file.

Through decomposition, model participation may be evaluated at the level of individual cognitive responsibilities.

This potentially changes the inclusion threshold from:

*Can this model complete the entire undertaking?*

To:

*Which constituent operations can this model perform reliably?*

Such a distinction may expand the practical utility of smaller models, older models and resource-constrained local computing environments.

It also permits heterogeneous workflows in which different models contribute according to their demonstrated capabilities.

The same model may perform every stage sequentially, or multiple models may contribute to a shared undertaking through persistent artifacts and host-managed coordination.

This does not eliminate minimum competence requirements. A model incapable of performing a necessary cognitive operation cannot be assumed to acquire that capability merely through decomposition.

Nevertheless, it may reduce the extent to which simultaneous task responsibilities unnecessarily exclude otherwise useful models.

## 9. Time as an Available Computational Resource

Computational systems frequently prioritise reduced execution time.

While appropriate for latency-sensitive applications, this preference need not be imposed uniformly across all cognitive workloads.

For many undertakings, particularly research, software development, document examination and local content generation, the human may willingly exchange additional execution time for improved outcomes.

Host-managed decomposition provides a mechanism through which this exchange can occur.

Rather than compressing an entire undertaking into a constrained invocation, the host can coordinate multiple adequately provisioned invocations over a longer period.

The hardware determines how much work can be performed within an individual computational envelope. It need not automatically determine the total amount of work permitted across the undertaking.

Additional time is not costless. Electricity consumption, hardware utilisation, provider charges and orchestration overhead remain relevant.

However, these costs should be made visible and evaluated against the intended outcome rather than silently prioritised over it.

The human should retain meaningful authority over this trade-off.

## 10. Efficiency Beyond the Individual Inference

A distinction can be drawn between inference efficiency and workflow efficiency.

**Inference efficiency** concerns the resources required to process and generate information within an individual model invocation.

**Workflow efficiency** concerns the resources required to convert computational expenditure into a satisfactory completed undertaking.

These measurements are related but not interchangeable.

Reducing the resource consumption of individual inferences may produce poor overall efficiency if inadequate outputs necessitate repeated correction, contextual reconstruction or complete task restarts.

Conversely, additional planned inference stages may improve overall efficiency if they reduce failed attempts, redundant processing or the need for unnecessarily expensive models.

Potential mechanisms include:

- Allocating model capacity according to individual cognitive responsibilities.
- Retaining validated intermediate outputs.
- Recovering from the point of failure rather than restarting the undertaking.
- Reducing irrelevant context carried between invocations.
- Separating deterministic host operations from probabilistic model operations.
- Introducing targeted verification before downstream work proceeds.

The relevant economic measurement therefore extends beyond tokens per response.

It includes the total computational expenditure, elapsed time, intervention requirements and correction costs associated with achieving a satisfactory outcome.

**Optimise the undertaking, not merely the inference.**

## 11. Local, Cloud and Hybrid Applications

Although the proposed architecture is particularly relevant to resource-constrained local inference, its principles are not exclusive to local computing.

Cloud systems may benefit from assigning routine operations to less expensive models while reserving higher-capability inference for responsibilities requiring it.

Persistent checkpoints may reduce repeated expenditure following execution failures. Carefully selected intermediate artifacts may also reduce unnecessary contextual overhead.

Hybrid systems could distribute responsibilities between local and cloud inference according to model capability, privacy requirements, resource availability and human-defined policy.

The architecture therefore represents a potential complement to existing improvements in model design, quantisation, inference acceleration and context management.

These approaches need not compete. Improvements to the underlying models and runtimes may compound with improvements to the organisation of cognitive work surrounding them.

Whether such arrangements produce net resource savings depends upon the workload, model selection, artifact overhead and effectiveness of the decomposition.

The architecture provides a mechanism through which these trade-offs may be investigated rather than assuming a universal efficiency advantage.

## 12. Illustrative Application: Software Development

Software development provides a useful domain for evaluating host-managed cognitive decomposition due to the availability of external validation mechanisms.

A conventional coding inference may be responsible for interpreting requirements, examining architecture, planning changes, generating code and evaluating correctness.

A decomposed workflow could instead distribute these responsibilities as follows:

| Inference responsibility | Resulting artifact |
|---|---|
| Interpret human intent | Requirements and constraints |
| Examine existing implementation | Architecture and dependency findings |
| Determine necessary changes | Bounded implementation plan |
| Implement a specific change | Candidate patch |
| Examine implementation | Review findings |
| Interpret mechanical validation | Compiler or test failure analysis |
| Correct identified failures | Revised candidate patch |

The host retains the relationships between these artifacts and the original undertaking.

Compilers, automated tests, linters and deterministic validation mechanisms provide external evidence that may inform subsequent inference stages.

This arrangement potentially allows models with limited end-to-end coding competence to participate in narrower software development operations.

It also permits failure attribution at a more granular level. Rather than observing only that a coding task failed, researchers may investigate whether the failure originated in requirement interpretation, architecture examination, implementation or verification.

## 13. Architectural Origin and Initial Implementation

The present proposition emerged during development of a browser workspace within Chatty-Cog, a local-first human–LLM collaboration environment developed by Fractal Media Infrastructure.

The initial browser functionality introduced a practical requirement for examining source material that could exceed the context capacity of an individual inference.

A generic long-document review mechanism was consequently developed around persistent review sessions, bounded source retrieval, scratchpad notes, shared model resource budgeting and host-confirmed checkpoints.

The emerging implementation distinguishes retrieved material from committed review progress. Source identity, pending ranges and persisted checkpoint notes provide the basis for interruption recovery.

This mechanism addresses continuity at the document level.

The subsequent architectural observation was that the same principle could be applied within the cognitive examination of each retrieved range.

Instead of assigning extraction, interpretation, reasoning and synthesis to a single inference, these responsibilities could themselves become bounded workflow steps with persistent handoffs.

The long-document reader therefore provides an initial application through which a more generic host-level inference-workflow architecture may be developed.

At the time of writing, the durable document review mechanism has an initial implementation. The broader generic workflow architecture and its proposed performance advantages remain under development and have not yet been established through controlled comparative evaluation.

## 14. Relationship to Existing Approaches

The proposed architecture intersects with established approaches to computational task decomposition, prompt chaining, hierarchical planning, model routing, external memory, agent orchestration and durable workflow execution.

It does not claim that sequential model invocation, intermediate artifact persistence or task decomposition are individually novel concepts.

The intended contribution is the architectural consolidation and explicit framing of these mechanisms around several combined principles:

- Distinguishing individual inference limits from whole-task limits.
- Treating cognitive workload granularity as a configurable resource-management variable.
- Retaining deterministic host authority over progress and continuity.
- Supporting model inclusion at the level of bounded cognitive contributions.
- Preserving conventional inference as a graceful fallback.
- Evaluating efficiency at the level of satisfactory completed undertakings.

A subsequent literature review should establish the relationship between this framework and existing research, identify overlapping implementations and clarify the extent of any distinctive contribution.

## 15. Proposed Empirical Evaluation

The central hypotheses require controlled evaluation before claims of improved performance, accessibility or efficiency can be established.

A proposed experimental design would compare identical models, hardware configurations and task requirements across multiple execution strategies.

### 15.1 Comparison Conditions

| Condition | Execution strategy |
|---|---|
| A | Conventional single-inference execution |
| B | Conventional execution with iterative correction |
| C | Host-managed partial decomposition |
| D | Host-managed full decomposition |
| E | Decomposition with dedicated verification stages |

### 15.2 Evaluation Domains

Initial evaluation may include document examination, software development, structured information extraction and scenario generation.

Tasks should vary in complexity, degree of interdependence and required context capacity.

Models should span multiple capability levels and resource requirements.

### 15.3 Measurement Criteria

Evaluation should record:

- Task completion rate.
- Output correctness and completeness.
- Total input and output token consumption.
- Elapsed execution time.
- Number of inference calls.
- Human intervention requirements.
- Recovery expenditure following failure.
- Hardware utilisation and energy consumption where measurable.
- Provider expenditure where applicable.
- Error propagation between stages.

Where possible, experiments should include both matched-resource comparisons and comparisons allowing each execution strategy to pursue satisfactory completion within an explicitly bounded resource policy.

### 15.4 Research Questions

The proposed evaluation should investigate:

1. Whether decomposition improves outcomes under constrained individual inference budgets.
2. Whether smaller models become capable of contributing to undertakings previously considered unsuitable for them.
3. Whether planned additional inference reduces unplanned correction and recovery expenditure.
4. Which cognitive responsibilities benefit from separation and which benefit from grouping.
5. Whether total task efficiency improves after accounting for orchestration overhead.
6. Under which circumstances conventional inference remains preferable.

Negative results should be retained as evidence of architectural boundaries rather than treated solely as implementation failures.

## 16. Limitations and Failure Modes

Host-managed cognitive decomposition introduces its own challenges.

Intermediate artifacts may omit important information, preserve incorrect interpretations or introduce anchoring effects into subsequent stages.

Some cognitive operations may be too interdependent to separate effectively. Additional invocations may increase processing overhead without producing corresponding improvements.

Smaller models may remain incapable of performing necessary operations even when those operations are narrowly bounded.

Persistent notes may themselves eventually exceed practical context capacity, requiring selective retrieval, further decomposition or carefully managed consolidation.

Workflow planning and validation also introduce complexity. Poorly designed completion criteria may permit superficially satisfactory artifacts to advance despite substantive deficiencies.

The architecture must therefore preserve access to original evidence, support independent examination where appropriate, expose blocked conditions and prevent unbounded decomposition or repeated no-progress execution.

Graceful fallback remains essential.

The proposition is not that decomposition universally improves inference, but that it provides an additional architectural mechanism through which limitations may be accommodated and investigated.

## 17. Governance and Human Authority

Increasing the scope of a computational undertaking does not require a corresponding increase in model autonomy.

Host-managed workflows can retain existing permission boundaries, human approval requirements and restrictions upon external actions.

Decomposition must not independently grant additional authority.

The host should expose workflow objectives, progress, resource consumption, intermediate artifacts and relevant failure conditions to the human.

Pause, cancellation and intervention should remain available.

Where workflow operations require authorisation, checkpoint advancement must respect those requirements.

This distinction is important because expanded effective capability can otherwise become conflated with expanded operational freedom.

A system may become capable of accomplishing more through improved orchestration while retaining the same permission boundaries.

The proposed architecture seeks to increase useful computational capacity without making the model the authoritative owner of the undertaking.

## 18. Conclusion

The computational limitations of individual LLM inferences need not automatically define the limits of the cognitive undertakings in which those inferences participate.

Through host-managed cognitive decomposition, persistent intermediate artifacts, explicit dependencies and recoverable checkpoints, multiple bounded model invocations may contribute to a larger undertaking without requiring its complete execution within one inference envelope.

The architecture introduces cognitive workload granularity as an additional variable alongside model capacity, context length, hardware resources and inference efficiency.

Its potential benefits extend across local, cloud and hybrid computing, with particular relevance to model inclusion, resource-constrained hardware, targeted failure recovery and the efficiency of complete task execution.

These benefits require empirical demonstration. Decomposition introduces overhead and may be unsuitable for particular models or tightly coupled cognitive responsibilities. Conventional inference must therefore remain available as a legitimate execution strategy.

Nevertheless, the proposition offers an alternative to treating increased model capacity or increasingly restrictive inference allocations as the primary responses to computational limitations.

Rather than asking every individual inference to accommodate the entire undertaking, the surrounding architecture may accommodate the undertaking through appropriately provisioned inferences.

The human retains authority over the objective. The host maintains continuity. The model contributes bounded cognition.

**Smart hosts, better workflows.**

The inference is the unit of execution. The undertaking is the unit of work. The satisfactory outcome is the unit against which efficiency should ultimately be evaluated.
