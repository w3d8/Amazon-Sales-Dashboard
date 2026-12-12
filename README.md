# Amazon Sales Analysis Dashboard | Power BI

An interactive Power BI dashboard that analyzes **100,000 Amazon orders** (2020–2024) across five countries, six categories and ten brands: revenue, discounts, returns, customers, products and payment methods.

![Sales Overview](images/sales_overview.jpg)

## 👀 How to view it
- **Quick look:** see the two dashboard pages on this page.
- **Full report (PDF):** [Amazon_Sales_Analysis_Report.pdf](report/Amazon_Sales_Analysis_Report.pdf), with methodology, metrics, insights and recommendations.
- **Open the interactive dashboard** (needs [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), free, Windows):
  1. Click **Code → Download ZIP** on this page and extract it.
  2. Open `dashboard/Amazon_Sales_Analysis.pbit`.
  3. If Power BI can't find the data, choose **Transform data → Data source settings → Change Source** and select `data/Amazon.xlsx`, then click **Refresh**.

## 📊 Key numbers
| Metric | Value |
|---|---|
| Total revenue | 91.83M |
| Revenue before discount | 91.02M |
| Total discount | 6.78M (7.45%) |
| Revenue after discount | 84.24M |
| Total orders | 100K |
| Customers | 43.23K |
| Average order value | 918.26 |
| Delivered / Returned / Cancelled | 74.63% / 3.05% / 3.03% |

## 💡 Key insights
- **The US drives 70% of revenue** (64.31M); India is second with 15%.
- **Discounts cost 7.45% of gross sales** (6.78M).
- **Returns are not tied to one category:** every category loses 5.9%–6.3% of orders to returns and cancellations, so the cause is likely in the order process, not one product line.
- **Cards bring in more than half of revenue** (credit and debit cards, 50.66M).
- **Revenue is stable** across years (18.2M–18.5M per year) and months, with a dip in February (6.93M).

![Customer Insights](images/customer_insights.jpg)

## 🧩 Dashboard pages
| Page | What it shows |
|---|---|
| **Sales Overview** | Best-selling products, payment methods, total orders and revenue, top customers, a decomposition tree (country → category → brand → payment method) and monthly revenue |
| **Customer Insights** | Discount and order KPIs, returns and cancellations by category, revenue by brand (treemap), order status, revenue by country and top 5 cities |

Country and category slicers filter both pages.

## 🛠 What I did
- Loaded and typed the data in Power Query.
- Added calculated columns in DAX: revenue before discount, discount amount and revenue after discount.
- Built KPI cards, bar, column, line, donut and treemap charts, a decomposition tree and slicers.
- **Validated every figure against the raw data** and fixed visual-level filters that had been copied between visuals by mistake.

## 📁 Files
| Folder | Contents |
|---|---|
| `dashboard/` | Power BI template (`.pbit`) |
| `data/` | The dataset (`Amazon.xlsx`) |
| `report/` | Full project report (PDF) |
| `images/` | Dashboard screenshots |

## 📚 Data
A publicly available Amazon sales dataset from an online dataset platform, used for learning. It is not data provided by Amazon, and it has no cost or profit fields.

## 🧠 Skills
Power BI · Power Query · DAX · Data Validation · Data Visualization · Dashboard Design · Business Intelligence

## 👩‍💻 Author
Waad Alhamoud · [LinkedIn](https://www.linkedin.com/in/waad-alhamoud8/)
