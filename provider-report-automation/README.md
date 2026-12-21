# Provider Report Automation — Healthcare Analytics Case Study

## Project Overview

A healthcare reporting automation initiative focused on reducing repetitive manual work in recurring provider reporting, improving consistency, and supporting controlled report distribution.

## My Role

I designed and implemented an AI-assisted reporting automation pilot using Power Query and Excel VBA to streamline recurring provider reporting workflows. My responsibilities included defining business rules, developing automation processes, validating report accuracy, and establishing human-review controls for report distribution.

## Business Problem

Recurring provider reports require data preparation, filtering, grouping, Excel file generation, recipient verification, and distribution. Manual execution creates opportunities for inefficiency and inconsistent handling.

## Technical Approach

The automation framework combines Power Query for data preparation and Excel VBA for report generation, formatting, and distribution preparation. Automated processes are supported by reconciliation checks and human review before reports are distributed, helping maintain accuracy and reduce operational risk.

- **Power Query:** Data preparation and transformation.
- **Excel VBA:** Automated report generation and workflow execution.
- **Outlook:** Draft-based distribution workflow, subject to confirmation of the specific implementation.
- **Human review:** Recipient verification and exception handling.

## Validated Workflow — A1c Target List (R05)

The workflow uses defined Pod Name grouping rules to generate reports at either the practice or pod level.

### Controlled Testing

**December 2, 2026**
- Five of five grouping rules passed.
- Expected Excel output files were generated.
- Correct records were confirmed in each output.

**December 4, 2026**
- Missing recipient email handling: Passed.
- Recipient-to-report matching: Passed.
- Prevention of unintended sending: Passed.
- Exception tracking: Passed.

Testing was conducted within the organization's protected internal environment.

## Controls and Governance

Reports with missing recipient information are handled as exceptions rather than preventing report generation. Distribution requires verified recipient information.

## Outcomes

Controlled testing demonstrated successful report grouping, output generation, and distribution safeguards.

Production time savings, deployment status, and sustained operational performance have not yet been verified.

## Next Steps

- Complete the portfolio case-study narrative.
- Verify confidentiality and publication permissions.
- Document production outcomes only when supported by evidence.
