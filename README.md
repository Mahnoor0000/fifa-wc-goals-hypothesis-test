# FIFA World Cup Goals — Hypothesis Testing Project

This project analyzes whether the **average number of goals scored per match** in **women's FIFA World Cup** matches differs from the **men's FIFA World Cup** matches since **2002-01-01**.  
The analysis includes exploratory data analysis (EDA), visualizations, and a formal hypothesis test using the **Mann–Whitney U test**.


---

##  Analysis Workflow
###  Exploratory Data Analysis
- Loaded FIFA match datasets for men and women.
- Inspected structure (`.info()`), column names, and value counts (especially for `tournament`).
- Filtered to include **only FIFA World Cup matches** (not qualifiers) **after 2002-01-01**.
- Created a new feature `goals_scored = home_score + away_score`.


###  Hypothesis Test
- **Null Hypothesis (H₀):** Mean number of goals per match in women’s WC ≤ men’s WC.  
- **Alternative Hypothesis (H₁):** Mean number of goals per match in women’s WC > men’s WC.  
- **Test Used:** Mann–Whitney U test (non-parametric, right-tailed).  
- **Significance Level:** α = 0.01 (1%).  

Result is stored as:
```python
result_dict = {"p_val": p_val, "result": "reject" or "fail to reject"}
