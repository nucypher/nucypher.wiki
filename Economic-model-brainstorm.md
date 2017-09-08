**The protocol described on this page is a brainstorm, not a finalized specification or whitepaper.  The best ideas will become part of our protocol; the others won't.  We welcome Pull Requests which can help us distinguish the latter from the former.**

The network must ensure that:

* Bob gets the proper cyphertext fragment from Ursula upon request.
* Ursula gets paid for providing the proper cyphertext fragment (and possibly other duties).

* **Bounced Check Corkboard**: Ursula provides to Bob, but Bob dines-and-dashes.  Ursula announces Bob's bad behavior.  Other nodes housing Bob's fragments refuse to deal with Bob until he settles his bill with Ursula.

* #1) What incentive do the nodes have to ignore Bob?  After all, Bob refusing to pay Ursula doesn't mean for sure that he'll shaft them.

* #2) In order to protect Bob from a dishonest Ursula, Bob needs to have a smart contract which he completed with Ursula which makes specific reference to the fragment in question.

* #3) How can we ensure that Bob cannot get away with a large number, or even a full critical mass of cFrags before Ursula can announce that he dined-and-dashed?

* Is it possible for Ursula to prove that she fulfilled her duty to Alice and Bob?  (see [[Verification:-"Challenge-Pack"]]
* How can we issue a challenge that is, to Ursula, indistinguishable from a proper re-encryption job, but that is impervious to cheating by colluding nodes?  (again, [[Verification:-"Challenge-Pack"]])
* How can we prevent Bob from dine-and-dashing?
* Once we have limited the ability for Bob and Ursula to be either dishonest or chaotic, which powers have we inadvertently delegated to Alice and how can we check them?

## Rules

* Challenges must be indistinguishable from re-encryption tasks.
