# KFE-046: A Flowing-Lithium Vapor-Box Divertor with Molten-Salt In-Loop Tritium Extraction for a Compact Spherical-Tokamak Breeder

- **Paper:** [10.5281/zenodo.24546855](https://doi.org/10.5281/zenodo.24546855)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-ml](https://github.com/KronosFE/kronos-ml), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> The divertor of Hyperion, a compact negative-triangularity spherical-tokamak breeder. A compact spherical tokamak concentrates its exhaust power onto a divertor of only a few square metres and, in a nuclear device, onto a surface that must not become a tritium reservoir. A solid target erodes, thermally fatigues, and traps tritium; a flowing liquid-metal surface removes the first two failure modes by renewal, but the choice of metal is then set by tritium retention, because in a breeder the divertor is part of the fuel cycle. We formalise a flowing-lithium vapor-box divertor with molten-salt in-loop tritium extraction and demonstrate it on the Hyperion design point (I_p 9.66 MA, Q 3.076, P_fus 85.04 MW, negative triangularity delta -0.30, B_0 8.0 T, elongation kappa 2.0, major radius R_0 1.20 m, aspect ratio 2.5). The governing equations are given as a coupled system: the Hartmann-number magnetohydrodynamic drag on the film, the enthalpy- and evaporation-limited film heat balance, the two-point detachment model that sets the incident load, and the diffusion-trapping permeation problem whose Sieverts solubility ordering explains the retention ranking. Coupled FESTIM/TMAP permeation-retention modelling at 673 K ranks four candidates by steady tritium loss relative to pure lithium: lithium 1x, a Li62Sn38 eutectic 6,812x, lead-lithium 41,889x, and pure tin 4,760,504x, three to six orders of magnitude. Reduced thermofluid modelling gives a handled film heat flux of 2.8 / 4.9 / 6.7 MW/m2 at film velocities of 2 / 5 / 10 m/s, and in series with a stacked Super-X detached configuration the vapor-box surface caps the peak target load to about 0.16 MW/m2 (from a conventional attached 1370 MW/m2 through Super-X 171 MW/m2 and detachment at a required radiated fraction of about 0.94 below the 10 MW/m2 steady PFC limit). In-loop molten-salt extraction converts what would be a static 1.3 kg lithium tritium trap (37x the operating inventory) into a milligram-scale in-vessel inventory and a recovery stream. Vapour containment holds the escape fraction below 3e-3 (redeposition above 99.7%), permeation reaches steady state within minutes (lag 190 s at 600 K to 30 s at 800 K), and supporting levers include permeation-barrier coatings (Al2O3 about 1e3, Er2O3 about 3e2), a double-null split from 8.0 to 4.4 MW/m2, and the ELM-free negative-triangularity edge that removes a 1028 MW/m2 Type-I ELM transient. Flowing lithium therefore couples power handling and tritium inventory into one solution: the surface that best handles the power is also the surface that best controls the inventory. Two honest gates are carried openly: the retention multipliers are a single-temperature modelling result (the ordering is robust), and the flowing-lithium free-surface stability, vapour control and MHD pumping head require loop experiments in a prototypic field, with the full two-dimensional SOLPS-ITER confirmation at the full parallel load the next-fidelity step. Public baseline only: no financial, supply-chain, or intellectual-property content, and no net-electricity claim.

## What is in this repository

| Path | Contents |
|---|---|
| [`a-flowing-lithium-vapor-box-divertor-with-molten-salt-in-loop.pdf`](a-flowing-lithium-vapor-box-divertor-with-molten-salt-in-loop.pdf) | The paper, print-clean PDF |
| [`a-flowing-lithium-vapor-box-divertor-with-molten-salt-in-loop.html`](a-flowing-lithium-vapor-box-divertor-with-molten-salt-in-loop.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-046%20%E2%80%94%20flowing-lithium-vapor-box-divertor/a-flowing-lithium-vapor-box-divertor-with-molten-salt-in-loop.html)) |
| [`KFE-046_package/`](KFE-046_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-046_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-046_LICENSE-DATA`](KFE-046_package/KFE-046_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-046_package
sh KFE-046_verify.sh       # check every file against its SHA-256 checksum
sh KFE-046_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-046_REPRODUCE.md`](KFE-046_package/KFE-046_REPRODUCE.md).
Provenance and validation: [`KFE-046_PROVENANCE.md`](KFE-046_package/KFE-046_PROVENANCE.md).
Field definitions: [`KFE-046_DATA_DICTIONARY.md`](KFE-046_package/KFE-046_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *A Flowing-Lithium Vapor-Box Divertor with Molten-Salt In-Loop Tritium Extraction for a Compact Spherical-Tokamak Breeder*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24546855

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).
