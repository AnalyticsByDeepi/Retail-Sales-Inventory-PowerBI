# 📊 Retail Sales & Inventory Intelligence Dashboard

## 📌 Project Overview

The Retail Sales & Inventory Intelligence Dashboard is an interactive Power BI project designed to analyze retail sales, inventory levels, demand forecasting, pricing, discounts, and regional performance.

The dashboard transforms retail inventory data into an interactive business intelligence solution that helps users monitor key performance indicators, identify sales and inventory patterns, evaluate demand forecast accuracy, and understand pricing-related factors.

### 📊 Dashboard Pages

1. Executive Overview
2. Inventory Intelligence
3. Demand & Sales Analysis
4. Pricing & Promotions Analysis

**Project Type:** Portfolio / Business Intelligence Project  
**Tool:** Microsoft Power BI  
**Role:** Junior Data Analyst / Power BI Developer  
**Dataset:** Retail Store Inventory Forecasting Dataset  
**Data Type:** Synthetic / Simulated Retail Data

## 📂 Dataset

The project uses the **Retail Store Inventory Forecasting Dataset** from Kaggle.

The dataset contains **73,100 records and 15 columns** covering retail sales, inventory, demand forecasting, pricing, promotions, weather conditions, and seasonality.

### 📋 Dataset Columns

| Column | Description |
|---|---|
| Date | Date of the retail record |
| Store ID | Store identifier |
| Product ID | Product identifier |
| Category | Product category |
| Region | Store/market region |
| Inventory Level | Inventory available for the record |
| Units Sold | Number of units sold |
| Units Ordered | Number of units ordered |
| Demand Forecast | Forecasted demand |
| Price | Product price |
| Discount | Discount percentage |
| Weather Condition | Weather condition |
| Holiday/Promotion | Holiday or promotional indicator |
| Competitor Pricing | Competitor product price |
| Seasonality | Seasonal classification |

## 🔍 Data Quality Checks

The dataset was reviewed before building the dashboard.

The following checks were performed:

- Dataset contains 73,100 rows.
- Dataset contains 15 columns.
- No blank/null values were identified.
- No visible data errors were identified.
- Date values were checked.
- Data types were reviewed and corrected where required.
- Duplicate records were checked using the combination of **Date + Store ID + Product ID**.
- No duplicate records were identified for this composite key.

The dataset is synthetic/simulated retail data and is used for portfolio and business intelligence analysis.

## 🧹 Data Preparation

The dataset was prepared in **Power Query** before creating the Power BI dashboard.

### 🔢 Data Type Changes

The following data types were applied:

- **Date** → Date
- **Inventory Level** → Whole Number
- **Units Sold** → Whole Number
- **Units Ordered** → Whole Number
- **Demand Forecast** → Decimal Number
- **Price** → Decimal Number
- **Discount** → Whole Number
- **Holiday/Promotion** → Whole Number
- **Competitor Pricing** → Decimal Number
- **Store ID** → Text
- **Product ID** → Text
- **Category** → Text
- **Region** → Text
- **Weather Condition** → Text
- **Seasonality** → Text

### ⚙️ Power Query Steps

The main Power Query transformation steps were:

1. Imported the retail inventory CSV dataset.
2. Promoted the first row as column headers.
3. Reviewed and corrected column data types.
4. Checked for blank and error values.
5. Applied the transformations and loaded the prepared data into Power BI.

## 🗂️ Data Model

The Power BI model uses a simple structure consisting of the main retail inventory table and a separate Date table.

### 📊 Main Table

**retail_store_inventory**

This is the primary fact table containing the retail sales, inventory, demand, pricing, and promotion data.

### 📅 Date Table

A dedicated **DateTable** was created using DAX:

```DAX
DateTable =
CALENDAR(
    MIN(retail_store_inventory[Date]),
    MAX(retail_store_inventory[Date])
)
```

Additional date columns were created for time-based analysis:

```DAX
Year = YEAR(DateTable[Date])
```

```DAX
Month = FORMAT(DateTable[Date], "MMM")
```

```DAX
Month Number = MONTH(DateTable[Date])
```

The **Month** column was sorted using **Month Number** to maintain the correct chronological order.

### 🔗 Relationship

The following relationship was created:

**DateTable[Date] (1) → retail_store_inventory[Date] (*)**

The relationship is active and uses a single filter direction.

This model enables consistent date-based filtering and analysis across all dashboard pages.

## 🧮 DAX Measures

The following DAX measures were created to calculate key business metrics used throughout the dashboard.

### 📦 Sales & Inventory Measures

