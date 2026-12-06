# Governance

> **Status: RATIFIED.** This records how decisions are made in every getwyrd project:
> roles, the architecture board, and the decision and amendment processes. It was
> ratified for Wyrd on 17.06.2026 and is extended here, unchanged in substance, to all
> getwyrd projects. The founding maintainer, the sole maintainer during bootstrap,
> approved the extension under the amendment rule below. Further changes follow
> that process.

## Purpose

getwyrd's projects are open source. A small team builds them at first, and they depend on
outside contributors. This document makes explicit *who holds which responsibilities* and
*how decisions are made*, so that authority is stated rather than assumed.

## Scope: the organization and its projects

This document applies to **every repository in the getwyrd organization**. A project may
add a **project addendum**: a `GOVERNANCE.md` in its own repository that names the
project's binding decisions and the processes for them. For example, Wyrd uses ADRs,
specifications and enhancement proposals.

An addendum may add rules and set stricter thresholds. It may not lower a threshold or
remove a protection in this document. Where an addendum and this document disagree, this
document wins.

**Roles are held per project.** Each project has its own Associates, its own maintainers
and its own architecture board, all appointed under the rules below. A maintainer of one
project is not automatically a maintainer of another. One person can hold roles in
several projects.

## Roles

Participation is a ladder of four levels. You earn each level from the one below it.
Higher levels carry more authority and more responsibility. All of them rest on the same
basis: contributions under the project's license with DCO sign-off (see
[CONTRIBUTING.md](CONTRIBUTING.md)). The architecture board (further below) is **not** a
level on this ladder. The project's maintainers elect its members, who may come from
any level.

| Level | In one line | GitHub mapping |
|-------|-------------|----------------|
| **Contributor** | anyone who opens an issue or PR | — (any account) |
| **Associate** | a trusted contributor with triage rights, on the path to maintainer | repo **Triage** |
| **Maintainer** | reviews and **merges**, triages, elects the architecture board | the project's maintainers team, **Maintain** |
| **Founding maintainer** | the seed who bootstraps the project | org **Owner / Admin** |

### Contributor

Anyone who opens an issue or a pull request. Contributions are accepted under the
project's license and DCO sign-off. Everyone who takes part is held to the
[Code of Conduct](CODE_OF_CONDUCT.md). No special status is required, and most
participants never need more.

### Associate

A contributor recognised for sustained, good work and given **triage** rights:
labelling, assigning and shepherding issues and pull requests, and reviewing. Associates
have **no merge authority**. This is the step between Contributor and Maintainer: trusted
people help run the project before they hold the keys, and maintainers can see how a
future maintainer works.

- **How one becomes an Associate:** a maintainer of the project **nominates** them for
  a track record of good contributions, and a **second maintainer agrees**. Two
  maintainers are enough.
- **Inactivity:** an Associate is removed after **six months** without activity in the
  project. They may later return as **emeritus** (below).

### Maintainer

Maintainers review and **merge** contributions, triage, set day-to-day direction, and
**elect the project's architecture board** (below). **The project's existing maintainers
elect new maintainers**, normally from its Associates.

- **How one becomes a maintainer:** the existing maintainers elect them. A candidate
  needs a **proven track record as a Contributor or Associate in the project, spanning
  at least a year**. Election needs a **two-thirds majority of the existing
  maintainers**.
- **Day-to-day decision rule:** a maintainer decides **alone** on routine pull requests.
  Only changes that touch one of the project's binding decisions (as its addendum names
  them) go to the architecture board.
- **Inactivity:** a Maintainer is removed after **one year** without activity in the
  project. They may later return as **emeritus** (below).
- **Cadence:** each project's maintainers meet at least once a year, for the *"state of
  the solution"*, to review the project's direction.

### Founding maintainer

A rule that maintainers elect maintainers needs a first maintainer. **A project's founding
maintainer is the person who started it.** **Eduard Ralph is the founding maintainer of
the getwyrd organization and of every project in it so far.** Each project's maintainer
group grows from there by election.

