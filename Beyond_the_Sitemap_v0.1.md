# Beyond the Sitemap
## Cognitive Accessibility and the Machine-Readable Functional Web

**Preliminary research proposition and project seed — v0.1**  
**Fractal Media Infrastructure | Instance001**  
18 December 2026

### Abstract

The emergence of large language models (LLMs) invites a reconsideration of the relationship between humans, websites and machine-readable interfaces. Conventional sitemaps describe discoverable resources, while visual interfaces expose functionality through navigation, forms and controls. Neither necessarily provides a cognitive engine with a coherent account of how to accomplish a user's objective across a multi-step workflow. This paper proposes investigating a machine-readable functional map: a declarative representation of website capabilities, navigation pathways, prerequisites, state transitions and authority boundaries. The objective is to reduce human clerical and navigational labour while preserving deterministic validation, human accountability and existing security controls. The proposal extends principles explored in FMI's module-awareness and governed interoperability work to the wider web. It is a research hypothesis, not a claim of demonstrated novelty or performance.

## 1. The problem: navigation as transferred labour

A developer wishing to upload a completed Android application bundle may need to navigate a complex administrative console, select an application, locate the appropriate release workflow and reconcile outstanding declarations or prerequisites. The user's objective is simple to express, but its execution requires knowledge of the interface's geography.

Repeated exposure does not necessarily eliminate this burden, particularly when interfaces change or infrequent tasks span multiple administrative surfaces. Similar problems arise in grant portals, government submissions, journal submission systems and business administration.

This is a form of transferred labour: the human becomes responsible for connecting their semantic objective to the operational structure of the service. Some of that labour is necessary judgement; some is merely navigation and representation conversion. The latter is the target of this proposal.

## 2. From informational discovery to functional discovery

Traditional XML sitemaps help crawlers discover URLs. They do not generally specify the operational meaning of a control, the prerequisites of a transaction or the sequence required to achieve a particular outcome.

OpenAPI descriptions, HTML semantics, accessibility trees, structured data, hypermedia controls, workflow specifications and agent tool protocols already address overlapping aspects of machine interaction. This proposal does not presume these mechanisms are inadequate in every context or that a wholly new protocol is required. Rather, it asks whether they can be composed or extended into a coherent, discoverable functional representation suitable for user-directed cognitive navigation.

The distinction is between discovering what information exists and discovering what a service permits a user to accomplish.

## 3. Cognitive accessibility

For this investigation, cognitive accessibility means the degree to which a digital environment makes its meaning, capabilities and operational boundaries intelligible to a cognitive engine acting for a user. This working definition complements rather than replaces established human cognitive accessibility and disability-accessibility practices.

A service might expose a human-facing visual interface alongside a machine-readable functional representation. Both would operate against the same authoritative service state. The functional representation need not mirror the visual layout or dictate an LLM's internal knowledge organisation.

The goal is semantic accessibility at the boundary, not a universal internal cognitive format.

## 4. Proposed functional map

A functional map could declare:

- Service identity, scope, version and provenance.
- Resources and destinations, including stable semantic identifiers.
- Available operations, their purposes and typed inputs and outputs.
- Navigation relationships and alternative pathways.
- Preconditions, dependencies and required permissions.
- Read-only, preparatory and consequential operation classifications.
- Expected state transitions and authoritative completion evidence.
- Error states, recovery routes and escalation mechanisms.
- Review, confirmation and approval requirements.
- Capability discovery, deprecation and compatibility information.

The map should be declarative rather than a source of executable instructions with unrestricted authority. It should reference existing interfaces where possible. XML, JSON, Markdown or combinations thereof are candidate representations; no encoding is selected at this stage.

## 5. Division of responsibility

**Human:** supplies intent, resolves consequential ambiguity, reviews proposed changes and authorises consequential operations.

**LLM:** interprets the objective, identifies relevant capabilities, proposes a pathway and explains obstacles or alternatives.

**Host:** validates the map, resolves identifiers, checks permissions and current state, executes permitted navigation or staging, and records evidence.

**Service:** remains authoritative for authentication, access control, business rules, transaction validity and final state.

The LLM should not be required to invent authoritative state, nor should a human be required to manually translate ordinary intent into machine-specific bookkeeping. Deterministic structure remains essential wherever execution depends on it.

## 6. Two complementary discovery pathways

### 6.1 Provider-declared maps

A service publishes a versioned functional description, potentially discoverable through an agreed location or existing metadata mechanism. Public descriptions can identify public capabilities; authenticated capability discovery can expose only those operations relevant to the current authorised session.

### 6.2 User-observed maps

Where no provider declaration exists, a user may demonstrate a legitimate workflow while a local host records permitted navigation and relevant semantic landmarks. An LLM can propose a reusable map from those observations. The host validates it and the user reviews it before reuse.

Observed maps are provisional, not provider-authoritative. They cannot establish permissions or prove that unobserved actions are valid. Changes to page structure, state or authentication must trigger revalidation or a safe stop.

This second pathway offers a practical research entry point without waiting for industry adoption. Recording must respect service terms, privacy, consent and applicable law.

## 7. Illustrative workflow: application release preparation

The following is a conceptual example, not a verified description of the current Google Play Console interface or API.

