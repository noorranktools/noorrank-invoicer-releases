# Noor Invoice

**Professional invoicing for Indian consultants, agencies, and NRI businesses.**

Create GST and UAE VAT invoices, collect payments via UPI or bank transfer, track time, chase overdue clients automatically â€” all from a desktop app that runs fully offline. No subscription. No cloud. Your data stays on your machine.

[**Download v4.0.0 â†’**](https://github.com/noorranktools/noorrank-invoicer-releases/releases/latest)

---

## What's new in v4.0.0

### ðŸ‘ Know when your client opens the payment link
Push an invoice to PayCore and your client gets a permanent payment portal. The moment they open it, a **Viewed** badge appears on your invoice â€” no chasing, no wondering. Syncs silently in the background every 30 seconds.

### ðŸ“§ Payment receipt email â€” automatic
The moment you mark an invoice paid, Noor Invoice sends a professional payment confirmation email to the client. No template to fill, no extra clicks. Set up SMTP once in Settings and it works forever.

### ðŸŒ™ Full dark mode
Every page â€” Dashboard, Documents, Collections, Expenses, Purchase Orders, Time Tracker, Settings â€” now works correctly in dark mode. Toggle between Light, Dark, and System from the sidebar.

### ðŸ“‹ Complete activity log
Every significant action is now recorded: invoice created, sent, paid, deleted, reminders fired, PayCore syncs. Full audit trail in the Activity page.

---

## Download

| Platform | File |
|---|---|
| **Windows 10 / 11 (64-bit)** | `Noor.Invoice.Setup.4.0.0.exe` |
| **macOS â€” Apple Silicon + Intel** | `Noor.Invoice-4.0.0-mac.dmg` |

â†’ [All releases](https://github.com/noorranktools/noorrank-invoicer-releases/releases)

---

## Installing on Windows

1. Download `Noor.Invoice.Setup.4.0.0.exe`
2. Run the installer â€” choose your install folder or accept the default
3. A shortcut appears on the Desktop and in the Start Menu
4. Open **Noor Invoice** and complete the 60-second setup wizard

> **Windows SmartScreen warning?** Click *More info* â†’ *Run anyway*. This appears because the app does not yet have a code-signing certificate. The app is safe â€” you can verify the release on this GitHub page.

## Installing on macOS

1. Download `Noor.Invoice-4.0.0-mac.dmg`
2. Open the `.dmg` and drag **Noor Invoice** to Applications
3. **First launch only:** right-click â†’ *Open* â†’ click *Open* in the dialog

macOS Gatekeeper blocks unsigned apps on first launch. The right-click â†’ Open is a one-time step. After that it opens normally and auto-updates install silently.

---

## What it does

### Invoicing that covers India and UAE

- GST invoices â€” intra-state (CGST + SGST) and inter-state (IGST)
- UAE VAT at 5% â€” per-line-item categories, TRN, bilingual Arabic + English titles
- UBL 2.1 XML export for UAE PEPPOL e-invoicing
- IRP e-invoicing integration â€” generate IRN + QR directly in the app
- UPI QR code auto-generated on every INR invoice
- Multi-currency: INR, AED, USD

### Collect payments without a payment gateway

Connect PayCore (our companion service) and every invoice becomes a hosted payment page. Your client gets one permanent portal URL where all their invoices live â€” no login needed. Payment options: UPI, bank transfer, SWIFT wire, or TRC-20 USDT, all in one link.

You get:
- ðŸ‘ **Viewed badge** â€” know the moment the client opens their portal
- Auto-confirmation when a payment is declared
- Payment receipt email sent automatically on confirmation
- Zero payment gateway fees

### AI-powered invoice creation

Type what you need in plain English and the invoice fills itself:

> *"Invoice Acme Corp â‚¹2.8L for AEO consulting, GST inter-state, due end of month"*

Powered by Groq (you bring your own free API key). INR shorthand: `â‚¹50k` = â‚¹50,000 Â· `â‚¹2.8L` = â‚¹2,80,000.

### Never miss a payment

- **Collections page** â€” outstanding invoices grouped by age bucket
- **Escalation reminders** â€” Gentle on due date, Firm at day 3, Urgent at day 7, sent automatically
- **Activity log** â€” full history of every action across every invoice
- **PayCore sync** â€” payment confirmations and portal views sync back automatically

### Time tracking â†’ Invoice in one click

Log hours with a live timer or AI quick-fill (`3h SEO audit Acme â‚¹5k yesterday`). Select any entries and generate a pre-filled invoice in one click.

### Everything else

| Feature | Details |
|---|---|
| **Document types** | Invoice, Proforma Invoice, Quotation, Credit Note |
| **Multiple business profiles** | Different company names, addresses, banks, logos |
| **Recurring invoices** | Monthly / Quarterly / Yearly, auto-send optional |
| **Bulk invoice wizard** | Generate one invoice per client from a saved template |
| **Expense tracking** | Categorised, with project and GST-paid tracking |
| **Purchase orders** | Full PO workflow with vendor management |
| **Bank reconciliation** | Import statements, match to payments |
| **Statement of Account** | Per-client DOCX with full history and balance due |
| **Service catalog** | Save reusable line items, add to invoices in one click |
| **Export formats** | DOCX (branded), PDF, CSV, UBL 2.1 XML, JSON backup |
| **WhatsApp sharing** | Save DOCX and open WhatsApp in one action |
| **Auto-updates** | Silent download, restart-to-install banner |
| **Dark mode** | Full light / dark / system theme |

---

## First-time setup

The setup wizard takes about 60 seconds:

1. **Business name** â€” shown on every document
2. **Address & contact** â€” address, email, website
3. **Country & tax** â€” sets default currency, unlocks GSTIN (India) or TRN (UAE)
4. **Logo** â€” upload PNG/JPG, or skip for now
5. **Done** â€” create your first invoice

---

## AI setup (optional)

1. Go to [console.groq.com](https://console.groq.com) and sign up (free)
2. Create an API key
3. In Noor Invoice: **Settings â†’ AI** â†’ paste the key

Your key stays on your machine. All AI features are optional â€” everything else works without a key.

---

## Your data & privacy

- All data is stored locally in a SQLite file on your machine
- Nothing is uploaded to any server by the app
- AI calls go directly from your machine to Groq's API
- Email goes through your own SMTP server
- Backups are JSON files that you control

**Data location:**
- Windows: `%APPDATA%\noorrank-invoicer\`
- macOS: `~/Library/Application Support/noorrank-invoicer/`

---

## Backup & restore

**Settings â†’ Data â†’ Export backup** saves all documents, clients, and settings as a JSON file.

**Import backup** merges the file into your current data. Duplicates are skipped, nothing is overwritten.

---

## FAQ

**Can I use this offline?**
Fully offline for all core features. Internet is only used for email (SMTP), AI (Groq API), PayCore payment collection, and auto-updates.

**Can I run multiple business entities?**
Yes. Settings â†’ Profiles â†’ Add profile. Switch from the sidebar dropdown.

**Does it support GST?**
Yes â€” intra-state (CGST+SGST) and inter-state (IGST) with HSN/SAC codes.

**Does it support UAE VAT?**
Yes â€” 5% VAT, TRN, per-line-item tax categories, bilingual Arabic+English titles, UBL 2.1 XML.

**macOS says "developer cannot be verified"**
Right-click â†’ Open to bypass Gatekeeper. One-time step.

**The update banner appeared but never completed**
Close and reopen the app â€” the download resumes automatically.

---

## Release notes

### v4.0.0 â€” 7 June 2026
- **ðŸ‘ Link open tracking** â€” Viewed badge when client opens their PayCore portal
- **Payment receipt email** â€” auto-sent when invoice is marked paid (requires SMTP)
- **Activity log** â€” invoice created, deleted, and unpaid events now logged
- **Full dark mode** â€” comprehensive fix across all pages

### v3.9.27â€“v3.9.29 â€” June 2026
- CC email, CRM client fields (tags, contacts, follow-up date), start with Windows
- Profile switching fix, dark mode improvements, activity log foundation

### v3.9.22â€“v3.9.25 â€” June 2026
- Modern SaaS UI, time import, multi-entry AI, auto-remind scheduler

### v3.5.x â€” May 2026
- TDS tracking, bank reconciliation, AR collections agent

### v3.0.x â€” May 2026
- Projects, document isolation per profile

### v2.1.0 â€” 15 May 2026
- Quotation â†’ Invoice conversion, WhatsApp sharing, Full Tax Summary CSV, client aging report

### v2.0.0 â€” 13 May 2026
Major rewrite: multi-profile, time tracker, bulk invoice, collections, escalation reminders, service catalog, statement of account, UBL 2.1 XML, backup/restore, AI features.

### v1.0.x â€” 13 May 2026
Initial internal releases.

---

[noorranktools@gmail.com](mailto:noorranktools@gmail.com)
