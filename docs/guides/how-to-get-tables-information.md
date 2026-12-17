---
id: how-to-get-tables-information
description: Learn how to query data from smart contract multi-index tables using clio get table command.
tags:
  - guide
  - tables
  - clio
---

# Get Table Information

## Overview

This guide explains how to query data from a smart contract's multi-index table using the `clio get table` command.

## Prerequisites

* Install the currently supported version of `clio`

:::info
| The `clio` tool is bundled with the Wire software. [Installing Wire Core](/docs/getting-started/install-dependencies.md) will also install the clio tool.
:::

Table reads use the chain RPC and require no wallet unlock.

* Understand the following:
  * What is an [account](/docs/introduction/glossary.md#account). See also [Accounts and Permissions](/docs/smart-contract-development/accounts-permissions.md)
  * What is a [table](/docs/introduction/glossary.md#tables) and understanding [scope](/docs/smart-contract-development/state-data.md#scope).

## Command

```sh
clio get table <contract> <table> [--scope <scope>]
```

### Parameters

| Parameter | Description |
|-----------|-------------|
| `contract` | The account name where the contract is deployed |
| `scope` | The scope for a scoped table |
| `table` | The name of the table to query |

## Example

After deploying the [Company contract](../smart-contract-development/company-contract.md),
read up to three employee records in the contract's own scope.

```sh
clio get table company employees --scope company --limit 3
```

The result can be empty until you insert an employee. Follow the
[CLI reference](../api-reference/tooling/clio/command-reference/get/table.md)
for continuation keys and older versions that take a positional scope.

## Reference

* [clio get table](/docs/api-reference/tooling/clio/command-reference/get/table.md)
