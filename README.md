# KERP
Keystone Energy Reserve Project



Keystone Energy Reserve Project (KERP)
A Data Analysis of Natural Gas Spot Prices and Electricity Rates in Pennsylvania

This project explores the feasibility of a theoretical initiative called the Keystone Energy Reserve Project (KERP) — a strategic approach to bulk-purchasing natural gas during market dips and storing it for future use in distributed combined heat and power (CHP) facilities across Pennsylvania.

The idea behind KERP is to:
Take advantage of natural gas price volatility
Stabilize local energy costs
Boost economic resilience in fossil-fuel-producing regions
Enhance grid independence by enabling local microgeneration during extreme weather or supply disruptions

To test the foundation of this model, this analysis investigates whether natural gas spot prices show a statistically significant relationship with residential electricity rates in Pennsylvania from 2010 to 2023.


🔍 Objective
Evaluate whether a predictive or explanatory relationship exists between natural gas prices and electricity prices — and whether price dips in the gas market translate to savings for electric utility customers.

🧰 Tools & Libraries
Python (Jupyter Notebook)
pandas, matplotlib, seaborn – data wrangling & visualization
statsmodels – OLS linear regression
scipy.stats – Pearson correlation
U.S. Energy Information Administration (EIA) API for natural gas pricing

📈 Analysis Approach
Pulled daily natural gas spot price data from the EIA API
Aggregated it to annual average values (2010–2023)
Merged with residential electricity price data
Performed:
Pearson correlation
OLS regression
Visual trend analysis with dual-axis plots
Evaluated both statistical and practical significance

📊 Key Results
Pearson correlation: 0.34 (not statistically significant, p ≈ 0.235)
OLS regression: R² = 0.115 → natural gas explains ~11% of electricity price variance
Visual trends showed gas and electricity moved in parallel until 2021, after which gas prices spiked then crashed, while electricity prices kept rising

🧠 Takeaways

There is no strong linear relationship between gas and electricity prices over this time period
The divergence after 2021 suggests utilities decouple their pricing from volatile gas markets, likely through hedging, contracts, or regulatory lag
Still, monitoring gas price dips remains strategically useful — and could support initiatives like KERP focused on timing procurement and enhancing local resilience

📂 Project Contents

D502_Capstone_MZBORAN.ipynb – full code and analysis