```DAX
Total Units Sold =
SUM(retail_store_inventory[Units Sold])
```

```DAX
Total Inventory =
SUM(retail_store_inventory[Inventory Level])
```

```DAX
Total Units Ordered =
SUM(retail_store_inventory[Units Ordered])
```

```DAX
Total Demand Forecast =
SUM(retail_store_inventory[Demand Forecast])
```

### 📊 Average Measures

```DAX
Average Inventory =
AVERAGE(retail_store_inventory[Inventory Level])
```

```DAX
Average Units Sold =
AVERAGE(retail_store_inventory[Units Sold])
```

```DAX
Average Price =
AVERAGE(retail_store_inventory[Price])
```

### 📈 Inventory & Forecast Measures

```DAX
Inventory Utilization % =
DIVIDE(
    [Total Units Sold],
    [Total Inventory],
    0
)
```

```DAX
Forecast Variance =
[Total Units Sold] - [Total Demand Forecast]
```

```DAX
Forecast Accuracy % =
1 -
DIVIDE(
    ABS([Forecast Variance]),
    [Total Demand Forecast],
    0
)
```

### 💰 Revenue & Pricing Measures

```DAX
Total Revenue =
SUMX(
    retail_store_inventory,
    retail_store_inventory[Price] *
    retail_store_inventory[Units Sold]
)
```

```DAX
Average Discount % =
DIVIDE(
    AVERAGE(retail_store_inventory[Discount]),
    100,
    0
)
```

```DAX
Average Competitor Price =
AVERAGE(retail_store_inventory[Competitor Pricing])
```

```DAX
Revenue Growth % =
VAR CurrentRevenue = [Total Revenue]
VAR PreviousRevenue =
    CALCULATE(
        [Total Revenue],
        DATEADD(DateTable[Date], -1, MONTH)
    )
RETURN
DIVIDE(
    CurrentRevenue - PreviousRevenue,
    PreviousRevenue,
    0
)
```

### ⚠️ Stock Risk Measure

```DAX
Stock Risk =
IF(
    [Total Inventory] < [Total Units Sold],
    "High Risk",
    "Normal"
)
```

These measures were used across the four dashboard pages to support KPI cards, charts, comparisons, forecasting analysis, inventory analysis, and pricing analysis.

## 📊 Dashboard Pages

The Power BI report contains four interactive dashboard pages.

### 1️⃣ Executive Overview

The Executive Overview provides a high-level summary of retail performance.

**KPI Cards:**
- Total Units Sold
- Total Inventory
- Total Units Ordered
- Total Demand Forecast
- Inventory Utilization %

**Visuals:**
- Daily Units Sold Trend
- Units Sold by Category
- Monthly Units Sold Trend
- Units Sold by Region

A Month slicer is provided for interactive filtering.

### 2️⃣ Inventory Intelligence

This page focuses on inventory levels, sales activity, and ordering patterns.

**KPI Cards:**
- Average Inventory
- Average Units Sold
- Total Units Ordered
- Inventory Utilization %

**Visuals:**
- Inventory vs Units Sold by Category
- Inventory by Region
- Units Ordered vs Units Sold
- Inventory by Seasonality

Month and Region slicers support interactive analysis.

### 3️⃣ Demand & Sales Analysis

This page evaluates actual sales performance against demand forecasts.

**KPI Cards:**
- Total Units Sold
- Total Demand Forecast
- Forecast Variance
- Forecast Accuracy %

**Visuals:**
- Actual Units Sold vs Demand Forecast
- Forecast Variance by Category
- Demand Forecast by Category
- Demand Forecast by Region

A Month slicer allows users to analyze demand and sales for different periods.

### 4️⃣ Pricing & Promotions Analysis

This page analyzes pricing, discounts, competitor pricing, and their relationship with sales.

**KPI Cards:**
- Total Revenue
- Average Price
- Average Discount %
- Revenue Growth %

**Visuals:**
- Price vs Units Sold
- Discount vs Units Sold
- Our Price vs Competitor Price by Category
- Weather Impact on Sales

A Month slicer allows users to analyze pricing and sales performance over different periods.

## 💡 Key Business Insights

The dashboard analysis produced the following business insights:

### 📈 Sales & Demand

- Total Units Sold is approximately **10 million units**.
- Total Demand Forecast is approximately **10.34 million units**.
- Forecast Variance is approximately **-367.68K units**, indicating that actual units sold were lower than the forecast.
- Forecast Accuracy is approximately **96.45%**, indicating relatively strong forecasting performance.

### 📦 Inventory

