# Notations Observability

**Inspect which state or parameter directions a declared model can distinguish.**

[Run](#install-and-run) · [Operations](#implemented-operations) · [Limits](#limits) · [Research profile](#research-profile)

## Organization

**Notation Systems Inc** is the parent organization: a scientific computing and systems engineering company developing computational instruments, software and interactive environments for understanding and building physical and virtual systems.

The company's development direction connects measurement, state estimation and sensor fusion, scientific modelling, simulation and execution, from materials and machines to interactive worlds.

| Division | Focus |
| --- | --- |
| **Notations Gaming** | Games, graphics, world building, interactive environments and gameplay simulation. |
| **Notations Manufacturing** | Design, machinery integration, process development, fabrication and production systems. |
| **Notations Laboratories** | Research and experimental validation in scientific computing, measurement, physics and chemistry modelling, materials and simulation. |

**Repository role:** Observability Check contributes finite horizon linear observability and local parameter sensitivity diagnostics to **Notations Laboratories**. It supports decisions about what can be estimated or measured in future sensor fusion and cyberphysical systems; rank alone does not establish practical sensor adequacy.

## Instrument role

**Notation Systems — Frontier Tooling and Instrumentation for Digital Futures.** This instrument supplies finite-horizon linear observability and local sensitivity diagnostics. [Notations Systems Terminal](https://github.com/atomtrapping/Notations-Systems-Terminal) composes supported work without absorbing its mathematics.

The current repository is `Notations-Observability-Testbed`; OIT / `oit`, operation contracts and historical pins retain their identities. The firm's operational products and Notations Gaming' creative/IP work remain separate applications, not proof of physical validity. [Current organization](#organization).

| NET micro-tool | Identity and scope |
| --- | --- |
| User-facing name | **Observability** (historical display: Observability Check) |
| Proposed NET operation family | `diagnostics.observability` |
| Implementation repository | `Notations-Observability-Testbed` |
| Existing provider and import | Observability and Identifiability Testbed / OIT; `oit` |
| Existing APIs | `lti_observability`, `local_identifiability`, `rank_diagnostics` |
| Current boundary | Finite-horizon discrete-time linear observability and local parameter-sensitivity diagnostics |

`diagnostics.observability` is the agreed NET-facing target, **not a newly
registered command or a global identifiability certificate**. Use the existing
`oit` functions and examples below. Rank and conditioning depend on the supplied
model, coordinate scales, horizon, evaluation point and numerical tolerances.
A full-rank matrix alone does not establish practical sensor adequacy.

NET owns session composition and dispatch; this provider owns observability and
local information diagnostics. **SensorDesign** ranks supplied alternatives;
this tool does not choose or install sensors. Evidence, operation specifications,
execution attempts and verification records remain distinct. Imports, schemas,
historical pins and licence terms are unchanged.

[Notations Systems Terminal (CIW)](https://github.com/atomtrapping/Notations-Systems-Terminal) · [Stack placement and ownership](docs/STACK.md) · [Diagram atlas](https://github.com/atomtrapping/Notations-Systems-Terminal/blob/main/docs/DIAGRAMS.md) · [License](LICENSE)

A bounded scientific instrument for **finite-horizon linear observability** and
**local parameter sensitivity diagnostics**. Given a declared model or Jacobian,
it reports numerical rank, conditioning, numerical nullspaces and weak directions.
It does not estimate state, select sensors, admit evidence or actuate equipment.

The implemented foundation is a Python/NumPy library with analytical fixtures,
a runnable replay example and CI for Python 3.11 and 3.12. A full-rank result is
conditional on the supplied model, coordinate scales, horizon and tolerances; it
is not a claim that a physical plant is observable or globally identifiable.

```mermaid
flowchart TD
    M["Transition A, observation C, horizon H"] --> O["Build observability matrix O_H"]
    J["Local sensitivity J and noise R"] --> W["Validate R and whiten sensitivity"]
    O -->|"declared state scales"| S["Normalized SVD"]
    W --> S
    W --> F["Fisher information"]
    S --> D["Rank, conditioning, null and weak directions"]
```

Solid arrows show the two implemented numerical paths. Both diagnose supplied models in declared coordinates; neither path estimates a plant state or establishes global identifiability.

## Install and run

```sh
python -m pip install -e '.[dev]'
python -m pytest
python examples/replay.py
```

For the optional SET exchange adapter and its conformance example:

```sh
python -m pip install -e '.[dev,exchange]'
python examples/exchange.py
python -m pytest
```

This extra pins SET at commit `bd261a765281a95312f7c91a3857233476294c5b`.
The example uses synthetic evidence references and an all-zero revision claim
explicitly marked as unattested. Export conformance is neither independent
verification nor CIW execution/admission.

## Implemented operations

| API | Input | Output |
| --- | --- | --- |
| `lti_observability` | Discrete-time transition `A`, observation `C`, positive integer horizon, ordered state names, optional scales | `O_H = [C; CA; ...; CA^(H-1)]` and rank diagnostics |
| `local_identifiability` | Local sensitivity `J`, SPD measurement covariance `R`, ordered parameter names, optional scales | Whitened sensitivity, `J.T solve(R, J)` and local rank diagnostics |
| `rank_diagnostics` | Nonempty finite real matrix and declared tolerances | Singular values, rank, condition measures, right nullspace and weak retained directions |

```python
from oit import lti_observability, local_identifiability

observability = lti_observability(
    [[1, 1], [0, 1]], [[1, 0]], 2,
    state_names=("position_m", "velocity_m_per_s"),
    state_scales=[1.0, 1.0], rank_rtol=1e-12,
)
assert observability.diagnostics.rank == 2

parameters = local_identifiability(
    [[1, 2]], [[4]], parameter_names=("offset", "gain"), rank_rtol=1e-12,
)
assert parameters.diagnostics.rank == 1
```

Scales declare `x = diag(state_scales) z` or
`theta = diag(parameter_scales) z`. Omitting them is explicitly reported as
**raw model/parameter coordinates and units**. Singular values and conditioning
depend on those choices. Names declare ordering; they do not implement a unit
conversion system. See [the numerical contract](docs/NUMERICS.md).

## Position in the instrument system

GSIE can supply an estimation model for diagnosis. JSPT can supply evaluated
Jacobians. SET can compare diagnostics against controlled analytical fixtures.
EDSPT can consume the resulting observability and information diagnostics when
evaluating experimental candidates. These are integration boundaries, not
implemented model adapters. The optional `oit.exchange.export_result` adapter
exports explicitly mapped diagnostics through SET's existing
`notation.instrument.result-artifact.v1` contract. See [STACK_ROLE.md](STACK_ROLE.md).

Observation evidence, requested operation, individual execution, numerical result
and independent verification retain separate identities. A rank result does not
constitute verification or evidence admission. See [CONTRACT.md](CONTRACT.md).

**Notations Systems Terminal** is the workbench title. Existing NET / `net` /
`ciw` interfaces, session schemas and retained runtime pins remain unchanged.

## Research profile

**Question:** which distinctions does a declared observation model preserve, and how sensitive are those diagnostics to horizon, scaling and noise assumptions? The existing full-rank and rank-deficient fixtures are concrete starting points.

Proposed experiments compare rank/subspace behavior, conditioning, model perturbations and omitted measurements under fixed tolerances. They can test candidate representation reductions, but deleting state coordinates without retaining external coupling changes the problem. Local rank is not global nonlinear observability or a minimum-representation theorem.

Measure numerical agreement and refusal behavior before resource savings. Shared language wrappers are not independent implementations; CUDA, additional backends and automatic telemetry require separate development. [Historical research protocol](https://github.com/atomtrapping/Notations-Systems-Terminal/blob/b41b84922d4963a9206202029afd1e78b9451f9c/RESEARCH_PROGRAMME.md).

## Limits

- LTI, discrete-time, finite-horizon observability only; no nonlinear or unknown-input observability claim.
- Identifiability diagnostics are local and depend on the supplied evaluation point.
- The information matrix assumes a parameter-independent covariance and the supplied mean sensitivity; it is not a global identifiability certificate.
- No automatic differentiation, estimator, design optimizer, policy enforcement or operational control is included.
- Replay is deterministic in its declared operation; SVD direction signs and repeated-singular-value bases can differ across numerical libraries.

License: MPL-2.0. See [LICENSE](LICENSE). This documentation changes no numerical code, tests, dependencies or release status and reports no new runtime qualification.
