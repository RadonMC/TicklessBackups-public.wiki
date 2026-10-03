<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Configuration</h1>
<p>The configuration file is <code>config/tickless-backups.json</code>, inside your server folder. It is created with default values the first time the server starts with the mod.</p>
<p>Edit it with the server running or stopped, then apply it with <code>/backup reload</code> (or restart the server). New settings apply from the <strong>next</strong> backup.</p>
<h2>Default file</h2>
<pre><code class="language-json">{
  "format": "zip",
  "compressionLevel": 3,
  "backupDir": "backups",
  "allowReflink": true,
  "drainTimeoutSeconds": 60,
  "saveBeforeBackup": true,
  "retention": {
    "maxCount": 20,
    "maxAgeDays": 30,
    "maxTotalBytes": 0
  }
}
</code></pre>
<p>If you leave an option out, its default value is used. This is also why a config written by an older version of the mod keeps working after an update.</p>
<h2>Options</h2>
<h3><code>format</code></h3>

Default | Allowed
-- | --
"zip" | "zip"

</body></html><!--EndFragment-->
</body>
</html># Configuration

The configuration file is `config/tickless-backups.json`, inside your server folder. It is created with default values the first time the server starts with the mod.

Edit it with the server running or stopped, then apply it with `/backup reload` (or restart the server). New settings apply from the **next** backup.

## Default file

```json
{
  "format": "zip",
  "compressionLevel": 3,
  "backupDir": "backups",
  "allowReflink": true,
  "drainTimeoutSeconds": 60,
  "saveBeforeBackup": true,
  "retention": {
    "maxCount": 20,
    "maxAgeDays": 30,
    "maxTotalBytes": 0
  }
}
```

If you leave an option out, its default value is used. This is also why a config written by an older version of the mod keeps working after an update.

## Options

### `format`

| Default | Allowed |
|---|---|
| `"zip"` | `"zip"` |

Only zip is supported for now. Any other value logs a warning and zip is used anyway.

### `compressionLevel`

| Default | Allowed |
|---|---|
| `3` | `0` to `9` |

`0` stores files without compression (fastest, biggest files). `9` is the smallest and slowest. Values outside the range are clamped.

Minecraft's `.mca` region files already contain compressed chunk data, so high levels cost a lot of CPU and save little space. The default is a good balance. Compression runs on a background thread, never on the server thread.

### `backupDir`

| Default | Allowed |
|---|---|
| `"backups"` | A relative or absolute path |

Where finished backups are stored.

- A relative path is relative to the server folder.
- An absolute path can point anywhere, for example another disk.
- It **cannot be inside the world folder**. If it is, backups fail with `The backup folder cannot be inside the world folder`.
- On Windows, write backslashes doubled in JSON: `"D:\\Minecraft\\backups"`. Forward slashes also work: `"D:/Minecraft/backups"`.
- An empty value uses `"backups"`.

```json
"backupDir": "/mnt/storage/minecraft-backups"
```

### `allowReflink`

| Default | Allowed |
|---|---|
| `true` | `true` or `false` |

If `true`, the mod first tries a copy-on-write snapshot (reflink), which takes milliseconds and almost no extra disk space. If the filesystem does not support it, the mod automatically falls back to a normal copy. You never need to turn this off for it to work.

Set it to `false` only if you want to force the normal copy. See [[How it works](https://claude.ai/chat/how-it-works.md#reflink-or-copy)](how-it-works.md#reflink-or-copy) for the supported filesystems.

### `drainTimeoutSeconds`

| Default | Allowed |
|---|---|
| `60` | `5` or more (lower values are raised to 5) |

Before taking the snapshot, the mod waits for Minecraft to finish writing pending data to disk. This is the longest it will wait. If the time runs out the backup fails and autosave is turned back on. Increase it on slow disks or very busy servers.

### `saveBeforeBackup`

| Default | Allowed |
|---|---|
| `true` | `true` or `false` |

If `true`, the server does a normal world save (like `/save-all`, without blocking waits) right before the backup starts. The backup then contains the world **as it is now**.

The cost is a short spike on the server thread, similar to an autosave. The time is logged: `World saved before the backup in N ms (server thread)`.

If `false`, there is no extra save. The backup contains what was last saved to disk by the server's regular autosave, so changes made since then (up to a few minutes) may be missing. Use this only if you want to avoid even that one spike.

### `retention`

Automatic deletion of old backups. It runs after every **successful** backup. Set any value to `0` to turn that rule off.

| Option | Default | Meaning |
|---|---|---|
| `maxCount` | `20` | Keep at most this many backups |
| `maxAgeDays` | `30` | Delete backups older than this many days |
| `maxTotalBytes` | `0` (off) | Delete the oldest backups until the total size is under this many bytes |

How the rules combine:

- A backup is deleted if **at least one** rule says it should go.
- **The newest backup is never deleted**, whatever the rules say, even if it alone exceeds `maxTotalBytes` or is older than `maxAgeDays`.
- Only valid Tickless Backups archives in `backupDir` are considered. Other files are left alone.
- A failure while deleting never invalidates the backup that was just made.

#### Examples

Keep the last 10 backups and nothing else:

```json
"retention": { "maxCount": 10, "maxAgeDays": 0, "maxTotalBytes": 0 }
```

Keep one week of backups, at most 50 of them:

```json
"retention": { "maxCount": 50, "maxAgeDays": 7, "maxTotalBytes": 0 }
```

Keep backups under 10 GiB in total (`10 × 1024 × 1024 × 1024 = 10737418240` bytes):

```json
"retention": { "maxCount": 0, "maxAgeDays": 0, "maxTotalBytes": 10737418240 }
```

Never delete anything automatically:

```json
"retention": { "maxCount": 0, "maxAgeDays": 0, "maxTotalBytes": 0 }
```

## If the file is invalid

If `tickless-backups.json` is not valid JSON (a missing comma, for example), the mod does **not** overwrite or reset it. Instead:

- At server start, the mod logs `Tickless Backups could not start: Invalid JSON in tickless-backups.json: …` and the `/backup` commands answer `Tickless Backups is not running: …`.
- Fix the file, then run `/backup reload`. The mod starts without restarting the server.

If you delete the file, a new one with the defaults is created at the next start (or reload).

## Other files the mod uses

| File | Purpose |
|---|---|
| `config/tickless-pending-restore.json` | Exists only while a restore is scheduled. Created by `/backup restore`, removed once the restore has been applied or cancelled. See [[Restoring a backup](https://claude.ai/chat/restoring.md)](restoring.md). |
| `config/tickless-pending-restore.json.invalid` | A restore request the mod could not read. Kept so you can inspect it. Safe to delete. |
| `.tickless-staging/` (next to the world folder) | Temporary snapshot while a backup runs. Removed automatically, even after a failure. |