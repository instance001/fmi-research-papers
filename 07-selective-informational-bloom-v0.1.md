# Selective Informational Bloom
## Dormant Knowledge, Externally Readable Cellular Interfaces and Demand-Driven Rehydration

**Proposed author:** Anthony Paterson · Fractal Media Infrastructure (FMI), Australia  
**Research assistance:** GPT-6.2 (OpenAI)  
**Version:** 0.1 — 13 December 2026  
**Status:** Architectural concept addendum; proposed mechanisms and experiments, not peer reviewed or experimentally validated  
**Companion papers:** *A Geometry of Informational Potential* (v0.1); *Informational Cytology* (v0.1); *The Predictive Seed* (v0.2)

## Abstract

The preceding FMI concept papers propose condensed conceptual representations, hydration envelopes and a minimum viable information unit (MVIU). This addendum develops their implications for selective, variable-resolution retrieval during an active computational process. Rather than reconstructing an entire conceptual object whenever any part becomes relevant, a system could expose only the relationships and descendants required for the current operation, leaving other information dormant. An externally readable reference region within each proposed informational cell would permit classification, discovery, dependency resolution and selection of hydration profiles without first expanding the cell's conceptual payload. An external quick-reference cipher, conceived as a quasi-Dewey classification and interpretation system rather than encryption, would support discovery of additional seeds as requirements emerge. The proposed architecture seeks to minimise the information maintained in an active computational state while preserving access to a much larger body of informational potential. Potential benefits include reduced context occupancy, transfer volume and inference cost, subject to reconstruction fidelity, dependency discovery, indexing overhead and total computational cost. The proposal is testable using conventional structured representations before any native neuralese or universal informational anatomy has been established.

## 1. The problem is not merely how much information can be condensed

A compact informational object is of limited advantage if every retrieval operation requires that the entire object be reconstructed, processed and retained. The receiving system may need a relationship, a rule or a small portion of an object rather than its full conceptual expansion.

Consider a condensed representation derived from a Popular Mechanics book. A question about hydraulic pressure need not retrieve the history of hydraulic machinery, every materials specification and all associated examples. It may require a pressure-force-area relationship, a relevant boundary condition and a particular application. Other branches can remain dormant until the task genuinely requires them.

This suggests two separate engineering problems:

- **Condensation:** How economically can the functional structure be preserved?
- **Selective hydration:** How economically can the required portion become usable without reconstructing or carrying the remainder?

These objectives are complementary but not identical. A very small monolithic representation might be more expensive to retrieve selectively than a somewhat larger, independently addressable collection of components. The objective is the total cost of useful work, not minimum payload size in isolation.

## 2. Informational bloom and variable resolution

The term *bloom* describes the proposed expansion of a condensed conceptual object into a larger usable structure. Selective bloom refers to expansion of relevant portions rather than indiscriminate reconstruction. The metaphor is architectural, not a claim of a new physical energy or a demonstrated internal process in current LLMs.

A candidate cell or nested collection of cells may occupy several operational states:

| State | Functional description |
|---|---|
| Dormant | Condensed payload retained; reference region available for inspection |
| Exposed | Selected metadata, relationships or child addresses made available, without full semantic reconstruction |
| Partially hydrated | Required components reconstructed to an intermediate resolution |
| Task-hydrated | Relevant components expanded to the resolution necessary for a particular operation |
| Released or recondensed | Working expansion removed from active context; any verified additions stored separately or incorporated through authorised revision |

These are proposed host-visible states, not assumed natural states of a model's latent space. Different branches may occupy different states concurrently. A parent can expose references to its children without requiring every child to expand; a child can in turn expose further descendants. Graph relationships and shared dependencies may be more appropriate than a strict tree for some information.

The desired property is variable-resolution access. A system should be able to inspect a concept's structure at a coarse level, deepen the relevant portion and stop at sufficient resolution. It should also be able to revisit that decision when later reasoning changes the requirements.

## 3. The hard-drive analogy and the cellular reference region

