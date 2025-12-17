# Fama-French Three-Factor Model Replication – Tunisian Stock Market (BVMT)

This repository contains a full, reproducible implementation of the Fama–French three-factor model (MKT-RF, SMB, HML) applied to the Tunisian stock market (BVMT).

---

## Project Overview

The Capital Asset Pricing Model (CAPM) assumes that the market is the only source of systematic risk. However, empirical evidence shows that CAPM alone cannot fully explain cross-sectional variation in stock returns. The **Fama–French (1993) model** extends CAPM by adding:

- **SMB (Small Minus Big):** captures the size effect  
- **HML (High Minus Low):** captures the value effect  

This replication uses historical BVMT data to construct size–value portfolios, compute factor returns, and analyze factor behavior in an emerging market context. Notably, the results highlight **strong value (HML) premiums** in Tunisia during 2010–2019, consistent with patterns observed in other emerging markets.

---

## Data

Three main datasets are used in this project:

1. **returns_df** – Monthly stock returns for all firms in the sample. Prices are adjusted for outstanding shares changes and dividends.  
2. **monthly_market_caps** – Monthly market capitalizations for all listed stocks, computed as Price × Shares Outstanding.  
3. **book_value** – December book values for each firm, extracted from financial statements.  

Additionally, a dataset with **market returns** (Tunindex) and **risk-free rates** (TMM) is used for computing excess returns and factor construction.

---

## Methodology

1. **Size Classification** – Firms are sorted by market capitalization at the end of June each year:  
   - Small (S): market cap ≤ median  
   - Big (B): market cap > median  

2. **Value Classification** – Firms are sorted by book-to-market (B/M) ratio at the end of December of the previous year:  
   - Low (L): B/M < 30th percentile  
   - Medium (M): B/M 30–70th percentile  
   - High (H): B/M > 70th percentile  

3. **Portfolio Formation** – Combine size × value to form six portfolios: SL, SM, SH, BL, BM, BH. Portfolios can be **equal-weighted** or **value-weighted**.

4. **Factor Construction** – Compute the Fama–French factors:  

$$
\text{SMB}_t = \frac{1}{3} \Big[ (R_{SH,t} + R_{SM,t} + R_{SL,t}) - (R_{BH,t} + R_{BM,t} + R_{BL,t}) \Big]
$$

$$
\text{HML}_t = \frac{1}{2} \Big[ (R_{SH,t} + R_{BH,t}) - (R_{SL,t} + R_{BL,t}) \Big]
$$

5. **Analysis** – Compute cumulative returns for all factors and visualize trends over 2010–2019.

---
