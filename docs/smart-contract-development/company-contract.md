---
sidebar_position: 3
id: company-contract
title: Create Company Contract
tags:
  - tutorial
  - smart contracts
  - C++
  - Wire CDT
description: Step-by-step guide to creating a company contract using Wire CDT
---


# Company Contract

## Overview

This page will guide you to creating and developing a simple contract using Wire CDT and C++ language. While prior knowledge of C++ is not necessary for this tutorial, we encourage you to familiarize yourself with the basics of C++ to enhance your understanding.

## Prerequisites

- Before proceeding forward, ensure that **you have completed Getting Started section** and that you have followed [Getting Started Documentation Diagram](/docs/getting-started/getting-started-intro.md).
- This page assumes you are familiar with [Smart Contract Basics](./smart-contract-basics.md).

:::warning[REMINDER]
Run build commands as your ordinary user. For local wallet operations only, use [the wallet owner's shell](../getting-started/manage-local-wallet-with-clio.md#prerequisites). Confirm `clio get info` matches your isolated chain before signing.
:::

## Step-by-Step Guide to Creating a *Company Contract* Smart Contract

### 1\. Set Up Your Contract Workspace

Navigate to a directory of your choice and create a new subdirectory for your contract, along with its content `include/` and `src/`.

```bash title="/your-contracts-workspace"
mkdir company-contract && cd company-contract && mkdir include src company && touch include/company.hpp src/company.cpp
```

Open `company-contract` in your preferred text editor to begin coding.

### 2\. Write the Contract Code

Declare the contract in `include/company.hpp` and define its actions in `src/company.cpp`.

- The `sysio/sysio.hpp` header file contains necessary classes and built-in utility functions for contract development.

```cpp title="/your-contracts-workspace/company-contract/include/company.hpp"
#pragma once

#include <sysio/sysio.hpp>
#include <string>

using namespace sysio;
```

***

#### 2.1. Define the `company` contract class

You can use either the simplified or the long syntax for defining contracts. In this tutorial we will be using primarily the short syntax for better readability. We would also define two actions `upsertemp()` and `getallemp()`.

```cpp title="/your-contracts-workspace/company-contract/include/company.hpp"
#pragma once

#include <sysio/sysio.hpp>
#include <string>

using namespace sysio;

// highlight-start
// Using short syntax for structs
CONTRACT company : public contract {
    public:
        using contract::contract;

    // Action to upsert (insert or update) an employee record
    ACTION upsertemp(name user, const std::string& name, const std::string& email, const std::string& status);

    // Action to retrieve and print all employee records
    ACTION getallemp();
};
// highlight-end
```

:::info

**Long syntax**

```cpp
// Using long syntax for structs
class [[sysio::contract("company")]] company : public contract {
public:
    using contract::contract;  // Inherits the base contract constructor.


};
```

:::

:::tip[LEARN]
The short syntax in C++ contracts, such as those used in the Wire blockchain framework, is possible due to the language’s support for preprocessor's directive like `#define`. This directive is a preprocessor command that creates *macros*, serving as symbolic names or aliases for code fragments. Before compilation, the preprocessor scans the source code and replaces these macros with their defined sequences. Essentially, `#define` allows developers to define constants, create function-like macros, or insert code snippets, improving readability and maintainability by eliminating repetitive code segments.

[Source code](https://github.com/Wire-Network/wire-cdt/blob/02f109063730ebc3d6d9ddda52a48be32d9cf4b8/libraries/sysiolib/contracts/sysio/contract.hpp)

```cpp title=wire-cdt/libraries/sysiolib/contracts/sysio/contract.hpp
#define CONTRACT class [[sysio::contract]]
```

:::
***

#### 2.2. Define the Employee Struct and Multi-Index Table

Within the `company` contract class, let's add a struct named `employee` to represent the table that holds individual employee records. We will define it with several fields:

 • `user`: The name of the employee, which will serve as the primary key for the table. It uniquely identifies each employee record.

 • `name`: A string that stores the full name of the employee.

 • `email`: A string representing the employee’s email address.

 • `status`: A string that indicates the current status of the employee within the organization. (e.g., “active”, “inactive").

The `primary_key()` function within the struct returns the `user.value`, which is the numeric representation of the user.
The multi_index container named `employee_index` is defined to manage the storage of these records. It allows for efficient storing, updating, and querying of employee data based on the primary key.

```cpp title="/your-contracts-workspace/company-contract/include/company.hpp"
#pragma once

#include <sysio/sysio.hpp>
#include <string>

using namespace sysio;

CONTRACT company : public contract {
    public:
        using contract::contract;

    // Action to upsert (insert or update) an employee record
    ACTION upsertemp(name user, const std::string& name, const std::string& email, const std::string& status);

    // Action to retrieve and print all employee records
    ACTION getallemp();

    // highlight-start
    private:
        // Employee struct representing a record in the employees table.
        TABLE employee {
            sysio::name user;
            std::string name;
            std::string email;
            std::string status;

            uint64_t primary_key() const { return user.value; }
        };
        // Type definition for the multi-index table handling employee records.
        using employee_index = sysio::multi_index<"employees"_n, employee>;
    // highlight-end
};
```

Next let's define the implementation for the actions `upsertemp` and `getallemp`.

#### 2.3. Defining the `upsertemp()` action

The employee authorizes changes to their row with `require_auth(user)`.
For this local exercise the contract pays RAM on inserts and updates. Charging a
different account for increased storage would require that payer's authorization.
Use only test data. Before allowing public writes, restrict who can create records
and bound field sizes so users cannot exhaust the contract's RAM.

```cpp title="/your-contracts-workspace/company-contract/src/company.cpp"
#include <sysio/print.hpp>
#include <company.hpp>


void company::upsertemp(name user, const std::string& name, const std::string& email, const std::string& status) {
    require_auth(user);

    // Access the table with `get_self()` as the scope
    employee_index emp_table(get_self(), get_self().value);

    // Find the record with PK matching the user
    auto employee_itr = emp_table.find(user.value);

    if (employee_itr == emp_table.end()) {
        // If no record is found, create a new one
        emp_table.emplace(get_self(), [&](auto& new_employee) {
            new_employee.user = user;
            new_employee.name = name;
            new_employee.email = email;
            new_employee.status = status;
        });
        print("Employee added: ", user);
    } else {
        // Modify the record if the user matches
        emp_table.modify(employee_itr, get_self(), [&](auto& mod_employee) {
            mod_employee.name = name;
            mod_employee.email = email;
            mod_employee.status = status;
        });
        print("Employee updated: ", user);
    } 
}
```

#### 2.4. Defining the `getallemp()` action

Use prefix increment (`++itr`). The KV-backed Wire CDT iterator deletes postfix increment. This small demonstration prints rows to the console. Use paginated table reads for a complete result.

```cpp title="/your-contracts-workspace/company-contract/src/company.cpp"
void company::getallemp() {
    employee_index emp_table(get_self(), get_self().value);
    for (auto itr = emp_table.begin(); itr != emp_table.end(); ++itr) {
        print("Employee ID: ", itr->user, ", Name: ", itr->name, ", Email: ", itr->email, ", Status: ", itr->status, "\n");
    }
}
```

### 3\. Compile the Contract

Compile your contract into WebAssembly (WASM) format using the Wire Contract Development Toolkit (CDT). This command also generates the ABI file in the `company` folder.

```bash
cdt-cpp -abigen -contract company -o company/company.wasm src/company.cpp -I include
```

### 4\. Deploy the Contract

Before deploying, ensure you have an open wallet and account to deploy the contract to.  

:::note

In Wire ecosystem, deploying a smart contract requires an account; an account can own one smart contract instance and a smart contract instance must be deployed to an account. Each account functions as a distinct namespace for the contract, which means that the contract’s code and its state are encapsulated within that account.

:::

***

#### 4.1 Retrieve public key

Use the [public key from your local wallet](../getting-started/manage-local-wallet-with-clio.md#create-and-import-keys-into-your-wallet). Set `PUBLIC_KEY` again if you changed shells and check that the [wallet is unlocked](../getting-started/manage-local-wallet-with-clio.md#unlock-a-wallet).

```bash
export PUBLIC_KEY='replace-with-your-development-public-key'
```

#### 4.2. Create the account that we will deploy the contract to

```bash
clio create account sysio company "${PUBLIC_KEY:?Set your development public key}" -p sysio@active
```

#### 4.3. Issue a contract policy to `company` account

Check the wallet's public keys against the issuer's authority.

```sh
clio wallet keys
clio get account nodeownera
```

These examples assume a local development chain where your wallet can authorize
`nodeownera@active` in generation 0. [Check the issuer's policies](../api-reference/system-contracts/contracts/sysio.roa.md#check-an-existing-policy)
first. Run `addpolicy` only for a missing row. For an existing row, skip the grant or
use `expandpolicy` for the extra capacity needed. Check the account's available RAM for code, ABI and employee rows. The following allocation is illustrative. The required amount depends on the compiled files and the chain's RAM conversion rate.

```sh
clio push action sysio.roa addpolicy '{"owner": "company", "issuer": "nodeownera", "net_weight": "0.0100 SYS", "cpu_weight": "0.0100 SYS", "ram_weight": "1.0000 SYS", "time_block": 1, "network_gen": 0}' -p nodeownera@active
```

#### 4.4. Deploy the compiled contract

Return to the project directory in the wallet owner's shell. Confirm sufficient free RAM with `clio get account company`.

```bash
clio set contract company ./company -p company@active
clio get abi company
```

Verify that the ABI contains `upsertemp`, `getallemp` and `employees`.
Then [insert and inspect employee records](./interacting-with-contracts/smart-contracts-clio.md).
