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

## Source and seminar role

Seminar role: Core seminar literature, added on 26 December 2026.

[Author PDF](https://fast.cc.gatech.edu/papers/HPCA_2026_1.pdf) · [Artifact on Zenodo](https://zenodo.org/records/17869821)

Source limitations (UNVERIFIED): The author PDF prints no paper DOI and none was verified. The artifact appendix appears to print the DOI 10.5281/zenodo.17860231, while the Zenodo record it links to is 10.5281/zenodo.17869821. Check the appendix page before citing either.

### Summary and evidence

PRAC with Alert Back-Off (ABO) counts activations per row and refreshes the two neighbours on each side of a heavily activated row. That protects the data only if disturbance beyond distance 2 is negligible. SALT questions this assumption and counts activations per subarray, so no blast radius has to be specified.

The Ripple Attack hammers one row for a whole refresh window, about 625K activations in 32 ms. ABO does fire, roughly 625 times at an alert threshold of 1K, and each time it refreshes the rows at distances 1 and 2. The row at distance 3 is never refreshed by the mitigation and keeps accumulating charge loss.

The size of the effect follows from the paper's decay model (Section III, Table IV), where the loss at distance d is scaled by E^(1-d) relative to the immediate neighbour. The budget is 2,000 units at a double-sided threshold of 1K.

| Attenuation factor E | Damage at distance 3 | Relative to the 2,000 budget |
|---|---|---|
| 2 | 156K | 78x |
| 5 | 25K | 12.5x |
| 10 | 6.25K | 3.1x |

SALT keeps one activation counter per subarray. When the counter crosses its alert threshold, ABO refreshes seven rows of that subarray and lowers the counter by a fixed amount, the activations per mitigation (APM). The refreshes walk through all 512 rows, which bounds the activations a subarray can receive before every row in it has been refreshed. SALT-C also credits demand refresh against the same counter, so an ABO is needed only when ordinary refresh cannot keep up.

At a double-sided threshold of 500, the paper reports 12.9% average slowdown for SALT and 0.3% for SALT-C, with alerts falling from 1.2 to 0.025 per tREFI. PRAC costs 1.7% with a closed-page policy and 5.1% with an open-page policy in the same setup. SALT-C needs 480 bytes of SRAM per bank at that threshold.

### Place in the seminar

- Core: question the fault model behind PRAC's integrity guarantee, which WMB, QPRAC and Chronus take as given.
- Section VII.B names Chronus, MOAT and QPRAC as designs that are secure only for a specified blast radius, so the paper connects directly to the other core papers.
- Compare three placements of the counter: per row in the data array (PRAC), per row in a separate subarray (Chronus) and per subarray in SRAM (SALT).

### Limits of the evidence

The 3x to 78x range is analytical. The paper doesn't demonstrate the Ripple Attack on hardware, and E is taken from earlier studies since DDR5 distance data is lacking. Its experimental support for distant bit flips is indirect: earlier LPDDR4 results up to distance 6 and [ColumnDisturb](yuksel-2025-columndisturb.md), which is a different mechanism. The model also leaves out the disturbance caused by the victim refreshes themselves.

The security argument assumes that subarrays are isolated from each other. ColumnDisturb crosses subarray boundaries, so Appendix A adds an extension that also increments the counters of the two neighbouring subarrays.

The slowdowns come from memsim, a different simulator from the Ramulator2 trees used by WMB, QPRAC and Chronus. Do not place them beside those papers' overheads as if the baselines matched. The worst-case slowdowns (59% at a threshold of 500) are calculated, not simulated.

Source check (2026-12-26): Sections II to VII, Tables IV, V and IX, Appendix A and the artifact appendix of the author PDF, through extracted text. Equations and figures were not checked against the page images. Full reading remains unrecorded.

### Open questions

- SALT and SALT-C still raise ABO when activity crosses a threshold. Does the timing channel described by WMB survive, and at which resolution, when the counter covers a subarray instead of a row? No analysis of timing channels was found in the paper. This question is a hypothesis of this note and is `NOT_TESTED`.
- SALT-C skips most alerts in benign workloads. How often can an attacker still force one on purpose?
- Which measured distance profile would settle the choice of E for a DDR5 chip?

### Artifact

The [Zenodo record](https://zenodo.org/records/17869821) holds one archive of 4.6 GB. The authors list g++ and Python 3 on macOS or Linux, and estimate about 15 hours on a laptop or 3 hours on a 64-core server to reproduce Figures 6a, 6b and 8. The artifact was not downloaded or run (`NOT_TESTED`).

### Connections

[ColumnDisturb](yuksel-2025-columndisturb.md) · [When Mitigations Backfire](woo-2025-when-mitigations-backfire.md) · [QPRAC](woo-2025-qprac.md) · [Chronus](canpolat-2025-chronus.md) · [PRAC on real hardware](kim-2025-prac-real-hardware.md)

[Direction catalogue](index.md) · [Seminar overview](../seminar/README.md) · [Seminar reading note](../seminar/papers/qureshi-2026-salt.md)
