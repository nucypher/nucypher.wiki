# NuCypher sidechain design

## Intro

When Bob asks Ursula to re-encrypt, he can go two ways. He can go totally
off-chain, and then he's on mercy of Ursulas being honest.

But Bob can also choose his request to be enforced. For that, he can log his
request on side-chain, and now, if Ursula doesn't
re-encrypt that in a certain timeframe, she gets slashed.

## Threat model. What we want to avoid

* Ursulas systematically not submitting blocks to the side-chain. We want
  the majority of Ursulas to do that.
* Ursulas submitting wrong blocks to side-chain.
* Ethereum miners forming blocks in such a way that they are selected more often
  as block submitters on the sidechain.
* Submitting blocks with valid but old re-encryptions onto the side-chain with
  the intent to create a spam attack.
* Bob submitting too many re-encryptions to overload validators of the
  side-chain or a specific Ursula.
* Causing wrong Ursulas to be penalized when exiting side-chain.
* Not being penalized while submitting wrong blocks (due to too high fees for
  others to submit proofs?).

## Sidechain

Ursula re-encrypting correctly, Ursula misbehaving and Ursula having a
re-encryption pending a are  the three things which we want to report to
blockchain.
These merged in three different Merkle trees.

Records in the first tree are: `(capsule, None, metainformation)` or
`(capsule, wrong_cfrag, metainformation)`, where `metainformation`
is all possible things we may need (signatures, etc) which are not important
to explain the essense of the protocol.
Let's call Merkle trees which can be used to prove that the node is faulty (or
not) as `tree_bad` and `tree_good` with Merkle roots
`root_bad` and `root_good`.

We have a sidechain with relatively rare blocks (every `s` Ethereum blocks)
which commit Merkle roots to Etherereum blockchain.
Also, every day or so (defined by timestamp), we determine which Ursula should
be slashed and which not, and continue.
```
Ethereum blockchain                 Sidechain

       |                                |
      [ ]                           +---+---+
       |                            |       |
      [ ]                           |   i   |
       |                            |       |
      [ ]                           +---+---+
       |          Ursula[i]             |
       |     (root_good, root_bad)      |
      [ ] <-----------------------------+
       |                                |
      [ ]                           +---+---+
       |                            |       |
      [ ]                           |  i+1  |
       |                            |       |
      [ ]                           +---+---+
       |          Ursula[i+1]           |
       |      (root_good, root_bad)     |
      [ ] <-----------------------------+
       |                                |
      [ ]                           +---+---+
       |                            |       |
      [ ]                           |  i+2  |
       |                            |       |
      [ ]                           +---+---+
       |          Ursula[i+2]           |
       |      (root_good, root_bad)     |
      [ ] <-----------------------------+
       |                                |
```

Each sidechain block `i` should be committed into an Ethereum block with
number `e` such as:
```python
(e >= genesis + i * s) and (e < genesis + i * s + s).
```
There is a list of active Ursulas `ursulas` such as all Ursulas can be
enumerated as `ursulas[u]`.
Each Ursula `ursulas[i]` should be selected pseudo-randomly, but proportional to
the amount of stake she has. We discuss it separately at the end of the issue.

Sidechain blocks are replicated by all Ursulas, only Merkle roots are stored
on Ethereum blockchain.
Each Ursula can check validity of every block. The block is valid if:
* Every entry in `tree_good` is correct and didn't exist previously (maybe the
latter isn't required?).
* Every entry in `tree_bad` has either incorrect `cfrag`; or has an empty
cfrag and the capsule didn't have a corresponding
  cfrag in any previous `tree_good` or current `tree_good`.
So, each Ursula can validate any block and form her own copy of the sidechain,
and all honest Ursulas should have the same sidechain.

It is possible that a malicious Ursula commits a Merkle root of an invalid
block onto Ethereum blockchain.
In this case, an on-chain smart contract should be able to keep track of all
sidechain forks.
Honest Ursulas will build only on top of the valid sidechain.
Also the Ethereum smart contract should drop shortest sidechains after some
threshold number of block confirmations.
It is important to notice that waiting for sidechain block confirmations
happens *on main Ethereum blockchain*.

Pseudocode for selecting the fork based on number of confirmations in the smart
contract could look like:
```python
n_confirmations = 10
s = ...  # ETH blocks in sidechain block
sidechain_blocks = {}  # n -> (root, prev_n)
confirmation_pool_h = [None] * n_confirmations
confirmation_pool_n = [None] * n_confirmations
chain_sizes = [None] * n_confirmations
pool_cursor = 0

def current_sidechain_block():
    return (self.blockNumber - genesis) // s

def add_block(prev_hash, root_hash):
    current_block = current_sidechain_block()
    check_ursula_permissions()
    assert current_block not in sidechain_blocks

    assert prev_hash in confirmation_pool_h
    pool_cursor += 1
    confirmation_pool_h[pool_cursor] = root_hash
    confirmation_pool_n[pool_cursor] = current_block
    chain_size = chain_sizes[confirmation_pool_h.index(prev_hash)] + 1
    prev_n = chain_sizes[confirmation_pool_h.index(prev_hash)]
    chain_sizes[current_cursor] = chain_size
    sidechain_blocks[current_block] = (root_hash, prev_n)

def get_sidechain_tip():
    return confirmation_pool[pool_cursor]

def get_last_confirmed():
    # Simply choose the longest chain from the pool
    # and iterate n_confirmations to the past
    i = argmax(chain_sizes)
    n = confirmation_pool_n[i]
    for j in range(n_confirmations):
        root_hash, n = sidechain_blocks[n]
    return root_hash
```

## Merging to Ethereum blockchain

It is common to have participants "exiting" sidechains. In our case, "exit"
means giving an Ethereum smart contract information about who gets slashed and
who doesn't, depending on the misbehavior reported.

The basic idea is the following.
Periodically (every period which is equal to 1 day), nodes self-report about
how they behaved and get slashed accordingly (eventually). However, if they
report incorrectly, anyone can submit a Merkle proof (which can be checked
on-chain), and they'll be penalized (very hard) for lying, while the
whistleblower (William?) gets a significant bounty.
The whistleblower can report at any time until the next period ended. The proof
has to belong to the previous period though.

## Pseudorandom selection of Ursulas

_This will be replaced_

The sidechain block `i` has to be produced only by one specific Ursula such as:
```python
def check_ursula_permissions():
    assert ursulas[u] == msg.sender
    # Warning: this randomness could be vulnerable
    # Other way could be used
    # Also Ursulas have equal probability here: should be proportional to stake instead
    assert u == uint(blockhash(e)) % len(ursulas)
```
e.g. an Ursula who is to produce the current block is to be selected by a hash
on Ethereum blockchain.
If this Ursula misses her spot to commit the Merkle root, she cannot do it
anymore.
Committing to the main chain should probably also be incentivized by mining
extra NU tokens.
