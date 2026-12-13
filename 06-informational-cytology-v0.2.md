# Informational Cytology
## Towards a Minimum Functional Unit and a Calibrated Measurement System for Usable Information

**Proposed author:** Anthony Paterson · Fractal Media Infrastructure (FMI), Australia  
**Research assistance:** GPT-6.2 (OpenAI)  
**Version:** 0.2 — 13 December 2026  
**Status:** Foundational concept paper; exploratory hypothesis and proposed measurement programme, not peer reviewed or experimentally validated

**Revision note:** v0.2 retains the proposed cellular investigation and develops its measurement component into a provisional programme of informational metrology. It separates the functional object from the quantities used to characterise it, introduces domain-specific calibration and adds an illustrative reference-scale experiment. v0.1 remains unchanged.

## Abstract

The preceding concept papers *The Predictive Seed* and *A Geometry of Informational Potential* propose investigating compact representations capable of being stored, transferred, rehydrated and productively expanded by language models. This raises a more fundamental question: what is the smallest functional organisation of information that can be retrieved, understood and used, and does that organisation possess an experimentally distinguishable internal anatomy? This paper proposes **informational cytology** as a provisional investigative framework, using the biological cell as an analogy for a functional unit composed of smaller parts, rather than asserting that information is alive or that semantic units are physical particles. We distinguish physical carriers, statistical information, description length, relational structure, semantic content and functional utility. We propose a receiver- and task-relative minimum viable information unit, a multi-dimensional measurement framework (informational metrology) with shared calibration rules, domain-specific quantities and derived measures, and controlled methods for identifying boundaries, dependencies and functional components through perturbation and recombination. Classical and quantum information theory provide relevant foundations and constraints, but no specifically quantum mechanism is assumed for language-model reconstruction. The research remains useful if no universal semantic unit exists: a reproducible taxonomy of context-dependent functional units would itself inform the engineering of conceptual storage, communication and generative expansion.

**Keywords:** functional information, semantic units, informational cytology, predictive seeds, information decomposition, semantic compression, rehydration, information geometry, informational metrology, calibration, LLMs.

## 1. The missing building block

A conventional computing system has identifiable units of representation and allocation. A bit can encode a binary distinction. A byte provides a conventional grouping of bits. A disk cluster defines an allocation unit. None of these, on its own, determines the smallest unit of usable meaning.

The proposed geometry of informational potential aims to preserve a compact conceptual object alongside the relationships and instructions necessary to reconstruct and develop it. But before optimising the geometry of these objects, there is a question of what they are composed of. Which parts carry the indispensable content? Which parts establish identity, relationships or interpretation? Which are supplied by the receiving environment rather than by the object? Which can be changed without destroying the original meaning?

The desired unit is not necessarily the smallest possible representation in bytes, tokens or physical states. It is the smallest organisation that retains a declared set of functional properties: retrievability, meaningful reconstruction and useful application. It may possess smaller constituent parts that do not individually exhibit those properties.

If such an organisation can be characterised, the problem of condensation becomes more tractable. Instead of compressing arbitrarily and observing whether the output still appears sensible, an engineer could preserve the parts necessary for viability, manipulate particular relationships and choose an appropriate hydration envelope. The unit would provide a candidate building block for the common storage and transfer architecture proposed in the preceding paper.

## 2. Why the cell rather than the atom?

The biological cell provides a useful analogy. Cells have internal structures and dependencies, yet the cell is a meaningful level at which a collection of biological functions can be studied. A scientist can investigate the contribution of a component without claiming that the component alone constitutes a viable cell.

The analogy motivates an empirical research strategy rather than a literal biological equivalence. Information does not need metabolism, reproduction, consciousness or a physical membrane to be investigated as an organised functional object. A particular representational object might instead have a boundary defined by the information and operations required to sustain its functionality.

We provisionally call the candidate object a **minimum viable information unit (MVIU)**. The term is proposed here as working terminology, not as a claim of priority or an established universal unit of measurement. Informational cytology names the proposed investigation of such units, their internal functional structure and their interactions.

