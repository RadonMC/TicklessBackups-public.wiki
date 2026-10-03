# How it works

This page explains what happens during a backup, so you know what to expect from your server and your disk.

## The idea

A normal backup tool copies your world while the server is writing to it, so the copy can be inconsistent, and copying a big world can freeze the server. Tickless Backups avoids both:

1. It briefly freezes the world's files and takes a **snapshot**.
2. It lets the server go back to normal immediately.
3. It compresses and checks the snapshot in the background, off the server thread.

The server's main thread (the one that runs ticks) only does tiny, instant jobs: switching autosave off and on, handing pending writes to Minecraft's I/O threads, and printing messages. It never waits for the disk.

## What happens during a backup

```
1. (optional) normal world save           saveBeforeBackup
2. pause autosave, wait for pending writes to reach the disk
3. snapshot of the world                  reflink or copy
4. autosave back ON immediately           ← the world is free again
5. zip + checksums + verification         background, on the snapshot
6. retention (delete old backups)
```

| Phase | Where it runs | Duration |
|---|---|---|
| 1. Save before backup | server thread | a short spike, like an autosave |
| 2. Pause and wait for writes | background thread | usually well under a second |
| 3. Snapshot | background thread | milliseconds with reflink, longer with a normal copy |
| 4. Resume | instant | — |
| 5. Zip and verify | background thread, low priority | the longest part, but the world is already free |
| 6. Retention | background thread | negligible |

The message at the end of every backup tells you how long autosave was paused (`saving was paused for …`). That is the only window in which the world's files are held still. Players normally do not notice it: the game keeps running; it just does not write chunks to disk for that moment.

## Reflink or copy

How the snapshot is taken decides how long autosave stays paused.

- **Reflink (copy-on-write)**: the filesystem makes a "clone" that shares the same disk blocks as the original until one of them changes. It takes milliseconds and uses almost no extra space.
- **Copy**: every file is copied one by one, and each copy is checked to make sure the original did not change while it was being copied. For a big world on a slow disk this can take a while, and autosave stays paused for the whole copy.

Reflink needs a filesystem that supports it and works on Linux and macOS:

| System | Reflink support |
|---|---|
| Linux, Btrfs | yes |
| Linux, XFS (created with reflink enabled) | yes |
| Linux, OpenZFS 2.2 or newer | possible, if block cloning is enabled (also depends on your `cp` version) |
| Linux, ext4 | no, normal copy |
| macOS, APFS | yes |
| Windows | no, normal copy |

You do not need to configure anything. With `allowReflink` on (the default) the mod tries a reflink first and falls back to a normal copy by itself. The backup message says which one was used (`snapshot by reflink` or `snapshot by copy`).

The snapshot is created in a temporary folder `.tickless-staging` **next to your world folder**, because a reflink only works inside one filesystem. Keep your world on a filesystem that supports reflink if you want the fast path. `backupDir` can be on another disk.

A hard link is never used for snapshots. Minecraft modifies region files in place, so a hard-linked "backup" would change together with the world.

## Disk space

Before starting, the mod checks that there is enough free space, with a 5% margin, and fails with a clear message if not (`Not enough free space for …`):

- the filesystem of the world needs about the **size of the world** for the temporary snapshot (checked even with reflink, which in practice uses far less);
- the filesystem of `backupDir` needs about the size of the world's files for the archive (compression usually makes the real file smaller).

The temporary snapshot is deleted as soon as the archive is ready, and after a failure too.

## What a backup file looks like

Backups are standard `.zip` files named after the time they were taken, in UTC:

```
2026-10-03_12-00-00.zip
2026-10-03_12-00-00_before_the_big_update.zip
```

Inside the zip are your world files with their normal paths (`level.dat`, `region/r.0.0.mca`, `data/...`) and, as the last entry, `tickless-manifest.json`, which lists every file with its size and SHA-256 checksum. `session.lock` is not included.

Any zip tool can open them, so you can always get a single file out of a backup by hand.

### Why you can trust the files

- The archive is written as `<name>.zip.tmp` first.
- Then it is **read back completely** and every file is compared with the checksums in the manifest (the zip's own CRC is checked as well).
- Only if everything matches is it renamed to `<name>.zip`, in one atomic step.

So a `.zip` in your backup folder is always complete and verified. A `.tmp` file is a backup in progress (or one that was interrupted). If you copy backups off-site with another tool, tell it to ignore `*.tmp`.

## Consistency: what is guaranteed

- A backup is a snapshot of the world at one moment, taken while autosave is paused.
- With `saveBeforeBackup` on (the default) the server saves right before the snapshot, so the backup holds the world as it is *now*.
- Even with autosave paused, Minecraft still rewrites a few files now and then (`level.dat`, `data/`). If a file changes while it is being copied, the snapshot is retried (up to 3 times, still with autosave paused). A snapshot without `level.dat` is never accepted. If it cannot be made consistently, the backup **fails and says so**. It never silently stores an inconsistent world.
- Do not run `/save-on` or `/save-all` while a backup is running. It can make the backup fail.

## Autosave safety

- Autosave is turned back on right after the snapshot, and again at the end of every backup, whether it succeeded or failed.
- If you had already turned autosave off yourself with `/save-off`, the mod does not turn it back on for you.
- When the server stops, the mod makes sure autosave is on before the server's final save, so that save is never skipped.

## One backup at a time

Only one backup runs at a time. Backups, listing, and restore preparation run on separate low-priority background threads, so a long backup does not block `/backup list`.
