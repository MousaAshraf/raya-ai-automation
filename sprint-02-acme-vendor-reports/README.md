# Sprint 02 — ACME Yearly Vendor Reports
**Deadline:** Monday, 14 December 2026, 7:00 PM (Cairo Time)

## 1. Project Overview

Build a UiPath robot that processes open WI4 work items in ACME System 1, downloads the previous year's monthly vendor reports, merges them into a single Excel file, uploads it, and completes the corresponding work item.

- ACME System 1: https://acme-test.uipath.com
- Tools: UiPath Studio, Microsoft Excel, Git and GitHub.
- Proposed shared configuration: Windows project compatibility and VB.NET expressions. Confirm package versions with the team before development.

## 2. Team Task Distribution

| Member | Blocks | Responsibility | Additional Responsibility |
|---|---|---|---|
| Rana ElBadry | 1–2 | Login and extract Work Items | Logout |
| Mousa Ashraf Abd El Malak | 3–4 | Filter WI4 and retrieve Vendor Tax ID | Integration Check and submission |
| Omar Sherif | 5–6 | Navigate to Download Monthly Report and enter Tax ID | Exception email workflow |
| Toka Khaled Moustafa | 7–8 | Download monthly reports and merge Excel files | Excel validation |
| Mohamed Fikry | 9–10 | Navigate to Upload Yearly Report, upload and retrieve Upload ID | Main workflow and integration |
| Aseel Gamal | 11–12 | Open Update Work Item and complete it | Quality checking and self-checks |

## 3. Individual Responsibilities

### Rana ElBadry — Blocks 1 & 2
- `Login.xaml`: open ACME, sign in, use Check App State to verify the dashboard or login error. Incorrect credentials must raise BusinessRuleException.
- `Screens/WorkItems.xaml`: extract every page into one DataTable. Use Check App State on each page and a stable Next button selector. Do not filter here.
- `Logout.xaml`: sign out and close the browser; safely handle a failed login or an already closed browser.

### Mousa Ashraf Abd El Malak — Blocks 3 & 4
- `FilterWI4.xaml`: use LINQ to retain rows with Type = WI4 and Status = Open. Return an empty table with the original schema if no rows match; raise a BusinessRuleException for no open WI4 items (handled by Main).
- `Screens/WorkItemDetails.xaml`: open the item using a dynamic WIID selector and extract the cleaned Vendor Tax ID without its label.
- Coordinate interfaces, review progress and submit the final ZIP.

### Omar Sherif — Blocks 5 & 6
- Build the navigation and Tax ID entry section of `Screens/DownloadMonthly.xaml`.
- Coordinate with Toka: the final workflow must be independently runnable and contain both navigation and downloading.
- `SendExceptionEmail.xaml`: centralize email configuration and sending; accept To, Subject and Body arguments. Use SMTP or classic Outlook. Never hardcode secrets.

### Toka Khaled Moustafa — Blocks 7 & 8
- Complete `Screens/DownloadMonthly.xaml`: loop through all 12 months of the previous year; use Check App State to distinguish a missing report from a successful download. Ignore missing months, but propagate genuine system errors.
- Return only successfully downloaded file paths for the current vendor, in month order. Throw BusinessRuleException if no monthly reports exist.
- `MergeReports.xaml`: merge reports without browser UI, preserve one header row, save as `Yearly-Report-[Year]-[Tax ID].xlsx` and return its absolute path.
- Validate Excel output. Keep vendor downloads isolated to avoid mixing files.

### Mohamed Fikry — Blocks 9 & 10 + Integration
- `Screens/UploadYearly.xaml`: open the upload page, enter Tax ID and year, select the absolute Excel file path, upload and retrieve the Upload ID using Check App State.
- `Main.xaml`: integrate all workflows, map arguments, implement item iteration, exception handling, logging and Finally/Logout.
- Merge Omar and Toka's sections into the final DownloadMonthly workflow with both members' coordination.
- Resolve dependency conflicts and run end-to-end integration tests.

### Aseel Gamal — Blocks 11 & 12
- `Screens/UpdateWorkItem.xaml`: open the correct WIID, access Update Work Item, set status to Completed and write `Uploaded with ID [Upload ID]`.
- Use Check App State to confirm the update was saved.
- Execute and document all required self-checks before submission.

## 4. Final Project Structure

