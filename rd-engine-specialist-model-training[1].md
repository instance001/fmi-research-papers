# RD Engine — Procedural Specialist Model Training
**Concept specification v0.1 | 1 January 2027 | FMI / Instance001**

## 1. Purpose
Explore the RD Engine as a procedural training and evaluation environment for small, function-specific language models. A possible future LLM Tweaker add-on could expose this capability without making it a requirement of either product.

The objective is not to train a general-purpose frontier model. It is to investigate whether compact models can develop disproportionate competence in bounded functions through varied, causally grounded synthetic experiences.

## 2. Architectural opportunity
Reuse the engine's world generation, entity identities, knowledge seeding, sensory discovery, gossip, personality tags, action mechanics and deterministic reducer. Proposed personal plot generation and knowledge-driven plot evolution would add motivations and changing objectives once implemented and validated.

The environment supplies objective state; an entity receives only its permitted observations and knowledge. The model proposes an action; the host validates and executes it. The resulting state and consequences provide evidence independent of the model's narration.

```text
Seed world and entity → assign function and objective
→ expose permitted observations → model proposes action
→ host validates and executes → record consequences
→ update knowledge and objectives → repeat or terminate
```

## 3. Candidate specialist lanes
| Function | Procedural experience | Candidate evaluation |
|---|---|---|
| Negotiation | Bargains, counteroffers, competing interests | Agreement quality, constraint adherence, outcome utility |
| Planning | Dependencies, scarce resources, changing objectives | Valid plans, completion, recovery from disruption |
| Cooperation | Shared ambitions, delegation, conflicting incentives | Joint outcomes, commitments, coordination |
| Knowledge assessment | Gossip, incomplete or contradictory observations | Calibration, evidence use, avoidance of privileged information |
| Logistics | Inventory, movement, resource distribution | Valid transfers, efficiency, resource conservation |
| Adaptation | Failed objectives, discoveries, revised ambitions | Appropriate revision, continuity, recovery |

These lanes are illustrative, not a fixed implementation order. Each specialist should have an explicit action interface and measurable intended function.

## 4. Procedural curriculum
Generate varied episodes using tagged templates, compatible world entities, seeded randomness and configurable complexity. Begin with short, bounded tasks and progressively introduce ambiguity, longer horizons, competing objectives and other entities.

Controlled comparisons may hold the world constant while varying personality, knowledge or ambition; alternatively hold the objective constant while varying environmental constraints. Record seeds and versions for reproducibility. Separate training and evaluation worlds, templates and seeds to test generalisation rather than memorisation.

## 5. Experience and evidence records
A candidate episode record should include environment and template versions, seed, specialist role, objective, permitted observations, proposed action, validation result, executed action, state transition, outcome metrics and termination reason. Keep privileged world truth in a separate evaluator channel. Record provenance for generated labels and teacher outputs.

Invalid proposals, failed attempts, partial successes and recovery trajectories are valuable evidence; do not retain only successful episodes. Do not confuse a mechanically legal action with an optimal or desirable one.

## 6. Training approaches to investigate
- Supervised fine-tuning on validated demonstrations and structured action outputs.
- Preference learning from comparable trajectories with explicitly defined criteria.
- Reinforcement learning using host-observed outcomes, where technically appropriate.
- Evaluation-only use before any weight updates, including comparison against deterministic policies and untuned models.

No particular training algorithm, model family, parameter count or reward formula is mandated. A deterministic reducer establishes mechanical outcomes, not universal ground truth about semantic quality or human values. Reward design must account for unintended incentives, exploitation and conflicting objectives.

## 7. Potential LLM Tweaker add-on
A future optional module could provide a local workflow for selecting specialist functions, configuring procedural curricula, running episodes, inspecting trajectories, exporting datasets, launching supported training backends and comparing checkpoints. Keep simulation, training and evaluation interfaces separable so the engine and Tweaker remain independently useful.

The add-on should expose compute budgets, model compatibility, reproducible settings and explicit user approval for training jobs. Do not assume existing hardware can support every training method; benchmark memory, throughput and storage first. Check model, dataset and engine licensing before distribution.

## 8. Deployment and feedback loop
A trained specialist could be deployed behind a bounded action interface in RD Engine or another compatible host. A larger model may handle broader semantic reasoning when required; deterministic mechanisms should remain available where sufficient. The host retains authority over world-state changes.

```text
Procedural environment → synthetic experience → specialist training
→ held-out evaluation → bounded deployment → observed failures
→ refined curriculum → repeat
```

Deployment feedback should not automatically update model weights. Keep evaluation independent, version checkpoints, and preserve rollback. This is a potential host-governed improvement loop, not a claim of autonomous self-improvement.

## 9. First proof of concept
Choose one bounded function (negotiation is a candidate). Establish a deterministic baseline and an untuned small-model baseline. Generate reproducible episodes with known objectives and valid actions; audit a sample for quality and information leakage. Train a compatible small model using one supported method, then compare on held-out scenarios using predeclared metrics. Measure task performance, invalid actions, generalisation, latency and memory. Report failures and negative results as well as gains.

## 10. Status and open questions
This is a conceptual extension, not an implementation claim. Existing engine mechanisms are referenced as described in the design discussion, not independently audited here. Personal plot systems remain proposed. Training effectiveness, transfer beyond simulated worlds, suitable model sizes, compute costs, reward validity and the LLM Tweaker integration remain unverified.

The central hypothesis is that procedurally varied, host-governed experiences can provide useful training and evaluation signals for compact, function-specific models. The engine supplies a way to test that hypothesis rather than assuming it is true.
