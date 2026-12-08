# Etex-inspired Procurement Bid Analysis (prototype)

A React + Vite single-page app ready for deployment to Vercel.

## Deploy
1. Extract this ZIP and upload its files to the root of a new GitHub repository.
2. In Vercel choose **Add New > Project**, import the GitHub repository.
3. Framework preset: **Vite**; Build command: `npm run build`; Output directory: `dist`.
4. Click **Deploy**.

## Local development
`npm install` then `npm run dev`.

## Features
Tender setup, supplier management, editable costs and scoring, mandatory compliance matrix, TCO and budget variance, risk and award recommendation, CSV/TXT reports, JSON import/export.

## Important limitations
- Sample data is **fictional** and must be replaced.
- All data is stored in browser localStorage. No login, database, audit log, role permissions, encryption at rest, SAP/SharePoint connection, or server-side controls.
- Do not enter confidential or live supplier bid information in this publicly deployable prototype.
- Scoring weights are illustrative, fixed in source code, and not confirmed Etex policy. Commercial score is manually assigned and is not a formula based on bid price.
- Award recommendations are provisional and require procurement, technical, legal and delegated authority approval.
- No actual PDF quotation extraction or document evidence storage.
