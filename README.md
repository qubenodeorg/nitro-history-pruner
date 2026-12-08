# nitro-history-pruner

Keep only recent block history on an Arbitrum Nitro node, while keeping the
full state.

An Arbitrum One full node stores every block body and receipt since genesis:
about 1.4 TB in late 2026, and growing. Most RPC users only need recent
blocks. This tool deletes bodies and receipts older than a retention window,
for example 180 days, and frees about 1 TB on Arbitrum One.

What is kept:

- **All block headers and canonical hashes**, so the chain stays verifiable.
- **The full current state.** State pruning is a separate thing; see
  Nitro's `--init.prune`.
- **Bodies, receipts and transaction lookups** inside the retention window.

Requests for older blocks return Geth's standard
`pruned history unavailable` error (code 4444).

## How it works

It works offline, on a stopped node, the same way upstream `geth prune-history`
does:

1. It drops transaction-lookup entries for blocks below the cutoff.
2. It truncates the tail of the `bodies` and `receipts` ancient tables up to
   the cutoff. Whole 2 GB data files below the cutoff are deleted.

The cutoff is the first block whose timestamp falls inside the retention
window. It's found by binary search over headers, so `-retention 180d` means
180 days of wall-clock time, whatever the block rate.

### Which Nitro versions work

**Nitro v3.12 and later:** the official image works as is. Its go-ethereum
records an externally pruned history tail in the default "keep all history"
mode, for both hash and path state schemes. Download the pruner binary from
[Releases](https://github.com/qubenodeorg/nitro-history-pruner/releases) and
mount it into the official image (below). This module builds against Nitro's
go-ethereum fork (see the `replace` in `go.mod`), so its freezer handling
matches the node's.

**Nitro v3.11 and earlier** refuse a database whose history was cut at a block
they don't know (`unexpected database tail`). [`patches/`](patches) holds two
small patches to Nitro's go-ethereum for those versions:

- `go-ethereum-accept-pruned-history.patch` accepts any ancient tail whose
  header is still present and uses it as the history cutoff. It includes a
  test.
- `go-ethereum-prune-pruned-genesis.patch` lets Nitro's offline state prune
  (`--init.prune`) run on a history-pruned database. Unpatched, the prune
  reads the full genesis block after hours of building its bloom filter and
  fails with `missing genesis block`, because the genesis body was pruned.
  The patch reads headers only, which is all the prune uses. It also fixes
  the false-positive state-root cleanup, which otherwise stops silently at
  the first pruned block.

[`scripts/build-nitro-image.sh`](scripts/build-nitro-image.sh) builds such an
image: the official Nitro image with only `/usr/local/bin/nitro` replaced, and
the pruner added. On an amd64 host with Docker and about 40 GB of free disk:

```bash
scripts/build-nitro-image.sh v3.11.3 offchainlabs/nitro-node:v3.11.3-beb2108 nitro-node-pruned:v3.11.3
```

A path-scheme node (`--execution.caching.state-scheme=path`) prunes stale
state online, so it never needs `--init.prune` at all.

## Prune

With Nitro v3.12+ and the release binary at `/usr/local/bin/nitro-history-pruner`
(run it inside the Nitro image, as Nitro's user, so rewritten files keep their
owner):

```bash
docker stop -t 1800 arbitrum-nitro

prune() {
  docker run --rm -v /var/lib/arbitrum:/home/user/.arbitrum \
    -v /usr/local/bin/nitro-history-pruner:/usr/local/bin/nitro-history-pruner:ro \
    --entrypoint nitro-history-pruner offchainlabs/nitro-node:v3.12.4-960ca0a \
    -chaindata /home/user/.arbitrum/arb1/nitro/l2chaindata -retention 180d "$@"
}
prune        # dry run: prints the cutoff block and how much space it frees
prune -yes   # prune for real

docker start arbitrum-nitro
```

With a patched v3.11 image, use `--entrypoint nitro-history-pruner
nitro-node-pruned:v3.11.3` instead of mounting the binary.

Setting `--execution.tx-indexer.tx-lookup-limit` to about the retention window
in blocks (180 days ≈ 62,208,000 blocks on Arbitrum One) keeps the transaction
index matched to it.

Re-run the pruner on a schedule, for example monthly, to keep a rolling window.

| Flag | Meaning |
|---|---|
| `-chaindata` | Path to `l2chaindata` (or a Geth `chaindata`). Required. |
| `-ancient` | Ancient store, if it's not `<chaindata>/ancient`. |
| `-retention` | Age to keep: `180d`, `90d`, `720h`. |
| `-retain-blocks` | Alternatively, the number of newest blocks to keep. |
| `-yes` | Actually prune. Without it, the tool only prints the plan. |

The tool opens the database read-write only with `-yes`, which takes the
database lock, so it can't run alongside a live node.

## Caveats

- **Pruning can't be undone.** To get old history back, re-sync or restore a
  snapshot.
- **The transaction-index step scans every lookup entry.** On Arbitrum One that
  takes tens of minutes. Bodies and receipts are deleted in seconds.
- **Keep the pruner's go-ethereum in step with Nitro's.** Bump the `replace`
  in `go.mod` to the go-ethereum commit of the Nitro release you run
  (`gh api repos/OffchainLabs/nitro/contents/go-ethereum?ref=<tag> --jq .sha`)
  if its freezer format changes. Nitro v3.11 and earlier also need the
  image patches re-applied for each release.
- **Not for validators.** Validators need old blocks to build proofs. Run this
  only on RPC and full nodes.

## Development

```bash
go test ./...
```

The tests build a real on-disk chain with a freezer, prune it, and check
headers, bodies, receipts and transaction lookups on both sides of the cutoff.
One test checks that unpatched Geth refuses the pruned database.

## License

LGPL-3.0, the same as the go-ethereum library code it builds on. See
`COPYING.LESSER` and `COPYING`.
