# FixMateHub Invoice & Quotation Maker — GitHub Pages version

**Try it live: https://immishra13.github.io/fixmatehub-invoice-quotation/**

Verified live 30 Nov 2026: pasting the Belapur office message autofills every
field, and the JPG download works.

Single self-contained file: **`index.html`** (~1 MB). No server, no build step,
no login, no CDN at runtime — everything is inlined (html2canvas 1.4.1 + jsPDF
2.5.1 + logo + QR + stamp + signature as base64). It works offline once loaded.

## What it does

- **Invoice / Quotation switch** — Invoice shows the blue INVOICE design with
  Bank Details (KOTAK MAHINDRA BANK, AKSHAYKRISHNA MISHRA, 8112198240,
  KKBK0000649) + SCAN & PAY QR + signature + stamp. Quotation shows the Renova
  quotation design. **Bank details + QR are invoice-only, never on quotations.**
- **Paste-to-autofill** — paste the full office WhatsApp message in the big box
  and everything fills in: client, all contacts with names, items, total, terms.
  Handles both the Belapur quotation format and the Bhavna deep-cleaning format.
  Pasting wipes old job details first, so no stale content survives.
- **Live A4 preview** in the exact official FixMateHub designs.
- **Download JPG / Download PDF** — real files built in the browser (no print
  dialog). After generating, the file also opens in a new tab so it can be
  saved/shared from the phone browser menu. It never claims success unless the
  file was actually generated.

## How to host it (GitHub Pages)

1. On GitHub, create a **new PUBLIC repository** (e.g. `fixmatehub-invoice-quotation`).
   - GitHub Pages on the free plan only works from public repos. A private repo
     needs GitHub Pro. Note: a public repo means the page source — including the
     bank account number and UPI QR — is visible to anyone who opens the repo.
2. Upload `index.html` to the repo's main branch (root of the repo).
3. Repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch:
   **main** (or master), folder **/ (root)** → Save.
4. Wait ~1 minute. The site will be live at
   `https://<your-github-username>.github.io/<repo-name>/`
   e.g. `https://immishra13.github.io/fixmatehub-invoice-quotation/`

## Files in this repo

| File | What it is |
|---|---|
| `index.html` | The finished single-file tool — this is the only file to upload. |
| `README.md` | This file. |

The build sources — `template.txt` (the tool's source template with
placeholders) and `build.py` (the assembler that inlines the libraries +
base64 images into `index.html`) — live outside this repo, in the local
workspace. They are not committed here, so this repo stays exactly what
GitHub Pages needs: the finished file plus its readme.

To rebuild after an edit: `python3 build.py` (needs the libraries in
`/tmp/ghpages-libs/` — re-download with curl if that folder is gone:
html2canvas 1.4.1 and jspdf 2.5.1 UMD from cdnjs), then upload the rebuilt
`index.html` to this repo.
