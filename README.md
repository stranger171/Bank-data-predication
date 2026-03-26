 # 🏦 Bank Customer Segmentation using K-Means Clustering

> An unsupervised machine learning project to segment bank branches/customers into meaningful clusters based on transactional and operational features.

---

## 📌 Project Overview

This project applies **K-Means Clustering** to bank data to identify natural groupings among bank branches or customers. By segmenting entities based on their financial behavior and physical characteristics, the project enables data-driven strategies for customer management, resource allocation, and branch optimization.

---

## 🎯 Objective

Segment bank data into distinct clusters based on similarities across key features — to derive actionable insights and enhance customer/branch management strategies.

---

## 📂 Project Structure

```
bank-data-prediction/
│
├── bank.csv                        # Raw dataset
├── bank_kmeans_clust_by_me.ipynb   # Jupyter Notebook with full analysis
├── requirement.txt                 # Python dependencies
└── README.md                       # Project documentation
```

---

## 📊 Dataset Description

**File:** `bank.csv`  
**Records:** 515 rows  
**Features:** 6 columns

| Feature | Description |
|---|---|
| `Bank` | Bank/branch identifier (dropped during preprocessing) |
| `DD` | Demand Draft transactions |
| `Withdrawals` | Total withdrawal amounts |
| `Deposits` | Total deposit amounts |
| `Branch Area in sqft` | Physical size of the branch |
| `avg daily walkins` | Average number of daily customer walk-ins |

### 📈 Feature Statistics

| Feature | Mean | Min | Max |
|---|---|---|---|
| DD | 232.25 | 120 | 350 |
| Withdrawals | — | — | — |
| Deposits | — | — | — |
| Branch Area (sqft) | 2934.67 | 1200 | 3650 |
| Avg Daily Walk-ins | 598.60 | 380 | 838 |

---

## ⚙️ Methodology

### 1. 📥 Data Collection
Bank operational data collected with features covering transactional activity (DD, Withdrawals, Deposits) and physical/footfall metrics (Branch Area, Daily Walk-ins).

### 2. 🔧 Data Preprocessing
- **Dropped irrelevant column:** `Bank` (identifier column, not useful for clustering)
- **Checked for missing values:** `df.isnull().sum()` — confirmed no null entries
- **Outlier detection:** Used IQR (Interquartile Range) method
  - Computed Q1, Q3, and IQR
  - Defined upper and lower bounds: `upper = Q3 + 1.5 * IQR`, `lower = Q1 - 1.5 * IQR`
  - Filtered data to retain only values within bounds

### 3. 📊 Exploratory Data Analysis (EDA)
- Scatter plot: `Deposits` vs `Withdrawals` to understand spending behavior
- Boxplot of all features to visualize spread and outliers

### 4. 🔍 Feature Engineering
- Analyzed collinearity between features
- Dropped the non-numeric bank identifier
- *(Standard scaling was explored but not applied in the final model)*

### 5. 🤖 Model Training — K-Means Clustering
- Applied **K-Means** from `scikit-learn`
- Used the **Elbow Method** (WSS/Inertia plot for k = 1 to 19) to determine optimal clusters
- **Optimal clusters selected: K = 4**

### 6. 📐 Model Evaluation
- **Silhouette Score** computed to validate cluster quality
- Cluster centers extracted to interpret each segment
- Visualized clusters via scatter plot (`Withdrawals` vs `label`)

### 7. 📋 Cluster Analysis
- Assigned cluster labels to each data point
- Computed **mean values per cluster** using `groupby('label').mean()`
- Analyzed cluster profiles to derive business insights

---

## 🛠️ Tech Stack

| Tool | Version | Purpose |
|---|---|---|
| Python | 3.x | Programming language |
| pandas | 2.0.3 | Data manipulation |
| numpy | 1.26.1 | Numerical operations |
| scikit-learn | 1.3.1 | K-Means clustering, Silhouette Score |
| matplotlib | 3.8.2 | Visualization |
| seaborn | 0.12.2 | Statistical plots |
| scipy | 1.11.3 | Statistical functions |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- Jupyter Notebook or JupyterLab

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/bank-data-prediction.git
   cd bank-data-prediction
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirement.txt
   ```

3. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook bank_kmeans_clust_by_me.ipynb
   ```

4. **Run all cells** to reproduce the full analysis and clustering results.

---

## 📌 Key Results

- **Optimal Clusters:** 4 (determined via Elbow Method)
- **Evaluation Metric:** Silhouette Score (higher = better-defined clusters)
- **Cluster Profiles:** Each of the 4 clusters represents a distinct group of branches with unique patterns in transactions, branch size, and foot traffic

---

## 💡 Business Insights

The 4 clusters can be interpreted as distinct branch/customer profiles, such as:
- **High-traffic, high-deposit** branches → Premium service focus
- **Low-traffic, low-transaction** branches → Cost optimization candidates
- **Medium DD, high walk-ins** → Retail banking focus
- **Large branch area, moderate transactions** → Infrastructure underutilization review

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

*Built with ❤️ using Python and scikit-learn*