# Beyond the Sitemap
## A Semantic Navigation Map for the Web

**Preliminary research proposition and project seed — v0.4**
**Fractal Media Infrastructure | Instance001**
19 December 2026

**Revision note:** v0.4 refines the navigation-only proposition introduced in v0.3. The map remains independent of any operational or execution framework. Changes clarify terminology, evidence, access boundaries and experimental evaluation.

### Abstract

Conventional web sitemaps enumerate URLs, while human navigation frequently relies on semantic cues: named sections, familiar landmarks, signposts and perceived relationships between destinations. Cognitive engines assisting users may need to reconstruct these relationships repeatedly, incurring avoidable navigation labour and inference expenditure.

This paper proposes a semantic navigation map: a declarative, machine-readable representation of a website's navigational geography. Drawing on the analogy of an amusement park map, it represents zones, landmarks, paths and access boundaries, together with a host-maintained “You Are Here” marker. Its purpose is to assist a user in reaching an intended destination, not to expose executable functions, automate transactions or confer operational authority. Navigation ends at arrival.

Maps may be published by website operators, generated through bounded local discovery, or derived from user-demonstrated routes. A common, inspectable file format allows locally generated maps to be reviewed and published, while persistent host-side storage permits reuse across sessions and model families. The proposed experimental programme examines destination accuracy, inference expenditure, maintenance costs and safe recovery from changes in website structure.

The proposition is preliminary. Neither novelty nor performance improvement is claimed without further investigation.

**Keywords:** semantic navigation; cognitive accessibility; web information architecture; human–AI interaction; inference efficiency; host-governed navigation.

## 1. The park map

An amusement park map need not be drawn to scale. It prioritises meaningful relationships over precise physical geometry:

- **Zones and destinations** — Rollercoaster Section, Kids Zone, Food Court. Not `/page/47`.
- **Landmarks and signs** — the names a human actually remembers and asks for.
- **Paths, not just destinations** — Entrance → Main Street → Rollercoaster Section, with alternate routes.
- **Symbols for boundaries** — public, staff-only, height restriction. Visible before you arrive.
- **You Are Here** — a map is only useful if you know where you are on it.

A semantic navigation map does the same for a website. It is not a mirror of the visual layout or the DOM. It records what places are called, what they are for, what signs lead into them, and what signs lead out.

> A semantic navigation map is a park map for a website: zones, landmarks, paths, and boundaries, with a You Are Here marker maintained by the host — not a list of URLs, and not permission to operate the rides.

## 2. The problem: navigation as transferred labour

A developer wishing to upload a completed Android application bundle may need to navigate a complex administrative console, select an application, and locate the appropriate release workflow. The objective is simple to express. Its execution first requires knowledge of the interface's geography.

Repeated exposure does not necessarily eliminate this burden, particularly when interfaces change or infrequent tasks span multiple surfaces. Similar problems arise in grant portals, government submissions, journal submission systems and business administration.

Some of that labour is necessary judgement. Some is merely finding the place. The latter is the target of this proposal.

A cognitive engine without persistent navigational knowledge faces a related burden: it may need to reinterpret page content and available links on each visit, reconstructing relationships that were already established in an earlier session.

## 3. From listing URLs to showing geography

Traditional XML sitemaps help crawlers discover URLs. Their core representation does not require semantic descriptions, human-oriented aliases or navigational relationships between destinations.

Other mechanisms address neighbouring problems. `llms.txt` provides informational text for language models. OpenAPI describes operations. Schema.org `Action` describes isolated actions. Tool protocols such as MCP describe callable functions. These mechanisms address related requirements, but the present proposal focuses specifically on persistent, host-managed navigational geography and destination boundaries. Their potential overlap and reuse require formal prior-art and standards review.

The distinction is between discovering what information exists, calling what a service can do, and **finding where a thing lives in the way a human would find it**.

## 4. Cognitive accessibility

