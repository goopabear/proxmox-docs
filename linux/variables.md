# Setting Variables in Linux

A variable is a name that holds a value for the shell to reuse. Like [wildcards](wildcards.md), variables belong to the **shell**, not to any single command — the shell expands them *before* the command runs.

| Action | Syntax | Brief example |
|---|---|---|
| Set a variable | `name=value` | `greeting=hello` |
| Read a variable | `$name` or `${name}` | `echo "$greeting"` → `hello` |
| Export to child processes | `export name=value` | `export PATH=...` |
| Unset a variable | `unset name` | `unset greeting` |
| Command substitution | `name=$(command)` | `now=$(date)` |
| Arithmetic | `name=$(( expr ))` | `n=$(( 2 + 3 ))` → `5` |

> **No spaces around `=`.** `name=value` is an assignment; `name = value` tries to *run* the command `name` with the arguments `=` and `value`, which almost always fails.

---

## Setting and reading

```bash
greeting=hello          # assign (no spaces!)
echo $greeting          # hello
echo ${greeting}        # hello  — braces are optional here
echo "${greeting}world" # helloworld — braces mark where the name ends
```

Without braces the shell has to guess where the name stops. `$greetingworld` looks for a variable called `greetingworld` (undefined → empty), so use `${greeting}world` when text follows the name directly.

> An **undefined** variable expands to an empty string, not an error. `echo "[$typo]"` prints `[]`.

---

## Shell variables vs. environment variables

A plain assignment creates a variable only the **current shell** can see. `export` promotes it to an **environment variable**, which is then copied to every child process (scripts, programs you launch).

```bash
name=marcus             # shell variable — this shell only
export name             # now exported to child processes
export editor=nano      # set and export in one step
```

| Command | What it shows |
|---|---|
| `set` | All shell variables (plus functions). |
| `env` or `printenv` | Only the **exported** environment variables. |
| `printenv name` | The value of a single environment variable. |

> A child process never sees a non-exported variable, and it can never change the parent's copy — each process gets its own. That's why `cd` inside a script doesn't move *your* shell.

Common environment variables you'll meet: `PATH` (where commands are searched for), `HOME`, `USER`, `SHELL`, `PWD`, `EDITOR`, `LANG`.

---

## Command substitution

Capture a command's output into a variable (or into another command) with `$(...)`:

```bash
today=$(date +%F)       # today=2026-12-15
files=$(ls | wc -l)     # count files in the current directory
echo "Backup for $today"
```

> Prefer `$(...)` over the older backtick form `` `...` ``. They do the same job, but `$(...)` nests cleanly and is far easier to read: `$(dirname "$(which bash)")`.

---

## Arithmetic

```bash
count=5
count=$(( count + 1 ))  # 6  — note: no $ needed on names inside $(( ))
echo $(( 10 / 3 ))      # 3  — integer only; the shell truncates
```

> The shell does **integer** math only. For decimals use a tool like `bc`: `echo "10 / 3" | bc -l`.

---

## Default and fallback values

`${name:-default}` expands to `default` when `name` is unset or empty, without changing `name`. `${name:=default}` also **assigns** the default.

```bash
echo "Hello, ${USER:-guest}"   # uses "guest" if USER is empty
: "${LOG_DIR:=/var/log}"       # set LOG_DIR to /var/log if not already set
```

| Form | Meaning |
|---|---|
| `${name:-word}` | Use `word` if `name` is unset/empty (leaves `name` unchanged). |
| `${name:=word}` | Use `word` **and** assign it to `name`. |
| `${name:?msg}` | Error out with `msg` if `name` is unset/empty (good for required vars). |
| `${#name}` | The **length** of the value, e.g. `${#greeting}` → `5`. |

---

## Making a variable permanent

Variables set at the prompt vanish when the shell closes (just like [aliases](commands/01-basic-commands.md#16-alias)). To keep one, add the `export` line to a startup file:

| File | When it loads |
|---|---|
| `~/.bashrc` | Every new interactive (non-login) shell — the usual place. |
| `~/.profile` / `~/.bash_profile` | Login shells (SSH sessions, console login). |
| `/etc/environment` | System-wide, for **all** users (plain `name=value`, no `export`). |

```bash
echo 'export EDITOR=nano' >> ~/.bashrc
source ~/.bashrc        # reload without opening a new shell
```

> Edit `~/.bashrc`, then run `source ~/.bashrc` (or open a new terminal) to pick up the change.

---

> **Careful with quoting.** Whether `$name` expands at all — and whether its value keeps its spaces — depends on the quotes around it. See [Quoting, Escaping, and Variable Expansion](quoting.md) for the full story on `"..."`, `'...'`, and `\`.
