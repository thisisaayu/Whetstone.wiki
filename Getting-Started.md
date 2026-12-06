# Getting Started

This guide will help you install Whetstone and start your first practice session.

## Requirements

Before installing Whetstone, make sure you have:

- Python 3.10 or newer.
- Git.
- A POSIX-compatible shell, such as Bash on Linux or macOS.

## Installation

Clone the repository:

```bash
git clone https://github.com/thisisaayu/Whetstone.git
```

Navigate into the project directory:

```bash
cd Whetstone
```

Run the installation script:

```bash
./scripts/install.sh
```

The installer creates a command link to your local Whetstone installation. By default, this link is placed in `~/.local/bin`.

Make sure the installation directory is included in your `PATH`.

## Starting Whetstone

Whetstone accepts both individual Python files and project directories.

To start a session using a Python file:

```bash
whetstone path/to/file.py
```

To select a Python file from a project directory:

```bash
whetstone path/to/project
```

Whetstone will use the selected source code to generate practice drills.

## Configuring a Practice Session

By default, a practice session consists of five rounds.

You can change the number of rounds using the `--rounds` argument.

For example, to start a session with ten rounds:

```bash
whetstone path/to/file.py --rounds 10
```

## What's Next?

Now that Whetstone is installed, you can explore its functionality in more detail:

- [[CLI Guide](https://github.com/thisisaayu/Whetstone/blob/main/docs/cli.md)](https://github.com/thisisaayu/Whetstone/blob/main/docs/cli.md) — Commands and available options.
- [[App Guide](https://github.com/thisisaayu/Whetstone/blob/main/docs/app.md)](https://github.com/thisisaayu/Whetstone/blob/main/docs/app.md) — How Whetstone's drills work and what is planned.
- [[Installation Guide](https://github.com/thisisaayu/Whetstone/blob/main/docs/install.md)](https://github.com/thisisaayu/Whetstone/blob/main/docs/install.md) — Installation, updates, and removal.

You can also visit the [[Whetstone repository](https://github.com/thisisaayu/Whetstone)](https://github.com/thisisaayu/Whetstone) to explore the source code.