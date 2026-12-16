# skillc

A compiler for Claude Code skills.

Turn a YAML specification into a validated,
tested, and installable SKILL.md.

## Features

- YAML-based skill specifications
- Static and semantic linting
- AI-powered skill generation
- Behavioral evaluation
- Reproducible builds

## Install with Homebrew

On macOS or Linux (ARM64 or x86-64), run:

```sh
brew install vickcoo/tap/skillc
```

Run `skillc --help` to see commands or `skillc guide` to start writing a spec.
AI features require a signed-in [Claude Code](https://claude.com/claude-code) CLI.

To upgrade, run `brew update && brew upgrade skillc`.
To uninstall, run `brew uninstall skillc`.

## Windows

Download `skillc-windows-x64.exe` from the [latest release](https://github.com/vickcoo/skillc/releases/latest).

## License

Copyright © 2026 Vickcoo. All rights reserved.
