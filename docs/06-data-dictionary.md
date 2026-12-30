# Data Dictionary

**Status:** Preliminary

The following describes the initial data entities. Detailed field-level
definitions, data types, constraints and examples will be added before
database implementation.

| Entity | Purpose |
|---|---|
| Farms | Details of the three commercial farms |
| Crops | Crop reference information |
| Seasons | Agricultural reporting seasons |
| Production | Crop production and harvest records |
| ExpenseCategories | Classification of business expenses |
| Expenses | Recorded farm and crop-related expenses |
| Buyers | Customer and buyer reference information |
| Sales | Crop sales transactions |
| Calendar | Reporting dates and time attributes |

## Important data conventions

- Currency: Nigerian Naira (NGN / ₦).
- Historical reporting period: 2023–2025.
- Production quantity: metric tonnes, unless a field specifies otherwise.
- Land area: hectares.
- Yield: metric tonnes per hectare.
- Dates: ISO 8601 format where practical (YYYY-MM-DD).

## Data quality considerations

The synthetic dataset will deliberately contain selected data-quality
issues for testing, including:

- Missing values.
- Duplicate records.
- Inconsistent text formats.
- Invalid dates.
- Incorrect or inconsistent units.
- Referential integrity problems.

These issues will be documented and controlled so that the clean
analytical dataset can be distinguished from the original data.
