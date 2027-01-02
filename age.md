- [Links](#links)
- [Installations](#installations)
- [Commands](#commands)
  * [Key generation](#key-generation)
    + [Without Yubikey](#without-yubikey)
    + [With Yubikey](#with-yubikey)
    + [Moving to a hybrid identity on Yubikey](#moving-to-a-hybrid-identity-on-yubikey)
  * [Operations](#operations)
- [Concepts](#concepts)
  * [Key management](#key-management)
    + [Plugins](#plugins)
    + [age-plugin-yubikey](#age-plugin-yubikey)
    + [PIV slot key types](#piv-slot-key-types)
  * [Age file](#age-file)
    + [Example of textual header](#example-of-textual-header)
    + [X25519 recipient stanza](#x25519-recipient-stanza)
    + [Scrypt recipient stanza](#scrypt-recipient-stanza)
  * [Identity file](#identity-file)
    + [Recipient types](#recipient-types)
  * [Conventions](#conventions)
____

# Links

- [awesome-age](https://github.com/FiloSottile/awesome-age)
- [matiaskorhonen/paper-age](https://github.com/matiaskorhonen/paper-age) paper
  backups of secrets

# Installations

- [age](https://github.com/FiloSottile/age)
- [age-plugin-yubikey](https://github.com/str4d/age-plugin-yubikey)

# Commands

## Key generation

### Without Yubikey

##### to generate key pair without Yubikey

```sh
age-keygen -o someone.identity
```

where `someone.identity` contains private key and public key is prompted on screen.

### With Yubikey

`age-plugin-yubikey` has the following concepts.

- serial - serial number of your Yubikey
- slot - ID of slot on your Yubikey and there are usually 20 on a Yubikey
- name - name of a identity used by `age`
- policies - such as PIN and touch policy

All these concepts are stored on Yubikey and can be exported in the future.

#### to set PIV PIN and PUK before generating a key

```sh
ykman piv info
ykman piv access change-pin
ykman piv access change-puk
```

- defaults are PIN `123456` and PUK `12345678`
- PIN is asked for on generation and decryption; PUK unblocks a blocked PIN
  (`ykman piv access unblock-pin`)
- `ykman piv info` shows the PIN tries remaining (3 by default); if both PIN and
  PUK are blocked, only `ykman piv reset` is left, which deletes all PIV keys
- this PIN is separate from the OpenPGP and FIDO2 ones

> [!NOTE]
> Leave the management key at its default. `age-plugin-yubikey` replaces it with a
> random one protected by PIN. To set it by hand, use `ykman piv access
> change-management-key --generate --protect`; without `--protect`, the plugin
> cannot generate keys.

#### to generate key on Yubikey interactively

```sh
age-plugin-yubikey
```

#### to generate key on Yubikey with defaults

```sh
age-plugin-yubikey --generate
```

Since 0.6.0, this creates a hybrid (post-quantum) identity.

> [!WARNING]
> Do not use `--type tag` as it creates a P-256 only identity.

> [!WARNING]
> Do not use `--pin-policy never` as it stores the ML-KEM seed in plaintext on
> Yubikey (see [age-plugin-yubikey](#age-plugin-yubikey)).

#### to export identity to a file for later decryption processes

```sh
age-plugin-yubikey --identity --slot 1 > someone.identity
```

`someone.identity` would contain something like the following.

```
#       Serial: 12345999, Slot: 1
#         Name: someone@test.com
#      Created: Sat, 01 Jan 2023 08:00:00 +0000
#   PIN policy: Once   (A PIN is required once per session, if set)
# Touch policy: Always (A physical touch is required for every decryption)
#    Recipient: age1tagpq1...
AGE-PLUGIN-YUBIKEY-2ABCDEF
```

- lines starting with `#` are comments
  * `Serial` - serial number of the Yubikey holding the private key
  * `Slot` - slot number used by the plugin (`1` is PIV slot `82`, see [PIV slot
    key types](#piv-slot-key-types))
  * `Name` - name given when the key was generated
  * `Created` - creation time; there is no expiry
  * `PIN policy` and `Touch policy` - what is asked for on decryption
  * `Recipient` is the public key to be shared by encryption purpose
- the last line is the identity, which points to the key on the Yubikey and is
  not a secret (see [age-plugin-yubikey](#age-plugin-yubikey))

#### to keep the public key in its own file

```sh
grep -o 'age1.*' someone.identity > someone.pub
```

`someone.pub` contains a single line, the recipient. It is used with `-R`
to encrypt and can be shared.

```
age1tagpq1...
```

Both files can be recreated while the key is still in the slot. Before clearing
or overwriting the slot, decrypt or re-encrypt the files encrypted to it.

### Moving to a hybrid identity on Yubikey

Files encrypted to a P-256 identity (`age1tag1…` or `age1yubikey1…`) can be
decrypted without the Yubikey by a future quantum computer. A hybrid
identity (`age1tagpq1…`) needs `age-plugin-yubikey` 0.6.0 or later and works on
YubiKey 4 and 5 (see [age-plugin-yubikey](#age-plugin-yubikey) for how it
stores its keys).

#### to generate a hybrid identity

```sh
age-plugin-yubikey --generate --type tagpq --slot 2
```

- `tagpq` is the default type, so `--type tagpq` can be left out
- a hybrid identity needs one slot only; `--slot 2` is used here to keep the old
  identity in slot 1 until its files are re-encrypted
- choose a free slot; `--force` overwrites a used one and makes the files
  encrypted to it unreadable
- keep PIN policy `once` or `always`; with `never` the ML-KEM seed is stored in
  plaintext
- do not run another PIV tool at the same time when creating the first hybrid
  identity, as it can overwrite the key that seals the seed

#### to check the identity

```sh
age-plugin-yubikey --list
```

If it warns that the seed is missing, do not encrypt to that recipient, as the
Yubikey cannot decrypt the file.

#### to export the new identity

```sh
age-plugin-yubikey --identity --slot 2 > someone_pq.identity
```

> [!NOTE]
> An identity file written by 0.5.1 or earlier cannot decrypt files encrypted to
> tagged recipients; recreate it with the same command.

## Operations

#### to encrypt

```sh
cat something.txt | age -R someone.pub > something.txt.age
```

where `someone.pub` contains the public key.

or, to format the encrypted file as PEM,

```sh
cat something.txt | age --armor -R someone.pub > something.txt.age.pem
```

#### to decrypt

```sh
age --decrypt -i someone.identity something.txt.age > something.txt
```

where `someone.identity` contains private key generated via `age-keygen` (or
`age-plugin-yubikey -i` as above)

If Yubikey is used, the program will ask for PIN in terminal. After entering the
PIN, if the following is shown, it is waiting for a touch on the Yubikey.

```
age: waiting on yubikey plugin...
```

#### to list recipients

```sh
age-plugin-yubikey --list
```

# Concepts

- It is an encryption format
- it supports seekable streaming encryption
- key generation is not deterministic and it implies passphrase alone is not
  enough to decrypt data but the corresponding key file is needed as well

## Key management

- no keyring, key server, web of trust or expiry; a key is just a string,
  usually kept in a file
  * recipient (public key) `age1…`, used with `-r <string>` or `-R <file>`
  * identity (private key) `AGE-SECRET-KEY-1…`, used with `-i <file>`
- there is no master key concept like GPG (no master key certifying subkeys,
  no revocation); every key pair is independent
- encryption
  * a random file key is generated per file
  * the file key is wrapped once per recipient, each as a stanza in the header
    + multiple recipients (e.g. a backup key) means multiple stanzas
  * the payload is encrypted with the file key
- decryption tries each given identity against each stanza until one unwraps
  the file key; otherwise `no identity matched any of the recipients`
- other key types: SSH keys, passphrase (scrypt), and post-quantum hybrid keys
  in newer versions (`age` 1.4 warns when encrypting to classic keys only)

### Plugins

- keys with prefix `age1<name>1…` or `AGE-PLUGIN-<NAME>-1…` are plugin keys
- `age` runs `age-plugin-<name>` from `PATH` and talks to it over stdin/stdout
- a plugin only wraps and unwraps the file key; `age` still encrypts and
  decrypts the payload itself

### age-plugin-yubikey

- the private key is a P-256 key generated in a PIV slot of the Yubikey and
  cannot be exported
- since 0.6.0, an identity is hybrid by default: ML-KEM-768 (post-quantum) and
  P-256 combined
  * the ML-KEM private seed is only stored on the Yubikey, as a PIV data object
  * the seed can be extracted; it is encrypted with PIN policy `once` or
    `always`, but in plaintext with `never`
  * touch policy does not protect the seed
  * an existing P-256 identity cannot be converted; generate a new one and
    re-encrypt the files
- an identity is tied to a particular Yubikey (serial) and slot
  * a file encrypted to it can only be decrypted with that Yubikey
  * losing or resetting the Yubikey, or regenerating the slot (`--generate`,
    `--force`), makes every file encrypted to it unreadable
  * a hybrid recipient cannot be mixed with a non-hybrid one in the same file,
    so the backup recipient of a hybrid identity has to be post-quantum as well
- the recipient is the public key and its prefix shows the type
  * `age1tagpq1…` - hybrid
  * `age1tag1…` - P-256 only
  * `age1yubikey1…` - P-256 only, from 0.5.1 or earlier; still decrypted
- encryption needs no Yubikey
  * for P-256, an ephemeral key pair does ECDH with the recipient and the
    result wraps the file key into a stanza (`p256tagv2`, or `piv-p256` for
    `age1yubikey1…`)
  * hybrid recipients use `mlkem768p256tagv2` stanzas
- decryption
  * the plugin finds the Yubikey and asks for the PIN (per PIN policy)
  * the Yubikey performs the ECDH after a touch (per touch policy)
  * the plugin unwraps the file key and hands it back to `age`
  * the P-256 private key never leaves the Yubikey; the ML-KEM seed of a hybrid
    identity does, as the plugin runs ML-KEM on the machine

> [!NOTE]
> As of December 2026, no Yubikey on sale runs ML-KEM (see [YubiKey post-quantum
> support](./yubikey.md#post-quantum-support)). This is why the seed is only
> stored on the Yubikey.

### PIV slot key types

- each PIV slot holds one private key and its certificate
  * primary slots `9a`, `9c`, `9d`, `9e` and 20 retired slots `82` to `95`
  * `age-plugin-yubikey` uses the retired slots only (its slot 1 is `82`)
- key types a slot accepts depend on the firmware, which cannot be upgraded
  * all YubiKey 4 and 5: RSA 1024, RSA 2048, ECC P-256, ECC P-384
  * firmware 5.7 and later: also RSA 3072, RSA 4096, Ed25519, X25519
  * check with `ykman info` (`Firmware version`); generate with
    `ykman piv keys generate -a <algorithm>`
- `age` can only use P-256 keys in a slot
  * `age-plugin-yubikey` generates and reads P-256 keys only and ignores other
    key types in a slot
  * the ML-KEM seed of a hybrid identity is in a data object, not in the slot

## Age file

- textual header
  * version line
  * list of recipient stanza
    + a base64-encoded body wrapped at 64 columns (43 characters?)
    + wraps the same file key independently
      + file key
        + a 128-bit (16-byte) symmetric key
        + it cannot be re-used arcoss multiple files
        + an output of a cryptographically secure pseudo-random number generator
          (`CSPRNG`)
        + used by mutiple recipients
    + recipient implementations MAY choose to include an identifier of the
      specific recipient (for example, a short hash of the public key) as an
      argument. Note that this sacrifices any chance of ciphertext anonymity and
      unlinkability.
  * MAC
    + computed with `HMAC-SHA-256` (see [RFC
      2104](https://tools.ietf.org/html/rfc2104)) over the whole header up to
      and including the `---` mark
- binary payload (encrypted with file key in the textual header)
  * 16-byte nonce (generated on per-file basis)
  * splitted into `64 KiB` chunks
    + `payload key = HKDF-SHA-256(ikm = file key, salt = nonce, info = "payload")`
    + each encrypted with `ChaCha20-Poly1305` (see [RFC
      7539](https://tools.ietf.org/html/rfc7539)), using the payload key and
      a 12-byte nonce (where the first 11 bytes are big endian chunck counter
      starting at zero; the last byte is `0x01` for the final chunk and `0x00`
      for all preceding ones)
    + this is a stream variant from Online Authenticated-Encryption and its
      Nonce-Reuse Misuse-Resistance
    + it can be streamed by decrypting or encrypting one chunk at a time

### Example of textual header

```
age-encryption.org/v1
-> X25519 XEl0dJ6y3C7KZkgmgWUicg63EyXJiwBJW8PdYJ/cYBE
qRS0AMjdjPvZ/WT08U2KL4G+PIooA3hy38SvLpvaC1E
--- HK2NmOBN9Dpq0Gw6xMCuhFcQlQLvZ/wQUi/2scLG75s
```

### X25519 recipient stanza

The first part is the fixed string `X25519` and the second part is
base64-encoded ephemeral share.

```
ephemeral secret = read(CSPRNG, 32)
ephemeral share = X25519(ephemeral secret, basepoint)
```

where a new ephemeral secret is generated for each stanza.

```
salt = ephemeral share || recipient
info = "age-encrryption.org/v1/X25519"
shared secret = X25519(ephemeral secret, recipient)
wrap key = HKDF-SHA-256(ikm = shared secret, salt = salt, info = info)
body = ChaCha20-Poly1305(key = wrap key, plaintext = file key)
```

where ChaCha20-Poly1305 nonce is fixed as 12 `0x00` bytes.

See [Identity file](#identity-file) for the definition of `recipient`.

```
shared secret = X25519(identity, ephemeral share)
```

### Scrypt recipient stanza

The first part is the fixed string `scrypt` and the second part is
base64-encoded salt computed by the recipient implementation  as 16 bytes from
a CSPRNG, and the third part is the base-two logarithm of the scrypt work factor
in decimal.

A new salt is generated for each stanza and each file.

```
wrap key = scrypt(N = work factor, r = 8, p = 1, dkLen = 32, S = "age-encryption.org/v1/scrypt" || salt, P = passphrase)
body = ChaCha20-Poly1305(key = wrap key, plaintext = file key)
```

Scrypt is defined in [RFC 7914](https://tools.ietf.org/html/rfc7914).

## Identity file

### Recipient types

- an asymmetric encryption type based on X25519
- a passphrase encryption type based on scrypt

#### X25519 recipient type

```
identity = read(CSPRNG, 32)
```

where `identity` is encoded as Bech32 with HRP `AGE-SECRET-KEY-`.

An example of `identity` is as follows.

```
AGE-SECRET-KEY-1GFPYYSJZGFPYYSJZGFPYYSJZGFPYYSJZGFPYYSJZGFPYYSJZGFPQ4EGAEX
```

Bech32 is a segregated witness (SegWit) address format used in some
cryptocurrencies. See [this link](https://en.bitcoin.it/wiki/Bech32) for more
detail. HRP refers to "human-readable part".

> [!NOTE]
> The `identity` is somehow worked like a private key.

```
receipient = X25519(identity, basepoint)
```

where `basepoint` is the Curve25519 base point and `X25519` is the function that
represents an elliptic curve Diffie-Hellman (ECDH) key exchange which uses
Curve25519 and it accepts any 32-byte string as a valid public key; `receipient`
is also encoded as Bech32 with HRP `age`.

An example of `recipient` is as follows.

```
age1zvkyg2lqzraa2lnjvqej32nkuu0ues2s82hzrye869xeexvn73equnujwj
```

> [!NOTE]
> The `recipient` is somehow worked like a public key.

## Conventions

- standard Base 64 encoding implies no `=` padding characters
- nonce is an arbitrary number that can be used only once in a cryptographic
  communication
  * it is often a random or pseudo-random number issued in an authentication
    protocol to ensure that each communication session is unique, and therefore
    that old communications cannot be reused in replay attacks
- HKDF-SHA-256 (defined in [RFC 5869](https://tools.ietf.org/html/rfc5869)) is
used for key derivation
  * it uses HMAC
  * it follows "extract-then-expand" paradigm
    + extract stage takes the input keying material and extracts from it
      a fixed-length pseudorandom key (PRK) using HMAC-SHA-256
    + expand stage then expands this PRK into the desired number of output keys
      of the required length, again using HMAC-SHA-256
- ChaCha20-Poly1305 (defined in [RFC 7539](https://tools.ietf.org/html/rfc7539))
  is the AEAD encryption function
  * authenticated encryption with associated data (AEAD) algorithm that combines
    the ChaCha20 stream cipher with the Poly1305 message authentication code
    (MAC)
  * it is a symmetric encryption algorithm
