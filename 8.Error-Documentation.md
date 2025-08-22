# ERRORS

---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
Cell In[43], <a href='vscode-notebook-cell:?execution_count=43&line=4'>line 4</a>
      <a href='vscode-notebook-cell:?execution_count=43&line=1'>1</a> from lifelines import CoxPHFitter
      <a href='vscode-notebook-cell:?execution_count=43&line=3'>3</a> cph = CoxPHFitter()
----> <a href='vscode-notebook-cell:?execution_count=43&line=4'>4</a> cph.fit(
      <a href='vscode-notebook-cell:?execution_count=43&line=5'>5</a>     merged_data,
      <a href='vscode-notebook-cell:?execution_count=43&line=6'>6</a>     duration_col="time",
      <a href='vscode-notebook-cell:?execution_count=43&line=7'>7</a>     event_col="status",
      <a href='vscode-notebook-cell:?execution_count=43&line=8'>8</a> )
     <a href='vscode-notebook-cell:?execution_count=43&line=10'>10</a> significant_genes = cph.summary[cph.summary["p"] < 0.05].index.tolist()
     <a href='vscode-notebook-cell:?execution_count=43&line=11'>11</a> print(f"Number of significant genes: {len(significant_genes)}")

File /opt/anaconda3/lib/python3.9/site-packages/lifelines/utils/__init__.py:56, in CensoringType.right_censoring.<locals>.f(model, *args, **kwargs)
     <a href='/opt/anaconda3/lib/python3.9/site-packages/lifelines/utils/__init__.py:53'>53</a> @wraps(function)
     <a href='/opt/anaconda3/lib/python3.9/site-packages/lifelines/utils/__init__.py:54'>54</a> def f(model, *args, **kwargs):
     <a href='/opt/anaconda3/lib/python3.9/site-packages/lifelines/utils/__init__.py:55'>55</a>     cls.set_censoring_type(model, cls.RIGHT)
---> <a href='/opt/anaconda3/lib/python3.9/site-packages/lifelines/utils/__init__.py:56'>56</a>     return function(model, *args, **kwargs)

File /opt/anaconda3/lib/python3.9/site-packages/lifelines/fitters/coxph_fitter.py:290, in CoxPHFitter.fit(self, df, duration_col, event_col, show_progress, initial_point, strata, weights_col, cluster_col, robust, batch_mode, timeline, formula, entry_col, fit_options)
    <a href='/opt/anaconda3/lib/python3.9/site-packages/lifelines/fitters/coxph_fitter.py:184'>184</a> """
    <a href='/opt/anaconda3/lib/python3.9/site-packages/lifelines/fitters/coxph_fitter.py:185'>185</a> Fit the Cox proportional hazard model to a right-censored dataset. Alias of `fit_right_censoring`.
    <a href='/opt/anaconda3/lib/python3.9/site-packages/lifelines/fitters/coxph_fitter.py:186'>186</a> 
   (...)
    <a href='/opt/anaconda3/lib/python3.9/site-packages/lifelines/fitters/coxph_fitter.py:287'>287</a> 
...
-> <a href='/opt/anaconda3/lib/python3.9/site-packages/lifelines/utils/__init__.py:1176'>1176</a>     raise TypeError("NaNs were detected in the dataset. Try using pd.isnull to find the problematic values.")
   <a href='/opt/anaconda3/lib/python3.9/site-packages/lifelines/utils/__init__.py:1178'>1178</a> try:
   <a href='/opt/anaconda3/lib/python3.9/site-packages/lifelines/utils/__init__.py:1179'>1179</a>     infs = np.isinf(df_or_array)

TypeError: NaNs were detected in the dataset. Try using pd.isnull to find the problematic values.
Output is truncated. View as a [scrollable element](command:cellOutput.enableScrolling?948cde0c-49a4-4b2b-ab69-7063405d7630) or open in a [text editor](command:workbench.action.openLargeOutput?948cde0c-49a4-4b2b-ab69-7063405d7630). Adjust cell output [settings](command:workbench.action.openSettings?%5B%22%40tag%3AnotebookOutputLayout%22%5D)...

This is from chatgpt

The error indicates that there are NaN (missing) values in your dataset (merged_data). The CoxPHFitter from the lifelines package cannot handle missing values, and you need to deal with them before fitting the model.

Here’s how you can troubleshoot and fix the issue:

**Steps to Resolve**
Check for Missing Values: Use pd.isnull() or pd.DataFrame.isna() to find missing values in your DataFrame.


print(merged_data.isnull().sum())

This will display the number of missing values in each column.

****Handle Missing Values:****

Drop Rows with Missing Values: If you are okay with removing rows containing missing values:


merged_data = merged_data.dropna()

Impute Missing Values: Replace missing values with a suitable statistic, such as the mean or median.


merged_data.fillna(merged_data.median(), inplace=True)

Verify Data After Handling Missing Values: Confirm there are no NaN values left in the dataset:


print(merged_data.isnull().sum())

Re-run the Cox Proportional Hazards Model: After cleaning the data, run your code again:

cph.fit(
    merged_data,
    duration_col="time",
    event_col="status"
)
### This are the resources
**Working with lifelines Library**

1.**_Lifelines Tutorial on CoxPHFitter_**:  https://lifelines.readthedocs.io/en/latest/Survival%20Regression.html

2.**_GitHub Repository: Lifelines Examples_** : https://github.com/CamDavidsonPilon/lifelines

**Survival Analysis Resources**

1. **_Lifelines Documentation_** :https://lifelines.readthedocs.io/en/latest/

2. **_Book: Practical Statistics for Data Scientists_** :https://www.amazon.com/Practical-Statistics-Data-Scientists-Essential/dp/149207294X(paid resource)

