---
sidebar_position: 3
id: hello-world-contract-short
title: "Quick Start: Hello World Contract"
tags:
  - tutorial
  - smart contracts
  - hello world
  - getting started
description: A quick start guide to deploying your first Hello World smart contract
---

<!-- # Hello World Contract -->

## Prerequisites

- Before proceeding forward, ensure that **you have completed Getting Started section** and that you have followed [Getting Started Documentation Diagram](/docs/getting-started/getting-started-intro.md).
- This page assumes you are familiar with [Smart Contract Basics](./smart-contract-basics.md).

:::warning[REMINDER]
Run build commands as your ordinary user. For local wallet operations only, use [the wallet owner's shell](../getting-started/manage-local-wallet-with-clio.md#prerequisites). Confirm `clio get info` matches your isolated chain before signing.
:::

## Steps

### 1. Clone the Contract Repository

Start by cloning the existing GitHub repository containing the Hello World contract to your local environment:

```bash
git clone https://github.com/Wire-Network/guides.git && cd guides/hello-world-contract
```

Then open the code into your favorite code editor and inspect the files.

### 2. Compile the Contract

Review `build.sh` before running it. The script clears the `hello/` output directory, then compiles the contract with Wire CDT. The initial local exercise assumes `require_auth(user)` is commented out in `src/hello.cpp`.

```bash
./build.sh
```

Upon successful compilation, you will see a `hello` folder with `hello.abi` and `hello.wasm` files.

<!-- ![compiled-dir](/img/compiled-dir.png) -->

```sh title="hello-world-contract/"
|   ....
├── hello           
│   ├── hello.abi
│   └── hello.wasm
|   ...
```

### 3. Deploy the Contract

Use the [public key from your local wallet](../getting-started/manage-local-wallet-with-clio.md#create-and-import-keys-into-your-wallet). Set `PUBLIC_KEY` again if you changed shells and check that the [wallet is unlocked](../getting-started/manage-local-wallet-with-clio.md#unlock-a-wallet).

#### 3.1. Create an account using `clio`

```bash
clio create account sysio hello "${PUBLIC_KEY:?Set your development public key}" -p sysio@active
```

This command enables the `sysio` system account to create a new account named `hello` on the Wire blockchain. The `-p sysio@active` specifies that the active permission of the `sysio` account is used to authorize the account creation.

#### 3.2. Issue a contract policy to `hello` account

Check the wallet's public keys against the issuer's authority.

```sh
clio wallet keys
clio get account nodeownera
```

These examples assume a local development chain where your wallet can authorize
`nodeownera@active` in generation 0. [Check the issuer's policies](../api-reference/system-contracts/contracts/sysio.roa.md#check-an-existing-policy)
first. Run `addpolicy` only for a missing row. For an existing row, skip the grant or
use `expandpolicy` for the extra capacity needed.

```sh
clio push action sysio.roa addpolicy '{"owner": "hello", "issuer": "nodeownera", "net_weight": "0.0100 SYS", "cpu_weight": "0.0100 SYS", "ram_weight": "1.0000 SYS", "time_block": 1, "network_gen": 0}' -p nodeownera@active
```

#### 3.3. Run deploy script

Inspect `deploy.sh` first. Run `./deploy.sh` only if it uses the same local chain, account and authorization as the command below and your ordinary user owns the wallet. For the installer's root wallet, run the Clio command directly. Choose one method.

Return to the project directory in the wallet owner's shell. Confirm sufficient free RAM with `clio get account hello`.

```bash
clio set contract hello ./hello -p hello@active
```

### 4. Push a Transaction

#### 4.1. Create `bob`'s account (if not already created)

Use the [development accounts](../getting-started/create-development-accounts.md) guide
to create `bob` and `alice` if missing. Ensure your local wallet can authorize both.

For example, if `bob` is missing, run

```bash
clio create account sysio bob "${PUBLIC_KEY:?Set your development public key}" -p sysio@active
```

#### 4.2. Issue a policy to `bob` if needed

The final step tests both accounts. On a chain that bills `hello` for `hi`, these signer grants are optional. Check the policies first and run only the commands your chain requires.

```bash
clio push action sysio.roa addpolicy '{"owner": "bob", "issuer": "nodeownera", "net_weight": "0.0100 SYS", "cpu_weight": "0.0100 SYS", "ram_weight": "0.1000 SYS", "time_block": 1, "network_gen": 0}' -p nodeownera@active
clio push action sysio.roa addpolicy '{"owner": "alice", "issuer": "nodeownera", "net_weight": "0.0100 SYS", "cpu_weight": "0.0100 SYS", "ram_weight": "0.1000 SYS", "time_block": 1, "network_gen": 0}' -p nodeownera@active
```

#### 4.3. Invoke the `hi` action

Invoke the `hi` action within the contract:

```bash
clio push action hello hi '["bob"]' -p bob@active
```

This command triggers the `hi` action for the user `bob`, and if authorized by `bob`, it prints "Hello, bob".

![bob-says-hi](/img/clio-push-action-hello.png)

Repeat the same passing "alice" as data to the action and using the same permissions:

```bash
clio push action hello hi '["alice"]' -p bob@active
```

![bob-invoke-with-alice](/img/clio-push-action-hello-2.png)

### 5. Change the contract code

Enable the following check in `src/hello.cpp`. Leave it enabled when deploying to another chain.

```cpp title="hello.cpp"
#include <hello.hpp>


void hello::hi(name user) {
    // highlight-start
    require_auth(user);
    // highlight-end  
    print("Hello, ", user);
}

```

Rebuild as your ordinary user and repeat step 3.3 from the project directory for the same local account. Skip account creation and the existing grants. Repeat the mismatched call to test rejection.

```bash
clio push action hello hi '["alice"]' -p bob@active
```

This will result in an authorization error since `bob` is trying to execute an action that requires `alice`'s permission.

CLI output:

![missing-authority](/img/missing-authority.png)

Now match the action argument and signer. The contract should print `Hello, alice`.

```bash
clio push action hello hi '["alice"]' -p alice@active
```

<!-- ## Bonus ⭐️

### Inspect the contract on Wire Hub Block Explorer

Feel free to explore your contract on [Wire Hub Block Explorer](https://hub.wire.network). Use this [guide](/docs/wire-hub/connect-to-a-rpc.md) to connect to your chain and inspect the contract. -->
