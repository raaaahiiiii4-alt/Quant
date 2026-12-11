# 🚀 QUANT BOOTCAMP: 3-MONTH INTENSIVE
**Two Friends | 5-10 hrs/week each | Goal: Build a hiring-grade portfolio**

---

## ⚠️ REALITY CHECK

| Metric | Typical Quant Hire | This Bootcamp |
|--------|-------------------|---------------|
| **Time** | 2-4 years full-time | 3 months part-time |
| **Math** | PhD-level stochastic calc | Core intuition + implementation |
| **Code** | Production C++/Python | Clean Python, tested, documented |
| **Output** | 3-5 original research projects | **2 polished projects + 1 replication** |
| **Result** | Job-ready researcher | **Strong Quant Dev applicant / Research intern candidate** |

**This gets you a portfolio that gets interviews for Quant Developer roles. Researcher roles need more time. Treat this as Phase 1.**

---

## 👥 TEAM PROTOCOL (Two Friends)

### **Roles (Rotate Weekly)**
| Role | Responsibilities |
|------|------------------|
| **Driver** | Codes the main deliverable this week |
| **Navigator** | Reviews code, writes tests, documents, researches blockers |

### **Weekly Rhythm**
| Day | Activity | Duration | Both Attend? |
|-----|----------|----------|--------------|
| **Mon** | **Planning Sync** (30 min) | Review tracker, assign Driver/Navigator, unblock | ✅ Yes |
| **Tue-Thu** | **Deep Work** | 1.5-2h each (async) | ❌ No |
| **Fri** | **Code Review + Merge** (1h) | PR review, merge, retro | ✅ Yes |
| **Sat** | **Joint Study** (2h) | Hard concept together (math/paper) | ✅ Yes |
| **Sun** | **Rest / Optional** | — | — |

### **Accountability Tools**
- **Shared Notion workspace** (free) — tracker + notes + retro
- **Shared GitHub org** — all repos under `quant-bootcamp-[names]`
- **Weekly retro questions** (Fri):
  1. What shipped? (links)
  2. What blocked us?
  3. What did we *actually* learn?
  4. Driver/Navigator swap for next week?

---

## 📅 12-WEEK TIMELINE

### **PHASE 1: FOUNDATIONS (Weeks 1-4) — "Build the Engine"**

| Week | Theme | Driver Deliverable | Navigator Deliverable | Joint Sat Session |
|------|-------|-------------------|----------------------|-------------------|
| **1** | Python + Git + Environment | `backtester/engine.py` skeleton + CI | `requirements.txt`, `README.md`, GitHub Actions | 3Blue1Brown LinAlg Ep 1-4 + Anki cards |
| **2** | Data + Vectorized Backtest | `data.py` (OHLCV loader, returns, resample) | `metrics.py` (Sharpe, DD, turnover, Calmar) | StatQuest: Regression + notebook demo |
| **3** | Event-Driven Backtest | `portfolio.py` (positions, orders, fills, costs) | `strategies/sma_cross.py` + `tests/` | CME Futures Fundamentals Course 1 |
| **4** | **CAPSTONE: SMA Crossover** | Full backtest on SPY 2010-2024 | `notebooks/demo.ipynb` + `REPORT.md` | **Retro: What's our backtester missing?** |

**Phase 1 Exit Criteria:** ✅ Backtester runs, tested, documented, produces tear sheet. Both can explain every line.

---

### **PHASE 2: QUANT CORE (Weeks 5-8) — "Learn the Math by Coding It"**

| Week | Theme | Driver Deliverable | Navigator Deliverable | Joint Sat Session |
|------|-------|-------------------|----------------------|-------------------|
| **5** | Time Series + Factor Models | `02-fama-french/data/` + `01_explore.ipynb` | `02_factor_construction.ipynb` (SMB, HML, RMW, CMA) | Hyndman FPP3 Ch 1-5 + ARIMA notebook |
| **6** | Factor Regression + Portfolio | `03_regression_rolling.ipynb` (windowed betas) | `04_portfolio_optimize.ipynb` (mean-var, HRP) | **Replicate Fama-French 5-factor — compare to paper** |
| **7** | Stochastic Calculus Intuition | `03-derivatives-pricer/gbm_mc.ipynb` (MC pricing) | `black_scholes.py` (analytic + Greeks) | Shreve Ch 1-3 summary + **derive BS PDE together** |
| **8** | **CAPSTONE: Derivatives Pricer** | European/Asian/Barrier MC + Greeks + tests | `notebooks/validation.ipynb` (put-call parity, convergence) | **Implied vol surface from SPX options (free data)** |

