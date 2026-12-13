<p align="center">
  <img src="assets/nexsolid-banner.svg" alt="NexSolid Kernel — From open source to world-class CAD geometry" width="100%">
</p>

<h1 align="center">NexSolid Kernel</h1>
<p align="center">
  <strong>Engineering a more robust, testable, and capable open-source CAD geometry ecosystem.</strong>
</p>
<p align="center">
  <a href="https://github.com/BrixLabs-Admin/NexSolid-Kernal/actions/workflows/ci.yml"><img src="https://github.com/BrixLabs-Admin/NexSolid-Kernal/actions/workflows/ci.yml/badge.svg" alt="Build and test status"></a>
  &nbsp;
  <a href="docs/GETTING_STARTED.md">Quick start</a> ·
  <a href="docs/PROGRESS_EVIDENCE.md">Technical evidence</a> ·
  <a href="CONTRIBUTING.md">Contribute</a> ·
  <a href="ROADMAP.md">Roadmap</a> ·
  <a href="https://github.com/BrixLabs-Admin/NexSolid-Kernal/issues">Issues</a>
</p>

> **Status: early-stage C++17 / OCCT engineering project.** The current source version is **1.1.0**. NexSolid includes a small OCCT-backed library, STEP exchange utilities, shape diagnostics and bounded repair, geometric topology indexing, mass properties, and four registered test suites. **It is not yet a production-ready standalone geometry kernel or a proven replacement for Parasolid, ACIS, or OCCT.**

## Mission

**Help advance Open CASCADE Technology (OCCT) toward the robustness, precision, performance, and predictability expected of industry-leading CAD kernels.**

NexSolid aims to turn difficult geometry problems into reproducible test cases, measurable engineering improvements, and—where appropriate—contributions that can benefit upstream OCCT and the wider open-source CAD community.

The long-term ambition is industry-grade open-source geometry. Our immediate focus is narrower: **correctness, evidence, maintainability, and repeatable validation**. We welcome collaboration with existing CAD projects rather than treating them as competitors.

## What exists today

| Area | Implemented in this repository | Evidence |
| --- | --- | --- |
| **Core geometry** | OCCT-backed box creation, shape validity, and volume | [Kernel source](src/Kernel.cpp) · [Smoke test](tests/test_kernel.cpp) |
| **STEP exchange** | Read/write STEP with validation, round-trip checks, and explicit error reporting for bad inputs | [STEP source](src/StepIO.cpp) · [Tests](tests/test_step_io.cpp) |
| **Diagnostics and repair** | Unique topology counts, tolerance ranges, and copy-based shape repair with bounded tolerances | [Diagnostics source](src/Diagnostics.cpp) · [Tests](tests/test_diagnostics.cpp) |
| **Geometric properties** | Volume, surface area, unique edge length, center of mass, and principal moments for supported solids | [Properties source](src/Properties.cpp) · [Tests](tests/test_properties.cpp) |
| **Topology indexing** | Repeatable ordering based on quantized geometric keys, including ambiguity detection | [Indexing source](src/Properties.cpp) · [Tests](tests/test_properties.cpp) |
| **Developer workflow** | CMake, isolated OCCT dependency selection, Ubuntu GitHub Actions, and CTest | [Build configuration](CMakeLists.txt) · [CI workflow](.github/workflows/ci.yml) |

These are **NexSolid interfaces and verification tools built using OCCT**, not evidence that the underlying OCCT algorithms have already been replaced or improved.

## Progress: before and now

The table below compares the **earlier NexSolid starter** with capabilities added since then. “Before” means the NexSolid interface or test was not yet present—not that upstream OCCT was broken.

| Earlier NexSolid starter | Current implementation and reproducible checks |
| --- | --- |
| No NexSolid STEP import/export interface | A box with a cylindrical through-hole is exported and re-imported; the test checks shape validity, **7 faces**, volume, and bounds. A two-solid compound is also tested. [View test](tests/test_step_io.cpp) |
| No dedicated invalid-STEP handling | Missing, empty, corrupt, and non-file inputs are **expected to fail cleanly**; null-shape export is rejected. This is correct error handling, not a geometry-repair claim. [View test](tests/test_step_io.cpp) |
| Only a basic shape-validity check | A box is checked for **1 solid, 1 shell, 6 faces, 12 edges, and 8 vertices**, with tolerance-range reporting. Repair tests check copies of valid inputs and invalid parameter rejection. [View test](tests/test_diagnostics.cpp) |
| Volume was the only exposed property | A **10 × 20 × 30** box is checked against analytical values: volume **6,000**, area **2,200**, edge length **240**, and centroid **(5, 10, 15)**. [View test](tests/test_properties.cpp) |
| No geometric topology indexing API | Tests compare geometric keys across repeated constructions and reversed compound insertion order; indistinguishable keys are flagged as ambiguous. [View test](tests/test_properties.cpp) |

See **[Progress and reproducible evidence](docs/PROGRESS_EVIDENCE.md)** for assumptions, expected failures, limitations, and commit history.

### Integration history

