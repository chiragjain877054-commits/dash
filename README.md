# 🌍 Europa Analytics — Travel Dashboard

A clean, interactive Next.js dashboard for analyzing European travel packages.

## 🚀 Getting Started

### 1. Install dependencies
```bash
npm install
```

### 2. Run development server
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📁 Project Structure

```
travel-dashboard/
├── src/
│   ├── app/
│   │   ├── globals.css        # Global styles + CSS variables
│   │   ├── layout.js          # Root layout (fonts, metadata)
│   │   └── page.js            # Main dashboard page
│   ├── components/
│   │   ├── KpiCards.js        # 4 KPI summary cards
│   │   ├── Filters.js         # Sidebar filter panel
│   │   ├── Charts.js          # All 5 Recharts visualizations
│   │   └── DataTable.js       # Searchable, sortable, paginated table
│   └── data/
│       └── packages.js        # Dataset + computed fields
├── package.json
├── next.config.js
├── tailwind.config.js
└── postcss.config.js
```

## 🌐 Deploy to Vercel

```bash
npm install -g vercel
vercel
```

Or simply push to GitHub and import via [vercel.com](https://vercel.com).

---

## ✨ Features

- **KPI Cards** — Total packages, average price, top country, top duration
- **5 Charts** — Price bucket, country avg price, trip type pie, duration vs price, region count  
- **Filters** — Country, region, price bucket, duration, trip type (multi-select)
- **Table** — Search, sort by any column, paginated (10 per page)
- **Responsive** — Works on mobile, tablet, and desktop
- **No backend** — All data and filtering is client-side