For this investigation, cognitive accessibility means the degree to which a digital environment makes its meaning and geography intelligible to a cognitive engine acting for a user. This complements, rather than replaces, established human cognitive accessibility and disability-accessibility practices.

The goal is semantic accessibility at the boundary, not a universal internal cognitive format. The map need not dictate how a model organises knowledge internally.

## 5. What is in the map

A map is a directed graph, not necessarily a tree. Multiple paths can lead to one place, and cycles can be represented without repeatedly traversing them.

The initial candidate representation includes the following node fields; the minimum sufficient set remains an experimental question:

- A local identifier intended to remain stable across verified URL changes
- Observed URL, where available and safe to retain
- Title, as shown to a human
- Semantic purpose, in plain words: what this place is for
- Aliases: other names a person might ask for it by
- Outgoing edges: observed links/signs leading out, with their labels
- Evidence provenance and status, distinguishing observed from inferred information
- Access and validation status, including known restrictions, ambiguity and staleness
- Discovery / last-validated timestamp

Edges distinguish observed links from inferred relationships. Unvisited or ambiguous destinations are explicitly marked. Inferred relationships may support interpretation but must not be treated as verified traversable links. Zones may group related destinations without implying a direct navigation path.

What is **not** in the map: credentials, session tokens, personal records, selectors for automation, typed operation inputs, executable instructions, or authority to do anything. A map describes geography. It confers no permission.

The encoding remains open. JSON is the leading candidate for the authoritative file because a host must validate it deterministically; a Markdown rendering can be generated from the same source for human inspection. No encoding is claimed as a standard.

Illustrative node only (hypothetical values, not a verified observation):

```json
{
  "id": "chatty-venture.terms",
  "url": "/google-play/chatty-venture/terms",
  "title": "Chatty-Venture Terms of Service",
  "purpose": "Legal terms for the Chatty-Venture app",
  "aliases": ["terms", "tos", "conditions"],
  "edges": [
    { "to": "google-play", "via": "observed_link", "label": "Google Play" }
  ],
  "access": "public",
  "evidence": { "status": "observed", "checked": "2026-12-19" }
}
```

## 6. Three ways to get a map

### 6.1 Published by the website: the tourism desk

The long-term proposition is publication. A visitor should be able to collect a map at the entrance rather than reconstruct the park on every visit.

A provider could publish a versioned map at a predictable location, discoverable in the same spirit as `sitemap.xml` — for example a well-known path, a `<link>` element, and/or a line in `robots.txt`. The exact convention remains to be selected after prior-art review; no existing standard is claimed.

A host checks for an advertised map within the approved site boundary, retrieves it subject to size and access limits, validates its structure and provenance, and caches it. The initial publication proposal is limited to public destinations and excludes sensitive topology or private session information.

The analogy holds: the tourism desk map provides environmental knowledge, not permission to enter every building or operate its machinery.

### 6.2 Sketched by the host: bounded discovery

Where no published map exists, a host-side **Map Website** control could initiate read-only discovery within one explicitly selected website. The host enumerates ordinary navigational links, visits permitted pages, extracts headings and relevant content, records observed connectivity, and deduplicates destinations. The LLM supplies semantic descriptions of what each place is for. **The host retains authority over observed URLs, graph edges and traversal state; the LLM proposes semantic descriptions and aliases only.**

Discovery is not general autonomous browsing. It must not follow links outside the approved boundary, authenticate, submit forms, upload files, activate operational controls, or bypass access restrictions. The boundary defaults to the selected origin and must be checked before following redirects or links. Discovery must not send credentials to unapproved destinations. Respect access rules, rate limits, and depth/page budgets. Maintain a visited set and bounded URL normalisation to prevent circular link rings and query-string expansion. Do not assume every GET is harmless; skip ambiguous or potentially state-changing links and record the omission.

### 6.3 Demonstrated by the user

Where neither publication nor bounded discovery is appropriate, a user may demonstrate a legitimate route while a local host records permitted navigation and semantic landmarks. An LLM can propose a reusable map from those observations; the host validates it and the user reviews it before reuse.

