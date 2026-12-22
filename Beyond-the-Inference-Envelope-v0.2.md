# Beyond the Inference Envelope — v0.2

## Temporal Resource Allocation and the Case for Horizontally Scalable Computational Architectures

**Fractal Media Infrastructure — Instance001**  
**22 December 2026**  
**Status:** Architectural proposition and research framework  
**Relationship to v0.1:** Additive extension

---

## Abstract

Version 0.1 of *Beyond the Inference Envelope* proposed host-managed cognitive decomposition as an alternative to exclusive reliance on model-centric resource scaling. By separating the undertaking from the individual inference, computational responsibilities may be distributed across multiple bounded execution stages, with continuity maintained through host-managed artifacts, dependencies and checkpoints.

This extension examines a broader implication of that proposition: the deliberate redistribution of computational resource demand across time, and the potential influence of such an architecture upon future model and runtime development.

Where computational workloads permit, extending execution duration may allow reductions in peak simultaneous resource requirements. This introduces an additional scaling axis through which computational accessibility might be improved without necessarily increasing the physical capacity of the underlying hardware.

More significantly, the availability of host architectures capable of supporting extended, decomposed execution may provide an incentive for future models and runtimes to be deliberately designed around temporal resource allocation rather than predominantly around instantaneous computational capacity.

This paper does not establish that all computational workloads are amenable to such redistribution. It proposes that the relationship between execution duration, peak resource demand, computational organisation and successful task completion warrants greater architectural and empirical attention.

---

## 1. Extension of the Original Proposition

The foundational proposition established in v0.1 was that the individual inference need not constitute the entire unit of work.

An undertaking exceeding the practical inference envelope of a model may instead be decomposed into multiple bounded cognitive responsibilities, with the host maintaining continuity between them.

This allows the undertaking to extend beyond the limitations of an individual invocation without necessarily requiring an increase in the model's instantaneous context capacity.

The present extension asks whether the underlying principle has broader applicability.

Rather than considering only how much cognitive work can be distributed across multiple inferences, we may also consider how computational resource requirements themselves can be distributed across an extended execution period.

The distinction is important.

Cognitive decomposition concerns the organisation of responsibilities.

Temporal resource allocation concerns the organisation of resource demand.

Although these mechanisms are not identical, they may operate together within a common host-managed architectural framework.

---

## 2. The Vertical Scaling Assumption

Contemporary computational development frequently addresses increasingly demanding workloads through increases in available computational capacity.

These increases may include:

- Greater system memory.
- Greater video memory.
- Increased model context capacity.
- Faster processing hardware.
- Additional parallel computational resources.
- Larger or more capable models.

Such improvements are legitimate and valuable. However, exclusive reliance upon them creates an accessibility problem.

When a workload exceeds the instantaneous resource capacity of a system, the user may be excluded from performing that workload entirely, irrespective of their willingness to tolerate longer execution times.

A user possessing insufficient memory to complete a computational operation cannot necessarily compensate by allowing that operation to run overnight.

The execution architecture may not provide a mechanism through which additional time can be exchanged for reduced peak resource demand.

Consequently, the exclusion is not always determined solely by the total computational work required. It may also be determined by how that work has been organised.

This distinction provides an opportunity for further investigation.

---

## 3. Horizontal Scaling Along the Temporal Axis

For the purposes of this extension, horizontal scaling refers specifically to the distribution of computational work along the temporal axis.

This usage is distinct from the conventional infrastructure definition of horizontal scaling through the addition of computational nodes.

Vertical scaling increases the instantaneous computational capacity available to an undertaking.

Temporal horizontal scaling extends the period across which the undertaking may be performed, potentially reducing the amount of computational capacity required simultaneously.

The proposed distinction is therefore between:

- Increasing the resources available at a given moment.
- Increasing the duration across which available resources may be utilised.

These approaches need not be mutually exclusive.

A computational system may employ vertical scaling, temporal horizontal scaling or a combination of both.

The appropriate balance may depend upon the workload, available hardware, runtime capabilities, acceptable execution duration and required outcome quality.

The objective is not to establish temporal scaling as universally preferable.

It is to establish it as an architectural consideration deserving explicit attention.

