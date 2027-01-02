# unique-release-gate
Owner-approved release workflow definitions. No application source or binary is stored here.

## Candidate binding fixture

The candidate-binding-fixture workflow rehearses approval of an opaque, randomly salted commitment generated from **synthetic fixture data** by an independent private verifier. The commitment is public, not a credential. Never enter private metadata, keys, passwords, tokens, file contents or real APK digests as inputs. Run only on main, attempt 1; owner approval through the existing protected android-signing-01 environment is mandatory. No checkout, secret access, upload, download, signing or publishing is performed.

A successful fixture is not authorization for real signing. Production requires independent private candidate verification, single-use state, trusted time and a separately qualified isolated private signer.
