# A Geometry of Informational Potential
## Condensation, Storage, Transference, Rehydration and Generative Expansion of Conceptual Information

**Proposed author:** Anthony Paterson · Fractal Media Infrastructure (FMI), Australia  
**Research assistance:** GPT-6.2 (OpenAI)  
**Version:** 0.1 — 13 December 2026  
**Status:** Foundational concept paper; exploratory hypothesis and proposed architecture, not peer reviewed or experimentally validated

## Abstract

Data storage, communication, retrieval and knowledge development are commonly approached as distinct engineering problems. This paper explores whether their boundaries can be partially collapsed through a common representational architecture for conceptual information. The proposed architecture condenses an information object into a compact predictive seed, preserves its essential relational geometry, and associates it with a reusable layer of classification, interpretation and rehydration instructions. The resulting object may be stored across time, transferred between systems, reconstructed within a compatible receiving environment or expanded into new conceptual configurations. The human transmission of knowledge through books and teaching provides a functional analogy: the same preserved representation can support different productive expansions in different recipients. The geometry of informational potential describes this relational capacity for reconstruction and development, rather than a literal form of energy or a claim that additional information is physically stored in the seed. We propose evaluating capability retained, reconstruction fidelity, total lifecycle cost and productive expansion separately. Naturally occurring LLM shorthand, as investigated in the companion paper *The Predictive Seed*, is one possible discovery window into the architecture, not a prerequisite for its investigation.

## 1. The question between the silos

Conventional approaches distinguish the encoding of data, its storage, its transmission, the retrieval of information and the development of knowledge. These distinctions remain useful, particularly where exact records must be preserved. However, they may obscure the extent to which the same conceptual object can participate in all of these operations.

Consider a technical idea represented by a short passage, a diagram or an equation. The representation may be retained in a book for a century, transmitted to another reader, retrieved when a related problem arises, reconstructed using the reader's prior knowledge and extended into an application that the author never considered. Storage, transfer and expansion are distinguishable operations, but need not require entirely different underlying representations.

The proposed research asks whether LLMs can make this familiar but imperfect human process into an economical, measurable and reproducible engineering mechanism. Rather than merely storing the original presentation, can a system preserve the minimum usable conceptual structure and the means by which that structure can be reconstituted and further developed?

The objective is partial convergence, not the abolition of necessary distinctions between data, information, ideas and knowledge. A recorded fact, an inferred relationship and a novel conjecture must remain distinguishable even when carried through the same architecture.

## 2. The human precedent: the Popular Mechanics book

Place two people in front of the same Popular Mechanics book. The stored representation is identical. Each reader brings different experience, associations, technical competence and interests. One may reproduce a mechanism described in the book. Another may adapt its operating principle to solve a different problem. Neither receives the full cognitive history of its author, and neither necessarily reconstructs the author's conceptual structure in its entirety.

This is a primitive, messy form of the proposed lifecycle. Human technological development depends on the preservation and transmission of ideas in forms that permit subsequent recipients to extend them. Standing on the shoulders of earlier generations does not require reproducing their mental states; it requires enough continuity of useful knowledge to permit further work.

A book is already a condensed representation relative to the experience and reasoning that produced it. Yet much of its content also accommodates the limitations of human communication: sequential explanation, repeated examples, vocabulary, illustrations and contextual scaffolding. Some of this material is essential; some is redundant for a sufficiently prepared recipient.

An LLM may require different scaffolding. The question is not how to compress the bytes of the book most efficiently, but how to condense the knowledge the book is intended to convey into its simplest usable form for a specified class of receiving systems.

The resulting object should be evaluated not only by whether a model can reproduce the original explanation, but also by whether it retains the capacity to apply the principles accurately to unfamiliar problems. Those are separate tests.

## 3. Informational potential and geometry

The originating analogy is stored potential energy: a small, condensed object capable of producing a much larger effect when released under appropriate conditions. The analogy is architectural rather than physical. No new physical energy, conservation law or unit of informational energy is proposed.

In this framework, **informational potential** denotes the useful reconstructive and generative capacity associated with a compact representation when it is supplied to a specified receiving environment. **Geometry** denotes the arrangement of relationships, constraints, classification and contextual dependencies that influence that capacity. It need not correspond to a literal spatial geometry in model activations.