The founding maintainer is a full Maintainer who also holds **bootstrap authority** until
the project's maintainer group and board exist: sole maintainer, sole elector and
**chair** of the first board. This authority is **transitional**. It ends once the board
is formed, and the board then elects its own chair. The founding maintainer holds **no
standing power** beyond it.

The founding maintainer can be elected board chair like any member, but does not hold
the chair automatically. The founding-maintainer role **ends after one year of
inactivity** in the project and is then **left empty**: nobody fills or inherits it. The
project continues under its maintainers and board.

### Emeritus

A former **Associate** or **Maintainer** of a project holds **emeritus** standing there,
whether they were removed for inactivity or stepped down. An emeritus can be **re-elected
to their former level without proving the track record again**. That is the year as
Contributor or Associate for a Maintainer, or the contribution record for an Associate.
The level's confirmation step still applies: a second maintainer's agreement for an
Associate, and a two-thirds maintainer vote for a Maintainer.

### Architecture board

Each project has an architecture board. It has the authority to **accept** and
**supersede** the project's binding decisions, as the project addendum names them. The
project's **maintainers elect** its members, who **may come from any level**: a board
seat reflects judgement on the architecture, not rank on the ladder.

- **Size:** **at least three** members.
- **Chair:** **elected by the board, unanimously**. During bootstrap the founding
  maintainer chairs (see below).
- **Decision rule:** the board accepts and supersedes binding decisions through the
  processes the project addendum describes. Ratification needs a **two-thirds majority**
  of the members, recorded as agreement on the pull request.
- **Bootstrap, with fewer than three members:** until the board has three members, the
  **chair (the founding maintainer) may make acceptance decisions**. These interim
  decisions are **provisional**, because acceptance is never one maintainer's act: the
  board reviews and confirms them once it is formed. A project addendum may say more
  about how this fits the project's own decision process.
- **Term:** elected members serve **two years** and may stand for re-election. The
  founding maintainer chairs *ex officio* during bootstrap, independent of these terms.
- **Election procedure:** a **majority of the project's maintainers** elects board
  members.

### Removal for cause

Separately from the inactivity rules above, anyone may be removed for **cause**, whether
or not they are active. Cause is a serious or sustained breach of the
[Code of Conduct](CODE_OF_CONDUCT.md), or acting against the project's interests.

- An **Associate** is removed by the agreement of **two maintainers** of the project.
- A **Maintainer** is removed by a **two-thirds vote of the project's other
  maintainers**.
- A **board member** is removed by a **two-thirds vote of the project's maintainers**.
  The empty seat is filled by the normal election.
- The **founding maintainer**, being a Maintainer, is removed under the Maintainer rule
  once the project has other maintainers. During bootstrap, with no other maintainer, the
  role can end only through inactivity.

This is the enforcement backstop the Code of Conduct refers to. It is deliberate and
documented, never summary.

## Decision-making

| Decision type | Process | Authority |
|---------------|---------|-----------|
| A project's binding decision (for example a Wyrd ADR, specification or enhancement proposal) | The process in the project addendum | The project's architecture board |
| Routine code change | Pull-request review | The project's maintainers |
| Changes to a project addendum | Pull request in that project | The project's maintainers, unanimously |
| Changes to *this* document | See below | Maintainers of every getwyrd project, unanimously |
| Removal for cause | *Removal for cause* (above) | Two maintainers (Associate); two-thirds (Maintainer, board) |

A **new feature** is never a routine change. It enters through the project's process for
binding decisions, and is therefore the **architecture board's** decision, not one
maintainer's merge.

A binding decision is accepted only when it has **no unresolved `[OPEN]` items**. Open
questions must be resolved, or deferred to a named follow-up, before ratification.

## Amending this document

Changes are made by pull request to
[getwyrd/.github](https://github.com/getwyrd/.github). They need the **approval of every
maintainer of every getwyrd project** (unanimous). During bootstrap, while the founding
maintainer is the only maintainer, the founding maintainer's approval is enough.

## Contact

Questions or concerns about governance, conduct or project policy:
**policy@getwyrd.dev**.
