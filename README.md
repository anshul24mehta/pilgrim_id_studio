# Pilgrim ID Studio — MVP

## Run
1. Extract the ZIP.
2. Open `index.html` in Chrome, Edge, or Firefox.
3. Keep an internet connection for the SheetJS Excel reader CDN.
4. Add records manually or use **Excel import & mapping**.
5. In **Design & print**, choose Individual ID or Luggage / Bus Tag.
6. Choose multiple cards on A4 or one card per page, then select **Print / Save PDF**.

## Excel
- Supports `.xlsx`, `.xls`, and `.csv`.
- Select a worksheet and map columns to fields.
- Full name and mobile number are mandatory.
- A sample CSV template can be downloaded from the import screen.
- Data is processed in the browser; this MVP has no server or cloud database.

## Photos
- Individual: select a photo in the manual entry form.
- Bulk: upload multiple images. Filenames must match a card number, mobile number, or exact pilgrim name (without extension).
- The default sample uses `assets/Anshul_Mehta.png`; the Sangh logo is `assets/sangh_logo.png`.
- Enter a pilgrim's Hindi name in the record form; cards display Hindi first and English as the secondary name.

## Default card layout
- The default is an editable HTML/CSS front-and-back card layout, with multiple compact card pairs per A4 page. Adjust its `.html-*` styles and markup in `index.html`.
- `assets/sampleID.png` is an optional image-based design; the HTML layout is recommended for clearer, more compact details.
- `sample-id.html` is a standalone HTML/CSS recreation of the sample card for direct layout editing. It uses only the Sangh logo and pilgrim portrait as image assets.
- `sample-id-logo.html` is an additional editable logo-style card page based on the latest reference; it displays all pilgrim details, with Hindi-first names, and card text can be edited in place. Its CSS is included in the file, and Hindi text uses the locally bundled Yatra One font in `assets/`.
- The app's Card design selector includes the compact and vertical logo HTML designs, with live preview and printing for current pilgrim records.

## Important MVP notes
- This is a working browser prototype, not a production multi-user system.
- A sample pilgrim with placeholder contact details is loaded by default so you can preview an ID card; delete or replace it before printing real IDs. Records are held in memory and are cleared when the page is refreshed; export the CSV before closing.
- PDF output uses the browser print dialog. Verify dimensions, margins and printer duplex settings with a test sheet before printing a large batch.
- Luggage tag currently uses a single-side layout. The requested double-sided front/back workflow, QR scan lookup, persistent projects, and server-side storage are planned production enhancements.
- Excel processing uses SheetJS from jsDelivr CDN.
