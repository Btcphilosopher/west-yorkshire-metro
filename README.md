# 🚇 West Yorkshire Metro Simulator

A professional transport-planning simulation platform for modelling, designing,
financing, phasing, and visualising a full rapid transit network across West Yorkshire.

---

## 📋 Features

| Module | What it does |
|--------|-------------|
| **Network Designer** | 8 metro lines, 33 stations, tunnel/elevated/surface segments |
| **Construction Simulator** | Phased 2027–2050 timeline, inflation, delay modelling |
| **Demand Model** | Ridership, revenue, CO₂, modal shift projections |
| **Finance Engine** | NPV, IRR, BCR, debt schedule, funding mix |
| **Economic Impact** | GDP, house prices, jobs, productivity, congestion |
| **AI Planner** | Heuristic optimiser across 5 weighted criteria |
| **Risk Engine** | Monte Carlo P50/P80/P90 cost & schedule simulation |
| **PDF Reports** | Proposal, Investor Prospectus, Risk Report |

### Lines Modelled
- **L1** – Leeds Circle / Urban Core (Gold)
- **L2** – Leeds to Bradford (Blue)
- **L3** – Leeds to Wakefield (Red)
- **L4** – Leeds to Huddersfield (Green)
- **L5** – Bradford to Halifax (Orchid)
- **AS** – Airport Spur to LBA (Cyan)
- **L6** – Bradford to Keighley extension (Pink)
- **L7** – Leeds to Harrogate extension (Orange)
- **L8** – Wakefield to Castleford/Pontefract (Brown)

---

## 🚀 Quick Start

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Run the simulator

```bash
streamlit run app.py
```

The app opens at **http://localhost:8501**

---

## 📁 File Structure

```
wy_metro_sim/
├── app.py                 ← Main Streamlit application (run this)
├── network_data.py        ← Station coords, line definitions, graph builder
├── demand_model.py        ← Ridership, revenue, CO₂, modal shift
├── finance_model.py       ← Capex phasing, NPV/IRR, debt schedule
├── economic_impact.py     ← GDP, jobs, property, productivity
├── ai_planner.py          ← Heuristic optimiser + Monte Carlo risk
├── visualisations.py      ← All Plotly charts and maps
├── report_generator.py    ← ReportLab PDF generation
└── requirements.txt
```

---

## 🎛️ Controls (Sidebar)

| Control | Options |
|---------|---------|
| **Active Lines** | Toggle any/all of the 9 lines |
| **Delivery Mode** | Conservative UK → Sovereign Wealth |
| **Political Scenario** | Strong Government / Coalition Delays / Recession / etc. |
| **Driverless Metro** | Enables driverless cost/capacity modelling |
| **Tram-Train Mode** | Shared NR track assumptions |
| **Underground Core** | Leeds city-centre deep-level tunnels (+£2.4bn) |
| **2050 Mode** | Extended network projections |
| **Model Year** | Slide from 2028 to 2050 |
| **Fare Level** | Scale fares up/down |
| **Funding Mix** | Adjust % from each source (6 sliders) |

---

## 📊 Tabs

1. **Network Map** – Interactive geo map of all lines and stations
2. **Build Network** – Per-line segment breakdown, costs, station details
3. **Ridership** – Demand projections, line-by-line, peak loading
4. **Finance** – Capex phasing, NPV/IRR, debt schedule, funding pie
5. **Construction** – Gantt timeline, phase summary, cost/km analysis
6. **Economic Impact** – GDP, jobs, property, Bradford regeneration, airport express
7. **AI Planner** – Optimiser with radar chart and rationale
8. **Risk** – Monte Carlo gauges, sensitivity table, political comparison
9. **Reports** – Download PDFs (Proposal, Prospectus, Risk) + CSVs
10. **2050 Vision** – Long-range projections, full network map, driverless/underground detail

---

## 📐 Model Assumptions

### Cost Benchmarks (2024 prices)
| Segment Type | Cost/km | Build Speed |
|-------------|---------|-------------|
| Surface rail | £80m/km | 1 km/year |
| Elevated | £150m/km | 0.7 km/year |
| Tunnel | £300m/km | 0.4 km/year |

| Station Type | Cost |
|-------------|------|
| Basic stop | £50m |
| Major | £150m |
| Interchange | £250m |
| Airport | £200m |

### Demand Model
- Base: 42 boardings/day per 1,000 catchment population
- Ramp-up: Sigmoid curve, 5–10 years to full demand by mode
- Background growth: 1.5% pa from 2030
- Modal shift: 38% of new passengers shift from car

### Financial
- Discount rate: 3.5% (HM Treasury Green Book)
- Inflation: 3.5% construction cost escalation
- OPEX: 4.5% of capex per annum
- Debt: 30-year annuity at 4.5% coupon

---

## ⚠️ Disclaimer

All figures are indicative estimates based on published UK transport benchmarks
(DfT, TfN, HM Treasury). This tool is for planning exploration and visualisation
only. Any formal business case must be prepared under HM Treasury Green Book
methodology with full engineering and demand surveys.

---

*Built with: Streamlit · Plotly · NetworkX · Pandas · NumPy · ReportLab*
