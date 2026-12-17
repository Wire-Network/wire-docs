---
title: Build and Deploy System Contracts
tags:
  - system contracts
  - deployment
---

# Build and Deploy System Contracts

## Prerequisites

- Use a disposable local node with compatible Sysio, CDT and system contract revisions. The [Wire CLI 0.0.2 installer](/docs/getting-started/install-dependencies.md) targets an older runtime. Its documented build lacks the KV imports used by the linked system contracts. Keep the installer's bundled contracts with that build.
- Use the wallet's development public key and [check resources](./contracts/sysio.roa.md#check-an-existing-policy) for each test account.

:::warning[REMINDER]
Sign in the [wallet owner's shell](/docs/getting-started/manage-local-wallet-with-clio.md#prerequisites) with authority over `sysio`.
:::

```sh
clio create account sysio testerbios "${PUBLIC_KEY:?Set your development public key}" -p sysio@active
```

:::info
Repeat for the other test accounts you need. These commands test uploading code and ABIs only. Deploying code to test accounts does not grant system privileges or bootstrap a network.
:::

:::danger[WARNING]
Never reuse local development keys on a production account.
:::

## Build

Follow the [Sysio contract build instructions](https://github.com/Wire-Network/wire-sysio/blob/0de3803833b7776a6991475a625ce209a729bd4e/contracts/README.md#building) for the selected revision as an ordinary user.

### Post-build check

Locate the matching `.wasm` and `.abi` in each contract's build directory. Substitute those directories in the commands below.

## Deployment

To deploy a contract, simply use the  [`clio set contract [OPTIONS]`](../tooling/clio/command-reference/set/set-contract.md) command, pointing to the appropriate directory for that specific contract.

### Deploy `sysio.bios`

```sh
clio set contract testerbios /path/to/sysio.contracts/build/contracts/sysio.bios/ -p testerbios
```

### Deploy `sysio.msig`

```sh
clio set contract testermsig /path/to/sysio.contracts/build/contracts/sysio.msig/ -p testermsig
```

### Deploy `sysio.system`

```sh
clio set contract testersystem /path/to/sysio.contracts/build/contracts/sysio.system/ -p testersystem
```

### Deploy `sysio.token`

```sh
clio set contract testertoken /path/to/sysio.contracts/build/contracts/sysio.token/ -p testertoken
```

### Deploy `sysio.wrap`

```sh
clio set contract testerwrap /path/to/sysio.contracts/build/contracts/sysio.wrap/ -p testerwrap
```
