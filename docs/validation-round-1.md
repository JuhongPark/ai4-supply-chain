# Validation Round 1

This is the first research pass testing whether event-driven propagation can be
studied systematically enough to support opportunity discovery.

The result is cautiously positive. The approach is meaningful, but only if it
stays evidence-gated. It works best when the event creates a measurable
constraint, deadline, capital requirement, or trade flow change. It is weaker
when the event creates only a broad narrative without a bottleneck or observable
signal.

## Research Design

Question:

- Can one event be translated into testable propagation paths?
- Do similar paths recur across unrelated domains?
- Can the method identify second-order effects, not just obvious direct impacts?
- Can each thesis define evidence that would confirm or falsify it?

Method:

1. Select cases across technology, policy, physical disruption, geopolitical
   shock, regulation, consumer behavior, and cyber risk.
2. For each case, identify the event, propagation path, evidence, opportunity
   surface, and failure modes.
3. Score each case using the same qualitative rubric.
4. Extract repeated patterns and update the research workflow.

## Scoring Rubric

Scores are first-pass qualitative judgments from 1 to 5.

- Mechanism clarity: how clearly the event creates pressure.
- Evidence availability: how observable the path is through public sources.
- Timing usefulness: whether early signals appear before final outcomes.
- Opportunity specificity: whether the path points to concrete actors, assets,
  capabilities, or services.
- Falsifiability: whether the thesis has clear reversal signals.

## Case Scores

| Case | Mechanism | Evidence | Timing | Opportunity | Falsifiability | Initial verdict |
| --- | --- | --- | --- | --- | --- | --- |
| AI compute -> power and grid | 5 | 4 | 4 | 5 | 4 | Strong. Load growth is visible, local bottlenecks are concrete, but forecasts remain uncertain. |
| EVs -> batteries and minerals | 5 | 5 | 4 | 5 | 4 | Strong. Demand, capacity, chemistry, and mineral data are measurable. |
| COVID e-commerce -> logistics | 5 | 5 | 4 | 4 | 4 | Strong retrospective case. The signal showed up rapidly in retail and fulfillment data. |
| Auto chip shortage -> mature-node capacity | 5 | 4 | 4 | 5 | 4 | Strong. The path from order cuts to shared input scarcity is clear. |
| Great East Japan Earthquake -> production network | 5 | 5 | 3 | 4 | 5 | Strong validation case. Best for proving propagation, less direct for investable timing. |
| Thailand floods -> HDD and PC chain | 5 | 4 | 4 | 4 | 4 | Strong. Geographic concentration and component dependency were visible early. |
| Russia-Ukraine -> gas, LNG, fertilizer, food | 5 | 5 | 4 | 5 | 4 | Strong. Commodity links and substitution paths were measurable. |
| Maritime chokepoints -> rerouting and freight | 5 | 5 | 5 | 4 | 5 | Strong. Physical bottlenecks create immediate signals. |
| CHIPS Act -> fabs and regional ecosystems | 4 | 5 | 4 | 5 | 4 | Strong policy case. Funding milestones make signals legible. |
| IRA battery rules -> domestic battery chain | 4 | 5 | 4 | 5 | 4 | Strong policy case. Eligibility rules redirect investment. |
| PFAS rule -> testing and water treatment | 5 | 5 | 5 | 4 | 5 | Strong regulatory case. Compliance dates create hard demand. |
| GLP-1 adoption -> food, retail, pharma capacity | 4 | 3 | 3 | 4 | 3 | Promising but still noisy. Consumer effects are plausible but magnitude is unsettled. |
| Colonial Pipeline cyberattack -> fuel logistics | 5 | 4 | 5 | 3 | 5 | Strong risk case. Useful for resilience and cyber-physical propagation. |
| Ukraine war -> artillery industrial base | 5 | 4 | 4 | 4 | 4 | Strong defense-industrial case, but public data is incomplete by design. |

## Detailed Findings

### 1. AI Compute To Power And Grid

Event:

- AI training and inference growth increased the need for high-density data
  center capacity.

Propagation path:

```text
AI adoption -> accelerated servers -> data centers -> electricity load ->
grid interconnection -> generation, storage, cooling, backup power, permitting
```

Evidence:

- The IEA estimates global data center electricity consumption at 415 TWh in
  2024 and around 945 TWh by 2030 in its base case.
