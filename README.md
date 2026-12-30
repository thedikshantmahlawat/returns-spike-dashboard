# Returns Spike Detection and Root Cause Dashboard

Finds weeks when fashion returns jump unusually high, then traces the jump to a cause, a brand and a product.

**Tools:** SQL (SQLite), Python (pandas, Google Colab), Power BI

> **About the data:** this project uses a simulated public dataset about a fictional Indian marketplace. It is not real company data.

![Overview page of the dashboard](Dashboard_overview.png)

## Key findings

Fashion and Footwear orders, January 2024 to 12 September 2026: 51,407 items, 12,922 returned (25.1%).

1. **Every strong spike happened in a sale week.** The detector flagged 13 strong spikes across three categories.
2. **Sale returns were linked to late delivery and very deep discounts.** Sale items came back 33.2% of the time, against 22.9% for other items. Sale items that arrived on time with a discount of 60% or less came back only 23.8% of the time.
3. **One dress caused 67% of the returns for Ulatra**, the brand with the highest return rate (among brands with 200+ items). Dress P00642 had a 47.6% return rate, against 22.2% for other dresses.
4. **Size was the top complaint.** "Too small" and "too large" together made up 39% of all returns.

## How a spike is detected

For each category and week:

1. Take the average return rate of the previous 8 weeks. This is the "normal" rate.
2. Set the limit at normal + 2 × the usual week-to-week spread (standard deviation).
3. Flag the week if its return rate is above the limit and it has at least 50 items.
4. Call the spike **Strong** if it brought at least 15 more returns than normal. Smaller ones are **Weak**.

The current week is never part of its own "normal", so a spike cannot hide itself.

**Testing the detector:** I added four fake spikes of 30, 25, 20 and 8 extra returns. It caught the three larger ones and missed the smallest. This is the trade-off for fewer false alarms.

## Finding the brand and product

![Brand Details page with the brand Ulatra selected](Dashboard_ulatra.png)

Clicking a brand shows its products and return reasons. For dress P00642, I checked whether something else could explain the high rate:

| Check | P00642 | Other dresses |
|---|---|---|
| On-time deliveries only | 39.8% | 19.5% |
| 40-50% discount only | 48.0% | 20.3% |

The rate stayed about twice as high both times, so the dress itself is the likely problem. The [brand evidence pack](Brand%20Evidence%20Pack%20-%20Ulatra%20P00642.pdf) covers the likely cause and recommended actions on one page. The [action tracker](brand_action_tracker.csv) lists the next step for each of the five brands with the highest return rates.

## Data cleaning

- Removed cancelled and RTO (returned to origin, never delivered) items, because a customer cannot return what they never received.
- Removed orders placed after 12 September 2026, because some of their returns had not happened yet.
- Return rate = returned items ÷ items that reached the customer.

## Limitations

- The data is simulated, so these patterns show the method works. They are not facts about real shoppers.
- The analysis shows what happened together. It does not prove what caused what.
- Return reasons are what customers selected, and only 267 P00642 items were delivered, so its reason counts are small.

## Files

| File | What it is |
|---|---|
| `returns_spike_project.ipynb` | Cleaning, SQL analysis, spike detection and testing |
| `anomaly_log.csv` | All 13 strong spikes, with late delivery and deep discount shares |
| `Brand Evidence Pack - Ulatra P00642.pdf` | One-page case for the brand |
| `brand_action_tracker.csv` | Top 5 brands: worst product, issue, proposed fix, owner and status |
| `Dashboard_overview.png` | Dashboard page 1 |
| `Dashboard_brands.png`, `Dashboard_ulatra.png` | Dashboard page 2, before and after selecting a brand |

## Data source

[India E-commerce Orders & Returns 2024-2026](https://www.kaggle.com/datasets/abirambharathisa/india-e-commerce-orders-and-returns-2024-2026) by Abiram Bharathi S.A on Kaggle (CC0: Public Domain).

To run the notebook, download the CSV from Kaggle, put it in a Google Drive folder called `returns_project`, and run the cells in order.