---

## 4. Peak Resource Demand as an Accessibility Barrier

Consider a computational workload whose peak memory requirement marginally exceeds the available memory of a user's system.

Under a conventional execution arrangement, the workload may terminate with an out-of-memory error.

The difference between successful and unsuccessful execution may be relatively small in absolute resource terms, yet absolute in practical outcome.

The user receives no completed result.

Where the computational dependencies permit, an alternative execution arrangement might redistribute some of that resource demand through:

- Sequential execution of otherwise overlapping operations.
- Temporary persistence of intermediate representations.
- Selective unloading and reloading of computational components.
- Recomputation in place of persistent memory residency.
- Offloading between computational and storage resources.
- Finer-grained execution and recovery boundaries.

Many such techniques already exist independently across computational disciplines.

The proposition advanced here is not that these individual mechanisms are novel, but that their deliberate coordination within a host-managed, resource-aware architecture may provide a more general means of improving computational accessibility.

The desired transformation is from a resource demand profile that exceeds the available hardware ceiling to one that remains beneath it for a longer execution period.

This transformation may increase total computation, storage activity, energy consumption or execution duration.

Nevertheless, where the alternative is unsuccessful execution, these costs may constitute an acceptable exchange.

---

## 5. Execution Duration as an Allocatable Resource

Time is frequently treated as a cost to be minimised.

However, from the perspective of computational accessibility, time may also be treated as a resource that can be deliberately allocated.

A user unable to purchase additional hardware may nevertheless possess substantial discretionary execution time.

An overnight operation, for example, may be entirely acceptable where interactive latency is not required.

This introduces a distinction between computational efficiency and computational attainability.

An execution arrangement that completes a workload more slowly may be less efficient according to conventional throughput measurements while being substantially more valuable to a resource-constrained user.

An impossible six-hour operation is not preferable to a successful eighteen-hour operation merely because its nominal execution duration is shorter.

The relevant measurement must include successful completion.

This does not imply that time is without cost. Extended execution may incur additional electricity consumption, hardware wear, operational delays and opportunity costs.

Rather, it suggests that execution duration should be treated as a configurable trade-off rather than an invariably undesirable quantity.

---

## 6. Cognitive Resource Allocation Within Extended Workflows

The host-managed cognitive decomposition proposed in v0.1 provides one mechanism through which additional execution duration may be allocated productively.

A conventional inference may require a model to interpret a request, examine supporting information, reason about constraints, formulate an execution strategy and produce a final deliverable within a shared resource envelope.

Decomposition allows these responsibilities to be assigned independent inference budgets.

A particularly demanding responsibility may therefore receive a greater proportion of the undertaking's available cognitive resources without requiring all surrounding responsibilities to occupy the same inference context.

This creates the possibility of more deliberate allocation of cognitive effort.

Routine responsibilities may be completed through relatively inexpensive inference operations, while difficult or resource-sensitive responsibilities may receive additional passes, larger output allowances, more extensive verification or alternative model selection.

The resulting workflow may consume more aggregate tokens than a conventional single-inference approach.

However, aggregate token consumption alone is insufficient to determine whether the workflow is advantageous.

Relevant considerations include:

- Whether the undertaking completes successfully.
- Whether expensive downstream operations are avoided or improved.
- Whether failure recovery becomes less costly.
- Whether smaller models can participate effectively.
- Whether peak resource requirements remain within practical hardware limits.

Additional cognitive expenditure may therefore be justified where it improves the attainability or reliability of the wider undertaking.

---

## 7. Beyond LLM Inference

Although the original proposition concerns LLM inference, the broader architectural principle may extend to other computational workloads.

Potential domains include:

- Generative image and video production.
- Model fine-tuning and adapter training.
- Scientific computation.
- Large-scale document processing.
- Simulation and procedural generation.
- Multistage software development and verification.

The mechanisms required will differ between domains.

For example, an LLM's inference budget cannot directly substitute for the memory required by a neural network training operation.

Similarly, decomposing a natural-language planning task does not automatically make an otherwise infeasible training forward or backward pass executable.

Actual reductions in training memory requirements depend upon the mathematical structure of the workload and the capabilities of the training runtime.

