- [Links](#links)
- [Bookmarks](#bookmarks)
- [Shortcuts](#shortcuts)
- [Recipes](#recipes)
____

# Links

- [Chrome Releases](https://chromereleases.googleblog.com/)

# Bookmarks

On Mac, bookmarks are stored in

```sh
"$HOME/Library/Application Support/Google/Chrome/Default/Bookmarks"
```

where `Default` is the profile directory (other profiles use `Profile 1` etc).

Dumping of URLs can be made by

```sh
cat $HOME/Library/Application\ Support/Google/Chrome/Default/Bookmarks |\
  jq '.roots.bookmark_bar.children[] | select(.name=="To Read") | .children[] | { title:.name, url:.url}'
```

assuming the bookmarks are in folder `To Read` in `Bookmarks Bar`

# Shortcuts

Type one of the following in the address bar and press <kbd>Tab</kbd> or
<kbd>Space</kbd>.

- `@bookmarks`
- `@history`
- `@tabs`
- `@gemini`
- `@aimode`
- `@page`

# Recipes

##### To add a script to the ignore list

- Open "Network" tab in developer console
- Ensure column `Initiator` is visible
- Hover over the initiator of the request in question
- Right click on the script file that you want to ignore (hide) and click on
    "Add script to ignore list"
  - This can also be applied in call stack
- Calls from the script are hidden from column `Initiator` and the call stack,
    and the debugger does not step into the script. The network requests are
    still listed.
- To undo, open "Settings" of developer console and go to "Ignore list"

##### Live expression

- Open "Console" tab in developer console
- Click on the eye-like icon ("Create Live Expression") and enter the expression

##### Storing DOM element as a variable

Since Chrome 71, right click on the element tag (after clicking on "Inspect")
and select "Store as global variable". Take note of the temporary variable name
and that variable is available in the console.

##### Monitoring events on an element

`$0` is the element currently selected in "Elements" tab.

```js
monitorEvents($0);
```

To stop monitoring,

```js
unmonitorEvents($0);
```
