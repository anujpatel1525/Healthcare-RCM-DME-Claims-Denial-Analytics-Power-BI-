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


...........................
Data Sourcing & Domain Design
..........................


Because live US healthcare billing records contain Protected Health Information (PHI) governed by HIPAA regulations, real patient or claim data cannot be used in a public portfolio. Instead, I leveraged hands-on industry experience in US Durable Medical Equipment (DME) operations and Referral Management to architect a realistic, HIPAA-safe synthetic dataset for a fictional provider (Apex Care DME).

Operational Schema: Modeled the dataset around real-world US DME billing systems and workflows, capturing essential revenue cycle attributes including claim dates, states, order types, equipment classifications, referral sources, claim statuses (Billed, Paid, Denied), standard denial codes, and dollar-value revenue vs. loss.

Realistic Business Dynamics: Built natural healthcare revenue cycle patterns into the data—such as varying reimbursement rates across states, concentrated denial reasons, and recurring referral partners—so the dashboard surfaces genuine operational insights rather than flat, random numbers.

................End-to-End Power BI Workflow..................

1. Data Ingestion & Cleaning (Power Query)
Imported the raw claims dataset into Power BI Desktop and validated column schemas, ensuring numeric currency fields (Net Revenue, Net Loss) and claim dates were typed accurately.

Checked for null values, formatting inconsistencies, and text mismatches across categorical fields like State, Classification, Order Type, and Denial Codes to prevent blank or fragmented groupings in visuals.

2. Data Modeling & Date Table Engineering
Replaced Default Date Behavior: Avoided relying on CALENDARAUTO(), which pulled unwanted out-of-range years into the model, and instead configured a controlled Date hierarchy aligned strictly to the active claims period.

Fixed Chronological Sorting: Resolved Power BI’s default alphabetical month-sorting issue (where months like October sort ahead of January) by mapping month names to a numeric Month Index (Sort by Column), ensuring all time-series axes flow cleanly from January through December without merging separate years on the same axis.

3. DAX & KPI Development
Created core Revenue Cycle Management (RCM) measures to drive executive-level tracking and dynamic cross-filtering:

Volume Metrics: Billed Claims (551), Paid Claims (408), and Total Denials (89).

Financial Impact: Net Revenue ($109.60K) and Net Loss ($35.35K) to quantify direct financial leakage from unpaid and denied claims.

4. Visual Architecture & Executive Layout
16:9 Widescreen Executive Grid: Structured the report specifically for laptop and widescreen monitors using a top-down visual hierarchy:

Top Bar (Navigation & Context): Brand logo, report title, and compact dropdown slicers (Date, State, Classification, Order Type) for frictionless multi-dimensional filtering.

KPI Strip: High-visibility cards summarizing headline billing volume, revenue, and loss at a glance.

Middle Layer (Trend & Variance Analysis): A monthly waterfall chart paired with a multi-line trend chart comparing Billed Claims, Paid Claims, and Denials over time to expose seasonal dips and processing bottlenecks.

Bottom Layer (Root-Cause Breakdown): Three focused operational bar charts—Top 5 Referral Sources, Top 5 Denial Codes, and Top 5 Paying States—allowing leadership to pinpoint exactly which denial codes to appeal and which markets drive collections.

5. Iterative Refinement & Semantic Styling
Slicer Optimization: Rebuilt clunky list slicers into clean, uniform dropdown menus to maximize canvas space for data visuals.

Intentional Color Coding: Applied executive color standards so visuals communicate performance instantly—using positive green and neutral dark tones for Paid Claims and Net Revenue, while reserving red strictly for Net Loss and denial-driven revenue leakage.
