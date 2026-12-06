# getwyrd

> **What is written, stays written.**

## Own your stack

getwyrd builds a **sovereign infrastructure stack**: identity, storage and the
transactional layer beneath them, all open source, self-hostable, and owned outright by
whoever runs it.

No vendor holds the keys, no service you can't run yourself sits on the critical path,
and no license can be pulled out from under you.

We hold ourselves to three rules:

1. **Sovereignty first.** Every part runs on your own hardware, from one binary on a laptop
   to a multi-region fleet. A sovereign system is only as sovereign as its weakest
   dependency, so we judge dependencies by their license and their control, not only by
   their technical merit.
2. **Pluggable at every seam.** Coordination, metadata, chunk storage, deployment and
   telemetry each sit behind narrow interfaces. Any part can be replaced, including ours.
3. **Correctness is the feature.** Infrastructure you depend on has to be provably right.
   We write specifications, publish our decisions, and test under deterministic simulation,
   so every bug reproduces from a seed.

## The stack

| Layer | Project | Role | Status |
| --- | --- | --- | --- |
| Identity | **Vord** | A scaled identity system | Planning |
| Storage | [**Wyrd**](https://github.com/getwyrd/wyrd) | Distributed file storage. Every write commits as one indivisible act. Rust, Apache-2.0. | Building; not yet deployable |
| Substrate | **Brunn** | A strictly serializable, transactional key-value store. Its transaction protocol is a published, conformance-tested specification. | Planning |

Read the architecture, decisions and governance at [getwyrd.dev](https://getwyrd.dev).

## Tools we build along the way

Sovereignty applies to tooling too: local, open, and with a human in control.

- [**nl-shell**](https://github.com/getwyrd/nl-shell) is a natural-language shell for
  Ubuntu 26.04. A local model proposes commands, a deterministic policy gate checks them,
  and you confirm anything that changes the system. It needs no cloud, no API keys and
  no telemetry.
- [**bashwalker**](https://github.com/getwyrd/bashwalker) takes a bash command line and
  returns proven facts about each simple command. It fails closed. Extracted from
  nl-shell; [on PyPI](https://pypi.org/project/bashwalker/).
- **PDCA quality cycles** ([nl-shell-pdca](https://github.com/getwyrd/nl-shell-pdca),
  [wyrd-pdca](https://github.com/getwyrd/wyrd-pdca)) drive contributions with a
  deterministic Plan · Do · Check · Act driver. Models draft the work, and a human signs
  off before anything is published or merged.

## Upstream

We build on open foundations, so we contribute back to them. Our
[client-rust](https://github.com/getwyrd/client-rust) fork carries pull requests sent to
[TiKV](https://github.com/tikv)'s `client-rust`, tested by
[client-rust-test](https://github.com/getwyrd/client-rust-test).

## Join in

Contributions are welcome under one shared
[contributing guide](https://github.com/getwyrd/.github/blob/main/CONTRIBUTING.md):
open an issue first, then link it from your pull request.

Every getwyrd project follows the same [governance](https://github.com/getwyrd/.github/blob/main/GOVERNANCE.md)
and [Code of Conduct](https://github.com/getwyrd/.github/blob/main/CODE_OF_CONDUCT.md).
Each project has its own maintainers and architecture board, and a project can add its
own rules in a governance addendum. Questions about governance or conduct go to
**policy@getwyrd.dev**.
