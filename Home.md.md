# SpawnChestPlugin - Complete Documentation

![Version](https://img.shields.io/badge/version-4.3-blue)
![Minecraft](https://img.shields.io/badge/minecraft-1.18--1.21.x-green)
![Language](https://img.shields.io/badge/languages-10-orange)

## Welcome!

SpawnChestPlugin is an advanced Minecraft plugin that spawns treasure chests at random locations with customizable loot, guardians, and legendary items. Perfect for survival servers, events, and PvP gameplay!

## Key Features

* **Random Chest Spawning** — Chests spawn automatically at configurable intervals
* **Three Tier System** — Common, Rare, and Legendary chests with different loot
* **Guardian Protection** — Mobs spawn to guard the chests
* **9 Legendary Items** — Unique weapons and tools with special abilities
* **Custom Loot System** — Create your own loot tables with GUI editor
* **10 Languages** — Full localization support
* **Statistics & Achievements** — Track player progress
* **Summoner Apple** — Special item to spawn chests on demand
* **Particle Effects** — Beautiful visual effects for chest spawns
* **BossBar** — Optional HUD timer showing next spawn or active chest location *(new in 4.3)*
* **Protection Plugin Integration** — WorldGuard, GriefPrevention, GriefDefender, Lands *(new in 4.3)*
* **Notification Permissions** — Fine-grained control over who sees announcements *(new in 4.3)*

## What's new in 4.3

### Protection plugin integration
Chests no longer spawn inside claimed or protected territories. The plugin automatically detects and integrates with **WorldGuard**, **GriefPrevention**, **GriefDefender**, and **Lands** — no extra configuration required beyond having one of them installed.

### Notification permissions
All broadcasts (spawn announcement, coordinates, countdown, disappear) now respect individual permission nodes (`spawnchest.notify.*`). This fixes the common issue on servers where all permissions are denied by default and only operators see announcements.

### BossBar (disabled by default)
An optional BossBar shows a countdown to the next chest while idle, and switches to showing the active chest's tier, coordinates, and time until despawn once a chest spawns. Enable with `features.bossbar.enabled: true` in `config.yml`.

## Documentation Sections

1. **[[Installation](https://github.com/Fragmer2/ChestSpawn/wiki/Installation.md)](https://github.com/Fragmer2/ChestSpawn/wiki/Installation.md)** — How to install and setup
2. **[[Configuration](https://github.com/Fragmer2/ChestSpawn/wiki/Configuration.md)](https://github.com/Fragmer2/ChestSpawn/wiki/Configuration.md)** — All config options explained
3. **[[Commands](https://github.com/Fragmer2/ChestSpawn/wiki/Commands.md)](https://github.com/Fragmer2/ChestSpawn/wiki/Commands.md)** — Complete command reference
4. **[[Permissions](https://github.com/Fragmer2/ChestSpawn/wiki/Permissions.md)](https://github.com/Fragmer2/ChestSpawn/wiki/Permissions.md)** — Permission nodes
5. **[[Legendary Items](https://github.com/Fragmer2/ChestSpawn/wiki/Legendary%E2%80%90Items.md)](https://github.com/Fragmer2/ChestSpawn/wiki/Legendary%E2%80%90Items.md)** — All legendary items and abilities
6. **[[Custom Loot](https://github.com/Fragmer2/ChestSpawn/wiki/Custom%E2%80%90Loot.md)](https://github.com/Fragmer2/ChestSpawn/wiki/Custom%E2%80%90Loot.md)** — How to create custom loot tables
7. **[[Statistics](https://github.com/Fragmer2/ChestSpawn/wiki/Statistics.md)](https://github.com/Fragmer2/ChestSpawn/wiki/Statistics.md)** — Player stats and achievements
8. **[[Language Files](https://github.com/Fragmer2/ChestSpawn/wiki/Language%E2%80%90Files.md)](https://github.com/Fragmer2/ChestSpawn/wiki/Language%E2%80%90Files.md)** — Multi-language support
9. **[[API](https://github.com/Fragmer2/ChestSpawn/wiki/API.md)](https://github.com/Fragmer2/ChestSpawn/wiki/API.md)** — For developers
10. **[[FAQ](https://github.com/Fragmer2/ChestSpawn/wiki/FAQ.md)](https://github.com/Fragmer2/ChestSpawn/wiki/FAQ.md)** — Frequently asked questions
11. **[[Troubleshooting](https://github.com/Fragmer2/ChestSpawn/wiki/Troubleshooting.md)](https://github.com/Fragmer2/ChestSpawn/wiki/Troubleshooting.md)** — Common issues and solutions

## Quick Start

1. Download the plugin JAR file
2. Place it in your server's `plugins` folder
3. Restart the server
4. Edit `/plugins/SpawnChestPlugin/config.yml`
5. Use `/reloadchestconfig` to reload
6. First chest will spawn in 30 seconds!

## Support

* **Issues:** [[GitHub Issues](https://github.com/Fragmer2/ChestSpawn/issues)](https://github.com/Fragmer2/ChestSpawn/issues)
* **Discord:** [[Join our Discord](https://discord.gg/AAZkJBPeva)](https://discord.gg/AAZkJBPeva)
* **SpigotMC:** [[Plugin Page](https://www.spigotmc.org/resources/chest-spawn.132335/)](https://www.spigotmc.org/resources/chest-spawn.132335/)
* **Modrinth:** [[Plugin Page](https://modrinth.com/plugin/chest-spawn)](https://modrinth.com/plugin/chest-spawn)

## License

This plugin is released under MIT

---

**Last Updated:** April 2026
**Plugin Version:** 4.3
**Minecraft Version:** 1.18 – 1.21.x