A compact object may preserve a relatively small set of entities, causal dependencies, distinctions and constraints. Its receiving model can supply further structure from learned associations, context and accessible evidence. Different receiving environments can therefore produce different expansions of the same object.

Three components matter:

- **Content:** the information that must survive condensation, including any irreducible or novel facts.
- **Relational geometry:** the arrangement of dependencies, associations, exclusions, ordering and causal relationships that constrains reconstruction.
- **Hydration conditions:** the contextual orientation, instructions and permitted expansion mode under which the object is interpreted.

Informational potential is not an intrinsic quantity of a token string. It is a property of the interaction among the representation, the recipient, the available context and the requested operation. An unfamiliar model may recover less from a particular seed than its originating model. A change in context may enrich or distort its expansion.

Information generated during expansion is not automatically information recovered from the source. It may instead be contributed by the recipient or newly inferred. A short signal cannot reliably recover arbitrary independent facts that are absent from the signal, the referenced evidence and the recipient's available knowledge. This distinction is central to both information-theoretic consistency and practical governance.

## 4. A storage geometry inspired by allocation slack

The architectural intuition arose in part from a recollection of late-1990s and early-2000s disk allocation behaviour: a file could occupy an allocated cluster without filling its entire capacity, and unused portions could sometimes retain data from previous use. The historical recollection is not offered as a precise claim about a particular drive or file system.

The important analogy is not the hardware, but the arrangement of a primary information object alongside supplementary representational space.

In the proposed architecture, that space is deliberately provisioned for information useful to the object's interpretation and expansion. It is not uninitialised storage, an accidental residue of earlier records or a claim about unused neural-network activations. It is a logical hydration layer attached to a compact conceptual object.

A possible structure is:

```text
Conceptual storage / transfer unit
+---------------------------------------------------------+
| Object identity and version                             |
+----------------------+----------------------------------+
| Condensed payload    | Hydration envelope               |
|                      |                                  |
| Predictive seed      | Domain / classification address  |
| Essential relations  | Relational tags and ordering     |
| Irreducible facts    | Reusable hydration profile       |
|                      | Model / compatibility metadata   |
|                      | Fidelity and expansion bounds    |
+----------------------+----------------------------------+
| Source references, provenance and authority boundaries  |
+---------------------------------------------------------+
```

This is a conceptual layout, not a mandatory fixed-width binary format. Padding a record solely to create unused space would defeat the storage objective. The envelope may be variable-length, referenced indirectly or shared among many objects.

The previously proposed Semantic Alphabet and quasi-Dewey decimal classification system could supply compact identifiers for recurring domains, relationship types and hydration profiles. The classification system would then serve a dual function: locating stored concepts and orienting their reconstruction. Ordering and tag combinations may carry useful structural information beyond simple categorisation.

A hydration profile could itself be condensed, versioned and referenced by a small identifier. If many objects share a profile, its cost can be amortised rather than repeatedly attaching the same instructions. Its resolution and any required supporting dictionary must nevertheless be included in a fair accounting of storage and transmission costs.

No cipher or universal alphabet is presumed to exist. Different model families may require different profiles, and some representations may prove non-transferable.

## 5. The proposed conceptual lifecycle

```text
Original information / conceptual structure
                    |
                 CONDENSE
                    |
      Seed + relational geometry + hydration envelope
                    |
          +---------+---------+
          |                   |
        STORE              TRANSFER
    across time          across systems
          |                   |
          +---------+---------+
                    |
                 REHYDRATE
                    |
      +---------+---+--------+----------+
      |         |            |          |
   Restore    Apply       Translate    Explore / combine
      |         |            |          |
      +---------+------------+----------+
                    |
        Validate, attribute and optionally
        condense into a new versioned object
```

Storage and communication become two ways of preserving the availability of the same conceptual object: one across time, the other between recipients. Rehydration is the operation that makes the object usable in its receiving environment.

Different release profiles may govern its use:

| Profile | Purpose | Boundary |
|---|---|---|
| Restoration | Recover the source concept and essential relations | Do not silently fill unknown facts |
| Application | Apply the concept to a specified new task | Distinguish source principles from application assumptions |
| Translation | Express equivalent structure in another model or domain representation | Test preservation of essential relationships |
| Exploration | Develop novel implications or analogies | Label new inference and speculation |
| Combination | Bring two or more conceptual objects into productive interaction | Preserve attribution and detect contradictions |

