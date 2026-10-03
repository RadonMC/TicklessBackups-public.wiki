<html>
<body>
<!--StartFragment--><html><head></head><body><h1>How it works</h1>
<p>This page explains what happens during a backup, so you know what to expect from your server and your disk.</p>
<h2>The idea</h2>
<p>A normal backup tool copies your world while the server is writing to it, so the copy can be inconsistent, and copying a big world can freeze the server. Tickless Backups avoids both:</p>
<ol>
<li>It briefly freezes the world's files and takes a <strong>snapshot</strong>.</li>
<li>It lets the server go back to normal immediately.</li>
<li>It compresses and checks the snapshot in the background, off the server thread.</li>
</ol>
<p>The server's main thread (the one that runs ticks) only does tiny, instant jobs: switching autosave off and on, handing pending writes to Minecraft's I/O threads, and printing messages. It never waits for the disk.</p>
<h2>What happens during a backup</h2>
<pre><code>1. (optional) normal world save           saveBeforeBackup
2. pause autosave, wait for pending writes to reach the disk
3. snapshot of the world                  reflink or copy
4. autosave back ON immediately           ← the world is free again
5. zip + checksums + verification         background, on the snapshot
6. retention (delete old backups)
</code></pre>

Phase | Where it runs | Duration
-- | -- | --
1. Save before backup | server thread | a short spike, like an autosave
2. Pause and wait for writes | background thread | usually well under a second
3. Snapshot | background thread | milliseconds with reflink, longer with a normal copy
4. Resume | instant | —
5. Zip and verify | background thread, low priority | the longest part, but the world is already free
6. Retention | background thread | negligible


<p>You do not need to configure anything. With <code>allowReflink</code> on (the default) the mod tries a reflink first and falls back to a normal copy by itself. The backup message says which one was used (<code>snapshot by reflink</code> or <code>snapshot by copy</code>).</p>
<p>The snapshot is created in a temporary folder <code>.tickless-staging</code> <strong>next to your world folder</strong>, because a reflink only works inside one filesystem. Keep your world on a filesystem that supports reflink if you want the fast path. <code>backupDir</code> can be on another disk.</p>
<p>A hard link is never used for snapshots. Minecraft modifies region files in place, so a hard-linked "backup" would change together with the world.</p>
<h2>Disk space</h2>
<p>Before starting, the mod checks that there is enough free space, with a 5% margin, and fails with a clear message if not (<code>Not enough free space for …</code>):</p>
<ul>
<li>the filesystem of the world needs about the <strong>size of the world</strong> for the temporary snapshot (checked even with reflink, which in practice uses far less);</li>
<li>the filesystem of <code>backupDir</code> needs about the size of the world's files for the archive (compression usually makes the real file smaller).</li>
</ul>
<p>The temporary snapshot is deleted as soon as the archive is ready, and after a failure too.</p>
<h2>What a backup file looks like</h2>
<p>Backups are standard <code>.zip</code> files named after the time they were taken, in UTC:</p>
<pre><code>2026-10-03_12-00-00.zip
2026-10-03_12-00-00_before_the_big_update.zip
</code></pre>
<p>Inside the zip are your world files with their normal paths (<code>level.dat</code>, <code>region/r.0.0.mca</code>, <code>data/...</code>) and, as the last entry, <code>tickless-manifest.json</code>, which lists every file with its size and SHA-256 checksum. <code>session.lock</code> is not included.</p>
<p>Any zip tool can open them, so you can always get a single file out of a backup by hand.</p>
<h3>Why you can trust the files</h3>
<ul>
<li>The archive is written as <code>&lt;name&gt;.zip.tmp</code> first.</li>
<li>Then it is <strong>read back completely</strong> and every file is compared with the checksums in the manifest (the zip's own CRC is checked as well).</li>
<li>Only if everything matches is it renamed to <code>&lt;name&gt;.zip</code>, in one atomic step.</li>
</ul>
<p>So a <code>.zip</code> in your backup folder is always complete and verified. A <code>.tmp</code> file is a backup in progress (or one that was interrupted). If you copy backups off-site with another tool, tell it to ignore <code>*.tmp</code>.</p>
<h2>Consistency: what is guaranteed</h2>
<ul>
<li>A backup is a snapshot of the world at one moment, taken while autosave is paused.</li>
<li>With <code>saveBeforeBackup</code> on (the default) the server saves right before the snapshot, so the backup holds the world as it is <em>now</em>.</li>
<li>Even with autosave paused, Minecraft still rewrites a few files now and then (<code>level.dat</code>, <code>data/</code>). If a file changes while it is being copied, the snapshot is retried (up to 3 times, still with autosave paused). A snapshot without <code>level.dat</code> is never accepted. If it cannot be made consistently, the backup <strong>fails and says so</strong>. It never silently stores an inconsistent world.</li>
<li>Do not run <code>/save-on</code> or <code>/save-all</code> while a backup is running. It can make the backup fail.</li>
</ul>
<h2>Autosave safety</h2>
<ul>
<li>Autosave is turned back on right after the snapshot, and again at the end of every backup, whether it succeeded or failed.</li>
<li>If you had already turned autosave off yourself with <code>/save-off</code>, the mod does not turn it back on for you.</li>
<li>When the server stops, the mod makes sure autosave is on before the server's final save, so that save is never skipped.</li>
</ul>
<h2>One backup at a time</h2>
<p>Only one backup runs at a time. Backups, listing, and restore preparation run on separate low-priority background threads, so a long backup does not block <code>/backup list</code>.</p></body></html><!--EndFragment-->
</body>
</html>