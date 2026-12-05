# 🏦 HDFC Bank — Banking Analytics Power BI Dashboard

✨ This interactive dashboard was built to bring key retail banking metrics—**Deposits vs Targets**, **Loan Portfolio**, and **Branch Performance**—together in one clean, decision-ready view.

---

## 🎯 What Is This Dashboard & Why Was It Built?

📊 Raw banking tables tell you what happened, but they rarely show *where* attention is needed right away. This report was designed to answer three everyday business questions at a glance:

* 💰 **Deposits vs Targets:** Are branches hitting their monthly deposit goals, and which products or periods are driving the gap?
* 📑 **Loan Portfolio:** How big is the active loan book, how steady are EMI collections, and what is the current NPA percentage?
* 🏢 **Branch Performance:** Which branches generate the highest transaction volume and value, and how is activity trending over time?

---

## 🗂️ Data Model & Tables

🔗 The report uses a star-schema style model connecting **Fact** tables with **Dimension** tables:

* 📌 **Fact Tables:** `FactTransactions`, `FactLoanRepayments`, `BranchDepositTargets`
* 🧩 **Dimension Tables:** `DimAccount`, `DimBranch`, `DimDate`, `DimProduct`

> 💡 **Note:** Since certain dimension tables contain generic headers (`Column1` through `Column5`), visuals and measures are mapped directly to the active keys and available fields so the report stays fast, clean, and reliable.

---

## 🧮 Key DAX Measures

⚡ All core KPIs are powered by custom DAX measures:

* 💵 `Total Deposits` — Total deposit amount collected across accounts
* 🎯 `Deposit Target` — Planned deposit target by branch and period
* 📈 `Achievement %` — Percentage of deposit target achieved (`%`)
* 🏛️ `Total Loan Book` — Total outstanding loan portfolio value
* ✅ `Active Loans` — Count of currently active loan accounts
* 💳 `EMI Collection` — Total EMI repayments collected
* ⚠️ `NPA %` — Non-Performing Assets as a percentage of the loan book (`%`)
* 🏪 `Total Branches` — Distinct count of operating branches
* 🔄 `Total Transactions` — Total number of banking transactions
* 📊 `Avg Transaction Value` — Average value per transaction

---

## 🖥️ Dashboard Pages Overview

1. 💰 **Deposits vs Targets:** Features 4 KPI cards alongside Clustered Column, Line, Donut, and Matrix visuals to track deposit growth against targets.
2. 📑 **Loan Portfolio:** Highlights Loan Book, Active Loans, EMI Collection, and NPA % using Treemap, Stacked Bar, Line, Donut, and Matrix visuals.
3. 🏢 **Branch Performance:** Tracks branch reach, transaction volume, and average ticket size through Line, Donut, Clustered Bar, and Matrix visuals.

---

## 🧭 Navigation & Usage

* 🔘 **Page Navigation:** Every page includes dedicated navigation buttons to switch smoothly between **Deposits vs Targets**, **Loan Portfolio**, and **Branch Performance**.
* 🖱️ **Desktop Tip:** Hold `Ctrl + Click` on any navigation button in Power BI Desktop to jump between pages, and press `Ctrl + S` to save changes.
*
