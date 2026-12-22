# 🏏 IPL 2026 Ball-by-Ball Analysis

Exploratory data analysis of the first 16 matches of IPL 2026 (28 March to 10 April 2026) using Python.

## 📌 Objectives

- Compare team batting totals and boundary hitting
- Find top run scorers, six hitters and strike rates
- Identify leading wicket takers and economical bowlers
- Study dismissal types and scoring patterns by over

## 📂 Dataset

`ipl_2026_deliveries.csv`: 3,517 deliveries, 21 columns, covering match details, teams, batter, bowler, runs, extras and dismissals.

## 🛠️ Tools

Python · Pandas · NumPy · Matplotlib · Seaborn · Google Colab

## 🔍 Workflow

1. Load and inspect the data (shape, types, missing values)
2. Engineer features (total runs, fours, sixes, wickets, match phase)
3. Analyse batting, bowling, dismissals and over-by-over scoring
4. Visualise with bar, line and pie charts

## 📊 Key Insights

| Area | Finding |
|---|---|
| Most team runs | RR, 690 |
| Most team sixes | RR, 42 |
| Top run scorer | Vaibhav Sooryavanshi, 200 runs off the bat |
| Most sixes | Vaibhav Sooryavanshi, 18 |
| Most wickets | Ravi Bishnoi, 9 |
| Best economy (min. 30 balls) | Mohammed Shami, 5.25* |
| Most common dismissal | Caught, 73.4% |

\*Calculated counting each wide as one run. See limitations.

## ⚠️ Known Limitations

- Phase boundaries in the notebook are off: the powerplay group covers overs 1–5 and the middle group overs 6–15.
- The top-scorer chart includes extras.
- `boundary_runs` counts boundaries rather than runs.
- Strike rate includes wides as balls faced.
- Multi-run wides are likely undercounted in economy.
- Team figures are totals, not per-match averages.
- Only 16 matches are covered.

## 🚀 How to Run

```bash
git clone <your-repo-url>
cd <your-repo-folder>
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook ipl_analysis.ipynb
```

The notebook uses Google Colab’s upload widget. In Colab, run it and select the CSV when asked. To run locally, replace that cell with:

```python
df = pd.read_csv('ipl_2026_deliveries.csv')
```

## 📁 Project Structure

```
├── ipl_analysis.ipynb
├── ipl_2026_deliveries.csv
├── IPL_Analysis_Report.md
└── README.md
```

## 🔮 Future Work

- Correct the limitations above
- Run rate and wickets by match phase
- Venue-wise analysis and an interactive dashboard

## 👤 Author

**Harsh**, B.Tech Computer Science & Engineering
