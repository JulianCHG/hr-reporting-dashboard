# HR reporting dashboard

An Excel model that turns one attendance export into the regular HR reports: overtime, work hours, and leave and absence, for the weekly, monthly and quarterly reporting cycle.

> **Data notice:** All names, IDs, hours, leave figures and company details in this repo are fictional sample data created for this demo. No real employee, candidate or company data is included. The tool was rebuilt from scratch to show the method, in line with data-protection practice (e.g. PDPA).

> **Sample only.** Everything in this repository is invented: the company (Harbour Plant Pte Ltd), the 20 employees (Employee A-T, IDs E001-E020) and every hour and leave day. Sample period: January-March 2026 weekdays.

## Problem

The weekly, monthly and quarterly HR reports were built by hand from attendance exports: filtering, adding up hours, overtime and leave per department, and copying the results into each report. The same steps were repeated every cycle, which took hours and left room for copy errors.

## What was built / Approach

A simplified model of the reporting workbook. Paste the export once, and every view updates with formulas (SUMIFS / COUNTIFS). Nothing is typed by hand in the views.

| Sheet | What it does |
|---|---|
| How to use | The weekly / monthly / quarterly reporting workflow, step by step. |
| Settings | Report week, report month and the weekly overtime flag. |
| Employees | Invented employee list (ID, name, department, status). |
| Raw paste | The attendance export pasted as-is (date, ID, name, department, hours, OT hours, leave type, leave days), plus helper columns for week, month and quarter. |
| Overtime | OT hours per employee for the report week, with a flag above the limit, plus OT by department for every week and a chart. |
| Work hours | Hours per department for each month and the quarter, average hours per head and OT share for the report month. |
| Leave and absence | Annual leave, sick leave and absent days per department for the report month, absence rate, and the trend by month with a chart. |
| Monthly and quarterly | Company totals for each month and the quarter side by side, ready to copy into the monthly or quarterly report. |

Reporting workflow:

- **Weekly** - paste last week's export under the existing rows, set the week, check the Overtime view (who is over the flag) and send it.
- **Monthly** - after month end, set the month, check Work hours and Leave and absence, and copy the month column from Monthly and quarterly.
- **Quarterly** - the Monthly and quarterly sheet already shows the three months and the quarter total.

```
README.md
LICENSE
sample-data/attendance-export-sample.csv  (invented daily rows, 20 people x 64 weekdays)
sample-data/employees-sample.csv          (invented employee list)
workbook/hr-reporting-dashboard.xlsx      (the model, sample data only)
screenshots/                              (taken from the sample workbook)
```

## How AI was used

Julian designed and built the original reporting tools. He uses Grok Bot and Claude Code in daily HR work to improve tools like these. This public sample was rebuilt with Claude Code from synthetic data only.

## Result

The automated reports are saving 2-3 hours a week on the weekly report and at least 4-5 hours each on the monthly and quarterly reports.

## Screenshots

Taken from the sample workbook (rendered with LibreOffice, so fonts may differ slightly from Excel).

**Raw paste area (first rows)**
![Raw paste area](screenshots/01-raw-paste-area.png)

**Overtime**
![Overtime](screenshots/02-overtime.png)

**Work hours**
![Work hours](screenshots/03-work-hours.png)

**Leave and absence**
![Leave and absence](screenshots/04-leave-and-absence.png)

**Monthly and quarterly summary**
![Monthly and quarterly summary](screenshots/05-monthly-and-quarterly.png)

## License

MIT - see [LICENSE](LICENSE).
