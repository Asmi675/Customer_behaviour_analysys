# Customer_behaviour_analysys
Data Analytics Project showcasing customer behaviour analysis using Python , Sql , Power Bi
Project Overview
This project focuses on analyzing customer shopping behavior using Python, SQL, and Power BI.
The goal is to clean, transform, store, and visualize customer data to gain meaningful business insights and support data‑driven decision making.

🛠️ Tools & Technologies Used

Python – Data cleaning, preprocessing, and analysis
Jupyter Notebook – Interactive development and documentation
Pandas & NumPy – Data manipulation and handling missing values
PostgreSQL (SQL) – Storing and managing structured data
Power BI – Data visualization and dashboard creation


📂 Project Workflow
1️⃣ Data Preprocessing (Python – Jupyter Notebook)

Loaded the dataset using Pandas
Handled missing values using techniques such as:

Category‑wise median imputation


Removed unnecessary columns to reduce noise
Created new features such as age groups using quantile‑based binning (qcut)
Ensured data consistency and reduced bias


2️⃣ Database Integration (SQL – PostgreSQL)

Connected Python to PostgreSQL using SQLAlchemy and psycopg2
Created a PostgreSQL database and tables
Loaded the cleaned DataFrame into PostgreSQL
Verified successful data insertion


3️⃣ Data Analysis & Visualization (Power BI)

Imported data from PostgreSQL into Power BI
Built interactive dashboards to analyze:

Customer demographics
Shopping patterns
Review ratings and categories


Used visual elements such as charts, tables, and filters for insights


📊 Key Insights

Customer behavior varies significantly across product categories
Median‑based imputation helps preserve category characteristics
Age‑based segmentation reveals differences in purchasing trends
Visual dashboards provide clear and actionable insights
