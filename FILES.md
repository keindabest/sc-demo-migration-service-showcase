# Files

## Purpose

This document maps the demo package artifacts and sample paths so reviewers can quickly understand where to look for input examples, screenshots, and output patterns.

## File Categories

## 1. Sample Input Files

Location: `demo/assets/sample-input/`

- `input_sample.json` (example structured client record; synthetic)
- `input_UI_screenshot.png` (example input/edit UI image)

## 2. Sample Output Files

Location pattern references:

- `demo/assets/sample-output/Run_001_*/`
- `demo/assets/sample-output/Run_002_*/`

Example output naming pattern inside run folders:

- `01_Residence_Application_Primary.pdf`
- `02_Declaration_Primary.pdf`
- `03_Representative_Appointment.pdf`

## 3. Screenshots

Location: `demo/assets/screenshots/`

- `hero_section.png`
- `overall_UI.png`

## Before/After Example (Mocked)

| Stage | Before | After |
|---|---|---|
| Preparation | Manual cross-form entry | Single-record processing flow |
| Validation | Human-only checks | Pre-generation validation gate |
| Output | Manual package assembly | Automated artifact generation |
| Rerun behavior | Manual overwrite handling | Automatic archive rollover |

## Demo Links

- Web App: https://script.google.com/macros/s/AKfycbwuL5YJzq9lFQEmBYNzklSRHsp1_oZMM399n-8XRKxbag5xvKcqy8Ktbg4s23k_op0/exec
- Data Source: https://docs.google.com/spreadsheets/d/1Qe67bbbcIqMIMidGAol3xymoEQ-DjVOqWVcanNjGTkQ/edit?usp=sharing
- Output Folder: https://drive.google.com/drive/folders/1gzc2DAeDGp8eesCaPOXIK7hH0y6ghCtn?usp=sharing

## Notes

Asset directories are included as placeholders. Populate screenshots and sample files from the demo instance as needed.

## Navigation

[Back to README](README.md) | [Deployment](DEPLOYMENT.md) | [Security](SECURITY_AND_DISCLOSURE.md)
