Below are some examples of how `vicut` can be used to bring Vim's capabilities to the shell.

## Text Processing Examples

`vicut` has a wide range of tools when it comes to operating on input. Here are a few possibilities afforded to you:

### Append the date to a group of log files
```bash
vicut -i -m "Go<esc>:r !date" logs/*.log
```
This will use `G` and `o` to create a new line at the end of the file, and then `:r !date` writes the output of `date` into the buffer. Using the `-i` flag here edits the files directly. `-i` is a destructive action, if you want to back up the files before editing, you can pass `--backup` with `-i`.

---

### Extract a function definition into a separate file
```bash
vicut -m ":g/fn func_name/normal! v$%:w func.txt" src/**/*.rs
```
This uses Ex mode with `:g` to find a line matching the given pattern, and then executes a normal mode sequence on it. The normal mode sequence given here will select the entire function, and then use the selected lines with `:w` to write the selection to `func.txt`

---

### Extract *all* function definitions from a specific file
```bash
vicut \
    -g "\bfn\b.*\{\s*$"
        -c "V$%" \
        -n \
    --end \
    -g "\bfn\b.*\(\s*$" \
        -c "V$%$%" \
        -n \
    --end main.rs
```
This example looks for two different styles of function headers in Rust.
```rust
fn function(arg1: String, arg2: bool) {
    // body...
}
```
```rust
fn function(
    arg1: String,
    arg2: bool
) {
    // body...
}
```
It finds **each function declaration** and prints the entire function—**header and body**—to stdout.

* The `-g` flags isolate function declarations using regex patterns, and scope the following commands to just those lines that match.
* The `-c 'V$%'` and `-c 'V$%$%'` commands **select the full function body** using Vim motions:

  * `V` enters linewise visual mode
  * `$` moves to the end of the line
  * `%` jumps to the matching closing brace or paren

This combination lets you losslessly extract function definitions, or *any other block-like structure*—braced control flow, loops, match arms, impl blocks—no parsing required.

---

### Replace all instances of a symbol with a new pattern
```bash
vicut -i -m ":%s/old_symbol/new_symbol/g" src/**/*.rs
```
Very `sed`-like, but to be expected as Vim's Ex mode and `sed` share the same ancestor.

---

### Instantly format all files in codebase
```bash
EQUALPRG=rustfmt vicut -i -m 'gg=G' src/**/*.rs
```
The `=` operator uses the `EQUALPRG` environment variable to select a program to process selected lines with. Selected lines are piped into that program and replaced by the program's output. `=` is commonly used with code formatters, but can be used with any program that reads from stdin and writes to stdout. Some good examples include:
* Translating text (`trans`)
* Running custom linters/fixers
* Converting markup (`pandoc`)

---

## Field Extraction Examples

`vicut` can use Vim motions to easily extract structured data from input files or text.

For instance, lets say we want to extract the word 'dog' in this case:
```text
The quick brown fox jumps over the lazy dog
```
We would use:
```bash
vicut -m '$B' -c 'e'
```
And get this output:
```text
dog
```


This works because we positioned the cursor at the start of the last word with `-m '$B'` and then cut to the end of the last word with `-c 'e'`

In a less contrived example, let's say we want to extract all of the useful information from the output of `speedtest cli --list` into cleanly separated fields:

```text
31200) FiberFast Networks (Portland, OR, United States) [321.23 km]
18220) MetroLink Broadband (Austin, TX, United States) [121.47 km]
29834) Skyline Internet (Denver, CO, United States) [295.88 km]
40422) BrightWayNet (Minneapolis, MN, United States) [673.21 km]
51510) EverSpeed (Charlotte, NC, United States) [104.36 km]
27171) ClearStream Internet (Boston, MA, United States) [151.92 km]
14402) Skybeam Communications (Chicago, IL, United States) [215.34 km]
63317) LumenX Fiber (Las Vegas, NV, United States) [412.75 km]
18734) NetHarbor (Phoenix, AZ, United States) [520.11 km]
80001) NovaFiber (Seattle, WA, United States) [643.89 km]
```
This output would require some weird hacks from tools like `sed` or `awk` to do something like replace the parenthesis with some uniform delimiter, and then delete the brackets from the distance, but `vicut` can do this in a more intuitive way since we have access to Vim's extremely powerful Text Objects.

