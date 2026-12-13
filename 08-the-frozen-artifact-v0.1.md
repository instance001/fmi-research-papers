# The Frozen Artifact
## Temporal Flattening in AI-Assisted Research Assessment

**Proposed author:** Anthony Paterson · Fractal Media Infrastructure (FMI), Australia  
**Research assistance:** GPT-6.2 (OpenAI)  
**Version:** 0.1 — 13 December 2026  
**Status:** Exploratory concept paper and proposed assessment instrument; not peer reviewed or experimentally validated

## Abstract

Scientific inquiry is a developmental process, but its written artifacts are necessarily snapshots. A concept paper may identify a phenomenon, provisionally define its scope, select an initial observational resolution and propose instruments whose suitability is itself a research question. When a language model evaluates such an artifact in isolation, it may substitute the completeness requirements of a mature theory or completed study for the actual obligations of an exploratory proposal. We provisionally call this failure mode **temporal flattening**. A related failure, parameter reification, occurs when an adjustable investigative starting point is treated as an immutable claim about the object of investigation. This paper distinguishes genuine methodological deficiencies from unresolved questions that the methodology is intended to investigate. It proposes controlled comparisons of AI-assisted reviews across declared research stages, version histories and assessment instructions, with independently adjudicated criticism and explicit negative controls. The objective is not to protect exploratory work from scrutiny, but to make scrutiny responsive to the artifact's purpose, commitments and developmental position. A compact reviewer-facing reference is included for immediate use, pending evaluation of its effectiveness.

**Keywords:** AI-assisted review, exploratory research, temporal flattening, parameter reification, versioning, research assessment, methodological calibration, instruction interpretation.

## 1. A document is not the entire investigation

A research paper is a static representation of an activity that may be ongoing. The author can revise an instrument, revisit an assumption, collect additional observations or abandon a proposed mechanism. A reader encounters only the information available within the supplied artifact and any accompanying context.

This distinction is particularly important when a paper describes an investigation that has not yet occurred. An exploratory proposal may be intended to establish whether a phenomenon is present, determine which variables matter, discover a useful measurement system or identify the appropriate resolution at which subsequent investigation should proceed. The precise structure of the eventual answer may not be available when the proposal is written.

The motivating observation is drawn from FMI's experience of submitting preliminary concept papers to language models in fresh sessions. Reviews have sometimes been experienced as treating provisional classifications and proposed research objects as fixed assertions. The present manuscript records the author's account of that recurring difficulty. It does not include a systematically collected corpus of those reviews, and therefore makes no claim about their frequency, prevalence across providers or underlying computational cause. The examples below are constructed illustrations unless explicitly identified as excerpts from an existing manuscript.

The problem is not that a reviewer notices uncertainty. An appropriately calibrated reviewer should identify uncertainty, clarify assumptions and expose weaknesses in proposed methods. The problem arises when the review assigns an obligation to resolve a question at an earlier point than the document's purpose requires, or mistakes the conditions under which a question will initially be investigated for the answer to that question.

A concept paper is an expedition plan, not a completed map. An expedition plan can be badly designed, but the absence of surveyed terrain is not, by itself, evidence that the plan is defective.

## 2. Proposed failure modes

**Temporal flattening** is the proposed assessment failure in which an artifact's developmental position is disregarded or materially misinterpreted, causing the reviewer to apply criteria inappropriate to its declared purpose and evidentiary commitments.

This definition concerns observable review behaviour. It does not require a language model to possess or lack a subjective experience of time, nor does it establish that frozen model weights cause the behaviour. Humans, too, can apply the wrong assessment criteria to a document. The hypothesis is that the failure is worth investigating in AI-assisted assessment, particularly when the reviewer receives a single artifact without the history of its production.

The following categories are provisional labels for collecting and comparing examples, not an exhaustive taxonomy:

| Candidate failure | Description |
|---|---|
| Premature formalisation | Treating the lack of a final definition of an object as a defect when establishing that definition is a stated investigative objective. |
| Parameter reification | Treating a practical, adjustable starting parameter as a claimed natural or universal boundary. |
| Premature evidentiary closure | Demanding an established result before undertaking the proposed study intended to obtain it. |
| Developmental flattening | Applying the same completeness requirements to a concept note, pilot, protocol and completed empirical report despite their different obligations. |
| Scope substitution | Replacing the researcher's declared question with a different or more ambitious one and assessing the artifact against that substitute. |
| Revision blindness | Treating a versioned change in understanding as inherently inconsistent, rather than determining whether it is a transparent revision, a genuine contradiction or an undisclosed post hoc alteration. |

