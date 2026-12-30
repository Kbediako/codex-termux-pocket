# keyring 3.6.3

This is the library from [keyring 3.6.3](https://crates.io/crates/keyring/3.6.3)
at upstream commit `315cbdf6c6a9153d8c9f88b56568f29862d3e39d`.
The published crate has SHA-256
`eebcc3aff044e5944a8fbaf69eb277d11986064cba30c468730e8b9909fb551c`.
Both upstream licenses are included.

The published manifest requires zbus 4 through both keyring and secret-service.
[RUSTSEC-2026-0724](https://rustsec.org/advisories/RUSTSEC-2026-0724.html)
has no fix in that series. Use zbus 5.19.2 and secret-service 5.2.0 together
so the existing credential stores and their lookup rules stay intact.

The import contains the production Rust sources formatted for this workspace.
It omits upstream examples, standalone tests and trailing test modules that
exercise real host credential stores. The library manifest is based on
`Cargo.toml.orig` with the dependency changes above, a matching Rust minimum
and the workspace's Rust edition and packaging settings. The Bazel target uses the same platform
features as the Cargo consumers.

Remove this copy when the workspace can use a published keyring with the same
storage behavior and a patched D-Bus stack. Recheck the locked graph for
older zbus versions and test retrieval of existing credentials.