```bash
speedtest-cli --list | vicut --linewise --delimiter ' --- ' \
    -c 'e' \    # Capture to the end of the first word
    -m '2w' \   # Skip over ')' after the id
    -c 't(h' \  # Capture up to ')', and then move back one
    -c 'vi)' \  # Capture inside of parenthesis
    -c 'vi]'    # Capture inside of brackets
```

Which results in output like this:
```text
31200 --- FiberFast Networks --- Portland, OR, United States --- 321.23 km
18220 --- MetroLink Broadband --- Austin, TX, United States --- 121.47 km
29834 --- Skyline Internet --- Denver, CO, United States --- 295.88 km
...
```

This also showcases how visual mode can be used with `-c`, if the internal editor is in visual mode at the end of a `-c` command, it will return the selected range as a field rather than the span of the cursor's movement.

---

### Formatting Field Output

Let's say we wanted to extract the previous data into something more structured. Instead of using `--delimiter ' --- '`, we could instead use `--json` or `--template` to format the output.

```bash
speedtest-cli --list | vicut --linewise --json \
    -c 'e' \    # Capture to the end of the first word
    -m '2w' \   # Skip over ')' after the id
    -c 't(h' \  # Capture up to ')', and then move back one
    -c 'vi)' \  # Capture inside of parenthesis
    -c 'vi]'    # Capture inside of brackets
```

Which results in output like this:
```json
[
  {
    "1": "31200",
    "2": "FiberFast Networks",
    "3": "Portland, OR, United States",
    "4": "321.23 km"
  },
  {
    "1": "18220",
    "2": "MetroLink Broadband",
    "3": "Austin, TX, United States",
    "4": "121.47 km"
  }
]
```

And `--template` can be used to specify a format string with placeholders that look like `{{1}}`, `{{2}}`, and so on. `vicut` will then interpolate fields into the given placeholders:
```bash
speedtest-cli --list | vicut --linewise  \
    --template "Id: {{1}}, Provider: {{2}}, Location: {{3}}, Distance: {{4}}" \
    -c 'e' \    # Capture to the end of the first word
    -m '2w' \   # Skip over ')' after the id
    -c 't(h' \  # Capture up to ')', and then move back one
    -c 'vi)' \  # Capture inside of parenthesis
    -c 'vi]'    # Capture inside of brackets
```
Which will look like this:
```text
Id: 31200, Provider: FiberFast Networks, Location: Portland, OR, United States, Distance: 321.23 km
Id: 18220, Provider: MetroLink Broadband, Location: Austin, TX, United States, Distance: 121.47 km
Id: 29834, Provider: Skyline Internet, Location: Denver, CO, United States, Distance: 295.88 km
```

We use `--linewise` mode for this because the formatting of each line is uniform, so each line can be reasonably treated as a separate input and emitted as a separate record in the output. This prevents unnecessary repetition of commands, and allows one to operate on formatted files/inputs of arbitrary length.

---

#### Naming Fields

We can also give names to fields extracted by using `-c`, which will make the data more expressive for `--json`, and make the format string more readable for `--template`. Simply add `name=<NAME>` inbetween `-c` and the command, like `-c name='field' '5e'`

For example, with `--json`:
```bash
speedtest-cli --list | vicut --linewise --json \
    -c name=id 'e' \
    -m '2w' \
    -c name=provider 't(h' \
    -c name=location 'vi)' \
    -c name=distance 'vi]'
```

Which results in a nicely formatted array:
```json
[
  {
    "id": "31200",
    "provider": "FiberFast Networks",
    "location": "Portland, OR, United States",
    "distance": "321.23 km"
  },
  {
    "id": "18220",
    "provider": "MetroLink Broadband",
    "location": "Austin, TX, United States",
    "distance": "121.47 km"
  }
]
```

And for usage with `--template`
```bash
speedtest-cli --list | vicut --linewise \
    --template "Id: {{id}}, Provider: {{provider}}, Location: {{location}}, Distance: {{distance}}" \
    -c name=id 'e' \
    -m '2w' \
    -c name=provider 't(h' \
    -c name=location 'vi)' \
    -c name=distance 'vi]'
```
Output stays the same.