```text
sprint-02-acme-vendor-reports/
├── README.md
└── ACME-Yearly-Vendor-Reports/
    ├── project.json
    ├── Main.xaml
    ├── Login.xaml
    ├── Logout.xaml
    ├── FilterWI4.xaml
    ├── MergeReports.xaml
    ├── SendExceptionEmail.xaml
    └── Screens/
        ├── WorkItems.xaml
        ├── WorkItemDetails.xaml
        ├── DownloadMonthly.xaml
        ├── UploadYearly.xaml
        └── UpdateWorkItem.xaml
```

## 5. Shared Workflow Arguments

The following is the proposed integration contract. Use the exact names, directions and types. Each workflow should use local variables for internal processing.

| Workflow | Argument | Direction | VB.NET Type | Description |
|---|---|---|---|---|
| Main | `in_NotifyEmail` | In | String | Exception notification recipient; only external Main argument |
| Login | `in_Email` | In | String | ACME login email |
| Login | `in_Password` | In | System.Security.SecureString | ACME password |
| WorkItems | `out_WorkItems` | Out | System.Data.DataTable | All work items |
| FilterWI4 | `in_WorkItems` | In | System.Data.DataTable | Unfiltered work items |
| FilterWI4 | `out_FilteredWI4` | Out | System.Data.DataTable | Open WI4 rows |
| WorkItemDetails | `in_WIID` | In | String | Work item identifier |
| WorkItemDetails | `out_TaxID` | Out | String | Clean vendor Tax ID |
| DownloadMonthly | `in_TaxID` | In | String | Vendor Tax ID |
| DownloadMonthly | `in_Year` | In | Int32 | Report year |
| DownloadMonthly | `in_DownloadFolder` | In | String | Absolute vendor-specific download folder |
| DownloadMonthly | `out_MonthlyFiles` | Out | System.Collections.Generic.List(Of String) | Downloaded file paths |
| MergeReports | `in_MonthlyFiles` | In | System.Collections.Generic.List(Of String) | Monthly file paths |
| MergeReports | `in_TaxID` | In | String | Vendor Tax ID |
| MergeReports | `in_Year` | In | Int32 | Report year |
| MergeReports | `in_OutputFolder` | In | String | Absolute yearly report output folder |
| MergeReports | `out_YearlyFilePath` | Out | String | Absolute merged file path |
| UploadYearly | `in_TaxID` | In | String | Vendor Tax ID |
| UploadYearly | `in_Year` | In | Int32 | Report year |
| UploadYearly | `in_YearlyFilePath` | In | String | Absolute path to Excel file |
| UploadYearly | `out_UploadID` | Out | String | ID returned by ACME |
| UpdateWorkItem | `in_WIID` | In | String | Original work item identifier |
| UpdateWorkItem | `in_UploadID` | In | String | ID to include in comment |
| SendExceptionEmail | `in_To` | In | String | Recipient |
| SendExceptionEmail | `in_Subject` | In | String | Exception subject |
| SendExceptionEmail | `in_Body` | In | String | Exception message and Tax ID |
| Logout | None | — | — | Attach to current ACME browser session |

### Shared Data and Session Conventions

- Work Items DataTable must contain at least `WIID`, `Type`, and `Status` columns. Rana and Mousa must confirm these exact column names.
- Keep WIID, Tax ID and Upload ID as String values.
- Use `DateTime.Now.Year - 1` for the previous year.
- Main obtains credentials from secure local configuration or a credential asset, not additional external arguments. Never commit credentials.
- Screen workflows attach to the same authenticated browser session using stable targets; agree on browser and attachment settings before coding.
- Every screen workflow must handle its own navigation from the agreed session state and be testable after manual login. Omar and Toka must agree on the handoff inside DownloadMonthly.
- Configure actual browser downloads to the agreed folder or move completed downloads there before returning their paths. Never return stale or partial files.

## 6. Main Workflow and Integration

```mermaid
flowchart TD
    A([Start]) --> B[Login]
    B --> C[WorkItems]
    C --> D[FilterWI4]
    D --> E{Any open WI4?}
    E -- No --> X[Business exception email]
    E -- Yes --> F{Next item?}
    F -- Yes --> G[WorkItemDetails]
    G --> H[DownloadMonthly]
    H --> I[MergeReports]
    I --> J[UploadYearly]
    J --> K[UpdateWorkItem]
    K --> F
    F -- No --> L[Finally: Logout]
    X --> L
    L --> M([End])
```

