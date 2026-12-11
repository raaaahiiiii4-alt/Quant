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
