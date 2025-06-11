When using Vim, many inputs involve special keys that aren’t easily represented as plain text — such as `<Escape>` to return to Normal mode, or `Ctrl+W` to delete the previous word in Insert mode.

In `vicut`, these inputs can be expressed using readable aliases, which the internal editor will translate into the appropriate control sequences.

### 🔑 Special Key Aliases

| Alias         | Meaning              |
|---------------|----------------------|
| `<esc>`       | Escape               |
| `<return>` / `<enter>` | Carriage Return (`\r`) |
| `<tab>`       | Tab                  |
| `<bs>`        | Backspace            |
| `<del>`       | Delete               |
| `<ins>`       | Insert               |
| `<home>`      | Home                 |
| `<end>`       | End                  |
| `<left>`      | Left Arrow           |
| `<right>`     | Right Arrow          |
| `<up>`        | Up Arrow             |
| `<down>`      | Down Arrow           |
| `<pgup>`      | Page Up              |
| `<pgdown>`    | Page Down            |
| `<f#>`        | Function key (e.g., `<f1>`, `<f2>`, etc.) |

### 🧩 Modifier Keys

Modifier keys can be prefixed to any key alias in **any order**, using the following:

- `c-` = Ctrl
- `s-` = Shift
- `a-` = Alt

You can combine them freely:
- `<c-s-a-w>` = Ctrl+Shift+Alt+W
- `<a-f4>` = Alt+F4
- `<s-tab>` = Shift+Tab

---

This system makes it easy to express complex or non-printable key sequences while keeping command strings human-readable.
