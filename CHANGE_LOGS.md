# Change Log: Web App

What changed in the aMACEzing Sales web app, newest first. Versions use the same format as the Android app: **YY.M.D.N**, which is the year, month and day of the release (Manila time) and `N`, a counter for releases on the same day that starts at 1. For example, 26.11.3.2 is the second release of 3 November 2026.

---

## 26.11.25.1

- **Suppliers and Finance:** a new Finance page (Profile > Finance) holds a supplier directory with contacts, TIN and payment terms, shared between the app and the web. Restocks now suggest your suppliers by name.

## 26.11.24.1

- **First business:** creating an order, quotation or product before adding a business now opens Settings with the Add business form, then takes you back to what you were doing.

## 26.11.9.1

- **Overdue payments:** a new **Payment due after** setting (default 7 days) marks unpaid orders as overdue in Receivables and adds an overdue card on Home. The Android app also sends a daily phone notification for low stock and overdue payments.

## 26.11.7.2

- **Materials and recipes:** track the raw materials products share (board, ink, packaging, tape) with their own stock, restocks and low-stock alerts, and say how much of each one unit of a product uses (an A4 print uses 0.5 of an A3 sheet). Sales take the materials off automatically, low materials show on Home, and the materials cost can set a product's unit cost. Needs the new `materials`, `recipes` and `materialRestocks` rules from `firestore.rules` to be published. The Android app has the same screens.

## 26.11.7.1

- **Insights** (Home > Insights): profit after expenses with the expenses by category, this month against the same days of last month (and last month in full), top products by sales or units, and best customers. Profit rows are hidden while profit is masked. The Android app has the same screen.

## 26.11.5.1

- **Stock tracking** in Inventory: count the units you have, and orders (web and app) take units off while restocks add them.
- **Low-stock alerts:** set a level per product. Low and out-of-stock products show in Inventory (with a **Low stock** filter) and under **Low Stock** on Home.
- **Restocks:** record units bought with the cost, supplier and date. The product's unit cost can follow the new cost automatically, and recent restocks can be deleted.
- **Barcodes:** save a barcode on a product, then tap **Scan** in a new order to add it. Works with the camera where the browser supports it, with a typed code, or with a barcode scanner.
- **Android app:** the same stock, low-stock alerts, restocks and barcode scanning are in the app, sharing the same data. Needs the new `stock` and `restocks` rules from `firestore.rules` to be published.

## 26.11.4.3

- **Receivables:** Home > Outstanding Receivables > **By customer** lists who owes you, with the age of each unpaid order (0-30, 31-60, 61-90, over 90 days), a **WhatsApp** reminder, a copyable reminder message and the customer's statement.
- **Customer statement PDF:** in a customer's order history, a statement of account with every order, what was paid and the balance due.
- **Refunds:** an order that was overpaid (after removing items) or cancelled after payment gets a **Refund** button. It is saved as a negative payment and the status follows it.
- **Expenses:** record what the business spends by date, category and business, with totals by category. Home shows **Expenses** and **Net Profit** (hidden while profit is masked). Needs the new `expenses` rules from `firestore.rules` to be published.
- **Android app:** receivables, customer statements, refunds and expenses are in the app too, using the same data.

## 26.11.4.2

- **Duplicate order** on the web: a new order with the same customer, items and discount, dated today, with no payment.
- **Order numbers made on the web now carry a W** (ENG-2026-W0001), separate from the app's numbers, so orders made offline on both can never clash.
- **Renaming a customer** now also renames them on their saved orders and quotations (web and Android).

## 26.11.4.1

- **Change Log:** this page, under **Settings > Change Log**. It is loaded from the public repository, so new entries appear without a new build.

## 26.11.3.3

- **Net Sales is always shown** on the Home dashboard. Estimated Profit and Margin stay hidden while **Mask Profit Values** is on.

## 26.11.3.2

- **Sales & Profit Trend chart:** the bars follow the selected period (months for This Year, All Time and long custom ranges; days for Today, This Week, This Month and short custom ranges), so the old six-month limit is gone.
- **Scrolling and labels:** wide charts scroll sideways and open on the latest bars, and every bar has a short amount above it (12.4k).
- **Comparison:** an outlined bar beside each bar shows the earlier period (last year, last month, last week, yesterday or the range before a custom one), with the change in net sales next to the title.
- **Very tall bars** are shortened and marked with a gap, so the other bars stay readable.
- **Profit hidden:** while profit is masked, the chart says so and scales from net sales only.

## 26.11.3.1

- **PDF Watermark switch** in Settings: turn the "Generated by aMACEzing Sales Monitoring System" line on quotation and receipt PDFs on or off. It is on by default and synced with your account, so it applies in the Android app too.

## Earlier releases

Built before the versions above, newest first. They have no recorded dates, so they are listed without a version number.

### Feature parity with the Android app

The web app now matches the Android app, apart from the fingerprint lock, Duplicate order, Check for Updates and Sync to Cloud.

- **Customers:** add, edit and delete customers, with their order history.
- **Reports** with CSV export.
- **Works offline** and can be installed as an app (on iPhone, the button shows the Add to Home Screen steps).
- **Sign-in on iPhone** works from the home screen and when pop-ups are blocked.
- **Privacy notice** and a switch for usage analytics, which only start after you agree.
- **Home checklist** with action buttons.
- **Live updates:** changes made in the Android app or on the web show up on the other side while it is open.

### Editing orders

- **Edit orders:** change items, discount and remarks, or cancel an order. Payments stay as they are.

### Profile, import and wide screens

- **Profile & Branding** page: business identity, logo, branding fields and preferences, synced with the app.
- **Import & Export:** import orders and products from CSV or Excel, with downloadable templates.
- **Wide screens:** the layout widens on tablets and big screens, with a side navigation rail from 900 px.

### Settings and About

- **Settings:** add and edit businesses (colour, icon, profit method), archive or delete them, and **Mask Profit Values**.
- **About** page with the developer name and the Buy me a coffee QR, which can be downloaded.
- Businesses and settings sync both ways with the Android app.

### PDFs

- **PDFs** for quotations and receipts, with the same layout as the Android app and a share button on phones.

### Orders (quotations)

- **Orders (quotations):** create, edit, change status, convert to an order and delete, synced both ways with the Android app.

### Writing data

- **Writing data:** add and edit products, create orders and record payments, synced both ways with the Android app.

### Android look and feel

- **Android look and feel:** dark theme, top bar, bottom navigation, chips, cards and dialogs.
- Read-only **Home, Sales, Inventory, Customers and Profile** screens, and the in-app **User Guide**.
- The sign-in page mirrors the Android sign-in page, and the new logo is used everywhere.

### Google sign-in

- **Google sign-in**, and your businesses, products, customers and orders load from the same account and database as the Android app.

### First release

- **First release:** the web app is hosted on GitHub Pages and connected to the same Firebase project as the Android app.