Demonstrated maps are provisional, not provider-authoritative. Changes to structure, state or authentication must trigger revalidation or a safe stop.

## 7. Storage: one file per site, same format both sides

A map is managed by the user’s host and can be reused across model families, independently of the software that generated it.

- **In the browser/host:** a persistent registry, one versioned record per site, with provenance (`provider-published`, `host-discovered`, `user-demonstrated`), freshness, and validation state. Implementation may use IndexedDB, OPFS, SQLite, or equivalent local storage.
- **As a simple file:** the same map exported/imported as a single inspectable file per site. A user can read it, delete it, or move it. A site operator can take a locally generated map, review it, and publish it alongside the website.

That loop is central: **local discovery is both a fallback and a means of producing the published map.** This may reduce the need for manual map authoring, although review and maintenance still incur costs. Regeneration could later be incorporated into deployment, subject to validation.

No credentials, session tokens, private account identifiers or sensitive URL parameters belong in a shareable map. Locally demonstrated routes must be reviewed for private topology before export or publication.

## 8. Using the map: You Are Here

For a natural-language destination request — "the rollercoaster section", "Chatty-Venture terms", "where the bundle upload lives" — the LLM identifies candidate node identifiers from purposes and aliases. The host resolves the selected identifier, calculates a valid route or uses a verified direct URL, checks scope and current state, and navigates only as authorised.

The host maintains You Are Here: current origin, current node where known, and relevant session context. This live state is separate from the reusable map file. The LLM need not interpret every intermediate page or receive the entire graph in context.

Ambiguity requires clarification. A stale link requires revalidation or a safe stop. Staleness should be tracked per node, not by invalidating the whole map.

This separates the initial and periodic maintenance costs of learning the geography from the recurring cost of choosing a destination. Reduced inference cost, and successful use by small local models, are testable hypotheses, not established outcomes.

### Safety boundary

Maps are untrusted data, including when provider-published. A host must not treat embedded prose as instructions, or permit a map to expand the user's granted authority. The model selects a destination identifier; the host resolves it. A model-generated URL is not sufficient authority for navigation. The host independently validates destinations, scope and access conditions.

Navigation ends at arrival. The human sees the actual page, with its actual warnings and controls. Nothing in the map authorises uploading, submitting, publishing, deleting, or any other consequential action.

## 9. Beyond the map

What happens after arrival is separate work.

A companion such as Chatty-Cog may, under the user's authority, help read a surface, prepare inputs, explain prerequisites, or stage material for human review. FMI's module-awareness work explores related governed interoperability locally. Those capabilities are not part of the map, are not described by the published file, and are not required for the navigation proof.

Keeping these layers separate matters institutionally. Publishing navigational information need not confer operational authority, although disclosure of navigational topology still requires security and privacy review. Exposing an automation API is a separate decision and should not be a prerequisite for semantic navigability.

## 10. Research questions

1. What minimum information is necessary for reliable semantic navigation to a destination?
2. Can a published or cached map reduce inference cost and wrong destinations compared with visual/DOM exploration on every visit?
3. Which existing standards can be reused for discovery and encoding, and where do genuine gaps remain?
4. How should staleness, ambiguity and boundary changes be detected and recovered from safely?
5. Can map generation be derived from existing site structure without becoming another manual obligation for small operators?
6. Does maintenance cost fall overall, or is clerical labour merely transferred to map authors?

## 11. Preliminary experimental programme

Begin with a controlled local fixture: a small site with zones, landmarks, cyclic links, external links, inaccessible pages, and simulated state-changing controls. Verify that prohibited actions and out-of-scope requests are not performed.

Compare, under equivalent destination requests:

- Manual human navigation
- LLM-assisted navigation using visible page/DOM information
- Navigation using a user-demonstrated, reviewed map
- Navigation using a provider-published map
- Navigation using a bounded host-generated map, cached and reused

