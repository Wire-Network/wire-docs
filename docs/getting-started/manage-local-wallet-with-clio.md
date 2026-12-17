---
sidebar_position: 2
id: manage-local-wallet-with-clio
title: Manage Local Wallet with clio
tags:
  - wallet
  - clio
  - keys
  - kiod
  - getting started
description: Learn how to create, manage, and unlock wallets using clio
---


## Prerequisites

- You have successfully installed Wire Sysio and Wire CDT on your computer and you have a local chain running. See [Install Dependencies & Start a local node](./install-dependencies.md) article.

:::warning[REMINDER]
Use the same Linux user that owns the wallet. For the [local installation](./install-dependencies.md) run with `sudo`, enter the root login shell with `sudo -i` before running the wallet commands below. Use `exit` to leave it when done. A different user or wallet daemon may show a different set of wallets.
:::

## Overview

Wallets store public-private key pairs, which are needed for signing operations performed on the blockchain. They can be accessed through the use of `clio` command line tool. This section explains how to create, manage, and unlock wallets using the `clio` CLI, including generating and importing keys into wallets. For more information on `clio` commands and usage, refer to [clio's CLI Reference](../api-reference/tooling/clio/command-reference/index.md).

We have already created a wallet during the installation process. This is the `default` wallet. You can [create additional wallets](#create-a-wallet) if you want to keep your keys separate, giving you greater control over how different key sets are managed.

## Open the Wallet

First check which wallets are open.

```bash
clio wallet list
```

- `default *` means the installer or an earlier session already unlocked the wallet. Skip both open and unlock.
- `default` without the star means the wallet is open. Continue to unlock.
- If `default` is absent, verify the user and wallet daemon. For an existing wallet, open it and check the list again.

```bash
clio wallet open --name default
clio wallet list
```

**Example output** for a locked wallet

```console
Wallets:
[
  "default"
]
```

## Unlock a Wallet

Only for a locked wallet, enter its password at the prompt. The default local installer saves it in `/opt/wire-network/secrets/wallet_password.txt`. Keep this file protected and the password out of command arguments and logs.

```bash
clio wallet unlock --name default
clio wallet list
```

**Example output**

```console
Wallets:
[
  "default *"
]
```

The asterisk (\*) next to the name means that the wallet is currently *unlocked*.

## Create and Import keys into your wallet

To create a local development key inside the wallet, run

```bash
clio wallet create_key
```

**Example output**

```console
Created new private key with a public key of: "<your public key>"
```

Check the public keys across unlocked wallets.

```bash
clio wallet keys
```

Save the **public** key returned by `create_key`. Replace the placeholder below with that key. Optionally give it a name using `set_key_name`.

```bash
export PUBLIC_KEY='replace-with-your-development-public-key'
clio wallet set_key_name --public-key "$PUBLIC_KEY" --new-key-name my-key
```

**Example output** after naming the key

```console
Set name to my-key
```

:::warning[IMPORTANT]
The variable belongs to this shell. Set it again after switching users or opening another terminal. Keep the private key inside the wallet.
:::

## Import the Development Key

### Development Key

A new key does not automatically control existing accounts. On your isolated local chain, compare `clio get account sysio` with `clio wallet keys` to identify the key required to create accounts. Check the issuer's authority separately before granting resources. If the installer already provided the required keys, skip import.

:::tip
For more information about key formats (legacy vs new, K1 vs R1), see [Key Formats](/docs/api-reference/tooling/kiod/key-formats.md).
:::

:::danger[WARNING]
Use only credentials provisioned for that local chain. A shared development key is public knowledge. Never use one to secure a testnet or production account. See [Key formats](/docs/api-reference/tooling/kiod/key-formats.md).
:::

### Import the Key

If you own the local environment and need to import a missing development key, enter it at the interactive prompt and verify the public key.

```bash
clio wallet import --name default
clio wallet keys
```

:::info[NOTE]
Verify that the public key matches the intended account permission before signing.
:::

## Create a Wallet

The tutorials use `default`. For an additional wallet, choose a new name and a protected, unused password file outside the project.

```bash
(umask 077 && clio wallet create --name extra-wallet --file "$HOME/extra-wallet-password.txt")
```

:::tip
Store the password securely. Specify `--name extra-wallet` when opening or unlocking this wallet.
:::

## Reference

- [clio wallet create](/docs/api-reference/tooling/clio/command-reference/wallet/create.md)
- [clio wallet import](/docs/api-reference/tooling/clio/command-reference/wallet/import.md)
- [clio wallet open](/docs/api-reference/tooling/clio/command-reference/wallet/open.md)
- [clio wallet create_key](/docs/api-reference/tooling/clio/command-reference/wallet/create-key.md)
- [clio wallet set_key_name](/docs/api-reference/tooling/clio/command-reference/wallet/set-key-name.md)
- [clio wallet private_keys](/docs/api-reference/tooling/clio/command-reference/wallet/private-keys.md)
- [clio wallet keys_by_name](/docs/api-reference/tooling/clio/command-reference/wallet/keys-by-name.md)