**Phase 2 Exit Criteria:** ✅ Factor model replication + option pricer. Both can explain: cointegration vs correlation, GBM assumptions, Greeks intuition.

---

### **PHASE 3: ML + ORIGINAL RESEARCH (Weeks 9-12) — "The Portfolio Pieces"**

| Week | Theme | Driver Deliverable | Navigator Deliverable | Joint Sat Session |
|------|-------|-------------------|----------------------|-------------------|
| **9** | ML for Finance (LdP) | `04-ml-finance/` Kaggle starter (Jane Street) | Purged CV + Meta-Labeling implementation | López de Prado: "10 Reasons ML Funds Fail" discussion |
| **10** | **Original Project: DESIGN** | **Project spec** (hypothesis, data, method, success criteria) | Data acquisition + cleaning pipeline | **Pick ONE: (a) Regime-switching momentum (b) Intraday vol forecasting (c) ETF arb stat-arb** |
| **11** | **Original Project: BUILD** | Core signal/strategy implementation | Walk-forward backtest + sensitivity analysis | **Mid-project review: Is signal real or overfit?** |
| **12** | **Original Project: POLISH** | `REPORT.md` (2-5 pages, LaTeX-style) + `notebooks/final.ipynb` | GitHub Pages site / PDF + **LinkedIn post draft** | **Final retro + 3-month plan** |

**Phase 3 Exit Criteria:** ✅ **One original research project** with: hypothesis, clean code, honest backtest, limitations section, professional writeup.

---

## 📚 RESOURCE MAP (Free Only)

### **Video Channels (Priority Order)**
1. **QuantPy** → Backtesting, strategies, Python
2. **QuantStart** → Theory + code, career
3. **StatQuest** → Stats intuition (watch at 2x)
4. **3Blue1Brown** → Math intuition (LinAlg, Calc, NN)
5. **López de Prado (search)** → ML for finance talks
6. **MIT OCW / Stanford** → Full courses if needed

### **Reading (Free HTML/PDF)**
| Topic | Link |
|-------|------|
| **Python for Finance Notebooks** | `github.com/yhilpisch/py4fi2nd` |
| **Forecasting: Principles & Practice** | `otexts.com/fpp3` |
| **QuantStart Articles** | `quantstart.com/articles` (Time Series, Stochastic Calc, Derivatives, Portfolio) |
| **López de Prado SSRN Papers** | `papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=2332540` (start: "Building Diversified Portfolios", "Meta-Labeling", "Purged CV") |
| **AQR Factor Papers** | `aqr.com/insights/research` (Factor Investing, Momentum, Quality) |
| **Ken French Data Library** | `mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html` |
| **CME Institute Courses** | `cmegroup.com/education` (free certs: Futures, Options, Microstructure) |

### **Data Sources (Free)**
- **Yahoo Finance** (`yfinance`) — equities, ETFs, basic options
- **FRED** (`fredapi`) — macro, rates, vol indices
- **Ken French** — factor returns (daily/monthly)
- **CBOE** — VIX, SPX options (delayed, free)
- **Kaggle** — Jane Street, Optiver competition data

---

## 🛠️ TECH STACK (Lock In)

| Category | Tool | Why |
|----------|------|-----|
| **Language** | Python 3.11+ | Ecosystem, hiring standard |
| **Core** | NumPy, Pandas, SciPy, Statsmodels | Non-negotiable |
| **ML** | Scikit-learn, XGBoost, LightGBM | Standard, fast |
| **Backtest** | **Your own** (no backtrader/zipline) | Learn internals |
| **Viz** | Matplotlib, Seaborn, Plotly | Publication quality |
| **Notebooks** | JupyterLab / VS Code | Dev workflow |
| **Git** | GitHub + Codespaces (60h free/mo) | Zero setup, collaboration |
| **CI** | GitHub Actions (pytest, ruff, black) | Professional habit |
| **Docs** | Quarto / Jupyter Book → GitHub Pages | Portfolio presentation |
| **Notes** | Obsidian (shared vault) | Bidirectional links, LaTeX, Anki export |

