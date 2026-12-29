# Hospital Records Analysis Dashboard 🏥

An interactive data analysis dashboard designed to monitor **hospital patient records, mortality rates, and risk levels**, enabling healthcare administrators to detect high-risk periods and make data-driven decisions.

![Hospital Records Analysis Dashboard](dashboard.png)

## 🎯 Business Problem
With **403 recorded patient cases** over the year, hospital management lacked clear visibility into monthly mortality trends and risk distribution. Key questions needed answers:
* Why are fatalities spiking in specific months?
* What is the proportion of **High Risk** vs. **Low Risk** patients?
* How can management track month-over-month fatality changes before numbers escalate?

## 🛠️ Tools & Solution
* **Tools:** Data Cleaning, Data Modeling, and Interactive Dashboard Design (Excel / Power BI).
* **KPI Cards:** Instant tracking of Total Cases (**403**), Total Fatalities (**69 / 17.1%**), and Survivors (**334 / 82.9%**).
* **Interactive Slicers & Timeline:** Dynamic filtering by **Outcome** (`Die` / `Live`), **Risk Category** (`High` / `Low`), and a monthly **Timeline**.
* **Analytical Visuals:**
  * `%DEADS PER MONTH` to track monthly mortality ratios.
  * `%DEAD GROWTH RATE` to highlight sudden monthly spikes or drops.
  * `CUMULATIVE DEAD` to monitor the running total throughout the year.
  * `DEAD CHANGE PER MONTH` to display exact month-over-month increases or decreases.
  * `%HIGH & LOW` to visualize patient risk distribution.

## 💡 Key Insights
* **August** was the most critical month, experiencing a **125.00% surge** in fatality growth (**+5 cases** vs. the prior month, totaling **9 fatalities** / **19%**).
* **December** recorded the lowest fatality count (**1 case / 5%**), with a sharp **-60.00% drop** (**-4 cases**).
* **45.16%** of patients fall into the **High Risk** category (vs. **54.84%** Low Risk), indicating where medical resources should be prioritized to reduce the overall **17.1%** mortality rate.

## 📂 Project Files
* `dashboard.png`: Screenshot of the interactive dashboard.
* `.xlsx` / `.pbix`: Full dataset and interactive report file.
