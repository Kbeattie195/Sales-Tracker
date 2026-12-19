# Sales Tracker

A responsive, GitHub-ready sales and inventory tracker for your own products.

## Features
- Dashboard: total revenue, estimated profit, units sold, and inventory count
- Add and edit products with selling price, unit cost, stock, and low-stock threshold
- Record sales with quantity, date, and optional customer name
- Inventory automatically decreases when a sale is recorded
- Delete a sale and restore its quantity to stock
- Search and filter sales history
- Seven-day revenue chart and best-selling product report
- Export sales to CSV
- Mobile-friendly, dark crimson interface

## Publish free with GitHub Pages
1. Extract the ZIP.
2. Upload `index.html`, `styles.css`, `app.js`, `README.md`, and `.gitignore` to the root of your GitHub repository.
3. Open **Settings → Pages** in the repository.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose your main branch and `/ (root)`, then save.
6. Open the URL GitHub Pages displays.

No API key, server, or paid service is needed.

## Data storage
Sales and product records are stored in this browser using `localStorage`. Data is not synced across devices. Clearing browser site data can erase it, so export CSV backups regularly.

## Calculations
Estimated profit = (sale price − unit cost) × quantity. It excludes tax, shipping, payment fees, refunds, and overhead. Historical sales retain the price and cost captured when they were recorded.
