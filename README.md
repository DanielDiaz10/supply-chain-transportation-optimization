# Supply Chain & Transportation Optimization

## Project Overview

This project analyzes the production and transportation operations of an automobile manufacturer with facilities in Detroit and Puebla. The objective is to minimize total production and shipping costs while satisfying customer demand across three destination markets.

This project was completed as part of my MS in Business Analytics coursework at Arizona State University.

## Business Objective

- Determine the optimal shipment quantity for each transportation route.
- Minimize combined production and transportation costs.
- Satisfy customer demand across all three markets.
- Operate within production capacity and shipping constraints.

## Tools and Methodology

- Microsoft Excel
- Excel Solver
- Linear programming
- Transportation optimization
- SUMPRODUCT, SUMIF, INDEX and MATCH functions

The optimization model uses shipment quantities as decision variables and minimizes total costs subject to production capacity, customer demand, non-negativity, and maximum shipment constraints.

## Key Findings

| Metric | Result |
|---|---:|
| Total production cost | $40,175,000 |
| Total transportation cost | $17,230,000 |
| Minimum total cost | $57,405,000 |
| Total vehicles distributed | 17,250 |
| Detroit capacity utilization | 97.4% |
| Puebla capacity utilization | 100% |
| Unmet customer demand | 0 |

## Visualizations

### Production and Transportation Costs

Production accounts for approximately 70% of total modeled costs, while transportation accounts for the remaining 30%.

![Cost Breakdown](visualizations/scm_cost_breakdown.png)

### Shipment Allocation by Destination

The optimized distribution plan satisfies demand across all three markets while respecting production capacities and a maximum shipment limit of 3,600 vehicles per route.

![Shipment Allocation](visualizations/scm_shipment_allocation.png)

## Business Recommendation

Based on the model, the manufacturer should fully utilize its lower-cost Puebla facility and allocate the remaining production to Detroit. The optimized shipment plan satisfies all customer demand while minimizing combined production and transportation costs under the given constraints.

## Excel Model

[View or download the Excel optimization model](Supply_Chain_Transportation_Optimization_Revised.xlsx)

## Source and Limitations

General Auto Inc. academic case from graduate supply chain management coursework. Results are based on the supplied costs, demand, production capacities, and shipping constraints rather than actual company operating results.
