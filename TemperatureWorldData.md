<html lang="en">
</head>
<body>

  <h1>🌡️ Temperature, Conduction, and Resilience Data System</h1>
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

  <h2>🧊 Section-Level Data Storage</h2>
  <p>Each chunk section (16×16×16 blocks) stores <strong>local physical values</strong> for:</p>
  <ul>
    <li>Temperature</li>
    <li>Conduction coefficient</li>
    <li>Resilience</li>
  </ul>
  <p>Each value type uses a dedicated data layer class optimized for storage and serialization.</p>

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

  <h3>Value Representation</h3>
  <p><code>value = (1 + mantissa / 4) * 2^(exponent)</code></p>
  <p>With our stored exponent representation, the stored 6-bit exponent is <code>E_stored</code> in 0..63 and the actual exponent is <code>E = E_stored - 16</code>.</p>

  <h3>Bit Layout Example</h3>
  <pre><code class="monosmall">[ EEEEEE MM ]
^      ^^^^^^  ^^^
|      |        '-- 2-bit mantissa (0..3) -> 1.00, 1.25, 1.50, 1.75
|      '-- 6-bit stored exponent (0..63) -> actual exponent = stored - 16 (-16..47)
</code></pre>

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

  <p>This provides smooth scaling for material strength and structural stability without excessive memory usage.</p>

  <hr/>

  <h2>🌍 Biome Temperature Mapping</h2>
  <p>Biome temperatures are loaded from:</p>

  <pre><code class="monosmall">data/&lt;modid&gt;/float_map/biomes/temperatures.json</code></pre>

  <p>They define the <strong>base environmental temperature</strong> for each biome. This value acts as the thermal equilibrium point when no block-level data is present (e.g., air or unloaded sections).</p>

  <hr/>

  <h2>⚙️ Summary Table</h2>

  <table>
    <thead><tr><th>Layer</th><th>Type</th><th>Storage</th><th>Precision</th><th>Value Range</th><th>Purpose</th></tr></thead>
    <tbody>
      <tr><td><code>TemperatureDataLayer</code></td><td><code>int</code></td><td>4 bytes</td><td>1e-5 K</td><td>0–~8000 K</td><td>Absolute temperature</td></tr>
      <tr><td><code>ConductionDataLayer</code></td><td>custom 8-bit mini-float</td><td>1 byte</td><td>~10% relative</td><td>2⁻¹⁶–2⁴⁷</td><td>Thermal conductivity</td></tr>
      <tr><td><code>ResilienceDataLayer</code></td><td>byte</td><td>1 byte</td><td>1/255</td><td>0–1</td><td>Material resilience</td></tr>
    </tbody>
  </table>

  <hr/>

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
  <p>Each file follows this same format for temperatures, conduction, and resilience.</p>

  <hr/>

  <h2>🧮 Bitwise Encoding Summary</h2>

  <table>
    <thead><tr><th>Layer</th><th>Operation</th><th>Bit Layout</th><th>Description</th></tr></thead>
    <tbody>
      <tr><td>Temperature</td><td><code>int (scaled)</code></td><td>[32 bits]</td><td>High-precision fixed-point encoding</td></tr>
      <tr><td>Conduction</td><td><code>byte</code></td><td>[6 exponent][2 mantissa]</td><td>Logarithmic storage via mini-float</td></tr>
      <tr><td>Resilience</td><td><code>byte</code></td><td>signed linear</td><td>Linearly scaled 0–1</td></tr>
    </tbody>
  </table>

  <hr/>

  <h2>🧭 Example Conversion (Conduction)</h2>

  <table>
    <thead><tr><th>Step</th><th>Example</th><th>Result</th></tr></thead>
    <tbody>
      <tr>
        <td>Encode</td>
        <td>Mantissa = 2, Exponent = 40</td>
        <td><code>value = (1.5) × 2^(40-16) = 1.5 × 2^24 = 25,165,824</code></td>
      </tr>
      <tr>
        <td>Decode</td>
        <td>Byte = <code>0b10101010</code></td>
        <td>Mantissa = 2, Exponent = 42 → <code>1.5 × 2^(42-16)</code></td>
      </tr>
    </tbody>
  </table>

  <hr/>

  <h2>🧩 System Overview</h2>

  <p class="small">Flow: datapack JSON → FloatMapDataLoader → registry mapping → per-section data → simulation engine</p>

  <pre><code class="monosmall">Datapack JSON
    ↓
FloatMapDataLoader
    ↓
Block/Fluid/Biome Registry
    ↓
DataLayer Storage (per-chunk-section)
    ↓
Simulation Engine
</code></pre>

  <hr/>

  <h2>📘 Notes</h2>
  <ul>
    <li>All float map data supports both <strong>tags</strong> and <strong>direct registry names</strong>.</li>
    <li><code>"replace": true</code> fully overrides lower-priority datapacks.</li>
    <li>The system synchronizes across <strong>server and client</strong> for multiplayer consistency.</li>
    <li>Temperature is measured in <strong>Kelvin</strong>.</li>
    <li>Conduction and resilience are <strong>dimensionless</strong> simulation parameters.</li>
  </ul>

  <footer>
    <div class="small">Last updated: October 2025 — Author: Rae</div>
  </footer>
</body>
</html>
