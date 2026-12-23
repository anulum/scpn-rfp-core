<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN RFP Core — documentation overview
-->

# SCPN RFP Core

Governed device-family repository for the reversed-field pinch
configuration within the SCPN Reactor Systems Research Group. Evidence
maturity computational_prototype: a validated device configuration model,
diagnostic and clock semantics aligned with the SCPN Phase Orchestrator
observability catalogue, level-0 device physics (the cylindrical
Bessel-function relaxed state and its field and safety-factor profile),
and tessellated and B-rep device models with STL, glTF and STEP exports.
All parameter sets are synthetic; no real machine is described, and the
claim inventory is empty.

## Documents

- [Architecture](ARCHITECTURE.md)
- [CONTROL adapter specification](CONTROL_ADAPTER_SPECIFICATION.md)
- [Device 3D model contract](DEVICE_3D_MODEL_CONTRACT.md)
- [Threat model](THREAT_MODEL.md)
- [Benchmarks](benchmarks.md)
- [ADR 0001 — Repository boundary and ownership](adr/0001-repository-boundary.md)
- [ADR 0002 — Device configuration model and evidence-maturity semantics](adr/0002-device-configuration-model.md)
- [ADR 0003 — Diagnostic and clock semantics aligned with the SPO catalogue](adr/0003-diagnostic-clock-semantics.md)
- [ADR 0004 — Signal inventories, frame transformations, and clock topology](adr/0004-signal-frame-clock-depth.md)
- [ADR 0005 — Level-0 device physics: the Bessel-function relaxed state with native parity](adr/0005-level0-device-physics.md)
- [ADR 0006 — Consume the shared numerics kernels: the library pin](adr/0006-shared-numerics-kernels.md)
- [ADR 0007 — Device 3D model and device CAD model of the cylindrical periodic equivalent on the shared kernels](adr/0007-device-3d-and-cad-models.md)

## Status

| Field | State |
| --- | --- |
| Evidence maturity | computational prototype |
| Capabilities | device configuration model, diagnostic clock semantics, level0 device physics, device 3d model, device cad model |
| Claims | none |
| Latest release | 0.1.0 |
| Archive of all releases | [10.5281/zenodo.24958916](https://doi.org/10.5281/zenodo.24958916) |

The source is at <https://github.com/anulum/scpn-rfp-core>.
Questions and private security reports go to <protoscience@anulum.li>.
