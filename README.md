# Genesis Detailing — Daily Technician Performance Reporting System

A plug-and-play management reporting tool for a mobile detailing company. Enter
each technician's daily production numbers and instantly get a complete
report on **profitability, productivity, labor efficiency, and performance
trends** — daily, weekly, and monthly.

It runs as an **installable web app (PWA)**: open it at a URL, use it on your
phone or laptop, "install" it to your home screen, and it even works offline.
All data is stored privately in your browser (localStorage); nothing is
uploaded anywhere.

---

## Run it as a web app

You have three easy options, in order of "most like a real app":

### A) Host it on GitHub Pages (recommended — gives you a permanent URL)

A deploy workflow is already included (`.github/workflows/deploy-pages.yml`).
One-time setup:

1. In GitHub, go to **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.
3. Push/merge this branch (the workflow also runs on the development branch).
   When it finishes, your app is live at:
   `https://nickbag57.github.io/detail-pro-crm/`

After that, every push redeploys automatically. Open the URL on your phone and
tap **⬇️ Install App** (or Safari **Share → Add to Home Screen**) to put it on
your home screen like a native app.

> The repo must be allowed to use Pages (public repos always can; private repos
> need a plan that includes Pages). If Pages is private/disabled, use option B.

### B) Drag-and-drop host (no GitHub settings)

Go to **app.netlify.com/drop** (or Cloudflare Pages) and drag the project
folder in. You get an instant public URL with the same install experience.

### C) Just open the file

Double-click **`index.html`**. It works fully offline as a local app — the only
thing you lose is a shareable URL and phone-install.

### Installing to your phone / desktop

- **Android / Chrome / Edge:** tap **⬇️ Install App** in the top bar, or the
  install icon in the address bar.
- **iPhone / iPad (Safari):** **Share → Add to Home Screen**.
- Once installed it opens full-screen, has its own icon, and works offline.

---

## How to use it

1. Open **`index.html`** in any browser (double-click it, or host it anywhere).
2. **Settings tab** → confirm your assumptions (operating cost %, targets).
   Defaults are pre-loaded for Genesis Detailing.
3. **Daily Entry tab** → type the day's numbers for a technician (or paste a
   row) and press **Save & Generate Report**.
4. The **Daily Report** appears instantly. The **Weekly** and **Monthly** tabs
   aggregate everything automatically and rank technicians.
5. Use **🖨️ Print / Save PDF** on any report to hand it to management.
6. **All Entries tab** → export/import CSV, load sample data, or edit/delete.

> Tip: Click **"Load Sample Data"** on the All Entries tab to see the whole
> system working with three example technicians before entering real numbers.

---

## What you enter each day (per technician)

| Field | Notes |
|---|---|
| Technician name | |
| Date | |
| Vehicles completed | |
| Revenue generated ($) | What the customer paid for work done |
| Hours worked | Total clock hours |
| Regular hours | |
| Overtime hours | |
| Total pay for the day ($) | The technician's wages = **labor cost** |
| Tips paid ($) | Tracked separately; pass-through by default |
| Notes | Optional |

---

## Assumptions (all editable in Settings)

| Assumption | Default | Why |
|---|---|---|
| Average maintenance ticket | **$105** | Your stated average |
| Target vehicles / tech / day | **6** | Your stated productivity target |
| Variable Operating Cost % | **15%** of revenue | Supplies, fuel, card fees, misc. Adjust anytime. |
| Target Revenue / Hour | **$79** | ≈ 6 × $105 ÷ 8 hrs |
| Target Labor % (max healthy) | **35%** | Labor is your largest variable expense |
| Working days / month | **22** | For monthly/annual projections |
| Score weights (V / R / L) | **40 / 35 / 25** | Vehicles / Rev-per-hour / Labor efficiency |
| Count tips as labor cost? | **No** | Tips treated as customer pass-through |

Change any of these and **every report recalculates instantly**.

