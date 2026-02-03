# ⚔️ Legendary Items Guide

## Overview

Legendary items are powerful weapons and tools with unique abilities. They can be found in **Legendary chests** or obtained with `/getlegendaryitems`.

---

## 🗡️ Dragon Slayer Sword

**Base Item:** Netherite Sword  
**Tier:** Legendary  
**Ability:** Bonus damage + Fire effect

### Stats
- **Base Damage:** 8 (Netherite)
- **Bonus Damage:** +4.0 (configurable)
- **Total Damage:** 12 per hit
- **Cooldown:** 3 seconds

### Enchantments
- Sharpness VI
- Fire Aspect II
- Unbreaking V
- Mending I
- Looting IV
- Sweeping Edge IV (1.11.1+)

### Ability
When attacking an entity:
1. Deals +4 bonus damage
2. Sets target on fire for 5 seconds (100 ticks)
3. Spawns flame particles
4. Plays blaze hurt sound

**Cooldown Message:**
```
⚔️ Dragon Slayer recharging... 2s left
```

### Configuration
```yaml
legendary-items:
  dragon-slayer-sword:
    enabled: true
    bonus-damage: 4.0
    cooldown-ms: 3000
    fire-duration-ticks: 100
    drop-in-chests: true
```

### Tips
- Perfect for boss fights
- Works through armor
- Fire damage continues after hit
- Cooldown prevents spam

---

## ⛏️ Master Pickaxe

**Base Item:** Netherite Pickaxe  
**Tier:** Legendary  
**Ability:** Auto-smelt ores + Double drops

### Stats
- **Mining Speed:** Efficiency VI
- **Durability:** Unbreaking V + Mending
- **Cooldown:** 1 second (per ore)

### Enchantments
- Efficiency VI
- Fortune IV
- Unbreaking V
- Mending I

### Ability
When mining ores:
1. **Auto-smelt:** Iron ore → Iron ingot, Gold ore → Gold ingot
2. **Double drop chance:** 50% chance for 2x ore
3. **No XP loss:** Mining still gives XP
4. Spawns flame particles

**Works on:**
- Iron Ore, Deepslate Iron Ore
- Gold Ore, Deepslate Gold Ore, Nether Gold Ore
- Copper Ore, Deepslate Copper Ore
- Ancient Debris → Netherite Scrap

**Does NOT auto-smelt:**
- Diamond, Emerald, Coal, Redstone, Lapis (they drop as-is)
- Non-ore blocks

### Configuration
```yaml
legendary-items:
  master-pickaxe:
    enabled: true
    cooldown-ms: 1000
    auto-smelt: true
    double-drop-chance: 0.5
    drop-in-chests: true
```

### Tips
- Best for mining trips
- Saves furnace fuel
- Fortune still works on non-smelted ores
- Great with Beacon (Haste II)

---

## 🪓 Titan Axe

**Base Item:** Netherite Axe  
**Tier:** Legendary  
**Abilities:** Tree felling + Combat bonus

### Stats
- **Bonus Damage:** +3.0
- **Tree Cooldown:** 6 seconds
- **Combat Cooldown:** 4 seconds

### Enchantments
- Efficiency VI
- Sharpness V
- Unbreaking V
- Mending I

### Abilities

#### 1. Combat Mode
When attacking entities:
- Deals +3 bonus damage
- Spawns stone particles
- Plays anvil sound
- 4 second cooldown

#### 2. Tree Felling
When breaking logs:
- Cuts entire tree (up to 50 logs)
- Auto-breaks connected leaves (up to 100)
- Leaves decay 1 second later
- 6 second cooldown

**Detects tree blocks:**
- All LOG variants (oak, spruce, birch, jungle, acacia, dark oak, mangrove, cherry)
- All WOOD variants
- Connected LEAVES blocks

### Configuration
```yaml
legendary-items:
  titan-axe:
    enabled: true
    bonus-damage: 3.0
    combat-cooldown-ms: 4000
    tree-cooldown-ms: 6000
    tree-felling: true
    drop-in-chests: true
```

### Tips
- One-shot small trees
- Efficient for clearing forests
- Great for PvP with bonus damage
- Separate cooldowns for combat/tree

---

## 🏹 Guardian Bow

**Base Item:** Bow  
**Tier:** Legendary  
**Ability:** Double shot + Homing arrows

### Stats
- **Arrows per shot:** 2
- **Homing range:** 5 blocks
- **Cooldown:** 2 seconds

### Enchantments
- Power VI
- Infinity I
- Punch II
- Flame I
- Unbreaking V
- Mending I

### Abilities

#### 1. Double Shot
Each shot fires 2 arrows:
- First arrow: normal trajectory
- Second arrow: 10° rotated, fired 1 tick later

