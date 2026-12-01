🏡 Real Estate Analytics Dashboard using Power BI
📌 Project Overview

The Real Estate Analytics Dashboard is developed using Microsoft Power BI to analyze and visualize real estate sales data. This interactive dashboard provides valuable insights into house prices based on bedrooms, bathrooms, waterfront status, and living area.

It also includes geographical property analysis through map visualization and key performance indicators (KPIs) using card visuals.

🎯 Project Objectives
Analyze real estate property sales data.
Compare average house prices based on bedrooms and bathrooms.
Understand the impact of waterfront properties on house prices.
Visualize property locations using geographical maps.
Display important property and price information using KPI cards.
Enable interactive filtering for better data exploration.
🛠️ Tools & Technologies
Microsoft Power BI Desktop
Power Query Editor
Data Modeling
DAX (Data Analysis Expressions)
Power BI Visualizations
📂 Dataset Description

The project uses three main tables:

1. FactPropertySales

Contains the main property sales information.

ID
SaleDate
Price
PropertyAge
PricePerSqFt
2. DimProperty

Contains property-related details.

Bedrooms
Bathrooms
Living Area
Lot Area
Floors
Waterfront
View
Condition
Grade
Year Built
Renovation Year
ZIP Code
Latitude
Longitude
3. DimDate

Contains date-related attributes.

Date
Year
Month
Month Name
Quarter
Day
⚙️ Data Cleaning & Transformation

The following operations were performed using Power Query:

Imported the real estate dataset into Power BI.
Checked and handled missing and invalid values.
Changed column data types where required.
Created date-related columns.
Extracted SaleYear, SaleMonth, SaleMonthName, SaleQuarter, and SaleDay.
Filtered records where bedrooms or bathrooms were zero.
Created FactPropertySales and DimProperty tables.
Removed duplicate property records based on ID.
Created a separate DimDate table.
Established relationships between fact and dimension tables.
📊 Dashboard Visualizations

The dashboard includes the following visualizations:

1. Average House Price by Bedrooms
Clustered Column Chart.
Compares average house prices based on the number of bedrooms.
2. Average House Price by Bathrooms
Clustered Column Chart.
Analyzes house price variations based on the number of bathrooms.
3. Average House Price by Waterfront Status
Clustered Column Chart.
Compares average prices of waterfront and non-waterfront properties.
4. Living Area Slicer
Numeric slicer using the Living Area field.
Between option enables filtering based on square footage.
5. Average House Price Card
Displays the average house price.
6. Average Year Card
Displays the year information using the DimDate table.
7. Maximum House Price Card
Displays the highest property sale price.
8. Property Location Map
Uses Latitude and Longitude to visualize property locations.
Uses Price to represent property values through map bubbles.
Displays Bedrooms, Bathrooms, and Waterfront as tooltip information.
🎨 Dashboard Design & Formatting
Applied a dark theme.
Customized chart titles and font sizes.
Adjusted visual sizes and positions.
Configured the report page using Fit to Page.
Enabled visual interactions and filtering.
Designed an interactive and user-friendly dashboard layout.
📸 Dashboard Screenshot

Add your Power BI dashboard screenshot here.

!Real Estate Analytics Dashboard

📚 Power BI Concepts Learned
Data Import and Transformation
Power Query Editor
Data Cleaning
Fact and Dimension Tables
Star Schema Data Modeling
Removing Duplicate Records
Date Dimension Creation
DAX Measures
Clustered Column Charts
KPI Card Visuals
Map Visualizations
Numeric Slicers
Dashboard Formatting and Customization
🏁 Conclusion

The Real Estate Analytics Dashboard provides meaningful insights into property sales and house prices using Microsoft Power BI.

It helps users understand price variations based on bedrooms, bathrooms, waterfront status, and living area. The geographical map provides insights into property locations, while KPI cards highlight important price information.

The project demonstrates how raw real estate data can be transformed into meaningful visual insights through data cleaning, modeling, and interactive Power BI visualizations.

👨‍💻 Project Information

Project Name: Real Estate Analytics Dashboard using Power BI

Tool: Microsoft Power BI Desktop

Domain: Data Analytics

Project Type: Data Visualization & Business Intelligence
