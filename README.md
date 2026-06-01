# Device Storage Cleanup Skill

A Codex skill for safely auditing and cleaning local device storage, with a macOS-first workflow.

This skill is designed for storage cleanup sessions where the goal is not merely to delete files, but to make careful decisions: measure first, classify risk, clean only high-confidence targets, and verify the result after every destructive step.

## Why This Exists

Most storage cleanup advice jumps too quickly to broad cache deletion. That can reclaim space, but it can also remove useful app state, cloud placeholders, game saves, browser sessions, or development runtimes without understanding what is actually consuming storage.

This skill captures a safer workflow:

- Run a read-only storage audit first.
- Identify the actual large directories and files.
- Classify cleanup targets by risk.
- Prefer high-impact, high-confidence removals.
- Avoid user data unless explicitly requested.
- Verify disk space and residual files after cleanup.

## What It Covers

- Read-only disk triage with `df`, `du`, and `find`
- macOS storage hotspots:
  - `~/Library/Application Support`
  - `~/Library/Caches`
  - `~/Library/Containers`
  - `~/Library/Group Containers`
  - `/Applications`
  - `/Library/Developer`
- App uninstall cleanup patterns
- Cache and updater cleanup patterns
- Oversized log detection
- Browser, Electron app, Steam, Xcode, and simulator storage triage
- Post-cleanup verification
- User-facing cleanup summaries

## Safety Principles

The skill follows a conservative cleanup model:

1. **Measure before deleting.**
2. **Treat user documents as protected unless explicitly requested.**
3. **Do not manually delete system directories.**
4. **Prefer app-native uninstall flows for app-managed content such as Steam games.**
5. **Delete narrowly scoped paths only.**
6. **Verify every cleanup action.**

This is especially important on macOS, where many folders under `~/Library` are privacy-protected and where cloud-synced placeholder files may not represent local disk usage.

## Installation

Copy this folder into your Codex skills directory:

```sh
mkdir -p ~/.codex/skills/device-storage-cleanup
cp SKILL.md ~/.codex/skills/device-storage-cleanup/SKILL.md
```

After installation, ask Codex for storage cleanup help, for example:

```text
Please do a read-only storage audit of my Mac and recommend what to clean.
```

or:

```text
Help me safely uninstall this app and remove its caches and support files.
```

## Example Workflow

A typical cleanup session looks like this:

1. Check overall disk usage.
2. Measure top-level user directories and common macOS storage hotspots.
3. Drill into the largest folders.
4. Classify candidates as low, medium, or high risk.
5. Ask for or confirm cleanup targets.
6. Delete only explicit, high-confidence paths.
7. Verify that paths are gone and disk space improved.
8. Summarize remaining opportunities.

## What This Skill Avoids

This skill intentionally avoids:

- Blanket deletion of all caches
- Manual deletion of unknown `~/Library` folders
- Deleting cloud-synced files without warning
- Touching keychains, mail, messages, photos, or notes without explicit user direction
- Treating macOS privacy errors as cleanup failures
- Using destructive broad shell patterns

## Origin

This skill was extracted from a real storage cleanup session where the most valuable wins came from:

- a large Android emulator virtual disk
- an oversized application log
- app-specific update caches
- game and simulator storage
- careful residual file verification

The resulting pattern is general: clean storage like an audit, not like a purge.