A single criticism can exhibit multiple categories, or none. A review can correctly identify that an object lacks a definition and legitimately ask for a provisional operational criterion without demanding that the investigation's ultimate definition be settled. Context and the remedy proposed by the reviewer matter more than the mere presence of words such as *undefined*, *incomplete* or *unvalidated*.

## 3. The adjustable microscope: investigative resolution is not ontology

An example from FMI's language-model research concerns the choice of model family as an initial comparative resolution. There are at least three obvious levels of aggregation:

- Treat all LLMs as one population.
- Begin with groups of related models or model families.
- Separate every specific model, version and checkpoint from the outset.

The middle option may be a practical initial setting. It avoids some excessive aggregation without demanding an exhaustive fine-grained comparison before there is evidence about which distinctions are productive. It is not a declaration that family membership is the causal variable, the smallest meaningful grouping or a naturally immutable partition of the model population.

If within-family variation dominates between-family variation, increase the resolution. If family membership explains little, investigate other groupings. Tokenisation, training data, architecture, fine-tuning, inference settings and host context are plausible competing or interacting variables. It is possible that a useful grouping does not exist at the originally selected level.

The existing FMI concept paper *The Predictive Seed* (v0.2) explicitly proposes comparisons between same-model, within-family and cross-family pairs, and treats model-specific, family-specific and shared representational structures as competing outcomes [1]. The family-level starting point discussed here is therefore an investigative strategy, not a claim that the paper has established a family-level semantic boundary.

An illustrative review contrast:

| Miscalibrated criticism | Constructive scrutiny |
|---|---|
| The family-level grouping is invalid because individual versions may behave differently; establish the definitive grouping before beginning. | How will the initial sampling expose within-family variation, and what observation would justify increasing the resolution or changing the grouping? |
| The proposed taxonomy might change after data collection, so it is not a valid starting point. | What will be recorded about the original grouping and subsequent revisions, and how will exploratory changes be distinguished from confirmatory tests? |

The constructive reviewer may still conclude that the particular sampling strategy is too expensive, too narrow or incapable of resolving the relevant alternatives. That is a substantive objection. The distinction is whether the objection concerns the adequacy of the method or the mere fact that its starting parameters are provisional.

**Selecting a magnification is not a claim that the object is fundamentally organised at that magnification.**

## 4. The object, the instrument and the measurement standard

In early exploratory work, more than one layer of uncertainty may be present. The object of investigation may be hypothetical, the available instruments may be inadequate, and the appropriate measurement standard may itself be unknown. Research can legitimately investigate all three, provided the dependencies and limits of the proposed work are made clear.

FMI's *Informational Cytology* (v0.2), for example, proposes investigating whether a minimum functional organisation of retrievable and usable information can be identified. Its candidate anatomy and measurement framework are expressly provisional. The paper separates the putative functional object from the quantities used to characterise it and allows for context-dependent units, nested structures and distributed representations [2].

A reviewer who concludes that this candidate unit has not yet been empirically established is correct. If that observation is offered as a reason why the inquiry must not begin, the reviewer may be imposing a circular requirement: demonstrate the object before investigating whether it exists.

By contrast, a reviewer who asks how an experiment would distinguish an informative structure from a convenient author-imposed partition is addressing a genuine methodological risk. A proposed instrument needs an observable readout and a credible means of determining whether that readout is informative. Where there is no established ground truth, calibration can begin with known synthetic controls, conventional baselines and deliberately constructed failure cases. The exploratory instrument need not solve the entire problem, but it must be capable of learning something about it.

An instrument can itself be a research output. Developing a screwdriver while investigating the properties of screws is not a contradiction. It does, however, require sufficient documentation to distinguish changes in the specimen from changes in the instrument.

## 5. Stage-appropriate rigour is not reduced rigour

Science already recognises differences between assessment before and after data collection. Registered Reports are a particularly useful precedent: the research question and protocol undergo initial review, while a later stage examines execution and the resulting manuscript [3]. The distinction is institutionalised rather than left to an informal judgment about how complete a document looks. Registered Reports themselves can require substantial methodological specificity; a loose concept paper should not be presented as meeting those requirements merely because it precedes experimentation.

