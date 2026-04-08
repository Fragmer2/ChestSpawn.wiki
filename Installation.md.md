<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Installation Guide</h1>
<h2>Requirements</h2>

  |  
-- | --
Minecraft | Java Edition 1.18 or newer (including 26.1 / 26.1.1)
Server software | Spigot · Paper · Purpur · Pufferfish · Folia
Java | 17 or newer


<hr>
<h2>Step 1 — Download</h2>
<p>Get the latest <code>SpawnChestPlugin-X.X.X.jar</code> from any of these:</p>
<ul>
<li><a href="https://modrinth.com/plugin/chest-spawn">Modrinth</a></li>
<li><a href="https://www.spigotmc.org/resources/chest-spawn.132335/">SpigotMC</a></li>
<li><a href="https://github.com/Fragmer2/ChestSpawn/releases">GitHub Releases</a></li>
</ul>
<hr>
<h2>Step 2 — Install</h2>
<ol>
<li>Stop the server</li>
<li>Copy the JAR into your <code>plugins/</code> folder</li>
<li>Start the server</li>
</ol>
<hr>
<h2>Step 3 — First Launch</h2>
<p>On first start the plugin generates all its files automatically:</p>
<pre><code>plugins/SpawnChestPlugin/
├── config.yml          Main configuration
├── custom_loot.yml     Custom loot tables (managed by GUI)
├── timer.txt           Spawn timer state
├── statistics.yml      Player statistics
└── lang/
    ├── en.yml
    ├── ru.yml
    ├── ua.yml
    ├── es.yml
    ├── de.yml
    ├── fr.yml
    ├── zh.yml
    ├── pt.yml
    ├── pl.yml
    └── it.yml
</code></pre>
<hr>
<h2>Step 4 — Configure</h2>
<p>Open <code>plugins/SpawnChestPlugin/config.yml</code> and set the basics:</p>
<pre><code class="language-yaml">language: en    # en  ru  ua  es  de  fr  zh  pt  pl  it

settings:
  spawn-interval-seconds: 14400   # 4 hours between chests
  chest-count-per-interval: 1     # how many chests per spawn
  chest-disappear-minutes: 30

  spawn-zone:
    min-distance: 400
    max-distance: 2000

  enabled-worlds:
    - "world"
</code></pre>
<hr>
<h2>Step 5 — Apply Changes</h2>
<pre><code>/reloadchestconfig
</code></pre>
<hr>
<h2>Step 6 — Test</h2>
<pre><code>/chestnow          # spawn a chest immediately
/testchestzone     # preview 5 random spawn coordinates
/nextchest         # check time until next scheduled spawn
</code></pre>
<hr>
<h2>Step 7 — Set Up Custom Loot (Optional)</h2>
<pre><code>/putintothechest
</code></pre>
<p>Drag items into the GUI, set the drop rate, and click Save. No YAML editing required.</p>
<hr>
<h2>Verification Checklist</h2>
<ol>
<li>Console shows <code>[SpawnChest] SpawnChestPlugin v4.4 enabled.</code></li>
<li><code>/chestnow</code> spawns a chest</li>
<li>Chest contains loot when opened</li>
<li><code>/nextchest</code> shows a countdown</li>
</ol>
<hr>
<h2>Updating</h2>
<ol>
<li>Stop the server</li>
<li>Back up <code>plugins/SpawnChestPlugin/</code></li>
<li>Replace the old JAR with the new one</li>
<li>Start the server</li>
</ol>
<p>Config files are always preserved between updates. New config keys are added automatically with their defaults on first run after an update.</p>
<hr>
<h2>Recommended Optional Setup</h2>
<h3>LuckPerms — notification permissions</h3>
<p>On servers where all permissions are denied by default, grant the notify nodes to the default group so players see chest announcements:</p>
<pre><code>/lp group default permission set spawnchest.notify.spawn true
/lp group default permission set spawnchest.notify.coordinates true
/lp group default permission set spawnchest.notify.countdown true
/lp group default permission set spawnchest.notify.disappear true
/lp group default permission set spawnchest.notify.bossbar true
</code></pre>
<h3>BossBar</h3>
<p>Disabled by default. Enable in config and restart or reload:</p>
<pre><code class="language-yaml">features:
  bossbar:
    enabled: true
</code></pre>
<h3>Protection plugins (WorldGuard, GriefPrevention, GriefDefender, Lands)</h3>
<p>No setup needed — the plugin detects them automatically at startup and skips claimed/protected locations when searching for spawn coordinates.</p>
<hr>
<h2>Troubleshooting</h2>
<p><strong>Chest doesn't spawn with <code>/chestnow</code></strong></p>
<ul>
<li>Check console for errors</li>
<li>Run <code>/testchestzone</code> to verify zone coordinates look valid</li>
<li>Make sure your world is listed in <code>enabled-worlds</code></li>
</ul>
<p><strong>Plugin fails to load</strong></p>
<ul>
<li>Java version? Run <code>java -version</code> in terminal — must be 17+</li>
<li>Re-download the JAR in case it's corrupted</li>
</ul>
<p><strong>Players don't see announcements</strong></p>
<ul>
<li>Grant <code>spawnchest.notify.spawn</code> to the default group (see LuckPerms section above)</li>
</ul>
<hr>
<h2>Next Steps</h2>
<ul>
<li><a href="https://github.com/Fragmer2/ChestSpawn/wiki/Configuration.md">Configuration</a> — all config options explained</li>
<li><a href="https://github.com/Fragmer2/ChestSpawn/wiki/Commands.md">Commands</a> — complete command reference</li>
<li><a href="https://github.com/Fragmer2/ChestSpawn/wiki/Permissions.md">Permissions</a> — permission nodes</li>
<li><a href="https://github.com/Fragmer2/ChestSpawn/wiki/Custom%E2%80%90Loot.md">Custom Loot</a> — GUI loot editor guide</li>
<li><a href="https://github.com/Fragmer2/ChestSpawn/wiki/FAQ.md">FAQ</a> — common questions</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Installation Guide

