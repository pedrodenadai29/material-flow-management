# Material Flow & Hub Management

![JavaScript](https://img.shields.io/badge/JavaScript-16324F?style=flat-square) ![Chart.js](https://img.shields.io/badge/Chart.js-096B66?style=flat-square) ![XLSX](https://img.shields.io/badge/XLSX-365B89?style=flat-square)

[Português (Brasil)](README.pt-BR.md) · [Automated checks](https://github.com/pedrodenadai29/material-flow-management/actions) · [Visual portfolio](https://github.com/pedrodenadai29/pedrodenadai29/blob/main/docs/portfolio-previews.md)

## Overview

Local web application for internal material flow monitoring, discrepancy reporting and operational hub management.

## Worked example

A discrepancy that disappears from the cumulative balance can still explain a shift disruption. Match the item and operation across both views.

| Scenario | How to read it |
| --- | --- |
| 100 units expected, 96 observed | Investigate the four-unit difference at its source. |
| Four units adjusted later | Check the timing and reason in the audit history before closing the review. |

## How do I trace a material discrepancy?

1. Load the XLSX workbook and select a department in the daily view. Identify the material and routing operation where the difference appeared.
2. Record the discrepancy and inspect the adjustment history. Check the same scope in the cumulative view for recurring differences.
3. The daily view supports shift checks. The cumulative view and audit trail help explain when the balance changed.

## Workflow

```mermaid
flowchart TD
    A["Workbook"] --> B["Department flow"]
    B --> C["Daily view"]
    B --> D["Cumulative view"]
    C --> E["Discrepancies"]
    E --> F["Audit trail"]
```

**Explore the code** · [index.html](index.html)

## Features

- Daily dashboard and cumulative management view.
- Material flow by sector and routing operation; discrepancy registration, adjustment and lookup.
- Audit records, XLSX import, report/history export, KPIs, charts and filters.

## Visual demonstration

![Hub dashboard — empty demonstration](https://raw.githubusercontent.com/pedrodenadai29/pedrodenadai29/f6f7206f326c75eed7453d5fefc416accbfad204/docs/previews/gestao-de-hub.jpg)

Reviewed dashboard with no production records.

## Technology stack

HTML, CSS, JavaScript, Chart.js and Highcharts; CDN resources; browser localStorage.

## Installation and usage

Use a modern browser and internet access for external assets. With Python 3 installed, run:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

## Data, security and limitations

Local browser storage is limited to its origin and profile. There is no identified backend or shared database in this version. Do not use this demonstration as a multi-user operational system without server-side authorization, shared persistence, centralized audit and backup.

## Project documentation

[Project context](PROJECT_CONTEXT.md) · [Changelog](CHANGELOG.md) · [Security](SECURITY.md)
