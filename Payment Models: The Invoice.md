When Alice proposes a Contract to Ursula, Alice sets a Job Price - the amount Ursula will receive for each re-encryption she performs.  Alice deposits into an address specifically assigned to the kFrag in question (a "Fund") in order to cover the Job Price into the future.

To request re-encryption service from Ursula, Bob provides her with any number of signed cyphertext inputs.  Any number of these may be be [[challenges|The-challenge:-keeping-Alice,-Bob,-and-Ursula-honest]].

Along with these, Bob must include a signed "Work Order," indicating the number of re-encryption tasks Ursula will have ever performed after the job is complete.  To do this, of course, Bob simply adds the previous total with the number being requested.

Ursula performs re-encryption on each object provided by Bob and gives back both the re-encryption result and a signed tuple of the input and output ("Ursula's testimony").

Additionally, Ursula keeps a tuple of the signed input and her output as an "Invoice."

Of course, before performing a Job, Ursula will want to check the Fund to ensure that enough money exists to cover any outstanding Invoices plus the newly requested Work Order.

In order to prevent Bob from giving a false total in his Work Order, Ursula counts the Invoices which include Bob's signature and compares it to Bob's calculation.  If these numbers differ, Ursula tells Bob the total as she understand it.  Bob can choose to comply or dispute.  If he disputes the total, the matter is handled at a [[Trial|Twelve Angry Nodes]].

At a time of her choosing, Ursula can send Work Orders to the Contract and be paid from the Fund.