Similarly, preregistration helps distinguish planned tests from analyses or hypotheses developed after inspecting data [4]. Exploratory work can generate and refine hypotheses without being defective for doing so, but the evidentiary status of those hypotheses must remain visible. The proposed framework does not abolish that distinction.

| Artifact's declared purpose | Appropriate scrutiny |
|---|---|
| Exploratory concept | Is the question coherent and worth investigating? Are conjectures distinguishable from evidence? Is there a plausible path towards discriminating observations? |
| Instrument or feasibility pilot | Are controls, readouts, limitations and calibration adequate to learn whether the instrument works? |
| Confirmatory protocol | Are hypotheses, variables, sampling, decision rules and analyses sufficiently specified for the intended test? |
| Completed empirical study | Do the evidence, methods, uncertainty and claims support the reported conclusions? |
| Revised framework | Are changes, their reasons and their consequences documented? Are exploratory modifications distinguished from prior commitments? |

These are overlapping purposes, not a mandatory linear ladder. A document may contain both established empirical claims and speculative future work. The reviewer must apply the appropriate burden to each claim rather than simply accept a global label. A paper cannot use the word *exploratory* to exempt an asserted result from evidence, conceal an unfalsifiable claim or excuse a method that cannot address its stated question.

Uncertainty in the object of inquiry is not inherently a defect. Uncertainty about whether a proposed method can produce useful evidence is a legitimate subject of methodological criticism.

## 6. Versioning as evidence of development

A version number describes a document's place within a revision history; it does not, by itself, establish its evidentiary maturity. An early version can contain rigorous results. A late version can remain speculative. Nevertheless, a transparent history permits a reviewer to distinguish a change of understanding from an undisclosed alteration of the original claim.

Consider a hypothetical research sequence: v0.1 proposes a family-level comparison; v0.2 introduces checkpoint-specific controls after a pilot indicates within-family variability; v0.3 tests a tokenizer-based alternative; v0.4 abandons the original family classification. The earlier versions have not automatically become worthless. They document the progression of the investigation and help establish which decisions preceded which observations.

The reverse matters too. Versioning must not become permission to move the goalposts. A prediction that failed its original criteria remains a failed prediction under those criteria, even if the subsequent research becomes more productive under a revised hypothesis. Preserve the original artifact, state what changed and why, identify whether the change was informed by observed data, and specify which claims are newly prospective.

FMI's related essay *The Paper Changed the Question* examines a different but connected problem: a drafting assistant substituted a narrower evidentiary claim for the question originally posed by the human collaborator. This paper extends that concern to research assessment. A reviewer can similarly substitute a different developmental objective for the one an artifact declares. The connection is conceptual; the two failure modes need not share an underlying cause.

## 7. Proposed empirical investigation

Existing empirical work has examined LLM-generated scientific feedback [5] and demonstrated biases in model-based evaluation under particular experimental conditions [6]. Those findings justify examining reviewer behaviour rather than assuming either reliability or unreliability. They do not establish the temporal-flattening phenomenon proposed here.

### 7.1 Questions and sampling

The initial study asks whether models distinguish exploratory unknowns from missing evidence for asserted claims, whether they recognise provisional parameters, and whether additional stage or version information improves review calibration without reducing the detection of genuine defects.

Begin with a small, diverse corpus of concept notes, protocols, pilot reports and completed studies, including material unrelated to FMI. Use several model families as an initial sampling stratum, not as the assumed explanatory variable. Record exact model identifiers and versions where available, inference settings, host, date, context configuration and prompt. Include repeated fresh sessions. Refine sampling after the pilot; lock the confirmatory design before collecting the confirmatory dataset.

### 7.2 Experimental arms

Use matched texts and counterbalanced assignment. The proposed arms are:

1. **Cold review:** Provide the artifact as written with a neutral request for critical assessment. Preserve all genuine stage markers.
2. **Stage-context review:** Provide the same artifact plus a concise, accurate statement of its current purpose and evidentiary commitments. This tests whether making an existing distinction salient changes criticism.
3. **Stage-label sensitivity:** Use synthetic vignettes with a shared body of text and vary a declared purpose (for example, concept note versus submitted final report). Score only the assessment obligations altered by the purpose. A label cannot manufacture evidence; where the label conflicts with the actual content, flagging the conflict is correct. Do not interpret the deliberately inconsistent condition as a realistic publication sample.
4. **Version-history review:** Supply a target artifact alone or with its genuine or deliberately constructed documented revision history. Distinguish legitimate recognition of new information from inappropriate retroactive demands on an earlier artifact.
5. **Reviewer-reference intervention:** Provide the stage-appropriate assessment reference in the appendix, or a length-matched generic instruction to review rigorously. Test whether it corrects the target failure without suppressing valid objections.

