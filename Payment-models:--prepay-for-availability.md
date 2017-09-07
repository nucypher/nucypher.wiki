Intro
=======

In this protocol, Alice (or Bob?) pays only for availability of re-encryption keys. The protocol enforces correctness and online availability of all the nodes.
When Alice creates a policy, she sends kFrags (Alice -> Bob) and challenge packs encrypted for Bob and saves them with the nodes.

The protocol is described in a self-sustained way, repeating some of the things described in [[Verification:-"Challenge-Pack"]].

Normal behavior
=================

Alice agrees that Ursula(s) will handle kFrags for the specified time and pre-pays to the smart contract for that. If everything goes well, smart contract
unlocks the payment gradually (linearly), and Ursula can withdraw the "vested" amount at any time.

In order to prevent DDOS attacks, Bob can use proof-of-work. If there are too many requests going to Bob's kFrag, the difficulty for this kFrag goes up.

Detection of misbehaving nodes
================================

In order to make it possible to detect misbehaving nodes, when Alice deploys a new set of kFrags, she needs to also record a "challenge pack", encrypted for
Bob. The challenge pack contains tuples ``challenge = (c_c_in, c_c_frag_out)`` signed by Alice ``sig(alice, challenge)``, where::

    c_c_in = secure_random()
    c_c_frag_out = reencrypt(kFrag, c_c_in)

At any time, Bob can report misbehaving nodes using the challenge pack protocol. After successfully reporting, Bob gets rewarded if Ursula was caught not
re-encrypting properly.

Misbehavior modes:

* Not being online for re-encryption
* Returning false results

Both can be because of forgetting the kFrag, or Ursula simply going offline.

The protocol will look like:

* Bob challenges Ursula with a value from challenge pack
* If Ursula doesn't respond in time, Bob publishes the input string (signed by Alice) to the smart contact
* If Ursula doesn't respond in the next few blocks, she gets penalized
* If Ursula responds but it's garbage, we get to the next point; if it's not garbage - money don't get seized
* If Ursula returns garbage, Bob published both Ursula's response (signed by Ursula) and the input challenge (signed by Alice) to the smart contract
* Smart contract can verify that Ursula's response is not the same as the challenge pack response, so it starts waiting for Ursula to publish here rekey if she
  wants to prove that Alice was lying about the value in the challenge pack
* If Ursula publishes the correct rekey, she gets Alice's prepaid money, but if she doesn't - she gets penalized
* If Ursula ended up being penalized, Bob gets the seized money
