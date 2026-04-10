# Repolex Knowledge Graph of ioquatix/bake-test-external

RDF knowledge graph data for [ioquatix/bake-test-external](https://github.com/ioquatix/bake-test-external), parsed by [repolex](https://repolex.ai).

> **Note**: This data is experimental and subject to change without notice.

## How to use this data

The easiest way to get started is to install the [lexq](https://github.com/repolex-ai/lexq) query tool using [uv](https://docs.astral.sh/uv/getting-started/installation/).

If you have uv installed, just copy/paste this into your terminal:

```bash
uv tool install git+https://github.com/repolex-ai/lexq
```

This installs lexq onto your system, in your user context. Verify the install:

```bash
lexq --help
```

**lexq is designed to be used primarily by LLMs in a terminal.** Start up your favorite LLM and ask it to use the lexq tool. It's that easy!

To load this repo's data:

```bash
lexq download ioquatix/bake-test-external
```

This will automatically download essential data files from the last parsed commit. Consult `lexq --moreinfo` for other options, including downloading multiple commits, blobs, etc.

## Data structure

All data is stored as gzip-compressed [N-Quads](https://www.w3.org/TR/n-quads/) (`.nq.gz`), a standard RDF format that can be loaded into any triplestore or graph database.

```
.
├── aggregate
│   ├── ast
│   │   └── 4595958d08030c88da8c48aed6fc9c3713efa045
│   │       └── chunk-001.nq.gz
│   ├── lsp
│   │   └── 4595958d08030c88da8c48aed6fc9c3713efa045.nq.gz
│   └── repolex
│       └── 4595958d08030c88da8c48aed6fc9c3713efa045
│           └── chunk-001.nq.gz
├── blob
│   ├── 0969952d839d661f2b95ed14b6ec71e54dd97ec0.nq.gz
│   ├── 09a72e068cf9760364dae84cdf212fa51dcd96d1.nq.gz
│   ├── 0d61a4f0c10a2302794f3cf50eceb08dd1368fcc.nq.gz
│   ├── 287c06d917b18558056c14242b96f0ff89fac34b.nq.gz
│   ├── 2f42c34b5394cf88cd6bd78ea5ad1ceff3941108.nq.gz
│   ├── 3b8d47605036ba9946c9c2f686c20cea38a68afb.nq.gz
│   ├── 546c2af2474294224380b7f94f77e46166402ff0.nq.gz
│   ├── 5d597faaa9cf1ed1152965afbeefcd5e54eb191d.nq.gz
│   ├── 885cfbab951d4af6c379ff85e2fcf32aaaae50ec.nq.gz
│   ├── 8d801c5ab72784897a23f0ff31020120deb78282.nq.gz
│   ├── a4a77c040c5c5a1e2aebe322f97602925a4616d6.nq.gz
│   ├── a4f4edc5c7ddbdebb45a6353f1ac06b6ea01267a.nq.gz
│   ├── a6e7d262430919a9468c27ef7f42e55a3eeba67d.nq.gz
│   ├── acc56aeded59622bc97279206e7caa145bd29616.nq.gz
│   ├── ad535645d5d60e482bdead644aeb16e4aa4f4b2e.nq.gz
│   ├── ae5012da20abab3fad6964a7fcbf6c183af7b0fd.nq.gz
│   ├── c2551aecdbde121cf13f9058320cccb32ca0e551.nq.gz
│   ├── c9cc200b65c7cac1c41650df034b5ed6256fd2cd.nq.gz
│   ├── d98e595fc6f3b8b88f2d1b49c1ddec4bbefbb896.nq.gz
│   ├── e47c6b30c5a7bcf0c8d929e128503fd3c101ac28.nq.gz
│   └── e6dc5c3924ee2921c3fbf1d7c53523e8dc8fe2c0.nq.gz
├── branch
│   └── branch.nq.gz
├── commit
│   └── commit.nq.gz
├── dep
│   └── 4595958d08030c88da8c48aed6fc9c3713efa045.nq.gz
├── filetree
│   └── 4595958d08030c88da8c48aed6fc9c3713efa045.nq.gz
├── issue
│   └── issue.nq.gz
├── pr
│   └── pr.nq.gz
└── tag
    └── tag.nq.gz

15 directories, 31 files
```

| Directory | What it contains |
|-----------|-----------------|
| `blob/` | Per-file AST graphs, content-addressed by git blob SHA. Each file in the source repo gets its own graph. |
| `aggregate/ast/` | Combined AST graph per parsed commit. Merges all blob graphs for a snapshot of the entire codebase at that point. |
| `aggregate/lsp/` | Language Server Protocol enrichment: resolved symbols, definitions, references, and type information. |
| `aggregate/dataflow/` | Interprocedural data flow edges between functions and modules. |
| `aggregate/repolex/` | Combined graph (AST + LSP + dataflow) per commit. |
| `commit/` | Git commit metadata (author, date, message, parent links). |
| `branch/` | Branch metadata. |
| `tag/` | Tag metadata. |
| `filetree/` | File tree snapshots per commit (which files existed and their blob SHAs). |

## Source repository

[ioquatix/bake-test-external](https://github.com/ioquatix/bake-test-external)

---
*Parsed on 2026-04-10 by [repolex](https://repolex.ai)*
