
____

###### To update installed APT packages

```sh
sudo apt update
sudo apt -y upgrade
```

###### To list installed packages

```sh
apt list --installed 
```

##### To list available packages

```sh
apt list
```

##### To list available version of a package

```sh
apt list -a your-package-name
```

Note that this represents a list after updates from different repositories.
That is, after `apt update`.

##### To fix any broken installations

```sh
apt install --fix-broken -y
```

##### To remove un-used packages

```sh
apt autoremove -y
```

##### To remove a package

```sh
apt remove atom
```

or, to remove configuration files as well,

```sh
apt purge atom
```

##### To upgrade packages

```sh
apt dist-upgrade
```

This also handles changed dependencies (installing new packages as needed) and
may remove installed packages to resolve conflicts.

##### To add a key of a third-party repository

Store the key in a keyring and reference it from the source entry.

> [!NOTE]
> `apt-key` is deprecated (and the SKS keyserver pool is shut down).

```sh
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://example.com/repo-key.asc | sudo gpg --dearmor -o /etc/apt/keyrings/example.gpg
echo "deb [signed-by=/etc/apt/keyrings/example.gpg] https://example.com/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/example.list
sudo apt update
```
