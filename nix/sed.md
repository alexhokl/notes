- [General usage](#general-usage)
- [Specific cases](#specific-cases)
____

Note that `-i` here is GNU sed. On macOS (BSD sed), `-i` takes a backup suffix
(`sed -i '' -e ...`); `sed -i -e ...` creates a backup file ending with `-e`.

### General usage

##### replace words in a file

```sh
sed -i -e 's/IncorrectSpelling/CorrectSpelling/g' ./package.json
```

or

```sh
sed -i -e 's|IncorrectSpelling|CorrectSpelling|g' ./package.json
```

or, to include `/` in the pattern

```sh
sed -i -e 's|IncorrectSpelling/|CorrectSpelling/|g' ./package.json
```

or use `+` instead of `|`.

##### To replace the last instance

```sh
echo "abc-def-xyz" | sed 's|\(.*\)-|\1|'
```

The output is `abc-defxyz`.

##### replace words in a file and create a new file

```sh
sed  's/IncorrectSpelling/CorrectSpelling/g' original.txt > new.txt
```

##### add multiple lines from a file after a specific pattern

```sh
sed -i -e "/some-pattern/r file.txt" working.txt
```

##### To delete lines with a specific pattern

```sh
sed -i -e '/some-pattern/d' file.txt
```

##### To delete a specific line

```sh
sed -i -e '3d' file.txt
```

##### To extract some lines from a file

To extract 1st, 3rd, 5th, ... line from a file

```sh
sed -n 1~2p some.txt
```

To extract 2nd, 5th, 8th, ... line from a file

```sh
sed -n 2~3p some.txt
```

### Specific cases

##### remove BOM characters in files

```sh
for f in $(grep $'\xEF\xBB\xBF' --include=\*.cs --include=\*.config --include=\*.js -rl .); do
	sed 's/\xEF\xBB\xBF//' "$f" > "$f".updated
	mv "$f".updated "$f"
done
```

##### replace nbsp with spaces

```sh
sed 's/&nbsp;/ /g' file.txt
```

##### replace UTF-8 no-breaking spaces with spaces

```sh
sed 's/\xC2\xA0/ /g' file.txt
```

##### To replace $ with bash variable involved

```sh
sed "s/\\$\\$\\$/${s}/g" ${TEMPLATE_FILE} > ${ANOTHER_FILE}.json
```
