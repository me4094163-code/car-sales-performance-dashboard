# car-sales-performance-dashboard
Interactive Power BI dashboard analyzing 25K car sales (515M total revenue, 20.56K avg price) across manufacturers, fuel types, top-selling models, and manufacturing year pricing trends with dynamic DAX KPIs.
# 🚗 Car Sales Performance Dashboard

## 📌 Project Overview

This interactive **Power BI** dashboard analyzes automotive sales performance across **25K vehicles** generating **515M in total revenue**. It delivers clear visibility into manufacturer revenue versus pricing positioning, fuel-type demand distribution, top-selling car models, and vehicle price depreciation across manufacturing years—complete with dynamic **Fuel Type** and **Manufacturer** slicers.

## 🖼️ Dashboard Preview

![Car Sales Performance Dashboard](./car_sales_performance_dashboard.png)

> *Note: Make sure your dashboard screenshot is named `car_sales_performance_dashboard.png` in the repository root, or replace the link above with a GitHub-hosted image URL.*

## 🎯 Key Performance Indicators (KPIs)

| Metric | Value | Description |
| :--- | :--- | :--- |
| **Total Cars Sold** | **25K** | Total volume of vehicles sold across all manufacturers and fuel types. |
| **Total Revenue** | **515M** | Cumulative sales revenue generated across the entire vehicle portfolio. |
| **Avg Price** | **20.56K** | Mean selling price per vehicle across all models and years. |
| **Avg Mileage** | **85.33K** | Average accumulated mileage of sold vehicles. |
| **Avg Engine Size** | **1.83** | Average engine displacement across the fleet. |

## 🎛️ Interactive Features & Slicers

The top navigation bar provides instant cross-filtering across all KPI cards and visuals:

* **Fuel Type Slicer:** Filter performance by `Diesel`, `Hybrid`, or `Petrol`.
* **Manufacturer Slicer:** Drill down into individual brands: `BMW`, `Ford`, `Porsche`, `Toyota`, and `VW`.

## 📈 Visual Breakdown & Key Insights

### 1. Total Revenue and Average Price by Manufacturer *(Line & Clustered Column Chart)*

| Manufacturer | Total Revenue | Average Price | Market Positioning |
| :--- | :--- | :--- | :--- |
| **Toyota** | **135M** | **21K** | Top revenue leader driven by strong volume and mid-range pricing. |
| **Ford** | **108M** | **15K** | High-volume, budget-friendly mass-market performer. |
| **BMW** | **104M** | **34K** | Strong premium revenue balancing high unit price with solid demand. |
| **VW** | **101M** | **15K** | Competitive volume driver closely matching Ford's pricing tier. |
| **Porsche** | **67M** | **39K** | Highest average selling price (luxury niche) with lower overall sales volume. |

* **Volume vs. Margin Contrast:** **Toyota** leads total revenue (`135M`) at a moderate average price (`21K`), whereas **Porsche** commands the highest average price (`39K`) but records the lowest total revenue (`67M`) due to lower unit volume.

### 2. Total Cars Sold and Total Revenue by Fuel Type *(Donut Chart)*

* **Petrol Dominance:** **Petrol** vehicles account for nearly half of total sales at **49.45%**.
* **Alternative & Diesel Split:** **Diesel** represents **26.75%** of total sales, while **Hybrid** vehicles capture a substantial **23.81%** market share.

### 3. Top 5 Models *(Clustered Column Chart)*

Sales volume is tightly distributed across the top five models, led by **Ford Mondeo**:

1. **Mondeo** — `2.6K` units
2. **RAV4** — `2.5K` units
3. **Passat** — `2.5K` units
4. **Focus** — `2.4K` units
5. **Golf** — `2.3K` units

### 4. Average Price by Year of Manufacture *(Area Chart)*

* **Strong Depreciation Curve:** Average vehicle price rises steeply with newer manufacturing years—staying below `10K` for vehicles built before `2000`, climbing steadily between `2000` and `2015`, and surging sharply toward `~60K` for the newest models (`2020–2022`).

## 💡 Business Recommendations

1. **Expand Hybrid Inventory for Top Volume Brands:** With **Hybrid** already capturing nearly a quarter (`23.81%`) of total sales and **Toyota (RAV4)** leading revenue, prioritize stocking newer hybrid models to capture growing eco-conscious demand.
2. **Tailor Pricing & Financing by Brand Tier:** Offer competitive financing packages for luxury/premium brands (**Porsche** at `39K` avg and **BMW** at `34K` avg) to boost conversion, while emphasizing bundled value and warranty perks for high-volume brands (**Ford** and **VW** at `15K` avg).
3. **Optimize Stock Around High-Turnover Models:** Maintain strong inventory availability for the top five models (**Mondeo**, **RAV4**, **Passat**, **Focus**, and **Golf**), which consistently anchor overall unit volume.
4. **Focus High-Margin Acquisition on Recent Model Years:** Because vehicle values accelerate sharply after `2015`, sourcing low-mileage, post-2018 inventory provides the highest per-unit revenue upside.

## 🛠️ Tools & Techniques Used

* **Tool:** Microsoft Power BI Desktop
* **Core DAX Measures:**

```dax
Total Cars Sold = COUNTROWS(Car_Sales)
Total Revenue = SUM(Car_Sales[Price])
Avg Price = AVERAGE(Car_Sales[Price])
Avg Mileage = AVERAGE(Car_Sales[Mileage])
Avg Engine Size = AVERAGE(Car_Sales[Engine_Size])
```

* **Design:** Modern dark-navy and crimson accent theme, dual-axis combo chart for revenue vs. price comparison, clean tile slicers, and callout highlighting on top performers (`Toyota` and `Mondeo`).

## 🚀 How to Use

1. Clone this repository:

```bash
git clone https://github.com/me4094163-code/car-sales-performance-dashboard.git
```

2. Open the `.pbix` file in **Microsoft Power BI Desktop**.
3. Use the **Fuel Type** and **Manufacturer** tile slicers at the top to dynamically explore brand, model, and pricing trends.

## 📬 Contact

Created by **Mohamed Essam** – feel free to connect!

* **LinkedIn:** [Mohamed Essam](https://www.linkedin.com/in/mohamed-essam-009a2132a)
* **GitHub:** [me4094163-code](https://github.com/me4094163-code)
* **Email:** [Me4094163@gmail.com](mailto:Me4094163@gmail.com)