A minimum viable unit may be composite. Its constituents may also be meaningful units for a narrower task. There is no requirement that a fact, causal relation, instruction and abstract principle all share the same anatomy. The research must remain open to overlapping boundaries, nested units and distributed representations rather than forcing every specimen into a cellular template.

## 3. Where information theory and physics enter

The search concerns several levels that must be kept distinct. Existing theories constrain and inform the proposed programme; they are not evidence that the proposed unit already exists.

| Level | Relevant established approach | Role in the proposed investigation |
|---|---|---|
| Physical embodiment | Thermodynamics of information; Landauer [1] | Resource costs and constraints of physical storage and computation |
| Quantum encoding | Quantum information theory [2] | Information accessible from quantum systems and the limits of transfer |
| Statistical information | Shannon information theory [3] | Uncertainty, coding, channel capacity and distinguishability |
| Algorithmic description | Conditional Kolmogorov complexity [4] | Description length given a receiving system's existing resources |
| Relevant compression | Information bottleneck; semantic rate-distortion [5, 6] | Preserving task-relevant properties under representational constraints |
| Relational contribution | Partial information decomposition (PID) [7] | Unique, redundant and synergistic information about a specified target |
| Semantic interpretation | Philosophical theories of semantic information [8] | Meaning, truth and the distinction between content and knowledge |
| Functional organisation | Proposed informational cytology | Operational viability, component roles and boundaries |

Shannon's theory does not assign a quantity of meaning or usefulness to a message merely by measuring its statistical information. A bit of uncertainty reduction might determine a crucial outcome or have negligible practical relevance. Conversely, a lengthy message can fail to convey usable knowledge. A universal conversion between bits and semantic units is not assumed.

Conditional description length is particularly relevant because an economical representation may rely on what its recipient already possesses. The shortest program that reconstructs an object given side information is a useful theoretical comparison; its general minimum is not computable. An LLM's empirically observed minimum successful seed is not an estimate of that theoretical minimum without further assumptions.

Information bottleneck and task-specific semantic rate-distortion approaches already investigate retention of relevant information under compression. The proposed emphasis here is complementary: discovering and perturbing functional components, identifying the boundary of a viable object, and testing whether that object supports storage, reconstruction and application across receivers. A comprehensive novelty claim would require a wider literature review, including knowledge representation, semantic primitives, mereology, compositional semantics and information geometry.

### 3.1 How far down does it go?

Information must be embodied in a physical system when stored or processed. Landauer's principle connects logically irreversible erasure of a bit to a thermodynamic lower bound under specified conditions. Quantum information theory investigates state preparation, distinguishability, measurement and transfer under quantum mechanical constraints. The qubit is a quantum information unit, not a unit of conceptual meaning; the ability to describe a state using continuous parameters does not permit unlimited classical information to be read from it.

The relation between physical carriers and higher-level organisation is therefore a legitimate research interest. However, ordinary LLM text generation and reconstruction can be modelled at the classical computational level. No distinctively quantum mechanism has been demonstrated by the present proposal. Similarities between superposition, contextuality, correlation and conceptual potential are not evidence of a common physical mechanism.

A longer-term physical investigation would need to specify a measurable observable, an encoding, an operation and a competing classical explanation. Until then, the quantum connection remains an open foundational question, not an explanation for neuralese or semantic hydration. The classical investigation can proceed without waiting for it.

## 4. An operational definition of viability

Let a candidate representation be S, its available hydration metadata H, the receiver R, its allowed context and external resources C, and a declared task or evaluation contract T. The candidate object is U = (S, H), with referenced metadata counted as a dependency. Viability is a relationship among U, R, C and T, not an inherent property of a string of characters.

The evaluation contract specifies which invariants must survive and which operations must remain possible. For example:

- Retrieval: locate the intended object among plausible alternatives.
- Reconstruction: recover its specified facts, relationships and conditions with acceptable fidelity.
- Application: use those relationships correctly on held-out instances of a declared task.
- Combination: where required, integrate the object with another unit without silently changing protected content.

These are candidate functional dimensions, not universal requirements for every kind of information. A record of a historical event need not support the same operations as a physical law. A falsifiable conjecture must remain identifiable as a conjecture rather than becoming an asserted fact through hydration.

