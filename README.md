# Automotive Market Intelligence: Identifying Key Price Drivers

## 🚗 Project Overview
This project provides a comprehensive data-driven analysis of the automotive market, focusing on identifying the variables that most significantly impact vehicle pricing. Through meticulous data cleaning, statistical transformation, and feature engineering, the project translates raw technical specifications into actionable business intelligence. The workflow is designed to segment the market into meaningful categories—such as performance and luxury tiers—while preparing a high-quality dataset for future predictive machine learning models.

---

## 🛠️ Technical Workflow & Features

### 1. Data Cleaning & Integrity
*   **Missing Value Imputation:** Identified and replaced non-standard missing values (`?`) in critical columns like `normalized-losses` and `horsepower`.
*   **Type Conversion:** Standardized data types, converting object-based numerical strings into `float64` for mathematical processing.
*   **Consistency:** Verified the dataset for duplicates, ensuring a clean baseline of 205 unique vehicle entries.

### 2. Statistical Analysis & Transformations
*   **Skewness Correction:** Applied **Log Transformations** to the `price` variable to address right-skewed distribution, resulting in a more normal distribution suitable for linear modeling.
*   **Outlier Detection:** Implemented **Z-Score Calculation** to mathematically identify extreme values in pricing and used boxplots to visualize price variances across different manufacturers.
*   **Correlation Matrix:** Generated heatmaps to identify strong linear relationships between variables like `engine-size`, `width`, `horsepower`, and the target `price`.

### 3. Feature Engineering
*   **Performance Segmentation:** Created a `power_category` feature using vectorized logic to classify cars as "High Power" (>150 HP) or "Standard."
*   **Efficiency Metrics:** Engineered a **Price-to-Power Ratio** (`price_per_hp`) to evaluate market value efficiency across different brands.
*   **Scaling:** Prepared normalized versions of key features to ensure uniform influence during model training.

---

## 📊 Key Business Insights

*   **Top Price Drivers:** Analysis reveals that **Engine Size (0.85 correlation)** and **Horsepower (0.75 correlation)** are the most dominant factors in determining vehicle cost.
*   **Market Leadership:** **Toyota** dominates the dataset in terms of frequency (32 entries), followed by Nissan and Mazda.
*   **Performance Premium:** High-power vehicles command a significantly higher average price of **$24,463.03** compared to the standard market segment.
*   **Luxury Outliers:** Identified the top 10% of the market as the "Luxury" segment, consisting of cars priced above **$22,563.00**.
*   **Value Proposition:** Despite high base prices, **Porsche** was identified as offering a competitive price-per-horsepower ratio ($41.67 per HP) relative to its performance tier.

---

## 💻 Tech Stack
*   **Language:** Python
*   **Data Manipulation:** Pandas, NumPy
*   **Visualization:** Matplotlib, Seaborn
*   **Environment:** Jupyter Notebook / Google Colab

---

## ✅ Project Conclusion
The analysis concludes with a fully prepared dataset consisting of **18 refined features**. All missing data has been handled, categorical variables have been prepared for encoding, and numerical features have been scaled. The project successfully bridges the gap between raw automotive specs and strategic market segmentation, providing a robust foundation for building a Price Prediction Model.
