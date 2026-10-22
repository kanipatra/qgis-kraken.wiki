<h1>🐙 KRAKEN QGIS Plugin - User Guide & Documentation</h1>

<p><b>KRAKEN</b> adalah plugin QGIS serbaguna yang dirancang untuk membantu <i>Radio Network Planning & Optimization (RNPO)</i> serta <i>Transport Network Engineering</i> dalam menganalisis data jaringan seluler (4G/5G)[cite: 23].</p>

<hr>

<h2>🛠️ Prasyarat & Instalasi Dependency</h2>
<p>Plugin ini menggunakan beberapa library Python eksternal untuk pemrosesan data spatial dan grafik[cite: 23]. Jika muncul peringatan dependency saat startup/penggunaan[cite: 23]:</p>

<ol>
  <li>Buka <b>OSGeo4W Shell</b> dari Windows Start Menu (atau Terminal QGIS)[cite: 23].</li>
  <li>Jalankan perintah instalasi berikut[cite: 23]:</li>
</ol>

<pre><code>pip install duckdb pandas numpy geopandas shapely matplotlib scipy openpyxl</code></pre>

<p><i>Note: Restart QGIS setelah proses instalasi selesai[cite: 23].</i></p>

<hr>

<h2>🚀 Fitur Utama & Cara Penggunaan</h2>

<h3>1. ⚙️ Setting</h3>
<ul>
  <li><b>Fungsi:</b> Mengatur konfigurasi global plugin, seperti mapping layer <code>Main_GCELL</code> dan pemetaan kolom database[cite: 23].</li>
  <li><b>Cara Pakai:</b> Klik ikon <b>Setting</b>, lalu pilih layer acuan dan sesuaikan nama-nama kolom parameter jaringan[cite: 23].</li>
</ul>

<h3>2. 📡 GCell Generator</h3>
<ul>
  <li><b>Fungsi:</b> Membikin/menggenerate poligon pie-wedge sector antenna secara otomatis berdasarkan koordinat, azimuth, dan beamwidth[cite: 23].</li>
  <li><b>Persyaratan Library:</b> <code>pandas</code>, <code>numpy</code>, <code>geopandas</code>, <code>shapely</code>, <code>openpyxl</code>[cite: 23]</li>
  <li><b>Cara Pakai:</b>
    <ol>
      <li>Buka window <b>GCell Generator</b>[cite: 23].</li>
      <li>Masukkan file/layer masukan beserta pemetaan kolomnya[cite: 23].</li>
      <li>Klik <b>Generate</b> untuk membuat layer sektor seluler[cite: 23].</li>
    </ol>
  </li>
</ul>

<h3>3. ⏱️ Timing Advance (TA)</h3>
<ul>
  <li><b>Fungsi:</b> Menganalisis sebaran jarak pelanggan dari site berbasis data histogram TA Array (ZTE & Huawei), serta menampilkan <b>Floating Pareto Chart</b> interaktif[cite: 23].</li>
  <li><b>Cara Pakai:</b>
    <ol>
      <li>Aktifkan tool <b>Timing Advance</b>[cite: 23].</li>
      <li>Klik pada salah satu objek Cell di map canvas[cite: 23].</li>
      <li>Plugin akan merender layer cakupan TA beserta chart overlay di pojok kanan atas canvas[cite: 23].</li>
    </ol>
  </li>
</ul>

<h3>4. 📐 Line of Sight (LOS) Check</h3>
<ul>
  <li><b>Fungsi:</b> Memeriksa elevasi terrain dan ketersediaan garis pandang (LOS) antar dua objek site/cell[cite: 23].</li>
  <li><b>Cara Pakai:</b>
    <ol>
      <li>Klik tool <b>LOS Check</b> untuk memunculkan window konfigurasi floating[cite: 23].</li>
      <li>Klik pada Cell sumber di peta, lalu tarik/klik ke Cell tujuan[cite: 23].</li>
    </ol>
  </li>
</ul>

<h3>5. 🎯 Best Cell Analysis</h3>
<ul>
  <li><b>Fungsi:</b> Menentukan Cell terbaik (Best Serving Cell) berdasarkan analisis kriteria kualitas sinyal dan jarak[cite: 23].</li>
  <li><b>Cara Pakai:</b> Klik ikon <b>Best Cell</b>, tentukan parameter ambang batas (threshold), lalu klik area/objek pada peta[cite: 23].</li>
