<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Temperature Physics</h1>
<p>The temperature system simulates heat diffusion across the world using an <strong>implicit finite-difference solver</strong>. Each game tick, it assembles and solves a sparse linear system to advance temperature by one timestep — this allows large timesteps without numerical instability, unlike explicit methods.</p>
<hr>
<h2>Overview</h2>
<p>The system is built on three layers of abstraction:</p>
<ul>
<li><strong>Data layers</strong> — store per-voxel physical properties compactly in 16×16×16 sections.</li>
<li><strong>Physics solver</strong> (<code>AbstractMatrixPhysicsSolver</code>) — handles all matrix infrastructure: building, updating, and solving the linear system using Conjugate Gradient.</li>
<li><strong>Temperature solver</strong> (<code>TemperatureSolver</code>) — implements the heat equation physics on top of the base solver.</li>
</ul>
<hr>
<h2>The Heat Equation</h2>
<p>Each tick solves the following discretised heat equation implicitly:</p>
<pre><code>C * (T_next - T_current) / dt = k∇²T_next + β * resilience * (T_default - T_next)
</code></pre>
<p>Rearranged into the linear system <code>A * T_next = T_current + b_source</code>, where:</p>
<ul>
<li><code>C</code> (<code>CAPACITY = 3e4</code>) is the thermal capacity.</li>
<li><code>dt</code> (<code>DT = 1/20</code>) is the timestep (one game tick).</li>
<li><code>k</code> is the local thermal conductivity (from <code>ConductionDataLayer</code>).</li>
<li><code>resilience</code> is how strongly a voxel is pulled toward its default temperature (from <code>ResilienceDataLayer</code>).</li>
<li><code>T_default</code> is the voxel's natural equilibrium temperature.</li>
</ul>
<p>The matrix <code>A</code> is symmetric and diagonally dominant, which makes it well-suited for the Conjugate Gradient solver.</p>
<h3>Per-voxel matrix row</h3>
<p>For each voxel at global index <code>i</code>, the diagonal entry is:</p>
<pre><code>A[i][i] = 1 + resilience * β + Σ k_eff(i, j)  (sum over all 6 face neighbors)
</code></pre>
<p>For each neighbor <code>j</code> in the matrix:</p>
<pre><code>A[i][j] = -k_eff(i, j)
</code></pre>
<p>where <code>k_eff</code> is the <strong>harmonic mean</strong> of the two voxels' conductivities:</p>
<pre><code>k_eff = 2 * k_self * k_neighbor / (k_self + k_neighbor)
</code></pre>
<p>Boundary neighbors (outside the active matrix) contribute their temperature directly to the RHS instead of as off-diagonal entries.</p>
<p>The RHS for voxel <code>i</code> is:</p>
<pre><code>rhs[i] = T_current[i] + resilience * β * T_default[i] + Σ k_eff * T_boundary
</code></pre>
<hr>
<h2>Data Layers</h2>
<p>Each section (16×16×16 voxels) has four associated data layers. All layers extend <code>AbstractDataLayer</code>, which provides 3D indexing via:</p>
<pre><code>index = x + z * 16 + y * 256
</code></pre>
<h3><code>TemperatureDataLayer</code></h3>
<p>Stores current and default temperatures as 16-bit fixed-point values.</p>
<ul>
<li><strong>Encoding:</strong> <code>stored = (short)(temperature * 10 + Short.MIN_VALUE)</code></li>
<li><strong>Range:</strong> 0 K to ~6553 K</li>
<li><strong>Precision:</strong> 0.1 K</li>
</ul>
<h3><code>ConductionDataLayer</code></h3>
<p>Stores thermal conductivity as a compact 8-bit mini-float.</p>
<ul>
<li><strong>Format:</strong> 2-bit mantissa + 6-bit signed exponent (bias −16), giving values from <code>2^-16</code> to <code>1.75 × 2^47</code>.</li>
<li><strong>Decoding:</strong> <code>value = (1 + mantissa/4) * 2^exponent</code></li>
<li>A cache of decoded <code>float[]</code> values is maintained for fast read access.</li>
</ul>
<h3><code>ResilienceDataLayer</code></h3>
<p>Stores resilience (how strongly a voxel resists temperature change from diffusion) as an 8-bit unsigned value.</p>
<ul>
<li><strong>Range:</strong> 0.0 (freely diffuses) to 1.0 (fully locked to default temperature)</li>
<li><strong>Decoding:</strong> <code>value = (stored + 128) / 255</code></li>
</ul>
<hr>
<h2>Matrix Infrastructure (<code>AbstractMatrixPhysicsSolver</code>)</h2>
<p>The base solver manages the full lifecycle of the sparse linear system.</p>
<h3>Matrix Storage</h3>
<p>The system uses a <code>PaddedCSRMatrix</code> — a flat-array sparse matrix with a fixed number of slots per row (7 for the temperature solver: 1 diagonal + 6 face neighbors). Rows are written in-place; no HashMap or CSR compilation step is needed.</p>
<h3>Section Lifecycle</h3>
<p>Active sections are tracked as a <code>LongSet</code>. Each tick, the set of ticking sections is compared to the cached matrix:</p>

Situation | Action
-- | --
No change | Return cached matrix as-is
New sections added | extendMatrix: grow flat arrays, fill new rows, rebuild face-boundary rows of adjacent sections
Sections removed | shrinkMatrix: swap removed sections with the last block, rewrite affected column indices, rebuild boundary rows
Both | Shrink first, then extend


<h3>Solver</h3>
<p>The linear system is solved with <strong>Conjugate Gradient</strong> (<code>ConjugateGradient2</code>). Working arrays (<code>cgR</code>, <code>cgP</code>, <code>cgAp</code>) are allocated once and stored in the matrix object to avoid per-tick heap allocation (which would otherwise produce ~240 MB/s of garbage at 20 ticks/s).</p>
<p>The previous tick's solution is used as the warm start for the next solve, which significantly reduces the number of iterations needed in steady state.</p>
<hr>
<h2>Dynamic Sources (Block Entities)</h2>
<p>Block entities that emit or absorb heat (e.g. furnaces, heaters) register as <strong>dynamic sources</strong>. Each tick, before the matrix is solved:</p>
<ol>
<li>Their voxel's <code>temperature</code>, <code>defaultTemperature</code>, <code>conductivity</code>, and <code>resilience</code> are overwritten in the relevant data layers.</li>
<li>The surrounding voxels are "stamped" to mark those rows as dirty so the matrix is rebuilt for that area.</li>
</ol>
<p>After the solve, each dynamic source receives the temperature delta <code>T_next - T_current</code> at its voxel via <code>addTemperature(dT)</code>, so it can track its own thermal state.</p>
<hr>
<h2>Ticking Propagation</h2>
<p>After each solve, if any voxel's temperature changed by more than <code>ε = 0.1</code>, the section is marked as needing to tick next step. Additionally, if the changed voxel lies on a section boundary, the adjacent section is also marked for ticking. This ensures thermal fronts propagate naturally across section borders without simulating quiescent regions.</p></body></html><!--EndFragment-->
</body>
</html>