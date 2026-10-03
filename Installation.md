# Installation

## Requirements

- A Fabric server running Minecraft 26.1, 26.1.1, 26.1.2, 26.2 or 26.3.
- [Fabric Loader](https://fabricmc.net/use/server/) 0.17 or newer.
- [Fabric API](https://modrinth.com/mod/fabric-api) for your Minecraft version.
- Java 25 or newer.

Tickless Backups needs two parts of Fabric API (`fabric-command-api-v2` and `fabric-lifecycle-events-v1`); installing the full Fabric API covers both.

## Which jar do I download?

| Your Minecraft version | Jar to use |
|---|---|
| 26.1, 26.1.1 or 26.1.2 | the jar for 26.1 (`tickless-backups-0.1.0+26.1.jar`) |
| 26.2 | `tickless-backups-0.1.0+26.2.jar` |
| 26.3 | `tickless-backups-0.1.0+26.3.jar` |

Do not use a jar built for a different Minecraft version. Do not use the `-sources.jar` files: they contain source code, not the mod.

## Steps

1. Stop the server.
2. Copy the Tickless Backups jar and the Fabric API jar into the server's `mods` folder.
3. Start the server.
4. Check the console. You should see lines like:

   ```
   Initializing Tickless Backups v0.1.0 for Minecraft 26.1
   Backups ready: /path/to/your/server/backups
   ```

5. The first start creates `config/tickless-backups.json` with the default settings. See [Configuration](configuration.md) to change them.

## Who can run the commands?

All `/backup` commands need the highest permission level (owner, level 4). The server console always has it. To give a player access, make them an operator with level 4 in `ops.json`, for example:

```json
[
  { "uuid": "00000000-0000-0000-0000-000000000000", "name": "YourName", "level": 4 }
]
```

Restart the server (or reload the operator list) after editing `ops.json`.

## Where are my backups?

By default in a `backups` folder inside your server folder:

```
server/
├── world/
├── backups/
│   ├── 2026-10-03_12-00-00.zip
│   └── 2026-10-03_12-00-00_before-update.zip
└── config/tickless-backups.json
```

You can move this folder with the `backupDir` option. It must not be inside the world folder.

## Updating

1. Stop the server.
2. Replace the old Tickless Backups jar with the new one.
3. Start the server.

Your config file and your existing backups are kept. New options that a newer version adds will use their default values until you add them to the file.

## Uninstalling

1. Stop the server.
2. Remove the Tickless Backups jar from `mods`.
3. Optionally delete `config/tickless-backups.json`.

Your backups in the `backups` folder are plain `.zip` files and are not touched. Nothing is left behind in the world.

If you remove the mod while a restore is still scheduled, the restore will not happen (it is applied by the mod). You can delete `config/tickless-pending-restore.json` to clean up.

## Using it with a hosting provider

Many hosting panels let you upload mods and edit files in `config/`. You need console access to run `/backup` commands (or be able to run them in game as a level 4 operator). If your host runs the server inside a container, see [Troubleshooting](troubleshooting.md) for the note about reflink.
