# CLI Reference

Whetstone is operated through the command line. This page documents its available commands and arguments.

## Usage

```sh
whetstone [path] [options]
```

The path argument accepts a Python file or a project directory.

If no path is provided, Whetstone displays its help information.

## Commands

### Start a practice session

```sh
whetstone path/to/file.py
```

Start a session using a specific Python file.

```sh
whetstone path/to/project
```

Start a session using a project directory. Whetstone searches for Python files and lets you select one.

### View practice history

```sh
whetstone history
```

Displays your recent practice rounds, total caught changes, and results grouped by change type.

### Display help

```sh
whetstone --help
```

Displays available arguments and usage information.

### Display version

```sh
whetstone --version
```

Displays the installed Whetstone version.

## Arguments

| Argument | Description |
| --- | --- |
| `path` | Python file or project directory to practice with |
| `--rounds N` | Number of practice rounds to run. Defaults to 5 |
| `--no-history` | Prevents the session results from being saved |
| `--test-command COMMAND` | Runs a user-provided test command against a temporary project copy |
| `--help` | Displays help information |
| `--version` | Displays the current version |

`--rounds` must be a positive whole number.

## Examples

### Change the number of rounds

```sh
whetstone path/to/project --rounds 10
```

Runs up to ten practice rounds.

### Use a custom test command

```sh
whetstone path/to/project --test-command "python -m pytest"
```

Runs the specified test command against a temporary copy of the project when grading a submitted repair.

The command must be available in your current environment. Whetstone stops waiting for the test command after 60 seconds.

### Disable history

```sh
whetstone path/to/file.py --no-history
```

Runs a session without saving its results.

### Combine arguments

```sh
whetstone path/to/project --rounds 10 --no-history
```

Arguments can be combined when needed.

## Input During a Session

Whetstone accepts the following input during practice:

| Input | Action |
| --- | --- |
| A line number | Identifies the line you believe contains the change |
| `q` | Leaves the current round |
| Enter | Skips submitting a correction |

After identifying a line, Whetstone asks you to enter the corrected line. You can press Enter to skip the repair.

## History Storage

Whetstone stores practice history locally in an SQLite database.

The default location is:

```text
~/.local/share/whetstone/history.sqlite3
```

If `XDG_DATA_HOME` is set, Whetstone uses:

```text
$XDG_DATA_HOME/whetstone/history.sqlite3
```

History contains practice results and metadata, not your source code.

## Notes

- Whetstone currently supports Python files only.
- The default session contains five rounds.
- Whetstone uses each eligible target line at most once per session.
- If fewer eligible lines are available than requested, Whetstone runs the available rounds instead.
- Test-based grading is optional and requires a user-provided command.
- Test commands run with the current user's permissions. Temporary project copies are not security sandboxes.