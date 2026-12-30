# Technical Requirements

**Status:** Draft

## 1. Development environment

- Operating system: Windows.
- Editor: Visual Studio Code.
- Terminal: Git Bash.
- Execution environment: Local computer.
- Source control: Git and GitHub.

## 2. Proposed technology stack

| Layer | Proposed technology |
|---|---|
| Initial data files | CSV and Excel |
| Database | Microsoft SQL Server |
| Query and transformation | SQL |
| Programming and analytics | Python |
| Visual reporting | Microsoft Power BI |
| AI assistant | To be determined |
| Version control | Git |

## 3. Technical expectations

### Data

- Use consistent data types and naming conventions.
- Define primary and foreign keys.
- Validate required fields and relationships.
- Document units, currencies and calculation rules.
- Preserve source data separately from processed data.

### Database

- Use a relational database design.
- Enforce appropriate data integrity constraints.
- Avoid unnecessary duplication.
- Support farm, crop and reporting-period analysis.

### Analytics

- Make calculations reproducible.
- Separate actual results from forecasts.
- Evaluate forecast performance against held-out actual data.

### AI

- Ground answers in verified analytical outputs.
- Do not invent business figures.
- Communicate uncertainty and limitations.
- Keep human decision-makers responsible for business decisions.

## 4. Constraints

- Prioritise free or locally available services.
- Avoid unnecessary infrastructure complexity.
- Build the first version incrementally.
- Confirm tool compatibility before implementation.
