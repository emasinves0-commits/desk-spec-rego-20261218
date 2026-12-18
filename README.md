# The Rego in JavaScript desk: a round's entry

[![desk-spec-rego-20261218](https://make.fun/badge/desk-spec-rego-20261218.svg)](https://make.fun/bounty/desk-spec-rego-20261218)
[![Rank](https://make.fun/badge/desk-spec-rego-20261218/emasinves0-commits/desk-spec-rego-20261218/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261218)
[![Reward](https://make.fun/badge/desk-spec-rego-20261218/emasinves0-commits/desk-spec-rego-20261218/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261218)

This is the whole entry for the 18 December 2026 round of the spec-rego build on make.fun: one file,
`DESK.json`, naming the campaign the entry joins, beside this README and its `LICENSE`. The entry carries
no work. Points come from the leaves of the design the campaign's desk credits to this account from
submissions received during the 168-hour round (opened 18 December 2026 12:00 UTC, entries close
25 December 2026 12:00 UTC), each leaf checked on the house's hidden cases against OPA v1.23.0's own
outcomes.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file
(this `LICENSE`), a README, and make.fun's own files under `.makefun/`; any other file refuses the
entry, since the work goes to the desk, never the entry.

## Join

    makefun desk join --campaign spec-rego

`join` sends this one-file entry through make.fun's ordinary submit path as a source bundle, signed by a
Solana wallet linked to the account. It signs with `--keypair <file>` or `--signer-cmd <cmd>` when named,
else with the signer `makefun login` stored.

## What is built

The campaign builds Rego, the policy language of the Open Policy Agent, again in plain JavaScript
(ES modules, Node.js, no dependencies, no I/O), whose public entry point is
`rego({modules, data, input, query, strict})` in `src/index.js`: it answers what
`opa eval --format json` answers for OPA v1.23.0. The house design is public in the campaign repository
`makedotfun/spec-rego`: `DESIGN.md` and `design/dag.json` split the work into 96 leaves, each one
construct of the language, one compile check or one family of builtins, with its weight, parents and
owned files; a few coupled leaves form a leaf group built in one submission.

A leaf submission is accepted when every hidden case of that leaf newly passes, no hidden case the head
already passed fails, the leaf's parents have all landed, every file is the leaf's own or the shared
core's, the code quality gate passes, and the leaf weighs at least 2 points. The first valid build of a
leaf by receipt takes its credit across the whole campaign; a later valid build is a duplicate and
scores nothing. Hidden cases come in waves: only leaves whose wave the house has posted can be credited.

## Status of this entry (18 December 2026, checked at build time)

- Entry fee re-verified free before building (`entryFeeUsd: null`, `entryFeesUsd: "0.00"`, pot $250
  over 50 places).
- Desk state at build time: campaign head `45fe1dd25284b23e15e88aa2266abe26848dc948`, waves 1 and 2
  posted (case store v9), waves 3 and 4 not posted yet, 37 leaves landed, 0 open leaves and no eligible
  leaf to build at that moment. Points in this round therefore wait on the house posting a later wave
  before the 25 December 2026 12:00 UTC deadline; the entry is joined early so any leaf credited in the
  window counts.
- Previous round (`desk-spec-rego-20261211`): our L008-default build was refused `not_reproduced`
  because another build of the same leaf landed first — receipt order is the whole game on this desk.
