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

### 1. Unlock your wallet

:::warning[REMINDER]
Run `clio wallet list` as the wallet owner. A star means the wallet is already unlocked. Otherwise follow the [wallet guide](../getting-started/manage-local-wallet-with-clio.md#unlock-a-wallet).
:::

For a locked default wallet, enter the password at the prompt.

```sh
clio wallet unlock --name default
```

### 2. List all public keys

```sh
clio wallet keys
```

This returns public keys across unlocked wallets. Compare them with the authority shown by `clio get account alice` for the account and permission you intend to use. Check thresholds and delegated permissions when an authority requires more than one key.

**Example Output**

```json
["<public key>"]
```

### 3. List all key pairs (public and private)

:::danger
Both commands below can expose private keys. For routine checks, stop at step 2. Never collect private keys in logs, screenshots or support requests. Clio can read `WALLET_PW` before prompting. The examples unset it for one command so the password prompt appears first.
:::

For a private session with a disposable wallet, [`private_keys`](../api-reference/tooling/clio/command-reference/wallet/private-keys.md) prompts for the selected wallet's password.

```sh
env -u WALLET_PW clio wallet private_keys --name default
```

**Example Output** (redacted)

```json
[["<public key>", "<redacted>"]]
```

### 4. List keys by name

[`keys_by_name`](../api-reference/tooling/clio/command-reference/wallet/keys-by-name.md) also prompts for the wallet password. Its output includes the key name and both keys.

```sh
env -u WALLET_PW clio wallet keys_by_name --name default
```

**Example Output** (redacted)

```json
[["my-key", {"key_name":"my-key","public_key":"<public key>","private_key":"<redacted>"}]]
```

:::tip
To assign a name to a key, use `clio wallet set_key_name`. See the [set_key_name command reference](/docs/api-reference/tooling/clio/command-reference/wallet/set-key-name.md) for more details.
:::
