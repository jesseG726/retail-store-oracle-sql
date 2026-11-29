# Retail Store Database — Oracle SQL

## Overview

A retail store database built with Oracle SQL and PL/SQL to manage customers, employees, products, categories, orders, and order items.
An inventory audit trigger records stock changes in the `inventory_audit` table.

## Files

| File | Purpose |
| --- | --- |
| `01_schema.sql` | Creates seven tables, including `inventory_audit`, and defines keys and constraints. |
| `02_sample_data.sql` | Inserts sample data and includes commented constraint tests. |
| `03_analysis_queries.sql` | Contains 17 analysis queries, two PL/SQL procedures, and one inventory audit trigger. |
| `ERD.png` | Shows the seven tables and their foreign-key relationships. |

## How to Run

1. In an empty Oracle schema, use **Run Script** in Oracle SQL Developer to run `01_schema.sql`, then `02_sample_data.sql`.
2. Open `03_analysis_queries.sql` and use **Run Statement** to run examples 1–19 individually. For examples 18 and 19, run each procedure definition and its demo block separately. Enable **DBMS Output** for your connection to see the demo messages.
3. Select example 20 and use **Run Script** to create and test the inventory audit trigger.

## PL/SQL Examples

- **Product stock lookup** returns the product name and stock quantity through `OUT` parameters.
- **Discounted price** takes a product ID and discount percentage and returns the calculated price.
- **Inventory audit trigger** records the product ID, previous quantity, new quantity, and timestamp when stock changes. The demo adds five units to an existing product, displays the audit entry, then rolls back both the stock update and the audit entry.

## Skills Demonstrated

- Relational database design, primary and foreign keys, and data constraints
- Filtering, sorting, aggregation, and `HAVING`
- Inner and left joins, subqueries, and `CASE` expressions
- Date formatting and ranking with `DENSE_RANK()`
- PL/SQL procedures with input and output parameters
- Row-level triggers using `:OLD` and `:NEW`

## Example Findings

- Camping Chair is the only product that has never appeared in an order.
- The sample data contains 20 orders, all placed in September 2026.

## Limitations

Product prices represent current prices. Historical sale prices are not stored separately in `order_items`.

## Database Diagram

![Retail store database ERD including the inventory audit table](ERD.png)
