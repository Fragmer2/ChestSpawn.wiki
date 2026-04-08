<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Troubleshooting</h1>
<h2>Plugin Not Loading</h2>
<p><strong>Check Java version</strong> — must be 17 or newer:</p>
<pre><code class="language-bash">java -version
</code></pre>
<p>Error <code>UnsupportedClassVersionError</code> → upgrade Java. Download from <a href="https://adoptium.net/">Adoptium</a>.</p>
<p><strong>Check server software</strong> — Vanilla does not support plugins. Use Spigot, Paper, or Purpur.</p>
<p><strong>Corrupted JAR</strong> — if file is 0 KB or download was interrupted, delete and re-download.</p>
<p><strong>Linux permissions:</strong></p>
<pre><code class="language-bash">chmod 644 plugins/SpawnChestPlugin*.jar
chmod 755 plugins/SpawnChestPlugin/
</code></pre>
<hr>
<h2>Chests Not Spawning</h2>
<p>Run these in order:</p>
<pre><code>/nextchest          # is the timer still counting?
/chestnow           # force spawn — does it work?
/testchestzone      # do the sample coordinates look valid?
/chestconfig get settings.enabled-worlds
</code></pre>
<p><strong>World not in list</strong> — add it:</p>
<pre><code>/chestconfig set settings.enabled-worlds [world,your_world]
</code></pre>
<p><strong>No valid location found</strong> — spawn zone may be too small or all surfaces excluded:</p>
<pre><code class="language-yaml">settings:
  spawn-zone:
    min-distance: 200
    max-distance: 5000
    exclude-surfaces:
      water: true
      lava:  true
</code></pre>
<p><strong>YAML error</strong> — malformed config prevents loading. Validate at <a href="http://www.yamllint.com/">yamllint.com</a>, fix the reported line, then <code>/reloadchestconfig</code>.</p>
<p>Common YAML mistakes:</p>
<pre><code class="language-yaml"># Wrong — tab indentation
	spawn-interval-seconds: 600

# Wrong — missing space after colon
enabled:true

