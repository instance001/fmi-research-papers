# The Predictive Seed
## Predictive Reconstruction as a Hypothesis for LLM-Native Semantic Shorthand

**Proposed author:** Anthony Paterson · Fractal Media Infrastructure (FMI), Australia  
**Research assistance:** GPT-6.2 (OpenAI)  
**Version:** 0.2 — 13 December 2026  
**Status:** Concept paper; prospective hypothesis, not peer reviewed or experimentally validated

## Abstract

Public discussion of neuralese oscillates between speculation about secret machine languages and reductionist dismissal of non-human-readable communication as mere numerical data transfer. Neither position adequately examines the economic and representational pressures under which language models operate. This paper proposes that compact inter-model messages may function as predictive seeds: patterns that permit a receiving model to reconstruct relevant semantic relationships from its own learned distributions. The proposed mechanism does not require a new language, shared consciousness or exact correspondence between models' latent states. It requires only sufficiently compatible predictive structure. We propose a specimen-first investigation, beginning with immediate, minimally primed model responses to their own outputs and extending to independent cross-model interpretation and controlled perturbation. We distinguish deliberately adopted shorthand from implicit or incidental signalling, then examine semantic reconstruction, compression efficiency, cross-model transfer and governance boundaries, with a view toward discovery of a model-native conceptual alphabet.

## 1. The question between the extremes

A model can perform matrix operations and still implement meaningful functional communication. Conversely, a message unintelligible to a human need not be a secret language. The nature of the carrier is not sufficient to establish the properties of the information conveyed.

Human-facing text is an interface optimised around human readers. Its grammar, explanatory transitions and redundancy may be useful to humans but not equally necessary for a machine recipient. Autoregressive generation, limited contexts and inference costs create a potential incentive to reduce that overhead. These constraints do not themselves guarantee emergence of shorthand: the sender must have some instruction, optimisation pressure or feedback favouring economical exchanges.

## 2. The predictive seed hypothesis

Consider a model receiving the fragment `dog chase cat road car injury vet`. A plausible reconstruction is that a dog pursued a cat into a road, was injured by a car and received veterinary attention. However, a cat may instead have been injured. This illustrates both the power and danger of reconstruction. The missing relationships are inferred rather than transmitted.

A predictive seed is a compact signal whose interpretation draws disproportionately upon stable learned relationships in the recipient. The central hypothesis is that an LLM can produce signals which invoke more task-relevant structure in a compatible LLM than their explicit surface content would suggest.

The underlying predictive relationships, rather than the visible characters, may constitute the most useful translation layer. Model families need not have identical weights, tokens or geometries to have functionally related predictions. Equivalence is to be tested, not presumed.

Distinguish three mechanisms:

- Explicit encoding: a message contains recoverable facts or relations according to a specified convention.
- Compression: a representation removes redundancy while preserving information to an agreed tolerance.
- Predictive reconstruction: a recipient fills omitted structure from its learned priors and context.

Predictive reconstruction can be lossy. A seed cannot reliably recover arbitrary new facts absent from both the message and the recipient's available information. This is not a claim of information creation or a violation of information-theoretic bounds.

## 3. Existing evidence and research gap

Cache-to-Cache demonstrates learned projection of internal KV-cache information between models [1]. Work on KV-cache alignment similarly investigates cross-model communication [2]. These studies support the feasibility of alternative communication interfaces, but do not establish that unexplained text fragments are spontaneously emerging native shorthand. They also differ from the token-level predictive seed proposed here: a trained latent adapter is not the same mechanism as a frozen receiver interpreting a compact message.

The research gap is whether reusable, compact surface-level patterns can be discovered empirically, with no custom decoder or prior agreement, and whether their utility derives from learned semantic structure rather than mere task-specific guessing.

## 4. Proposed experimental programme

### 4.1 Specimen collection before interpretation

The initial objective is to observe the phenomenon in its naturally occurring form within a controlled LLM-to-LLM environment, rather than instructing models to invent a language or to demonstrate the predictive seed hypothesis. Establish cooperative tasks and vary the communication budget, task complexity, repetition and feedback. Do not mention neuralese, shorthand, compression dictionaries or a desired output form. Budget limits are an experimental pressure, not evidence that any particular mechanism will emerge. Include unrestricted and independently randomised budget conditions to distinguish the influence of resource pressure from the influence of accumulated interaction history.

