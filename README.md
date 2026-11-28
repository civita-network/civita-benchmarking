# civita-benchmarking

Part of CIVITA, the Computational Infrastructure for Validation, Integration, Testing, and Assessment.

This repository hosts benchmark specifications and workflows for comparing versions of a computational framework, implementations of the same model, and different computational models.

## Benchmarks

- [BCK0001-1 — Unconfined compression with rigid platens and tied interfaces](benchmarks/BCK0001/README.md)

Each benchmark family has a directory under `benchmarks/` that holds its case definitions and documentation. Keep benchmark-specific implementations and comparisons with the benchmark they exercise.

## Computational model definitions

The [CIVITA computational database schema repository](https://github.com/civita-network/civita-computational-database-schema) owns computational model definitions and parameter schemas. A benchmark implementation should reference the authoritative model identifier and version, such as `CMM0001` version `1.0.0` for LDPM17, and document the solver revision and run-specific inputs beside the benchmark.

- [CIVITA website](https://civita.network)
- [CIVITA community discussions](https://github.com/civita-network/civita/discussions)

## License and Copyright

The original project overview in this README is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode). The central policy defines the terms for benchmark specifications and supporting software. Third-party material and scientific submissions retain their own terms. Copyright in original software contributions remains with the respective contributors or other applicable rights holders.

See the [CIVITA licensing policy](https://github.com/civita-network/civita/blob/main/LICENSING.md), [authors and attribution](https://github.com/civita-network/civita/blob/main/AUTHORS.md), and [contribution guidelines](https://github.com/civita-network/civita/blob/main/CONTRIBUTING.md).
