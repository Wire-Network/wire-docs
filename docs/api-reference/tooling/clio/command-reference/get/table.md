---
id: table
title: table
tags:
  - clio
  - get
  - tables
---

## Command

```sh
clio get table <account> <table> [--scope <scope>] [OPTIONS]
```

The contract account owns the table. Supply the scope for scoped tables.
Check `clio get table --help` first. Older releases take the scope as a positional
argument between the account and table, for example `clio get table company company employees`.

## Options

| Option | Purpose |
| --- | --- |
| `-S, --scope` | Scope of the rows to read |
| `-f, --find` | Exact JSON key lookup. Cannot be combined with bounds. |
| `--index` | Secondary index name or position |
| `-l, --limit` | Maximum rows in one response |
| `-L, --lower` | Inclusive lower bound |
| `-U, --upper` | Exclusive upper bound |
| `--time-limit` | Query time limit in milliseconds |
| `-b, --binary` | Hex output instead of decoded JSON |
| `-r, --reverse` | Reverse iteration |
| `--show-payer` | Include RAM payer information |

## Examples

Read the first page of employee records and inspect who pays for storage.

```sh
clio get table company employees --scope company --show-payer
```

If `more` is true, use the returned `next_key` unchanged with `--lower` for the next forward page
or `--upper` for reverse iteration. A missing or repeated cursor leaves the result incomplete.
