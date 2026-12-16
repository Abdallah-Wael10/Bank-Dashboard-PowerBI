# Bank Dashboard — Power BI

An interactive banking analytics dashboard built with Microsoft Power BI.

## Repository contents

```text
Bank-Dashboard-PowerBI/
├── dashboard/
│   └── bank_dashboard.pbix
├── docs/
│   └── (optional project documentation and screenshots)
├── .gitignore
└── README.md
```

## Open the dashboard

1. Install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Clone this repository.
3. Open `dashboard/bank_dashboard.pbix` in Power BI Desktop.
4. If Power BI asks for the original data source, select your local authorized dataset.
5. Refresh the report after confirming that the data source and credentials are correct.

## Dataset

The source dataset is intentionally **not included** in this repository, as requested.

The PBIX may retain imported/cached data or may require the original source file, depending on how the report was authored. If Power BI requests a source file, configure the data source locally. Do not commit private, confidential, or personally identifiable banking data.

## Tools

- Microsoft Power BI Desktop
- Git
- GitHub

## Version control workflow

For the project workflow:

1. Create a feature branch for your work.
2. Commit changes with clear, descriptive messages.
3. Push the feature branch to GitHub.
4. Open a Pull Request targeting `main`.
5. Review and merge the Pull Request.

Example:

```bash
git checkout -b feature/bank-dashboard
git add README.md .gitignore dashboard/bank_dashboard.pbix
git commit -m "feat: add bank analytics dashboard"
git push -u origin feature/bank-dashboard
```

## Notes

- Keep source datasets outside this repository unless you have permission to publish them.
- Do not commit credentials, access tokens, or local configuration files.
- Add dashboard screenshots to `docs/` if you want visitors to preview the report without opening Power BI Desktop.