# Correct
enabled: true
spawn-interval-seconds: 600
</code></pre>
<hr>
<h2>Batch Spawn (3 chests configured, fewer spawn)</h2>
<p>Check <code>chest-count-per-interval</code>:</p>
<pre><code>/chestconfig get settings.chest-count-per-interval
</code></pre>
<p>If the second or third chest shows "Spawn in progress" warning in console, the batch queue is competing with itself. This is fixed in 4.4 — update if using an older version.</p>
<hr>
<h2>Legendary Items Not Working</h2>
<pre><code>/chestconfig get legendary-items.enabled
/chestconfig get legendary-items.&lt;item&gt;.enabled
/cooldowns
/chestconfig get abilities.pvp-protection
</code></pre>
<p>If <code>pvp-protection: true</code>, abilities do not trigger against other players — this is intentional.</p>
<p><strong>Phoenix Feather not resurrecting</strong> — must be in inventory when death occurs. Killed by <code>/kill</code> is not protected.</p>
<p><strong>Master Pickaxe not smelting</strong> — works on Iron, Gold, Copper, Ancient Debris only. Diamond/Emerald/Coal drop normally.</p>
<p><strong>Void Shovel not digging 3×3</strong> — must hold <strong>Shift</strong> while breaking a diggable block.</p>
<p><strong>Guardian Bow not homing</strong> — targets must be within <code>homing-range</code> blocks of the arrow, and <code>homing-arrows: true</code> must be set.</p>
<hr>
<h2>Custom Loot Not Appearing</h2>
<ol>
<li>Run <code>/putintothechest</code> — is the tier shown as <strong>enabled</strong> (green)?</li>
<li>Are there items saved? Check the item count in the main menu.</li>
<li>Is the fraction too low? 1/10 of 5 items = 0–1 items per chest.</li>
<li>Is the correct tier spawning? Configure all three tiers or adjust chest chances.</li>
</ol>
<hr>
<h2>Pre-Open Timer Issues</h2>
<p><strong>Chest can be opened immediately</strong> — check <code>pre-open-timer.enabled: true</code>.</p>
<p><strong>Countdown messages not visible to nearby players</strong> — check <code>notify-radius</code> in config (default 20 blocks).</p>
<p><strong>Timer messages sent to entire server</strong> — update to 4.4. Messages are now radius-limited.</p>
<hr>
<h2>Protection Zone Not Working</h2>
<p><strong>Blocks can still be broken near chest:</strong></p>
<ul>
<li>Check <code>chest-protection-zone.enabled: true</code></li>
<li>If <code>use-worldguard: true</code> but WorldGuard isn't installed, the plugin falls back to built-in blocking — check console for errors</li>
</ul>
<p><strong>Zone not removed after chest opens:</strong></p>
<ul>
<li>This is a bug — report with server version and console output</li>
</ul>
<hr>
<h2>Notifications Not Showing</h2>
<p>Players with default permissions on restricted servers (all permissions denied) won't see announcements. Grant:</p>
<pre><code>/lp group default permission set spawnchest.notify.spawn true
/lp group default permission set spawnchest.notify.coordinates true
/lp group default permission set spawnchest.notify.countdown true
/lp group default permission set spawnchest.notify.disappear true
/lp group default permission set spawnchest.notify.bossbar true
</code></pre>
<hr>
<h2>BossBar Not Showing</h2>
<ol>
<li><code>features.bossbar.enabled: true</code> in config</li>
<li>Player has <code>spawnchest.notify.bossbar</code> permission</li>
<li>Run <code>/reloadchestconfig</code> after enabling</li>
</ol>
<p><strong>BossBar visible when it should be hidden</strong> — fixed in 4.4. Both <code>show-countdown</code> and <code>show-active-chest</code> must be false to hide it.</p>
<hr>
<h2>Statistics Not Tracking</h2>
<pre><code>/chestconfig get statistics.enabled
</code></pre>
<p>Check write permissions for <code>statistics.yml</code>:</p>
<pre><code class="language-bash">chmod 644 plugins/SpawnChestPlugin/statistics.yml
</code></pre>
<p>Check disk space: <code>df -h</code></p>
<hr>
<h2>Performance</h2>
<p><strong>TPS drops on chest spawn:</strong></p>
<pre><code class="language-yaml">features:
  effects:
    particles:         false
    chest-beacon-beam: false
  guardians:
    common-count:    1
    rare-count:      2
    legendary-count: 3
</code></pre>
<p>Increase spawn interval: <code>/setchesttimer 1800</code></p>
<p><strong>Particle error in console:</strong></p>
<pre><code>IllegalArgumentException: missing required data class java.lang.Float
</code></pre>
<p>This is fixed in 4.4 — update to resolve.</p>
<hr>
<h2>Language / Encoding Issues</h2>
<p><strong>Weird characters (æ, â, ë)</strong> — language file not saved as UTF-8. Open in VS Code or Notepad++ and convert encoding before saving.</p>
<p><strong>Message shows key instead of text</strong> (e.g. <code>gui.save-button</code>) — key is missing from your language file. Add it manually or delete the file and let the plugin regenerate it.</p>
<p><strong>Wrong language showing:</strong></p>
<pre><code>/chestconfig set language ru
/reloadchestconfig
</code></pre>
<hr>
<h2>Commands Not Working</h2>
<p><strong>"Unknown command"</strong> — another plugin may have the same command. Try the namespaced version:</p>
<pre><code>/spawnchestplugin:chestnow
</code></pre>
<p><strong>Permission denied</strong> — check with LuckPerms:</p>
<pre><code>/lp user &lt;player&gt; permission check spawnchest.admin
/lp user &lt;player&gt; permission set spawnchest.admin true
</code></pre>
<hr>
<h2>Console Error Reference</h2>

Error | Cause | Fix
-- | -- | --
UnsupportedClassVersionError | Java too old | Upgrade to Java 17+
NoClassDefFoundError | Corrupted JAR | Re-download
InvalidConfigurationException | YAML syntax error | Validate config at yamllint.com
IllegalArgumentException: missing required data class Float | Particle API change in 1.21.10+ | Update to 4.4
OutOfMemoryError | Server out of RAM | Increase -Xmx in startup script


