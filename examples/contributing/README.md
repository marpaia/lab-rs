# Contribute through one integration path

These examples are part of the workspace's tests. Run commands from the repository root. The broader [extension guide](../../docs/contributing/extensions.md) explains ownership, contracts, installation, and current limits.

## Describe science and the Method that realizes it

`scientific-package/src/science.lab` declares a `homogenize` action that consumes and returns the same physical material lineage. [`methods/homogenize.json`](scientific-package/methods/homogenize.json) is a `lab.method-catalog.v2` document whose Method task carries a `PipettingProgramV1` template: a 30 µL transfer followed by three 10 µL mixes on one fluid path. The volumes describe this example's preparation.

```sh
cargo run --locked -p lab-cli -- check examples/contributing/scientific-package
```

`lab check` validates the source interfaces, the Method graph, and the complete registry composed with the standard library. The package contains no inventory or instrument binding, so it stops before facility allocation. The project integration test compiles and refines the same package through its pipetting Method.

## Encode a pipetting algorithm in Rust

`pipetting-extension/src/lib.rs` expresses that same Method implementation using the public `ProcedureProgramBuildContext` and `PipettingBuilder`. It is a standalone crate with no access to compiler internals. The project integration test changes only the Method execution selector from `template` to `builder`, composes its registration, and compares the decoded programs and derived requirements. It also checks missing registration and an invalid volume unit.

```sh
cargo test --locked -p lab-project --test contributing
cargo test --locked -p lab-compiler --test pipetting_authoring
```

For a reusable algorithm, see `crates/lab-compiler/src/procedure/pipetting/dilution.rs`. Its input volume, material identity, and dilution settings are explicit; its caller owns recipe-specific preparation assumptions.

## Contribute a Hamilton liquid-class library

`hamilton-profile.toml` is a complete profile contribution selecting a versioned library and an explicit liquid category. Its curves are transcribed reference data for testing the integration. The profile's 17 µL/s aspiration speed is intentionally different so tests can prove the selected class reaches the output.

```sh
cargo test --locked -p lab-cli --test project_workflow \
  a_facility_can_lower_exact_requirements_through_several_assets
```

This compiles the existing Golden Gate package against STAR and ODTC assets, verifies the contributed library/classes in invocation manifests, and checks class digests in emitted STAR runs. Adapter unit tests additionally exercise strict per-material classification, transfer/mix propagation, and rejection of unclassified mixtures. Applying a real liquid-class contribution requires its own measured calibration and compatible labware geometry.

## Implement another adapter

`preview-adapter/src/lib.rs` is a complete minimal example with one Lab dependency, `lab-adapter-api`. It owns its profile validator, descriptor, feasibility check, and file lowerer. The conformance test supplies complete allocated assembly, transformation, and dilution tasks and checks that emitted programs and material bindings are preserved exactly.

The preview format is an inspection artifact with no hardware executor. A device adapter replaces the file emission with device-specific lowering, narrows feature declarations to what it implements, and tests those device semantics. Runtime support is optional and is registered separately alongside the same adapter registration.

To start a production crate, use `lab new adapter my-handler --driver my.handler`. To install native callbacks into the CLI, follow the application composition and rebuild instructions in the extension guide.
