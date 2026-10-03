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
</html>