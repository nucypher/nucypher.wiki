Each Character has a unique set of powers and restrictions that constitute the vector which an attacker can use to abuse the network.

We need to consider (at least) three motivations for each character in terms of our defense posture: selfishness (which we hope to leverage), malice (which we hope to detect and avert by ostracization and exclusion), and chaos (which we hope to detect and avert by stature).

## Alice

Because of the many checks on Bob and Ursula, Alice gains relative advantage in a number of areas which might be used to deny service or otherwise abuse Ursula or other Alices.

### Forged IDs
Alice enlists the services of Eve to provide a list of IDs which are available as part of active Policies on The Network.  Once Eve provides an ID believed by Alice to correspond to a Policy which Alice seeks to disrupt, Alice can engage Ursula in order to set a policy *with that same ID*.

In order to prevent this, Ursula will demand that the ID is prepended with a hash of Alice's public key.  Alice must provide the public key and sign the payload in order for Ursula to accept.

This way, Alice cannot set an ID that already exists on the network without also owning the private key used to sign the payload for the Policy matching that ID.

### Alice Frames Ursula
Alice provides a ChallengePack which contains inputs and outputs that are *not* consistent with the re-encryption results of the kFrag.

As a result, Ursula fails a Challenge.  In order to prove Ursula's guilt, Bob provides Alice's (perjurious) Testimony.  

If Ursula does nothing, she will be adjudicated chaotic and punished.  Her only recourse is to publish the kFrag, showing that Alice attempted to frame her.

Perjury by Alice is a dire offense; there is no selfish reason for Alice to do this.  Her only motivation is an attack on the network.