# lab-pricing-analysis-demo
Simulated pricing data to demo "vibe-coding" with jupyter notebooks in a business context.

# 🧪 Lab Pricing Analysis: Green Transition Audit
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_GITHUB_USERNAME/lab-pricing-analysis-demo/blob/main/pricing_analysis.ipynb)

## Project Overview
This project simulates a **Strategic Pricing Audit** for a Wet Lab Consumables portfolio (Tubes, Plates, Tips). As the Product Manager, the goal is to evaluate the market launch of a new **"Bio-Pure" (Green)** product line designed to replace legacy Fossil-based plastics.

### The Business Challenge
Our strategy dictates a **3% Target Premium** for Green products. However, anecdotal evidence suggests "Margin Leakage" in certain regions. This notebook fuses SAP BW Sales data with Global Price Lists to identify where our value proposition is failing.

### Data Architecture
The analysis relies on three "SAP-style" CSV ingredients:
* **Fact_Sales.csv**: 2,000+ rows of transactional data (2023-2024).
* **Dim_PriceList.csv**: The "Source of Truth" for List Prices and Product Categories.
* **Dim_XRef.csv**: The strategic mapping connecting Green SKUs to their Fossil counterparts.

### Key Insights to Find:
1.  **The EMEA-North Anomaly**: Identifying the region failing to capture the green premium.
2.  **Cannibalization Patterns**: Visualizing the mid-year shift from Fossil to Bio-Pure.
3.  **Pricing Discipline**: Auditing realized discounts vs. target premiums.
