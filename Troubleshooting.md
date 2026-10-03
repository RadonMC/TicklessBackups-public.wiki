# Troubleshooting and FAQ

## Messages and what to do

These are the messages you may see in chat or in the server log.

### The mod does not start

| Message | Cause | Fix |
|---|---|---|
| `Tickless Backups is not running: Invalid JSON in tickless-backups.json: …` | The config file has a syntax error (a missing comma or quote, for example). | Fix `config/tickless-backups.json`, then run `/backup reload`. The file is never overwritten. |
| `Tickless Backups is not running.` | The mod did not start for another reason. | Read the server log from the start for a `Tickless Backups could not start` line. |
| `Could not load the configuration: …` | `/backup reload` found an invalid file. | Fix the file and run `/backup reload` again. |
| The server will not start at all | Missing Fabric API, wrong Minecraft version or old Java. | See [Installation](installation.md). The error in the log names the missing dependency. Java 25 or newer is required. |

### A backup fails

A failed backup is reported as `Backup '<name>' failed: <reason> (see the server log for details)`. **Autosave is always turned back on**, so a failed backup never leaves your world unsaved.

| Reason | Cause | Fix |
|---|---|---|
| `The backup folder cannot be inside the world folder` | `backupDir` points inside the world folder. | Change `backupDir` in the config (see [Configuration](configuration.md#backupdir)). |
| `Not enough free space for the snapshot: about N bytes needed, M available` | Not enough room on the disk that holds the world. | Free some space. |
| `Not enough free space for the archive: …` | Not enough room in `backupDir`. | Free space, move `backupDir` to a bigger disk, or tighten `retention`. |
| `TimeoutException` (or a timeout message) while pausing | Minecraft did not finish writing pending data within `drainTimeoutSeconds`. | Raise `drainTimeoutSeconds`, or check if the disk is overloaded. |
| `Files changed during the snapshot (is autosave really paused?): …` | Something kept writing to world files during the copy, for example a `/save-on` or `/save-all` by an operator, or another plugin or mod. | Do not use `/save-on` or `/save-all` during a backup; run it again. |
| `level.dat is missing from the snapshot (it was being replaced during the copy)` | Minecraft was rewriting `level.dat` at that moment. The mod already retries 3 times. | Run the backup again. If it keeps happening, tell us. |
| `The server is shutting down` | A backup was requested while the server was stopping. | Normal. Run it again after the next start. |
| `interrupted` | The server stopped while the backup was running. | Normal. Run it again after the next start. |

If a backup fails and the message is not clear, open the server log: the mod logs the full error with `Backup '<name>' failed`.

### Warnings in the log

| Message | Meaning |
|---|---|
| `Snapshot attempt 1/3 failed (…), retrying` | A file changed during the copy. The snapshot is retried automatically. Occasional ones are harmless. |
| `Retention failed (backup '…' is still valid)` | Old backups could not be deleted (for example a file is locked). The new backup is fine. |
| `Archive ignored because it is unreadable: …` | A `.zip` in `backupDir` is not a valid Tickless Backups archive. It is skipped and never deleted. |
| `Reflink clone timed out after 10 minutes, using the normal copy` | The reflink took too long, so the normal copy is used instead. The backup still succeeds. (If the filesystem simply does not support reflink, the mod falls back to the normal copy silently.) |
| `Field SomeClass.someField not found: draining the write queue of that storage is disabled` | A future Minecraft version changed an internal detail. Backups still run, but with less protection for that part. Please report it with your Minecraft version. |

### Restore problems

| Message | Cause | Fix |
|---|---|---|
| `There is no backup named '…'. Use /backup list.` | The name is wrong. | Use Tab to complete names. |
| `Backup '…' is damaged and cannot be restored: …` | The archive failed its checksum check. | Use another backup. |
| `Missing backup name. Nothing was restored.` | You ran `/backup restore` without a name. | Add a name, or use Tab. |
| `The restore of '…' FAILED: …` (in the log) | The restore could not be applied during shutdown. | Your world is untouched, or already restored back automatically. Fix the cause named in the message and run `/backup restore` again. |
| `Restore failed and the rollback failed too: the original world is in … and must be put back by hand in …` | Very unlikely: both folder renames failed (a file in use, a permissions problem). | Do exactly what the message says: put the named folder back to the world's name. |
| `Ignoring the pending restore: …` | The restore request file could not be read. | The file is renamed to `tickless-pending-restore.json.invalid`. Inspect or delete it, then schedule the restore again. |

See [Restoring a backup](restoring.md) for the full picture.

## FAQ

### Will a backup lag my server?

The copy, compression and verification run on background threads at low priority, so the server thread does not wait for them. The only work on the server thread is tiny, plus the optional save before the backup (`saveBeforeBackup`), which is about the size of an autosave. Running a backup on a very small or heavily loaded machine will still use CPU and disk, since those are shared with the server.

### Is it safe to run a backup while players are online?

Yes, that is what it is designed for.

### Can I schedule automatic backups?

Not yet: the mod has no built-in scheduler. Today you can run `/backup start` from anything that can send commands to your server console: your hosting panel's scheduler, or a cron job / systemd timer using RCON or a console wrapper. Retention then cleans up old backups automatically.

### Does it back up my mods, configs and `server.properties`?

No. Only the world folder is backed up. See [Restoring a backup](restoring.md#what-a-backup-contains-and-what-it-does-not).

### Can I back up only one dimension?

No. A backup is always the whole world folder.

### My server runs in Docker or on a hosting panel. Is reflink available?

It depends on the filesystem under the world folder, not on the mod. The layered filesystem inside a container often does not support reflink, and then the mod uses the normal copy automatically (backups still work, but autosave stays paused for the whole copy). If your world is on a volume or bind mount stored on Btrfs or XFS with reflink, it can use the fast path. The backup message shows which method was used.

### How big are the backups?

About the size of your world, reduced by compression. Region files are already compressed by Minecraft, so expect modest savings. Use `retention` to cap the total.

### Can I copy backups to another computer or to the cloud?

Yes, they are plain `.zip` files. A final `.zip` is always complete and verified. Make your sync tool ignore `*.tmp` files, which are backups in progress. Built-in off-site upload is planned but not available yet.

### Can I open a backup with a normal zip program?

Yes. It is a standard zip.

### Where do I report a bug?

Open an issue in this repository. Please include your Minecraft version, the mod version, and the relevant part of the server log (look for lines that start with `Backup`, `Snapshot`, `Archive` or `Restore`).
