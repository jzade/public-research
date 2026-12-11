# Commitment 2026-12-10 (root 7d2c18d7)

A hash commitment to unpublished research. The content stays private until it is revealed, and this folder contains only hashes.

| file | what it is |
|---|---|
| `public.txt` | SHA-256 root of the private manifest, plus six salted per-title commitments `SHA-256(nonce + ":" + title)` |
| `manifest.txt.ots` | OpenTimestamps proof for the private manifest (root `7d2c18d77682c33a6d9ee73310d9562bfdf125339fb96ce6ebc5d1ae3b1b4ba1`) |
| `public.txt.ots` | OpenTimestamps proof for `public.txt` |

## Verifying a reveal
- **Whole manifest:** `sha256sum manifest.txt` must equal the root above, and `ots verify manifest.txt.ots` proves it existed by the Bitcoin block time.
- **Single title Tn:** check `SHA-256(nonce + ":" + title)` against line Tn of `public.txt`.
