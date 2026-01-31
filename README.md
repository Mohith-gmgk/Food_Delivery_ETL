Food Delivery Data Integration & Analytics Pipeline

Project Overview:
This project focuses on building a unified dataset by merging three different data sources provided during the Hackathon. The goal was to integrate transactional, user, and restaurant data to answer critical business questions regarding performance, user behavior, and revenue trends.

Data Sources:
The following files were processed and combined:
 * orders.csv: Contains order details (transactional data).
 * users.json: Contains user master information like membership types.
 * restaurants.sql: Contains restaurant master data, including cuisine and ratings.

Methodology & Steps:
The analysis followed a structured step-by-step process:
 * Data Extraction:
   * Loaded CSV and JSON data directly into Pandas DataFrames.
   * Processed the SQL data using sqlite3 to execute insert commands and extract restaurant information.
 * Data Merging (Joins):
   * Performed a Left Join to ensure all orders were retained.
   * Joined orders.user_id with users.user_id.
   * Joined orders.restaurant_id with restaurants.restaurant_id.
 * Data Transformation: Handled missing values (null/NaN) for non-matching records to maintain data consistency.

Business Analysis:
The final dataset was used to derive the following insights:
 * Order Trends: Analyzed order patterns over time and seasonality (Quarters).
 * User Behavior: Analyzed the impact of membership status (Gold vs. Regular).
 * Performance Metrics: Evaluated city-wise and cuisine-wise revenue distribution.

Output:
 * Final Merged File: final_food_delivery_dataset.csv.
