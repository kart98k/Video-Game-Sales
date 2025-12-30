# 🎯Gaming BI: Global Video Game Sales Analysis

## 🧩Problem Statement

The video game industry is vast and fast growing, with games being sold across different regions, platforms, genres, and publishers. While a large amount of sales data is available, it is not easy to quickly understand which regions perform best, which platforms and publishers dominate the market, or which games truly drive global sales. When this information is scattered across rows and columns, it becomes difficult to spot patterns and make meaningful comparisons.

This project focuses on turning raw video game sales data into a clear and interactive Power BI dashboard. By visualizing sales trends across regions, platforms, genres, publishers, and individual games, the dashboard helps users easily explore market behavior, identify top performers, and gain practical insights to support better business and strategic decisions.

&nbsp;

## 📋Objectives
* Analyze video game sales performance across major global regions.

* Compare game genres to understand regional gaming preferences.

* Identify top platforms based on global sales.

* Evaluate leading publishers by total sales contribution.

* Highlight best-selling video games across all regions.

&nbsp;

## 🛠Tools & Technologies

* Power BI Desktop – Power Query for data cleaning, table appending, and dashboard creation

* AWS (S3, Glue, Athena) – Cloud storage, data cataloging, and querying

* Athena Simba Connector – Power BI integration with Amazon Athena

* Data Sources – Amazon Athena table + CSV file

* Final Dataset – 16,598 rows and 11 columns

* Techniques Used – Cloud data integration, multi-source merging, data type correction, error handling, numerical scaling, null value treatment, and interactive visuals (Radar chart, Matrix, Bookmarks)

&nbsp;

## 🔄 Project Workflow

1️⃣ AWS Account & Cloud Setup

A free AWS account was created to use cloud-based services for data storage and querying.

2️⃣ Data Storage & Preparation in AWS

* An Amazon S3 bucket was created and the dataset was uploaded into it.

* AWS Glue was configured to catalog the data stored in S3.

* An IAM user was created to manage secure access between AWS services and Power BI.

3️⃣ Connecting Power BI with Amazon Athena

* The Athena Simba Connector was downloaded, installed, and configured.

* Power BI Desktop was connected to Amazon Athena using the Amazon Athena connector.

* The required table was selected from the dialog box and data was loaded into Power BI.

4️⃣ Multiple Data Sources Integration

This project uses two data sources:

* Amazon Athena (cloud-based data)

* CSV file containing the same schema with additional 21 records

The second CSV file was imported into Power BI and opened in Transform Data mode.

5️⃣ Data Preparation & Appending

* Ensured column names, spellings, and data types matched across both datasets.

* Appended both datasets into a single table named “Clubbed Data”.

6️⃣ Handling Year Column Errors

While converting the Year column from text to whole number, errors were detected in the Column Quality view.

Approach used to resolve this issue:

* Duplicated the Clubbed Data table and named it Year Errors.

* Removed error rows from the Clubbed Data table.

* Kept only error rows in the Year Errors table.

* Verified whether the issue originated from the source or during Athena loading.

* Used VLOOKUP in Excel to identify invalid and NA year values.

* Created a corrected file named Year Fixed, replaced NA values with 0, and converted the Year column to whole number.

* Imported Year Fixed into Power BI and appended it with Clubbed Data to form Final Data.

7️⃣ Additional Data Cleaning

* Converted all numerical sales columns from millions to actual values by multiplying them by 1,000,000.

* Identified null values in NA Sales and replaced them with the most frequently occurring value.

8️⃣ Final Dataset for Reporting

After cleaning and transformations, the data was finalized and loaded using Close & Apply, making it ready for analysis.

9️⃣ Dashboard & Visualization Development

* Using the final dataset, the following visuals were created:

* Radar chart for genre and regional comparison

* Matrix visual for detailed sales breakdown

* Bookmark navigators for smooth page navigation

* Additional supporting visuals for platforms, publishers, and games

&nbsp;


## 💡 Key Insights
* North America clearly stands out as the biggest market for video games, consistently recording higher sales than other regions across most genres and years.

* Action and Sports games lead overall sales, showing that these genres have the widest appeal and strongest commercial performance worldwide.

* Video game sales change noticeably over time, with certain years showing strong growth followed by slower periods, reflecting shifts in industry demand and market maturity.

* A small group of publishers contributes a significant share of total sales, highlighting the advantage of strong brand recognition and well-established distribution networks.

* The top 10 best-selling games together account for about 410.56 million units, while total global sales reach roughly 8.79 billion units, showing a large spread of sales across the market.

* This indicates that the gaming industry is not dominated by just a few blockbuster titles; instead, a wide range of moderately performing games collectively drive most of the market’s overall sales.
&nbsp;

## 🔗 Screenshots
<img width="1920" height="1080" alt="Screenshot 2025-12-30 104141" src="https://github.com/user-attachments/assets/accac5ee-5b89-4692-9395-6452e164c5f5" />

&nbsp;



<img width="1920" height="1080" alt="Screenshot 2025-12-30 104301" src="https://github.com/user-attachments/assets/16d195fc-dbef-463a-9c1b-de45726a5cc4" />

&nbsp;
<img width="1920" height="1080" alt="Screenshot 2025-12-30 104355" src="https://github.com/user-attachments/assets/d81d9778-e76e-45ac-bbed-e9c962b37787" />



