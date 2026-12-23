# Code Bundler CLI

A .NET command-line tool that collects the source files of a project into a single file. It is useful for submitting, reviewing or sharing code without sending a whole folder.

## Features

- Filters files by one or more programming languages, or includes all of them
- Sorts files by name or by type
- Can add the source path above each file, the author name, and remove empty lines
- Creates a response file, so a long command can be reused
- Skips paths that contain `bin`, `debug`, `node_modules` or `.git`

## Tech stack

C#, .NET 7, System.CommandLine

## Installation

Requires the .NET 7 SDK.

```bash
git clone https://github.com/Tamar401/cli-command-line-.git
cd cli-command-line-
dotnet publish fib -c Release -o publish
```

Add the `publish` folder to your PATH to run `fib` from any directory.

## Usage

Run the command inside the folder you want to bundle:

```bash
fib bundle --language "C#,PYTHON" --output bundle.txt --note --sort type
```

| Option | Alias | Description |
|---|---|---|
| `--language` | `-l` | Required. Comma-separated languages, or `all` |
| `--output` | `-o` | Required. Output file name or full path |
| `--note` | `-n` | Add the source path above each file |
| `--sort` | `-s` | `name` (default) or `type` |
| `--remove-empty-lines` | `-r` | Remove empty lines |
| `--author` | `-a` | Add the author name at the top |

To build the command interactively and save it to `command.rsp`:

```bash
fib create-rsp
fib @command.rsp
```
