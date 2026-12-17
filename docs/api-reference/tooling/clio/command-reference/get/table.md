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

## Description

The contract account owns the table. Supply the scope for scoped tables.
Check `clio get table --help` first. Older releases take the scope as a positional
argument between the account and table, for example `clio get table company company employees`.

## Synopsis

Use `clio get table --help` to see the options for your installation. These options apply to the `--scope` form.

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

### Get the data from the `accounts` table

Check `clio get table --help` and choose one form. For the older installer build with positional scope, run

```sh
clio get table sysio.token sysio accounts
```

For the `--scope` form, run

```sh
clio get table sysio.token accounts --scope sysio
```

**Example output** for a local SYS balance on the older build. The KV API wraps each row in `key` and `value` fields, with `payer` when requested.

```json
{
  "rows": [{
      "balance": "75496.0000 SYS"
    }
  ],
  "more": false,
  "next_key": ""
}
```

### Check the RAM payer

Read the first page of employee records and inspect who pays for storage. For positional scope use `clio get table company company employees --show-payer`.

```sh
clio get table company employees --scope company --show-payer
```

With the current KV API, if `more` is true, use the returned `next_key` unchanged with `--lower` for the next forward page
or `--upper` for reverse iteration. A missing or repeated cursor leaves the result incomplete.
