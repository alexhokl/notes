- [Examples](#examples)

____

# Examples

##### To find a process running on a protocol

```sh
lsof -i tcp
```

##### To find a process running on a port

```sh
lsof -i :3000
```

##### To find a process running on a port and a protocol

```sh
lsof -i tcp:3000
```

##### To list processes having the specified directory open (such as their working directory)

```sh
lsof /path/to/directory
```

or, to include files anywhere under the directory

```sh
lsof +D /path/to/directory
```