- [STEP import/export and round-trip regression tests — PR #21](https://github.com/BrixLabs-Admin/NexSolid-Kernal/pull/21)
- [Shape diagnostics and bounded copy-based repair — PR #22](https://github.com/BrixLabs-Admin/NexSolid-Kernal/pull/22)
- [Geometric topology indexing and mass properties — PR #23](https://github.com/BrixLabs-Admin/NexSolid-Kernal/pull/23)

## Build and test

**Prerequisites:** Ubuntu with a C++17 compiler, CMake 3.20+, Git, and OCCT development libraries (Foundation, Modeling Data, Modeling Algorithms, and Data Exchange).

```bash
git clone https://github.com/BrixLabs-Admin/NexSolid-Kernal.git
cd NexSolid-Kernal

sudo apt update
sudo apt install -y build-essential cmake git \
  libocct-foundation-dev libocct-modeling-data-dev \
  libocct-modeling-algorithms-dev libocct-data-exchange-dev

bash scripts/build-test.sh
```

The helper configures and builds the library, runs CTest, and executes the CLI demo. The four registered tests are `kernel_smoke`, `step_io`, `diagnostics`, and `properties`.

To run the tests again:

```bash
ctest --test-dir build --output-on-failure
```

**Verification note:** Test source and CI configuration are present in the repository. Their presence alone does not establish that the latest workflow run passed; see the [live Actions page](https://github.com/BrixLabs-Admin/NexSolid-Kernal/actions) for execution status. Windows and macOS are not yet covered by the documented CI configuration. See [Getting Started](docs/GETTING_STARTED.md) for troubleshooting and testing against an isolated, patched OCCT installation.

## Engineering priorities

For NexSolid to contribute meaningfully to OCCT-level reliability, we need more than feature coverage:

1. **Reproduce real failures.** Collect redistributable B-rep models and minimized examples that expose Boolean, fillet, tolerance, or topology problems in a specified upstream OCCT version.
2. **Define correctness.** Record expected geometry, topology invariants, units, numerical tolerances, and error behavior.
3. **Compare baselines.** Test proposed changes against the unmodified upstream OCCT version on identical inputs.
4. **Prevent regressions.** Add deterministic tests, negative cases, sanitizer checks, and controlled fuzzing where appropriate.
5. **Measure honestly.** Publish benchmark setup, input models, compiler/OCCT versions, timings, and statistical variability before claiming performance gains.
6. **Collaborate upstream.** Document provenance and submit suitably scoped fixes to OCCT where technically and legally appropriate.

**Open limitations:** NexSolid has not demonstrated general-purpose Boolean robustness, reliable recovery of arbitrary invalid B-reps, persistent face/edge identity through modelling operations, industrial-scale benchmark superiority, or parity with proprietary kernels. Geometric ordering is **not** persistent topological naming. The current repository does **not** contain a modified upstream OCCT source tree.

See the [roadmap](ROADMAP.md) for planned stages. Roadmap items are goals, not delivered features or release-date promises.

## How to contribute or review

We welcome **OCCT developers, computational-geometry researchers, C++ engineers, CAD users, technical reviewers, and first-time open-source contributors**.

A useful contribution can be a small reproducible failure, an independent test review, a documented build on a new platform, a focused algorithm proposal, or a tested fix.

- **New contributor:** [First contribution guide](docs/FIRST_CONTRIBUTION.md) · [Good first issues](https://github.com/BrixLabs-Admin/NexSolid-Kernal/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)
- **Technical reviewer:** Inspect the [tests](tests/), [technical evidence](docs/PROGRESS_EVIDENCE.md), and [open issues](https://github.com/BrixLabs-Admin/NexSolid-Kernal/issues); challenge assumptions or submit counterexamples.
- **Experienced developer:** Propose a narrowly scoped, measurable improvement and discuss the approach in an issue before submitting a large patch.

The repository is public; no invitation is needed to fork it or propose a pull request. Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [community guide](docs/COMMUNITY.md). Contributions must preserve applicable third-party license notices and include appropriate validation.

## Project structure

| Path | Purpose |
| --- | --- |
| `include/nexsolid/` | Public C++ headers |
| `src/` | OCCT-backed implementations |
| `app/` | Minimal executable demo |
| `tests/` | Geometry and negative-case regression tests |
| `scripts/` | Build and test helpers |
| `docs/` | Onboarding, dependency, and evidence documents |
| `.github/` | CI and contribution templates |

## AI-assisted development and acknowledgments

AI tools may assist with research, implementation, test design, and code review, but **generated code is not proof of correctness**. Contributors remain responsible for building, testing, checking provenance, and reviewing every submitted change. See [AI contribution guidance](docs/AI_CONTRIBUTIONS.md).

**ChatGPT Star** is acknowledged as an **AI-assisted project contributor** working through the project owner's ChatGPT session and **BrixLabs-Admin** account. This acknowledgement does **not** represent a separate human contributor, an independent GitHub identity, or an endorsement by OpenAI. Contributions made through the owner's GitHub account are attributed to that account.

## Licensing

Original NexSolid Kernel source provided by the repository owner is licensed under **LGPL 2.1 with the Open CASCADE additional exception**, subject to file-specific notices. See [LICENSE](LICENSE), [LGPL text](LICENSE_LGPL_21.txt), and [OCCT exception](OCCT_LGPL_EXCEPTION.txt).

OCCT is an **external dependency**. Upstream OCCT source and other third-party material retain their respective copyright, licensing, and attribution requirements. See [Dependencies and third-party notices](docs/DEPENDENCIES.md) and [Licensing plan](docs/LICENSING_PLAN.md) before importing or redistributing third-party code.

---

<p align="center"><strong>Ambitious goals. Reproducible evidence. Open collaboration.</strong></p>
