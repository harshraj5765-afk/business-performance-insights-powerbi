# Swasti Store — E-Commerce Sales & Profit Analysis (Power BI)

An interactive Power BI dashboard built on order-level and product-detail transactional data (`Orders.csv` and `Details.csv`) to track state-level revenue, category profitability, monthly profit swings, and payment mode mix.

---

### Dashboard Views

**Executive Overview (`438K` Sales | `37K` Profit | `6K` Units Sold)**
![Main Dashboard](Screenshots/Dashboard.png)

**Category & Sub-Category Breakdown**
![Category Analysis](Screenshots/Dashboard1.png)

**Quarterly Performance Slice**
![Quarterly Analysis](Screenshots/Dashboard2.png)

---

### Data Model & Preparation
* **Relational Schema:** Joined `Orders.csv` (order date, customer name, state, city) with `Details.csv` (amount, profit, quantity, category, sub-category, payment mode) on `Order ID` in a one-to-many star relationship.
* **Power Query Cleaning:** Standardized order date formats, trimmed inconsistent state and category labels, checked for duplicate `Order ID` + `Sub-Category` line items, and extracted Month and Quarter columns for time-series slicing.
* **DAX Measures:** Built KPI cards and dynamic slicers for Total Sales (`438K`), Total Profit (`37K`), Overall Profit Margin (`8.45%`), Quantity Sold (`6K`), and Average Order Value (`121K` across customer/order groupings)—documented in [`dax_measures.md`](./dax_measures.md).

---

### Key Findings
* **Top-Line vs. Margin:** Across `438K` in total revenue and `6K` units sold, Swasti Store generated `37K` in net profit (`8.45%` overall margin).
* **Geographic Concentration:** **Maharashtra** led all states in total sales volume, followed by Madhya Pradesh and Uttar Pradesh.
* **Category & Sub-Category Drivers:** **Clothing** accounted for the highest unit volume sold, while high-ticket sub-categories (such as Printers and Bookcases) drove the largest share of net profit.
* **Seasonality & Mid-Year Losses:** Monthly profit peaked in **December** and **January**, whereas **June and July** recorded net negative profit—indicating margin erosion during mid-year discounting or low-volume periods.
* **Payment Behavior:** **Cash on Delivery (COD)** was the dominant payment method across orders, outpacing UPI, Debit Card, and Credit Card transactions.

---

### Recommendations
1. **Audit Mid-Year (June–July) Margin Leakage:** Review discounting and shipping costs on low-margin Clothing and Electronics SKUs during Q2–Q3 to prevent negative monthly profit.
2. **Incentivize Prepaid (UPI/Card) Checkout:** High COD share increases return-to-origin (RTO) risk; introduce small prepaid incentives on orders above average order value to shift payment mix away from COD.
3. **Prioritize Maharashtra & High-Margin Bundling:** Focus inventory allocation in Maharashtra and bundle high-margin sub-categories (Printers, Bookcases) with high-volume Clothing items.

---

### Limitations
* The dataset does not include return/cancellation flags or customer acquisition cost (CAC), so reported profit reflects gross order profit rather than post-return net profit.
