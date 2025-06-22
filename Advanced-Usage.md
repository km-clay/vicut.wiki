`vicut` is a tool with many possible advanced uses. The four command flags available can be combined in very creative ways.

# 🌀 Nested Repeats

The `-r <N> <R>` flag is used to repeat commands. The flag repeats `N` commands `R` times. The repeat flag is capable of calling other repeat flags, which allows you to construct multi-dimensional field extractions.

Let's take this contrived input:
```
foo bar biz
biz foo bar
bar biz foo
```
Let's try to extract the first field of each line, then the second field of each line, then the third.  
  
Since we cannot use `--linewise` for this, we will have to repeat ourselves quite often here. Luckily, the `-r` flag can be used to keep things concise.

```bash
echo -e "foo bar biz\nbiz foo bar\nbar biz foo" | vicut --json \
    -c 'e' \    # Capture to the end of this word
    -m 'jb' \   # Go down one line, then to the start of word we land on
    -r 2 2 \    # Repeat this process two more times
    -m 'w2k' \  # After this repetition, go to the next word, and up 2 lines.
    -n \        # Break the current field group
    -r 5 2      # Repeat this entire process two more times
```
Produces this JSON object:
```json
[
  {
    "1": "foo",
    "2": "biz",
    "3": "bar"
  },
  {
    "1": "bar",
    "2": "foo",
    "3": "biz"
  },
  {
    "1": "biz",
    "2": "bar",
    "3": "foo"
  }
]
```

### How this works
* The first repeat command `-r 2 2` repeats the pair `-c 'e'` and `-m 'jb'`, capturing the first word on each line.
* Then, we position the cursor on the start of the next field, and move back to the first line with `-m 'w2k'`, followed by a call to `-n` to split to a new field group.
* We then make another repeat command `-r 5 2` which repeats this entire sequence, including the previous repeat command.

Because calls to `-r` can be nested in this way, you can compose compact, two-dimensional field extraction logic without duplicating motion commands.

# 🏷️ Naming Fields

Fields extracted using `-c` can be given names.  
* If using the --json option to format the output as a JSON object, the names given to each field will be used as the key for that field, instead of the default `1`, `2`, etc.  
* If using the --template option to specify an output format, these names will be used in the format placeholders instead of the default `1`, `2`, etc.  
  
This is great for future readability, as you can write down exactly what each cut is attempting to extract.


For instance, let's take this excerpt from the output of `speedtest-cli --list`:
```
31200) FiberFast Networks (Portland, OR, United States) [321.23 km]
```
### Example with `--json`

We know what each of the fields we want to extract semantically represents, so we can give names to them like this:
```bash
echo "31200) FiberFast Networks (Portland, OR, United States) [321.23 km]" | vicut --json \
    -c name='id' 'e' \
    -m 'W' \
    -c name='provider' 't(h' \
    -c name='location' 'vi)' \
    -c name='distance' 'vi]'
```
Which will produce the following JSON object:
```json
[
  {
    "distance": "321.23 km",
    "id": "31200",
    "location": "Portland, OR, United States",
    "provider": "FiberFast Networks"
  }
]
```
### Example with `--template`

Conversely, if using the same command but with the --template option to specify an output format:
```bash
echo "31200) FiberFast Networks (Portland, OR, United States) [321.23 km]" | \
vicut --template "{{id}} - {{provider}} @ {{location}} ({{distance}})"
    -c name='id' 'e' \
    -m 'W' \
    -c name='provider' 't(h' \
    -c name='location' 'vi)' \
    -c name='distance' 'vi]'
```
`vicut` will map the named fields to the placeholders like this:
```text
31200 - FiberFast Networks @ Portland, OR, United States (321.23 km)
```
---
# 🌎 The Global Flag
The `-g`/`--global` flags offer the ability to implement basic logic into your text processing. The `-g` flag takes a text pattern, and then any number of command flags as arguments. The commands passed as arguments to `-g` are scoped, and only run on lines which match the given pattern. This logic can be inverted with `-v`, which only runs the logic on lines that *don't* match the pattern.

```bash
echo -e "Foo\nBar\nBiz" | vicut -g 'Bar' -m 'i<Executed> '
```
```text
Foo
<Executed> Bar
Biz
```

Use `--end` to close the scope of a `-g` block, so you can resume applying commands unconditionally. You can also use `--else` to define a fallback block: commands to run **only if the pattern didn't match** on any lines in the buffer.

```bash
echo -e "Foo\nBar\nBiz" | vicut \
    -g 'Bar' \
        -m 'i<Executed> ' \
    --else \
        -g 'Foo' \
            -m 'i<Found foo instead> ' \
        --end \
    --end
```

`-g` gives you the power to essentially write tiny scripts for text processing.

---

# 🧹 Editing the Input

### Editing commands
In `vicut`, you're not limited to motion commands — you can also run **editing commands** just like in Vim. This can be especially useful for cleaning up noisy input by deleting unwanted text before capturing fields.

For instance:
```
useful_data1 some_garbage useful_data2
```

Let's say we want `useful_data1` and `useful_data2` to exist in the same field, but want to ignore `some_garbage`. In order to accomplish this, we can do something like:
```bash
echo "useful_data1 some_garbage useful_data2" | vicut --json -c 'wdwe'
```
which will produce this JSON object:
```json
[
  {
    "1": "useful_data1 useful_data2"
  }
]
```

#### How this works
* `-c 'wdwe'` performs three actions:
    - `w` Moves to the start of `some_garbage`
    - `dw` Deletes up to the start of `useful_data2`
    - `e` Moves to the end of `useful_data2`
