# ACC102 Mini Assignment - Track 2 (GitHub Data Analysis Project)

## 1. Problem and User
This project studies how growth, unemployment, and inflation moved across three major economies from 2014 to 2023.  
Target user: a first-year business analyst intern who needs a fast macro risk snapshot for market-entry discussion.

## 2. Data
- Dataset: `data/worldbank_macro_panel_2014_2023.csv`
- Scope: China, United States, United Kingdom, years 2014-2023
- Indicators: GDP growth (%), unemployment (%), inflation (%)
- Source basis: World Bank Open Data annual indicator series (compiled for educational use)
- Access/compilation date: 2026-04-17

## 3. Methods (Python workflow)
1. Load panel data and inspect types/missing values
2. Clean and validate numeric ranges (including duplicate and min/max checks)
3. Create period labels (`Pre-2020`, `2020 Shock`, `2021-2023 Recovery`)
4. Compute:
   - country-level averages
   - period-level averages
   - annual pooled means
   - GDP-unemployment correlation
   - volatility (std. dev.) by indicator
   - year-over-year changes by country
   - resilience score ranking
5. Visualize trends and risk profiles with line, bar, scatter, boxplot, and heatmap charts

## 4. Key Findings
- The 2020 shock caused the sharpest GDP decline and unemployment spike for the US and UK.
- China had lower unemployment volatility across the period, while UK inflation surged most in 2022-2023.
- GDP and unemployment show a clear negative relationship in pooled sample (consistent with macro intuition).
- Recovery speed differs: GDP rebounded in 2021, but inflation risk persisted afterward.
- The derived-data view (period profile, YoY shifts, resilience score) provides a clearer comparison of shock size, recovery pace, and relative macro stability.

## 5. Files Included
- `acc102_mini_assignment.ipynb` - full analysis notebook
- `data/worldbank_macro_panel_2014_2023.csv` - analysis dataset
- `reflection_report.md` - 500-800 word reflection

## 6. How to Run
1. Install Python 3.10+.
2. Install packages:
   - `pandas`
   - `matplotlib`
   - `seaborn`
3. Open and run `acc102_mini_assignment.ipynb` from top to bottom.

## 7. Product Link and Demo
- GitHub repository link: https://github.com/Huhu-zzz/acc102-data-product
- 1-3 min demo video link: https://video.xjtlu.edu.cn/Mediasite/Play/2f771731c9014ca5bbf0deb3ad356b981d
## 8. Limitations and Next Steps
- This is a compact educational dataset (3 countries, annual frequency), so results are illustrative rather than comprehensive.
- Derived indicators are heuristic comparison tools, not structural causal estimates.
- Next step: expand countries and add macro-financial variables such as rates, external balance, and debt for richer segmentation.
