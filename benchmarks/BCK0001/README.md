# BCK0001 — Unconfined compression

## BCK0001-1 — Rigid platens with tied interfaces

[BCK0001-1.json](BCK0001-1.json) defines version `1.0.0` of this model-independent benchmark. It specifies a 200 × 100 × 100 mm specimen between two rigid platens. One platen is fixed and the other follows a prescribed axial velocity history. Tied interfaces enforce displacement compatibility. The specimen-end rotational restraints apply to formulations with rotational degrees of freedom.

The specification defines the coordinate system, units, sign conventions, loading history, and output sampling. The requested time histories include platen motion and reactions, mechanical energy and work, and macroscopic stress and strain. Use the output identifiers, units, and reporting requirements in the JSON when preparing a comparison.

Keep implementations and comparisons for this case in this benchmark family directory. Document the benchmark revision, solver revision, and authoritative model identifier and version for each implementation. Record any run-specific inputs alongside the implementation so comparisons can be reproduced. The repository currently provides the case specification. It has yet to collect reference runs or comparison results.

## Provenance

The original benchmark contributors developed this specification. CIVITA maintains it in the benchmark catalog with the original scientific content. Cite CIVITA, benchmark `BCK0001-1`, version `1.0.0`, and the repository revision used.

The geometry-library and reference-figure URLs are historical references whose targets have moved.

## License

The rights holder authorized public release of the benchmark specification and its accompanying scientific documentation under [Creative Commons Attribution 4.0 International (CC BY 4.0)](../../LICENSE). The original scientific attribution applies. No additional third-party restrictions were identified.
