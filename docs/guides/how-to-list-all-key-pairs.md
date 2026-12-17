---
id: how-to-list-all-key-pairs
description: Identify public signing keys in Clio and distinguish commands that reveal private material.
tags:
  - guide
  - keys
  - wallet
---

# List Key Pairs

## Prerequisites

* Install the currently supported version of `clio`

:::info
| The `clio` tool is bundled with the Wire software. [Installing Wire Core](/docs/getting-started/install-dependencies.md) will also install the clio tool.
:::

* Understand [public](/docs/introduction/glossary.md#public-key) and [private key](/docs/introduction/glossary.md#private-key).

## Steps

### 1. Check your wallet

Run `clio wallet list` as the wallet owner. A star means the wallet is already unlocked. Otherwise follow the [wallet guide](../getting-started/manage-local-wallet-with-clio.md#unlock-a-wallet).

### 2. List all public keys

```sh
clio wallet keys
```

This returns public keys across unlocked wallets. Compare them with the authority shown by `clio get account alice` for the account and permission you intend to use. Check thresholds and delegated permissions when an authority requires more than one key.

### 3. Recognize commands that expose private keys

Both [`private_keys`](../api-reference/tooling/clio/command-reference/wallet/private-keys.md) and [`keys_by_name`](../api-reference/tooling/clio/command-reference/wallet/keys-by-name.md) can reveal private material. Avoid both when checking account permissions or collecting diagnostic output.
