# ⚾ Minki Cho (조민기) — Baseball Data Analytics Portfolio

> **시간 순서 검증을 통과한 모델만 남기고, 실패한 가설도 투명하게 기록합니다.**  
> *Out-of-sample validated baseball analytics across Python, R, SQL, and Tableau — keeping only what survives blind testing, and documenting what fails.*

KBO 구단 R&D 및 MLB Baseball Analytics 직무를 목표로, 투구 트래킹(Statcast/TrackMan), 리그 전환 스카우팅, 통계 모델링, 대용량 투구 SQL 웨어하우스, 코치·프런트용 자동 리포트와 BI 대시보드를 엔드투엔드로 구축하고 있습니다.

---

## 주요 프로젝트 (5 Flagship Projects)

| 프로젝트 | 핵심 문제 & 스택 | 검증된 핵심 결과 | 라이브 & 문서 |
| --- | --- | --- | --- |
| **[1. Baseball_AI](https://github.com/chominki2020-afk/Baseball_AI)** | MLB Statcast 3시즌(210만 구+) 볼배합 추천·선수 개선·TTO·프레이밍/ABS·Stuff+/터널링·내야 수비 14건 검증<br/>`Python` `LightGBM` `Hierarchical Bayes` `Streamlit` | 2024 학습 → 2025/2026 블라인드 검증; 계층 베이즈 90% 구간 89% 보정; 릴리스 What-if(`r = -0.06`)·타깃 누수 스윙 모델 기각 | [Streamlit 데모](https://baseball-ai-cho.streamlit.app) · [English README](https://github.com/chominki2020-afk/Baseball_AI/blob/main/README_EN.md) |
| **[2. KBO Foreign Scouting](https://github.com/chominki2020-afk/kbo-foreign-scouting)** | MLB/AAA(PCL·IL) → KBO 외국인 성적 전환 모델 & 2027 영입 스카우팅 보드<br/>`SQL (SQLite)` `Empirical Bayes` `Tableau Public` `Streamlit` | 2026 완전 블라인드 투수 2단계 `FIP-` RMSE `18.7`(`r = +0.483`), 타자 `K% r = +0.436` · `BB% r = +0.494`; 오탐 신호 3종 기각, 포심 `IVB ≥ 16in`(`p = 0.033`) 채택 | [Streamlit 보드](https://kbo-foreign-scouting-f3zmsk2lrv78ijgrl2wkzx.streamlit.app/) · [Tableau Public 3탭](https://public.tableau.com/shared/R9XPBZ4K7) · [English README](https://github.com/chominki2020-afk/kbo-foreign-scouting/blob/main/README_EN.md) |
| **[3. Pitch Tracking Report R](https://github.com/chominki2020-afk/pitch-tracking-report-r)** | 2026 MLB 71.2만 구 2D 스트라이크존 GAM 곡면 · 혼합효과 피로도/팔각도 · TrackMan 스타일 1페이지 자동 리포트<br/>`R` `mgcv` `lme4` `Quarto` `testthat` | 전반기→후반기 159.9k 스윙 외표본 AUC `0.7383`; `Location+` 재현 상관 `r = +0.703`; 투수 간 팔각도 SD 기각(`p = 0.471`) vs 투수 내 1구 이탈 유의(`p = 1.8e-7`) | [라이브 1페이지 리포트 6종](https://chominki2020-afk.github.io/pitch-tracking-report-r/) · [English README](https://github.com/chominki2020-afk/pitch-tracking-report-r/blob/main/README_EN.md) |
| **[4. Statcast SQL Warehouse](https://github.com/chominki2020-afk/statcast-sql-warehouse)** | 2024–2026 MLB 212만 구 투구별 스타 스키마 웨어하우스 & 쿼리 최적화 벤치마크<br/>`SQLite` `DuckDB` `Parquet` `EXPLAIN QUERY PLAN` | 복합·부분 인덱스로 단건 조회 `111×`(`4.52 ms`, DuckDB 대비 4× 빠름), 비-SARGable 재작성 `219×`, DuckDB 분할 Parquet 용량 `13.1×` 압축·리그 집계 `8–30×` 가속 | [SQL 최적화 가이드](https://github.com/chominki2020-afk/statcast-sql-warehouse/blob/main/docs/SQL_OPTIMIZATION_GUIDE.md) · [English README](https://github.com/chominki2020-afk/statcast-sql-warehouse/blob/main/README_EN.md) |
| **[5. MLB Bat Tracking Analytics](https://github.com/chominki2020-afk/mlb-bat-tracking-analytics)** | 2024–2026 MLB 97.9만 스윙(Savant 경쟁 스윙 88.0만)·체인지업/스플리터 29.1만 구 2025 신규 스윙 기하 지표 검증 & 4탭 탐색기<br/>`DuckDB` `RidgeCV` `Bootstrap` `Streamlit` `Plotly` | 스윙 궤적 기울기 `r = 0.929` 등 고유 스킬 입증; 2026 블라인드 `Barrel%` 단측 개선(`p = 0.029`, Holm `0.116`)·`Hard-Hit%` 기각(`p = 0.983`); 낮은 로우-IVB 체인지업 `>20°` 헛스윙 `65.0%` | [Streamlit 탐색기](https://mlb-bat-tracking-analytics-hdduowmtinqg2vqjri7gj2.streamlit.app/) · [상세 연구 리포트](https://github.com/chominki2020-afk/mlb-bat-tracking-analytics/blob/main/docs/FINDINGS_REPORT.md) · [English README](https://github.com/chominki2020-afk/mlb-bat-tracking-analytics/blob/main/README_EN.md) |

---

## 분석 원칙 (Validation-First Principles)

1. **엄격한 시간 순서 검증 (Strict Temporal Validation)**: 과거 시즌으로 학습·보정하고 미래 시즌·후반기 블라인드 데이터로만 평가합니다.
2. **기각된 가설의 투명한 기록 (Explicit Rejection of Failed Hypotheses)**: 박스스코어 기반 외국인 중도 퇴출 분류기(AUC 0.38–0.45), 미국 `HR/9` 경보(`p = 0.749`), 투수 릴리스 What-if(`r = -0.06`), 투수 간 팔각도 SD 랭킹 피처(`p = 0.471`), 배트 트래킹 `Hard-Hit%` 스윙 기하 추가 모델(`p = 0.983`)처럼 외표본을 통과하지 못한 아이디어는 과감히 제외하고 원인을 문서화합니다.
3. **현장 전달과 재현성 (Coach-Ready Delivery & Reproducibility)**: 코치·프런트가 바로 열 수 있는 1페이지 HTML 리포트·Tableau 대시보드·Streamlit 보드와 함께, 자동 검증 테스트(`testthat` 72항목, SQL 웨어하우스 125항목, 배트 트래킹 69항목 + Streamlit `AppTest`)로 재현성을 보장합니다.

---

## 기술 스택 (Tech Stack)

| 영역 | 도구 & 기술 |
| --- | --- |
| **언어 & 통계·ML** | Python (`pandas`, `scikit-learn`, `LightGBM`), R (`data.table`, `mgcv`, `lme4`, `ggplot2`, `gt`, `testthat`) |
| **SQL & 데이터 웨어하우스** | SQLite (복합·부분 커버링 인덱스 · 실행 계획 튜닝), DuckDB, Hive-Partitioned Parquet, SQLD |
| **BI & 리포트 자동화** | Tableau Public (Relationship · 컨텍스트 필터 · 필터 액션), Quarto (매개변수화 1페이지 HTML 리포트), Streamlit, Plotly |
| **야구 도메인** | MLB Statcast · TrackMan 투구/타구/배트 트래킹 (`Attack Angle` · `Swing-Path Tilt`), 세이버메트릭스 (`FIP-`, `OPS+`, `xwOBACON`, `Stuff+`, `Location+`, TTO, 프레이밍) |

---

## 분석 칼럼 (Selected Writing)

- **KBO 외국인 투수 영입 백테스트: 왜 미국 `HR/9`는 실패하고 포심 수직 무브먼트(`IVB`) 16인치만 살아남았을까** — [한국어 전문](articles/kbo_foreign_pitcher_ivb_backtest_ko.md) · [English Version](articles/kbo_foreign_pitcher_ivb_backtest_en.md)

---

## About (English Summary)

I am an undergraduate student in AI & Big Data Convergence Management at Kookmin University preparing for **KBO R&D and MLB Baseball Analytics** roles. Across five end-to-end open-source repositories, I build reproducible baseball pipelines spanning **Python machine learning**, **R statistical modeling & Quarto coach reports**, **2.12M-pitch SQL warehousing & query optimization**, **2024–2026 bat-tracking & pitch-plane validation**, and **Tableau Public / Streamlit scouting dashboards**—all grounded in chronological holdout testing and honest uncertainty intervals.
