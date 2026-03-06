🍔 Food Delivery Cost & Profitability Analysis
📌 Project Overview

This project analyzes the cost structure and profitability of food delivery operations using Python and data analysis techniques. The objective is to understand how different factors such as delivery fees, discounts, and payment processing costs impact the overall profitability of a food delivery platform.

The analysis calculates the revenue, total costs, and profit per order, helping identify whether the business model is sustainable and what operational changes can improve profitability. Food delivery profitability analysis typically involves examining all delivery-related costs and comparing them with revenue from commissions and order values to evaluate business performance.

📊 Dataset

The dataset contains food delivery order data with information about orders, delivery fees, discounts, commissions, and timestamps.

Key Columns

Order ID – Unique identifier for each order

Customer ID – Customer identifier

Restaurant ID – Restaurant identifier

Order Date & Time – Timestamp of order placement

Delivery Date & Time – Timestamp of delivery completion

Order Value – Total order value

Delivery Fee – Delivery charge per order

Payment Processing Fee – Payment gateway cost

Discounts and Offers – Promotional discount applied

Commission Fee – Revenue earned by the platform

⚙️ Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Jupyter Notebook / Python Script

🔍 Project Workflow
1️⃣ Data Cleaning

Converted timestamp columns to datetime format

Extracted numeric values from discount fields

Ensured all monetary columns were formatted for calculations

2️⃣ Feature Engineering

New financial metrics were created:

Total Cost per Order

Revenue per Order

Profit per Order

Profit was calculated as:

Profit = Revenue − Total Costs
3️⃣ Cost Breakdown Analysis

The project analyzes the main cost drivers:

Delivery fees

Payment processing fees

Discounts and offers

These costs are aggregated to understand how they affect overall profitability.

4️⃣ Profitability Analysis

The analysis calculates:

Total orders

Total revenue

Total operational costs

Net profit or loss

Visualizations are used to analyze the distribution of profit per order and identify patterns in profitable vs unprofitable orders.

5️⃣ Data Visualization

Several charts were created to interpret business performance:

Profit Distribution Histogram

Cost Structure Pie Chart

Revenue vs Cost Comparison

Profitability Simulation Graph

Visualizations help reveal patterns in cost structures and operational inefficiencies.

📈 Key Insights

Discounts contribute significantly to overall operational costs.

In many scenarios, total costs exceed revenue, resulting in negative profitability.

Adjusting commission rates and discount percentages can significantly improve profitability.

A balanced strategy between customer discounts and platform commission is essential for sustainable growth.

🚀 Business Recommendations

Based on the analysis:

Reduce excessive discount rates

Adjust commission percentages

Optimize delivery costs

Implement data-driven pricing strategies

These changes can shift the platform toward more profitable order distributions.
