# Michigan Metals LLC: Procurement Analysis in Power BI

A procurement analytics dashboard for a simulated flat-rolled steel service center. It scores steel mills and outside processors, tests customer forecasts against actual orders, tracks inventory health and open orders, and reconciles supplier invoices against purchase orders and receipts. The analysis ends in four recommendations worth an estimated **$645K** in savings and freed-up cash.

> **Note:** Michigan Metals LLC is a fictional company, and all customer, supplier and order data is simulated. Purchase prices move with the real U.S. Producer Price Index for steel mill products ([FRED: WPU1017](https://fred.stlouisfed.org/series/WPU1017)). See [Data](#data) for details.

![Total Impact page](images/07_total_impact.jpg)

---

## Headline results

| Metric | Value |
|---|---|
| Savings and cash identified | **~$645K** |
| Supplier overbilling found | **$435,583** across 18 invoices (81% from 2 duplicates) |
| Mill on-time delivery | 74.4% (one mill at 33%) |
| Customer on-time shipping | 97.3% (77% on single-sourced products) |
| Landed spend analyzed | $43.96M over 24 months |
| Inventory value | $2.50M (1.1 months of supply) |

---

## The business problem

A steel service center buys large master coils from steel mills, sends them to outside processors to be slit or cut to length, and sells the finished steel to manufacturers. A procurement coordinator in that business needs to answer questions like:

- Which mills and processors deliver on time, at good quality, for the lowest **total** cost?
- How accurate are customer forecasts, and is bad forecasting causing over- or under-buying?
- Which products are overstocked or at risk of running out?
- Which purchase orders need expediting, and which customer orders do they put at risk?
- Are suppliers billing what was agreed?

I built this project to practice answering those questions end to end, from raw data to recommendations with a dollar impact. Before building, I researched real-world procurement and supplier-scorecard dashboards to keep the metrics and layout close to what's used in practice.

---

## Data

Ten CSV tables covering **December 2024 to November 2026**, with a snapshot date of November 30, 2026:

| Table | Contents |
|---|---|
| Products | 10 steel products (hot rolled, cold rolled, galvanized, Galvalume, pre-painted and more) |
| Suppliers | 4 steel mills and 3 outside processors |
| Customers | 8 manufacturers (automotive, appliance, ag equipment, building products and more) |
| Purchase Orders | 254 POs to mills |
| Processing Orders | 1,049 slitting and cut-to-length jobs |
| Sales Orders | 4,126 customer order lines |
| Customer Forecasts | 1-, 2- and 3-month-ahead customer forecasts |
| Inventory | Month-end inventory by product |
| Supplier Invoices | 240 mill invoices |
| Steel Price Index | Real monthly PPI data from FRED |

**Simulated, but calibrated to be realistic.** Purchase and sale prices follow the real FRED steel price index with a one-month lag. Starting prices per product family are documented assumptions. The full data dictionary and a glossary of steel terms are in [`data/data_dictionary.md`](data/data_dictionary.md).

---

## How I built it

**Tools:** Power BI Desktop, Power Query, DAX

**Data model:** a star schema with four dimension tables (Products, Customers, Suppliers and a custom Calendar) and seven fact tables. Every relationship is many-to-one with single-direction filtering. Auto date/time is turned off in favor of the marked Calendar table.

**Techniques worth highlighting:**
- **Weighted averages:** cost per ton is total dollars ÷ total tons, so a 300-ton PO counts more than a 40-ton PO.
- **Landed cost, not price:** suppliers are compared on mill price **plus freight**. A distant mill's lower price can disappear once freight is added.
- **Snapshot-aware inventory measures:** inventory is a month-end snapshot, so measures take the latest month in the selected period instead of adding months together.
- **Blank-date traps:** open POs and unshipped orders have blank dates, which DAX would otherwise count as "on time." Every on-time measure filters to completed records first.
- **Three-way match:** invoices are checked against the PO price and accepted (not received) tons, with duplicate detection using `ALLEXCEPT`.
- **Same-period comparisons:** steel prices rose about 50% over the period, so raw supplier averages were misleading when suppliers' orders fell in different months. I compared suppliers within the same quarter.

All 36 measures and 13 calculated columns, with formulas and explanations, are in [`dax_measures.md`](dax_measures.md).

---

## Report pages

The report has seven pages: four analysis pages, followed by the executive summary and total impact.

### 1. Supplier Scorecard
Mill on-time delivery, days late, rejection rate and landed cost per ton, filterable by product family and order date. Includes on-time delivery by quarter against a 90% target, and landed cost by quarter.

![Supplier Scorecard](images/01_supplier_scorecard.jpg)

### 2. Processor Scorecard
On-time return, turnaround, yield, reject rate and **cost per good ton** for the three outside processors, filterable by process (slitting or cut-to-length).

![Processor Scorecard](images/02_processor_scorecard.jpg)

### 3. Forecast & Inventory
Customer forecast vs. actual orders, forecast bias by customer, inventory value over time and months of supply by product.

![Forecast & Inventory](images/03_forecast_inventory.jpg)

### 4. Expediting & Invoices
Open and past-due POs with the customer orders they affect, plus invoice exceptions and overbilling by supplier.

![Expediting & Invoices](images/04_expediting_invoices.jpg)

### 5–6. Executive Summary
Headline KPIs and the four recommendations, each as found → recommend → impact.

![Executive Summary, page 1](images/05_executive_summary_1.jpg)

![Executive Summary, page 2](images/06_executive_summary_2.jpg)

### 7. Total Impact
The four quantified impacts and their total.

![Total Impact](images/07_total_impact.jpg)

---

## Key findings

1. **Billing errors:** 23 of 240 invoices (9.6%) had errors. $435,583 was overbilled, and 81% of it came from just two duplicate invoices.
2. **The cheapest mill isn't the best value:** Magnolia Steel Works has the lowest landed cost on hot-rolled products (about $24/ton below Wabash), but delivers on time only 33% of the time, averages 7.5 days late and has 5× the rejection rate. On Cold Rolled, Wabash is both cheaper and more reliable.
3. **Premium for reliability on coated steel:** in the same quarter, Cuyahoga costs about $40–66/ton more than Wabash on galvanized products, but delivers on time 93% of the time vs. Wabash's 80%.
4. **Single-source risk:** Prairie Coil Coaters is the only supplier for two product families ($7.0M over two years, 16% of spend). Orders for those products ship to customers on time 77% of the time, vs. 99.6% for everything else.
5. **Forecast bias in both directions:** two customers over-forecast by about 20% (one by 79% on a single product after its orders dropped), and a ramping EV customer under-forecasts by 31%. The most over-forecast product carries 2.2 months of supply, twice the company average.
6. **Processor disruption:** the main cut-to-length processor's turnaround tripled (5 → 16 days) for three months in 2026, with on-time returns at 8%. Inventory absorbed it, but the two cut-to-length products now have the lowest stock of any product.

---

## Recommendations

| # | Recommendation | Estimated impact |
|---|---|---|
| 1 | **Fix invoice controls:** recover overbilled amounts and require an automatic three-way match with a duplicate check before payment | $435,583 recoverable (or avoidable if unpaid) |
| 2 | **Rebalance the mill supplier mix:** move Cold Rolled to Wabash, keep Magnolia for planned hot-rolled orders placed earlier, make Wabash primary for coated steel with Cuyahoga as backup, and qualify a second coated-steel supplier to replace single-sourcing with Prairie | ~$45K on Cold Rolled, plus lower delivery risk |
| 3 | **Adjust for forecast bias:** correct customer forecasts by each customer's historical bias in both directions, and reduce the overstocked product to a 1-month supply | ~$164K in cash freed from inventory |
| 4 | **Back up cut-to-length processing:** keep a second processor active with a steady share of volume and a turnaround trigger for shifting work | ~$3/ton extra on shifted volume to protect customer orders |

---

## Assumptions and limitations

- **The data is simulated.** Prices are tied to a real index, but customers, suppliers and orders are generated.
- **No payment records.** The dataset has invoices but not payments, so overbilling is shown as at risk (recover if paid, avoid if open), not confirmed lost.
- **Inventory target:** excess inventory assumes a 1-month supply target. Carrying cost is estimated at a typical 20–25% a year.
- **Root causes are inferred.** For example, the processor disruption's pattern (sudden onset, quality drop, full recovery) suggests an equipment issue, but the data has no reason codes. In practice, I'd confirm it with the processor.
- **24 months of history** is only two seasonal cycles, so trends should be read with that in mind.

---

## What I'd do next

- **Part 2 in R:** statistical demand forecasts by product, then safety stock and reorder points using actual lead-time variability, loaded back into Power BI as a reorder plan.
- **A carrying-cost model** to put a dollar figure on the inventory buffer that an unreliable supplier requires.

---

## How to open the report

1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (free, Windows).
2. Download this repository and open `Michigan_Metals_Procurement_Analysis.pbix`.
3. To refresh the data, point Power BI to the `data` folder: **Transform data → Data source settings → Change Source** for each CSV.

---

## Repository contents

```
├── README.md
├── Michigan_Metals_Procurement_Analysis.pbix
├── dax_measures.md          ← every measure and calculated column, with explanations
├── data/                    ← the 10 CSVs and the data dictionary
└── images/                  ← report screenshots
```

---

**Andrew LeFaivre** · [LinkedIn](https://www.linkedin.com/in/YOUR-PROFILE) · andrew.lefaivre14@gmail.com
