# Michigan Metals LLC — Simulated Procurement Dataset

**Michigan Metals LLC is a fictional company.** All company, customer, supplier, and processor names are invented. Any resemblance to real businesses is coincidental.

Michigan Metals is a flat-rolled steel service center in Grand Rapids, MI. It buys large master coils from steel mills, sends them to outside processors to be slit or cut to length, and sells the finished product to manufacturers. It has no processing equipment of its own, so every ton passes through an outside processor (a "toller").

The data covers **December 2024 through November 2026** (24 months). The snapshot date is **November 30, 2026**.

---

## What's real and what's simulated

| Real | Simulated (calibrated to be realistic) |
|---|---|
| `steel_price_index_FRED_WPU1017.csv`: the US Producer Price Index for Steel Mill Products, monthly, from FRED (St. Louis Fed). All purchase and sale prices in the dataset move with this index, lagged one month. | All customers, orders, forecasts, POs, processing jobs, invoices, and inventory. |

**Price assumptions.** Mill prices for orders placed in December 2024 were set as starting assumptions (in $ per net ton): Hot Rolled $760, HR Pickled & Oiled $840, HSLA $870, Cold Rolled $980, Galvanized $1,060, Galvanneal $1,080, Galvalume $1,100, Pre-painted $1,350. From then on, prices rise and fall with the real index. Write this down as an assumption in your project.

Suggested wording for LinkedIn and GitHub: *"A simulated steel service center dataset, with purchase prices tied to the real U.S. PPI for steel mill products (FRED: WPU1017)."*

---

## Files and how they connect

```
products ─┬─ purchase_orders ── supplier_invoices
          ├─ outside_processing_orders
          ├─ sales_orders ── customers
          ├─ customer_forecasts ── customers
          └─ inventory_month_end
suppliers ─┬─ purchase_orders            (supplier_id = S01–S04, the mills)
           └─ outside_processing_orders  (processor_id = OP1–OP3)
```

| File | One row is… | Key columns |
|---|---|---|
| `products.csv` | a finished product (SKU) that Michigan Metals sells | `product_id` |
| `suppliers.csv` | a steel mill (S01–S04) or an outside processor (OP1–OP3) | `supplier_id` |
| `customers.csv` | a customer | `customer_id` |
| `customer_forecasts.csv` | one customer's forecast for one product in one future month | `customer_id`, `product_id`, `forecast_month`, `horizon_months` |
| `sales_orders.csv` | one customer order line | `sales_order` |
| `purchase_orders.csv` | one PO line to a mill for master coil | `po_number` |
| `outside_processing_orders.csv` | one batch of coil sent to a processor | `op_number` |
| `supplier_invoices.csv` | one mill invoice | `invoice_id`, joins to `po_number` |
| `inventory_month_end.csv` | one product's inventory position on the last day of a month | `month_end`, `product_id` |

---

## Column notes (the parts that aren't obvious)

**Units:** all weights are **net tons** (2,000 lb), and all money is in **USD**.

### products.csv
- `product_family`: the steel type (see the glossary). A product's family decides which mills can supply it.
- `master_coil_width_in`: the width of the coil bought from the mill. Slitting turns it into the narrower `finished_size`.
- `processing`: **Slit** (cut a wide coil into narrow coils) or **CTL** (cut-to-length: flatten the coil and shear it into sheets).
- `expected_yield`: the share of tons that survives processing. With a yield of 0.98, 100 tons of master coil produce about 98 tons of finished product. The rest is edge trim and scrap.

### suppliers.csv
- `quoted_lead_time_weeks`: how long the mill *says* it takes from order to delivery. Compare it with actual performance in `purchase_orders`.
- `inbound_freight_per_ton`: the cost to truck steel from the mill to Michigan Metals. Distant mills cost more to ship from.
- `toll_rate_*_per_ton`: what a processor charges per ton to slit or cut to length.
- `payment_terms`: "1% 10, Net 30" means a 1% discount if paid within 10 days, otherwise the full amount is due in 30 days.

### customer_forecasts.csv
- Customers send a forecast on the 15th of each month for the next 1, 2 and 3 months. `horizon_months` = how far ahead the forecast looks.
- Michigan Metals uses these forecasts to decide how much steel to buy. **Forecasts aren't always accurate.** Compare them with actual orders in `sales_orders`.
- Customer C08 only appears from 2026 on, because it's a new account.

### sales_orders.csv
- `requested_ship_date` vs `ship_date`: if `ship_date` is after the requested date, the order shipped late. This gives you **on-time delivery (OTD)**, a core service metric.
- `status = Open`: the order hadn't shipped by Nov 30, 2026 (backlog).
- `price_per_ton`: the selling price. It moves with steel prices and includes Michigan Metals' margin.