<hr>
<h2>Getting Help</h2>
<p>Before asking, gather:</p>
<ol>
<li>Plugin version — check <code>plugins/SpawnChestPlugin/</code> folder name or startup log</li>
<li>Server version — <code>/version</code></li>
<li>Full console error including stack trace (not a screenshot)</li>
<li>Relevant config section</li>
</ol>
<p><strong>Support channels:</strong></p>
<ul>
<li><a href="https://discord.gg/AAZkJBPeva">Discord</a> — quick help</li>
<li><a href="https://github.com/Fragmer2/ChestSpawn/issues">GitHub Issues</a> — bug reports</li>
</ul>
<p><strong>Good bug report:</strong></p>
<pre><code>Plugin: SpawnChestPlugin 4.4
Server: Paper 1.21.11
Java: 21

Issue: /chestnow spawns only 1 chest when chest-count-per-interval is set to 3

Steps:
1. /chestconfig set settings.chest-count-per-interval 3
2. /chestnow
3. Only 1 chest spawns

Console output:
[SpawnChest] Batch spawn: 3 chest(s), 5s apart.
[SpawnChest] Spawn in progress (4s ago)   ← appears for chest 2 and 3
</code></pre></body></html><!--EndFragment-->
</body>
</html># Troubleshooting

## Plugin Not Loading

**Check Java version** — must be 17 or newer:
```bash
java -version
```

