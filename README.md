# Ride Booking Data Analysis Dashboard – Power BI

## Project Overview

This project focuses on analyzing ride-booking operations and business performance using **Microsoft Power BI**. It uses a dataset containing 150,000 ride-booking records to explore booking trends, revenue generation, vehicle performance, cancellation patterns, customer satisfaction, and operational efficiency.

The project transforms raw ride-booking data into an interactive Power BI dashboard, enabling users to monitor key performance indicators (KPIs), identify trends, compare vehicle categories, and evaluate different aspects of ride-booking operations.

## Project Objectives

- Analyze overall ride-booking performance.
- Evaluate booking success and cancellation rates.
- Understand revenue distribution and payment preferences.
- Compare performance across different vehicle categories.
- Identify customer and driver cancellation patterns.
- Analyze customer and driver satisfaction through ratings.
- Evaluate ride distance and revenue-related metrics.
- Monitor booking trends across different time periods.
- Develop an interactive dashboard for business performance monitoring.

## Dataset Overview

The project uses a CSV dataset named `rideBookings.csv`.

| Dataset Attribute | Details |
|---|---|
| Total Records | 150,000 |
| Total Columns | 21 |
| Data Format | CSV |
| Analysis Period | January 1 – December 30, 2024 |
| Visualization Tool | Microsoft Power BI |

### Key Data Attributes

| Category | Attributes |
|---|---|
| Booking Information | Booking ID, Booking Status |
| Date & Time | Date, Time |
| Customer Information | Customer ID |
| Vehicle Information | Vehicle Type |
| Location Information | Pickup Location, Drop Location |
| Operational Metrics | Avg VTAT, Avg CTAT |
| Cancellation Information | Customer Cancellation, Driver Cancellation |
| Cancellation Reasons | Customer Cancellation Reason, Driver Cancellation Reason |
| Ride Completion | Incomplete Rides, Incomplete Rides Reason |
| Financial Metrics | Booking Value |
| Distance Metrics | Ride Distance |
| Performance Metrics | Driver Ratings, Customer Rating |
| Payment Information | Payment Method |

## Dashboard Structure & Analysis

The Power BI report contains seven pages, each focusing on a different aspect of ride-booking analytics.

### 1. Homepage

Provides the dashboard's introductory landing page and navigation experience.

### 2. Overall Performance Analysis

Provides a consolidated overview of booking performance.

**Analysis Includes:**
- Total booking count.
- Monthly booking trends.
- Booking status distribution.
- Completed and unsuccessful booking patterns.

**Visualizations:**
- KPI Card
- Monthly Booking Trend (Line Chart)
- Booking Status Distribution (Pie Chart)
- Date Slicer

### 3. Vehicle Type Analysis

Focuses on comparing ride performance across different vehicle categories.

**Vehicle Categories:**
- Auto
- Bike
- eBike
- Go Mini
- Go Sedan
- Premier Sedan
- Uber XL

**Key Metrics:**
- Total Booking Value
- Total Distance Travelled
- Average Distance Travelled
- Vehicle-wise booking and performance indicators

This page helps compare vehicle categories based on their contribution to ride operations and booking value.

### 4. Revenue Analysis

Focuses on understanding revenue generation and its distribution across payment methods and time periods.

**Analysis Includes:**
- Booking value by payment method.
- Daily ride-distance trends.
- Booking-level revenue details.
- Date-based revenue analysis.

**Visualizations:**
- Payment Method vs Booking Value (Column Chart)
- Daily Distance Trend (Column Chart)
- Booking Details Table
- Date Slicer

### 5. Cancellation Analysis

Examines booking cancellations and identifies the reasons behind unsuccessful rides.

**Analysis Includes:**
- Overall cancellation percentage.
- Customer cancellation patterns.
- Driver cancellation patterns.
- Reasons for customer cancellations.
- Reasons for driver cancellations.

**Customer Cancellation Reasons:**
- Wrong Address
- Change of Plans
- Driver Not Moving Towards Pickup Location
- Driver Asked to Cancel
- AC Is Not Working