---

## 📊 TRACKER TEMPLATE (Copy to Notion / GitHub Projects)

### **WEEKLY TRACKER**

```markdown
## WEEK [N] — [Phase] — [Theme]
**Dates:** Mon [date] – Sun [date]
**Driver:** [Name] | **Navigator:** [Name]

### 🎯 WEEKLY GOALS
- [ ] Primary deliverable: [exact output, e.g., "backtester/engine.py with Event class + tests"]
- [ ] Secondary deliverable: [exact output]
- [ ] Learning target: [e.g., "Understand cointegration vs correlation + implement Engle-Granger"]

### 📅 DAILY LOG
| Day | Person | Hours | Activity | Output Link | Blockers |
|-----|--------|-------|----------|-------------|----------|
| Mon | Both | 0.5 | Planning Sync | Notion page | — |
| Tue | Driver | 2.0 | Code `engine.py` | PR #12 | — |
| Tue | Nav | 1.5 | Write `test_engine.py` | PR #13 | — |
| Wed | Driver | 1.5 | ... | ... | ... |
| Thu | Nav | 2.0 | ... | ... | ... |
| Fri | Both | 1.0 | Code Review + Merge | Merged PRs | — |
| Sat | Both | 2.0 | Joint Study: [Topic] | Notes link | — |

### 📦 DELIVERABLES (Due Friday EOD)
| Item | Status | Link | Notes |
|------|--------|------|-------|
| Primary | 🟡 In Progress | PR #12 | Need to handle partial fills |
| Secondary | ✅ Done | PR #13 | 95% coverage |
| Notebook | ⬜ Not Started | — | — |
| Report | ⬜ Not Started | — | — |

### 🧠 LEARNING LOG (Both fill)
| Concept | Resource | Understanding (1-5) | Anki Cards Added |
|---------|----------|---------------------|------------------|
| GBM simulation | QuantPy + Shreve Ch 2 | 4 | 3 |
| Rolling OLS | Hyndman FPP3 Ch 10 | 3 | 2 |

### 🔄 RETRO (Friday)
**What shipped:** [links]
**What blocked:** [specifics]
**What we learned:** [3 bullets]
**Next week Driver/Navigator:** [Swap?]
**Adjustments:** [Scope up/down?]
```

---

### **PROJECT TRACKER (Per Project)**

```markdown
## PROJECT: [Name, e.g., "Fama-French 5-Factor Replication"]
**Repo:** `github.com/quant-bootcamp-[names]/02-fama-french`
**Phase:** 2 | **Weeks:** 5-6
**Owner:** [Driver Name] | **Reviewer:** [Navigator Name]

### 🎯 HYPOTHESIS / GOAL
Replicate FF5 monthly factor returns (1963-present) within 5% tracking error. Build long-short portfolio targeting 1.5+ Sharpe.

### 📋 TASK BOARD
| Task | Status | Assignee | PR | Due |
|------|--------|----------|----|-----|
| Download & validate FF data | ✅ Done | Nav | #21 | W5 Mon |
| Construct SMB, HML, RMW, CMA | 🟡 In Progress | Driver | #22 | W5 Wed |
| Rolling 60m factor regressions | ⬜ Todo | Driver | — | W5 Fri |
| Mean-variance + HRP optimization | ⬜ Todo | Nav | — | W6 Wed |
| Walk-forward backtest (2000-2024) | ⬜ Todo | Both | — | W6 Fri |
| Write REPORT.md | ⬜ Todo | Nav | — | W6 Fri |
| Publish to GitHub Pages | ⬜ Todo | Driver | — | W6 Fri |

### 📊 SUCCESS CRITERIA
- [ ] Factor correlations > 0.95 with FF published
- [ ] Portfolio Sharpe > 1.5 (net of 10bps costs)
- [ ] Max drawdown < 25%
- [ ] Code coverage > 90%
- [ ] Report: 3 pages, LaTeX equations, honest limitations

### 🐛 KNOWN ISSUES / RISKS
- FF data has gaps pre-1963 → handle in `data.py`
- Rolling regression lookahead bias → use purged CV (LdP)
- Transaction cost model simplistic → document as limitation
```

---

### **MASTER PROGRESS DASHBOARD (Update Weekly)**

