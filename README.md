# Harshilkumar Patel · Data Analyst, Supply Chain & Operations

[![Portfolio preview](assets/og-image.png)](https://hp85-nl.github.io/Portfolio/)

**Live site: [hp85-nl.github.io/Portfolio](https://hp85-nl.github.io/Portfolio/)** · English and Dutch · Utrecht, the Netherlands

I make logistics, warehousing and supply chains smarter with data and AI. My background runs along the whole chain: production planning and dispatch in manufacturing, demand forecasting and replenishment in retail, and last-mile delivery. Each portfolio project takes a problem from that work and investigates it with data.

## Realised impact from my work experience

| Result | Where |
|---|---|
| **8×** monthly output (250 → 2,000+ units per customer) through capacity planning | Techno Electromech, India |
| **−2 days** order-to-dispatch lead time | Techno Electromech, India |
| **< 2.5%** production defects, down from 3.5% | Techno Electromech, India |
| **20%+** store conversion, up from 6–9% | Bever, Utrecht & Amsterdam |

These come from my jobs, not from portfolio projects.

## Case studies along the supply chain

Every case study follows the same structure: business problem, data, method, findings, recommendations, impact and assumptions, limitations, and an evidence table. Every headline number is labelled **observed finding**, **estimated opportunity** or **scenario**, and every project states where its data comes from.

| Stage | Case study | Headline number | Data | Code |
|---|---|---|---|---|
| Source | [Supplier Performance Analytics · LumenOps 360 Supplier Scorecard](https://hp85-nl.github.io/Portfolio/lumenops-supplier.html) | 68.4% supplier OTIF against a 95% target *(observed)* | Simulated, SAP S/4HANA-style tables | [LumenOps-360](https://github.com/HP85-NL/LumenOps-360) |
| Make | [Production & OEE Analytics · LumenOps 360](https://hp85-nl.github.io/Portfolio/lumenops-360.html) | ~€798K a year if three losses were fully recovered *(scenario, upper bound)* | Simulated | [LumenOps-360](https://github.com/HP85-NL/LumenOps-360) |
| Plan | [Demand & Inventory Planning · DemandIQ NL](https://hp85-nl.github.io/Portfolio/demandiq-nl.html) | €593K a year in holding cost against a 14-day blanket buffer *(estimated)* | Public, Walmart M5 (Kaggle) | [demandiq-nl](https://github.com/HP85-NL/demandiq-nl) |
| Deliver | [Order Fulfilment Analytics · Patel Mart](https://hp85-nl.github.io/Portfolio/patel-mart.html) | 28.9% OTIF against a 70%+ benchmark *(observed)* | Course data, Codebasics | [Supply-chain-intelligence-](https://github.com/HP85-NL/Supply-chain-intelligence-) |
| Sell | [Commercial Analytics · Hoogland](https://hp85-nl.github.io/Portfolio/hoogland-commercial.html) | €40.5M less margin on campaign sales than at the average rate *(observed)* | Simulated, 54 stores + web shop | [Project-Hoogland-](https://github.com/HP85-NL/Project-Hoogland-) |
| Last mile | [Last-Mile Delivery Analytics · SwiftRoute NL](https://hp85-nl.github.io/Portfolio/last-mile-delivery.html) | 50.1% of failed first deliveries: customer not home *(observed)* | Simulated | [Last-Mile-Delivery-Analytics-](https://github.com/HP85-NL/Last-Mile-Delivery-Analytics-) |
| Last mile | [Field Notes](https://hp85-nl.github.io/Portfolio/how-it-all-began.html), seven chapters | 3,215 of my own deliveries in Apeldoorn, Amersfoort and Utrecht | My own Uber Eats GDPR export | This repository |

OTIF = on time in full. OEE = overall equipment effectiveness.

**Data layer** (course projects, structured programmes): [Business Insight 360](https://github.com/HP85-NL/Business-Insight-360) · [SQL ad-hoc business intelligence](https://github.com/HP85-NL/SQL-Portfolio-AtliQ-Hardware) · [Sales & finance reporting pack](https://github.com/HP85-NL/Excel-Business-Intelligence_Sales_and_Finance_Reporting_Pack)

**Toolkit:** SQL (PostgreSQL, MySQL) · Python (pandas, XGBoost) · Power BI (DAX, Power Query) · Excel and Power Pivot · dbt + DuckDB · n8n automation

## What's in this repository

| Path | What it is |
|---|---|
| `index.html` | Home page: hero, supply chain line with career and data views, project cards, skills, experience, recommendations, contact |
| `lumenops-supplier.html`, `lumenops-360.html`, `demandiq-nl.html`, `patel-mart.html`, `hoogland-commercial.html`, `last-mile-delivery.html` | Case study pages (English) |
| `how-it-all-began.html`, `chapter-1…7-*.html` | Field Notes: analysis of my own delivery data |
| `portfolio.html` | Redirect from the old address to the home page |
| `assets/og-image.png`, `assets/og/` | Link-preview cards for LinkedIn and other sites |
| `assets/projects/` | Project slides and thumbnails |
| `assets/favicon.svg`, `assets/profile.png` | Site icon and profile photo |

## How it's built

- Plain HTML, CSS and JavaScript in single files: no framework and no build step. Hosted on GitHub Pages from the `main` branch.
- English and Dutch on the same page through `data-en` / `data-nl` attributes and a `setLang()` switch.
- Fonts: Montserrat (headings), Inter (body), IBM Plex Mono (numbers). Colours: navy `#1C2B4A`, ember `#E05C2A`, background `#F7F6F2`.
- Animations play once and are switched off for visitors with reduced motion enabled. Checked for phone widths down to 390 px.
- Live Power BI dashboards are embedded on desktop where a public report exists.

To view it locally, open `index.html` in a browser.

## Contact

[LinkedIn](https://linkedin.com/in/harshil-patel-188b2274) · harshil.patel150@gmail.com · open to Supply Chain Analyst, Demand Planner, Inventory Analyst and Operations Analyst roles in the Netherlands
