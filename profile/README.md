# getwyrd

> **What is written, stays written.**

We build infrastructure where correctness is the main feature. That means storage
whose writes are atomic and checked under deterministic simulation, and tools that
let models suggest actions while deterministic checks and a human make the final call.

Website: [getwyrd.dev](https://getwyrd.dev)

## Projects

| Project | What it is | Status |
| --- | --- | --- |
| [**wyrd**](https://github.com/getwyrd/wyrd) | Distributed file storage with atomic writes. It scales from one binary to a multi-region fleet. Rust, Apache-2.0. | Early: single-process slice works; not yet deployable |
| [**nl-shell**](https://github.com/getwyrd/nl-shell) | A natural-language shell for Ubuntu 26.04. A small local model proposes commands, a deterministic policy gate checks them, and you confirm anything that changes the system. No cloud, no telemetry. | Early development |
| [**bashwalker**](https://github.com/getwyrd/bashwalker) | Takes a bash command line and returns proven facts about each simple command. It is a fail-closed tree-sitter-bash walker, extracted from nl-shell. | 0.1.5 on PyPI |

## How we work: the PDCA quality cycle

Contributions to our projects go through a **Plan · Do · Check · Act** cycle.
A deterministic driver controls each step. Models write the brief, the patch and an
advisory review. A human signs off before anything is published, and only humans
mark a pull request ready or merge it.

| Cycle instance | Drives |
| --- | --- |
| [nl-shell-pdca](https://github.com/getwyrd/nl-shell-pdca) | Contributions to nl-shell |
| [wyrd-pdca](https://github.com/getwyrd/wyrd-pdca) | Wyrd, wrapping its `cargo xtask` gates |

## Upstream work

We also contribute to [TiKV](https://github.com/tikv). Our
[client-rust](https://github.com/getwyrd/client-rust) fork carries pull requests sent
to `tikv/client-rust`, and [client-rust-test](https://github.com/getwyrd/client-rust-test)
is the harness that tests them.

## Contributing

All our public repositories share one [contributing guide](https://github.com/getwyrd/.github/blob/main/CONTRIBUTING.md).
In short: open an issue first, and link it from your pull request.
