# Facility Planning and Distribution Optimization

## Overview

This project formulates and solves a **Linear Programming (LP) model** for optimizing production and distribution decisions between multiple plants and distribution centers (DCs).

The objective is to maximize total profit by deciding:

- How much each plant should produce
- How much each plant should ship to each distribution center
- Which plant should serve each distribution center
- How plant capacity and transportation costs affect profitability

The model is implemented in Python using **SciPy's `linprog`** optimizer.

---

## Problem Description

The system consists of:

- **3 manufacturing plants**
- **12 distribution centers**
- Different production capacities and production costs for each plant
- Different transportation costs from each plant to each DC
- Fixed selling price per unit
- Demand requirements at each distribution center

The optimization determines the most profitable production and shipment plan while satisfying plant capacity and DC demand constraints.

---

## Mathematical Model

### Decision Variables

- `Production_i` = quantity produced at Plant `i`
- `Shipment_ij` = quantity shipped from Plant `i` to DC `j`

### Objective

Maximize:

\[
Profit =
Revenue - Production\ Cost - Transportation\ Cost
\]

or equivalently:

\[
\max \sum_{i,j} SellingPrice \times Shipment_{ij}
-\sum_i ProductionCost_i \times Production_i
-\sum_{i,j} TransportCost_{ij}\times Shipment_{ij}
\]

### Constraints

#### 1. Production-Shipment Relationship

Total shipments from each plant cannot exceed its production:

\[
\sum_j Shipment_{ij} \leq Production_i
\]

#### 2. Plant Capacity

\[
Production_i \leq Capacity_i
\]

#### 3. Distribution Center Demand

\[
\sum_i Shipment_{ij} \leq Demand_j
\]

#### 4. Non-negativity

\[
Production_i,\ Shipment_{ij} \geq 0
\]

---

## Methodology

1. Define plant capacities, production costs, selling price, transportation costs and DC demand.
2. Formulate the LP objective function.
3. Construct production-shipment, capacity and demand constraints.
4. Solve the model using SciPy `linprog` with the HiGHS solver.
5. Analyze the optimal production quantities.
6. Analyze plant-to-DC shipment quantities.
7. Calculate total revenue, production cost, transportation cost and profit.
8. Identify active transportation routes.
9. Calculate plant capacity utilization and bottlenecks.
10. Perform sensitivity analysis.

---

## Sensitivity Analysis

The project evaluates how the optimal solution changes under different scenarios.

### Plant Capacity

Plant capacities are increased by:

- 0%
- 10%
- 20%
- 30%

The resulting change in optimal profit is analyzed.

### Selling Price

Selling prices are varied from:

- 15
- 17.5
- 20
- 22.5
- 25

The effect on profit and total production is evaluated.

### Transportation Cost

Transportation costs are increased by:

- 0%
- 10%
- 20%
- 30%

The resulting impact on optimal profit is analyzed.

### Plant Unavailability

The model is also tested when **Plant 2 becomes unavailable** by setting its capacity to zero.

### Additional Capacity Value

The marginal profit obtained from adding one unit of capacity to each plant is calculated to identify the value of additional capacity.

---

## Visualization

A heatmap is created to visualize the optimal shipment quantities from each plant to each distribution center.

This helps identify:

- Major transportation routes
- Plant-to-DC allocation patterns
- High-volume shipment routes

---

## Tools and Technologies

- **Python**
- **NumPy**
- **Pandas**
- **SciPy**
- **Matplotlib**
- **Seaborn**
- **Linear Programming**
- **Sensitivity Analysis**
- **Optimization Modeling**

---

## Key Outcomes

The project provides an optimization-based framework for:

- Maximizing production-distribution profit
- Efficiently allocating plant production
- Determining optimal plant-to-DC shipments
- Identifying bottleneck plants
- Evaluating capacity expansion decisions
- Understanding the impact of price and transportation-cost changes
- Assessing the effect of plant unavailability

---

## Project Structure

```text
Facility Planning/
│
├── Facility_planning_IEOR_lab.ipynb
└── README.md
