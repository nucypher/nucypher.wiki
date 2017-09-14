The milestones here are combinations of projects "ready" (in the minimal viable state).

The first thing we want to achieve is the user-facing API (pretty much to demonstrate developers how they can use the KMS):
[User-facing API](https://github.com/nucypher/nucypher-kms/projects/3)

Next, we want to achieve the state where we can run a network with "trusted" Ursulas without the blockchain. And we probably will have m-of-n re-encryption ready by that time:
[Network](https://github.com/nucypher/nucypher-kms/projects/1) + [User-facing API](https://github.com/nucypher/nucypher-kms/projects/3) + [Proxy re-encryption](https://github.com/nucypher/nucypher-kms/projects/5)

And finally, we want to add a blockchain layer which ensures Ursulas operate correctly:
[Network](https://github.com/nucypher/nucypher-kms/projects/1) + [User-facing API](https://github.com/nucypher/nucypher-kms/projects/3) + [Proxy re-encryption](https://github.com/nucypher/nucypher-kms/projects/5) + [Blockchain](https://github.com/nucypher/nucypher-kms/projects/4)