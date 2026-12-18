# Beyond the Sitemap
## Cognitive Accessibility and the Machine-Readable Functional Web

**Preliminary research proposition and project seed — v0.2**  
**Fractal Media Infrastructure | Instance001**  
18 December 2026

**Revision note:** v0.2 adds bounded host-side discovery, persistent semantic navigation graphs, provider publication and discovery, and an FMI/Chatty-Cog reference experiment. v0.1 is retained separately.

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

## 6. Three complementary discovery pathways

### 6.1 Provider-declared maps

A service publishes a versioned functional description, potentially discoverable through an agreed location or existing metadata mechanism. Public descriptions can identify public capabilities; authenticated capability discovery can expose only those operations relevant to the current authorised session.

### 6.2 User-observed maps

Where no provider declaration exists, a user may demonstrate a legitimate workflow while a local host records permitted navigation and relevant semantic landmarks. An LLM can propose a reusable map from those observations. The host validates it and the user reviews it before reuse.

Observed maps are provisional, not provider-authoritative. They cannot establish permissions or prove that unobserved actions are valid. Changes to page structure, state or authentication must trigger revalidation or a safe stop.

This pathway offers a practical research entry point without waiting for industry adoption. Recording must respect service terms, privacy, consent and applicable law.

### 6.3 Bounded host-generated maps

A proposed **Map Website** button in Chatty-Cog's browser initiates read-only discovery within one explicitly selected website. The host enumerates ordinary navigational links, visits permitted pages, extracts headings and relevant page content, records observed connectivity and deduplicates visited destinations. The LLM supplies semantic descriptions of what each page is for. The host retains authority over observed URLs, graph edges and traversal state.

Discovery is not general autonomous browsing. It must not follow links or redirects outside the approved site boundary, authenticate, submit forms, upload files, activate operational controls or bypass access restrictions. Existing authenticated sessions are outside the initial public-site experiment; any later use requires separate explicit permission. A site boundary should default to the selected origin, with any additional origins separately approved. Respect applicable access rules, rate limits, depth and page budgets. Maintain a visited set and bounded URL normalisation to prevent circular link rings, infinite calendars and query-string expansion. Do not assume every GET request is harmless; skip ambiguous or potentially state-changing links and record the omission. Isolate discovery from credentials and unnecessary active content where feasible.

The result is a single persistent map file containing a directed graph, not necessarily a tree. Multiple routes can lead to one page, and cycles may be represented without repeatedly traversing them. Each node should record a stable local identifier, observed URL, title, semantic purpose, relevant navigation landmarks, outgoing edges, discovery timestamp and evidence status. Edges should distinguish observed links from inferred relationships. Unvisited, inaccessible or ambiguous destinations must be marked rather than invented. No credentials, session tokens, personal records or private account identifiers belong in a shareable map.

### 6.4 Publication and the tourism-desk model

The primary long-term proposition is provider publication: a visiting cognitive engine should be able to obtain a map of the environment rather than reconstruct it on every visit. A provider could advertise a versioned functional map through a discoverable link or agreed metadata location. A candidate discovery convention remains to be selected after prior-art review; no existing standard is claimed here.

A host checks for an advertised map within the approved site boundary, retrieves it subject to size and access limits, validates its structure and provenance, and caches it. If absent, invalid or stale, the host may offer bounded local discovery or user-demonstrated mapping. It must not silently expand permissions. Published descriptions remain untrusted data and do not confer authority to execute operations.

The same generator used for local discovery could produce a public map for the website operator. The operator reviews the map and publishes it alongside the website; regeneration can later be incorporated into deployment. This avoids creating a new manual clerical obligation. A public map describes public destinations only; authenticated functionality requires separately governed treatment.

The analogy is a tourist arriving in an unfamiliar town and collecting a map from the tourism desk. The map provides environmental knowledge, not permission to enter every building or operate its machinery.

### 6.5 Persistent semantic navigation

A map belongs to the host and can be reused across model families. For a natural-language destination request, the LLM identifies candidate node identifiers from relevant descriptions; the host resolves the selected identifier, calculates a valid route or uses a verified direct URL, checks scope and current state, and navigates only as authorised. Ambiguity requires clarification; stale links require revalidation or a safe stop. The LLM need not interpret every intermediate page or receive the entire graph in context.

This separates the one-time cost of environmental discovery from recurring destination selection. Reduced inference cost and successful use by small models are testable hypotheses, not established outcomes.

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

Begin with a controlled local demonstration website containing a multi-step administrative workflow, synthetic data and explicit permission boundaries. Compare five approaches under equivalent task objectives:

- Manual human navigation.
- LLM-assisted navigation using visible page or DOM information.
- Navigation using a user-observed, reviewed map.
- Navigation using a provider-declared functional map.
- Navigation using a bounded host-generated semantic map.

