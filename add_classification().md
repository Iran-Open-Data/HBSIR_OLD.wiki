Overview
--------

Add commodity or occupation classification to the table.

Parameters
----------

table : DataFrame
    DataFrame containing 'Code' column to classify.
name : str, optional
    Name of classification to apply.
classification_type : {'commodity', 'occupation'}, optional
    Type of classification system. Inferred if not specified.
labels : tuple of str, optional
    Names of classification levels.
levels : tuple of int, optional
    Number of digits for each classification level.
drop_value : bool, optional
    Whether to drop unclassified values.
output_column_names : tuple of str, optional
    Names of output classification columns.
required_columns : tuple of str, optional
    Required columns in table.
missing_value_replacements : dict, optional
    Replacements for missing values in columns.
code_column_name : str, optional
    Name of code column.
year_column_name : str, optional
    Name of year column.
versioned_info : dict, optional
    Versioning information for classifier.

Returns
-------

DataFrame
    Input DataFrame with added classification columns.

Examples
--------

Commodity Classification
```python
import hbsir

# Load household expenditure data for year 1400
df = hbsir.load_table("Expenditures", years=1400)  

# Add SCI COICOP classification levels 1 and 2
df = hbsir.add_classification(df, levels=[1, 2])
```

Occupation Classification
```python
import hbsir

# Load employment income data for year 1400
df = hbsir.load_table("employment_income", years=1400)  

# Add ISCO classification level 1
df = hbsir.add_classification(df, levels=1)
```