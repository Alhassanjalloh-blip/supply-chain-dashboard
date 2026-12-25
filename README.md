# Hospital Supply Chain & Inventory Dashboard (Power BI)

An interactive three-page Power BI dashboard that monitors hospital inventory levels, flags stockout and overstock risk, and compares vendor performance.

![Overview page](images/overview.png)

## Business problem

Hospitals need critical supplies (ventilators, masks, IV drips, gloves, X-ray equipment) on hand when patients need them, without tying up cash in excess stock. This dashboard helps a supply chain manager answer:

- Which items are below their minimum required level, and how urgent is it?
- Which items are overstocked relative to capacity?
- Is stock likely to run out before a restock order arrives?
- How do vendors compare on lead time and stock risk?

## Dataset

- **Source:** [Hospital Supply Chain dataset on Kaggle](https://www.kaggle.com/datasets/vanpatangan/hospital-supply-chain) by vanpatangan. Check the licence on the dataset page before reusing the data.
- **Files used:** `inventory_data.csv` (500 daily inventory records, Oct 2024 to Feb 2026, 10 item IDs, 5 item names) and `vendor_data.csv` (3 vendors).
- **Not used:** `patient_data.csv`, `staff_data.csv` and `financial_data.csv`, which are outside the scope of this inventory analysis.
- The data appears to be synthetic, so the findings illustrate the method rather than real hospital performance.

## Data preparation (Power Query)

- Converted the date column to a date type and set numeric types for stock, cost, usage and lead-time columns.
- Checked for nulls and duplicates (none found in the 500 inventory rows).
- Renamed `Avg_Lead_Time (days)` to `Vendor_Avg_Lead_Time`, because spaces and brackets cause trouble in DAX.
- Added a `status` column: **Below Minimum** (stock below `Min_Required`), **Overstock** (stock above `Max_Capacity`) or **Healthy**.

## Data model

A star schema: `Inventory` (fact table) related to a `Date` table and a `Vendors` table. Both relationships are one-to-many with single-direction filtering. A separate `_Measures` table holds the DAX measures.

![Data model](images/data-model.png)

## KPIs and measures

| KPI | Definition |
|---|---|
| Stock on Hand | Sum of `Current_Stock` |
| Total Stock Value | Sum of `Current_Stock` × `Unit_Cost` |
| Items Below Minimum | Records where `Current_Stock` < `Min_Required` |
| Stockout Risk % | Items below minimum ÷ total records |
| Overstock % | Records where `Current_Stock` > `Max_Capacity` ÷ total records |
| Days of Supply | Total `Current_Stock` ÷ total `Avg_Usage_Per_Day` |
| Items Under Lead Time | Records where days of supply is less than `Restock_Lead_Time` |
| At Risk % | Items under lead time ÷ total records |
| Shortfall Units | Units needed to bring below-minimum records up to `Min_Required` |
| Excess Units | Units above `Max_Capacity` |
| Avg Restock Lead Time | Average of `Restock_Lead_Time` |
| Vendor Listed Lead Time | Average of the lead time stated in the vendor file |

All DAX is in [`docs/dax-measures.md`](docs/dax-measures.md).

## Dashboard pages

1. **Overview:** headline KPIs, items below minimum by month, status by item type, stock value by item and by item type.
2. **Risk:** items under lead time, shortfall and excess units, days of supply vs. restock lead time, and a record-level table colour-coded by status.
3. **Vendors:** listed vs. observed lead time, item status by vendor, and a vendor summary table.

![Risk page](images/risk.png)
![Vendors page](images/vendors.png)

## Key insights

- **Overstock is a bigger problem than stockouts.** 43 of 500 records (8.6%) are below their minimum stock, while 186 (37.2%) are above maximum capacity. Excess units (256K) are more than 20 times the shortfall (12K).
- **Stock may run out before a restock arrives.** Average stock covers 9.4 days of usage, but the average restock lead time is 15.1 days. 299 records (59.8%) have less days of supply than their lead time, even where stock looks acceptable.
- **Every item is in the risk zone.** For all five items the days of supply (about 9 to 10) is below the average lead time (about 14 to 16).
- **IV Drip and Ventilator are the most frequent shortfalls**, with 11 records below minimum each, followed by Surgical Mask (9). Gloves and X-ray Machine have 6 each.
- **Consumables fall below minimum more often than equipment** (about 10% vs. 7% of records).
- **Shortfalls occur most months, with no clear trend.** The monthly count peaks at 6 in November 2025. February 2026 shows 0, but the data only covers 12 days of that month.
- **Vendors look alike in practice.** Observed restock lead times are about 15 days for all three vendors, even though the vendor file lists 5 days (MedSupplies), 30 days (EquipMed) and 15 days (HealthTools). Stock risk is similar across vendors (58% to 63% of records at risk). MedSupplies supplies the most stock value (4.83bn of 12.87bn).

## Recommendations

- Raise reorder points for items where days of supply is below the restock lead time, starting with IV Drip and Ventilator.
- Review maximum capacity and ordering quantities for frequently overstocked items to free up cash.
- Check why observed lead times differ from the lead times in the vendor agreements, particularly for MedSupplies and EquipMed.

## Limitations

- The data looks synthetic, and each record is a different item on a different date, so it isn't a continuous stock history for one item. Month-by-month trends should be read as counts, not as movement in stock levels.
- The vendor file's `Item_Supplied` column doesn't match the items in the inventory file, so vendor comparisons are based on `Vendor_ID` only.
- Days of supply is calculated from the average daily usage given in each record.

## How to open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Open `SupplyChainDashboard.pbix`.
3. If prompted, point the data source to the CSV files in the `data/` folder (Home > Transform data > Data source settings).

A PDF export is included as `SupplyChainDashboard.pdf` for viewing without Power BI.

## Repository structure

```
├── data/
│   ├── inventory_data.csv
│   └── vendor_data.csv
├── images/
│   ├── overview.png
│   ├── risk.png
│   ├── vendors.png
│   └── data-model.png
├── docs/
│   └── dax-measures.md
├── SupplyChainDashboard.pbix
├── SupplyChainDashboard.pdf
└── README.md
```

## Tools

Power BI Desktop, Power Query, DAX.
