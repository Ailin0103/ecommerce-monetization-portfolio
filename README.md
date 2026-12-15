# E-commerce Monetization Analytics

A simulation portfolio exploring three questions: Does shifting traffic grow marketplace sales? How should advertisers allocate budgets and bids? How can analysts tell a tracking failure from a real decline in conversion?

All projects use synthetic data. The findings below come from reproducible simulation runs.

## Marketplace Traffic Boost Experiments

A stratified A/B test across 12,000 merchants measured the impact of boosting recommendation traffic. A follow-up across 120 isolated traffic pools tested whether gains carried over to the marketplace. Boosted merchants averaged **2.83 more paid orders** in the first experiment, while total pool orders fell **3.24%** in the follow-up under the simulated traffic and conversion assumptions.

[View the marketplace experiments repository](https://github.com/Ailin0103/marketplace-traffic-boost-experiments)

## Ad Budget and Bid Optimization

A fixed-bid planner allocates spend across recommendation, search, and live placements. A CPC auction simulation compares the original strategy with budget-only, bid-only, and joint optimization. Under stable market conditions, joint optimization delivered **47.1% more paid orders** and **39.3% lower cost per acquisition** versus the original strategy. An interactive dashboard lets readers compare policies and market scenarios.

[View the ad optimization repository](https://github.com/Ailin0103/ad-budget-and-bid-optimization)

## Commerce Measurement and Monitoring

A SQL audit reconciles ad clicks, payments, and refunds across 24,000 orders. Tested fixes lowered the seven-day attribution mismatch rate from **25.35% to 8.95%**. A KPI dashboard combines weekday-adjusted alerts and channel drilldowns to distinguish a missing attribution callback from a decline in search conversion.

[View the measurement and monitoring repository](https://github.com/Ailin0103/commerce-measurement-monitoring)

All three project repositories are public. Each includes the source code, results, and instructions for reproducing the analysis.
