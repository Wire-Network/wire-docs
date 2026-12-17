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

## Check public keys safely

Use [`clio wallet keys`](keys.md) to check which public keys are available for signing. Neither account creation nor an authority check needs private key output. Keep `private_keys` out of logs, support requests and shared terminals. If you need private access, omit `--password` and use the interactive prompt.