```markdown
# QUANT BOOTCAMP MASTER TRACKER

## 📈 OVERALL PROGRESS
| Phase | Weeks | Status | Primary Output | Portfolio Ready? |
|-------|-------|--------|----------------|------------------|
| 1: Foundations | 1-4 | 🟡 Week 3 | Backtester v1.0 | ⬜ No |
| 2: Quant Core | 5-8 | ⬜ Not Started | Factor Model + Option Pricer | ⬜ No |
| 3: Research | 9-12 | ⬜ Not Started | Original Project | ⬜ No |

## 🏆 PORTFOLIO PROJECTS (Target: 3 by Week 12)
| Project | Repo | Phase | Code Quality | Report | Deployed | Interview Ready? |
|---------|------|-------|--------------|--------|----------|------------------|
| 01-backtester | [link] | 1 | 🟡 80% cov | ⬜ | ⬜ | ⬜ |
| 02-fama-french | [link] | 2 | ⬜ | ⬜ | ⬜ | ⬜ |
| 03-derivatives-pricer | [link] | 2 | ⬜ | ⬜ | ⬜ | ⬜ |
| 04-original-research | [link] | 3 | ⬜ | ⬜ | ⬜ | ⬜ |

## 🧠 KNOWLEDGE BASE (Anki / Obsidian)
| Topic | Cards | Review Streak | Mastery |
|-------|-------|---------------|---------|
| Linear Algebra | 45 | 12 days | 🟢 |
| Time Series | 32 | 8 days | 🟡 |
| Stochastic Calc | 18 | 3 days | 🔴 |
| Derivatives | 25 | 5 days | 🟡 |
| ML for Finance | 20 | 2 days | 🔴 |

## 🤝 NETWORKING LOG
| Week | Person | Role | Firm | Action | Follow-up |
|------|--------|------|------|--------|-----------|
| 2 | [Name] | Quant Dev | Citadel | LinkedIn connect + comment | Coffee chat requested |
| 3 | [Name] | Researcher | Two Sigma | Replied to post | — |

## ⏱️ TIME INVESTMENT (Cumulative)
| Person | Target (hrs) | Actual (hrs) | Efficiency |
|--------|--------------|--------------|------------|
| [Name 1] | 80 | 65 | 81% |
| [Name 2] | 80 | 72 | 90% |
```

---

## 🎓 WEEK 1-2: EXACT STARTUP CHECKLIST

### **Day 1 (Monday — 30 min sync + 1.5h each)**
- [ ] Create GitHub org: `quant-bootcamp-[name1]-[name2]`
- [ ] Create repo: `01-backtester` (private initially)
- [ ] Both: GitHub Codespaces → open repo → verify Python 3.11, `pip install -r requirements.txt`
- [ ] Both: Install Obsidian → create shared vault (Sync via GitHub/iCloud)
- [ ] Both: Install Anki + AnkiConnect plugin (for Obsidian → Anki)
- [ ] Decide: Driver (Week 1) = [Name], Navigator = [Name]

### **Day 2-3 (Driver: Engine Skeleton, Navigator: Infra)**
**Driver codes:**
```python
# backtester/engine.py
from dataclasses import dataclass
from enum import Enum
from typing import Protocol

class EventType(Enum):
    MARKET = "MARKET"
    SIGNAL = "SIGNAL"
    ORDER = "ORDER"
    FILL = "FILL"

@dataclass
class Event:
    type: EventType
    timestamp: pd.Timestamp
    payload: dict

class Strategy(Protocol):
    def on_market(self, event: Event) -> list[Event]: ...
```

**Navigator sets up:**
- `requirements.txt` (pinned versions)
- `pyproject.toml` (black, ruff, pytest, mypy config)
- GitHub Actions: `.github/workflows/ci.yml` (lint + test on PR)
- `README.md` template (architecture diagram placeholder)
- `CONTRIBUTING.md` (branch naming, PR template, review checklist)

### **Day 4-5 (Driver: Data Layer, Navigator: Metrics + Tests)**
**Driver:** `data.py` — `YFinanceLoader`, `CSVLoader`, `resample()`, `log_returns()`, `clean_ohlcv()`
**Navigator:** `metrics.py` — `sharpe()`, `sortino()`, `max_drawdown()`, `calmar()`, `turnover()`, `information_ratio()` + property-based tests (Hypothesis)