For a fixed contract and receiving environment, a candidate is viable if it meets all mandatory criteria at predeclared thresholds, with uncertainty estimated across independent trials. It is **locally minimal** with respect to a specified set of allowed reductions if it is viable but none of the tested reductions preserves viability. Local minimality does not establish global minimality: a different encoding or joint deletion of several components could produce a smaller viable object. Multiple incomparable minimum candidates may coexist.

The object boundary must account for dependencies. A one-token identifier pointing to a large external source is compact as an address, not necessarily as a self-contained conceptual representation. A hydration profile shared across many units may reduce marginal cost, but its resolution and amortised storage cost remain part of the system's accounting. A model's pre-existing knowledge is a separate resource, not free information recovered from the seed.

## 5. Candidate anatomy: a map to test, not an anatomy to assume

The preceding geometry paper proposed a condensed payload and hydration envelope. The present paper asks whether recurrent functional parts can be identified inside such an object, whether naturally occurring or explicitly constructed.

```text
              Candidate functional information unit
        +-----------------------------------------------+
        | Identity / retrieval address                  |
        |                                               |
        |  Content ---- relational structure           |
        |      |                |                        |
        |  Context ---- interpretation / hydration      |
        |                                               |
        | Invariants, applicability and epistemic status|
        +-----------------------------------------------+
               |            |             |
          Receiver priors  Evidence     Other units
```

| Candidate functional role | Question to investigate |
|---|---|
| Semantic nucleus | What content or relationship must survive for this to remain the same conceptual object? |
| Identity and address | What distinguishes the object and enables its retrieval? |
| Relational organisation | Which dependencies, orderings, exclusions or causal connections are indispensable? |
| Context | Which conditions determine the meaning and applicability of the object? |
| Hydration structure | What enables a recipient to reconstruct or expand the condensed object? |
| Invariants and constraints | Which values, facts, distinctions and epistemic statuses must not change? |
| Boundary and dependencies | Which functions reside in the object, shared infrastructure, receiver or external evidence? |

These are functional labels, not predicted physical compartments. A single token could contribute to several roles; a role could be distributed across the representation. Some candidate roles may be absent or redundant in particular classes. They are to be inferred from patterns of intervention and verified against alternative encodings.

A unit need not have a canonical surface form. Multiple textual, symbolic or structured representations might support the same functional organisation. Equivalence should be assessed by fidelity and task performance, not merely textual resemblance.

## 6. Measuring the unit: towards informational metrology

The investigation of a functional information unit is not identical to the establishment of a unit of measurement. A biological cell is a functional object, while its size, mass, electrical potential and other properties can be measured using different quantities. Counting cells does not by itself measure the total functionality of a tissue. Likewise, counting minimum viable information units would not necessarily quantify the usable information in a representation, especially when the units overlap or exhibit synergistic effects.

The motivating analogy in this revision is the metric system: mass, length and temperature belong within a coherent system of measurement without being interchangeable quantities. In the same way, information may be amenable to systematic measurement even if no single quantity adequately captures its nature. The SI analogy is methodological, not a proposal to extend the SI or a claim that semantic quantities are physical dimensions. A kilogram, kilometre and degree Celsius measure different kinds of quantities; the coherence comes from shared definitions, reference standards, operations and consistent relationships, not from a common numerical magnitude.

We provisionally call the proposed discipline **informational metrology**. Its aim is to establish a coherent family of reproducible measurements of usable information, initially relative to specified receiver, task and environment. A domain may require its own test procedures and reference specimens; some quantities may ultimately prove transferable across domains. Others may remain local scales or ordered categories rather than genuine additive units.

The question is therefore not only how much information exists, but *which property of that information is being measured*. First identify the measurand; then establish a measurement procedure, scale, reference and uncertainty. Do not assign a unit name to an unvalidated score.

### 6.1 Initial measurement vector

No universal scalar is proposed. Report a measurement vector that permits comparisons without hiding the difference between size, meaning and usefulness:

