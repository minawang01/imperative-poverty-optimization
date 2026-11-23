# Imperative Fund: Robust Optimization for Poverty-Alleviating Investment

A 10-year capital allocation model for a $130M housing-development fund in Mexico. It decides which of ~84,000 communities to invest in, and when, so that it maximizes poverty eliminated while still repaying the loan.

It was built for **Imperative Advisors LLC** as a client engagement in Columbia's IEOR 4111 Operations Consulting (Fall 2023 – Spring 2024).

![Pareto frontier: poverty eliminated vs. capital at year 15](figures/pareto_frontier.png)

## The problem

Imperative relocates families from informal settlements into new housing developments nearby. Families repay the $5,900 build cost quarterly over 5 years. The fund has to choose:

- **where** to build: which communities, and how many households in each
- **when** to build: which year of the 10-year horizon

It makes those choices under two competing goals: **poverty alleviation** and **return on capital**.

## Approach

1. **Defining poverty.** We built a *Standardized Poverty Index* for each community from five deprivation factors: housing, electricity, potable water, internet and healthcare.
   - The index blends two weighted sums.
   - A *need* index weights basic needs most heavily, following Maslow.
   - An *impact* index weights housing most heavily, because that is what Imperative directly fixes.
2. **Multi-objective integer program (Gurobi).**
   - The objective maximizes discounted poverty elimination.
   - The ε-constraint method turns profit into a constraint: `capital at T+5 ≥ β·(B_max − B_min) + B_min`.
   - Sweeping β from 0 to 1 traces the Pareto frontier above.
   - APRs are set per community and capped so that interest never exceeds a third of household income.
3. **Robust optimization.** Default rates are uncertain, so we used a budget-of-uncertainty (Γ) formulation.
   - Up to Γ communities are allowed to hit their worst-case default rate (Γ = 0–2,000, π̂ = 10–20% deviation).
   - We measured the *price of robustness*.
4. **Explaining the solution.**
   - Regressions on the communities the model funds each year.
   - Sensitivity analysis on the poverty-index weights.

## Results (base case, maximum-poverty operating point)

| Metric | Value |
| --- | --- |
| People reached | 1.89M across 2,270 communities |
| Households built | 413,312 |
| Annual return on investment | 8.84% |
| Optimality gap under worst-case default (robust model) | 0.0236% |

- **Investment timing.** The model invests the whole loan in year 1. It funds wealthier communities in years 2–6 to build up capital, then shifts toward the poorest communities in years 7–10.
- **Sensitivity.** Which communities get selected moves by up to 22% depending on how poverty is weighted. That makes the *definition* of poverty a first-order modeling choice. The natural next step is a model that is robust to the weights themselves.

![Investment by state (Power BI)](figures/investment_map.png)

## Repository

| Path | What it is |
| --- | --- |
| `notebooks/01_base_model_pareto.ipynb` | Non-robust model and Pareto-frontier sweep |
| `notebooks/02_robust_model.ipynb` | Full pipeline: parameters, LP1/LP2 bounds, frontier, robust (Γ) formulation |
| `notebooks/03_sensitivity_analysis.ipynb` | Re-solves under alternative poverty-index weightings |
| `notebooks/04_regression_analysis.ipynb` | OLS on the model's yearly investment choices |
| `report/imperative_fund_final_report.pdf` | Full final report (35 pages): formulation, results, Brazil data extension |
| `slides/` | Formal formulation definitions and the robust formulation deck |

**Stack:** Python, Gurobi (`gurobipy`), pandas, NumPy, statsmodels, Power BI.

## Data

The community-level dataset was provided by the client, so it is **not included**. See [`data/README.md`](data/README.md). The notebooks expect it at `data/Imperative_for_python.xlsx` and are published without outputs.

## Team

Felipe Requejo, Mina Wang, Yao Liu, Meng-Chi Chen, Bryan Xu, Junhao Qin, Yukta Srivastava, Venkat Subramanian.

**My role:** I designed the poverty-alleviation metric (the Standardized Poverty Index) and drove the optimization modeling in these notebooks.
