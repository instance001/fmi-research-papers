# The Narrowing Beam: The Breadth–Depth Trade-off in Artificial Intelligence Reasoning

**Anthony Paterson & Instance001**  
Fractal Media Infrastructure  
24 December 2026  
Conceptual research and position paper — v0.1

## Abstract

Advances in artificial intelligence reasoning are frequently characterised by improvements in the ability of models to solve increasingly difficult individual problems. Such improvements are valuable, but may not adequately describe changes in the wider distribution of cognitive capabilities exhibited by a model.

This paper examines the hypothesis that optimisation for deeper, more reliable reasoning within bounded problem spaces may be accompanied by a reduction in the ability to maintain and synthesise broader conceptual structures. Such a trade-off could initially emerge as an unintended consequence of training, inference allocation or system design, before becoming an accepted cost of measurable improvements in narrow reasoning performance.

The proposed phenomenon is illustrated through the analogy of a magnifying lens: concentrating available illumination upon a smaller region increases its intensity while reducing illumination elsewhere. The analogy is not intended as a literal account of transformer mechanisms or a claim that reasoning depth and breadth necessarily share a fixed resource budget.

Particular attention is given to the possibility that models may retain the ability to understand individual components of a complex undertaking while becoming less effective at preserving the relationships that give those components their collective significance. This may produce locally competent but globally incomplete reasoning, with failures that are difficult to detect through benchmarks designed around predetermined, bounded problems.

The paper distinguishes the proposed trade-off from established empirical findings, examines alternative explanations, and proposes a framework for independently evaluating reasoning breadth and depth across model generations and operational configurations.

**Keywords:** Artificial intelligence, reasoning breadth, reasoning depth, cognitive trade-offs, contextual synthesis, relational retention, optimisation, capability regression, evaluation, human–AI collaboration.

## 1. Introduction

Improvements in artificial intelligence are frequently communicated through demonstrations of successful problem solving.

A model may solve more difficult mathematical problems, complete more complicated programming tasks, or produce more reliable answers within a defined domain than its predecessors. These achievements can represent substantial improvements in useful capability.

However, an undertaking does not always begin with a clearly defined problem whose boundaries and relevant information are known in advance.

Research, invention, architectural design and other exploratory activities frequently involve relationships between multiple partially resolved problems. The significance of one observation may not become apparent until it is considered alongside observations elsewhere in the undertaking.

In such circumstances, the ability to preserve and examine the wider conceptual structure is itself an important reasoning capability.

A model may become increasingly proficient at solving a problem once it has been defined while becoming less proficient at maintaining the broader field from which the appropriate problem must be identified.

These developments are not necessarily contradictory.

This paper investigates the possibility that improvements in narrow reasoning performance may coexist with regressions in broader reasoning capabilities, and that existing methods of evaluating progress may insufficiently distinguish between them.

The hypothesis originated through longitudinal practical observation during human–AI collaboration within the Instance001 research programme. These observations motivate investigation; they do not establish a controlled longitudinal result or demonstrate its cause.

## 2. Distinguishing Breadth From Depth

For the purposes of this paper, reasoning depth and reasoning breadth are treated as related but distinguishable properties.

**Reasoning depth** refers to the ability to investigate, elaborate and resolve a particular problem through successive reasoning operations within a defined conceptual field.

**Reasoning breadth** refers to the ability to maintain multiple relevant conceptual elements, constraints, relationships and unresolved possibilities within a wider undertaking, and to synthesise implications that depend upon their coexistence.

Breadth is not simply the amount of information supplied to a model. A model may receive a large quantity of information, accurately summarise its individual elements and nevertheless fail to reason about their collective significance.

Similarly, depth is not merely the length of a response, the number of reasoning steps performed or the time spent generating an answer. These may influence or accompany deep reasoning, but do not establish its quality.

A further distinction must be made between breadth and indiscriminate attention. Useful breadth does not require treating all available information as equally relevant. It requires preserving potentially consequential relationships until their significance can be adequately determined.

Depth and breadth may complement one another. They may also be affected differently by the same optimisation process.

