# Healthcare-RCM-DME-Claims-Denial-Analytics-Power-BI-
An interactive Power BI executive dashboard designed for a Durable Medical Equipment (DME) provider to monitor claims lifecycle performance, track revenue leakage, and pinpoint the root causes of claim denials. Features dynamic filtering by date, state, classification, and order type to turn raw billing data into actionable revenue cycle insights.

Descrition 

 In the Durable Medical Equipment (DME) industry, unaddressed claim denials directly erode margins and stall cash flow. This end-to-end Power BI dashboard was built for Apex Care DME to give leadership a centralized, real-time view of billing health, reimbursement trends, and financial leakage.

Key Metrics Tracked

Billed Claims: 551

Paid Claims: 408

Total Denials: 89

Net Revenue: $109.60K

Net Loss: $35.35K

Dashboard Features & Business Insights

Executive KPI Overview: Instant top-level visibility into claim volume, collection performance, and dollar-value losses.

Interactive Slicers: Multi-dimensional filtering across Date, State, Classification, and Order Type for targeted operational drill-downs.

Revenue & Claims Trends: A monthly waterfall chart and trend line comparing billed vs. paid claims over time to spot seasonal dips and billing bottlenecks.

Root-Cause & Geographic Analysis: Dedicated breakdowns of the Top 5 Denial Codes, Top 5 Referral Sources, and Top 5 Paying States to help teams prioritize appeals, educate high-volume referral partners, and focus on top-performing markets.

Tools & Skills Used

Power BI • DAX • Data Modeling • Healthcare / DME Analytics • Executive Dashboard Design


# Apex Care DME — Executive Claims & Denial Performance Dashboard

## 📌 Project Overview
* Built an interactive Power BI executive dashboard for **Apex Care DME** (a simulated US Durable Medical Equipment provider) to monitor claims lifecycle performance, revenue leakage, and denial root causes.
* Designed to help healthcare leadership quickly identify financial bottlenecks, track collection trends, and prioritize claim appeals.

---

## 🏥 Data Sourcing & Domain Design
*Because live US healthcare billing records contain Protected Health Information (PHI) governed by HIPAA regulations, real patient or claim data cannot be used in a public portfolio. Instead, I leveraged hands-on industry experience in US Durable Medical Equipment (DME) operations and Referral Management to architect a realistic, HIPAA-safe synthetic dataset for a fictional provider (Apex Care DME).
**Real-World Industry Modeling:** Leveraged hands-on experience in US Durable Medical Equipment (DME) operations and Referral Management to design a realistic mock dataset reflecting actual billing workflows.
 **Business Realism:** Structured around real DME attributes—states, order types, equipment classifications, referral partners, claim statuses, standard denial codes, and financial outcomes—to produce actionable revenue cycle patterns rather than random noise.

---

## 📊 Key Metrics Tracked
* **Billed Claims:** 551
* **Paid Claims:** 408
* **Total Denials:** 89
* **Net Revenue:** $109.60K
* **Net Loss:** $35.35K

---

## ⚙️ End-to-End Power BI Workflow

### 1. Data Ingestion & Cleaning (Power Query)
* Imported raw claims data as a single staging query and validated data types across currency (`Net Revenue`, `Net Loss`) and date columns.
* Standardized text formatting, trimmed whitespace, and resolved null or inconsistent categorical values across `State`, `Classification`, `Order Type`, `Referral Source`, and `Denial Code`.

### 2. Query Referencing & Star Schema Modeling
* **Query Referencing:** Used Power Query **Reference** (instead of Duplicate) to build lookup tables directly from the cleaned base query, maintaining a single source of truth without reloading source data.
* **Dimension Tables:** Created dedicated lookup tables for `Date`, `State`, `Classification`, `Order Type`, `Referral Sources`, and `Denial Codes` by isolating attributes and removing duplicates to enforce unique primary keys.
* **Fact Table:** Stripped redundant descriptive text from the main transactional table, retaining only quantitative metrics and foreign keys for optimal memory and query performance.

### 3. Relationships & Referential Integrity
* Connected all Dimension tables to the central Fact table using **One-to-Many (`1:*`)** relationships.
* Enforced **single-direction cross-filtering** (`Dimension -> Fact`) to avoid ambiguous filter paths and keep cross-highlighting accurate.
* Validated primary/foreign key alignment across tables to maintain **referential integrity** and eliminate `(Blank)` values in slicers and visuals.

### 4. Date Table Engineering & DAX
* Replaced default `CALENDARAUTO()` behavior (which introduced out-of-range years) with a controlled Date table aligned strictly to the claims timeline.
* Fixed alphabetical month sorting by mapping month names to a numeric Month Index via **Sort by Column**, ensuring chronological accuracy across multiple years.
* Authored explicit DAX measures to dynamically calculate claim volumes, paid counts, denial counts, net revenue, and net loss under any filter context.

### 5. Dashboard Layout & Executive Styling
* **Top-Down 16:9 Grid:** Placed brand identity and compact **dropdown slicers** (`Date`, `State`, `Classification`, `Order Type`) along the top for clean multi-dimensional filtering.
* **KPI Strip:** Positioned headline metric cards directly below the filters for immediate executive visibility.
* **Trend Analysis:** Paired a monthly denied-claims waterfall chart with a multi-line claims trend chart to expose seasonal drops and processing spikes.
* **Root-Cause Breakdowns:** Added focused bar charts for **Top 5 Referral Sources**, **Top 5 Denial Codes**, and **Top 5 Paying States**.
* **Semantic Color Coding:** Applied green and neutral tones to positive metrics (`Paid Claims`, `Net Revenue`) while reserving red strictly for `Net Loss` to draw instant attention to revenue leakage.

---

## 🛠️ Tools & Skills Demonstrated
* **BI & Visualization:** Power BI Desktop, Executive Dashboard Design
* **ETL & Modeling:** Power Query (Referencing, Cleaning), Star Schema Architecture, `1:*` Relationships
* **Analytics & Calculations:** DAX Measures, Time-Series Sorting, Root-Cause Analysis
* **Domain Knowledge:** US Healthcare Revenue Cycle Management (RCM), DME Billing & Denials

---
5. Iterative Refinement & Semantic Styling
Slicer Optimization: Rebuilt clunky list slicers into clean, uniform dropdown menus to maximize canvas space for data visuals.

Intentional Color Coding: Applied executive color standards so visuals communicate performance instantly—using positive green and neutral dark tones for Paid Claims and Net Revenue, while reserving red strictly for Net Loss and denial-driven revenue leakage.