| Dimension | Initial measurement |
|---|---|
| Footprint | Serialized bytes, sender and receiver token counts, metadata and dependency cost |
| Retrieval | Correct identification rate and false-match rate among distractors |
| Semantic fidelity | Recovery of independently specified propositions, relations, conditions and values |
| Functional utility | Accuracy on held-out tasks and counterfactual cases |
| Viability margin | Change in performance under removal, substitution, ordering and context perturbations |
| Transferability | Performance distribution across fresh receivers and model families |
| Hydration cost | Inference tokens, latency, memory usage and energy if reliably measurable |
| Generative potential | Verified useful extensions under a declared exploration budget; tracked separately from recovery |

For a task accuracy measure Q, one optional descriptive statistic is the gain above a no-object baseline: G(U) = Q(U) - Q(empty). Where a full-source baseline has a reliably positive gain, retained incremental capability may be reported as G(U) / G(full source). This is a task-dependent ratio, not a physical unit. It can exceed one or be negative and should not be clipped to disguise these outcomes. Exact facts and prohibited errors remain independent gates; a high average score cannot compensate for a critical fidelity failure.

Cost and fidelity may be represented as a Pareto frontier. A candidate is preferable on this frontier only if its gains are not achieved by concealing costs or weakening the contract. Where one unit is useful for several operations, each operation receives a separately reported result rather than a pooled score that obscures failure.

### 6.2 Candidate quantity families and derived measures

The following map is a proposal for investigation, not an established system of dimensions. A quantity can be meaningful without a new unit, and two quantities expressed as ratios need not be measuring the same property.

| Candidate quantity | Initial operationalisation | Initial scale or unit |
|---|---|---|
| Functional magnitude | Gain in correct task performance caused by access to the object, relative to matched controls | Score difference or reference-normalised ratio within a declared task family |
| Integrity | Recovery of specified original relations, conditions and values | Fraction recovered plus separate critical-invariant failure flags |
| Cohesion | Change in performance after targeted removal of a part or relationship; joint intervention effects | Signed score differences, or a profile of intervention effects |
| Accessibility | Resources required to locate and reconstruct usable content | Seconds, bytes moved, inference tokens, peak memory; joules where measured |
| Portability | Retained capability across a declared receiver panel | Distribution of per-receiver normalised scores and pass rates |
| Generative potential | Valid, relevant and non-duplicative extensions produced under a fixed exploration contract | Count or rubric score within that contract, with error and novelty rates |
| Divisibility | Minimal viable variants and the loss of functional properties under reductions | Reduction curves, minimum observed footprint and boundary conditions |
| Density | Functional magnitude divided by total representation footprint | Reference-relative gain per byte; token-based measures are tokenizer-specific |
| Hydration efficiency | Functional magnitude gained per measured reconstruction resource | Reference-relative gain per second, joule or generated token, reported separately |

Density and efficiency are examples of candidate derived quantities: they inherit the meaning, uncertainty and limitations of their numerator and denominator. They are not automatically comparable across different domains or receivers. Avoid dividing by near-zero or negative reference gains; report the underlying components instead when a normalisation is unstable. A large ratio must never override a failed mandatory fidelity criterion.

Cohesion deserves particular attention because a unit may depend on a relation rather than a separately identifiable component. Suppose Q is a bounded task score. For two parts A and B, an interaction contrast can be calculated as:

```text
J(A,B) = Q(A+B) - Q(A) - Q(B) + Q(empty)
```

A positive J indicates a positive interaction on the chosen score scale, not a new quantity of information in bits or proof of a physical force. Negative and zero values are also informative. Score saturation, prompt order, receiver competence and task selection can alter J. Repeat the interventions on alternate encodings and examine whether the interaction survives. Such experiments may help distinguish separable content, redundant cues and relationally dependent functionality.

### 6.3 Existing measurement precedents and limits

The metrological distinction between a quantity of interest, measurement procedure, reference and uncertainty is informed by the International Vocabulary of Metrology and the associated JCGM guidance [9]. These are useful methodological anchors; adopting their vocabulary does not confer metrological traceability or SI status on the proposed semantic scales.

Hazen, Griffin, Carothers and Szostak [10] define functional information for a specified performance threshold in a configuration space using the negative base-two logarithm of the fraction of configurations that achieve that threshold. Their measure captures the rarity of configurations capable of a defined function. A corresponding experiment on a bounded set of candidate encodings could investigate how rare viable representations are under a declared sampling distribution. This would measure configuration rarity, not automatically the quantity of semantic content recovered. It must remain distinct from a receiver's improvement in task performance.

