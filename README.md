# Yash PDF

A free, browser-based image-to-PDF converter. Upload JPG, PNG, or WEBP images, arrange pages, customize the output, and download one PDF. Files are processed locally in your browser.
## Features
- Convert multiple JPG, PNG, and WEBP images into one PDF
- Drag-and-drop image upload and page reordering
- Remove individual images or clear the image queue
- A4, A3, Letter, Legal, and original-image page sizes
- Portrait, landscape, and automatic orientation
- Fit, fill, and original-size placement modes
- Adjustable margins and image quality
- Merge multiple PDFs while preserving original PDF page content
- Compress PDFs by rendering and rebuilding pages at a selected resolution/quality
- Password-protect PDFs using PDF encryption
- Responsive layout and light/dark theme
- Browser-local processing; no account or application-server upload

## Important limitations
- The merge tool may not be able to process damaged or encrypted/password-protected source PDFs.
- Compression and password protection rebuild PDF pages as JPEG-backed pages. This can reduce file size, but it rasterizes content: selectable/searchable text, links, forms, vector quality, and accessibility structure may be lost. Results depend on the source document and chosen compression setting; some PDFs may become larger.
- The password-protection tool creates a new encrypted, image-based PDF. Keep the password safe; it cannot be recovered by MARCO PDF.
- Very large PDFs can use substantial memory and processing time, especially on phones. Try smaller files or a lower compression resolution if a browser tab runs out of memory.
- The PDF libraries load from CDNs. An internet connection is required for the libraries to initialize. Use trusted, up-to-date dependencies and review CDN availability before production deployment.

## Libraries
- jsPDF 2.5.1 — image-to-PDF and compressed PDF output
- PDF.js 3.11.174 — PDF page rendering
- pdf-lib 1.17.1 — PDF merging
- PDFKit 0.15.0 — encrypted PDF generation
