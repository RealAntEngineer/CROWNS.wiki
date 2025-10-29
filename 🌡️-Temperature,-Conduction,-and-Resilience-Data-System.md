<html lang="en">
</head>
<body>
  <p>This page explains how temperature-related data is defined, stored, and encoded for blocks, fluids, and biomes in the mod.</p> 

  <hr/>
  <h2>📂 Datapack Locations</h2>
  <p>Each type of data (temperature, conduction, resilience) is stored in a datapack under the following addresses:</p>

  <table>
    <thead>
      <tr><th>Data Type</th><th>Registry</th><th>Path</th></tr>
    </thead>
    <tbody>
      <tr><td>Block Temperature</td><td><code>Registries.BLOCK</code></td><td><code>data/crowns/float_map/blocks/temperatures.json</code></td></tr>
      <tr><td>Block Conduction</td><td><code>Registries.BLOCK</code></td><td><code>data/crowns/float_map/blocks/conduction.json</code></td></tr>
      <tr><td>Block Resilience</td><td><code>Registries.BLOCK</code></td><td><code>data/crowns/float_map/blocks/resilience.json</code></td></tr>
      <tr><td>Fluid Temperature</td><td><code>Registries.FLUID</code></td><td><code>data/crowns/float_map/fluids/temperatures.json</code></td></tr>
      <tr><td>Fluid Conduction</td><td><code>Registries.FLUID</code></td><td><code>data/crowns/float_map/fluids/conduction.json</code></td></tr>
      <tr><td>Fluid Resilience</td><td><code>Registries.FLUID</code></td><td><code>data/crowns/float_map/fluids/resilience.json</code></td></tr>
      <tr><td>Biome Temperature</td><td><code>Registries.BIOME</code></td><td><code>data/crowns/float_map/biomes/temperatures.json</code></td></tr>
    </tbody>
  </table>

  <p>These are all handled by instances of <code>FloatMapDataLoader</code>:</p>

 <h2>🧩 Example JSON (Datapack)</h2>

  <pre><code class="monosmall">{
  "replace": false,
  "values": {
    "#minecraft:stone_ore_replaceables": 295.15,
    "minecraft:lava": 4000.0,
    "minecraft:water": 293.15
  }
}</code></pre>

  <p><strong>Explanation</strong></p>
  <ul>
    <li><code>#</code> before a name means it’s a <strong>tag reference</strong>.</li>
    <li>Plain names are <strong>direct registry entries</strong>.</li>
    <li>The <code>"replace"</code> field determines whether to overwrite or merge with existing datapack values.</li>
  </ul>
  <p>Each file follows this same format for temperatures, conduction, and resilience. But pay attention to the precision, as they are not stored as floats the value will get truncated</p>

  <hr/>

  <h2>🧊 Section-Level Data Storage</h2>
  <p>Each chunk section (16×16×16 blocks) stores <strong>local physical values</strong> for:</p>
  <ul>
    <li>Temperature</li>
    <li>Conduction coefficient</li>
    <li>Resilience</li>
  </ul>
  <p>Each value type uses a dedicated data layer class optimized for storage and serialization.</p>