#### 2. Homing Arrows
Arrows track nearby enemies:
- Scans 5 blocks radius
- Ignores shooter
- Ignores players (if PvP protection enabled)
- Updates trajectory every tick (1/20 second)
- Lasts 3 seconds (60 ticks)

### Configuration
```yaml
legendary-items:
  guardian-bow:
    enabled: true
    cooldown-ms: 2000
    double-shot: true
    homing-arrows: true
    homing-range: 5.0
    drop-in-chests: true
```

### Tips
- Requires only 1 arrow in inventory (Infinity)
- Homing works on moving targets
- Great for PvE combat
- Double damage potential

---

## 🏔️ Void Shovel

**Base Item:** Netherite Shovel  
**Tier:** Legendary  
**Ability:** 3x3 area digging

### Stats
- **Area size:** 3x3 (configurable)
- **Auto-collect:** Optional
- **Cooldown:** 5 seconds

### Enchantments
- Efficiency VII
- Unbreaking V
- Mending I
- Silk Touch I

### Ability
When **sneaking** and breaking diggable block:
1. Breaks 3x3x2 area (27 blocks max)
2. Auto-collects to inventory (if enabled)
3. Drops excess items if inventory full
4. Spawns portal particles
5. Plays portal sound

**Works on:**
- Dirt, Grass Block, Coarse Dirt, Podzol, Mycelium
- Sand, Red Sand, Gravel
- Clay, Soul Sand, Soul Soil
- Concrete Powder (all colors)
- Farmland

### Configuration
```yaml
legendary-items:
  void-shovel:
    enabled: true
    cooldown-ms: 5000
    area-dig-enabled: true
    area-size: 3
    auto-collect: true
    drop-in-chests: true
```

### Tips
- Hold shift to activate
- Perfect for terraforming
- Use Silk Touch mode
- Clears large areas quickly

---

## ⚡ Storm Hammer

**Base Item:** Netherite Axe  
**Tier:** Legendary  
**Ability:** Lightning strike + Area damage

### Stats
- **Bonus Damage:** +5.0
- **Area Damage:** 4.0 in 3 block radius
- **Cooldown:** 8 seconds

### Enchantments
- Sharpness VI
- Unbreaking V
- Mending I
- Knockback III

### Abilities

#### 1. Direct Hit
- Deals +5 bonus damage
- Summons lightning at target
- Plays thunder sound

#### 2. Area Damage
All entities within 3 blocks:
- Take 4.0 damage
- Ignores attacker
- Ignores target (already took main damage)
- Respects PvP protection

**Effects:**
- Lightning strike (visual)
- Electric spark particles (15 particles)
- Thunder sound

### Configuration
```yaml
legendary-items:
  storm-hammer:
    enabled: true
    bonus-damage: 5.0
    area-damage-amount: 4.0
    area-damage-radius: 3.0
    area-damage: true
    lightning-effect: true
    cooldown-ms: 8000
    drop-in-chests: true
```

### Tips
- Best for mob groups
- Lightning is visual only (no fire)
- Area damage hits through walls
- Long cooldown - use wisely

---

## 🔱 Poseidon's Trident

**Base Item:** Trident  
**Tier:** Legendary  
**Abilities:** Rain aura + Lightning on hit

### Stats
- **Rain radius:** 5 blocks
- **Lightning damage:** 6.0
- **Cooldown:** 10 seconds

### Enchantments
- Impaling V
- Loyalty III
- Channeling I
- Unbreaking V
- Mending I
- Riptide III

### Abilities

#### 1. Rain Aura (Passive)
When holding trident:
- Spawns rain particles in 5 block radius
- Plays rain sound occasionally
- Purely visual effect

#### 2. Lightning Strike (Active)
When hitting entity:
- Summons lightning at target location
- Deals 6.0 bonus damage
- Spawns electric particles
- 10 second cooldown

### Configuration
```yaml
legendary-items:
  poseidon-trident:
    enabled: true
    rain-radius: 5
    lightning-on-hit: true
    lightning-damage: 6.0
    cooldown-ms: 10000
    drop-in-chests: true
```

### Tips
- Works underwater (Impaling)
- Rain effect shows you have it equipped
- Riptide works in rain/water
- Loyalty brings it back

---

## 🪶 Phoenix Feather

**Base Item:** Feather  
**Tier:** Legendary  
**Abilities:** Auto-resurrection + Fire immunity

### Stats
- **Resurrection:** One-time use
- **Fire immunity:** While holding
- **Cooldown:** None (consumed on use)

### Abilities

#### 1. Passive Fire Immunity
While holding feather in hand:
- Fire Resistance effect
- Constant renewal every 2 seconds

