This is just a very rough sketch so far, to get some thoughts in writing:

#### Every period, all Ursulas participate in a swarming session.  This involves:
* Every Ursula transmits two lists of equal length to other Ursulas:
* * A list of tuples of the form [Arrangement.id, expiration]
* * A list of Alice.wallet_addresses (or perhaps Escrow identifiers - something to get Ursula paid, and perhaps provide redress for Alice if Ursula is found to be down)
* All Ursulas (or at least all who are up) thus get a full list of the arrangement IDs of all other up Ursulas.
* Upon the conclusion of the swarming session, all Ursulas save this complete list (this is a "Policy Block").
* Using a pre-agreed upon Ethereum block as a seed, some number of Ursulas are selected to act as Oracles.
* Oracle Ursulas commit a signed hash of the PolicyBlock as a transaction.

