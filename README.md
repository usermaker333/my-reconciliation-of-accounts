# Ledger reconciliation
A single-page tool that runs in the browser. Open `index.html`, or host it with GitHub Pages.

- Files: Excel, CSV, PDF, JPG, PNG. Columns needed: Date, Debit, Credit.
- Ledgers are processed on your device. The libraries (and OCR language data) download from jsDelivr and cdnjs, so internet is needed.
- Always check OCR rows against the original image.
- History is saved in the browser on each device. Use History > Download backup to move or protect it.
- **Never add real ledgers to this repository.**

## Host free on GitHub Pages
1. Create a public repository.
2. Upload `index.html`, `README.md` and `.nojekyll` to its root.
3. Settings > Pages > Deploy from a branch > `main`, `/ (root)` > Save.
