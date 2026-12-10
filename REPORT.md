**PROCUREMENT SPEND ANALYSIS**

**ABC Classification & Market Segmentation**

Dataset: UCI / Kaggle UK E-Commerce Retail Transactions

Period: December 2010 – December 2011

**Prepared by: Dhanush Rathnashekar**

Supply Chain Analyst | Portfolio Project

July 2026

## **1. Executive Summary**

This report presents a procurement spend analysis of a UK-based online retail business covering 541,909 transaction records from December 2010 to December 2011. The analysis applies the ABC classification methodology — a widely used procurement prioritisation framework — to segment the product catalogue and geographic markets by spend contribution.

The objective is to identify which products and markets warrant the most procurement attention, enabling more strategic sourcing decisions, contract prioritisation, and resource allocation.

| **Metric** | **Value** |
| --- | --- |
| **Total Spend** | £10,666,685 |
| **Total Invoices** | 19,960 |
| **Total SKUs Analysed** | 4,161 |
| **Markets Covered** | 38 Countries |
| **Analysis Period** | Dec 2010 – Dec 2011 |
| **Data Source** | UCI / Kaggle UK E-Commerce |

Key findings at a glance:

- 837 SKUs (20.1% of catalogue) account for 80% of total product spend — the critical Class A tier for procurement focus.

- 2,301 SKUs (55.3% of catalogue) contribute only 5% of spend — significant rationalisation opportunity.

- The United Kingdom alone drives 84.6% of total spend, indicating high geographic concentration.

- 5 international markets — Netherlands, EIRE, Germany, France, and Australia — account for a further 10.7% of spend.

## **2. Methodology**

### **2.1 ABC Classification Framework**

ABC analysis is a demand and spend segmentation technique derived from the Pareto principle (80/20 rule). Items are ranked by total spend contribution and classified into three tiers:

| **Class** | **Spend Threshold** | **Management Approach** |
| --- | --- | --- |
| **A** | Top 80% of cumulative spend | Highest priority — strategic sourcing, tight controls, frequent review |
| **B** | Next 15% (80–95%) | Medium priority — standard PO process, periodic review |
| **C** | Bottom 5% (95–100%) | Low priority — simplified procurement, blanket or consolidated orders |

### **2.2 Data Preparation**

The raw dataset contained 541,909 rows. The following cleaning steps were applied before analysis:

- Removed rows with negative or zero Quantity (returns and cancellations) — these are not procurement spend events.

- Removed rows with negative or zero Unit Price — invalid pricing records.

- Removed rows with missing Product Description — 1,454 rows excluded.

- Computed Spend Value = Quantity × Unit Price for each line item.

- Aggregated spend by StockCode + Description for product-level analysis, and by Country for market-level analysis.

Post-cleaning dataset: 397,884 rows used for analysis, covering 4,161 unique SKUs and 38 countries.

### **2.3 Classification Logic**

Items were ranked in descending order of total spend. Cumulative spend percentage was calculated across all items. Classification was assigned based on where each item's cumulative contribution crossed the 80% and 95% thresholds. For country-level analysis, the classification threshold was evaluated on the previous item's cumulative percentage to correctly assign the single item that crosses the 80% boundary (United Kingdom).

## **3. Product ABC Analysis**

### **3.1 Summary by Class**

| **Class** | **# SKUs** | **% of SKUs** | **Total Spend** | **% Spend** | **Procurement Strategy** |
| --- | --- | --- | --- | --- | --- |
| **A** | 837 | 20.1% | £8,532,916 | 80.0% | Highest value. Tightest controls, strategic sourcing, frequent performance reviews. |
| **B** | 1,023 | 24.6% | £1,599,899 | 15.0% | Medium value. Moderate controls, periodic review, standard PO process. |
| **C** | 2,301 | 55.3% | £533,870 | 5.0% | Lowest value. Simplified procurement, blanket orders, bulk buying. |

### **3.2 Key Observations**

- Class A contains 837 SKUs — just 20.1% of the catalogue — but drives £8.53M or 80% of total spend. These products represent the highest procurement value and require the most rigorous supplier management.

- Class B adds 1,023 SKUs contributing a further £1.60M (15% of spend). These items sit in the mid-tier and benefit from standard procurement controls with periodic review.

- Class C is the largest segment by item count — 2,301 SKUs or 55.3% of the catalogue — yet contributes only £533,870 (5% of spend). This represents a significant administrative burden relative to financial impact.

- The top 10 SKUs alone account for over £1.19M in spend — approximately 11% of total spend from just 0.24% of the catalogue.

### **3.3 Top 10 Products by Spend**

| **Rank** | **Product Description** | **Total Spend** | **Class** |
| --- | --- | --- | --- |
| 1 | DOTCOM POSTAGE | £206,249 | **A** |
| 2 | REGENCY CAKESTAND 3 TIER | £174,485 | **A** |
| 3 | PAPER CRAFT , LITTLE BIRDIE | £168,470 | **A** |
| 4 | WHITE HANGING HEART T-LIGHT HOLDER | £104,340 | **A** |
| 5 | PARTY BUNTING | £99,504 | **A** |
| 6 | JUMBO BAG RED RETROSPOT | £96,635 | **A** |
| 7 | RABBIT NIGHT LIGHT | £90,744 | **A** |
| 8 | MEDIUM CERAMIC TOP STORAGE JAR | £87,508 | **A** |
| 9 | POSTAGE | £84,716 | **A** |
| 10 | LUNCH BAG RED RETROSPOT | £80,913 | **A** |

*Note: **"**DOTCOM POSTAGE**"** and **"**POSTAGE**"** appearing in the top 10 indicate that shipping and handling charges are embedded within the product transaction data. These should be reviewed separately in a real procurement context as they represent logistics cost rather than goods spend.*

