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
added: "2026-12-26"
source_checked: "2026-12-26"
read_version: null
---
# LeakyHammer

Seminar role: Citation-only supporting literature, read next to WMB.

The [direction paper note](../../papers/bostanci-2025-leakyhammer.md) is the maintained source for metadata, verified links, summary, evidence and caveats. I keep the seminar questions here and use the direction note for citations.

## Summary and reading focus

A Rowhammer defense has to stop the memory for a moment when it repairs a row. LeakyHammer measures that pause from a user program and turns it into a covert channel and a website fingerprinting attack, for both PRAC and RFM.

## Place in the seminar

- Confidentiality: it supports the central point of WMB with a separate analysis of defense-induced timing.
- It covers RFM as well as PRAC, so the leak can be discussed beyond a single mechanism.
- Its two countermeasures show the choice between closing the channel and only adding noise to it.

## Reading questions

- What does the receiver measure, and how does it tell a back-off from an ordinary refresh?
- Which parts of the DRAM must sender and receiver share for PRAC, and which for RFM?
- Why does a fixed RFM rate remove the channel, while random counter values only reduce it?
- Where do the threat model and the defense differ from PRACLeak and TPRAC in WMB?
- Would the same channel survive in SALT, where one counter covers a whole subarray? This is a question of this note and is `NOT_TESTED`.

## Evidence and caveats

The results come from simulation, not from a deployed PRAC system. Channel capacities depend on the simulated system and noise, so they should not be ranked against WMB's numbers without comparing both setups.

[Source links and verification status](../../papers/bostanci-2025-leakyhammer.md#source-and-seminar-role) · [Full evidence note](../../papers/bostanci-2025-leakyhammer.md#summary-and-evidence)

Reading state: Catalogued as supporting literature; this entry does not mark a completed user full read.

[Seminar paper index](index.md) · [Seminar overview](../README.md) · [Direction catalogue](../../papers/index.md)
