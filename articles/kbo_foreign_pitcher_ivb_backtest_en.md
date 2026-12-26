# Backtesting KBO Foreign-Pitcher Recruiting Signals: Why US `HR/9` Failed and Only 16-Inch Fastball `IVB` Survived

> An out-of-sample evaluation of seven scouting outlier flags across 2019–2026 KBO foreign debuts and 58,000 pre-KBO Statcast tracking pitches (2024–2026).  
> Full reproducible code, SQL layer, and validation tables are available in [`kbo-foreign-scouting`](https://github.com/chominki2020-afk/kbo-foreign-scouting) and the [3-tab Tableau Public Dashboard](https://public.tableau.com/shared/R9XPBZ4K7).

---

## 1. Intuition vs. Out-of-Sample Reality in Foreign Player Recruiting

Every offseason, KBO front offices sift through hundreds of Triple-A and MLB depth arms under a $1M first-year cap. Several intuitive scouting rules dominate those conversations:

- *"Avoid pitchers with a high US `HR/9`—they'll get crushed in the KBO."*
- *"Be careful with hitters who struck out over 32% in a brief MLB call-up or slumped the year before."*
- *"High-ride four-seam fastballs (high induced vertical break, `IVB`) play up in KBO strikeout rates."*

All three sound plausible. None should enter a recruiting board without out-of-sample proof.  
After building a two-stage Empirical-Bayes league translation model (`kbo-foreign-scouting`, normalizing Triple-A PCL vs. IL environments and translating US `K%` and `BB%` into KBO `FIP-`), I tested **seven candidate 90% prediction-interval outlier flags** strictly out-of-sample across 2019–2026 debuts to see which signals actually predict KBO residuals beyond the baseline model.

---

## 2. The Backtest Verdict: Only One Upside Signal Survived

| Role | Candidate Signal Rule | Window & Sample | Flagged Group Actual KBO Outcome | Rest Actual KBO Outcome | `p-value` | Decision |
| --- | --- | --- | --- | --- | ---: | --- |
| **Pitcher** | **4-Seam `IVB ≥ 16.0 in` (Upside)** | **2024–2026 (`n = 33`)** | **`K% 24.6%` (`+3.7%p`) · `FIP- 79.3` (`-9.2`)** | **`K% 21.5%` (`+1.2%p`) · `FIP- 86.5` (`-3.4`)** | **0.033** | **Adopted** |
| Pitcher | Prior-year same-level `FIP-` dip | 2019–2026 (`n = 100`) | `FIP- 91.9` (resid `+1.4`, miss-low `11.5%`) | `FIP- 86.2` (resid `-3.5`, miss-low `5.4%`) | 0.434 | Soft note (non-sig) |
| **Pitcher** | **US `HR/9 ≥ 1.35` (Downside candidate)** | **2019–2026 (`n = 100`)** | **`FIP- 86.9` (resid `-1.4`, miss-low `7.5%`)** | **`FIP- 88.2` (resid `-2.8`, miss-low `6.7%`)** | **0.749** | **Rejected & Pruned** |
| Batter | `AA ≥ 50%` or total `PA < 300` | 2019–2026 (`n = 54`) | `OPS+ 94.7` · `K%` resid `-3.0%p` | `OPS+ 118.6` · `K%` resid `-0.5%p` | 0.066 | Borderline caution |
| Batter | Prior-year same-level `OPS+` surge | 2019–2026 (`n = 54`) | `OPS+ 127.5` · `K%` resid `+0.6%p` | `OPS+ 114.4` · `K%` resid `-1.0%p` | 0.242 | Soft note (non-sig) |
| **Batter** | **MLB call-up `30+ PA` & `K% ≥ 32%`** | **2019–2026 (`n = 54`)** | **`OPS+ 118.4` · `K%` resid `+0.0%p`** | **`OPS+ 116.4` · `K%` resid `-0.9%p`** | **0.935** | **Rejected & Pruned** |
| **Batter** | **Prior-year same-level `OPS+` dip** | **2019–2026 (`n = 54`)** | **`OPS+ 124.4` · `K%` resid `-3.6%p`** | **`OPS+ 114.2` · `K%` resid `+0.4%p`** | **0.319** | **Rejected (Mean Reversion)** |

---

## 3. Why `HR/9` and Recent-Slump Warnings Failed

### US `HR/9 ≥ 1.35` (`p = 0.749`)
The 40 incoming pitchers flagged for high US home-run rates actually posted a slightly *better* KBO `FIP-` (`86.9`) than the 60 unflagged pitchers (`88.2`). In feature screening, raw US `HR/9` correlated at `r = -0.111` with KBO outcomes and was rejected.

Two structural factors explain why:
1. **Triple-A Environment Distortion (The PCL Tax)**: Over 2023–2026, the Pacific Coast League averaged a `.803` OPS—36 points higher than the International League (`.767`) and 82 points above MLB (`.721`). Raw Triple-A `HR/9` heavily mixes ballpark altitude and offense environment with true pitcher skill.
2. **High Sampling Variance**: Home-run rate is far noisier than `K%` or `BB%`, making 1–2 seasons of minor-league `HR/9` a weak predictor across leagues.

### Batter Prior-Year Slumps (`p = 0.319`, Wrong Direction)
Hitters whose same-level US `OPS+` dipped the prior year (`n = 14`) rebounded to a **`124.4` KBO `OPS+`**—10 points *higher* than the unflagged group (`114.2`). Leaving a naive "recent decline" red flag on a scouting board would actively penalize undervalued mean-reversion bounce-back candidates.

---

## 4. Why 4-Seam `IVB ≥ 16.0 in` Survived (`p = 0.033`)

Across 33 KBO foreign pitcher debuts (2024–2026) with pre-KBO tracked four-seamers, I tested fastball velocity, spin rate (RPM), extension, secondary whiff rate, and four-seam `IVB` against KBO strikeout outcomes. **Only four-seam `IVB` significantly predicted KBO `K%` (`r = +0.324`, 95% CI `[+0.05, +0.56]`).**

Pitchers with `IVB ≥ 16.0 in` (`n = 14`) beat their box-score model projections by **`+3.7%p` in `K%` (`24.6%`)** and **`-9.2` points in `FIP-` (`79.3`)**:

| Debut | Pitcher (KBO Club) | Pre-KBO 4-Seam `IVB` | Pred `K%` → Actual `K%` | Pred `FIP-` → Actual `FIP-` |
| --- | --- | ---: | --- | --- |
| 2024 | Jordan Balazovic (Doosan) | 18.0 in | 21.0% → **27.6%** (`+6.6%p`) | 93.8 → **72.7** |
| 2025 | Riley Thompson (NC) | 16.1 in | 20.8% → **30.5%** (`+9.7%p`) | 93.6 → **76.9** |
| 2025 | Adam Oller (KIA) | 16.7 in | 22.3% → **27.3%** (`+5.0%p`) | 88.1 → **69.0** |
| 2025 | Alec Gamboa (Lotte) | 16.5 in | 17.9% → **24.6%** (`+6.7%p`) | 100.6 → **80.3** |
| 2026 | Elvin Rodríguez (Lotte) | 18.8 in | 18.3% → **26.8%** (`+8.5%p`) | 91.2 → 93.2 |
| 2026 | Chris Paddack (Samsung) | 18.1 in | 21.9% → **26.4%** (`+4.5%p`) | 80.6 → **65.2** |
| 2026 | Davis Daniel (KT) | 17.0 in | 21.2% → **30.3%** (`+9.1%p`) | 86.9 → **56.2** |

Box-score `K%` and `BB%` already price in average velocity and command, but vertical ride at the top of the zone captures pitch-shape dominance that KBO hitters face far less frequently than MLB hitters.

---

## 5. Honest Counter-Examples and Limitations

A statistically significant edge is a probabilistic tie-breaker, not a guarantee:

- **High-IVB Miss**: Matt Sauer (KT, 2026) carried `16.1 in` four-seam IVB at `152.0 km/h`, yet posted `15.6% K%` (`-5.2%p`) and `107.9 FIP-`.
- **Low-IVB Ace**: Kyle Hart (NC, 2024) threw a `13.7 in` IVB fastball at `145.1 km/h`, yet dominated KBO (`28.8% K%`, `66.4 FIP-`) through command and secondary pitch mix.
- **Small Sample (`n = 33`)**: Because public pitch-level tracking covers only 2024–2026 debuts so far, high IVB is surfaced as a **separate upside scouting flag** alongside the core 2-stage `FIP-` projection rather than overwritten into the regression weights.

---

## 6. Takeaway for Baseball R&D Boards

It is easy to decorate a scouting dashboard with dozens of intuitive warning badges. Pruning three plausible but false-alarm flags (`HR/9`, MLB call-up `K%`, and prior-year batter dips) while keeping validated high-IVB upside (`p = 0.033`) and small-sample caution (`p = 0.066`) makes the board quieter—and far more trustworthy for front-office decisions.

---

*Links*  
- Repository: [chominki2020-afk/kbo-foreign-scouting](https://github.com/chominki2020-afk/kbo-foreign-scouting)  
- Interactive 2027 Board (Streamlit): [kbo-foreign-scouting.streamlit.app](https://kbo-foreign-scouting-f3zmsk2lrv78ijgrl2wkzx.streamlit.app/)  
- Interactive 3-Tab BI Dashboard: [Tableau Public](https://public.tableau.com/shared/R9XPBZ4K7)
