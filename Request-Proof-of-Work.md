**The protocol described on this page is a brainstorm, not a finalized specification or whitepaper.  The best ideas will become part of our protocol; the others won't.  We welcome Pull Requests which can help us distinguish the latter from the former.**

# Request Proof of Work

To prevent denial of service attacks to re-encryption nodes, various other forms of request spam, and replay attacks, a proof of work algorithm may be used as a means to verify an authentic request.

The current issue facing proof of work algorithms such as Hashcash-SHA256 is that they are too easily implemented into ASIC hardware. In our system, this would allow attackers with such specialized hardware the ability to do largescale attacks on the network.

To prevent this, a memory-intense algorithm must be used. Litecoin uses the Scrypt password hashing function and implements this as Hashcash-Scrypt. ZCash uses a more specific algorithm known as Equihash which is built specifically for the birthday problem.

In our model, a client ("Bob") wanting to make a request would get seed data from the Re-encryption node ("Ursula") and use that to solve an Equihash problem. After solving it, Bob would add the solution to his request and sign it.

Ursula would receive this request, verify Bob's signature, and then verify the proof of work solution. When she accepts it, she will record it and continue with the re-encryption.

Ursula will hold on to the solution for the length of the time as the re-encryption key is active to prevent replay attacks.