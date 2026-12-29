# DAX Basics — Week 3 Day 2

Assumptions: the model contains a `Sales` table with `Sales[SalesAmount]`, `Sales[CostAmount]`, `Sales[Product]`, and `Sales[Date]`, plus a marked Date table named `'Date'` with `'Date'[Date]`.

## 1. Total Sales and `CALCULATE()` with a filter

```DAX
Total Sales =
SUM ( Sales[SalesAmount] )

Online Sales =
CALCULATE (
    [Total Sales],
    Sales[Channel] = "Online"
)
```

`[Total Sales]` is evaluated after `CALCULATE()` changes the filter context to include only rows where `Sales[Channel]` is `Online`. Other report filters, such as year or product, continue to apply.

## 2. Year-to-date sales with `DATESYTD()`

```DAX
Sales YTD =
CALCULATE (
    [Total Sales],
    DATESYTD ( 'Date'[Date] )
)
```

`DATESYTD()` returns the dates from the beginning of the current year through the last date in the current filter context. The Date table should be related to `Sales[Date]` and marked as a date table for reliable time-intelligence results.

## 3. Running total using `EARLIER()`

```DAX
Sales Running Total =
CALCULATE (
    SUM ( Sales[SalesAmount] ),
    FILTER (
        ALL ( Sales[Date] ),
        Sales[Date] <= EARLIER ( Sales[Date] )
    )
)
```

This calculated column compares each row's date with all sales dates. `EARLIER()` retrieves the current row's date while `FILTER()` scans the expanded set of dates, so the column stores the cumulative sales value through that row's date. For a modern model, a measure using `VAR` and `ALLSELECTED()` is usually more flexible, but this example demonstrates the requested `EARLIER()` pattern.

## 4. Profit margin percentage calculated column

```DAX
Profit Margin % =
DIVIDE (
    Sales[SalesAmount] - Sales[CostAmount],
    Sales[SalesAmount],
    0
)
```

This calculated column computes profit margin for each sales row as `(sales − cost) ÷ sales`. `DIVIDE()` safely returns `0` when sales are zero instead of raising a division-by-zero error. Format the column as a percentage.

## 5. Context transition: row context to filter context

```DAX
Customer Sales From Row =
CALCULATE (
    [Total Sales]
)
```

When this expression is used inside a calculated column or an iterator that already has row context, `CALCULATE()` performs context transition. It converts the current row's column values into filters, allowing the measure `[Total Sales]` to be evaluated for that current row. A measure normally starts in filter context supplied by the visual; a calculated column normally evaluates one row at a time in row context.

## Measure versus calculated column

- A **measure** is calculated when a visual or query asks for it. Its result changes with slicers, filters, rows, and columns in the report.
- A **calculated column** is calculated for every row when the model is refreshed and its values are stored in the model. It is useful for row-level attributes such as `Profit Margin %`, but it does not dynamically recalculate for each visual interaction.

Example measure:

```DAX
Average Sales =
AVERAGE ( Sales[SalesAmount] )
```

Example calculated column:

```DAX
Profit =
Sales[SalesAmount] - Sales[CostAmount]
```