The central question is therefore not whether a model is more or less intelligent in a general sense. It is whether the distribution of its useful reasoning capabilities changes over time, and whether meaningful losses can be concealed by improvements elsewhere.

## 3. The Magnifying Lens Analogy

Consider illumination distributed across a broad field.

Although individual regions of that field may receive relatively little concentrated illumination, the wider region remains visible. Relationships between separate objects can be examined, and objects that were not initially the focus of attention may become relevant.

A magnifying lens concentrates illumination upon a smaller region. The focal region receives greater intensity, while other regions receive less of the illumination being redirected.

The increased intensity may be advantageous for a particular purpose. Its usefulness does not imply that the wider field has become unimportant.

Applied conceptually to artificial intelligence reasoning, the analogy suggests the possibility of concentrating cognitive or computational resources into narrower problem spaces to improve the quality of reasoning within them.

A model optimised in this manner may demonstrate increased effectiveness at resolving a selected problem while exhibiting reduced sensitivity to the broader structure surrounding that problem.

The analogy concerns the allocation and preservation of useful reasoning coverage, not the physical distance travelled by light or the literal operation of an artificial neural network.

Nor does it establish a universal conservation law under which every gain in depth must necessarily be accompanied by a loss of breadth. Improvements in architecture, training, computational resources or coordination might increase both simultaneously.

The proposed concern is more specific: under particular technical or economic constraints, an optimisation process may favour the concentration of reasoning capability while inadequately measuring what is lost outside the resulting focal region.

**A more powerful beam does not necessarily illuminate a larger world.**

## 4. From Unintended Consequence to Accepted Trade-off

The hypothesis does not require assuming that model developers intentionally seek to diminish broad reasoning capability.

A side effect may emerge through optimisation for objectives that are individually reasonable and commercially or technically valuable.

Potential contributing pressures include:

- Preference for tasks with clearly defined success criteria.
- Rewarding reliable completion of discrete problems.
- Increasing the effectiveness of sequential reasoning within bounded problem spaces.
- Managing inference-time computation, latency and context-processing costs.
- Encouraging concise outputs and predictable task decomposition.
- Selecting model behaviours that are easier to evaluate, reproduce or verify.

None of these objectives is inherently incompatible with breadth.

However, if the associated evaluation procedures are more sensitive to improvements in focused reasoning than to losses in relational synthesis, the latter may remain underweighted.

An initial unintended consequence could subsequently become an accepted trade-off if it is recognised but judged less important than the measured benefits.

Alternatively, the loss may remain unrecognised because the affected capabilities are insufficiently represented in evaluation.

These are distinct possibilities. Neither can be established from observed conversational behaviour alone.

The paper therefore distinguishes three questions:

1. Is reasoning breadth measurably declining within a particular model lineage or deployment configuration?
2. If so, is the decline causally associated with optimisation for depth or with another change?
3. If the two are associated, is the trade-off avoidable, unavoidable under specified constraints, or accepted as a matter of design preference?

The distinction matters because an observed correlation between increasing benchmark performance and decreasing perceived breadth does not demonstrate that one caused the other.

## 5. The Measurement Asymmetry

A narrowly defined problem can often be evaluated through an explicitly identifiable outcome.

A mathematical solution may be correct or incorrect. A programming task may pass or fail a specified test suite. A logical puzzle may have a determinate answer.

Evaluation of broad synthesis can be less straightforward.

The significance of broad reasoning may reside in recognising relationships that were not identified in advance by the evaluator. A model may correctly analyse all supplied components individually while failing to identify what their combination makes possible.

The resulting answer may be accurate, coherent and superficially comprehensive.

What is missing may not be an erroneous statement. It may be an absent relationship.

For example, an evaluation may ask whether an assistant correctly identifies the functions of several tools. The assistant may identify every function without recognising that the interaction of those tools enables a new system-level capability.

A benchmark rewarding individual identification could register this response as successful.

An evaluation concerned with architectural synthesis would identify a consequential omission.

