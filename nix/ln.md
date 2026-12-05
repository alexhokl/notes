
____

##### symbolic link

```sh
ln -s /path/to/target /path/to/link
```

to remove the file if it exists in the path of the link

```sh
ln -sf /path/to/target /path/to/link
```

to replace an existing link which points to a directory (without `-n`, a new
link is created inside that directory)

```sh
ln -sfn /path/to/target /path/to/link
```
