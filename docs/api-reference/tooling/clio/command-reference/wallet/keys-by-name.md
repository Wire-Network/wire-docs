---
id: keys-by-name
title: keys_by_name
tags:
  - clio
  - wallet
  - keys
---

## Command

```sh
clio wallet keys_by_name [OPTIONS]
```

## Description

Return named entries from the selected unlocked wallet. Each entry can include its **private key**. The [wallet response type](https://github.com/Wire-Network/wire-sysio/blob/0de3803833b7776a6991475a625ce209a729bd4e/plugins/wallet_plugin/include/sysio/wallet_plugin/wallet_api.hpp) includes the name, public key and private key even though some CLI help describes public keys only.

## Synopsis

```sh
clio wallet keys_by_name
  [-h | --help]                       # Print this help message and exit
  [--help-all]                        # Show all help
  [[-n | --name] <wallet_name>]       # The name of the wallet to list keys from (default: "default")
  [--password <password>]             # The password returned by wallet create
```

## Examples

:::danger[Private key output]
To check signing authority, use [`clio wallet keys`](keys.md) and compare the public keys with the account's permissions. Avoid `keys_by_name` in diagnostics, scripts and shared terminals. Filtering the output still exposes the private keys to the pipeline. If you must access named entries privately, omit `--password` and use the interactive prompt.
:::

### Check public keys safely

```sh
clio wallet keys
```

### List keys by name from the default wallet

Use an isolated terminal. The examples clear `WALLET_PW` for one command so Clio prompts before showing the keys.

```sh
env -u WALLET_PW clio wallet keys_by_name
```

### List keys by name from a specific wallet

```sh
env -u WALLET_PW clio wallet keys_by_name --name my_wallet
```

### Password authentication

The interactive prompt works for either example. Never put the password in a command argument.

## Requirements

- Install the currently supported version of `clio` and `kiod`.

:::note
The `clio` tool is bundled with the Wire software. [Installing Wire core](/docs/getting-started/install-dependencies.md) will install the `clio` and `kiod` command line tools.
:::
