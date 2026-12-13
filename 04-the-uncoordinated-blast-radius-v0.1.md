# The Uncoordinated Blast Radius
## Collective Response Capacity and Shared AI Dependencies Across Civilian Infrastructure

**Proposed author:** Anthony Paterson · Fractal Media Infrastructure (FMI), Australia  
**Research assistance:** GPT-6.2 (OpenAI)  
**Version:** 0.1 — 13 December 2026  
**Status:** Concept paper; prospective hypothesis, not peer reviewed or experimentally validated

## Abstract

Assessments of AI deployment risk frequently focus on model capability, operational permissions and the consequences of failure within a particular organisation. This paper proposes collective response capacity as an additional dimension of systemic risk. Independent civilian organisations may share upstream language-model dependencies while lacking unified command, aligned objectives, common detection standards and coordinated recovery mechanisms. A failure affecting multiple deployments may therefore propagate across organisational boundaries faster than evidence and remediation can be exchanged. Military and civilian deployment provide contrasting governance topologies, not a universal ranking of danger. We propose an assessment framework and simulated comparative investigation of coordination, substitution and correlated behavioural failure.

## 1. Distributed deployment, concentrated dependency

A hospital, bank, insurer and telecommunications provider can operate distinct applications, maintain separate oversight policies and face different legal requirements while relying on a common model family. Independence of ownership does not establish independence of failure modes. The same model update, upstream service disruption or behavioural defect could affect multiple systems without direct communication between them.

A deployment may satisfy its own organisation's tolerance for risk while contributing to exposure that becomes unacceptable in aggregate. A local assessment cannot capture this effect without information about upstream concentration, other dependent organisations and recovery capacity.

The Reserve Bank of Australia's October 2026 Financial Stability Review and the European Central Bank's November 2026 analysis identify concentration among shared technology providers as a potential source of correlated disruptions [1, 2]. This paper extends that concern toward model-behaviour failures and inter-organisational response capacity. Neither central bank finding establishes the severity or probability of a particular model's future failure.

## 2. Two governance topologies

A centrally governed deployment network may possess a chain of command, established reporting pathways, shared objectives, common procedures and authority to direct a coordinated response. Military institutions frequently exhibit aspects of this structure, though compartmentalisation, classification, command failures and dependence on outside suppliers can severely limit coordination. The magnitude of a military failure may be catastrophic even when coordination is strong.

A distributed civilian network may consist of organisations with incompatible monitoring mechanisms, distinct accountability arrangements, competitive incentives and different recovery objectives. A detected problem in one sector may not reach another sector that uses the same upstream dependency. Disclosure obligations, liability concerns and uncertainty about affected versions can further delay response. Civilian regulators and sectoral coordination bodies can mitigate these problems; their effectiveness must be measured rather than presumed absent.

The hypothesis is not that civilian AI is inherently more dangerous than military AI. It is that a fragmented topology can impose a coordination penalty on systemic failures, independently of the initial hazard's severity. A comparatively mild failure repeated across many essential services may require a response that no single participant is empowered to organise.

## 3. Proposed assessment dimensions

Assess each deployment and dependency network along the following axes:

| Dimension | Candidate indicator |
|---|---|
| Exposure breadth | Number and criticality of dependent functions; affected population |
| Common dependency | Shared model versions, providers, infrastructure and update mechanisms |
| Operational authority | Permitted actions and independently enforced limits |
| Failure correlation | Similarity of outcomes under matched upstream disturbances |
| Detection capacity | Time to detect and correctly classify an anomaly |
| Collective response capacity | Time to notify, coordinate and initiate verified remediation across organisations |
| Substitutability | Time and effort to shift to a validated alternative or manual process |
| Recovery integrity | Ability to restore trustworthy state and verify restored functionality |

Keep indicators disaggregated until domain calibration supports weighting. A single composite number could conceal critical distinctions. Customer counts alone cannot establish exposure breadth; deployments must be classified by actual function and permissions. A model's ability to produce a problematic output must likewise be separated from its ability to cause a consequential action.

## 4. Simulated comparative research programme

Build a synthetic network of service nodes representing fictional healthcare, finance, utilities and administrative workflows. Use mock data and harmless simulated state. Assign identical initial hazard profiles, then vary common-provider exposure, monitoring quality, notification links, authority to suspend service, substitute availability and recovery procedures.

Compare centralised coordination, fully fragmented coordination and federated coordination through an independent incident-sharing body. Introduce abstract disturbances: service unavailability, inconsistent outputs, invalid state proposals and a shared model-version regression. Do not target real services or develop methods for disrupting them. Use the same disturbances across all conditions so that topology, not hazard severity, is the independent variable.

Measure elapsed time to first detection, correct classification, cross-node notification, coordinated containment, verified recovery and accumulated service impairment. Record false alarms and the costs of unnecessary shutdowns. Test scenarios in which centralised notification itself fails or produces inappropriate blanket responses. Evaluate which coordination arrangements offer resilience without creating a new single point of failure.

Extend the simulation with empirical data only where legitimate access is available. Cross-sector tabletop exercises and anonymised incident records could support calibration. Report the distinction between a conceptual topology and actual military or civilian systems.

## 5. Governance implications

Candidate safeguards include provider-independent incident reporting, model/version dependency inventories, signed update provenance, independent operational gates, tested manual fallbacks and cross-sector notification protocols. Federated coordination could preserve organisational independence while establishing a shared ability to recognise correlated failures.

Model interchangeability and local-first options may reduce some common dependencies, but local hosting alone does not eliminate shared model defects. Diversity must be meaningful: alternative providers may use similar infrastructure or training assumptions. Independent validation and rehearsed substitution matter more than nominal availability of a fallback.

This connects FMI's local-first and model-host-task research to population-level resilience rather than treating them solely as individual-user benefits.

## 6. Falsification and limitations

The coordination-penalty hypothesis is weakened if fragmentation does not worsen containment or recovery under controlled matched hazards, if civilian information-sharing arrangements reliably eliminate the penalty, or if centralised coordination consistently produces larger correlated losses. Independent local controls may outperform common command in some cases, while centralised controls may introduce single points of failure. These outcomes should refine the framework rather than be excluded.

No quantitative claim about a particular provider's civilian versus military blast radius is made. Real exposure and recovery information is incomplete, and customer adoption metrics do not establish operational criticality. The work is a proposal for evaluating an overlooked variable, not an assertion that a systemic event is inevitable.

## Conclusion

Systemic resilience depends not only on whether individual organisations can control an AI system, but also on whether affected organisations can recognise and respond to a shared failure together. Collective response capacity should be evaluated before deployment expands, rather than improvised after a crisis. Distributed ownership must not be confused with distributed risk.

## Initial references

1. Reserve Bank of Australia (October 2026). *Financial Stability Review: The Global Macro-financial Environment*. https://www.rba.gov.au/publications/fsr/2026/oct/the-global-macro-financial-environment.html
2. European Central Bank (November 2026). *Financial stability implications of AI adoption in the financial industry and the real economy*. https://www.ecb.europa.eu/press/financial-stability-publications/fsr/special/html/ecb.fsrart202611_01~dd6e15a84a.ga.html
3. FMI. *Local-First AI as Public-Interest Infrastructure* and *Model-Host-Task Mesh Evaluation for Responsible Language Model Deployment*. https://github.com/instance001/fmi-research-papers
4. FMI. *The Safety Halo*, companion concept paper, 13 December 2026.

*Research declaration: This document records a hypothesis and proposed protocol, not results. The proposed author must review and approve the manuscript before publication.*
