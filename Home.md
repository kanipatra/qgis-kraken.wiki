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
  <b>KRAKEN</b> adalah plugin QGIS serbaguna yang dirancang khusus untuk memenuhi kebutuhan <b>Radio Network Planning & Optimization (RNPO)</b> serta <b>Transport Network Engineering</b> dalam menganalisis data jaringan seluler (4G LTE / 5G NR).
</p>

---

<h2>🛠️ System Requirements & Dependencies</h2>

<p>
  Beberapa fitur canggih KRAKEN membutuhkan library Python eksternal untuk analisis spasial, manipulasi data besar, dan plotting grafik. Jika Anda mendapati peringatan <i>Dependency Missing</i>, jalankan langkah berikut:
</p>

<ol>
  <li>Buka <b>OSGeo4W Shell</b> dari Windows Start Menu (atau Terminal bawaan QGIS).</li>
  <li>Salin dan jalankan perintah instalasi terpadu di bawah ini:</li>
</ol>

<pre><code class="language-bash">pip install duckdb pandas numpy geopandas shapely matplotlib scipy openpyxl</code></pre>

<blockquote>
  <b>💡 Catatan Tambahan:</b> Pastikan untuk melakukan <b>Restart QGIS</b> setelah proses instalasi library selesai.
</blockquote>

---

<h2>🚀 Core Features & Usage Guide</h2>

<table>
  <thead>
    <tr>
      <th width="25%">Fitur</th>
      <th width="15%">Kategori</th>
      <th width="20%">Library Required</th>
      <th width="40%">Deskripsi Singkat</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>⚙️ Setting</b></td>
      <td>Config</td>
      <td><code>-</code></td>
      <td>Mengatur konfigurasi global plugin, mapping layer <code>Main_GCELL</code>, dan pemetaan atribut kolom.</td>
    </tr>
    <tr>
      <td><b>📡 GCell Generator</b></td>
      <td>Cell Design</td>
      <td><code>pandas</code>, <code>geopandas</code></td>
      <td>Membuat poligon pie-wedge sektor antena secara presisi berbasis azimuth dan beamwidth.</td>
    </tr>
    <tr>
      <td><b>⏱️ Timing Advance</b></td>
      <td>Optimization</td>
      <td><code>-</code></td>
      <td>Menganalisis sebaran jarak coverage cell dengan <b>Floating Pareto Chart Overlay</b> interaktif.</td>
    </tr>
    <tr>
      <td><b>📐 LOS Check</b></td>
      <td>Transport / MW</td>
      <td><code>-</code></td>
      <td>Memeriksa profil elevasi tanah dan ketersediaan <i>Line of Sight</i> antar lokasi site.</td>
    </tr>
    <tr>
      <td><b>🎯 Best Cell Analysis</b></td>
      <td>Optimization</td>
      <td><code>-</code></td>
      <td>Menentukan <i>Best Serving Cell</i> berbasis kalkulasi jarak dan parameter ambang batas sinyal.</td>
    </tr>
    <tr>
      <td><b>📊 Load Analysis</b></td>
      <td>Capacity</td>
      <td><code>pandas</code>, <code>scipy</code></td>
      <td>Menganalisis korelasi beban trafik (PRB Utilization) vs Downlink User Throughput.</td>
    </tr>
    <tr>
      <td><b>📈 KPI Trend</b></td>
      <td>Performance</td>
      <td><code>duckdb</code>, <code>matplotlib</code></td>
      <td>Memplot grafik tren performa KPI historis seluler langsung saat sektor diklik.</td>
    </tr>
    <tr>
      <td><b>🗺️ Coverage Prediction</b></td>
      <td>Planning</td>
      <td><code>-</code></td>
      <td>Mensimulasikan estimasi cakupan sinyal radio menggunakan model propagasi sederhana.</td>
    </tr>
    <tr>
      <td><b>🕸️ Spider Graph</b></td>
      <td>Optimization</td>
      <td><code>duckdb</code></td>
      <td>Membuat grafik keterhubungan Measurement Report (MR) & Handover antar sektor.</td>
    </tr>
    <tr>
      <td><b>🔀 XFeeder Detection</b></td>
      <td>Audit / Quality</td>
      <td><code>duckdb</code></td>
      <td>Mendeteksi potensi indikasi terbaliknya kabel/sektor antena (<i>Cross-Feeder Swap</i>).</td>
    </tr>
    <tr>
      <td><b>🔗 Topology</b></td>
      <td>Transport</td>
      <td><code>-</code></td>
      <td>Menampilkan alur topologi dan rute jaringan transport (Fiber / Microwave / IP).</td>
    </tr>
    <tr>
      <td><b>🧭 Compass Tool</b></td>
      <td>Utility Tool</td>
      <td><code>-</code></td>
      <td>Alat bantu ukur sudut azimuth dan busur jarak interaktif langsung di atas Map Canvas.</td>
    </tr>
  </tbody>
</table>

---

<h2>📖 Detailed Feature Walkthrough</h2>

<details>
  <summary><b>⏱️ Cara Menggunakan Feature Timing Advance (TA)</b></summary>
  <br />
  <ol>
    <li>Klik ikon <b>Timing Advance</b> pada toolbar KRAKEN.</li>
    <li>Pilih/klik sektor cell target di Map Canvas.</li>
    <li>Plugin akan secara otomatis:
      <ul>
        <li>Merender layer polygon distribusi sebaran jarak TA.</li>
        <li>Menampilkan ringkasan outline Avg TA & TA90.</li>
        <li>Memunculkan <b>Floating Chart Overlay</b> di pojok kanan atas canvas lengkap dengan fitur tooltip[cite: 22].</li>
      </ul>
    </li>
  </ol>
</details>

<details>
  <summary><b>🧭 Cara Menggunakan Tool Compass</b></summary>
  <br />
  <ol>
    <li>Klik tombol <b>Compass</b> pada toolbar untuk mengaktifkan widget Kompas.</li>
    <li>Gunakan <i>Mouse Scroll Wheel</i> di titik pusat kompas untuk memperbesar / memperkecil radius.</li>
    <li>Gunakan <b>Klik Kanan</b> di area kompas untuk menambahkan garis sudut (bearing) atau mematikan tool.</li>
  </ol>
</details>

<details>
  <summary><b>🔀 Audit Cross Feeder dengan XFeeder Detection</b></summary>
  <br />
  <ol>
    <li>Pastikan file database MR/HO sudah terkonfigurasi pada menu Setting.</li>
    <li>Aktifkan tool <b>XFeeder Detection</b>.</li>
    <li>Klik pada site yang dicurigai mengalami kesalahan pemasangan feeder/sektor.</li>
  </ol>
</details>

---

<div align="center">
  <p><i>KRAKEN Plugin — Empowering Telecommunication Engineers with Open-Source GIS.</i></p>
</div>