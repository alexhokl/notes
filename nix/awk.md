- [to extract delimited text](#to-extract-delimited-text)
- [to extract certain lines in a file](#to-extract-certain-lines-in-a-file)
- [to find multiple words in a file](#to-find-multiple-words-in-a-file)
- [to replace word in a selected column](#to-replace-word-in-a-selected-column)
- [to do arithmetic](#to-do-arithmetic)
____

### to extract delimited text

```sh
awk -F':' '{ print $1 }' /etc/passwd
```

Note that the default delimiter is any run of whitespace (spaces and tabs).

### to extract certain lines in a file

```sh
awk '$9 == 500 {print $0} ' /var/log/httpd/access.log
```

```sh
free -h | awk '/^Mem:/ { print $3 "/" $2 }'
```

it prints the third and the second element (used/total) of the line started
with `Mem:`

### to find multiple words in a file

```sh
awk '/tom|jerry|vivek/' /etc/passwd
```

### to replace word in a selected column

```sh
kind version | awk '{ gsub("v", "", $2); print $2 }'
```

where this replaces `v` with empty string in the second column

### to do arithmetic

```sh
awk '{total += $1} END {print total}' earnings.txt
```
