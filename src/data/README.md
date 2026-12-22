# Data

Global Superstore orders, 2011–2014, used for learning purposes. There are 3 CSV files: one fact table and two lookup tables. Each is loaded into Power BI through Power Query with the **Text/CSV** connector (Get Data → Text/CSV).

| File | Type | Rows | One row is | Key |
|---|---|---|---|---|
| `Orders.csv` | Fact | 51,281 | An order line (one product in one order), 01/2011 – 12/2014 | none (an order has several lines; `Order ID` + `Product ID` repeats on 29 lines) |
| `Return.csv` | Lookup | 1,172 | A returned order | `Order ID` |
| `People.csv` | Lookup | 13 | A sales rep and the region they cover | `Region` |

The files link through `Orders[Order ID]` → `Return[Order ID]` and `Orders[Region]` → `People[Region]`.

## Orders (fact)

One row per order line. 25,035 orders, 1,590 customers, 147 countries.

| Column | Type | Role | Description | Values / notes |
|---|---|---|---|---|
| `Order ID` | Text | Key | Order ID; one order has several lines | e.g. MX-2013-168137 |
| `Order Date` | Date | Date | Date of the order | 2011-01-01 – 2014-12-31 |
| `Ship Date` | Date | Date | Date the order was shipped | 2011-01-03 – 2015-01-07 |
| `Ship Mode` | Text | Category | Shipping class | Standard Class, Second Class, First Class, Same Day |
| `Customer ID` | Text | Attribute | Customer ID | 1,590 IDs for 795 names: **one name can have several IDs**, so count customers by ID, not by name |
| `Customer Name` | Text | Attribute | Customer name | |
| `Segment` | Text | Category | Customer type | Consumer, Corporate, Home Office |
| `City`, `State`, `Country` | Text | Attribute | Where the order was shipped | 147 countries |
| `Postal Code` | Text | Attribute | Postcode | Only filled for the US; empty on 41,288 rows |
| `Market` | Text | Category | Market | APAC, EU, US, LATAM, EMEA, Africa, Canada |
| `Region` | Text | → `People[Region]` | Sales region | 13 regions, e.g. Central, North Asia, EMEA |
| `Product ID` | Text | Attribute | Product ID | 10,292 IDs |
| `Category` | Text | Category | Product category | Office Supplies, Technology, Furniture |
| `Sub-Category` | Text | Category | Product sub-category | 17, e.g. Phones, Copiers, Tables |
| `Product Name` | Text | Attribute | Product name | 3,788 names |
| `Sales` | Decimal | Measure | Sales amount (USD) | 0.44 – 22,638.48 |
| `Quantity` | Integer | Measure | Units sold | 1 – 14 |
| `Profit` | Decimal | Measure | Profit (USD). **Negative = loss** | -6,599.98 – 8,399.98 |
| `Is_Returned` | Integer | Flag | 1 if the order is in `Return.csv` | 1 on 3,050 lines (1,172 orders). Added during cleaning |
| `Ship Days` | Integer | Measure | Days between order and ship date | 0 – 7. Added during cleaning |

## Return

One row per returned order. All rows have `Returned` = True.

| Column | Type | Role | Description |
|---|---|---|---|
| `Returned` | Boolean | Flag | Always True |
| `Order ID` | Text | → `Orders[Order ID]` | The returned order |

Returns are only recorded for some markets: **EMEA, Africa and Canada have no returns at all**, which most likely means missing data.

## People

One row per sales rep. Each of the 13 regions has exactly one rep.

| Column | Type | Role | Description | Values / notes |
|---|---|---|---|---|
| `Person` | Text | Attribute | Sales rep name | e.g. Anna Andreadi |
| `Region` | Text | Key | Region the rep covers | **`AMEA` here is `EMEA` in Orders**: fixed in Power Query so the EMEA rep (Larry Hughes) matches |
