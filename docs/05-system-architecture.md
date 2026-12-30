# System Architecture

**Status:** Proposed architecture

## 1. Architecture overview

The proposed system follows a data-to-decision workflow.

    Excel / CSV source records
             |
             v
    Data validation and preparation
             |
             v
    Microsoft SQL Server
             |
             v
    Python analytics and forecasting
             |
             +------------------+
             |                  |
             v                  v
       Power BI dashboard   Verified analytical outputs
                                |
                                v
                         AI analytical assistant
                                |
                                v
                         Management decision support

## 2. Component responsibilities

### Data sources

Synthetic records representing production, expenses, sales, farms,
crops and reporting periods.

### Data preparation

Inspect, clean, standardise and validate incoming records.

### Database

Store structured business information and support repeatable queries.

### Python

Perform analytical calculations, prepare forecasting data and evaluate
forecast performance.

### Power BI

Present key performance indicators, comparisons, trends and management
reports.

### AI assistant

Explain analytical findings and answer business questions using
verified data and calculations.

## 3. Architectural principles

- Keep source data separate from processed data.
- Maintain traceability between source records and analytical results.
- Avoid embedding unsupported assumptions in AI responses.
- Design components so they can be tested independently.

This architecture is provisional and may be refined during implementation.
