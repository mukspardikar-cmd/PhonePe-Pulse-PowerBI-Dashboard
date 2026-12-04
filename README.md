# 📊 PhonePe Pulse Data Visualization & Exploration (Power BI)

An interactive **Power BI geo-dashboard** that analyses PhonePe Pulse digital-payments data for India (2018–2022) and turns it into clear, filterable insights.

**Domain:** Fintech  |  **Tools:** Power BI Desktop · Power Query · DAX

---

## 📁 Repository contents

| File | Description |
|---|---|
| `PhonePe_Pulse_Dashboard.pbix` | Power BI report (open in Power BI Desktop) |
| `PhonePe_Pulse_Dashboard.pdf` | PDF export of all dashboard pages |
| `data/` | Dataset: 6 pre-processed CSV files |

### Dataset (6 CSV files in `data/`)
- `aggregated_transaction.csv`: state, year, quarter, transaction type, count, amount
- `aggregated_user.csv`: state, year, quarter, mobile brand, user count, share
- `map_transaction.csv`: district-level transaction count and amount
- `map_user.csv`: district-level registered users
- `top_transaction.csv`: top districts by transactions
- `top_user.csv`: top districts by registered users

---

## ⚙️ Approach

1. **Data cleaning (Power Query):** removed index columns, set data types, standardised state names for the map (e.g. `andhra-pradesh` → `Andhra Pradesh`), and created a Date column from year and quarter.
2. **Data model:** star schema with a `DimDate` calendar table and a `DimState` table (with a Region column), connected to all 6 fact tables with one-to-many relationships, so a single filter drives every visual.
3. **DAX measures (16):** Total Amount, Total Transactions, Registered Users, Avg Transaction Value, Amount per User, YoY % (amount, transactions, users), CAGR % (amount, transactions), Amount Share %, State Rank and Top N logic.
4. **Dashboard design:** 3 pages: Transactions, Users and Insights.

---

## ✨ Dashboard features

- 🗺️ **India geo map:** states coloured by transaction amount, with tooltips for amount, transactions and users
- 🎛️ **11 dropdown filters:** Year, Quarter, Year-Quarter, State, Region, Transaction Type, Mobile Brand, District, Top District, **Metric Selector** (field parameter) and **Top N**
- 📌 **KPI cards:** Total Amount, Total Transactions, Registered Users, Avg Transaction Value, YoY growth and CAGR
- 📊 Top states and top 10 districts (by transactions and by users)
- 📈 Quarterly transaction trend and registered-user growth
- 🍩 Transaction-type share and 🟩 mobile-brand share

---

## 💡 Key insights

1. **Massive growth:** transaction value rose from **₹1.6 lakh crore (2018) to ₹64.3 lakh crore (2022)**, a **CAGR of 150.8%**. Transaction count CAGR is **145.6%**.
2. **Growth is slowing:** YoY value growth fell from 286.7% (2019) to 85.7% (2022), so the market is maturing.
3. **South and West lead:** Telangana (13.6%), Maharashtra (12.2%), Karnataka (11.4%) and Andhra Pradesh (9.5%) hold about **47%** of total value.
4. **P2P drives value, merchants drive volume:** peer-to-peer payments are **80.1%** of value but 40.6% of count; merchant payments are **46.2%** of count but only 15.8% of value.
5. **Fastest-growing states (2018→22 CAGR):** Telangana (198%), Andaman & Nicobar (183%), Rajasthan (174%), Assam (164%), Madhya Pradesh (163%).
6. **Top districts:** Bengaluru Urban (₹7.8 lakh Cr) and Hyderabad (₹7.7 lakh Cr), followed by Pune and Jaipur.
7. **Users:** **43.4 crore** registered users by Q4 2022, led by Maharashtra, Uttar Pradesh and Karnataka.
8. **Devices:** Xiaomi, Samsung, Vivo and Oppo account for about **75%** of users.

### Recommendations
- Uttar Pradesh is #2 in users but #6 in value, so the focus should be on raising transactions per user there.
- Expand merchant onboarding in high-user states to grow merchant payment value.
- Target North-East and smaller states, which show high growth from a low base.

---

## ▶️ How to use
1. Download `PhonePe_Pulse_Dashboard.pbix`.
2. Open it in **Power BI Desktop** (free).
3. Use the dropdowns at the top of each page to filter the dashboard.

## 🎥 Demo video
_Link to be added._

---
*Data source: [PhonePe Pulse](https://github.com/PhonePe/pulse) (pre-processed dataset provided for the project).*
