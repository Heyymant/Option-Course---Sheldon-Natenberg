# Option Pricing and Volatility: A Complete Python Course

**Based on Sheldon Natenberg's "Option Volatility and Pricing: Advanced Strategies and Trading Techniques"**

A comprehensive, hands-on course covering options from absolute fundamentals to advanced volatility trading strategies. Every chapter is a self-contained Jupyter notebook combining theory (with LaTeX formulas), interactive Python code, visualizations, and exercises.

---

## Getting Started

```bash
pip install -r requirements.txt
jupyter notebook
```

---

## Course Outline

| # | Notebook | Level | Topics |
|---|----------|-------|--------|
| 1 | [Option Fundamentals](Chapter_01_Option_Fundamentals.ipynb) | Beginner | Calls, puts, payoff diagrams, why options exist |
| 2 | [Terminology & Contract Specs](Chapter_02_Option_Terminology_and_Contract_Specifications.ipynb) | Beginner | Strike, expiry, moneyness, intrinsic/time value, option chains |
| 3 | [Expiration Profit and Loss](Chapter_03_Expiration_Profit_and_Loss.ipynb) | Beginner | P/L diagrams, breakeven, covered calls, protective puts |
| 4 | [Theoretical Pricing Models](Chapter_04_Theoretical_Pricing_Models.ipynb) | Intermediate | Binomial trees, risk-neutral pricing, American options |
| 5 | [The Black-Scholes Model](Chapter_05_The_Black_Scholes_Model.ipynb) | Intermediate | BS formula, d1/d2, put-call parity, binomial convergence |
| 6 | [Option Values & Market Conditions](Chapter_06_Option_Values_and_Changing_Market_Conditions.ipynb) | Intermediate | Sensitivity analysis, 3D option surfaces |
| 7 | [Introduction to the Greeks](Chapter_07_Introduction_to_the_Greeks.ipynb) | Intermediate | Delta, Gamma, Theta, Vega, Rho formulas and plots |
| 8 | [Delta and Dynamic Hedging](Chapter_08_Delta_and_Dynamic_Hedging.ipynb) | Intermediate | Delta-neutral, dynamic hedging simulation, market maker P/L |
| 9 | [Risk Management: Gamma, Theta, Vega](Chapter_09_Risk_Management_Gamma_Theta_Vega.ipynb) | Intermediate | Gamma-theta tradeoff, portfolio Greeks, gamma scalping |
| 10 | [Spreading Strategies](Chapter_10_Spreading_Strategies.ipynb) | Advanced | Synthetics, conversions, reversals, box spreads |
| 11 | [Vertical Spreads](Chapter_11_Vertical_Spreads.ipynb) | Advanced | Bull/bear spreads, debit/credit, strike selection |
| 12 | [Volatility Spreads](Chapter_12_Volatility_Spreads.ipynb) | Advanced | Straddles, strangles, butterflies, condors |
| 13 | [Ratio Spreads & Backspreads](Chapter_13_Bull_and_Bear_Spreads_Ratio_Spreads.ipynb) | Advanced | Ratio spreads, backspreads, risk profiles |
| 14 | [Calendar & Diagonal Spreads](Chapter_14_Calendar_and_Diagonal_Spreads.ipynb) | Advanced | Time spreads, diagonals, term structure effects |
| 15 | [Volatility Concepts & Forecasting](Chapter_15_Volatility_Concepts_and_Forecasting.ipynb) | Expert | Historical vol, IV extraction, GARCH, vol cones |
| 16 | [Volatility Smiles, Skew & Surface](Chapter_16_Volatility_Smiles_and_Skew.ipynb) | Expert | Smile, skew, term structure, 3D vol surface |
| 17 | [Position Management & Risk](Chapter_17_Position_Management_and_Risk_Analysis.ipynb) | Expert | Scenario analysis, VaR, adjustment strategies |
| 18 | [Trading Simulation](Chapter_18_Putting_It_All_Together_Trading_Simulation.ipynb) | Expert | IV rank, backtesting, performance metrics |

---

## Difficulty Progression

- **Chapters 1-3**: Beginner -- no math prerequisites, learn the language of options
- **Chapters 4-9**: Intermediate -- pricing models, Greeks, hedging mechanics
- **Chapters 10-14**: Advanced -- multi-leg strategies and spread trading
- **Chapters 15-18**: Expert -- quantitative volatility analysis and systematic trading

---

## References

- Natenberg, S. (1994). *Option Volatility and Pricing: Advanced Strategies and Trading Techniques*. McGraw-Hill.
