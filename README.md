# doge-utreexo-proofs

Dogecoin mainnet Utreexo proofs and receipts for [doge-utreexo](https://github.com/lightsing/doge-utreexo). The `guest-v1` branch is for the [frozen OpenVM guest v1](https://github.com/lightsing/doge-utreexo/releases/tag/guest-v1).

## Archive layout

Each full leaf covers 1,024 blocks. An interval directory encodes the starting height (exclusive) and ending height (inclusive). For example, `0000001024-0000002048` covers blocks 1,025 through 2,048. Parent proofs combine adjacent intervals.

[Latest published checkpoint](mainnet/latest.json) · [Proof tree](mainnet/tree)

The tree uses this layout.

```text
mainnet/
  latest.json
  tree/
    index.json
    0000000000-0000001024/
      final.proof
      final.receipt.json
```

## Verification

Use an independently trusted Dogecoin block hash at the target height and the pinned verification key for this guest. The archive index describes the program and chain. The receipt describes the state transition. Verify the proof against both the expected program and the trusted checkpoint before using the resulting UTXO commitment.
