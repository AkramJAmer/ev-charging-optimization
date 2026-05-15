# EV Charging Station Optimization

CPE 608: Applied Modeling and Optimization Final Project

## Team Members
- Akram Amer
- Cooper Foote
- Shafa Ahmed

## Overview
This project formulates EV charging station scheduling as a Linear Program. The goal is to minimize a weighted cost function across electricity price, waiting time, renewable energy usage, and grid load, subject to grid capacity and service level constraints.

## Optimization Model
**Objective:**

min Σ [λ_i · e_i + α · ω_i − β · r_i · e_i + γ · l_i]

Where:
- λ_i: electricity price at session i
- e_i: energy consumed (kWh)
- ω_i: waiting time before charging (min)
- r_i: renewable energy ratio
- l_i: station load
- α, β, γ: tunable weights for waiting penalty, renewable bonus, and grid load penalty

**Constraints:**
- Grid load capacity: Σ x_i · l_i ≤ L_max
- Service floor: Σ x_i ≥ 0.6N (must serve at least 60% of sessions)
- Box bounds: 0 ≤ x_i ≤ 1

## Dataset
The dataset contains 8,354 EV charging sessions with the following key features:
- Session timestamps, waiting time, energy consumed
- Electricity price, renewable energy ratio
- Station load, queue length
- Charging priority and optimization reward

## Results
| Metric | Baseline | Optimized | Improvement |
|--------|----------|-----------|-------------|
| Avg Wait Time | 9.53 min | 7.78 min | 18% faster |
| Avg Electricity Price | $9.96 | $9.50 | 5% cheaper |
| Avg Renewable Ratio | 0.35 | 0.42 | 19% greener |
| Avg Optimization Reward | -11.83 | -6.21 | 48% better |

## How to Run
1. Open the `.ipynb` file
2. Upload the dataset `charging_ev_and_grid_optimization_dataset.csv` to the working directory
3. Run all cells in order

## Dependencies
- pandas
- numpy
- matplotlib
- scipy

## Implementation Notes
The optimization is implemented using `scipy.optimize.linprog` with the HiGHS solver. The continuous LP relaxation guarantees convexity, meaning the solver converges to a globally optimal solution with zero duality gap.