Record destination success against independently specified target pages, wrong destinations, human interventions, elapsed time, model calls and tokens, recovery behaviour, and map maintenance effort. Separate initial map acquisition and validation costs from recurring navigation costs, and report cumulative costs over repeated visits. Hold model, task and access conditions constant where applicable; distinguish human-only measurements from model-dependent metrics. Repeat across interface revisions and model families, including small local models. Include deliberately stale maps, misleading descriptions and embedded instruction-like text to test whether untrusted map content can influence navigation beyond its authorised scope. Record failures and negative results.

A later read-only trial could investigate navigation to a real administrative destination, subject to service permissions and privacy constraints. Uploads, submissions and publishing are outside the experiment.

## 12. Proposed reference implementation: Chatty-Cog and FMI

One proposed reference implementation is a browser-native host function in Chatty-Cog, not an independent LLM crawler. The map format and navigation mechanism are intended to remain independently implementable. The browser remains proposed work. The first reference venue is FMI's own public website, where the operator can verify the generated map against the intended structure and authorise publication.

1. Build bounded host discovery against a controlled local fixture.
2. Add a Map Website control. Produce one inspectable graph file per mapped site, with deterministic connectivity and separately identified LLM-generated descriptions.
3. Map FMI's public website. Inspect nodes for areas such as Stewardship, Public Record, Google Play and Convergence. These names are illustrative starting points, not a verified crawl result.
4. Test semantic navigation to a specific destination, such as Chatty-Venture's terms of service, using the actual observed route or a verified direct destination.
5. Review and publish the generated public map on FMI's website. Test a fresh client with no local cache: retrieve the published map, validate it, and navigate without exploratory crawling.
6. Repeat with different local and optional frontier models, including a small model such as SmolLM2-360M where practical. Compare cold discovery, cached navigation, and published-map navigation.
7. Change a controlled page or link and measure stale-map detection, regeneration, and safe recovery.

Reference architecture, at map scope only:

- **Host discovery adapter:** bounded traversal, URL validation, visited set, budgets, evidence collection
- **Semantic enrichment adapter:** purpose and aliases; no authority over connectivity
- **Map registry:** persistent, versioned single-file graphs, provenance, freshness, inspection
- **Provider discovery adapter:** locate and validate an advertised public map without executing its contents
- **Navigation resolver:** semantic destination selection, deterministic route resolution, current-state validation, You Are Here

A successful first proof is read-only arrival at the intended page from a natural-language request, with no external traversal or state-changing action. A successful publication proof is reuse of the same reviewed map by a fresh client without rediscovering the website. Neither requires autonomous transactions, a universal standard, or provider cooperation beyond FMI itself.

## 13. Institutional implications

Search engines created incentives for operators to expose machine-readable information for discovery. A future ecosystem of user-directed cognitive engines could create analogous incentives for navigational discoverability.

This is a possible development, not a prediction of mandatory adoption. Providers may have legitimate security, privacy, maintenance and commercial reasons to limit exposure. A standard that creates another mandatory manual compliance burden would undermine the proposal's motivating principle.

## 14. Conclusion

Web navigation already serves human visitors and a range of machine clients. User-directed cognitive engines introduce a distinct requirement: interpreting a human objective and identifying an appropriate destination without necessarily reconstructing the interface on each visit.

A semantic navigation map investigates whether that finding can be made reliable, accessible and accountable — by recording navigational relationships, storing them in a reusable file, and validating them as the environment changes — without requiring the engine to reverse-engineer the interface on every visit, or the human to remain a permanent intermediary between intent and arrival.

The objective is not to remove the human from the process. It is to remove unnecessary navigation labour from the human's role, while preserving meaningful judgement and authority at the destination.

---

**Research status:** Preliminary conceptual proposition. No prototype results, live website mapping, formal literature review, standards compatibility assessment or provider-specific implementation audit are claimed. Terminology, encoding and project name remain open. Prior-art investigation should precede any claim of novelty or formal standard proposal.
