- [Links](#links)
- [PIV and OpenPGP](#piv-and-openpgp)
  * [Applets](#applets)
  * [PIV slots](#piv-slots)
  * [Key types](#key-types)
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

# PIV and OpenPGP

## Applets

- PIV and OpenPGP are separate applets on the same YubiKey
  * each has its own keys, PINs and reset (`ykman piv reset`,
    `ykman openpgp reset`); a key in one is invisible to the other
- PIV
  * US government smart card standard (FIPS 201, NIST SP 800-73)
  * used through PKCS#11 (`ykcs11`, OpenSC), OS smart card login and
    `ykman piv`
  * for X.509 certificates, Windows logon, SSH via `ykcs11`, VPN, TLS client
    authentication and `age`
  * defaults: PIN `123456`, PUK `12345678`, plus a separate management key
- OpenPGP
  * OpenPGP Card specification, three slots (signature, encryption,
    authentication)
  * used through GnuPG `scdaemon` (`gpg --card-status`, `gpg --card-edit`)
    and `ykman openpgp`
  * for GPG signing and encryption, signed git commits and SSH via
    `gpg-agent` (see [GPG](./nix/gpg.md#yubikey))
  * defaults: user PIN `123456`, admin PIN `12345678`

## PIV slots

- `9a` PIV Authentication
  * proves the cardholder's identity: system and network logins, SSH, VPN,
    TLS client certificates
  * PIN policy `once` (once per session), touch policy `never` by default
- `9c` Digital Signature: PIN before every use; signing documents, email and
  code
- `9d` Key Management: encryption and decryption (e.g. S/MIME)
- `9e` Card Authentication: no PIN by default; physical access such as door
  readers
- `82` to `95`: 20 retired key management slots; `age-plugin-yubikey` uses
  only these (see [age](./age.md#piv-slot-key-types))
- policies are set at generation, e.g.
  `ykman piv keys generate --pin-policy ALWAYS --touch-policy ALWAYS 9a pub.pem`
- commands
  * `ykman piv info` lists the slots in use
  * `ykman piv certificates generate -s "CN=..." 9a pub.pem` adds a
    self-signed certificate
  * `ssh-keygen -D <path to libykcs11.dylib>` prints the SSH public key

## Key types

- PIV and OpenPGP are containers and protocols; RSA and ECC are the
  algorithms inside them
  * RSA signs and decrypts; ECC P-256/P-384 does ECDSA signing and ECDH key
    agreement (`age-plugin-yubikey` uses ECDH on P-256)
- PIV on a YubiKey 5
  * RSA 1024/2048, ECC P-256/P-384
  * firmware 5.7 and later: also RSA 3072/4096, Ed25519, X25519
- OpenPGP on a YubiKey 5
  * RSA 2048/3072/4096 (RSA 1024 removed)
  * firmware 5.2.3 and later: also ECC P-256/P-384, Ed25519, X25519
- check the firmware with `ykman info`; it cannot be upgraded

# Post-quantum support

> [!NOTE]
> This whole section describes the state as of December 2026. No YubiKey on
> general sale runs ML-DSA (signatures) or ML-KEM (key encapsulation). A new
> model that does is in public beta.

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
