# Node ID Creation

When a node (Ursula) wants to join the NuCypher network, they will be required to get a Node ID.
This allows all the actors on the network to identify specific Ursula nodes that are active on the network.

## ID Generation

Node ID generation is done on the Ethereum blockchain via smart contracts through something similar to an auction.

Per block, there will only be a limited number of IDs that will be available. This can be as small as one node per block or as many as thousands per block. This number can be a set percentage of the number of nodes requesting IDs, too.

Using a smart contract, we will be able to hold this "ID Auction" and reward the highest stakers with IDs. These IDs are derived from a hash of the previous block. When we need multiple IDs per block, we will append a counter based on the staker's position in the auction.

### Auction

When our auction happens, Stakers will send the tokens that they are willing to join the network with to our smart contract. The smart contract will record which Stakers are wanting to join the network and it keeps track of how many tokens each Staker wants to join the network with.

When the block time is over, we decide who the auction winners are. The winners will be the top Stakers of that block duration and they will be rewarded with a Node ID. The number of winners can be variable based on a percentage of the amount of stakers trying to join in, or it can be a hardcoded number. We take the Keccak-256 hash of the previous block and a counter of the winner's position -- this hexdigest becomes the Staker's Node ID.

### Why?

Why should IDs be generated in this manner? Well, it offers two benefits:

1. A malicious Ursula won't be able to bruteforce IDs to get a hamming distance to a kFrag that they want for any malicious reason. (Maybe they want to control all the kFrags to Hillary Clinton's emails!)

2. Game theory. By limiting the amount of nodes that can join during a time frame and allowing the highest staking nodes to join helps drive value in the currency.

## Miscellaneous

During this auction, we will also be able to use this as a way of recording Ursula's cert information on the blockchain.