Nevertheless, host-managed cognitive workflows may assist in identifying, configuring and coordinating supported execution strategies.

More importantly, the existence of a host capable of accommodating extended execution may create a useful foundation for future runtimes that expose finer-grained computational controls.

The broader proposition is therefore architectural rather than dependent upon a single computational mechanism.

---

## 8. Motivating Example: Resource-Constrained Model Training

A practical motivating example arises from FMI's development of Chatty-LoRA, a local model-training utility.

During prior experimentation with a Wan 2.1 14B LoRA training workload, execution approached the practical resource limits of the available hardware but did not successfully complete.

The experience illustrates the distinction between a workload being inaccessible under a particular execution arrangement and its accessibility under every possible arrangement.

It is not presently established that this specific workload can be completed on the same hardware through temporal resource redistribution.

Nor does this paper establish that the required runtime capabilities currently exist in a compatible form.

However, the example provides a useful research question:

> Where a computational workload narrowly exceeds the instantaneous resource capacity of available hardware, to what extent might alternative execution arrangements permit successful completion through increased execution duration?

A successful outcome would not necessarily require the workload to become faster.

It would require the workload to become attainable.

The example should therefore be understood as motivation for investigation rather than empirical validation of the proposed architecture.

---

## 9. The Upstream Design Incentive

Perhaps the most significant implication of temporal resource allocation concerns not the accommodation of existing models and runtimes, but the potential design of future ones.

Software and computational architectures are developed in response to the environments in which they are expected to operate.

Where the surrounding ecosystem predominantly rewards short execution duration, high throughput and large instantaneous computational capacity, model and runtime development will naturally tend to prioritise those characteristics.

However, an ecosystem capable of supporting durable, extended, resource-aware execution may introduce an additional design incentive.

Future model and runtime developers could deliberately investigate architectures that:

- Expose finer-grained computational execution boundaries.
- Permit intermediate state to be persisted and recovered.
- Reduce simultaneous memory residency requirements.
- Support configurable resource ceilings.
- Exchange recomputation or execution duration for reduced peak memory demand.
- Accommodate extended execution without compromising required outcome characteristics.

For LLMs, this may include improved suitability for bounded cognitive responsibilities and host-maintained continuity.

For training and generative runtimes, it may include more flexible scheduling, resource residency and intermediate execution controls.

The mechanisms need not be identical for the architectural incentive to remain applicable.

A runtime designed from its inception to accommodate extended execution may expose opportunities unavailable to a host attempting to retrofit temporal resource allocation onto a comparatively rigid execution mechanism.

This creates the possibility of a reciprocal developmental relationship between hosts, runtimes and models.

---

## 10. The Architectural Feedback Loop

The proposed relationship may be expressed as a developmental sequence:

1. Hosts become capable of maintaining undertakings across extended and decomposed execution.
2. Existing computational workloads are examined for opportunities to redistribute resource demand.
3. Practical benefits and limitations are established through experimentation.
4. Runtime developers gain an additional incentive to expose resource-aware execution controls.
5. Model developers gain an additional architectural environment for which to optimise.
6. Improved runtime and model capabilities expand the range of undertakings accessible through resource-aware hosts.

This feedback loop remains hypothetical.

Its significance lies in the possibility that host development may influence the design priorities of computational systems further upstream.

The host is no longer considered merely a passive interface to a fixed model capability.

It becomes part of an architectural environment that may help determine which future computational capabilities are worth developing.

---

## 11. Resource Profiles Rather Than Singular Hardware Thresholds

A potential consequence of this approach is a change in how computational requirements are communicated to users.

Rather than presenting a single minimum hardware specification for a workload, future models and runtimes might expose multiple validated execution profiles.

An illustrative example is presented below.

| Execution profile | Peak VRAM requirement | Estimated completion time |
|---|---:|---:|
| Performance | 32 GB | 4 hours |
| Balanced | 16 GB | 10 hours |
| Accessibility | 8 GB | 28 hours |

*These figures are entirely hypothetical and do not represent measured results or requirements for any existing model or training workload.*

The purpose of the example is to illustrate a different relationship between hardware capacity and computational attainability.

