# Noor Invoice

**Offline invoicing for freelancers and small businesses.**

Create invoices, quotes, and credit notes. Track time, chase payments, send by email or WhatsApp. Everything runs on your computer — no account, no subscription, no cloud.

---

## Download

Go to [**Releases**](https://github.com/noorranktools/noorrank-invoicer-releases/releases/latest) and download the file for your platform:

| Platform | File |
|----------|------|
| Windows 10 / 11 (64-bit) | `Noor.Invoice.Setup.X.Y.Z.exe` |
| macOS — Apple Silicon + Intel | `Noor.Invoice-X.Y.Z-mac.dmg` |

---

## System requirements

| | Windows | macOS |
|--|---------|-------|
| OS | Windows 10 or 11 (64-bit) | macOS 12 Monterey or later |
| RAM | 4 GB | 4 GB |
| Disk | ~300 MB | ~350 MB |
| Internet | Only for AI features, email, and updates | Same |

---

## Installing on Windows

1. Download `Noor.Invoice.Setup.X.Y.Z.exe`
2. Run the installer — choose your install folder, or accept the default
3. A shortcut is created on the Desktop and in the Start Menu
4. Open **Noor Invoice** and complete the 60-second setup wizard

**Windows SmartScreen warning?** Click *More info* → *Run anyway*. The app is unsigned (no code-signing certificate yet).

---

## Installing on macOS

1. Download `Noor.Invoice-X.Y.Z-mac.dmg`
2. Open the `.dmg` and drag **Noor Invoice** to your Applications folder
3. **First launch only:** right-click the app → *Open* → click *Open* in the dialog that appears

> macOS Gatekeeper blocks unsigned apps. The right-click → Open is a one-time bypass. After that the app opens normally, and auto-updates install without any warning.

---

## First-time setup

The setup wizard walks through five steps:

1. **Business name** — shown on every document
2. **Address & contact** — address, email, website
3. **Country & tax** — sets your default currency; unlocks GSTIN (India) or TRN (UAE) fields
4. **Logo** — upload your logo (PNG or JPG); skip if you don't have one yet
5. **Done** — open your first invoice

Everything can be changed later in **Settings**.

---

## What you can create

### Invoices, Quotes & Credit Notes
- **Invoice** — standard tax invoice
- **Proforma Invoice** — advance billing before work starts
- **Quotation** — send a quote; convert to invoice when accepted
- **Credit Note** — issue a refund or adjustment against an existing invoice

All document types support:
- Line items with title, description, quantity, rate, and per-item discount
- HSN/SAC codes per line item (India GST)
- VAT category per line item: Standard 5% / Zero-rated / Exempt (UAE)
- Multiple tax modes: flat percentage, GST intra-state (CGST+SGST), GST inter-state (IGST), UAE VAT 5%
- Multi-currency: INR, AED, USD
- Bilingual Arabic+English title and labels (UAE VAT invoices)
- Payment terms, reference number, subject line, signatory name
- Page density control — compress line spacing to fit more on one page

### What's printed on the invoice
- Your logo, company name, tagline
- Full issuer and client details with GSTIN/TRN if applicable
- Itemised table with tax breakdown (CGST/SGST or IGST or VAT rows)
- Bank account details for NEFT/RTGS transfers
- UPI QR code (INR invoices — scannable in any UPI app)
- Terms and conditions
- Signature and stamp placeholder

---

## Export & send

| Format | How |
|--------|-----|
| Word document (`.docx`) | Download button — opens a save dialog |
| PDF | Download button — rendered from the live preview |
| UBL 2.1 XML | UAE PEPPOL e-invoice format (VAT mode only) |
| Email | Send directly from the app via your SMTP (Gmail, Zoho, Outlook…) with the DOCX attached |
| WhatsApp | Saves DOCX to Downloads and opens WhatsApp |
| CSV | Export your full document list as a spreadsheet |

---

## Client management

- Save clients with name, address, email, country, and tax ID (GSTIN / TRN)
- Select a saved client on a new invoice — address and tax ID fill in automatically
- The app remembers how quickly each client pays and suggests a due date: *"Typically pays in ~12d"*
- **Statement of Account** — generate a DOCX statement for any client showing all documents, payments, and balance due

---

## Track payments

Mark invoices as paid (with date) or unpaid at any time.

The **Collections** page groups all outstanding invoices by age:
- Not Yet Due
- 1–30 Days overdue
- 31–60 Days
- 61–90 Days
- 90+ Days

Send a reminder email directly from Collections or the Documents page.

---

## Recurring invoices

Mark any invoice as recurring — Monthly, Quarterly, or Yearly.

Every time you open the app, invoices that are due to recur are **automatically created as drafts**. You can also enable **auto-send** to have them emailed to the client without any manual action.

---

## Escalation reminders

Enable automatic overdue reminders on any invoice. Three tones fire on a schedule:
- **Gentle** — on the due date
- **Firm** — 3 days overdue
- **Urgent** — 7 days overdue

The message templates use variables like `{clientName}`, `{invoiceNo}`, `{amount}`, `{daysPast}`. Edit all three templates in Settings.

---

## Time tracking

Log hours by client and description. Convert logged time into an invoice in one click.

- Built-in timer — hit Start, stop when done, hours are filled in automatically
- Log entries manually: client, description, date, hours, rate, currency
- The app remembers the last rate you used for each client
- Select any combination of entries and generate an invoice — line items pre-filled
- Entries are marked as invoiced once linked to a document

---

## Bulk invoicing

Generate invoices for multiple clients at once from a saved template.

1. Pick a saved template
2. Select which clients to invoice
3. Set issue and due dates
4. Generate — one draft invoice per client, ready to review and send

---

## Dashboard

At a glance:
- This Month invoiced (with % change vs last month)
- Outstanding balance
- Paid this month
- Overdue count
- Year-to-date invoiced
- Active client count
- 6-month revenue chart — Issued vs Paid
- Collection rate — YTD paid ÷ YTD invoiced
- Tax period summary — pick a quarter to see GST or VAT breakdown, copy or export as CSV

---

## Service catalog

Define reusable line items in Settings (e.g. "SEO Audit — ₹25,000/month"). On any invoice, add them from a one-click picker instead of typing from scratch.

---

## Multiple business profiles

Run more than one business entity from the same app. Each profile has its own company name, address, bank details, and logo. Switch between them from the sidebar dropdown — invoices always use the active profile's details.

---

## AI features (optional — bring your own key)

Noor Invoice includes AI helpers powered by **Groq** (free tier available).

**To enable:**
1. Go to [console.groq.com](https://console.groq.com) and sign up for free
2. Create an API key
3. In Noor Invoice: Settings → AI → paste the key

Your key is stored on your machine only. It is never sent anywhere except directly to Groq's servers when you use an AI feature.

**What the AI can do:**

| Feature | How to use |
|---------|-----------|
| Fill invoice from text | Type in the AI chat panel: *"Invoice Acme ₹2.8L for AEO work, net 15 days"* — the form fills itself |
| Expand line item | Click ✨ on any line item title to generate a full professional description |
| Draft email | In the Send by Email panel — one click to write the body |
| Suggest email subject | Same panel — suggested from invoice details |
| Parse time entry | In Time Tracker — type *"2h audit call MMS ₹4k yesterday"* and press Enter |

INR shorthand works: "₹50k" = 50,000 · "₹2.8L" = 2,80,000. Natural dates work: "due in 7 days", "end of month".

All AI features are optional. Everything else works without any API key.

---

## Auto-updates

Noor Invoice checks for updates in the background when you open it. When a new version finishes downloading, a banner appears:

> *"🎉 v2.0.4 downloaded — restart to install."*

Click **Restart now**. No manual download needed.

---

## Your data & privacy

- All invoices, clients, and settings are stored in a local SQLite database on your computer
- Nothing is uploaded to any server by the app
- AI requests go from your machine directly to Groq's API using your key — no intermediary
- Email goes through your own SMTP server — the app does not store or forward your emails
- Backups are JSON files that stay wherever you save them

**Data location:**
- Windows: `%APPDATA%\noorrank-invoicer\`
- macOS: `~/Library/Application Support/noorrank-invoicer/`

---

## Backup & restore

**Settings → Data → Export backup** saves a JSON file with all your documents, clients, and settings (excluding logo and SMTP password).

**Import backup** merges the file into your current data — duplicates are skipped, nothing is overwritten.

Use this to move data between machines or keep an offline backup.

---

## Frequently asked questions

**Can I use this on multiple computers?**
Export a backup on one machine, import it on the other. Your settings won't transfer but documents and clients will.

**Can I have multiple business profiles?**
Yes. Settings → Profiles → Add profile. Switch from the sidebar dropdown.

**macOS says "developer cannot be verified" — is it safe?**
Yes. The app is built by NoorRank. It's not code-signed yet (Apple charges $99/year for that). Right-click → Open bypasses the warning permanently for that install.

**I see "downloading…" but the update never completes.**
The download happens in the background and can take a few minutes. If the banner never flips to "restart", close and reopen the app — it will resume.

**Can I use this without internet?**
Fully offline for everything except: sending email (SMTP), AI features (Groq API), and checking for updates (GitHub).

**Does it support GST invoicing?**
Yes — intra-state (CGST+SGST) and inter-state (IGST). Enter your GSTIN in Settings, and the invoice will show the correct tax breakdown with HSN/SAC codes.

**Does it support UAE VAT?**
Yes — 5% VAT with per-line-item categories (Standard / Zero-rated / Exempt), TRN field, simplified and full tax invoice formats, and bilingual Arabic+English titles.

**Can I export to other formats?**
PDF and UBL 2.1 XML (UAE PEPPOL e-invoice) in addition to DOCX. Full CSV export for your records.

---

## Release notes

### v2.0.3 — 14 May 2026
- **macOS support** — universal binary, works on Apple Silicon and Intel
- GROQ API key no longer bundled in the app binary — each user enters their own key in Settings → AI
- Auto-updater fix: `latest.yml` now correctly identifies the installed version

### v2.0.2 — 13 May 2026
- Stability fixes
- First publicly distributed release

### v2.0.1 — 13 May 2026
- Bug fixes following the v2 rewrite

### v2.0.0 — 13 May 2026
Major rewrite:
- Multi-profile support (multiple business entities in one app)
- Time tracker with timer, AI entry parsing, and invoice generation
- Bulk invoice wizard (one invoice per client from a template)
- Collections page with aging buckets
- Escalation reminders (automatic overdue emails on a schedule)
- Service catalog (reusable line items)
- Statement of Account per client (DOCX)
- UBL 2.1 XML e-invoice export
- JSON backup and restore
- Additional AI: email draft, email subject, description expand, time entry parsing
- Dashboard tax period summary (GST / VAT by quarter)

### v1.0.10–v1.0.13 — 13 May 2026
Initial internal releases. Core invoicing, DOCX + PDF export, email via SMTP, recurring invoices, UPI QR codes, AI invoice fill.

---

## Contact

[noorranktools@gmail.com](mailto:noorranktools@gmail.com)
