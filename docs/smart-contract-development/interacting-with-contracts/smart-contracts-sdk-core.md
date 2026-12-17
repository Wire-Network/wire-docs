---
sidebar_position: 2
id: smart-contracts-sdk-core
title: Using SDK Core
tags:
  - sdk-core
  - JavaScript
  - TypeScript
  - smart contracts
  - tutorial
description: Interacting with smart contracts using the sdk-core JavaScript library
---

# Smart Contract Interactions with `sdk-core` JS library

## Prerequisites

Before starting this tutorial, ensure the following software is installed on your machine:

**Dependencies Used:**

| Dependency | Version | Purpose                                                                             | Installation Link                                              |
|------------|---------|-------------------------------------------------------------------------------------|----------------------------------------------------------------|
| Node.js    | 24.21.0  | Runtime environment for executing JavaScript outside the browser.                   | [Install Node.js](https://nodejs.org/)                         |
| npm        | 11.19.0   | Package manager for managing and installing JavaScript libraries.                   | Included with Node.js installation                             |
| TypeScript | 6.0.2   | Adds static types to JavaScript to enhance developer productivity and code quality. | [Install TypeScript](https://www.npmjs.com/package/typescript) |

- Deploy the tutorial's `company` contract locally and complete the [Clio exercise](./smart-contracts-clio.md). Check the deployed `employees` table and `upsertemp` ABI with `clio get abi company`. Use fictitious data.
- Use an ordinary development shell. Check that the local node is at `http://127.0.0.1:8888` and compare its `clio -u http://127.0.0.1:8888 get info` chain ID with the value recorded during [trusted setup](../../getting-started/install-dependencies.md).
- Use Node.js 24 for this example. If your shell uses a different version, install [nvm](https://github.com/nvm-sh/nvm#installing-and-updating) for your user, reload the shell and run the commands below. Skip the nvm steps if Node is already configured.

```sh
nvm install 24
nvm use 24
node --version
npm --version
```

:::warning[REMINDER]
Run this project as your ordinary user. Only the optional update needs signing authority.
:::

## Steps

### 1. Create & set up `ts-dapp-sdk-wire`

```sh
mkdir ts-dapp-sdk-wire
cd ts-dapp-sdk-wire
npm init -y
npm pkg set type=module
npm install --save-exact @wireio/sdk-core@1.0.122
npm install --save-dev --save-exact typescript@6.0.2 @types/node@22.20.1 @types/bn.js@5.2.0 @types/elliptic@6.4.18
```

This SDK release's declarations use `bn.js`, `elliptic` and the global constructors in `hash.js`. The development packages and `types` setting keep strict declaration checks enabled.

#### 1.1. Add `tsconfig.json`

```json title="tsconfig.json"
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "strict": true,
    "noEmitOnError": true,
    "types": ["node", "hash.js"],
    "outDir": "dist"
  },
  "include": ["index.ts"]
}
```

#### 1.2. Check the `jack` account

```sh
clio -u http://127.0.0.1:8888 get account jack
```

Only enable the optional write if you control `jack@active` and already have its disposable local K1 key in a protected file outside the project. Set `WIRE_JACK_KEY_FILE` to the file path. If your key is managed inside the wallet, use the Clio exercise instead of exporting it. Check Jack's resources and the contract's free RAM before submitting.

#### 1.3. Add scripts to `package.json`

Add these entries to the existing `scripts` object.

```json title="package.json"
{
  "scripts": {
    "watch": "tsc -w",
    "exec": "node dist/index.js"
  }
}
```

## 2. Write the code

Read the first page of the [company contract](../company-contract.md) table on an isolated local chain. The optional second step updates Jack's record. This example uses `@wireio/sdk-core@1.0.122`. Older examples using `@wireio/core` have a different API.

### 2.1. Initialize `APIClient`

```ts showLineNumbers title="index.ts"
import { APIClient } from "@wireio/sdk-core"

const client = new APIClient({ url: "http://127.0.0.1:8888" })
```

#### API Client Initialization

- `APIClient` connects to your local node.
- Run `npm run watch` in a separate terminal to compile on save.

### 2.2. Write API calls

`getRows<Employee>` gives the callback a typed row. The type describes this contract's ABI. It does not validate an arbitrary response at runtime. `more` indicates whether the result spans additional pages.

#### Code

Replace `index.ts` with the complete example.

```ts showLineNumbers title="index.ts"
import { readFileSync } from "node:fs"
import { APIClient, createClassicSigner } from "@wireio/sdk-core"

type Employee = {
  user: string
  name: string
  email: string
  status: string
}

async function main() {
  const client = new APIClient({ url: "http://127.0.0.1:8888" })
  const expected = process.env.WIRE_LOCAL_CHAIN_ID
  // highlight-start
  const info = await client.v1.chain.get_info()
  if (!expected || info.chain_id.toString() !== expected) {
    console.error("Check WIRE_LOCAL_CHAIN_ID and the local node.")
    process.exitCode = 1
    return
  }
  // highlight-end

  // highlight-start
  const { rows, more } = await client.getRows<Employee>({
    contract: "company",
    scope: "company",
    table: "employees",
    reverse: false
  })
  console.log("First page", rows.map(row => row.email), { more })
  // highlight-end

  // highlight-start
  const { abi } = await client.v1.chain.get_abi("company")
  if (!abi) throw new Error("Missing company ABI")
  console.log("Contract ABI", abi)
  // highlight-end

  if (process.argv[2] !== "--update") return
  const path = process.env.WIRE_JACK_KEY_FILE
  if (!path) {
    console.error("Set WIRE_JACK_KEY_FILE for the optional update.")
    process.exitCode = 1
    return
  }

  // highlight-start
  client.setSigner(createClassicSigner(readFileSync(path, "utf8").trim()))
  const signed = await client.buildSignedTransaction({
    account: "company",
    name: "upsertemp",
    authorization: [{ actor: "jack", permission: "active" }],
    data: {
      user: "jack",
      name: "Jack",
      email: "jack.updated@example.com",
      status: "active"
    }
  })
  // highlight-end

  const current = await client.v1.chain.get_info()
  if (current.chain_id.toString() !== expected) {
    throw new Error("Chain changed during preparation")
  }
  console.log("Transaction ID", signed.id.toString())
  // highlight-start
  const result = await client.v1.chain.push_transaction(signed)
  // highlight-end

  console.log("Submitted", result.transaction_id)
}

main().catch(() => {
  console.error("Check local setup and transaction status before retrying.")
  process.exitCode = 1
})
```

## 3. Execute the code

Inspect the `employees` table before updating it. The screenshots illustrate an earlier explorer interface. The names and values in your local table can differ.

![Table Before Update](/img/company-table-pre-update.png)

### Run the read first

Replace the placeholder with the independently verified local chain ID. This run needs no key.

```sh
export WIRE_LOCAL_CHAIN_ID='replace-with-your-local-chain-id'
npx tsc
npm run exec
```

Compare the output with [Clio](../../api-reference/tooling/clio/command-reference/get/table.md). An empty first page may mean you have not inserted an employee yet.

**Example Output** for a single employee on the first page

```console
First page [ 'jack@example.com' ] { more: false }
```

### Optional local write

Verify `WIRE_JACK_KEY_FILE` from step 1.2 before submitting.

```sh
npm run exec -- --update
```

The example reads before writing. Save the printed ID. Run it again **without** `--update` to check Jack's email. If his row is beyond the first page, use the [Clio pagination instructions](../../api-reference/tooling/clio/command-reference/get/table.md). The contract checks `require_auth(user)` and pays for its own rows. A returned transaction ID alone does not prove finality. If submission times out, check the transaction and chain state before deciding whether to retry.


![be-table-pre-update](/img/company-table-post-update.png)
