# Quantum Workflows wiki

**Quantum Workflows** is the scientific notebook, runner, curriculum and provenance layer of the hybrid quantum-centric supercomputing environment. It is not the user identity provider, Kubernetes/Slurm scheduler or Agent Control Plane.

**Audience:** first-time students, domain researchers, scientific software engineers, curriculum authors and advanced HPC/QPU users. **Source basis:** versioned development documentation (`dev`); check the linked commit for production claims. Distinguish committed runnable content from staged educational material and the multi-year proposed curriculum.

## Start here

| Goal | Guide |
|---|---|
| Install and run a first credential-free experiment | [Getting started](https://github.com/nyameko/quantum-workflows/wiki/Getting-started) |
| Find an education or specialization track | [Academy and learning paths](https://github.com/nyameko/quantum-workflows/wiki/Academy-and-learning-paths) |
| Run Bell, Ising, SQD and CPU smoke | [Reference experiments](https://github.com/nyameko/quantum-workflows/wiki/Reference-experiments) |
| Install notebooks on a standalone workstation or GPU PC | [Standalone notebooks and GPU](https://github.com/nyameko/quantum-workflows/wiki/Standalone-workstation-GPU-and-notebooks) |
| Use notebooks, Slurm, GPU or an authorised QPU | [Execution environments](https://github.com/nyameko/quantum-workflows/wiki/Execution-environments) |
| Interpret results and reproduce them | [Scientific provenance](https://github.com/nyameko/quantum-workflows/wiki/Scientific-provenance) |
| Inspect the code and develop new runners | [Developer guide](https://github.com/nyameko/quantum-workflows/wiki/Developer-guide) |
| Integrate with portal/ACP and PhotonicsLab | [Ecosystem integration](https://github.com/nyameko/quantum-workflows/wiki/Ecosystem-integration) |
| Resolve import/runtime/physics errors | [Troubleshooting](https://github.com/nyameko/quantum-workflows/wiki/Troubleshooting) |
| Understand sensitive data and remote costs | [Security and responsible science](https://github.com/nyameko/quantum-workflows/wiki/Security-and-responsible-science) |
| Contribute a validated notebook or benchmark | [Contributing](https://github.com/nyameko/quantum-workflows/wiki/Contributing) |

## Current scope

The repository contains `qw` reference runners for `cpu-smoke`, `hello` (Bell), `trotter` (four-qubit default transverse-field Ising) and `sqd` (N₂ sample-based diagonalization). It also contains an introductory quantum computing lab and three committed computational photonics notebooks (N01–N03). The extensive planned academy is **not** equivalent to a full implemented collection of notebooks.

See [README](https://github.com/nyameko/quantum-workflows/blob/main/README.md), [scientific architecture](https://github.com/nyameko/quantum-workflows/blob/main/docs/ARCHITECTURE.md), [quick start](https://github.com/nyameko/quantum-workflows/blob/main/docs/QUICK_START.md) and [academy roadmap](https://github.com/nyameko/quantum-workflows/blob/main/docs/MASTER-ACADEMY-AND-RESEARCH-TRACKS.md).

## Guide discovery and support

[Guide integration, issue routing and safe agent retrieval](https://github.com/nyameko/quantum-workflows/wiki/Guide-assistance) · [machine-readable page index](https://github.com/nyameko/quantum-workflows/blob/dev/docs/wiki/guide-index.json). Neither documentation nor its index grants resource permissions.


## Detailed scientific engineering

- [Slurm runner contract](https://github.com/nyameko/quantum-workflows/wiki/Slurm-runner-contract)
- [Quantum SDK and executor matrix](https://github.com/nyameko/quantum-workflows/wiki/Quantum-SDK-and-executor-matrix)
- [Research curriculum design](https://github.com/nyameko/quantum-workflows/wiki/Research-curriculum-design)
- [Science validation and benchmarks](https://github.com/nyameko/quantum-workflows/wiki/Science-validation-and-benchmarks)
- [Notebook environments and reproducibility](https://github.com/nyameko/quantum-workflows/wiki/Notebook-environments-and-reproducibility)
