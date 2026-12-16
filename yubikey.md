- [Links](#links)
- [Post-quantum support](#post-quantum-support)
  * [PQC beta](#pqc-beta)
  * [Support by application](#support-by-application)
  * [What to do for now](#what-to-do-for-now)
____

# Links

- [YubiKey Technical
  Manual](https://docs.yubico.com/hardware/yubikey/yk-tech-manual/yk5-firmware-overview.html)
  features by firmware version
- [Yubico PQC](https://www.yubico.com/pqc/)
- [PQC Beta Program](https://www.yubico.com/pqc-beta-program/)
- GPG keys on a YubiKey: see [GPG](./nix/gpg.md#yubikey)
- `age` keys on a YubiKey: see [age](./age.md#age-plugin-yubikey)

# Post-quantum support

As of December 2026, no YubiKey on general sale runs ML-DSA (signatures) or
ML-KEM (key encapsulation). A new model that does is in public beta.

- existing YubiKeys cannot gain it, as [firmware cannot be
  updated](https://docs.yubico.com/hardware/yubikey/yk-tech-manual/yk5-firmware-overview.html)
  * check the version with `ykman info`
- firmware 5.8 (July 2026) does not add it; its only related change is an
  [attestation format
  preference](https://docs.yubico.com/hardware/yubikey/yk-tech-manual/yk5-firmware-5.8.html)
  for "post-quantum enabled ecosystems"

## PQC beta

- started on 3 November 2026; access is by application and places are limited
- new secure element with ML-DSA and ML-KEM, for passkeys (FIDO2) and PIV
- for testing and evaluation, not production use
- Yubico has not published a price, a release date or the parameter sets; the
  technical documentation is only for accepted applicants

## Support by application

- PIV
  * beta firmware 6.0.0 has ML-DSA-44/65/87 and ML-KEM-512/768/1024, according
    to a [third-party tester](https://github.com/PeculiarVentures/piv-go/pull/3)
  * supported by [Yubico Authenticator
    7.5.0](https://github.com/Yubico/yubioath-flutter/releases/tag/7.5.0) and
    `ykman` 6 (in beta; 5.9.2 is the latest stable version)
- FIDO2 (passkeys)
  * the beta key can create and use ML-DSA passkeys
  * no evidence found of browsers passing ML-DSA requests to external keys
  * Safari 27 returns an ES256 passkey even if only ML-DSA is requested,
    according to [tests by
    Corbado](https://www.corbado.com/blog/are-passkeys-quantum-safe) (a vendor)
- SSH
  * OpenSSH 10.6 has no ML-DSA key type for security keys; the `-sk` types are
    `ecdsa-sk` and `ed25519-sk` only
  * `ssh-mldsa44-ed25519` is a key file (see [SSH key
    generation](./nix/ssh.md#key-generation))
- OpenPGP
  * not mentioned on the beta pages of Yubico
  * [RFC 9980](https://www.rfc-editor.org/rfc/rfc9980.html) (June 2026) defines
    ML-DSA and ML-KEM for OpenPGP, but there is no specification for using them
    on an OpenPGP card
  * a [proof of concept](https://github.com/joostd/yubikey-pqc-pgp-signer)
    makes such signatures with keys in PIV slots of a beta key, using Sequoia
    instead of GnuPG
- `age`
  * works on existing YubiKeys with `age-plugin-yubikey` 0.6.0 or later, as a
    hybrid of ML-KEM-768 and P-256
  * the YubiKey only stores the ML-KEM seed; the ML-KEM part runs on the
    machine and the seed can be extracted (see
    [age-plugin-yubikey](./age.md#age-plugin-yubikey))

## What to do for now

- do not buy a YubiKey 5 for post-quantum support; wait for the new model
- GPG and SSH keys on a YubiKey stay `rsa4096` (see [GPG key
  management](./nix/gpg.md#key-management-1))
- use a hybrid identity for `age`, with a PIN policy other than `never`
