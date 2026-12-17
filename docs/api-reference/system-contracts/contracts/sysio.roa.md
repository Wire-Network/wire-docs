---
id: sysio.roa
tags:
  - system contracts
  - ROA
---

# `sysio.roa`

## Overview

Node owners allocate CPU, NET and RAM to Wire accounts through resource policies.
Weights use units of 0.0001 SYS. A resource allocation does not credit a spendable token balance.
The issuer authorizes changes to its policies. A policy gives the recipient capacity.
Charging that account for another contract's storage can also require explicit `sysio.payer` authorization.

:::info
This reference covers resource policies on the [Sysio contract revision](https://github.com/Wire-Network/wire-sysio/blob/0de3803833b7776a6991475a625ce209a729bd4e/contracts/sysio.roa/sysio.roa.cpp).
Check the target ABI with `clio get abi sysio.roa`. The [Wire CLI 0.0.2 installer](../../../getting-started/install-dependencies.md) bundles a different contract. Its policy action fields match this reference, but its registration actions and tables differ.
:::

## Actions

### `activateroa`

`sysio.roa` authorizes activation once with `total_sys` (a positive four-decimal SYS asset) and
`bytes_per_unit` (uint64, RAM bytes per smallest SYS unit). The rate must be positive and divide the new-account RAM allocation evenly.

### `setbyteprice`

:::info
After activation, `sysio.roa` can change `bytes_per_unit` (uint64).
Existing policies retain their stored conversion rate when expanded or reduced.
:::

### Node owner registration

The contract allocates resources during registration. Check the deployed ABI for
`nodeownreg` and `regnodev2`. The internal `regnodeowner` helper is not a public action.
Privileged bootstrap registration is separate from the normal node-license flow.

### Check an existing policy

Look up the recipient (`owner`) within the node owner's scope (`issuer`). Run `clio get table --help` first. If it requires positional scope, use `clio get table sysio.roa nodeownera policies` instead of the `--scope` form below.
For example, inspect the local issuer and the recipient's resource limits.

```sh
clio get table sysio.roa policies --scope nodeownera
clio get account company
```

Use [the syntax for your clio version](../../tooling/clio/command-reference/get/table.md).
Check all pages before treating a policy as missing. If the row exists and its limits suffice,
skip the grant. If the read failed or a prior submission is uncertain, reconcile the row before retrying.

:::info[Size the deployment]
For a first deployment, budget [10 times the WASM byte count](https://github.com/Wire-Network/wire-sysio/blob/0de3803833b7776a6991475a625ce209a729bd4e/docs/roa-overview.md#a-developer-deploys-a-contract) plus the packed ABI, metadata and storage for rows. At 104 bytes per 0.0001 SYS, `1.0000 SYS` of RAM weight grants 1,040,000 bytes. Use your chain's rate for a new policy or the stored rate for an expansion. Recheck free RAM with `clio get account` before deployment.
:::

### `addpolicy`

Create one row for this issuer and owner. The recipient account must exist.
The issuer must be a registered node owner in the selected generation and have enough free SYS.
The issuer pays RAM for the policy row in the linked revision. [Earlier contracts](https://github.com/Wire-Network/wire-sysio/blob/ce0e5c75440e6ec8d533f1abd21e161bc547a04f/contracts/sysio.roa/sysio.roa.cpp) billed `sysio.roa`. Both require issuer authorization. Both creation and expansion reject unlimited RAM, and unlimited CPU or NET on non-system accounts. A duplicate fails. Use [`expandpolicy`](#expandpolicy)
to increase an existing allocation.

| Parameter | ABI type | Meaning |
| --- | --- | --- |
| `owner` | `name` | Recipient account |
| `issuer` | `name` | Authorizing node owner |
| `net_weight` | `asset` | NET allocation in SYS |
| `cpu_weight` | `asset` | CPU allocation in SYS |
| `ram_weight` | `asset` | RAM allocation in SYS |
| `time_block` | `uint32` | First block at which a reduction is permitted |
| `network_gen` | `uint8` | Generation in which to check the issuer's allocation |

Use nonnegative weights with at least one positive amount. System accounts accept only RAM.
Generation 0 and the weights in the tutorials are examples for a local development chain.

### `expandpolicy`

Send the same fields as `addpolicy` **except `time_block`**. Each weight is an increment.
Expansion preserves the existing term and requires available issuer capacity.
For example, to add only 0.1000 SYS of RAM weight to an existing development policy, use the following
arguments with the issuer's authorization.

```json
{
  "owner": "company",
  "issuer": "nodeownera",
  "net_weight": "0.0000 SYS",
  "cpu_weight": "0.0000 SYS",
  "ram_weight": "0.1000 SYS",
  "network_gen": 0
}
```

Recheck the row and the account's free RAM before deploying. Repeating a successful expansion allocates more SYS.

### `extendpolicy`

Supply `owner`, `issuer` and `new_time_block` (uint32). The new block must exceed
both the current block and the policy's existing `time_block`.

### `reducepolicy`

Use the six fields of `expandpolicy` with nonnegative amounts to subtract.
At or after `time_block`, each requested reduction must fit its current weight.
The contract reclaims only unused RAM in whole units at the stored rate.
Check the resulting allocation. The contract erases the policy when all three weights reach zero.

## Tables

---

### `nodeowners`

Each network generation scopes its node owners and their `SYS` allocations.

| Field Name      | Type       | Description                                                          |
|-----------------|------------|----------------------------------------------------------------------|
| `owner`         | `name`     | The account name of the Node Owner.                                  |
| `tier`          | `uint8_t`  | Indicates which tier the Node Owner belongs to.                      |
| `total_sys`     | `asset`    | Total amount of `SYS` allotted to the Node Owner based on their tier.|
| `allocated_sys` | `asset`    | Total `SYS` allocated across policies issued by the Node Owner.        |
| `allocated_bw`  | `asset`    | Total `SYS` allocated to CPU/NET across policies issued by the Node Owner.        |
| `allocated_ram` | `asset`    | Total `SYS` allocated to RAM across policies issued by the Node Owner.        |
| `network_gen`   | `uint8_t`  | Starts at 0 and increments each network expansion.          |

---

### `policies`

This table stores policies issued by Node Owners.

| Field Name       | Type       | Description                                                                         |
|------------------|------------|-------------------------------------------------------------------------------------|
| `owner`          | `name`     | The account name associated with this policy.                 |
| `issuer`          | `name`    | The account name of the Node Owner who issued this policy.                 |
| `cpu_weight`     | `asset`    | The amount of `SYS` allocated for CPU resources under this policy.                    |
| `net_weight`     | `asset`    | The amount of `SYS` allocated for NET under this policy.                |
| `ram_weight`     | `asset`    | The amount of `SYS` allocated for RAM under this policy.                              |
| `bytes_per_unit` | `uint64_t` | The number of bytes representing the smallest unit of SYS. |
| `time_block`     | `uint32_t` | The first block at which the issuer can reduce this policy. |

---

### `roastate`

The global `roastate` table stores a `roa_state` record.

| Field Name       | Type    | Description                                                                                             |
|------------------|---------|---------------------------------------------------------------------------------------------------------|
| `is_active`      | `bool`  | Flag used to determine if the ROA is ready to be used for resource management, typically activated as the last step in the Bios Boot sequence. |
| `total_sys`      | `asset` | Total `SYS` of the network.         |
| `bytes_per_unit` | `uint64_t` | The number of bytes representing the smallest unit of SYS. |
| `network_gen`    | `uint8_t` | Starts at 0 and increments each network expansion.           |

---

### `reslimit` (legacy)

Use `clio get account <owner>` to inspect effective resource limits. The
`policies` table shows one issuer's allocation. The CLI 0.0.2 bundle includes `reslimit`. The linked Sysio revision omits it.