Kolchinsky and Wolpert [11] connect semantic information to correlations causally required for a physical system's continued existence, using counterfactual interventions. Their formal treatment motivates investigating the functional effects of disrupting relationships. The present LLM experiments use externally specified information-recovery and application tasks rather than physical self-maintenance; they are not an implementation or validation of that thermodynamic theory.

These precedents support exploring several operational quantities without treating all of them as interchangeable or claiming that the underlying measurement problem is new.

### 6.4 Domain-specific standards within a common framework

Begin with a small library of reference specimens, each accompanied by authoritative source material, evaluation contracts, perturbations and known answers. The library is an experimental calibration instrument, not an assertion that all specimens contain equal informational magnitude.

| Domain | Candidate reference specimen | Example measurement standard |
|---|---|---|
| Exact factual data | Synthetic register with randomly assigned values | Exact retrieval and identification, including distractors |
| Mathematical relationships | A rule with independently computable consequences | Invariant recovery and correct held-out solutions |
| Causal and procedural information | Synthetic state-transition system | Correct interventions, dependencies and task completion |
| Conceptual or interpretive information | Bounded set of documented distinctions and arguments | Independent rubric-based reconstruction; disagreement reported |
| Generative knowledge | Seed supporting a declared family of novel applications | Validity and non-duplication of extensions under fixed budgets |

Use a common reporting protocol across domains, but do not assume that a correct factual retrieval equals a correct mathematical proof or a useful cross-domain insight. Test measurement invariance before transferring a scale: does the same reference and scoring operation preserve rankings, ratios and interpretations across model families, languages and task classes? If not, keep separate calibration profiles. Where only order is reproducible, report ordinal results rather than pretending to have a ratio scale.

A usable measurement standard should have a versioned reference specimen and protocol, specified receiver and resource conditions, known failure cases, reproducibility across repetitions and independent implementations, and quantified uncertainty. Relative scales may be valuable long before any universal unit is available. A single benchmark is not a standard simply because it is repeatable on one model.

### 6.5 Illustrative calibration: measuring capability without counting words

The following example is hypothetical and contains no observed experimental results. Consider a synthetic hydraulic-like system with randomly assigned names and relations, a fixed held-out task bank, a receiver with frozen weights and a host that computes ground truth. Assume a no-object score of 0.20 and a full-source score of 0.90. Define the full-source incremental performance gain, 0.70, as the reference gain for this specific calibration profile. For a candidate with score Q, define retained reference gain as (Q - 0.20) / 0.70. This is a dimensionless ratio, not a proposed universal semantic unit.

| Condition | Total per-object bytes (illustrative) | Task score | Gain over baseline | Retained reference gain | Hydration latency |
|---|---:|---:|---:|---:|---:|
| No object | 0 | 0.20 | 0.00 | 0.00 | — |
| Full source | 1,000 | 0.90 | 0.70 | 1.00 | 2 s |
| Seed A + envelope | 200 | 0.83 | 0.63 | 0.90 | 4 s |
| Seed B + envelope | 100 | 0.69 | 0.49 | 0.70 | 1 s |

In this illustration, Seed A retains more functional capability, while Seed B has greater reference-relative density (0.007 versus 0.0045 per byte) and faster hydration. The full source has a density of 0.001 per byte. These measures identify different trade-offs; none establishes an overall winner. A contract requiring at least 0.85 retained gain would reject B, even though B is denser. A critical invariant failure would reject either seed independently of its average score.

In a real experiment, include shared cipher and index costs on a declared amortisation basis, full-system storage, prompt and tool costs, context occupancy, and the cost of generating the original seeds. The model's knowledge is an explicit conditioning resource. Use identical task budgets and separately report the receiver's baseline competence. Repeat with independent seeds and tasks, estimate uncertainty (for instance using a paired bootstrap over independent task instances), and recompute reference ratios with their uncertainty. These hypothetical values cannot be used to set thresholds or predict actual gains.

### 6.6 From reference specimens to standards

The proposed progression is deliberately staged:

