Alice is ready to enlist the services of Ursula.

Alice sends to Ursula a fragment of a re-encryption key (a "kFrag") and a "challenge pack," a two-column spreadsheet where column A are random secrets and column B are corresponding outputs when values from column A are re-encrypted using the kFrag.  The "challenge pack" is encrypted with Bob's public key and signed by Alice.

Bob is ready to engage Ursula for re-encryption of his cyphertext input, "a c-in".

First, Bob announces to the network his desire for a challenge pack corresponding to a unique ID.  Ursula responds, sending Bob the challenge pack, which Alice has encrypted with Bob's public key.

Bob decrypts the challenge pack.  Starting from the first row, he takes the value from column A (the "challenge") and hashes it.  He signs the digest and broadcasts it.

He gives to Ursula the c-in and the challenge.  Ursula will probably not be able to distinguish which is the legitimate c-in and which is the challenge.

Ursula gives back to Bob both re-encryption results: the re-encrypted c-in is a fragment of the cyphertext Bob hopes to obtain (a "cFrag"); the re-encrypted challenge ("result") can now be compared to Bob's challenge pack and verified as correct.

Additionally, Ursula can hash the results of re-encryption, quickly discovering that one of them matches the digest broadcast by Bob.  In order to prove her veracity, Ursula can publish this result so that Witnesses can verify that the Result is the appropriate message to hash in order to match Bob's broadcast.

===Possible Pitfalls===
* A chaotic Ursula, having hashed both results, may choose to publicly proclaim fulfillment of the contract by using the result, but still refuse to provide Bob with the cFrag.

* A malicious Alice may provide misleading challenge packs to frustrate Ursula.  In cases where Alice and Bob are colluding, an innocent Ursula may be framed as being selfish or chaotic.