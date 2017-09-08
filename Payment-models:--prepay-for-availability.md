**The protocol described on this page is a brainstorm, not a finalized specification or whitepaper.  The best ideas will become part of our protocol; the others won't.  We welcome Pull Requests which can help us distinguish the latter from the former.**

Intro
=======

In this protocol, Alice (or Bob?) pays only for availability of re-encryption keys. The protocol enforces correctness and online availability of all the nodes.
When Alice creates a policy, she sends kFrags (Alice -> Bob) and challenge packs encrypted for Bob and saves them with the nodes.

The protocol is described in a self-sustained way, repeating some of the things described in [[Verification:-"Challenge-Pack"]].

Normal behavior
=================

Alice agrees that Ursula(s) will handle kFrags for the specified time and pre-pays to the smart contract for that. If everything goes well, smart contract
unlocks the payment gradually (linearly), and Ursula can withdraw the "vested" amount at any time. Only if Ursula misbehaves, the vesting can stop.

In order to prevent DDOS attacks, Bob can use proof-of-work. If there are too many requests going to Bob's kFrag, the difficulty for this kFrag goes up.

What gets published in the contract for the agreement between Ursula and Alice::

    hash(kFrag), ursula_pubkey, alice_pubkey, sig(alice, hash(kFrag))

Ursula should agree to handle it::

    sig(ursula, hash(kFrag))

Detection of misbehaving nodes
================================

In order to make it possible to detect misbehaving nodes, when Alice deploys a new set of kFrags, she needs to also record a "challenge pack", encrypted for
Bob. The challenge pack contains tuples ``challenge = (ch_i, ch_j)`` signed by Alice ``sig(alice, challenge)``, where::

    ch_i = secure_random()
    ch_j = reencrypt(kFrag, ch_i)
    ch_h = hash(kFrag)

There is also a signature of ``ch_i`` attached. So all the Alice's signatures for this challenge are::

    sig(alice, ch_h + ch_i)
    sig(alice, ch_h + challenge)

At any time, Bob can report misbehaving nodes using the challenge pack protocol. After successfully reporting, Bob gets rewarded if Ursula was caught not
re-encrypting properly.

Possible misbehavior modes:

* Ursula not being online for re-encryption;
* Ursula returning false results;
* Alice producing the wrong challenge pack intentionally, in order to frame Ursula as guilty;
* Bob trying to spam Ursula(s) in order to damage the system's availability (alternatively, EvilBob trying to make Ursulas who handle Bob's kFrags
  unavailable).

Ursula's misbehavior can be caused by Ursula forgetting the kFrag, refusing to operate (because she doesn't like Bob) or Ursula simply going offline.

The protocol will look like:
------------------------------

Bob challenges Ursula with a value from challenge pack::

    Ursula, decrypt: ch_i

If Ursula doesn't respond in time, Bob publishes the input string (signed by Alice) to the smart contact (or oracles)::

    Alert, Ursula didn't decrypt: ch_i, ch_h, sig(alice, ch_h + ch_i), alice_pubkey

If Ursula doesn't respond in the next few blocks, she gets penalized after some specified number of blocks.

If Ursula responds but it's garbage, we get to the next point; if it's not garbage - money don't get seized. In any case, Ursula says::

    ch_i, ch_u, ch_h, sig(ursula, hash(ch_i + ch_u + ch_h)), ursula_pubkey

If Ursula returns garbage, Bob published both Ursula's response (signed by Ursula) and the input challenge (signed by Alice) to the smart contract (or if Bob
doesn't do that, Ursula was ok and continue)::

    Guys, Ursula got the wrong result! ch_i, ch_j, ch_h, sig(alice, ch_h + ch_i + ch_j)

Smart contract can verify that Ursula's response is not the same as the challenge pack response, so it starts waiting for Ursula to publish here rekey if she
wants to prove that Alice was lying about the value in the challenge pack::

    I (Ursula) did everything right, just verify it yourself: kFrag, sig(ursula, hash(kFrag))

If Ursula publishes the correct rekey, she gets Alice's prepaid money, but if she doesn't - she gets penalized. If the kFrag was indeed correct, Alice lied
about the challenge, and, hence, she plotted that from the very beginning to frame Ursula, and Alice's kFrag is not of any value.

If Ursula ended up being penalized, Bob gets the seized money.
