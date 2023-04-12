This "work in progress" dictionary is meant to replicate the concept of data dictionary for the database structure, but for the different reports Chamilo currently offers.

There are several main categories of reports, which will come handy in the reports lists below.

Reports should all bear a number between `00001` and `99999`, where the first digit is a category, the second and third digits represent the type of report, and the 2 last digits are the report itself.

All reports should be identified in the Chamilo HTML code by an `id` attribute in the upmost element enclosing the full report, in the form of a string composed of `report-` and the given `id`. As such, the report on the number of courses by categories at the URL `/main/admin/statistics/index.php?report=courses` should bear the `report-1301` as it is a bar chart for the administrator, and it just happens to be the first one available on this page.

## Categories

The main report categories are as follow:
- Category 1: These are reports available to students. Usually their own tracking, the average of other students in the course, etc.
- Category 2: Course tracking reports. Those are the reports accessible to teachers and course coaches in sessions, usually to check the evolution of courses and their students.
- Category 3: Administrative reports. Those are all reports that present data usually only accessible to platform administrators. Things like number of user connections, courses by languages, teachers time on the platform, etc. These also include reports accessible to roles like session administrators, session (general) coaches, etc.

## Report types

The report types are their format or visual representation.
- Type 11: Table report. Presents data in colums and rows
- Type 12: Table report but in an extractable format (XLSX, ODS, TXT, JSON, PDF)
- Type 21: PROGRESS: Just a progress bar (while not a report per conventional understanding, it does report visually on some important data)
- Type 31: BAR: Data presented as a bar chart (horizontal or vertical)
- Type 41: PIE: Data presented as a pie chart
- Type 51: HISTO: Data presented as a histogram
- Type 61: RADAR: Data presented as a radar chart (or "spiderweb")
- Type 71: DONUT: Data presented as a donut/doughnut chart
- Type 81: *to be completed*
- Type 91: OTHER: Data presented in any other form.

## Reports list

Based on the numbering above, we can start defining all reports. We present them as a table with as much synthetic information as possible

| ID  | Name | Data shown | URL to access |
|-----|------|------------|---------------|
|11101|  |  |  |
|11102|  |  |  |
|11103|  |  |  |
