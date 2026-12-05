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
ssh-keygen -t ed25519 -C $SSH_KEY_NAME -f $HOME/.ssh/$SSH_KEY_NAME
ssh-copy-id -i $HOME/.ssh/$SSH_KEY_NAME.pub app@app-test.aws.com
ssh -i $HOME/.ssh/$SSH_KEY_NAME app@app-test.aws.com
```

For Mac OSX, installation of `ssh-copy-id` may be required.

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

Note that `KbdInteractiveAuthentication` replaces the deprecated
`ChallengeResponseAuthentication` since OpenSSH 8.7.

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

### SSH agent

```sh
ssh -A remote-machine
```

or, adding the following to `$HOME/.ssh/config`

```apacheconf
ForwardAgent yes
```

### GPG agent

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

Note that one should copy its public keyring from the client to the remote
server or pull from a PKI.

```sh
scp ~/.gnupg/pubring.kbx remote:~/.gnupg/
```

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

Note that ssh-agent service is disabled by default.

Reference: [OpenSSH key management - User key
generation](https://docs.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement#user-key-generation_)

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
