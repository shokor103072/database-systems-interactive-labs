# TEB1143 Database Systems Interactive Labs

This repository is prepared for GitHub Pages. It contains one landing page and individual standalone HTML lab files.

## Repository structure

```text
.
├── index.html                  # student landing page
├── submit.html                 # submission instructions and form link placeholder
├── labs/
│   ├── lab01-conceptual-erd.html
│   ├── lab03-erd-to-logical-model.html
│   ├── lab04-normalization.html
│   ├── lab06-relational-algebra.html
│   ├── lab07-sql-ddl.html
│   ├── lab08-sql-dml.html
│   ├── lab09-select-single-table.html
│   ├── lab10-select-multiple-tables.html
└── .nojekyll
```

## Teacher setup

1. Create a new GitHub repository, for example `database-systems-interactive-labs`.
2. Upload all files and folders from this package into the repository root.
3. Go to **Settings > Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then click **Save**.
6. Your course site will normally be available at:

```text
https://YOUR-GITHUB-USERNAME.github.io/database-systems-interactive-labs/
```

## Submission setup

GitHub Pages is static hosting. It can display the labs, but it cannot collect form submissions by itself.

Recommended simple setup:

1. Create one Google Form or Microsoft Form for all labs.
2. Add these fields:
   - Student email
   - Student name
   - Student ID
   - Lab group / tutorial time
   - Lab number
   - GitHub Pages lab URL
   - Exported lab answer text
   - File upload for TXT/PDF/screenshot, if required
   - Reflection / problem faced
3. Link the form responses to a spreadsheet.
4. Open `submit.html` and replace:

```javascript
const FORM_URL = "PASTE_GOOGLE_FORM_LINK_HERE";
```

with your real form link.

## Student workflow

1. Open the GitHub Pages link.
2. Click the assigned lab.
3. Complete all activities.
4. Use **Export Answers**, **Generate Submission**, or **Print / Save as PDF** inside the lab.
5. Click **Submit Result** and submit the exported text/file in the form.

## Included labs

- **Lab 1**: Conceptual ER Modeling using ER Diagram (`labs/lab01-conceptual-erd.html`)
- **Lab 3**: Conceptual ERD to Logical Model (`labs/lab03-erd-to-logical-model.html`)
- **Lab 4**: Logical Model and Data Normalization (`labs/lab04-normalization.html`)
- **Lab 6**: Query Modeling Using Relational Algebra (`labs/lab06-relational-algebra.html`)
- **Lab 7**: SQL Data Definition Language (`labs/lab07-sql-ddl.html`)
- **Lab 8**: SQL Data Manipulation Language (`labs/lab08-sql-dml.html`)
- **Lab 9**: SQL SELECT Statement – Single Table (`labs/lab09-select-single-table.html`)
- **Lab 10**: SQL SELECT Statement – Multiple Tables (`labs/lab10-select-multiple-tables.html`)

