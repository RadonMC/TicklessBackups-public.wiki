<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Tickless Backups</h1>
<p>Reliable, asynchronous world backups for Fabric servers.</p>
<p>Tickless Backups takes a consistent snapshot of your world while the server keeps running, then compresses and verifies it on background threads. The server's main thread never waits for the copy, the compression or the verification, so your TPS stays steady while a backup runs.</p>
<h2>Features</h2>
<ul>
<li><strong>Asynchronous and "tickless"</strong>: copying, zipping and verifying never run on the server thread.</li>
<li><strong>Atomic snapshots</strong>: autosave is paused only while the snapshot is taken, then resumed immediately. Compression works on the copy.</li>
<li><strong>Copy-on-write snapshots</strong>: on filesystems that support reflink (Btrfs, XFS with reflink, APFS, recent OpenZFS) the snapshot takes milliseconds and almost no extra space. Everywhere else it falls back to a safe file-by-file copy.</li>
<li><strong>Verified archives</strong>: every backup is a <code>.zip</code> with a SHA-256 manifest. It is re-read and checked before it becomes a final file.</li>
<li><strong>Retention</strong>: automatically delete old backups by count, age and/or total size. The newest backup is never deleted.</li>
<li><strong>One-command restore</strong>: <code>/backup restore &lt;name&gt;</code> verifies the backup and applies it when the server stops. Your current world is kept next to it, never deleted.</li>
<li><strong>Safe by design</strong>: autosave is never left off, and an administrator's own <code>/save-off</code> is never undone.</li>
</ul>
<h2>Requirements</h2>

Requirement | Version
-- | --
Minecraft (Java Edition) | 26.1, 26.1.1, 26.1.2, 26.2 or 26.3
Fabric Loader | 0.17 or newer
Fabric API | required
Java | 25 or newer


<p>See <a href="https://claude.ai/chat/docs/commands.md">Commands</a> for details.</p>
<h2>Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/docs/installation.md">Installation</a></li>
<li><a href="https://claude.ai/chat/docs/commands.md">Commands</a></li>
<li><a href="https://claude.ai/chat/docs/configuration.md">Configuration</a></li>
<li><a href="https://claude.ai/chat/docs/restoring.md">Restoring a backup</a></li>
<li><a href="https://claude.ai/chat/docs/how-it-works.md">How it works</a></li>
<li><a href="https://claude.ai/chat/docs/troubleshooting.md">Troubleshooting and FAQ</a></li>
</ul>
<h2>Compatibility notes</h2>
<ul>
<li>One jar covers Minecraft 26.1, 26.1.1 and 26.1.2. Minecraft 26.2 and 26.3 each have their own jar. Download the one that matches your server version.</li>
<li>The mod is developed and tested mainly on 26.1. Builds for the other versions compile against the matching Minecraft version; if you hit a problem on any version, please open an issue.</li>
<li>Loader: <strong>Fabric</strong>. Quilt is not tested.</li>
</ul>
<h2>Planned</h2>
<ul>
<li>zstd compression</li>
<li>Off-site upload (SFTP, S3, WebDAV)</li>
</ul>
<h2>License</h2>
<p>All Rights Reserved.</p></body></html><!--EndFragment-->
</body>
</html>