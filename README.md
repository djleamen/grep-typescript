[![progress-banner](https://backend.codecrafters.io/progress/grep/c342365c-9998-46ca-8528-0060084b7e94)](https://app.codecrafters.io/users/codecrafters-bot?r=2qF)

# grep-typescript

A version of `grep` with its own regular expression engine, written in TypeScript. It doesn't use
JavaScript's `RegExp` to match your pattern. It was built for the CodeCrafters
["Build Your Own grep"](https://app.codecrafters.io/courses/grep/overview) challenge.

![Backreferences, -o, searching several files, recursive search, and the exit code when nothing matches](docs/demo.png)

## Run it

You need [Bun](https://bun.sh/).

```sh
echo 'cat and cat' | ./your_program.sh -E '(\w+) and \1'
./your_program.sh -r --color=always -E '[ce]\w*r' dir/
```

| Option | What it does |
| --- | --- |
| `-E <pattern>` | The pattern to search for. Required |
| `-o` | Prints only the matching text, one match per line |
| `-r` | Searches folders recursively |
| `--color=always`, `--color=auto` | Highlights matches. `auto` does so only in a terminal |

It reads standard input when you don't name a file. The exit code is 0 if something matched and 1
if nothing did.

## Pattern syntax

| Syntax | Matches |
| --- | --- |
| `\d` `\w` `\s` `.` | A digit, a word character, whitespace, any character |
| `[abc]` `[^abc]` `[a-z]` | One character in, or not in, a set or range |
| `^` `$` | The start or end of the line |
| `*` `+` `?` | Zero or more, one or more, zero or one |
| `{n}` `{n,}` `{n,m}` | An exact count, a minimum, a range |
| `(a\|b)` | Either alternative |
| `(...)` with `\1` to `\9` | A group, and the same text again |

## How it works

```mermaid
flowchart LR
    main[main.ts] --> tokenizer[tokenizer.ts]
    tokenizer -->|tokens| matcher[matcher.ts]
    quantifiers[quantifiers.ts] --> matcher
    matcher --> output[output.ts]
```

- **Tokenizer:** splits the pattern into characters, classes and groups, each with its quantifier.
- **Matcher:** tries the tokens at each position in the line, and backtracks when a choice fails.
- **Output:** finds each match for `-o` and highlighting.

`fruits.txt`, `vegetables.txt` and `dir/` are sample files to search.
