<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Custom Loot System Guide</h1>
<h2>Overview</h2>
<p>The Custom Loot System lets you build your own loot tables for each chest tier using an in-game GUI. No YAML editing required.</p>
<hr>
<h2>Opening the Editor</h2>
<pre><code>/putintothechest
</code></pre>
<p><strong>Aliases:</strong> <code>/customloot</code> · <code>/chestloot</code> · <code>/editloot</code><br>
<strong>Permission:</strong> <code>spawnchest.admin</code></p>
<p>Opens the <strong>Main Menu</strong> with three tier icons — Common, Rare, and Legendary. Click any tier to edit its loot table.</p>
<hr>
<h2>Edit Menu Layout</h2>
<h3>Single Chest (27 slots)</h3>
<pre><code>┌──────────────────────────────────────────┐
│  0   1   2   3   4   5   6   7   8       │  Row 1: Items
│  9  10  11  12  13  14  15  16  17       │  Row 2: Items
├──────────────────────────────────────────┤
│ [◀] [▶] [📄] [▶] [💾] [⬅] [🚫]         │  Controls
└──────────────────────────────────────────┘
  Type   -  Info  +  Save Back Reset
</code></pre>
<h3>Double Chest (54 slots)</h3>
<pre><code>┌──────────────────────────────────────────┐
│  Rows 1–5: Items (45 slots)              │
├──────────────────────────────────────────┤
│ Controls (9 slots)                       │
└──────────────────────────────────────────┘
</code></pre>
<hr>
<h2>Control Buttons</h2>
<h3>Chest Type Toggle — Slot 1</h3>
<p>Switches between Single (27 slots, 18-item area) and Double (54 slots, 45-item area).</p>
<p><strong>Single → Double:</strong> All items carry over to the larger chest.</p>
<p><strong>Double → Single:</strong> First 18 items stay. Any remaining items drop at your feet with a message showing how many dropped.</p>
<p>Settings (fraction and chest type preference) are always preserved through size changes.</p>
<hr>
<h3>Fraction Decrease — Slot 3</h3>
<p>Moves the drop rate down: <code>All → 1/2 → 1/3 → 1/4 → … → 1/10</code></p>
<hr>
<h3>Fraction Display — Slot 4</h3>
<p>Shows the current drop rate. Click-through only, not interactive.</p>
<hr>
<h3>Fraction Increase — Slot 5</h3>
<p>Moves the drop rate up: <code>1/10 → … → 1/3 → 1/2 → All</code></p>
<hr>
<h3>Save — Slot 6</h3>
<p>Saves all items from the chest area, enables custom loot for this tier, then returns to the main menu.</p>
<pre><code>Saved 15 items for common chests.
</code></pre>
<hr>
<h3>Back — Slot 7</h3>
<p>Returns to the main menu without saving.</p>
<hr>
<h3>Reset — Slot 8</h3>
<p>Opens a two-step confirmation flow before clearing items.</p>
<hr>
<h2>Reset Confirmation</h2>
<h3>Step 1 — First Warning</h3>
<p>Shows tier name, current item count, and a reminder that chest type and fraction are preserved. Options: <strong>Continue</strong> or <strong>Cancel</strong>.</p>
<h3>Step 2 — Final Confirmation</h3>
<p>Last chance. Confirms that all items will be deleted (dropped at your feet) and custom loot disabled. Options: <strong>Confirm</strong> or <strong>Cancel</strong>.</p>
<p><strong>What gets reset:</strong></p>
<ul>
<li>All saved items (dropped at your location)</li>
<li>Custom loot enabled status</li>
</ul>
<p><strong>What is preserved:</strong></p>
<ul>
<li>Chest type (single / double)</li>
<li>Item fraction setting</li>
</ul>
<hr>
<h2>Adding Items</h2>
<h3>Method 1 — Click from inventory</h3>
<p>Click an item in your inventory while the edit menu is open. It moves into the chest area.</p>
<h3>Method 2 — Shift-click</h3>
<p>Shift-click an item in your inventory. It moves to the first empty slot in the chest area automatically.</p>
<p><strong>All item properties are preserved:</strong></p>
<ul>
<li>Enchantments</li>
<li>Custom names and lore</li>
<li>Custom model data</li>
<li>NBT data</li>
<li>Durability / damage value</li>
</ul>
<hr>
<h2>Item Fraction System</h2>
<p>When a chest spawns the plugin:</p>
<ol>
<li>Takes all saved items from your loot table</li>
<li>Shuffles them randomly</li>
<li>Picks the configured fraction</li>
<li>Places those items in the chest</li>
</ol>
<h3>Fraction Examples</h3>