</ul>

<h3>6. 📊 Load Analysis</h3>
<ul>
  <li><b>Fungsi:</b> Menganalisis beban jaringan (PRB Utilization vs Throughput) pada sel target[cite: 23].</li>
  <li><b>Persyaratan Library:</b> <code>pandas</code>, <code>numpy</code>, <code>scipy</code>[cite: 23]</li>
  <li><b>Cara Pakai:</b> Aktifkan tool <b>Load Analysis</b>, kemudian klik pada sektor yang ingin dianalisis[cite: 23].</li>
</ul>

<h3>7. 📈 KPI Trend Analysis</h3>
<ul>
  <li><b>Fungsi:</b> Memvisualisasikan grafik tren KPI performa seluler secara rinci[cite: 23].</li>
  <li><b>Persyaratan Library:</b> <code>duckdb</code>, <code>matplotlib</code>[cite: 23]</li>
  <li><b>Cara Pakai:</b>
    <ol>
      <li>Buka window <b>KPI Trend</b>[cite: 23].</li>
      <li>Klik objek Cell pada peta untuk memplot tren performa KPI-nya secara otomatis[cite: 23].</li>
    </ol>
  </li>
</ul>

<h3>8. 🗺️ Coverage Prediction</h3>
<ul>
  <li><b>Fungsi:</b> Memprediksi estimasi jangkauan sinyal radio berbasis model propagasi sederhana[cite: 23].</li>
  <li><b>Cara Pakai:</b> Buka dialog <b>Coverage Prediction</b>, atur parameter daya pancar/frekuensi, lalu jalankan simulasi[cite: 23].</li>
</ul>

<h3>9. 🕸️ Spider Graph</h3>
<ul>
  <li><b>Fungsi:</b> Menggambarkan hubungan Measurement Report (MR) / handover antar serving cell dan neighbor cells dalam bentuk graf laba-laba (<i>spider chart</i>)[cite: 23].</li>
  <li><b>Persyaratan Library:</b> <code>duckdb</code>[cite: 23]</li>
  <li><b>Cara Pakai:</b> Aktifkan tool <b>Spider Graph</b> dan klik sektor target untuk melihat keterhubungan tetangganya[cite: 23].</li>
</ul>

<h3>10. 🔀 XFeeder Detection (Cross Feeder)</h3>
<ul>
  <li><b>Fungsi:</b> Mendeteksi potensi tertukarnya kabel feeder/antena (Cross-Feeder Swap) antar sektor pada satu site[cite: 23].</li>
  <li><b>Persyaratan Library:</b> <code>duckdb</code>[cite: 23]</li>
  <li><b>Cara Pakai:</b> Aktifkan <b>XFeeder Detection</b> dan klik pada site/cell yang dicurigai mengalami terbalik feeder[cite: 23].</li>
</ul>

<h3>11. 🔗 Topology Analysis</h3>
<ul>
  <li><b>Fungsi:</b> Menampilkan struktur topologi dan rute jaringan transport (IP/Microwave/Fiber) pada sel terkait[cite: 23].</li>
  <li><b>Cara Pakai:</b> Aktifkan tool <b>Topology</b> dan klik objek Cell di peta[cite: 23].</li>
</ul>

<h3>12. 🧭 Compass Tool</h3>
<ul>
  <li><b>Fungsi:</b> Fitur alat bantu ukur busur/azimuth interaktif langsung di atas map canvas[cite: 23].</li>
  <li><b>Cara Pakai:</b>
    <ol>
      <li>Klik tombol <b>Compass</b> pada toolbar untuk mengaktifkan kompas[cite: 23].</li>
      <li>Gunakan <i>scroll wheel</i> mouse pada ikon titik pusat untuk mengubah ukuran radius kompas[cite: 23].</li>
      <li>Klik kanan di area kompas untuk menambahkan bearing/sektor atau menutup kompas[cite: 23].</li>
    </ol>
  </li>
</ul>

<h3>13. ℹ️ Information</h3>
<ul>
  <li><b>Fungsi:</b> Menampilkan informasi versi plugin, kredensial pengembang, dan status ketersediaan dependency library[cite: 23].</li>
</ul>