
____

To remove any strings before /

```sh
basename /home/user/something.txt
```

returns `something.txt`


To remove the leading directories and the given suffix (`.txt`)

```sh
basename /home/user/something.txt .txt
```

returns `something`


To end the output with NUL instead of newline

```sh
basename -z /home/user/something.txt
```

To do the same without `basename`

```sh
$ export VAR=/home/me/mydir/file.c
$ export DIR=${VAR%/*}
$ echo "${DIR}"
/home/me/mydir

$ echo "${VAR##*/}"
file.c
```
