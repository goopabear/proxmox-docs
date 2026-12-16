# Quoting, Escaping, and Variable Expansion

Before a command runs, the shell chops your line into words, expands [wildcards](wildcards.md), and substitutes [variables](variables.md). Quoting is how you tell the shell which of those steps to *skip* — so a value with spaces stays one argument, or a `$` stays a literal `$`.

| Form | Variable expansion (`$x`)? | Wildcards (`*`)? | Keeps spaces as one word? |
|---|---|---|---|
| `bare` (no quotes) | **yes** | **yes** | no — splits on spaces |
| `"double quotes"` | **yes** | no | yes |
| `'single quotes'` | no — fully literal | no | yes |
| `\c` (backslash) | escapes the one next character | — | — |

> Rule of thumb: **quote your variables** — write `"$name"`, not `$name`. Double quotes are the safe default; reach for single quotes when you want *nothing* touched.

---

## Why quote at all? Word splitting

Without quotes the shell splits a value on spaces, turning one argument into several:

```bash
file="my notes.txt"
rm $file        # runs: rm "my" "notes.txt"  — two wrong filenames!
rm "$file"      # runs: rm "my notes.txt"    — correct
```

> This is the single most common shell bug. If a value *might* contain a space (filenames, user input, `$(...)` output), wrap it in double quotes.

---

## Double quotes `"..."`

Double quotes stop word splitting and wildcard expansion, but **still expand** variables and command substitution. This is what you want almost all the time.

```bash
name="Marcus Ng"
echo "Hello, $name"         # Hello, Marcus Ng   — $name expands, space kept
echo "Today is $(date +%F)" # Today is 2026-12-15 — $(...) still runs
echo "Files: *.txt"         # Files: *.txt        — * is literal inside quotes
```

Three characters keep their special meaning inside double quotes: `$` (expansion), `` ` `` (old-style command substitution), and `\` (escape). Everything else is literal.

---

## Single quotes `'...'`

Single quotes are **fully literal** — nothing inside is expanded or interpreted. Not even a backslash. Use them when you want the text exactly as typed.

```bash
echo '$name costs $5'       # $name costs $5   — no expansion at all
echo 'Use * to match all'   # Use * to match all
echo 'C:\Users\tmang'       # C:\Users\tmang   — backslashes stay literal
```

> You **cannot** put a single quote inside single quotes — not even with a backslash. To include one, close the quote, add an escaped quote, and reopen: `'it'\''s here'` → `it's here`.

---

## The backslash `\`

A backslash escapes the **single next character**, removing its special meaning. Use it for one-off characters when quoting the whole string would be awkward.

```bash
echo a\ b           # a b     — escaped space is literal
echo \$name         # $name   — literal dollar sign
echo "cost is \$5"  # cost is $5 — escape $ even inside double quotes
touch file\ name    # creates a file literally called "file name"
```

A backslash at the **end of a line** escapes the newline, letting a long command continue onto the next line:

```bash
cp /very/long/source/path \
   /very/long/destination/path
```

> Inside **single** quotes a backslash is just a backslash — `'\$'` is two characters, `\` and `$`.

---

## The inner-variable quirks

This is where people get caught out. Expansion depends entirely on the *outermost* quoting at that spot.

### 1. Quotes don't nest — they toggle

Adjacent quoted and unquoted pieces are glued into one word. A single `"..."` can switch expansion on and off mid-string by stepping out of the quotes:

```bash
name=world
echo "$name"'$name'       # world$name
#    └expands┘└─literal─┘
```

The first `$name` is in double quotes (expands → `world`); the second is in single quotes (literal → `$name`). No space between them, so it's one word.

### 2. `${name}` vs `$name` — where does the name end?

The shell greedily reads letters, digits, and `_` as part of the name. Braces draw an explicit boundary:

```bash
sz=big
echo "$szger"      # (empty) — looked for a variable "szger"
echo "${sz}ger"    # bigger  — braces end the name after "sz"
echo "$sz_ger"     # (empty) — underscore is a valid name char!
echo "${sz}_ger"   # big_ger
```

### 3. Quoting an expansion preserves its *inner* spaces and newlines

Compare — the value has doubled spaces and a trailing blank:

```bash
pad="a   b"
echo $pad          # a b        — unquoted: split and re-joined with one space
echo "$pad"        # a   b      — quoted: exact value preserved
```

### 4. `"$@"` is special — each argument stays whole

In a script, `"$@"` expands to each positional argument as its own quoted word (so filenames with spaces survive). Unquoted `$@`, or `"$*"`, is almost always a bug:

```bash
for f in "$@"; do echo "[$f]"; done   # one [...] per argument, spaces intact
```

### 5. Expansion happens *once*, left to right — not recursively

```bash
inner=hello
outer='$inner'
echo "$outer"      # $inner   — the value is literal "$inner"; it is NOT re-expanded
```

> To force a second round of evaluation you'd need `eval` — powerful, easy to misuse, and rarely the right answer. Prefer restructuring so one pass is enough.

---

## Quick decision guide

| You want... | Use |
|---|---|
| A variable's value, spaces preserved (the default) | `"$name"` |
| Text with a literal `$`, `*`, or backtick | `'single quotes'` |
| One awkward character made literal | `\` before it |
| A name immediately followed by more letters/digits | `${name}suffix` |
| All of a script's arguments, each kept whole | `"$@"` |

---

> See [Setting Variables in Linux](variables.md) for how to create the variables you're quoting here, and [Linux Wildcards](wildcards.md) for the `*`, `?`, and `[ ]` expansion that quoting switches off.