The diagram shows the normal path and empty-list case. Main must also implement the exception paths below.

### Argument Mapping in Main

| Main variable | Produced by | Consumed by |
|---|---|---|
| `dt_WorkItems` | WorkItems | FilterWI4 |
| `dt_FilteredWI4` | FilterWI4 | For Each Row |
| `wiid` | Current row | WorkItemDetails, UpdateWorkItem |
| `taxID` | WorkItemDetails | DownloadMonthly, MergeReports, UploadYearly |
| `reportYear` | Main | DownloadMonthly, MergeReports, UploadYearly |
| `downloadFolder` | Main | DownloadMonthly |
| `outputFolder` | Main | MergeReports |
| `monthlyFiles` | DownloadMonthly | MergeReports |
| `yearlyFilePath` | MergeReports | UploadYearly |
| `uploadID` | UploadYearly | UpdateWorkItem |

Reset item-specific variables at the beginning of each iteration. Main orchestrates workflows; keep screen automation, LINQ, Excel processing and email configuration inside their respective workflows. Use Try Catch, For Each Row, argument mapping and required logging in Main.

## 7. Exception Handling

| Exception | Type | Action |
|---|---|---|
| Incorrect login credentials | BusinessRuleException | Email and stop run |
| No open WI4 items | BusinessRuleException | Email and stop run |
| Individual missing month | Expected condition | Ignore and continue downloading |
| No monthly reports for vendor | BusinessRuleException | Email, leave item Open, continue to next item |
| Page timeout or element not found during item processing | System Exception | Screenshot, Error log, email, return to Dashboard, continue |
| System failure during login | System Exception | Error log, email and stop run |

- Use separate Catch blocks for BusinessRuleException and Exception.
- Email subjects: `[Business exception] <WIID>` or `[System exception] <WIID>`.
- Include exception message and Tax ID in the email body; use `N/A` for identifiers not yet available.
- Send all exception emails through `SendExceptionEmail.xaml` to `in_NotifyEmail`.
- Always attempt Logout in Finally, even when processing fails.
- Log the start and end of each item, including failed items. Do not log passwords.

## 8. Git and GitHub Workflow

Work in separate branches, not directly on main.

| Member | Branch |
|---|---|
| Rana | `feature/s02-login-workitems` |
| Mousa | `feature/s02-filter-details` |
| Omar | `feature/s02-download-navigation-email` |
| Toka | `feature/s02-download-merge` |
| Mohamed | `feature/s02-upload-integration` |
| Aseel | `feature/s02-update-qa` |

1. Clone the shared repository and pull the latest main branch.
2. Create your assigned branch from the shared project baseline.
3. Implement and test your assigned workflows.
4. Commit only relevant files and push your branch.
5. Open a Pull Request for review and integration by Mohamed, coordinated with the team leader.

Example:

```bash
git checkout main
git pull origin main
git checkout -b feature/s02-filter-details
# Implement and test your workflows
git add sprint-02-acme-vendor-reports/
git commit -m "feat(s02): implement WI4 filtering and vendor details"
git push -u origin feature/s02-filter-details
```

Omar and Toka must not independently overwrite the same final XAML file. Develop their sections separately, then integrate them into `Screens/DownloadMonthly.xaml`. Remove temporary development workflows from the final submission.

Do not commit credentials, app passwords, generated reports, screenshots containing private data, local logs or machine-specific absolute paths. Coordinate changes to project.json with Mohamed.



## 9. Grading Criteria

| Scope | Weight |
|---|---:|
| Project structure and clear arguments | 25% |
| LINQ filtering | 15% |
| Exception handling and email | 25% |
| Check App State and stable selectors | 20% |
| Merge, upload and complete work items | 15% |

| Quality | Weight |
|---|---:|
| End-to-end execution and self-checks | 40% |
| Best practices | 30% |
| Reliability | 30% |

## 10. Submission

Submit one ZIP containing the complete, runnable UiPath project folder and all required workflows.

**ZIP name:** `Sprint02_Project_<TeamName>.zip`  

Proposed internal deadline: Saturday, 12 December, 8:00 PM. Sunday is reserved for integration and testing, and Monday for final verification and submission.

---