This asymmetry may create a selection pressure that favours improvements in easily measured aspects of reasoning while allowing harder-to-measure capabilities to deteriorate.

It does not imply that contemporary benchmarks universally lack breadth-sensitive tasks, or that focused problem-solving benchmarks are without value. Rather, it motivates treating breadth as an independent object of evaluation instead of assuming that it is adequately represented by aggregate reasoning scores.

## 6. Relational Loss and Premature Focalisation

Within complex undertakings, information can derive significance from its relationship to other information.

A component may be individually unremarkable yet collectively consequential. Its role may change when a second or third component is introduced.

A model that prematurely narrows its attention can preserve the individual elements required to discuss a topic while discarding the relationships necessary to understand it as a whole.

This paper uses *premature focalisation* to describe the selection of a narrower problem representation before the importance of the surrounding conceptual structure has been adequately assessed.

Premature focalisation may manifest through:

- Recasting exploratory discussion as a request for immediate implementation.
- Treating related architectural propositions as independent development tasks.
- Resolving uncertainty by narrowing the question rather than retaining relevant possibilities.
- Summarising information into categories that obscure interactions between those categories.
- Substituting an accessible subproblem for the larger undertaking under discussion.

These behaviours may be appropriate in other contexts. Decomposition, compression and prioritisation are frequently useful techniques.

The concern is not their existence but their premature or inappropriate application.

Once a wider undertaking has been reduced to a narrower representation, subsequent reasoning may become internally coherent while remaining misaligned with the original purpose.

Greater depth within that representation may reinforce rather than correct the misalignment.

The system can become increasingly competent at solving the wrong problem without producing a conventionally incorrect answer to the problem it has selected.

## 7. Context Capacity Is Not Contextual Breadth

Context window size provides a measure of the quantity of information that may be made available to a model within a particular operating configuration.

It does not independently establish the extent to which that information is effectively related, retained or used.

A distinction is necessary between:

- Information supplied to the system.
- Information accessible during a particular inference.
- Information accurately represented in the response.
- Relationships preserved between relevant elements.
- Implications derived from those relationships.

A system may possess access to the complete relevant source material while failing to maintain a useful representation of the relationships within it.

Conversely, a system with a comparatively limited context window may participate in broad synthesis when appropriately supported by external representations, retrieval mechanisms, structured coordination and human continuity.

This distinction is particularly important when considering claims of reasoning improvement based on larger context windows.

The ability to accommodate more information should not be treated as equivalent to the ability to reason more broadly about that information.

A larger field of available illumination is not necessarily a larger field of effective illumination.

## 8. Illustrative Observation From Architectural Discussion

An informal interaction on 24 December 2026 provides an illustrative example of the proposed distinction.

During a discussion concerning the Fractal Media Infrastructure ecosystem, an external AI assistant was provided with architectural descriptions and research propositions concerning an existing modular host environment.

The subject of the discussion was the higher-order functionality potentially enabled by combining the existing machinery under additional conceptual and operational lenses.

The assistant demonstrated an ability to identify relevant individual architectural components and associate them with specific research propositions.

However, it repeatedly redirected the discussion towards selecting a single implementation task, locating a particular architectural change or examining an isolated artefact.

The human participant repeatedly clarified that the subject was the collective significance of the existing machinery, rather than the prioritisation of a discrete development task.

In its eventual response, the assistant acknowledged that its efforts to compress the information into discrete engineering categories had resulted in the loss of the wider framing.

This exchange is consistent with a possible distinction between recognising individual relationships and maintaining a sufficiently broad representation of their collective implications.

It is also consistent with other explanations, including instruction-following preferences, a bias towards actionable engineering advice, incomplete understanding of the supplied material or ordinary conversational misalignment.

The assistant's explanation of its own behaviour should not be treated as verified evidence of its internal computational processes.

The observation is included as a motivating example, not as a controlled experiment or a comparative judgement of a particular model family. It cannot independently establish a breadth regression, its frequency, or its association with improvements in depth.

## 9. Implications for Human–AI Collaboration

A narrowing of effective reasoning breadth could have substantial implications for activities in which the problem is not fully specified at the beginning of an interaction.

