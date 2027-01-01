- [Links](#links)
- [Key servers](#key-servers)
- [Commands](#commands)
  * [Key management](#key-management)
  * [Operations](#operations)
  * [Configuration](#configuration)
- [Yubikey](#yubikey)
    + [Links](#links-1)
    + [PINs](#pins)
    + [Master key](#master-key)
    + [Key management](#key-management-1)
    + [GPG Agent Forwarding](#gpg-agent-forwarding)
____

# Links

- [GPG agent
  forwarding](https://github.com/drduh/YubiKey-Guide#remote-machines-gpg-agent-forwarding)

# Key servers

- [keys.openpgp.org](https://keys.openpgp.org/)
- [keyserver.ubuntu.com](https://keyserver.ubuntu.com/)

# Commands

## Key management

##### To list all public keys

```sh
gpg -k
```

##### To list all private keys

```sh
gpg -K
```

##### To list all key IDs

```sh
gpg -K --with-colons | awk -F: '/^sec:/ { print $5 }'
```

##### To export private key

```sh
gpg --export-secret-keys -a $KEYID
```

`-a` to ASCII-armor the key


##### To export sub keys

```sh
gpg --export-secret-subkeys -a $KEYID
```

##### To export public key

```sh
gpg --export -a $KEYID
```

##### To import GPG key(s) from a file

```sh
gpg --import filename.asc
```

##### To import a public key from key server

```sh
gpg --keyserver hkps://keys.openpgp.org --recv-keys $KEYID
```

or, from the key server set by `keyserver` in `~/.gnupg/gpg.conf`

```sh
gpg --recv-keys $KEYID
```

or, using email address

```sh
gpg --auto-key-locate keyserver --keyserver hkps://keys.openpgp.org --locate-external-keys user@example.com
```

`--locate-external-keys` fetches the key even if there is a local copy, whereas
`--locate-keys` uses the local copy first. `keys.openpgp.org` finds a key by
email address only if its owner has confirmed the address there.

##### To upload a (public) key to key server

```sh
gpg --keyserver hkps://keys.openpgp.org --send-keys $KEYID
```

##### To edit a key

```sh
gpg --edit-key $KEYID
```

##### To change the passphrase of a key

```sh
gpg --edit-key $KEYID passwd
```

> [!NOTE]
> Master key and its subkeys shares the same passphrase.

##### To delete a public key

```sh
gpg --delete-keys $KEYID
```

##### To delete a secret key

```sh
gpg --delete-secret-keys $KEYID
```

##### To list properties of a key

```sh
gpg -a --export $KEYID | gpg --list-packets
```

## Operations

##### To sign a file

```sh
gpg -s something.txt
```

This generates `something.txt.gpg`, which contains both the content of the file
(compressed but not encrypted) and the signature.

or, to generate a detached signature (`something.txt.asc`, which contains the
signature only)

```sh
gpg -a --detach-sign something.txt
```

##### To verify a signature

```sh
gpg --verify something.txt.gpg
```

or, if the content and signature are detached,

```sh
gpg --verify something.txt.asc something.txt
```

##### To encrypt with one of the stored public keys

```sh
gpg -e something.txt
```

Enter the email address of the recipients upon being asked for `uid`

or, with specified recipient

```sh
gpg -r user@test.com -e something.txt
```

> [!NOTE]
> `gpg` encrypts to the newest valid encryption subkey of a recipient only. With
> one set of subkeys per Yubikey, a file encrypted to own email address can be
> decrypted only with the Yubikey holding the newest one. To decrypt with any of
> the Yubikeys, specify each encryption subkey with a trailing `!`.
>
> ```sh
> gpg -r "$ENCRYPT_SUBKEY_ID_1"! -r "$ENCRYPT_SUBKEY_ID_2"! -e something.txt
> ```
>
> Bash function `gpg_encrypt` in
> [functions_gpg](https://github.com/alexhokl/dotfiles/blob/master/functions_gpg)
> lists the subkeys and asks which to use.
>
> To list the subkeys a file is encrypted to
>
> ```sh
> gpg --list-only --list-packets something.txt.gpg
> ```

##### To decrypt

```sh
gpg -o something.txt --decrypt something.txt.gpg
```

## Configuration

![gpg-agent serving GPG and SSH with keys on a YubiKey](./gpg_agent_local.svg)

##### To find the configuration directory

```sh
gpgconf --list-dirs homedir
```

and it should return something like `$HOME/.gnupg`.

##### To start a local agent

```sh
gpgconf --launch gpg-agent
```

or

```sh
gpgconf --reload gpg-agent
```

This ensures the sockets for mounting. Without the sockets, the agent in remote
system will have no keys.

##### To check if a local agent is running

```sh
pgrep -l gpg-agent
```

# Yubikey

### Links

- [drduh/Yubikey-Guide](https://github.com/drduh/YubiKey-Guide)
- [Compatible devices / Troubleshooting Issues with
  GPG](https://support.yubico.com/hc/en-us/articles/360013714479-Troubleshooting-Issues-with-GPG)

### PINs

To change admin PIN

```sh
ykman openpgp access change-admin-pin
```

or, select `3 - change Admin PIN` in the menu of

```sh
gpg --change-pin
```

To change PIN

```sh
ykman openpgp access change-pin
```

or, select `1 - change PIN` in the menu of

```sh
gpg --change-pin
```

> [!NOTE]
> The default admin PIN is `12345678` and the default PIN is `123456`.

To reset the OpenPGP applet (all PINs back to default)

```sh
ykman openpgp reset
```

or, enter `admin` and then `factory-reset` at the prompt of

```sh
gpg --card-edit
```

> [!WARNING]
> This deletes all keys stored in the OpenPGP applet of the Yubikey.

To unblock the PIN using admin PIN

```sh
ykman openpgp access unblock-pin --admin-pin -
```

or, select `2 - unblock PIN` in the menu of

```sh
gpg --change-pin
```

> [!NOTE]
> The PIN, admin PIN and Reset Code of OpenPGP are separate from those of other
> modules on a Yubikey such as PIV. The Reset Code can be set with option
> `4 - set the Reset Code` of `gpg --change-pin`.

Reference: [Change PIN in
drduh/Yubikey-Guide](https://github.com/drduh/YubiKey-Guide?tab=readme-ov-file#change-pin)

### Master key

Master key should be kept offline at all times and only accessed to revoke or
issue new subkeys.

To generate a master key, use `gpg --full-generate-key` and choose RSA with 4096
bits. Do not use `gpg --gen-key`, as it picks the default algorithm (see the
note in [Key management](#key-management-1)).

> [!NOTE]
> Once GPG keys are moved to a YubiKey, it cannot be moved again.

### Key management

Subkeys are generated on a per-Yubikey-basis.  Usually a Yubikey is paired with
a machine to minimise the effort in managing the keygrips. Thus, if there are
3 Yubikeys to be setup, 3 set of subkeys (9 keys; signing, encryption and
authentication for each set) will be generated.

#### Rotate subkeys with `gpg_rotate_subkeys`

Bash function `gpg_rotate_subkeys` in
[functions_gpg](https://github.com/alexhokl/dotfiles/blob/master/functions_gpg)
guides through the whole rotation. The steps [by hand](#rotate-subkeys-by-hand)
are kept below as a reference.

#### Rotate subkeys by hand

Assuming the offline master key is stored in
`/mnt/encrypted-storage/key-$KEYID/mastersub.key`, import the master key by

```sh
gpg --import /mnt/encrypted-storage/key-$KEYID/mastersub.key
```

To add a new set of subkeys,

```sh
KEY_TYPE=rsa4096
EXPIRATION=2y
CERTIFY_PASS=passphrase_of_master_key
KEYFP=$(gpg -k --with-colons $KEYID | awk -F: '/^fpr:/ { print $10; exit }')
for SUBKEY in sign encrypt auth ; do \
  echo "$CERTIFY_PASS" | gpg --batch --pinentry-mode=loopback --passphrase-fd 0 \
      --quick-add-key "$KEYFP" "$KEY_TYPE" "$SUBKEY" "$EXPIRATION"
done
```

> [!NOTE]
> To generate another set of subkeys, run the above `for` loop for another time.

Keep `KEY_TYPE=rsa4096` and do not create or renew `ed25519`/`cv25519`
subkeys. `gpg_add_subkey` in the dotfiles (`functions_gpg`) uses `rsa4096` only.

> [!NOTE]
> The existing set of `ed25519`/`cv25519` subkeys expires on 2027-01-01; let it
> lapse.
>
> The NSA advisory of December 2026 leaves EdDSA and 256-bit curves out of its
> approved algorithms. Filippo Valsorda reads this as Ed25519 and X25519 being
> likely broken or much weaker than thought, with RSA 3072+ acceptable only as a
> stopgap (see [What to Make of the NSA
> Advisory](https://words.filippo.io/nsa-advisory/)).

Expiry does not protect files already encrypted to a `cv25519` subkey, as a
copy can be kept and decrypted later. Re-encrypt the ones that matter and
rotate any secrets in copies that others may hold. `gpg -e` picks the newest
valid encryption subkey, so until the `cv25519` one lapses, select an RSA
subkey explicitly with a trailing `!`.

```sh
gpg -r "$RSA_ENCRYPT_SUBKEY_ID"! -e something.txt
```

> [!NOTE]
> Post-quantum support in GnuPG 2.5 is partial.
>
> - Encryption: Kyber (ML-KEM) subkeys work, always paired with an elliptic
>   curve, but a YubiKey cannot hold the Kyber part. Use GnuPG 2.5.25 or later,
>   as 2.5.24 stores the Kyber part of the private key without passphrase
>   protection. Prefer `kyber1024_bp384` or `kyber768_bp384` over the `bp256`
>   and `cv25519` variants.
> - Signing and authentication: there is no ML-DSA for OpenPGP keys (2.5.25 adds
>   it to `gpgsm` only), so these stay `rsa4096`.
> - [RFC 9980](https://www.rfc-editor.org/rfc/rfc9980.html) (June 2026) defines
>   ML-DSA and ML-KEM for OpenPGP, but there is no specification for using them on
>   an OpenPGP card such as a YubiKey (see [YubiKey post-quantum
>   support](../yubikey.md#post-quantum-support)).

Once all sets of new [subkeys](https://github.com/drduh/YubiKey-Guide#sub-keys)
are generated, the [master key](./gpg.md#to-export-private-key),
[subkeys](./gpg.md#to-export-sub-keys) and public key should be exported.

```sh
gpg --export-secret-keys -a $KEYID > /mnt/encrypted-storage/key-$KEYID/mastersub.key
gpg --export -a $KEYID > $HOME/Desktop/pub.pem
```

The master key and subkeys should be stored offline. Since the private key of
subkeys are still on machine, the subkeys can then be transferred to Yubikey(s)
(see [Transfer
Subkeys](https://github.com/drduh/YubiKey-Guide#transfer-subkeys)).

```sh
gpg --expert --edit-key $KEYID
```

To transfer the set of subkeys to another YubiKey, the keygrips on the machine
has to be removed first (and only the key grips that has been transferred
though). Find keygrips of the transferred subkeys (which is marked by `>`) by

```sh
gpg -K --with-keygrip
```

Remove the keygrips by deleting the corresponding files in the directory
`~/.gnupg/private-keys-v1.d/`.

Once all the subkeys are transferred, all the keygrips can be removed.

Unplug all Yubikeys and to remove all the keygrips,

```sh
CONFIG_DIR=$(gpgconf --list-dirs homedir)
gpg --with-keygrip --list-secret-keys $KEYID \
  | grep Keygrip \
  | awk '{print $3}' \
  | xargs -I % rm "$CONFIG_DIR/private-keys-v1.d/%.key" 2> /dev/null
```

> [!NOTE]
> In case of git commit signing still trying to find the old key to sign, run
> the following.
>
> ```sh
> gpgconf --kill gpg-agent
> gpg --card-status
> ```
>
> `gpg --card-status` actually write some metadata to help finding the correct
> key to sign.

The secret key on the machine can be removed by

```sh
gpg --delete-secret-and-public-keys $KEYID
```

Import the latest public key generated

```sh
gpg --import $HOME/Desktop/pub.pem
```

The imported key needs to be trusted and it can be done by

```sh
gpg --command-fd=0 --pinentry-mode=loopback --edit-key "$KEYID" <<EOF
uid *
trust
5
y
save
EOF
```

The exported public key can be uploaded onto a key server.

Once upload has been completed, [import the public from key
server](./gpg.md#to-import-a-public-key-from-key-server) again and test if the
Yubikey can be used properly. Once the tests looks good, the public key can be
further uploaded onto sites such as `github.com`. Since the public key contains
information on the subkeys, update is required on those sites. To setup other
machines, remove  the existing key and delete all keygrips and import the new
public key from the key server.

SSH public keys can be obtained when a Yubikey is inserted and the following
command is ran.

```sh
ssh-add -L
```

The public keys can then be uploaded to various services and remote server
machines.

#### On a machine where Yubikey cannot be used

A set of subkeys will need to be generated for this machine. The procedures are
the same a generating subkeys for a Yubikey. The trick is to import the secret
subkeys exported in above steps, change the passphrase, and remove all
non-relevant subkeys (that is, keeping only one set of subkeys).

#### Tricks

- In case an inserted Yubikey cannot be found, try open another terminal.

### GPG Agent Forwarding

Reference: [drduh/YubiKey-Guide - Remote Machines (GPG Agent
Forwarding)](https://github.com/drduh/YubiKey-Guide#remote-machines-gpg-agent-forwarding)

![Forwarding gpg-agent sockets from the Mac to vm](./gpg_agent_forwarding.svg)

To find the socket on local machine

```sh
gpgconf --list-dirs agent-extra-socket
```

To find the socket on remote machine

```sh
gpgconf --list-dirs agent-socket
```

To forward the local extra socket to the remote agent socket (in
`~/.ssh/config`; the path on the remote machine contains the UID of the remote
user, check it with `id -u` there)

```apacheconf
Host remote
  RemoteForward /run/user/1000/gnupg/S.gpg-agent /Users/alex/.gnupg/S.gpg-agent.extra
```

The server needs `StreamLocalBindUnlink yes` in `/etc/ssh/sshd_config`, so that
`sshd` replaces a socket file left at that path. The option has no effect on
`RemoteForward` when set on the client (see [GPG agent](./ssh.md#gpg-agent)).

To copy public keys to the remote machine

```sh
scp ~/.gnupg/pubring.kbx remote:~/.gnupg/
```

To copy only own public key to the remote machine and trust it ultimately
(without it, signing on the remote machine fails with `no default secret key:
No public key`)

```sh
gpg --export --export-options export-minimal $KEYID | ssh remote gpg --import
ssh remote "gpg --with-colons --fingerprint $KEYID | awk -F: '\$1==\"fpr\" {print \$10\":6:\"; exit}' | gpg --import-ownertrust"
```

To check that the forwarded agent is used on the remote machine (subkeys on
the card are listed as `ssb>`)

```sh
gpg --list-secret-keys $KEYID
echo test | gpg --clearsign | gpg --verify
```

- The extra socket runs in restricted mode (`gpg-connect-agent` prints
  `connection to the agent is in restricted mode`). Signing and decryption
  work, but smartcard commands are refused, so on the remote machine
  * `gpg --card-status` fails with `OpenPGP card not available: Forbidden`
    (run it on the local machine instead)
  * signing prints `problem with fast path key listing: Forbidden - ignored`,
    which is harmless
- The PIN is entered on the local machine.

To stop the remote machine from starting its own agent (in place of the
forwarded one)

```sh
echo no-autostart >> ~/.gnupg/common.conf
systemctl --user mask --now gpg-agent.service gpg-agent.socket gpg-agent-extra.socket gpg-agent-ssh.socket gpg-agent-browser.socket
```

- Every SSH connection binds the same socket path, and `StreamLocalBindUnlink`
  on the server lets a new connection take it over from an open one. Once that
  connection closes, nothing listens on the path, and the next `gpg` (or
  `gpg-connect-agent` in `.bashrc`) in the remaining session starts a local
  agent without the keys. Signing then fails with `skipped "<key ID>": No secret
  key` (`INV_SGNR 9`) until the local agent is stopped.
- With `no-autostart` it fails with `No agent running` instead; reconnect
  with SSH to bind the forwarded socket again.
- `common.conf` is used here because `gpg.conf` is shared with the local
  machine through dotfiles.
- `common.conf` must not also hold `use-keyboxd`. `keyboxd` reads
  `common.conf` too and refuses to start with `no-autostart` ("not starting
  in supervised mode due to no-autostart"); after the next reboot every key
  lookup fails with `No Keybox daemon running`. Keep the public keys in
  `pubring.kbx`, which gpg reads without a daemon. To move keys out of a
  keyboxd database, copy `public-keys.d` to a temporary `GNUPGHOME` with a
  `common.conf` of only `use-keyboxd`, run
  `gpg --export --export-options backup` there, and import the result with
  `gpg --import --import-options restore` in the real home after removing
  `use-keyboxd`.
- Scripts that connect to the remote machine should pass `-o
  ClearAllForwardings=yes` so that they do not take the socket over.

To keep the forwarded socket alive for every session, let one long-lived
connection own it. On `vm` that is the Rex tunnel: `RemoteForward` sits only
in a `vm-rex` alias, which the Rex host uses, and plain `ssh vm` forwards
nothing, so its shells use the socket of the Rex tunnel (in `~/.ssh/config`)

```apacheconf
Match originalhost vm-rex exec "ps -o command= -p $(ps -o ppid= -p $PPID) | grep -q '__internal ssh-tunnel'"
  RemoteForward /run/user/1000/gnupg/S.gpg-agent /Users/alex/.gnupg/S.gpg-agent.extra
  RemoteForward /run/user/1000/gnupg/S.gpg-agent.ssh /Users/alex/.gnupg/S.gpg-agent.ssh

Host vm vm-rex
  Hostname 100.97.48.46
  User alex
  ForwardAgent yes
  IdentitiesOnly yes
  IdentityAgent /Users/alex/.gnupg/S.gpg-agent.ssh
```

```sh
rex hosts edit vm --endpoint ssh://vm-rex
```

- The Rex desktop app starts the tunnel (`rex __internal ssh-tunnel`) and
  keeps the endpoint it started with; quit and reopen Rex after changing the
  host.
- Every `rex -S vm ...` CLI call opens its own short `ssh` to `vm-rex` (its
  parent is `rex -S vm ...`). With a plain `Host vm-rex`, that connection took
  both sockets over and left them dead when it exited, so signing on `vm`
  failed with `No agent running` right after a CLI call. The `Match exec`
  applies the forwards only when the parent of `ssh` is the Rex app's tunnel
  (`rex __internal ssh-tunnel`); `ssh -G vm-rex` from a shell shows no
  `remoteforward`.
- Without Rex running, nothing forwards the sockets; forward them for one
  connection with
  `ssh -R /run/user/1000/gnupg/S.gpg-agent:$HOME/.gnupg/S.gpg-agent.extra vm`.
- A dead socket shows as `Connection refused` when connecting to the path,
  while `ss -xlp` on the remote machine still lists an `sshd-session`
  listening on its old, unlinked socket.
- To apply a change of the `vm-rex` forwards without quitting Rex, kill only the
  tunnel's `ssh` process (`pgrep -fl 'ServerAliveCountMax=20.*ssh://vm-rex'`;
  the CLI's use `ServerAliveCountMax=5`); Rex starts a new
  one within seconds and the terminals on `vm` stay open.

The second `RemoteForward` gives Rex terminals on `vm` an SSH agent (the keys
GitHub accepts are on the Yubikey, so `git pull` needs it). Each Rex terminal
sets `SSH_AUTH_SOCK` to a link under `/run/user/1000/rex/agent/`, which leads
somewhere only while `rex forward ssh-agent` runs on the Mac. Otherwise the
link dangles and `git pull` fails with `Permission denied (publickey)`. The
dotfiles `.bashrc` then switches to `/run/user/<uid>/gnupg/S.gpg-agent.ssh`
(it checks that `SSH_AUTH_SOCK` is not a socket and the forwarded one is).

To check it in a Rex terminal on `vm`

```sh
echo $SSH_AUTH_SOCK
ssh-add -l
ssh -T git@github.com
```

- The extra socket (`S.gpg-agent`) does not speak the ssh-agent protocol, so
  the ssh socket needs its own forward.
- The choice is made when a shell starts: open terminals keep the old value
  until `exec bash`, and a shell started while a `rex forward ssh-agent` runs
  keeps the Rex link, which dangles again once the forward stops.
- While the tunnel is up, any process of `alex` on `vm` can use the agent
  (only while the Yubikey is inserted in the Mac).

To sign git commits on `vm` from the phone (Pixel 10), which has no GPG key,
`gpg.program` on `vm` is `git-sign-auto` (in `bin` of dotfiles). At each
signature it looks for a forwarded SSH agent holding `pixel10_rsa_agent` and
signs in SSH format with it; otherwise it runs `gpg`, which uses the Yubikey in the Mac.

```sh
git log -1 --format='%G? %GK'
GIT_SIGN=gpg git commit
```

- The first command shows which key signed the last commit; the second forces
  the Yubikey. The phone wins when both are connected.
- The SSH app on the phone must forward its agent (`ssh-add -L` on `vm` lists
  the key). In ConnectBot, turn on "Use SSH auth agent" of the host and
  "Remember keys in memory" in the settings.
- A ConnectBot key with fingerprint protection does not work for this:
  ConnectBot drops it from memory 30 seconds after the unlock, and `git pull`
  then fails with `Permission denied (publickey)` while `ssh-add -l` prints
  `The agent has no identities` ([issue
  2212](https://github.com/connectbot/connectbot/issues/2212)). Use a key with a
  password instead.
- On `vm`, `~/.gitconfig_local` sets `gpg.program` and `~/.ssh/pixel10_rsa_agent.pub`
  names the key. Delete `~/.gitconfig_local` to go back to plain `gpg`.
- `~/.ssh/allowed_signers` (on both machines) lists the SSH keys git accepts
  when it verifies a commit.
- GitHub shows such commits as verified only if the key is also added there
  with key type "Signing Key".

To check which agent is in use on the remote machine (the version of the local
machine means the forwarded one)

```sh
gpg-connect-agent "getinfo version" "getinfo pid" /bye
```

To stop a local agent that took the socket over, then reconnect with SSH

```sh
pkill -x gpg-agent
```
