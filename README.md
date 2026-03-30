# Etsy Profit Tracker - Professional Version
## Complete Setup Guide

This guide walks you through building a professional-grade profit tracker in Google Sheets. All the formulas are ready to copy-paste.

---

## Phase 1: Create the Spreadsheet

1. Go to **sheets.new** (or sheets.google.com → + New spreadsheet)
2. Rename "Sheet1" to **Sales**
3. Click the **+** button to create 3 more sheets:
   - **Products** (this is your COGS)
   - **Dashboard**
   - **Settings**

---

## Phase 2: Format the Header Row (Sales Tab)

Select Row 1 (click the "1" on the left), then:

**Formatting:**
- Make the text **BOLD**
- Set background color to **#1a1a1a** (dark gray)
- Set text color to **#FFFFFF** (white)
- Center align all cells
- Freeze Row 1 (View → Freeze → 1 row)

**Column Headers - COPY THIS EXACT ROW:**

```
Date	Order #	Item	Quantity	Sale Price	Shipping	Trans Fee	Pay Fee	Label Cost	Net Revenue	Material	Supply	Total COGS	PROFIT
```

---

## Phase 3: Add Formulas (Sales Tab)

In Row 2, add these formulas:

| Cell | Formula | What it does |
|------|---------|--------------|
| **G2** | `=E2*0.065` | Etsy transaction fee (6.5%) |
| **H2** | `=(E2*0.03)+0.25` | Payment processing (3% + $0.25) |
| **I2** | `0` | Shipping label cost (or enter actual) |
| **J2** | `=E2+F2-G2-H2-I2` | Net revenue after fees |
| **K2** | `=VLOOKUP(C2,Products!$A$2:$B$100,2,FALSE)` | Material cost (auto-lookup) |
| **L2** | `=VLOOKUP(C2,Products!$A$2:$C$100,3,FALSE)` | Supply cost (auto-lookup) |
| **M2** | `=(K2+L2)*D2` | Total COGS (material + supply × qty) |
| **N2** | `=J2-M2` | **GROSS PROFIT** |

**Drag formulas down:**
- Click cell G2, look for the small blue square in the bottom-right corner
- Click and drag down to row 100 (or more)
- Repeat for H2, J2, K2, L2, M2, N2

---

## Phase 4: Products Tab

This is where you define your products and their costs.

**Headers (Row 1):**
```
Item Name	Material Cost	Supply Cost	Category
```

**Example products (Row 2-5):**
```
Lavender Candle	4.00	1.00	Candles
Oatmeal Soap	2.50	0.75	Soaps
Leather Journal	12.00	2.00	Stationery
Lip Balm	1.50	0.50	Lips
```

Add all your products here. The Sales tab will auto-lookup costs when you type the item name.

---

## Phase 5: Dashboard Tab

This is your command center - one glance shows your business health.

**Create this layout:**

| A | B | C |
|---|---|---|
| **METRICS** | **VALUE** | |
| Total Revenue | `=SUM(Sales!E2:E1000)+SUM(Sales!F2:F1000)` | |
| Total Etsy Fees | `=SUM(Sales!G2:G1000)+SUM(Sales!H2:H1000)+SUM(Sales!I2:I1000)` | |
| Total COGS | `=SUM(Sales!M2:M1000)` | |
| **TOTAL PROFIT** | `=B2-B3-B4` | **=B2-B3-B4** |
| Profit Margin | `=TEXT(B5/B2,"0.0%")` | |

| **TOP PRODUCTS** | | |
| Best Seller | `=INDEX(Sales!C2:C1000,MATCH(MAX(Sales!D2:D1000),Sales!D2:D1000,0))` | |
| Total Orders | `=Sales!B4` | |

| **MONTHLY** | | |
| This Month Revenue | `=SUMIFS(Sales!E2:E1000,Sales!B2:B1000,">=2026-01-01",Sales!B2:B1000,"<2026-02-01")` | |
| This Month Profit | `=SUMIFS(Sales!N2:N1000,Sales!B2:B1000,">=2026-01-01",Sales!B2:B1000,"<2026-02-01")` | |

**Dashboard Formatting:**
- Make "METRICS" header bold and gray background
- Make "TOTAL PROFIT" row bold with a light green background
- Make the profit margin cell show green for >20%, yellow for 10-20%, red for <10%

---

## Phase 6: Settings Tab

Reference information for your fees and instructions.

**Layout:**

| A | B | C |
|---|---|---|
| **FEE SETTINGS** | | |
| Etsy Transaction Fee | 6.5% | `=0.065` |
| Payment Processing | 3% + $0.25 | `=(E2*0.03)+0.25` |
| | | |

| **INSTRUCTIONS** | |
|---|---|
| 1. Add products in Products tab | |
| 2. Record sales in Sales tab | |
| 3. Costs auto-populate from Products | |
| 4. View Dashboard for metrics | |

---

## Phase 7: Make It Look Professional

**Color Scheme:**
- Primary: #1a1a1a (dark gray)
- Accent: #34D399 (green for profit)
- Warning: #FBBF24 (yellow)
- Danger: #EF4444 (red)
- Background: #FFFFFF

**Apply like this:**
1. Select your header row → fill color → #1a1a1a
2. Select total row → fill color → #34D399 (light green)
3. Select your data rows → alternating fill → #F9FAFB (very light gray)

---

## How to Use

1. **Add products** to the Products tab (name must match exactly what you'll type in Sales)
2. **Record sales** in the Sales tab:
   - Date (or use auto-date)
   - Order # (optional)
   - Item (MUST match Products tab exactly)
   - Quantity
   - Sale Price
   - Shipping charged
3. **Everything else auto-calculates**
4. **Check Dashboard** for your profit summary

---

## Troubleshooting

**#N/A error in Material/Supply columns:**
→ The item name in Sales doesn't match Products exactly. Check spelling.

**Negative profit:**
→ You're selling below cost. Check your COGS numbers.

**Numbers show as text:**
→ Remove any $ signs or commas in your input numbers.

---

## Ready to Sell?

This template is professional enough to sell. To package it:

1. Test all the formulas with fake data
2. Add 3-5 example products in Products tab
3. Add 5-10 example sales in Sales tab
4. Clear the Dashboard (keep formulas)
5. Save as a "Template" - users will make a copy
6. List on Gumroad ($19-24) with instructions

---

*Created with Ron - Your AI Business Assistant*