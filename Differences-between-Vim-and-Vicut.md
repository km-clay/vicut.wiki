While `vicut` aims for full feature parity with Vim, there are going to be some logical differences between the two. This page will document those differences, to act as a reference in the case of any unexpected behaviors.

## Regex

`vicut` uses Rust's standard regex crate to match patterns in text. This means that searches, substitutions, globals, etc will use Rust's regex syntax instead of Vim's regex syntax.

Here is a table outlining some differences in common cases:

| **Task**                 | **Vim Regex**      | **Rust Regex** | 
| ------------------------ | ------------------ | -------------- | 
| Match whole word `"foo"` | `\<foo\>`          | `\bfoo\b`      | 
| Optional character       | `a\?`              | `a?`           | 
| 1 or more (`+`)          | `a\+`              | `a+`           | 
| 0 or more (`*`)          | `a\*`              | `a*`           | 
| Grouping                 | `\(abc\)`          | `(abc)`        | 
| Alternation              | `foo\\\|bar`         | `foo\|bar`      | 
| Match literal dot        | `\.`               | `\.`           | 
| Capture group backref    | `\1`               | ❌              |
| Lookahead                | `foo\@=`           | `foo(?=...)`   | 
| Lookbehind               | `bar\@<=`          | ❌              |
| Set match start          | `\zs`              | ❌              |
| Set match end            | `\ze`              | ❌              |
| Case-insensitive         | `\cfoo` or `\Cfoo` | `(?i)foo`      | 
| Match N times            | `a\{3}`            | `a{3}`         | 
| Match range of times     | `a\{1,3}`          | `a{1,3}`       | 

In many cases, Rust's regex requires you to escape characters in order to *disable* their regex meanings, while Vim (outside of magic/very magic mode) requires you to escape these characters in order to *enable* their regex meanings. This is the main difference between the two.
