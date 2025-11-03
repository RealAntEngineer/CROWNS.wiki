<h1>🌡️ Temperature Computation System</h1>

<p>
This page explains how temperature computation is handled in the mod. The simulation is based on a
finite-difference heat diffusion model.
</p>

<hr />

<h2>📦 Section-Level Simulation</h2>

<p>
Temperature is only computed for sections (16×16×16 blocks) within a
16-block radius around <code>BlockEntity</code> instances implementing
<code>IHaveTemperature</code>.
</p>

<p>
Each active section contains three data layers (<a href="./Temperature-Data-System">more detail here</a>):
</p>

<ul>
  <li><code>TemperatureDataLayer</code> — stores local and default temperatures.</li>
  <li><code>ConductionDataLayer</code> — stores thermal conductivity (how fast heat diffuses).</li>
  <li><code>ResilienceDataLayer</code> — stores the “return-to-default” rate (how fast it stabilizes to equilibrium).</li>
</ul>

<p>
These layers are retrieved using:
</p>

<pre><code>TemperatureDataLayer temperatureData = data.getTemperature(packedSection);
ConductionDataLayer conductionData = data.getConduction(packedSection);
ResilienceDataLayer resilienceData = data.getResilience(packedSection);
</code></pre>

<p>
If any of the three are missing, the section is skipped for that tick.
</p>

<hr />

<h2>🧮 Finite Difference Scheme</h2>

<p>
The simulation uses a <strong>finite-difference method</strong> to approximate heat diffusion between
neighboring blocks. For each block in the section:
</p>

<ol>
  <li>Compute self temperature <code>T<sub>self</sub></code> and conduction <code>C<sub>self</sub></code>.</li>
  <li>For each of the six directions (<code>+X, -X, +Y, -Y, +Z, -Z</code>), compute:
    <ul>
      <li>Neighbor temperature <code>T<sub>n</sub></code>.</li>
      <li>Neighbor conduction <code>C<sub>n</sub></code>.</li>
      <li>Thermal flux contribution:</li>
    </ul>
    <pre><code>flux += (Tn - Tself) * (Cn * Cself) / (Cn + Cself);</code></pre>
  </li>
  <li>If a neighbor is outside the section, cross-section access is used to get the flux.</li>
</ol>

<hr />

<h2>🔥 Temperature Update Formula</h2>

<p>
After computing the total flux and resilience, the new temperature is calculated as:
</p>

<pre><code>newTemp = selfTemp + (
    ((defaultTemp - selfTemp) * resilience * 100)  // Relaxation toward default
  + totalFlux * (1 - resilience)                   // Net conduction
) * DT / CAPACITY;
</code></pre>

<p>
Where:
</p>

<ul>
  <li><strong>resilience</strong> → Pulls the block temperature back toward its equilibrium/default temperature.</li>
  <li><strong>conduction</strong> → Controls how fast temperature equalizes between neighbors.</li>
  <li><strong>DT</strong> → Time step (1/20 of a second).</li>
  <li><strong>CAPACITY</strong> → Thermal capacity (very important for numerical stability, default <code>3e4f</code>).</li>
</ul>

<p>
The resulting temperature is then clamped to the valid range:
</p>

<pre><code>Mth.clamp(newTemp, TemperatureDataLayer.MIN_TEMPERATURE, TemperatureDataLayer.MAX_TEMPERATURE);
</code></pre>

<hr />

<h2>♻️ Section Dirty Tracking</h2>

<p>
If a block’s temperature changes significantly (ΔT &gt; 1e−3), the section is marked as
<code>dirty</code> and all its boundary neighbors are also flagged for updates:
</p>

<pre><code>if (Mth.abs(selfTemp - newTemp) > 1e-3f) {
    data.setDirty(packedSection);
    // also mark adjacent sections dirty if boundary cells changed
}
</code></pre>

<p>
Otherwise, the section is marked as <code>clean</code> (no change this tick) and will not be ticked next time.
</p>

<hr />

<h2>🌍 Dynamic Temperature Sources</h2>

<p>
Blocks implementing <code>IHaveTemperature</code> (e.g. <code>FuelAssembly</code>, <code>HeatExchanger</code>)
have an internal heat production or removal mechanism. They are exceptions to the dirty system and cause
their section to always remain dirty (ticked every update).
</p>

<pre><code>if (data.dynamicContains(pos)) {
    IHaveTemperature be = data.getDynamic(pos);
    be.addTemperature(newTemp - selfTemp);
}
</code></pre>

<hr />

<h2>🧊 Notes</h2>

<ul>
  <li>Cross-section flux continuity ensures seamless diffusion across chunk boundaries.</li>
  <li>The numerical scheme is stable for reasonable conductivity and resilience values.</li>
  <li>Stability depends heavily on the choice of <code>DT</code> and <code>CAPACITY</code> — lowering capacity can cause oscillations.</li>
</ul>

<p><em>Implemented in <code>TemperatureTicker</code> and data layers under <code>com.rae.crowns.content.fields.temperature</code>.</em></p>
