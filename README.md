# Supply Chain Analysis 📦

A data analysis project examining inventory management, stockout risk, and supply chain health metrics for a product portfolio. This project combines Python-based data processing with interactive Tableau visualizations to identify at-risk SKUs and optimize inventory decisions.

## Dashboard
![Supply Chain Analysis Dashboard](Dashboard1.png)

**[View the Interactive Tableau Dashboard](https://public.tableau.com/views/supply-chain-analysis/Dashboard1)**

## 📋 Overview

This analysis transforms raw supply chain data into actionable inventory intelligence by:

- Calculating days of stock remaining based on sales velocity
- Flagging SKUs requiring immediate reorder or showing overstock conditions
- Estimating carrying costs and stockout revenue risk
- Computing a composite SKU health score (0–100)
- Visualizing risk exposure across product categories, suppliers, and routes

## 📁 Project Structure

```
supply-chain-analysis/
├── data/
│   ├── raw/
│   │   ├── supply_chain_data.csv      # Original dataset (100 SKUs, 24 columns)
│   │   └── profile_report.txt         # Automated data profiling report
│   ├── clean/
│   │   └── supply_chain_clean.csv     # Standardized categorical values
│   └── enriched/
│       └── supply_chain_enriched.csv  # Clean data + calculated metrics
├── notebooks/
│   └── main.ipynb                     # Data cleaning & enrichment pipeline
├── supply-chain-analysis.twb          # Tableau workbook (unpackaged)
├── supply-chain-analysis.twbx         # Tableau workbook (packaged with data)
├── pyproject.toml                     # Python dependencies
└── README.md
```

## 🔢 Data Dictionary

### Source Data
The dataset contains one record per SKU with 24 fields covering product, sales, inventory, supplier, manufacturing, shipping, and quality information.

| Group | Fields |
|-------|--------|
| Product & Sales | `Product type`, `SKU`, `Price`, `Number of products sold`, `Revenue generated`, `Customer demographics` |
| Inventory & Ordering | `Availability`, `Stock levels`, `Order quantities`, `Lead times` |
| Supplier & Production | `Supplier name`, `Location`, `Lead time`, `Production volumes`, `Manufacturing lead time`, `Manufacturing costs` |
| Shipping & Transport | `Shipping times`, `Shipping carriers`, `Shipping costs`, `Transportation modes`, `Routes`, `Costs` |
| Quality | `Inspection results`, `Defect rates` |

### Calculated Fields

| Field | Logic | Interpretation |
|-------|-------|----------------|
| `avg_daily_sales` | Units sold ÷ 30 | Assumes 30-day sales period |
| `days_of_stock` | Stock levels ÷ avg daily sales | Days until stockout at current velocity |
| `reorder_flag` | Days of stock vs. supplier lead time | **Reorder Now** (< lead time), **Monitor** (< 1.5× lead time), **OK** |
| `overstock_flag` | Days of stock > 90 | Marks potential overstock |
| `unit_cost_est` | 60% of price | Estimated COGS |
| `carrying_cost_est` | Stock × unit cost × 25% | Annual holding cost estimate |
| `stockout_revenue_risk` | Daily revenue × uncovered days | Revenue at risk during stockout gap |
| `sku_health_score` | 100 − penalties | 0–100 composite health indicator |

## 🚀 Getting Started

### Prerequisites
- Python ≥ 3.14
- [uv](https://github.com/astral-sh/uv) package manager
- Tableau Desktop or Tableau Public (for viewing/editing dashboards)

### Installation

```bash
# Clone the repository
git clone https://github.com/samuel-jinadu/supply-chain-analysis.git
cd supply-chain-analysis

# Install dependencies
uv sync
```

### Running the Analysis

```bash
# Launch Jupyter
uv run jupyter notebook notebooks/main.ipynb
```

The notebook will:
1. Load raw data from `data/raw/supply_chain_data.csv`
2. Standardize categorical values
3. Calculate inventory metrics and flags
4. Export cleaned and enriched datasets

### Viewing the Dashboard

- **Option 1:** Open `supply-chain-analysis.twbx` in Tableau Desktop/Public
- **Option 2:** Visit the [live dashboard](https://public.tableau.com/views/supply-chain-analysis/Dashboard1)

## 📊 Key Metrics

Based on the current dataset (100 SKUs):

| Metric | Value |
|--------|-------|
| SKUs Analyzed | 100 |
| Total Stockout Revenue Risk | Calculated in dashboard |
| SKUs Flagged "Reorder Now" | See dashboard |
| Average SKU Health Score | See dashboard |
| Total Overstock Carrying Cost | Calculated in dashboard |

## ⚠️ Assumptions & Limitations

- **Sales Period:** Assumes `Number of products sold` represents a 30-day period
- **Lead Time:** Uses supplier `Lead time` (singular) for replenishment calculations
- **Cost Estimates:** 60% COGS and 25% annual carrying cost are industry heuristics, not SKU-specific accounting figures
- **Health Score:** Rule-based indicator; does not capture all operational factors
- **Constant Velocity:** Assumes steady daily sales during stockout gaps

## 🛠️ Technologies Used

| Tool | Purpose |
|------|---------|
| Python 3.14 | Data processing |
| pandas | Data manipulation |
| NumPy | Numerical operations |
| Jupyter | Interactive analysis |
| Tableau | Visualization & dashboarding |
| uv | Dependency management |

## 📄 Data Source

[Supply Chain Analysis Dataset](https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis) on Kaggle

## 📝 License

This project is licensed under the MIT License—see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Samuel**  
- GitHub: [samuel-jinadu](https://github.com/samuel-jinadu)
- Tableau Public: [samuel.jinadu](https://public.tableau.com/app/profile/samuel.jinadu)