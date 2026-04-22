# Migration Document Pack Generator: Cut 5 hours of consular form entry to one click

Manual preparation of Spain residency permit files is slow and error-prone. This demo reads structured client data, applies role-specific validation, and generates a complete document pack in one run. The result is faster processing with consistent outputs and safer reruns.

Time per case: from about 5 hours to about 1 hour. 50+ packages processed with 0% rejection caused by paperwork errors.

![Hero screenshot](assets/screenshots/hero_section.png)

## Key Capabilities

- Generate up to 13 PDFs per family in one run.
- Support both Remote (Digital Nomad) and Startup (Entrepreneur) tracks.
- Apply conditional document logic by family role and age profile.
- Block incomplete records through validation before generation.
- Preserve previous runs through automatic archive rollover.
- Provide direct output folder access from the app after each run.

## Outcome Snapshot

| Metric | Before | After |
|---|---|---|
| Time per application | About 5 hours manual | About 1 hour automated |
| Paperwork rejection risk | Inconsistent manual entry | Validation-gated generation |
| Throughput | Sequential bottleneck | Parallel-capable processing |
| Rerun safety | Overwrite risk | Archived prior run on every rerun |

## Demo Access

| Resource | Link |
|---|---|
| Web Application | https://script.google.com/macros/s/AKfycbwuL5YJzq9lFQEmBYNzklSRHsp1_oZMM399n-8XRKxbag5xvKcqy8Ktbg4s23k_op0/exec |
| Client Data Source (Google Sheets) | https://docs.google.com/spreadsheets/d/1Qe67bbbcIqMIMidGAol3xymoEQ-DjVOqWVcanNjGTkQ/edit?usp=sharing |
| Generated Output Folder (Google Drive) | https://drive.google.com/drive/folders/1gzc2DAeDGp8eesCaPOXIK7hH0y6ghCtn?usp=sharing |
| Public Repository | https://github.com/keindabest/sc-demo-migration-service-showcase |

## Quick How to Try Demo

1. Open the Web Application link.
2. Wait until the client table loads from Google Sheets.
3. Click a row to open the client edit modal.
4. Optionally edit a field and save.
5. Click Process and choose Remote or Startup.
6. Open the generated Google Drive link from the success message.
7. Run again on the same client to verify archive rollover.

## Demo Documentation Map

Start here: [OVERVIEW.md](OVERVIEW.md)

Then continue with:
- [ARCHITECTURE.md](ARCHITECTURE.md)
- [DEMO_FLOW.md](DEMO_FLOW.md)
- [FEATURES.md](FEATURES.md)
- [USE_CASES.md](USE_CASES.md)
- [DEPLOYMENT.md](DEPLOYMENT.md)
- [FILES.md](FILES.md)
- [SECURITY_AND_DISCLOSURE.md](SECURITY_AND_DISCLOSURE.md)

## Disclosure (Short)

This package is a sanitized public demo. It excludes private configuration, sensitive data, and internal implementation details not required for external evaluation.

## License

MIT. See [LICENSE](LICENSE).

## Author

Daniel Kein