Error `UnsupportedClassVersionError` → upgrade Java. Download from [[Adoptium](https://adoptium.net/)](https://adoptium.net/).

**Check server software** — Vanilla does not support plugins. Use Spigot, Paper, or Purpur.

**Corrupted JAR** — if file is 0 KB or download was interrupted, delete and re-download.

**Linux permissions:**
```bash
chmod 644 plugins/SpawnChestPlugin*.jar
chmod 755 plugins/SpawnChestPlugin/
```

---

## Chests Not Spawning

Run these in order:

```
/nextchest          # is the timer still counting?
/chestnow           # force spawn — does it work?
/testchestzone      # do the sample coordinates look valid?
/chestconfig get settings.enabled-worlds
```

**World not in list** — add it:
```
/chestconfig set settings.enabled-worlds [world,your_world]
```

**No valid location found** — spawn zone may be too small or all surfaces excluded:
```yaml
settings:
  spawn-zone:
    min-distance: 200
    max-distance: 5000
    exclude-surfaces:
      water: true
      lava:  true
```

**YAML error** — malformed config prevents loading. Validate at [[yamllint.com](http://www.yamllint.com/)](http://www.yamllint.com/), fix the reported line, then `/reloadchestconfig`.

Common YAML mistakes:
```yaml
# Wrong — tab indentation
	spawn-interval-seconds: 600

# Wrong — missing space after colon
enabled:true

# Correct
enabled: true
spawn-interval-seconds: 600
```

---

## Batch Spawn (3 chests configured, fewer spawn)

Check `chest-count-per-interval`:
```
/chestconfig get settings.chest-count-per-interval
```

If the second or third chest shows "Spawn in progress" warning in console, the batch queue is competing with itself. This is fixed in 4.4 — update if using an older version.

---

## Legendary Items Not Working

```
/chestconfig get legendary-items.enabled
/chestconfig get legendary-items.<item>.enabled
/cooldowns
/chestconfig get abilities.pvp-protection
```

If `pvp-protection: true`, abilities do not trigger against other players — this is intentional.

**Phoenix Feather not resurrecting** — must be in inventory when death occurs. Killed by `/kill` is not protected.

**Master Pickaxe not smelting** — works on Iron, Gold, Copper, Ancient Debris only. Diamond/Emerald/Coal drop normally.

**Void Shovel not digging 3×3** — must hold **Shift** while breaking a diggable block.

**Guardian Bow not homing** — targets must be within `homing-range` blocks of the arrow, and `homing-arrows: true` must be set.

---

## Custom Loot Not Appearing

1. Run `/putintothechest` — is the tier shown as **enabled** (green)?
2. Are there items saved? Check the item count in the main menu.
3. Is the fraction too low? 1/10 of 5 items = 0–1 items per chest.
4. Is the correct tier spawning? Configure all three tiers or adjust chest chances.

---

## Pre-Open Timer Issues

**Chest can be opened immediately** — check `pre-open-timer.enabled: true`.

**Countdown messages not visible to nearby players** — check `notify-radius` in config (default 20 blocks).

**Timer messages sent to entire server** — update to 4.4. Messages are now radius-limited.

---

## Protection Zone Not Working

**Blocks can still be broken near chest:**
- Check `chest-protection-zone.enabled: true`
- If `use-worldguard: true` but WorldGuard isn't installed, the plugin falls back to built-in blocking — check console for errors

**Zone not removed after chest opens:**
- This is a bug — report with server version and console output

---

## Notifications Not Showing

Players with default permissions on restricted servers (all permissions denied) won't see announcements. Grant:
```
/lp group default permission set spawnchest.notify.spawn true
/lp group default permission set spawnchest.notify.coordinates true
/lp group default permission set spawnchest.notify.countdown true
/lp group default permission set spawnchest.notify.disappear true
/lp group default permission set spawnchest.notify.bossbar true
```

---

## BossBar Not Showing

1. `features.bossbar.enabled: true` in config
2. Player has `spawnchest.notify.bossbar` permission
3. Run `/reloadchestconfig` after enabling

**BossBar visible when it should be hidden** — fixed in 4.4. Both `show-countdown` and `show-active-chest` must be false to hide it.

---

## Statistics Not Tracking

```
/chestconfig get statistics.enabled
```

Check write permissions for `statistics.yml`:
```bash
chmod 644 plugins/SpawnChestPlugin/statistics.yml
```

Check disk space: `df -h`

---

## Performance

**TPS drops on chest spawn:**
```yaml
features:
  effects:
    particles:         false
    chest-beacon-beam: false
  guardians:
    common-count:    1
    rare-count:      2
    legendary-count: 3
```

Increase spawn interval: `/setchesttimer 1800`

**Particle error in console:**
```
IllegalArgumentException: missing required data class java.lang.Float
```

This is fixed in 4.4 — update to resolve.

---

## Language / Encoding Issues

**Weird characters (æ, â, ë)** — language file not saved as UTF-8. Open in VS Code or Notepad++ and convert encoding before saving.

**Message shows key instead of text** (e.g. `gui.save-button`) — key is missing from your language file. Add it manually or delete the file and let the plugin regenerate it.

**Wrong language showing:**
```
/chestconfig set language ru
/reloadchestconfig
```

---

## Commands Not Working

**"Unknown command"** — another plugin may have the same command. Try the namespaced version:
```
/spawnchestplugin:chestnow
```

**Permission denied** — check with LuckPerms:
```
/lp user <player> permission check spawnchest.admin
/lp user <player> permission set spawnchest.admin true
```

---

## Console Error Reference

| Error | Cause | Fix |
|---|---|---|
| `UnsupportedClassVersionError` | Java too old | Upgrade to Java 17+ |
| `NoClassDefFoundError` | Corrupted JAR | Re-download |
| `InvalidConfigurationException` | YAML syntax error | Validate config at yamllint.com |
| `IllegalArgumentException: missing required data class Float` | Particle API change in 1.21.10+ | Update to 4.4 |
| `OutOfMemoryError` | Server out of RAM | Increase `-Xmx` in startup script |

---

## Getting Help

Before asking, gather:
1. Plugin version — check `plugins/SpawnChestPlugin/` folder name or startup log
2. Server version — `/version`
3. Full console error including stack trace (not a screenshot)
4. Relevant config section

**Support channels:**
- [[Discord](https://discord.gg/AAZkJBPeva)](https://discord.gg/AAZkJBPeva) — quick help
- [[GitHub Issues](https://github.com/Fragmer2/ChestSpawn/issues)](https://github.com/Fragmer2/ChestSpawn/issues) — bug reports

**Good bug report:**
```
Plugin: SpawnChestPlugin 4.4
Server: Paper 1.21.11
Java: 21

Issue: /chestnow spawns only 1 chest when chest-count-per-interval is set to 3

Steps:
1. /chestconfig set settings.chest-count-per-interval 3
2. /chestnow
3. Only 1 chest spawns

Console output:
[SpawnChest] Batch spawn: 3 chest(s), 5s apart.
[SpawnChest] Spawn in progress (4s ago)   ← appears for chest 2 and 3
```