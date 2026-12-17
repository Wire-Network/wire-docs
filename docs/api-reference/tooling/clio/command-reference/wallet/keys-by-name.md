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

## Check public keys safely

To check signing authority, use [`clio wallet keys`](keys.md) and compare the public keys with the account's permissions. Avoid `keys_by_name` in diagnostics, scripts and shared terminals. Filtering the output still exposes the private keys to the pipeline. If you must access named entries privately, omit `--password` and use the interactive prompt.

## Requirements

- Install the currently supported version of `clio` and `kiod`.

:::note
The `clio` tool is bundled with the Wire software. [Installing Wire core](/docs/getting-started/install-dependencies.md) will install the `clio` and `kiod` command line tools.
:::