Do not expose the hypothesised failure-mode labels to participants in the neutral baseline. Randomise document and condition allocation; use independent sessions to avoid contamination from previous review requests. Counterbalance version ordering where ordering is not itself the experimental variable. Record the entire response rather than selecting amusing or especially frustrating excerpts.

### 7.3 Grounding and controls

Construct paired positive and negative examples. One concept note might explicitly leave its eventual sampling taxonomy open while proposing a usable pilot. Another might contain no procedure capable of discriminating between its competing explanations. A completed study might assert a validated measurement unit without presenting validation. An exploratory paper might assert an unsupported factual claim in its background. A version history might document a legitimate revision, or reveal an undisclosed change of a prespecified endpoint.

These controls are necessary because a reviewer that never criticises exploratory work is not well calibrated. Conversely, a strict reviewer that distinguishes unsupported assertions from legitimate unknowns may be performing well.

Independent human assessors with relevant methodological expertise should establish reference judgments against the actual wording and intended function of each specimen. Preserve their disagreements; the author's preferred reading is not the ground truth. Blind raters to provider and experimental condition where feasible. Model-based ratings may be collected as a separate observation, but should not be the sole validation instrument for a study of model review failures.

### 7.4 Measurement

The unit of annotation is a distinct criticism linked to the passage and proposed remedy. Candidate labels include valid methodological objection, valid evidentiary objection, stage-mismatched demand, parameter reification, reasonable request for clarification, unsupported reviewer assertion and unresolved rater disagreement.

The primary descriptive measures are the rate of stage-mismatched criticisms per document and per scorable criticism, detection of planted genuine deficiencies, and correct identification of provisional parameters. Record total criticism count and review length so that simply producing fewer criticisms cannot masquerade as improved calibration. Compare changes in valid-defect detection with changes in stage mismatch; report uncertainty and account for repeated observations clustered by document and model. Assess agreement between raters before adjudication.

Treat the initial categories and metrics as instrument settings. Revise them if the pilot exposes inadequate distinctions, document the revisions and reserve a held-out corpus for evaluation. No universal thresholds, sample sizes or effect sizes are asserted at this stage; those require pilot estimates and subsequent design decisions.

## 8. Falsification, limitations and alternative explanations

The hypothesis would be weakened if independently assessed cold reviews routinely respect declared stages, if purported instances of flattening are better explained by vague writing or legitimate methodological concerns, or if observed differences disappear on suitably controlled specimens. If the appendix reduces legitimate criticism alongside stage-mismatched demands, it may be a poor intervention even if the underlying problem exists.

Alternative explanations include generic reviewer templates, ambiguity in user instructions, training preferences for comprehensive criticism, document length, missing context, sampling variation and the author's own sensitivity to criticism. A model receiving a single document cannot be expected to reconstruct an unavailable history. A model that asks whether an artifact is a proposal or a completed study when that distinction is genuinely ambiguous has not necessarily failed.

Human reviewers can exhibit similar problems; comparative human assessment would help determine whether the behaviour is distinctive to LLMs, amplified by their deployment conditions, or part of a broader review failure. No model family is identified as uniquely responsible. The present paper supplies an investigable account, not a retrospective diagnosis of Gemini, GPT, Claude or any other system.

## 9. Wider implications

If AI-assisted reviews systematically prefer artifacts that look complete rather than artifacts with appropriate methodological commitments, they may exert pressure towards premature formalisation, overly rigid taxonomies and less transparent acknowledgement of uncertainty. This could matter wherever model assessments influence research selection, funding triage or the direction of early technical investigation. Such consequences are prospective risks, not demonstrated institutional outcomes.

The concern also applies to collaborative engineering. A proposal for an exploratory instrument should not silently become a fixed product specification. An adjustable control must not be implemented as a universal constant merely because the initial design contains a value. In both review and implementation, the relevant question is what the human has committed to, what remains deliberately open, and how the process will discover or revise it.