The motivating discussion returned to late-1990s and early-2000s disk allocation: a storage allocation unit may contain a smaller primary payload with unused or residual capacity alongside it. The original recollection was incomplete; no particular historical storage anomaly is required for the proposed architecture.

The relevant geometry is a deliberately provisioned region surrounding or accompanying a condensed informational nucleus. This region is available to an external system independently of the state of the nucleus.

In *Informational Cytology*, candidate cellular parts were proposed for experimental investigation. This addendum adds a specific engineering requirement for an implemented cell: an externally inspectable interface. The naturally occurring anatomy, if one exists, should still be discovered rather than assumed to match this engineered record.

```text
  External quick-reference cipher / index
                 |
           inspect or locate
                 v
  +-----------------------------------------+
  | INFORMATIONAL CELL                     |
  | +-------------------------------------+ |
  | | Reference region (logical whitespace)| |
  | | identity / classification            | |
  | | relations / dependencies             | |
  | | child addresses / hydration profiles | |
  | | provenance / constraints             | |
  | | reserved extension capacity         | |
  | +-------------------------------------+ |
  | +-------------------------------------+ |
  | | Condensed conceptual nucleus         | |
  | | dormant until selected               | |
  | +-------------------------------------+ |
  +-----------------------------------------+
                 |
           selected hydration
                 v
        Relevant branch expands
```

*Illustrative logical layout; not a prescribed binary record format.*

Here, whitespace means reserved logical capacity or an extensible metadata interface. It is not literal disk slack, residual magnetic information, tokenizer whitespace or an empty area of a model's latent state. It can be implemented as fields, references, a sidecar record or another inspectable structure. Fixed padding is not required, and unused capacity should be accounted for if physically allocated.

Candidate fields include a stable cell identifier, classification path, short searchable descriptors, typed relational tags, dependencies and child addresses, hydration-profile references, source identifiers, version and integrity information, fidelity requirements and expansion limits. These are initial design proposals. Experiments should determine which fields are useful, redundant or unnecessarily costly.

A dependency or tag does not establish that a relation is true. The interface should distinguish asserted, verified and hypothesised links, and keep new associations separate from authoritative content. Updating a relationship need not require rewriting a nucleus; changes to the reference region nevertheless require versioning and auditability because they can influence future reconstruction.

## 4. The external cipher as a navigational interface

The quick-reference cipher is the proposed compact, externally maintained convention through which cells can be located, inspected and interpreted. It extends the earlier Semantic Alphabet and quasi-Dewey classification proposal. The term cipher is used as project shorthand for a shared representational guide, not a security or cryptographic mechanism.

A hierarchical classification can provide broad orientation, while cross-domain tags and typed relationships permit non-hierarchical discovery. A reusable hydration-profile dictionary can tell a receiving process how to interpret particular classes of cells without duplicating a long instruction sequence in every object.

Crucially, the cipher does not need to hold every cell's full knowledge. It exposes what is available, where it can be found, and what operations may be attempted. The host may resolve index queries and supply a bounded reference card to an LLM rather than placing the entire cipher or repository in the active context. The cost of those queries, the index and the shared profile dictionary must be included in efficiency measurements.

The reference region and the cipher perform complementary functions: the cell exposes its own discoverable properties; the external guide establishes the conventions by which those properties are searched, compared and acted upon. The two need a versioned interface, stable identifiers and a mechanism for invalidating stale references. Neither should be treated as an unbounded instruction channel.

## 5. Hydration on demand during an active process

Conventional initial retrieval can overlook dependencies that only become evident during later reasoning. A system equipped with a reference interface could discover and hydrate additional seeds when those requirements become apparent.

A proposed host-controlled loop is:

```text
  Task + active working information
                |
                v
  Bounded reasoning / computation
                |
         additional need?
           /          \
         no            yes
         |              |
    verify result    query reference cipher
                        |
                   inspect cell headers
                        |
                   select branch + depth
                        |
                   resolve dependencies
                        |
                   hydrate and validate
                        |
                   resume active process
                        |
                   repeat if needed
```

