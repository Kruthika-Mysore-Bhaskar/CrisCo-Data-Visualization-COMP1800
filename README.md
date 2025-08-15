# ChrisCo Data Visualisation (COMP1800)

**Author:** Kruthika Mysore Bhaskar  

**Notebook:** `code_comp_1800_001354599.ipynb`  

**Report (PDF):** `Report_comp_1800_001354599.pdf`

A visual data exploration for **ChrisCo**, a fictional UK retail chain with 40 stores.  
This project demonstrates end‑to‑end exploratory data analysis and visualisation in Python (Jupyter/Colab)
using **Pandas**, **NumPy**, **Matplotlib**, **Seaborn**, and **Bokeh** (for interactivity).

> Highlights:
> - Cohesive analytical narrative (seasonality, correlations, segmentation, anomalies)
> - 8 curated visualisations (2 interactive) with clear business-oriented commentary
> - Clean, reproducible notebook with markdown guidance

---

## ✨ What’s inside

- `Report_comp_1800_001354599.pdf` — polished report with 8 visualisations and discussion.
- `code_comp_1800_001354599.ipynb` — supporting notebook with additional exploration and interactive charts.
- `LICENSE` — MIT; feel free to reference responsibly.
- `.gitignore` — Python + Jupyter ignores.

## 🧠 Key findings (at a glance)

- **Seasonality:** Customer visits trough in **February** and peak in **December**.  
- **Correlations:** Strong positive links between **store size**, **staff count**, and **marketing spend**; weaker ties for overheads.  
- **Segmentation:** High/Medium/Low volume grouping surfaces the top performers (e.g., VPA / WPT / XCM) and improvement candidates.  
- **Store lifecycle:** Mostly stable operations with **mid‑year openings** and a couple of closures indicating targeted adjustments.  
- **Operational insight:** Higher volume → higher overheads; outliers (e.g. high overhead for modest marketing) flagged for review.

*(Full rationale and visuals are in the PDF and notebook.)*

## 🛠️ Tech stack

- Python 3.x, Jupyter/Colab  
- pandas, numpy, matplotlib, seaborn, bokeh

## 🚀 Run locally

1. Clone the repo
   ```bash
   git clone https://github.com/<your-username>/ChrisCo-Data-Visualisation-COMP1800.git
   cd ChrisCo-Data-Visualisation-COMP1800
   ```
2. (Optional) Create a virtual environment
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Launch Jupyter
   ```bash
   jupyter notebook
   ```

> **Note:** The original dataset paths are per‑student. Replace with your own or mock sample data if reproducing.

## 🖼️ Visualisations (curated sample)

- **Time series:** Daily customers with rolling average per store
- **Correlation heatmap:** Store‑level features
- **Seasonality:** Monthly customers across all stores
- **Segmentation:** Customers by store volume (Low/Medium/High)
- **Lifecycle:** Store activity periods (open/closed/new)
- **Ops scatter:** Staff vs Overheads by segment
- **Interactive:** Store comparison (daily customers)
- **Interactive:** Marketing vs Overheads (hover to inspect outliers)

## 📣 Portfolio notes (for recruiters)

- Clear analytical framing → stakeholder‑friendly narrative
- Reproducible notebook & clean visuals
- Interactive components to explore hypotheses quickly
- Evidence of best practices (labelling, layout, colour discipline, commentary)

If this resonates with your team’s work, I’m happy to discuss how I can bring the same clarity to your data.

---

### 📜 License
MIT — see `LICENSE`

### 🙌 Acknowledgements
University coursework brief; visualisation libraries authors; teaching staff.
