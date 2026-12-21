# Changelog

## 0.1.3

- Expand npm search keywords and Student MCP Suite cross-links.

## 0.1.2

- Update dependencies, including the MCP SDK (1.32.3), TypeScript 7.1 and Vitest 5.1.

- Added `import_applications` to load many applications from CSV text, for example a spreadsheet list. It needs company and role columns, skips bad rows and lists them with their row number, and warns about likely duplicates. The CSV from `export_report` can be imported as is.
- `update_application` now accepts an optional `interview_date`, so a wrong interview date can be fixed without changing the stage. An empty `interview_date` clears it, and `list_upcoming` shows the corrected date.
- `update_application` now rejects a blank `company` or `role` with the same error as `add_application`, instead of saving an empty value.
- `update_status`, `update_application` and `delete_application` now name the closest existing ids when the id is unknown, and point to `list_applications`.
- `list_applications` now accepts an optional `sort` of `deadline` (nearest first, no deadline last), `company` or `id`. Without it the list stays in id order.
- `list_applications` now returns a `summary_counts` field with how many of the matching applications are in each stage (applied, interview, offer and rejected). The existing fields are unchanged.
- `update_application` now accepts optional `type` and `source`, so a wrong internship or job type or a wrong source can be fixed without deleting the application. An empty `source` clears it.
- `add_application` now returns a `warning` field when an application with the same company, role and deadline already exists. The new application is still saved.
- `delete_application` is now marked as destructive, so clients can ask for confirmation before it removes an application.

## 0.1.1

- Added optional `deadline_after` and `deadline_before` to `list_applications` to list applications due in a date range. Both dates are included.
- Added `delete_application` to remove a duplicate or mistaken application by id.
- Added `list_applications` to list applications with optional status and company filters to see ids without exporting a full report.
- Added an optional `query` to `list_applications` that searches role, notes and source text, for example referral or LinkedIn.
- Added `update_application` to change the deadline, notes, role or company of an existing application.

## 0.1.0

- First version of the job application tracker with add_application, update_status, list_upcoming and export_report.
- Applications are saved in one local JSON file, and JOB_TRACKER_FILE sets a different path if you want one.
- Reminders show up in list_upcoming as overdue, due today or due soon, with the number of days left.
