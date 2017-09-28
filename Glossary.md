# Glossary
### Glossary of terms for NuCypher

**Key Fragment** _("kFrag")_ -- An object capable of re-encrypting a special ciphertext blob (a c-in) into a ciphertext fragment.

**Ciphertext Fragment** _(Often shortened to cFrag)_ -- An object which, when forged together in a group of <m> cFrags, can be decrypted into The Secret.

**lowercase 'n'** -- The total number of `Policies` in a given `PolicyGroup`.  This is the total number of **kFrags** that **Alice** generates to distribute to **Ursulas**.  

**lowercase 'm'** -- The total number of *kFrags* required to decrypt *The Secret*.

**The Secret** - a plaintext blob which is re-encrypted using an "m-of-n" encryption scheme.  The Secret can only be decrypted by obtaining <m> cFrags.

**Treasure Map** -- a directory by which Bob can find all Ursulas which are in possession of any of the <n> kFrags which are needed to re-encrypt *The Secret* so that he can ultimately decrypt it.

