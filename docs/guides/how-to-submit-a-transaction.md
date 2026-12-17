---
id: how-to-submit-a-transaction
title: Submit a Transaction
description: Learn how to submit transactions to the Wire blockchain using clio push action and push transaction commands.
tags:
  - guide
  - transactions
  - clio
---

## Overview

This guide provides instructions on how to submit a transaction with a single action on a contract using the `clio` CLI tool.
It covers two methods: pushing an action directly or submitting a JSON transaction.

## Prerequisites

* Install [Clio](../getting-started/install-dependencies.md) and start your isolated local chain.

* Understand [action](/docs/introduction/glossary.md#action) and [transaction](/docs/introduction/glossary.md#transaction).

:::info
The [local installer](../getting-started/install-dependencies.md) issues four-decimal `SYS` to `sysio`. Use a disposable chain where you control `sysio@active`. A [resource policy](../api-reference/system-contracts/contracts/sysio.roa.md) does not transfer tokens.
:::

:::warning[REMINDER]
Use the [wallet owner's shell](../getting-started/manage-local-wallet-with-clio.md#prerequisites). Compare the chain ID with the value recorded during trusted setup. Choose **one** submission method. Running both can transfer funds twice.
:::

## Steps to submit a transaction (via `clio push action`)

## Use Case

Transfer tokens by pushing an action on the `sysio.token` contract.

### Unlock Wallet

Check whether `default` is already unlocked (`*`). For a locked wallet, run `clio wallet unlock --name default` and enter the password at the prompt.

```sh
clio -u http://127.0.0.1:8888 get info
clio wallet list
clio wallet keys
clio -u http://127.0.0.1:8888 get account sysio
clio -u http://127.0.0.1:8888 get currency stats sysio.token SYS
clio -u http://127.0.0.1:8888 get currency balance sysio.token sysio SYS
```

Verify the authority, resources, precision and spendable balance before signing. The packed bytes below apply only to this exact SYS example.

### Create an account

Use the [development public key](../getting-started/manage-local-wallet-with-clio.md#create-and-import-keys-into-your-wallet) you control. Only create `han` if it is missing. Verify its authority and record its starting balance.

```sh
clio -u http://127.0.0.1:8888 create account sysio han "${PUBLIC_KEY:?Set your development public key}" -p sysio@active
```

```sh
clio -u http://127.0.0.1:8888 get account han
clio -u http://127.0.0.1:8888 get currency balance sysio.token han SYS
```

### Invoke `transfer` action

```sh
clio -u http://127.0.0.1:8888 push action sysio.token transfer '["sysio","han","1.0000 SYS","memo"]' -p sysio@active
```

### Output

```console
executed transaction: ...
#   sysio.token <= sysio.token::transfer        {"from":"sysio","to":"han","quantity":"1.0000 SYS","memo":"memo"}
#         sysio <= sysio.token::transfer        {"from":"sysio","to":"han","quantity":"1.0000 SYS","memo":"memo"}
#           han <= sysio.token::transfer        {"from":"sysio","to":"han","quantity":"1.0000 SYS","memo":"memo"}
```

### Verify `han`'s balance

```sh
clio -u http://127.0.0.1:8888 get currency balance sysio.token han SYS
```

**Example Output** after one confirmed transfer to a new account

```console
1.0000 SYS
```

## Steps to submit a transaction (via `clio push transaction`)

## Use Case

Transfer tokens by submitting a JSON transaction.

### Unlock Wallet

Complete the [wallet checks](#unlock-wallet) and [account setup](#create-an-account) above. Skip the direct transfer when using this method.

```sh
clio wallet list
```

### Create the transaction as a JSON snippet

You can create the JSON defining the transaction in two ways:

* Create a JSON snippet which contains a valid transaction and uses hex format for `data` field.

Use `clio convert pack_action_data <contract> <action> <data-json>` to convert action data to hex format.

```sh
clio -u http://127.0.0.1:8888 convert pack_action_data sysio.token transfer '{"from":"sysio","to":"han","quantity":"1.0000 SYS","memo":"memo"}'
```

Output:

```txt
0000000000eab0c7000000000000a66910270000000000000453595300000000046d656d6f
```

Verify the output matches your inputs before saving the unsigned transaction JSON to a new file.

```sh
echo '{
  "max_net_usage_words": 0,
  "max_cpu_usage_ms": 0,
  "delay_sec": 0,
  "context_free_actions": [],
  "actions": [{
      "account": "sysio.token",
      "name": "transfer",
      "authorization": [{
          "actor": "sysio",
          "permission": "active"
        }
      ],
      "data": "0000000000eab0c7000000000000a66910270000000000000453595300000000046d656d6f"
    }
  ],
  "transaction_extensions": [],
  "context_free_data": []
}' > trx-transfer.json
```

---

* Alternatively, you can also create a JSON snippet that uses clear text JSON for `data` field.

:::warning
Clio uses the contract ABI to pack clear text action data. Check the destination, authorization and amount before signing. Use only one representation for `trx-transfer.json`.
:::

```json {14-19}
{
  "max_net_usage_words": 0,
  "max_cpu_usage_ms": 0,
  "delay_sec": 0,
  "context_free_actions": [],
  "actions": [{
      "account": "sysio.token",
      "name": "transfer",
      "authorization": [{
          "actor": "sysio",
          "permission": "active"
        }
      ],
      "data": {
        "from": "sysio",
        "to": "han",
        "quantity": "1.0000 SYS",
        "memo": "memo"
      }
    }
  ],
  "transaction_extensions": [],
  "context_free_data": []
}
```

### Send the transaction

Choose one of the following commands. Each sends the transaction.

* To send the transaction stored in `trx-transfer.json` file, run:

```sh
clio -u http://127.0.0.1:8888 push transaction trx-transfer.json
```

* Alternatively, you can send the transaction using the JSON content directly:

```sh
clio -u http://127.0.0.1:8888 push transaction '{
  "max_net_usage_words": 0,
  "max_cpu_usage_ms": 0,
  "delay_sec": 0,
  "context_free_actions": [],
  "actions": [{
      "account": "sysio.token",
      "name": "transfer",
      "authorization": [{
          "actor": "sysio",
          "permission": "active"
        }
      ],
      "data": {
        "from": "sysio",
        "to": "han",
        "quantity": "1.0000 SYS",
        "memo": "memo"
      }
    }
  ],
  "transaction_extensions": [],
  "context_free_data": []
}'
```

### Verify `han`'s balance

Confirm the receipt and compare the balances with their starting values. After one successful submission and no other activity, `han` gains `1.0000 SYS` and `sysio` spends the same amount. If submission times out, check the original transaction ID and balances before retrying.

```sh
clio -u http://127.0.0.1:8888 get currency balance sysio.token han SYS
clio -u http://127.0.0.1:8888 get currency balance sysio.token sysio SYS
```

## Reference

* [clio push action](/docs/api-reference/tooling/clio/command-reference/push/push-action.md)
* [clio push transaction](/docs/api-reference/tooling/clio/command-reference/push/push-transaction.md)
* [POST /push transaction](https://docs.wire.network/docs/api-reference/chain-api#operation/push_transaction)
