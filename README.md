# Uber Trip Analysis - Power BI Dashboard

Analyzed Uber trip dataset of one month to provide actionable insights into booking trends, customer behavior, revenue generation, and operational efficiency.

---

## Project Overview

The Uber Trip Analysis dashboard is designed to help stakeholders and business users make data-driven decisions by visualizing key metrics such as:

- Total Bookings
- Total Booking Value
- Average Booking Value
- Total and Average Trip Distance
- Average Trip Time

It includes dynamic navigation across three main dashboards:
- Overview Analysis
- Time Series Analysis
- Details View

---

## Business Objectives

- Identify booking trends and revenue patterns.
- Analyze trip efficiency in terms of distance and duration.
- Understand user behavior across vehicle types, payment methods, and trip times.
- Optimize pricing models, driver availability, and location-based services.

---

## Key Features

### Dashboard 1: Overview Analysis
- KPI Cards (Bookings, Revenue, Distance, Duration)
- Dynamic Measure Selector (Total Bookings, Booking Value, Trip Distance)
- Analysis by:
  - Payment Type (Card, Cash, Wallet, etc.)
  - Trip Type (Day/Night)
  - Vehicle Type (Matrix visual)
- Top 5 Pickup and Drop-off Locations
- Most Preferred Vehicle per Location
- Conditional Formatting for quick insights

### Dashboard 2: Time Analysis
- Pickup time analysis in 10-minute intervals (Area Chart)
- Day-wise trip trends (Line Chart)
- Hourly Heatmap by Day (Matrix View)
- Dynamic Measure Control for all visuals

### Dashboard 3: Details Tab
- Drill-through functionality to view detailed trip records
- Grid table with key fields like trip ID, distance, duration, payment method, etc.
- Bookmark to toggle between full data view and filtered data

---

## Enhancements Implemented

- Dynamic Titles based on selected measures
- Tooltips with additional trip-level details
- Clear Filters Button using Reset Slicer Action
- Download Raw Data button (Power Automate ready)
- Pop-up Bookmarks for metric definitions and data source description

---

## Data Source

- Uber trip data (June 2024)
- Contains fields for trip ID, pickup/drop-off locations, distance, duration, vehicle type, payment type, timestamp, and revenue

---

## Technologies Used

- Power BI Desktop
- DAX (Data Analysis Expressions)
- Power Query (M Language)
- Power BI Bookmarks and Buttons
- Power Automate (for optional export functionality)

---

## How to Use

1. Clone this repo
2. Open the .pbix file in Power BI Desktop
3. Refresh the data source (if applicable)
4. Explore interactive visuals, slicers, and drill-through features

---

## License

This project is intended for educational and portfolio purposes.

---

## Maintainer

Bhavya Kakani
Business Systems Analyst | QA Analyst
Email: kakanibhavya512@gmail.com

Bhavya is a results-driven analyst with over 5 years of experience supporting enterprise applications, business requirements, and data accuracy across diverse corporate environments. This project serves as a demonstration of expertise in Power BI, SQL, and the ability to translate complex stakeholder needs into actionable business intelligence solutions.