**The protocol described on this page is a brainstorm, not a finalized specification or whitepaper.  The best ideas will become part of our protocol; the others won't.  We welcome Pull Requests which can help us distinguish the latter from the former.**

NuCypher-KMS empowers actors to share with groups of people across the internet through untrusted intermediaries.

Traditionally, narratives explaining the interchange involved in such a system involve a cast of characters including, at least, Alice, who seeks to share a secret, and Bob, who hopes to be in on Alice's secret.  Our cast includes several other characters who are unique to the power dynamics of proxy re-encryption. 

## Cast of Characters

#### Alice

Alice wants to provisionally share secrets with dozens or hundreds of other people and she's willing to pay a reasonable rate to delegate the hard parts to someone else.

Alice wants to be able to subsequently revoke access.  And she may decide subsequently to disappear, never to be heard from again.  However, she expects that her contracts will be fulfilled and thus that secrets will continue to be be shared with (and only with) those she has authorized.

To gain assurance over these matters, Alice contracts with **Ursula**, an *untrusted re-encryption proxy*, agreeing to pay Ursula to re-encrypt content for newly authorized viewers, and to revoke access when told to do so.

#### Ursula

"Ursula" is not a name that is typical of cryptography narratives, but represents a character in the NuCypher narrative who is pivotal in proxy re-encryption.  Ursula is an **untrusted re-encryption proxy**, and makes a living at it.

When Ursula decides to open for business, she publicizes a few important pieces of knowledge:

* Her public key
* The existence of her Stake, which she uses in part to assert capacity and commitment.
* Whether or not she is accepting new clients, should Alice wish to inquire.

Ursula considers an offer from Alice - a Policy.  This Policy requires Ursula to store fragments of a key "a kFrag" which can be used to re-encrypt ciphertext so that a specific character can read it.  For this service, Alice will pay Ursula each time she successfully re-encrypts data.

If Ursula accepts, Alice sends her a few important things:

* An account, whose key is used to sign the agreement, which will be used to pay Ursula for her services ("The Fund").  Ursula might also be paid by the re-encryption audience.  In fact, Alice may choose not to put any tokens in The Fund at all, leaving her audience to pay as they go.
* A list of public keys which are authorized to debit from The Fund.
* The kFrag.
* A "challenge pack" (more on this later) and a "treasure map" which lists other Ursulas who possess other kFrags in the same group.  These are encrypted so that Ursula can't read them, but she is expected to deliver them on demand during the duration of The Policy.


she finds herself fielding inquiries from **Bob**, the person with whom Alice hopes to secretly communicate.

#### Bob

Bob and Alice go way back.  Bob has shared his public key with Alice, which Alice can then use to generate a set of re-encryption "key fragments" ("kFrags"), a subset of which (a "critical key mass") can be used to gain access to The Secret.

Knowing that Alice has contracted with Ursula, Bob spends some time searching for Ursula.  Once he finds her, he requests the Challenge Pack and Treasure Map.



