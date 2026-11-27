# Calitrade ERP — Garment & Apparel Manufacturing

> An end-to-end manufacturing ERP that follows a garment from **customer order to delivered carton**, and tells the owner what it really cost to make.

![PHP](https://img.shields.io/badge/PHP-8.2-777BB4?logo=php&logoColor=white)
![MariaDB](https://img.shields.io/badge/MySQL%20%2F%20MariaDB-InnoDB-003545?logo=mariadb&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![Frameworks](https://img.shields.io/badge/Frameworks-none-0B6E7F)
![License](https://img.shields.io/badge/License-Proprietary%20(view%20only)-red)

![Calitrade ERP: dashboard, manufacturing order, production planning and mobile view](docs/screenshots/hero.webp)

**~16,000 lines of code · 94 database tables · 20 business modules · 13 user roles · double-entry accounting built in**

**[Product tour](#product-tour) · [Engineering highlights](#engineering-highlights) · [Modules](#modules) · [Tech stack](#tech-stack) · [About the developer](#about-the-developer)**

---

## About this project

A factory is not a shop. It buys fabric, thread and zippers, and turns them into something else through cutting, sewing, inspection and packing. Along the way, money sits in raw materials, then in half-finished garments, then in cartons. Many small and mid-size manufacturers track all of this in spreadsheets, so nobody can answer simple questions:

- *Do we have enough fabric for this order, and what must we buy?*
- *Which line is behind, and will we miss the delivery date?*
- *How many garments failed inspection, and why?*
- *What did each T-shirt actually cost, and did this order make money?*

**Calitrade ERP** answers them from one system, designed around how a Sri Lankan apparel manufacturer works.

## Product tour

All screens show the running application with demo data for a fictional garment manufacturer. Click any image to see it full size.

### 1. The owner's view

One screen shows what needs attention today: late orders, material shortages, machines down, output against target, quality, fabric use and profit.

![Management dashboard](docs/screenshots/dashboard.webp)

### 2. From customer order to the factory floor

Every manufacturing order shows how many pieces have been cut, sewn, finished, passed, packed and stocked, for each size and colour.

![Manufacturing order with production pipeline](docs/screenshots/manufacturing-order.webp)

<table>
<tr>
<td width="50%" valign="top"><a href="docs/screenshots/bill-of-materials.webp"><img src="docs/screenshots/bill-of-materials.webp" alt="Bill of materials"></a><br><b>Bill of materials</b><br>Consumption by size and colour, wastage allowance, standard cost and margin.</td>
<td width="50%" valign="top"><a href="docs/screenshots/material-requirement.webp"><img src="docs/screenshots/material-requirement.webp" alt="Material requirement of an order"></a><br><b>Order material requirement</b><br>What an order needs, what is free in stores and what is short.</td>
</tr>
</table>

### 3. Planning ahead

![Material requirement planning](docs/screenshots/mrp.webp)

<p align="center"><i>Material requirement planning nets demand against stock and incoming purchases, then raises purchase orders in one step.</i></p>

<table>
<tr>
<td width="50%" valign="top"><a href="docs/screenshots/planning.webp"><img src="docs/screenshots/planning.webp" alt="Production planning timeline"></a><br><b>Line scheduling</b><br>Capacity per line, a timeline view and early warning when work falls behind.</td>
<td width="50%" valign="top"><a href="docs/screenshots/time-and-action.webp"><img src="docs/screenshots/time-and-action.webp" alt="Time and action plan"></a><br><b>Time and action</b><br>Delivery milestones that update from real production events.</td>
</tr>
</table>

### 4. Making and checking the garments

<table>
<tr>
<td width="50%" valign="top"><a href="docs/screenshots/fabric-rolls.webp"><img src="docs/screenshots/fabric-rolls.webp" alt="Fabric roll reconciliation"></a><br><b>Fabric rolls</b><br>Roll-level tracking, reconciled against system stock.</td>
<td width="50%" valign="top"><a href="docs/screenshots/cutting.webp"><img src="docs/screenshots/cutting.webp" alt="Cutting order"></a><br><b>Cutting</b><br>Actual fabric use against plan, roll by roll and size by size.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="docs/screenshots/quality-control.webp"><img src="docs/screenshots/quality-control.webp" alt="Quality control dashboard"></a><br><b>Quality control</b><br>Defects by type, production line and order.</td>
<td width="50%" valign="top"><a href="docs/screenshots/finished-goods.webp"><img src="docs/screenshots/finished-goods.webp" alt="Finished goods by size and colour"></a><br><b>Finished goods</b><br>Stock in a size and colour grid, with reservations.</td>
</tr>
</table>

### 5. Knowing the numbers

![Production costing, planned against actual](docs/screenshots/costing.webp)

<p align="center"><i>Planned against actual cost per garment, including the price of wasted fabric.</i></p>

<table>
<tr>
<td width="50%" valign="top"><a href="docs/screenshots/owner-summary.webp"><img src="docs/screenshots/owner-summary.webp" alt="Owner summary report"></a><br><b>Owner summary</b><br>Output, best line, fabric waste, failures and order costs on one page.</td>
<td width="50%" valign="top"><a href="docs/screenshots/payroll.webp"><img src="docs/screenshots/payroll.webp" alt="Payroll run"></a><br><b>Payroll</b><br>Attendance-driven salaries with overtime, EPF and ETF.</td>
</tr>
</table>

### 6. Built for the shop floor too

![Mobile views: dashboard, manufacturing order and production entry](docs/screenshots/mobile.webp)

## The workflow it runs

```mermaid
flowchart LR
    A[Customer order] --> B[Manufacturing order<br/>+ BOM explosion]
    B --> C[Material requirement<br/>planning]
    C --> D[Purchase order &<br/>goods receipt]
    D --> E[Fabric rolls &<br/>material issue]
    E --> F[Cutting &<br/>bundles]
    F --> G[Sewing /<br/>work-in-progress]
    G --> H[Quality control<br/>& rework]
    H --> I[Finishing &<br/>cartons]
    I --> J[Finished goods]
    J --> K[Dispatch, invoice<br/>& collection]
```

## Engineering highlights

| Challenge | How it is solved |
|---|---|
| **Fabric is measured in metres, garments in pieces** | A single stock engine handles decimal raw-material quantities and whole-piece finished goods, with a running balance on every movement |
| **A recipe that changes by size and colour** | Bills of materials with size- and colour-specific consumption and wastage allowances; editing a BOM that is in use creates a new version and records a field-level diff |
| **"What do we need to buy?"** | Material requirement planning nets open orders against free stock, existing commitments and incoming purchases, then raises purchase orders per preferred supplier |
| **True cost per garment** | Material issues, worker-hours and overhead flow into work-in-progress; cost moves to finished goods on receipt, so wastage and rejects raise the cost of good pieces |
| **Books that always agree with the warehouse** | Every business event posts a balanced journal: Raw materials → WIP → Finished goods → Cost of goods sold |
| **Quality gates that cannot be skipped** | Only inspection-passed pieces can be packed, and only packed pieces can enter finished goods |
| **Delivery-date risk** | Time-and-action plans are back-planned from the delivery date and update themselves from real production events |
| **Concurrency and integrity** | Database transactions, `SELECT … FOR UPDATE` row locking and race-safe document numbering |
| **Accountability** | Audit trail showing who changed a BOM, issued material, edited output (before and after), approved a check or adjusted stock |

## Modules

| Area | Capabilities |
|---|---|
| **Product engineering** | Styles, size × colour variants, fabric specifications (composition, width, GSM), versioned BOMs, standard costs |
| **Sales** | Customers, credit control, approvals, production status per order, delivery notes, packing lists, invoices, collections, returns |
| **Planning** | Line scheduling with a timeline view, capacity, reassignment of unfinished work, material planning, time-and-action milestones |
| **Production** | Manufacturing orders, roll-level fabric tracking, cutting with wastage variance, bundles, hourly and shift output, WIP by stage |
| **Quality** | Incoming, cutting, inline and final inspection, defect analysis, rework, quarantine, optional AQL sampling |
| **Stores & procurement** | Multiple stores, material issue and return, stock counts, transfers, purchase approvals, three-way invoice matching |
| **Finance & costing** | Planned vs actual cost, margin per order, general ledger, P&L, balance sheet, receivables and payables |
| **People & plant** | Employees, attendance, payroll with Sri Lankan EPF / ETF, machine breakdowns, preventive maintenance, downtime |
| **Insights** | Role-aware dashboard, owner summary, production, wastage, quality and profitability reports |

## Designed for the people who use it

- **Next-step guidance** — order screens say what to do next instead of leaving users to guess.
- **Role-aware navigation** — a floor supervisor, a storekeeper and an accountant each see their own work.
- **Visual where it helps** — production pipelines, size × colour grids, Gantt-style schedules and progress bars.
- **Print-ready paperwork** — job cards, delivery notes, packing lists and payslips.
- **Responsive** — a hand-built design system with no CSS framework.

## Security

Role-based access control with a permission matrix · prepared statements throughout · CSRF protection · escaped output · hashed passwords · session regeneration · login lockout · security headers · protected configuration folders

## Tech stack

**Backend:** PHP 8.2 (no framework), PDO, MySQL / MariaDB (InnoDB)
**Frontend:** Server-rendered HTML, vanilla JavaScript, custom CSS design system, inline SVG charts
**Architecture:** Domain engines (`inventory`, `sales`, `purchasing`, `accounting`, `manufacturing`) separated from the screens that call them

```
includes/    business engines: stock, sales, purchasing, accounting, manufacturing, planning, payroll
mfg/         production, planning, quality, costing and machine screens
hr/          employees, attendance, payroll
catalog/  sales/  purchasing/  warehouse/  finance/  reports/
database/    schema, installer and workflow-driven demo data
```

## Run it locally

Requires XAMPP (PHP 8.2+ and MariaDB). Place the folder at `htdocs/calitrade`, start Apache and MySQL, then:

```bash
php database/install.php --force      # creates the `calitrade` database with demo data
php database/install.php --no-demo    # schema only
```

Open http://localhost/calitrade/

The demo company is a fictional garment manufacturer. Its history is generated by running the real workflows, so stock, costs and ledger entries are consistent. These credentials are for local demonstration only:

| User | Password | Role |
|------|----------|------|
| admin | admin123 | Owner / Director |
| tharindu | demo123 | Production Manager |
| roshan | demo123 | Floor Supervisor |
| dilani | demo123 | Quality Manager |
| sanduni | demo123 | Procurement |
| mahesh | demo123 | Stores Manager |
| nimal | demo123 | Sales Manager |
| chamari | demo123 | HR & Payroll |
| ayesha | demo123 | Accounts |

## About the developer

**Mohammed Jamaal Rushdi** — AI Full Stack Engineer

I turn messy, real-world business processes into software that is simple to use and correct underneath. Calitrade covers the whole stack as one working product: domain analysis, database design, business logic, accounting, security, reporting and UI/UX.

**What this project demonstrates**
- Modelling a complex industry domain, from the factory floor to the balance sheet
- Designing a relational schema where operations and finance stay consistent
- Building transactional workflows that protect data integrity
- Designing interfaces for very different users, from machine-floor supervisors to business owners

Open to AI engineering and full-stack roles. Reach me through GitHub: [github.com/mojamaal](https://github.com/mojamaal)

## License

Copyright © 2026 Mohammed Jamaal Rushdi. **All Rights Reserved.** Published for viewing and portfolio evaluation only. See [LICENSE](LICENSE).
