# 🌍 ClimateRisk: Scenario Valuation & Sustainable Portfolio Engine
### *An Institutional Quantitative Framework for Climate Scenario Valuation, Physical Tail-Risk Modeling & Asset Allocation*

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg?logo=python&logoColor=white)](https://www.python.org/)
[![Tests: Passing](https://img.shields.io/badge/Tests-100%25%20Passing-success.svg?logo=pytest&logoColor=white)](tests/test_pipeline.py)
[![Model: ACT-PROM v1.0](https://img.shields.io/badge/Model-ACT--PROM%20v1.0-purple.svg)](model_card.md)
[![Scenarios: NGFS Phase IV](https://img.shields.io/badge/Scenarios-NGFS%20Phase%20IV-orange.svg)](methodology.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

### 📍 Quick Navigation
[⚡ 60s Quickstart](#-quickstart) • [📊 Key Metrics](#-key-metrics-at-a-glance) • [🗺️ Architecture](#️-system-architecture) • [📈 Visual Exhibits](#-visual-analytics-showcase) • [💼 Resume Points](#-resume-ready-bullet-points)

---

## 💡 Overview

Institutional asset managers navigating emerging Southeast Asian markets face dual exposure:
1. **Transition Risk:** Regulatory carbon pricing, coal phaseouts, and tariff pass-through friction.
2. **Physical Tail-Risk:** Extreme tropical weather perils (extreme heat, chiller trips, power grid stress).

**ACT-PROM v1.0 (ASEAN Climate Transition & Physical Resilience Optimization Model)** provides an end-to-end quantitative framework across 10 major corporate holdings (Utilities & Consumer Staples across Singapore, Malaysia, Thailand, Philippines, and Indonesia). It connects macro **NGFS Phase IV** climate scenarios to asset-level discounted cash flow (DCF) valuations, Monte Carlo physical loss exceedances, and optimal portfolio rebalancing.

---

## 📊 Key Metrics at a Glance

| Performance Dimension | Baseline / Unhedged | Climate-Adjusted Strategy | Quantitative Impact |
| :--- | :---: | :---: | :---: |
| **Portfolio Financed Emissions (WACI)** | `284.1 tCO2e/MUSD` | **`242.0 tCO2e/MUSD`** | 🟢 **-14.8% Carbon Intensity** |
| **Data Centre Expected Annual Loss (EAL)** | `$3.82M / year` | **`$0.52M / year`** | 🟢 **-86.4% Loss Reduction** |
| **95th Percentile (P95) Tail Loss** | `$27.32M` | **`$3.00M`** | 🟢 **-89.0% Tail Risk Capped** |
| **Sembcorp EV (NGFS Net Zero 2050)** | `$8,370.6M` | **`$6,319.1M`** | 🔴 **-24.5% to -50.2% EV Drag** |
| **Corporate SLB Step-Up Coupon** | `4.75% Base` | **`+25 bps Step-Up`** | 🔵 **+$1.10 / $100 Par Value** |
| **Active Capital Reallocation** | Benchmark (10% each) | **+6.0% / -6.0% Active** | ⚖️ **Shift from Coal to Resilient Leaders** |

---

## 🗺️ System Architecture

```mermaid
flowchart TD
    A["🌍 Macro Climate Pathways<br/>(NGFS Phase IV Scenarios)"] --> B1["📉 Transition DCF Engine<br/>(Variable Tariff Pass-Through)"]
    A --> B2["🌿 Carbon Accounting<br/>(Imputed Portfolio WACI)"]
    
    B1 --> C["⚖️ ESG Dual-Scoring Reconciliation<br/>& Greenwashing JV Audit"]
    B2 --> C
    
    C --> D1["🔥 25k-Draw Monte Carlo<br/>(Urban Data Centre Heat Risk)"]
    C --> D2["📜 Debt Structuring & SLB Pricing<br/>(+25 bps Coupon Step-Up)"]
    
    D1 --> E["🚀 Multi-Factor Capital Rebalancing<br/>(40% ESG, 30% Carbon, 30% Physical)"]
    D2 --> E
    
    E --> F["📊 Automated Executive Dashboard<br/>& Visual Analytics"]
```

---

## 📈 Visual Analytics Showcase

The automated quantitative pipeline produces high-resolution analytical exhibits:

### 1. Carbon Price Sensitivity on Enterprise Value (DCF)
*Evaluates Sembcorp Industries EV across carbon tax shocks ($0 to $200/t) and electricity tariff pass-through elasticity (0% to 100%).*  
![Carbon Price DCF Sensitivity](outputs/figures/fig1_carbon_dcf_sensitivity.png)

### 2. Physical Risk: Heatwave Loss Exceedance Curve
*Simulates 25,000 draws on an $85M Urban Data Centre asset subject to extreme wet-bulb temperatures, comparing unhedged risk against liquid cooling adaptation and parametric insurance ($3M attachment, $20M limit).*  
![Heatwave Loss Exceedance Curve](outputs/figures/fig2_heatwave_loss_exceedance.png)

### 3. Dual ESG Rating Divergence & Greenwashing Audit
*Reconciles corporate disclosure breadth (Score A) against operational coal lock-in and transition alignment (Score B).*  
![ESG Divergence Matrix](outputs/figures/fig3_esg_divergence_matrix.png)

### 4. Efficient Frontier: Carbon vs. Return Optimization
*Visualizes active portfolio rebalancing: underweighting high-liability utilities and reallocating capital into resilient holdings.*  
![Portfolio Carbon vs Return](outputs/figures/fig4_portfolio_carbon_vs_return.png)

---

## 🔍 Deep-Dive Details

<details>
<summary><b>▶ Click to expand: Holdings Universe & Imputed Emission Profiles</b></summary>

| Ticker | Company Name | Country | Sector | Market Cap | Scope 1+2 | Emissions Intensity |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| **SEMB** | Sembcorp Industries Ltd | Singapore | Utilities | $7,100M | 2,790 kt | 479.4 tCO2e/MUSD |
| **TNB** | Tenaga Nasional Berhad | Malaysia | Utilities | $16,200M | 7,100 kt | 620.1 tCO2e/MUSD |
| **MER** | Manila Electric Company | Philippines | Utilities | $8,900M | 1,840 kt | 234.7 tCO2e/MUSD |
| **GULF** | Gulf Energy Development | Thailand | Utilities | $14,500M | 1,245 kt | 399.0 tCO2e/MUSD |
| **PGAS** | PT Perusahaan Gas Negara | Indonesia | Utilities | $2,400M | Imputed | 249.3 tCO2e/MUSD |
| **CPALL**| CP ALL PCL | Thailand | Consumer Staples | $15,800M | 2,360 kt | 95.2 tCO2e/MUSD |
| **WILM** | Wilmar International Ltd | Singapore | Consumer Staples | $14,900M | 20,820 kt | 310.3 tCO2e/MUSD |
| **THBEV**| Thai Beverage PCL | Thailand | Consumer Staples | $9,800M | 715 kt | 89.9 tCO2e/MUSD |
| **URC** | Universal Robina Corp | Philippines | Consumer Staples | $4,100M | 255 kt | 89.5 tCO2e/MUSD |
| **INDF** | PT Indofood CBP Sukses | Indonesia | Consumer Staples | $7,200M | 370 kt | 83.7 tCO2e/MUSD |

</details>

<details>
<summary><b>▶ Click to expand: Mathematical Formulations & Valuation Mechanics</b></summary>

- **Weighted Average Carbon Intensity (WACI):**
  $$\text{WACI} = \sum_{i=1}^{N} w_i \times \left( \frac{\text{Scope 1}_i + \text{Scope 2}_i}{\text{Revenue}_i} \right)$$
- **Carbon-Adjusted Free Cash Flow (FCFF):**
  $$\text{FCFF}_t = \text{EBIT}_t \times (1 - \tau) + \text{D\&A}_t - \text{CapEx}_t - \Delta\text{NWC}_t - \left[ \text{Emissions}_t \times P^{\text{carbon}}_t \times (1 - \beta_{\text{pass-through}}) \right]$$
- **Parametric Insurance Payoff (Attachment Layer $A$, Cap $L$):**
  $$\text{Payout}(X) = \min\left( \max(X - A, 0), L \right)$$

</details>

---

## ⚡ Quickstart

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Execute Quantitative Pipeline
```bash
python src/pipeline.py
```
> Runs the complete 6-stage quantitative simulation in under 3 seconds, regenerating all tables, figures, and the interactive dashboard.

### 3. Run Acceptance Test Suite
```bash
python tests/test_pipeline.py
```

### 4. Explore Interactive Research Notebook
```bash
jupyter lab notebooks/climate_risk_analytics.ipynb
```

### 5. View Executive Dashboard
Open [`outputs/dashboard/index.html`](outputs/dashboard/index.html) directly in any web browser for an interactive dashboard overview.

---

## 💼 Resume-Ready Bullet Points

Copy and paste these quantifiable bullet points directly into your resume under **Projects** or **Work Experience**:

```markdown
• Developed ClimateRisk, an institutional-grade quantitative asset allocation platform (ACT-PROM v1.0) evaluating transition and physical risk for Southeast Asian equities and debt.
• Built a 10-year climate-adjusted Discounted Cash Flow (DCF) model under NGFS Phase IV carbon price trajectories ($25–$140/t), modeling electricity tariff pass-through elasticity and enterprise value sensitivities (-24.5% to -50.2%).
• Implemented a 25,000-draw Monte Carlo simulation for extreme heat risks on an $85M data centre asset, reducing Expected Annual Loss by 86.4% ($3.82M to $0.52M) via liquid cooling adaptation and parametric insurance structuring.
• Designed a multi-factor portfolio rebalancing algorithm (ESG governance, carbon intensity, physical resilience), optimizing active weights (+6.0%/-6.0%) and reducing overall portfolio WACI by 14.8%.
• Automated end-to-end reproducible Python pipeline with automated unit testing and an interactive executive HTML analytics dashboard.
```

---

## 📁 Repository Organization

```
├── data/               # Manifest, data dictionaries & 10-holding sample dataset
├── notebooks/          # End-to-end interactive research notebook (climate_risk_analytics.ipynb)
├── outputs/
│   ├── dashboard/      # Interactive HTML executive dashboard (index.html)
│   ├── figures/        # High-res visual analytics charts
│   └── tables/         # Exported CSV rebalancing and risk transfer tables
├── reports/            # Executive investment memo, slide deck & scope charter
├── src/                # Production quantitative pipeline (pipeline.py)
├── tests/              # Acceptance test suite (test_pipeline.py)
├── methodology.md      # Mathematical methodologies & pillar architecture
├── model_card.md       # Model governance, assumptions & validation card
└── requirements.txt    # Project dependencies
```

---

## 📄 Governance & License

Released under the [MIT License](LICENSE). For complete documentation on parameters, scenarios, and model boundaries, please refer to [methodology.md](methodology.md) and [model_card.md](model_card.md).
