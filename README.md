# CloudFreePDF — Offline PDF Editor & 84 Browser Tools

[![Microsoft Edge Add-ons](https://img.shields.io/badge/Microsoft%20Edge-Install%20Free-0078D7?style=flat-square&logo=microsoftedge&logoColor=white)](https://microsoftedge.microsoft.com/addons/detail/cloudfreepdf-%E2%80%94-offline-pd/jhcecoogbdgcebcnjbmogfokkleoleef)
[![Chrome Web Store](https://img.shields.io/badge/Chrome%20Web%20Store-Manifest%20V3-4f46e5?style=flat-square&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/lmeeagglokglhbbahblolhologjkobfj)
[![Offline Web App](https://img.shields.io/badge/Offline%20Web%20App-Launch%20Studio-059669?style=flat-square)](https://smallseoengine.com/cloudfreepdftools-app/index.html)
[![Zero Uploads](https://img.shields.io/badge/Data%20Uploaded-0%20Bytes-0284c7?style=flat-square)](https://smallseoengine.com/extensions/cloudfreepdf/privacy)
[![Tools](https://img.shields.io/badge/Bundled%20PDF%20Tools-84%20Tools-7c3aed?style=flat-square)](https://smallseoengine.com/extensions/cloudfreepdf#tools)

> **CloudFreePDF** is a **100% offline, zero-upload browser extension & Windows PWA** by [SmallSEOEngine](https://smallseoengine.com) that bundles **84 client-side PDF tools** directly inside your browser. Merge, compress, split, sign, crop, watermark, permanently redact, Bates-number, and compare sensitive PDF documents locally with **0 bytes uploaded**, no cloud servers, no account sign-up, and no daily file limits.

- **Install on Microsoft Edge Add-ons (Live):** https://microsoftedge.microsoft.com/addons/detail/cloudfreepdf-%E2%80%94-offline-pd/jhcecoogbdgcebcnjbmogfokkleoleef
- **Chrome Web Store:** https://chromewebstore.google.com/detail/lmeeagglokglhbbahblolhologjkobfj
- **Offline Windows / Web PWA Studio:** https://smallseoengine.com/cloudfreepdftools-app/index.html
- **Official Product Page:** https://smallseoengine.com/extensions/cloudfreepdf
- **Zero-Upload Privacy Policy:** https://smallseoengine.com/extensions/cloudfreepdf/privacy
- **Machine-Readable AI Catalog:** [llms.txt](./llms.txt)
- **Bug Reports & Feature Requests:** [Open a GitHub Issue](https://github.com/SmallSEOEngine/cloudfreepdftools/issues)

---

## Why CloudFreePDF?

| Capability | CloudFreePDF | Traditional Cloud PDF Extensions |
|---|---|---|
| **Zero Server Uploads** | **0 bytes uploaded** (100% local CPU/RAM) | Uploads PDFs to external cloud servers |
| **Works 100% Offline** | Yes — works with Wi-Fi disabled | Requires active internet connection |
| **Daily File Limits** | **Unlimited** (no 2-file paywall) | Strict 1–2 file/day free limit |
| **Built-In PDF Tools** | **84 bundled tools** (including Bates, Diff, Crop, Redact) | Typically 8–20 basic tools |
| **Account / Sign-Up** | None required | Frequent login & subscription prompts |
| **Manifest V3 Permissions** | Minimal (`sidePanel`, `contextMenus`, `activeTab`) | Often requests `<all_urls>` across all sites |

---

## Technical Specifications

| Specification | Value |
|---|---|
| **Extension Standard** | Chrome Manifest V3 (`script-src 'self'`, zero remotely hosted scripts) |
| **Bundled Local Engines** | `pdf-lib 1.17.1`, `PDF.js 3.11.174` + local Web Worker, `jsPDF 2.5.1`, `JSZip 3.10.1`, `UTIF`, `html2canvas`, `DOMPurify` |
| **Package Size** | `1.29 MB` compressed (all 84 tools + 11 engines included) |
| **Browser Surfaces** | Instant Search Popup (`Alt+Shift+P`), Chrome Side Panel, Full-Tab Studio (`Ctrl+B` sidebar toggle), Right-Click Context Menus |
| **Supported Browsers** | Google Chrome, Microsoft Edge, Brave, Opera, Arc, Vivaldi |

---

## How to Verify 0 Bytes Uploaded (10-Second DevTools Test)

1. Open **CloudFreePDF Studio** and select any tool (e.g., **Merge PDF Files**, **Compress PDF**, or **Bates Numbering PDF**).
2. Press **`F12`** to open Chrome DevTools → **Network** tab (or turn off your Wi-Fi).
3. Drop any PDF file into the workspace and run the operation.
4. Verify **0 outbound HTTP uploads** occur — your confidential contracts, tax forms, and bank statements never leave your device.

---

## Complete Catalog of All 84 Offline PDF Tools

### Organize & Pages (22 tools)

- **Batch Rename PDF Files** — Batch rename PDF files locally with auto-incrementing [index] patterns and export a clean ZIP archive.
- **Crop PDF Pages** — Crop PDF pages with exact Top, Bottom, Left, and Right point offsets plus live canvas previews in your browser.
- **Delete PDF Pages** — Delete PDF pages visually in seconds with 100% local browser processing.
- **Duplicate PDF Page** — Duplicate PDF page layouts visually in your browser with zero uploads.
- **Extract Images from PDF** — Extract images from PDF files locally in your browser.
- **Extract Odd/Even PDF Pages** — Extract odd or even pages from PDF files locally in your browser.
- **Extract PDF Pages** — Extract PDF pages locally in your browser using interactive thumbnails or custom page ranges.
- **Extract Text from PDF** — Extract text from PDF files locally in your browser.
- **Insert QR Code in PDF** — Insert QR code in PDF files with drag-and-resize visual placement, local QRious generation, and vector-safe pdf-lib output.
- **Interactive PDF Viewer** — PDF viewer that lets you read, zoom up to 300%, and rotate PDF pages locally in your browser with zero uploads or tracking.
- **Merge PDF Files** — Merge PDF files locally in your browser with visual thumbnails, custom ordering, and zero server uploads.
- **N-Up PDF Grid Layout** — N-Up PDF imposition in your browser combines 2-up or 4-up pages onto vector A4 sheets to cut paper use by up to 75%.
- **PDF Booklet Creator** — Booklet creator for PDF saddle-stitch imposition right in your browser.
- **PDF to Markdown Converter** — PDF to Markdown converter that extracts structured headings and paragraphs into clean .md files locally in your browser.
- **Remove Blank Pages from PDF** — Remove blank pages from PDF files automatically using local pixel analysis and interactive thumbnail review.
- **Reorder PDF Pages** — Reorder PDF pages visually in your browser with thumbnail previews, arrow controls, and direct position inputs.
- **Resize PDF Pages** — Resize PDF pages to A4, Letter, Legal, A3, or custom point dimensions with proportional content scaling in your browser.
- **Reverse PDF Order** — Reverse PDF order instantly in your browser with visual thumbnail previews and one-click direction toggling.
- **Rotate PDF Pages** — Rotate PDF pages individually or in bulk with instant visual previews, 90-degree turns, and 100% private client-side processing.
- **Split PDF** — Split PDF documents into custom page ranges or individual files 100% client-side with visual previews.
- **Split PDF by Range** — Split PDF by range into custom multi-page files with live thumbnail badges, overlapping range support, and local ZIP export.
- **Split PDF by Size** — Split PDF by size into smaller KB or MB parts for email and portal upload limits with 100% browser-based processing.

### Convert To & From PDF (23 tools)

- **Base64 to PDF Converter** — Base64 to PDF conversion made instant and private in your browser.
- **CSV to PDF Converter** — CSV to PDF conversion made fast in your browser.
- **Convert PDF to Grayscale** — Convert PDF to grayscale in your browser using luminance pixel processing with Standard, High, or Ultra High resolution.
- **EPUB to PDF Converter** — EPUB to PDF conversion directly in your browser with zero uploads.
- **HTML to PDF Converter** — HTML to PDF converter that turns pasted markup or .html files into A4, Letter, or Legal PDFs locally with DOMPurify sanitization.
- **Image to PDF Converter** — Image to PDF conversion runs 100% locally in your browser with custom A4, Letter, Legal, or Auto-Fit layouts.
- **Images to PDF Converter** — Images to PDF batch conversion lets you queue, reorder, and compile JPG, PNG, WebP, or GIF files locally with jsPDF.
- **JPG to PDF Converter** — JPG to PDF conversion preserves native JPEG streams inside A4, Letter, Legal, or Auto-Fit pages without server uploads.
- **Markdown to PDF Converter** — Markdown to PDF conversion directly in your browser with custom A4, Letter, or Legal layouts, margins, and typography.
- **PDF Page to Thumbnail Generator** — PDF page to thumbnail generator that renders crisp 150px, 300px, or 600px PNG and JPEG previews locally in your browser.
- **PDF to Base64 Converter** — PDF to Base64 converter to encode local PDF documents into raw Base64 strings 100% client-side with one-click copy and TXT download.
- **PDF to EPUB Converter** — PDF to EPUB converter that extracts text and packages standards-compliant EPUB 2.0 ebooks locally in your browser.
- **PDF to JPG Converter** — PDF to JPG converter to render crisp 150, 300, or 450 DPI JPEG images from PDF pages locally in your browser with ZIP export.
- **PDF to Long Image Converter** — PDF to long image converter that stitches PDF pages vertically into one JPG or PNG locally in your browser.
- **PDF to MOBI Converter** — PDF to MOBI converter that turns PDF documents into Kindle-ready reflowable MOBI ebooks locally in your browser.
- **PDF to PNG Converter** — PDF to PNG converter that exports PDF pages as lossless 150, 300, or 450 DPI PNG images locally in your browser with ZIP support.
- **PDF to WebP Converter** — PDF to WebP converter that turns every PDF page into lightweight WebP images locally in your browser with gallery preview and ZIP.
- **PNG to PDF Converter** — PNG to PDF conversion directly in your browser with custom page sizes, orientation, and margins.
- **QR Code to PDF Converter** — QR code to PDF generator that creates crisp, scannable A4 QR code PDFs directly in your browser.
- **SVG to PDF Converter** — SVG to PDF converter that turns raw SVG markup or .svg files into print-ready PDFs in your browser with custom page sizes.
- **Search Text in PDF** — Search text in PDF files locally with highlighted snippets, page numbers, and case-sensitive matching.
- **TIFF to PDF Converter** — TIFF to PDF converter that decodes multi-page .tif and .tiff scans into print-ready PDFs locally in your browser.
- **WebP to PDF Converter** — WebP to PDF converter that turns modern .webp images into print-ready PDFs locally with A4, Letter, or Auto-Fit layouts.

### Edit & Annotate (18 tools)

- **Add PDF Page Numbers** — PDF page numbers can be added locally in your browser with custom formats, 6 positions, fonts, margins, and cover-page skipping.
- **Add PDF Watermark Image** — PDF watermark images let you overlay PNG or JPG logos locally in your browser with proportional scaling, opacity, and page ranges.
- **Attach File to PDF** — PDF attachment tool to embed spreadsheets, ZIPs, Word docs, or images directly inside your PDF catalog in the browser.
- **Change PDF Page Background** — Change PDF page background colors to cream, sepia, mint, or custom hex codes locally in your browser.
- **Clear PDF Form Data** — Clear PDF form data from text fields, checkboxes, dropdowns, and radio groups locally in your browser.
- **Draw & Annotate PDF** — Annotate PDF documents directly in your browser with freehand pencil strokes, translucent highlights, custom colors, and instant export.
- **Extract PDF Attachments** — Extract PDF attachments locally in your browser.
- **Extract PDF Bookmarks & TOC** — Extract PDF bookmarks and hierarchical TOC outlines to Markdown, JSON, or TXT locally in your browser with zero uploads.
- **Extract PDF Form Fields** — Extract PDF form fields locally in your browser.
- **Fill PDF Form Fields** — Fill PDF form fields including text inputs, checkboxes, and dropdowns locally in your browser with optional flattening.
- **Highlight PDF Text** — Highlight PDF text locally in your browser with translucent yellow, green, pink, or blue markers and adjustable brush width.
- **Add Borders to PDF Pages** — Easily add a border to PDF online! Enhance your documents for printing or presentations. Discover how to Add Borders to PDF Pages tool.
- **Add Headers & Footers to PDF** — Easily **add header & footer to PDF online** for free!
- **Insert Blank Page in PDF** — Insert blank page in PDF documents visually with A4, Letter, or A5 formats using local pdf-lib processing.
- **Manage PDF Bookmarks** — PDF bookmarks let you create, edit, or clear document outlines pointing to exact pages locally in your browser.
- **Manage PDF Hyperlinks** — PDF hyperlinks can be added visually or stripped cleanly in your browser.
- **PDF Text Watermark** — PDF text watermark tool to stamp custom fonts, colors, opacity, and rotation onto PDF pages locally.
- **Split PDF by Bookmarks** — Split PDF by bookmarks automatically into individual chapter PDFs packaged in a ZIP archive, or set manual split pages locally.

### Security, Sign & Legal (13 tools)

- **Add PDF Signature** — PDF signature placement is fast and private in your browser.
- **Add PDF Stamp** — PDF stamp overlays let you apply APPROVED, DRAFT, CONFIDENTIAL, custom text, or PNG/JPG seals locally with opacity control.
- **Bates Numbering PDF** — Bates numbering PDF documents client-side for e-discovery and legal filings.
- **Cryptographic PDF Signer** — Sign PDF files locally in your browser with a hand-drawn signature pad, draggable placement box, and signer metadata.
- **Edit PDF Metadata** — Edit PDF metadata properties locally in your browser.
- **Flatten PDF Form Fields** — Flatten PDF form fields into static, non-editable page content locally in your browser to prevent tampering and fix print issues.
- **Password Protect PDF** — Password protect PDF files locally in your browser with User and Owner passwords and AES encryption—zero uploads.
- **Redact PDF** — Redact PDF documents privately in your browser by drawing opaque blackout masks over sensitive text and figures.
- **Remove PDF Annotations** — Remove PDF annotations including hyperlinks, highlights, sticky notes, drawings, and stamps in your browser.
- **Remove PDF Password** — Remove PDF password protection locally in your browser with zero server uploads.
- **Remove PDF Restrictions** — Remove PDF restrictions on printing, copying, and editing 100% locally in your browser using the owner password.
- **Restrict PDF Permissions** — Restrict PDF permissions locally in your browser to disable printing, text copying, and form edits with an owner password.
- **View PDF Metadata** — View PDF metadata headers, author tags, timestamps, and page counts locally in your browser, then export JSON or TXT reports.

### Optimize & Inspect (8 tools)

- **Compare PDF Files** — Compare PDF documents side-by-side in your browser to inspect page counts, metadata titles, and word-level text diffs.
- **Compress PDF** — Compress PDF files locally in your browser with Low, Medium, or High presets and live page previews.
- **Invert PDF Colors** — Invert PDF colors locally in your browser to create crisp dark-mode documents with 1.5x, 2.0x, or 3.0x resolution presets.
- **Linearize PDF** — Linearize PDF files in your browser to enable Fast Web View and progressive page streaming without server uploads.
- **PDF Dimensions Checker** — PDF dimensions checker inspects every page's exact width and height in points, inches, and millimeters with CSV/JSON export.
- **PDF File Size Calculator** — PDF file size calculator to measure exact bytes, KB, MB, total pages, and average page density 100% locally in your browser.
- **PDF Page Count Checker** — PDF page count checker that calculates the exact total number of pages in any PDF document 100% client-side in your browser.
- **Repair Corrupted PDF** — Repair corrupted PDF files locally in your browser by rebuilding broken cross-reference tables and damaged trailers.

---

## More Products by SmallSEOEngine

- **[600+ SEO & Web Tools Script](https://smallseoengine.com/seo-tools-script)** — Turnkey self-hosted PHP/SQLite & Blogger tools platform.
- **[IndexingNow Pro API Plugin](https://smallseoengine.com/plugins/indexing-api)** — Instant Google Indexing API & Bing IndexNow for WordPress.
- **[Smart Table of Contents (WordPress.org)](https://wordpress.org/plugins/anik-smart-table-of-contents/)** — Lightweight vanilla-JS TOC plugin with JSON-LD schema & progress bar.

---

## Support & Feedback

- **Issues & Feature Requests:** [GitHub Issues](https://github.com/SmallSEOEngine/cloudfreepdftools/issues)
- **Direct Support:** https://smallseoengine.com/support
- **Privacy Policy:** [PRIVACY.md](./PRIVACY.md) · https://smallseoengine.com/extensions/cloudfreepdf/privacy
