# Functional Requirements

**Status:** Draft

| ID | Requirement | Priority |
|---|---|---|
| FR-001 | Maintain farm reference information. | High |
| FR-002 | Maintain crop reference information. | High |
| FR-003 | Record agricultural production information. | High |
| FR-004 | Record farm and crop-related expenses. | High |
| FR-005 | Record crop sales transactions. | High |
| FR-006 | Calculate production and yield indicators. | High |
| FR-007 | Analyse revenue, costs and profitability. | High |
| FR-008 | Estimate inventory balances using harvest and sales data. | High |
| FR-009 | Compare performance across farms, crops and years. | High |
| FR-010 | Present management dashboards and reports. | High |
| FR-011 | Generate and evaluate production forecasts. | Medium |
| FR-012 | Provide an AI assistant for questions about verified analytical results. | Medium |

## Additional functional expectations

- Users should be able to filter relevant reporting periods.
- Analytical calculations should have documented definitions.
- Data-quality problems should be identifiable.
- Forecasts should be distinguishable from actual observations.
- AI answers should identify the analytical information supporting them.
- Recommendations should not be presented as guaranteed outcomes.

## Acceptance testing

Each requirement will eventually have one or more test cases,
expected results and recorded outcomes.

## Additional functional requirements: agricultural seasons

| ID | Requirement |
|---|---|
| FR-013 | The system shall maintain agricultural season records with unique IDs, labels, start dates and end dates. |
| FR-014 | The system shall associate production records with a farm, crop and agricultural season. |
| FR-015 | The system shall capture actual planting and harvesting dates independently of calendar-year reporting. |
| FR-016 | The system shall support production cycles that cross calendar-year boundaries. |
| FR-017 | The system shall support reporting by calendar year and agricultural season. |
| FR-018 | The system shall identify partial seasons in the available dataset. |
| FR-019 | The system shall preserve actual transaction dates for sales, expenses and inventory movements. |
| FR-020 | The system should support tracing sold inventory back to its originating production season where the required records are available. |

A production record must not be assigned to a season solely
because its harvest occurred in a particular calendar year.
The agricultural season association must reflect the production
cycle being recorded.
