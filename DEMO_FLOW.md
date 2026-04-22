# Demo Flow

## Step 1: Input and Selection

The operator opens the web app and waits for table data to load from Google Sheets.

![Overall UI](assets/screenshots/overall_UI.png)
![Input form](assets/sample-input/input_UI_screenshot.png)

The operator selects a client row and opens the edit modal for review.

## Step 2: Validation

Before generation, required fields are checked based on selected track and family composition. Missing values block generation until corrected.

## Step 3: Processing

After validation passes, the operator clicks Process (Remote or Startup). The generation runtime reads the selected record, resolves required documents, applies conditional logic, and fills templates.

## Step 4: Output Generation

The system converts generated documents to PDF and writes them into a Google Drive folder for the selected case. Output size depends on family profile and track.

## Step 5: Result and Traceability

The app returns a direct output folder link. On rerun for the same client, prior outputs are moved to archive and the latest run remains in the primary folder.

## User Perspective Summary

From user perspective the run is linear: select client -> validate -> process -> open folder -> review artifacts.

## Navigation

[Back to README](README.md) | [Features](FEATURES.md) | [Use Cases](USE_CASES.md)
