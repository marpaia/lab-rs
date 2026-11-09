<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/wordmark-dark.svg">
    <img alt="Lab" src="docs/assets/brand/wordmark-light.svg" width="236">
  </picture>
</p>

<p align="center">
  <em>The Lab programming language. Describe an experiment once, check it, and produce the documents and device programs that carry it out.</em>
</p>

Lab is a programming language for biological engineering. A program states the biological result a laboratory wants, the constraints that must hold, and the evidence needed to accept it. The compiler checks that description and produces a clear document for someone to read, share, and use at the bench. Where automation is useful, it can also prepare supported work for available equipment.

This repository is the Lab toolchain: the language frontend, the compiler and its intermediate representation, facility planning, instrument adapters, the reviewed-plan runtime, the `lab` command line, and editor support.

## Designs are SBOL

SBOL is the vocabulary designs are written and exchanged in. Roles carry ontology terms, so a design can arrive from a registry and leave for one, and a design written in SBOL becomes the same checked declaration a design written in Lab becomes. The language adds what the standard has no vocabulary for: artifact provenance, the acceptance claims a build is judged on, and the durable workflows that carry it out.

## Vision

Lab is working toward a world in which laboratory work is portable, inspectable, and reliable across manual benches, automation, and cloud labs.

Today, protocols commonly entangle scientific intent with site-specific procedures. Lab separates them. A program describes biological designs, physical materials, workflows, and acceptance criteria. The compiler checks their relationships; document generation presents the work clearly to a human reader. Facility planning and automation optionally specialize that description against the capabilities, policies, inventory, and hardware of a selected laboratory.

One biological program should be adaptable to many valid execution environments without erasing what the scientist meant.

## Approach

Lab treats protocol checking, document generation, and automation as related uses of one scientific description:

- the type system models biological artifacts, physical materials, durable effects, and evidence;
- the frontend lowers source to one checked module, which is the portable boundary nothing downstream reaches behind;
- **LAIR**, the Lab Automation Intermediate Representation, preserves meaning as programs are progressively lowered from portable intent to method-selected procedures and facility-bound device operations;
- the compiler checks types, action contracts, and material ownership while keeping specialization decisions inspectable;
- document generation separates content from typography; facility builds produce typeset operator documents and manual run sheets as editable Typst sources and PDFs;
- a reviewed runtime validates frozen facility plans, narrates them in dry-run, executes them in simulation or supported live modes, resumes from a plan-bound ledger, and writes resulting inventory provenance.

Modeling these ideas in a type system, rather than in a library's conventions, lets the toolchain reason about concerns that ordinary APIs tend to hide: sample identity and custody, consumable materials, non-repeatable actions, probabilistic results, and evidence-backed acceptance.

## Status

Lab is an early prototype. The toolchain parses and checks representative biological designs and workflows, emits typed portable module IR, verifies action contracts and affine material flow, refines scientific intent into canonical Procedures, selects Methods and exact facility resources together, and applies the result to verifier-valid Allocated LAIR. Concrete adapters project immutable invocations and schedules into reviewed device and operator documents, while the runtime validates and replays the frozen facility plan.

The language, LAIR, facility model, adapters, and runtime are still evolving. Dry-run and simulation exercise reviewed plans without hardware, and live executors exist only for explicitly supported run formats. Generated instructions and live execution paths require facility-specific review, calibration, and qualification before physical or biological work; software equivalence is not hardware qualification. General reactive workflow execution and broader device coverage remain unfinished.

## Related projects

[Lab Compiler](https://github.com/MyersResearchGroup/LabCompiler) is a separate Python package, installed with `pip install lab-compiler`, for describing liquid-handling protocols in ordinary Python and compiling them to printable worksheets and robot programs. It shares no code with this repository; the two meet, if at all, through versioned documents.

## Explore

- [Documentation](docs/README.md)
- [Language design](docs/language/README.md)
- [Contribution boundaries](docs/contributing/extensions.md): scientific packages, Methods, profiles, and adapters
- [Golden Gate example](examples/golden-gate/README.md)
- [Golden Gate, extended](examples/golden-gate-extended/README.md): the same laboratory with most of the language in it
- [LAIR internals](crates/lab-compiler/README.md)
- [Facility planning internals](crates/lab-facility/README.md)
- [Adapter implementation internals](crates/lab-adapters/README.md)
