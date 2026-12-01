# Invoice Automation on Microsoft 365 (n8n): Case Study

An independent project: I built this prototype to help an early-stage startup, and I'm documenting it here as a personal case study.

> **Documentation only.** This repository contains the write-up (requirement, design, diagrams, tests). The workflow exports and source code are not published.
>
> **Status:** prototype. Built and tested on a Microsoft 365 trial tenant with fictional sample documents. It has not been deployed to production.

## Summary

When a Purchase Order (PO) PDF is dropped into a OneDrive folder, the workflow finds the matching quotation, extracts the data with an LLM, generates an invoice (HTML and PDF), emails it to the client through Outlook, archives it in OneDrive, and logs the result in Excel. Bad input is caught at nine validation points and reported by structured error alerts instead of failing silently.

It is the Microsoft 365 port of an earlier Google Workspace version I built. Only the storage, email and logging layer changed; extraction, rendering and validation logic stayed the same.

## The requirement

| Need | What the automation does |
|---|---|
| Turn client POs into invoices without manual work | Watches a folder, processes each new PO end to end |
| Use the agreed quotation as the source of line-item detail | Locates `Quotation_{client}_{project}.pdf` by exact name in the project folder |
| Handle several POs arriving at once | Batch handler runs each file in its own isolated sub-execution |
| Never invoice the same PO twice | Duplicate check against the Excel success log, before any download or LLM call |
| Know when something goes wrong | Structured error codes, Excel error log and an alert email |
| Let a client portal edit invoices later | Invoice HTML is stored separately so a PDF can be regenerated without re-running the LLM |

## Solution overview

```mermaid
flowchart LR
    A[PO uploaded to OneDrive incoming_pos] --> B[Batch handler: one file at a time]
    B --> C[Invoice worker: 47 nodes]
    C --> D{Validated?}
    D -- yes --> E[HTML + PDF invoice]
    E --> F[Email via Outlook]
    E --> G[Archive in OneDrive]
    F --> H[Excel success log]
    G --> H
    D -- no --> I[Error pipeline]
    I --> J[Excel error log + alert email]
```

| Workflow | Role | Nodes | Trigger |
|---|---|---|---|
| Batch handler | Orchestrator, loops over new files with batch size 1 | 3 | OneDrive "On File Created", polling every minute |
| Invoice worker | Validates, extracts, renders, delivers, logs | 47 | Called by the batch handler |

### Worker pipeline

```mermaid
flowchart TD
    T[Trigger: id, name, mimeType] --> CFG[Config node: all constants]
    CFG --> FT{PDF named PO_*?}
    FT -- no --> E1[Throw: wrong file type]
    FT -- yes --> DUP{Already in SuccessLog?}
    DUP -- yes --> E2[Throw: duplicate PO]
    DUP -- no --> DL[Download PO + size check]
    DL --> FOL[Resolve client and project folders]
    FOL --> Q[Find and download quotation]
    Q --> TX[Extract text from both PDFs]
    TX --> EG{Enough text?}
    EG -- no --> E3[Throw: empty or scanned PDF]
    EG -- yes --> LLM[GPT-4o mini: structured JSON]
    LLM --> RF{Required fields present?}
    RF -- no --> E4[Throw: required fields missing]
    RF -- yes --> HTML[Generate invoice HTML and save it]
    HTML --> PDF[Gotenberg: HTML to PDF]
    PDF --> PC{Valid PDF?}
    PC -- no --> E5[Throw: render failed]
    PC -- yes --> P1[Send email with PDF]
    PC -- yes --> P2[Upload PDF to project invoices folder]
    P1 --> M[Merge: wait for both]
    P2 --> M
    M --> LOG[Append to Excel SuccessLog]
```

## Key design decisions

| Decision | Why | Trade-off |
|---|---|---|
| Batch handler plus worker, with Continue on Fail | One bad file must not stop the others | Two workflows to maintain |
| Single Config node for every constant | Moving to another account means editing one place | Folder IDs still need updating per account |
| LLM extraction (GPT-4o mini, temperature 0) | Works across differently laid-out PDFs without per-template rules | Scanned or unusual documents can give incomplete output |
| "Required fields" gate after the LLM | Never generates an invoice from a half-parsed document | Strict: a missing field stops the run |
| Duplicate check before any download or LLM call | Duplicates cost no API credits | Detection is by filename only |
| Graph path lookups instead of the OneDrive search node | The search node covers the whole drive, so "invoices" would match every project's folder; a path lookup returns exactly one item or a 404 | Exact folder and file names are required |
| Throw nodes with pipe-delimited error text | Each failure carries stage, code, file and detail | Error text is parsed by convention |
| Error pipeline runs as a separate execution via the workflow's own Error Trigger | Errors are logged even when the failing run stops | Only fires for automatic (non-manual) runs |
| Invoice HTML saved before PDF conversion | A portal can regenerate the PDF without the LLM | An extra required step; if it fails, the run stops |

