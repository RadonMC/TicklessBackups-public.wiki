<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Commands</h1>
<p>All commands start with <code>/backup</code> and need the highest permission level (owner, level 4). The server console can always run them.</p>

Command | Summary
-- | --
/backup start [name] | Start a backup in the background
/backup status | Show the current state and the last result
/backup list | List recent backups
/backup reload | Reload the configuration
/backup restore <name> | Schedule a restore for the next server stop
/backup restore cancel | Cancel a scheduled restore


<p>If a backup fails you get <code>Backup '&lt;name&gt;' failed: &lt;reason&gt; (see the server log for details)</code>. Autosave is always turned back on, whether the backup succeeded or not. See <a href="https://claude.ai/chat/troubleshooting.md">Troubleshooting</a>.</p>
<h2><code>/backup status</code></h2>
<p>Shows three things:</p>
<ol>
<li>Whether a backup is running, and in which phase: <code>preparing</code>, <code>snapshotting</code>, <code>packaging</code> or <code>pruning</code> (pruning = applying your retention rules).</li>
<li>The last backup since the server started: name, how long ago, size and duration, in green if it succeeded or red if it failed.</li>
<li>A scheduled restore, if there is one (in yellow).</li>
</ol>
<pre><code>No backup is running.
Last backup: '2026-10-03_12-00-00', 12.4 min ago, 38.4 MiB, took 2.1 s.
</code></pre>
<p>The "last backup" information is kept in memory, so after a server restart it shows <code>No backup has run since the server started.</code> Use <code>/backup list</code> to see backups on disk.</p>
<h2><code>/backup list</code></h2>
<p>Lists the most recent backups, newest first, with date (UTC), name and size. It shows up to 10 and tells you how many older ones there are.</p>
<pre><code>23 backups, 1.1 GiB in total:
 2026-10-03 12:00 UTC  2026-10-03_12-00-00_before_the_big_update  38.4 MiB
 2026-10-03 06:00 UTC  2026-10-03_06-00-00  38.1 MiB
 ...
 ... and 13 older
</code></pre>
<ul>
<li>The date comes from inside the archive, not from the file's date, so copying or moving backup files does not change it.</li>
<li>Files that are not valid Tickless Backups archives (for example a <code>.zip</code> you dropped there yourself) are skipped and logged as a warning. They are never listed and never deleted by retention.</li>
</ul>
<h2><code>/backup reload</code></h2>
<p>Re-reads <code>config/tickless-backups.json</code>. New settings apply from the <strong>next</strong> backup; a backup already running is not affected.</p>
<p>If the file had a syntax error when the server started, the mod could not start. After you fix the file, <code>/backup reload</code> starts it without restarting the server. If the file is still invalid, you get <code>Could not load the configuration: …</code> and your file is <strong>not</strong> overwritten.</p>
<p>See <a href="https://claude.ai/chat/configuration.md">Configuration</a>.</p>
<h2><code>/backup restore &lt;name&gt;</code></h2>
<p>Schedules a restore of the named backup. <strong>It does not change the world right away.</strong> It checks the backup, then the world is replaced when you stop the server.</p>
<pre><code>/backup restore 2026-10-03_12-00-00
</code></pre>
<ul>
<li>Press <strong>Tab</strong> to complete backup names.</li>
<li>The backup is fully verified first (every file is checked against its checksum). A damaged backup is refused immediately: <code>Backup '…' is damaged and cannot be restored: …</code>.</li>
<li>If there is no such backup: <code>There is no backup named '…'. Use /backup list.</code></li>
<li>Then stop the server with <code>/stop</code>. The world is replaced during shutdown. Your current world is kept as <code>&lt;world&gt;.pre-restore-&lt;date&gt;</code>.</li>
</ul>
<p>Running <code>/backup restore</code> <strong>without a name does nothing</strong>: it shows how to use the command and your three most recent backups. It can never replace the world by accident.</p>
<p>Read <a href="https://claude.ai/chat/restoring.md">Restoring a backup</a> before your first restore.</p>
<h2><code>/backup restore cancel</code></h2>
<p>Cancels a scheduled restore. Use it if you change your mind before stopping the server. If nothing was scheduled you get <code>No restore is pending.</code></p></body></html><!--EndFragment-->
</body>
</html># Commands

All commands start with `/backup` and need the highest permission level (owner, level 4). The server console can always run them.

| Command | Summary |
|---|---|
| [`[/backup start [name]](https://claude.ai/chat/06c41553-8780-4bf2-8f49-996ca9f5abd0#backup-start-name)`](#backup-start-name) | Start a backup in the background |
| [`[/backup status](https://claude.ai/chat/06c41553-8780-4bf2-8f49-996ca9f5abd0#backup-status)`](#backup-status) | Show the current state and the last result |
| [`[/backup list](https://claude.ai/chat/06c41553-8780-4bf2-8f49-996ca9f5abd0#backup-list)`](#backup-list) | List recent backups |
| [`[/backup reload](https://claude.ai/chat/06c41553-8780-4bf2-8f49-996ca9f5abd0#backup-reload)`](#backup-reload) | Reload the configuration |
| [`[/backup restore <name>](https://claude.ai/chat/06c41553-8780-4bf2-8f49-996ca9f5abd0#backup-restore-name)`](#backup-restore-name) | Schedule a restore for the next server stop |
| [`[/backup restore cancel](https://claude.ai/chat/06c41553-8780-4bf2-8f49-996ca9f5abd0#backup-restore-cancel)`](#backup-restore-cancel) | Cancel a scheduled restore |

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
| `snapshot by reflink` / `snapshot by copy` | How the snapshot was taken. See [[How it works](https://claude.ai/chat/how-it-works.md#reflink-or-copy)](how-it-works.md#reflink-or-copy) |

If a backup fails you get `Backup '<name>' failed: <reason> (see the server log for details)`. Autosave is always turned back on, whether the backup succeeded or not. See [[Troubleshooting](https://claude.ai/chat/troubleshooting.md)](troubleshooting.md).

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

See [[Configuration](https://claude.ai/chat/configuration.md)](configuration.md).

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

Read [[Restoring a backup](https://claude.ai/chat/restoring.md)](restoring.md) before your first restore.

## `/backup restore cancel`

Cancels a scheduled restore. Use it if you change your mind before stopping the server. If nothing was scheduled you get `No restore is pending.`