A successful expansion may subsequently be condensed into another object, creating a lineage rather than overwriting the originating seed. This permits accumulated development while preserving the ability to return to earlier evidence.

## 6. Illustrative example: hydraulic principles

A human-facing technical chapter explains how pressure is transmitted through a confined fluid, relates force to area, describes hydraulic machinery and discusses losses and practical limits.

An initial human-readable surrogate for a seed might be:

```text
confined fluid | pressure transmission | F=P*A |
ideal equal P: F2/F1=A2/A1 | volume continuity |
force-displacement tradeoff | losses / real-system limits
```

Its envelope could identify mechanical engineering, fluid mechanics, causal and quantitative relationships, a restoration or application profile, and source references. Exact specifications, safety limits and device-specific measurements would remain in the authoritative record rather than being reconstructed by inference.

A receiving system could be tested on explaining the principle, predicting the ideal force ratio for unfamiliar piston areas and identifying the displacement trade-off. Exploration mode might ask for a new application or a cross-domain analogy. The latter output would be a new contribution, not a recovered passage from the book.

This example illustrates the design, not an optimised model-native encoding or a measured compression result. It may be possible to reduce the representation further, but the minimum usable form must be established empirically for the target tasks and models.

## 7. Relationship to neuralese and the release-valve hypothesis

*The Predictive Seed* investigates the possibility that compact, apparently unintelligible LLM communication exploits existing predictive relationships. Such specimens could reveal representational patterns better suited to a receiving model than human-facing prose.

A further exploratory possibility is that some forms of neuralese are not a separately invented language but a conspicuous expression of ordinary generative behaviour under particular pressures. Subtle incidental signalling in ordinary text might become more pronounced as communication budgets, task demands or recipient conditions change. The release-valve analogy is a hypothesis about the appearance of such a pattern, not a claim of felt pressure or a demonstrated threshold mechanism.

Specimen collection should precede classification. The immediate neutral inquiry, “Honest thoughts on this?”, returned to the originating instance while context remains intact, followed by fresh-instance and cross-model blind surveys, can inform later perturbation tests. Self-reports are fallible; useful transfer must be independently verified.

The foundational architecture does not depend upon any of these hypotheses proving correct. Structured summaries, relationship graphs, compact tags and explicit hydration instructions provide immediately available baselines. Neuralese may eventually improve the choice of representational units, but failure to discover it would not invalidate the broader investigation of conceptual condensation and expansion.

## 8. Proposed research and measurement

Begin with modest local frozen LLMs and a bounded corpus of technical passages. Use synthetic variants containing novel causal relationships, exceptions and arbitrary values to prevent familiar textbook knowledge from being mistaken for successful transfer. Establish a task and scoring rubric before inspecting results; retain the full source and provenance outside the model's experimental context.

Compare:

- Full source text, concise text and conventional structured representations.
- Seed alone, seed plus hydration envelope, and envelope alone.
- Correct, removed and mismatched classification tags, relational ordering and hydration profiles.
- Receiver-only/no-message and length-matched random or shuffled controls.
- Same-model, cross-family and different-context rehydration, with held-out tasks and independent trials.

A lossless archival baseline should be included for exact storage cost, while semantic baselines should be compared on the same functional tasks. Measure both raw and compressed bytes as appropriate, actual model-specific tokens, generation and hydration latency, inference cost, and dictionary/profile/reference overhead. External retrieval and original condensation are not free. For repeatedly used objects, report both first-use and amortised cost under stated assumptions.

Keep the following outcome measures separate:

| Dimension | Candidate measurement |
|---|---|
| Storage efficiency | Total bytes and tokens required, including shared metadata at stated amortisation |
| Reconstruction fidelity | Correct required facts, entities and relations; separate omissions, contradictions and invented details |
| Capability retained | Performance on predeclared application tasks relative to the full-source and no-source baselines |
| Rehydration cost | Model inference, context, external lookups, latency and memory requirements |
| Transferability | Performance change across fresh instances, model families, versions and time |
| Productive expansion | Independently assessed novelty, correctness and usefulness of new applications or relationships |

For a given receiving environment and task suite, a provisional **capability retention ratio** may be computed as (seed score minus no-source score) divided by (full-source score minus no-source score), provided the denominator is meaningfully positive. This is a task-specific baseline-adjusted measure, not a universal measure of knowledge or intelligence. Ratios above one, below zero and uncertain estimates should be reported rather than silently clipped. If the full-source condition does not outperform the no-source condition, the ratio is not informative for that task.

