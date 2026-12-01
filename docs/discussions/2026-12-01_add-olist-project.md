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

## Follow-up: dashboard screenshots
- Added an optional `screenshots` field to `Project` (src, alt, caption, size) and a Dashboard section on the case study page; images open full size and load lazily.
- The three Power BI pages are real captures from Power BI Desktop, stored in `public/projects/olist-ecommerce-analytics/`.
- New test: every screenshot path exists in `public/`, sits under the project's slug and has alt text and a caption (checked that it fails when a file is missing).
- Owner approved pushing once the screenshots were added.
