# json-editor-web

A small JSON editor that runs in the browser. Open a `.json` file, change it as a
tree, and save it back. It is three plain files (HTML, CSS and JavaScript) with no
build step, no dependencies and no server.

## What it does

- **Open** a `.json` file from your computer. Invalid JSON is refused with a message.
- **Browse** the document as a tree. Objects and arrays fold open and closed and show
  how many items they hold.
- **Edit** keys and values in place. Booleans are checkboxes; everything else is a
  text field.
- **Change a value's type** (string, number, boolean, object, array or null) from a
  menu next to it.
- **Add and delete** items in objects and arrays.
- **Save** downloads the edited document under the same file name, indented with two
  spaces.

The file never leaves your computer. It is read and written by the browser.

## Use it

Open `index.html` in a browser. To serve it instead:

```sh
python3 -m http.server 8000
```

then go to `http://localhost:8000`. `test_data.json` is a small sample to try it with.

## Files

| File | What it holds |
| --- | --- |
| `index.html` | The page: file picker, Save button and the editor area |
| `script.js` | Reading, rendering, editing and saving the JSON tree |
| `styles.css` | The look of the tree and controls |
| `test_data.json` | A sample document |

## License

Apache-2.0. See [LICENSE](LICENSE).
