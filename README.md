# Paper Trail

A browser-based editor for PDF, Word, and Excel files. Open a document, edit it right in the page, and export it back out — no uploads, no backend, no accounts. Everything happens locally in your browser.

## What it does

- **PDF** — pulls the text out of a PDF, lets you edit it (bold, italic, headings, lists), and exports it back to PDF.
- **Word (.docx)** — converts a Word file to an editable page, then lets you save it back as Word or convert it straight to PDF.
- **Excel (.xlsx / .csv)** — opens the sheet as an editable grid you can type into, add rows/columns to, and export back to Excel.

## Try it

Just open `index.html` in any modern browser — no build step, no install. Or enable GitHub Pages on this repo and it'll be live at a URL you can share.

## How it works

It's a single HTML file that leans on a few open-source libraries (loaded from a CDN, so there's nothing to install):

| Library | What it's for |
|---|---|
| [pdf.js](https://mozilla.github.io/pdf.js/) | Reading text out of PDF files |
| [jsPDF](https://github.com/parallax/jsPDF) + [html2canvas](https://html2canvas.hertzen.com/) | Turning edited content back into a PDF |
| [mammoth.js](https://github.com/mwilliamson/mammoth.js) | Converting `.docx` files into editable HTML |
| [SheetJS](https://sheetjs.com/) | Reading and writing Excel/CSV files |

## Good to know

This edits the *content* of a document, not the original file's internal structure — so exports are freshly generated documents rather than surgical edits to the original. That means:
- PDF and Word exports preserve your text and basic formatting, but not the exact original layout, fonts, or embedded images.
- Excel editing works on a single sheet at a time.

## License

MIT — do whatever you'd like with it.
