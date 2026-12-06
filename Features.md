# Features

Whetstone turns existing Python code into short practice drills. Each round introduces a small, controlled change and asks you to identify and repair it.

## Practice Sessions

A session consists of multiple rounds. By default, Whetstone runs five rounds, but you can change the number using `--rounds`.

You can provide either a single Python file or a project directory. When given a directory, Whetstone searches for Python files and lets you select one to practice with.

Each target line is used at most once per session.

## Context-Aware Drill Generation

Whetstone parses Python source code and looks for supported comparisons and boolean values inside conditions.

It can introduce changes such as:

| Original | Changed |
| -------- | ------- |
| `==`     | `!=`    |
| `!=`     | `==`    |
| `<`      | `>=`    |
| `<=`     | `>`     |
| `>`      | `<=`    |
| `>=`     | `<`     |
| `True`   | `False` |
| `False`  | `True`  |

Changes are limited to supported contexts. Strings, comments, and comparisons outside those contexts are left untouched.

Whetstone works with a copy of the source rather than modifying your original files.

## Fix Submission

After identifying the line you believe was changed, Whetstone asks you to submit a corrected version.

You can also skip the repair and move on to the result.

Whetstone then displays the original and modified lines so you can compare them.

## Grading

Whetstone currently supports two ways to evaluate a submitted repair.

**Line-based grading**

Without a test command, Whetstone compares your submitted correction against the original line. This checks whether your repair matches the source.

**Test-based grading**

You can provide your own test command using `--test-command`. Whetstone creates a temporary copy of the project, applies your repair there, and runs the command against that copy.

This allows you to use your project's existing tests to check whether the repair works.

Test commands execute with your current user's permissions. The temporary copy protects the original project from Whetstone's modifications, but it is not a security sandbox.

## Practice History

Whetstone can keep a local record of your practice sessions.

After each round, it records information such as:

- The date and time taken.
- The file used for the round.
- Whether you identified the changed line.
- Whether you submitted a successful repair.
- The type of change introduced.

You can review recent rounds and see your catches and misses grouped by change type using:

```sh
whetstone history
```

History can be disabled for a session with `--no-history`.

Whetstone stores its history locally and does not save your source code.

## Current Limitations

Whetstone is still in early development. The current release has a few limitations:

- Python is the only supported language.
- Only supported comparisons and boolean values inside conditions can be modified.
- A file needs eligible targets to be included in a practice session.
- Test-based grading requires you to provide your own test command.
- Line-based grading checks the submitted line against the original; it does not independently establish that the entire program behaves correctly.
- The application currently uses a command-line interface.

These limitations reflect the current Alpha-0.2 implementation, not necessarily the direction of future releases.