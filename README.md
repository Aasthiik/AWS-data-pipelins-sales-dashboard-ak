# AWS End-to-End Data Pipeline & Sales Dashboard

## Project Description
This project explores an end-to-end sales analytics workflow using AWS data services and provides both Power BI dashboard screenshots and a separate interactive browser dashboard. The repository includes the raw sales CSVs, a cleaned dataset, and screenshots of Athena queries and results. The browser dashboard reads the cleaned data and is published with GitHub Pages.

The Power BI dashboard is represented by screenshots in this repository; a Power BI `.pbix` file is not included. The live interactive dashboard is the separately built browser-based site.

## ⚙️ Tech Stack
- AWS S3
- AWS EC2
- AWS Athena
- Python (Pandas)
- SQL
- Power BI
- HTML, CSS, and JavaScript
- GitHub Pages

## 🔄 Pipeline Flow
1. Uploaded raw CSV data to S3
2. Pulled data into EC2 and cleaned using Python (Pandas)
3. Stored processed data back to S3
4. Queried data using AWS Athena (SQL)
5. Visualized the analysis in Power BI; this repository includes screenshots, not the `.pbix` file

## 📊 Dashboard Insights
- Furniture category generates highest revenue
- Electronics shows high sales but moderate profitability
- Some categories contribute to losses
- Sales vary significantly across states
- Monthly trends reveal fluctuations in demand

## 📷 Dashboard Preview
**Power BI dashboard screenshots**

![Power BI dashboard screenshot](Dashboard/Screenshot%202026-04-03%20234408.png)

![Power BI dashboard screenshot](Dashboard/Screenshot%202026-04-04%20000757.png)

## 📂 Project Structure
- `.github/workflows/deploy-pages.yml` — deploys the browser dashboard to GitHub Pages
- `athena-sql-results & queries/` — screenshots of Athena SQL queries and their results
- `Dashboard/` — Power BI dashboard screenshots
- `Data/cleaned.csv` — cleaned sales dataset used by the browser dashboard
- `Raw_Data/` — source order, order-detail, and sales-target CSV files
- `app.py` — local HTTP server for running the dashboard
- `index.html` — browser dashboard interface and charts

## 🚀 Key Skills Demonstrated
- Data Engineering (ETL pipeline)
- Data Cleaning (Python Pandas)
- SQL Analytics (Athena)
- Data Visualization (Power BI and browser-based dashboard)

## ▶️ Run Locally
Run the browser-based dashboard locally from the repository root:

```powershell
python app.py
```

The server opens `http://127.0.0.1:8000/index.html` automatically.

## 🌐 Publish on GitHub Pages
The browser dashboard is published at [Live Sales Dashboard](https://aasthiik.github.io/AWS-data-pipelins-sales-dashboard-ak/). GitHub Actions deploys updates when changes are pushed to `main`.
