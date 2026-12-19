# Beyond the Sitemap
## A Semantic Navigation Map for the Web

**Preliminary research proposition and project seed — v0.3**
**Fractal Media Infrastructure | Instance001**
19 December 2026

**Revision note:** v0.3 narrows v0.2 to its core claim. This is a map for *finding* things, not a specification for operating them. What a cognitive companion such as Chatty-Cog may do after arrival at a destination is separate work, noted briefly in §9. Operations, typed inputs, staging and execution have been removed from the map itself.

### Abstract

A sitemap is a list of URLs. A human does not navigate a website that way. A human navigates by signs, zones and landmarks: *the terms are near the app page, the upload surface is inside the release section, stewardship is under the about-ish stuff.*

This paper proposes a semantic navigation map: a simple, declarative, machine-readable version of those signs. Like a hand-drawn amusement park map, it shows zones, landmarks, paths and staff-only boundaries, and it supports a "You Are Here" marker maintained by the user's host. It does not expose functions, automate operations, or grant permission. It gets a person, assisted by a cognitive engine, to the right place — and stops.

The map can be published by a website, like `sitemap.xml`, or sketched locally by the user's browser/host where no published map exists. Both use the same single-file format, so a locally generated map can be reviewed and published by the site operator.

This is a research hypothesis, not a claim of demonstrated novelty or performance.

## 1. The park map

An amusement park map is deliberately not to scale. It distorts geography in favour of meaning:

- **Zones, not pages** — Rollercoaster Section, Kids Zone, Food Court. Not `/page/47`.
- **Landmarks and signs** — the names a human actually remembers and asks for.
- **Paths, not just destinations** — Entrance → Main Street → Rollercoaster Section, with alternate routes.
- **Symbols for boundaries** — public, staff-only, height restriction. Visible before you arrive.
- **You Are Here ⬇️** — a map is only useful if you know where you are on it.

A semantic navigation map does the same for a website. It is not a mirror of the visual layout or the DOM. It records what places are called, what they are for, what signs lead into them, and what signs lead out.

> A semantic navigation map is a park map for a website: zones, landmarks, paths, and boundaries, with a You Are Here marker maintained by the host — not a list of URLs, and not permission to operate the rides.

## 2. The problem: navigation as transferred labour

A developer wishing to upload a completed Android application bundle may need to navigate a complex administrative console, select an application, and locate the appropriate release workflow. The objective is simple to express. Its execution first requires knowledge of the interface's geography.

Repeated exposure does not necessarily eliminate this burden, particularly when interfaces change or infrequent tasks span multiple surfaces. Similar problems arise in grant portals, government submissions, journal submission systems and business administration.

Some of that labour is necessary judgement. Some is merely finding the place. The latter is the target of this proposal.

A cognitive engine in a fresh session has the same problem, worse: it must re-read every signpost on every page, every time, and guess which path leads where. Nothing is remembered between visits.

## 3. From listing URLs to showing geography

Traditional XML sitemaps help crawlers discover URLs. They do not say what a place is for, what it is commonly called, or how a human would find it.

Other mechanisms address neighbouring problems. `llms.txt` provides informational text for language models. OpenAPI describes operations. Schema.org `Action` describes isolated actions. Tool protocols such as MCP describe callable functions. None of these is primarily a persistent, host-owned map of navigation geography with destination boundaries.

The distinction is between discovering what information exists, calling what a service can do, and **finding where a thing lives in the way a human would find it**.

## 4. Cognitive accessibility

For this investigation, cognitive accessibility means the degree to which a digital environment makes its meaning and geography intelligible to a cognitive engine acting for a user. This complements, rather than replaces, established human cognitive accessibility and disability-accessibility practices.

The goal is semantic accessibility at the boundary, not a universal internal cognitive format. The map need not dictate how a model organises knowledge internally.

## 5. What is in the map

A map is a directed graph, not necessarily a tree. Multiple paths can lead to one place, and cycles can be represented without repeatedly traversing them.

