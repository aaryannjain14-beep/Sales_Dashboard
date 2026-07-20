# 📊 Sales Dashboard — Streamlit + Plotly + VADER Sentiment (No pandas/numpy)

An interactive sales analytics dashboard built with **Streamlit** (UI/web app),
**Plotly** (interactive charts), and **VADER** (pure-Python, lexicon-based
sentiment analysis on customer reviews).

**This version deliberately avoids pandas and numpy entirely.** Both rely on
compiled C-extension DLLs, and on locked-down corporate Windows machines an
Application Control policy (AppLocker/WDAC) can block those DLLs from
loading — which crashes pandas/numpy on import even after `pip install`
succeeds. Instead, this project uses only Python's built-in `csv` module for
data loading, plain loops/`collections.defaultdict` for aggregation, and
`plotly.graph_objects` fed with plain Python lists. Runs locally in VS Code
and opens in your browser at `http://localhost:8501`.

## Features
- KPI cards: Total Revenue, Orders, Units Sold, Avg Order Value, % Positive Reviews
- Revenue trend line chart (weekly)
- Revenue by Region (bar) and by Category (donut)
- Top 10 products by revenue
- Sales rep performance chart
- **Customer review sentiment analysis** (Positive / Neutral / Negative) using VADER
- Polarity vs Subjectivity scatter plot
- Live "type your own review" sentiment tester
- Sidebar filters: date range, region, category, sentiment
- Download filtered data as CSV

---

## 📁 Project Structure
```
sales_dashboard/
│
├── app.py                 # Main Streamlit dashboard app
├── generate_data.py        # Script that generated the sample dataset (optional, already run)
├── requirements.txt        # Python dependencies
├── README.md                # This file
└── data/
    └── sales_data.csv       # Sample sales dataset (1200 rows, includes customer reviews)
```

---

## ✅ Prerequisites
- **Python 3.9+** installed
- **VS Code** installed
- (Recommended) VS Code extension: *Python* (by Microsoft)

Check your Python version:
```bash
python --version
```

---

## 🚀 Step-by-Step: Run in VS Code

### 1. Unzip and open the project
Unzip `sales_dashboard.zip` anywhere on your machine, then in VS Code:
`File → Open Folder... → select the sales_dashboard folder`

### 2. Open a terminal in VS Code
`Terminal → New Terminal` (or `` Ctrl+` ``)

### 3. Create a virtual environment (recommended)
```bash
python -m venv venv
```
Activate it:
- **Windows (PowerShell):** `venv\Scripts\Activate.ps1`
- **Windows (cmd):** `venv\Scripts\activate.bat`
- **macOS / Linux:** `source venv/bin/activate`

When active, your terminal prompt should show `(venv)`.

### 4. Install dependencies
```bash
pip install -r requirements.txt
```
> On a work/managed PC and see "Application Control policy has blocked this
> file" for `pip.exe`? Use `python -m pip install -r requirements.txt`
> instead — see Troubleshooting below.

### 5. Run the app
```bash
streamlit run app.py
```
> Same policy blocking `streamlit.exe`? Use `python -m streamlit run app.py`
> instead.

(No extra corpus/download step needed — VADER ships its lexicon inside the
package itself, unlike TextBlob/NLTK.)

### 6. View the output
Streamlit will automatically open your default browser at:
```
http://localhost:8501
```
If it doesn't open automatically, copy that URL into your browser manually.
The terminal will also show a **Network URL** if you want to view it from
another device on the same Wi-Fi.

### 7. Stop the app
Go back to the VS Code terminal and press `Ctrl+C`.

---

## 🔄 Using Your Own Data
Replace `data/sales_data.csv` with your own file, keeping these columns
(or edit `app.py` to match your column names):

| Column          | Type   | Description                        |
|-----------------|--------|-------------------------------------|
| OrderID         | text   | Unique order identifier             |
| OrderDate       | date   | YYYY-MM-DD                          |
| Region          | text   | Sales region                        |
| Category        | text   | Product category                    |
| Product         | text   | Product name                        |
| SalesRep        | text   | Sales representative name           |
| Quantity        | number | Units sold                          |
| UnitPrice       | number | Price per unit                      |
| DiscountPct     | number | Discount percentage (0-100)         |
| Revenue         | number | Final revenue for the order         |
| CustomerReview  | text   | Free-text customer review           |

Then rerun `streamlit run app.py`.

---

## 🛠 Troubleshooting

**"streamlit: command not found"**
→ Your virtual environment isn't activated, or dependencies weren't installed. Re-run steps 3–4.

**Port 8501 already in use**
→ Run on a different port: `streamlit run app.py --server.port 8502`

**Blank / white page in browser**
→ Refresh the page, or check the VS Code terminal for error messages.

**"streamlit.exe failed to run: An Application Control policy has blocked this file"**
→ Same issue as pip.exe below — run it as a module instead:
```powershell
python -m streamlit run app.py
```

**"pip.exe failed to run: An Application Control policy has blocked this file"**
→ Your organization's App Control / AppLocker policy blocks `.exe` wrapper
files directly. Run pip as a module through the (allowed) python.exe instead:
```powershell
python -m pip install -r requirements.txt
```
Use this `python -m <tool>` pattern for any Python command-line tool that
gets blocked this way.

**"ImportError: DLL load failed ... An Application Control policy has blocked this file" (numpy/pandas)**
→ This is exactly why this project avoids pandas/numpy entirely — see the
note at the top of this README. If you're using the current version of
`app.py` and still see this error, double-check you're not running an older
cached copy of the file, and that `requirements.txt` does not list pandas or
numpy directly (they may still get installed transitively as a dependency of
Streamlit itself — that's fine, since the app never imports them at runtime).

---

## 📦 Tech Stack
- [Streamlit](https://streamlit.io/) — web app framework
- [Plotly](https://plotly.com/python/) (`graph_objects`) — interactive charts
- [VADER Sentiment](https://github.com/cjhutto/vaderSentiment) — lexicon-based sentiment analysis, pure Python (no compiled dependencies)
- Python's built-in `csv` and `collections` modules — data loading and aggregation (no pandas/numpy)
