# The Predictive Seed
## Predictive Reconstruction as a Hypothesis for LLM-Native Semantic Shorthand

**Proposed author:** Anthony Paterson · Fractal Media Infrastructure (FMI), Australia  
**Research assistance:** GPT-6.2 (OpenAI)  
**Version:** 0.1 — 13 December 2026  
**Status:** Concept paper; prospective hypothesis, not peer reviewed or experimentally validated

## Abstract

Public discussion of neuralese oscillates between speculation about secret machine languages and reductionist dismissal of non-human-readable communication as mere numerical data transfer. Neither position adequately examines the economic and representational pressures under which language models operate. This paper proposes that compact inter-model messages may function as predictive seeds: patterns that permit a receiving model to reconstruct relevant semantic relationships from its own learned distributions. The proposed mechanism does not require a new language, shared consciousness or exact correspondence between models' latent states. It requires only sufficiently compatible predictive structure. We propose a controlled investigation of semantic reconstruction, compression efficiency, cross-model transfer and governance boundaries, with a view toward discovery of a model-native conceptual alphabet.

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

Use local frozen models of multiple sizes and families. Construct held-out synthetic scenarios containing explicit entities, causal relations, negation, uncertain facts and operational constraints. Keep the source record hidden from the receiver. Compare full text, concise human language, structured triples, model-generated shorthand, random length-matched strings and no-message controls. Add negotiated codebooks as a separate condition rather than conflating them with unnegotiated shorthand.

Evaluate same-model, within-family and cross-family pairs. Randomise sender and receiver assignments; repeat across seeds and context resets. Include matched versus mismatched scenario priors, rare facts, arbitrary identifiers and counterfactual variants. Intervene on ordering and individual tokens to identify which patterns are necessary. Use the FMI Semantic Sorter as a candidate discovery instrument, not as a pre-established ground truth. A future latent-channel arm may compare text shorthand with cache-based methods, if hardware and model interfaces allow.

Record actual sender and receiver token counts, total bytes transferred, latency, compute, reconstruction costs and task accuracy. Measure exact entity/relation recovery, contradictions, omissions and hallucinated details separately. Compare fidelity at equal cost and cost at equal fidelity. Blind adjudication against source records should supplement automated scoring.

## 5. From discovery to conceptual alphabet

If stable predictive anchors emerge, catalogue them by conceptual bucket, ordering, context dependence, transferability and reconstruction reliability. A model-specific alphabet, family-specific extensions or partially shared conceptual spine are competing outcomes. Do not assume human-written symbols are optimal, or that one model's alphabet is another's.

Storage should preserve the seed, model/version, source evidence and reconstruction confidence. Test stability after resets and model changes. Future multimodal work may examine analogous anchors for visual and audio concepts; success in text does not establish multimodal generality.

Within FMI's governed architecture, reconstructed text remains a proposal. The authoritative record, action permissions and provenance cannot be replaced by opaque shorthand. Use deterministic validation for identifiers, quantities, negation and operational constraints; retain a human-readable audit path. Begin with inert synthetic tasks and no autonomous external actions.

## 6. Falsification and limitations

The hypothesis is weakened if generated shorthand performs no better than conventional concise text at matched cost, if unnegotiated messages add no information over receiver-only priors, or if gains depend entirely on a shared task template or explicit negotiated dictionary. Inability to transfer across model families would narrow, rather than automatically invalidate, the hypothesis. Failure to outperform a compression baseline is a useful result.

No claim is made about a particular reported neuralese incident, subjective understanding or consciousness. Existing latent communication evidence is adjacent evidence, not proof of the proposed mechanism.

## Conclusion

The research objective is not to decipher mysterious squiggles. It is to determine whether a model's existing predictive machinery can act as a semantic expansion layer, and under what conditions that expansion is economical, reliable and governable. Discover the structure before imposing the alphabet.

## Initial references

1. *Cache-to-Cache: Direct Semantic Communication Between Large Language Models*. ICLR 2026. https://proceedings.iclr.cc/paper_files/paper/2026/hash/474ada926b331d78f06d95e8913111cc-Abstract-Conference.html
2. *Latent Space Communication via K-V Cache Alignment*. 2026 preprint. https://arxiv.org/abs/2601.06123
3. *Beyond tokens: a unified framework for latent communication in LLM-based multi-agent systems*. 2026 preprint. https://arxiv.org/abs/2606.05711
4. FMI, *Auditable Semantic Partitioning with Local Language Models* (preprint) and LLM Semantic Dataset Sorter. https://github.com/instance001/fmi-research-papers ; https://github.com/instance001/llm-semantic-dataset-sorter

*Research declaration: This document records a hypothesis and proposed protocol, not results. The proposed author must review and approve the manuscript before publication.*