<h2>⚙️ Summary Table</h2>

  <table>
    <thead><tr><th>Layer</th><th>Type</th><th>Storage</th><th>Precision</th><th>Value Range</th><th>Purpose</th></tr></thead>
    <tbody>
      <tr><td><code>TemperatureDataLayer</code></td><td><code>int</code></td><td>4 bytes</td><td>1e-5 K</td><td>0–~8000 K</td><td>Absolute temperature</td></tr>
      <tr><td><code>ConductionDataLayer</code></td><td>custom 8-bit mini-float</td><td>1 byte</td><td>~10% relative</td><td>2⁻¹⁶–2⁴⁷</td><td>Thermal conductivity</td></tr>
      <tr><td><code>ResilienceDataLayer</code></td><td>byte</td><td>1 byte</td><td>1/255</td><td>0–1</td><td>Temperature Loss/Gained</td></tr>
    </tbody>
  </table>
  <hr/>

  <h2 id="temperature">🌡️ <code>TemperatureDataLayer</code></h2>

  <h3>Purpose</h3>
  <p>Stores temperature per block in <strong>Kelvin</strong>.</p>

  <h3>Encoding</h3>
  <ul>
    <li>Each block’s temperature is stored as a <strong>32-bit integer</strong> (<code>int</code>).</li>
    <li>Value is scaled by <strong>1e5</strong> (fixed 5-decimal precision) to retain high accuracy.</li>
    <li>The integer is <strong>centered around <code>Integer.MAX_VALUE</code></strong> to avoid negatives and use the full range of <code>int</code>.</li>
  </ul>

  <h3>Formulae</h3>
  <table>
    <thead><tr><th>Operation</th><th>Formula</th></tr></thead>
    <tbody>
      <tr><td>Encoding</td><td><code>stored = Integer.MAX_VALUE + (int)(temperature * 1e5f)</code></td></tr>
      <tr><td>Decoding</td><td><code>temperature = (stored - Integer.MAX_VALUE) / 1e5f</code></td></tr>
    </tbody>
  </table>

  <h3>Range and Precision</h3>
  <table>
    <thead><tr><th>Property</th><th>Value</th></tr></thead>
    <tbody>
      <tr><td>Range</td><td>~0 K → ~8000 K</td></tr>
      <tr><td>Precision</td><td>0.00001 K (1e-5)</td></tr>
      <tr><td>Storage</td><td>4 bytes per block</td></tr>
    </tbody>
  </table>

  <p>This representation ensures extremely fine precision for physical simulation while remaining efficient.</p>

  <hr/>

  <h2 id="conduction">🔥 <code>ConductionDataLayer</code></h2>

  <h3>Purpose</h3>
  <p>Stores the <strong>thermal conduction coefficient</strong> per block, using a custom <em>8-bit “mini-float”</em> format that encodes both magnitude and scale.</p>

  <h3>Encoding Format</h3>
  <table>
    <thead><tr><th>Bits</th><th>Description</th><th>Range</th></tr></thead>
    <tbody>
      <tr><td>2</td><td>Mantissa (implicit leading 1)</td><td>1.0 – 1.75 (1 + m/4)</td></tr>
      <tr><td>6</td><td>Signed exponent (shifted domain: -16 → +47)</td><td>2⁻¹⁶ → 2⁴⁷</td></tr>
    </tbody>
  </table>
  <p> and with the classical float representation <code>value = (1 + mantissa / 4) * 2^(exponent)</code></p>
  <h3>Value Representation</h3>
  <p>With our stored exponent representation, the stored 6-bit exponent is <code>E_stored</code> in 0..63 and the actual exponent is <code>E = E_stored - 16</code>.</p>

  <h3>Bit Layout</h3>


  <h3>Encoding Example</h3>
  <table>
    <thead><tr><th>Exponent</th><th>Mantissa</th><th>Binary</th><th>Approx. Value</th></tr></thead>
    <tbody>
      <tr><td>0</td><td>0</td><td><code>00000000</code></td><td>2⁻¹⁶ ≈ 1.5×10⁻⁵</td></tr>
      <tr><td>63</td><td>3</td><td><code>11111111</code></td><td>1.75×2⁴⁷ ≈ 2.46×10¹⁴</td></tr>
    </tbody>
  </table>

  <h3>Range and Precision</h3>
  <table>
    <thead><tr><th>Property</th><th>Value</th></tr></thead>
    <tbody>
      <tr><td>Minimum</td><td>2⁻¹⁶ ≈ 1.5258789e-5</td></tr>
      <tr><td>Maximum</td><td>1.75 × 2⁴⁷ ≈ 2.4629e14</td></tr>
      <tr><td>Average Precision</td><td>~10–15% relative (logarithmic steps)</td></tr>
      <tr><td>Storage</td><td>1 byte per block</td></tr>
    </tbody>
  </table>

  <p>This format is compact and efficient for logarithmic data like thermal conduction, preserving very large dynamic ranges with minimal precision loss.</p>

  <hr/>

  <h2 id="resilience">🧱 <code>ResilienceDataLayer</code></h2>

  <h3>Purpose</h3>
  <p>Stores a <strong>dimensionless resilience factor</strong> in the <code>[0, 1]</code> range.</p>

  <h3>Encoding</h3>
  <ul>
    <li>Stored as a <strong>signed byte</strong> (<code>-128 → 127</code>).</li>
    <li>Mapped linearly to the <code>[0,1]</code> range using an offset.</li>
  </ul>

  <h3>Formulae</h3>
  <table>
    <thead><tr><th>Operation</th><th>Formula</th></tr></thead>
    <tbody>
      <tr><td>Encoding</td><td><code>stored = (byte)(round(resilience * 255) - 128)</code></td></tr>
      <tr><td>Decoding</td><td><code>resilience = (stored + 128) / 255f</code></td></tr>
    </tbody>
  </table>

  <h3>Range and Precision</h3>
  <table>
    <thead><tr><th>Property</th><th>Value</th></tr></thead>
    <tbody>
      <tr><td>Range</td><td>0 – 1</td></tr>
      <tr><td>Step size</td><td>1 / 255 ≈ 0.00392</td></tr>
      <tr><td>Storage</td><td>1 byte per block</td></tr>
    </tbody>
  </table>

  <footer>
    <div class="small">Last updated: October 2025 — Author: Real Ant Engineer</div>
  </footer>
