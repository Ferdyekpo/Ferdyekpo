<h1 align="center">Hi, I'm Ferdinand Ekpo 👋</h1>
<h3 align="center">AI & Data Specialist · Data Analyst · Business Intelligence Developer</h3>

<p align="center">
I turn messy operational data into decisions: models that forecast, dashboards that explain, and apps that people actually use.<br>
Currently <b>AI & Data Specialist at Visyon</b>, a mental health and wellbeing charity working alongside the NHS.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ferdinandekpo/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://www.ferdinandekpo.com"><img src="https://img.shields.io/badge/Portfolio-0F766E?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="mailto:sirferdyekpo@gmail.com"><img src="https://img.shields.io/badge/Email-C2410C?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

## 🏥 Featured: HealthCap, capacity, supplies and waste for health systems

> **10Alytics Global Hackathon 2026 · Health track · UN SDG 12 (Responsible Consumption and Production)**

**The problem:** health boards must serve more patients, keep essential supplies available and cut avoidable waste. **HealthCap** is a live decision tool for the people who make capacity, procurement and sustainability decisions. It covers 212 health regions in 32 countries, 2018–2024.

<p>
  <a href="https://ferdyekpo-healthcap-apphome-bta83h.streamlit.app/"><img src="https://img.shields.io/badge/▶_Live_app-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Live app"></a>
  <a href="https://github.com/Ferdyekpo/HealthCap"><img src="https://img.shields.io/badge/Code-HealthCap-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repository"></a>
</p>

**What it does**
- **Board-ready report, live:** five executive findings, each stating its number and how it was measured, plus a detailed analysis of capacity, supply availability, wastage and procurement, and environmental impact. Everything is grouped by WHO region, with method notes and recommendations per region.
- **Four tested models:**
  - capacity **strain early warning** (z-score index + K-means)
  - **4-quarter forecasts** (global gradient boosting)
  - a **resource-efficiency frontier** (Data Envelopment Analysis)
  - a **supply and carbon planner**
- **Bring your own data:** upload a dataset in the same layout and the app validates it, retrains every model and rewrites every finding.
- **REST API (FastAPI)** with endpoints for findings, regions, forecasts, efficiency and scenarios, so the insights plug into any platform.

**Results (2024 backtest on data the models never saw; the dataset is synthetic)**

| | |
|---|---|
| 📉 Forecast error vs a "no change" benchmark | **17–27% lower** |
| 📦 Over-ordering of consumables | **11.1% → 2.2%** of actual use (**−80%**), with supply still available |
| 🛏️ Capacity freed in the UK scenario | about **11,800 beds' worth** a year, with no new building |
| 🌱 Carbon avoided if that capacity isn't refilled | about **152,000 tCO₂e** a year |

`Python` `pandas` `scikit-learn` `SciPy` `Streamlit` `Plotly` `FastAPI` `Docker` `pytest`

---

## 🧰 Toolkit

**Languages and data**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

**Machine learning and AI**<br>
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![Forecasting](https://img.shields.io/badge/Forecasting-0F766E?style=flat-square)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-0F766E?style=flat-square)

**BI and visualisation**<br>
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)

**Apps, APIs and tooling**<br>
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)

---

## 🚀 More projects

| Project | What I did | Stack |
|---|---|---|
| 🍎 **[Fruit Classification with Deep Learning](https://github.com/Ferdyekpo/fruit-classification-project)** | Built a custom CNN and compared it with MobileNetV2 and MobileNetV3Small transfer learning, evaluated with precision, recall and confusion matrices | TensorFlow · Keras · scikit-learn |
| 📉 **[Customer Churn Analysis](https://github.com/Ferdyekpo/customer-churn-analysis)** | Interactive KPI dashboard that finds churn patterns and high-risk customer segments | Power BI · Excel |
| 💷 **[Financial Performance Dashboard](https://github.com/Ferdyekpo/financial-performance-analysis)** | Executive profit and loss dashboard tracking revenue, cost and profitability trends | Power BI · Excel |
| 🎯 **[RFM Customer Segmentation](https://github.com/Ferdyekpo/rfm-customer-segmentation-analysis)** | SQL ETL in BigQuery, scoring recency, frequency and monetary value to find high-value and at-risk customers | BigQuery · SQL |
| 🌍 **[Global Layoffs Analysis](https://github.com/Ferdyekpo/global-layoffs-analysis)** | Cleaned and explored global layoff data with SQL, then told the story in dashboards | SQL · Python · Power BI |

---

## 👨‍💻 About me

- 🎓 **MSc Artificial Intelligence & Data Science** (Distinction), Keele University
- 📊 **BSc Accounting**, so I read the numbers behind the dashboards
- 💼 BI and analytics experience across **retail operations**, **social enterprise** and **health and wellbeing**
- 🏥 Currently building data and AI solutions for mental health and wellbeing services alongside the NHS

## 🔭 Current focus

- Healthcare analytics: capacity, demand forecasting and resource efficiency
- Turning models into usable tools (Streamlit apps and APIs) rather than notebooks alone
- Cloud and data engineering: pipelines, scheduled retraining, deployment

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Ferdyekpo&show_icons=true&hide_border=true&title_color=0F766E&icon_color=0F766E&text_color=44545A" height="150" alt="GitHub stats">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ferdyekpo&layout=compact&hide_border=true&title_color=0F766E&text_color=44545A" height="150" alt="Top languages">
</p>

<p align="center"><i>Open to data, BI and AI roles in healthcare and beyond. Let's talk.</i></p>