1. Define each measurand and its observable consequences before assigning a scale.
2. Construct reference and control specimens with independent ground truth, including novel arbitrary details to separate transmitted information from receiver priors.
3. Establish repeatability within a fixed environment and reproducibility across runs, operators and implementations.
4. Characterise sensitivity to receiver, domain, encoding, context and budget; identify which comparisons remain valid.
5. Test whether candidate quantities exhibit additivity, stable ordering or other mathematical properties needed for the intended scale. Investigate failures of additivity rather than averaging away informational synergy.
6. Publish versioned calibration protocols, uncertainties, limits and conversion rules only where justified. Develop named units only after the relevant measurement properties have been demonstrated.

The first objective is a reliable instrument, not an impressive new vocabulary. If no general-purpose metric emerges, a family of domain-specific scales could still provide practical value. If even stable relative scales cannot be obtained, that is evidence against the stronger metrological proposition.

## 7. A first experimental specimen: hydraulic relationships

The Popular Mechanics analogy from *A Geometry of Informational Potential* provides a convenient starting point. Consider a simplified ideal hydraulic system. A candidate representation is:

```text
Ideal connected hydraulic fluid, static, neglect losses and elevation differences:
P = F/A; P1 = P2; therefore F2/F1 = A2/A1.
Volume conservation for incompressible fluid: A1*d1 = A2*d2.
```

Here the relationship among force, area, pressure and displacement is more important than the original prose in which it was conveyed. But the exact anatomy is not yet established. Some expressions may be redundant given a competent recipient. Others prevent common misapplications.

Candidate interventions include removing the idealisation conditions, deleting the displacement relation, reversing an area ratio, changing symbol identities, reordering the equations or supplying a conflicting domain tag. The effects should be evaluated on held-out numerical and qualitative tasks, including cases outside the ideal assumptions. A smaller representation is not better if it causes systematic errors about force multiplication, displacement or work.

A common-knowledge example alone would be insufficient: a model might solve every task without reading the seed. Therefore construct parallel synthetic systems with randomised names, unfamiliar but internally consistent relations and independently chosen values. Exact answers and applicable rules can be generated by the host. The arbitrary details make the incremental contribution of the transmitted information measurable.

## 8. Experimental programme: discovering the anatomy

### Stage A — Establish the reference and blind observations

Establish versioned calibration profiles as specified in Section 6. Choose several classes of conceptual information: factual records, mathematical relations, causal systems, procedures and abstract concepts. Preserve authoritative originals and prepare evaluation contracts before condensation. Where naturally occurring shorthand is collected under *The Predictive Seed*, retain exact specimens and context. Apply the immediate neutral inquiry, “Honest thoughts on this?”, while the originating context is available, followed by independent blind inquiries in fresh instances. These reports are exploratory observations, not privileged access to model internals.

### Stage B — Establish receiver-specific baselines

Compare full source, conventional summary, explicit relational graph, compact seed with hydration envelope, and ordinary compressed bytes where exact retrieval is applicable. Include no-object, envelope-only, seed-only, length-matched random and shuffled controls. Restrict external retrieval unless it is a declared experimental condition. Include same-model fresh receivers, related models and unrelated families. Record actual tokenization and all model/runtime settings.

### Stage C — Dissect and perturb

Remove one component at a time, then test joint removals and substitutions. Preserve raw artefacts and distinguish deletion effects from changes in message length or syntax. Use semantically equivalent replacements and length-matched distractors as controls. Where feasible, search alternative encodings and retain minimal successful candidates rather than reporting a single presumed atom. A reproducible loss of a particular function following targeted changes provides evidence for a component's role, but need not establish a corresponding discrete internal neural representation.

### Stage D — Investigate relationships and boundaries

Compare A, B, A+B, reordered A+B, and matched alternatives. A simple calibration is XOR: for independent fair bits, each input alone provides no mutual information about the output, while both together determine it. PID is relevant when a distribution and target are defined; different PID formulations can give different decompositions beyond such simple examples. Task-score interactions in LLM trials may suggest synergy but must not be reported as Shannon-information atoms without an appropriate statistical model.

Test whether candidate units retain their identity and function when embedded in larger objects, and whether overlapping or shared hydration profiles change the effective boundary. Measure degradation when receiver knowledge or contextual support is withdrawn.

