# Noor Invoice

**Simple, offline invoicing for freelancers and small businesses.**

Noor Invoice runs entirely on your computer — no account, no subscription, no cloud. Your data stays local in a SQLite database. Download once, use forever.

---

## Download

Go to [**Releases**](https://github.com/noorranktools/noorrank-invoicer-releases/releases/latest) and pick the file for your platform:

| Platform | File to download |
|----------|-----------------|
| Windows 10/11 (64-bit) | `Noor.Invoice.Setup.X.Y.Z.exe` |
| macOS (Apple Silicon + Intel) | `Noor.Invoice-X.Y.Z-mac.dmg` |

---

## System requirements

| | Windows | macOS |
|--|---------|-------|
| OS | Windows 10 or 11 (64-bit) | macOS 12 Monterey or later |
| RAM | 4 GB | 4 GB |
| Disk | ~300 MB | ~350 MB |
| Internet | Only for AI features and auto-updates | Same |

---

## Installing on Windows

1. Download `Noor.Invoice.Setup.X.Y.Z.exe`
2. Run the installer — you can choose where to install
3. A desktop shortcut and Start Menu entry are created
4. Launch **Noor Invoice** and follow the setup wizard

**Windows SmartScreen warning?** Click *More info* → *Run anyway*. The app is not yet code-signed.

---

## Installing on macOS

1. Download `Noor.Invoice-X.Y.Z-mac.dmg`
2. Open the `.dmg` file and drag **Noor Invoice** into your Applications folder
3. **First launch only:** right-click the app icon → click *Open* → click *Open* in the dialog

> macOS blocks unsigned apps by default. The right-click → Open method is a one-time bypass. After that, the app opens normally.

---

## First-time setup

When you open the app for the first time, a setup wizard walks you through:

1. **Business name** — shown on every invoice
2. **Address & contact** — your business address, email, website
3. **Bank details** — account name, number, IFSC/sort code (printed on invoices)
4. **Logo** — upload your company logo (PNG or JPG)
5. **Tax settings** — GST number (India) or TRN (UAE), default tax mode
6. **UPI** — VPA and payment link (printed as a QR code on invoices)

You can change any of these later in **Settings**.

---

## What you can do

### Create documents
- **Invoices** — standard tax invoices
- **Proforma invoices** — for advance billing
- **Quotations** — send quotes before work begins
- **Credit notes** — issue refunds or adjustments

Add line items with title, description, quantity, rate, and optional discount. Choose your tax mode (flat %, VAT, GST intra/inter-state). Export as a Word document (`.docx`), PDF, or UBL XML e-invoice.

### Send by email
Connect your own email account (Gmail, Outlook, Zoho, etc.) via SMTP. Send invoices as `.docx` attachments directly from the app — no copy-pasting needed.

### Track payments
Mark invoices as paid (with date), track overdue documents, and view your collections at a glance.

### Recurring invoices
Set any invoice to repeat daily, weekly, monthly, or yearly. When you open the app, due recurring invoices are automatically created as drafts — or optionally sent straight to the client.

### Time tracking
Log your hours by client and project. Select time entries and convert them into an invoice with one click.

### Bulk invoicing
Generate multiple invoices at once — useful for billing several clients on the same schedule.

### Backup & restore
Export a full JSON backup of your documents, clients, and settings. Restore it on the same or a different machine.

---

## AI features (optional)

Noor Invoice includes AI-powered helpers for filling out invoices and drafting emails. These use the **Groq API** (free tier available).

**You need your own Groq API key.** Here's how to get one:

1. Go to [console.groq.com](https://console.groq.com) and sign up (free)
2. Create an API key
3. In Noor Invoice, go to **Settings → AI** and paste your key
4. The key is stored locally on your machine and never shared

**What the AI can do:**
- Fill in an invoice from a plain-English description ("Invoice Acme Corp ₹50k for SEO work, net 15")
- Expand a short line-item title into a full description
- Suggest an email subject line
- Draft the invoice email body
- Parse a time-log entry from natural language ("3h audit call Acme @3000/h")

AI features are completely optional. The rest of the app works without any API key.

---

## Auto-updates

Noor Invoice checks for updates in the background each time you open it. When a new version is ready, a banner appears at the top of the screen:

> *"v2.0.4 downloaded — restart to install."*

Click **Restart now** to apply the update. No manual downloading needed.

---

## Data & privacy

- All your data (invoices, clients, settings) is stored in a local SQLite database on your computer
- Nothing is uploaded to any server
- AI requests go directly from your machine to Groq's API using your key — no intermediary
- Email is sent through your own SMTP server — the app does not read or store your emails

---

## Frequently asked questions

**Can I use this on multiple computers?**
Yes — use the JSON backup feature to export from one machine and import on another.

**Can I have multiple business profiles?**
Yes. Go to Settings → Profiles to add additional issuer profiles (e.g. different brands or entities). Switch between them from the sidebar.

**The macOS app says "developer cannot be verified" — is it safe?**
Yes. The app is built and published by NoorRank. It is not code-signed yet (Apple requires a paid $99/year Developer account for signing). Use right-click → Open to bypass the warning.

**Can I export to formats other than DOCX?**
Yes — PDF (from the invoice preview) and UBL 2.1 XML (for UAE PEPPOL e-invoicing). CSV export is also available for your full document list.

**Does it work offline?**
Fully. The only features that need internet are: checking for updates, sending email via SMTP, and using AI (Groq API).

**Where is my data stored?**
On Windows: `%APPDATA%\noorrank-invoicer\`
On macOS: `~/Library/Application Support/noorrank-invoicer/`

---

## Release notes

### v2.0.3 — 14 May 2026
- **Mac support** — universal binary works on both Apple Silicon and Intel Macs
- GROQ API key removed from the binary — each user enters their own key in Settings → AI
- Auto-updater fix: `latest.yml` now correctly reflects the current version

### v2.0.2 — 13 May 2026
- Stability fixes
- First publicly distributed Windows release

### v2.0.1 — 13 May 2026
- Bug fixes

### v2.0.0 — 13 May 2026
Major rewrite:
- Multi-profile support (multiple business entities)
- Time tracker with invoice generation
- Bulk invoice tool
- Collections / payment tracking dashboard
- Escalation reminders
- UBL 2.1 XML e-invoice export
- JSON backup and restore
- Additional AI helpers (email draft, time entry parsing, description expand)

### v1.0.x — 13 May 2026
Initial internal releases. Core invoicing, DOCX export, email, recurring invoices, AI invoice fill.

---

## Support

For issues or questions, contact [noorranktools@gmail.com](mailto:noorranktools@gmail.com).
