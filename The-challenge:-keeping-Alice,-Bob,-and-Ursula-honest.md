**The protocol described on this page is a brainstorm, not a finalized specification or whitepaper.  The best ideas will become part of our protocol; the others won't.  We welcome Pull Requests which can help us distinguish the latter from the former.**

Alice is ready to enlist the services of Ursula, an untrusted re-encryption proxy.

Alice sends to Ursula a fragment of a re-encryption key (a "kFrag") and a "challenge pack," a three-column spreadsheet where column A are random secrets ("Challenges") and column B are corresponding outputs when values from column A are re-encrypted using the kFrag ("Imprints").  In the third column, Alice signs the values of the first two columns ("Alice's testimony").

Alice also includes a [[Treasure Map|How Bob Met Ursula#Treasure Map]].

The challenge pack is encrypted with Bob's public key and signed by Alice.

Alice directs Bob to derive an "Id" to use for the purpose of making a request to The Network - Bob creates an Id by (for example), hashing a combination of his public key, Alice's public key, and a path specification in a filesystem.  Having done that, Bob is ready to request re-encryption services.

First, Bob queries the network using the Id, indicating his desire to interface with the bearer one of the challenge pack - kFrag combinations corresponding to the Id.  Ursula responds, sending Bob the challenge pack, (which, again Alice has encrypted with Bob's public key).

Bob decrypts the challenge pack.  While keeping the lion's share of challenge pairs for himself to use as Challenges, Bob takes sets aside a small subset of the challenge pairs to be used as [[Verifications]].  For each of these pairs, he signs both the Challenge and the pair itself.  He then sends them to nodes which are *not* in the treasure map.

When asking Ursula for re-encryption services, Bob can provide any number of inputs.  Of these, some can be legitimate c-ins and others challenges.  Ursula will probably not be able to distinguish between these, so it is her interest to re-encrypt both.

Ursula performs re-encryption on each object provided by Bob and gives back both the re-encryption result and a signed tuple of the input and output ("Ursula's testimony").

If all goes well, any re-encrypted c-ins are fragments of cyphertext Bob hopes to obtain ("cFrags").  Any re-encrypted challenges will be Imprints, which Bob can verify using the ChallengePack.

If Ursula returns an Imprint which does not match, Bob can use this against Ursula at a [[Trial|Twelve Angry Nodes]].


===Possible Pitfalls===
* A chaotic Ursula, having hashed both results, may choose to publicly proclaim fulfillment of the contract by using the result, but still refuse to provide Bob with the cFrag.

* A malicious Alice may provide misleading challenge packs to frustrate Ursula.  In cases where Alice and Bob are colluding, an innocent Ursula may be framed as being selfish or chaotic.