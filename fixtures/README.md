# Fixtures

Each directory here is one case: three input documents and the result the tool
must give for them. The test `crates/signerreach-cli/tests/fixtures.rs` runs
every directory through the real `signerreach` binary.

## Layout

| File | Content |
|---|---|
| `snapshot.json` | The account, as `signerreach.snapshot/1` |
| `plan.json` | The proposed transactions, as `signerreach.plan/1` |
| `availability.json` | Which signers are available, as `signerreach.availability/1` |
| `expected.json` | What the tool must produce (below) |
| `after.json` | Optional replay-only follow-up attempts, consumed by `tools/replay` only |

Directory names are the lower-case fixture id followed by a short description,
for example `fx-05b-two-changes-in-two-transactions`.

## `expected.json`

| Field | Meaning |
|---|---|
| `id` | The fixture id, such as `FX-05b`. Unique. |
| `summary` | One sentence on what the case shows. |
| `source` | `chain` or `synthetic` (below). |
| `evidence_cases` | For `chain` only: the case ids in `docs/evidence/testnet-2026-10-13/README.md` that back this fixture. |
| `verdict` | `SAFE WITHIN SCOPE`, `UNSAFE` or `INCONCLUSIVE`. |
| `exit_code` | 0, 1 or 2, matching the verdict. |
| `codes` | The diagnostic codes expected, without repeats. For rejected input these are the codes of the input problems. |
| `transactions` | The result of each transaction in order (`accepted`, `rejected`, `failed_to_apply`, `undecided`, `not_evaluated`). Empty when there are no transactions or the input was rejected. |

## Two kinds of fixture

- **`chain`**: the outcome was observed on a real network. Each one names the
  Testnet cases that back it, and the test checks that those cases appear in the
  evidence table. The observed parts (the `transactions` results and the
  `verdict`) must never be changed to match the tool; if the tool disagrees with
  them, the tool is wrong or the evidence needs repeating. The `codes` are not
  observations: they follow from the rules in `docs/SPEC.md` applied to the
  observed outcome, and are fixed by the specification.
  The chain fixtures can be replayed on a fresh Testnet with
  [`tools/replay`](../tools/replay/README.md).
- **`synthetic`**: a case that tests the tool's own handling of input and
  assumptions. It says nothing about Stellar and must never be presented as
  evidence about the network.

## Replay-only follow-up attempts

`after.json` is optional. It does not form part of the checker's three inputs,
does not change `expected.json`, and is used only by `tools/replay`. Its schema
is `signerreach.replay-after/1`; each ordered attempt has an `id`, an explicit
`signed_by` list of fixture G addresses, `set_options` operations, and an
expected stage. There may be at most 100 attempts and 100 operations per
transaction. `home_domain` is limited to 32 UTF-8 bytes. Expected result-code
names must be known to the pinned Stellar SDK's XDR definitions, and result
code objects accept only `transaction` and ordered `operations` fields. A
listed signer must be declared `available` by the fixture's `availability.json`.
Omitted `after.json` means no follow-up attempts; invalid UTF-8, malformed JSON,
duplicate keys, or unsupported fields fail validation before replay.

The expected stages are `accepted`, `rejected_at_submission`, and
`failed_to_apply`. The latter requires ledger history to confirm inclusion and
a failed transaction result. A submission rejection requires result codes plus
a bounded history lookup that did not find the hash and unchanged signer state
and sequence. Bounded absence is not absolute proof of non-inclusion. Runtime
`unconfirmed` and `not_run` outcomes never count as matches. Result-code arrays
are compared in order. Replay output retains only an allowlisted, bounded
sanitized subset of Horizon responses.

The offline dry run validates the optional file and builds/signs its attempts,
but reports `not_submitted` and never compares expected network results.
Live follow-up replay remains Testnet-only. It runs against protocol 29 by
default, and against protocol 30 only when `--network-protocol 30` is given; the
fixtures stay recorded at protocol 29. It is not run in PR CI. Historical observation files are immutable; a new replay creates new
results and never edits the October 13 or October 19 records.

## Balance, reserve and fee

A snapshot may carry an optional `reserve` object (balance, selling liabilities,
sub-entry and sponsorship counts, and the base reserve, all whole numbers in
stroops), and a plan transaction may carry a `fee`. They matter only to plans that
add a signer or to a transaction whose fee cannot be paid. Without `reserve` a
plan that adds a signer is `INCONCLUSIVE` (`SR-STATE-01`), so every fixture that
adds a signer and expects `SAFE WITHIN SCOPE` carries one.

- **`FX-10a` to `FX-21` are `synthetic`.** Their numbers follow from rules R10 to
  R15 in `docs/SPEC.md`, read in the stellar-core source. Each sits on a boundary
  (exactly enough, one stroop short) so that a wrong comparison fails a fixture.
  `FX-10c` is built from the failure seen on Testnet (ledger 5831809), and
  `FX-10a`, `FX-10b`, `FX-11a`, `FX-11b`, `FX-12`, `FX-14` and `FX-17` were also run
  on Testnet with these exact balances on 2026-11-23
  ([record](../docs/evidence/testnet-2026-11-23-reserve-boundaries/README.md)).
  They stay `synthetic` here because a `chain` fixture is one backed by a case in
  the 2026-10-13 table. `FX-13`, `FX-15` and `FX-16` were not run on a network. Nor were `FX-18` to `FX-21`: `FX-18` rests on the stellar-core source and on the refusal observed on Testnet on 2026-11-27, and `FX-19` to `FX-21` on the source and on the charges observed that day (R13, R15).
- **On a `chain` fixture the `reserve` object is a lower bound, not an
  observation.** The replayed account was funded with 10,000 XLM and has paid its
  setup fees, so it holds more than the fixture says. The replay checks this
  before it submits anything: the counts and the selling liabilities must be
  equal, and the real balance must be at least the fixture's. A lower figure can
  only make the checker more cautious.

## Adding a fixture

1. Create a directory with the four files above.
2. Write `expected.json` by hand from the specification (`docs/SPEC.md`), not by
   copying the tool's output, so the fixture checks the tool rather than echoing it.
3. Run `cargo test -p signerreach-cli --test fixtures`.