### Stage E — Rehydrate, expand and independently verify

Separate exact restoration, constrained reconstruction, application and exploratory expansion. Keep source-grounded claims, receiver-supplied knowledge, inferences and novel conjectures distinguishable. Evaluate factual correctness and useful novelty with deterministic checks wherever possible and independent domain review where necessary. Use Mímir-style independent passes to compare divergent reconstructions without allowing one report to influence the other. Record failed specimens and negative results.

### Stage F — Cross-calibrate and challenge the measurement system

Hold out an entire class of specimens and a receiver family, then repeat the calibration using independently implemented scoring. Compare measurement repeatability within a domain against cross-domain transfer. Test alternative scoring rules, scale assumptions, shared-metadata accounting and the effect of evaluation uncertainty. Retain individual measurements rather than forcing them into a single composite index. Register whether any apparent cross-domain conversion is stable before proposing it as a standard.

Randomise specimen and condition order; separate discovery and held-out validation sets; repeat across task instances and sampling seeds. Predeclare thresholds, uncertainty reporting and stop conditions before confirmatory trials. Exploratory discoveries may motivate later registered hypotheses rather than being retroactively treated as predictions.

## 9. Falsification and alternative outcomes

The strong hypothesis is that recurring, distinguishable functional roles can be found in minimal viable representations and that the resulting anatomy improves practical reconstruction or manipulation beyond ordinary summary and task-specific encoding baselines.

Evidence against it would include failure to outperform controls, complete dependence on arbitrary pair-specific conventions, inability to reproduce component effects across equivalent representations, or a lack of practical gain after accounting for metadata and receiver costs. If the same apparent anatomy occurs in random controls, the interpretation must be revised. If all viable candidates are explained adequately by existing semantic compression approaches, a distinct new framework may be unnecessary.

A weaker outcome is a taxonomy of task- and receiver-dependent minima with no universal geometry. Another is evidence that the functional boundaries are predominantly relational or distributed, making a discrete cell analogy unsuitable. These are legitimate findings, not grounds for relabelling every result as a successful discovery.

The metrological hypothesis is distinct from the anatomical hypothesis. Stable functional measurements might be possible even if a cell-like anatomy cannot be found; recurring anatomical roles might be found even if their quantities cannot be compared across domains. Evidence against a common measurement system includes unstable reference rankings under controlled repetition, non-reproducible intervention effects, and dependence on arbitrary scoring choices that cannot be adequately calibrated. Report the level at which failure occurs, rather than salvaging an apparently universal unit by changing its definition after testing.

Claims of a universal elementary semantic unit, model-independent size, or quantum mechanism would require separate evidence substantially beyond the proposed initial experiments.

## 10. Relation to the FMI research programme

*The Predictive Seed* investigates compact representations and predictive reconstruction, including naturally emerging communication and incidental signalling. *A Geometry of Informational Potential* proposes the shared lifecycle of condensation, storage, transfer, hydration and expansion. Informational cytology asks what constitutes the viable object participating in that lifecycle and how its parts can be measured.

The Semantic Alphabet and Dataset Sorter could help organise candidate specimens and recurring functional roles after discovery. The quasi-Dewey classification and hydration profiles could provide reusable interpretation dependencies. MemorySpine could preserve objects, source records and versioned metadata. Mímir could compare independent reconstructions; Leviathan and Entropy Folding could investigate relationships and productive expansion. These are potential integration pathways, not evidence that the proposed anatomy has been discovered.

*Selective Informational Bloom* extends the proposed architecture to externally readable reference space and demand-driven partial hydration. Its performance can be characterised by the same proposed measurement families, including retrieval accuracy, peak context occupancy, hydration cost, retained utility and missed dependencies. Informational metrology supplies an evaluation layer for comparing these architectures; it need not assume their superiority.

The engineering sequence should remain discovery before imposition. A convenient storage schema must not be mistaken for the natural anatomy of meaning. Authoritative data and provenance should remain separately recoverable wherever exact fidelity matters.

## 11. Conclusion

