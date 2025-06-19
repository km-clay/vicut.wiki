
This document outlines the basic usage of `vicut`.

# 🪓 Field Extraction

`vicut`'s main functionality is extracting text from input. It accomplishes this by slicing the input using cursor motions.
The internal cursor always starts at the beginning of the buffer, and its position is manipulated using Vim motions.

Here is an example of this behavior:

```bash
echo "foo bar biz" | vicut -c 'e'
```

```text
foo
```

This output occurs because the cursor is moved from the start of the buffer to the `e`nd of the first word.
Slicing with `-c` captures the text from the cursor's **starting position to its landing position** after the motion.

---

# 🎛 Cursor Movement without Capture

`-m` can be used to move the cursor without slicing any text. This is useful when you want to position the cursor for the next capture without including the in-between content.

```bash
echo "foo bar" | vicut -m 'w' -c 'e'
```

```text
bar
```

Here, the cursor is moved to the start of `bar`, and then the `e` motion captures it.

---

# 🎯 Multiple Captures

You can extract multiple fields from the same input by chaining multiple `-c` calls:

```bash
echo "foo bar biz" | vicut --delimiter ' --- ' -c 'e' -m 'w' -c 'e' -m 'w' -c 'e'
```

```text
foo --- bar --- biz
```

In this example:

* `-c 'e'` captures the first word
* `-m 'w'` moves to the start of the next word without capturing
* This pattern is repeated to extract three fields

---

# 🔁 Repeats

The `-r` flag allows you to repeat a sequence of commands, reducing repetition and enabling structured field extraction.

```bash
echo "a b c d e f" | vicut --delimiter ' | ' -c 'wge' -m 'w' -r 2 2
```

```text
a | b | c 
```

This runs the `-c 'e' -m 'w'` pair twice, then repeats the whole group 2 times — effectively capturing three words.

---

# 🔀 Conditional Commands

The `-g` flag allows you to scope a sequence of commands to only be executed on lines that match a given pattern. the `--end` flag allows you to end the scope of the `-g` flag. For the purposes of repeating using `-r`, the `-g` flag and all of the commands in its scope count as a single action.

```bash
echo -e "Lorem Ipsum\nDolor Sit\nAmet" | vicut --json \
    -g 'Ipsum' \
        -c '2e' \
    --end \
    -g 'Dolor' \
        -m 'w' \
        -c 'e' \
    --end 
    -g 'Amet' \
        -m 'cwReplaced' \
        -c 'b' \
    --end
    -m 'gg' \
    -c 'G'
```

Produces this JSON object:
```json
[
  {
    "1": "Lorem Ipsum",
    "2": "Sit",
    "3": "Replaced",
    "4": "Lorem Ipsum\nDolor Sit\nReplaced\n"
  }
]
```

---

# 🧹 Trimming Fields

Use `--trim-fields` to remove leading and trailing whitespace from captured text:

```bash
echo "  foo    bar   " | vicut --trim-fields -c 'e' -m 'w' -c 'e'
```

```text
foo
bar
```

---

# 🔍 Pattern Matching

`vicut` supports vim's `/` and `?` commands for finding patterns in the current buffer. They can be used like this:
```bash
echo "The quick brown fox jumps over the lazy dog" | vicut -c '/fox<CR>'
```
```text
The quick brown f
```
Note that pattern searches are punctuated by a `<CR>`, which is internally replaced with a carriage return (`\r`)

Just like in vim, searching for a pattern in this way will move the cursor *to the start* of the pattern.
  
Note that also just like vim, the text after the `/` is treated as a regular expression.
```bash
echo "The quick brown fox jumps over the lazy dog" | vicut -c '/\b.o.\b<CR>'
```
```text
The quick brown f
```
The difference, however, is that `vicut`'s regex syntax *currently* uses the Rust regex syntax, and not the vim regex syntax, so there are minor differences. Full parity with vim's regex engine will be implemented in the future.

The `n` and `N` commands also work how you would expect:
```bash
echo "The quick brown fox jumps over the lazy dog" | vicut -c '/\b.o.\b<CR>n'
```
```text
The quick brown fox jumps over the lazy d
```
Naturally, `n` moves to the next match, and `N` moves to the previous match. If no matches are found in the target direction, it will wrap back to the first/last match in the buffer depending on the direction you are moving in.

---

# 🧩 Format Templates

The `--template` option allows you to define a custom output format for each field group.

Fields extracted by `vicut` can be interpolated into the format string using `{{double braces}}`. By default, fields are numbered starting from 1 (e.g., `{{1}}`, `{{2}}`, etc.). If you've assigned a name to a field using `-c 'name=<name>'`, you should use that name in the placeholder instead.

Here is an example:
```bash
echo -e "foo bar biz\nbiz foo bar\nbar biz foo" | vicut --linewise --template "< {{1}} > ( {{2}} ) { {{3}} }" \
-c 'e' \
-m 'w' \
-r 2 2 \
-m '0j' \
-r 4 2
```
Which gives the output: 
```text
< foo > ( bar ) { biz }
< biz > ( foo ) { bar }
< bar > ( biz ) { foo }
```

This is especially useful when you want to pass vicut's output into another program or shape it to match an existing format.

---

# 📦 JSON Output

Pass `--json` to structure your output as machine-readable JSON objects:

```bash
echo "foo bar" | vicut --json \
    -c 'e' \
    -m 'w' \
    -c 'e'
```

```json
[
    {
        "1": "foo",
        "2": "bar"
    }
]
```

Giving the `name=<NAME>` parameter to your `-c` calls allows you to choose what the key for each field will be in the resulting json objects.

```bash
echo "foo bar" | vicut --json \
    -c name="field_1" 'e' \
    -m 'w' \
    -c name="field_2" 'e'
```
```json
[
    {
        "field_1": "foo",
        "field_2": "bar"
    }
]
```

This makes `vicut` especially useful in pipelines that feed into tools like `jq`.

---

# 📏 Linewise Mode

By default, `vicut` operates on the entire input buffer. If you want to apply the same commands to each line of input individually, use `--linewise`:

```bash
nmcli dev | tail -n +2 | vicut --linewise --delimiter ' --- ' \
    -c 'E' -m 'w' \
    -r 2 1 \
    -c 'ef)' -m 'w' \
    -c '$'
```
```text
enp8s0 --- ethernet --- connected --- Wired connection 1 
lo --- loopback --- connected (externally) --- lo                 
wlp15s0 --- wifi --- disconnected --- --                 
p2p-dev-wlp15s0 --- wifi-p2p --- disconnected --- --
```

This is particularly useful for table-like output (e.g. from `nmcli`, `ps`, or `ls -l`), where each line represents a record. When running in linewise mode, `vicut` leverages multi-threading to perform text processing operations in parallel.

# 💡 Tips

If you have direct access to the input you'd like to slice, or know it's formatting well, there's a simple way to generate a `vicut` command sequence using Vim:
1. Paste the target text into a Vim buffer
2. Start recording a macro (e.g., `qz` to record into register `z`)
3. Perform the desired sequence of motions or edits
4. Press q to stop recording
5. Use `:put z` to paste the recorded macro into the buffer — this will give you the sequence of Vim commands you used, which you can easily copy into a `vicut` command

This lets you “prototype” vicut command strings in a familiar environment before bringing them into your shell workflow.
