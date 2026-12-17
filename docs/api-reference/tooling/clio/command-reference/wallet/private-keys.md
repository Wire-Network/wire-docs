---
id: private-keys
title: private_keys
tags:
  - clio
  - wallet
  - keys
---

## Command

```sh
clio wallet private_keys [OPTIONS]
```

## Description

Returns key pairs from the selected unlocked wallet, including **private keys**.

## Synopsis

```sh
clio wallet private_keys
  [-h | --help]                     # Print this help message and exit
  [--help-all]                      # Show all help
  [[-n | --name] <wallet_name>]     # The name of the wallet to list keys from (defaults to "default")
  [--password <password>]           # The password returned by wallet create
```

## Examples

:::danger[Private key output]
Use [`clio wallet keys`](keys.md) to check which public keys are available for signing. Neither account creation nor an authority check needs private key output. Keep `private_keys` out of logs, support requests and shared terminals. If you need private access, omit `--password` and use the interactive prompt.

:::

### Check public keys safely

```sh
clio wallet keys
```

### List private keys from the default wallet

Use an isolated terminal. The examples clear `WALLET_PW` for one command so Clio prompts before showing the keys.

```sh
env -u WALLET_PW clio wallet private_keys
```

### List private keys from a specific wallet

```sh
env -u WALLET_PW clio wallet private_keys --name my_wallet
```