# Linux Wildcards (Globbing)

The shell expands these patterns into matching filenames *before* the command runs. They work with almost any command (`ls`, `cp`, `rm`, etc.), not just the lookup tools — so they belong to the shell itself, not to any single command.

| Pattern | Matches | Brief example |
|---|---|---|
| `*` | Any number of characters (including none). | `ls *.txt` → all `.txt` files |
| `?` | Exactly one character. | `ls file?.txt` → `file1.txt`, `fileA.txt` |
| `[abc]` | One character from the set. | `ls file[12].txt` → `file1.txt`, `file2.txt` |
| `[a-z]` | One character in the range. | `ls [a-c]*` → names starting a, b, or c |
| `[!abc]` | One character **not** in the set. | `ls file[!1].txt` → not `file1.txt` |
| `{a,b}` | Any of the comma-separated options (brace expansion). | `ls *.{jpg,png}` → `.jpg` and `.png` files |

> `*` is greedy and case-sensitive: `*.TXT` won't match `notes.txt`.
> Quote a pattern (`"*.txt"`) when you want the **command**, not the shell, to expand it — `find` needs this.
> `ls *` lists the **contents** of any matched directory (and only one level deep, not recursively). Use `ls -d */` to list the directories themselves.

---

## Simple examples

Say the current directory holds these files:

```text
notes.txt   notes.md   report1.txt   report2.txt   report10.txt   photo.jpg   photo.png
```

```bash
ls *.txt            # notes.txt report1.txt report2.txt report10.txt
ls report?.txt      # report1.txt report2.txt   (? is one char, so report10.txt is skipped)
ls report[12].txt   # report1.txt report2.txt
ls *.{jpg,png}      # photo.jpg photo.png
cp *.txt backup/    # copy every .txt file into the backup/ directory
rm report*.txt      # delete report1.txt, report2.txt, and report10.txt
```

> Tip: run the pattern with `ls` first to see exactly what it matches before using it with `rm` or `mv`.

---

> See [Module 4: Finding Files](commands/04-finding-files.md) for the `find`, `locate`, `which`, and `grep` commands you combine these patterns with.
