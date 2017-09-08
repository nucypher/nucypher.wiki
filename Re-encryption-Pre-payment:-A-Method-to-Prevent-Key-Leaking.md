**The protocol described on this page is a brainstorm, not a finalized specification or whitepaper.  The best ideas will become part of our protocol; the others won't.  We welcome Pull Requests which can help us distinguish the latter from the former.**

# Re-encryption Pre-payment

Re-encryption pre-payment is a method to incentivize Nodes from leaking re-encryption keys.

When Alice wants to distribute a re-encryption key, she will deposit an amount of tokens that last for every re-encryption. When a node (Ursula) re-encrypts a cIn, it will draw from the amount of tokens that Alice deposited. When this amount is depleted, the key is considered revoked.

Put simply, Alice pays more for more re-encryptions.

In this model, nodes will be incentivized from leaking this key to allow them to get the maximum number of tokens out of this contract.

If a key is leaked, the remaining amount of tokens are returned to Alice. If Alice wants to revoke a key, she releases the key to the network and her remaining tokens are returned to her after settlement.

A settlement includes paying the nodes who performed re-encryptions prior to the revocation.