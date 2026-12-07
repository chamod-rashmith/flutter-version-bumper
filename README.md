# 🚀 Flutter Version Bumper (FVB)

[![Pub Version](https://img.shields.io/pub/v/flutter_version_bumper.svg)](https://pub.dev/packages/flutter_version_bumper)
[![Dart CLI](https://img.shields.io/badge/Dart-CLI-0175C2.svg)](https://dart.dev)
[![Flutter](https://img.shields.io/badge/Flutter-All-02569B.svg)](https://flutter.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Maintenance](https://img.shields.io/badge/Maintenance-Discontinued-red.svg)](#)

> [!WARNING]
> **Project Maintenance Discontinued**
>
> This project is no longer actively maintained. No new features, bug fixes, or updates are planned, and issues/pull requests are no longer actively monitored.
>
> The existing releases remain available as-is under the MIT License. If you would like to continue development or customize it for your needs, you are welcome to fork this repository. Thank you to everyone who used and supported FVB!

**Flutter Version Bumper (FVB)** is a professional-grade command-line tool designed to automate the process of version management in Flutter and Dart projects. It eliminates the manual burden of editing `pubspec.yaml`, ensuring that your versioning follows **Semantic Versioning (SemVer)** principles while keeping build numbers consistent across every release.

---

## 🛠 Why FVB?

In a standard Flutter development workflow, updating versions manually is error-prone. Developers often forget to increment the build number or accidentally break the YAML structure. **FVB** solves this by:

- **Automating Build Numbers**: Every time you bump a version part (`major`, `minor`, or `patch`), the build number (the number after the `+`) is automatically incremented.
- **Transactional Release & Rollback**: Automatic failure resilience. If network drops during `git push` or Git hooks reject a commit, FVB restores your files cleanly. Undo local bumps anytime with `fvb rollback`.
- **Automating Changelogs**: Automatically appends clean release note headers to `CHANGELOG.md`.
- **Project Configuration Files**: Save team defaults in `.fvb.yaml` or `pubspec.yaml` to avoid repeating long CLI flags.
- **Git Hooks Automation**: Install pre-commit/pre-push hooks to enforce valid versioning workflows.
- **Cross-Platform Compatibility**: Built with Dart, running natively on macOS, Windows, and Linux.

---

## 📋 Prerequisites

Before installing, ensure you have the following requirements:
- **Dart SDK**: `^3.0.0` or higher.
- **Flutter** (Optional, but recommended for mobile development).

---

## 🚀 Installation

Install the tool globally using Dart's package manager to make the `fvb` command available everywhere on your machine.

### **Method 1: From pub.dev (Recommended)**
```bash
dart pub global activate flutter_version_bumper
```

### **Method 2: From GitHub (Bleeding Edge)**
```bash
dart pub global activate --source git https://github.com/chamod-rashmith/flutter-version-bumper
```

### **Method 3: Locally (For Development)**
If you've cloned the repository, run this from the root folder:
```bash
dart pub global activate --source path .
```

---

## ⚡ Usage Guide

Navigate to the root of your Flutter project (where `pubspec.yaml` is located) or specify the path explicitly.

### **1. Basic Bumping**
By default, running `fvb` without arguments increments the **patch** version.

| Command | Before | After | Action |
| :--- | :--- | :--- | :--- |
| `fvb` | `1.0.0+1` | `1.0.1+2` | Patch increment (default) |
| `fvb -b minor` | `1.0.1+2` | `1.1.0+3` | Minor increment |
| `fvb -b major` | `1.1.0+3` | `2.0.0+4` | Major increment |
| `fvb -b build` | `2.0.0+4` | `2.0.0+5` | Only build number increment |
| `fvb -b minor -k` | `1.0.0+1` | `1.1.0+1` | Minor without build increment |
| `fvb --no-build` | `1.0.0+1` | `1.0.1` | Patch with build segment removed |

---

### **2. Features & Customizations**

#### 📝 Automated `CHANGELOG.md` Updates
Automatically append release notes to `CHANGELOG.md`:
```bash
# Append release notes to default CHANGELOG.md:
fvb -c --changelog-msg "Fixed login authentication bug"

# Update a custom CHANGELOG.md path:
fvb -c --changelog-path docs/CHANGELOG.md --changelog-msg "Fixed login authentication bug"
```

#### ⚙️ Config File Support (`.fvb.yaml` / `pubspec.yaml`)
Save team-wide default configurations in `.fvb.yaml` or inside your `pubspec.yaml` under `fvb:`:
```yaml
# .fvb.yaml
fvb:
  git: true
  git_tag: true
  git_push: true
  tag_prefix: "v"
  commit_msg: "chore(release): bump version to {version}"
  changelog: true
  changelog_path: "CHANGELOG.md"
  rollback_on_failure: true
```
Now, simply running `fvb` will automatically commit, tag, update changelogs, and push!

#### 🪝 Git Hooks Integration
Install executable Git hooks to validate pubspec version updates before every commit or push. Any existing hook is safely backed up to `<hook>.fvb-backup`:
```bash
# Install pre-commit hook (or pre-push)
fvb --install-hook pre-commit
fvb --install-hook pre-push
```
To remove installed hooks and restore the developer's original pre-existing hook:
```bash
fvb --remove-hook pre-commit
```

#### 🤖 AI Agent Skill Integration
Automatically install the official FVB Agent `SKILL.md` for AI Coding Agents (Antigravity, Gemini, Cursor, Windsurf, Claude Code):
```bash
# Install to local project (.agents/skills/ & .skills/)
fvb --install-skill

# Install globally (~/.agents/skills/ & ~/.gemini/config/skills/)
fvb --install-skill --global

# Remove installed skill
fvb --remove-skill
```

#### 🔄 Transactional Safety & Rollback Engine
FVB includes a built-in transaction manager that ensures release operations are strictly atomic:
- **Automatic Rollback on Failure** (`--rollback-on-failure`): Enabled by default. If a release fails midway (e.g., pre-commit hooks reject changes, network timeout during `git push`, or invalid Git tags), FVB automatically reverts changes to `pubspec.yaml` and `CHANGELOG.md` in reverse order and cleans up created commits/tags.
- **Disable Rollback**: Pass `--no-rollback` (or set `rollback_on_failure: false` in `.fvb.yaml`) if you want to keep modified files on disk even if Git operations fail.
- **Manual Rollback** (`fvb rollback`): Undo the most recent local version bump transaction before pushing to remote:
  ```bash
  fvb rollback
  # or
  fvb --rollback
  ```

#### 🎮 Interactive Mode
Run FVB in step-by-step interactive mode:
```bash
fvb -i
```

##### 📦 Full SemVer & Pre-releases
FVB supports pre-release suffixes (e.g., `-beta.1`, `-rc.3`) and build metadata:
- **Start or Bump Pre-release**: `fvb --pre beta` starts or increments a `beta` prerelease track (e.g. `1.0.0` -> `1.0.1-beta.1+2` -> `1.0.1-beta.2+3`).
- **Transition Pre-release Labels**: `fvb --pre rc` transitions the prerelease track (e.g. `1.0.1-beta.2+3` -> `1.0.1-rc.1+4`).
- **Release / Promote to Stable**: `fvb --release` (or `fvb --promote`) graduates a pre-release version to a stable release by removing the pre-release identifier and incrementing the build number (e.g., `1.2.0-beta.1+2` -> `1.2.0+3`).

#### 🔢 Build Number Controls
- **Keep Build Number**: `fvb --keep-build` (or `-k`) keeps the build number unchanged.
- **Explicit Build Number**: `fvb -n 42` overrides the build number to `42`.
- **Remove Build Number**: `fvb --no-build` strips the build number entirely (e.g., `1.0.0`).
- *(Note: `--keep-build` and `-n/--build-number` are mutually exclusive).*

#### 🐙 Git Automation
- **Commit changes**: `fvb -g` (automatically stages and commits the `pubspec.yaml` update).
- **Commit and tag**: `fvb -g -t` (creates a Git tag for the new version).
- **Commit, tag, and push**: `fvb -g -t --git-push` (stages, commits, tags, and pushes changes to the remote origin tracking branch).
- **Git Safety Guard**: By default, FVB aborts Git operations if uncommitted changes exist in the working directory. Pass `--allow-dirty` (or set `allow_dirty: true` in `.fvb.yaml`) to bypass this safety guard.
- **Customize commit message**: `fvb -g -m "chore(release): bump version to {version}"`
- **Customize tag prefix**: `fvb -t --tag-prefix "release-"`

#### 🧪 Dry-Run Simulation
- Simulate the bump to preview outputs and git commands without modifying any files: `fvb -d`

#### 📂 Custom Paths & Monorepos
- Bump version for a specific sub-package or directory: `fvb --path packages/my_feature_app`

#### 🤖 Quiet & JSON (CI/CD Pipelines)
- Output raw JSON details: `fvb --json`
- Suppress normal CLI output: `fvb -q`
- Diagnostic logs and errors are strictly routed to `stderr`, keeping `stdout` pure and stream-safe for automated parsing tools (e.g. `jq`).

#### 💻 Programmatic Dart API Usage
FVB can be imported directly into other Dart tools, scripts, or build utilities without spawning OS subprocesses:
```dart
import 'package:flutter_version_bumper/flutter_version_bumper.dart';

void main() {
  // Execute FVB commands in-memory and inspect standard POSIX exit codes:
  final exitCode = bumpVersion(['--bump', 'minor', '--changelog', '--dry-run']);
  if (exitCode == ExitCode.success.code) {
    print('Version bump simulation succeeded!');
  }

  // Parse and manipulate Semantic Versions directly with Dart 3 pattern matching:
  final version = PubspecVersion.parse('1.2.0-beta.1+42');
  final nextStable = version.promote(incrementBuild: true, removeBuild: false);
  print(nextStable); // 1.2.0+43
}
```

---

## 🛠 Advanced Options

Use the `--help` flag anytime to see the full options:
```bash
fvb --help
```

- `-b, --bump`: Specifies which SemVer part to increment: `major`, `minor`, `patch` (default), or `build`.
- `-s, --set`: Explicitly sets the full version string (e.g., `2.0.0-beta.1+3`).
- `-n, --build-number`: Explicitly sets the build number segment.
- `-k, --keep-build`: Keeps the current build number instead of auto-incrementing.
- `--no-build`: Completely removes the build number segment.
- `-g, --git`: Automatically commits the `pubspec.yaml` change.
- `-t, --git-tag`: Automatically creates a Git tag for the new version.
- `--git-push`: Automatically pushes committed changes and tags to the remote origin tracking branch.
- `--allow-dirty`: Allows Git operations even if there are uncommitted changes in the working tree.
- `-m, --commit-msg`: Commit message template (uses `{version}` as placeholder).
- `--tag-prefix`: Custom Git tag prefix (defaults to `v`).
- `--pre`: Specify pre-release label and transition to/increment prerelease track (e.g. beta, rc).
- `--release`: Promote a pre-release version to a stable release by removing the pre-release identifier (alias: `--promote`).
- `-c, --changelog`: Automatically updates `CHANGELOG.md` with a new release header.
- `--changelog-path`: Custom path to `CHANGELOG.md` file or directory.
- `--changelog-msg`: Custom message/note for the `CHANGELOG.md` entry.
- `--config-path`: Custom configuration YAML file path (`.fvb.yaml`).
- `--install-hook`: Install an executable Git hook (`pre-commit` or `pre-push`).
- `--remove-hook`: Remove an installed Git hook and restore any original backed-up hook (`.fvb-backup`).
- `--install-skill`: Install AI Agent `SKILL.md` into local project or global directory.
- `--remove-skill`: Remove installed AI Agent `SKILL.md` from project or global directory.
- `--global`: Target global home agent skills directory when installing/removing skill.
- `-d, --dry-run`: Simulates version bumps and prints the outcomes.
- `-p, --path`: Path to the custom `pubspec.yaml` directory or file.
- `-i, --interactive`: Launches a step-by-step interactive CLI interface.
- `-q, --quiet`: Mutes console print statements.
- `--json`: Formats output as a structured JSON string.
- `--rollback`: Rolls back the most recent local version bump transaction.
- `--[no-]rollback-on-failure`: Automatically roll back all changes if any stage of the release fails (default: on).
- `--no-rollback`: Disables automatic rollback on failure.
- `--version`: Prints the current FVB tool version.
- `-h, --help`: Displays the help menu.

---

## 🤖 CI/CD Integration

FVB is perfect for automated builds. You can fully automate version bumping, committing, tagging, and pushing within your CI/CD pipelines in a single command. Here is a **GitHub Action** example:

```yaml
jobs:
  bump-version:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
        with:
          token: ${{ secrets.PAT_TOKEN }} # Needed to push back to repository

      - uses: dart-lang/setup-dart@v1

      - name: Install FVB
        run: dart pub global activate flutter_version_bumper

      - name: Setup Git User
        run: |
          git config --local user.email "action@github.com"
          git config --local user.name "GitHub Action"

      - name: Bump, Tag, Update Changelog and Push
        run: fvb -g -t -c --git-push # Automates the entire release pipeline
```

---

## 🔧 Troubleshooting

| Issue | Solution |
| :--- | :--- |
| `pubspec.yaml not found` | Ensure you're in the **root directory** of your Flutter project. |
| `Could not parse version` | Ensure your `pubspec.yaml` has `version: X.Y.Z` or `version: X.Y.Z+W`. |
| `fvb command not found` | Add `$HOME/.pub-cache/bin` (macOS/Linux) or `%LOCALAPPDATA%\Pub\Cache\bin` (Windows) to your PATH. |

---

## 🏗 Project Structure

This project follows a clean modular architecture:
```
lib/
├── flutter_version_bumper.dart    # Main library export coordinator
└── src/
    ├── changelog/                 # Changelog updater module
    ├── cli/                       # ArgParser & Interactive runner
    ├── config/                    # YAML configuration parser (.fvb.yaml / pubspec.yaml)
    ├── git/                       # Git automation & Git hooks installer
    ├── models/                    # PubspecVersion SemVer model
    ├── skill/                     # AI Agent skill manager
    ├── transaction/               # Atomic transaction manager & rollback engine
    └── utils/                     # Logger & File utility helpers
```

---

## 🗺️ Roadmap

> **Note:** Maintenance of this project has been discontinued. The historical roadmap in [ROADMAP.md](ROADMAP.md) is kept for reference only, and no further milestones are planned.

---

## 🤝 Contributing

This project is no longer actively maintained, so issues and pull requests are not being actively reviewed. However, the codebase is licensed under the MIT License — feel free to fork the repository and continue development independently. See [CONTRIBUTING.md](CONTRIBUTING.md) if you'd like reference notes on the project setup.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

Created with ❤️ by [Chamod Rashmith](https://github.com/chamod-rashmith)
