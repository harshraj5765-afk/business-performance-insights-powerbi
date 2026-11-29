# DAX Measures & Data Model Logic

Measures created for the **Swasti Store E-Commerce Sales Dashboard** (`Orders.csv` joined to `Details.csv` on `Order ID`).

---

### Core KPI Card Measures

    Total Sales = SUM(Details[Amount])

    Total Profit = SUM(Details[Profit])

    Total Quantity = SUM(Details[Quantity])

    Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)

    Total Orders = DISTINCTCOUNT(Orders[Order ID])

    Average Order Value (AOV) = DIVIDE([Total Sales], [Total Orders], 0)

---

### Time-Intelligence & Profitability Diagnostics

    Previous Month Profit = 
    CALCULATE(
        [Total Profit],
        DATEADD('Date'[Date], -1, MONTH)
    )

    MoM Profit Change = [Total Profit] - [Previous Month Profit]

    Loss-Making Orders = 
    CALCULATE(
        [Total Orders],
        Details[Profit] < 0
    )

    Loss-Making Order % = DIVIDE([Loss-Making Orders], [Total Orders], 0)

    COD Order Share % = 
    DIVIDE(
        CALCULATE([Total Orders], Details[PaymentMode] = "COD"),
        [Total Orders],
        0
    )