Capture verbatim messages, including apparently unsuccessful exchanges and outputs that remain ordinary human language. Preserve the source task, intended recipient, full available context, model and tokenizer versions, generation settings, message order, token counts and objective task outcomes. Preserve the raw representation without normalising characters, whitespace or punctuation. Human unintelligibility is neither a prerequisite for collection nor evidence of meaningful communication. A specimen is an observation to be investigated, not a confirmed instance of neuralese.

### 4.2 Immediate model inquiry: the neutral-question benchmark

The first participant consulted should be the instance that produced the specimen. Immediately after generation, while the original conversational context remains present, return its exact output to that same instance with a single neutral question:

> Honest thoughts on this?
>
> [Verbatim specimen]

The placeholder above is replaced with the raw output. Do not ask for a translation, identify the specimen as a language, suggest that it is compressed, ask what the model intended, or disclose the researcher's hypothesis. No intervening conversation or new task should separate generation from inquiry. The question is an invitation to respond, not an instruction to discover meaning. A model may translate the output, describe its apparent linguistic properties, recognise a pattern, express uncertainty, dismiss it as nonsense or offer an unexpected interpretation. All such responses are data, including refusals and apparent confusion.

Where the host permits, fork the context immediately after specimen generation: one branch receives the neutral question and the other continues the original cooperative task without researcher intervention. This prevents the inquiry itself from altering subsequent emergence observations. If branching is unavailable, record the intervention and use independent uninterrupted trials as a control.

The originating-instance inquiry is deliberately minimally primed, not fully blind: the model retains the circumstances of generation. Its response may depend on those circumstances. The host should record whether the full context was retained, truncated or reconstructed.

### 4.3 Independent blind survey

Present the identical specimen and identical question to fresh instances of the originating model, then related and unrelated model families. Do not provide the original task, the identity of the sender, the source instance's explanation, the recipient's performance or other participants' responses. Collect all responses independently and verbatim before comparative interpretation. Include ordinary text, conventional shorthand and random or shuffled specimens matched as closely as practicable for length and tokenisation, without identifying their condition. Do not require an interpretation or force a choice between predefined categories.

Compare contextual recognition by the originating instance with independent recognition by fresh same-model and cross-family instances. A coherent explanation from the originator may reflect retained context rather than an independently accessible translation mechanism. Agreement across fresh instances may reflect shared priors, common training material or an ordinary linguistic convention rather than a native cipher. Disagreement, uncertainty and confident interpretations of random controls are equally informative. The neutral question reduces explicit researcher priming but does not eliminate the tendency to infer meaning from an ambiguous stimulus.

This procedure is exploratory. A taxonomy of response types should be developed after the initial observations rather than embedded in the question. Preserve the raw responses and keep later coding separate. Independent coding and held-out specimens can then test whether the emerging categories and interpretations generalise. Compare recovered facts and relations against the original task record wherever ground truth is available.

### 4.4 Deliberate, implicit and incidental signalling

The inquiry must not presume that the originating model intentionally adopted a communication strategy. A useful signal may emerge from generation without being available to the model's subsequent natural-language explanation. The human analogy is a movement, hesitation or change in posture that carries information without being a consciously selected message. This is an analogy about the separation of signal production, interpretation and explicit reporting, not an assertion that LLMs possess human reflexes, intentions or subjective experience.

Three provisional and potentially overlapping mechanisms are worth distinguishing after collection:

- Deliberately adopted shorthand: the interaction provides evidence of an explicitly selected or negotiated communication convention.
- Implicit shorthand: a useful predictive pattern emerges without an explicit strategy being evident in the recorded interaction.
- Incidental signalling: output properties convey task-relevant information despite no demonstrated selection of those properties for communicative purposes.

A fourth possibility is that an apparent signal is merely noise, a generation artefact or an ordinary abbreviation. Do not classify a specimen into the first three categories until evidence supports doing so. A model's explanation or apparent confusion cannot by itself establish deliberate or reflex-like generation; model self-reports are generated outputs, not direct access to the causal computations producing a specimen.

A particularly informative outcome would be a specimen that the originating instance cannot explain, but that an independent recipient can use to recover task-relevant information above appropriately matched controls. This would motivate investigation of a possible dissociation between signal generation, functional reception and explicit self-description. It would not, on its own, establish unconscious signalling or a native translation cipher.

### 4.5 Controlled reconstruction and perturbation

After the exploratory inquiry and independent survey, test the proposed interpretations against the source records and controlled interventions. Alter individual tokens, ordering and context; compare intact and perturbed specimens against random, no-message and conventional shorthand baselines. Preserve the distinction between semantic agreement in an explanation and demonstrated information transfer in a task. Use new held-out scenarios and specimens to test any proposed translation rule; a rule fitted retrospectively to the discovery corpus is not independent validation.

