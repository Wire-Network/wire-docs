---
sidebar_position: 2
id: smart-contracts-clio
title: Using clio
tags:
  - clio
  - smart contracts
  - transactions
  - tutorial
description: Using clio to push transactions to a contract
---

# Smart Contract Interactions using `clio`

## Overview

In the article you’ll learn how to execute actions on a contract with the `clio` tool. It guides you through inserting and updating records, checking updates, and testing out behavior on unauthorized change attempt.

## Prerequisites

- [Installation and Development Environment Setup](../../getting-started/install-dependencies.md)
- [Company contract tutorial](../company-contract.md)
- Two new accounts `jack` and `nick`

:::warning[REMINDER]
Use [the local wallet owner's shell](../../getting-started/manage-local-wallet-with-clio.md#prerequisites) and confirm the chain with `clio get info` before signing.
:::

Use the [public key from your local wallet](../../getting-started/manage-local-wallet-with-clio.md#create-and-import-keys-into-your-wallet). Set `PUBLIC_KEY` again if you changed shells and check that the [wallet is unlocked](../../getting-started/manage-local-wallet-with-clio.md#unlock-a-wallet).

```sh
clio create account sysio jack "${PUBLIC_KEY:?Set your development public key}" -p sysio@active
clio create account sysio nick "${PUBLIC_KEY:?Set your development public key}" -p sysio@active
```

## Steps

### Step 1: Insert a record

[Check the local policies](../../api-reference/system-contracts/contracts/sysio.roa.md#check-an-existing-policy)
before granting resources to `jack` or `nick`. Signer grants are optional when the network bills `company` for these calls. Issue only missing grants if needed. The
contract pays for row storage, so these calls need the employee's active
authority without an additional `-P` payer.

```bash
clio push action sysio.roa addpolicy '{"owner": "jack", "issuer": "nodeownera", "net_weight": "0.0100 SYS", "cpu_weight": "0.0100 SYS", "ram_weight": "0.0010 SYS", "time_block": 1, "network_gen": 0 }' -p nodeownera@active
```

Now, let’s have `jack` insert or update his own record.

```bash
clio push action company upsertemp '["jack", "Jack Sparrow", "jack@example.com", "active"]' -p jack@active
```

```sh
executed transaction: 6761530f000a2a98bdb002f41c1905e5e3e234031ee54077bcfb47c57b16f2c9  192 bytes  209 us
#       company <= company::upsertemp           {"user":"jack","name":"Jack Sparrow","email":"jack@example.com","status":"active"}
>> Employee added: jack
```

You could use block explorer to inspect the table and the transactions.

![be-table-check](/img/be-table-check.png)

### Step 2: Perform an update

Next, we update Jack’s record,

```bash
clio push action company upsertemp '["jack", "Jack Nicholson", "jack@example.com", "active"]' -p jack@active
```

```sh
executed transaction: 6191f41a4363ef21a15a705d8d3ab0e4dfb5fb0b7640cccfb930b9a3caf0867b  194 bytes  196 us
#       company <= company::upsertemp           {"user":"jack","name":"Jack Nicholson","email":"jack@example.com","status":"active"}
>> Employee updated: jack
warning: transaction executed locally, but may not be confirmed by the network yet         ] 
```

Post-Action Check:

- Inspect Logs to ensure the update was executed.
- Inspect Table to see Jack's updated record.

### Step 3: Retrieve all users

```bash
clio push action company getallemp '[]' -p jack@active
```

The action has no arguments. Its output may be truncated.

![retrieve-records](/img/get-all.png)

### Step 4: Attempt unauthorized transaction

```bash
clio push action company upsertemp '["nick", "Nick Fury", "nick@example.com", "active"]' -p jack@active
```

This should fail since Jack should not be able to add records for other users because the contract enforces proper authorization via `require_auth()`.

```sh
error 2026-03-17T15:37:05.561136 clio                  main.cpp:735   print_result         ] 3090004 missing_auth_exception: Missing required authority
missing authority of nick
    missing authority of nick
    nodeop  apply_context.cpp:291 require_authorization
company <= company::upsertemp pending console output: 
    company <= company::upsertemp pending console output: 
    nodeop  apply_context.cpp:118 exec_one
```

To let Nick insert his own record, first give `nick` a policy if needed.

```bash
clio push action sysio.roa addpolicy '{"owner": "nick", "issuer": "nodeownera", "net_weight": "0.0100 SYS", "cpu_weight": "0.0100 SYS", "ram_weight": "0.1000 SYS", "time_block": 1, "network_gen": 0}' -p nodeownera@active
```

Then execute the following command to insert Nick's record:

```bash
clio push action company upsertemp '["nick", "Nick Fury", "nick@example.com", "active"]' -p nick@active
```

```sh
executed transaction: 6191f41a4363ef21a15a705d8d3ab0e4dfb5fb0b7640cccfb930b9a3caf0867b  194 bytes  196 us
#       company <= company::upsertemp           {"user":"nick","name":"Nick Fury","email":"nick@example.com","status":"active"}
>> Employee added: nick
warning: transaction executed locally, but may not be confirmed by the network yet         ] 
```

Run `clio get table --help` first. If it requires positional scope, use `clio get table company company employees --show-payer` instead of the command below.

Verify both rows in the [table](../../api-reference/tooling/clio/command-reference/get/table.md).
Check that the RAM payer is `company` for rows created by this contract.

```sh
clio get table company employees --scope company --show-payer
```