**Driver Cancellation Reasons:**
- Customer Related Issue
- Customer Was Coughing/Sick
- Personal & Car Related Issues
- More Than Permitted People in the Vehicle

**Visualizations:**
- Cancellation KPI Cards
- Customer Cancellation Reasons (Pie Chart)
- Driver Cancellation Reasons (Pie Chart)
- Date Slicer

### 6. Ratings Analysis

Evaluates service quality through customer and driver ratings.

**Analysis Includes:**
- Average driver ratings.
- Average customer ratings.
- Rating comparisons across vehicle types.
- Vehicle-wise rating performance.

This analysis helps understand customer satisfaction and driver performance across different vehicle categories.

### 7. Summary Dashboard

Provides a consolidated analytical view using additional business performance metrics.

**Key Metrics:**
- Customer Retention Rate
- Monthly Revenue
- Weekly Bookings
- Revenue Per KM
- Service Quality Score
- Premium Peak Hour Index

**Visualizations:**
- Monthly Revenue Trend (Line and Stacked Column Combination Chart)
- Weekly Booking Trend (Line and Clustered Column Combination Chart)
- Revenue Per KM by Distance Category (Column Chart)
- Booking Value by Day Part (Column Chart)
- Booking Value by Revenue Tier (Bar Chart)
- Service Quality Score (Gauge)

**Interactive Filters:**
- Day Part
- Vehicle Type
- Payment Category
- Date

These filters allow users to explore different business dimensions and analyze performance under selected conditions.

## Key Dataset Findings

Based on the uploaded CSV dataset:

### Booking Status Distribution

| Booking Status | Records | Percentage |
|---|---:|---:|
| Completed | 93,000 | 62% |
| Cancelled by Driver | 27,000 | 18% |
| No Driver Found | 10,500 | 7% |
| Cancelled by Customer | 10,500 | 7% |
| Incomplete | 9,000 | 6% |
| **Total** | **150,000** | **100%** |

### Additional Metrics

| Metric | Value |
|---|---:|
| Completed Booking Value (Total) | 47,260,574 |
| Average Booking Value (Completed Rides) | 508.18 |
| Average Ride Distance (Available Records) | 24.64 |
| Average Driver Rating | 4.23 / 5 |
| Average Customer Rating | 4.40 / 5 |
| Average VTAT | 8.46 |
| Average CTAT | 29.15 |

*Note: These are descriptive statistics calculated from the supplied CSV. Dashboard measures may use their own filters and calculation definitions.*

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- CSV Dataset
- Data Cleaning and Transformation
- Data Modeling
- KPI Development
- Interactive Data Visualization
- Slicers and Filters

## Key Skills Demonstrated

- Data analysis and interpretation
- Data cleaning and preparation
- Business performance monitoring
- KPI development
- Revenue analysis
- Trend analysis
- Customer behavior analysis
- Operational performance analysis
- Data visualization and reporting
- Interactive dashboard development
- Business insights generation

## Repository Structure

The repository contains the following project files:

```text
Ride_Booking_Analysis/
│
├── Dashboard.pbix
├── rideBookings.csv
└── README.md
```

| File | Description |
|---|---|
| Dashboard.pbix | Interactive Power BI dashboard |
| rideBookings.csv | Raw ride-booking dataset |
| README.md | Project documentation |

## How to Use

1. Clone or download this repository.
2. Install or open Microsoft Power BI Desktop.
3. Open `Dashboard.pbix`.
4. If Power BI requests the source file location, browse to the downloaded `rideBookings.csv` file and update the data source path.
5. Refresh the dataset if required.
6. Navigate through the seven dashboard pages.
7. Use slicers and filters to explore different booking, revenue, vehicle, and operational metrics.

**Note:** Microsoft Power BI Desktop is recommended for accessing the complete interactive dashboard.

## Conclusion

This project demonstrates how Power BI can be used to transform large-scale ride-booking data into meaningful business insights.

By combining data preparation, DAX calculations, KPI development, and interactive visualizations, the dashboard provides a comprehensive view of booking performance, revenue trends, vehicle categories, cancellation behavior, customer satisfaction, and operational efficiency.

It highlights the importance of data-driven analysis in understanding business performance and supporting informed decision-making.
