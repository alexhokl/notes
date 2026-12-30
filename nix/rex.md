  * [Forwarding](#forwarding)
    + [Commands](#commands)
    + [Lifetime](#lifetime)
    + [Unix sockets](#unix-sockets)
    + [Limitations and cautions](#limitations-and-cautions)
    + [Blocks on remote server](#blocks-on-remote-server)
    + [Open a URL on the machine of Rex client](#open-a-url-on-the-machine-of-rex-client)
____

References

- [CLI reference](https://www.superlogical.com/rex/docs/reference/cli)
- [Changelog](https://www.superlogical.com/rex/changelog)

## Forwarding

### Commands

| Command | Functionality |
| --- | --- |
| `rex -S vm forward new -L [bind:]port:host:hostport` | listen here, connect from the server |
| `rex -S vm forward new -R [bind:]port:host:hostport` | listen on the server, connect from here |
| `rex -S vm forward open (URL \| [host:]port \| BLOCK)` | one `-L` forward, then open its URL |
| `rex -S vm forward share (URL \| [host:]port)` | one `-R` forward, then print its address |
| `rex -S vm forward ssh-agent` | lend the SSH agent here to the terminals of a session |
| `rex -S vm forward ls` | list forwards of a session (`-A` for every session) |
| `rex -S vm forward close [ID]` | close forwards (`--orphaned`, `--all`) |

- `-L` and `-R` can be repeated in one `new`.
- The bind address is 127.0.0.1 by default. `open` and `share` pick a free
  port unless `-p` is given; in `new`, port 0 does.
- `open BLOCK` finds the port that a program in the terminal listens on.
  `rex block ls` lists the blocks.
- `open --url-only` prints the URL without opening it.
- In the Mac app, Cmd-click on a `localhost` link of a remote terminal
  forwards it automatically (changelog, 2026-11-16).

For example, `rex -S vm-rex forward open -p 8089 1313` forwards the Hugo server
running on `vm-rex` to port `8089` on client, and then opens
`http://localhost:8089/` in a browser.

### Lifetime

- `new`, `open`, `share` and `ssh-agent` run in the foreground until
  interrupted. There is no background flag.
- After a dropped connection, `new` reconnects with the same forwards. TCP
  connections open at that time are reset.
- A killed process leaves its forwards behind as `orphaned`. The same command
  run again from the same machine takes them over.
- States in `ls` are `active`, `away` (disconnected, may come back) and
  `orphaned`.

### Unix sockets

- Either end of `new -L` or `new -R` can be a socket path (a part with a slash).
- A path on the server is absolute or starts with `~/`; quote it when it comes
  first (`-R '~/agent.sock':$SSH_AUTH_SOCK`), as the local shell expands it.
- A path cannot contain a colon.
- Only the owner can connect to a socket Rex creates.
- A dead socket at the path is replaced. A socket in use is left alone and the
  forward fails.

### Limitations and cautions

- `--bind '*'` exposes the port on every interface.
- A TCP port has no owner check, so any local user of the listening machine can
  connect (inferred).
- An orphaned forward that listens on the server keeps its port or socket and
  ends every connection at once.
- Sites that check the `Host` header, or serve HTTPS for their own name, may
  fail through a forward.
- `open BLOCK` does not find daemons. It forwards nothing if the terminal's
  programs listen on several ports.
- A session has one forwarded SSH agent at a time; the newest wins.
- Anyone who can act as the server's account can use a forwarded agent, but
  cannot read the keys.

### Blocks on remote server

To list the blocks on a remote `vm`.

```sh
rex -S vm block ls
```

### Open a URL on the machine of Rex client

In a Rex terminal connected to a remote server

```sh
rex open -v <URL>
```
