# 💰 JP Morgan Chase - 5 Year CAGR Analysis

![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![Financial Analysis](https://img.shields.io/badge/Financial_Analysis-0078D4?style=for-the-badge)
![JPMC](https://img.shields.io/badge/JP_Morgan_Chase-003366?style=for-the-badge)

Financial analysis project calculating and visualizing 5-year Compound Annual Growth Rate (CAGR) for JP Morgan Chase, demonstrating financial modeling, growth analysis, and data visualization skills.

> **Context:** Portfolio and learning exercise. It was not commissioned by, or delivered to, JPMorgan Chase.

## 🎯 Project Overview

Comprehensive analysis of JP Morgan Chase's financial performance over a 5-year period, calculating CAGR metrics across key financial indicators and providing insights into the company's growth trajectory.

## ✨ Key Features

- CAGR calculation for key financial metrics
- Revenue and profit trend analysis
- Data visualization and charting
- Growth rate comparisons
- Financial modeling
- Interactive Tableau dashboards

## 🛠️ Technical Stack

- Microsoft Excel - Financial modeling
- Tableau - Interactive visualizations
- Advanced formulas and functions
- Data visualization tools

## 📊 CAGR Formula

```
CAGR = (Ending Value / Beginning Value)^(1/Number of Years) - 1
```

## 📈 Tableau Calculated Fields

### CAGR Calculation
```
POWER([Ending Value] / [Beginning Value], 1 / [Number of Years]) - 1
```

### Year-over-Year Growth Rate
```
(SUM([Current Year Value]) - SUM([Previous Year Value])) / SUM([Previous Year Value])
```

### Percentage Change
```
((SUM([Ending Value]) - SUM([Beginning Value])) / SUM([Beginning Value])) * 100
```

### Average Annual Growth
```
(SUM([Ending Value]) - SUM([Beginning Value])) / [Number of Years]
```

### Compound Growth Factor
```
POWER([Ending Value] / [Beginning Value], 1 / [Number of Years])
```

### CAGR as Percentage
```
(POWER([Ending Value] / [Beginning Value], 1 / [Number of Years]) - 1) * 100
```

## 📈 Key Insights

- JPMC's growth rate over 5 years
- Performance consistency analysis
- Growth drivers identification
- Market position assessment

## 🚀 Getting Started

```bash
git clone https://github.com/Abhishek-zine/JPMC-5-Year-CAGR.git
```

## 📧 Contact

**Abhishek Zine**
- Email: abhishekzine201@gmail.com
- GitHub: [@Abhishek-zine](https://github.com/Abhishek-zine)

---

**Financial Analysis Project** | **Last Updated: December 2025**