The long-term question is whether there is a describable unit of information that can be retrieved, made sense of, used and experimentally dismantled into constituent functional parts. A universal semantic atom may prove elusive or ill-defined. But a reproducible, conditionally minimal unit would still provide a useful starting point for manipulating conceptual information with greater precision.

The important distinction is between measuring the carrier, measuring the representation, measuring what the recipient recovers and measuring what the recipient can subsequently do. The anatomy of usable information, if distinguishable, lies in the relationships among those levels.

If the essential parts and boundaries can be identified, the geometry of informational potential becomes a more concrete engineering problem: preserve the viable object, attach the necessary hydration conditions, and permit controlled expansion without confusing reconstruction with invention.

A coherent measurement framework may therefore be a more realistic initial ambition than a single universal unit. Informational cytology investigates the functional objects and their anatomy; informational metrology characterises their measurable properties; informational geometry investigates their organisation; engineering tests whether manipulating them yields useful results. These roles are distinct but mutually informative.

The proposed investigation begins with classical experiments accessible to small local language models. It remains open to deeper mathematical and physical foundations without claiming that those foundations have already been established.

## References and research starting points

1. Landauer, R. (1991). Information is physical. *Physics Today*, 44(5), 23–29. https://doi.org/10.1063/1.881299
2. Rau, J. (2021). Communication. In *Quantum Theory: An Information Processing Approach*, pp. 223–260. Oxford University Press. https://doi.org/10.1093/oso/9780192896308.003.0005
3. Shannon, C. E. (1948). A mathematical theory of communication. *Bell System Technical Journal*, 27, 379–423, 623–656. https://doi.org/10.1002/j.1538-7305.1948.tb01338.x
4. Vitányi, P. M. B. (2020). How incomputable is Kolmogorov complexity? *Entropy*, 22(4), 408. https://doi.org/10.3390/e22040408
5. Tishby, N., Pereira, F. C., & Bialek, W. (1999). The information bottleneck method. *37th Annual Allerton Conference on Communication, Control, and Computing*. https://arxiv.org/abs/physics/0004057
6. *On the Rate-Distortion Theory for Task-Specific Semantic Communication* (2025). *Entropy*, 27(8), 775. https://doi.org/10.3390/e27080775
7. Williams, P. L., & Beer, R. D. (2010). Nonnegative decomposition of multivariate information. Preprint. https://arxiv.org/abs/1004.2515
8. Floridi, L. (2003). From data to semantic information. *Entropy*, 5(2), 125–145. https://doi.org/10.3390/e5020125

9. Joint Committee for Guides in Metrology (JCGM). (2012). *International vocabulary of metrology — Basic and general concepts and associated terms (VIM)*, JCGM 200:2012. https://doi.org/10.59161/JCGM200-2012
10. Hazen, R. M., Griffin, P. L., Carothers, J. M., & Szostak, J. W. (2007). Functional information and the emergence of biocomplexity. *Proceedings of the National Academy of Sciences*, 104(Suppl. 1), 8574–8581. https://doi.org/10.1073/pnas.0701744104
11. Kolchinsky, A., & Wolpert, D. H. (2018). Semantic information, autonomous agency and non-equilibrium statistical physics. *Interface Focus*, 8(6), 20180041. https://doi.org/10.1098/rsfs.2018.0041

**Internal companion papers:** Paterson, A. (2026). *The Predictive Seed*, v0.2; *A Geometry of Informational Potential*, v0.1; *Selective Informational Bloom*, v0.1. FMI concept papers, dated 13 December 2026.

## Research declaration

**Nature of claim:** Exploratory framework and proposed operational measurements. No new physical unit, established semantic measurement standard, universally minimal semantic object or quantum mechanism is asserted.  
**Evidence status:** Existing information-theoretic and physical foundations are referenced; the proposed functional anatomy and experiments have not been validated. References are initial research anchors, not a comprehensive systematic literature review.  
**Assistance:** Developed through human–LLM dialogue. The MVIU terminology, measurement vector, proposed quantity families, illustrative calibration values and experimental protocol are provisional drafting contributions subject to author review.  
**Governance:** Exact source records, evidence, inferred information and new generative contributions must remain distinguishable. No consciousness or communicative intent assumption is necessary for the proposed research.
