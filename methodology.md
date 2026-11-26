# Quantitative Methodology & Analytical Framework (ACT-PROM v1.0)

**Framework Name:** ASEAN Climate Transition & Physical Resilience Optimization Model  
**Universe:** Southeast Asia (10 Corporate Holdings across Singapore, Malaysia, Thailand, Philippines, Indonesia)  
**Sectors:** Utilities & Consumer Staples  
**Core Pipeline Script:** `src/pipeline.py` | **Interactive Research Notebook:** `notebooks/climate_risk_analytics.ipynb`  

---

## Architecture Overview

The ACT-PROM platform implements a 6-pillar end-to-end quantitative framework connecting macro climate pathways to portfolio capital allocation:

```
[Macro Climate Pathways & Carbon Trajectories (NGFS Phase IV)]
                          │
         ┌────────────────┴────────────────┐
         ▼                                 ▼
[1. Transition Valuation (DCF)]    [2. Carbon Accounting (WACI)]
         │                                 │
         └────────────────┬────────────────┘
                          ▼
        [3. ESG Reconciliation & Greenwashing Audit]
                          │
         ┌────────────────┴────────────────┐
         ▼                                 ▼
[4. Physical Tail-Risk Monte Carlo]  [5. Sustainable Debt & SLB Pricing]
         │                                 │
         └────────────────┬────────────────┘
                          ▼
[6. Multi-Factor Capital Rebalancing & Portfolio Optimization]
                          │
                          ▼
       [Automated Dashboard, Figures & Reporting Memo]
```

---

## The Six Analytical Pillars

| Pillar | Focus Area | Key Quantitative Models & Techniques | Primary Outputs & Artifacts |
| :--- | :--- | :--- | :--- |
| **1. Macro Pathways & Transition Channels** | Corporate transmission mechanisms | Classification of holdings into transition-dominated (Utilities) vs physical-dominated (Consumer Staples); carbon cost pass-through elasticity modeling (0% to 100%). | `outputs/tables/holdings_universe.csv`, `outputs/figures/fig1_carbon_dcf_sensitivity.png` |
| **2. Carbon Accounting & Data Governance** | Portfolio carbon footprint & missing data | Financed emissions accounting; Weighted Average Carbon Intensity (WACI); sector-median statistical imputation for non-disclosing entities (imputed PGAS at 249.3 tCO2e/MUSD). Baseline portfolio WACI: **284.1 tCO2e / MUSD**. | `data/data_dictionary.csv`, `data/download_manifest.json` |
| **3. ESG Reconciliation & Stewardship** | Disclosure vs alignment divergence | Dual-rating divergence matrix comparing disclosure breadth (Score A) against operational decarbonization / coal lock-in (Score B); mean divergence 1.90. Greenwashing audit of joint venture boundary carve-outs. | `outputs/figures/fig3_esg_divergence_matrix.png`, `outputs/tables/greenwashing_audit.csv` |
| **4. Physical Tail-Risk & Loss Modeling** | Asset-level extreme heat vulnerability | 25,000-draw Monte Carlo simulation of extreme heat (wet-bulb > 32°C) on an $85M Urban Data Centre. Evaluates Expected Annual Loss (EAL), 95th/99th percentile tail loss, and effectiveness of liquid cooling adaptation combined with parametric insurance ($3M attachment, $20M limit). | `outputs/figures/fig2_heatwave_loss_exceedance.png`, `outputs/tables/risk_transfer_comparison.csv` |
| **5. Sustainable Debt & Structuring** | Sustainability-Linked Bond (SLB) pricing | Cash flow valuation of 5-year corporate SLB (4.75% base coupon) with a +25 bps penalty step-up coupon mechanism. Value is $101.54 if target is met vs $102.64 if missed (+ $1.10 per $100 par step-up value). Aligned with ASEAN SLB Standards and MAS Grant Scheme. | `reports/Climate_Risk_Investment_Memo.pdf` §4 |
| **6. Capital Rebalancing & Optimization** | Multi-factor portfolio integration | Multi-factor composite scoring engine (40% ESG governance, 30% carbon intensity penalty, 30% physical hazard resilience). Portfolio active rebalancing (+6% active reallocation from coal-exposed utilities to climate-resilient leaders), cutting overall portfolio WACI by 14.8%. | `outputs/figures/fig4_portfolio_carbon_vs_return.png`, `outputs/tables/capital_allocation_decision.csv`, `outputs/dashboard/index.html` |

---

## Validation & Quality Assurance

- **Unit & Acceptance Testing:** Fully automated test suite (`tests/test_pipeline.py`) verifying file existence, data schema consistency, probability bounds, and portfolio weights summing to 100%.
- **Sensitivity Analysis:** Multi-parameter stress grids testing carbon prices from $0 to $200/tCO2e and electricity tariff pass-through rates from 0% to 100%.
- **Empirical Calibration:** Physical hazard parameters cross-calibrated against 30-year historical ASEAN meteorological records (ERA5) and IPCC AR6 regional climate projections.
