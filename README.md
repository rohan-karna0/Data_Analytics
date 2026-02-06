# Ecommerce Data Analytics & Customer Segmentation

## Overview
This project performs a comprehensive analysis of a UK-based Ecommerce dataset to understand customer purchasing behavior. The analysis focuses on data cleaning, Exploratory Data Analysis (EDA), RFM (Recency, Frequency, Monetary) segmentation, and Customer Clustering using K-Means.

## Dataset
The dataset is sourced from Kaggle: **[carrie1/ecommerce-data](https://www.kaggle.com/datasets/carrie1/ecommerce-data)**.
It contains transactional data including:
- `InvoiceNo`: Unique identifier for the transaction.
- `StockCode`: Product code.
- `Description`: Product name.
- `Quantity`: Number of products purchased.
- `InvoiceDate`: Date of transaction.
- `UnitPrice`: Product price per unit.
- `CustomerID`: Unique identifier for the customer.
- `Country`: Country where the customer resides.

## Project Structure
- **`DA_project.ipynb`**: The main Jupyter Notebook containing all analysis, visualizations, and modeling code.

## Key Analysis Steps

### 1. Data Cleaning & Preprocessing
- **Missing Values:** Handled missing `CustomerID`s by labeling them as 'Guest' to retain transaction data while acknowledging the lack of user history for these records.
- **Duplicates:** Removed perfect duplicate rows to ensure data integrity.
- **Feature Engineering:** 
  - Calculated `Total Amount` (`Quantity` * `UnitPrice`) for each transaction.
  - Parsed dates to extract `Hour`, `Day`, and `Month` features.

### 2. Exploratory Data Analysis (EDA)
- Analyzed distribution of transaction amounts and quantities.
- Visualized top countries by revenue (United Kingdom being the dominant market).

### 3. RFM Analysis
We calculated **Recency, Frequency, and Monetary** metrics for each customer to quantify their value:
- **Recency:** Days since last purchase.
- **Frequency:** Total number of purchases.
- **Monetary:** Total money spent.

### 4. K-Means Clustering
Applied K-Means clustering on the standardized RFM data to segment customers into 4 distinct groups:

| Cluster | Characteristics | Strategy Recommendation |
| :--- | :--- | :--- |
| **0** | **Promising** (Moderate recency, frequency, and spend) | Send premium offers to encourage higher spending. |
| **1** | **VIPs** (Very high frequency and spending) | Provide exclusive access, concierge support, and loyalty perks. |
| **2** | **Loyal Customers** (Recent and frequent buyers) | Engage with loyalty rewards and early access to new products. |
| **3** | **At Risk / Dormant** (High recency, low activity) | Target with win-back campaigns and special discounts. |

### 5. Market Basket Analysis
- Created an Invoice-Product matrix to prepare for Association Rule Mining (identifying frequently bought together items).

## Dependencies
To run this project, you need the following Python libraries:
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `kagglehub` (for dataset downloading)

## Usage
1. Open `DA_project.ipynb` in Jupyter Notebook or Google Colab.
2. Run the cells sequentially. The notebook handles dataset downloading automatically via `kagglehub`.
