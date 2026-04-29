# XRPL Quantum Exposure Dataset

Per-account quantum-vulnerability classification for **all 7,810,364 XRPL accounts** at ledger snapshot **2026-04-26**. Includes the underlying ledger objects (every `AccountRoot`, every `SignerList`, every `Escrow` and `PayChannel`) and the per-account exposure analysis derived from a full-history scan of `account_tx`.

## What's in this dataset

| File | Rows | Description |
|---|---:|---|
| `account_classification.csv` | 7,810,364 | **Main deliverable.** Per-account v4 risk classification. See `DATA_SCHEMA.md`. |
| `account_roots_snapshot.jsonl` | 7,810,302 | Every `AccountRoot` ledger object at the snapshot ledger. One per line. |
| `signer_lists.jsonl` | 155,441 | Every `SignerList` ledger object (multi-sig configurations). |
| `escrow_objects.jsonl` | 16,680 | Every `Escrow` (14,119) + `PayChannel` (2,561) ledger object. |
| `exposure_raw.jsonl` | 7,810,364 | Per-account exposure scan output (first-signed tx, latest-signed tx, master-key flag). Used to derive the CSV. |

> **Note on line-count drift**: the four ledger-object sweeps (account_roots, signer_lists, escrow_objects) and the per-account exposure scan ran sequentially over ~3 days, so the snapshot ledger differs by a small number of ledgers between files (< 0.001 % drift). The classification CSV uses the per-account scan as its authoritative population.

> 💾 The three large files (`account_classification.csv`, `account_roots_snapshot.jsonl`, `exposure_raw.jsonl`) are hosted on Hugging Face: **https://huggingface.co/datasets/xVetx/xrpl-quantum-exposure-dataset**

`REPORT.txt` is the human-readable summary of the analysis.

## Headline numbers

- **Total effective XRP analyzed**: 99.98 B (Balance + Escrow + PayChannel)
- **Quantum-EXPOSED**: 5,685,298 accounts holding **76.82 B XRP (76.83 % of supply)**
- **Quantum-SAFE**: 2,125,066 accounts holding 23.16 B XRP (23.17 %)
- **Multi-sig wallets with quorum exposed**: 242 accounts holding **36.60 B XRP**
- **"Lost-cat" set** (master active + signed + dormant 5+ yrs): 1.33 M accounts, 2.94 B XRP

See `REPORT.txt` for the full breakdown including dormancy buckets and risk classes.

## Methodology

An XRPL account is classified as **quantum-exposed** if at least one of its currently-active signing paths has its public key already on-ledger:

1. **Master key** — exposed if the account ever broadcast a signed tx whose `tx.SigningPubKey` derives back to its own AccountID, AND the `lsfDisableMaster` flag is *not* set.
2. **RegularKey** — exposed if the account has a `RegularKey` set and that delegated account has itself signed at least one tx (revealing its master pubkey).
3. **SignerList (multi-sig)** — exposed if the sum of `SignerWeight` for signers whose own pubkeys are on-ledger meets or exceeds `SignerQuorum`.

An account is **quantum-safe** if every active signing path is non-exposed, OR the account has never signed anything (receive-only).

The per-account `bucket` column places each account in exactly one of:

| Bucket | Meaning |
|---|---|
| `EXPOSED_MASTER_ACTIVE` | Master pubkey is on-ledger and master is still authorized |
| `EXPOSED_QUORUM_REACHED` | Multi-sig quorum can be reached using exposed signers |
| `EXPOSED_REGULAR_KEY` | Master disabled, but the live RegularKey holder is exposed |
| `SAFE_NEVER_SIGNED` | Account has never broadcast a signed tx |
| `SAFE_ROTATED_AND_DISABLED` | Master disabled and the active path's keys are not on-ledger |

Accounts are evaluated in priority order — an account satisfying `EXPOSED_MASTER_ACTIVE` is bucketed there even if it also has a (also-exposed) RegularKey or SignerList.

## Why this matters

Public-key cryptography (ECDSA / Ed25519) is broken by Shor's algorithm on a sufficiently large quantum computer. The window is debated, but Google researchers and others have suggested 2029 – mid-2030s. **Every public key already on-chain today is a "store-now-decrypt-later" target.**

XRPL has a structural disadvantage relative to Bitcoin's UTXO model: every signed XRPL transaction publishes the signer's `SigningPubKey` directly. Any account that has ever signed *anything* has its master pubkey on-ledger forever. This is why the XRPL exposed share (~77 %) is roughly double Bitcoin's (~33 %).

All data is derived from the public XRPL ledger and contains only public on-ledger fields.

## Snapshot details

- **Ledger sequence**: ~103,802,872 (validated, 2026-04-26)
- **Total accounts**: 7,810,428 `AccountRoot` objects swept; 7,810,364 successfully classified (64 timed out on `account_tx` and were excluded — 0.0008 % of population, immaterial)
- **Total liquid XRP**: 66.63 B (sum of `Balance` fields)
- **Total escrow XRP**: 33.36 B (sum of all `Escrow.Amount`)
- **Total paychan remaining**: 0.022 B (sum of `PayChannel.Amount – Balance`)
- **Total effective XRP**: 99.98 B