---

## Every formula (auditable)

Let **Labor Cost = Total Pay** (plus Tips only if you enable that toggle).
Let **Variable Operating Cost = Revenue × VOC%**.

| # | Metric | Formula |
|---|---|---|
| 1 | **Revenue per Vehicle** / Average Ticket | Revenue ÷ Vehicles |
| 2 | **Revenue per Hour** | Revenue ÷ Hours Worked |
| 3 | **Effective Hourly Rate** | Labor Cost ÷ Hours Worked |
| 4 | **Labor Cost %** | (Labor Cost ÷ Revenue) × 100 |
| 5 | **Gross Profit Contribution** | Revenue − Labor Cost |
| 6 | **Estimated Net Contribution** | Revenue − Labor Cost − (Revenue × VOC%) |
| 7 | **Productivity Score (0–100)** | see below |
| 8 | **Monthly Revenue** | Avg Daily Revenue × Working Days |
| 9 | **Monthly Labor Cost** | Avg Daily Labor × Working Days |
| 10 | **Monthly Profit Contribution** | Monthly Revenue − Monthly Labor Cost |
| 11 | **Annual Revenue Projection** | Monthly Revenue × 12 |
| 12 | **Annual Profit Projection** | Monthly Profit Contribution × 12 |

### Productivity Score

A weighted blend of three normalized factors, each capped at 125% so one
great number can't completely mask a weak one:

```
vehicleFactor = min(Vehicles ÷ TargetVehicles, 1.25)
revenueFactor = min(RevenuePerHour ÷ TargetRevPerHour, 1.25)
laborFactor   = min(TargetLabor% ÷ ActualLabor%, 1.25)   ← lower labor% scores higher

Score = ( 0.40 × vehicleFactor
        + 0.35 × revenueFactor
        + 0.25 × laborFactor ) × 100
```

Weights are configurable in Settings.

**Rating bands:**

| Score | Rating |
|---|---|
| ≥ 100 | Exceeding Target |
| 85 – 99 | On Track |
| < 85 | Below Target |

### Management Commentary (Daily)

Rule-based bullets generated from the same numbers — always covering:

- **Profitability verdict** — profitable / marginal / losing money (based on
  Net Contribution and Gross Profit).
- **Volume** vs the vehicles/day target.
- **Labor efficiency** vs the labor % target.
- **Pace** (revenue/hour) vs target.

### Trend Analysis (Monthly)

The month's entries are split chronologically in half (first half vs second
half) and compared per working day for: revenue/day, net contribution/day,
labor %, and vehicles/day — each shown with direction and % change.

---

## Reports produced

- **Daily Report** — the full "Technician Daily Performance Report" with
  Production / Labor / Efficiency / Profitability / Scorecard / Commentary,
  plus a "if every day looked like this" monthly & annual projection.
- **Weekly Report** — totals, averages, and a **technician ranking** by net
  contribution.
- **Monthly Report** — actuals, annualized run-rate, and trend analysis.

---

## Data, privacy & portability

- Stored only in your browser via `localStorage` — private to this device/browser.
- **Export CSV** for backup or to move to another machine; **Import CSV** to
  restore. CSV columns: `name,date,vehicles,revenue,hours,reg,ot,pay,tips,notes`.
- To use across multiple devices, export from one and import on the other.

---

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire application (UI + calculation engine). |
| `manifest.webmanifest` | PWA metadata (name, icons, theme) so it installs as an app. |
| `sw.js` | Service worker — caches the app shell for offline use. |
| `icons/` | App icons (192/512 + Apple touch icon). |
| `.github/workflows/deploy-pages.yml` | Auto-deploys to GitHub Pages. |
| `README.md` | This document — usage, deploy, assumptions, and all formulas. |

The calculation engine lives in the `calc()` function inside `index.html`, with
weekly/monthly views reusing the **same** engine on aggregated totals so every
report is consistent and auditable.
