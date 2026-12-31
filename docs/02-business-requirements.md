# Business Requirements

**Status:** Draft

## 1. Purpose

Define the business needs that AgroInsight AI is intended to address.

## 2. Business objectives

| ID | Objective |
|---|---|
| BO-001 | Consolidate agricultural business information. |
| BO-002 | Improve visibility into production performance. |
| BO-003 | Improve understanding of farm and crop costs. |
| BO-004 | Support revenue and profitability analysis. |
| BO-005 | Improve production and inventory monitoring. |
| BO-006 | Support evidence-based production planning. |
| BO-007 | Make management reporting more accessible. |

## 3. Intended users

| User | Main information needs |
|---|---|
| Managing Director | Overall performance and management insights |
| Farm Managers | Production, yield and farm-level costs |
| Finance Officers | Expenses, revenue and profitability |
| Inventory Officers | Harvest, sales and estimated stock balances |
| Business Analysts | Data quality, analysis and reporting |

These are proposed user roles for the fictional business scenario.

## 4. Expected business benefits

- More consistent reporting.
- Improved farm-to-farm comparisons.
- Better visibility of production costs.
- Improved understanding of crop profitability.
- More informed production planning.
- Faster access to management information.

## 5. Business success criteria

The completed project should demonstrate that users can:

1. Access consolidated and validated agricultural data.
2. Compare performance across farms, crops and years.
3. examine production costs, revenue and profitability.
4. Review production forecasts alongside actual results.
5. Ask questions about analytical results and receive grounded answers.

Success will be assessed through documented testing and evaluation.
## 6. Proposed farm and crop operating arrangement

The fictional enterprise will initially operate three farms with
different crop combinations.

| Farm | Crops |
|---|---|
| Farm 1 | Maize, Soybean |
| Farm 2 | Rice, Maize |
| Farm 3 | Sorghum, Soybean, Maize |

This arrangement supports comparative analysis across farms and crops.

Maize will provide a common crop for comparing production, yield,
cost and profitability across all three farms.

The arrangement is a baseline scenario, not a permanent restriction.
Crop allocation may change between agricultural seasons.

The system must therefore record farm-crop combinations at the
production-record or season level rather than assume that each farm
always cultivates the same crops.

## 7. Business-analysis implications

The system should support:

- Comparison of the same crop across different farms.
- Comparison of different crops within a farm.
- Analysis of farm-level crop portfolios.
- Identification of changes in crop allocation between seasons.
- Analysis of production costs and profitability by farm and crop.

## 8. Initial farm profiles and land-use requirements

The initial business scenario comprises three active farms:

| Farm ID | Farm name | Location | Total land area |
|---|---|---|---:|
| FRM-001 | GreenFields Chikun Farm | Chikun LGA, Kaduna State | 240 hectares |
| FRM-002 | GreenFields Igabi Farm | Igabi LGA, Kaduna State | 180 hectares |
| FRM-003 | GreenFields Zaria Farm | Zaria LGA, Kaduna State | 210 hectares |

These locations and land areas are illustrative assumptions for
the synthetic business scenario.

The system must:

- Assign each farm a unique and stable identifier.
- Store each farm's name, location, total land area and operating status.
- Distinguish total land area from seasonal cultivated area.
- Record cultivated area by farm, crop and agricultural season.
- Allow crop combinations and cultivated areas to change between seasons.
- Associate each farm with a manager identifier without requiring
  personal names in the initial dataset.

The combined illustrative landholding is 630 hectares.

Land-use and production reports must use the relevant seasonal
cultivated area rather than automatically treating the entire
farm landholding as cultivated.

## 9. Agricultural seasons and reporting requirements

The business requires reporting by both calendar year and
agricultural season.

For the initial scenario, the agricultural reporting season will
run from 1 March to the last day of February in the following year.

The system must:

- Assign every agricultural season a unique identifier and label.
- Store the season start date and end date.
- Associate production records with the appropriate farm, crop
  and agricultural season.
- Record actual planting and harvesting dates.
- Allow planting and harvesting to occur in different calendar years.
- Preserve actual transaction dates for sales, expenses and
  inventory movements.
- Support calendar-year and agricultural-season reports.
- Identify incomplete seasons and qualify comparisons involving
  partial periods.

The initial synthetic dataset covers 1 January 2023 to
31 December 2025. The 2022/23 and 2025/26 seasons will therefore
be partial within this dataset.

Where practical, harvested inventory and subsequent sales should
retain a traceable connection to the production season from which
the stock originated.
