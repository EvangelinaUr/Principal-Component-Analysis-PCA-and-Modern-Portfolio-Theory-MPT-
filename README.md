# Principal-Component-Analysis-PCA-and-Modern-Portfolio-Theory-MPT-
Which macro drivers and stock allocations actually defined the market over the last year
# 📈 Market Driver Analysis & Portfolio Optimization (PCA & MPT)

This project implements a quantitative finance pipeline in Python that analyzes the major macro drivers of a 21-stock diversified portfolio and uses Modern Portfolio Theory (MPT) to build an optimized risk-adjusted asset allocation.

## 🔍 Project Overview

1. **Asset Selection:** A diversified basket of 21 highly liquid stocks spanning five primary sectors (Technology, Financial Services, Energy, Healthcare, and Consumer Defensive).
2. **System Driver Identification (PCA):** Utilizing **Principal Component Analysis** to extract orthogonal market forces. We map the loadings of the first principal component (PC1) to identify which sectors and individual tickers act as the primary engines (or hedges) of current market regimes.
3. **Correlation Diagnostics:** A full-matrix correlation analysis to diagnose systemic dependencies across industries.
4. **Portfolio Optimization (Efficient Frontier):** A 5,000-trial Monte Carlo simulation to plot the **Efficient Frontier** (Expected Return vs. Annualized Volatility) and isolate the **Maximum Sharpe Ratio** portfolio allocation.

---

## 🛠️ Tech Stack & Libraries

* **`yfinance`**: For pulling historical daily stock prices.
* **`scikit-learn`**: For data scaling (`StandardScaler`) and dimensionality reduction (`PCA`).
* **`pandas` & `numpy`**: For data manipulation, covariance matrix estimation, and portfolio calculations.
* **`matplotlib` & `seaborn`**: For generating publication-quality heatmaps, performance driver bar charts, and scatter plots of the Efficient Frontier.

---

## 📊 Methodology & Key Findings

### 1. Principal Component Analysis (PCA)
* **Explained Variance:** The first principal component (PC1) explains **22.04%** of the portfolio's total daily return variance.
* **Top System Drivers:** Financial stocks (`MS`, `GS`, `BAC`, `JPM`) hold the highest positive loadings on PC1, signaling that the current market regime is heavily driven by financial sector conditions.
* **Defensive Hedges:** Energy (`XOM`, `COP`, `CVX`) and Consumer Defensive staples (`KO`, `COST`) display negative loadings, demonstrating their utility as uncorrelated hedges during general market swings.

### 2. Portfolio Optimization
Through a 5,000-iteration random weight simulation, the portfolio that maximizes the Sharpe Ratio (return-to-risk metric) constructs the following strategic allocations:

* 🏆 **Core Holdings:** `COST` (12.16%), `AMZN` (11.51%), `MSFT` (9.19%), `UNH` (9.06%)
* 🛡️ **Defensive Anchors:** `XOM` (8.36%), `PFE` (5.77%), `PEP` (5.53%)
* 📉 **Minimized / Underweighted:** Volatile or highly correlated laggards like `GS` (0.30%) and `COP` (0.43%)

---

## 🚀 How to Run the Code

1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/portfolio-pca-optimization.git
   cd portfolio-pca-optimization
Install required dependencies:

pip install pandas numpy yfinance scikit-learn matplotlib seaborn
Run the analysis scripts or load the provided Jupyter/Colab notebook to visualize the outputs.

📈 Visualizations Included
Top 10 Individual Stock Drivers: Bar chart showing PC1 loading weights.
Average Sector Impact: Visual representation of average absolute loading across sectors.
Interactive Correlation Heatmap: Clean visualization of stock-to-stock dependencies.
Efficient Frontier Scatter Plot: Color-coded distribution of simulated portfolios showing the Max Sharpe optimal point.
