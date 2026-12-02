# Web Automation – Product Extraction

## Overview

This project demonstrates a web automation workflow developed with UiPath Studio. It automates the login process on the SauceDemo website, extracts product information from the inventory page, and exports the results to an Excel report.

The automation also includes login validation, exception handling, logging, and automatic screenshots when an extraction error occurs.

## Application Under Test

- **Website:** https://www.saucedemo.com/
- **Target page:** Inventory
- **Automation platform:** UiPath Studio
- **Browser:** Google Chrome

## Features

- Automated login using input arguments.
- Login success and failure validation.
- Web data extraction using the Extract Table Data activity.
- Product name and price extraction.
- DataTable processing.
- Automatic extraction timestamp (`ExtractedAt`).
- Excel report generation.
- Structured logging.
- Exception handling using Try Catch.
- Automatic screenshots when extraction errors occur.

## Project Structure

```text
02-Web-Automation/
├── Data/
│   ├── Config/
│   └── Output/
├── Documentation/
│   └── Screenshots/
├── Workflows/
│   ├── Extraction/
│   │   └── ExtractProducts.xaml
│   ├── Initialization/
│   ├── Login/
│   │   └── Login.xaml
│   └── Reporting/
│       └── ExportProducts.xaml
├── Main.xaml
└── project.json
```

## Workflow Architecture

| Workflow | Responsibility |
|---|---|
| Main.xaml | Orchestrates the automation process |
| Login.xaml | Performs authentication and validates the login result |
| ExtractProducts.xaml | Extracts product information from the inventory page |
| ExportProducts.xaml | Adds extraction timestamps and generates the Excel report |

## Execution Process

1. Initialize the browser session.
2. Navigate to SauceDemo.
3. Enter the login credentials.
4. Validate the authentication result.
5. Navigate to the inventory page.
6. Extract product names and prices.
7. Add an extraction timestamp to each record.
8. Export the resulting DataTable to Excel.
9. Log the execution results.

If login fails, product extraction and export are cancelled.

If an extraction exception occurs, the workflow captures a screenshot, logs the error, and rethrows the exception.

## Output

The automation generates an Excel file containing:

| Column | Description |
|---|---|
| ProductName | Extracted product name |
| Price | Product price |
| ExtractedAt | Date and time of extraction |

## Error Handling

The project implements:

- Login validation.
- Try Catch exception handling.
- Error logging.
- Automatic screenshot capture.
- Exception propagation using Rethrow.

## Technologies

- UiPath Studio
- UiPath UI Automation Activities
- UiPath Excel Activities
- DataTables
- VB.NET expressions
- Google Chrome
- Git and GitHub

## Learning Objectives

This project demonstrates practical experience with browser automation, structured data extraction, workflow modularization, DataTable manipulation, Excel reporting, and exception handling.

## Disclaimer

This project is intended for educational and portfolio demonstration purposes. SauceDemo is used as a testing environment.