# Enterprise REFramework – Invoice Processing Automation

## Project Overview

This project implements an enterprise-style invoice processing automation using UiPath's Robotic Enterprise Framework (REFramework).

The automation processes invoice transactions retrieved from an Orchestrator Queue, validates supplier tax identification numbers (CUIT), handles business and system exceptions, and updates transaction statuses accordingly.

The project demonstrates the use of a transaction-based architecture, centralized configuration, structured exception handling, logging, and automatic retry mechanisms.

## Technologies

- UiPath Studio 2025.10.18 LTS
- UiPath REFramework
- UiPath Orchestrator
- Orchestrator Queues
- VB.NET
- Excel Activities

## Project Architecture

The project follows the standard REFramework architecture.

| Component | Responsibility |
|---|---|
| Main.xaml | Controls the overall execution flow |
| InitAllSettings.xaml | Loads configuration settings |
| InitAllApplications.xaml | Initializes required applications |
| GetTransactionData.xaml | Retrieves the next transaction from the queue |
| Process.xaml | Executes the business processing logic |
| SetTransactionStatus.xaml | Updates transaction status and handles exceptions |
| RetryCurrentTransaction.xaml | Manages transaction retry logic |
| TakeScreenshot.xaml | Captures screenshots for troubleshooting |
| CloseAllApplications.xaml | Closes applications |
| KillAllProcesses.xaml | Terminates specified processes |

## Business Process

The automation simulates an invoice validation process.

For each transaction:

1. Retrieves an invoice transaction from the Orchestrator Queue.
2. Extracts the supplier CUIT.
3. Performs the CUIT check-digit validation.
4. Throws a Business Rule Exception when the CUIT is invalid.
5. Completes processing when validation succeeds.
6. Updates the transaction status in Orchestrator.

### CUIT Validation

The process implements a weighted check-digit validation algorithm for Argentine CUIT numbers.

The validation calculates the weighted sum, determines the expected check digit, and compares it with the actual check digit.

This is a demonstration of business validation logic and does not constitute an official tax verification.

## Exception Handling

The project implements both REFramework exception categories.

### Business Exceptions

Business exceptions represent validation or business rule failures.

Example:
- Invalid CUIT check digit.

Expected behavior:
- The transaction is marked as Failed.
- The business exception reason is recorded.
- The transaction is not automatically retried by the queue's failed-item retry policy.

### System Exceptions

System exceptions represent unexpected technical failures during execution.

Expected behavior:
- The exception is logged.
- A screenshot is captured for troubleshooting.
- The transaction is marked as Failed.
- Orchestrator's automatic retry policy can generate a new processing attempt.

## Orchestrator Queue Configuration

Queue name: `InvoicesQueue`

Configuration tested:
- Unique references enabled.
- Automatic retry enabled for failed items.
- Maximum number of retries: 1.
- Queue items use unique invoice references.

## Test Scenarios

The following scenarios were executed and verified.

| Scenario | Expected Result | Observed Result |
|---|---|---|
| Valid CUIT | Successful | Successful |
| Invalid CUIT | Business Exception / Failed | Failed |
| Simulated System Exception | Application Exception / Failed | Failed |
| System Exception with Auto Retry | New processing attempt | Retried |

## Execution Evidence

Screenshots are organized under `Documentation/Screenshots/`.

- `Success/` – Successful transaction execution.
- `BusinessException/` – Business rule validation failure.
- `SystemException/` – System exception and retry behavior.

## Key Features Demonstrated

- REFramework implementation and customization.
- Queue-based transaction processing.
- Business and system exception handling.
- Orchestrator transaction status management.
- Automatic retry configuration.
- Structured logging and debugging.
- Screenshot capture for exception analysis.
- Modular workflow architecture.

## Project Status

**Completed – Functional tests successfully executed.**

This project is part of my UiPath RPA Developer Portfolio.