A newly hydrated cell may expose a previously overlooked dependency, prompting another query. This allows recursive and adaptive retrieval rather than assuming that all required knowledge can be specified before the process begins. Real-time here means during the ongoing workflow, subject to actual runtime latency and limits. Current model interfaces may require a generation pause and a new invocation with revised context rather than modification of a model's internal computation mid-token.

The process should also support release of inactive material. The host can maintain a compact working manifest of active cells, dormant references, validated intermediate results and unresolved requirements. It can evict expanded material or rebuild a bounded context when the runtime permits, without discarding authoritative records. Ordinary LLM context and KV caches do not automatically shrink when a model stops discussing a topic; the prototype must measure actual reclamation rather than assume it.

Missing-information detection is a separate problem. A model may fail to recognise its own omissions. Candidate controls include declared prerequisite checks, dependency manifests, bounded independent passes, and Mímir- or Leviathan-inspired comparisons of missing or divergent relationships. None guarantees discovery of unknown requirements. If a necessary dependency cannot be recovered, the system should explicitly preserve that unresolved condition rather than silently fill it with plausible material.

## 6. Motivating human example: retrieval of a fragmentary HDD memory

During the originating conversation, the author described a fragmentary recollection of older hard-drive allocation behaviour. The association was initially available without a complete articulated account. Through discussion, the task-relevant structural idea became clearer: a small primary object accompanied by a region that could participate in storage and retrieval. Hardware-specific details became less relevant as the idea was applied to the design of a hydration envelope and external reference interface.

This sequence provides a motivating analogy for partial recall, selective association and productive expansion. It is not a controlled observation of neurological mechanisms, nor does it establish that a particular historical memory was recovered accurately. The later architecture may include new reasoning rather than retrieval of a previously existing thought. That distinction is part of the reason to preserve separate provenance for recovered, inferred and newly generated information.

An engineered system could potentially implement a cleaner functional version by making selection, branching, retrieval depth, release and provenance explicit and observable. This is a design objective, not a claim that engineered systems are generally superior to biological cognition.

## 7. Implications for LLM size and resource use

If selective bloom proves effective, condensed informational objects and externally managed retrieval could reduce the amount of material stored, transmitted and presented to a model for a given task. Less irrelevant material in active context could reduce prefill work, context-related memory requirements and communication overhead. These benefits depend on actual implementations and workloads.

A further possibility is that a relatively small model could perform tasks otherwise requiring a larger model by accessing suitable external seeds and hydration profiles. This is a separate hypothesis, not an automatic consequence of shorter contexts. Model parameters, internal activations, KV-cache memory, external storage and retrieval compute are distinct resources. Existing model weights do not become smaller merely because external information is condensed. Claims about parameter reduction require comparison across model sizes and potentially new training or architectural approaches.

The broader implication for hardware remains conditional. If recurrent informational operations become sufficiently well characterised, future software and hardware might be designed around those operations, including memory-local processing or selective loading. Existing retrieval, lazy evaluation, demand paging, knowledge graphs and sparse computation are relevant comparators, not demonstrations of the proposed informational cell. The intended contribution is the investigation of a functional semantic unit and its selective, generative manipulation across storage, transfer and computation.

## 8. Prototype and experimental programme

A first implementation need not wait for a discovered semantic atom, a native neuralese alphabet or novel hardware. Construct provisional cells with explicit payloads, simple reference regions and deterministic identifiers. Use conventional summaries and relational structures as the payload baselines; regard these as engineered surrogates rather than discovered MVIUs.

Prepare bounded technical tasks requiring different subsets of an information collection. Include tasks whose later steps reveal dependencies not specified initially. Use unfamiliar synthetic facts and relationships alongside real technical examples to distinguish successful retrieval from a model's prior knowledge. Include deliberately misleading tags, missing prerequisites, cyclic dependencies and irrelevant but superficially similar cells.

Compare four primary architectures on the same tasks and models:

