The network must ensure that:

* Bob gets the proper cyphertext fragment from Eve upon request.
* Eve gets paid for providing the proper cyphertext fragment (and possibly other duties).

* **Bounced Check Corkboard**: Eve provides to Bob, but Bob dines-and-dashes.  Eve announces Bob's bad behavior.  Other nodes housing Bob's fragments refuse to deal with Bob until he settles his bill with Eve.

** #1) What incentive do the nodes have to ignore Bob?  After all, Bob refusing to pay Eve doesn't mean for sure that he'll shaft them.
** #2) What if Eve lies?  What if Bob paid and Eve still claims he didn't?  -- Bob needs to have a proves smart contract which he completed with Eve which makes specific reference to the fragment in question.


* Is it possible for Eve to prove that she fulfilled her duty to Alice and Bob?
* How can we issue a challenge that is, to Eve, indistinguishable from a proper re-encryption job, but that is impervious to cheating by colluding nodes?
* How can we prevent Bob from dine-and-dashing?

## Rules

* Challenges must be indistinguishable from re-encryption tasks.
