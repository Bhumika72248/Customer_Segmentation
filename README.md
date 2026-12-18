# RFM Customer Segmentation Dashboard

A comprehensive Streamlit dashboard for customer segmentation using RFM (Recency, Frequency, Monetary) analysis with K-Means clustering.

## 🚀 Live Demo

**[Open the Live Dashboard →](https://bhumika72248-customer-segmentation-appstreamlit-app-kwytlu.streamlit.app/)**

## Features

- **📊 Overview Tab**: Key metrics, revenue trends, and purchase activity heatmaps
- **👥 Segments Tab**: Customer segmentation visualization with RFM clustering
- **🔮 Churn Risk Tab**: Identify at-risk customers and churn analysis
- **📈 Retention Tab**: Cohort retention heatmap and average retention curve
- **🎛️ Interactive Filters**: Filter by country, segment, recency range
- **📈 Advanced Charts**: Pie charts, bar charts, heatmaps, 3D scatter plots

## Problem Statement

E-commerce businesses lose revenue by treating all customers the same. This project segments customers using RFM (Recency, Frequency, Monetary) analysis so marketing teams can target the right customers with the right campaign — reducing churn and increasing repeat purchases.

## Results

| Segment | Customers | Avg Spend | Action |
|---|---|---|---|
| Champions | 23% | ₹4,200 | Reward & upsell |
| At Risk | 18% | ₹1,800 | Re-engagement campaign |
| Lost | 31% | ₹420 | Win-back or ignore |

## What I Built

- RFM feature engineering from raw transaction data
- Log transformation to handle skewed distributions
- KMeans clustering with elbow method for optimal K
- Cohort retention analysis with heatmap
- Interactive 3D cluster visualization
- Streamlit dashboard for non-technical business users

## Project Structure

```
Customer_Segmentation/
├── app/
│   └── streamlit_app.py          # Main Streamlit dashboard
├── notebooks/
│   └── rfm_analysis.ipynb        # RFM analysis notebook
├── data/
│   └── sample_data.csv           # Sample customer data
├── assets/
│   └── screenshot.txt
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation

```bash
git clone https://github.com/Bhumika72248/Customer_Segmentation.git
cd Customer_Segmentation
pip install -r requirements.txt
streamlit run app/streamlit_app.py
```

## Data Requirements

The dashboard expects customer data with the following columns:
- `Customer ID`
- `Country`
- `Recency` (days since last purchase)
- `Frequency` (number of purchases)
- `Monetary` (total spending)

## Segmentation

Customers are segmented into 4 groups based on RFM analysis:
- **Champions** 🏆: High value, frequent, recent
- **Loyal Customers** 💙: Consistent value, good frequency
- **At-Risk** ⚠️: Good historical value, declining engagement
- **Lost** ❌: Low value, haven't purchased recently

## Tech Stack

Python · Pandas · Scikit-learn · Plotly · Streamlit

## Dataset

Uses the [UCI Online Retail dataset](https://archive.ics.uci.edu/ml/datasets/online+retail). A sample of 1,000 rows is included in `/data/sample_data.csv`.

## Deployment

Deployed on **Streamlit Cloud**:
```
https://bhumika72248-customer-segmentation-appstreamlit-app-kwytlu.streamlit.app/
```

### Deploy Your Own
1. Fork this repository
2. Go to [share.streamlit.io](https://share.streamlit.io)
3. Sign in with GitHub
4. Click "New app"
5. Select your repository and set main file to `app/streamlit_app.py`
6. Click "Deploy"

## Key Learnings

- Why log1p transformation matters for distance-based algorithms
- How to choose K using elbow method + silhouette score
- Business framing of ML outputs for non-technical stakeholders

## Author

Bhumika

## License

MIT License
