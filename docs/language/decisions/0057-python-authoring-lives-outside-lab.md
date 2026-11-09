# 0057: Python authoring lives outside Lab

## Status

Accepted. Supersedes [0041](0041-typed-sbol-authoring-separates-design-from-provenance.md).

## Context

Lab's language, compiler, LAIR, package model, SBOLInventory facility graph, instrument adapters, reviewed run documents, and execution path are one stack with one checked-module boundary. A Python object model that rendered Lab source text and handed it to that stack through a native extension was a second frontend with its own release channel, its own test and type-checking gates, a generated mirror of every checked package interface, and a source map so that diagnostics about generated text could be reported against the Python a reader wrote.

Hosting that frontend here made the toolchain's boundaries appear contingent on a host language, doubled the build and documentation surface, and tied the repository to a Python distribution name and website that describe a different product.

## Decision

Lab is the language, and this repository is its toolchain. Lab source and SBOL documents are the ways a design enters the compiler; a checked module is the portable boundary; LAIR, facility planning, adapters, and the runtime consume only that.

Python protocol authoring is a separate project, [Lab Compiler](https://github.com/MyersResearchGroup/LabCompiler), with its own model, its own PyPI distribution, and its own documentation at lab-compiler.org. This repository hosts no Python package, no native extension module, no generated host-language bindings, and no Python release workflow. Scripts that verify emitted Opentrons protocols with the vendor's own simulator are output verification, not a frontend, and remain.

Lab's vocabulary identifiers live under `https://lab-lang.org/ns/`. The language's website is lab-lang.org.

## Consequences

The workspace and CLI stay centered on compiling and operating laboratory workflows written in Lab. Method authoring happens in Lab packages as `lab.method-catalog.v2` documents or in Rust through the builder API; a Lab-native authoring surface for Procedure templates is the direction consistent with [0018](0018-standard-modules-written-in-lab.md) and [0022](0022-fixed-grammar-open-vocabulary.md).

Any future integration with a Python project begins from a versioned document that this repository already defines, such as a Method catalog, adapter invocations, or a reviewed plan, rather than from shared internal modules. The in-memory analysis and planning entry points of `lab-project` remain the embedding boundary for any program that does not come from package files.