- The same IEA report emphasizes that local impacts are more pronounced than the
  global share because capacity is geographically concentrated.
- DOE reported that U.S. data center load growth tripled over the prior decade
  and could double or triple by 2028.

Opportunity surface:

- Grid equipment, substations, transformers, data center site selection, power
  procurement, backup generation, cooling, water management, flexible load, and
  permitting support.

Validation note:

- This is a strong example of a headline technology event creating demand in
  non-headline infrastructure sectors. It also shows the need for scenarios:
  efficiency improvements and buildout delays could reduce realized demand.

Starter sources:

- [IEA Energy and AI executive summary](https://www.iea.org/reports/energy-and-ai/executive-summary)
- [IEA energy demand from AI](https://www.iea.org/reports/energy-and-ai/energy-demand-from-ai)
- [DOE data center energy report announcement](https://www.energy.gov/articles/doe-releases-new-report-evaluating-increase-electricity-demand-data-centers)

### 2. EV Adoption To Batteries And Critical Minerals

Event:

- Electric vehicle adoption expanded battery demand.

Propagation path:

```text
EV adoption -> battery demand -> cells, cathodes, anodes -> lithium, nickel,
cobalt, graphite -> mining, refining, recycling, equipment, policy
```

Evidence:

- IEA reports that energy-sector battery demand reached 1 TWh in 2024, driven
  largely by EVs.
- IEA projects EV battery demand above 3 TWh by 2030 in its stated policies
  scenario.
- IEA critical minerals work shows clean-energy demand is now a major driver of
  lithium, nickel, cobalt, graphite, and rare earth demand.

Opportunity surface:

- Cell manufacturing, battery equipment, cathode and anode materials, refining,
  recycling, alternate chemistries, charging infrastructure, grid upgrades, and
  supply-chain traceability.

Validation note:

- This is a strong example because both demand and upstream constraints are
  measurable. The main false-positive risk is extrapolating high prices into the
  future after supply responses have already arrived.

Starter sources:

- [IEA Global EV Outlook 2025 batteries](https://www.iea.org/reports/global-ev-outlook-2025/electric-vehicle-batteries)
- [IEA Global Critical Minerals Outlook 2024](https://www.iea.org/reports/global-critical-minerals-outlook-2024)
- [IEA critical minerals executive summary](https://www.iea.org/reports/global-critical-minerals-outlook-2024/executive-summary)

### 3. COVID E-Commerce To Logistics

Event:

- Pandemic restrictions shifted consumption toward online retail.

Propagation path:

```text
lockdowns -> online retail sales -> fulfillment volume -> warehouses,
last-mile delivery, packaging, returns, retail software
```

Evidence:

- U.S. Census reported U.S. retail e-commerce sales increased by $244.2 billion,
  or 43%, in 2020.
- UNCTAD estimated the online retail share of total retail rose from 16% to 19%
  in 2020.

Opportunity surface:

- Fulfillment centers, industrial real estate, third-party logistics, delivery
  networks, packaging, curbside pickup, order management, payments, returns, and
  inventory software.

Validation note:

- This case shows that a behavioral shock can quickly create measurable demand
  in logistics and digital operations. It also warns that some pandemic effects
  later normalized, so durability must be scored separately from direction.

Starter sources:

- [U.S. Census e-commerce surge](https://www.census.gov/library/stories/2022/04/ecommerce-sales-surged-during-pandemic.html)
- [UNCTAD e-commerce impact](https://unctad.org/news/global-e-commerce-jumps-267-trillion-covid-19-boosts-online-sales)

### 4. Auto Chip Shortage To Mature-Node Capacity

Event:

- Auto demand collapsed early in COVID-19, automakers cut semiconductor orders,
  and demand recovered faster than expected while chip capacity had shifted to
  other markets.

Propagation path:

```text
auto order cuts -> chip allocation shift -> auto recovery -> chip shortage ->
production cuts -> sourcing redesign and mature-node capacity focus
```

Evidence:

- McKinsey described how auto OEMs reduced chip orders during the initial demand
  shock, then faced shortages when demand recovered.
- OECD identifies semiconductors as critical inputs across downstream sectors
  and maps cross-country and cross-sector dependencies using ICIO data.

Opportunity surface:

- Mature-node capacity, direct OEM-semiconductor relationships, better demand
  planning, inventory buffers, supplier visibility, automotive chip validation,
  and semiconductor policy.

Validation note:

- This case supports the method's bullwhip and shared-input rules. A small
  component can bind a high-value final product, so opportunity analysis must
  weight bottleneck importance, not input cost.

Starter sources:

- [McKinsey semiconductor shortage analysis](https://www.mckinsey.com/industries/semiconductors/our-insights/semiconductor-shortage-how-the-automotive-industry-can-succeed)
- [McKinsey auto chip shortage strategy](https://www.mckinsey.com/industries/automotive-and-assembly/our-insights/coping-with-the-auto-semiconductor-shortage-strategies-for-success)
- [OECD semiconductor vulnerabilities](https://www.oecd.org/en/publications/2023/06/vulnerabilities-in-the-semiconductor-supply-chain_f4de7491.html)

### 5. Great East Japan Earthquake To Production Networks

Event:

- The 2011 Great East Japan Earthquake directly damaged firms and
  infrastructure.

Propagation path:

```text
regional disaster -> affected firms -> direct suppliers and customers ->
indirect suppliers and customers -> regional and national output losses
```

Evidence:

- QJE research finds that the disaster propagated upstream and downstream along
  supply chains, affecting direct and indirect suppliers and customers.
- The same study estimates a 0.47 percentage point decline in Japan's real GDP
  growth in the following year after accounting for production network effects.
- JRC/Economic Systems Research work estimates the global automotive value-added
  impact of the related disruption at US$139 billion.

Opportunity surface:

- Supplier diversification, exposure mapping, inter-firm network data, business
  continuity planning, insurance, regional redundancy, and multi-sourcing.

Validation note:

- This is one of the strongest proof cases for the core hypothesis. It is less
  directly an opportunity case because the best evidence comes after the event,
  but it validates the network-propagation mechanism.

Starter sources:

- [QJE supply-chain disruption article](https://academic.oup.com/qje/article/136/2/1255/6030033)
- [Columbia summary](https://business.columbia.edu/faculty/research/supply-chain-disruptions-evidence-great-east-japan-earthquake)
- [JRC automotive disruption study](https://publications.jrc.ec.europa.eu/repository/handle/JRC69577)

### 6. Thailand Floods To Hard Disk Drives And PCs

Event:

- 2011 Thailand floods damaged manufacturing centers, including hard disk drive
  and component facilities.

Propagation path:

```text
flooded industrial estates -> HDD output loss -> PC and server component
shortages -> price increases, order changes, inventory competition
```

Evidence:

- World Bank estimated total damages and losses near US$45.7 billion, with the
  largest losses in manufacturing.
- OECD's Bangkok resilience review notes that the affected area represented a
  large share of global HDD manufacturing capacity and that hard drive supply
  fell sharply that year.
- Contemporary reporting linked HDD shortages to PC supply and Intel order
  revisions.

Opportunity surface:

- Geographic concentration mapping, component-level supply intelligence,
  strategic inventory, alternate storage, supplier flood-risk analytics, and
  insurance.

Validation note:

- This case is a compact example of geographic concentration risk. It also shows
  that the affected node does not need to be the most expensive input to become
  the binding constraint.

Starter sources:

- [World Bank Thailand flood recovery](https://www.worldbank.org/en/news/feature/2011/12/13/world-bank-supports-thailands-post-floods-recovery-effort)
- [OECD Bangkok resilience review](https://www.oecd.org/en/publications/building-resilient-cities_9789264305397-en/full-report/component-11.html)
- [Wired Intel order impact](https://www.wired.com/2011/12/intel-flood-revision)

### 7. Russia-Ukraine War To Gas, LNG, Fertilizer, And Food

Event:

- Russia's invasion of Ukraine disrupted energy, grain, fertilizer, and trade
  flows.

Propagation path:

```text
war and sanctions -> gas supply shock -> LNG rerouting and prices ->
fertilizer cost -> farm input cost -> food price and food security pressure
```

Evidence:

- World Bank described the shock as the largest commodity shock since the 1970s
  and noted that high natural gas prices raised fertilizer prices.
- IEA reports that European LNG imports grew by 64 bcm in 2022 while global
  incremental LNG supply was only 25 bcm, causing cargo rerouting from other
  importing markets.
- IEA notes that EU regasification capacity expanded by about 25 bcm per year
  during winter 2022/23 through expansions and floating units.

Opportunity surface:

- LNG infrastructure, energy efficiency, heat pumps, renewable acceleration,
  fertilizer alternatives, farm input optimization, food security analytics,
  demand response, and industrial fuel switching.

Validation note:

- This is a strong multi-hop propagation case. It validates cross-commodity and
  substitution logic, but it also shows political intervention risk: subsidies,
  caps, and emergency measures can redirect outcomes.

Starter sources:

- [World Bank commodity shock](https://www.worldbank.org/en/news/press-release/2022/04/26/food-and-energy-price-shocks-from-ukraine-war)
- [IEA gas crisis anatomy](https://www.iea.org/reports/gas-market-lessons-from-the-2022-2023-energy-crisis/anatomy-of-a-natural-gas-crisis)
- [IEA gas policy response](https://www.iea.org/reports/gas-market-lessons-from-the-2022-2023-energy-crisis/policy-response-to-the-crisis)
- [World Bank fertilizer discussion](https://www.worldbank.org/en/news/podcast/2022/07/22/fertilizer-volatility-and-the-food-crisis)

### 8. Maritime Chokepoints To Rerouting And Freight

Event:

- Suez, Red Sea, Black Sea, and Panama Canal disruptions constrained trade
  routes.

Propagation path:

```text
chokepoint disruption -> lower transits and rerouting -> longer voyages,
higher freight, delayed cargo, insurance, inventory changes
```

Evidence:

- The International Chamber of Shipping described the Ever Given Suez blockage
  as a visible example of supply-chain fragility.
- UNCTAD warned in 2024 that Red Sea, Black Sea, and Panama Canal disruptions
  were reshaping trade routes.
- EIA reported that Panama Canal drought restrictions pushed some LPG shipping
  rates to record highs and forced alternative routes.

Opportunity surface:

- Route risk analytics, marine insurance, freight procurement, inventory buffers,
  port diversification, vessel tracking, and climate-resilient maritime
  infrastructure.

Validation note:

- This is one of the easiest cases to operationalize because the signal appears
  almost immediately in transits, freight rates, vessel queues, and rerouting.

Starter sources:

- [ICS Ever Given statement](https://www.ics-shipping.org/press-release/suez-canal-ever-given-statement/)
- [UNCTAD shipping disruptions](https://unctad.org/news/unprecedented-shipping-disruptions-raise-risk-global-trade-unctad-warns)
- [UNCTAD canal disruption update](https://unctad.org/news/suez-and-panama-canal-disruptions-threaten-global-trade-and-development)
- [EIA Panama Canal drought](https://www.eia.gov/todayinenergy/detail.php?id=60842)

### 9. Industrial Policy To Fabs, Batteries, And Regional Ecosystems

Event:

- U.S. CHIPS Act and Inflation Reduction Act incentives attempted to localize
  strategic supply chains.

Propagation path:

```text
tax credits and grants -> anchor projects -> construction, equipment, materials,
workforce, utilities, local suppliers, compliance
```

Evidence:

- Commerce reported more than $30 billion in proposed CHIPS private-sector
  investments across 23 projects in 15 states as of August 2024.
- Commerce's TSMC award supports more than $65 billion in planned investment in
  three Phoenix fabs.
- Treasury reported $173 billion in announced private-sector investment across
  the U.S. clean vehicle and battery supply chain by May 2024.

Opportunity surface:

- Cleanroom construction, semiconductor equipment, specialty chemicals,
  advanced packaging, water and power infrastructure, workforce training,
  battery materials, mineral processing, and compliance.

Validation note:

- Policy cases are highly legible because incentives, eligibility rules, and
  milestone payments create observable signals. The risk is that announced
  capacity can be delayed, reshaped, or made uneconomic by market cycles.

Starter sources:

- [Commerce CHIPS two-year update](https://www.commerce.gov/news/blog/2024/08/two-years-later-funding-chips-and-science-act-creating-quality-jobs-growing-local)
- [NIST TSMC Arizona summary](https://www.nist.gov/chips/tsmc-arizona-phoenix)
- [Treasury clean vehicle final rules](https://home.treasury.gov/news/press-releases/jy2323)

### 10. PFAS Rule To Water Testing And Treatment

Event:

- EPA finalized the first national drinking water rule for six PFAS.

Propagation path:

```text
regulation -> monitoring deadline -> compliance deadline -> testing,
filtration, public communication, funding, treatment operations
```

Evidence:

- EPA requires public water systems to complete initial monitoring by 2027 and
  implement solutions by 2029 if levels exceed the standards.
- EPA identifies enforceable levels for six PFAS and estimates exposure
  reductions for roughly 100 million people.
- EPA lists activated carbon, ion exchange resins, and high-pressure membranes
  as treatment technologies for PFAS removal.

Opportunity surface:

- PFAS testing, lab capacity, water treatment equipment, granular activated
  carbon, ion exchange, reverse osmosis, compliance software, grant support, and
  public communication.

Validation note:

- This is a strong regulatory propagation case because the compliance clock is
  explicit. It is less dependent on narrative demand than on enforceable rules.

Starter sources:

- [EPA PFAS rule summary](https://www.epa.gov/sdwa/and-polyfluoroalkyl-substances-pfas)
- [EPA PFAS treatment technologies](https://www.epa.gov/sciencematters/reducing-pfas-drinking-water-treatment-technologies)
- [GAO PFAS rule review](https://www.gao.gov/products/b-336287)

### 11. GLP-1 Adoption To Food, Retail, And Pharma Capacity

Event:

- Demand for GLP-1 obesity and diabetes drugs grew rapidly.

Propagation path:

```text
GLP-1 adoption -> appetite and consumption changes -> food, restaurants,
retail assortment -> pharma capacity, fill-finish, cold chain, compounding
```

Evidence:

- FDA records show semaglutide and tirzepatide products were in shortage since
  2022 because of increased demand, with later shortage-resolution updates and
  compounding transition policies.
- Consumer-sector research suggests possible impacts on grocery, restaurant,
  and packaged food categories, but the magnitude remains contested and early.

Opportunity surface:

- Fill-finish capacity, injection devices, cold-chain logistics, pharmacy
  workflows, telehealth, nutrition formats, smaller portions, protein-forward
  products, and consumer analytics.

Validation note:

- This is a useful but weaker validation case. The pharma-capacity path is
  clearer than the food-demand path. Consumer behavior effects need more
  longitudinal evidence and should be treated as hypotheses, not conclusions.

Starter sources:

- [FDA GLP-1 shortage and compounding update](https://www.fda.gov/drugs/drug-alerts-and-statements/fda-clarifies-policies-compounders-national-glp-1-supply-begins-stabilize)
- [Morgan Stanley food impact analysis](https://www.morganstanley.com/ideas/obesity-drugs-food-industry)

### 12. Colonial Pipeline To Cyber-Physical Resilience

Event:

- Colonial Pipeline shut down operations in response to a ransomware attack in
  May 2021.

Propagation path:

```text
ransomware -> pipeline shutdown -> fuel logistics disruption -> emergency
waivers, trucking, consumer shortages, cybersecurity response
```

Evidence:

- DOE states that Colonial proactively shut down its pipeline system on May 7,
  2021 and restarted the system on May 13.
- EIA described Colonial as a 2.5 million barrel per day, roughly 5,500-mile
  refined products system connecting Gulf Coast supply to East Coast markets.
- EPA issued emergency fuel waivers to address shortages in affected areas.

Opportunity surface:

- Operational technology security, incident response, cyber insurance, fuel
  contingency logistics, emergency regulatory playbooks, and infrastructure
  monitoring.

Validation note:

- This case shows digital-to-physical propagation. It validates the need to map
  operational dependencies, not only financial or supplier relationships.

Starter sources:

- [DOE Colonial Pipeline incident](https://www.energy.gov/ceser/colonial-pipeline-cyber-incident)
- [EIA Colonial Pipeline disruption](https://www.eia.gov/todayinenergy/detail.php?id=47917&stream=top)
- [EPA fuel waiver](https://www.epa.gov/newsreleases/epa-issues-fuel-waiver-select-areas-impacted-colonial-pipeline-shutdown)

### 13. Ukraine War To Artillery Industrial Base

Event:

- Sustained munitions use in Ukraine and stockpile replacement needs increased
  pressure on artillery ammunition production.

Propagation path:

```text
war demand -> stockpile drawdowns -> 155mm shell demand -> steel bodies,
explosives, propellant, load-assemble-pack capacity, contracts, automation
```

Evidence:

- The U.S. Army reported in November 2023 that monthly 155mm production had
  doubled to 28,000 rounds and that it aimed to reach 100,000 rounds per month
  by the end of 2025.
- GAO reported that Congress had provided $25.9 billion in supplemental funding
  for DOD weapon replacement as of March 2024, and that DOD had committed or
  obligated more than $2.8 billion to increase weapons production since
  February 2022.
- GAO also reported that DOD was using nearly $2 billion to support a sevenfold
  increase in 155mm ammunition production.

Opportunity surface:

- Defense manufacturing capacity, energetics, steel and metal forming,
  precision machining, load-assemble-pack facilities, automation, inspection,
  long-term procurement, and supplier financing.

Validation note:

- This is a strong example of inventory depletion becoming industrial capacity
  demand. It is useful for the framework because the binding constraint is
  operational capacity, not just military spending. Public data is incomplete,
  so this case needs conservative confidence scoring.

Starter sources:

- [U.S. Army artillery production update](https://www.army.mil/article/271572/strengthened_army_industrial_base_doubles_artillery_production)
- [GAO DOD weapon replacement review](https://www.gao.gov/products/gao-24-106649)

## Pattern Findings

### Repeated Propagation Patterns

Demand shock -> upstream input scarcity:

- AI to power.
- EVs to batteries and minerals.
- COVID e-commerce to logistics.

Supply shock -> downstream production loss:

- Japan earthquake to suppliers and customers.
- Thailand floods to HDDs and PCs.
- Auto chips to vehicle output.

Policy shock -> compliance or capex demand:

- CHIPS Act to fabs.
- IRA to domestic battery chains.
- PFAS rule to testing and water treatment.

Chokepoint shock -> rerouting and inventory cost:

- Suez, Red Sea, and Panama disruptions.

Geopolitical shock -> commodity substitution and infrastructure:

- Russia-Ukraine to LNG, fertilizer, heat pumps, and food pressure.

Cyber shock -> physical logistics disruption:

- Colonial Pipeline to fuel availability and emergency waivers.

Conflict demand shock -> industrial base expansion:

- Ukraine war to artillery ammunition production.

Health technology shock -> consumer and manufacturing effects:

- GLP-1 drugs to fill-finish capacity and possibly food demand.

### Best Early Signals

- Published regulations and compliance dates.
- Capex announcements and funding awards.
- Import, export, and transit flows.
- Prices, spreads, and freight rates.
- Utilization, queues, backlogs, and lead times.
- Permits, interconnection requests, and procurement notices.
- Company guidance revisions.
- Emergency waivers and policy interventions.

### Weak Signals To Treat Carefully

- Broad media narratives without a measured bottleneck.
- Stock price moves without operational confirmation.
- Management commentary without orders, permits, or spending.
- One-off anecdotes that do not connect to a network path.
- Forecasts with no sensitivity cases.

## Method Update

The workflow should add a required field called "binding constraint."

For every event brief, ask:

- What exactly becomes scarce, expensive, delayed, regulated, or newly required?
- Is the constraint physical, regulatory, financial, behavioral, geographic, or
  informational?
- Which actor must spend money because of this constraint?
- Which actor owns the scarce capacity or can remove the bottleneck?

The workflow should also separate two output types:

- Propagation proof: evidence that the shock traveled through a network.
- Opportunity thesis: evidence that a business or investment opportunity exists.

Some cases prove propagation but do not automatically create a good opportunity.
The Great East Japan Earthquake is excellent for proving the mechanism. PFAS,
CHIPS, AI power, and maritime chokepoints are stronger for current opportunity
discovery because they have measurable spend, deadlines, or bottlenecks.

## First-Round Conclusion

The hypothesis survives the first round.

Event-driven propagation is not just a storytelling device. There are enough
methodological foundations and repeated cases to justify a systematic research
program. The strongest version of the method is not "predict everything touched
by an event." It is:

> Identify the binding constraint created by an event, map the network around
> that constraint, collect early signals, and turn only evidence-backed paths
> into opportunity theses.

The next research step is to convert the strongest cases into full event briefs
and run stricter retrospective tests using frozen information windows.

Recommended backtest set:

- Great East Japan Earthquake.
- Thailand floods and HDDs.
- COVID auto chip shortage.
- Russia-Ukraine gas and fertilizer shock.
- Suez and Panama chokepoints.
- COVID e-commerce logistics.
- PFAS rule.
- CHIPS Act semiconductor ecosystem.
- AI compute and power.
- GLP-1 manufacturing capacity.