</body>
</html>


<html lang="en">
</head>
<body>
  <p>This page explains how temperature-related data is defined, stored, and encoded for blocks, fluids, and biomes in the mod.</p> 

  <hr/>
  <h2>📂 Datapack Locations</h2>
  <p>Each type of data (<strong>temperature</strong>, <strong>conduction</strong>, and <strong>resilience</strong>) is stored in a datapack under the following paths:</p>

  <table>
    <thead>
      <tr><th>Data Type</th><th>Registry</th><th>Path</th></tr>
    </thead>
    <tbody>
      <tr><td>Block Temperature</td><td><code>Registries.BLOCK</code></td><td><code>data/crowns/float_map/blocks/temperatures.json</code></td></tr>
      <tr><td>Block Conduction</td><td><code>Registries.BLOCK</code></td><td><code>data/crowns/float_map/blocks/conduction.json</code></td></tr>
      <tr><td>Block Resilience</td><td><code>Registries.BLOCK</code></td><td><code>data/crowns/float_map/blocks/resilience.json</code></td></tr>
      <tr><td>Fluid Temperature</td><td><code>Registries.FLUID</code></td><td><code>data/crowns/float_map/fluids/temperatures.json</code></td></tr>
      <tr><td>Fluid Conduction</td><td><code>Registries.FLUID</code></td><td><code>data/crowns/float_map/fluids/conduction.json</code></td></tr>
      <tr><td>Fluid Resilience</td><td><code>Registries.FLUID</code></td><td><code>data/crowns/float_map/fluids/resilience.json</code></td></tr>
      <tr><td>Biome Temperature</td><td><code>Registries.BIOME</code></td><td><code>data/crowns/float_map/biomes/temperatures.json</code></td></tr>
    </tbody>
  </table>

  <p>All of these are handled by instances of the <strong><a href="../Formic-API-FloatMap-Data-Loader">FloatMap Data Loader</a></strong> from the <em>Formic API</em>.</p>

  <h2>🧩 Example JSON (Datapack)</h2>

  <pre><code class="monosmall">{
  "replace": false,
  "values": {
    "#minecraft:stone_ore_replaceables": 295.15,
    "minecraft:lava": 4000.0,
    "minecraft:water": 293.15
  }
}</code></pre>

  <p><strong>Explanation</strong></p>
  <ul>
    <li><code>#</code> before a name means it’s a <strong>tag reference</strong>.</li>
    <li>Plain names are <strong>direct registry entries</strong>.</li>
    <li>The <code>"replace"</code> field determines whether to overwrite or merge with existing datapack values.</li>
  </ul>
  <p>Each file follows this same format for temperatures, conduction, and resilience.  
  Be careful with the precision: values are not stored as floats directly, so minor truncation may occur.</p>

  <hr/>

  <h2>🧊 Section-Level Data Storage</h2>
  <p>Each chunk section (16×16×16 blocks) stores <strong>local physical values</strong> for:</p>
  <ul>
    <li>Temperature</li>
    <li>Conduction coefficient</li>
    <li>Resilience</li>
  </ul>
  <p>Each value type uses a dedicated data layer class optimized for storage and serialization.</p>

  <h2>⚙️ Summary Table</h2>
  <table>
    <thead><tr><th>Layer</th><th>Type</th><th>Storage</th><th>Precision</th><th>Value Range</th><th>Purpose</th></tr></thead>
    <tbody>
      <tr><td><code>TemperatureDataLayer</code></td><td><code>int</code></td><td>4 bytes</td><td>1e-5 K</td><td>0–~8000 K</td><td>Absolute temperature</td></tr>
      <tr><td><code>ConductionDataLayer</code></td><td>custom 8-bit mini-float</td><td>1 byte</td><td>~10% relative</td><td>2⁻¹⁶–2⁴⁷</td><td>Thermal conductivity</td></tr>
      <tr><td><code>ResilienceDataLayer</code></td><td>byte</td><td>1 byte</td><td>1/255</td><td>0–1</td><td>Temperature stability factor</td></tr>
    </tbody>
  </table>

  <hr/>

  <h2 id="temperature">🌡️ <code>TemperatureDataLayer</code></h2>

  <h3>Purpose</h3>
  <p>Stores temperature per block in <strong>Kelvin</strong>.  
  This data is used by the <a href="../Temperature-Computation-System">temperature computation system</a> (discretization scheme) to simulate heat transfer between adjacent blocks and fluids.</p>

  <h3>Default Temperature Priority</h3>
  <p>When determining the initial temperature of a position, the system checks in the following order:</p>
  <ol>
    <li><strong>Fluids</strong> (if the block contains or is submerged in one)</li>
    <li><strong>Blocks</strong> (if no fluid temperature is available)</li>
    <li><strong>Biome</strong> (as a fallback background temperature)</li>
  </ol>
  <p>This ensures liquids always define the dominant thermal environment, followed by solid material and then environmental temperature.</p>

  <h3>Encoding</h3>
  <ul>
    <li>Each block’s temperature is stored as a <strong>32-bit integer</strong> (<code>int</code>).</li>
    <li>Value is scaled by <strong>1e5</strong> (fixed 5-decimal precision) for accuracy.</li>
    <li>The integer is <strong>centered around <code>Integer.MAX_VALUE</code></strong> to use the full positive range.</li>
  </ul>

  <h3>Formulae</h3>
  <table>
    <thead><tr><th>Operation</th><th>Formula</th></tr></thead>
    <tbody>
      <tr><td>Encoding</td><td><code>stored = Integer.MAX_VALUE + (int)(temperature * 1e5f)</code></td></tr>
      <tr><td>Decoding</td><td><code>temperature = (stored - Integer.MAX_VALUE) / 1e5f</code></td></tr>
    </tbody>
  </table>

  <hr/>

  <h2 id="conduction">🔥 <code>ConductionDataLayer</code></h2>

  <h3>Purpose</h3>
  <p>Stores the <strong>thermal conduction coefficient</strong> per block, using a custom <em>8-bit “mini-float”</em> format that encodes both magnitude and scale.</p>

  <h3>Encoding Format</h3>
  <pre><code class="monosmall">