```yaml
workflow: prepare_application_release
status: illustrative_only
inputs:
  application_id: required
  release_track: required
steps:
  - operation: identify_application
    effect: read_only
  - operation: inspect_release_prerequisites
    effect: read_only
  - operation: locate_bundle_upload_surface
    effect: navigation
  - operation: present_release_preparation_state
    effect: review
stop_at: bundle_upload_surface
requires_separate_authorisation:
  - upload_bundle
  - submit_for_review
  - publish_release
on_unexpected_state: stop_and_explain
```

A user could request navigation to the bundle upload surface for a named application. The host checks the current application identity and release context, follows the validated pathway and stops at the requested destination. Uploading or publishing is not implicitly authorised by a navigation request.

## 8. Governance and security

Functional maps are untrusted data, including when provider-published. Authenticity does not establish safety or correctness. A host must not treat embedded prose as higher-priority instructions or permit maps to expand the user's granted authority.

Key safeguards include least privilege, origin and session binding, schema validation, current-state checks, explicit confirmation for consequential actions, separation of navigation from execution, and auditable operation results. Credentials and sensitive session data must not be embedded in reusable maps or exposed unnecessarily to the LLM. Cross-origin transitions require appropriate permission checks. Maps should support revocation and version invalidation.

Staging and execution should remain distinct. Where rollback is impossible, the interface must not imply otherwise. Ambiguous, stale, conflicting or unsupported operations should fail closed rather than invite speculative execution.

Threat modelling should include malicious maps, prompt injection, compromised providers, misleading operation labels, stale selectors, confused-deputy attacks, accidental disclosure and unintended repeated submissions.

## 9. Relationship to FMI research

Chatty-Cog's module-awareness approach provides a conceptual precursor: independent modules describe their capabilities and operational contracts, while a coordinating cognitive interface proposes workflows within governed boundaries. Module-owned staging preserves the distinction between preparing an operation and executing it.

The proposed functional web map generalises that relationship from cooperating local applications to web services. The existing Semantic Sorter and broader semantic representation research also motivate separating interoperable boundaries from internal cognitive organisation.

These are architectural parallels, not evidence that the current FMI implementation already supports browser mapping or web execution. The proposed browser interface and functional mapping mechanism remain future work.

## 10. Research questions

1. What minimum information is necessary for reliable semantic-to-functional navigation?
2. Can provider-declared maps reduce inference cost and navigation failures compared with visual or DOM-based exploration?
3. Can user-observed maps be safely generalised across accounts, applications and interface revisions?
4. Which existing standards can be reused, and where do genuine gaps remain?
5. How should a host distinguish navigation, staging and consequential execution across heterogeneous services?
6. Can functional maps improve human accessibility without creating new exclusionary requirements for small website operators?
7. Does maintenance cost fall overall, or is clerical labour merely transferred to map authors?
8. Can map generation and maintenance be derived from existing service definitions rather than becoming another manual formatting obligation?

## 11. Preliminary experimental programme

Begin with a controlled local demonstration website containing a multi-step administrative workflow, synthetic data and explicit permission boundaries. Compare four approaches under equivalent task objectives:

- Manual human navigation.
- LLM-assisted navigation using visible page or DOM information.
- Navigation using a user-observed, reviewed map.
- Navigation using a provider-declared functional map.

Record task completion, wrong destinations, human interventions, elapsed time, model calls and tokens, unexpected side effects, recovery behaviour and map maintenance effort. Repeat across interface revisions and different model families, including small local models. Include deliberately stale maps, missing prerequisites, misleading content and unauthorised operation requests. Record failures and negative results rather than selecting successful demonstrations alone.

A later read-only trial could investigate navigation to a real administrative destination, subject to applicable service permissions and privacy constraints. Real uploads, submissions and publishing are outside the initial experiment.

## 12. Potential project seed

A minimal prototype could consist of a functional map schema, a local map registry, a demonstration recorder, a semantic pathway planner, a deterministic validator and a governed navigation adapter. An inspection interface should expose proposed routes, provenance, permissions, current state and reasons for stopping.

The first milestone is deliberately narrow: demonstrate that a user can record a legitimate multi-step route, review its machine-readable representation and later request navigation to the same destination without manually retracing every step. No autonomous transactions are required.

A subsequent milestone could compare observed maps with provider-declared maps using the same host contract. Integration with Chatty-Cog is a potential implementation route, not a dependency that must precede the initial research.

## 13. Institutional implications

Search engines historically created incentives for website operators to expose machine-readable information for discovery. A future ecosystem of user-directed cognitive engines could create analogous incentives for functional discoverability.

This is a possible market and institutional development, not a prediction of mandatory adoption. Providers may have legitimate security, privacy, maintenance and commercial reasons to limit functional exposure. Conversely, interoperable descriptions may reduce support costs and improve user agency. A standard that merely creates another mandatory manual compliance burden would undermine the proposal's motivating principle.

## 14. Conclusion

The web was largely designed around humans navigating visual interfaces and machines discovering information. Cognitive engines introduce the possibility of machines interpreting human objectives and navigating declared functionality on their behalf.

The proposed functional map investigates whether this transition can be made more reliable, accessible and accountable without requiring cognitive engines to repeatedly reverse-engineer interfaces or requiring humans to become permanent intermediaries between intent and execution.

The objective is not to remove the human from the process. It is to remove unnecessary navigation and translation labour from the human's role while preserving meaningful judgement and authority.

---

**Research status:** Preliminary conceptual proposition. No prototype results, formal literature review, standards compatibility assessment or provider-specific implementation audit are claimed. The working terminology, encoding and project name remain open. Prior-art investigation should precede any claim of novelty or formal standard proposal.
