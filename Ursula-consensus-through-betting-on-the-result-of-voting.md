Handling every single transaction on-chain makes writing applications with NuCypher way too expensive. This method allows to scale up the consensus. Apart from
being more cost-effective, it would allow using algorithms which are completely impractical on Ethereum blockchain or/and require interaction with the external
world.

Motivation
============
Ethereum blockchain is very secure, but executing everything on-chain is really, really expensive (sometimes cannot fit in one transaction). The protocol here
describes one of the ways to scale up the consensus using participants of the network who hold our token as "oracles".

High-level description of the protocol
==========================================
Let's call Ethereum (or similar) "expensive and secure" blockchain *upchain* and the place where data in our system is stored - *downchain*. The *downchain*
doesn't have to be a blockchain at all, it could be just a decentralized, public key-value store.

Miners (or let's call them oracles for this purpose) who hold collateral operate off-chain to publish a list of transactions (e.g. who pays who according to
the protocol, due to misbehaving etc). Hash of the chosen list is stored on blockchain. Then, they vote on which of these transactions are correct and which
are not. The voting happens on-chain. The vote is also considered to be a bet on the result of the vote.

If an oracle bets correctly (e.g. if his vote agrees with what others think) - he gets a reward. Otherwise, he gets penalised.

Preparing a list of transactions to vote on
=============================================

Anonymous voting
==================

Optimizing gas pricing
========================
