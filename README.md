# Sales & Revenue Analytics Dashboard

### Thiranex Internship — Task 1 Submission (Multi-Track Matrices)

An autonomous, single-page business intelligence application built to ingest, normalize, and visualize sales performance metrics natively in the browser. This project is entirely client-side, dependency-contained, and database-agnostic.

---

## 🚀 Key Features

* **Dynamic File Ingestion:** Supports zero-server drag-and-drop or file-browse parsing for CSV and Excel (`.xlsx`, `.xls`) file formats using standalone `PapaParse` and `xlsx.js` engines.
* **Intelligent Auto-Mapping Heuristics:** Employs a schema-agnostic mapping algorithm that automatically identifies structural columns (Revenue, Quantity, Product, Region, and Dates) regardless of variable row positioning or naming conventions, safely prioritizing absolute accumulations over baseline numeric attributes.
* **Interactive Cross-Filtering Slicers:** Features state-persisted dropdown controls that instantly recalculate baseline data and redraw multiple interconnected visualization cards simultaneously.
* **Advanced Category vs. Region Cross-Matrix:** Features a multi-dimensional analytics table with self-normalizing heatmap cell highlights based on localized mathematical maximum performance thresholds.
* **Automated Executive Heuristic Insights:** Synthesizes raw records into clear, immediate natural language analytical text at the top of the workspace dashboard interface upon payload ingestion.

---

## 📊 Visualized Business Metrics & Core Components

1.  **KPI Value Blocks:** Displays dynamic multi-currency counts for Gross Revenue, Accumulative Volume, Average Unit Values, Segment Card Counting, and the leading individual asset performer.
2.  **Temporal Revenue Trends:** A responsive line graph using cubic-bezier smoothing to model performance over discovered time indices.
3.  **Proportional Category Mix:** A radial doughnut layout tracking structural segmentation.
4.  **Geographic Bar Matrix:** A distribution graph identifying top regional boundaries.
5.  **Numeric Scatter Correlations:** Pairs numerical arrays to uncover volumetric volume dependencies.
6.  **Top Performing Item Grids:** Tracks the top 10 products with internal dynamic horizontal proportional performance indicator bars.

---

## 🛠️ Built With

* **HTML5 / CSS3:** Modern, dark-mode architecture layout utilizing CSS Grid and Flexbox variables for a native application aesthetic.
* **JavaScript (ES6+):** Pure client-side analytical data parsing logic without backend processing bottlenecks.
* **Chart.js (v4.4.1):** Encapsulated vector canvas graph rendering engines.
* **PapaParse & XLSX.js:** Multi-format data extraction middleware.

---

## 📖 How to Run the Project Locally

Since this dashboard operates entirely within the client runtime environment, it requires no local compilation or dependency installations:

1. Download or clone this repository to your machine.
2. Double-click the `dashboard.html` file to launch it directly inside any standard modern web browser (Chrome, Edge, Safari, Firefox).
3. Click **"Use Demo Data"** to try out pre-configured metrics, or drop your own tracking sheet right into the ingestion box!
