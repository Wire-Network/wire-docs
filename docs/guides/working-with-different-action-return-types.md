---
id: working-with-different-action-return-types
description: Learn how to work with various return types including strings, integers, and structs in Wire smart contract actions.
tags:
  - guide
  - actions
  - return values
---

# Working with Different Action Return Types

## Prerequisites

- Before proceeding forward, ensure that **you have completed Getting Started section** and that you have followed [Getting Started Documentation Diagram](/docs/getting-started/getting-started-intro.md).
- This page assumes you are familiar with [Smart Contract Basics](/docs/smart-contract-development/smart-contract-basics).

:::warning[REMINDER]
Run builds as an ordinary user. Use [the wallet owner's shell](/docs/getting-started/manage-local-wallet-with-clio.md#prerequisites) for local signing. Return to your project directory after switching shells.
:::

## Steps

### 1\. Create a new directory for our contract

```sh
mkdir -p returndemo && cd returndemo
```

### 2\. Create the contract file `returndemo.cpp`

```cpp
#include <sysio/sysio.hpp>
#include <string>
#include <vector>

class [[sysio::contract]] returndemo : public sysio::contract {
public:
    using contract::contract;

    struct [[sysio::table]] tmp {
        uint32_t id = 1;
        std::vector<uint16_t> list{ 1, 2 };
    };

    [[sysio::action]]
    std::string rstring(const std::string & str) { 
        return str;   
    }

    [[sysio::action]]
    uint16_t ruint(uint16_t i) { 
        return i;     
    }

    [[sysio::action]]
    tmp rtmp() { 
        return tmp{}; 
    }
};
```

### 3\. Build the Contract

```sh
mkdir -p returndemo
cdt-cpp -abigen -contract returndemo -o returndemo/returndemo.wasm returndemo.cpp -I include
```

### 4\. Deploy the Contract

Before deploying, ensure you have an open wallet and account to deploy the contract to.  

:::note

In Wire ecosystem, deploying a smart contract requires an account; an account can own one smart contract instance and a smart contract instance must be deployed to an account. Each account functions as a distinct namespace for the contract, which means that the contract’s code and its state are encapsulated within that account.

:::

---

#### 4.1 Retrieve public key

Use the [public key from your local wallet](../getting-started/manage-local-wallet-with-clio.md#create-and-import-keys-into-your-wallet). Set `PUBLIC_KEY` again if you changed shells and check that the [wallet is unlocked](../getting-started/manage-local-wallet-with-clio.md#unlock-a-wallet).

```bash
export PUBLIC_KEY='replace-with-your-development-public-key'
```

#### 4.2. Create the account that we will deploy the contract to

```bash
clio create account sysio returndemo "${PUBLIC_KEY:?Set your development public key}" -p sysio@active
```

#### 4.3. Issue a contract policy to `returndemo` account

Compare `clio wallet keys` with `clio get account nodeownera` on your local network. Confirm issuer authority and [check for an existing policy](../api-reference/system-contracts/contracts/sysio.roa.md#check-an-existing-policy) before creating one. Adjust the RAM weight to fit the build and issue a missing grant only.

```sh
clio push action sysio.roa addpolicy '{"owner": "returndemo", "issuer": "nodeownera", "net_weight": "0.0100 SYS", "cpu_weight": "0.0100 SYS", "ram_weight": "1.0000 SYS", "time_block": 1, "network_gen": 0 }' -p nodeownera@active
```

#### 4.4 Deploy the compiled contract

Check the free RAM with `clio get account returndemo` before deploying from the project directory.

```bash
clio set contract returndemo ./returndemo -p returndemo@active
```

Now that our contract is deployed, we can interact with it using the `clio push action` command. Here are some examples:

```sh
clio push action returndemo rstring '{"str":""}'  -p returndemo@active
```

**Example Output:**

```console
executed transaction: ...
#    returndemo <= returndemo::rstring          {"str":""}
=>                                return value: ""
```

```sh
clio push action returndemo rstring '{"str":"test"}'  -p returndemo@active
```

**Example Output:**

```console
executed transaction: ...
#    returndemo <= returndemo::rstring          {"str":"test"}
=>                                return value: "test"
```

```sh
clio push action returndemo ruint '{"i":42}'  -p returndemo@active
```

**Example Output:**

```console
executed transaction: ...
#    returndemo <= returndemo::ruint            {"i":42}
=>                                return value: 42
```

The `rtmp` action output, returning a default `tmp` object, looks like this:

```sh
clio push action returndemo rtmp '{}'  -p returndemo@active
```

**Example Output:**

```console
executed transaction: ...
#         returndemo <= returndemo::rtmp        ""
=>                                return value: {"id":1,"list":[1,2]}
```

Clio truncates the displayed representation to the first 100 bytes and appends `...` if the result is longer.

```sh
clio push action returndemo rstring '{"str":"qqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqq"}'  -p returndemo@active
```

**Example Output:**

```console
executed transaction: ...
#    returndemo <= returndemo::rstring          {"str":"qqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqq...
=>                                return value: "qqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqq...
```

If only `return_value_hex_data` is present in the trace, Clio displays the return value in hexadecimal.

For example, the little-endian bytes of the `uint16_t` value 42 are shown as follows.

```console
=>                          return value (hex): 2a00
```
