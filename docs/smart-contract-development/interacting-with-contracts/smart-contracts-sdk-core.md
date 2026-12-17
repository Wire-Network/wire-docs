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

# Smart Contract Interactions with SDK Core

Read the first page of the [company contract](../company-contract.md) table on an isolated local chain. The optional second step updates Jack's record. This example uses `@wireio/sdk-core@1.0.122`. Older examples using `@wireio/core` have a different API.

## Prerequisites

- Deploy the tutorial's `company` contract locally and complete the [Clio exercise](./smart-contracts-clio.md). Check the deployed `employees` table and `upsertemp` ABI with `clio get abi company`. Use fictitious data.
- Use an ordinary development shell. Check that the local node is at `http://127.0.0.1:8888` and compare its `clio -u http://127.0.0.1:8888 get info` chain ID with your local chain configuration.
- Use Node.js 24 for this example. If your shell uses a different version, install [nvm](https://github.com/nvm-sh/nvm#installing-and-updating) for your user, reload the shell and run the commands below. Skip the nvm steps if Node is already configured.

```sh
nvm install 24
nvm use 24
node --version
npm --version
```

## Set up a separate project

```sh
mkdir ts-dapp-sdk-wire
cd ts-dapp-sdk-wire
npm init -y
npm pkg set type=module
npm install --save-exact @wireio/sdk-core@1.0.122
npm install --save-dev --save-exact typescript@6.0.2 @types/node@22.20.1 @types/bn.js@5.2.0 @types/elliptic@6.4.18
```

This SDK release's declarations use `bn.js`, `elliptic` and the global constructors in `hash.js`. The development packages and `types` setting keep strict declaration checks enabled.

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

## Read the table and optionally update one row

`getRows<Employee>` gives the callback a typed row. The type describes this contract's ABI. It does not validate an arbitrary response at runtime. `more` indicates whether the result spans additional pages.

```ts title="index.ts"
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
  const info = await client.v1.chain.get_info()
  if (!expected || info.chain_id.toString() !== expected) {
    console.error("Check WIRE_LOCAL_CHAIN_ID and the local node.")
    process.exitCode = 1
    return
  }

  const { rows, more } = await client.getRows<Employee>({
    contract: "company",
    scope: "company",
    table: "employees",
    reverse: false
  })
  console.log("First page", rows.map(row => row.email), { more })

  if (process.argv[2] !== "--update") return
  const path = process.env.WIRE_JACK_KEY_FILE
  if (!path) {
    console.error("Set WIRE_JACK_KEY_FILE for the optional update.")
    process.exitCode = 1
    return
  }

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
  const current = await client.v1.chain.get_info()
  if (current.chain_id.toString() !== expected) {
    throw new Error("Chain changed during preparation")
  }
  console.log("Transaction ID", signed.id.toString())
  const result = await client.v1.chain.push_transaction(signed)
  console.log("Submitted", result.transaction_id)
}

main().catch(() => {
  console.error("Check local setup and transaction status before retrying.")
  process.exitCode = 1
})
```

## Run the read first

Replace the placeholder with the independently verified local chain ID. This run needs no key.

```sh
export WIRE_LOCAL_CHAIN_ID='replace-with-your-local-chain-id'
npx tsc
node dist/index.js
```

Compare the output with [Clio](../../api-reference/tooling/clio/command-reference/get/table.md). An empty first page may mean you have not inserted an employee yet.

## Optional local write

Only continue if you control `jack@active` and already have its disposable local K1 key in a protected file outside the project. Set `WIRE_JACK_KEY_FILE` to the file path. If your key is managed inside the wallet, use the Clio exercise instead of exporting it. Check Jack's resources and the contract's free RAM before submitting.

```sh
node dist/index.js --update
```

The example reads before writing. Save the printed ID. Run it again **without** `--update` to check Jack's email. If his row is beyond the first page, use the [Clio pagination instructions](../../api-reference/tooling/clio/command-reference/get/table.md). The contract checks `require_auth(user)` and pays for its own rows. A returned transaction ID alone does not prove finality. If submission times out, check the transaction and chain state before deciding whether to retry.
