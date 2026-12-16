---
id: run-a-node-overview
title: Overview
group: h-no-count
---

HOPRd nodes play a crucial role in our decentralized network, operated by members of the HOPR community. Before setting up your own HOPRd node, we strongly recommend reviewing this overview page, which outlines all necessary details and requirements.

The HOPR network is open: you don't need to apply for access or wait for a slot. Before you set up your node, make sure you meet the requirements below.

The diagram below illustrates the relationship between key components involved in running and managing a HOPRd node within the HOPR network. Below is a breakdown of each component and its role:

- **HOPRd node**: Relays traffic in the HOPR network and earns tickets for it. It needs a small amount of xDai for on-chain transactions.

- **HOPR Safe and node module**: You create them with `hopli`. Your [HOPR Safe](../token/safestaking.md#why-is-hopr-using-safe) holds the **wxHOPR** that funds your node's payment channels and receives your rewards. You manage it in [Safe\{Wallet\}](./staking-hub.md).

- **REST API and Swagger UI**: Built into your node, to check its status and manage it. See [How to check if my node is working correctly](./troubleshooting.md#how-to-check-if-my-node-is-working-correctly).

- **[HOPR Network Dashboard](https://network.hoprnet.org/dashboard)**: Shows whether your node is online in the network.

- **HOPR Staking Hub**: Used to [wrap HOPR tokens](../token/token-wrapping.md) and to [withdraw wxHOPR from your Safe](./staking-hub.md#withdraw-wxhopr-from-your-safe).

## Requirements for participating in the HOPR network

There is no minimum stake. Your node needs at least `1 wxHOPR` in your Safe, at least `0.01 xDai` on the node, and enough funded outgoing channels to be eligible for Cover Traffic. The current requirement is set in the latest announcement on [HOPR's Telegram](https://t.me/hoprnet). See [Do I need a minimum stake to run a node?](./frequently-asked-questions.md#do-i-need-a-minimum-stake-to-run-a-node)

## Node system requirements

The minimum requirements for running **HOPRd** on your device are:

- Operating systems: Linux, or macOS with Docker
- 4 CPU cores
- 4 GB of RAM
- at least 5 GB of disk space
- an uplink that handles 100 Mbit/s in both directions

## Choose where and how to run your node

To earn rewards, your node must stay online 24/7 so Cover Traffic and other nodes can reach it. Choose a machine that can run continuously, then follow the installation guide for it.

### Dappnode

[Dappnode](https://dappnode.com) is an open-source platform for running blockchain nodes and decentralized apps (dApps) on your own hardware, managed from a web interface. Installing the HOPR package on Dappnode is the easiest way to run a single node. To create your node identity, Safe and node module, you also need a separate computer with Docker Desktop.

Follow the [Dappnode installation guide](./node-dappnode.md).

---

### VPS or your own computer

You can run one or several nodes on a Virtual Private Server (VPS) or on your own Linux or macOS computer. Either way, you need basic Unix command-line knowledge. To compare running a node on your own hardware with a VPS, read [this FAQ answer](./frequently-asked-questions.md#from-a-costefficiency-perspective-which-option-should-i-choose-running-a-node-on-physical-hardware-or-using-a-vps).

Install HOPRd with one of these methods:

- **[Docker](./node-docker.md)**: runs HOPRd in a single container. Easy to set up and works on any Linux or macOS machine with Docker installed.
- **[Docker Compose](./node-docker-compose.md)**: runs HOPRd with a configuration file and node monitoring tools, and suits running several nodes on one machine. Intended for advanced users.
- **[Binary](./node-binary.md)**: runs the precompiled HOPRd executable as a systemd service, with no container tooling. Linux only.