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
</html>