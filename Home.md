# 🐙 KRAKEN (Key RF Analytic Kit for Engineering Networks) — User Manual

Welcome to the official user manual for **KRAKEN** v2.4.0 on QGIS 3.x. KRAKEN is a comprehensive RF spatial analytics and Radio Access Network (RAN) optimization toolkit designed to streamline workflows for RF and Network Engineers.

---

## 🛠️ Prerequisites & Installation

### Required Python Libraries
KRAKEN leverages high-performance Python libraries to process millions of Measurement Report (MR) and KPI records seamlessly. Ensure the following dependencies are installed in your QGIS Python environment:
* `duckdb` (Core engine for high-speed analytical queries)
* `pandas` & `openpyxl` (For converting Excel/CSV files to DuckDB)
* `psycopg2` (Optional, required for PostgreSQL database connections)
* `matplotlib` & `scipy` (For chart plotting and radio propagation modeling)

### Installation via OSGeo4W Shell:
Open **OSGeo4W Shell** (*Run as Administrator*) and execute:

python -m pip install duckdb pandas openpyxl matplotlib scipy

---

## ⚙️ Setting & Configuration Dialog

Before running analytics, configure your network settings via the **Setting Dialog** (`setting_dialog.py`):

| Config Tab | Key Parameters | Description & Usage |
| :--- | :--- | :--- |
| **Tab 1: Main GCell** | Layer Selection, Tower ID, Cell ID, Azimuth, Band, Height, Tilt | Defines the active sector vector layer and configures primary attribute field mappings. |
| **Tab 2: Route Path** | Route Path Layer, Buffer Distance | Sets drive test or road line layers for coverage and best server evaluations. |
| **Tab 3: KPI Setting** | File Type (DuckDB/PostgreSQL/XLSX/CSV), Table Name, Lookup Field | Configures PM KPI data sources, custom SQL formulas (`fx`), and cell relational keys. |
| **Tab 4: Other / MR** | MR DuckDB File Path, Lon/Lat Columns, Lookup Pairs | Configures Measurement Report (MR) DuckDB file paths and key mapping pairs. |

---

## 📑 Feature Index (Tabular View)

