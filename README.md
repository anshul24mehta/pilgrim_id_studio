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

## Important MVP notes
- This is a working browser prototype, not a production multi-user system.
- A fictional sample pilgrim is loaded by default so you can preview an ID card; delete or replace it before printing real IDs. Records are held in memory and are cleared when the page is refreshed; export the CSV before closing.
- PDF output uses the browser print dialog. Verify dimensions, margins and printer duplex settings with a test sheet before printing a large batch.
- Luggage tag currently uses a single-side layout. The requested double-sided front/back workflow, QR scan lookup, persistent projects, and server-side storage are planned production enhancements.
- Excel processing uses SheetJS from jsDelivr CDN.