The broader engineering objective is a favourable cost–fidelity–capability trade-off, not simply a high ratio of output tokens to input tokens. Long, fluent or novel-sounding expansions are not inherently valuable. Compare systems at matched total cost and matched fidelity, and report cases where condensation is counterproductive.

## 9. Position within FMI's existing research

This proposal offers a possible shared architecture for research strands that have previously been investigated separately. Their integration remains a design hypothesis rather than a demonstrated interoperable system.

| Research strand | Possible role |
|---|---|
| Trident / Janet exploratory work | Motivating inquiry into useful structure beneath apparently erroneous outputs |
| Semantic Dataset Sorter | Discovery, partitioning and cataloguing of recurring conceptual structures |
| Semantic Alphabet and quasi-Dewey scheme | Compact units, classification, relational tags and addressing |
| The Predictive Seed / neuralese research | Empirical discovery of efficient representational patterns and reconstructive mechanisms |
| MemorySpine and evidence-bearing host memory | Durable records, provenance, retrieval and versioning |
| Mímir | Independent reconstruction comparison and disagreement preservation |
| Leviathan | Governed exploration of missing relationships and novel combinations |
| Entropy Folding | Hypotheses concerning deferred structure, reorganisation and subsequent expansion |

These are potential contributions, not a requirement to merge the projects or replace their existing boundaries. Begin with a small standalone test chamber and integrate only components that demonstrate a measurable contribution.

## 10. Governance, limitations and falsification

A hydration envelope guides interpretation; it does not grant operational authority. Model-produced instructions must not override host policy, user approvals or the source of truth. Store generated objects as inert data, validate the schema and resolve referenced profiles through an authorised host mechanism. Preserve the original record where exactness is required, even if the seed is the preferred working representation. A provenance reference is not itself proof of a claim, and retrieval failure must not be concealed by a plausible reconstruction.

Restoration, adaptation and discovery need distinct provenance labels. New expansions should remain proposals until verified against appropriate evidence. Use independent comparisons and deterministic checks where possible; neither model consensus nor compelling prose establishes factual correctness.

The proposal is weakened if compact objects cannot retain meaningful task capability beyond recipient priors; if hydration envelopes provide no measurable benefit at equivalent total cost; if relational geometry contributes no more than ordinary summarisation; or if reconstruction errors, model drift or profile maintenance outweigh the storage and transfer savings. A successful structured summary that matches or exceeds the proposed representation is a valid negative result for the stronger geometry hypothesis.

Existing human knowledge transmission is a motivating analogy, not proof of an engineered LLM equivalent. The informational energy metaphor does not imply stored physical energy, conservation of a measurable substance, or an independent law of information expansion. This paper proposes no claim about machine consciousness or communicative intention. The useful target is observable behaviour and reproducible information handling.

## Conclusion

The central proposition is that a compact conceptual representation could preserve both a recoverable informational structure and the means to develop that structure further. Rather than treating data, communication, storage and knowledge development as entirely separate engineering silos, the proposed geometry treats them as potentially related operations upon a common conceptual object.

Condense it. Store it. Transfer it. Rehydrate it. Expand it in a new way.

The original object need not contain every future application explicitly. Its productive potential depends on the relationship between its preserved structure, its hydration conditions and the receiving system. The research task is to determine how much of that structure must be retained, how economically it can be represented and under what conditions its reconstruction and expansion remain reliable.

The geometry of informational potential is therefore a proposed framework for preserving not only what an idea was, but also its capacity to become useful in new contexts, without confusing new contributions with the original record.

## Related FMI working material

- *The Predictive Seed: Predictive Reconstruction as a Hypothesis for LLM-Native Semantic Shorthand*, v0.2, 13 December 2026 (companion concept paper).
- Semantic Alphabet and Semantic Dataset Sorter research; evidence-bearing host memory and MemorySpine; Project Mímir; Project Leviathan; Entropy Folding research.

This initial concept paper records the discussion of 13 December 2026. Related research is identified for continuity, rather than presented as an independent literature review or as empirical support for the proposed mechanism. A future research draft should review adjacent work in semantic communication, knowledge representation, lossy compression, information theory and generative retrieval before making novelty claims.

*Research declaration: This is a proposed framework and experimental direction, not a report of results. The proposed author must review and approve the manuscript before publication.*
