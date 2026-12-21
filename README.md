# Field Report Builder

A browser tool for writing construction field reports with site photos and exporting them as Word (.docx) and PDF files.

**Open the tool:** use the GitHub Pages link for this repository (Settings > Pages).

## Privacy

Everything happens in your own browser. Photos, report text and drafts are never uploaded to this site or anywhere else:
- Drafts are kept in your browser's local storage on your own computer.
- Exports are saved straight to your Downloads folder.
- The page loads no outside scripts or fonts.

## Using it

1. Fill in the report details and work in progress.
2. Add site photos, in a batch or one at a time. Describe each observation and tick who takes the next action.
3. Click **Export Word** or **Export PDF**.

Use **Save draft** / **Open draft** to move a report between computers or people.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole tool in one file. It is generated, so don't edit it here; it is rebuilt from the tool's source and replaced. |
| `robots.txt`, `.nojekyll` | Ask search engines not to list the site; tell GitHub Pages to serve the files as they are. |

Includes JSZip 3.10.1 (MIT) and jsPDF 2.5.1 (MIT). Their licence notices are kept inside `index.html`.
