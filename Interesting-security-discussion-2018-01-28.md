```
tux [9:45 PM]
Well, I need to look at the code. Has it changed since it would just store the key in `_contents`?
jmyles [9:46 PM]
So, yeah, `_contents` is gone
tux [9:46 PM]
Oh okay, that was the point of my hesitance.
jmyles [9:46 PM]
now, `_get_contents` gets and returns the key.
tux [9:47 PM]
Cool
jmyles [9:47 PM]
There's no public way for the user to get the key anymore.
tux [9:47 PM]
Yeah, I like thay
[9:47 PM]
*that
jmyles [9:47 PM]
However, I think you may be somewhat misunderstanding the security implications.
tux [9:47 PM]
Why is that?
jmyles [9:49 PM]
(making an egg for Notch with one hand here)
tux [9:50 PM]
Typically, we just don't want the key to be in memory for the lifetime (and longer!) than we need it.
[9:50 PM]
Ideally, decapsulation happens at the same time as decryption.
jmyles [9:50 PM]
Well, the key data is very likely to be in memory long enough for someone with access to the process memory to access it, and may be in memory just as long as if I had a class attribute reference.
tux [9:50 PM]
All those objects get garbage collected around the same time.
jmyles [9:51 PM]
Yeah, that's what we have now - decapsulation happening at the same time as decryption.
[9:51 PM]
But if that feels like added security to you, it's almost certainly a false sense.
tux [9:51 PM]
Yep, I love that
[9:51 PM]
Oh no, it's not added security. I hope I wasn't implying that, rather it's just good data security practice
michwill [9:52 PM]
Well. I think if decrypt() is used, the symmetric key disappears as quickly as it can
jmyles [9:52 PM]
It's... not any worse in terms of security practice, but also not any better in nearly every case.
michwill [9:52 PM]
So that's a good reason to have _get_contents underscored indeed then
jmyles [9:52 PM]
Well, "as quickly as it can" is nowhere near the available options in a dynamic programming language :slightly_smiling_face:
[9:52 PM]
If an attacker has access to process memory, and they know what they're doing, they'll get this key.
michwill [9:53 PM]
Yes, and Python keeps the symmetric key for a while
tux [9:53 PM]
Right, but now this keeps the attack surface smaller.
jmyles [9:53 PM]
I don't think it does.
[9:53 PM]
I think it's the same surface.
[9:53 PM]
I mean, it's definitely not *larger*
tux [9:53 PM]
The attacker _must_ be there around the same time as decapsulation _and_ decryption.
jmyles [9:53 PM]
Meh, probably not true.
tux [9:54 PM]
They have a window they must be there to find the key in memory
michwill [9:54 PM]
Python isn't truly garbage collecting the key straight away unfortunately, iirc. But I think there are ways around it
jmyles [9:54 PM]
It might have been cached to disk, or it may not have been garbage collected on schedule, as it's not guaranteed.
[9:55 PM]
There are ways around it, but they are implementation-specific.
[9:55 PM]
So they don't make sense for a reference implementation.
michwill [9:55 PM]
Yeah, I think rn it's as good as it can be for the ref. implementation
tux [9:55 PM]
Right, but that's not the point. The point is that we're doing our best to keep it out of the clear for as minimal time possible
michwill [9:55 PM]
And to be fair, electrum wallet doesn't try to get around this problem, for example
tux [9:55 PM]
Yeah
michwill [9:55 PM]
Importantly, we don't let users handle symmetric key themselves
jmyles [9:56 PM]
Look, all I'm saying is - and I think you'll find wide acceptance here - name things the way you want.  Don't try to turn garbage collection gymnastics into security.  If that's the game you're playing, you need to rethink a lot more than the number of references to your thing.
michwill [9:56 PM]
(and who knows what they'd do, store in a global variable or something maybe)
jmyles [9:56 PM]
Right - now that's different!
tux [9:56 PM]
I'm not suggesting we do that here
jmyles [9:56 PM]
That's more of a political difference - if somebody calls `_get_contents()` and stores the result on their desktop, nobody will blame us :slightly_smiling_face:
[9:56 PM]
(ie, We put the underscore there, folks :slightly_smiling_face:)
tux [9:56 PM]
This is a commonly accepted security detail, keep the key in the clear for as minimal time as possible
michwill [9:57 PM]
Yeah, anyway. We do it here, so that's nice
tux [9:57 PM]
Yep
jmyles [9:57 PM]
Yeah, I mean, I know I hear it a lot, but I think it's really a holdover from C, and it's not necessarily the foundation for best practices where you don't control memory.
tux [9:58 PM]
You don't directly control the memory, but you do indirectly.
[9:58 PM]
The sooner you give up memory of that key, the better.
[9:58 PM]
At least in dynamic languages like this.
jmyles [10:00 PM]
The most important thing is that the codebase is readable and doesn't include landmines.  If that conflicts with attempts at early garbage collection as security, you always err on the side of readability.  As for whether there's *ever* really a time to remove references as a security measure, I don't really think that "yes" is a mainstream view.
[10:00 PM]
(well, in C, it definitely is, obviously)
[10:00 PM]
(I meant in python / javascript / ruby / etc)
[10:01 PM]
And look at the upshot: in our case, an attacker who wields process memory read access gets: Alice's private key, Bob's private key, the CFrags, the Capsule
tux [10:01 PM]
Yes, I'm not suggesting we go out of our way for the garbage collector here.
jmyles [10:01 PM]
Yeah, I know.  And the `_contents` thing was shaky anyway, so I'm with you: err on the side of fewer references, because why not
tux [10:01 PM]
This is just best practice when dealing with key material. NIST and whatnot have guides for secure programming for things like this.
jmyles [10:02 PM]
But I also don't think that we can responsibly say we've accomplished anything here in terms of security.
[10:02 PM]
Link to a NIST guide about this?
[10:02 PM]
(again, I know that "keep secrets in memory for as short a time as is practical" is widely dispersed advice)
[10:02 PM]
(the question is about how to do that in an application)
michwill [10:04 PM]
Hm.. tried to find a module I once (probably?) seen to have in-memory variables which are not affected by garbage collection, for security-sensitive things, in Python, but cannot find it
michwill [10:04 PM]
Maybe I saw it in my dreams :joy:
tux [10:04 PM]
https://csrc.nist.gov/publications/detail/sp/800-57-part-1/rev-3/archive/2012-07-10#pubs-documentation
[10:04 PM]
I think this should be it, it's really long though
jmyles [10:06 PM]
Yeah, I've seen this before, but never read it.
tux [10:06 PM]
It's long, very dry and terse, but has a lot of good info
jmyles [10:06 PM]
But even some CTRL-F'ing shows you that you can't really responsibly translate this to mean that it's a better practice to delete references in python than not to. (edited)
[10:06 PM]
Here's one of the few references I find when CTRL-F'ing for "memory":
" Keys stored in memory for a long time can become “burned in”.  This can be mitigated by splitting the key into components that are frequently updated (see [DiCrescenzo])."
But obviously you can't extrapolate this to discrete references to a secrety in a high-level programming language. (edited)
[10:10 PM]
Often in these situations, you find that you have a whack-a-mole of secret handling.  For example, in this case, although you have shortened the amount of time that the local reference to the key persists, you have also made it so that Bob needs to inject his private key into a function every time he wants it (adding references to his private key).
[10:11 PM]
An attacker who can read process memory represents a threat model that simply can't be properly mitigated by logic alone, and trying often either has no effect or has a deleterious effect. (edited)
tux [10:12 PM]
Well it can with HSMs, but those are expensive
jmyles [10:13 PM]
Well, an HSM is what I meant to exclude when I said "by logic alone."
michwill [10:13 PM]
Can be sgx (hello Intel), or AMD stuff for the same thing
[10:14 PM]
You don't need to use questionable attestation if you can trust yourself in your wish to secure your own keystore
[10:14 PM]
But that's a bit beyond reference implementation
jmyles [10:14 PM]
Yeah, exactly
michwill [10:14 PM]
I suggest we don't care about this kind of stuff yet
jmyles [10:14 PM]
Right, I think that's the right approach
tux [10:14 PM]
Of course
michwill [10:15 PM]
All right, great :slightly_smiling_face:
jmyles [10:15 PM]
Let's do the *proper logic*, whatever that may be, and trust that the OS is on our side until we're ready to take on that monster.  :slightly_smiling_face:
tux [10:15 PM]
I do wish Intel handled SGX better though (edited)
jmyles [10:18 PM]
I actually think that having `del some_secret` in a codebase runs the risk of looking amateur-ish - as if it sends the signal that those are the level of security measures that the organization takes.  I mean, obviously in our case we have a far more sophisticated understanding of security issues than that, but I think that the appearance of security theater can be damning.
michwill [10:20 PM]
Do we have `del some_secret`?
jmyles [10:20 PM]
No no - I was just musing
[10:20 PM]
(I've had that thought before, and it always comes to the front of my mind during discussions about secrets in memory)
[10:25 PM]
Just to give you an example of how daunting these discussions can become:
[10:26 PM]
Right above `return key`, we have an assert
[10:26 PM]
but that assert only checks the "original" components of the `Capsule`
[10:26 PM]
so, it's actually possible to get a proper key, but fail the assertion (by corrupting or passing the wrong bytestring when reserializing) (edited)
[10:26 PM]
in that case, the key will get copied to a traceback!
[10:26 PM]
If on a thread, it might stay in memory for hours or days, or another reference might be made when it's passed along with locals() to a logging facility. (edited)
[10:27 PM]
You see what I mean?  When you start *really* thinking about where secrets can go in memory, you realize that it's just not a threat model that you can contend with this way. (edited)
```