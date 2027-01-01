## Data Quality Checks & Validation

During Excel analysis, I performed the following data quality checks:

### 1. Missing Values
- Checked all dataset columns for missing values.
- Result: 0 missing values found.

### 2. Duplicate Detection
- Checked duplicate Order IDs using Excel formulas.
- Checked complete row duplicates across all 12 columns.
- Result: No duplicate Order IDs or identical rows found.

### 3. Data Validation
Validated the following fields:
- Quantity
- Unit Price
- Discount
- Customer Rating
- Delivery Days
- Revenue

No invalid values were identified in these checks.

### 4. Future Date Investigation
- Identified 3,173 future-dated records out of 5,000 orders.
- Created a separate `Date_Status` column using Excel IF formula.
- Classified records as `Future Date` or `Valid Date`.
- Recommended verifying flagged dates against the original data source before correction or exclusion.

### 5. Revenue Validation
- Recalculated revenue using Quantity, Unit Price and Discount.
- Compared calculated revenue with the existing Revenue column.
- Identified 92 mismatched records.
- Created `Revenue_Status` and `Revenue_Difference` columns.
- All 92 mismatches showed a difference of 0.01.
- Identified a possible rounding precision discrepancy and recommended verifying the original calculation method.

### Tools Used
- Microsoft Excel
- Excel Formulas: IF, COUNTIF, COUNTIFS, UNIQUE, SUMPRODUCT, ROUND
- Data Validation and Duplicate Detection