* This results in only capturing the data you need in this particular field, while ignoring any unwanted text.

### Substitution
You can also use `:s` to substitute text in the buffer the same way you can in Vim.  
Take this input for example:
```text
foo bar foo
bar foo bar
foo bar foo
```
Let's replace each instance of "foo" with "bar", and each instance of "bar" with "foo".
```bash
echo -e "foo bar foo\nbar foo bar\nfoo bar foo" | vicut \
    -m ":%s/foo/###/g"
    -m ":%s/bar/%%%/g"
    -m ":%s/###/bar/g"
    -m ":%s/%%%/foo/g"
    -c "G"
```
This outputs:
```text
bar foo bar
foo bar foo
bar foo bar
```

# 🎛️ Switching Modes

The internal editor currently supports Insert mode, Replace mode, Visual mode, and Normal mode. More will be added as development continues.

## ✍️ Insert Mode

Insert mode can be used to dynamically inject arbitrary text into the output. Take this input for example:
```
some_stuff some_stuff some_stuff
```

The text is identical between all three fields. This might make it more annoying to work with downstream in the pipeline, if you use pattern matching later on or something. In cases where this could be an issue, you could do something like:
```bash
echo "some_stuff some_stuff some_stuff" | vicut --delimiter ' --- ' \
    -c 'iField 1: <esc>we'
    -m 'w'
    -c 'iField 2: <esc>we'
    -m 'w'
    -c 'iField 3: <esc>we'
```
Which will output:
```
Field 1: some_stuff --- Field 2: some_stuff --- Field 3: some_stuff
```

Note the use of `<esc>` here, to exit insert mode. Common keys and sequences like `escape`, `enter`, and `Ctrl+W` have aliases like `<esc>`, `<enter>`, and `<c-w>` respectively, which map to their corresponding escape sequences internally. More info on this can be found in the page on [Control Sequence Aliases](https://github.com/km-clay/vicut/wiki/Control-Sequence-Aliases)

## 👁️ Visual Mode

Visual mode can be used for more fine grained control over where a field starts and ends. When the program finishes executing a `-c` command, if the internal editor is in Visual mode, it will use the selected range rather than the span of the cursor's motion.

For instance, with this input:
```
This text has (some stuff) inside of parenthesis, and [some other stuff] inside of brackets
```

If you want to easily extract what is inside of the parenthesis and brackets, you can use visual mode with text objects:
```bash
echo "This text has (some stuff) inside of parenthesis, and [some other stuff] inside of brackets" | \
vicut --delimiter ' -- ' -c 'vi)' -c 'vi]'
```
which outputs:
```
some stuff -- some other stuff
```

The visual selection automatically moves the start and end of the field to the bounds of the given text object.

## 🧰 Ex Mode

Ex mode unlocks powerful editing and batch-processing operations, giving you fine-grained control over buffer contents. `vicut`'s implementation of Ex mode is currently limited compared to the substantial breadth of Vim's Ex mode logic, but it currently implements the necessities.

#### Line Selection
Lines can be selected in `vicut`'s Ex mode the same way they can in Vim. You can give a single line address to select one line, or two line addresses separated by a comma to select a range. `vicut` currently supports the following types of selections:
* **`:1,5`/`:5`** Literal lines/ranges
* **`:%`** Entire buffer
* **`:$`** Last line
* **`:.`** Current line
* **`:/pattern/,?pattern?`** Find the first line from the cursor that matches a pattern. `/` goes forward, `?` goes backward.

Also, if you had a visual mode selection before entering Ex mode, the range of lines you had selected will automatically be used.

#### Commands
`vicut` currently supports the following Ex mode commands:
* **`:d`** Delete selected lines
* **`:y`** Yank selected lines
* **`:p`** Put text from register
* **`:r <FILE>`/`:r !<COMMAND>`** Read from file or shell command. Can be used to dynamically insert text from files, or from the output of commands. If given a line, the text will be inserted after that line. If given a range of lines, the text will be inserted after the last line. Inserts after the cursor's line by default.
* **`:w <FILE>`/`:w >> <FILE>`/`:w !<COMMAND>`** Write to a file, or pipe selected lines into a shell command. The `>>` operator appends to a file instead of truncating.
* **`:s/old_pattern/new_pattern/flags`** Replace instances of `old_pattern` with `new_pattern` on selected lines. The `/` delimiting the patterns can be any non-alphanumeric character, but the same delimiter must be used in all three separations, e.g. `:s#foo#bar#`, `:s,foo,bar,` etc. Currently, the only substitution flag that is implemented is `g`, as the other ones are only useful in an interactive context. Appending `g` to the end of a substitution will replace *all* instances of `old_pattern` on each line with `new_pattern`, instead of just the first
* **`:g/pattern/command`** Execute the given Ex mode command on all lines that match the given pattern. This behavior can be inverted with `:g!` to make it run the command on all lines that *don't* match the given pattern.

Ex mode commands open up a myriad of text processing capabilities that far exceed current standard command line text processors. For instance:

* Find a function definition in a file and copy it using your clipboard manager
```bash
# Pipes the visual selection into wl-copy
vicut -m "/fn func_name" -m "v$%:w !wl-copy" file.rs
```

* Append the date to the end of a group of files
```bash
# Inserts a two newlines at the end of the buffer, and writes the output of the date command
vicut -m "Go<CR><esc>:w !date" logs/**/*.log
```

* Replace all instances of a symbol in your codebase with a new one
```bash
vicut -m ":%s/old_var_name/new_var_name/g" src/**/*.rs
```
