# 📊 Retail Sales & Inventory Intelligence Dashboard — Power BI

An interactive **Power BI Business Intelligence Dashboard** designed to analyze retail sales, inventory levels, demand forecasting, pricing, discounts, regional performance, and product trends.

---

## 🎯 Project Objectives

- Monitor overall retail sales and inventory performance
- Analyze units sold across products, regions, and categories
- Compare actual sales with demand forecasts
- Measure forecast variance and forecast accuracy
- Analyze inventory utilization and ordering patterns
- Evaluate pricing and discount patterns
- Compare company pricing with competitor pricing
- Identify regional and seasonal sales patterns
- Support data-driven retail decision-making

---

## 📂 Dataset

**Dataset:** Retail Store Inventory Forecasting Dataset  
**Source:** Kaggle  
**Data Type:** Synthetic / Simulated Retail Data

The dataset contains retail information covering products, stores, regions, inventory, sales, demand forecasts, pricing, discounts, competitors, seasons, and weather conditions.

### Key Attributes

- Date
- Store ID
- Product ID
- Category
- Region
- Inventory Level
- Units Sold
- Units Ordered
- Demand Forecast
- Price
- Discount
- Competitor Pricing
- Weather Condition
- Season

---

## 📊 Dashboard Pages

### 1️⃣ Executive Overview

Provides a high-level view of:

- Sales performance
- Inventory levels
- Units ordered
- Demand forecast
- Inventory utilization
- Estimated revenue
- Pricing and discount metrics

### 2️⃣ Inventory Intelligence

Analyzes:

- Inventory levels
- Units sold
- Units ordered
- Regional inventory
- Inventory utilization
- Seasonal inventory patterns

### 3️⃣ Demand & Sales Analysis

Compares:

- Actual Units Sold
- Demand Forecast
- Forecast Variance
- Forecast Accuracy
- Sales trends
- Regional performance
- Product/category demand

### 4️⃣ Pricing & Promotions Analysis

Analyzes:

- Product pricing
- Discounts
- Competitor pricing
- Estimated revenue
- Product categories
- Weather conditions
- Seasonal patterns

---

## 🖼️ Dashboard Screenshots

### 📊 Executive Overview

![Executive Overview](Screenshots/executive-overview.png)

### 📦 Inventory Intelligence

![Inventory Intelligence](Screenshots/inventory-intelligence.png)

### 📈 Demand & Sales Analysis

![Demand & Sales Analysis](Screenshots/demand-sales.png)

### 💰 Pricing & Promotions Analysis

![Pricing & Promotions Analysis](Screenshots/pricing-promotions.png)

---

## 📈 Key KPIs

| KPI | Value |
|---|---:|
| 📦 Total Units Sold | ~10M |
| 📈 Total Demand Forecast | ~10.34M |
| 📉 Forecast Variance | ~-367.68K |
| 🎯 Forecast Accuracy | ~96.45% |
| 📦 Inventory Utilization | ~49.72% |
| 💰 Estimated Total Revenue | ~$550.23M |
| 💵 Average Price | ~$55.14 |
| 🏷️ Average Discount | ~10.01% |
| 📈 Revenue Growth | ~0.13% |

> **Note:** Total Revenue is an estimated metric calculated using `Price × Units Sold`, as the dataset does not contain a direct Revenue column.

---

## 💡 Key Business Insights

- Approximately **10M units** were sold across the dataset.
- Total demand forecast is approximately **10.34M units**.
- Actual units sold were approximately **367.68K units lower** than the total demand forecast.
- Forecast accuracy is approximately **96.45%**.
- Inventory utilization is approximately **49.72%**.
- Estimated total revenue is approximately **$550.23M**.
- Average product price is approximately **$55.14**.
- Average discount is approximately **10.01%**.
- Sales performance is relatively balanced across the major regions.
- The dashboard enables comparison of company pricing with competitor pricing.

---

## 🎛️ Interactive Analysis

The dashboard allows users to explore retail performance across:

- Product
- Category
- Store
- Region
- Season
- Weather
- Pricing
- Discounts
- Competitor Pricing
- Inventory

Users can combine filters and visual interactions to investigate specific sales and inventory patterns.

---

## 🧹 Data Preparation

The dataset was prepared in Power BI before dashboard development.

### Data Quality

- Column quality was checked
- Data types were validated
- Text and numeric fields were reviewed
- Dataset values were prepared for analysis
- Business metrics were validated

### Data Transformation

**Power Query** was used for data cleaning and transformation.

The project includes calculated business metrics for:

- Total Units Sold
- Demand Forecast
- Forecast Variance
- Forecast Accuracy
- Inventory Utilization
- Estimated Revenue
- Average Price
- Average Discount
- Revenue Growth

Detailed transformation and calculation steps are documented in:

**[PROJECT_DOCUMENTATION.md](PROJECT_DOCUMENTATION.md)**

---

## 🧪 Dashboard Validation

The dashboard metrics were validated against the prepared dataset and project calculations.

```text
Total Units Sold ≈ 10M
Total Demand Forecast ≈ 10.34M
Forecast Variance ≈ -367.68K
Forecast Accuracy ≈ 96.45%
Inventory Utilization ≈ 49.72%
Estimated Revenue ≈ $550.23M
```

The estimated revenue calculation follows the project's defined assumption:

```text
Estimated Revenue = Price × Units Sold
```

Interactive dashboard filters and visual interactions were also tested to ensure that the analysis responds correctly to user selections.

---

## 📁 Project Structure

```text
Retail-Sales-Inventory-Intelligence-PowerBI/
│
├── README.md
├── PROJECT_DOCUMENTATION.md
│
├── screenshots/
│   ├── executive-overview.png
│   ├── inventory-intelligence.png
│   ├── demand-sales.png
│   └── pricing-promotions.png
│
└── Retail Sales & Inventory Intelligence.pbix
```

---

## 🛠️ Tools & Technologies

- **Power BI Desktop**
- **Power Query**
- **DAX**
- **CSV / Kaggle Dataset**
- **VS Code**
- **Git**
- **GitHub**

---

## 💼 Skills Demonstrated

- Retail Analytics
- Data Cleaning & Transformation
- Data Validation
- Power Query
- Data Modeling
- DAX
- KPI Development
- Data Visualization
- Sales Analysis
- Inventory Analysis
- Demand Forecasting Analysis
- Forecast Accuracy Analysis
- Pricing & Discount Analysis
- Competitor Price Comparison
- Regional Analysis
- Seasonal Analysis
- Business Insight Generation
- Analytical Storytelling
- Git & GitHub

---

## 📚 Project Documentation

For the detailed technical workflow, including:

- Data preparation
- Data transformation
- Data modeling
- DAX calculations
- Dashboard development
- Metric assumptions
- Validation
- Business analysis
- Project limitations
- Future improvements

See:

**[PROJECT_DOCUMENTATION.md](PROJECT_DOCUMENTATION.md)**

---

## 🚀 Future Improvements

Potential enhancements include:

- Advanced demand forecasting
- Product-level sales prediction
- Inventory stockout prediction
- Inventory optimization
- Advanced pricing optimization
- Promotion effectiveness analysis
- Machine learning-based demand forecasting
- Automated business alerts
- Advanced regional performance analysis

---

## 👩‍💻 Author

**Deepika M**

Aspiring Data Analyst | Power BI | SQL | Python | Data Analytics

---

## ⭐ Project Status

**Completed — Retail Sales & Inventory Intelligence Dashboard**