#### 2. Auto-Resurrection
When taking lethal damage:
- **Cancels death**
- Restores full health
- Removes fire
- Grants effects:
  - Regeneration III (10 seconds)
  - Fire Resistance I (5 minutes)
  - Absorption III (2 minutes)
- Spawns dragon breath particles
- Plays dragon growl sound
- **Consumes feather**

### Configuration
```yaml
legendary-items:
  phoenix-feather:
    enabled: true
    resurrection: true
    fire-immunity-passive: true
    full-heal-on-resurrect: true
    cooldown-ms: 300000
    drop-in-chests: true
```

### Tips
- Keep in hotbar for quick access
- One feather = one life
- Broadcasts resurrection to server (if enabled)
- Does NOT protect against /kill command

---

## 📖 Wisdom Book

**Base Item:** Enchanted Book  
**Tier:** Legendary  
**Ability:** Mass enchant inventory

### Stored Enchantments
- Mending I
- Unbreaking III
- Protection IV
- Sharpness V
- Efficiency V
- Fortune III
- Looting III

### Ability
**Right-click** to enchant all applicable items in inventory:

**Swords/Axes:**
- Sharpness VI
- Unbreaking V
- Mending I

**Pickaxes/Shovels/Hoes:**
- Efficiency VI
- Fortune IV
- Unbreaking V
- Mending I

**Armor:**
- Protection VI
- Unbreaking V
- Mending I
- Boots: Feather Falling V, Depth Strider III
- Helmet: Aqua Affinity I, Respiration IV

**Bows:**
- Power VI
- Infinity I

### Configuration
```yaml
legendary-items:
  wisdom-book:
    enabled: true
    drop-in-chests: true
```

### Tips
- Enchants multiple items at once
- One use per book
- Stack books for multiple uses
- Shows count of enchanted items

---

## 🍎 Summoner Apple

**Base Item:** Golden Apple  
**Tier:** Special  
**Ability:** Spawn chest on demand

### Stats
- **Drop chance:** 5% in legendary chests
- **Cooldown:** None
- **Does NOT reset timer**

### Ability
**Consume** the apple to:
1. Spawn chest in random location
2. Broadcast to all players
3. Increment statistics
4. Play totem particles
5. Play burp sound

### Configuration
```yaml
summoner-apple:
  enabled: true
  drop-in-chests: true
  drop-chance: 0.05
```

### Tips
- Does NOT count toward spawn timer
- Creates extra chests
- Use for events
- Can be given with `/giveapple`

---

## Item Comparison Table

| Item | Damage | Cooldown | Special Ability |
|------|--------|----------|----------------|
| Dragon Slayer Sword | +4 | 3s | Fire effect |
| Titan Axe | +3 | 4s / 6s | Tree felling |
| Storm Hammer | +5 + 4 AOE | 8s | Lightning + AOE |
| Poseidon's Trident | +6 | 10s | Lightning strike |
| Guardian Bow | 2 arrows | 2s | Homing |
| Master Pickaxe | - | 1s | Auto-smelt |
| Void Shovel | - | 5s | 3x3 dig |
| Phoenix Feather | - | Once | Resurrection |
| Wisdom Book | - | Once | Mass enchant |

---

## PvP Protection

If enabled in config:
```yaml
abilities:
  pvp-protection: true
```

Legendary item abilities **will NOT work** on players:
- No bonus damage
- No fire/lightning effects
- Storm Hammer AOE skips players
- Guardian Bow ignores players

**Purpose:** Prevent legendary items from being too OP in PvP

---

## Obtaining Legendary Items

### Method 1: Legendary Chests
- 15% chance for legendary chest
- Each legendary chest contains 1-3 legendary items
- Random selection

### Method 2: Admin Command
```
/getlegendaryitems
```
Gives all legendary items + 64 arrows

### Method 3: Custom Loot
Configure in `/putintothechest` GUI

---

## Disabling Items

### Disable all legendary items:
```
/togglelegendary
```

### Disable specific item:
```
/togglelegendary dragon-slayer-sword
```

### Via config:
```yaml
legendary-items:
  enabled: false  # Disables all

  dragon-slayer-sword:
    enabled: false  # Disables only this
```

---

## Troubleshooting

**Item not working:**
1. Check if enabled: `/chestconfig get legendary-items.<item>.enabled`
2. Check cooldown: `/cooldowns`
3. Check PvP protection setting

**Item too weak/strong:**
- Adjust damage in config
- Adjust cooldown
- Toggle specific features

**Item not dropping:**
- Check `drop-in-chests: true`
- Check `legendary-items.enabled: true`
- Check chest tier chances