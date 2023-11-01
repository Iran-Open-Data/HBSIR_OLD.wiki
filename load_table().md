Overview
--------

Load a DataFrame for the given table name and year(s).

This function loads original and standard tables.
Original tables are survey tables and available in three types:
original, cleaned and processed.

- The 'original' dataset contains the raw data, identical to the
survey data, without any modifications.
- The 'cleaned' dataset contains the raw data with added column
labels, data types, and removal of irrelevant values, but no
changes to actual data values.
- The 'processed' dataset applies operations like adding columns,
calculating durations, and standardizing tables across years.

Standard tables are defined in this package to facilitate
working with the data and are only available in processed form.

For more information about available tables check the
[tables wiki page](https://github.com/Iran-Open-Data/HBSIR/wiki/Tables).

Parameters
----------
table_name : str
    Name of the table to load.
years : _Years, default "last"
    Year or list of years to load data for.
dataset : str, default "processed"
    Which dataset to load from - 'processed', 'cleaned', or 'original'.
on_missing : str, default "download"
    Action if data is missing - 'error', 'download', or 'create'
recreate : bool, default False
    Whether to recreate the data instead of loading it
redownload : bool, default False
    Whether to re-download the data instead of loading it
save_downloaded : bool, default True
    Whether to save downloaded data
save_created : bool, default True
    Whether to save newly created data

Returns
-------
DataFrame
    Loaded data for the specified table and years.

Examples
--------
```python
df = load_table('food')
# Loads processed 'food' table from original survey tables for latest available year
```

```python
df = load_table('Expenditures', '1399-1401')
# Loads standard 'Expenditures' table for years 1399 - 1401
```

Raises
------
FileNotFoundError
    If data is missing and on_missing='error'.