| 📡 [GCELL](#1--gcell-generator) | 📏 [TA Analysis](#2--timing-advance-ta-analysis) | 🏔️ [LOS Check](#3--line-of-sight-los-check) | 🎯 [Best Cell](#4--best-cell-analysis) | 📊 [Load Analysis](#5--load-analysis--offloading) |
| :---: | :---: | :---: | :---: | :---: |
| 📈 [KPI Trend](#6--kpi-trend-analysis) | 🛰️ [Coverage](#7--coverage-prediction) | 🕸️ [Spider Graph](#8--spider-graph) | 🔀 [CrossFeeder](#9--crossfeeder-detection) | 🌐 [Transport](#10--transport-topology) |

---

<details open>
<summary><b>1. 📡 GCELL Generator</b> <i>(Click to expand/collapse)</i></summary>

### Description
Converts cell dump databases (CSV/Excel) into spatial vector sector geometries (pie/wedge shapes) based on azimuth, beamwidth, and coverage radius.

### Input Parameters (`gcell_generator_dialog.py`)
| Parameter | Data Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `Cell Dump File` | File (XLSX/CSV) | Yes | Source file containing site/cell dump data. |
| `Latitude / Longitude` | Double | Yes | Antenna site coordinates (WGS84). |
| `Azimuth` | Integer | Yes | Antenna pointing direction (0 - 360°). |
| `Beamwidth` | Integer | Yes | Horizontal beamwidth angle of the sector (default: 65°). |
| `Radius` | Double | Yes | Sector rendering radius on the canvas (in meters). |
| `Color Scheme` | Selection | No | Automatic sector color classification by Band/Frequency. |

### Usage Steps
1. Launch the **GCELL Generator** from the KRAKEN toolbar.
2. Select your cell dump file and specify the sheet name (if using Excel).
3. Map the fields for Latitude, Longitude, Azimuth, Cell ID, etc.
4. Set default values for Radius and Beamwidth or read them directly from table fields.
5. Click **Generate** to render sector geometries onto the QGIS Canvas.

</details>

---

<details>
<summary><b>2. 📏 Timing Advance (TA) Analysis</b> <i>(Click to expand/collapse)</i></summary>

### Description
Analyzes and visualizes cell coverage range based on Timing Advance distributions (TA / TA90 / TA Array) to pinpoint overshooting sectors.

### Input Parameters (`ta_map_tool.py`, `ta_utils.py`)
| Parameter | Data Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `Main GCell Layer` | Vector Layer | Yes | Active GCell sector vector layer. |
| `TA Data Source` | CSV/DuckDB | Yes | Binned TA distribution dataset per Cell ID. |
| `Distance Step (m)` | Float | Yes | Meters per TA Index step (e.g., LTE = 78.12 meters). |
| `Overshoot Threshold` | Float (km) | Yes | Maximum acceptable coverage distance before flagged as overshoot. |

### Usage Steps
1. Open **TA Analysis Tool** and verify TA data sources in Settings.
2. Choose a rendering mode: **TA Buffer Ring** or **TA Line Spider**.
3. Click on a cell or execute a bulk analysis.
4. Sectors exceeding the distance threshold will be highlighted with custom color buffers.

</details>

---

<details>
<summary><b>3. 🏔️ Line of Sight (LOS) Check</b> <i>(Click to expand/collapse)</i></summary>

### Description
Evaluates Fresnel Zone path clearance between transmitter cells and receiver targets, considering terrain elevation (*Terrain DEM*) and building structures (*Building DEM*).

### Input Parameters (`los_config_dialog.py`, `los_profile_dialog.py`)
| Parameter | Data Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `Terrain DEM` | Raster Layer | Yes | Raster Digital Elevation Model (DEM) for ground terrain. |
| `Building DEM` | Raster Layer | No | Raster Digital Surface Model (DSM) for building heights. |
| `Frequency (MHz)` | Float | Yes | Operating carrier frequency for Fresnel Zone calculation. |
| `Tx / Rx Height` | Float (m) | Yes | Transmitter (Tx) and Receiver (Rx) antenna height Above Ground Level (AGL). |

### Usage Steps
1. Activate the **LOS Map Tool** and click on the transmitter (Tx) and target (Rx) points on the map canvas.
2. Configure antenna heights and DEM raster layers in the configuration dialog.
3. Click **Calculate LOS** to generate the elevation profile chart window.
4. Obstructed points along the 1st Fresnel Zone will be highlighted in red.

</details>

---

<details>
<summary><b>4. 🎯 Best Cell Analysis</b> <i>(Click to expand/collapse)</i></summary>

### Description
Identifies and maps the dominant serving cell (*Best Server*) along test points or road drive paths (*route paths*).

### Input Parameters (`best_cell_dialog.py`, `best_cell_map_tool.py`)
| Parameter | Data Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `Route Line/Point Layer` | Vector Layer | Yes | Vector layer representing the test path/road. |
| `GCell Layer` | Vector Layer | Yes | Transmitting cell sector layer. |
| `Propagation Model` | Selection | Yes | Attenuation model (Standard / Cost 231 Hata / UMa-UMi). |
| `Sample Distance (m)` | Float | Yes | Distance between sampling points along the path. |

### Usage Steps
1. Open **Best Cell Analysis**.
2. Select the route layer and specify the sample point spacing.
3. Choose the appropriate propagation model for the clutter environment (e.g., Urban/Suburban).
4. Click **Run Calculation** to generate points/lines color-coded by Best Server.

</details>

---

<details>
<summary><b>5. 📊 Load Analysis & Offloading</b> <i>(Click to expand/collapse)</i></summary>

### Description
Analyzes network traffic load spatially based on *DL PRB Utilization* and *Downlink Throughput*, offering automatic recommendations for candidate offloading neighbors (Vertical & Horizontal).

### Input Parameters (`load_analysis.py`, `vertical_load_engine.py`, `horizontal_load_engine.py`)
| Parameter | Data Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `PM Counter Data` | DB / CSV | Yes | Cell-level PRB utilization and throughput performance counters. |
| `High Load PRB (%)` | Float | Yes | Threshold for high-capacity sectors (e.g., > 75%). |
| `Low Load PRB (%)` | Float | Yes | Threshold for available offload target sectors (e.g., < 40%). |
| `Offload Type` | Selection | Yes | **Vertical** (inter-frequency/layer) or **Horizontal** (intra-frequency/adjacents). |

### Usage Steps
1. Load PM Counter data into the Load Analysis engine.
2. Set high-load and low-load PRB percentage thresholds.
3. Run **Vertical Offload** to evaluate co-located sectors across different frequency layers.
4. Run **Horizontal Offload** to evaluate adjacent co-layer sectors spatially.

</details>

---

<details>
<summary><b>6. 📈 KPI Trend Analysis</b> <i>(Click to expand/collapse)</i></summary>

### Description
Visualizes historical performance statistics using interactive Matplotlib trend charts, complete with dynamic time breakdowns, custom SQL formulas, and multi-object trend comparisons.

### Input Parameters (`kpi_trend_dialog.py`, `kpi_trend_dialog_chart.py`)
| Parameter | Data Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `Data Source` | DuckDB / PG / CSV | Yes | Historical performance database connection. |
| `X-Axis` | Field Mapping | Yes | Time/Date dimension column (`Date`, `Time`, `Hour`). |
| `Legend / Object` | Field Mapping | Yes | Chart series grouping column (`CellName`, `TowerID`). |
| `Filter` | Field Mapping | No | Cascading filter hierarchy (`Region`, `Cluster`, `Site`). |
| `Custom Column (fx)` | SQL Expression | No | Calculated custom fields (e.g., `"Payload_DL" / 1024`). |

### Usage Steps
1. Launch the **KPI Trend** window.
2. Apply filter selections on the left pane (e.g., select a specific Tower ID).
3. Trend charts for configured KPI items will update dynamically.
4. Customize X-Axis display formatting or toggle grid layout modes (1/2/3/4 columns per row).

</details>

---

<details>
<summary><b>7. 🛰️ Coverage Prediction</b> <i>(Click to expand/collapse)</i></summary>

### Description
Simulates and estimates spatial RSRP signal coverage on the map canvas using empirical propagation models.

### Input Parameters (`coverage_prediction_dialog.py`, `selected_cell_predict_*.py`)
| Parameter | Data Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `Tx Power (dBm)` | Float | Yes | Transmitter output power (default: 46 dBm). |
| `Antenna Gain (dBi)` | Float | Yes | Transmitter antenna gain (default: 18 dBi). |
| `Prediction Radius` | Float (m) | Yes | Maximum radial distance for simulation grid. |
| `Propagation Model` | Selection | Yes | Model choice: *Standard*, *Cost 231 Hata*, *Path Specific Terrain*, or *3GPP UMa/UMi*. |

### Usage Steps
1. Select the **Coverage Map Tool** and click on a sector on the map canvas.
2. Configure transmitter radio parameters in the modal dialog.
3. Click **Predict Coverage** to render an RSRP coverage heatmap layer.

</details>

---

<details>
<summary><b>8. 🕸️ Spider Graph</b> <i>(Click to expand/collapse)</i></summary>

### Description
Renders interactive spider lines connecting Measurement Report (MR) user sample points to their respective serving cells.

### Input Parameters (`spider_graph_map_tool.py`)
| Parameter | Data Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `MR DuckDB File` | File Path | Yes | DuckDB database containing MR sample coordinates. |
| `Lookup Keys` | JSON/Pairs | Yes | Relational field pair (e.g., GCell `Cell_ID` = MR `serving_cell`). |
| `Max Lines per Cell` | Integer | No | Maximum number of sample spider lines rendered per cell. |

### Usage Steps
1. Select the **Spider Graph Tool** from the toolbar.
2. Click on a target sector on the canvas.
3. KRAKEN queries DuckDB and draws spider lines to sample points with custom styling.

</details>

---

<details>
<summary><b>9. 🔀 CrossFeeder Detection</b> <i>(Click to expand/collapse)</i></summary>

### Description
Automates antenna feeder swap verification (*cross-sector detection*) by evaluating MR sample bearing angles against physical sector azimuths.

### Input Parameters (`xfeeder_map_tool.py`)
| Parameter | Data Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `Target Tower ID` | String | Yes | Tower/Site ID to evaluate across all sectors. |
| `Band Filter` | Selection | Yes | Band filtering option (All Bands or specific Band). |
| `Dominance Ratio` | Float | System | Threshold ratio for MR samples pointing to neighbor sectors (> 65%). |

### Usage Steps
1. Activate the **CrossFeeder Tool** and click a sector on the target site.
2. In the pop-up dialog, choose the Band filter (e.g., Band 1800).
3. KRAKEN fetches MR samples from DuckDB, renders memory spider line layers, and displays a summary dialog with status flags (**Normal**, **Crossed**, or **Warning**).

</details>

---

<details>
<summary><b>10. 🌐 Transport Topology</b> <i>(Click to expand/collapse)</i></summary>

### Description
Visualizes transport and transmission topology (Microwave link hops & Fiber Optic paths) connecting network nodes.

### Input Parameters (`topology_dialog.py`, `topology_map_tool.py`, `topo_drawing.py`)
| Parameter | Data Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `Transport Link Data` | File (CSV/DB) | Yes | Table containing link topology endpoints (Node A to Node B). |
| `Node Coordinates` | Float | Yes | Table storing Lat/Lon position coordinates per Node ID. |
| `Link Type` | String | No | Classification field (MW Hop / FO Cable / Ethernet). |

### Usage Steps
1. Open the **Transport Topology Dialog**.
2. Load transport link dataset files.
3. Click **Build Topology** to render node points and link path lines on the QGIS Canvas.

</details>

---

## ❓ Troubleshooting & FAQ

* **Q: Why does the Excel/CSV to DuckDB conversion fail?**
  * **A:** Ensure `duckdb`, `pandas`, and `openpyxl` are properly installed in your QGIS Python environment via OSGeo4W Shell.
* **Q: Why are KPI or MR queries slow?**
  * **A:** Use converted native `.duckdb` files instead of raw large CSV files. DuckDB uses columnar storage optimized for analytical performance.
* **Q: Is KRAKEN protected against SQL Injection in custom columns?**
  * **A:** Yes, KRAKEN applies strict identifier escaping using `quote_identifier()` across all custom expressions, schemas, tables, and column fields.

---

<div align="center">
  <sub>KRAKEN © 2026 | Developed for Network Engineering Optimization</sub>
</div>