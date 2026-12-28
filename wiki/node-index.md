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

- Source: commit `360574f`, `--release --locked`, Rust 1.97.1. Probe SHA-256: `d7fcc0f86337b696d3781cbcef68c0717933982a33c0860c382bb95cb4527921`.
- Image: built from the repository's `Dockerfile`, ID `sha256:5233168fcd74ded5ef5cd6ad05670cda7ac5df5006f91b3885e091348ec67f1d`, Linux x86_64.
- Limits: the container had 4 CPU and 1.5 GiB. The machine has 7.5 GiB, shared with other programs.
- Input: public Figma Community files. Medians of five fresh processes, OS page cache not flushed.

| File | Nodes | Open (ms) | Index (ms) | Preflight and decode (ms) | Size of the index | Peak RSS: open and index | Peak RSS: decode |
|---|---:|---:|---:|---:|---:|---:|---:|
| Auto layout playground | 7,596 | 39 | 44 | 272 | 0.6 MiB | 14 MiB | 187 MiB |
| Simple Design System | 9,586 | 91 | 82 | 458 | 1.1 MiB | 29 MiB | 354 MiB |
| Material 3 Design Kit | 87,237 | 188 | 440 | not run | 9.0 MiB | 62 MiB | not run |

The index is not free: its size is the entries plus their keys, as the probe prints it. The peak RSS hides it, because opening the file needs more and frees it before the index runs. The decode columns do not include `Tree::new`. The index repeats the preflight's walk.

## Correctness

`check` found the same guid, parent, type and key as the full decode for every node of the first two files. Material 3 was not fully decoded, because it does not fit in the memory of that machine. An ignored test decodes one range at a time instead, and compares the same four fields with the entry:

```sh
docker compose run --rm -e FIGLENS_PROBE_FILE=<file.fig> dev cargo test --locked --lib node_index_ranges -- --ignored --nocapture
```

All 87,237 ranges of Material 3 pass, and each one starts where the one before it ends.
