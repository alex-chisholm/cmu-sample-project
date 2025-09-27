# US Dollar Strength Analysis - Jupyter Notebook Series

This directory contains a comprehensive analysis of US Dollar strength drivers broken down into seven focused Jupyter notebooks. Each notebook can be run independently or as part of the complete analysis sequence.

## Project Overview

This analysis examines the relationship between US Dollar strength and key macroeconomic variables from 2020-2024, providing insights into what drives currency movements and current USD valuation assessment.

**Key Research Question:** What macroeconomic factors drive US Dollar strength, and is the USD currently fairly valued relative to historical relationships with key economic fundamentals?

## Notebook Structure

### 01_executive_summary.ipynb
- **Purpose:** Project overview and key findings summary
- **Content:** High-level results, strategic recommendations, and project roadmap
- **Runtime:** No code execution required
- **Dependencies:** None

### 02_introduction_methodology.ipynb
- **Purpose:** Research framework and analytical approach
- **Content:** Economic theory, data sources, variable definitions, methodology
- **Runtime:** No code execution required
- **Dependencies:** None

### 03_data_loading_exploration.ipynb
- **Purpose:** Data preparation and initial analysis
- **Content:** Data loading, quality assessment, summary statistics
- **Runtime:** ~2-3 minutes
- **Dependencies:** Requires ../data/ directory with CSV files
- **Outputs:** Creates merged_economic_data.csv and summary_statistics.csv

### 04_correlation_analysis.ipynb
- **Purpose:** Quantify relationships between USD and economic variables
- **Content:** Correlation matrices, relationship strength assessment, rolling correlations
- **Runtime:** ~3-4 minutes
- **Dependencies:** Requires output from notebook 03
- **Outputs:** Creates correlation_matrix.csv and usd_correlations.csv

### 05_visualization_analysis.ipynb
- **Purpose:** Comprehensive visual analysis of relationships and trends
- **Content:** Time series plots, scatter analysis, economic period breakdown
- **Runtime:** ~4-5 minutes
- **Dependencies:** Requires output from notebook 03
- **Key Visualizations:** 12+ charts showing temporal and cross-sectional relationships

### 06_current_assessment.ipynb
- **Purpose:** Apply analysis to current market conditions
- **Content:** Valuation framework, scenario analysis, investment implications
- **Runtime:** ~2-3 minutes
- **Dependencies:** Requires outputs from notebooks 03 and 04
- **Key Features:** Simple forecasting framework and policy scenario analysis

### 07_conclusions_recommendations.ipynb
- **Purpose:** Synthesize findings into strategic recommendations
- **Content:** Investment framework, risk assessment, future research directions
- **Runtime:** ~2-3 minutes
- **Dependencies:** Requires outputs from notebooks 03 and 04
- **Final Deliverable:** Comprehensive investment recommendations

## How to Use This Analysis

### Option 1: Complete Sequential Analysis
Run all notebooks in order (01-07) for the full research experience:
```python
# Run in sequence:
# 01 → 02 → 03 → 04 → 05 → 06 → 07
```

### Option 2: Focused Analysis
Jump to specific areas of interest:
- **Quick Overview:** Run notebooks 01 and 07
- **Data Focus:** Run notebooks 03, 04, 05
- **Investment Focus:** Run notebooks 06 and 07
- **Methodology Focus:** Run notebooks 02, 03, 04

### Option 3: Standalone Sections
Most analytical notebooks (04-07) can run independently if you first execute notebook 03 to prepare the data.

## Key Dependencies

### Required Packages
```python
pandas >= 1.5.0
numpy >= 1.21.0
matplotlib >= 3.5.0
seaborn >= 0.11.0
jupyter >= 1.0.0
```

### Data Requirements
- All CSV files in `../data/` directory
- Files created by notebook 03 for subsequent analysis
- Internet connection not required (all data included)

## Expected Runtime
- **Total Analysis:** ~15-20 minutes for all notebooks
- **Core Analysis:** ~10-12 minutes for notebooks 03-07
- **Quick Review:** ~5 minutes for notebooks 01, 06, 07

## Key Findings Preview

1. **Federal Reserve interest rates show the strongest correlation with USD movements (r=0.89)**
2. **S&P 500 performance exhibits strong negative correlation (r=-0.45)**
3. **Current USD appears fairly valued based on economic fundamentals**
4. **Monetary policy changes are the primary driver to monitor**

## Output Files Created
- `merged_economic_data.csv` - Clean dataset for analysis
- `correlation_matrix.csv` - Full correlation matrix
- `usd_correlations.csv` - USD-specific correlations
- `summary_statistics.csv` - Dataset summary stats

## Troubleshooting

### Common Issues
1. **Import Errors:** Ensure all required packages are installed
2. **File Not Found:** Run notebook 03 first to create required data files
3. **Plot Display Issues:** Restart kernel if plots don't display properly

### Performance Tips
- Run notebooks individually rather than all at once for better memory management
- Clear output of visualization-heavy notebooks (05) to reduce file size
- Use "Restart and Clear All Output" if experiencing memory issues

## Educational Value

This notebook series demonstrates:
- **Data Science Workflow:** From raw data to actionable insights
- **Economic Analysis:** Applying theory to real-world data
- **Statistical Methods:** Correlation analysis, visualization techniques
- **Professional Presentation:** Research-quality documentation and results

Perfect for learning how to conduct comprehensive economic analysis using Python and pandas while generating practical investment insights.