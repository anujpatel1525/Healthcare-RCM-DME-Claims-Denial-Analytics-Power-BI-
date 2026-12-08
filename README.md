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

End-to-End Power BI Workflow1. Data Ingestion & Cleaning (Power Query)Imported the raw DME claims dataset into Power BI Desktop as the base staging query.
Standardized data types across all fields—ensuring currency columns (Net Revenue, Net Loss) and claim dates parsed cleanly without locale or formatting errors.
Audited categorical fields (State, Classification, Order Type, Referral Source, Denial Code) to handle nulls, trim trailing spaces, and eliminate inconsistent naming before modeling.
2. Query Referencing & Star Schema Design

Rather than leaving the dataset as a single flat table, I normalized the model into a Star Schema to improve report performance, simplify DAX, and keep slicers clean
:Query Referencing: Used Power Query's Reference feature (instead of Duplicate) to branch off lookup tables from the cleaned base query. 
This keeps a single source of truth so any upstream cleaning automatically propagates downstream without reloading the raw file multiple times.
Dimension Tables: Built dedicated lookup tables for key reporting attributes—such as Date, Referral Sources, Denial Codes, Geography (State), and Order Classification—by isolating the required columns and removing duplicates to enforce unique primary keys.
Fact Table: Stripped redundant descriptive columns from the main transactional table, keeping only quantitative metrics (Billed Claims, Paid Claims, Denials, Net Revenue, Net Loss) and the foreign keys needed to link back to each dimension.
Date Table Engineering: Bypassed CALENDARAUTO() (which pulled irrelevant future/past years into the model) and built a controlled Date table aligned strictly to the claims period. Mapped month names to a numeric Month Index using Sort by Column to fix alphabetical sorting and keep multi-year timelines accurate.
3. Relationships & Referential Integrity
Linked every Dimension table to the central Fact table in the Model View using One-to-Many (1:*) cardinality.
Configured single-direction cross-filtering (Dimension $\rightarrow$ Fact) to prevent ambiguous filter paths and keep cross-highlighting predictable across all visuals.
Validated key alignment across tables to maintain referential integrity, ensuring no mismatched keys caused (Blank) entries in slicers or top-5 bar charts.
4. DAX & KPI DevelopmentBuilt explicit DAX measures over the Fact table to power dynamic filtering across every visual:Volume Metrics:
Billed Claims (551), Paid Claims (408), and Total Denials (89).
Financial Metrics: Net Revenue ($109.60K) and Net Loss ($35.35K) to isolate revenue leakage directly tied to unpaid and denied claims.
5. Visual Architecture & Semantic Styling16:9 Executive Layout: Designed for widescreen viewing with a clear top-down hierarchy—brand header and compact dropdown slicers (Date, State, Classification, Order Type) along the top, KPI cards directly beneath, monthly waterfall and trend comparisons in the middle, and operational breakdowns (Top 5 Referral Sources, Top 5 Denial Codes, Top 5 Paying States) along the bottom.
Intentional Color Coding: Applied consistent visual semantics—pairing green and neutral tones with Paid Claims and Net Revenue, while reserving red exclusively for Net Loss so financial leakage stands out immediately.
Tools & Skills Highlighted: Power BI • Power Query (Referencing & ETL) • Star Schema Data Modeling • DAX • Healthcare DME / RCM Analytics
5. Iterative Refinement & Semantic Styling
Slicer Optimization: Rebuilt clunky list slicers into clean, uniform dropdown menus to maximize canvas space for data visuals.

Intentional Color Coding: Applied executive color standards so visuals communicate performance instantly—using positive green and neutral dark tones for Paid Claims and Net Revenue, while reserving red strictly for Net Loss and denial-driven revenue leakage.
