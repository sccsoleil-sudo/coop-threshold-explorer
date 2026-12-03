# COOP Threshold Explorer

Browser-only tool for choosing auto credit / write-off thresholds on **COOP deductions**, by **Division → Brand → Axe**, client and type of deduction.

Live site: `https://sccsoleil-sudo.github.io/coop-threshold-explorer/`

## What it does

- Drop the SAP COOP export (sheet `SAPUI5 Export` or the first sheet). The file is read in the browser only; nothing is uploaded.
- Every line is tagged with:
  - **Division** from Business Area (`02AA` CPD, `02AB` PPD, `02AC` LPD, `02AD` LDB)
  - **Brand** and **Axe** from the first 4 characters of Item Text + division (same mapping as `ccs-worksheet-update`)
  - **Type of deduction** from Reason Code (`R07` COOP - Commercial, `R15` EXR - Finance)
  - **Client** from Customer Name, shortened to its first 1–3 words without Inc. / Ltd. / Corp. etc.
- Threshold: one cutoff for all divisions (default **$500**) or one cutoff per division; "under ≤ amount" or "between two amounts".
- Coverage curves for % of lines and % of net value ($), per division, on a log dollar axis covering all data.
- Locked threshold: in-band by division (total in blue, in band in purple) and locked scenarios to compare.
- Cross view: Division › Brand › Axe against Type of deduction, Axe, Period, Client, or a summary (threshold, lines, $).
- Brands by division reference with Item Text codes and unidentified lines per division.
- Download lines in band (.xlsx, with Div / Brand / Axe / Type of deduction / Threshold used added) or copy a summary.
- **Load from SharePoint**: sign in with Microsoft and the tool picks the newest file starting with "COOP data" in a SharePoint folder, then loads it. Set the folder link and Application (client) ID once under *SharePoint settings*.
- **Saved in this browser**: the last file, filters, per-division cutoffs and locked scenarios stay in this browser (IndexedDB) until you click *Forget saved data*. Untick *Remember the file in this browser* to turn this off.

## Rules

- **In band** = positive amounts with From ≤ Amount ≤ threshold (credits never count).
- **% of $** = $ in band ÷ net total $ (signed sum of filtered lines).
- Rows with a blank Business Area are skipped.
- Lines are shown in K, dollar totals in whole $M; the Excel download keeps exact figures.

## Run

Open `index.html` in a modern browser, or use the GitHub Pages site. Needs internet only for the SheetJS library (cdnjs) and the Inter font.

## SharePoint setup (one time, usually IT)

Register the page in Microsoft Entra ID:

1. App registrations → New registration → name it e.g. *COOP Threshold Explorer*, accounts in this organizational directory only.
2. Platform **Single-page application**, redirect URI `https://sccsoleil-sudo.github.io/coop-threshold-explorer/`.
3. API permissions → Microsoft Graph → Delegated → **Files.Read.All**.
4. Copy the **Application (client) ID** (and Directory (tenant) ID) into *SharePoint settings* in the tool.

The tool only reads files the signed-in user can already open. Sign-in uses OAuth 2.0 authorization code with PKCE; the access token stays in this browser tab's session storage.
