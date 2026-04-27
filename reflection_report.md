# Reflection Report (ACC102 Mini Assignment)

## Analytical problem and intended user
My analytical problem is to compare post-crisis macroeconomic resilience across three major economies (China, the United States, and the United Kingdom) using annual data from 2014 to 2023. I defined resilience as the ability to recover growth while controlling unemployment and inflation after the 2020 shock. The intended user is a junior business analyst or internship-level decision support user who needs a concise, data-supported view before discussing international expansion, procurement exposure, or demand risk across markets.

## Dataset and why it was selected
I selected a compact panel dataset with three core indicators: GDP growth (%), unemployment (%), and inflation (%), for three countries over ten years. The base dataset is stored in `data/worldbank_macro_panel_2014_2023.csv`, and its indicator basis comes from World Bank Open Data annual macro series. I used this base dataset for three reasons. First, it is directly related to business and economics contexts, which fits the module requirement. Second, the variables provide a balanced view of growth, labour market conditions, and price stability, allowing me to discuss trade-offs rather than one single indicator. Third, the dataset size is manageable for a transparent and reproducible mini-assignment workflow, so I could focus on analytical logic and communication quality.

The data were compiled and accessed on 17 April 2026 for this educational project.

## Python methods used
I structured the notebook into a full workflow: problem statement, loading, cleaning, transformation, analysis, visualisation, and interpretation.

In Python, I used `pandas` for data loading and table transformations. I checked data types, missing values, and descriptive ranges to validate data quality before doing any interpretation. I then created a period label variable with three phases: `Pre-2020`, `2020 Shock`, and `2021-2023 Recovery`. This transformation helped convert raw year values into business-meaningful regimes.

For analysis, I computed country-level averages, period-level means, and annual pooled means. I also measured volatility by standard deviation for each indicator and country, because volatility matters for risk-sensitive users. In addition, I estimated the pooled correlation between GDP growth and unemployment to test whether the expected negative relationship appears in this sample. To deepen comparison quality, I created derived-data views: year-over-year changes by country and a simple resilience score ranking. Finally, I used `matplotlib` and `seaborn` to produce clear line plots, bar charts, scatter plots, boxplots, and a heatmap so that a non-technical user can quickly understand trend differences.

## Main insights and outputs
The outputs show three key patterns. First, 2020 is a structural break: GDP growth dropped sharply in the US and UK, and unemployment increased strongly, while China also slowed but with a smaller output decline. Second, recovery in GDP appears in 2021, but inflation pressure became the next risk in 2022-2023, especially in the UK and US. Third, unemployment volatility is lower in China during this period, which may imply more stable labour market outcomes in this specific sample.

The pooled GDP-unemployment correlation is negative, supporting macroeconomic intuition that weaker growth is generally associated with higher unemployment. This supports the usefulness of the selected indicators for quick business risk scanning. The final product combines tables and charts to turn this into a practical narrative rather than isolated statistics.

## Limitations, reliability, and improvements
This project has several limitations. The sample includes only three countries and three core indicators, so it cannot represent global macro conditions comprehensively. The annual frequency also hides within-year shocks. In addition, the derived indicators (especially the resilience score) are heuristic and intended for comparison rather than causal inference.

To improve the project, I would add interest rates, exchange-rate movement, current-account balance, and fiscal indicators. I would also test simple clustering or scoring methods to create a reusable “macro risk dashboard” feature for end users.

## Personal contribution, decisions, and learning
My main contribution was designing the product logic from user need to analytical output, not only writing code. I made decisions on indicator selection, period segmentation, and chart design to make results understandable to non-technical audiences. I learned that clear framing and reproducibility are as important as coding correctness. I also learned to keep scope realistic: a smaller but coherent workflow is more valuable than adding complex methods that I cannot fully explain.

## AI disclosure
- Tool: OpenAI Codex (Cursor integrated assistant), model version: as provided in Cursor environment  
- Access date: 17 April 2026  
- Use: helped draft project structure, improve English phrasing of README/reflection, and suggest notebook sectioning ideas  
- My role: I reviewed, edited, and validated all final analytical logic, outputs, and conclusions before submission.