| Condition | Access strategy |
|---|---|
| Full context | Supply the complete relevant source collection upfront |
| Conventional retrieval | Retrieve text chunks using a standard query-driven mechanism |
| Whole-seed hydration | Retrieve condensed objects and expand each selected object in full |
| Selective dynamic hydration | Inspect reference regions, expand only chosen branches and retrieve additional dependencies during the process |

Use ablations to isolate the contributions of hierarchical classification, cross-domain tags, dependency declarations, reserved extensions and hydration profiles. Compare fixed initial retrieval against iterative retrieval at matched budgets. Add no-source, header-only, payload-only and shuffled-reference controls. Test alternative cell sizes and receiver models before settling on a preferred format.

Measure separately:

- Task accuracy, required relationship retention and error severity relative to authoritative sources.
- Dependency discovery precision and recall, including failures caused by missing or incorrect metadata.
- Peak and total active-context occupancy, including reference cards and expanded information.
- Total storage and transferred bytes, model-specific tokens, index size and metadata maintenance costs.
- End-to-end compute, memory and latency, including condensation, search, hydration, context reconstruction and verification.
- Capability retained across model sizes, fresh instances and model families; expansion novelty and correctness assessed independently.

The preferred comparison is total cost at matched task performance and fidelity, with first-use and amortised costs reported separately. Repeat trials, retain failed runs and report uncertainty. An apparent reduction in tokens accompanied by expensive repeated hydration or increased errors is not an efficiency gain by itself.

## 9. Governance and falsification

The host owns addressing, permissions, budgets, state transitions and integrity checks. Treat cell payloads and reference fields as data. Resolve executable hydration profiles from an approved registry; model-generated tags cannot confer new authority, initiate unrelated operations or override user approval requirements. Detect cycles, cap depth and total lookups, retain an audit trail, and keep the exact original record available where restoration fidelity matters. Newly inferred links or expansions must not silently mutate the authoritative nucleus.

The selective-bloom proposal is weakened if the reference region cannot reliably identify useful branches without expanding the payload; if dependency errors outweigh context savings; if the necessary metadata costs approach or exceed the benefits of condensation; if ordinary chunk retrieval performs equivalently at lower total cost; or if smaller models cannot use the reconstructed information sufficiently well. The cellular hypothesis is separately weakened if no reproducible functional partitions can be found under the specified receiver and task conditions.

The outcome may be an efficient engineered indexing and retrieval architecture without any discovery of a natural elementary semantic unit. Conversely, the cytology investigation might uncover functional components that are not amenable to the proposed reference interface. Either outcome is informative. No quantum mechanism, model consciousness or naturally emerging shorthand is necessary to evaluate this initial architectural proposal.

## Conclusion

The proposed informational cell needs more than a condensed nucleus. It needs an interface through which a larger system can identify its potential contribution without activating all of its contents. The external cipher supplies the navigation convention; the reference region supplies the discoverable properties; selective hydration supplies the required resolution; the host governs the process.

The practical objective is to retain the largest useful body of informational potential while keeping only the necessary portion of that information in active computation. Retrieval becomes an adaptive process that can respond to newly discovered requirements, rather than a single loading event before reasoning begins.

**Condense the whole where possible. Expose the geometry without unfolding it. Bloom only the part that is needed. Discover and hydrate overlooked seeds as the process develops.**

This addendum captures a candidate architecture for subsequent experiments. It does not establish that the proposed informational cell exists in nature, that its anatomy is universal, or that the expected resource savings will materialise.

## Related FMI working material

- Paterson, A. (2026). *The Predictive Seed: Predictive Reconstruction as a Hypothesis for LLM-Native Semantic Shorthand*, v0.2.
- Paterson, A. (2026). *A Geometry of Informational Potential: Condensation, Storage, Transference, Rehydration and Generative Expansion of Conceptual Information*, v0.1.
- Paterson, A. (2026). *Informational Cytology: Towards a Minimum Functional Unit of Retrievable, Meaningful and Usable Information*, v0.1.

This is a companion design note derived from the 13 December 2026 discussion and the above working papers, not a new literature review. External comparison and independent technical validation remain future research requirements.
