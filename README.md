# MihirRise — Mihir Group

A simple construction purchase app: indent → purchase order → approval → material receipt (GRN) → bill check (3-way match).

- Libraries for materials, vendors, terms, projects/cost heads, units/categories and approval limits, with duplicate checks and merge
- Attachments on every record and material line
- Filters, sorting and CSV/PDF export on every list; PDFs for PO, indent, GRN and bill check
- Single static file (`index.html`), no build step. Data is stored in the browser (localStorage).

## Deploy

Static site — deploys on Vercel as is (framework preset: Other, no build command).
