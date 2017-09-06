Alice is ready to enlist the services of Ursula, an untrusted re-encryption proxy.

Alice sends to Ursula a fragment of a re-encryption key (a "kFrag") and a "challenge pack," a two-column spreadsheet where column A are random secrets ("Challenges") and column B are corresponding outputs when values from column A are re-encrypted using the kFrag ("Results").  The challenge pack is encrypted with Bob's public key and signed by Alice.

Alice directs Bob to derive an "Id" to use for the purpose of making a request to The Network - Bob creates an Id by (for example), hashing a combination of his public key, Alice's public key, and a path specification in a filesystem.  Having done that, Bob is ready to request re-encryption services.

First, Bob queries the network using the Id, indicating his desire to interface with the bearer one of the challenge pack - kFrag combinations corresponding to the Id.  Ursula responds, sending Bob the challenge pack, (which, again Alice has encrypted with Bob's public key).

Bob decrypts the challenge pack.  Starting from the first row, he takes the value from column A (the "challenge") and hashes it.  He signs the digest and broadcasts it.

He gives to Ursula the c-in and the challenge.  Ursula will probably not be able to distinguish which is the legitimate c-in and which is the challenge, so it is her interest to re-encrypt both.

Ursula gives back to Bob both re-encryption results: the re-encrypted c-in is a fragment of the cyphertext Bob hopes to obtain (a "cFrag"); the re-encrypted challenge ("result") can now be compared to Bob's challenge pack and verified as correct.

Additionally, Ursula can hash the results of re-encryption, quickly discovering that one of them matches the digest broadcast by Bob.  In order to prove her veracity, Ursula can publish this result so that Jerry can verify that the Result is the appropriate message to hash in order to match Bob's broadcast.

===Possible Pitfalls===
* A chaotic Ursula, having hashed both results, may choose to publicly proclaim fulfillment of the contract by using the result, but still refuse to provide Bob with the cFrag.

* A malicious Alice may provide misleading challenge packs to frustrate Ursula.  In cases where Alice and Bob are colluding, an innocent Ursula may be framed as being selfish or chaotic.