## Requirements

| | |
|---|---|
| Minecraft | Java Edition 1.18 or newer (including 26.1 / 26.1.1) |
| Server software | Spigot · Paper · Purpur · Pufferfish · Folia |
| Java | 17 or newer |

---

## Step 1 — Download

Get the latest `SpawnChestPlugin-X.X.X.jar` from any of these:

- [[Modrinth](https://modrinth.com/plugin/chest-spawn)](https://modrinth.com/plugin/chest-spawn)
- [[SpigotMC](https://www.spigotmc.org/resources/chest-spawn.132335/)](https://www.spigotmc.org/resources/chest-spawn.132335/)
- [[GitHub Releases](https://github.com/Fragmer2/ChestSpawn/releases)](https://github.com/Fragmer2/ChestSpawn/releases)

---

## Step 2 — Install

1. Stop the server
2. Copy the JAR into your `plugins/` folder
3. Start the server

---

## Step 3 — First Launch

On first start the plugin generates all its files automatically:

```
plugins/SpawnChestPlugin/
├── config.yml          Main configuration
├── custom_loot.yml     Custom loot tables (managed by GUI)
├── timer.txt           Spawn timer state
├── statistics.yml      Player statistics
└── lang/
    ├── en.yml
    ├── ru.yml
    ├── ua.yml
    ├── es.yml
    ├── de.yml
    ├── fr.yml
    ├── zh.yml
    ├── pt.yml
    ├── pl.yml
    └── it.yml
```

---

## Step 4 — Configure

Open `plugins/SpawnChestPlugin/config.yml` and set the basics:

```yaml
language: en    # en  ru  ua  es  de  fr  zh  pt  pl  it

settings:
  spawn-interval-seconds: 14400   # 4 hours between chests
  chest-count-per-interval: 1     # how many chests per spawn
  chest-disappear-minutes: 30

  spawn-zone:
    min-distance: 400
    max-distance: 2000

  enabled-worlds:
    - "world"
```

---

## Step 5 — Apply Changes

```
/reloadchestconfig
```

---

## Step 6 — Test

```
/chestnow          # spawn a chest immediately
/testchestzone     # preview 5 random spawn coordinates
/nextchest         # check time until next scheduled spawn
```

---

## Step 7 — Set Up Custom Loot (Optional)

```
/putintothechest
```

Drag items into the GUI, set the drop rate, and click Save. No YAML editing required.

---

## Verification Checklist

1. Console shows `[SpawnChest] SpawnChestPlugin v4.4 enabled.`
2. `/chestnow` spawns a chest
3. Chest contains loot when opened
4. `/nextchest` shows a countdown

---

## Updating

1. Stop the server
2. Back up `plugins/SpawnChestPlugin/`
3. Replace the old JAR with the new one
4. Start the server

Config files are always preserved between updates. New config keys are added automatically with their defaults on first run after an update.

---

## Recommended Optional Setup

### LuckPerms — notification permissions

On servers where all permissions are denied by default, grant the notify nodes to the default group so players see chest announcements:

```
/lp group default permission set spawnchest.notify.spawn true
/lp group default permission set spawnchest.notify.coordinates true
/lp group default permission set spawnchest.notify.countdown true
/lp group default permission set spawnchest.notify.disappear true
/lp group default permission set spawnchest.notify.bossbar true
```

### BossBar

Disabled by default. Enable in config and restart or reload:

```yaml
features:
  bossbar:
    enabled: true
```

### Protection plugins (WorldGuard, GriefPrevention, GriefDefender, Lands)

No setup needed — the plugin detects them automatically at startup and skips claimed/protected locations when searching for spawn coordinates.

---

## Troubleshooting

**Chest doesn't spawn with `/chestnow`**
- Check console for errors
- Run `/testchestzone` to verify zone coordinates look valid
- Make sure your world is listed in `enabled-worlds`

**Plugin fails to load**
- Java version? Run `java -version` in terminal — must be 17+
- Re-download the JAR in case it's corrupted

**Players don't see announcements**
- Grant `spawnchest.notify.spawn` to the default group (see LuckPerms section above)

---

## Next Steps

- [[Configuration](https://github.com/Fragmer2/ChestSpawn/wiki/Configuration.md)](https://github.com/Fragmer2/ChestSpawn/wiki/Configuration.md) — all config options explained
- [[Commands](https://github.com/Fragmer2/ChestSpawn/wiki/Commands.md)](https://github.com/Fragmer2/ChestSpawn/wiki/Commands.md) — complete command reference
- [[Permissions](https://github.com/Fragmer2/ChestSpawn/wiki/Permissions.md)](https://github.com/Fragmer2/ChestSpawn/wiki/Permissions.md) — permission nodes
- [[Custom Loot](https://github.com/Fragmer2/ChestSpawn/wiki/Custom%E2%80%90Loot.md)](https://github.com/Fragmer2/ChestSpawn/wiki/Custom%E2%80%90Loot.md) — GUI loot editor guide
- [[FAQ](https://github.com/Fragmer2/ChestSpawn/wiki/FAQ.md)](https://github.com/Fragmer2/ChestSpawn/wiki/FAQ.md) — common questions