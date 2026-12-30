# Testing and Validation Plan

**Status:** Planned

Testing will be performed throughout development.

## 1. Data validation

- Check missing and duplicate records.
- Check data types and formats.
- Check valid date ranges.
- Check numeric values and units.
- Check primary and foreign key integrity.
- Check business-rule compliance.

## 2. Database testing

- Verify table creation.
- Verify relationships and constraints.
- Test representative SQL queries.
- Reconcile query outputs with source records.

## 3. Analytics testing

- Verify KPI formulas.
- Reconcile calculated totals.
- Test farm, crop and year comparisons.
- Check expense allocation assumptions.

## 4. Forecast evaluation

Forecasts will be compared with actual observations that were not
used to train or fit the forecasting method.

Appropriate error measures will be selected based on the data and
forecasting task.

## 5. Dashboard testing

- Verify displayed values against validated analytical results.
- Test filters and interactions.
- Check labels, units and reporting periods.

## 6. AI assistant evaluation

- Test factual accuracy.
- Test numerical consistency.
- Test grounding in analytical results.
- Test handling of missing information.
- Test whether unsupported conclusions are avoided.

Actual test cases, results and evidence will be added during development.
