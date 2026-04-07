# Home Depot Product Analytics

End-to-end analytics project on 3,598 Home Depot products 
using SQL, Python, and Tableau.

## Tools
- SQL (SQLite + DBeaver) — data exploration and transformation
- Python (Pandas + Scikit-learn) — analysis and modeling
- Tableau — interactive dashboard

## Key Findings
- $100–$250 is the largest price bucket at 23% of the catalog
- BEHR dominates with 431 products across 2 paint lines
- MMI Door has the highest average price at $2,004 per product
- 180 products listed as Unbranded — data quality opportunity

## Structure
- `sql/` — exploration and transformation queries
- `notebooks/` — Python analysis
- `dashboard/` — Tableau workbook
- `data/` — cleaned dataset

## Pipeline
Raw CSV → Power Query (cleaning) → SQLite → Python → Tableau
