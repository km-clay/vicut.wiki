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
echo "a b c d e f" | vicut --delimiter ' | ' -c 'e' -m 'w' -r 2 2
```

```text
a | b | c | d
```

This runs the `-c 'e' -m 'w'` pair twice, then repeats the whole group 2 times — effectively capturing four words.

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

# 📦 JSON Output

Pass `--json` to structure your output as machine-readable JSON objects:

```bash
echo "foo bar" | vicut --json -c 'e' -m 'w' -c 'e'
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
nmcli dev | tail -n +2 | vicut --linewise --delimiter ' --- '&#x20;
-c 'E' -m 'w'&#x20;
-r 2 1&#x20;
-c 'ef)' -m 'w'&#x20;
-c '\$'
```

This is particularly useful for table-like output (e.g. from `nmcli`, `ps`, or `ls -l`), where each line represents a record.

# 💡 Tips

If you have direct access to the input you'd like to slice, or know it's formatting well, there's a simple way to generate a `vicut` command sequence using Vim:
1. Paste the target text into a Vim buffer
2. Start recording a macro (e.g., `qz` to record into register `z`)
3. Perform the desired sequence of motions or edits
4. Press q to stop recording
5. Use `:put z` to paste the recorded macro into the buffer — this will give you the sequence of Vim commands you used, which you can easily copy into a `vicut` command

    

    Start recording a macro (e.g., qz to record into register z)

    
    
    

This lets you “prototype” vicut command strings in a familiar environment before bringing them into your shell workflow.