Where supported, hardware requirements may become points along a resource-duration trade-off curve rather than a singular exclusionary threshold.

Such profiles would need to account for additional constraints, including system memory, storage requirements, energy consumption, workload configuration and outcome quality.

A lower peak VRAM requirement would not necessarily imply a lower total system resource requirement.

Nevertheless, explicit execution profiles could provide users with greater agency over which resources they are willing and able to exchange.

---

## 12. Implications for Computational Accessibility

The ability to exchange execution duration for reduced peak resource demand may be particularly valuable to individuals and organisations operating under financial or infrastructural constraints.

Such users may possess adequate time and storage but lack access to expensive computational hardware.

Under conventional hardware-dependent scaling arrangements, their participation may be limited by purchasing capacity.

Temporal resource allocation introduces the possibility of additional participation pathways.

A researcher may tolerate an overnight experiment.

An independent developer may tolerate a weekend training run.

A small organisation may prioritise successful local execution over interactive performance.

In each case, the acceptable resource trade-off differs from that of a commercial service optimising for high-volume, low-latency delivery.

This suggests that computational architectures optimised for commercial throughput may not necessarily be optimised for broad accessibility.

Both objectives are legitimate.

The availability of alternative execution profiles could allow them to coexist without requiring all users to adopt the same resource priorities.

---

## 13. Implications for Cloud Infrastructure

Temporal resource allocation is not exclusively a local computing proposition.

Cloud infrastructure may also benefit from more explicit separation between total computational work and peak simultaneous resource demand.

Where workloads are not latency-sensitive, providers might investigate:

- Deferred execution during periods of lower demand.
- Sequential allocation of expensive computational resources.
- Persistent intermediate artifacts allowing workloads to release resources between stages.
- Selective assignment of higher-capacity hardware to operations that genuinely require it.
- Lower-cost execution profiles for users willing to accept extended completion times.

These approaches may already exist in various forms within distributed computing and infrastructure scheduling.

Their inclusion here concerns their relationship to the wider host-managed undertaking.

The appropriate optimisation target would include the total cost and resource consumption associated with successful completion, rather than merely the performance of individual execution stages.

Potential benefits must be evaluated against scheduling overhead, storage costs, resource fragmentation, repeated computation and service reliability.

---

## 14. Architectural Requirements

The proposed extension reinforces several architectural requirements established in v0.1.

A host supporting temporal resource allocation should be capable of distinguishing between the undertaking, its constituent operations and individual execution attempts.

It should retain durable state, maintain explicit dependencies, preserve relevant artifacts and recognise incomplete or failed operations without falsely reporting successful completion.

Additional requirements may include:

- Resource accounting across multiple computational stages.
- Configurable practical resource ceilings.
- Explicit representation of runtime capabilities and limitations.
- Scheduling of resource-intensive operations.
- Safe persistence and recovery of intermediate state.
- Recalculation of resource availability before subsequent operations.
- Clear communication of expected duration and resource trade-offs.
- User-controlled cancellation, continuation and approval boundaries.

Where a runtime does not expose the controls required for temporal resource redistribution, the host must not represent those capabilities as available.

Unsupported execution strategies should remain explicitly unsupported.

The architecture should be receptive to future capabilities without fabricating present ones.

---

## 15. Proposed Empirical Investigation

Future investigation should examine temporal resource allocation independently and in conjunction with the cognitive decomposition proposed in v0.1.

A comparative methodology could include:

**Condition A — Conventional execution**

The workload is performed using its ordinary execution arrangement.

**Condition B — Resource-constrained conventional execution**

The same workload is attempted under a reduced practical hardware ceiling.

**Condition C — Temporally redistributed execution**

The workload is attempted under the same reduced ceiling using supported resource redistribution mechanisms.

**Condition D — Host-managed adaptive execution**

The workload is performed through a resource-aware host capable of coordinating supported execution stages, persistence, recovery and resource allocation.

**Condition E — Purpose-designed temporal execution**

Where available, a runtime or model deliberately designed for temporal resource allocation is evaluated under equivalent constraints.

Relevant measurements should include:

