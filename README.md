<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN RFP Core — README
-->

<div align="center">
  <img src="docs/assets/repo_header.png"
       alt="Opposing direction marks distinguish the edge field of a reversed-field pinch.">
</div>

# SCPN RFP Core

[![CI](https://github.com/anulum/scpn-rfp-core/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-rfp-core/actions/workflows/ci.yml)
[![CodeQL](https://github.com/anulum/scpn-rfp-core/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-rfp-core/actions/workflows/codeql.yml)
[![Pre-commit](https://github.com/anulum/scpn-rfp-core/actions/workflows/pre-commit.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-rfp-core/actions/workflows/pre-commit.yml)
[![Security audit](https://github.com/anulum/scpn-rfp-core/actions/workflows/security-audit.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-rfp-core/actions/workflows/security-audit.yml)
[![Docs](https://github.com/anulum/scpn-rfp-core/actions/workflows/docs.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-rfp-core/actions/workflows/docs.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/anulum/scpn-rfp-core/badge)](https://scorecard.dev/viewer/?uri=github.com/anulum/scpn-rfp-core)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24958916.svg)](https://doi.org/10.5281/zenodo.24958916)
[![License: AGPL-3.0-or-later](https://img.shields.io/badge/License-AGPL--3.0--or--later-blue.svg)](LICENSE)
[![Commercial license available](https://img.shields.io/badge/Commercial_license-available-success.svg)](mailto:protoscience@anulum.li?subject=SCPN%20RFP%20Core%20Commercial%20License)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)

Governed device-family repository for reversed-field pinch (RFP) fusion
systems within the SCPN Reactor Systems Research Group. This repository is
the designated owner of device-level truth for the `reversed_field_pinch`
configuration of the SCPN Phase Orchestrator reactor registry
(relaxed-current torus).

**Evidence maturity: `computational_prototype`** (per-capability; ADR 0002).
Five capabilities are implemented: the device configuration model —
validated parameter objects with documented consistency estimates,
canonical serialisation, and a data-only SPO registry pin
(evidence: `VALIDATION.md#device-configuration-model`); the
diagnostic and clock semantics model — synthetic channel and clock
declarations aligned fail-closed with the pinned SPO observability
catalogue (ADR 0003, evidence:
`VALIDATION.md#diagnostic-and-clock-semantics`); and the level-0 device
physics — the cylindrical Bessel-function relaxed state (force-free
parameter, axis field, the model's reversal parameter against the
declared one, reversal threshold and radius, edge-field comparison) and
its field and safety-factor profile evaluated on the validated
configuration through the pinned shared Bessel kernels of
`scpn-reactor-kernels`, with optional native kernels proven bit-exact
against the Python floor (ADR 0005 and ADR 0006, evidence:
`VALIDATION.md#level-0-device-physics`); the device 3D model — the
validated device geometry of the cylindrical periodic equivalent
tessellated into closed triangle meshes and exported as binary STL and
glTF 2.0 binary through the shared kernel library; and the device CAD
model — the same bodies as B-rep solids built through the library's `cad`
group, checked fail-closed against the analytic closed forms and exported
as a normalised deterministic STEP file (ADR 0007, evidence:
`VALIDATION.md#device-3d-model` and `VALIDATION.md#device-cad-model`,
consumer contract `docs/DEVICE_3D_MODEL_CONTRACT.md`). No parameter set or channel
describes any real machine or diagnostic; the claim inventory is empty
and verified by the domain validator.

## Scope

This repository owns, for the reversed-field pinch device family:

- the analytic device physics models: closed-form and 0-D models from the
  reversed-field-pinch literature evaluated on the validated configuration
  (no solver code, no FUSION seam); the Bessel kernels they use are the
  shared kernel library's, pinned here, not owned here;
- the device boundary: plant and experiment truth, pulse lifecycle, and
  configuration policy for toroidal devices confined by a relaxed,
  current-dominated state in which the plasma current generates most of the
  confining magnetic field and the edge toroidal field is reversed relative
  to the axis;
- diagnostic semantics (magnetics-heavy mode analysis, multiple-helicity
  versus quasi-single-helicity regime identification), reference frames,
  and clock identity declarations;
- actuator-response model boundaries and the declared safety envelope;
- the device-owned CONTROL adapter specification (observation, state, and
  actuator-capability schemas; replay fixtures contract; explicit
  no-direct-actuation semantics);
- the binding to the SCPN Phase Orchestrator reactor registry
  (version `1.0.0`, digest
  `786d9542ce76c56dd7748fa948b17efed6c073525e527ce90e6d5e29a2d00090`);
- the machine-readable domain manifest `reactor-domain.json` and the derived
  Studio portfolio descriptor (integration state `not_federated`).

## Explicit exclusions

- **Axisymmetric tokamaks** (safety factor above unity, externally
  dominated toroidal field): `SCPN-TOKAMAK-CORE`.
- **Stellarator, heliotron, and torsatron** systems: `SCPN-STELLARATOR-CORE`.
- **Spheromak** (simply connected, no toroidal-field circuit):
  `SCPN-SPHEROMAK-CORE`.
- **Self-magnetic pinches** (linear Z-pinch class): `SCPN-Z-PINCH-CORE`.
- **Solver mathematics and validation evidence**: `SCPN-FUSION-CORE` remains
  the canonical owner of shared solver surfaces until an exact surface
  passes the reactor family migration gate. No solver code exists in, or
  was copied into, this repository.
- **Typed signal semantics and comparability**: `SCPN-PHASE-ORCHESTRATOR`
  (review-only output; never actuation).
- **Control admission and action formation**: `SCPN-CONTROL` is the sole
  software authority that forms an admitted `ControlAction`.
- **Machine protection**: independent systems retain the final veto.
- **Portfolio presentation, identity, entitlement, and execution gating**:
  `SCPN-STUDIO`.

## Non-claims

This repository is not machine-ready, not safety-certified, and not
reactor-ready. It contains no implemented solver, no controller, no
experimental correlation, no dataset, and no published artefact; the
level-0 relaxed-state closed forms and their timing benchmark are
computational prototypes, not validated equilibrium or confinement
claims, and no parameter set describes or validates any real machine. Operating-regime choices (multiple helicity,
quasi-single helicity) and fuel-cycle choices are configuration facets, not
separate claims. No capability has reached any
evidence-maturity state beyond `computational_prototype`.

## Installation

The package needs Python 3.13 or later. It is installed from this
repository; it is not on PyPI yet.

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install "scpn-rfp-core @ git+https://github.com/anulum/scpn-rfp-core.git@v0.1.0"
```

The optional CAD back-end (B-rep geometry and STEP export) is the `cad`
extra; it also needs the host's OpenGL utility library (`libglu1-mesa` on
Debian and Ubuntu):

```bash
python -m pip install "scpn-rfp-core[cad] @ git+https://github.com/anulum/scpn-rfp-core.git@v0.1.0"
```

For an environment whose every download is checked against a hash, install
from a checkout of the release tag. The build back-end comes from its own
hash-locked set first, and both packages are then built without build
isolation, so pip fetches nothing unhashed:

```bash
git clone --branch v0.1.0 https://github.com/anulum/scpn-rfp-core.git
cd scpn-rfp-core
python -m pip install --require-hashes -r requirements-build.txt
python -m pip install --no-build-isolation --require-hashes -r requirements-kernels.txt
python -m pip install --no-build-isolation --no-deps .
```

## Quick start

Validate a synthetic reversed-field-pinch configuration and evaluate the
level-0 relaxed state of its Bessel-function model: the reversal
parameter the model gives for the declared pinch parameter, and the
radius at which the toroidal field reverses. The parameter set describes
no real machine; the registry pin is the one this repository binds to.

```python
from scpn_rfp_core import configuration_from_record
from scpn_rfp_core.physics import relaxed_state

record = {
    "identifier": "reversed_field_pinch",
    "geometry": {"major_radius_m": 2.0, "minor_radius_m": 0.5},
    "fields": {
        "reversal_parameter": -0.27,
        "pinch_parameter": 1.3,
        "average_toroidal_field_t": 0.25,
    },
    "limits": {"plasma_current_ma": 1.0, "flat_top_duration_s": 0.1},
    "registry": {
        "version": "1.0.0",
        "digest_sha256": "786d9542ce76c56dd7748fa948b17efed6c073525e527ce90e6d5e29a2d00090",
    },
}
configuration = configuration_from_record(record)
print(configuration.digest_sha256())
state = relaxed_state(configuration)
reversal = state.bfm_reversal_parameter
print(f"F {reversal:.2f}, reversal at r = {state.reversal_radius_m:.2f} m")
```

It prints the configuration digest, the model's reversal parameter and
the reversal radius:

```text
fe606b5e446bc9bcaf7a8884873e7709b86d34585cf0ce0ae2011b86c22f9198
F -0.27, reversal at r = 0.46 m
```

`tests/test_readme_quick_start.py` runs this example and compares its output
with the text above.

## Architecture

The five-surface boundary and the position of this repository in the SCPN
ecosystem are defined in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and
fixed by
[`docs/adr/0001-repository-boundary.md`](docs/adr/0001-repository-boundary.md).
The threat model is in [`docs/THREAT_MODEL.md`](docs/THREAT_MODEL.md); the
CONTROL adapter contract is in
[`docs/CONTROL_ADAPTER_SPECIFICATION.md`](docs/CONTROL_ADAPTER_SPECIFICATION.md).

## Validation

Every gate currently active in this repository is listed in
[`VALIDATION.md`](VALIDATION.md). The local sequence is:

```bash
make lint        # ruff check, ruff format --check, pydoclint
make typecheck   # mypy --strict and basedpyright
make test        # pytest with 100 % statement and branch coverage on src/ and tools/
make validate    # domain manifest, descriptor, inventory, and workflow checks
make links       # strict documentation site and its internal links
make changelog   # change fragments render
make rust        # format, lint and test the optional native kernels
make preflight   # the full fail-closed gate sequence
```

## Security

See [`SECURITY.md`](SECURITY.md) for the supported states and the private
reporting route (<protoscience@anulum.li>).

## Licensing

AGPL-3.0-or-later for the public repository, with a commercial licence
available (see [`NOTICE.md`](NOTICE.md)). Licence texts are under
[`LICENSES/`](LICENSES/); machine-readable licensing metadata follows
REUSE 3.x (`REUSE.toml`).

## Citation

Citation metadata is provided in [`CITATION.cff`](CITATION.cff). Every release
is archived on Zenodo under the concept DOI
[10.5281/zenodo.24958916](https://doi.org/10.5281/zenodo.24958916), which always
resolves to the latest version. The source archive of version 0.1.0 has the
version DOI [10.5281/zenodo.24958917](https://doi.org/10.5281/zenodo.24958917).

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/anulum_logo.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-10-19. Requests for permission: contact the
rightsholder through the contact listed in this repository.
