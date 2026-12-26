# ICC Men's T20 World Cup — Analytics & Match Prediction

End-to-end data analytics and machine learning project analyzing **19 years of Men's T20 World Cup cricket (2007–2026)** using **Python, SQLite, SQL, Plotly, Scikit-Learn, and Power BI**.

---

## Project Pipeline

1. **Data Ingestion (Python):** Downloads ball-by-ball T20 International JSON data from [Cricsheet](https://cricsheet.org/) (`5,922` matches / `1,337,285` deliveries) and filters to **334 Men's T20 World Cup matches** and **76,446 deliveries**.
2. **Database & SQL Analysis (SQLite + SQL):** Loads `matches` and `deliveries` into `t20_worldcup.db` and runs analytical queries (CTEs, window functions `RANK() OVER`, phase aggregations, and venue splits).
3. **Interactive Visualizations (Plotly):** Generates charts for top run scorers, over-by-over scoring curves, and venue batting-first win rates.
4. **Match Outcome Prediction (Scikit-Learn):** Compares a historical win-rate baseline against a dynamic **Elo Rating** Logistic Regression model across all Men's T20Is.
5. **BI Reporting (Power BI):** Exports clean, analysis-ready datasets (`matches.csv`, `deliveries.csv`, `venues.csv`, `teams.csv`) for interactive dashboarding.

---

## Key Findings

- **Death Overs Acceleration:** Scoring jumps from **6.99 runs/over** in the Powerplay (overs 1–6) and **7.26** in the Middle overs (7–16) to **9.00 runs/over** in the Death overs (17–20).
- **Toss / Batting-First Balance:** Across 324 matches with a result, batting first wins **49.7%** of the time overall—though individual venues show strong bias.
- **Top Performers (min. 300 balls):**
  - **Highest Run Scorers:** Virat Kohli (`1,218`), Rohit Sharma (`1,137`), Jos Buttler (`1,061`), Mahela Jayawardene (`1,020`)
  - **Highest Strike Rate:** Shahid Afridi (`150.8`), Suryakumar Yadav (`145.8`), Kevin Pietersen (`145.0`)
  - **Best Economy:** Samuel Badree (`5.75`), Daniel Vettori (`5.82`), Jasprit Bumrah (`5.91`)
- **Most Consistent Teams (min. 20 matches):** India (**70.9%** win rate), South Africa (**67.3%**), Australia (**63.3%**), Pakistan (**61.1%**).

---

## Match Prediction Results (Test Set: 128 Matches, 2022–2026)

| Model | Features | Accuracy |
| :--- | :--- | :---: |
| Majority Class Baseline | Always predict `team1` | `53.1%` |
| Baseline Logistic Regression | Historical World Cup win % diff + toss | `50.0%` |
| **Elo Rating Logistic Regression** | **Dynamic T20I Elo rating difference (`K=32`)** | **`64.1%`** |

---

## Power BI Dashboard

### 1. Tournament Overview (2007–2026)
![Power BI Tournament Overview](images/powerbi_overview.png)

### 2. Player Performance & Phase Scoring
![Power BI Players Analysis](images/powerbi_players.png)

### 3. Batting-First Win % by Venue (Min. 10 Matches)
![Power BI Venue Analysis](images/powerbi_venues.png)

---

## Repository Structure

```text
t20-worldcup-analytics/
├── README.md
├── images/
│   ├── powerbi_overview.png
│   ├── powerbi_players.png
│   └── powerbi_venues.png
└── notebooks/
    └── T20_CRICKET_WORLDCUP.ipynb    # Full Colab notebook (ETL, SQL, Plotly, Elo ML, CSV exports)
```

---

## Tech Stack
- **Python:** `pandas`, `numpy`, `sqlite3`, `plotly`, `scikit-learn`
- **SQL:** SQLite (CTEs, window functions, aggregations)
- **BI:** Power BI
- **Data Source:** [Cricsheet](https://cricsheet.org/) T20I JSON dataset
