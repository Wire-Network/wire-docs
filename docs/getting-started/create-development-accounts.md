---
sidebar_position: 6
id: create-development-accounts
title: Create Development Accounts
tags:
  - accounts
  - development
  - getting started
  - clio
description: Learn how to create development accounts on the Wire blockchain
---

# Create Development Accounts

## Prerequisites

- You have successfully installed Wire Sysio and Wire CDT on your computer and you have a local chain running. See [Install Dependencies & Start a local node](./install-dependencies.md) article.
- You have also completed [Manage Local Wallet with clio](./manage-local-wallet-with-clio.md) guide.
  
:::warning[REMINDER]
Use the [wallet owner's shell](./manage-local-wallet-with-clio.md#prerequisites) for these commands.
:::

## Overview

This article gives a brief summary of the concept of account and provides instructions on how to create a new account.

## Account

An **account** on the blockchain is the identity of a participant on the blockchain — whether a single user, a group, or a smart-contract actor — and it carries the authorizations that control what that participant can do. This flexible permission framework lets ownership be assigned to one key, multiple keys, or even other accounts. Because every action or transaction must be signed by an account, a valid account is required to send, receive, or invoke smart-contract actions with other accounts on-chain.

In this practical tutorial series, we utilize two user accounts, `bob` and `alice`, along with the default `sysio` account for configuration purposes. Additional accounts are also created for various contracts in the future articles.

## Creating an account

### Prerequisites

- **public key** from the key pair you've created in [Create Development Wallet](manage-local-wallet-with-clio.md#create-and-import-keys-into-your-wallet) tutorial.
- Ensure your wallet is [unlocked](manage-local-wallet-with-clio.md#unlock-a-wallet)

After a new login, terminal or user switch, set `PUBLIC_KEY` again in the shell running `clio`. Replace the placeholder with the public key from [your wallet](./manage-local-wallet-with-clio.md#create-and-import-keys-into-your-wallet). Check that the wallet can also authorize `sysio` on this local chain.

```bash
clio wallet keys
export PUBLIC_KEY='replace-with-your-development-public-key'
```

### Steps

#### Step 1: Use `clio` to create test accounts

```bash
clio create account sysio bob "$PUBLIC_KEY"
clio create account sysio alice "$PUBLIC_KEY"
```

Here is the output of the first command, confirming that the transaction has been broadcast:

![creating-account](/img/clio-create-account.png)

If you encounter errors ensure you are correctly loading environment variables and that your wallet is unlocked.

- inspect value of `$PUBLIC_KEY` by `echo $PUBLIC_KEY`

#### Step 2

You can retrieve the account by executing:

```bash
clio get account alice
```

![get-account](/img/clio-get-account.png)

## Before signing or sending tokens

Check the account's authority, available resources and [existing policy](../api-reference/system-contracts/contracts/sysio.roa.md#check-an-existing-policy) before its first action. A policy allocates resources. It does not give the wallet signing authority or fund a transfer.

Before a [transfer](../guides/how-to-submit-a-transaction.md) or tip, verify the sender's balance on the same network. A Hub session alone cannot authorize Clio. If needed, fund a Clio-controlled account from an authorized source first.

## Quick Account Facts

Account names identify accounts on one chain. Authorities determine who can act. With only one public key argument, Clio uses it for both `owner` and `active`. These examples also share a key between Alice and Bob. That is convenient only for disposable local exercises. The authorization examples check the declared actor even when both accounts use the same key.

## Troubleshooting

If Clio cannot connect, check the selected endpoint, API node and [recent block production](./install-dependencies.md#validating-nodeop) before retrying. If account creation has an uncertain result, look up the account before submitting it again.

## Reference

- [clio create account](/docs/api-reference/tooling/clio/command-reference/create/account.md)
- [clio get account](/docs/api-reference/tooling/clio/command-reference/get/account.md)
