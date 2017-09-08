**The protocol described on this page is a brainstorm, not a finalized specification or whitepaper.  The best ideas will become part of our protocol; the others won't.  We welcome Pull Requests which can help us distinguish the latter from the former.**

When Alice proposes a Contract to Ursula, Alice sets a Job Price (probably actually flexible and subject to market conditions) - the amount Ursula will receive for each re-encryption she performs.

Alice may pre-pay for any number of re-encryption jobs by providing signed tuples where the first element is a public key (to identify Bob) and the second element is an wallet address to be used to cover the costs.  Collectively, these represent a Fund

Anyone may request re-encryption service from Ursula - we'll refer to this customer as "Bob" even if it isn't the same person who holds the public key Alice understands to belong to Bob.

Bob must show Ursula a public key and, if he intends to self pay, an address.  Otherwise, of course, his public key must match the public key of an address in the Fund.

Ursula completes the onboarding process for Bob by sending him a nonce, indicating that she is ready to begin re-encrypting.

To request re-encryption service from Ursula, Bob provides her with any number of signed cyphertext inputs ("c-in").  Any number of these may be be [[challenges|The-challenge:-keeping-Alice,-Bob,-and-Ursula-honest]].  In addition to signing the c-ins, he also signs a tuple where the first element is a list of all the c-ins and the second element is the nonce.

Bob must also include a signed "Work Order," indicating the number of re-encryption tasks Ursula will have ever performed after the job is complete.  To do this, of course, Bob simply adds the previous total with the number being requested.

Ursula performs re-encryption on each object provided by Bob and gives back both the re-encryption result and a signed tuple of the input and output ("Ursula's testimony").

Additionally, Ursula keeps a tuple of the signed input and her output as an "Invoice."

Of course, before performing a Job, Ursula will want to check the Fund to ensure that enough money exists to cover any outstanding Invoices plus the newly requested Work Order.

In order to prevent Bob from giving a false total in his Work Order, Ursula counts the Invoices which include Bob's signature and compares it to Bob's calculation.  If these numbers differ, Ursula tells Bob the total as she understand it.  Bob can choose to comply or dispute.  If he disputes the total, the matter is handled at a [[Trial|Twelve Angry Nodes]].

At a time of her choosing, Ursula can send Work Orders to the Contract and be paid from the Fund.