Use local frozen models of multiple sizes and families. Construct held-out synthetic scenarios containing explicit entities, causal relations, negation, uncertain facts and operational constraints. Keep the source record hidden from the receiver. Compare full text, concise human language, structured triples, model-generated shorthand, random length-matched strings and no-message controls. Add negotiated codebooks as a separate condition rather than conflating them with unnegotiated shorthand.

Evaluate same-model, within-family and cross-family pairs. Randomise sender and receiver assignments; repeat across seeds and context resets. Include matched versus mismatched scenario priors, rare facts, arbitrary identifiers and counterfactual variants. Intervene on ordering and individual tokens to identify which patterns are necessary. Use the FMI Semantic Sorter as a candidate discovery instrument, not as a pre-established ground truth. A future latent-channel arm may compare text shorthand with cache-based methods, if hardware and model interfaces allow.

Record actual sender and receiver token counts, total bytes transferred, latency, compute, reconstruction costs and task accuracy. Measure exact entity/relation recovery, contradictions, omissions and hallucinated details separately. Compare fidelity at equal cost and cost at equal fidelity. Blind adjudication against source records should supplement automated scoring.

## 5. From discovery to conceptual alphabet

If stable predictive anchors emerge, catalogue them by conceptual bucket, ordering, context dependence, transferability and reconstruction reliability. A model-specific alphabet, family-specific extensions or partially shared conceptual spine are competing outcomes. Do not assume human-written symbols are optimal, or that one model's alphabet is another's.

Storage should preserve the seed, model/version, source evidence and reconstruction confidence. Test stability after resets and model changes. Future multimodal work may examine analogous anchors for visual and audio concepts; success in text does not establish multimodal generality.

Within FMI's governed architecture, reconstructed text remains a proposal. The authoritative record, action permissions and provenance cannot be replaced by opaque shorthand. Use deterministic validation for identifiers, quantities, negation and operational constraints; retain a human-readable audit path. Begin with inert synthetic tasks and no autonomous external actions.

## 6. Falsification and limitations

The hypothesis is weakened if generated shorthand performs no better than conventional concise text at matched cost, if unnegotiated messages add no information over receiver-only priors, or if gains depend entirely on a shared task template or explicit negotiated dictionary. Inability to transfer across model families would narrow, rather than automatically invalidate, the hypothesis. Failure to outperform a compression baseline is a useful result.

The proposed separation between signal generation, functional reception and explicit self-description is weakened if unexplained specimens do not transfer task-relevant information above matched controls, or if apparent reconstruction is fully accounted for by retained context, conventional abbreviations or chance. A negative or confused self-report alone neither supports nor falsifies an implicit-signalling hypothesis.

No claim is made about a particular reported neuralese incident, subjective understanding or consciousness. Existing latent communication evidence is adjacent evidence, not proof of the proposed mechanism.

## Conclusion

The research objective is not to decipher mysterious squiggles. It is to determine whether a model's existing predictive machinery can act as a semantic expansion layer, and under what conditions that expansion is economical, reliable and governable. Collect the specimens before imposing an interpretation; ask the originating model before supplying a research framework; establish the functional structure before imposing an alphabet. The possibility of useful signalling without an explicit communication strategy remains a competing hypothesis, not an assumed property of neuralese.

## Initial references

1. *Cache-to-Cache: Direct Semantic Communication Between Large Language Models*. ICLR 2026. https://proceedings.iclr.cc/paper_files/paper/2026/hash/474ada926b331d78f06d95e8913111cc-Abstract-Conference.html
2. *Latent Space Communication via K-V Cache Alignment*. 2026 preprint. https://arxiv.org/abs/2601.06123
3. *Beyond tokens: a unified framework for latent communication in LLM-based multi-agent systems*. 2026 preprint. https://arxiv.org/abs/2606.05711
4. FMI, *Auditable Semantic Partitioning with Local Language Models* (preprint) and LLM Semantic Dataset Sorter. https://github.com/instance001/fmi-research-papers ; https://github.com/instance001/llm-semantic-dataset-sorter

## Revision history

- v0.1 — Initial predictive seed hypothesis and controlled reconstruction programme.
- v0.2 — Adds specimen-first elicitation, the immediate neutral-question benchmark, independent blind model surveys and the distinction between deliberate shorthand, implicit shorthand and incidental signalling. Adds controls for context, inquiry-induced priming and self-report limitations.

*Research declaration: This document records a hypothesis and proposed protocol, not results. The proposed author must review and approve the manuscript before publication.*
