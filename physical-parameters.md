# 🌡️ Temperature, Conduction, and Resilience Data System

This page explains how temperature-related data is defined, stored, and encoded for blocks, fluids, and biomes in the mod.

---

## 📂 Datapack Locations

Each type of data (temperature, conduction, resilience) is stored in a **datapack** under the following addresses:

| Data Type | Registry | Path |
|------------|-----------|------|
| Block Temperature | `Registries.BLOCK` | `data/crowns/float_map/blocks/temperatures.json` |
| Block Conduction | `Registries.BLOCK` | `data/crowns/float_map/blocks/conduction.json` |
| Block Resilience | `Registries.BLOCK` | `data/crowns/float_map/blocks/resilience.json` |
| Fluid Temperature | `Registries.FLUID` | `data/crowns/float_map/fluids/temperatures.json` |
| Fluid Conduction | `Registries.FLUID` | `data/crowns/float_map/fluids/conduction.json` |
| Fluid Resilience | `Registries.FLUID` | `data/crowns/float_map/fluids/resilience.json` |
| Biome Temperature | `Registries.BIOME` | `data/crowns/float_map/biomes/temperatures.json` |

These are all handled by instances of [`FloatMapDataLoader`](../path/to/FloatMapDataLoader.java):

<html>
<body>
<!--StartFragment--><h2 data-start="2346" data-end="2378">🧊 Section-Level Data Storage</h2>
<p data-start="2380" data-end="2454">Each chunk section (16×16×16 blocks) stores <strong data-start="2424" data-end="2449">local physical values</strong> for:</p>
<ul data-start="2455" data-end="2506">
<li data-start="2455" data-end="2468">
<p data-start="2457" data-end="2468">Temperature</p>
</li>
<li data-start="2469" data-end="2493">
<p data-start="2471" data-end="2493">Conduction coefficient</p>
</li>
<li data-start="2494" data-end="2506">
<p data-start="2496" data-end="2506">Resilience</p>
</li>
</ul>
<p data-start="2508" data-end="2598">Each value type uses a dedicated data layer class optimized for storage and serialization.</p>
<hr data-start="2600" data-end="2603">
<h2 data-start="2605" data-end="2634">🌡️ <code data-start="2612" data-end="2634">TemperatureDataLayer</code></h2>
<h3 data-start="2636" data-end="2647">Purpose</h3>
<p data-start="2648" data-end="2691">Stores temperature per block in <strong data-start="2680" data-end="2690">Kelvin</strong>.</p>
<h3 data-start="2693" data-end="2705">Encoding</h3>
<ul data-start="2706" data-end="2966">
<li data-start="2706" data-end="2775">
<p data-start="2708" data-end="2775">Each block’s temperature is stored as a <strong data-start="2748" data-end="2766">32-bit integer</strong> (<code data-start="2768" data-end="2773">int</code>).</p>
</li>
<li data-start="2776" data-end="2857">
<p data-start="2778" data-end="2857">Value is scaled by <strong data-start="2797" data-end="2832">1e5 (fixed 5-decimal precision)</strong> to retain high accuracy.</p>
</li>
<li data-start="2858" data-end="2966">
<p data-start="2860" data-end="2966">The integer is <strong data-start="2875" data-end="2914">centered around <code data-start="2893" data-end="2912">Integer.MAX_VALUE</code></strong> to avoid negatives and use the full range of <code data-start="2960" data-end="2965">int</code>.</p>
</li>
</ul>
<h3 data-start="2968" data-end="2980">Formulae</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Operation | Formula
-- | --
Encoding | stored = Integer.MAX_VALUE + (int)(temperature * 1e5f)
Decoding | temperature = (stored - Integer.MAX_VALUE) / 1e5f

</div></div>
<p data-start="3327" data-end="3430">This representation ensures extremely fine precision for physical simulation while remaining efficient.</p><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body>
Property | Value
-- | --
Range | ~0 K → ~8000 K
Precision | 0.00001 K
Storage | 4 bytes per block

</body></html><!--EndFragment-->
</body>
</html>