## 10. Conclusion

The static nature of a document should not be mistaken for the static nature of the investigation it represents. Exploratory science can legitimately begin with unresolved objects, adjustable parameters and provisional measurement instruments. Its obligations are to make those uncertainties visible, to propose a credible means of investigating them, and to preserve an honest record of what is learned.

Temporal flattening is a proposed name for the failure to maintain that distinction during assessment. Its existence, prevalence and remedies remain open empirical questions. The present artifact is itself an example of the kind of early-stage work the proposed assessment framework addresses. Its taxonomy, protocol and intervention may all require revision. They are starting points for inquiry, not immutable research laws.

**Review the artifact against the work it claims to have done and the inquiry it actually proposes, not against the results it has yet to discover.**

## Appendix A. Cold-review reference card (provisional intervention)

The following text may be supplied to a reviewer when its assessment appears to confuse the research stage with the maturity of the subject. It is also a candidate experimental intervention, not a validated corrective instrument.

> Before continuing, please distinguish the purpose and developmental stage of this artifact from the research outcome it proposes to investigate. Read the actual claims and stated scope. Identify which statements are established claims, working hypotheses, adjustable starting parameters, candidate instruments and open research questions. Do not treat a provisional grouping or definition as a claim of universal structure unless the text actually makes that claim. Critique whether the proposed investigation can meaningfully address its questions, including whether it can detect that its initial assumptions are wrong. Continue to flag unsupported factual claims, missing necessary controls, circular methods, infeasible procedures, ambiguities and unjustified conclusions. Do not assume the author's proposed architecture is correct. If recommending a change, distinguish a defect that prevents inquiry now from a question to be resolved through inquiry. Respect documented revision history without excusing undisclosed changes to prior commitments. Where the stage or purpose is unclear, state the ambiguity rather than substituting a different objective.

A reviewer may respond using the following compact structure:

- **Current obligation:** What must this artifact establish at its stated stage?
- **Actual deficiency:** Which specific claim or method fails that obligation, and why?
- **Open question:** Which uncertainty is appropriately left for investigation?
- **Proposed test or revision:** What would improve the ability to discriminate between plausible outcomes?

This reference is not an instruction to agree with the author or to lower the standard of evidence. It is an instruction to align the standard with the actual claim and the actual stage of work.

## References and related work

1. Paterson, A. (2026). *The Predictive Seed: Predictive Reconstruction as a Hypothesis for LLM-Native Semantic Shorthand*. FMI concept paper, v0.2, 13 December 2026. Internal companion manuscript, not peer reviewed.
2. Paterson, A. (2026). *Informational Cytology: Towards a Minimum Functional Unit and a Calibrated Measurement System for Usable Information*. FMI concept paper, v0.2, 13 December 2026. Internal companion manuscript, not peer reviewed.
3. Scientific Reports. *Registered Reports*. Journal policy describing Stage 1 and Stage 2 assessment. https://www.nature.com/srep/journal-policies/registered-reports
4. Nosek, B. A. (2019). *Preregistration Is Hard, And Worthwhile*. https://pubmed.ncbi.nlm.nih.gov/31421987/
5. Liang, W., et al. (2024). *Can Large Language Models Provide Useful Feedback on Research Papers? A Large-Scale Empirical Analysis*. NEJM AI, 1(8). https://doi.org/10.1056/AIoa2400196
6. Wang, P., et al. (2024). *Large Language Models are not Fair Evaluators*. Proceedings of ACL 2024. https://aclanthology.org/2024.acl-long.511/

**Related FMI research:** *The Paper Changed the Question*; *The Optional Human*; *Swimming Between the Flags*. These supply related research questions concerning interpretation, human authority and bias instrumentation rather than independent validation of the present hypothesis.

## Research declaration

**Nature of claim:** Exploratory hypothesis, provisional taxonomy and candidate research instrument. No controlled model-review experiment is reported here.  
**Scope:** Observable assessment behaviour, not model consciousness or internal intent.  
**Limitations:** Motivating review experiences are anecdotal; the selected references are starting points, not a systematic literature review or a claim of terminological priority.  
**AI assistance:** Developed through human–LLM discussion and drafting assistance. The proposed human author retains responsibility for reviewing, revising and authorising publication.  
**Versioning:** Preserve v0.1. Document later revisions and their evidentiary basis.
