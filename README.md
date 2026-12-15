# Zéró Számla for Claude

Issue and manage Hungarian invoices and receipts from Claude. Zéró Számla creates a draft, shows a
preview with the expected number and a PDF preview, and issues the document only after you approve
it. Issued invoices are reported to the Hungarian tax authority (NAV Online Számla), sealed and
archived.

- Server: `https://mcp.zeroszamla.hu` (remote MCP, OAuth sign-in to your Zéró Számla account)
- For businesses registered in Hungary
- Support: info@zeroszamla.hu, https://zeroszamla.hu/en/mcp/
- Privacy policy: https://zeroszamla.hu/adatvedelem/

## Before you connect

You need a Zéró Számla account. The NAV Online Számla connection of your business (the NAV
technical user) is set up on the zeroszamla.hu website, signed in, outside Claude. This connector
never asks for, accepts or stores NAV passwords or keys, and it has no tool that links to a page
where they are entered.

## What the tools do

Every tool that issues, cancels, sends, deletes or revokes asks Claude for your confirmation. The
ones that create tax documents or remove data also work in two steps: first a preview with a
one-time token, then the action only after you approve that preview.

### Tools that report to NAV or send something

| Tool | What it sends, and to whom |
|---|---|
| `invoice_issue` | Issues the invoice: reports it to NAV and, if you give an e-mail address, e-mails the buyer a link to it. A proforma is not reported to NAV. |
| `receipt_issue` | Issues a receipt. It goes into the daily NAV receipt report. If you give an e-mail address, the buyer gets a link to it. |
| `invoice_storno` | Cancels an issued invoice with a storno document that is reported to NAV. |
| `invoice_correct` | Issues a correction document for an invoice and reports it to NAV. |
| `receipt_cancel` | Cancels a receipt with a storno receipt that goes into the daily NAV receipt report. |
| `receipt_report_resend` | Sends the daily NAV receipt report of a closed day to NAV again. |
| `members_invite` | E-mails an invitation to a colleague or your accountant. |

Tools that only read from NAV with your own NAV connection: `nav_status` (with `test=true`),
`invoice_nav_status`, `incoming_list` (with `sync=true`), `partner_upsert` (with `verify=true`) and
`company_create`.

### Tools that create a link to your data

| Tool | Link |
|---|---|
| `delivery_package` | The buyer page, PDF link and QR code of an issued invoice. Nothing is sent: you deliver it yourself. |
| `receipt_link` | The buyer page, PDF link and QR code of an issued receipt. Nothing is sent. |
| `export_create` | A download link (up to 60 minutes) or, with `kind=share_link`, a long-lived share link for your accountant. |
| `account_export` | A download link (up to 60 minutes) to a ZIP of all your invoices. |
| `invoice_preview` | A PDF preview link (up to 10 minutes) of a draft. |

### Tools that delete, cancel or revoke

| Tool | What it removes |
|---|---|
| `invoice_draft_discard` | Deletes an invoice draft that has no number yet. |
| `receipt_draft_discard` | Deletes a receipt draft that was never issued. |
| `partner_delete` | Removes a buyer from your address book. Issued invoices keep their own copy. |
| `invoice_void_number` | Voids an invoice number that was taken but never reached NAV. The invoice goes back to a draft. |
| `delivery_link_revoke` | Turns off the buyer link of an invoice and makes a new one. |
| `export_revoke` | Turns off a share link. |
| `account_delete` | Starts deleting your account. Nothing is deleted by the tool: you get a confirmation link to open while signed in. Issued invoices are kept for the legal retention period. |

Issued invoices and receipts are never deleted. They can only be cancelled with a storno document.

### Tools that change access

| Tool | Change |
|---|---|
| `members_invite` | Invites a person to your business (no access until they accept). |
| `member_update` | Allows or forbids your accountant to issue invoices. |
| `member_remove` | Removes a person's access to your business. |
| `account_delete` | After you confirm on the website, also revokes every AI connection. |

### Tools that change your data

`invoice_draft` (creates or edits a draft), `partner_upsert` (creates or updates a buyer),
`company_create` and `company_update` (business settings), `fx_bank_selling_rate_set` (a manual bank
exchange rate) and `invoice_mark_paid` (records that an invoice was paid).

### Payments

No tool moves money. `invoice_mark_paid` only records a payment that already happened.

### Read-only tools

`account_status`, `nav_setup_guide`, `members_list`, `partner_search`, `invoice_search`,
`invoice_get`, `receipt_get`, `receipt_search`, `export_list`, `archive_verify`, `capabilities`,
`help`, `recipes`, `service_status`.

## Example prompts

- "Show my unpaid invoices."
- "Create an invoice to Minta Vevő Kft. for 1 hour of consulting, 10,000 HUF net with 27% VAT. Show me the preview first."
- "What is the NAV status of invoice TESZT-ZS-2026-000002?"