Saved Items | Fraction | Items per Chest
-- | -- | --
30 | All | 30
30 | 1/2 | 15
30 | 1/3 | 10
30 | 1/4 | 7–8
30 | 1/10 | 3


<hr>
<h2>Best Practices</h2>
<p><strong>Balance quantities.</strong> Avoid stacking 64 of every valuable item. Mix 1–5 high-value items with a larger filler pool.</p>
<p><strong>Mix item categories.</strong> A chest with only diamonds is boring and unbalanced. Aim for weapons, armor, tools, food, materials, and potions.</p>
<p><strong>Use fractions for variety.</strong> A pool of 30 items with 1/3 fraction means each spawn feels different. Players have a reason to open more than one chest.</p>
<p><strong>Test before events.</strong> Save your loot table, run <code>/chestnow</code>, and open the chest to see what spawns. Adjust fraction or item counts as needed.</p>
<hr>
<h2>Example Loot Tables</h2>
<h3>Balanced Common Chest</h3>
<p><strong>Type:</strong> Single · <strong>Fraction:</strong> 1/2 · <strong>Pool size:</strong> 18</p>
<p>Weapons, iron armor, basic tools, food, common materials, a few ender pearls.</p>
<h3>Rich Rare Chest</h3>
<p><strong>Type:</strong> Double · <strong>Fraction:</strong> 1/3 · <strong>Pool size:</strong> 45</p>
<p>Enchanted diamond gear, potions of Strength/Speed, golden apples, netherite scrap, elytra, totem of undying, enchanted books.</p>
<h3>OP Legendary Chest</h3>
<p><strong>Type:</strong> Double · <strong>Fraction:</strong> All · <strong>Pool size:</strong> 30</p>
<p>All nine legendary items, netherite ingots, enchanted golden apples, max-enchanted netherite armor, Summoner Apples, totems.</p>
<hr>
<h2>Troubleshooting</h2>
<p><strong>Items not appearing in spawned chest</strong></p>
<ol>
<li>Did you click Save?</li>
<li>Is the tier shown as enabled (green) in the main menu?</li>
<li>Is the fraction too low? 1/10 of 5 items = 0–1 items.</li>
</ol>
<p><strong>Cannot place items in the edit area</strong></p>
<ol>
<li>Make sure you are clicking inside the item area, not the control row.</li>
<li>Check if the area is full (18 slots for single, 45 for double).</li>
</ol>
<p><strong>Items dropped on chest type change</strong>
This is expected when switching from Double to Single. Items that do not fit drop at your feet.</p>
<p><strong>Reset did not work</strong>
Both confirmation steps must be completed. Check <code>custom_loot.yml</code> — the items list should be empty after a successful reset.</p>
<hr>
<h2>Manual YAML Editing</h2>
<p><strong>File:</strong> <code>plugins/SpawnChestPlugin/custom_loot.yml</code></p>
<pre><code class="language-yaml">common:
  enabled: true
  double-chest: false
  item-fraction: "one-third"
  items:
    - ==: org.bukkit.inventory.ItemStack
      v: 3700
      type: DIAMOND_SWORD
      meta:
        ==: ItemMeta
        meta-type: UNSPECIFIC
        display-name: "§cCustom Sword"
        enchants:
          DAMAGE_ALL: 5

rare:
  enabled: false
  double-chest: true
  item-fraction: "one-half"
  items: []

legendary:
  enabled: true
  double-chest: true
  item-fraction: "all"
  items: []
</code></pre>
<p>Manual editing is complex and error-prone. Use the GUI whenever possible.</p>
<hr>
<h2>FAQ</h2>
<p><strong>Can I configure each tier separately?</strong><br>
Yes. Common, Rare, and Legendary each have their own independent loot table.</p>
<p><strong>Do I need to reload after saving?</strong><br>
No. Changes apply immediately.</p>
<p><strong>Can I use items from other plugins?</strong><br>
Yes. Any item in your inventory can be added, including items with custom plugin data.</p>
<p><strong>Is there a maximum pool size?</strong><br>
Single chest: 18 items. Double chest: 45 items.</p>
<p><strong>Can I copy loot tables between servers?</strong><br>
Yes. Copy <code>custom_loot.yml</code> to the other server.</p>
<p><strong>What happens to already-spawned chests after I change the loot?</strong><br>
Existing spawned chests keep the loot they already have. Only new spawns use the updated table.</p></body></html><!--EndFragment-->
</body>
</html>