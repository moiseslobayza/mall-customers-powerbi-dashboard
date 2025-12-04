# Mall Customers – Power BI Customer Segmentation Dashboard

This project is a **business-focused dashboard in Power BI** built on top of a K-Means clustering model developed in Python.  
The goal is to provide a clear, visual view of customer segments for a shopping mall and make the results easy to understand for non-technical stakeholders.

---

## 📊 Project idea

1. Use Python to:
   - Clean and prepare the **Mall Customers** dataset.
   - Apply **K-Means** and **PCA** to segment customers into 4 clusters.
   - Export the final dataset with cluster labels to CSV.

2. Use Power BI to:
   - Load the segmented dataset.
   - Build an interactive dashboard with KPIs, charts and filters.
   - Tell the story behind each customer segment.

> This repo contains the **Power BI part** of the project.  
> > The Python / K-Means code is in a separate repository:  
> [`mall-customers-kmeans-pca`](https://github.com/moiseslobayza/mall-customers-kmeans-pca)


---

## 🧾 Dataset

- **Source:** Mall Customers (public dataset)
- **File used in this report:** `data/mall_customers_clusters.csv`
- **Main columns:**
  - `CustomerID`
  - `Gender`
  - `Age`
  - `Annual Income (k$)`
  - `Spending Score (1-100)`
  - `cluster` (numeric cluster id from K-Means)
  - `cluster_label` (text description of the segment)

Example of cluster labels:

- `Young premium, very active`
- `Older high income, low activity`
- `Lower income, low spenders`
- `Young medium income, high spenders`

---

## 📈 Dashboard overview

The dashboard is a **single-page report** that includes:

1. **KPI Cards**
   - **Total Customers**  
   - **Num Clusters**  
   - **Avg Income**  
   - **Avg Spending**

2. **Donut chart – Customers by Cluster**
   - Shows the distribution of customers across the four segments using `cluster_label`.
   - Helps quickly identify which segment is the largest.

3. **Matrix – Average profile per cluster**
   - Rows: `cluster_label`
   - Columns:
     - `Avg Age`
     - `Avg Income`
     - `Avg Spending`
   - Summarizes the typical profile of each segment.

4. **Scatter plot – Income vs Spending**
   - X-axis: `Annual Income (k$)`
   - Y-axis: `Spending Score (1-100)`
   - Color: `cluster_label`
   - Visualizes how clusters are separated in terms of income and spending behavior.

5. **Slicers (Filters)**
   - `Gender`
   - `cluster_label`
   - Allow the user to explore specific segments and compare groups interactively.

Screenshot of the report:

![Dashboard Overview](reports/figures/dashboard_overview.png)

---

▶️ How to use this project

Open the Power BI file

Download pbix/mall_customers_customer_segmentation.pbix.

Open it with Power BI Desktop.

Interact with the dashboard

Use the slicers (Gender, cluster_label) to filter the visuals.

Hover over points in the scatter plot to inspect specific customers.

Compare clusters using the matrix and donut chart.

Adapt it to your own data

Replace data/mall_customers_clusters.csv with your own segmented dataset
(keeping the same column names).

Refresh the data in Power BI and update visual titles/labels if needed.

🎯 Purpose

This project is part of my portfolio for Data Analyst / BI / Analytics roles.
It demonstrates my ability to:

Connect machine learning outputs (K-Means clustering) with business reporting.

Design clear, compact dashboards in Power BI.

Communicate customer segmentation results in a way that non-technical users can understand and act on.