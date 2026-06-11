# Indelible — public trust anchors

This repository is the **external trust anchor** for
[Indelible](https://indelible-eta.vercel.app), a tamper-evident audit ledger
on Amazon Aurora DSQL. It holds **signed checkpoint roots** — never event
data — published *outside the database's trust domain*.

## Why this exists

Indelible's hash chain catches any direct `UPDATE`/`DELETE` against the
ledger tables. The one attack a hash chain alone cannot catch is the **full
rewrite**: an attacker with database credentials edits a record, then
recomputes every hash after it so the chain is self-consistent again.

That attacker cannot touch this repository. Each checkpoint's Merkle root is
signed by a key the database role cannot reach, and published here by a
**GitHub Action that pulls from the public API on a schedule** — no
credentials from our infrastructure can write here directly, and the git
history of this repo is itself an append-only audit trail of every anchor
ever published. A rewritten database no longer reproduces these roots, and
verification fails with `FULL_REWRITE`.

## Layout

```
keys/checkpoint-ed25519.pub.pem   the checkpoint-signing PUBLIC key
anchors/<stream_id>/<seq>.json    signed anchor: Merkle root through seq
```

Signing key id: `1512c9caf5aa12df` (first 16 hex chars of
SHA-256 over the SPKI DER).

If an anchor file for the same `<seq>` ever *changes* in git history, that
diff is evidence by itself: a root for the same range was re-minted over
different data.

## Verify a stream against an anchor (no trust in the operator needed)

From the [main repo](https://github.com/V-3604/indelible) (public at
hackathon submission):

```bash
npm run verify:offline -- \
  --records records.json \
  --anchor anchors/<stream_id>/<seq>.json \
  --pubkey keys/checkpoint-ed25519.pub.pem
```

`records.json` is the output of `GET /api/streams/<id>/records` — or any
export of the table an auditor was handed. The verifier recomputes every
hash and the RFC 6962 Merkle root locally and checks the Ed25519 signature;
it never talks to the database.

## Anchor format (`indelible-anchor-v1`)

```json
{
  "format": "indelible-anchor-v1",
  "stream_id": "…",
  "stream_name": "…",
  "through_seq": 42,
  "merkle_root": "…64 hex…",
  "created_at": "2026-06-11T12:00:00.000Z",
  "signature": { "alg": "ed25519", "key_id": "1512c9caf5aa12df", "sig": "…base64…" }
}
```

The signature covers `(format, stream_id, through_seq, merkle_root,
created_at)` as a newline-joined preimage. `stream_name` is display metadata
and is not signed.

---

Built for the H0: Hack the Zero Stack hackathon. The ledger itself:
[indelible-eta.vercel.app](https://indelible-eta.vercel.app).
