<div align="center">
  <h1>🐙 KRAKEN QGIS Plugin</h1>
  <p><b>Advanced Telecom Network Planning & Optimization Toolkit for QGIS</b></p>
  <p>
    <code>v1.0.0</code> • 
    <code>QGIS 3.x</code> • 
    <code>Python 3</code>
  </p>
</div>

<hr />

<p>
  <b>KRAKEN</b> is a versatile QGIS plugin specifically designed for <b>Radio Network Planning & Optimization (RNPO)</b> and <b>Transport Network Engineering</b> to analyze 4G LTE and 5G NR cellular network data.
</p>

---

<h2>🛠️ System Requirements & Dependencies</h2>

<p>
  Several advanced features in KRAKEN require external Python libraries for spatial analysis, large dataset processing, and graph plotting. If you encounter a <i>Dependency Missing</i> warning:
</p>

<ol>
  <li>Open the <b>OSGeo4W Shell</b> from the Windows Start Menu (or the built-in QGIS Terminal).</li>
  <li>Copy and run the unified installation command below:</li>
</ol>

<pre><code class="language-bash">pip install duckdb pandas numpy geopandas shapely matplotlib scipy openpyxl</code></pre>

<blockquote>
  <b>💡 Note:</b> Make sure to <b>restart QGIS</b> after the library installation is complete.
</blockquote>

---

<h2>🚀 Core Features & Usage Guide</h2>

<table>
  <thead>
    <tr>
      <th width="25%">Feature</th>
      <th width="15%">Category</th>
      <th width="20%">Required Library</th>
      <th width="40%">Brief Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>⚙️ Setting</b></td>
      <td>Config</td>
      <td><code>-</code></td>
      <td>Configure global settings, <code>Main_GCELL</code> layer mapping, and attribute column references.</td>
    </tr>
    <tr>
      <td><b>📡 GCell Generator</b></td>
      <td>Cell Design</td>
      <td><code>pandas</code>, <code>geopandas</code></td>
      <td>Generate precise pie-wedge sector antenna polygons based on azimuth and beamwidth.</td>
    </tr>
    <tr>
      <td><b>⏱️ Timing Advance</b></td>
      <td>Optimization</td>
      <td><code>-</code></td>
      <td>Analyze cell coverage distance distribution with an interactive <b>Floating Pareto Chart Overlay</b>.</td>
    </tr>
    <tr>
      <td><b>📐 LOS Check</b></td>
      <td>Transport / MW</td>
      <td><code>-</code></td>
      <td>Inspect ground elevation profiles and check <i>Line of Sight</i> (LOS) availability between site locations.</td>
    </tr>
    <tr>
      <td><b>🎯 Best Cell Analysis</b></td>
      <td>Optimization</td>
      <td><code>-</code></td>
      <td>Determine the <i>Best Serving Cell</i> based on distance and signal quality threshold calculations.</td>
    </tr>
    <tr>
      <td><b>📊 Load Analysis</b></td>
      <td>Capacity</td>
      <td><code>pandas</code>, <code>scipy</code></td>
      <td>Analyze network traffic load correlation (PRB Utilization vs. Downlink User Throughput).</td>
    </tr>
    <tr>
      <td><b>📈 KPI Trend</b></td>
      <td>Performance</td>
      <td><code>duckdb</code>, <code>matplotlib</code></td>
      <td>Plot historical cellular KPI performance trends directly when clicking a sector.</td>
    </tr>
    <tr>
      <td><b>🗺️ Coverage Prediction</b></td>
      <td>Planning</td>
      <td><code>-</code></td>
      <td>Simulate radio signal coverage estimates using simple propagation models.</td>
    </tr>
    <tr>
      <td><b>🕸️ Spider Graph</b></td>
      <td>Optimization</td>
      <td><code>duckdb</code></td>
      <td>Generate Measurement Report (MR) and Handover relationships between sectors in a spider graph format.</td>
    </tr>
    <tr>
      <td><b>🔀 XFeeder Detection</b></td>
      <td>Audit / Quality</td>
      <td><code>duckdb</code></td>
      <td>Detect potential cross-feeder swaps or reversed antenna connections between sectors.</td>
    </tr>
    <tr>
      <td><b>🔗 Topology</b></td>
      <td>Transport</td>
      <td><code>-</code></td>
      <td>Display transport network topology and routing paths (Fiber / Microwave / IP).</td>
    </tr>
    <tr>
      <td><b>🧭 Compass Tool</b></td>
      <td>Utility Tool</td>
      <td><code>-</code></td>
      <td>Interactive azimuth angle and distance arc measurement tool rendered directly on the Map Canvas.</td>
    </tr>
  </tbody>
</table>

---

<h2>📖 Detailed Feature Walkthrough</h2>

<details>
  <summary><b>⏱️ How to Use the Timing Advance (TA) Feature</b></summary>
  <br />
  <ol>
    <li>Click the <b>Timing Advance</b> icon on the KRAKEN toolbar.</li>
    <li>Select or click a target cell sector on the Map Canvas.</li>
    <li>The plugin will automatically:
      <ul>
        <li>Render polygon layers for TA distance distribution.</li>
        <li>Display outline summaries for Avg TA & TA90.</li>
        <li>Show a <b>Floating Chart Overlay</b> at the top-right corner of the canvas with interactive tooltips.</li>
      </ul>
    </li>
  </ol>
</details>

<details>
  <summary><b>🧭 How to Use the Compass Tool</b></summary>
  <br />
  <ol>
    <li>Click the <b>Compass</b> button on the toolbar to activate the compass widget.</li>
    <li>Use the <i>Mouse Scroll Wheel</i> over the center icon to adjust the compass radius.</li>
    <li>Use <b>Right-Click</b> anywhere inside the compass area to add bearing lines or turn off the tool.</li>
  </ol>
</details>

<details>
  <summary><b>🔀 Cross-Feeder Audit with XFeeder Detection</b></summary>
  <br />
  <ol>
    <li>Ensure the MR/HO database file is properly configured in the Setting menu.</li>
    <li>Activate the <b>XFeeder Detection</b> tool.</li>
    <li>Click on a site suspected of having feeder or sector cabling errors.</li>
  </ol>
</details>

---

<div align="center">
  <p><i>KRAKEN Plugin — Empowering Telecommunication Engineers with Open-Source GIS.</i></p>
</div>