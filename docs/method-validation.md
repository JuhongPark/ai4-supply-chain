# Method Validation

This repository begins from a hypothesis:

> Event-driven economic propagation can be studied systematically enough to
> reveal adjacent business and investment opportunities before they are fully
> obvious.

The hypothesis is useful only if it survives evidence. This document defines how
to test it.

## Current Answer

There is no single complete method for this exact goal. There are, however,
well-established method families that cover major parts of the problem.

- Input-output analysis maps how industries buy from and sell to each other.
- Global value chain analysis maps cross-border production dependencies.
- Firm-level supply-chain network analysis studies supplier and customer
  propagation.
- Chokepoint and network centrality analysis identifies nodes where disruption
  can spread widely.
- Event studies and time-series signal tracking test whether effects show up in
  prices, output, orders, filings, investment, and operating metrics.
- Scenario analysis and stress testing help evaluate uncertain pathways.

The research opportunity is to combine these into an opportunity-oriented
workflow: event intake, network mapping, propagation hypotheses, signal
collection, thesis scoring, and retrospective validation.

## Method Families To Build From

### Input-Output Analysis

Use when the event affects industries, commodities, or national economies.

Input-output tables show production relationships among industries and
commodities. They can be used to trace direct and indirect requirements across a
domestic economy. The U.S. Bureau of Economic Analysis describes its
input-output accounts as data for studying industry interactions, indirect
connections, imports, exports, and the effects of specific events.

Starter sources:

