<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Legendary Items Guide</h1>
<p>Nine unique items with special abilities. Found in Legendary chests, or obtained via <code>/getlegendaryitems</code>. All items include Mending and max-level enchantments.</p>
<p>All damage values, cooldowns, and abilities are configurable in <code>config.yml</code>. Disable the entire system with <code>legendary-items.enabled: false</code>, or disable individual items with their own <code>enabled</code> flag.</p>
<hr>
<h2>Dragon Slayer Sword</h2>
<p><strong>Base item:</strong> Netherite Sword</p>
<p><strong>Ability:</strong> Bonus damage + ignites the target on hit.</p>
<p><strong>Enchantments:</strong> Sharpness VI · Fire Aspect II · Unbreaking V · Mending · Looting IV · Sweeping Edge IV</p>
<h3>How it works</h3>
<p>Each hit:</p>
<ol>
<li>Deals bonus damage (default +4 hearts)</li>
<li>Sets the target on fire (default 5 seconds)</li>
<li>Spawns flame particles at impact</li>
</ol>
<p>Cooldown: 3 seconds between activations.</p>
<h3>Configuration</h3>
<pre><code class="language-yaml">legendary-items:
  dragon-slayer-sword:
    enabled: true
    bonus-damage: 4.0
    fire-duration-ticks: 100   # 5 seconds
    cooldown-ms: 3000
</code></pre>
<hr>
<h2>Master Pickaxe</h2>
<p><strong>Base item:</strong> Netherite Pickaxe</p>
<p><strong>Ability:</strong> Auto-smelts mined ores. 50% chance for double drops.</p>
<p><strong>Enchantments:</strong> Efficiency VI · Fortune IV · Unbreaking V · Mending</p>
<h3>How it works</h3>
<p>When mining ores the block is immediately converted to its smelted product:</p>

Ore | Result
-- | --
Iron Ore / Deepslate Iron Ore | Iron Ingot
Gold Ore / Deepslate Gold Ore / Nether Gold Ore | Gold Ingot
Copper Ore / Deepslate Copper Ore | Copper Ingot
Ancient Debris | Netherite Scrap


<hr>
<h2>PvP Protection</h2>
<p>When <code>abilities.pvp-protection: true</code> (default), legendary item abilities do not trigger against other players — no bonus damage, no fire/lightning, no AoE. Items still deal their base Minecraft damage.</p>
<p>Set to <code>false</code> to enable full PvP with legendary items.</p>
<pre><code class="language-yaml">abilities:
  pvp-protection: true
</code></pre>
<hr>
<h2>Obtaining Legendary Items</h2>
<ul>
<li><strong>Legendary chests</strong> (15% spawn chance) — contain 1–3 random legendary items</li>
<li><code>/getlegendaryitems</code> — admin command, gives all items plus one of each apple</li>
<li><code>/putintothechest</code> — add specific items to custom loot tables</li>
</ul>
<hr>
<h2>Disabling Items</h2>
<pre><code>/togglelegendary                        # toggle all at once
/togglelegendary dragon-slayer-sword    # toggle one item
</code></pre>
<p>Or in config:</p>
<pre><code class="language-yaml">legendary-items:
  enabled: false                        # disables all

  dragon-slayer-sword:
    enabled: false                      # disables only this one
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<p><strong>Item ability not activating</strong></p>
<ol>
<li><code>/chestconfig get legendary-items.&lt;item&gt;.enabled</code></li>
<li><code>/cooldowns</code> — check if on cooldown</li>
<li><code>/chestconfig get abilities.pvp-protection</code> — if true, abilities skip players</li>
</ol>
<p><strong>Item not dropping in chests</strong></p>
<ul>
<li>The item must be enabled</li>
<li><code>legendary-items.enabled: true</code> in config</li>
<li>Item drops are controlled by the custom loot system if you have it configured — check <code>/putintothechest</code></li>
</ul></body></html><!--EndFragment-->
</body>
</html>