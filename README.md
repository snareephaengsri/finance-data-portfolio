# Quantitative Finance & Data Analytics Portfolio

รวมโปรเจกต์ด้านการวิเคราะห์การลงทุน การบริหารความเสี่ยง และการสร้างแบบจำลองทางการเงินด้วย Python และ Excel

---

## Featured Projects

### 1. FAANG Portfolio Optimization (Modern Portfolio Theory)
**Tools:** `Python` `pandas` `NumPy` `PyPortfolioOpt` `Matplotlib`
* **Objective:** วิเคราะห์ผลตอบแทนและความผันผวนของหุ้นกลุ่ม FAANG (AAPL, AMZN, GOOGL, META, NFLX) ช่วงปี 2020–2023 เพื่อเปรียบเทียบกลยุทธ์พอร์ต Equally-Weighted, Minimum Volatility และ Maximum Sharpe Ratio ตามหลัก Mean-Variance Optimization (กำหนด Risk-Free Rate = 0%)
* **Key Results:**
  * พอร์ต **Maximum Sharpe Ratio** ให้ผลตอบแทนคาดหวัง **36.6%** ต่อปี ที่ระดับความผันผวน **23.0%** ต่อปี (ค่า **Sharpe Ratio = 1.59**)
  * สัดส่วนการลงทุนที่เหมาะสมที่สุดกระจุกตัวในหุ้นเติบโตที่มีประสิทธิภาพต่อความเสี่ยงสูงสุด 3 อันดับแรก ได้แก่ **AAPL (48.22%)**, **GOOGL (39.44%)** และ **AMZN (12.35%)** โดยตัดน้ำหนักของ META และ NFLX ออก (0.00%)

| Asset Ticker | Company | Optimal Weight (Max Sharpe) |
| :--- | :--- | :---: |
| **AAPL** | Apple Inc. | **48.22%** |
| **GOOGL** | Alphabet Inc. | **39.44%** |
| **AMZN** | Amazon.com, Inc. | **12.35%** |
| **META** | Meta Platforms, Inc. | 0.00% |
| **NFLX** | Netflix, Inc. | 0.00% |

* **Project File:** [คลิกเพื่อดูโค้ดและกราฟฉบับเต็ม](./01-faang-portfolio-optimization/faang_mvo_sharpe.ipynb)

<img width="1104" height="875" alt="faang_stock_prices" src="https://github.com/user-attachments/assets/25b643d7-9eaa-44cc-aa99-27b02f8880ce" />
<img width="3085" height="1134" alt="faang_chart" src="https://github.com/user-attachments/assets/013cbdeb-ce16-4f49-995e-1861793012df" />


### 2. CP ALL Equity Valuation, M&A & FP&A Financial Model (SET: CPALL)
**Tools:** `Microsoft Excel` `3-Statement Modeling` `DCF Valuation` `Sensitivity Analysis` `M&A Accretion/Dilution` `FP&A Variance`
* **Objective:** สร้างแบบจำลองทางการเงินแบบครบวงจร 6 โมดูลสำหรับ บมจ. ซีพี ออลล์ (CPALL) ครอบคลุมงบการเงินเชื่อมโยง 3 งบ (2026E–2030E), การประเมินมูลค่าด้วยวิธี DCF & Sensitivity Matrix, การวิเคราะห์ดีลควบรวมกิจการ (M&A Project Frost) และการวิเคราะห์ผลต่างงบประมาณ (FP&A Variance)

> [!IMPORTANT]
> **Valuation Verdict (Base Case):** ราคาเป้าหมายตามวิธี DCF อยู่ที่ **53.05 บาท/หุ้น** (เทียบกับราคาตลาด **51.00 บาท/หุ้น** คิดเป็น Implied Upside **+4.03%**) คำนวณที่ระดับ **WACC = 7.95%** และ Terminal Growth Rate **2.0%**

| Valuation & Deal Metric | Value | Notes / Methodology |
| :--- | :---: | :--- |
| **DCF Target Share Price** | **53.05 THB** | **+4.03% Upside** vs. Market Price (51.00 THB) |
| **PV of Stage 1 UFCF (2026E–2030E)** | 224,107 THB M | Discounted @ WACC 7.95% |
| **PV of Terminal Value (g = 2.0%)** | 730,198 THB M | Gordon Growth Method |
| **Implied Enterprise Value (EV)** | **954,305 THB M** | Implied EV / 2026E EBITDA = **10.65x** |
| **Less: Net Debt & NCI** | -477,714 THB M | Cash 53,207M - Debt 326,271M - CPAXT NCI 204,650M |
| **Implied Equity Value (Parent)** | **476,591 THB M** | 8,983.1M Diluted Shares (Implied 2026E P/E = **17.55x**) |
| **M&A Project Frost (2026E EPS)** | **+2.34% Accretive** | Pro-Forma EPS **3.09 THB** vs. Standalone **3.02 THB** |

* **Full Financial Model & Analysis:** [คลิกเพื่อดูตารางวิเคราะห์ฉบับเต็ม (6 โมดูล)](./02-second-project/README.md) | [ดาวน์โหลดไฟล์ Excel (.xlsx)](./02-second-project/Financial_Model_CPALL_2.xlsx)

