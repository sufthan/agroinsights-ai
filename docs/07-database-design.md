# Database Design

**Status:** Preliminary design

## 1. Proposed entities

1. Farms
2. Crops
3. Seasons
4. Production
5. ExpenseCategories
6. Expenses
7. Buyers
8. Sales
9. Calendar

## 2. Proposed relationships

- One farm can have many production records.
- One crop can have many production records.
- One season can have many production records.
- One farm can have many expense records.
- One expense category can classify many expenses.
- One farm can have many sales records.
- One crop can appear in many sales records.
- One buyer can have many sales records.

## 3. Preliminary design decisions

### Inventory

The initial inventory estimate will be derived from recorded harvest
quantities less recorded sales quantities, subject to documented
adjustments and consistent units.

A separate stock-movement system may be introduced if the business
scenario requires more detailed inventory tracking.

### Shared expenses

Some expenses may relate to an entire farm rather than a single crop.
The design must distinguish farm-level expenses from crop-attributed
expenses and document any allocation method.

### Profitability

Production expenditure, cost of goods sold and operating expenses
must not be treated as interchangeable.

The final financial measures and allocation rules must be defined
before profitability calculations are implemented.

## 4. Next design tasks

- Define primary keys and foreign keys.
- Define field names and data types.
- Establish nullability and validation rules.
- Decide how shared expenses will be represented.
- Produce an entity-relationship diagram.
- Validate the schema against the reporting requirements.
