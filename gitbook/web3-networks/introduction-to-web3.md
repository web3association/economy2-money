---
description: >-
  An overview of how the web evolved towards Web3, what a Web3 network is and
  why shared ledgers matter for money.
---

# Introduction to Web3

The previous section explained why money that can be held at almost no cost gives its holders an advantage, and how demurrage could reduce it. The rest of this documentation applies those ideas to Web3 networks.

Before looking at how exchange works on these networks, it helps to be clear about what Web3 means and what a Web3 network is. This page gives a short summary of both, and the pages that follow go into more detail.

Web3 describes a stage in the development of the internet. It is easiest to understand alongside the stages that came before it, which are often summarised as read, read and write, and read, write and own.

<br>

## Web 1.0: read

Web 1.0 was the first version of the World Wide Web, prominent from around 1991 to 2004. Most websites were static pages, such as personal homepages and small business sites made up of text and images. People mainly used the web to find and read information, and most users consumed content rather than producing it.

<br>

## Web 2.0: read and write

Web 2.0 was the second stage of the web. It was characterised by user-generated content, with people creating and sharing their own material online. Blogs, forums, social networks, video platforms and online marketplaces became common, and websites became far more interactive as JavaScript, HTML and CSS developed.

Web 2.0 made it easy for anyone to publish and take part online. However, the platforms hosting this activity also held the content, the data and the records of transactions. Control consolidated in a small number of large technology companies, giving them growing influence over what people could publish, how their data was used and who could access particular services.

<br>

## Web3: read, write and own

Web3 is the latest and ongoing stage of the web's development. It is characterised by an effort to decentralise the services people use online, so that control over money, data and identity is not concentrated in a few organisations.

Instead of relying on one company to keep the authoritative record of who owns what, Web3 services are built on networks that many independent participants operate together. These networks keep a shared record, and the rules for changing it are set out in openly published software.

This allows people to hold and transfer digital assets directly, rather than holding a balance on a platform that the platform controls. It is where the idea of ownership in "read, write and own" comes from.

The term Web3 was coined in 2014 by Gavin Wood, a co-founder of Ethereum. It is sometimes written as Web 3.0, although that name has also been used for other ideas, such as the semantic web. This documentation uses Web3 only in the sense described here.

<br>

## Common characteristics

Web3 networks and the services built on them usually share several characteristics:

* **Decentralised operation.** The network is run by many independent operators rather than by a single organisation.
* **A shared, verifiable record.** Transactions are recorded on a ledger that anyone can inspect and check against the network's rules.
* **Open-source software.** The software is usually public, so anyone can examine the rules, run the software themselves or build on it.
* **Permissionless access.** Anyone can usually create a wallet and use the network without needing approval from an account provider.
* **Direct ownership.** People control their assets with their own cryptographic credentials rather than through an account that someone else holds for them.

These are aims rather than guarantees. Networks differ in how decentralised and open they are, and many people still reach them through exchanges, wallet providers and other companies. Direct ownership also brings responsibility: a lost credential or a mistaken transaction may not be recoverable. Later pages look at these trade-offs in more detail.

<br>

## What is a Web3 network?

A Web3 network is a digital system in which many independent computers keep a shared record of balances and transactions, and agree on changes to that record by following a common set of rules. The record is known as a distributed ledger. The rules are defined by the network's protocol and applied by the software that each participant runs.

Bitcoin, launched in 2009, was the first widely used network of this kind and was designed mainly to transfer its own coin. Ethereum, launched in 2015, added general-purpose programs known as smart contracts, which made it possible to create tokens and applications on top of the network. Much of this documentation assumes a programmable network of this kind, since tokens and smart contracts depend on it.

<br>

## Building blocks

Most Web3 networks are built from the same basic parts:

* **Distributed ledger.** The shared record of which addresses control which assets. Many participants hold copies, and no single copy is the authority. Most networks are blockchains, which group transactions into blocks, each linked to the one before it.
* **Nodes and node operators.** Nodes are computers running the network's software. They check that transactions follow the rules and keep the ledger up to date. The people and organisations that run them are node operators.
* **Consensus.** The process through which nodes agree on which transactions are accepted and in what order, even when some participants are unreliable or dishonest. Proof of work and proof of stake are the best-known approaches.
* **Wallets.** The software people use to manage the credentials that control their assets and to authorise transactions.
* **The network coin.** The network's native asset. It is used to pay for transactions and reward node operators and, on many networks, to secure consensus or take part in governance. Examples include ETH on Ethereum, SOL on Solana and ADA on Cardano.
* **Smart contracts and tokens.** Smart contracts are programs that the network runs according to fixed rules. They can be used to create tokens, which can represent money, ownership, membership or other forms of value.

The diagram below shows how these parts fit together. The infrastructure and the network coin make up the protocol level, which every user of the network depends on. Tokens and applications are built on top of it and can be designed for particular communities and purposes.

<figure><img src="../.gitbook/assets/web3-network-layers.svg" alt="Diagram of the layers of a Web3 network. Network infrastructure and the network coin form the protocol level, which is simple, predictable and mission critical. Tokens and applications form the application level, which is flexible, community governed and keeps failures contained."><figcaption></figcaption></figure>

<br>

## A simple example

Suppose Alice wants to send Bob some coins. She uses her wallet to create a transaction and authorise it with her credentials, and the wallet sends it to the network.

Nodes check that Alice controls the coins and has not already spent them. The network's consensus process places the transaction in order with others, and the ledger is updated so that the coins are recorded against Bob's address. Alice pays a small fee in the network coin, which goes towards the operators who processed the transaction.

No bank or payment company keeps the definitive record of the transfer. The record is kept and checked by the network as a whole.

<br>

## Why Web3 networks matter for money

Web3 networks are central to this documentation for several reasons:

* **Each network is a monetary system.** Every network has a native coin with its own rules for supply and use. Those rules shape who the network rewards and who gains influence over it.
* **Networks need lasting income.** Node operators must be paid for as long as the network runs. This raises the question of how a network pays for itself over the long term without relying on high fees or continually issuing new coins.
* **Rules can be applied automatically.** Every balance is recorded on the ledger and every change follows published rules. A charge on holding balances, such as demurrage, can therefore be applied consistently and transparently, without stamps or a bank to collect it.
* **Communities can create their own money.** Tokens let communities create forms of money with their own rules on shared infrastructure, without building a network of their own.
