<div align="center">

<img src="docs/assets/logo.svg" alt="SignerReach logo" width="120">

# SignerReach

An offline checker for changes to Stellar classic-account signers and
thresholds. Before you submit a change, it tells you whether the account can
still be administered afterwards, under the assumptions you state.

[![CI](https://github.com/signerreach/signerreach/actions/workflows/ci.yml/badge.svg)](https://github.com/signerreach/signerreach/actions/workflows/ci.yml)
[![Release v0.1.3](https://img.shields.io/badge/release-v0.1.3-2ea44f)](https://github.com/signerreach/signerreach/releases/tag/v0.1.3)
[![Documentation build](https://github.com/signerreach/signerreach/actions/workflows/docs.yml/badge.svg)](https://signerreach.github.io/signerreach/)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-496c8e)](LICENSE)
[![Rust 1.88+](https://img.shields.io/badge/Rust-1.88%2B-496c8e)](Cargo.toml)
[![Verified protocols: 29, 30](https://img.shields.io/badge/verified%20protocols-29%2C%2030-267aa9)](docs/SPEC.md)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/16921/badge)](https://www.bestpractices.dev/projects/16921)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/signerreach/signerreach/badge)](https://scorecard.dev/viewer/?uri=github.com/signerreach/signerreach)

[Documentation book](https://signerreach.github.io/signerreach/) · [Book source](book/src/index.md) ·
[Technical documentation](docs/README.md) · [Architecture](docs/architecture.md) ·
[Evidence index](evidence/index.md) · [Security](SECURITY.md) ·
[Contributing](CONTRIBUTING.md)

</div>

**Latest release:** [SignerReach v0.1.3](https://github.com/signerreach/signerreach/releases/tag/v0.1.3) |
[Documentation](https://signerreach.github.io/signerreach/)

SignerReach helps Stellar account administrators check whether planned signer
and threshold changes could leave an account unmanageable. It evaluates
changes before submission, without requiring private keys or signing
transactions.

The current release (v0.1.3) supports the verified Stellar Protocol 29 and 30
rules within its documented scope. Protocol 30 is verified on Testnet as
described below. v0.1.2 added the check of the balance, the reserve and the fee
when a plan adds a signer; v0.1.1 does not have it. v0.1.3 corrects two of its
rules (see "Known differences" below). The earlier v0.1.0 accepts Protocol 29 only.

## The problem

On a Stellar classic account, changing signers or thresholds needs the account's
**high** threshold. A change can leave behind a configuration that is valid but
can never be changed again.

Example: an account has two signers of weight 1 each, and every threshold is 1.
Raising the high threshold to 2 looks routine and succeeds. If one of the two
keys is later lost, no combination of remaining keys reaches 2, so nobody can
ever change the signers again.

SignerReach looks for this kind of outcome before you submit the change.

## What it does

You give it three files:

| File | Content |
|---|---|
| `snapshot.json` | The account: signers, weights, thresholds, and the ledger it was read at |
| `plan.json` | The transactions you intend to submit, in order, and who will sign each |
| `availability.json` | Which signers you can use, which are lost, and which are unknown, with optional "what if" scenarios |

It answers one of three things, with the reasoning shown:

- **`SAFE WITHIN SCOPE`**: a path to administer the account remains, in every
  scenario you declared.
- **`UNSAFE`**: the plan would be rejected, or administrative access would be
  lost.
- **`INCONCLUSIVE`**: the result cannot be established from what is declared and
  modelled. This includes any input it does not understand.

The shipped `signerreach` binary never holds private signing keys, signs, or
submits anything. The `check` command makes no network connection; only the
optional `fetch` command does, and it only reads. The separate development
replay harness creates temporary Testnet keys to reproduce fixtures.

## Example

The files for this case are in
[`fixtures/fx-01-raise-high-with-lost-signer`](fixtures/fx-01-raise-high-with-lost-signer).

```bash
cargo run -p signerreach-cli -- check \
  --snapshot fixtures/fx-01-raise-high-with-lost-signer/snapshot.json \
  --plan fixtures/fx-01-raise-high-with-lost-signer/plan.json \
  --availability fixtures/fx-01-raise-high-with-lost-signer/availability.json
```

The report (shortened) begins:

```
VERDICT: UNSAFE
Reason: signers declared available weigh 1, below the HIGH threshold 2
...
Diagnostics
-----------
  SR-LOSS-01 [UNSAFE] (baseline) signers declared available weigh 1, below the HIGH threshold 2
```

The full report also shows each transaction's signers, weights and thresholds,
and whether each threshold can be reached under every scenario. Add
`--format json` for a machine-readable report. A longer example, with the
network evidence behind it and a corrected plan, is in
[`docs/walkthrough`](docs/walkthrough/README.md).

### Exit codes

| Code | Meaning |
|---|---|
| 0 | `SAFE WITHIN SCOPE` |
| 1 | `UNSAFE` |
| 2 | `INCONCLUSIVE`, including input that was rejected |
| 64 | Usage error, or a file that cannot be read |

## Download v0.1.3

Published packages are available for these native targets. Each archive
contains the CLI, license and README. The checksum file and manifest are
published beside each archive.

| Platform | Target triple | Archive | SHA-256 | Manifest |
|---|---|---|---|---|
| Linux x86-64 | `x86_64-unknown-linux-gnu` | [tar.gz](https://github.com/signerreach/signerreach/releases/download/v0.1.3/signerreach-v0.1.3-x86_64-unknown-linux-gnu.tar.gz) | [checksum](https://github.com/signerreach/signerreach/releases/download/v0.1.3/signerreach-v0.1.3-x86_64-unknown-linux-gnu.sha256) | [manifest](https://github.com/signerreach/signerreach/releases/download/v0.1.3/signerreach-v0.1.3-x86_64-unknown-linux-gnu.manifest.json) |
| macOS Apple Silicon | `aarch64-apple-darwin` | [tar.gz](https://github.com/signerreach/signerreach/releases/download/v0.1.3/signerreach-v0.1.3-aarch64-apple-darwin.tar.gz) | [checksum](https://github.com/signerreach/signerreach/releases/download/v0.1.3/signerreach-v0.1.3-aarch64-apple-darwin.sha256) | [manifest](https://github.com/signerreach/signerreach/releases/download/v0.1.3/signerreach-v0.1.3-aarch64-apple-darwin.manifest.json) |
| Windows x86-64 | `x86_64-pc-windows-msvc` | [zip](https://github.com/signerreach/signerreach/releases/download/v0.1.3/signerreach-v0.1.3-x86_64-pc-windows-msvc.zip) | [checksum](https://github.com/signerreach/signerreach/releases/download/v0.1.3/signerreach-v0.1.3-x86_64-pc-windows-msvc.sha256) | [manifest](https://github.com/signerreach/signerreach/releases/download/v0.1.3/signerreach-v0.1.3-x86_64-pc-windows-msvc.manifest.json) |

These are the published targets; other architectures are not included. See the
[GitHub Release](https://github.com/signerreach/signerreach/releases/tag/v0.1.3)
for the complete notes and asset list.

## Build from source

To build from source, use Rust 1.88 or later and nothing else.

```bash
cargo build --release
```

The binary is `target/release/signerreach`.

## Making a snapshot

`fetch` reads an account from a Horizon server and prints a snapshot. It only
reads, and it writes no file, so save the output yourself:

```bash
signerreach fetch --network testnet --account G... > snapshot.json
```

Use `--horizon-url` to read from a server of your own (https, or http on your own
machine). It exits 0 with a snapshot, 64 for bad arguments, and 69 if the account
could not be read. The snapshot records the ledger and protocol version the server
reported, and `check` reports `INCONCLUSIVE` for any protocol other than 29 or 30.

It sends three kinds of request: the server root, the account, and the record of
the ledger the account answer is as of. The ledger record is read only for the
network's base reserve. The snapshot carries it, with the account's balance and
entry counts, in a `reserve` object, so that `check` can tell whether a plan that
adds a signer can be afforded.

Or write the file yourself, from an account record such as Horizon's:

| In the snapshot | From the account record |
|---|---|
| `account` | the account address (`G...`) |
| `master_weight` | the weight of the signer entry whose key is the account itself |
| `signers` | every other signer entry, with `"type": "ed25519"` |
| `thresholds` | `low_threshold`, `med_threshold`, `high_threshold` |
| `provenance.as_of_ledger` | the ledger you read it at, taken from the same fetch |
| `reserve` (optional) | the native balance and selling liabilities in stroops, `subentry_count`, `num_sponsoring`, `num_sponsored`, and the base reserve of the same ledger |

Without `reserve`, a plan that adds a signer cannot be `SAFE WITHIN SCOPE`.
Signers of any other type (pre-authorized transactions, hash(x), signed payloads)
are not supported, and the tool reports `INCONCLUSIVE` if it sees one. The exact
format is in section 5 of [`docs/SPEC.md`](docs/SPEC.md).

## What it learned from the network

The rules were not assumed. They were read in stellar-core and then observed on
Testnet at protocol 29: [`docs/evidence/testnet-2026-10-13`](docs/evidence/testnet-2026-10-13/README.md).
The chain fixtures were replayed on a fresh Testnet on 2026-10-19, and every
outcome matched: [`docs/evidence/replay-2026-10-19`](docs/evidence/replay-2026-10-19/README.md).
A new [November 1, 2026 FX-01 follow-up replay](docs/evidence/replay-2026-11-01-fx-01-followup/README.md) confirmed the master-only rejection after raising HIGH to 2. That historical run is Protocol 29 evidence only.
After Testnet moved to protocol 30 on 2026-11-03, the chain fixtures and that
follow-up were replayed again and every outcome matched:
[`docs/evidence/replay-2026-11-04-protocol-30`](docs/evidence/replay-2026-11-04-protocol-30/README.md).

One finding matters most:

> All operations in a transaction are authorized against the account **as it was
> before that transaction**. The same two changes can be accepted as one
> transaction and rejected as two.

A tool that simply adds up final weights gets this wrong. SignerReach models
transactions as the unit, and keeps both cases as test fixtures
(`FX-05a` and `FX-05b`).

## How it differs from other tools

Read on 2026-10-13, from their public source. The source files that were
read had not changed when checked again on 2026-10-20. Corrections are welcome.

- **Stellar Laboratory** shows a fixed warning that a change can lock an account.
  It does not analyse the change.
- **Stellar Stratum** ([`tupui/stellar-stratum`](https://github.com/tupui/stellar-stratum))
  is an app for building and signing multisig transactions. It checks the
  resulting configuration and blocks one whose thresholds exceed the total signer
  weight.
- **stellar-toml-lint** ([`anchor-tools/stellar-toml-lint`](https://github.com/anchor-tools/stellar-toml-lint),
  pull request 266) audits an account's current signers and thresholds, and
  reports thresholds that the total weight cannot reach. It looks at the current
  state, not at a planned change.
- **js-stellar-sdk** has an open issue,
  [#1606](https://github.com/stellar/js-stellar-sdk/issues/1606), proposing a
  function that checks whether a transaction's signatures are sufficient. That
  is about current signatures, not planned changes.

Closed-source wallets and dashboards were not examined.

SignerReach does not repeat the final-state check as its headline. What it adds is
**availability scenarios** ("what if this key is lost"), **ordered plans** of
several transactions evaluated one after another, and use **offline and in
scripts**, with a reproducible trace.

## Limits

- Availability is what you declare. Nothing here can check that a key exists.
- A snapshot goes stale. The result applies only to the ledger it was read at.
- Results are not guarantees; use them as an aid to review.
- The project has not received an independent security audit.
- Only the rules of protocols 29 and 30 are verified, only `SetOptions`
  operations, and only ed25519 signers on a single classic account. Protocol 30
  rests on one Testnet run of seven fixtures and one follow-up attempt, not on
  every possible input. The earlier v0.1.0 accepts protocol 29 only.
- Recognized unsupported inputs, including fee-bump transactions,
  preconditions, other source accounts, sponsored signers and Soroban contract
  accounts, are reported `INCONCLUSIVE`.
- A plan that adds a signer is checked against the account's balance and the
  fee, in the order the network applies them, when the snapshot carries reserve
  data (`fetch` writes it). Without that data such a plan can never be
  `SAFE WITHIN SCOPE`. The figures are read as of the snapshot's ledger, the
  rules rest on the stellar-core source and on Testnet records, and
  [SPEC.md](docs/SPEC.md) says which boundary cases are still from the source
  only. Other external conditions cannot always be established from the
  snapshot, even when the verdict is `SAFE WITHIN SCOPE`.
- Two differences between the model of v0.1.2 and Testnet were found by [runs of the TypeScript library](https://github.com/signerreach/reserve/blob/main/docs/evidence/testnet-2026-11-27-run-2/README.md) on
  2026-11-27, and are fixed in v0.1.3. The network charged 100 stroops for each
  operation, not a higher bid, and it refused a transaction naming the account's own key at
  submission, with no fee. The checker now tries a transaction at the whole bid and at the lowest
  charge and gives `INCONCLUSIVE` where they differ, which can turn an `UNSAFE` into `INCONCLUSIVE`
  for a plan with a high bid, and it rejects the own key before charging a fee. See "Known
  differences from the network" in [SPEC.md](docs/SPEC.md).
- Historical Testnet observations do not establish current network
  compatibility or the current state of an account.

Every report ends with a coverage list stating what was and was not modelled.

## Project layout

See the [architecture reference](docs/architecture.md) for the crate boundaries,
trust assumptions and evaluation flow.

| Path | Content |
|---|---|
| `crates/signerreach-core` | The evaluation: pure, with no file, clock or network access |
| `crates/signerreach-stellar` | Turns Horizon data into snapshots; the only Rust component that opens a network connection, and it only reads |
| `crates/signerreach-cli` | The `signerreach` command; the Rust component that touches files or the terminal |
| `tools/replay` | A Node script that replays the chain fixtures on Testnet; a development tool, not part of the binary |
| `docs/SPEC.md` | The specification: inputs, rules, verdicts, diagnostic codes |
| `docs/evidence` | What was observed on a real network |
| `fixtures` | The test cases, each with its expected result |

## Contributing and security

See [`CONTRIBUTING.md`](CONTRIBUTING.md). To report a problem privately,
especially a result that says `SAFE WITHIN SCOPE` when it should not, see
[`SECURITY.md`](SECURITY.md).

## License

[Apache License 2.0](LICENSE).

SignerReach is an independent project and is not affiliated with or endorsed
by the Stellar Development Foundation.
