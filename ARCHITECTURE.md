# Architecture

## High-Level Components

The demo flow is structured into input, processing, and output layers.

Input layer:
- Client data source in Google Sheets.
- Optional intake path through Google Forms.
- Web UI for selection and edit before generation.

Processing layer:
- Google Apps Script server-side generation runtime.
- Validation rules by selected track and family role.
- Template fill logic and PDF conversion flow.

Output layer:
- Generated files written to Google Drive.
- Folder structure by case with rerun archive behavior.

## Technology Context (High Level)

The system runs in Google Workspace using Google Apps Script, Google Sheets, Google Docs templates, and Google Drive storage. It is serverless and does not require a separate infrastructure stack.

## Text Diagram

```text
[Google Form] -> [Google Sheets] -> [Web App UI]
                                 -> [Validation]
                                 -> [Generation Engine]
                                 -> [PDF Artifacts]
                                 -> [Google Drive Output + Archive]
```

## Design Principles

- Single-source record processing.
- Validation before artifact generation.
- Non-destructive reruns with archive retention.
- Minimal operator steps from selection to output.

## What Is Intentionally Not Shown

- Private configuration values and resource IDs.
- Sensitive data structures or client-identifying examples.
- Internal-only implementation details outside public demo scope.

## Navigation

[Back to README](README.md) | [Overview](OVERVIEW.md) | [Demo Flow](DEMO_FLOW.md)
