# EU Compliance Resources

A curated index of resources for organisations subject to EU compliance regimes — NIS2, GDPR, ePrivacy, the Cyber Resilience Act, DORA, and the AI Act. Regulations, official guidance, national authorities, open-source toolkits, schemas, and community.

Maintained by [NISD2.eu](https://www.nisd2.eu). PRs and issues welcome — see [Contributing](#contributing).

---

## Contents

- [Regulations & Directives](#regulations--directives)
- [Guidance & Methodology](#guidance--methodology)
- [Trackers & Live Status](#trackers--live-status)
- [National Authorities](#national-authorities)
- [Open-Source Schemas](#open-source-schemas)
- [Open-Source Toolkits & Platforms](#open-source-toolkits--platforms)
- [Community](#community)
- [Contributing](#contributing)
- [License](#license)

---

## Regulations & Directives

The EU-level legal instruments. National transpositions vary; see [National Authorities](#national-authorities) for per-country implementations.

| Instrument | Reference | Description |
|---|---|---|
| **NIS2 Directive** | [EU 2022/2555](https://eur-lex.europa.eu/eli/dir/2022/2555/oj) | Cybersecurity risk-management for essential and important entities. Member States transposed by 17 October 2024. |
| **GDPR** | [Regulation EU 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · [annotated text on gdpr-info.eu](https://gdpr-info.eu/) | General Data Protection Regulation. In force since 25 May 2018. |
| **CIR 2024/2690** | [Commission Implementing Regulation](https://eur-lex.europa.eu/eli/reg_impl/2024/2690/oj) | Detailed implementation rules for NIS2 cybersecurity measures. Applies directly across all 27 member states. |
| **ePrivacy Directive** | [2002/58/EC](https://eur-lex.europa.eu/eli/dir/2002/58/oj), amended by [2009/136/EC](https://eur-lex.europa.eu/eli/dir/2009/136/oj) | Cookie consent, electronic communications privacy. National transpositions: TDDDG (DE), PECR (UK), etc. |
| **Cyber Resilience Act** | [Regulation EU 2024/2847](https://eur-lex.europa.eu/eli/reg/2024/2847/oj) | Cybersecurity requirements for products with digital elements. Applies from December 2027. |
| **DORA** | [Regulation EU 2022/2554](https://eur-lex.europa.eu/eli/reg/2022/2554/oj) | Digital Operational Resilience Act for the financial sector. Applies from 17 January 2025. |
| **AI Act** | [Regulation EU 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) | Risk-tiered governance of AI systems. Phased application from August 2024. |

---

## Guidance & Methodology

Published guidance from EU bodies and national authorities. EU-level first, then national.

| Resource | Source | Description |
|---|---|---|
| **ENISA NIS2 Technical Implementation Guidance v1.0** | [enisa.europa.eu](https://www.enisa.europa.eu/publications/implementation-guidance-on-nis-2-security-measures) | Operational guidance on Article 21(2) measures, with mapping table to national frameworks. |
| **EC NIS Cooperation Group** | [digital-strategy.ec.europa.eu](https://digital-strategy.ec.europa.eu/en/policies/nis-cooperation-group) | Reference documents, toolboxes, and the common Article 23 incident-reporting templates agreed across Member States. Non-binding guidance. |
| **EDPB Guidelines** | [edpb.europa.eu](https://www.edpb.europa.eu/our-work-tools/our-documents) | European Data Protection Board guidance on GDPR application: breach notification, DPIA, controller/processor relationships, etc. |
| **BSI IT-Grundschutz** | [bsi.bund.de](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/IT-Grundschutz/it-grundschutz_node.html) | German baseline cybersecurity methodology. Recognised for NIS2 implementation in Germany under §44(2) BSIG. |
| **BSI Stand-der-Technik-Bibliothek** | [github.com/BSI-Bund/Stand-der-Technik-Bibliothek](https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek) | Machine-readable Grundschutz successor (Grundschutz++). OSCAL format, CC BY-SA 4.0. |
| **BSI Standards 200-1 / 200-2 / 200-3** | [bsi.bund.de](https://www.bsi.bund.de/DE/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/IT-Grundschutz/BSI-Standards/bsi-standards_node.html) | ISMS, IT-Grundschutz methodology, risk analysis. |
| **DSK Standard Data Protection Model (SDM) v3.1** | [datenschutzzentrum.de](https://www.datenschutzzentrum.de/sdm/) | Methodology used by German DPAs for GDPR Art. 32 evaluation. Seven assurance goals. |
| **ANSSI NIS2 Guidance** | [cyber.gouv.fr](https://cyber.gouv.fr/) | French national guidance, including MonAideCyber assessment tool. |
| **NCSC-NL NIS2 Resources** | [ncsc.nl](https://www.ncsc.nl/) | Dutch national cybersecurity centre guidance. |
| **CCB NIS2 Resources (Belgium)** | [ccb.belgium.be](https://ccb.belgium.be/) | Centre for Cybersecurity Belgium guidance. |

---

## Trackers & Live Status

Cross-EU views of where each Member State stands on transposition, registration, and enforcement. Official source first, then independent trackers.

| Resource | Source | Description |
|---|---|---|
| **EC — NIS2 transposition status** | [digital-strategy.ec.europa.eu](https://digital-strategy.ec.europa.eu/en/policies/nis-transposition) | The Commission's authoritative per-country transposition status, with national sub-pages. |
| **NISD2 — NIS2 regulatory timeline** | [nisd2.eu](https://nisd2.eu/en/wiki/timelines-and-status/nis2-timeline) | Dated, sourced timeline of NIS2 developments across the EU and per Member State: directive, CIR, national transpositions, registration milestones, ENISA and BSI guidance. DE/EN. |
| **NISD2 — NIS2 registration portals** | [nisd2.eu](https://nisd2.eu/nis2-registration-portals) | Registration portal, competent authority, deadline, and transposition-law reference for all 27 Member States, with live status. |
| **ECSO NIS2 Transposition Tracker** | [ecs-org.eu](https://ecs-org.eu/activities/nis2-directive-transposition-tracker/) | European Cyber Security Organisation per-country transposition status. |
| **Wavestone NIS2 Tracker** | [wavestone.com](https://www.wavestone.com/en/insight/nis-2-european-countries-transposing-directive/) | Per-country transposition progress map, updated as Member States move. |
| **Bird & Bird NISD Tracker** | [twobirds.com](https://www.twobirds.com/en/trending-topics/cybersecurity/nisd-tracker) | Law-firm tracker of national implementation status and obligations. |

---

## National Authorities

Per-country competent authorities and registration portals, all 27 EU Member States. **Status** reflects the registration regime: *Live* = registration open; *Pre-registration* = early registration only; *Planned* = portal announced, not yet open; *Pending law* = transposition not yet in force. A `—` portal means there is no public self-service portal yet; entities register via the competent authority. For deadlines, authority links, and national-law references per country, see the live directory at [nisd2.eu/nis2-registration-portals](https://nisd2.eu/nis2-registration-portals).

**Cybersecurity (NIS2):**

| Country | Authority | Registration portal | Status |
|---|---|---|---|
| 🇦🇹 Austria | BACS | [usp.gv.at](https://www.usp.gv.at) | Planned |
| 🇧🇪 Belgium | CCB | [atwork.safeonweb.be](https://atwork.safeonweb.be) | Live |
| 🇧🇬 Bulgaria | State e-Government Agency | — | Planned |
| 🇭🇷 Croatia | NCSC-HR | — | Live |
| 🇨🇾 Cyprus | DSA | [nis2.dsa.cy](https://nis2.dsa.cy/) (self-assessment) | Live |
| 🇨🇿 Czechia | NÚKIB | [portal.nukib.gov.cz](https://portal.nukib.gov.cz) | Live |
| 🇩🇰 Denmark | SAMSIK | [virk.dk](https://virk.dk/myndigheder/stat/SAMSIK/selvbetjening/registrering-af-virksomhed-efter-nis2/) | Live |
| 🇪🇪 Estonia | RIA | — | Live |
| 🇫🇮 Finland | Traficom / NCSC-FI | — | Live |
| 🇫🇷 France | ANSSI | [messervices.cyber.gouv.fr](https://messervices.cyber.gouv.fr/nis2) | Pre-registration |
| 🇩🇪 Germany | BSI | [mip2.bsi.bund.de](https://mip2.bsi.bund.de) | Live |
| 🇬🇷 Greece | NCSA | — | Live |
| 🇭🇺 Hungary | SZTFH | — | Live |
| 🇮🇪 Ireland | NCSC-IE | — | Pending law |
| 🇮🇹 Italy | ACN | [acn.gov.it](https://www.acn.gov.it/portale/en/nis/registrazione) | Live |
| 🇱🇻 Latvia | CERT.LV / NCSC | — | Live |
| 🇱🇹 Lithuania | NKSC | — | Live |
| 🇱🇺 Luxembourg | ILR | [guichet.ilr.lu](https://guichet.ilr.lu/portal/rest/start/NISS_EE231?lang=en) | Live |
| 🇲🇹 Malta | CIPD | — | Planned |
| 🇳🇱 Netherlands | NCSC-NL / RDI | [mijn.ncsc.nl](https://mijn.ncsc.nl) | Planned |
| 🇵🇱 Poland | Ministry of Digital Affairs | [wykaz-ksc.gov.pl](https://wykaz-ksc.gov.pl) | Live |
| 🇵🇹 Portugal | CNCS | [myciber.gov.pt](https://myciber.gov.pt/) | Live |
| 🇷🇴 Romania | DNSC | — | Live |
| 🇸🇰 Slovakia | NBÚ | — | Live |
| 🇸🇮 Slovenia | URSIV | — | Live |
| 🇪🇸 Spain | INCIBE-CERT / CCN-CERT | — | Pending law |
| 🇸🇪 Sweden | MCF | — | Live |

**Data Protection (GDPR):**

| Country | Authority |
|---|---|
| 🇩🇪 Germany | [BfDI](https://www.bfdi.bund.de/) (federal) + 16 state LfDIs |
| 🇫🇷 France | [CNIL](https://www.cnil.fr/) |
| 🇳🇱 Netherlands | [Autoriteit Persoonsgegevens](https://autoriteitpersoonsgegevens.nl/) |
| 🇧🇪 Belgium | [Gegevensbeschermingsautoriteit](https://www.gegevensbeschermingsautoriteit.be/) |
| 🇮🇹 Italy | [Garante per la Protezione dei Dati Personali](https://www.garanteprivacy.it/) |
| 🇦🇹 Austria | [Datenschutzbehörde](https://www.dsb.gv.at/) |
| 🇪🇺 EU | [European Data Protection Board (EDPB)](https://www.edpb.europa.eu/) |

---

## Open-Source Schemas

Machine-readable data formats — install once, use anywhere.

| Repository | License | Description |
|---|---|---|
| **[@nisd2/nis2-gap-assessment-schema](https://github.com/NISD2/nis2-gap-assessment-schema)** | MIT + CC BY 4.0 | 116-question NIS2 self-assessment with scoring logic. Zod schema, JSON Schema, Drizzle storage example. |
| **[@nisd2/nis2-supply-chain-questionnaire-schema](https://github.com/NISD2/nis2-supply-chain-questionnaire-schema)** | MIT + CC BY 4.0 | 56-field NIS2 supplier questionnaire across 6 sections. Zod schema, JSON Schema. |
| **[@nisd2/nis2-incident-notification-schema](https://github.com/NISD2/nis2-incident-notification-schema)** | MIT + CC BY 4.0 | NIS2 Article 23 incident-notification data format. Zod schema anchored to CIR 2024/2690, ENISA TIG, and the NIS Cooperation Group common templates, with national portal mappings. |
| **[@nisd2/grc-data-model](https://github.com/NISD2/grc-data-model)** | MIT | Relational GRC core: NIS2, ISO 27001:2022, GDPR, EU AI Act, EU CRA. Drizzle schemas, framework metadata, cross-framework satisfaction pairs. |

---

## Open-Source Toolkits & Platforms

Working software you can run, fork, or learn from.

| Project | License | Description |
|---|---|---|
| **[ISMS Builder](https://github.com/coolstartnow/isms-builder)** | AGPL-3.0 | Self-hosted ISMS covering ISO 27001, NIS2, GDPR, BSI Grundschutz, EU AI Act, ISO 9001, CRA, EUCS. SQLite or MariaDB backend. By Claude Hecker. |
| **[Paolo Carner — NIS2 SMB Toolkit](https://github.com/paolocarner/nis2-sme-toolkit)** | CC BY 4.0 | RTF + Excel templates: gap assessment with GDPR + ISO 27001 crosswalks, executive briefing, incident response playbook. Belgium and Netherlands focus. By BARE Consulting. |
| **[NISD2 platform](https://www.nisd2.eu)** | Hosted SaaS | NIS2 + GDPR compliance platform with 49 BSIG-aligned requirements, 47-lesson management training, supplier portal, gap assessment. EU-baseline structure with national-supplement lookups. |
| **[cra-watch](https://github.com/ntoledo319/cra-watch)** | MIT | CLI and GitHub Action that checks lockfiles and CycloneDX/SPDX SBOMs against OSV.dev and CISA KEV for CRA Article 14 active-exploitation triage. |
| **[pld-watch](https://github.com/ntoledo319/pld-watch)** | MIT | CLI and GitHub Action that checks declared runtimes and frameworks against endoflife.date for EU Product Liability Directive (2024/2853) EOL exposure. |

---

## Community

| Resource | Description |
|---|---|
| **BARE Alliance** | Network of independent European cybersecurity consultants sharing knowledge and resources. |
| **OpenKRITIS** | German community for critical-infrastructure operators. |
| **gdpr-info.eu** | Annotated GDPR text with article-level navigation, cross-references, and recital lookup. |
| **eur-lex.europa.eu** | The official EU legal database. Authoritative source for all directive and regulation text. |

---

## Contributing

Open an issue or PR with:

1. The link
2. The license (or "hosted SaaS" / "proprietary" / etc.)
3. A one-line description that doesn't oversell

Three rules for inclusion:

- **License must be visible.** Readers need to know what they can do with it.
- **One-line description max.** This is an index, not a review.
- **No promotional puff.** Even our own NISD2 entry is flat — "hosted compliance platform", not "the world's leading...".

---

## License

This index is licensed under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) — public domain, no attribution required. Take it, fork it, redistribute it. Linked resources retain their own licenses.
