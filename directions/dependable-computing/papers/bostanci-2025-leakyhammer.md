---
id: "bostanci-2025-leakyhammer"
title: "Understanding and Mitigating Covert Channel and Side Channel Vulnerabilities Introduced by RowHammer Defenses"
authors: ["F. Nisa Bostancı", "Oğuzhan Canpolat", "Ataberk Olgun", "İsmail Emir Yüksel", "Konstantinos Kanellopoulos", "Mohammad Sadrosadati", "A. Giray Yağlıkçı", "Onur Mutlu"]
year: 2025
venue: "MICRO 2025"
doi: "10.1145/3725843.3756029"
source: "https://arxiv.org/abs/2503.17891v3"
status: "catalogued"
topics: ["memory-systems", "dependable-computing", "physical-security"]
added: "2026-11-04"
source_checked: "2026-12-26"
read_version: null
---
# LeakyHammer

## Source and seminar role

Seminar role: Citation-only supporting literature, with its own seminar reading note since 26 December 2026.

[Publication page](https://dl.acm.org/doi/10.1145/3725843.3756029) · [Publication DOI](https://doi.org/10.1145/3725843.3756029) · [arXiv v3](https://arxiv.org/abs/2503.17891v3) · [arXiv DOI](https://doi.org/10.48550/arXiv.2503.17891) · [Public PDF](https://arxiv.org/pdf/2503.17891v3) · [Author artifact](https://github.com/CMU-SAFARI/LeakyHammer)

Link check: The publication DOI and title match the publisher-deposited Crossref record. Publisher-page content is UNVERIFIED because automated access was restricted. The linked public PDF is accessible.

### Summary and evidence

In the v3 abstract, the observable signal comes from memory bandwidth consumed by preventive PRAC and RFM activity. The authors evaluate covert channels, website fingerprinting and countermeasures in a simulation framework.

The attack rests on two properties of the defenses. A preventive action blocks or delays memory requests long enough for a user program to measure, and an access pattern under the attacker's control can trigger it. A sender can therefore encode bits in the presence or absence of a back-off, while a receiver times its own memory accesses.

The v3 abstract reports covert channel capacities of 39.0 Kbps for PRAC and 48.7 Kbps for RFM. Section 10.3 evaluates two countermeasures. FR-RFM issues RFM at a fixed rate and removes the evaluated channel completely, while PRAC-RIAC initializes the activation counters randomly and reduces its capacity by 86% on average.

### Place in the seminar

- Citation-only: compare mitigation-induced timing leakage with WMB.
- Contrast threat models and countermeasure costs rather than claiming the papers establish identical guarantees.

### Limits of the evidence

The gem5/Ramulator2 evidence is not a deployed-PRAC hardware exploit. Sender and receiver run on the same system, with a fine-grained timer and cache-flush instructions. The current v3 title differs from the earlier preprint wording; the full published title is retained in the metadata.

Source check (2026-11-04): arXiv v3 abstract, MICRO metadata and artifact description. Full reading remains unrecorded.

Source check (2026-12-26): arXiv v3 abstract and the capacity results of Section 10.3, through search extracts. A stored copy of the full text gives 38.6 and 48.6 Kbps and may be an earlier version, so its other numbers are left out here. The overheads of both countermeasures are UNVERIFIED for v3 and need the PDF.

### Connections

[When Mitigations Backfire](woo-2025-when-mitigations-backfire.md) · [Chronus](canpolat-2025-chronus.md) · [SALT](qureshi-2026-salt.md)

[Direction catalogue](index.md) · [Seminar overview](../seminar/README.md) · [Seminar reading note](../seminar/papers/bostanci-2025-leakyhammer.md)
