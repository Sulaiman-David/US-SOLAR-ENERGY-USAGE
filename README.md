# U.S. Solar Energy Usage & Market Summary Dashboard (2025–2026)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat&logo=chartdotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Deployed on Render](https://img.shields.io/badge/Hosted_on-Render-46E3B7?style=flat&logo=render&logoColor=black)

An interactive, single-page executive analytics dashboard tracking U.S. solar electricity generation, state-level residential adoption, seasonal output patterns, utility-scale capacity additions, and installed pricing benchmarks across 2025–2026.

**Live Demo:** [View Dashboard on Render](https://your-app-name.onrender.com) *(replace with your Render URL)*

---

## Project Objective

Built as a lightweight, zero-backend BI reporting asset for U.S. energy stakeholders and decision-makers. Instead of requiring heavy BI licenses or server infrastructure, the dashboard packages multi-view time-series visualisations, dynamic filtering, sortable state tables, and client-side CSV data export into a single portable HTML file.

---

## Key Market Benchmarks Covered (2025–2026)

| Metric | Benchmark | Context |
| :--- | :--- | :--- |
| **Solar Share of U.S. Grid** | **10.5%** | Share of total U.S. utility & small-scale electricity generation |
| **YoY Generation Growth** | **+19.5% / +12.2%** | Sustained year-over-year expansion across generation tiers |
| **Households Powered** | **50M+ Homes** | Equivalent residential power footprint nationwide |
| **12-Month Capacity Additions** | **34.1 GW** | Net new solar capacity added to the U.S. grid |
| **Paired Battery Storage** | **200+ GWh** | Utility and distributed storage supporting grid reliability |

---

## Dashboard Architecture & Interactive Features

### Persistent Executive Header & KPI Strip
* Remains pinned across all analytical tabs to keep headline market indicators visible during exploration.
* **One-Click CSV Export (`Download Summary CSV`):** Generates and downloads a clean CSV file of the core dataset directly from the browser for downstream modeling in Excel, Python, R, or SQL.

### Tab 1 — Market Overview
* **Interactive Generation Mix Toggle:** Switch dynamically between the U.S. electricity mix share trajectory and Year-over-Year (YoY) generation change by energy source (GWh).
* **Segment Breakdown (Q1 2026):** Doughnut chart illustrating segment distribution (utility-scale, commercial, residential) annotated with Q2 rebound dynamics.
* **Executive Takeaways Panel:** Four distilled strategic insights designed for rapid leadership briefings.

### Tab 2 — States & Residential Adoption
* **Dual-View Switcher (View A / View B):** Compare leading residential solar states against cumulative total capacity leaders.
* **Unit Toggle (MW vs. GWh):** Dynamically rescale state-level charts between installed capacity (MW) and energy generation (GWh).
* **Searchable & Sortable State Table:** Filter states in real time and sort columns ascending/descending without page reloads.
* **Monthly Seasonality Area Chart:** Maps 2025 monthly generation curves and highlights the July 2026 peak output.
* **Residential Capacity Growth Bar Chart:** Tracks incremental residential installation momentum.

### Tab 3 — Capacity, Pricing & Market Outlook
* **Actual vs. Forecast Additions:** Compares trailing 12-month actual capacity additions against U.S. EIA forecast projections.
* **Installed Pricing Benchmarks:** Visualizes DOE H1 2025 installed cost benchmarks across segments.
* **Domestic Manufacturing & 5-Year Outlook Cards:** Summarizes supply-chain expansion and medium-term growth trajectories.
* **Tailwinds vs. Risks Matrix:** Balanced executive assessment of market drivers (policy incentives, storage pairing, load growth) against headwinds (interconnection queues, interest rates, tariff exposure).

---

## Tech Stack

* **Markup & Structure:** Semantic HTML5 (single self-contained file)
* **Styling:** Tailwind CSS via CDN for responsive grid layouts and executive UI hierarchy
* **Data Visualization:** Chart.js via CDN for interactive line, bar, area, and doughnut charts with dynamic tooltips
* **Interactivity & Data Layer:** Vanilla JavaScript (ES6+) powering tab state management, chart dataset switching, table search/sorting, and client-side Blob CSV generation
* **Hosting & Deployment:** GitHub + Render Static Site

---

## Repository Structure

```text
.
├── index.html   # Self-contained dashboard application (renamed from us_solar_dashboard_2026.html)
└── README.md    # Project documentation
```

---

## Running Locally

Because the application has zero build steps or external backend dependencies, you can run it immediately:

1. Clone the repository:
   ```bash
   git clone [https://github.com/Sulaiman-David/](https://github.com/Sulaiman-David/)<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Open `index.html` (or `us_solar_dashboard_2026.html`) directly in any modern browser, or serve it with a local server:
   ```bash
   npx serve .
   # or with Python
   python -m http.server 8000
   ```

---

## Deployment on Render (Static Site)

1. Push `index.html` and `README.md` to your GitHub repository.
2. In the [Render Dashboard](https://dashboard.render.com/), click **New +** → **Static Site** and connect this GitHub repo.
3. Configure the deployment settings:
   * **Build Command:** *(leave blank)*
   * **Publish Directory:** `.`
4. Click **Create Static Site**. Render will automatically publish the dashboard over HTTPS and redeploy on every push to `main`.

---

## Data Sources & Reference Benchmarks

Metrics and market outlook indicators are synthesised from public U.S. energy industry reporting benchmarks, including:
* U.S. Energy Information Administration (**EIA**) — Electric Power Monthly & Short-Term Energy Outlook
* U.S. Department of Energy (**DOE**) — H1 2025 Solar Installed Cost Benchmarks
* Industry market trackers (**SEIA / Wood Mackenzie**) — U.S. Solar Market Insight summaries

---

## Author

**Eyam David Sulaiman**  
Data Analyst | MIS & Reporting Automation Specialist  

* **Portfolio:** [datascienceportfol.io/edave](https://www.datascienceportfol.io/edave)
* **GitHub:** [github.com/Sulaiman-David](https://github.com/Sulaiman-David)
* **LinkedIn:** [linkedin.com/in/david-sulaiman](https://www.linkedin.com/in/david-sulaiman)

---

## License

This project is open-source and available under the [MIT License](LICENSE).
