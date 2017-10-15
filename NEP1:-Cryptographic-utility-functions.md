Except in cases of urgent security risk, don't make changes directly to nkms/crypto/api.py.

Instead, create the top-level function you want to propose and place it in nkms/crypto/_alpha.py.  Then, it will be evaluated by a core developer and, if accepted, placed in the appropriate module or library.