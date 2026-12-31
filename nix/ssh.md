- [SSH](#ssh)
  * [Links](#links)
  * [Server algorithms](#server-algorithms)
  * [Key generation](#key-generation)
  * [Key management](#key-management)
  * [Configuration](#configuration)
    + [Server](#server)
    + [Client](#client)
  * [Tunneling](#tunneling)
  * [Escape sequences](#escape-sequences)
  * [Agent forwarding](#agent-forwarding)
    + [SSH agent](#ssh-agent)
    + [GPG agent](#gpg-agent)
  * [Windows](#windows)
  * [Well-known resource of a domain](#well-known-resource-of-a-domain)
____

# SSH

## Links

- [openpubkey/opkssh](https://github.com/openpubkey/opkssh/) - library
  containing both server and client such that SSH public key sent to server
  includes OpenID identity such that the server can verify

## Server algorithms

##### To see the key types a server accepts without logging in

```sh
ssh -vvv -o BatchMode=yes -o PreferredAuthentications=none git@github.com 2>&1 \
  | sed -n 's/.*server-sig-algs=<\([^>]*\)>.*/\1/p' | tr ',' '\n' | sort -u
```

## Key generation

##### To generate a key pair for accessing a remote server via SSH

Assuming `app-test.aws.com` is the remote server to be accessed.

```sh
SSH_KEY_NAME=app-test
ssh-keygen -t mldsa44-ed25519 -C $SSH_KEY_NAME -f $HOME/.ssh/$SSH_KEY_NAME
```

Copy the public key to the remote server (avoid using `ssh-copy-id` as it
requires password authentication to be enabled on the remote server) and append
it to `$HOME/.ssh/authorized_keys`. Then, login using the following command.

```sh
ssh -i $HOME/.ssh/$SSH_KEY_NAME app@app-test.aws.com
```

If the remote server does not accept `ssh-mldsa44-ed25519` keys, generate an RSA
4096 key instead.

> [!NOTE]
> As of December 2026, GitHub and Bitbucket do not accept `ssh-mldsa44-ed25519`
> keys, nor does OpenSSH 10.4 or older.

To generate an RSA 4096 key

```sh
ssh-keygen -t rsa -b 4096 -C $SSH_KEY_NAME -f $HOME/.ssh/$SSH_KEY_NAME
```

New keys are either `ssh-mldsa44-ed25519` or `rsa4096`.

> [!WARNING]
> Do not generate `ed25519` (the default of `ssh-keygen`) or `ecdsa` keys.
>
> The NSA advisory of December 2026 leaves EdDSA and 256-bit curves out of its
> approved algorithms.

`ssh-mldsa44-ed25519` is a hybrid of ML-DSA-44 (post-quantum) and Ed25519, so a
signature is forged only if both are broken.

> [!NOTE]
> OpenSSH 10.6 has no ML-DSA type for security keys either; `ecdsa-sk` and
> `ed25519-sk` are the only ones (see [YubiKey post-quantum
> support](../yubikey.md#post-quantum-support)).

## Key management

##### To list public keys in the agent (including SSH keys from gpg-agent)

```sh
ssh-add -L
```

## Configuration

### Server

##### To disable password login

Edit `/etc/ssh/sshd_config` and create or change the following entries with `no`
values

```apacheconf
KbdInteractiveAuthentication no
PasswordAuthentication no
```

> [!NOTE]
> `KbdInteractiveAuthentication` replaces the deprecated
> `ChallengeResponseAuthentication` since OpenSSH 8.7.

and reload sshd

```sh
sudo systemctl reload ssh
```

### Client

The client reads `~/.ssh/config` after the options on the command line and
before the system files under `/etc/ssh`. For each option it uses the first
value it finds, so the blocks for single hosts come first and a `Host *`
block at the end only supplies defaults. `IdentityFile` and the forward
options are the exception: every line adds one.

##### To connect to a host under a short name

```apacheconf
Host web
  Hostname web.example.com
  User alice
```

- Leave `Hostname` out when the alias itself resolves on the local machine
  (through DNS, MagicDNS or `/etc/hosts`). It can be an IP address, a name,
  or `localhost` with a `Port` for a service reached through a published
  port.
- One block can list several aliases (`Host work work-tunnel`), which then
  share the settings.

##### To authenticate with the keys on a YubiKey

```apacheconf
Host web
  IdentityAgent ~/.gnupg/S.gpg-agent.ssh
```

- `IdentityAgent` names the socket of an SSH agent and overrides
  `SSH_AUTH_SOCK`, so the keys come from that agent whatever the shell's
  environment holds.
- The SSH socket of gpg-agent holds the keys on the YubiKey (see the diagram
  in [Agent forwarding](#agent-forwarding) and [YubiKey](./gpg.md#yubikey)),
  so the PIN is entered on the local machine.
- The path of the socket is printed by `gpgconf --list-dirs agent-ssh-socket`.

##### To offer only chosen keys

```apacheconf
Host web
  IdentityAgent ~/.gnupg/S.gpg-agent.ssh
  IdentitiesOnly yes
  IdentityFile ~/.ssh/id_ed25519_yubikey_<ID>.pub
  IdentityFile ~/.ssh/id_rsa_yubikey_<ID>.pub
```

- Each `IdentityFile` names a file that holds only a public key which is a line
  of output of `ssh-add -L`. SSH asks the GPG agent to sign with that key and
  reads no private key file.
- `IdentitiesOnly yes` makes SSH offer only the listed keys, even when the
  agent holds others.

##### To forward a port of host to a port of client machine

```apacheconf
Host work
  LocalForward 8080 localhost:5601
```

- The same forward as `ssh -L 8080:localhost:5601 work` in
  [Tunneling](#tunneling).
- The port belongs to the connection that bound it. A second connection to
  the same host, opened while the first is open, prints `Address already in
  use` and `cannot listen to port`. Its session continues without the
  forward. `ExitOnForwardFailure yes` makes SSH quit instead.
- The port is served by the first connection and closes when that one ends.
  Keep `LocalForward` out of a host that gets concurrent connections, or pass
  `-o ClearAllForwardings=yes` to a connection that must not take the port
  (as scripts do in [GPG](./gpg.md#gpg-agent-forwarding)).

##### To apply forwards only to a connection started by one process

```apacheconf
Match originalhost vm-rex exec "ps -o command= -p $(ps -o ppid= -p $PPID) | grep -q '__internal ssh-tunnel'"
  RemoteForward /run/user/1000/gnupg/S.gpg-agent /Users/username/.gnupg/S.gpg-agent.extra
  RemoteForward /run/user/1000/gnupg/S.gpg-agent.ssh /Users/username/.gnupg/S.gpg-agent.ssh
```

- A `Match` block applies its options when every condition holds.
  `originalhost` is the name typed on the command line, so `ssh vm-rex`
  matches and `ssh vm` does not, although the two share a `Hostname`.
- `exec` runs its command in a shell started by SSH and matches when the
  command exits with status 0. In that shell `$PPID` is the SSH process, so
  `ps -o ppid= -p $PPID` gives the process that started SSH, and `grep`
  checks its command line.
- Here the forwards apply only to the SSH started by the tunnel of the Rex
  app (`rex __internal ssh-tunnel`), the one long-lived connection to `vm`.
  A short `ssh vm-rex` from the command line does not take the sockets over.
  The `RemoteForward` lines and their caveats are described in [GPG agent
  forwarding](./gpg.md#gpg-agent-forwarding).
- The server needs `StreamLocalBindUnlink yes` in `/etc/ssh/sshd_config` (see
  [GPG agent](#gpg-agent)).
- `ForwardAgent yes` in a `Host` block is described in [SSH
  agent](#ssh-agent).

##### To set the key exchange for every host

```apacheconf
Host *
  KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,sntrup761x25519-sha512@openssh.com,ecdh-sha2-nistp384,ecdh-sha2-nistp521,diffie-hellman-group16-sha512,diffie-hellman-group18-sha512
```

- The two post-quantum hybrids come first: ML-KEM-768 and NTRU Prime 761,
  each combined with X25519. They are followed by the P-384 and P-521 curves
  and the 4096-bit and 8192-bit Diffie-Hellman groups. P-256 and plain
  `curve25519-sha256` are left out.
- This overrides the default configuration on the client machines. For example,
  on Mac, `/etc/ssh/crypto.conf` links to `crypto/apple.conf`.

##### To check the settings a host gets

```sh
ssh -G web | grep -E '^(hostname|user|port|identityagent|identitiesonly|identityfile|forwardagent|kexalgorithms) '
```

- `ssh -G` prints the configuration after all `Host` and `Match` blocks are
  applied, without connecting.

## Tunneling

to map port 5601 from a remote machine to port 8080 of a local machine

```sh
ssh -L 8080:127.0.0.1:5601 username@remote-machine
```

to map port 5601 from a remote machine to port 8080 of a local machine and
without executing any commands

```sh
ssh -N -L 8080:127.0.0.1:5601 username@remote-machine
```

to map port 5601 from a local machine to port 8080 of a remote machine

```sh
ssh -R 8080:127.0.0.1:5601 username@remote-machine
```

## Escape sequences

##### To exit a frozen SSH session

Press <kbd>enter</kbd> <kbd>~</kbd> <kbd>.</kbd> in sequence.

## Agent forwarding

![gpg-agent serving GPG and SSH with keys on a YubiKey, compared with a
plain ssh-agent](./gpg_agent_local.svg)

### SSH agent

```sh
ssh -A remote-machine
```

or, adding the following to `$HOME/.ssh/config`

```apacheconf
ForwardAgent yes
```

### GPG agent

![Forwarding gpg-agent sockets from the Mac to vm](./gpg_agent_forwarding.svg)

On the remote server, add the following line to `/etc/ssh/sshd_config` and
reload `sshd`.

```apacheconf
StreamLocalBindUnlink yes
```

- `StreamLocalBindUnlink` controls whether SSH deletes an existing Unix-domain
  socket file at the listen path before binding a new one (default `no`).
  Without it, socket forwarding fails with `Address already in use` when a
  socket file already exists at that path.
- The option applies only on the side that creates the listening socket:
  * For `RemoteForward` (`-R`), `sshd` binds the socket on the server, so
    `StreamLocalBindUnlink yes` must be set in `/etc/ssh/sshd_config`. Setting
    it in `~/.ssh/config` on the client has no effect on `RemoteForward`.
  * For `LocalForward` (`-L`), `ssh` binds the socket on the client, so
    `StreamLocalBindUnlink yes` is set in `~/.ssh/config`.
- A newer connection unlinks the existing socket, taking the path over from
  any open session. Once the newer connection closes, earlier sessions lose
  the forward (see [GPG agent forwarding](./gpg.md#gpg-agent-forwarding)).
  Unlinking also fails if the connecting user lacks permission to remove the
  existing socket file (for example, when another user owns it).
- Before OpenSSH 10.7, forwarded Unix-domain sockets were left behind when a
  connection closed. OpenSSH 10.7 removes the socket on normal close, though a
  dropped connection or another process can still leave a socket file behind.
  Since 10.7, `StreamLocalBindUnlink` also checks with `lstat` that the target
  is a Unix-domain socket before unlinking it.

Check the handle of the agent on remote server by

```sh
gpgconf --list-dirs agent-socket
```

The output would be something like

```sh
/run/user/1000/gnupg/S.gpg-agent
```

where `1000` is the UID of the user on the remote server.

On the client, check the extra agent by

```sh
gpgconf --list-dirs agent-extra-socket
```

The output would be something like

```sh
/run/user/1000/gnupg/S.gpg-agent.extra
```

On the client, add the following line to `$HOME/.ssh/config`

```apacheconf
RemoteForward /run/user/1000/gnupg/S.gpg-agent /run/user/1000/gnupg/S.gpg-agent.extra
```

If the forwarding is success, a line similar to the following should be shown.

```
gpg-connect-agent: connection to agent is in restricted mode
```

> [!NOTE]
> One should copy its public keyring from the client to the remote server or
> pull from a PKI.
>
> ```sh
> scp ~/.gnupg/pubring.kbx remote:~/.gnupg/
> ```

## Windows

To add keys to `ssh-agent`, execute the following with administrative
privileges.

```ps1
Get-Service ssh-agent | Set-Service -StartupType Manual
Start-Service ssh-agent
```

Add the private key with normal user account.

```ps1
ssh-add ~\.ssh\your_key
```

> [!NOTE]
> ssh-agent service is disabled by default.

Reference: [OpenSSH key management - User key
generation](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement#user-key-generation)

## Well-known resource of a domain

- reference: [SSHFP Well-Known Resource
  Identifier](https://sshfp.github.io/sshfp.html)
- URL `~/.well-known/sshfp`
- it serves the public key, finger print of the domain
- example
```json
{
    "hosts": {
        "decade": [
            {
                "public_key": "AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBAD+WrsYTcgGfmSZONzVScwk9+illAYwbZPewX3ihhajSJXVXrHYbHqiGFFSQZTYc2fKuq6Pgl5ed5lwvhzYtyQ=",
                "algo": "ecdsa-sha2-nistp256"
            },
            {
                "algo": "ssh-rsa",
                "fp": "SHA256:9pDJ7FtlWi1mQGMeVlO/5mfbrD3+PeATDubTyMwHDcg",
                "port": 22
            }
        ]
    }
}
```
