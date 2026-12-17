---
sidebar_position: 3
id: install-dependencies
title: Install Dependencies & Start a Local Node
description: Install Wire Sysio and Wire CDT, and start a local node.
tags:
  - installation 
  - dev setup
  - wire-sysio
  - wire-cdt
  - nodeop
  - clio
  - kiod
---

## Linux Distributions

### Ubuntu

These steps target an isolated Ubuntu 24.04 amd64 development machine.

### Install `wire-cli`

:::danger[Use a disposable host]
[Wire CLI 0.0.2](https://www.npmjs.com/package/@wireio/wire-cli/v/0.0.2) removes `/root/sysio-wallet` and `/root/.config/wire` during genesis setup. Its chain and producer API templates listen on all interfaces. Keep the host isolated, restrict inbound access and never use it for real wallets. Do not rerun setup to restart a node.
:::

Install Node.js 18 or later and npm first, as described in the CLI README. Check that both commands work and that the directory for system links exists.

```sh
node --version
npm --version
test -d /usr/local/bin || sudo mkdir -p /usr/local/bin
sudo node --version
sudo npm --version
sudo npm install --global --prefix /usr/local @wireio/wire-cli@0.0.2
sudo sh -c 'test "$(command -v wire-cli)" = /usr/local/bin/wire-cli'
```

Stop if any check fails. A user-level Node version manager can give `sudo` a different path. Use a trusted system installation for this setup.

#### Install Dependencies & Start a Local Node

On the fresh host, `-g` selects genesis mode. The installer starts the nodes and wallet and deploys bundled system contracts. Its default packages target Sysio 1.0.0-dev and CDT 4.1.1. Check installed versions and ABIs before following examples for newer source revisions.

```sh
sudo wire-cli install -g
```

:::info
Genesis mode initializes a new local chain. Use the matching CDT and runtime for contract examples. Recent CDT builds use KV storage for `multi_index` and require a node with KV support.
:::

##### Verify installation

**Wire Sysio**

```sh
nodeop --full-version
```

You should see a semantic version string followed by a commit hash with no errors. For example:

```console
v1.0.0-dev-345c51c7b89a6821d4f351f3bdbd0838d8314ea2
```

:::info
Wire Sysio executables are located at `/usr/local/bin`.
:::
***

**Wire CDT**

```sh
command -v cdt-cpp
```

Expected path for the installer build is `/usr/bin/cdt-cpp`.

or

```sh
cdt-cpp --version
```

The installer targets CDT 4.1.1.

:::info
Wire CDT is located at `/usr/opt` with symlinks to each of its executable in `/usr/bin`. You can list the contents using `ls -la /usr/opt/cdt/<version>/bin`.
:::

&nbsp;

***

#### Removing Wire Sysio and Wire CDT

##### Uninstall Wire Sysio and Wire CDT

:::danger[Wallet removal]
Uninstalling can delete the default wallet. Only use `sudo wire-cli uninstall -y` when retiring the disposable environment and after protecting anything you need to keep.
:::

### Validating `nodeop`

Check that `nodeop` is producing blocks. Run the following command:

```bash
tail -f /opt/wire-network/blockproducer/data/nodeop.log
```

You should see some output in the console similar to:

```bash
info  [timestamp] nodeop          controller.cpp:2375  log_applied          ] Produced block 14e5cb41b06b7020... #4246 @ [timestamp] signed by sysio [trxs: 0, lib: 4244, net: 0, cpu: 100 us, elapsed: 82 us, producing time: 462421 us]
info  [timestamp] nodeop          controller.cpp:2375  log_applied          ] Produced block c9bb3eb9c65b6971... #4247 @ [timestamp] signed by sysio [trxs: 0, lib: 4245, net: 0, cpu: 100 us, elapsed: 90 us, producing time: 462358 us]
info  [timestamp] nodeop          controller.cpp:2375  log_applied          ] Produced block a505dcb166388262... #4248 @ 2026-03-16T15:56:46.500 signed by sysio [trxs: 0, lib: 4246, net: 0, cpu: 100 us, elapsed: 81 us, producing time: 462054 us]
```

Check that timestamps are recent and block numbers are increasing.

To exit logs: <kbd>Ctrl</kbd> + <kbd>C</kbd>

### Check the Wallet

The installer ran under `sudo`, so check the root user's wallet.

```sh
sudo clio wallet list
```

**Example output** for a locked wallet

```console
Wallets:
[
  "default"
]
```

:::warning[IMPORTANT]
Wallets belong to the user running the wallet daemon. Use the same Linux user throughout the wallet steps.
:::

If you see `default *`, the wallet is already open and unlocked. A name without `*` means it is locked. If the name is absent, check the user and wallet daemon before opening it. Follow [Manage Local Wallet](./manage-local-wallet-with-clio.md) for the next step.

### Check `nodeop` endpoints

This step ensures that the RPC API is functioning properly. You can choose one of the following methods:

#### 3.1. Using `clio`

```bash
clio -u http://127.0.0.1:8888 get info
clio -u http://127.0.0.1:8888 get account sysio
```

During trusted setup on the isolated host, verify the node and compare `sysio`'s authority with the public key provisioned for this chain. Record the `chain_id` returned by `get info` for later checks. The installer template's `initial_chain_id` and the sample output below are unreliable substitutes.

#### 3.2. HTTP GET request to `/get_info`

Use your browser to access the `get_info` endpoint from the `chain_api_plugin`. Simply click [http://localhost:8888/v1/chain/get_info](http://localhost:8888/v1/chain/get_info).

import BrowserWindow from '@site/src/components/BrowserWindow';

<BrowserWindow url="http://localhost:8888/v1/chain/get_info">
     ```json
       {
        "server_version": "345c51c7",
        "chain_id": "fc14abfad38fd1977d5096e4bd12bfe5dd1154e971743a5a222040951f7a7306",
        "head_block_num": 777,
        "last_irreversible_block_num": 775,
        "last_irreversible_block_id": "000003072d65064754524a9afc1644747158b6168b69f5333e157aa9584d9ed9",
        "head_block_id": "00000309975f63927f8a268a6c4f90dc0dcf1fcd6aa973245e68480e910793b1",
        "head_block_time": "2026-03-18T17:24:59.500",
        "head_block_producer": "sysio",
        "virtual_block_cpu_limit": 434132,
        "virtual_block_net_limit": 2278612,
        "block_cpu_limit": 200000,
        "block_net_limit": 1048576,
        "server_version_string": "v1.0.0-dev",
        "fork_db_head_block_num": 777,
        "fork_db_head_block_id": "00000309975f63927f8a268a6c4f90dc0dcf1fcd6aa973245e68480e910793b1",
        "server_full_version_string": "v1.0.0-dev-345c51c7b89a6821d4f351f3bdbd0838d8314ea2",
        "total_cpu_weight": 500,
        "total_net_weight": 500,
        "earliest_available_block_num": 1,
        "last_irreversible_block_time": "2026-03-18T17:24:58.500"
      }
   ```
 </BrowserWindow>

Alternatively, check the endpoint directly from your terminal using the command:

```sh
curl http://localhost:8888/v1/chain/get_info | jq .
```

---

Third-party tools used in the steps above:

- [JSON Formatter Chrome Extension](https://chromewebstore.google.com/detail/json-formatter/bcjindcccaagfpapjjmafapmmgkkhgoa?hl=en)
- [curl](https://curl.se/)
- [jq](https://jqlang.github.io/jq/download/)

### Troubleshooting

Older builds can fail with a message like this.

```console
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
Note, selecting 'wire-sysio' instead of './wire-sysio-6.0.0-dev_amd64.deb'
Some packages could not be installed. This may mean that you have
requested an impossible situation or if you are using the unstable
distribution that some required packages have not yet been created
or been moved out of Incoming.
The following information may help to resolve the situation:
The following packages have unmet dependencies:
 sysio : Depends: libssl1.1 but it is not installable
         Depends: libicu60 but it is not installable
E: Unable to correct problems, you have held broken packages.
```

Check your host before choosing a package.

```sh
cat /etc/os-release
dpkg --print-architecture
```

If a package requires unavailable libraries such as `libssl1.1` or `libicu60`, check the Ubuntu release, architecture and Wire package build. Use a matching distribution package and its supported dependencies. Avoid mixing packages from older Ubuntu releases into a fresh installation. If no matching build is available, record the package versions and exact dependency error for the maintainer.
