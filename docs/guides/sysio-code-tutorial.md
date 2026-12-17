---
id: sysio-code-tutorial
title: sysio.code Tutorial
description: Learn how to use the sysio.code permission to enable inline actions in your smart contracts.
tags:
  - guide
  - smart contracts
  - tutorial
---

## Overview

The `sysio.code` permission is used to allow a contract account to execute inline actions using its active permission.

## What is `sysio.code`?

Sysio checks an inline action's requested authority using the executing contract's `sysio.code` permission. In this example, `inlinectr` calls itself with `inlinectr@active`. The name `alice` is input only.

## Prerequisites

* Install the currently supported version of `clio`.

:::note
| The `clio` tool is bundled with the Wire software. [Installing Wire Sysio](/docs/getting-started/install-dependencies.md) will install the `clio` and `kiod` command line tools.
:::

* You have access to a local Wire node.
* Your wallet can authorize `sysio@active` and `nodeownera@active` on your isolated local chain.
* Set `PUBLIC_KEY` to your [development public key](/docs/getting-started/manage-local-wallet-with-clio.md#create-and-import-keys-into-your-wallet).
* You are familiar with the basic `clio set account` commands. For reference, see [set account](/docs/api-reference/tooling/clio/command-reference/set/set-account.md).

:::warning[REMINDER]
Run builds as an ordinary user. Use [the wallet owner's shell](/docs/getting-started/manage-local-wallet-with-clio.md#prerequisites) for local signing. Return to your project directory after switching shells.
:::

## Step 1: Check the Current Permission

Use a new contract account for this exercise.

```sh
clio create account sysio inlinectr "${PUBLIC_KEY:?Set your development public key}" -p sysio@active
```

[Check for an existing policy](../api-reference/system-contracts/contracts/sysio.roa.md#check-an-existing-policy). Issue a missing grant only. This example assumes generation 0.

```sh
clio push action sysio.roa addpolicy '{"owner": "inlinectr", "issuer": "nodeownera", "net_weight": "0.0100 SYS", "cpu_weight": "0.0100 SYS", "ram_weight": "1.0000 SYS", "time_block": 1, "network_gen": 0 }' -p nodeownera@active
```

Check the current permissions and free RAM before adding an authority.

```shell
clio get account inlinectr
```

## Step 2: Add sysio.code permission to `inlinectr`'s account

Only grant this authority to code you trust. If `inlinectr@sysio.code` is missing from `active`, add it with the following command.

```shell
clio set account permission inlinectr active --add-code -p inlinectr@active
```

**Arguments:**

* `inlinectr` is the account you want to update.
* `active` is the permission where you want to add `sysio.code`.
* `--add-code` gives the contract code enough weight to meet the permission threshold.
* `-p inlinectr@active` authorizes the transaction using the account’s active permission.

**Example Output:**

```shell
executed transaction: ...
#         sysio <= sysio::updateauth            {"account":"inlinectr","permission":"active","parent":"owner", ... }
```

## Step 3: Verify the Permission Update

After adding the permission, run the following:

```shell
clio get account inlinectr
```

Check that the `active` permission now lists `sysio.code`.

```txt
permissions:
     owner     1:    1 <your public key>
        active     1:    1 <your public key>, 1 inlinectr@sysio.code
```

## Step 4: Deploy a Contract That Uses Inline Actions

Create a simple contract that sends an inline action back to the same account.

```sh
mkdir -p inline-contract && touch inline-contract/inlinecontract.cpp && cd inline-contract
```

Add the following code to `inlinecontract.cpp`:

```cpp
#include <sysio/sysio.hpp>

using namespace sysio;

class [[sysio::contract]] inlinecontract : public contract {
public:
   using contract::contract;

   [[sysio::action]]
   void testinl(name user) {
      require_auth(get_self());
      action(
         permission_level{ get_self(), "active"_n },
         get_self(),
         "inlinecall"_n,
         std::make_tuple(user)
      ).send();
   }

   [[sysio::action]]
   void inlinecall(name user) {
      require_auth(get_self());
      print("Inline action executed for: ", user);
   }
};
```

### Build the Contract

Compile the contract using the Wire CDT. Run:

```sh
mkdir -p inlinecontract
cdt-cpp -abigen -contract inlinecontract -o inlinecontract/inlinecontract.wasm inlinecontract.cpp -I include
```

### Deploy the Contract

Return to the project directory in the wallet owner's shell. Check `clio get account inlinectr` again and [compare free RAM with the build](../api-reference/system-contracts/contracts/sysio.roa.md#check-an-existing-policy). Expand the existing policy if needed before deploying.

```sh
clio set contract inlinectr ./inlinecontract -p inlinectr@active
```

## Step 5: Check the Contract Account's sysio.code Permission

Verify the permission from step 2 on the account where you deployed the contract.

```sh
clio get account inlinectr
```

You should see `inlinectr@sysio.code` listed under the `active` permission.

## Step 6: Test the Inline Actions

Now that your contract is deployed with inline action capability, test it by pushing actions.

### Execute the `testinl` Action

The `testinl` action triggers an inline call to the `inlinecall` action. To test, run:

```sh
clio push action inlinectr testinl '["alice"]' -p inlinectr@active
```

Look for `testinl` followed by `inlinecall`. The greeting appears when contract console output is enabled.

```sh

executed transaction: ...
#     inlinectr <= inlinectr::testinl           {"user":"alice"}
#     inlinectr <= inlinectr::inlinecall        {"user":"alice"}
>> Inline action executed for: alice
warning: transaction executed locally, but may not be confirmed by the network yet         ] 
```

If you added the grant for this exercise, check that your key alone still satisfies `active` and remove the grant with `clio set account permission inlinectr active --remove-code -p inlinectr@active`.
