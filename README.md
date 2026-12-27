# Migration Document Pack Generator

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

<table width="100%">
  <thead>
    <tr>
      <th align="left">Dimension</th>
      <th align="left">Before</th>
      <th align="left">After</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Time per application</td>
      <td>About 5 hours manual</td>
      <td>About 1 hour automated</td>
    </tr>
    <tr>
      <td>Paperwork rejection risk</td>
      <td>Inconsistent manual entry</td>
      <td>Validation-gated generation</td>
    </tr>
    <tr>
      <td>Throughput</td>
      <td>Sequential bottleneck</td>
      <td>Parallel-capable processing</td>
    </tr>
    <tr>
      <td>Rerun safety</td>
      <td>Overwrite risk</td>
      <td>Archived prior run on every rerun</td>
    </tr>
  </tbody>
</table>

## Demo Access

<table width="100%">
  <thead>
    <tr>
      <th align="left" width="36%">Resource</th>
      <th align="left">Link</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Web Application</td>
      <td><a href="https://script.google.com/macros/s/AKfycbwuL5YJzq9lFQEmBYNzklSRHsp1_oZMM399n-8XRKxbag5xvKcqy8Ktbg4s23k_op0/exec">Open Web Application</a></td>
    </tr>
    <tr>
      <td>Google Form</td>
      <td><a href="https://forms.gle/Kej3uzeW4hNvCC3A9">Open Google Form</a></td>
    </tr>
    <tr>
      <td>Client Data Source (Google Sheets)</td>
      <td><a href="https://docs.google.com/spreadsheets/d/1Qe67bbbcIqMIMidGAol3xymoEQ-DjVOqWVcanNjGTkQ/edit?usp=sharing">Open Data Source</a></td>
    </tr>
    <tr>
      <td>Generated Output Folder (Google Drive)</td>
      <td><a href="https://drive.google.com/drive/folders/1gzc2DAeDGp8eesCaPOXIK7hH0y6ghCtn?usp=sharing">Open Output Folder</a></td>
    </tr>
    <tr>
      <td>Public Repository</td>
      <td><a href="https://github.com/keindabest/sc-demo-migration-service-showcase">Open public showcase repository</a></td>
    </tr>
  </tbody>
</table>

## Quick How to Try Demo

1. Open the Web Application link.
2. Wait until the client table loads from Google Sheets.
3. Click a row to open the client edit modal.
4. Optionally edit a field and save.
5. Click Process and choose Remote or Startup.
6. Open the generated Google Drive link from the success message.
7. Run again on the same client to verify archive rollover.

## Demo Documentation Map

Start here: [OVERVIEW](OVERVIEW.md)

Then continue with:
- [ARCHITECTURE](ARCHITECTURE.md)
- [DEMO_FLOW](DEMO_FLOW.md)
- [FEATURES](FEATURES.md)
- [USE_CASES](USE_CASES.md)
- [DEPLOYMENT](DEPLOYMENT.md)
- [FILES](FILES.md)
- [SECURITY_AND_DISCLOSURE](SECURITY_AND_DISCLOSURE.md)

## Disclosure (Short)

This package is a sanitized public demo. It excludes private configuration, sensitive data, and internal implementation details not required for external evaluation.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).

## Author

Daniel Kein, General Counsel, founder of [Sanscript](https://sanscri.pt/), a legal solutions bureau.

- This demo on the author's site: [Migration Document Pack Generator, Demo E-03](https://sanscri.pt/proof#exec-03).
- Similar builds: [legal engineering and document automation](https://sanscri.pt/legal-engineering)
- LinkedIn: https://www.linkedin.com/in/daniel-kein/
