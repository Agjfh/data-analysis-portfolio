# Online Retail Sales Analysis & KPI Dashboard — Practice Project

> **Label: Practice project** — public dataset, no client. Built as a self-directed learning project with AI-assisted coding.

**Business question:** Where does a small online shop's revenue come from — which months, products, countries and customers — and what should the owner do next?

![Dashboard](out/dashboard.png)

## Results (from the notebook)
| KPI | Value |
|---|---|
| Period | 01 Dec 2010 – 09 Dec 2011 |
| Revenue (after cleaning) | £9,710,101 |
| Orders / customers | 19,533 / 4,321 |
| Average order value | £497 |
| Peak month | November 2011 (£1,428,157) |
| UK share of revenue | 85% |

**Key insights**
* Sep–Nov 2011 brought 41% of Jan–Nov 2011 revenue → plan stock and marketing early.
* 848 of 3,907 products (22%) generate 80 % of revenue.
* "Champions" are 26% of customers but 69% of revenue; 650 "at risk" customers are worth £707,057 in past revenue → win-back campaign.

## What's inside
* `sales_analysis.ipynb` — data-quality audit → cleaning → KPIs → trends → products → countries → RFM segments → recommendations
* `out/dashboard.html` — interactive Plotly dashboard (download and open in a browser)
* `out/*.png` — charts and `metrics.json`

## Data
Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33 — CC BY 4.0. (Not included in this repo; download it into `data/`.)

## Run it
```bash
pip install pandas openpyxl matplotlib plotly jupyter
jupyter notebook sales_analysis.ipynb
```
