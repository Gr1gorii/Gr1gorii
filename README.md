[English](README.md) | [Italiano](README.it.md)

# Hryhorii Klymenko

Data scientist and data analyst. I work with Python and SQL on retail, e-commerce and pricing questions, and I check results with time-based validation and confidence intervals before I trust them.

Based in Venice, Italy. I have the right to work in Italy (no visa sponsorship needed) and I am open to relocating.

## What I'm looking for

Data Scientist or Data Analyst roles in Milan, Venice, Padua or Treviso, or remote.

[LinkedIn](https://www.linkedin.com/in/hryhorii-klymenko/) · [Portfolio](https://gr1gorii.github.io/Gr1gorii/)

## Featured projects

Portfolio projects on public data, unless noted. Each repository has sources, method and limits.

### [Are Black Friday discounts real? Italy 2026](https://github.com/Gr1gorii/price-tracker)

I collected **247,604 prices** of **2,205 products** in 6 Italian online shops, twice a day from 2 October to 1 December 2026, and checked 882 Black Week labels that had at least 25 days of price history against each product’s lowest observed price in the preceding 30 days.

The median label announced **-25%**; the median real discount was **-2.0%**. **48%** of those 882 labels gave no real discount, and only **14.6%** of 1,903 products in stock were cheaper on Black Friday than at their lowest point in the month before.

Built end to end: a polite collector on three machines (GitHub Actions, a server and a Mac), dbt models on DuckDB with a test that the SQL equals the Python checker on every label, a survival analysis of how labels come back, and a classifier served with FastAPI in Docker and as an [in-browser demo](https://huggingface.co/spaces/GKL1/discount-label-scorer).

<a href="https://gr1gorii.github.io/price-tracker/"><img src="https://gr1gorii.github.io/price-tracker/og.png" alt="Project site: one Black Friday label checked against the product's price history" width="760"></a>

[Full report](https://github.com/Gr1gorii/price-tracker/blob/main/docs/report.md), [project site](https://gr1gorii.github.io/price-tracker/), [Tableau dashboard](https://public.tableau.com/app/profile/hryhorii.klymenko/viz/BlackFridayPriceAuditItaly2026/BlackFridayPriceAuditItaly2026), [live demo](https://huggingface.co/spaces/GKL1/discount-label-scorer)

### [Retail Demand Planner](https://github.com/Gr1gorii/retail-demand-planner)

LightGBM daily forecasts and a weekly replenishment policy for **1,437** food items (Walmart M5). Simulated inventory cost was **20.75%** below seasonal naive, and lowest in all four windows and all nine cost scenarios.

### [Email Campaign Uplift](https://github.com/Gr1gorii/discount-uplift)

Hillstrom randomized email experiment, **42,613** customers: email lifts conversion by **0.68 pp** (95% CI 0.50–0.86). Targeting the top 30% was not significantly more profitable than mailing everyone (−\$66 per 10,000 customers, 95% CI −\$989 to \$804), so I would run a new randomized pilot before a rollout.

### [Customer Lifetime Value and Segmentation](https://github.com/Gr1gorii/ecommerce-clv-segmentation)

BG/NBD + Gamma-Gamma on Online Retail II, backtested on three time windows. The model beats both baselines on top-10% and top-20% revenue capture in all three windows; I use it to rank customers, not to forecast exact revenue, and I would start with a controlled reactivation test for 104 high-value dormant customers.

### [Hotel Booking Analytics](https://github.com/Gr1gorii/hotel-booking-analytics)

**119,390** bookings: cancellation was **41.7%** at the city hotel vs **27.8%** at the resort, and **57.0%** for bookings made more than 180 days ahead vs **9.6%** at 0–7 days. A late-cancellation model is documented but kept offline: the small gain comes with many false alarms.

### Also

- [Fraud Alert Queue](https://github.com/Gr1gorii/fraud-alert-queue) — LightGBM review queue on IEEE-CIS card payments. A random split overstates PR-AUC by **65%** (0.77 vs 0.47) compared with a test on the last 45 days. [Live app](https://gr1gorii-fraud-alert-queue.streamlit.app/).
- [Copilot Agent Economics](https://github.com/Gr1gorii/copilot-agent-economics) — 301,026 public GitHub Copilot agent sessions; I estimated 7.7% savings from pruning old tool outputs after cache expiry and designed an A/B test to validate the change.
- [Motor Insurance Pricing](https://github.com/Gr1gorii/fremtpl2-motor-insurance-pricing) — GLMs vs gradient boosting on 678,013 policies; I recommended the GLM (deviance only 0.82% worse, and readable rating factors).
- [Document Search RAG](https://github.com/Gr1gorii/document-search-rag) — local RAG over 12 FastAPI documentation pages, with citations and abstention. Expected page among the top four results for 45/45 answerable questions; abstained on 15/15 out-of-scope questions.

[All repositories](https://github.com/Gr1gorii?tab=repositories)

## Skills

**Languages and data:** Python (pandas, scikit-learn, LightGBM), SQL (PostgreSQL, SQLite; DuckDB in price-tracker and other portfolio work)

**Statistics and ML:** time-based validation, A/B tests and uplift, bootstrap intervals, demand forecasting, CLV models. PyTorch and TensorFlow in an MSc thesis and hackathons.

**Pipelines and apps:** Git, GitHub Actions, Streamlit, FastAPI. Docker in project work. Airflow and Power BI in portfolio and hackathon projects. dbt and Tableau used in price-tracker.

## Education

- **MSc in Computer Science**, Petro Mohyla Black Sea National University, October 2022 – February 2024
- **BSc in Computer Science**, Petro Mohyla Black Sea National University, September 2018 – July 2022
- **Erasmus+ exchange** (not a degree), Università Ca' Foscari Venezia, September 2019 – February 2020, Economics: Statistics, Econometrics, Game Theory, and Economics

## Contact

[LinkedIn](https://www.linkedin.com/in/hryhorii-klymenko/) · [hry.klymenko@gmail.com](mailto:hry.klymenko@gmail.com)