### purchase_orders.csv
- `promised_date` vs `received_date` gives you supplier on-time delivery and days late.
- `ordered_tons` vs `received_tons`: mills ship within about ±4% of the ordered weight because coils don't weigh exactly the same. This is normal, not an error.
- `rejected_tons`: coils that failed incoming inspection (rust, damage, wrong dimensions) and were sent back. `accepted_tons` = received − rejected.
- `price_per_ton` is the mill price only. **Landed cost** = `price_per_ton` + `freight_per_ton`. Compare suppliers on landed cost, not mill price.
- `status`: `Closed` (received), `Open` (not due yet), `Open - past due` (should have arrived and hasn't, so it needs expediting).

### outside_processing_orders.csv
- Shows coil moving out to a processor and finished material coming back.
- `promised_return_date` vs `returned_date` gives processor turnaround performance.
- `finished_tons_returned` = tons sent × yield − rejected tons.
- `rejected_tons`: material the processor damaged or that failed quality checks during processing.
- `status = At processor`: the job was still in process on Nov 30, 2026.

### supplier_invoices.csv
- Each mill bills Michigan Metals after delivery. **The correct invoice** is accepted tons × the PO price, plus freight.
- **Not every invoice is correct.** Matching invoices to POs and receipts is called a *three-way match*, and it's the "invoice and account reconciliations" part of the job description.

### inventory_month_end.csv
- `raw_coil_on_hand_tons`: master coil in Michigan Metals' warehouse that hasn't been processed yet.
- `at_processor_tons`: coil sitting at an outside processor. Michigan Metals still owns it.
- `finished_on_hand_tons`: product ready to ship.
- `open_po_tons`: ordered from mills but not yet received.
- `customer_backlog_tons`: customer orders that are due or overdue and waiting for material.
- `avg_raw_cost_per_ton`: moving-average landed cost of the raw coil.
- `inventory_value_usd`: total value of what's on hand (raw + at processor + finished).

---

## Glossary of steel terms

| Term | Meaning |
|---|---|
| **Flat-rolled steel** | Steel rolled into thin, wide sheets and wound into coils. This is what service centers like Mill Steel sell. |
| **Master coil** | The large coil as it comes from the mill (often 20+ tons, 36–72" wide). |
| **Service center** | A distributor that buys from mills in bulk, stocks inventory, and processes it into the sizes customers need. |
| **Outside processor / toller** | A company that processes steel it doesn't own, for a per-ton fee (the *toll*). |
| **Slitting** | Cutting a wide coil lengthwise into several narrow coils. |
| **Cut-to-length (CTL)** | Uncoiling, flattening and shearing steel into flat sheets of a set length. |
| **Gauge** | Thickness, shown here in inches (0.024" is thin; 0.187" is thick). |
| **Hot Rolled (HR)** | Rolled at high temperature. The cheapest kind, with a rougher surface. Used in structural and ag equipment. |
| **Pickled & Oiled (P&O)** | Hot rolled steel cleaned with acid to remove surface scale, then oiled to prevent rust. |
| **Cold Rolled (CR)** | Hot rolled steel rolled again at room temperature. Smoother, more precise, and more expensive. Used in furniture and appliances. |
| **HSLA** | High-strength low-alloy steel: stronger without being heavier. Common in automotive parts. |
| **Hot-dip galvanized (HDG)** | Steel coated in zinc to resist rust. G90 and G60 indicate the coating weight (G90 is heavier, so more protective). |
| **Galvanneal (GA)** | Galvanized steel that has been heat-treated so it holds paint well. Used in appliances and auto bodies. |
| **Galvalume (GL)** | Steel coated with zinc and aluminum. Common in metal roofing and siding. |
| **Pre-painted (PPGI)** | Galvanized coil painted at the mill. Building products. |
| **Net ton** | 2,000 lb. (The industry also quotes prices per **cwt**, or hundredweight = 100 lb, so $/cwt × 20 = $/ton.) |
| **Yield** | Share of tons that becomes sellable product after processing. |
| **Landed cost** | Purchase price + freight (+ processing): what the steel really costs by the time it's usable. |
| **Lead time** | Time from placing a PO to receiving it. |
| **Months of supply** | Inventory ÷ average monthly sales. Tells you whether you're over- or under-stocked. |
| **Reorder point (ROP)** | The inventory level that triggers a new order: expected demand over the lead time + safety stock. |
| **Safety stock** | Extra inventory held to cover demand spikes and late deliveries. |
| **Three-way match** | Checking that the PO, the receipt, and the invoice agree before paying. |
| **PPI** | Producer Price Index: tracks how prices producers receive change over time. An index of 400 vs 266 means prices are about 50% higher. |

---

## Questions worth investigating

These map to the duties in the job description. The data has real answers to each of them.

1. **Supplier scorecard:** Which mill has the best on-time rate, the lowest rejection rate, and the lowest *landed* cost? Is the cheapest mill really the cheapest?
2. **Processor performance:** How do the three processors compare on turnaround, reject rate, and toll cost? Was there a period when one of them had problems?
3. **Forecast accuracy:** Which customers over-forecast or under-forecast? What did that do to inventory?
4. **Inventory health:** Which products have too many months of supply, and which run short? How much cash is tied up in excess inventory?
5. **Expediting:** Which POs are past due right now, and which customer orders do they put at risk?
6. **Invoice reconciliation:** Which invoices don't match the PO and receipt, and how many dollars are at stake?
7. **Steel price trend:** Prices rose sharply through 2026. What is the cost impact, and how should that affect purchasing (for example, buying ahead vs. waiting)?
8. **Recommendations:** Turn your findings into 2–3 recommendations with an estimated dollar impact.
