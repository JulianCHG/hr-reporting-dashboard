# Sample data (invented)

- `attendance-export-sample.csv` - one row per employee per weekday, January-March 2026 (20 people x 64 days = 1,280 rows): date, employee ID, name, department, hours worked, OT hours, leave type (Annual / Sick / Absent) and leave days.
- `employees-sample.csv` - the invented employee list (E001-E020).

How to paste an export into the workbook:
1. Open `workbook/hr-reporting-dashboard.xlsx`, sheet `Raw paste`.
2. Paste the new rows under the last row, columns A-H, values only.
3. Copy the green helper columns (I-K) down to the new last row.
4. Set the report week / month on `Settings` and read the views.
