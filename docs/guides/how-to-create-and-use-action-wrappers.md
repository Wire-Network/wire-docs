---
id: how-to-create-and-use-action-wrappers
description: Learn how to create and use action wrappers for type-safe inline action calls in Wire smart contracts.
tags:
  - guide
  - actions
  - wrappers
---

# How to Create and Use Action Wrappers

## Overview

This guide provides instructions to create and use an action wrapper in a smart contract. Action wrappers are a convenient way to call actions on other contracts from within your smart contract, providing type safety and a cleaner interface compared to direct action calls. Here the contract calls itself. For a different destination, use its account and matching ABI as in the [CDT cross-contract example](https://github.com/Wire-Network/wire-cdt/blob/7bdd92a98c5325d969ff898cd2f537de247c825e/examples/send_inline/src/send_inline.cpp).

## Prerequisites

- Before proceeding forward, ensure that **you have completed Getting Started section** and that you have followed [Getting Started Documentation Diagram](/docs/getting-started/getting-started-intro.md).
- This page assumes you are familiar with [Smart Contract Basics](/docs/smart-contract-development/smart-contract-basics).

- A fresh `multiindex` account on your isolated local chain. Set `PUBLIC_KEY` to a development public key from your wallet.

:::warning[REMINDER]
Use the [wallet owner's shell](../getting-started/manage-local-wallet-with-clio.md#prerequisites) for signing. Build as your ordinary user and return to the project directory after changing shells.
:::

```sh
clio create account sysio multiindex "${PUBLIC_KEY:?Set your development public key}" -p sysio@active
```

[Check the policy](../api-reference/system-contracts/contracts/sysio.roa.md#check-an-existing-policy) first. Only the issuer can add a missing grant. Adjust this generation 0 example to fit your build.

```sh
clio push action sysio.roa addpolicy '{"owner": "multiindex", "issuer": "nodeownera", "net_weight": "0.0100 SYS", "cpu_weight": "0.0100 SYS", "ram_weight": "1.0000 SYS", "time_block": 1, "network_gen": 0 }' -p nodeownera@active
```

## Contract Code

This tutorial adapts the [multi_index example contract](https://github.com/Wire-Network/wire-cdt/tree/7bdd92a98c5325d969ff898cd2f537de247c825e/examples/multi_index_example) for a local chain. The scaffold below writes these two files.

```cpp title="multi_index_example.hpp"
#pragma once

#include <sysio/sysio.hpp>
#include <sysio/action.hpp>
using namespace sysio;

class [[sysio::contract]] multi_index_example : public contract {
public:
    multi_index_example(name receiver, name code, datastream<const char*> ds);

    struct [[sysio::table]] test_table {
        name     test_primary;
        name     secondary;
        uint64_t datum;

        uint64_t primary_key() const { return test_primary.value; }
        uint64_t by_secondary() const { return secondary.value; }
    };

    using test_tables = multi_index<"testtaba"_n, test_table,
        indexed_by<"secid"_n,
            const_mem_fun<test_table, uint64_t, &test_table::by_secondary>
        >
    >;

    test_tables testtab;

    [[sysio::action]] void set(name user);
    [[sysio::action]] void print(name user);
    [[sysio::action]] void bysec(name secid);
    [[sysio::action]] void mod(name user, uint32_t n);
    [[sysio::action]] void del(name user);

    using set_action = sysio::action_wrapper<"set"_n, &multi_index_example::set>;
    using mod_action = sysio::action_wrapper<"mod"_n, &multi_index_example::mod>;
};
```

```cpp title="multi_index_example.cpp"
#include "multi_index_example.hpp"

using namespace sysio;

multi_index_example::multi_index_example(name receiver, name code, datastream<const char*> ds)
    : contract(receiver, code, ds), testtab(receiver, receiver.value) {}

[[sysio::action]]
void multi_index_example::set(name user) {
    require_auth(get_self());
    auto itr = testtab.find(user.value);
    if (itr == testtab.end()) {
        testtab.emplace(_self, [&](auto& u) {
            u.test_primary = user;
            u.secondary    = "second"_n;
            u.datum        = 0;
        });
    }
}

[[sysio::action]]
void multi_index_example::print(name user) {
    check(testtab.find(user.value) != testtab.end(), "user not in table");
    auto itr = testtab.find(user.value);
    print_f("Test Table: {%, %, %}\n",
            itr->test_primary,
            itr->secondary,
            itr->datum);
}

[[sysio::action]]
void multi_index_example::bysec(name secid) {
    auto idx = testtab.get_index<"secid"_n>();
    for (auto itr = idx.begin(); itr != idx.end(); ++itr) {
        sysio::print(itr->test_primary);
        sysio::print("\n");
    }
}

[[sysio::action]]
void multi_index_example::mod(name user, uint32_t n) {
    require_auth(get_self());
    auto itr = testtab.find(user.value);
    check(itr != testtab.end(), "user not in table");
    testtab.modify(itr, _self, [&](auto& row) {
        row.secondary = user;
        row.datum     = n;
    });
}

[[sysio::action]]
void multi_index_example::del(name user) {
    require_auth(get_self());
    auto itr = testtab.find(user.value);
    if (itr == testtab.end()) {
        sysio::print("user does not exist in table\n");
        return;
    }
    testtab.erase(itr);
}

SYSIO_DISPATCH(multi_index_example, (set)(print)(bysec)(mod)(del));
```

Here is a quick `setup.sh` script to scaffold the project and add necessary scripts:

```sh title="setup.sh"
#!/usr/bin/env bash
set -euo pipefail

echo "Creating project structure and source files…"

PROJECT_DIR="action_wrappers_tutorial"
mkdir "${PROJECT_DIR}"
mkdir -p "${PROJECT_DIR}/include" "${PROJECT_DIR}/src" "${PROJECT_DIR}/build/multi_index_example"

# Write include file
cat > "${PROJECT_DIR}/include/multi_index_example.hpp" << 'EOF'
#pragma once

#include <sysio/sysio.hpp>
#include <sysio/action.hpp>
using namespace sysio;

class [[sysio::contract]] multi_index_example : public contract {
public:
    multi_index_example(name receiver, name code, datastream<const char*> ds);

    struct [[sysio::table]] test_table {
        name     test_primary;
        name     secondary;
        uint64_t datum;

        uint64_t primary_key() const { return test_primary.value; }
        uint64_t by_secondary() const { return secondary.value; }
    };

    using test_tables = multi_index<"testtaba"_n, test_table,
        indexed_by<"secid"_n,
            const_mem_fun<test_table, uint64_t, &test_table::by_secondary>
        >
    >;

    test_tables testtab;

    [[sysio::action]] void set(name user);
    [[sysio::action]] void print(name user);
    [[sysio::action]] void bysec(name secid);
    [[sysio::action]] void mod(name user, uint32_t n);
    [[sysio::action]] void del(name user);

    using set_action = sysio::action_wrapper<"set"_n, &multi_index_example::set>;
    using mod_action = sysio::action_wrapper<"mod"_n, &multi_index_example::mod>;
};
EOF

# Write source file
cat > "${PROJECT_DIR}/src/multi_index_example.cpp" << 'EOF'
#include "multi_index_example.hpp"

using namespace sysio;

multi_index_example::multi_index_example(name receiver, name code, datastream<const char*> ds)
    : contract(receiver, code, ds), testtab(receiver, receiver.value) {}

[[sysio::action]]
void multi_index_example::set(name user) {
    require_auth(get_self());
    auto itr = testtab.find(user.value);
    if (itr == testtab.end()) {
        testtab.emplace(_self, [&](auto& u) {
            u.test_primary = user;
            u.secondary    = "second"_n;
            u.datum        = 0;
        });
    }
}

[[sysio::action]]
void multi_index_example::print(name user) {
    check(testtab.find(user.value) != testtab.end(), "user not in table");
    auto itr = testtab.find(user.value);
    print_f("Test Table: {%, %, %}\n",
            itr->test_primary,
            itr->secondary,
            itr->datum);
}

[[sysio::action]]
void multi_index_example::bysec(name secid) {
    auto idx = testtab.get_index<"secid"_n>();
    for (auto itr = idx.begin(); itr != idx.end(); ++itr) {
        sysio::print(itr->test_primary);
        sysio::print("\n");
    }
}

[[sysio::action]]
void multi_index_example::mod(name user, uint32_t n) {
    require_auth(get_self());
    auto itr = testtab.find(user.value);
    check(itr != testtab.end(), "user not in table");
    testtab.modify(itr, _self, [&](auto& row) {
        row.secondary = user;
        row.datum     = n;
    });
}

[[sysio::action]]
void multi_index_example::del(name user) {
    require_auth(get_self());
    auto itr = testtab.find(user.value);
    if (itr == testtab.end()) {
        sysio::print("user does not exist in table\n");
        return;
    }
    testtab.erase(itr);
}

SYSIO_DISPATCH(multi_index_example, (set)(print)(bysec)(mod)(del));
EOF

# 5) Create root-level build.sh
cd "${PROJECT_DIR}"
cat > build.sh << 'EOF'
#!/usr/bin/env bash
set -e

echo "Building multiindex…"

cdt-cpp -abigen -contract multi_index_example -I include -o build/multi_index_example/multi_index_example.wasm src/multi_index_example.cpp

echo "Build complete!"
EOF
chmod +x build.sh

# 6) Create root-level deploy.sh
cat > deploy.sh << 'EOF'
#!/usr/bin/env bash
set -e

echo "Deploying multiindex"

clio set contract multiindex build/multi_index_example -p multiindex@active

echo "Deployment complete!"
EOF
chmod +x deploy.sh

# 7) Create README & .gitignore
cat > README.md << 'EOF'
# Action Wrappers Example (sysio)

## Quickstart

~~~bash
./build.sh
# Check the account and follow the wallet instructions before deploying.
./deploy.sh
~~~
EOF

cat > .gitignore << 'EOF'
build/
*.o
*.d
.DS_Store
EOF

echo "Setup complete! Directory structure:"
find . -maxdepth 2 -print


echo "Project scaffold created at: ${PROJECT_DIR}/"
```

## Steps: Setting Up and Using Action Wrappers

---

### 1. Scaffold the Project

Save the script as `setup.sh`. Run it in a directory without an existing `action_wrappers_tutorial` project.

```bash
bash setup.sh
cd action_wrappers_tutorial
```

---

### 2. Inspect the Action Wrapper

In your contract header, the `mod_action` action wrapper is defined for the `mod` action. This provides a type-safe, convenient C++ object for sending the `mod` action to the contract.

```cpp
using mod_action = sysio::action_wrapper<"mod"_n, &multi_index_example::mod>;
```

---

### 3. `./build.sh`

Run `./build.sh` as your ordinary user. Check the WASM and ABI files in `build/multi_index_example/` and compare the [RAM required](../api-reference/system-contracts/contracts/sysio.roa.md#check-an-existing-policy) with `clio get account multiindex`.

---

### 4. `./deploy.sh`

If your ordinary user owns the unlocked wallet, run the reviewed `./deploy.sh`. If the installer created a root wallet, run only the following Clio command in the wallet owner's shell from the project directory. Never run a project script as root.

```sh
clio set contract multiindex build/multi_index_example -p multiindex@active
```

---

### 5. Use the Action Wrapper in Practice

Look at the contract header file above (in the `multi_index_example.hpp` snippet). Notice that the `set` action is declared:

```hpp
[[sysio::action]] void set(name user);
```

The header defines this alias just after the action declarations.

```cpp
using set_action = sysio::action_wrapper<"set"_n, &multi_index_example::set>;
```

The wrapper uses the action name (`"set"`) and the function signature (`&multi_index_example::set`).

In the contract source file (in the `multi_index_example.cpp` snippet), you can see the `set` action implementation:

```cpp
[[sysio::action]]
void multi_index_example::set(name user) {
    require_auth(get_self());
    auto itr = testtab.find(user.value);
    if (itr == testtab.end()) {
        testtab.emplace(_self, [&](auto& u) {
            u.test_primary = user;
            u.secondary    = "second"_n;
            u.datum        = 0;
        });
    }
}
```

Now use `mod_action` to send an inline action. Add the following declaration inside the public section of `multi_index_example.hpp`.

```cpp
[[sysio::action]] void wrapmod(name user, uint32_t n);
```

In `src/multi_index_example.cpp`, replace the final `SYSIO_DISPATCH` line with this code.

```cpp
[[sysio::action]]
void multi_index_example::wrapmod(name user, uint32_t n) {
    require_auth(get_self());
    mod_action invoke(get_self(), permission_level{get_self(), "active"_n});
    invoke.send(user, n);
}

SYSIO_DISPATCH(multi_index_example, (set)(print)(bysec)(mod)(del)(wrapmod));
```

---

### 6. Build the Contract

Compile your contract by running:

```bash
./build.sh
```

---

### 7. Deploy the Contract

Repeat step 4 for the updated build. Verify `wrapmod` in `clio get abi multiindex`. Check `clio get account multiindex` before granting the deployed code [authority to send inline actions](./sysio-code-tutorial.md). Only add this grant if it is missing and you trust the contract to exercise `active`.

```sh
clio set account permission multiindex active --add-code -p multiindex@active
clio get account multiindex
```

---

### 8. Test the Action Wrapper

Push actions to the contract to verify that the action wrapper works as expected:

```bash
# Add a user
clio push action multiindex set '["alice"]' -p multiindex@active

# Call mod directly for comparison
clio push action multiindex mod '["alice", 100]' -p multiindex@active

# Send mod through the C++ wrapper
clio push action multiindex wrapmod '["alice", 200]' -p multiindex@active

# Check the result
clio push action multiindex print '["alice"]' -p multiindex@active
```

Look for `wrapmod` followed by `mod` in the trace. With console output enabled, `print` should show `alice` and a datum of `200`. If you added the code grant for this exercise, verify your key alone still satisfies `active` and remove it with `clio set account permission multiindex active --remove-code -p multiindex@active`.
