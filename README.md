# AWS End-to-End Data Pipeline & Sales Dashboard

## 📌 Project Overview
Built an end-to-end data pipeline using AWS services and developed a Power BI dashboard to analyze e-commerce sales data.

## ⚙️ Tech Stack
- AWS S3
- AWS EC2
- AWS Athena
- Python (Pandas)
- SQL
- Power BI

## 🔄 Pipeline Flow
1. Uploaded raw CSV data to S3
2. Pulled data into EC2 and cleaned using Python (Pandas)
3. Stored processed data back to S3
4. Queried data using AWS Athena (SQL)
5. Built interactive dashboard in Power BI

## 📊 Dashboard Insights
- Furniture category generates highest revenue
- Electronics shows high sales but moderate profitability
- Some categories contribute to losses
- Sales vary significantly across states
- Monthly trends reveal fluctuations in demand

## 📷 Dashboard Preview
![Dashboard](dashboard/dashboard.png)

## 📂 Project Structure
- dashboard/ → Power BI dashboard screenshot
- screenshots/ → Athena query results
- data/ → cleaned dataset
- queries.sql → SQL queries used

## 🚀 Key Skills Demonstrated
- Data Engineering (ETL pipeline)
- Data Cleaning (Python Pandas)
- SQL Analytics (Athena)
- Data Visualization (Power BI)

## ▶️ Run Locally
This repository did not include a Power BI `.pbix` file or executable Python script. A browser-based dashboard has been included for the cleaned local dataset.

```powershell
cd "C:\Users\user\OneDrive\Desktop\Aws-Data-Pipeline-Sales-Dashboard-main\Aws-Data-Pipeline-Sales-Dashboard-main"
python app.py
```

Open `http://127.0.0.1:8000/index.html`. The server opens this address automatically.

## 🌐 Publish on GitHub Pages
The GitHub Actions workflow deploys the dashboard whenever changes are pushed to `main`. To enable it, open the repository's [Pages settings](https://github.com/Aasthiik/AWS-data-pipelins-sales-dashboard-ak/settings/pages), set **Source** to **GitHub Actions**, then rerun the deployment workflow from the **Actions** tab if its initial run happened before Pages was enabled.

The published dashboard will be available at `https://aasthiik.github.io/AWS-data-pipelins-sales-dashboard-ak/`.