Record task completion, wrong destinations, human interventions, elapsed time, model calls and tokens, unexpected side effects, recovery behaviour and map maintenance effort. Repeat across interface revisions and different model families, including small local models. Include deliberately stale maps, missing prerequisites, misleading content and unauthorised operation requests. Record failures and negative results rather than selecting successful demonstrations alone.

A later read-only trial could investigate navigation to a real administrative destination, subject to applicable service permissions and privacy constraints. Real uploads, submissions and publishing are outside the initial experiment.

## 12. Potential project seed: Chatty-Cog and FMI reference loop

The proposed implementation is a browser-native host function in Chatty-Cog, not an independent LLM crawler. The browser remains proposed work. The first reference venue is FMI's own public website, where the operator can verify the generated map against the intended navigation structure and authorise publication.

### 12.1 Initial milestones

1. Build a bounded host discovery mechanism against a controlled local fixture, including cyclic links, external links, inaccessible pages and simulated state-changing controls. Verify that prohibited actions and external requests are not performed.
2. Add a Map Website control to the proposed Chatty-Cog browser. Produce one inspectable graph file per mapped site, with deterministic connectivity and separately identified LLM-generated descriptions.
3. Map FMI's public website. Inspect the discovered nodes and descriptions for areas such as Stewardship, Public Record, Google Play and Convergence. Compare against actual site contents; these names are illustrative starting points, not a verified crawl result.
4. Test semantic navigation to a specific destination, such as Chatty-Venture's terms of service. An illustrative route is homepage → Google Play → Chatty-Venture terms link. The host must use the actual observed route or a verified direct destination, not assume this example matches the live site.
5. Review and publish the generated public map on FMI's website using a provisional discovery mechanism. Test a fresh client with no local cache: retrieve the provider map, validate it and navigate to the requested destination without exploratory crawling.
6. Repeat with different local and optional frontier models, including a small model such as SmolLM2-360M where practical. Compare cold discovery, cached navigation and provider-map navigation under identical destination requests.
7. Change a controlled page or link and measure stale-map detection, regeneration and safe recovery. Investigate automated publication as part of the website deployment workflow only after the review and validation mechanism works.

### 12.2 Reference architecture

- Host discovery adapter: bounded traversal, URL validation, visited set, budgets and evidence collection.
- Semantic enrichment adapter: page purpose, aliases and candidate destination descriptions; no authority over graph connectivity.
- Map registry: persistent, versioned single-file graphs, provenance, freshness and inspection.
- Provider discovery adapter: locate and validate an advertised public map without executing its contents.
- Navigation resolver: semantic destination selection followed by deterministic route resolution and current-state validation.
- Governance layer: separate permissions for discovery, navigation and any future staging or execution; explicit stop reasons.

A successful first proof is read-only arrival at the intended page from a natural-language request, with no external traversal or state-changing action. A successful publication proof is reuse of the same reviewed map by a fresh client without rediscovering the website. Neither requires autonomous transactions, a universal standard or provider cooperation beyond FMI itself.

Measure graph coverage against a known reference, edge accuracy, semantic description accuracy, destination success, wrong destinations, external traversal attempts, model calls and tokens, elapsed time, human interventions, maintenance effort and stale-map recovery. Report failures and incomplete coverage. A later Play Console experiment may investigate authorised navigation to an AAB upload surface, but authentication, uploads and publishing are excluded from the initial mapping prototype.

The encoding, discovery convention and implementation details remain open. The initial map should be readable by humans and mechanically validated by the host; Markdown with structured data, JSON or XML are candidates, not commitments.

## 13. Institutional implications

Search engines historically created incentives for website operators to expose machine-readable information for discovery. A future ecosystem of user-directed cognitive engines could create analogous incentives for functional discoverability.

This is a possible market and institutional development, not a prediction of mandatory adoption. Providers may have legitimate security, privacy, maintenance and commercial reasons to limit functional exposure. Conversely, interoperable descriptions may reduce support costs and improve user agency. A standard that merely creates another mandatory manual compliance burden would undermine the proposal's motivating principle.

## 14. Conclusion

The web was largely designed around humans navigating visual interfaces and machines discovering information. Cognitive engines introduce the possibility of machines interpreting human objectives and navigating declared functionality on their behalf.

The proposed functional map investigates whether this transition can be made more reliable, accessible and accountable without requiring cognitive engines to repeatedly reverse-engineer interfaces or requiring humans to become permanent intermediaries between intent and execution.

The proposed FMI reference loop makes the provider and consumer sides independently testable: discover locally, review, publish, retrieve and reuse. The provider-published map is the intended long-term efficiency mechanism; local discovery is both a fallback and a means of producing it.

The objective is not to remove the human from the process. It is to remove unnecessary navigation and translation labour from the human's role while preserving meaningful judgement and authority.

---

**Research status:** Preliminary conceptual proposition. No prototype results, live website mapping, formal literature review, standards compatibility assessment or provider-specific implementation audit are claimed. The working terminology, encoding and project name remain open. Prior-art investigation should precede any claim of novelty or formal standard proposal.
