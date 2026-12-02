# 03 - API Automation

## Overview

This project demonstrates REST API integration and data processing using UiPath Studio. It consumes data from a public REST API, processes JSON responses, filters records, creates a new resource through an HTTP POST request, and generates Excel reports.

The automation was developed using UiPath Studio 2025.10.18 LTS, Windows compatibility, and Visual Basic expressions.

## Objectives

- Perform HTTP GET requests to retrieve API data.
- Process JSON responses and convert them into structured DataTables.
- Apply filtering criteria to API records.
- Perform HTTP POST requests to create a new resource.
- Generate Excel reports from API data.
- Implement exception handling and execution logging.
- Build a modular workflow architecture using reusable XAML workflows.

## Technologies

- UiPath Studio 2025.10.18 LTS
- UiPath WebAPI Activities
- REST API
- HTTP GET and POST
- JSON
- DataTables
- Excel reporting
- Visual Basic

## API Used

**JSONPlaceholder**

Public testing API: https://jsonplaceholder.typicode.com/

Endpoints:
- `GET /posts` — retrieves the collection of posts.
- `POST /posts` — simulates the creation of a new post.

JSONPlaceholder is a testing service. POST requests return a simulated response and do not permanently persist new records.

## Workflow Architecture

| Workflow | Responsibility |
|---|---|
| `Main.xaml` | Main orchestration and execution control |
| `GetPosts.xaml` | Sends HTTP GET request and retrieves API response |
| `ProcessPosts.xaml` | Parses JSON, processes records, and applies filtering |
| `CreatePost.xaml` | Sends HTTP POST request and handles the response |
| `ExportPosts.xaml` | Generates Excel reports |

## Execution Process

1. Initialize API endpoints and request data.
2. Execute an HTTP GET request to retrieve posts.
3. Validate the HTTP response and process the JSON payload.
4. Convert the retrieved records into a DataTable.
5. Apply filtering criteria to identify matching posts.
6. Execute an HTTP POST request with a JSON payload.
7. Validate the POST response status code.
8. Export the complete and filtered datasets into separate Excel files.
9. Log execution results and handle exceptions.

## Results

Validated execution results:

- HTTP GET status: `200 OK`
- Total posts retrieved: `100`
- Filtered posts: `33`
- HTTP POST status: `201 Created`
- Simulated created resource ID: `101`
- Generated reports:
  - `AllPosts.xlsx`
  - `FilteredPosts.xlsx`

## Error Handling

The automation includes Try Catch structures to capture exceptions, log meaningful error messages, and rethrow unexpected errors when appropriate.

The POST workflow also validates the returned HTTP status code before reporting successful completion.

## Output

The automation generates two Excel reports in `Data/Output/`:

- **AllPosts.xlsx** — complete API dataset.
- **FilteredPosts.xlsx** — records matching the filtering criteria.

Generated reports are excluded from Git version control.

## Project Structure

```text
03-API-Automation/
├── Data/
│   ├── Config/
│   └── Output/
├── Documentation/
│   └── Screenshots/
├── Workflows/
│   ├── API/
│   │   ├── CreatePost.xaml
│   │   └── GetPosts.xaml
│   ├── Processing/
│   │   └── ProcessPosts.xaml
│   └── Reporting/
│       └── ExportPosts.xaml
├── Main.xaml
├── project.json
├── project.uiProj
└── README.md
```

## Key Skills Demonstrated

- REST API integration
- HTTP request configuration
- JSON parsing and data transformation
- DataTable manipulation
- Conditional workflow execution
- Modular workflow design
- Exception handling
- Logging and execution monitoring
- Excel report generation