Each node records only what navigation requires:

- A stable local identifier, independent of URL changes
- Observed URL
- Title, as shown to a human
- Semantic purpose, in plain words: what this place is for
- Aliases: other names a person might ask for it by
- Outgoing edges: observed links/signs leading out, with their labels
- Evidence status: observed, inferred, inaccessible, ambiguous, or stale
- Discovery / last-validated timestamp

Edges distinguish observed links from inferred relationships. Unvisited or ambiguous destinations are marked, not invented.

What is **not** in the map: credentials, session tokens, personal records, selectors for automation, typed operation inputs, executable instructions, or authority to do anything. A map describes geography. It confers no permission.

The encoding remains open. JSON is the leading candidate for the authoritative file because a host must validate it deterministically; a Markdown rendering can be generated from the same source for human inspection. No encoding is claimed as a standard.

Illustrative node only:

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
  "evidence": { "status": "observed", "checked": "2026-12-19" }
}
```

## 6. Three ways to get a map

### 6.1 Published by the website: the tourism desk

The long-term proposition is publication. A visitor should be able to collect a map at the entrance rather than reconstruct the park on every visit.

A provider could publish a versioned map at a predictable location, discoverable in the same spirit as `sitemap.xml` — for example a well-known path, a `<link>` element, and/or a line in `robots.txt`. The exact convention remains to be selected after prior-art review; no existing standard is claimed.

A host checks for an advertised map within the approved site boundary, retrieves it subject to size and access limits, validates its structure and provenance, and caches it. A published map describes public destinations only.

The analogy holds: the tourism desk map provides environmental knowledge, not permission to enter every building or operate its machinery.

### 6.2 Sketched by the host: bounded discovery

Where no published map exists, a proposed **Map Website** control in Chatty-Cog's browser initiates read-only discovery within one explicitly selected website. The host enumerates ordinary navigational links, visits permitted pages, extracts headings and relevant content, records observed connectivity, and deduplicates destinations. The LLM supplies semantic descriptions of what each place is for. **The host retains authority over observed URLs, graph edges and traversal state; the LLM owns only the words.**

Discovery is not general autonomous browsing. It must not follow links outside the approved boundary, authenticate, submit forms, upload files, activate operational controls, or bypass access restrictions. The boundary defaults to the selected origin. Respect access rules, rate limits, and depth/page budgets. Maintain a visited set and bounded URL normalisation to prevent circular link rings and query-string expansion. Do not assume every GET is harmless; skip ambiguous or potentially state-changing links and record the omission.

### 6.3 Demonstrated by the user

Where neither publication nor bounded discovery is appropriate, a user may demonstrate a legitimate route while a local host records permitted navigation and semantic landmarks. An LLM can propose a reusable map from those observations; the host validates it and the user reviews it before reuse.

Demonstrated maps are provisional, not provider-authoritative. Changes to structure, state or authentication must trigger revalidation or a safe stop.

## 7. Storage: one file per site, same format both sides

A map belongs to the host and can be reused across model families.

- **In the browser/host:** a persistent registry, one versioned record per site, with provenance (`provider-published`, `host-discovered`, `user-demonstrated`), freshness, and validation state. Implementation may use IndexedDB, OPFS, SQLite, or equivalent local storage.
- **As a simple file:** the same map exported/imported as a single inspectable file per site. A user can read it, delete it, or move it. A site operator can take a locally generated map, review it, and publish it alongside the website.

That loop is central: **local discovery is both a fallback and a means of producing the published map.** The operator does not acquire a new manual clerical obligation; regeneration can later be incorporated into deployment, after review and validation work.

No credentials, session tokens, or private account identifiers belong in a shareable map.

## 8. Using the map: You Are Here

For a natural-language destination request — "the rollercoaster section", "Chatty-Venture terms", "where the bundle upload lives" — the LLM identifies candidate node identifiers from purposes and aliases. The host resolves the selected identifier, calculates a valid route or uses a verified direct URL, checks scope and current state, and navigates only as authorised.

The host maintains You Are Here: current origin, current node where known, and relevant session context. The LLM need not interpret every intermediate page or receive the entire graph in context.

Ambiguity requires clarification. A stale link requires revalidation or a safe stop. Staleness should be tracked per node, not by invalidating the whole map.

This separates the one-time cost of learning the geography from the recurring cost of choosing a destination. Reduced inference cost, and successful use by small local models, are testable hypotheses, not established outcomes.

### Safety boundary

Maps are untrusted data, including when provider-published. A host must not treat embedded prose as instructions, or permit a map to expand the user's granted authority. The model selects a destination identifier; the host resolves it. The model does not emit a raw URL to navigate to on the map's say-so.

Navigation ends at arrival. The human sees the actual page, with its actual warnings and controls. Nothing in the map authorises uploading, submitting, publishing, deleting, or any other consequential action.

## 9. Beyond the map

What happens after arrival is separate work.

A companion such as Chatty-Cog may, under the user's authority, help read a surface, prepare inputs, explain prerequisites, or stage material for human review. FMI's module-awareness work explores related governed interoperability locally. Those capabilities are not part of the map, are not described by the published file, and are not required for the navigation proof.

Keeping the layers separate matters institutionally: publishing a park map is harmless. Publishing an automation API is a different decision, and sites should not have to make it in order to be findable.

## 10. Research questions

1. What minimum information is necessary for reliable semantic navigation to a destination?
2. Can a published or cached map reduce inference cost and wrong destinations compared with visual/DOM exploration on every visit?
3. Which existing standards can be reused for discovery and encoding, and where do genuine gaps remain?
4. How should staleness, ambiguity and boundary changes be detected and recovered from safely?
5. Can map generation be derived from existing site structure without becoming another manual obligation for small operators?
6. Does maintenance cost fall overall, or is clerical labour merely transferred to map authors?

## 11. Preliminary experimental programme

Begin with a controlled local fixture: a small site with zones, landmarks, cyclic links, external links, inaccessible pages, and simulated state-changing controls. Verify that prohibited actions and external requests are not performed.

Compare, under equivalent destination requests:

- Manual human navigation
- LLM-assisted navigation using visible page/DOM information
- Navigation using a user-demonstrated, reviewed map
- Navigation using a provider-published map
- Navigation using a bounded host-generated map, cached and reused

Record destination success, wrong destinations, human interventions, elapsed time, model calls and tokens, recovery behaviour, and map maintenance effort. Repeat across interface revisions and model families, including small local models. Include deliberately stale maps and misleading descriptions. Record failures and negative results.

A later read-only trial could investigate navigation to a real administrative destination, subject to service permissions and privacy constraints. Uploads, submissions and publishing are outside the experiment.

## 12. Project seed: Chatty-Cog and FMI reference loop

The proposed implementation is a browser-native host function in Chatty-Cog, not an independent LLM crawler. The browser remains proposed work. The first reference venue is FMI's own public website, where the operator can verify the generated map against the intended structure and authorise publication.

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

The web was largely designed around humans navigating visual interfaces by signs and landmarks, and machines discovering lists of URLs. Cognitive engines introduce a third participant: a machine interpreting a human objective and needing to find its way.

A semantic navigation map investigates whether that finding can be made reliable, accessible and accountable — by writing down the signs once, storing them as a simple file in the user's browser or publishing them on the website like a sitemap, and reusing them — without requiring the engine to reverse-engineer the interface on every visit, or the human to remain a permanent intermediary between intent and arrival.

The objective is not to remove the human from the process. It is to remove unnecessary navigation labour from the human's role, while preserving meaningful judgement and authority at the destination.

---

**Research status:** Preliminary conceptual proposition. No prototype results, live website mapping, formal literature review, standards compatibility assessment or provider-specific implementation audit are claimed. Terminology, encoding and project name remain open. Prior-art investigation should precede any claim of novelty or formal standard proposal.