- Inventory Utilization is approximately **49.72%** based on the defined utilization measure.
- Inventory and sales patterns can be compared across categories, regions, and seasons to identify potential inventory optimization opportunities.
- Units Ordered can be compared with Units Sold to identify differences between replenishment activity and actual sales.

### 🌎 Regional Performance

Units Sold are relatively balanced across the four regions:

- **East:** approximately 2.51M units
- **South:** approximately 2.51M units
- **North:** approximately 2.48M units
- **West:** approximately 2.47M units

### 💰 Pricing & Revenue

- Estimated Total Revenue is approximately **$550.23M**.
- Average Price is approximately **$55.14**.
- Average Discount is approximately **10.01%**.
- Revenue Growth is approximately **0.13%**.

These metrics help evaluate the relationship between pricing, discounts, competitor pricing, and sales performance.

## 🎯 Business Recommendations

Based on the dashboard analysis, the following recommendations can support better retail decision-making:

1. **Improve Demand Forecasting**  
   Investigate categories and periods where actual sales consistently differ from demand forecasts to improve future forecasting accuracy.

2. **Optimize Inventory Levels**  
   Use sales trends, regional performance, and seasonality patterns to maintain appropriate inventory levels and reduce potential overstock or stock shortage situations.

3. **Monitor Pricing Competitiveness**  
   Compare the company's average prices with competitor pricing by category to identify opportunities for competitive pricing strategies.

4. **Evaluate Discount Effectiveness**  
   Analyze the relationship between discount levels and units sold to determine whether higher discounts are generating meaningful increases in sales.

5. **Monitor Regional Performance**  
   Track sales performance across regions and investigate differences that may require changes in inventory allocation, pricing, or promotional strategies.

6. **Use Time-Based Analysis for Planning**  
   Use monthly and daily sales patterns to support inventory planning, demand forecasting, and promotional decisions.

## 📏 Metric Assumptions

The following assumptions were used while building and interpreting the dashboard:

- **Total Revenue** is an estimated revenue metric calculated as `Price × Units Sold`, because the dataset does not contain a direct Revenue column.
- **Inventory Utilization %** is calculated as Total Units Sold divided by Total Inventory.
- **Forecast Variance** is calculated as Actual Units Sold minus Demand Forecast.
- **Forecast Accuracy %** is calculated using the absolute forecast variance relative to total demand forecast.
- **Average Discount %** is calculated by converting the Discount field from whole-number percentage values into a percentage measure.
- The dataset represents retail inventory snapshots across dates, stores, and products.

## ⚠️ Project Limitations

- The dataset is **synthetic/simulated retail data**, so the results should not be treated as actual company performance.
- The dataset does not contain a direct revenue field; therefore, revenue is estimated using Price × Units Sold.
- Inventory values represent recorded inventory levels across the dataset and should be interpreted according to the dashboard's aggregation method.
- The analysis identifies patterns and relationships but does not establish causation.
- Business recommendations should be validated against real operational and financial data before implementation.

## 🛠️ Tools & Technologies

- **Microsoft Power BI** — Dashboard development and data visualization
- **Power Query** — Data preparation and transformation
- **DAX** — Measures and business calculations
- **CSV Dataset** — Source data
- **Kaggle** — Dataset source
- **VS Code** — Project documentation and project file management

## 🎓 Skills Demonstrated

This project demonstrates the following practical skills:

- Data cleaning and data quality validation
- Data type management
- Data modeling
- Date table creation
- Power Query
- DAX measures
- KPI development
- Interactive dashboard design
- Data visualization
- Sales performance analysis
- Inventory analysis
- Demand forecasting analysis
- Pricing and discount analysis
- Competitor price comparison
- Business insight generation
- Business recommendations
- Analytical storytelling

## 🏁 Conclusion

The **Retail Sales & Inventory Intelligence Dashboard** transforms retail inventory and sales data into an interactive business intelligence solution using Microsoft Power BI.

The project demonstrates practical skills in data preparation, data modeling, DAX, KPI development, visualization, and business analysis. The four dashboard pages provide a structured view of overall performance, inventory management, demand forecasting, sales trends, pricing, and promotions.

The analysis helps identify important business patterns such as sales performance, inventory utilization, forecast accuracy, regional performance, pricing differences, and discount-related trends.

This project demonstrates the ability to take a raw dataset, prepare and model the data, develop analytical measures, create an interactive dashboard, and convert analytical results into meaningful business insights and recommendations.

**Project Role:** Junior Data Analyst / Power BI Developer  
**Project Type:** Portfolio Business Intelligence Project  
**Author:** Deepika M
