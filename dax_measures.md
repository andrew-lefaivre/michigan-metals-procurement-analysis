# DAX Measures and Calculated Columns

All formulas in the Michigan Metals Procurement Analysis model, organized by report page. Measures live in the `_Measures` table unless noted.

**Model:** star schema with 4 dimension tables (Products, Customers, Suppliers, Calendar) and 7 fact tables (Purchase Orders, Processing Orders, Sales Orders, Forecasts, Inventory, Supplier Invoices, Steel Price Index). All relationships are many-to-one with single-direction filtering.

## Contents
- [Calendar table](#calendar-table)
- [Supplier Scorecard](#supplier-scorecard)
- [Processor Scorecard](#processor-scorecard)
- [Forecast & Inventory](#forecast--inventory)
- [Expediting & Invoices](#expediting--invoices)
- [Executive Summary & Total Impact](#executive-summary--total-impact)

## Calendar table

### Calendar (calculated table)

Calculated table that every date relationship points to; marked as the model's date table.

```dax
Calendar = CALENDAR(DATE(2024,11,1), DATE(2027,3,31))
```

### Month

*Calculated column · Calendar · Format: Text*

Month label (mm/yyyy), sorted by MonthSort.

```dax
Month =
FORMAT('Calendar'[Date], "mm/yyyy")
```

### MonthSort

*Calculated column · Calendar · Format: Whole number*

YYYYMM number so months sort in calendar order across years.

```dax
MonthSort =
YEAR('Calendar'[Date]) * 100 + MONTH('Calendar'[Date])
```

### Year

*Calculated column · Calendar · Format: Whole number*

Calendar year.

```dax
Year =
YEAR('Calendar'[Date])
```

### Quarter

*Calculated column · Calendar · Format: Text*

Quarter label (e.g. 2025 Q3), sorted by QuarterSort.

```dax
Quarter =
YEAR('Calendar'[Date]) & " Q" & QUARTER('Calendar'[Date])
```

### QuarterSort

*Calculated column · Calendar · Format: Whole number*

YYYYQ number so quarters sort in order.

```dax
QuarterSort =
YEAR('Calendar'[Date]) * 10 + QUARTER('Calendar'[Date])
```

### MonthName

*Calculated column · Calendar · Format: Text*

Short month name (Jan, Feb...) for the Year > Month axis.

```dax
MonthName =
FORMAT('Calendar'[Date], "mmm")
```

### MonthNum

*Calculated column · Calendar · Format: Whole number*

Month number used to sort MonthName.

```dax
MonthNum =
MONTH('Calendar'[Date])
```

## Supplier Scorecard

Steel mill performance: delivery, quality and cost.

### Total Ordered Tons

*Measure · Format: Whole number, thousands separator*

Total tons ordered from mills.

```dax
Total Ordered Tons =
SUM('Purchase Orders'[ordered_tons])
```

### Received PO Count

*Measure · Format: Whole number*

Distinct POs that have been received (status = Closed).

```dax
Received PO Count =
CALCULATE(DISTINCTCOUNT('Purchase Orders'[po_number]),'Purchase Orders'[status]="Closed")
```

### Supplier On-Time Delivery %

*Measure · Format: Percentage, 2 decimals*

Share of received POs that arrived on or before the promised date. Open POs are excluded so a blank received date can't count as on time.

```dax
Supplier On-Time Delivery % =
VAR OnTimePOs =
    CALCULATE(
        DISTINCTCOUNT('Purchase Orders'[po_number]),
        FILTER(
            'Purchase Orders',
            'Purchase Orders'[status] = "Closed"
                && 'Purchase Orders'[received_date] <= 'Purchase Orders'[promised_date]
        )
    )
RETURN
    DIVIDE(OnTimePOs, [Received PO Count])
```

### Avg Days Late

*Measure · Format: Decimal, 1 place*

Average days between promised and received date for received POs; early deliveries count as negative.

```dax
Avg Days Late =
AVERAGEX(
    FILTER('Purchase Orders', 'Purchase Orders'[status]="Closed"),
INT('Purchase Orders'[received_date]-'Purchase Orders'[promised_date])
)
```

### Rejection Rate %

*Measure · Format: Percentage, 2 decimals*

Rejected tons as a share of received tons.

```dax
Rejection Rate % =
DIVIDE(
    SUM('Purchase Orders'[rejected_tons]), SUM('Purchase Orders'[received_tons])
)
```

### Avg Mill Price per Ton

*Measure · Format: Currency, 2 decimals*

Tonnage-weighted average mill price (total dollars / total tons), so large POs count proportionally.

```dax
Avg Mill Price per Ton =
DIVIDE(
    SUMX('Purchase Orders', 'Purchase Orders'[price_per_ton] * 'Purchase Orders'[ordered_tons]),
    [Total Ordered Tons]
)
```

### Avg Landed Cost per Ton

*Measure · Format: Currency, 2 decimals*

Tonnage-weighted average of mill price plus inbound freight.

```dax
Avg Landed Cost per Ton =
DIVIDE(
    SUMX(
        'Purchase Orders',
        ('Purchase Orders'[price_per_ton] + 'Purchase Orders'[freight_per_ton])
            * 'Purchase Orders'[ordered_tons]
    ),
    [Total Ordered Tons]
)
```

### Total Landed Spend

*Measure · Format: Currency, 0 decimals*

Total dollars spent with mills, including freight.

```dax
Total Landed Spend =
SUMX('Purchase Orders',('Purchase Orders'[price_per_ton] + 'Purchase Orders'[freight_per_ton]) * 'Purchase Orders'[ordered_tons])
```

## Processor Scorecard

Outside processor (toller) performance on slitting and cut-to-length.

### Total Tons Sent

*Measure · Format: Whole number, thousands separator*

Total tons shipped to outside processors.

```dax
Total Tons Sent =
SUM('Processing Orders'[tons_sent])
```

### Completed Jobs

*Measure · Format: Whole number*

Distinct processing jobs that have been returned.

```dax
Completed Jobs =
CALCULATE(DISTINCTCOUNT('Processing Orders'[op_number]),'Processing Orders'[status]="Complete")
```

### On-Time Return %

*Measure · Format: Percentage, 1 decimal*

Share of completed jobs returned on or before the promised return date.

```dax
On-Time Return % =
VAR OnTimeOPs = 
    CALCULATE(
        DISTINCTCOUNT('Processing Orders'[op_number]),
        FILTER(
            'Processing Orders',
            'Processing Orders'[status] = "Complete"
                && 'Processing Orders'[returned_date] <= 'Processing Orders'[promised_return_date]
        )
    )
RETURN
    DIVIDE(OnTimeOPs, [Completed Jobs])
```

### Avg Days Late (Return)

*Measure · Format: Decimal, 1 place*

Average days between promised and actual return for completed jobs.

```dax
Avg Days Late (Return) =
AVERAGEX(
    FILTER('Processing Orders','Processing Orders'[status]="Complete"),
    INT('Processing Orders'[returned_date]-'Processing Orders'[promised_return_date])
)
```

### Avg Turnaround Days

*Measure · Format: Decimal, 1 place*

Average days from shipping coil to the processor to getting it back.

```dax
Avg Turnaround Days =
AVERAGEX(
    FILTER('Processing Orders','Processing Orders'[status]="Complete"),
    INT('Processing Orders'[returned_date]-'Processing Orders'[ship_to_processor_date])
)
```

### Processing Yield %

*Measure · Format: Percentage, 2 decimals*

Finished tons returned / tons sent, for completed jobs only (both halves of the ratio cover the same jobs).

```dax
Processing Yield % =
DIVIDE(
    SUM('Processing Orders'[finished_tons_returned]),
    CALCULATE(
        SUM('Processing Orders'[tons_sent]),
        'Processing Orders'[status] = "Complete"
    )
)
```

### Processor Reject Rate %

*Measure · Format: Percentage, 2 decimals*

Tons rejected during processing / tons sent, completed jobs only.

```dax
Processor Reject Rate % =
DIVIDE(
    CALCULATE(
    SUM('Processing Orders'[rejected_tons]),
    'Processing Orders'[status] = "Complete"),
    CALCULATE(
        SUM('Processing Orders'[tons_sent]),
        'Processing Orders'[status] = "Complete")
)
```

### Avg Toll Rate per Ton

*Measure · Format: Currency, 2 decimals*

Tonnage-weighted average processing fee.

```dax
Avg Toll Rate per Ton =
DIVIDE(
    SUMX('Processing Orders', 'Processing Orders'[toll_rate_per_ton] * 'Processing Orders'[tons_sent]),
    [Total Tons Sent])
```

### Total Toll Spend

*Measure · Format: Currency, 0 decimals*

Total processing fees paid.

```dax
Total Toll Spend =
SUMX('Processing Orders','Processing Orders'[toll_rate_per_ton] * 'Processing Orders'[tons_sent])
```

### Cost per Good Ton

*Measure · Format: Currency, 2 decimals*

Toll spend on completed jobs / finished tons returned. Captures the true cost of a cheap processor that scraps more steel.

```dax
Cost per Good Ton =
DIVIDE(
    CALCULATE([Total Toll Spend],'Processing Orders'[status] = "Complete"),
    SUM('Processing Orders'[finished_tons_returned])
)
```

## Forecast & Inventory

Customer forecast accuracy and inventory health.

### Forecast Tons

*Measure · Format: Whole number, thousands separator*

Customer forecasts made one month ahead, summed only for months that have actual sales, so future months don't inflate the total.

```dax
Forecast Tons =
SUMX(
    VALUES('Calendar'[MonthSort]),
    IF(
        ISBLANK([Actual Ordered Tons]),
        BLANK(),
        CALCULATE(SUM(Forecasts[forecast_tons]), Forecasts[horizon_months] = 1)
    )
)
```

### Actual Ordered Tons

*Measure · Format: Whole number, thousands separator*

Total tons customers actually ordered.

```dax
Actual Ordered Tons =
SUM('Sales Orders'[tons])
```

### Forecast Bias %

*Measure · Format: Percentage, 1 decimal*

(Forecast - Actual) / Actual. Positive = customer over-forecast.

```dax
Forecast Bias % =
DIVIDE([Forecast Tons] - [Actual Ordered Tons], [Actual Ordered Tons])
```

### Inventory On Hand (Tons)

*Measure · Format: Whole number, thousands separator*

Raw coil + coil at processors + finished tons, at the latest month-end in the selected period. Inventory is a snapshot, so months are never added together.

```dax
Inventory On Hand (Tons) =
VAR LastMonth = MAX(Inventory[month_end])
RETURN
    CALCULATE(
        SUMX(
            Inventory,
            Inventory[raw_coil_on_hand_tons]
            + Inventory[at_processor_tons]
            + Inventory[finished_on_hand_tons]
        ),
        Inventory[month_end] = LastMonth
    )
```

### Inventory Value

*Measure · Format: Currency, 0 decimals*

Inventory value at the latest month-end in the selected period.

```dax
Inventory Value =
VAR LastMonth = MAX(Inventory[month_end])
RETURN
    CALCULATE(
        SUM(Inventory[inventory_value_usd]),
        Inventory[month_end] = LastMonth)
```

### Avg Monthly Sales (Tons)

*Measure · Format: Whole number, thousands separator*

Average monthly ordered tons over the 3 months ending at the latest inventory month-end.

```dax
Avg Monthly Sales (Tons) =
VAR LastMonth = MAX(Inventory[month_end])
RETURN
    DIVIDE(
        CALCULATE([Actual Ordered Tons],
        DATESINPERIOD('Calendar'[Date], LastMonth, -3, MONTH)
        ),
        3
    )
```

### Months of Supply

*Measure · Format: Decimal, 1 place*

Inventory on hand / average monthly sales.

```dax
Months of Supply =
DIVIDE([Inventory On Hand (Tons)], [Avg Monthly Sales (Tons)])
```

## Expediting & Invoices

Open and past-due purchase orders, and a three-way match of mill invoices against POs and receipts.

### Open PO Tons

*Measure · Format: Whole number, thousands separator*

Tons ordered from mills but not yet received.

```dax
Open PO Tons =
CALCULATE(
    SUM('Purchase Orders'[ordered_tons]),
    'Purchase Orders'[status] <> "Closed"
)
```

### Past-Due PO Count

*Measure · Format: Whole number*

Open POs past their promised date.

```dax
Past-Due PO Count =
CALCULATE(
    DISTINCTCOUNT('Purchase Orders'[po_number]),
    'Purchase Orders'[status] = "Open - past due"
)
```

### Open Customer Order Tons

*Measure · Format: Whole number, thousands separator*

Customer order tons not yet shipped.

```dax
Open Customer Order Tons =
CALCULATE(
    SUM('Sales Orders'[tons]),
    'Sales Orders'[status] = "Open"
)
```

### Days Past Due

*Calculated column · Purchase Orders · Format: Whole number*

Days past the promised date for past-due POs, measured from the data snapshot date (Nov 30, 2026) rather than TODAY() so the value doesn't drift.

```dax
Days Past Due =
IF(
    'Purchase Orders'[status] = "Open - past due",
    INT(DATE(2026, 11, 30) - 'Purchase Orders'[promised_date])
)
```

### PO Price

*Calculated column · Supplier Invoices · Format: Currency, 2 decimals*

The agreed price per ton from the PO, pulled with RELATED.

```dax
PO Price =
RELATED('Purchase Orders'[price_per_ton])
```

### Accepted Tons

*Calculated column · Supplier Invoices · Format: Decimal, 1 place*

Tons actually accepted after inspection, from the PO.

```dax
Accepted Tons =
RELATED('Purchase Orders'[accepted_tons])
```

### Expected Amount

*Calculated column · Supplier Invoices · Format: Currency, 2 decimals*

What the invoice should total: accepted tons x (PO price + PO freight), rounded to the cent.

```dax
Expected Amount =
ROUND(
    'Supplier Invoices'[Accepted Tons]
        * ('Supplier Invoices'[PO Price] + RELATED('Purchase Orders'[freight_per_ton])),
    2
)
```

### Issue Type

*Calculated column · Supplier Invoices · Format: Text*

Classifies each invoice as Duplicate, Price mismatch, Quantity mismatch or OK. Duplicates are checked first because they copy a valid invoice exactly.

```dax
Issue Type =
VAR FirstInvoiceDate =
    CALCULATE(
        MIN('Supplier Invoices'[invoice_date]),
        ALLEXCEPT('Supplier Invoices', 'Supplier Invoices'[po_number])
    )
RETURN
    SWITCH(
        TRUE(),
        'Supplier Invoices'[invoice_date] > FirstInvoiceDate, "Duplicate",
        'Supplier Invoices'[invoiced_price_per_ton] <> 'Supplier Invoices'[PO Price], "Price mismatch",
        ABS('Supplier Invoices'[invoiced_tons] - 'Supplier Invoices'[Accepted Tons]) > 0.05, "Quantity mismatch",
        "OK"
    )
```

### Variance $

*Calculated column · Supplier Invoices · Format: Currency, 2 decimals*

Billed minus expected; a duplicate's full total counts as variance because paying it means paying twice.

```dax
Variance $ =
IF(
    'Supplier Invoices'[Issue Type] = "Duplicate",
    'Supplier Invoices'[invoice_total],
    'Supplier Invoices'[invoice_total] - 'Supplier Invoices'[Expected Amount]
)
```

### Invoices with Issues

*Measure · Format: Whole number*

Invoices whose Issue Type is not OK.

```dax
Invoices with Issues =
CALCULATE(
    COUNTROWS('Supplier Invoices'),
    'Supplier Invoices'[Issue Type] <> "OK"
)
```

### Overbilled $

*Measure · Format: Currency, 0 decimals*

Total positive variance: the amount to recover (or avoid paying).

```dax
Overbilled $ =
CALCULATE(
    SUM('Supplier Invoices'[Variance $]),
    'Supplier Invoices'[Variance $] > 0
)
```

### Invoice Match Rate %

*Measure · Format: Percentage, 1 decimal*

Share of invoices that passed the three-way match.

```dax
Invoice Match Rate % =
DIVIDE(
    CALCULATE(COUNTROWS('Supplier Invoices'), 'Supplier Invoices'[Issue Type] = "OK"),
    COUNTROWS('Supplier Invoices')
)
```

### Overbilled % of Total

*Measure · Format: Percentage, 2 decimals*

Each issue type's share of total overbilling; blank on the total row (ISINSCOPE).

```dax
Overbilled % of Total =
IF(
    ISINSCOPE('Supplier Invoices'[Issue Type]),
    DIVIDE(
        [Overbilled $],
        CALCULATE([Overbilled $], ALL('Supplier Invoices'[Issue Type]))
    )
)
```

## Executive Summary & Total Impact

Headline KPIs and the dollar impact of the recommendations.

### Customer On-Time Shipping %

*Measure · Format: Percentage, 1 decimal*

Share of shipped customer orders that left on or before the requested ship date.

```dax
Customer On-Time Shipping % =
VAR OnTimeOrders =
    CALCULATE(
        DISTINCTCOUNT('Sales Orders'[sales_order]),
        FILTER(
            'Sales Orders',
            'Sales Orders'[status] = "Shipped"
                && 'Sales Orders'[ship_date] <= 'Sales Orders'[requested_ship_date]
        )
    )
VAR ShippedOrders =
    CALCULATE(
        DISTINCTCOUNT('Sales Orders'[sales_order]),
        'Sales Orders'[status] = "Shipped"
    )
RETURN
    DIVIDE(OnTimeOrders, ShippedOrders)
```

### Cold Rolled Savings (Move to Wabash)

*Measure · Format: Currency, 0 decimals*

Magnolia's Cold Rolled tons x the landed-cost gap vs. Wabash.

```dax
Cold Rolled Savings (Move to Wabash) =
VAR MagnoliaTons =
    CALCULATE(
        [Total Ordered Tons],
        Products[family_name] = "Cold Rolled",
        Suppliers[supplier_name] = "Magnolia Steel Works"
    )
VAR MagnoliaCost =
    CALCULATE(
        [Avg Landed Cost per Ton],
        Products[family_name] = "Cold Rolled",
        Suppliers[supplier_name] = "Magnolia Steel Works"
    )
VAR WabashCost =
    CALCULATE(
        [Avg Landed Cost per Ton],
        Products[family_name] = "Cold Rolled",
        Suppliers[supplier_name] = "Wabash Flat Rolled"
    )
RETURN
    MagnoliaTons * (MagnoliaCost - WabashCost)
```

### Excess MM-105 Inventory Value

*Measure · Format: Currency, 0 decimals*

Value of MM-105 inventory above a 1-month supply target (TargetMonths is a variable so the assumption is visible).

```dax
Excess MM-105 Inventory Value =
VAR OnHand = CALCULATE([Inventory On Hand (Tons)], Products[product_id] = "MM-105")
VAR MonthlySales = CALCULATE([Avg Monthly Sales (Tons)], Products[product_id] = "MM-105")
VAR InvValue = CALCULATE([Inventory Value], Products[product_id] = "MM-105")
VAR TargetMonths = 1
VAR ExcessTons = MAX(OnHand - MonthlySales * TargetMonths, 0)
RETURN
    DIVIDE(InvValue, OnHand) * ExcessTons
```

### Total Savings Identified

*Measure · Format: Currency, 0 decimals*

Overbilling recoverable + Cold Rolled savings + excess inventory cash freed.

```dax
Total Savings Identified =
[Overbilled $]
    + [Cold Rolled Savings (Move to Wabash)]
    + [Excess MM-105 Inventory Value]
```
