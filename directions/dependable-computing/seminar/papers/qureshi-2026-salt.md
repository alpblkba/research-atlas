---
id: "qureshi-2026-salt"
title: "SALT: Track-and-Mitigate Subarrays, Not Rows, for Blast-Radius-Free Rowhammer Defense"
authors: ["Moinuddin K. Qureshi"]
year: 2026
venue: "HPCA 2026"
doi: null
source: "https://fast.cc.gatech.edu/papers/HPCA_2026_1.pdf"
status: "catalogued"
topics: ["memory-systems", "dependable-computing", "physical-security"]
added: "2026-12-26"
source_checked: "2026-12-26"
read_version: null
---
# SALT

Seminar role: Core seminar literature, covered in the written survey.

The [direction paper note](../../papers/qureshi-2026-salt.md) is the maintained source for metadata, verified links, summary, evidence and caveats. I keep the seminar questions here and use the direction note for citations.

## Summary and reading focus

PRAC refreshes the neighbours it expects to be damaged. SALT shows with a charge-loss model that rows beyond distance 2 can collect more damage than the threshold allows, although the alerts keep firing. It then replaces per-row counting with one counter per subarray.

## Place in the seminar

- Integrity: the guarantee holds only as far as the fault model does. WMB covers confidentiality, while QPRAC and Chronus treat both the protection and its cost.
- The paper sits at the step where a design decides which rows count as victims, before the questions of selection, cost and timing.

## Reading questions

- Why does the row at distance 3 never get repaired, although ABO fires hundreds of times?
- Where do the values 2, 5 and 10 for the attenuation factor come from?
- What bounds the activations a subarray can receive before all of its rows have been refreshed?
- What does refresh coordination change between SALT and SALT-C?
- Which of its assumptions does ColumnDisturb break?

## Evidence and caveats

The 3x to 78x range is modelled, not measured on a chip. The performance results come from memsim, so they are not comparable with the Ramulator2 results of the other three core papers.

[Source links and verification status](../../papers/qureshi-2026-salt.md#source-and-seminar-role) · [Full evidence note](../../papers/qureshi-2026-salt.md#summary-and-evidence)

Reading state: Catalogued as core; this entry does not mark a completed user full read.

[Seminar paper index](index.md) · [Seminar overview](../README.md) · [Direction catalogue](../../papers/index.md)
