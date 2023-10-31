## Overview
The Original_Expenditures table contains the all household expenditure data.  
**Investments are not included in this table.**

## Source tables
| Year           | 1363 | 1383 |
| -------------- | ---- | ---- |
| food           | ✅  | ✅   |
| tobacco        | 🔘  | ✅   |
| cloth          | ✅  | ✅   |
| home           | ✅  | ✅   |
| furniture      | ✅  | ✅   |
| medical        | ✅  | ✅   |
| transportation | ✅  | ✅   |
| communication  | 🔘  | ✅   |
| entertainment  | ✅  | ✅   |
| education      | 🔘  | ✅   |
| hotel          | 🔘  | ✅   |
| other          | ✅  | ✅   |
| durable        | ✅  | ✅   |
| investment     | ❌  | ❌   |

✅: Included

❌: Not included

🔘: Table does not exist in that year


## Columns

**Year**:  
Survey year.

**ID**:  
Unique household identifier.

**Table_Name**:  
Source expenditure table (e.g. food, clothing, transportation).

**Code**:  
Product code based on COICOP classification.

**Provision_Method**:  
How product was obtained - purchase, home production, public service, etc.

**Price_System**:  
Pricing system - free market or subsidized (only in early years).

**Amount**:  
Purchase quantity.

**Duration**:  
Period (in days) over which reported expenditure occurred.

**Price**:  
Price paid per unit (only in some years).

**Gross_Expenditure**:  
Total expenditure reported.

**Net_Expenditure**:  
Gross expenditure minus any resale amount.