- Successful workload completion.
- Peak and average system memory consumption.
- Peak and average video memory consumption.
- Total execution duration.
- Storage requirements and transfer activity.
- Aggregate computational expenditure.
- Energy consumption.
- Recovery overhead.
- Outcome quality and fidelity.
- Human intervention requirements.

Where cognitive workflows contribute to execution planning, their token consumption and computational costs should also be included.

Comparisons must distinguish between changes in execution organisation and changes in the underlying workload.

Reducing training resolution, dataset size or required output quality may reduce resource demand, but does not necessarily demonstrate that an equivalent undertaking has been redistributed across time.

Both matched-outcome and explicitly documented quality-trade-off comparisons may be useful, provided they are not conflated.

---

## 16. Limitations and Boundary Conditions

Temporal resource allocation is not universally applicable.

Some computational operations possess irreducible simultaneous resource requirements under a given mathematical formulation and runtime implementation.

Additional execution time cannot automatically overcome such requirements.

Furthermore, resource redistribution may introduce substantial overhead through repeated computation, storage access, component reloading and coordination.

Extended execution may increase energy consumption or create unacceptable operational delays.

Certain modifications to training or inference execution may also affect numerical behaviour, convergence characteristics or output quality.

These effects must be investigated rather than assumed absent.

The proposition does not imply that every workload can eventually be performed on arbitrarily limited hardware.

It instead identifies a research direction concerned with determining which resource requirements are fundamental, which arise from current execution arrangements, and which might be altered through future architectural development.

The distinction between theoretical possibility, runtime support and empirically demonstrated capability must remain explicit.

No controlled comparative results are presented in this extension, and no comprehensive literature review has yet been undertaken.

---

## 17. Relationship to FMI's Current Implementation

FMI's immediate implementation direction remains the bounded host-managed cognitive workflow architecture described in v0.1.

The initial practical consumer is long-document review within Chatty-Cog, using durable logical steps, execution attempts, artifacts, dependencies and checkpoints.

The broader temporal resource allocation proposition does not expand the immediate implementation scope.

Instead, it provides architectural context for future development across FMI's software ecosystem, including Chatty-Art, Chatty-LoRA and other computationally demanding applications.

The intention is to avoid unnecessarily embedding assumptions that would prevent future exploitation of finer-grained runtime capabilities.

Practical implementation should remain grounded in supported operations, measurable requirements and explicit user authority.

The architecture may be prepared for future opportunities without requiring those opportunities to be realised prematurely.

---

## 18. Conclusion

Version 0.1 of *Beyond the Inference Envelope* proposed that the undertaking should not be unnecessarily constrained by the resource envelope of an individual inference.

This extension advances a related proposition: that computational attainability should not be unnecessarily constrained by the instantaneous resource profile of a conventional execution arrangement.

Where computational dependencies and runtime capabilities permit, additional execution duration may provide an alternative means of accommodating resource-intensive workloads.

The immediate opportunity concerns the redistribution of existing computational work.

The longer-term opportunity concerns the possibility of influencing how future models and runtimes are designed.

An ecosystem capable of accommodating extended, durable and resource-aware execution may provide an incentive to develop computational architectures that prioritise temporal flexibility alongside conventional performance improvements.

Such an approach would not eliminate the value of larger models, faster hardware or increased computational capacity.

It would establish an additional scaling axis through which progress might occur.

For users whose primary constraint is hardware affordability rather than execution duration, this distinction may be particularly consequential.

The question is not merely how quickly a computational undertaking can be completed on increasingly capable hardware.

It is also how much computational work can be made attainable through more deliberate organisation of the resources already available.

**Where vertical capacity is constrained, investigate horizontal opportunity.**

**Optimise the undertaking, not merely the execution interval.**

---

### Version Record

**v0.1 — 22 December 2026**

Established host-managed cognitive decomposition, persistent workflow continuity, practical inference resource allocation and undertaking-level optimisation as an architectural research direction.

**v0.2 — 22 December 2026**

Extended the proposition to temporal resource allocation, peak resource demand redistribution, computational accessibility, configurable execution profiles and the potential upstream influence of resource-aware host architectures upon future model and runtime design.

---

*Fractal Media Infrastructure — Instance001*

*Smart hosts. Better workflows. Broader computational participation.*
