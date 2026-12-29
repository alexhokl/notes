- [SSH](#ssh)
  * [Links](#links)
  * [Key generation](#key-generation)
  * [Key management](#key-management)
  * [File transfer](#file-transfer)
  * [Configuration](#configuration)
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
  containing both server and client such that ssh public key sent to server
  includes OpenID identity such that the server can verify

## Key generation

###### To generate a key pair for accessing a remote server via SSH

Assuming `app-test.aws.com` is the remote server to be accessed.

```sh
SSH_KEY_NAME=app-test
ssh-keygen -t mldsa44-ed25519 -C $SSH_KEY_NAME -f $HOME/.ssh/$SSH_KEY_NAME
ssh-copy-id -i $HOME/.ssh/$SSH_KEY_NAME.pub app@app-test.aws.com
ssh -i $HOME/.ssh/$SSH_KEY_NAME app@app-test.aws.com
```

If the remote server does not accept `ssh-mldsa44-ed25519` keys (it needs a
recent OpenSSH; check with `ssh -Q key` on the server), generate an RSA 4096
key instead.

> [!NOTE]
> As of December 2026, GitHub and Bitbucket do not accept `ssh-mldsa44-ed25519`
> keys, nor does OpenSSH 10.4 or older.

To see the key types a server accepts without logging in, look for
`server-sig-algs` in

```sh
ssh -vvv -o BatchMode=yes -o PreferredAuthentications=none git@github.com 2>&1 \
  | grep -o 'server-sig-algs=<[^>]*>'
```

To generate an RSA 4096 key

```sh
ssh-keygen -t rsa -b 4096 -C $SSH_KEY_NAME -f $HOME/.ssh/$SSH_KEY_NAME
```

New keys are either `ssh-mldsa44-ed25519` or `rsa4096`.

> [!WARNING]
> Do not generate `ed25519` (the default of `ssh-keygen`) or `ecdsa` keys.

> [!NOTE]
> The NSA advisory of December 2026 leaves EdDSA and 256-bit curves out of its
> approved algorithms. Filippo Valsorda reads this as Ed25519 and P-256 being
> likely broken or much weaker than thought, with RSA 3072+ acceptable only as a
> stopgap (see [What to Make of the NSA
> Advisory](https://words.filippo.io/nsa-advisory/)).

`ssh-mldsa44-ed25519` is a hybrid of ML-DSA-44 (post-quantum) and Ed25519, so a
signature is forged only if both are broken. It cannot be stored on a YubiKey,
so it is a key file protected by a passphrase; keys on a YubiKey (via
gpg-agent) stay RSA 4096 (see [GPG key
management](./gpg.md#key-management-1)).

> [!NOTE]
> OpenSSH 10.6 has no ML-DSA type for security keys either; `ecdsa-sk` and
> `ed25519-sk` are the only ones (see [YubiKey post-quantum
> support](../yubikey.md#post-quantum-support)).

If `ssh-copy-id` is not available or password authentication is disabled on the
remote server, one can always copy the content of the public key generated and
append it to `$HOME/.ssh/authorized_keys` on the remote server. On public cloud,
usually there is a web UI to add these public SSH keys.

## Key management

##### To list public keys in the agent (including keys of inserted Yubikeys via gpg-agent)

```sh
ssh-add -L
```

## File transfer

###### To pull a file from remote server

```sh
scp -i cert-to-server.pem app@app-test.aws.com:/server/path/file.txt local.txt
```

###### To pull files recursively from remote server

```sh
scp -i cert-to-server.pem -r app@app-test.aws.com:/server/path/ ./destination-path
```

## Configuration

###### To disable password login

Edit `/etc/ssh/sshd_config` and create or change the following entries with `no` values

```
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

On the remote server, add the following line to `/etc/ssh/sshd_config`.

```apacheconf
StreamLocalBindUnlink yes
```

Check the handle of the agent on remote server by

```sh
gpgconf --list-dirs agent-socket
```

The output would be something like

```sh
/run/user/1000/gnupg/S.gpg-agent
```

On the client, check the extra agent by

```sh
gpgconf --list-dirs agent-extra-socket
```

The output would be something like

```sh
/run/user/1000/gnupg/S.gpg-agent.extra
```

On the client, add the following lines to `$HOME/.ssh/config`

```apacheconf
RemoteForward /run/user/1000/gnupg/S.gpg-agent /run/user/1000/gnupg/S.gpg-agent.extra
StreamLocalBindUnlink yes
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
