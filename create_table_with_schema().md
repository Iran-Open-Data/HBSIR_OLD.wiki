Overview
--------

Create and load table based on input schema.

This function can be used in two ways:

1) If a schema dictionary is passed, it will generate a DataFrame
by loading or creating data that matches the schema.

2) If a string table name is passed, it will load the table with
that name from the external schema.

Parameters
----------

schema : dict or str
    Dictionary defining schema or string table name.
years : str, optional
    Year(s) to load.
on_missing : {'error', 'download', 'create'}, optional
    Action if data is missing.
save_downloaded : bool, optional
    Whether to save downloaded data.
save_created : bool, optional
    Whether to save newly created data.

Returns
-------

DataFrame
    Loaded or created DataFrame.

Examples
--------

```python
schema = {'table_list': ['food', 'tobacco'], 'years':'1398-1400'}
df = create_table_with_schema(schema)
```
```python
table_name = 'User_Defined_Table'
df = create_table_with_schema(table_name)
```
