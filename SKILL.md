---
name: device-storage-cleanup
description: Use when helping a user audit, explain, plan, or execute storage cleanup on a local device, especially macOS. Includes safe read-only disk triage, app/cache classification, deletion guardrails, post-cleanup verification, and user-facing cleanup strategy.
metadata:
  short-description: Safely audit and clean device storage
---

# Device Storage Cleanup

## Core posture

Treat storage cleanup as a staged risk-management task:

1. Measure before acting.
2. Prefer high-confidence, high-impact targets.
3. Separate app data, caches, logs, installers, user documents, and system-managed storage.
4. Delete only paths that are explicitly requested or confidently associated with a target app.
5. Verify after every destructive step.

Never start with broad deletion. Never delete user documents, photos, project files, app libraries, keychains, mail, messages, cloud folders, or system directories unless the user explicitly asks and the path is unambiguous.

## Workflow

### 1. Establish scope

Confirm what the user wants:

- **Read-only audit**: inspect and recommend only.
- **Targeted cleanup**: remove named apps, caches, files, logs, or directories.
- **Full cleanup session**: audit, propose priorities, clean approved targets, then re-audit.

On macOS, expect privacy-protected directories to report `Operation not permitted`. Mention this plainly; do not treat it as failure.

### 2. Read-only baseline

Start with safe measurements. On macOS, useful commands include:

```sh
df -h
du -sh "$HOME"/* "$HOME"/.[!.]*
du -sh "$HOME/Library/Caches" "$HOME/Library/Application Support" "$HOME/Library/Containers" "$HOME/Library/Group Containers" "$HOME/Library/Developer" "$HOME/Downloads" "$HOME/Desktop" "$HOME/Documents" "$HOME/Movies" "$HOME/Pictures" /Applications /Library/Developer /opt/homebrew /usr/local
```

For large files:

```sh
find "$HOME" -type f -size +1G -print
```

If a command scans too broadly or hangs, narrow the path rather than escalating risk.

### 3. Classify findings

Group results by cleanup risk:

- **Low risk, high confidence**: app update caches, crash logs, oversized log files, obvious old installers, explicit user-requested files.
- **Medium risk**: browser caches, Electron app caches, package-manager caches, game caches, derived/build caches.
- **High risk**: application support folders with account state, cloud sync folders, chat apps, photo libraries, mail/messages, game saves, simulator runtimes.
- **Avoid manual deletion**: `/System`, most of `/Library` except known developer/runtime targets, unknown `~/Library` subtrees, APFS volumes, keychains, protected system containers.

Name the likely tradeoff: caches may regenerate; app support may contain login/session/offline data; game directories may contain saves; cloud placeholder files may not reclaim much local space.

### 4. Deep dive top offenders

Break large directories down one level at a time:

```sh
du -sh "$HOME/Library/Application Support"/*
du -sh "$HOME/Library/Caches"/*
du -sh /Applications/*
du -sh /Library/Developer/*
```

For a named app, search obvious locations:

```sh
find /Applications "$HOME/Applications" "$HOME/Library/Application Support" "$HOME/Library/Caches" "$HOME/Library/Preferences" "$HOME/Library/Logs" "$HOME/Library/Containers" "$HOME/Library/Group Containers" -maxdepth 5 \( -iname '*APPNAME*' -o -iname '*BUNDLEID*' \) -print
```

Also check app-specific web/cache residues when relevant:

```sh
find "$HOME/Library/WebKit" "$HOME/Library/HTTPStorages" "$HOME/Library/Application Scripts" -maxdepth 5 \( -iname '*BUNDLEID*' -o -iname '*APPNAME*' \) -print
```

### 5. Present a cleanup plan

For each candidate, provide:

- Path
- Size
- What it probably is
- Risk level
- Expected effect
- Recommended action

Prioritize by impact and confidence, not by novelty. A 5 GB runaway log is often a better target than dozens of tiny caches.

### 6. Destructive actions

Before deleting, restate the exact paths and why they are in scope. Use narrow commands only. Prefer deletion of explicitly named files/directories over wildcards.

Examples:

```sh
rm -rf "/Applications/App.app" "$HOME/Library/Application Support/AppName" "$HOME/Library/Caches/com.vendor.app" "$HOME/Library/Preferences/com.vendor.app.plist"
```

For Steam games, prefer uninstalling through Steam rather than manually deleting `steamapps`.

For Xcode/iOS simulator storage, prefer Xcode/platform management or targeted simulator cleanup. Treat `/Library/Developer/CoreSimulator/Volumes` as high-impact and higher risk.

For logs, deleting a single oversized log is usually safe, but if it immediately regenerates, identify the app/service causing it.

### 7. Verify

After cleanup, run:

```sh
df -h
test -e "PATH"
find TARGET_PARENT -maxdepth 5 \( -iname '*APPNAME*' -o -iname '*BUNDLEID*' \) -print
```

Report reclaimed space and any remaining residuals. Distinguish app residues from user-owned documents whose filenames happen to match the app name.

### 8. Final report

Keep the final report concise:

- What was cleaned.
- How much space was recovered.
- Current free space and disk usage.
- Remaining largest opportunities.
- Any directories not readable due to OS privacy controls.

## Heuristics From A Successful Session

- The largest wins often live in `~/Library/Application Support`, not `Downloads`.
- App uninstall cleanup should include application bundle, app support, caches, preferences, logs, crash reports, WebKit, HTTPStorages, group containers, and application scripts when clearly app-owned.
- Update caches are usually safe and valuable: Sparkle caches, Electron updater caches, Google updater caches, cloud-drive updater caches.
- Preserve user-created files even if they contain an app name unless the user explicitly requests deletion.
- `du` and `find` failures from privacy protection are normal on macOS; continue with accessible paths.
- After large app deletion, repeat the audit because the next best target often changes.

## Safety Rules

- Do not delete broad categories like all caches or all application support without user approval.
- Do not delete hidden directories merely because they are hidden.
- Do not delete cloud-synced content unless the user understands it may delete from cloud storage too.
- Do not delete app support for chat, password, finance, photo, mail, or note apps without explicit confirmation.
- Do not use `git clean`, `git reset`, `rm /`, or destructive shell patterns.
- When in doubt, stop at a recommendation and ask for the specific target to clean.