- [BEA Input-Output Accounts](https://www.bea.gov/data/industries/input-output-accounts-data)
- [BEA overview of input-output accounts](https://www.bea.gov/news/blog/2021-03-15/input-output-accounts-who-sells-what-whom)

### Global Value Chain Analysis

Use when propagation crosses countries.

The OECD Inter-Country Input-Output database maps production, consumption,
investment, and trade flows by country and economic activity. This is useful for
asking which countries or industries are exposed when a region, commodity, or
production stage changes.

Starter sources:

- [OECD Inter-Country Input-Output tables](https://www.oecd.org/sti/ind/inter-country-input-output-tables.htm)
- [OECD global value chain risk paper](https://www.oecd.org/en/publications/shocks-risks-and-global-value-chains_cc5f63d4-en.html)

### Production Network Propagation

Use when the question is how shocks move through supplier-customer networks.

Macroeconomic network research finds that shocks can propagate through
input-output and geographic networks, sometimes with indirect effects larger
than direct effects. Firm-level research on the 2011 Great East Japan Earthquake
shows that disruptions affected direct and indirect suppliers and customers of
disaster-stricken firms.

Starter sources:

- [NBER, Networks and the Macroeconomy](https://www.nber.org/books-and-chapters/nber-macroeconomics-annual-2015-volume-30/networks-and-macroeconomy-empirical-exploration)
- [Firm-level propagation of shocks through supply-chain networks](https://www.nature.com/articles/s41893-019-0351-x)
- [Supply Chain Disruptions: Evidence from the Great East Japan Earthquake](https://business.columbia.edu/faculty/research/supply-chain-disruptions-evidence-great-east-japan-earthquake)

### Price And Signal Propagation

Use when the event should show up in market data before it shows up in full
financial results.

Recent empirical work on input-output economies finds that price responses to
shocks can align with production-network exposure. This supports using prices,
lead times, utilization, orders, and capacity announcements as early signals,
while still separating signal from proof.

Starter source:

- [Propagation of shocks in an input-output economy](https://www.sciencedirect.com/science/article/pii/S030439322300048X)

### Sector-Specific Vulnerability Mapping

Use when one input is critical to many downstream sectors.

Semiconductors are a clear example. OECD research maps cross-country and
cross-sector dependencies in the semiconductor value chain and discusses how
shortages can affect downstream industries such as electronics and motor
vehicles.

Starter source:

- [OECD, Vulnerabilities in the semiconductor supply chain](https://www.oecd.org/en/publications/2023/06/vulnerabilities-in-the-semiconductor-supply-chain_f4de7491.html)

## Proposed Systematic Workflow

### 1. Event Intake

Record the trigger without forcing a thesis too early.

- What happened?
- When did it happen?
- Which geography, sector, commodity, technology, or policy changed?
- Is the event a demand shock, supply shock, policy shock, price shock,
  infrastructure shock, financial shock, or technology shift?

### 2. Network Reconstruction

Build a first-pass graph of affected systems.

Nodes:

- Countries.
- Industries.
- Companies.
- Assets.
- Commodities.
- Infrastructure.
- Policy regimes.
- Capabilities.

Edges:

- Supplier-customer.
- Input-output.
- Substitute.
- Complement.
- Infrastructure dependency.
- Regulatory dependency.
- Capital dependency.
- Geographic co-location.

### 3. Propagation Hypothesis Generation

Generate paths by distance from the event.

- First-order: actors directly affected.
- Second-order: suppliers, customers, complements, substitutes, and bottlenecks.
- Third-order: new capacity, new tooling, new services, financing, regulation,
  and long-term behavior changes.

Each path must identify a mechanism:

- More demand.
- Less supply.
- Scarcer input.
- Higher compliance burden.
- Rerouted trade.
- Infrastructure constraint.
- New capital expenditure.
- Changed consumer behavior.
- Changed national or corporate risk tolerance.

### 4. Signal Collection

A path is not considered meaningful until it has observable signals.

Signal examples:

- Orders and backlogs.
- Prices and spreads.
- Capacity utilization.
- Project announcements.
- Permits.
- Public procurement.
- Import and export flows.
- Hiring.
- Inventory changes.
- Customer concentration changes.
- Capex plans.
- Regulation and compliance dates.
- Insurance, financing, or credit changes.

### 5. Opportunity Thesis Scoring

Score each opportunity on:

- Mechanism clarity.
- Evidence quality.
- Timing.
- Magnitude.
- Durability.
- Monetization path.
- Competitive crowding.
- Reversal risk.
- Ability to monitor.

### 6. Retrospective Validation

Backtest the method with historical cases.

For each case:

- Freeze the information set at a realistic early date.
- Generate propagation hypotheses using only information available at that time.
- Compare predicted paths with later outcomes.
- Track false positives, missed paths, and timing errors.
- Update the taxonomy and scoring rules.

## Acceptance Criteria

The approach is meaningful if repeated case reviews show that:

- Similar propagation patterns recur across sectors and countries.
- The workflow finds second-order effects that are not just obvious direct
  impacts.
- Early signals can be identified before full outcomes are visible.
- Some hypotheses can be falsified quickly, reducing narrative drift.
- The method improves after case reviews instead of producing one-off stories.

The approach is weak if:

- It only explains events after the fact.
- It cannot separate causal mechanisms from coincidental correlation.
- It produces too many broad, unfalsifiable opportunity claims.
- It cannot define what evidence would disprove a thesis.
- It depends on unusually rich data that is unavailable for most real cases.

## Initial Test Design

Build a library of at least 30 cases. Select 10 for detailed retrospective
backtesting.

For each backtest:

1. Define the event date.
2. Create a T+30 day and T+90 day information set.
3. Generate propagation paths from the frozen information.
4. Score the paths.
5. Compare with T+1 year and T+3 year outcomes where available.
6. Record whether the approach produced usable insight, noise, or late
   confirmation only.

## Research Risks

Selection bias:

- Successful examples are easier to remember than failed propagation paths.

Narrative bias:

- A convincing story can form before evidence exists.

Timing risk:

- A correct path can be economically useless if it is too early or too late.

Level-of-analysis error:

- A national-scale effect may not produce an investable company-level outcome.

Crowding risk:

- A real opportunity may already be fully priced or too competitive.

Data availability:

- Firm-level supplier networks and contract terms are often incomplete.

Policy uncertainty:

- Regulation can create opportunities, but it can also reverse or delay them.

## Working Conclusion

The approach has enough foundation to justify deeper research. Existing
literature and data systems support the idea that shocks propagate through
economic networks. The open question for this repository is narrower and more
practical:

> Can we convert propagation analysis into a disciplined opportunity discovery
> workflow with useful timing, evidence standards, and falsification rules?
