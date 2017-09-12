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

Miners (or let's call them *oracles* for this purpose) who hold collateral operate off-chain publish a list of transactions (e.g. who pays who according to
the protocol, due to misbehaving etc). Hash of the chosen list is stored on blockchain. Then, they vote on which of these transactions are correct and which
are not. The voting happens on-chain. The result of the vote determines whether the proposed transaction really happened or not.

The vote is also considered to be a bet on the result of the vote. If an oracle bets correctly (e.g. if his vote agrees with what others think) - he gets a
reward. Otherwise, he gets penalised.

Preparing a list of transactions to vote on
=============================================
Firstly, the oracles should agree on which transactions to vote on. It is important that they vote on the same list because otherwise they may get penalized
by the protocol without being wrong.

In brief, every oracle in the proposed protocol publishes a hash of his proposed list on upchain. The hash of the next block pseudo-randomly determines the
hash of the list which will be voted on. Every oracle sends an acknowledge that they can see the corresponding transaction list on the downchain. If more than
50% can see this list, the voting will proceed (only with oracles who acknowledged). However if they haven't, the selection of the list is repeated.

The transaction list is sotred in the form:

    <Source address>, <Destination address>, <Value>
    ...

Pseudo-code to select the list of transactions to vote on:

    N_oracles = ...
    observed_list = 0

    while observed_list / N_oracles < 0.50:
        observed_list = 0

        # Stage 1.
        # Oracles publish their lists
        for oracle in oracles:
            with oracle:
                publish_downchain(oracle, transaction_list)
                publish_upchain(contract, oracle, hash(transaction_list))

        # Stage 2.
        # The list which hash is closest to the latest block is the one to vote on
        wait(next_block)
        list_hash = argmin({list_hash -> dist(list_hash, block_hash)})

        # Stage 3.
        # Oracles acknowledge that they saw the transaction list on downchain
        for oracle in oracles:
            with oracle:
                if list_hash in downchain and hash(downchain[list_hash] == list_hash):
                    observed_list += 1

    # We get here only when >50% of oracles saw that list of transactions

Voting on transactions
==================
Now everyone knows which `transaction_list` to vote on. The votes of each oracle will look like a list of bits with the length of transaction list.

Non-anonymous voting
-----------------------
The naive voting scheme works like:

    for oracle in oracles:
        with oracle:
            for i, txs in enumerate(transaction_list):
                tx_vote[i] += 0 / 1  # result of an oracle-side validation

    for vote, tx in zip(tx_vote, transaction_list):
        if vote > len(oracles) / 2:
            execute(tx)
            ... penalize those who voted othervise ...

In order to save on gas, all the transactions are voted on in one transaction.
The problem with this method is that the result of each oracle's vote is publicly broadcasted. And since normally almost nobody cheats, it's very tempting to
look at what the first oracle submitted and just repeat his vote.
If in order to figure out whether the transaction should happen or not we should do a relatively simple computation (e.g. validating 2 signatures and possibly
do 1 re-encryption, like in [[Payment-models:--prepay-for-availability]]), it's probably easier to just validate. However when tests become more complex, it's easier to repeat the vote of the first oracle,
undermining the security of the scheme.

Anonymous voting
-------------------
It is possible to do fully anonymous voting on Ethereum blockchain, but it's expensive [Paper](https://eprint.iacr.org/2017/110.pdf),
[Github](https://github.com/stonecoldpat/anonymousvoting).

We don't have to do fully anonymous voting, however. We require the participants to just commit to their vote before the poll, but we want to know who voted
for what after we've calculated the results. So, the voting scheme could simply be:

    # Commit phase
    for oracle in oracles:
        with oracle:
            nonce = secure_random()
            publish(sha3(nonce + vote))

    # De-anonymize ourselves and vote
    for oracle in oracles:
        with oracle:
            publish(nonce, vote)
        verify(sha3(nonce + vote) is correct)

    # Now, as we know the exact votes, execute a non-anonymous scheme
    total_vote = sum(correct votes)
