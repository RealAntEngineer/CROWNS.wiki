# 🌡️ Temperature, Conduction, and Resilience Data System

This page explains how temperature-related data is defined, stored, and encoded for blocks, fluids, and biomes in the mod.

---

## 📂 Datapack Locations

Each type of data (temperature, conduction, resilience) is stored in a **datapack** under the following addresses:

| Data Type | Registry | Path |
|------------|-----------|------|
| Block Temperature | `Registries.BLOCK` | `data/<modid>/float_map/blocks/temperatures.json` |
| Block Conduction | `Registries.BLOCK` | `data/<modid>/float_map/blocks/conduction.json` |
| Block Resilience | `Registries.BLOCK` | `data/<modid>/float_map/blocks/resilience.json` |
| Fluid Temperature | `Registries.FLUID` | `data/<modid>/float_map/fluids/temperatures.json` |
| Fluid Conduction | `Registries.FLUID` | `data/<modid>/float_map/fluids/conduction.json` |
| Fluid Resilience | `Registries.FLUID` | `data/<modid>/float_map/fluids/resilience.json` |
| Biome Temperature | `Registries.BIOME` | `data/<modid>/float_map/biomes/temperatures.json` |

These are all handled by instances of [`FloatMapDataLoader`](../path/to/FloatMapDataLoader.java):

```java
public static final FloatMapDataLoader<Block> BLOCK_TEMPERATURES = new FloatMapDataLoader<>(MODID, "blocks/temperatures", Registries.BLOCK);
public static final FloatMapDataLoader<Block> BLOCK_CONDUCTION = new FloatMapDataLoader<>(MODID, "blocks/conduction", Registries.BLOCK);
public static final FloatMapDataLoader<Block> BLOCK_RESILIENCE = new FloatMapDataLoader<>(MODID, "blocks/resilience", Registries.BLOCK);

public static final FloatMapDataLoader<Fluid> FLUID_TEMPERATURES = new FloatMapDataLoader<>(MODID, "fluids/temperatures", Registries.FLUID);
public static final FloatMapDataLoader<Fluid> FLUID_CONDUCTION = new FloatMapDataLoader<>(MODID, "fluids/conduction", Registries.FLUID);
public static final FloatMapDataLoader<Fluid> FLUID_RESILIENCE = new FloatMapDataLoader<>(MODID, "fluids/resilience", Registries.FLUID);

public static final FloatMapDataLoader<Biome> BIOME_TEMPERATURES = new FloatMapDataLoader<>(MODID, "biomes/temperatures", Registries.BIOME);
```

<html>
<body>
<!--StartFragment--><h2 data-start="2408" data-end="2440">🧊 Section-Level Data Storage</h2>
<p data-start="2442" data-end="2516">Each chunk section (16×16×16 blocks) stores <strong data-start="2486" data-end="2511">local physical values</strong> for:</p>
<ul data-start="2517" data-end="2568">
<li data-start="2517" data-end="2530">
<p data-start="2519" data-end="2530">Temperature</p>
</li>
<li data-start="2531" data-end="2555">
<p data-start="2533" data-end="2555">Conduction coefficient</p>
</li>
<li data-start="2556" data-end="2568">
<p data-start="2558" data-end="2568">Resilience</p>
</li>
</ul>
<p data-start="2570" data-end="2660">Each value type uses a dedicated data layer class optimized for storage and serialization.</p>
<hr data-start="2662" data-end="2665">
<h2 data-start="2667" data-end="2696">🌡️ <code data-start="2674" data-end="2696">TemperatureDataLayer</code></h2>
<h3 data-start="2698" data-end="2709">Purpose</h3>
<p data-start="2710" data-end="2749">Stores temperature per block in Kelvin.</p>
<h3 data-start="2751" data-end="2763">Encoding</h3>
<ul data-start="2764" data-end="3024">
<li data-start="2764" data-end="2833">
<p data-start="2766" data-end="2833">Each block’s temperature is stored as a <strong data-start="2806" data-end="2824">32-bit integer</strong> (<code data-start="2826" data-end="2831">int</code>).</p>
</li>
<li data-start="2834" data-end="2915">
<p data-start="2836" data-end="2915">Value is scaled by <strong data-start="2855" data-end="2890">1e5 (fixed 5-decimal precision)</strong> to retain high accuracy.</p>
</li>
<li data-start="2916" data-end="3024">
<p data-start="2918" data-end="3024">The integer is <strong data-start="2933" data-end="2972">centered around <code data-start="2951" data-end="2970">Integer.MAX_VALUE</code></strong> to avoid negatives and use the full range of <code data-start="3018" data-end="3023">int</code>.</p>
</li>
</ul>
<h3 data-start="3026" data-end="3038">Formulae</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Operation | Formula
-- | --
Encoding | stored = Integer.MAX_VALUE + (int)(temperature * 1e5f)
Decoding | temperature = (stored - Integer.MAX_VALUE) / 1e5f

</div></div>
<hr data-start="5507" data-end="5510">
<h2 data-start="5512" data-end="5541">🧩 Example JSON (Datapack)</h2>
<pre class="overflow-visible!" data-start="5543" data-end="5705"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"replace"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-literal"><span class="hljs-keyword">false</span></span></span><span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"values"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
    </span><span><span class="hljs-attr">"#minecraft:stone_ore_replaceables"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">295.15</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"minecraft:lava"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">4000.0</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"minecraft:water"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">293.15</span></span><span>
  </span><span><span class="hljs-punctuation">}</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<p data-start="5707" data-end="5876"><code data-start="5707" data-end="5710">#</code> denotes a tag reference.<br data-start="5735" data-end="5738">
Values are floats representing temperature in Kelvin, conduction coefficient, or resilience factor depending on which file they appear in.</p>
<hr data-start="5878" data-end="5881">
<h2 data-start="5883" data-end="5894">📘 Notes</h2>
<ul data-start="5896" data-end="6117">
<li data-start="5896" data-end="5965">
<p data-start="5898" data-end="5965">All float map data can use <strong data-start="5925" data-end="5933">tags</strong> or <strong data-start="5937" data-end="5962">direct registry names</strong>.</p>
</li>
<li data-start="5966" data-end="6035">
<p data-start="5968" data-end="6035">Each file can set <code data-start="5986" data-end="6003">"replace": true</code> to override inherited values.</p>
</li>
<li data-start="6036" data-end="6117">
<p data-start="6038" data-end="6117">These systems are fully synchronized across server/client and chunk boundaries.</p>
</li>
</ul>
<hr data-start="6119" data-end="6122">
<p data-start="6124" data-end="6176"><strong data-start="6124" data-end="6141">Last updated:</strong> <em data-start="6142" data-end="6156">October 2025</em><br data-start="6156" data-end="6159">
<strong data-start="6159" data-end="6170">Author:</strong> <code data-start="6171" data-end="6176">Rae</code></p><!--EndFragment-->
</body>
</html>