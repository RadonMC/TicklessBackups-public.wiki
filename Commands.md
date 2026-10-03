# Commands

All commands start with `/backup` and need the highest permission level (owner, level 4). The server console can always run them.

| Command | Summary |
|---|---|
| [`/backup start [name]`](#backup-start-name) | Start a backup in the background |
| [`/backup status`](#backup-status) | Show the current state and the last result |
| [`/backup list`](#backup-list) | List recent backups |
| [`/backup reload`](#backup-reload) | Reload the configuration |
| [`/backup restore <name>`](#backup-restore-name) | Schedule a restore for the next server stop |
| [`/backup restore cancel`](#backup-restore-cancel) | Cancel a scheduled restore |

## `/backup start [name]`

Starts a backup in the background and returns immediately. You keep playing normally.

```
/backup start
/backup start before the big update
```

- Without a name, the backup is called after the current time in UTC: `2026-10-03_12-00-00`.
- With a name, it is added as a label: `2026-10-03_12-00-00_before_the_big_update`.
- The label is cleaned for safe use in file names: every character that is not a letter, digit, dot, hyphen or underscore becomes `_`, and it is cut to 48 characters. Spaces therefore become underscores.
- Only one backup can run at a time. If one is already running you get `A backup is already running. Use /backup status.`
- If a backup with the same name already exists (same second, same label), a number is added: `…_2`.

When the backup finishes, whoever started it gets a message (online operators also see it):

```
Backup '2026-10-03_12-00-00_before_the_big_update' completed: 412 files, 38.4 MiB in 2.1 s
(saving was paused for 85 ms, snapshot by reflink)
```

| Part of the message | Meaning |
|---|---|
| `412 files` | Files saved in the backup |
| `38.4 MiB` | Size of the compressed archive |
| `in 2.1 s` | Total time of the backup, from start to verified archive |
| `saving was paused for 85 ms` | How long world autosave was off. This is the only moment the world's files are held still |
| `snapshot by reflink` / `snapshot by copy` | How the snapshot was taken. See [How it works](how-it-works.md#reflink-or-copy) |

If a backup fails you get `Backup '<name>' failed: <reason> (see the server log for details)`. Autosave is always turned back on, whether the backup succeeded or not. See [Troubleshooting](troubleshooting.md).

## `/backup status`

Shows three things:

1. Whether a backup is running, and in which phase: `preparing`, `snapshotting`, `packaging` or `pruning` (pruning = applying your retention rules).
2. The last backup since the server started: name, how long ago, size and duration, in green if it succeeded or red if it failed.
3. A scheduled restore, if there is one (in yellow).

```
No backup is running.
Last backup: '2026-10-03_12-00-00', 12.4 min ago, 38.4 MiB, took 2.1 s.
```

The "last backup" information is kept in memory, so after a server restart it shows `No backup has run since the server started.` Use `/backup list` to see backups on disk.

## `/backup list`

Lists the most recent backups, newest first, with date (UTC), name and size. It shows up to 10 and tells you how many older ones there are.

```
23 backups, 1.1 GiB in total:
 2026-10-03 12:00 UTC  2026-10-03_12-00-00_before_the_big_update  38.4 MiB
 2026-10-03 06:00 UTC  2026-10-03_06-00-00  38.1 MiB
 ...
 ... and 13 older
```

- The date comes from inside the archive, not from the file's date, so copying or moving backup files does not change it.
- Files that are not valid Tickless Backups archives (for example a `.zip` you dropped there yourself) are skipped and logged as a warning. They are never listed and never deleted by retention.

## `/backup reload`

Re-reads `config/tickless-backups.json`. New settings apply from the **next** backup; a backup already running is not affected.

If the file had a syntax error when the server started, the mod could not start. After you fix the file, `/backup reload` starts it without restarting the server. If the file is still invalid, you get `Could not load the configuration: …` and your file is **not** overwritten.

See [Configuration](configuration.md).

## `/backup restore <name>`

Schedules a restore of the named backup. **It does not change the world right away.** It checks the backup, then the world is replaced when you stop the server.

```
/backup restore 2026-10-03_12-00-00
```

- Press **Tab** to complete backup names.
- The backup is fully verified first (every file is checked against its checksum). A damaged backup is refused immediately: `Backup '…' is damaged and cannot be restored: …`.
- If there is no such backup: `There is no backup named '…'. Use /backup list.`
- Then stop the server with `/stop`. The world is replaced during shutdown. Your current world is kept as `<world>.pre-restore-<date>`.

Running `/backup restore` **without a name does nothing**: it shows how to use the command and your three most recent backups. It can never replace the world by accident.

Read [Restoring a backup](restoring.md) before your first restore.

## `/backup restore cancel`

Cancels a scheduled restore. Use it if you change your mind before stopping the server. If nothing was scheduled you get `No restore is pending.`
