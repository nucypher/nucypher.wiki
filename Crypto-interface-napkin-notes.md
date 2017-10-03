```python
"""
Here are some ways that, on 2:01PM PDT on October 3, I want the various crypto APIs to work.
"""

############### Signing things. ################

# TreasureMap gets encrypted and signed in one method.
treasure_map = policy_group.generate_treasure_map()
encrypted_treasure_map, signature = keyring_alice.encrypt_and_sign(treasure_map.packed_payload())

# Creating a ChallengePack requires Alice to sign things, but it will be safer to pass a seal instead of her actual private key:
alices_seal = keyring_alice.sign
challenge_pack = policy.generate_challenge_pack(seal=alices_seal)

# Ursula re-encrypts...
reciphertext = keyring_ursula.reencrypt(c_in)
# ...and signs both...
signature = keyring_ursula.sign((c_in, reciphertext))
# ...and encrypts them for Bob
keyring_ursula.encrypt_for(bob, (reciphertext, signature))

# Ursula can't sign for Bob.
try:
    bob_public_keyring.sign(nonsense)
except KeyRing.NoSigningPowers:
    print("You can't sign as Bob!  You are not Bob!")
```