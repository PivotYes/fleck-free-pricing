# Fleck Free Pricing

Pricing tool for Fleck Free: build new job quotes, review past jobs, and manage pricing rules.

## Proposals
- On Build a price, click **Create proposal**. Prices come straight from the price you built.
- Fill in the cover, service days, schedule and notes. The preview updates as you type.
- **Download PDF** opens the print window: choose Save as PDF.
- **Download Word** saves an editable .docx file.
- Company text and terms live in Service rules → Proposal text.
- `vendor/docx.js` is the open-source docx library (MIT license) used for the Word export.

## ClickUp (demo)
- On the proposal screen, **Send to ClickUp** finds a job by address and attaches the PDF and/or Word file, adds a comment, and can move the task to Proposal sent.
- Demo only: sample jobs, nothing is sent to ClickUp yet. Going live needs a connector (for example a Make scenario) so no ClickUp key sits in the page.

## Test version
- Data saves in your browser only (this device, this browser). Nothing is shared or stored on a server yet.
- To start fresh, clear the site data in your browser.

## Live link
Hosted with GitHub Pages: https://pivotyes.github.io/fleck-free-pricing/
