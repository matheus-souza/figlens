# Node index

Load this when changing `Document::node_index` or building a scoped decode on it. General measuring rules are in the `performance` topic, and the budgets that the index keeps are in `parsing`.

## What it is

`Document::node_index` walks the message under the preflight's budgets and keeps the byte range, guid, parent, type and key of each node. No command uses it yet; it is the first step of an opt-in scoped decode.

## Measurements (2026-12-28, #273)

Measure with `scripts/probe-node-index.rs`, one mode for each process:

```sh
docker compose run --rm dev cargo build --release --locked --example node-index-probe
docker compose run --rm dev target/release/examples/node-index-probe <file.fig> open|index|decode|check
```

Docker Linux x86_64, 4 CPU/1.5 GiB, Rust 1.97.1 release, public Figma Community files, OS page cache not flushed. Medians of five fresh processes:

| File | Nodes | Open (ms) | Index (ms) | Preflight and decode (ms) | Peak RSS: open → index | Peak RSS: decode |
|---|---:|---:|---:|---:|---:|---:|
| Auto layout playground | 7,596 | 33 | 37 | 233 | 14 → 14 MiB | 187 MiB |
| Simple Design System | 9,586 | 85 | 73 | 412 | 29 → 29 MiB | 354 MiB |
| Material 3 Design Kit | 87,237 | 150 | 391 | not run | 62 → 62 MiB | not run |

The decode columns do not include `Tree::new`. The index stays below the high-water of opening the file, whose decompression buffers are freed by then, so its own size does not show. `check` found the same guid, parent, type and key as the full decode for every node of the first two files. The third was not decoded, because it does not fit in the memory of this machine (7.5 GiB, shared), so its index was not compared. The index repeats the preflight's walk; the cost of recording alone was not isolated.