### **Weekend (Sat 2h Joint)**
- Watch: 3Blue1Brown LinAlg Ep 1-4 (vectors, span, basis, matrices as transforms)
- Create 10 Anki cards: matrix multiplication, eigenvalue intuition, SVD, orthogonal projection
- Discuss: "How does PCA relate to our factor model next month?"

---

## 🚨 COMMON FAILURE MODES & PREVENTION

| Failure Mode | Symptom | Prevention |
|--------------|---------|------------|
| **Tutorial Hell** | Watching videos, not coding | **Rule: 1h video → 2h coding**. No code = didn't happen. |
| **Scope Creep** | Adding features to backtester | **Freeze scope** each Monday. New ideas → `BACKLOG.md` |
| **Perfectionism** | Not merging PRs for days | **Merge Friday EOD** even if incomplete. Iterate next week. |
| **Math Avoidance** | Skipping Shreve/LdP papers | **Sat joint session = non-negotiable math time** |
| **Isolation** | No external feedback | **Post weekly on LinkedIn** + ask 1 quant for 15-min review |
| **Burnout** | 0 hrs week 5 | **Track hours**. If <3h/week 2 weeks → retro + reduce scope |
| **Divergence** | Friends at different levels | **Driver/Navigator forces pairing**. Navigator learns by reviewing. |

---

## 📈 POST-BOOTCAMP: 3-MONTH ROADMAP

| Month | Focus | Target |
|-------|-------|--------|
| **4** | **Quant Dev Applications** | Apply to 20+ firms (Citadel, Two Sigma, Jane Street, HRT, Jump, DRW, banks) |
| **5** | **Deepen One Area** | Pick: (a) Execution algos (b) Alternative data (c) Risk systems — build 1 more project |
| **6** | **Interview Prep** | `quant-interview` repo: brainteasers, probability, coding, system design |

**If you want Researcher longer-term:**
- Year 1: Quant Dev role + internal transfer
- Year 2: Part-time Master's (Georgia Tech OMSCS, Berkeley MIDS, etc.) or CFA
- Year 3: Researcher interviews with 2+ years production experience

---

## 🤝 TEAM COMMITMENT (Sign Below)

```
We, [Name 1] and [Name 2], commit to:

☐ 12 weeks, 5-10 hrs/week each (min 60 hrs total)
☐ Monday 30-min sync + Friday 1-hr review (non-negotiable)
☐ Saturday 2-hr joint study (non-negotiable)
☐ Driver/Navigator swap weekly
☐ All code reviewed, tested, documented before merge
☐ Weekly LinkedIn post + 1 quant connection
☐ Honest retro every Friday
☐ Portfolio > Certificates > Courses

Signed: ________________________    Date: ___________
        ________________________    Date: ___________
```

---

## 📁 REPO STRUCTURE (Create All at Start)

```bash
quant-bootcamp-[names]/
├── 01-backtester/           # Phase 1 capstone
├── 02-fama-french/          # Phase 2 project 1
├── 03-derivatives-pricer/   # Phase 2 project 2
├── 04-ml-finance/           # Phase 3 Kaggle/ML
├── 05-original-research/    # Phase 3 capstone
├── docs/                    # Shared notes, retro, tracker (or use Notion)
├── .github/
│   ├── workflows/ci.yml
│   └── PR_TEMPLATE.md
├── CONTRIBUTING.md
└── README.md                # Bootcamp overview, links to all projects
```

---

## 🎯 SUCCESS DEFINITION (Week 12)

**Minimum Viable Portfolio:**
1. **`01-backtester`** — Event-driven, tested, documented, SMA crossover tear sheet
2. **`02-fama-french`** — FF5 replication + portfolio optimization + honest report
3. **`05-original-research`** — One novel signal, walk-forward tested, limitations documented, **deployed to GitHub Pages**

**Stretch:**
- `03-derivatives-pricer` — MC + analytic Greeks + vol surface
- `04-ml-finance` — Kaggle top 20% + purged CV blog post
- 5+ quant connections on LinkedIn with meaningful exchanges
- 2+ mock interviews completed

---

**Built by two friends. No courses. No certificates. Just code, math, and honest writeups.**

**Start Date: ___________**   |   **Target End: ___________**   |   **Week 12 Demo Day: ___________**