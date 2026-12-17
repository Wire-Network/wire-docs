---
id: how-to-return-values-from-actions
description: Learn how to implement and use return values from smart contract actions in Wire.
tags:
  - guide
  - actions
  - return values
---

# How to Return Values from Actions

## Overview

This article demonstrates how a smart contract developer implements return values from an action.

Use `return` with a serializable type supported by the contract ABI.

## Prerequisites

- Before proceeding forward, ensure that **you have completed Getting Started section** and that you have followed [Getting Started Documentation Diagram](/docs/getting-started/getting-started-intro.md).
- This page assumes you are familiar with [Smart Contract Basics](/docs/smart-contract-development/smart-contract-basics).

:::warning[REMINDER]
Run builds as an ordinary user. Use [the wallet owner's shell](/docs/getting-started/manage-local-wallet-with-clio.md#prerequisites) for local signing. Return to your project directory after switching shells.
:::

## Steps

### Create the project

```sh
mkdir namecheck-contract && cd namecheck-contract && mkdir include src namecheck && touch include/namecheck.hpp && touch src/namecheck.cpp
```

### Write the code

In the `include/namecheck.hpp` file, define the `namecheck` contract and the `action_response` structure. The `action_response` structure contains two data members: `id` of type `uint16_t` and `status` of type `std::pair<int, std::string>`.

```cpp title="include/namecheck.hpp"
#pragma once
#include <sysio/sysio.hpp>
#include <sysio/print.hpp>

#include <utility>
#include <string>

using namespace sysio;

 struct action_response {
   uint16_t id;
   std::pair<int, std::string> status;

};

class [[sysio::contract("namecheck")]] namecheck : public contract {
public:
   using contract::contract;

   /**
    * checkwithrv — Validate the supplied name.
    *
    * @param nm  The name to compare against.
    * @return  
    */
   [[sysio::action]]
   action_response checkwithrv( name nm );
};
```

In the `src/namecheck.cpp` file, implement the `checkwithrv` action. The action takes a name as input and returns an instance of the `action_response` structure.

```cpp title="src/namecheck.cpp"
#include "namecheck.hpp"

[[sysio::action]]
action_response namecheck::checkwithrv( name nm ) {
   print_f("Name : %\n", nm);

    // create instance of the action response structure
   action_response results;
   // initialize its data members
   results.id = 1;

   if (nm == "hello"_n) {
      results.status = { 0, "Validation has passed." };
   } else {
      results.status = { 1, "Input param `name` is not \"hello\"." };
   }

  // use return statement
  return results; // the `set_action_return_value` intrinsic is invoked automatically here 
}
```

### Build & Deploy the contract

#### Build

```sh
cdt-cpp -abigen -contract namecheck -I ./include -o ./namecheck/namecheck.wasm src/namecheck.cpp
```

#### Create an account

Return to the project directory in the wallet owner's shell. Set `PUBLIC_KEY` to a development public key from that wallet.

```sh
clio create account sysio namecheck "${PUBLIC_KEY:?Set your development public key}" -p sysio@active
```

#### Issue a policy

[Check the policy](../api-reference/system-contracts/contracts/sysio.roa.md#check-an-existing-policy) first. Check issuer authority and adjust the sample RAM weight to fit the contract. Only issue a missing grant.

```sh
clio push action sysio.roa addpolicy '{"owner": "namecheck", "issuer": "nodeownera", "net_weight": "0.0100 SYS", "cpu_weight": "0.0100 SYS", "ram_weight": "1.0000 SYS", "time_block": 1, "network_gen": 0 }' -p nodeownera@active
```

#### Deploy

Verify the free RAM with `clio get account namecheck` before deploying.

```sh
clio set contract namecheck ./namecheck -p namecheck@active
```

### Invoke the actions

To invoke the `checkwithrv` action, use the `clio` CLI tool.

```sh
clio push action namecheck checkwithrv '["hello"]' -p namecheck@active
```

**Example Output:**

```sh
executed transaction: ...  104 bytes  200 us
#     namecheck <= namecheck::checkwithrv     {"nm":"hello"}
=>                                return value: {"id":1,"status":{"first":0,"second":"Validation has passed."}}
```

Try with a different name:

```sh
clio push action namecheck checkwithrv '["world"]' -p namecheck@active
```

**Example Output:**

```sh
executed transaction: ...  104 bytes  200 us
#     namecheck <= namecheck::checkwithrv     {"nm":"world"}
=>                                return value: {"id":1,"status":{"first":1,"second":"Input param `name` is not \"hello\"."}}
```

Notice the different return values based on the input

<!-- :::info
The action return values are only available to clients sending the action via the RPC API. Currently, there is no support for an inline action to be able to use the return value, because inline actions don't execute synchronously.
::: -->
