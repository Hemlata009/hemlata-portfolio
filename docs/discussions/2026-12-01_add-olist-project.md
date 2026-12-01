# 2026-12-01: Add the Olist e-commerce analytics project

## Question
Add the finished e-commerce analytics project (github.com/hemlata009/olist-ecommerce-analytics) to the portfolio.

## Options considered
- Replace the Play Store EDA case study (keeps the six-project cap).
- Replace the Bank Churn dashboard.
- Add it as a seventh project and raise the cap in `src/data/data.test.ts`.

## Decision
Add it as a seventh project, listed first. The test cap is now four to seven projects.

## Reason
Owner's choice: keep all existing case studies. Olist is listed first because it is the most complete analytics project (SQL, Python, Excel, Power BI, reconciled KPIs).

## Content rules followed
Every number on the case study comes from the project's saved results (executive summary, reconciliation summary, delay-vs-score test, Power BI verification). Review-score findings are stated as associations.

## Next steps
- Owner previews locally (`npm run build` then `npx vite preview`, open /projects/olist-ecommerce-analytics).
- Push to GitHub only after owner approval; Vercel deploys from `main`.
