# Geospatial Data Analysis – Sales Expansion Analysis Across India

## Project Overview

This project focuses on analysing geographical sales performance across Indian states and cities using Python and geospatial data visualisation techniques.

The objective is to identify high-demand, low-presence markets, understand regional sales performance and recommend potential areas for business expansion.

## Project Objectives

- Analyse total sales, profit, orders and customers by state.
- Visualise geographical sales distribution across Indian cities.
- Compare customer presence with sales demand.
- Calculate year-over-year sales growth for 2024 and 2025.
- Identify potential expansion opportunities and areas requiring caution.

## Dataset Description

The project uses the `store_sales_india.csv` dataset provided in the VirtualWorks Data Analytics Task 4 project files.

- **Records:** 8,979 order-line records
- **Geographical coverage:** 22 Indian states
- **Time period:** 2024–2025
- **Currency:** Indian Rupees (INR)

The `city_coordinates.csv` file contains geographical coordinates used for mapping.

*Note: The dataset is synthetic and intended for educational and portfolio purposes.*

## Technologies Used

- Python
- Pandas
- NumPy
- Plotly
- Google Colab
- Geospatial Data Visualisation

## Methodology

1. Data loading and inspection.
2. Data cleaning and preprocessing.
3. State-wise sales and profit aggregation.
4. Customer presence and demand calculation.
5. Year-over-year sales growth analysis.
6. Interactive geographical sales mapping.
7. Market segmentation and expansion recommendations.

## Key Performance Indicators

- **Total Sales:** Sum of sales across transactions.
- **Total Profit:** Sum of profit across transactions.
- **Total Orders:** Number of unique order IDs.
- **Total Customers:** Number of unique customer IDs.
- **Sales per Customer:** Total sales divided by unique customers.
- **Profit Margin:** Total profit divided by total sales × 100.
- **Sales Growth:** Percentage change in sales from 2024 to 2025.

Demand is measured using sales per customer, while market presence is measured using the number of unique customers.

## Key Findings

### Recommended Expansion Areas

| State | Sales per Customer | Sales Growth |
|---|---:|---:|
| Kerala | ₹67,897.60 | 38% |
| Odisha | ₹67,956.13 | 36% |
| Assam | ₹65,439.24 | 33% |

These states demonstrate high sales per customer, relatively low customer presence and positive sales growth.

### Areas Requiring Caution

| State | Total Profit | Sales Growth |
|---|---:|---:|
| Bihar | -₹1,36,873.29 | -2% |
| Jharkhand | -₹62,279.37 | -4% |

These states require profitability improvements before further expansion.

## Visualisations

The project includes:

- Interactive India city-level sales bubble map.
- Top 10 states by total sales.
- State-wise sales and profit comparison.
- Demand versus customer presence analysis.

## Project Files

| File | Description |
|---|---|
| `India_Sales_Expansion_Analysis_.ipynb` | Complete Python analysis notebook |
| `store_sales_india.csv` | Main sales dataset |
| `city_coordinates.csv` | Geographical coordinates |
| `state_analysis[1].csv` | State-wise analysis results |
| `yearly_sales_growth[1].csv` | Annual sales growth results |
| `city_sales_map_data[1].csv` | City-level mapping data |
| `Geospatial Data Analysis – Sales Expansion Analysis Across India.pdf` | Project report |
| `mapping_guide.md` | Mapping instructions |

## Data Limitation

The dataset is synthetically generated and does not represent actual customer transactions or real business performance. Therefore, the recommendations should be validated using real-world market research before making business decisions.

## Conclusion

This project demonstrates how data analytics and geospatial visualisation can support business decision-making.

The analysis identifies Kerala, Odisha and Assam as promising expansion opportunities, while Bihar and Jharkhand require further profitability improvements.

