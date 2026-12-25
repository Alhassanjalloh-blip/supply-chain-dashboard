# DAX measures and calculated objects

All measures live in the `_Measures` table. Column names match the data model (for example `Inventory[inventory date]` is the date column).

## Date table

```
Date =
ADDCOLUMNS(
    CALENDAR(DATE(2024,10,1), DATE(2026,2,12)),
    "Year", YEAR([Date]),
    "Month No", YEAR([Date]) * 100 + MONTH([Date]),
    "Month", FORMAT([Date], "MMM yyyy")
)
```

Marked as the date table, with `Month` sorted by `Month No`.

## Status column (Power Query, Add Column > Custom Column)

```
if [Current_Stock] < [Min_Required] then "Below Minimum"
else if [Current_Stock] > [Max_Capacity] then "Overstock"
else "Healthy"
```

## Stock measures

```
Stock on Hand = SUM(Inventory[Current_Stock])
```
```
Total Stock Value = SUMX(Inventory, Inventory[Current_Stock] * Inventory[Unit_Cost])
```
```
Days of Supply = DIVIDE(SUM(Inventory[Current_Stock]), SUM(Inventory[Avg_Usage_Per_Day]))
```
```
Avg Restock Lead Time = AVERAGE(Inventory[Restock_Lead_Time])
```

## Risk measures

```
Items Below Minimum =
CALCULATE(COUNTROWS(Inventory), FILTER(Inventory, Inventory[Current_Stock] < Inventory[Min_Required])) + 0
```
```
Items Overstocked =
CALCULATE(COUNTROWS(Inventory), FILTER(Inventory, Inventory[Current_Stock] > Inventory[Max_Capacity])) + 0
```
```
Stockout Risk % = DIVIDE([Items Below Minimum], COUNTROWS(Inventory))
```
```
Overstock % = DIVIDE([Items Overstocked], COUNTROWS(Inventory))
```
```
Shortfall Units =
SUMX(Inventory, MAX(Inventory[Min_Required] - Inventory[Current_Stock], 0))
```
```
Excess Units =
SUMX(Inventory, MAX(Inventory[Current_Stock] - Inventory[Max_Capacity], 0))
```
```
Items Under Lead Time =
CALCULATE(
    COUNTROWS(Inventory),
    FILTER(
        Inventory,
        DIVIDE(Inventory[Current_Stock], Inventory[Avg_Usage_Per_Day]) < Inventory[Restock_Lead_Time]
    )
)
```
```
At Risk % = DIVIDE([Items Under Lead Time], COUNTROWS(Inventory))
```

## Vendor measures

```
Vendor Count = DISTINCTCOUNT(Vendors[Vendor_ID])
```
```
Vendor Listed Lead Time = AVERAGE(Vendors[Vendor_Avg_Lead_Time])
```
```
Lead Time Gap = [Avg Restock Lead Time] - [Vendor Listed Lead Time]
```

`Lead Time Gap` is only meaningful when split by vendor.
