Intro
=======

In this protocol, Alice (or Bob?) pays only for availability of re-encryption keys. The protocol enforces correctness and online availability of all the nodes.
When Alice creates a policy, she sends kFrags (Alice -> Bob) and challenge packs encrypted for Bob and saves them with the nodes.

Normal behavior
=================
Alice agrees that Ursula(s) will handle kFrags for the specified time and pre-pays to the smart contract for that. If everything goes well, smart contract
unlocks the payment gradually (linearly), and Ursula can withdraw the "vested" amount at any time.

Detection of misbehaving nodes
================================


Rutine availability checks
============================
