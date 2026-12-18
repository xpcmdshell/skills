---
name: mise-dotfiles-sync
description: Set up automatic dotfile synchronization across machines using mise’s built-in file watcher and a private Git repository. Use when asked to sync settings, skills, rules, or other dotfiles without routine manual commits, pushes, or pulls. Covers installation, explicit path tracking, background services, additional-machine enrollment, and conflict handling.
---

# Automatic dotfile sync with mise

## Goal

Keep selected dotfiles synchronized across machines using mise’s built-in file watcher and Git-backed history. Files stay in place. The background service detects edits, saves commits, publishes changes, and applies incoming updates without routine manual push/pull commands.

## Prerequisites

- A current **mise** release on each machine:
  - macOS: `brew install mise`
  - macOS/Linux official installer: `curl -fsSL https://mise.run | sh`
  - Windows: use Scoop or winget. See [installation instructions](https://mise.jdx.dev/installing-mise.html).
- Git installed.
- A private repository and persistent read/write Git authentication on every machine, usable by the background service.

Check `mise dot --help` and `mise bootstrap --help` against the installed release. Use the [adoption guide](https://mise.jdx.dev/bootstrap/from-repository.html) for shared history, not a checkout of global configuration.

## Select the files and their contents

- Inspect whether each selected path is a regular file, directory, or symlink.
- Mise saves a symlink itself, not its target's contents. Tracking a directory of symlinks does not enroll those targets.
- To synchronize target contents through mise, explicitly track their real paths as well. Inspect those paths for excluded material before enrollment.
- Alternatively, install or clone the source repository on each machine and create the discovery links there.

For example, `~/.agents/skills/example` can point to `~/dev/skills/skills/example`. Sharing only the discovery link does not share `SKILL.md` or its references. Ensure the source exists on the destination machine and that the link resolves there. Recreate machine-specific absolute links for the destination rather than copying another machine's path.

## Before tracking or connecting

Run `mise dot status`, `mise dot paths`, and `mise dot history`. Identify any existing origin and automatic sharing before changing tracked paths. Tracking immediately saves history and an existing watcher may publish it.

- Preview each path with `mise dot track --dry-run ~/.config/example`. Exclude credentials, caches, databases, and machine-specific state before tracking.
- Inspect earlier shared checkpoints, including removed paths and intermediate versions, using `mise dot history show` and `mise dot history diff`. Keep sensitive contents out of chat.
- Connecting an origin can push **the entire shared history immediately**, even in manual mode. Confirm the destination is the intended private history repository and that publishing the existing history is authorized. If you cannot establish that, stop before connecting. Deleting or untracking a file does not remove earlier versions.

## First machine

1. Enroll the approved paths:
   ```sh
   mise dot track ~/.config/example
   ```
2. Merge the watcher into the global mise configuration:
   ```toml
   [bootstrap.services.mise-history]
   builtin = "history-watch"
   ```
3. Review the connection preview before confirming. Replace `PRIVATE_GIT_URL` with the actual URL.
   ```sh
   mise dot origin set PRIVATE_GIT_URL --sync sync
   mise bootstrap services apply
   mise dot status
   ```

## Each additional machine

1. Inspect and back up existing destination files.
2. Preview with `mise bootstrap --adopt PRIVATE_GIT_URL --dry-run`. Confirm that mise recognizes shared dotfile history and that the proposed writes match the authorized scope. Then run `mise bootstrap --adopt PRIVATE_GIT_URL`.
3. For conflicts, inspect `mise dot conflicts PATH`. Decide which version to preserve before running `mise dot pull --take-remote PATH` or `mise dot pull --keep-local PATH`. Keeping local can publish that version to other machines.
4. Check the adopted paths and watcher. Do not assume the global mise configuration was shared. Merge missing declarations rather than replacing existing configuration:
   ```toml
   [dotfiles]
   "~/.config/example" = { mode = "track" }

   [bootstrap.services.mise-history]
   builtin = "history-watch"
   ```
5. Start and check the service:
   ```sh
   mise bootstrap services apply
   mise dot status
   ```

## Verify

Check `mise dot status` on each machine for watcher health, sync mode, pending changes, and errors. Status alone does not demonstrate automatic propagation.

On the destination machine, check that each shared symlink resolves and that the intended application can read the target content. For a skill, check access to `SKILL.md` and its supporting files. Healthy synchronization status alone does not establish that linked content arrived.

**Ask the user before performing a write-based test.** Temporary probe creation, edits, and deletion become permanent Git history, which may be unwanted.

If approved, test with the watchers alone:

1. Create a harmless probe inside a tracked directory on A. For linked content, use the tracked source directory. Confirm an automatic checkpoint appears on A and the exact contents arrive on B.
2. Change the probe on B. Confirm the new contents arrive on A. Delete the probe on A and confirm deletion reaches B.
3. Allow for the configured save, push, and fetch intervals. If you cannot observe a step, report which direction and stage remain unverified.

For diagnosis, `mise dot sync` exchanges saved commits and `mise dot pull` applies incoming changes. Neither proves that the watcher performed the corresponding step. If you intervene manually, use a fresh approved change to test automatic propagation.

Conflicts pause automatic publication and application while local capture continues. File synchronization does not guarantee application reload. Check the user service (macOS LaunchAgent, Linux systemd user unit, Windows Scheduled Task). On Linux, enable lingering if it must run while logged out.

References: [history](https://mise.jdx.dev/dotfiles/history.html) and [synchronization](https://mise.jdx.dev/dotfiles/sync.html).
