<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Troubleshooting and FAQ</h1>
<h2>Messages and what to do</h2>
<p>These are the messages you may see in chat or in the server log.</p>
<h3>The mod does not start</h3>

Message | Cause | Fix
-- | -- | --
Tickless Backups is not running: Invalid JSON in tickless-backups.json: … | The config file has a syntax error (a missing comma or quote, for example). | Fix config/tickless-backups.json, then run /backup reload. The file is never overwritten.
Tickless Backups is not running. | The mod did not start for another reason. | Read the server log from the start for a Tickless Backups could not start line.
Could not load the configuration: … | /backup reload found an invalid file. | Fix the file and run /backup reload again.
The server will not start at all | Missing Fabric API, wrong Minecraft version or old Java. | See Installation. The error in the log names the missing dependency. Java 25 or newer is required.


<p>See <a href="https://claude.ai/chat/restoring.md">Restoring a backup</a> for the full picture.</p>
<h2>FAQ</h2>
<h3>Will a backup lag my server?</h3>
<p>The copy, compression and verification run on background threads at low priority, so the server thread does not wait for them. The only work on the server thread is tiny, plus the optional save before the backup (<code>saveBeforeBackup</code>), which is about the size of an autosave. Running a backup on a very small or heavily loaded machine will still use CPU and disk, since those are shared with the server.</p>
<h3>Is it safe to run a backup while players are online?</h3>
<p>Yes, that is what it is designed for.</p>
<h3>Can I schedule automatic backups?</h3>
<p>Not yet: the mod has no built-in scheduler. Today you can run <code>/backup start</code> from anything that can send commands to your server console: your hosting panel's scheduler, or a cron job / systemd timer using RCON or a console wrapper. Retention then cleans up old backups automatically.</p>
<h3>Does it back up my mods, configs and <code>server.properties</code>?</h3>
<p>No. Only the world folder is backed up. See <a href="https://claude.ai/chat/restoring.md#what-a-backup-contains-and-what-it-does-not">Restoring a backup</a>.</p>
<h3>Can I back up only one dimension?</h3>
<p>No. A backup is always the whole world folder.</p>
<h3>My server runs in Docker or on a hosting panel. Is reflink available?</h3>
<p>It depends on the filesystem under the world folder, not on the mod. The layered filesystem inside a container often does not support reflink, and then the mod uses the normal copy automatically (backups still work, but autosave stays paused for the whole copy). If your world is on a volume or bind mount stored on Btrfs or XFS with reflink, it can use the fast path. The backup message shows which method was used.</p>
<h3>How big are the backups?</h3>
<p>About the size of your world, reduced by compression. Region files are already compressed by Minecraft, so expect modest savings. Use <code>retention</code> to cap the total.</p>
<h3>Can I copy backups to another computer or to the cloud?</h3>
<p>Yes, they are plain <code>.zip</code> files. A final <code>.zip</code> is always complete and verified. Make your sync tool ignore <code>*.tmp</code> files, which are backups in progress. Built-in off-site upload is planned but not available yet.</p>
<h3>Can I open a backup with a normal zip program?</h3>
<p>Yes. It is a standard zip.</p>
<h3>Where do I report a bug?</h3>
<p>Open an issue in this repository. Please include your Minecraft version, the mod version, and the relevant part of the server log (look for lines that start with <code>Backup</code>, <code>Snapshot</code>, <code>Archive</code> or <code>Restore</code>).</p></body></html><!--EndFragment-->
</body>
</html># Troubleshooting and FAQ