[EEEEEE MM]
 |      |-- 2-bit mantissa (0–3 → 1.0–1.75)
 |------|   6-bit exponent (0–63 → -16 to +47) 
</code></pre>

  <p>Equivalent to the classical float representation <code>value = (1 + mantissa / 4) * 2^(exponent)</code>.</p>

  <h3>Range and Precision</h3>
  <ul>
    <li>Range: <code>2⁻¹⁶</code> to <code>1.75 × 2⁴⁷</code></li>
    <li>Average precision: ~10–15% (logarithmic spacing)</li>
    <li>Storage: 1 byte per block</li>
  </ul>

  <hr/>

  <h2 id="resilience">🧱 <code>ResilienceDataLayer</code></h2>

  <h3>Purpose</h3>
  <p>Stores a <strong>resilience factor</strong> in the range <code>[0, 1]</code>, representing the material’s tendency to resist or recover from temperature changes.</p>
  <p>In other words, resilience determines <strong>how strongly a block or fluid returns to its default temperature</strong> when no external heat transfer occurs.</p>
  <ul>
    <li>Low resilience (<code>0.0–0.3</code>): The block quickly adapts to its environment.</li>
    <li>Medium resilience (<code>0.4–0.7</code>): The block gradually stabilizes near its base temperature.</li>
    <li>High resilience (<code>0.8–1.0</code>): The block resists temperature changes and keeps its default state longer.</li>
  </ul>

  <h3>Encoding</h3>
  <ul>
    <li>Stored as a <strong>signed byte</strong> (<code>-128 → 127</code>).</li>
    <li>Mapped linearly to the <code>[0,1]</code> range using an offset.</li>
  </ul>

  <table>
    <thead><tr><th>Operation</th><th>Formula</th></tr></thead>
    <tbody>
      <tr><td>Encoding</td><td><code>stored = (byte)(round(resilience * 255) - 128)</code></td></tr>
      <tr><td>Decoding</td><td><code>resilience = (stored + 128) / 255f</code></td></tr>
    </tbody>
  </table>

  <footer>
    <div class="small">Last updated: October 2025 — Author: Real Ant Engineer</div>
  </footer>
</body>
</html>
