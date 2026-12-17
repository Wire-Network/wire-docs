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

These commands assume the local installer’s `SYS` token. For a different token, substitute its symbol in the queries below.

Use an isolated local chain with [development accounts](../getting-started/create-development-accounts.md) `alice` and `bob` and an [unlocked wallet](../getting-started/manage-local-wallet-with-clio.md#unlock-a-wallet) that can authorize `alice@active`. The examples assume the local endpoint below. Compare its chain ID with your local configuration first.

```sh
clio -u http://127.0.0.1:8888 get info
clio -u http://127.0.0.1:8888 get account alice
clio -u http://127.0.0.1:8888 get account bob
clio -u http://127.0.0.1:8888 get currency stats sysio.token SYS
clio -u http://127.0.0.1:8888 get currency balance sysio.token alice SYS
clio -u http://127.0.0.1:8888 get currency balance sysio.token bob SYS
```

The [local installer](../getting-started/install-dependencies.md) issues four-decimal `SYS` to `sysio`. This tutorial uses that token. A [resource policy](../api-reference/system-contracts/contracts/sysio.roa.md) never transfers tokens, even when the symbols match.

Confirm the symbol and precision with `stats`. On a development chain using nine-decimal WIRE, query `WIRE` instead and change the quantity to `1.000000000 WIRE`. Stop if you cannot verify the token. Check Alice's authority, resources and spendable balance. If needed, fund her from an authorized account on the same chain first.

Choose **one** of the following methods. Both submit a transfer.

## Submit a single action

```sh
clio -u http://127.0.0.1:8888 push action sysio.token transfer '["alice","bob","1.0000 SYS","local example"]' -p alice@active
```

The [transfer implementation](https://github.com/Wire-Network/wire-sysio/blob/0de3803833b7776a6991475a625ce209a729bd4e/contracts/sysio.token/sysio.token.cpp) checks the sender's authority, the recipient account, the quantity and the sender's balance.

## Submit an unsigned JSON transaction through Clio

Alternatively, save these arguments in `transfer.json`. Clio can use the contract ABI to pack named action data. Inspect the account, action, authorization and amount before allowing the wallet to sign.

```json title="transfer.json"
{
  "actions": [
    {
      "account": "sysio.token",
      "name": "transfer",
      "authorization": [{"actor": "alice", "permission": "active"}],
      "data": {
        "from": "alice",
        "to": "bob",
        "quantity": "1.0000 SYS",
        "memo": "local example"
      }
    }
  ]
}
```

```sh
clio -u http://127.0.0.1:8888 push transaction transfer.json
```

## Verify the transfer

Check the receipt and transaction status. Read both balances again on the same chain. For one successful transfer with no other activity, Alice's balance falls by the amount sent and Bob's increases by the same amount. If the result is unclear, check the original transaction ID and both balances before retrying. Sending the alternative example can transfer funds a second time.

## Reference

* [clio push action](/docs/api-reference/tooling/clio/command-reference/push/push-action.md)
* [clio push transaction](/docs/api-reference/tooling/clio/command-reference/push/push-transaction.md)
* [POST /push transaction](https://docs.wire.network/docs/api-reference/chain-api#operation/push_transaction)