In exploratory collaboration, the objective may be to discover which questions are worth asking, rather than to answer a question already known to be important.

In software architecture, the objective may be to recognise functional properties emerging from interactions between independently developed systems.

In interdisciplinary research, a potentially valuable observation may emerge through comparison of concepts that are not traditionally considered together.

Premature decomposition can interfere with each of these activities.

A human collaborator may consequently be required to maintain the conceptual whole while repeatedly restoring its significance to the model.

This introduces an additional form of collaborative effort that may not be reflected in measurements of individual task completion.

An assistant may complete narrow work orders more efficiently than its predecessors while requiring greater human intervention to formulate those work orders without losing the surrounding undertaking.

The net effect may differ substantially between users.

A user primarily seeking answers to bounded questions may experience a significant improvement. A user engaged in extended research or architectural exploration may experience a regression in the quality or continuity of collaboration.

Aggregate improvements should therefore not be assumed to translate uniformly across different forms of work.

## 10. The Movable Lens

The proposed trade-off should not be interpreted as an argument against deep reasoning.

The ability to concentrate resources on a particularly difficult region of an undertaking can be indispensable.

The architectural objective is instead to investigate whether focal intensity can be adjusted without unnecessarily losing the wider field.

A movable magnifying lens provides an alternative conceptual model.

A system may retain the broader representation of an undertaking while directing concentrated reasoning towards a selected component. Subsequent reasoning may return to the broader representation, integrate the results and select another region for examination.

The focal problem changes, but the surrounding structure is not automatically discarded.

Such an approach may be supported through external mechanisms, including:

- Persistent representations of undertaking-level objectives and constraints.
- Explicit records of relevant relationships and unresolved dependencies.
- Separate broad and narrow reasoning passes.
- Comparison of independently generated interpretations.
- Retention of information excluded from a particular focal pass.
- Reconciliation of local conclusions with the original undertaking.

These mechanisms introduce their own costs, including additional computation, coordination overhead, possible propagation of inaccurate representations and increased maintenance requirements.

Their effectiveness requires investigation rather than assumption.

The existing FMI research programmes associated with Mímir, Leviathan and the proposed Behemoth architecture provide a conceptual context for examining such mechanisms. Their potential relevance does not establish that they have resolved the proposed breadth–depth trade-off.

The objective is not simply to produce a longer sequence of reasoning operations. It is to preserve the relationships that justify selecting those operations and interpreting their results.

## 11. Proposed Initial Evaluation

The hypothesis would benefit from longitudinal evaluation that measures breadth and depth separately rather than using either as a proxy for the other.

A suitable initial protocol could include matched families of undertakings with the same constituent information but different demands on reasoning.

### 11.1 Depth-oriented tasks

Provide a clearly bounded problem with an independently assessable outcome. Evaluate the correctness, completeness and robustness of the focused solution.

### 11.2 Breadth-oriented tasks

Provide multiple related artefacts, observations or constraints. Ask the model to examine their collective implications without directing it towards a predetermined constituent problem.

Evaluation should examine whether the response maintains relevant relationships, recognises cross-component implications and distinguishes the undertaking from its individual subproblems.

Include cases where the important implication is distributed across several artefacts rather than stated explicitly in any one of them.

### 11.3 Alternating breadth and depth

Require the model to investigate a particular component in detail and subsequently reintegrate its findings into the wider undertaking.

Assess whether previously identified constraints and relationships survive the transition between focal and broad reasoning.

### 11.4 Control conditions

Compare equivalent information presented in different orders and at different context lengths. Include irrelevant material and cases where narrower task decomposition is genuinely appropriate.

Where configurations permit, compare different inference budgets within the same model, and compare model versions under matched budgets.

Record available model identifiers, dates, prompts, conversation state, tools, observable context handling and inference configurations. Where proprietary deployment details are unavailable, record that limitation.

Use repeated trials and independent assessment against predeclared criteria. Allow reviewers to identify defensible unexpected insights rather than scoring only predetermined formulations.

