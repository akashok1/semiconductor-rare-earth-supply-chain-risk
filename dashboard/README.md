# Dashboard

Live on Tableau Public:
<https://public.tableau.com/app/profile/akashashok/viz/SemiconductorandRareEarthSupplyChainRisk/SupplyChainrisk>

`supply_chain_risk.twbx` is the packaged workbook (opens in Tableau
Public or Desktop). It is built by hand from the four CSVs in
[`exports/`](../exports/) (written by `make export`); sheets, parameters,
axes and quadrant rules are documented in
[`docs/07_assumptions_limitations.md`](../docs/07_assumptions_limitations.md)
§2.1.

## Pages

A sidebar on every page switches between the two.

- **Dashboard**: the 2x2 (supplier concentration against exposure to the
  riskiest chokepoint, one dot per import), top suppliers, HHI over time
  and chokepoints for the selected product. Product, Year, Coast, HHI
  line and Exposure line controls across the top.
- **How to read**: why the dashboard exists, a colour key laid out in the
  same positions as the chart's four zones, terms, caveats, data sources
  and tech stack.

![Dashboard page, 2025, rare earth metals selected](dashboard_main.png)

![How to read page](dashboard_how_to_read.png)

## Logic that lives in Tableau, not dbt

Disclosed because it is not covered by dbt tests:

- Product name labels: a CASE on `hs6_code`.
- The H5 to H6 successor mapping for the supplier and trend sheets: a
  CASE mapping the six HS2022 successors (854141, 854142, 854143, 854149;
  854151, 854159) to their canonical products 854140 and 854150, because
  those two sheets key on `canonical_product_id` while the 2x2 is picked
  by HS6 code.
- The Quadrant calculation (docs/07 §2.1): Distance sensitive when the
  risk-set exposure at 100km and at 300km fall on opposite sides of the
  exposure line; otherwise Buffer stock + second supplier, Qualify second
  supplier, Hold buffer stock or Monitor by HHI and exposure against
  their lines.
