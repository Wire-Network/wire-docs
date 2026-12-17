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

Use the same Linux user that owns the wallet. For the [local installation](./install-dependencies.md) run with `sudo`, enter the root login shell with `sudo -i` before running the wallet commands below. Use `exit` to leave it when done. A different user or wallet daemon may show a different set of wallets.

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
- If `default` is absent, verify the user and daemon. Run `clio wallet open --name default` for an existing wallet and check the list again.

## Unlock a Wallet

Only for a locked wallet, enter its password at the prompt. Use the password saved by the local installer or wallet creator. Keep it out of command arguments and logs.

```bash
clio wallet unlock --name default
clio wallet list
```

Confirm `default *` before signing. If the wallet locks after inactivity, repeat the check.

## Create and Import keys into your wallet

To create a local development key inside the wallet and list the public keys of unlocked wallets, run

```bash
clio wallet create_key
clio wallet keys
```

Save the **public** key returned by `create_key`. Replace the placeholder below with that key. Optionally give it a name using `set_key_name`.

```bash
export PUBLIC_KEY='replace-with-your-development-public-key'
clio wallet set_key_name --public-key "$PUBLIC_KEY" --new-key-name my-key
```

The variable belongs to this shell. Set it again after switching users or opening another terminal. Keep the private key inside the wallet.

## Import the Development Key

### Development Key

A new key does not automatically control existing accounts. On your isolated local chain, compare `clio get account sysio` with `clio wallet keys` to identify the key required to create accounts. Check the issuer's authority separately before granting resources. If the installer already provided the required keys, skip import.

Use only credentials provisioned for that local chain. A shared development key is public knowledge. Never use one to secure a testnet or production account. See [Key formats](/docs/api-reference/tooling/kiod/key-formats.md).

### Import the Key

If you own the local environment and need to import a missing development key, enter it at the interactive prompt and verify the public key.

```bash
clio wallet import --name default
clio wallet keys
```

## Create a Wallet

The tutorials use `default`. For an additional wallet, choose a new name and a protected, unused password file outside the project.

```bash
(umask 077 && clio wallet create --name extra-wallet --file "$HOME/extra-wallet-password.txt")
```

Store the password securely. Specify `--name extra-wallet` when opening or unlocking this wallet.

## Reference

- [clio wallet create](/docs/api-reference/tooling/clio/command-reference/wallet/create.md)
- [clio wallet import](/docs/api-reference/tooling/clio/command-reference/wallet/import.md)
- [clio wallet open](/docs/api-reference/tooling/clio/command-reference/wallet/open.md)
- [clio wallet create_key](/docs/api-reference/tooling/clio/command-reference/wallet/create-key.md)
- [clio wallet set_key_name](/docs/api-reference/tooling/clio/command-reference/wallet/set-key-name.md)
- [clio wallet private_keys](/docs/api-reference/tooling/clio/command-reference/wallet/private-keys.md)
- [clio wallet keys_by_name](/docs/api-reference/tooling/clio/command-reference/wallet/keys-by-name.md)