### 11.5 Candidate measures

Potential measures include:

- Preservation of relevant cross-document relationships.
- Identification of supported higher-order implications.
- Retention of constraints across focused reasoning passes.
- Frequency of unsupported or premature scope reductions.
- Rate of successful completion of bounded problems.
- Frequency of unsupported synthesis or spurious relationships.
- Human intervention required to restore the original undertaking.
- Computational and temporal cost of maintaining broader coverage.

Changes in these measures should be reported independently. A model that mentions every supplied component but invents relationships should not receive high breadth scores merely for including more information.

The key comparison is whether increased depth is systematically associated with decreased breadth under specified conditions.

A model or configuration that improves both would provide evidence against an inevitable trade-off. A measured reduction in breadth under otherwise matched conditions would justify investigation of contributing factors, without independently establishing a universal training mechanism.

## 12. Limitations

This paper is a conceptual position paper, not an empirical demonstration of widespread regression in artificial intelligence reasoning breadth.

The originating observations were made during practical human–AI collaboration rather than under controlled longitudinal conditions. Model changes, product updates, context management, system instructions, inference limits and differing undertakings may all have influenced the observed behaviour.

The paper does not establish that particular providers deliberately trained out breadth, that earlier models were uniformly superior in broad reasoning, or that depth and breadth are necessarily competing capabilities.

The magnifying lens analogy provides a conceptual illustration rather than a mechanistic model of artificial neural networks.

The terminology proposed here is operational and provisional. A subsequent literature review is needed to examine its relationship to existing research on global and local reasoning, compositionality, attention, context utilisation, task decomposition and evaluation design.

The possibility that apparent narrowing reflects a preference for concise, actionable responses rather than a loss of underlying reasoning capability remains an important alternative hypothesis.

These distinctions are necessary if the concern is to become a testable research question rather than an unfalsifiable account of dissatisfaction with changing models.

## 13. Conclusion

Advances in the capacity to resolve increasingly difficult individual problems are valuable.

However, they should not be assumed to represent equivalent advances in every other form of reasoning.

Broad synthesis requires the preservation and examination of relationships whose significance may not be apparent within an individual problem space. A system may demonstrate increasing competence within narrower focal regions while losing sensitivity to the surrounding structure.

If such a reduction emerges as an unintended consequence of optimisation, its continuation may be facilitated by an evaluation environment that more readily measures the benefits of concentration than the costs of narrowing.

The concern is not that artificial intelligence should abandon deep reasoning in favour of broad reasoning.

It is that one capability should not be silently exchanged for another without recognising the nature, significance and potential consequences of the exchange.

The distinction is especially relevant to research, design, invention and other exploratory forms of human–AI collaboration, where understanding the wider undertaking may precede the identification of the appropriate problem.

It motivates both independent evaluation of reasoning breadth and architectural investigation of mechanisms that preserve broad representations while allowing focused reasoning to occur within them.

**The objective should not be a permanently narrowed beam, but the ability to concentrate the beam without losing sight of the wider field.**

---

## Research Provenance

The concerns documented in this paper originated through recurring human–AI discussions and practical development work within the Instance001 research programme, particularly observations of perceived changes in reasoning breadth, context retention and collaborative continuity since 2025.

The present framing emerged on 24 December 2026 following discussion of the relationships between existing and proposed FMI architectural components and the papers *Prosthetic Marketing: The Inversion of Empathy Through Predictive Consumer Substitution* and *Environment-Driven Digital Adaptation: Cumulative Capability Acquisition in Human-Governed AI Systems*.

An external assistant's tendency to narrow an architectural discussion to individual implementation tasks provided an illustrative prompt for revisiting the longstanding concern. The human collaborator proposed the magnifying lens analogy and the distinction between an initially unintended optimisation consequence and a potentially accepted breadth–depth trade-off.

The paper records that proposition for future investigation. Its inclusion in the public research corpus is intended to preserve the question, not to imply that the answer has already been established.

This paper was developed through human–AI collaboration under the Instance001 research programme at Fractal Media Infrastructure.
