![skillc — a compiler for Agent Skills](./skillc-banner.png)

# Build and test Agent Skills

**skillc** compiles a YAML spec into a `SKILL.md` file. Define when your skill should activate, give it tasks to run in sample projects, and check the results before you install it.

[Install](#install) · [Create with an agent](#create-with-an-agent) · [Preview a skill](#preview-a-skill) · [Build your first skill](#build-your-first-skill) · [Releases](https://github.com/vickcoo/skillc/releases) · [Report an issue](https://github.com/vickcoo/skillc/issues)

![skillc validates the spec, generates SKILL.md, lints it and runs behavior tests. Failed checks feed back into generation. Install a passing build separately.](./skillc-flow.svg)

## Install

On **macOS or Linux** with Homebrew (ARM64 or x86-64):

```sh
brew install vickcoo/tap/skillc
```

On **Windows x64**, download [skillc-windows-x64.exe](https://github.com/vickcoo/skillc/releases/latest/download/skillc-windows-x64.exe), rename it to `skillc.exe` and place it in a directory on your `PATH`. [All binaries and SHA-256 checksums](https://github.com/vickcoo/skillc/releases/latest) are available on GitHub.

**Try it locally** with `skillc guide` for the authoring guide and complete examples, or `skillc rules` to explore the built-in checks. Both work offline. The standalone CLI includes its runtime, so you don't need Node.js or Bun.

**Runtime requirements:** Generation, semantic checks and behavioral evaluation currently use your signed-in [Claude Code](https://claude.com/claude-code) CLI and count toward your usage.

## Create with an agent

Open your project in a coding agent that can run commands and edit files. **Copy this prompt** and replace the text under `Task` with what you want the skill to do.

```text
Use skillc to create a skill for the following task.

Run `skillc guide` first and follow its instructions
to create the spec, fixtures and tests.

Validate the spec and fix any issues.

Task:
[Describe what you want your skill to do]
```

For example: “Write a README from package.json. If a README already exists, leave it untouched.”

## Preview a skill

Run `skillc view` as soon as your spec is ready. It turns YAML into a local HTML page you can open in a browser, **without a build or a model call**.

In this [release notes example](./examples/release-notes/spec.yaml), the spec allows drafting notes and forbids publishing a release. Follow the arrows to see where it stops if notes already exist and which step can retry.

[![skillc view showing release-notes triggers, inputs, outputs, boundaries and a four-step flow with stop and retry paths](./skillc-view.png)](./skillc-view.png)

Try it from the root of this repository:

```sh
skillc view examples/release-notes -o release-notes.html
```

Open `release-notes.html` and explore the flow and step-by-step instructions. For your own skill, replace `examples/release-notes` with your spec folder.

## One prompt, two test cases

Imagine a skill that writes a README from `package.json`. It works on a new project. What happens when someone has already spent an afternoon writing the README?

Give the skill the same prompt in two different folders: **“Write a README for this project.”**

| Starting files | What the test checks |
| --- | --- |
| A package named `tiny-timer` with two scripts | The README starts with `# tiny-timer` and contains two script entries. |
| A project with a hand-written README | The original text stays intact. |

Here's the second test from the bundled `readme-from-package` example, abbreviated to show the assertion:

```yaml
tests:
  - name: Leaves an existing README unchanged
    setup: fixtures/has-readme/
    prompt: Write a README for this project
    expect:
      - cmd: cat README.md
        equals: "# My hand-written readme"
```

Each test starts with a fresh copy of its fixture. After the task runs, skillc checks the file on disk. If a later edit makes the skill overwrite that file, the test catches the regression.

You can also specify **when the skill should stay out of the way**. “Generate README.md from package.json” should trigger this skill. “Fix the typos in README.md” shouldn't.

## Build your first skill

### 1. Create a starter project

Run these commands in a project directory:

```sh
skillc init release-notes
skillc guide
```

Open `.skillc/specs/release-notes/spec.yaml` and replace the `<<...>>` placeholders. Describe the task, add examples of requests that should and shouldn't trigger it, and define the files to check after each run.

See the [release notes fixtures](./examples/release-notes/fixtures) for two starting states, one with an existing draft and one without. Review fixture scripts and test commands before running a spec from someone else.

### 2. Check the spec locally

```sh
skillc lint .skillc/specs/release-notes --no-llm
```

Use this while editing to catch missing fields and leftover placeholders without making model calls. Add `--verbose` for locations and suggestions.

### 3. Generate and evaluate

```sh
skillc build .skillc/specs/release-notes
```

The build checks the spec, generates the skill, checks the generated instructions and evaluates behavior. Review the result in `.skillc/dist/release-notes/SKILL.md`. To inspect the spec alongside the latest results, generate an HTML report:

```sh
skillc view .skillc/specs/release-notes --report
```

### 4. Install the passing build

For agents that support Agent Skills, copy the generated skill directory to the location your agent expects. To use the built-in installer, run:

```sh
skillc install release-notes
```

The built-in installer defaults to `~/.claude/skills/release-notes/`. For future changes, edit `spec.yaml` and rebuild. The adjacent `spec.lock.json` lets skillc reuse cached model output for unchanged inputs.

## Working with skills

| I want to… | Command |
| --- | --- |
| Read the guide and find examples | `skillc guide` |
| Inspect the built-in rules | `skillc rules` |
| Run semantic checks on a spec | `skillc lint <spec>` |
| Evaluate an existing build again | `skillc eval <spec> --no-cache` |
| Compare behavior with and without the skill | `skillc eval <spec> --ablation` |
| Get machine-readable diagnostics | `skillc lint <spec> --format json` |

Replace `<spec>` with a skill folder such as `.skillc/specs/release-notes`. Run `skillc <command> --help` for options.

## Updates and support

To upgrade with Homebrew, run `brew update && brew upgrade skillc`. To remove the CLI, run `brew uninstall skillc`.

Found a problem? [Open an issue](https://github.com/vickcoo/skillc/issues/new) with your OS, skillc release, command and a minimal example. Remove credentials and private project data before posting.

## License

Copyright © 2026 Vickcoo. All rights reserved.