## **4. Country / Market ABC Analysis**

### **4.1 Summary by Class**

| **Class** | **# Markets** | **% of Markets** | **Total Spend** | **% Spend** | **Markets** |
| --- | --- | --- | --- | --- | --- |
| **A** | 1 | 2.6% | £9,025,222 | 84.6% | United Kingdom |
| **B** | 5 | 13.2% | £1,146,004 | 10.7% | Netherlands, EIRE, Germany, France, Australia |
| **C** | 32 | 84.2% | £495,459 | 4.6% | Spain, Switzerland, Belgium, Sweden + 28 others |

### **4.2 Key Observations**

- The United Kingdom is the sole Class A market, contributing £9.03M — 84.6% of total spend. This represents an extreme geographic concentration that creates supply chain vulnerability if domestic logistics or supplier networks are disrupted.

- Five Class B markets — Netherlands, EIRE, Germany, France, and Australia — collectively contribute £1.15M (10.7% of spend). These are established international markets with sufficient spend to justify dedicated procurement and logistics arrangements.

- The remaining 32 Class C markets contribute only £495,459 (4.6% of spend) across a wide range of countries. Serving these markets through consolidated shipments or third-party distributors is typically more cost-effective than dedicated supply chain investment.

- The top 5 countries alone account for 94.1% of total spend — a highly skewed distribution that is consistent with typical retail export patterns.

## **5. Procurement Recommendations**

Based on the ABC classification findings, the following procurement strategies are recommended:

| **Segment** | **Recommendation** |
| --- | --- |
| **Class A Products (837 SKUs)** | Negotiate long-term contracts with volume commitments. Implement vendor scorecards tracking OTD, quality, and price. Review monthly. Dual-source critical items to reduce supply risk. |
| **Class B Products (1,023 SKUs)** | Apply standard PO process with quarterly reviews. Monitor for spend migration into Class A. Consider framework agreements for high-frequency B items. |
| **Class C Products (2,301 SKUs)** | Consolidate orders to reduce transaction costs. Evaluate SKU rationalization — 55% of catalog drives only 5% of spend. Use blanket orders or procurement cards. |
| **Class A Markets (UK)** | Strengthen logistics infrastructure and supplier proximity. Invest in demand forecasting tools. Monitor concentration risk — 84.6% dependence on a single market. |
| **Class B Markets (5 countries)** | Develop dedicated supplier networks in Netherlands, EIRE, Germany, France, Australia. Standardize logistics lanes. Target for growth to reduce UK concentration. |
| **Class C Markets (32 countries)** | Serve via consolidated shipments or third-party distributors. Avoid dedicated logistics investment until spend justifies it. Reassess annually. |

### **5.1 SKU Rationalisation Opportunity**

With 2,301 Class C SKUs contributing just 5% of spend, there is a strong case for a structured SKU rationalisation programme:

- Identify Class C items with no orders in the last 6 months — candidates for discontinuation.

- Consolidate similar Class C items to reduce catalogue complexity and procurement overhead.

- Redirect procurement resources saved from C-class management toward strengthening Class A supplier relationships.

### **5.2 Geographic Concentration Risk**

The 84.6% spend concentration in the United Kingdom presents a strategic risk. Recommended mitigations include:

- Develop Class B markets (Netherlands, EIRE, Germany, France, Australia) as secondary revenue and supply bases.

- Establish contingency sourcing arrangements outside the UK for critical Class A products.

- Track market mix quarterly to monitor whether international markets are growing as a proportion of total spend.

## **6. Limitations & Assumptions**

| **Limitation** | **Detail** |
| --- | --- |
| **No cost price data** | Spend calculated as Quantity × Unit Price (revenue proxy). True procurement cost data was not available in the dataset. |
| **Customer ID gaps** | 135,080 rows (24.9%) had missing Customer IDs. These were retained for product-level analysis as spend values were complete. |
| **Returns excluded** | Negative quantity and price rows (cancellations/returns) were excluded from analysis to avoid distorting spend figures. |
| **Single-country bias** | 84.6% of spend is UK-based, which limits the value of country-level segmentation for international procurement strategy. |

## **7. Tools & Deliverables**

This analysis was conducted using the following tools:

- Python (Pandas) — data cleaning, aggregation, and ABC classification logic.

- Microsoft Excel (openpyxl) — structured workbook with four sheets: Raw Data, Product ABC, Country ABC, and Summary Dashboard.

- Excel workbook includes color-coded ABC classifications, formatted summary tables, and key insight callouts.

Deliverables produced:

- This written report (PDF/DOCX).

- Excel workbook: Procurement_Spend_ABC_Analysis.xlsx — containing cleaned data, full ABC-classified tables for both products and countries, and a summary dashboard.

## **8. Conclusion**

This procurement spend analysis demonstrates the application of the ABC classification framework to a real-world e-commerce retail dataset containing over 540,000 transaction records. The analysis reveals a clear Pareto pattern: a small fraction of the product catalogue and a single dominant market drive the vast majority of spend.

The practical implication for procurement teams is straightforward: resources, controls, and supplier relationships should be weighted heavily toward Class A items and markets, while Class C items are managed through simplified, low-touch procurement processes to reduce administrative overhead.

For a retail business of this profile, the priority actions are:

- Formalise strategic sourcing contracts for the top 837 Class A SKUs.

- Implement vendor performance scorecards for suppliers of Class A products.

- Initiate a SKU rationalisation review for Class C products (2,301 items, 5% of spend).

- Develop dedicated logistics and supplier networks in the 5 Class B international markets.

- Monitor UK spend concentration and set a strategic target to grow the international share.

*— End of Report —*

Procurement Spend Analysis — Dhanush Rathnashekar  |  Page  of