## Challenges and how I solved them

- **Parallel error writes to Excel.** Several failing files wrote to the same workbook at once. I added a staggered Wait (3 to 22 seconds, derived from the current milliseconds) plus Retry On Fail. In a 6-file burst, all 5 error rows were written completely.
- **Reading the real error message.** The structured message was not reliably available in the error object's message field, so the parser reads it from the error's stack trace and falls back to the message.
- **File-size check rejected valid PDFs.** OneDrive reports sizes as text such as "1.2 MB". I parse B, kB, MB and GB; files over 1 MB had been wrongly rejected.
- **Re-uploading a PO did not re-trigger.** OneDrive treats a same-name upload as an update, not a creation. The documented procedure is to delete first, and my test uploader script does this automatically.
- **Microsoft sign-in errors.** The app registration had to allow any Entra ID tenant plus personal accounts, because n8n signs in through Microsoft's shared endpoint. Single-tenant gave an `AADSTS50194` error.
- **Expired sign-in looked like "folder not found".** With "Never Error" on the lookups, a 401 reads as a missing folder. I documented it and made sure the raw message is kept in the error log.

## Testing and results

All tests used fictional sample POs and quotations on a trial tenant.

| Test | Scenario | Result |
|---|---|---|
| Node level | Each of the 15 swapped nodes individually, including empty-log lookup and missing folders | Pass |
| End to end | Valid PO uploaded: HTML, PDF, invoices folder created, email with attachment, log row | Pass |
| Duplicate | Same PO uploaded again: duplicate alert and error-log row | Pass, also across days |
| Validation | JPEG and a wrongly named PDF | Pass (each rejected with the right code) |
| Batch of 3 | Valid file, missing client and wrong name together: 1 invoice, 2 alerts | Pass |
| Parallel batch of 6 | 6 files uploaded in 2.1 s: 1 batch run, 6 worker runs, 5 error runs, 5 complete log rows within 7 s | Pass |
| Email to an external address | Invoice to an outside mailbox | Blocked by Microsoft on the trial account |

- Processing time: about 15 seconds per invoice (measured 15.0 s).
- LLM cost: about $0.0005 per invoice with GPT-4o mini (roughly $0.46 per 1,000).

## Tech stack

n8n 2.17.8 (self-hosted, Docker), Gotenberg (HTML to PDF), Microsoft Graph with Entra ID delegated OAuth (OneDrive, Excel, Outlook), OpenAI GPT-4o mini, JavaScript in n8n Code nodes, Python (parallel upload test script).

## What this project demonstrates

- Designing a multi-step document pipeline with validation at each stage
- Porting a working solution between platforms (Google Workspace to Microsoft 365) while keeping the business logic unchanged
- Defensive error handling: structured error codes, a separate error pipeline, and alerting
- Concurrency problems (batching, parallel writes) found by testing and fixed
- Honest documentation of limitations

## Limitations and next steps

**Known limitations**
- Scanned (image-only) PDFs are not supported; they are caught by a text-length guard
- Duplicate detection is by filename only
- External email was blocked on the trial tenant, so invoice emails went to an internal test address
- Polling every minute, not instant
- Very large simultaneous failure bursts could still collide on Excel writes

**Next steps**
- A "Generate Invoice" button (webhook) from a portal instead of folder polling, with a guard against double clicks
- A single logger sub-workflow to serialise all Excel writes
- Bounce monitoring on the sending mailbox
- A production account with a custom domain and proper email authentication
- Multi-currency and multi-tax support

<details>
<summary>Sample extracted fields (fictional data)</summary>

```json
{
  "poNumber": "PO-XX-2026-0001",
  "clientName": "Example Client Ltd",
  "projectName": "project-b",
  "subtotal": 35000,
  "vatRate": 23,
  "vat": 8050,
  "total": 43050,
  "advancePercent": 50,
  "lineItems": [
    { "no": "1", "description": "UI/UX Design", "qty": 1, "unitPrice": 4500, "total": 4500 }
  ]
}
```
</details>

---
All names, addresses and data in this repository are fictional placeholders. Documentation only; source code is not published.
