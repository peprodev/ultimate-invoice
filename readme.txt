=== PeproDev Ultimate Invoice ===
Contributors: peprodev, amirhpcom, blackswanlab
Donate link: https://peprodev.com/donate
Tags: woocommerce invoice, pdf invoice, persian, WooCommerce
Requires at least: 5.0
Tested up to: 7.1
Version: 3.2.57
Stable tag: 3.2.57
Requires PHP: 7.4
WC requires at least: 5.0
WC tested up to: 11.2
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

PDF and HTML invoices, packing slips, POS receipts and inventory reports for WooCommerce, with multilingual, RTL and Jalali date support.

== Description ==

PeproDev Ultimate Invoice turns every WooCommerce order into a printable invoice, as a web page and as a PDF. It also prints packing slips, POS roll receipts and warehouse inventory reports from the same order. It is made for shop owners who want invoices with their own logo, colours and wording, in the language their customers read, including right-to-left languages such as Persian.

Version 3 adds a setup wizard, a dashboard, new templates, per-language invoices and automatic settings backups.

### Documents

* **Invoice** as a web page (HTML) and as a PDF, with your page size, orientation, margins and font.
* **POS receipt** for roll printers, cut to the length of its content.
* **Packing slip** with sender and recipient blocks, as a web page or a PDF.
* **Inventory report** for picking, with an optional storage rack number per product.
* **Pre-invoice** that a logged-in customer can request from the cart, with its own template and colours.
* Barcodes for the invoice number and the shipping tracking serial, and a QR code that links to the online invoice.

### Design

* 12 bundled templates: Default, Aurora, Slate, Thermal 58mm and Thermal 80mm, each in a left-to-right and a right-to-left build, plus a POS counter receipt and a pre-invoice template.
* Three theme colours, with six built-in colour schemes and your own saved schemes.
* Store logo, signature image, watermark, footer text, invoice title, number prefix, suffix and start number.
* Switches for what is printed: store and customer details, dates, payment and shipping method, product image, SKU, weight, dimensions, tax, discount, coupons and notes.
* A custom CSS editor for each output.
* A template editor: duplicate a bundled template, edit its HTML and CSS, export it as a zip or import one.

### Languages, RTL and Jalali dates

* An **Invoice language** setting: automatic, the order's language, or always one language installed in WordPress.
* A **Page direction** setting: follow the template, force left to right, or force right to left, for every output.
* A Translations panel to reword every printed text per language, and to set a different template, store name, address and footer for each language. The language list follows Polylang when it is active.
* Jalali (Shamsi) dates with your own date format, and English, Arabic or Persian digits.
* A bundled Persian translation and PDF fonts for Persian text and digits.

### Email and customer access

* Send the invoice by email by hand, or automatically on the order statuses you choose, to the customer and to selected shop managers.
* Attach the PDF invoice to WooCommerce emails.
* Set the subject, the "From" name and the "From" address.
* Customers get View Invoice and PDF Invoice buttons in My Account, for the order statuses you allow. The order received page can show the invoice itself.
* Privacy settings decide whether customers and guests may open invoices, as HTML, PDF or both. Guest links are only accepted with the order key.

### Order screen tools

* An Ultimate Invoice box on the order screen: open any document, mail the invoice to the customer, the shop managers or a custom list, and edit the tracking serial, shipped date, transaction ID, customer signature and notes.
* Print one order with another template or colours without changing your settings.
* HTML, PDF and POS invoice links in the orders list.
* Bulk actions: download PDF invoices or POS invoices as a zip, print inventory reports or packing slips, and download packing slips as a zip or as one merged PDF.

### Backup and migration

* A copy of all settings is saved before each plugin update and before an import, reset or restore. You can also save one by hand.
* Restore a copy in one click, download it as JSON or delete it. The newest 15 are kept.
* Export and import settings as JSON, or export them as a PHP script.
* Settings saved by version 2 are converted on update.

### Other tools

* Product bundles from WPC Product Bundles can be listed on the invoice (Integration panel).
* Placeholders for Persian WooCommerce SMS messages: `{track_id}`, `{invoice_link}` and `{invoice_pdf_link}`.
* An optional Quick Shop page through the `[puiw_quick_shop]` shortcode.

### For developers

* More than 300 filters, plus actions around invoice, slip and inventory rendering. The Developers panel lists every hook with a sample and a link to its source line.
* Ship your own template with a theme or plugin through the `puiw_get_templates_list` filter: [external template guide](https://github.com/peprodev/ultimate-invoice/wiki/Add-Customized-External-Template-to-Ultimate-Invoice).
* Declared compatible with WooCommerce High-Performance Order Storage (HPOS).
* Documentation: [GitHub wiki](https://github.com/peprodev/ultimate-invoice/wiki). Source and issues: [github.com/peprodev/ultimate-invoice](https://github.com/peprodev/ultimate-invoice).

Made by [Pepro Development Center](https://peprodev.com/).

== Installation ==

1. Install and activate WooCommerce. The plugin needs WordPress 5.0, WooCommerce 5.0 and PHP 7.4 or newer.
1. In WordPress go to Plugins > Add New, search for "PeproDev Ultimate Invoice", then install and activate it. You can also upload the plugin folder to `/wp-content/plugins/` and activate it on the Plugins screen.
1. A notice offers a short setup. Click "Start the setup" and go through its steps: your store details and logo, the template, colours and PDF font, what each invoice shows, and when invoices are emailed. Every answer can be changed later, and the setup can be run again from the plugin dashboard.
1. To change anything else, open WooCommerce > Ultimate Invoice, or go to `yoursite.com/wp-admin/admin.php?page=wc-settings&tab=pepro_ultimate_invoice`.
1. Open an order in WooCommerce > Orders. The Ultimate Invoice box holds the HTML invoice, PDF invoice, POS invoice, inventory report and packing slip of that order.

If you update from version 2, your settings are kept and converted, a copy of them is saved first, and the same setup opens to show what changed.

== Frequently Asked Questions ==

= In which language and direction are invoices printed? =

Open Ultimate Invoice > Misc. and set "Invoice language". "Automatic" uses the language of the order, except that a left-to-right template on a right-to-left shop is printed in English, with English digits and Gregorian dates. You can also choose the order's language, or force one language installed in WordPress on every invoice, slip, receipt and email.

The direction comes from the template: each bundled design has a left-to-right and a right-to-left build. "Page direction" under Theming can force left to right or right to left for every output.

= How do I get Jalali (Shamsi) dates and Persian digits? =

In Ultimate Invoice > Misc., turn on "Convert Date to Jalali/Shamsi", set the date format, and choose English, Arabic or Persian digits. An invoice printed in a left-to-right language keeps English digits and Gregorian dates.

= How do I change the logo, the template or the colours? =

The logo and the other store details are under Store Details. The template, the three theme colours, the invoice title, numbering, signature and watermark are under Theming. To change the markup or stylesheet of a template, open Template Editor and duplicate a template first. Your copy is kept in the uploads folder, so a plugin update does not overwrite it.

= How do I attach the PDF invoice to emails? =

Open Ultimate Invoice > Email and tick "Attach PDF Invoices to mail" to add the PDF to WooCommerce emails. On the same panel you can send the invoice email automatically, to the customer and to selected shop managers, on the order statuses you pick. To send one by hand, use the "Send by e-mail" actions in the Ultimate Invoice box of the order.

= Who can open an invoice? =

Administrators and shop managers always can. Other staff roles can be allowed under Privacy. A logged-in customer can only open invoices of their own orders, and only if "Allow Customer/Users view invoices" is on. Guests are refused unless "Allow Guest Users view invoices" is on and the link carries the order key. For customers and for guests you choose HTML, PDF or both. Anyone else gets an "access denied" page.

= An update changed my invoices. Can I go back to my old settings? =

Yes. Open Ultimate Invoice > Migrate/Backup. A copy of all settings is saved before every plugin update, and before an import, reset or restore. Restore a copy in one click or download it as JSON. The newest 15 copies are kept in `uploads/pepro-ultimate-invoice/settings-backups`. The "Check after an update" card on the same panel converts settings stored in an older format.

= Does it work with High-Performance Order Storage (HPOS)? =

Yes. The plugin declares compatibility with HPOS. The orders list column, the bulk actions and the order screen box work with both the HPOS orders screen and the classic one.

= Can I build my own invoice template? =

Yes. For a quick change, duplicate a template in Template Editor and edit its HTML and CSS files there. You can export it as a zip and import it on another site. To ship a template inside your theme or plugin, add its `default.cfg` path through the `puiw_get_templates_list` filter. The steps are in the [external template guide](https://github.com/peprodev/ultimate-invoice/wiki/Add-Customized-External-Template-to-Ultimate-Invoice).

= How can I show only the order total in PDF invoices? =

Add this line to your theme's `functions.php` or to a small plugin. The PDF then prints the order total alone instead of the full list of totals:

`add_filter( 'puiw_return_pdf_total_prices_as_single_price', '__return_true' );`

= How can I report a security bug or contribute? =

Report security bugs through the [Patchstack Vulnerability Disclosure Program](https://patchstack.com/database/vdp/pepro-ultimate-invoice). Patchstack validates and triages the report. Code contributions and other bug reports are welcome on [GitHub](https://github.com/peprodev/ultimate-invoice).

== Screenshots ==

1. PDF invoice in the Aurora template, with store and customer details, barcode, product images and totals.
2. The same template as a right-to-left Persian invoice, with Persian digits and Jalali dates.
3. Plugin dashboard: sales of the last 30 days, orders by status and a check of the plugin's requirements.
4. Setup wizard: choosing a template and its colours.
5. Store Details: name, logo, website, contact and registration numbers.
6. Theming: colour schemes and the bundled templates.
7. Invoice Items: switches for what each invoice shows.
8. Translations: the wording of every printed text, per language.
9. Template Editor: duplicate, export or import a template.
10. Email: subject, sender, and manual or automatic sending by order status.
11. Privacy: who may open invoices, in which format and for which order statuses.
12. Migrate/Backup: export, import, and the saved copies of your settings.
13. Order screen: the Ultimate Invoice box with documents, emails and order details.
14. Orders list: HTML, PDF and POS invoice links for every order.
15. Thermal 80mm receipt for roll printers.

== Upgrade Notice ==

= 3.2.57 =
Security update for PDF invoices. Please update right away.

= 3.2.56 =
Security release: the PDF attached to order emails could be downloaded by guessing its address on servers that ignore .htaccess, such as nginx. Affects 3.2.55 and earlier. Please update right away.

= 3.2.53 =
Security release: fixes three cross-site scripting vulnerabilities in 3.2.50 and earlier. Please update right away.

== External services ==

This plugin can show news and offers from peprodev.com on its own dashboard panel.
When that panel is open, and at most once a day, it requests a public JSON file at
https://peprodev.com/api/plugin-news.json and shows the titles and links it returns.
No data about your site, your shop or your customers is sent with the request. The
panel can be turned off in Ultimate Invoice > Misc, which stops the request entirely.
Service terms: https://peprodev.com/terms  Privacy: https://peprodev.com/privacy

== Changelog ==

The source and all releases are on [GitHub](https://github.com/peprodev/ultimate-invoice).

= v3.2.57 | 2026-12-23 | 1405-10-02 =
- Security: improved how text from orders is prepared before it is placed in PDF invoices, and hardened the bundled PDF library. Thanks to Garamant for reporting it responsibly through Patchstack. Updating is strongly recommended

= v3.2.56 | 2026-12-19 | 1405-09-28 =
- Security: fixed a sensitive data exposure through the temporary PDF attached to order emails (reported through Patchstack). The file had a predictable name in a public uploads folder and stayed there after the email was sent, so on servers that ignore .htaccess, such as nginx, it could be downloaded without logging in
- Security: every temporary invoice, packing slip and archive has a cryptographically random suffix in its file name and is kept in a randomly named folder. Customers still receive the attachment under its normal name
- Security: the attached PDF is deleted as soon as the email is sent, and at the end of the request if sending fails. Bulk downloads are cleaned up even when the download is cancelled, and a scheduled task removes anything left after about an hour
- Security: invoices left in the temporary folder by older versions are deleted on update, and its .htaccess works on Apache 2.2 and 2.4
- Security: template exports and settings backups get the same random suffix
- Fixed: PDFs could not be attached or zipped on servers whose PHP has no GLOB_BRACE, such as Alpine Linux
- Dev: a file returned by make_pdf_file() has a new random name on every call. Delete it when you are done with it

= v3.2.55 | 2026-12-16 | 1405-09-25 =
- Fixed: the packing slip said "Reciever" and the invoice "Signaturer"; both labels are corrected, also in templates you duplicated, and wording set under Translations is kept
- Fixed: the page number at the foot of a PDF follows the Digits setting, so an English invoice no longer prints it in Persian digits
- Fixed: the Print and Get PDF buttons on the web invoice had no styling in the Aurora, Slate and Thermal templates

= v3.2.54 | 2026-12-16 | 1405-09-25 =
- Updating readme

= v3.2.53 | 2026-12-16 | 1405-09-25 =
- Security: fixed a stored cross-site scripting through the store logo and other template values on invoices, packing slips and the inventory report (reported by ashv4ni through Patchstack). Every value is escaped for the place it is printed in: address, attribute, stylesheet or text
- Security: logo, signature, watermark and website settings only accept a web address or an inline image, and an imported setting is validated by its type

= v3.2.52 | 2026-12-16 | 1405-09-25 =
- Security: fixed a stored cross-site scripting through the billing email on the orders list and the order screen (reported by V1T through Patchstack). The email is written as encoded JSON, and escaped in the send-invoice dialogs, order notes and messages
- Security: html an add-on puts in the orders column is filtered, and the template of an advanced e-mail send has to be a registered one

= v3.2.51 | 2026-12-16 | 1405-09-25 =
- Security: fixed a stored cross-site scripting through the shipping tracking serial (CVE-2026-65510, reported by hhhai through Patchstack). The serial is sanitized when saved and escaped on the order details page
- Security: the shop management ajax endpoint is no longer open to visitors, every action in it requires a shop capability, and the cart and quick shop widgets use a separate endpoint and nonce that can only fill the cart or request a pre-buy invoice

= v3.2.50 | 2026-11-17 | 1405-08-26 =
- New: Migrate/Backup keeps saved copies of every setting, taken automatically before each plugin update and before an import, reset or restore, plus a button to save one by hand
- New: each copy can be downloaded as JSON (readable by Import JSON of older versions), restored in one click, or deleted
- Copies are kept in uploads/pepro-ultimate-invoice/settings-backups (the plugin folder is replaced on every update), blocked from direct access; the newest 15 are kept

= v3.2.49 | 2026-11-09 | 1405-08-18 =
- Fixed: picking a colour scheme (order box and Theming) filled in the hex values but left the colour swatches showing the old colours

= v3.2.48 | 2026-11-09 | 1405-08-18 =
- Security: images in a PDF are fetched with TLS verification and WordPress's safe request (no private, loopback or cloud-metadata addresses, on any redirect), capped at 8 MB
- Security: a local image path is embedded only when it is an image file inside the WordPress install, so an image URL with ../ cannot pull other files into a PDF
- Removed an unused raw cURL download helper

= v3.2.47 | 2026-11-09 | 1405-08-18 =
- New: "Invoice language" can force one language on every invoice, slip, receipt and email printout: Automatic, the order's language, or any language installed in WordPress. Forcing a language now switches even when Polylang or WPML does not list it
- Fixed: with Page direction on Normal, the direction now comes from the template alone (an LTR template prints left to right, an RTL template right to left) instead of from the site or admin language
- Fixed: a template part missing from a left-to-right template was taken from Default RTL on Persian sites
- Fixed: hidden columns and signatures carried Persian digits inside their inline styles ("width:۰"), which is not valid CSS

= v3.2.46 | 2026-11-09 | 1405-08-18 =
- New: "Page direction" switch under Theming next to the template picker: Normal (the template and language decide), Force left to right, or Force right to left. It sets the page and every table cell for all outputs, web and PDF invoices, POS receipts, packing slips and inventory, whatever direction the template's own stylesheet sets

= v3.2.45 | 2026-11-09 | 1405-08-18 =
- Fixed: the Default and Pre Invoice templates, and the packing slips and inventory pages of every bundled left-to-right template, printed mirrored right-to-left on English and other left-to-right sites (most visibly in the PDF). A left-to-right template now prints left to right whenever the invoice language is left to right

= v3.2.44 | 2026-11-09 | 1405-08-18 =
- New: "Invoice language" under Misc. By default a left-to-right template on a Persian (or any right-to-left) site now prints in English: English labels and title, left-to-right slips and inventory, English digits, Gregorian dates and the Latin-digit PDF font. It can also be set to always the order's language, or always English (which also switches an RTL template to its LTR twin)
- Fixed: order box icons could show at full width when the orders stylesheet did not load (an optimiser, or HPOS order screens); the stylesheet is now added in the page head and every icon has a 1em size of its own

= v3.2.43 | 2026-10-20 | 1405-07-28 =
- Fixed: "Show Order Note?" and "Address on Invoices" saved as yes/no switches (by an import or an older tool) showed up in the update check as choices that no longer exist; the check now converts them on its own (yes becomes both notes, and the billing address)

= v3.2.42 | 2026-10-20 | 1405-07-28 =
- New: "All settings" under Dashboard lists every setting of every panel with one search box; a click opens the panel and tab and brings the field into view
- New: Custom CSS has one stylesheet per output (web invoice, PDF invoice, POS receipt, packing slips, packing slips PDF, inventory) on sub-tabs, each a code editor with CSS lint, autocomplete and snippets, started only when its tab is opened. Saving with lint errors asks first
- Fixed: CSS saved from a textarea lost every child selector ("a > b" became "a &gt; b"); stylesheets are now stored as written
- Fixed: the packing slips PDF never got a custom stylesheet (the placeholder was passed to mPDF as text); slips and the POS receipt now use their own stylesheets instead of the invoice's
- Changed: Translations has a tab per part (template and settings, invoice, packing slips, inventory) with sticky file headings and a search box; each text is listed once, and labels of the newer templates can be reworded per language
- Changed: Colour schemes look like the scheme cards under Theming, are saved by the main Save button (the separate button is gone), redraw the Theming cards at once, and the built-in schemes can no longer be edited or deleted
- Changed: Migrate/Backup runs export, import and the three reset actions in place over ajax instead of opening bare pages in a new tab; Export PHP keeps arrays and quotes intact
- Changed: the settings page grows with its content instead of scrolling inside a fixed-height box; the sidebar stretches with it and keeps its menu in view
- Fixed: a translation pack downloaded from translate.wordpress.org could replace the bundled Persian translation and show every newer string in English

= v3.2.41 | 2026-10-19 | 1405-07-27 =
- Dev: the PDF page footer is built from three cells passed through "puiw_pdf_footer_cells" (start, middle, end), and the POS receipt's last line through "puiw_receipt_credit"; with all three cells empty no page footer is printed. PRO uses them for its white-label footer
- Fixed: the PDF footer row was never closed (<tr> instead of </tr>)

= v3.2.40 | 2026-10-19 | 1405-07-27 =
- Fixed: "Mail invoice to shop managers" and "Mail invoice to a custom list" in the order box did nothing (and "Mail to customer" stopped after Yes): they called loading functions the new dialog did not have; the dialog now shows a spinner while sending and reports a failed request instead of spinning forever
- Fixed: the address field of "Mail to a custom list" overflowed the dialog; addresses are chips inside one field with the add button beside it

= v3.2.39 | 2026-10-19 | 1405-07-27 =
- Fixed: the colour fields in the order box wrapped into a broken three-column grid with the hex codes reversed (A6D5FC#); each colour is now one row with its name, swatch and a left-to-right hex field

= v3.2.38 | 2026-10-19 | 1405-07-27 =
- Fixed: with no colour schemes left, the "No Color Scheme Found!" message was a huge heading squeezed into one grid cell, its lines running into each other; it is one quiet centred line across the box now

= v3.2.37 | 2026-10-19 | 1405-07-27 =
- Changed: a setting with more than four choice cards puts its label on top and gives the cards the full width, instead of squeezing them into four-line boxes

= v3.2.36 | 2026-10-19 | 1405-07-27 =
- Fixed: "Show Invoices Number Barcode" had no effect on the newer templates; turning it off now hides the barcode and the number under it

= v3.2.35 | 2026-10-19 | 1405-07-27 =
- Fixed: the "access denied" page for an invoice the visitor may not open was sent as 200 OK; it is a 403 now and is never cached

= v3.2.34 | 2026-10-19 | 1405-07-27 =
- Fixed: with Persian or Arabic digits on, the template's font urls were rewritten too (a port like :8088 became Persian digits), so the web invoice never loaded its font; style and script blocks, urls and colours keep their digits now
- Fixed: "Date parsing template" only applied to Jalali dates; Gregorian dates use it too
- Fixed: the store's website, email and national ID were never printed by the newer templates; they show in the seller block when filled in (the national ID follows its show/hide switch)
- Fixed: the newer templates ignored "Font size" and the watermark on the web invoice; the item rows follow the font size and the watermark is drawn on the page

= v3.2.33 | 2026-10-19 | 1405-07-27 =
- Fixed: the POS receipt was measured on an A4 page and spilled onto a second roll page; it now prints as one roll as long as its content

= v3.2.32 | 2026-10-19 | 1405-07-27 =
- Fixed: opening a colour scheme for editing was slow, because closing the previous one reset and re-fired every colour field of every scheme; edit, discard and apply now work on the one scheme
- Fixed: applying or discarding a scheme edit left its colour picker open
- Changed: picking a scheme on Theming repaints the template previews once instead of once per colour, and the show-if rules only rerun for the fields they read

= v3.2.31 | 2026-10-19 | 1405-07-27 =
- Fixed: an invoice link for an order that no longer exists showed an empty white page; it now says the invoice was not found (404). A PDF that fails to build says so as well
- Fixed: a tall PDF footer (signatures, thank-you note) was drawn over the last item rows; the page margins now grow to fit the header and footer

= v3.2.30 | 2026-10-19 | 1405-07-27 =
- Fixed: the template picked under Theming did not reach PDF or web invoices. Leaving a language on "use the template from Theming" under Translations saved the Default template for that language, which then won over the picked one; the empty choice is now kept empty, and the update clears the stored Default
- Fixed: a language template that only repeats the main template is no longer stored, and one that followed the old main template follows the new one when it changes
- Fixed: editing a colour scheme showed squashed, overflowing fields; the edit card now lays out the name and the three colours in rows
- Changed: single choice lists are plain selects styled like the other fields, replacing the narrow search dropdown
- Changed: dialogs and toasts use the settings screen's font

= v3.2.28 | 2026-10-19 | 1405-07-27 =
- Changed: confirmations and messages use the plugin's own dialog instead of the old popup
- Changed: Colour Schemes has one toolbar, at the bottom, built from the plugin's buttons
- Changed: diagnostics show every value on the same edge
- Changed: on the order screen the tracking code has a clear Save button inside its field, and saved messages are shown as a small card
- Changed: all bundled layouts fit a full order on one page; closing lines move into the page footer
- Fixed: editing a colour scheme did nothing, because two settings scripts shared one variable

= v3.2.27 | 2026-10-19 | 1405-07-27 =
- Changed: Aurora, Slate and the four PRO templates have their own layouts: a colour band, a typographic Swiss sheet, a sidebar, a ruled formal form, a centred letterhead and a dark amount-first design
- Fixed: order notes were squeezed into a zero width column in some templates, and each total line carried an extra blank line, which spread short invoices over two or three pages

= v3.2.26 | 2026-10-19 | 1405-07-27 =
- Added: the dashboard shows sales, paid orders and the average order for the last 30 days, each compared with the 30 days before
- Added: a sales chart for the last 30 days and a breakdown of orders by status
- Changed: plugin status is laid out as a grid of cards, with warnings and errors tinted

= v3.2.25 | 2026-10-19 | 1405-07-27 =
- Changed: Theming offers the colour schemes only; schemes are added and edited under Colour Schemes, which now uses the Alwan picker
- Fixed: the edit, delete, apply and discard buttons of a colour scheme showed broken icon glyphs
- Fixed: template previews kept showing an old screenshot after the template was updated
- Changed: the template picker and its search box use the full width of the panel

= v3.2.24 | 2026-10-19 | 1405-07-27 =
- Changed: notes in the settings take the full width of their panel instead of sitting in the control column

= v3.2.23 | 2026-10-19 | 1405-07-27 =
- Changed: colour pickers use the Alwan picker, with the hex value editable beside the swatch
- Changed: colour schemes run across the whole Theming tab, as larger cards
- Added: a warning above the template picker when a language has its own template under Translations, with a one click way to use the picked template for every language
- Fixed: the labels of the generated templates (Aurora, Slate, thermal and the PRO templates) were fixed in English or Persian; they now follow the invoice's language
- Fixed: the PDF footer, the error page and a few other invoice texts were never translated
- Fixed: the English bundled templates, Default included, printed their labels in English on a Persian shop; they now follow the invoice's language
- Changed: template screenshots retaken in the invoice's language

= v3.2.22 | 2026-10-19 | 1405-07-27 =
- Changed: Invoice Items is split into tabs: Store and customer, Order details, Item rows, Prices and totals

= v3.2.21 | 2026-10-19 | 1405-07-27 =
- Fixed: the primary, secondary and tertiary names above the colour pickers were hidden

= v3.2.20 | 2026-10-19 | 1405-07-27 =
- Changed: Theming is split into tabs: Invoice, Pre-invoice, Title and numbering, Signature and watermark, Custom CSS
- Changed: in each of the Invoice and Pre-invoice tabs the colours come first, above the template picker
- Changed: the template picker runs to the edges of the panel

= v3.2.19 | 2026-10-19 | 1405-07-27 =
- Fixed: the PDF invoice failed to generate when Persian or Arabic digits were on, because digits inside the markup itself were converted too; now only visible text is converted
- Fixed: the web invoice of Aurora, Slate, the thermal templates and the four PRO templates looked like Default; each now has a screen view built from its own design
- Changed: template screenshots are taken from those screen views
- Changed: choice cards fill the control column in equal columns, and the image picker ends on the same edge as the fields around it
- Changed: shorter labels on choice cards, for example the QR code, notes, tax, discount and digit options
- Changed: switch boards, fields and pickers in a panel all end on the same edge

= v3.2.18 | 2026-10-19 | 1405-07-27 =
- Fixed: the settings screen stopped with a script error when it drew the colour scheme cards

= v3.2.17 | 2026-10-19 | 1405-07-27 =
- Added: colour schemes are cards with their three colours, next to labelled primary, secondary and tertiary pickers
- Added: template previews take on the chosen colours and show them as a small strip
- Changed: the PRO crown on a template card moved to the other corner so the selected tick no longer covers it
- Changed: every search box on the settings screen has the same size, corners and focus ring
- Removed: the Show/hide descriptions toolbar switch

= v3.2.16 | 2026-10-19 | 1405-07-27 =
- Changed: in the image pickers the preview, address field, choose button and clear button are one height, and clear is a full size button

= v3.2.15 | 2026-10-19 | 1405-07-27 =
- Removed: the Show IDs toolbar switch
- Changed: the toolbar no longer prints the version; it shows a PRO badge when PRO is active and a Get PRO link when it is not
- Fixed: the hint under each switch on the show/hide board is back

= v3.2.13 | 2026-10-19 | 1405-07-27 =
- Changed: the search boxes on the show/hide board and in the value picker say "Search…"

= v3.2.12 | 2026-10-19 | 1405-07-27 =
- Added: a setup wizard for the store details, the look, what to print and delivery; it opens after a fresh install or an update from an older major version and can be run again from the dashboard
- Added: settings saved by version 2 are converted on update: e-mail and access status lists stored as one value become lists, the QR code choice and the Persian digits choice are mapped to their new names, and a template folder that moved is found again
- Added: a "Check after an update" card in Migrate/Backup runs the same conversion on demand
- Added: a value picker under text fields that take placeholders, grouped and searchable, and used for the address template, the date format and the extra product data keys
- Changed: a short multiple choice list, such as order statuses, is shown as ticked cards instead of a tag box
- Changed: every setting now reads label then control at one consistent width
- Changed: on the show/hide board the repeated "Show" is dropped from each name
- Changed: the switch knob is centred and the board filter is smaller
- Fixed: a fresh RTL install stored a value for Persian digits that the invoice did not recognise, so digits were not converted

= v3.2.11 | 2026-10-19 | 1405-07-27 =
- Fixed: after saving the settings, leaving or reloading the page still warned that changes might be lost
- Changed: setting labels sit level with a one-line field instead of at its top edge

= v3.2.10 | 2026-10-19 | 1405-07-27 =
- Fixed: the colour scheme list in the order screen box showed "undefined" when the saved schemes were in an older format; unreadable entries are skipped and the built in schemes are used instead
- Fixed: buttons inside a settings panel that point to another panel, such as Change template on the dashboard, did nothing
- Changed: smaller template previews in the order screen template list
- Changed: colour schemes are checked when saved, so only complete schemes with a name and three colours are kept

= v3.2.9 | 2026-10-19 | 1405-07-27 =
- Fixed: with High-Performance Order Storage on, the shipped date was read from the old posts table and could be missing from the invoice

= v3.2.8 | 2026-10-19 | 1405-07-27 =
- Added: a POS invoice button in the order screen box
- Changed: the order screen box is redesigned, with the documents as a grid of tiles and the e-mail and order detail actions as compact grouped rows
- Changed: the order details rows show what is already filled in, such as the tracking code or the customer ID number
- Changed: the orders list shows three links for the HTML, PDF and POS invoices, each opening in a new tab; the options menu is now a setting under Extras and is off by default

= v3.2.7 | 2026-10-19 | 1405-07-27 =
- Fixed: a panel added by an add-on was handed the Store Details fields instead of its own, so it printed the wrong settings twice
- Fixed: a thermal template could not produce a PDF on a right to left shop, because a zero font size in its stylesheet divided by zero inside the PDF engine
- Changed: the sheet templates reserve enough room at the foot of the page for the signature block, which used to print over the last rows of the item table

= v3.2.6 | 2026-10-19 | 1405-07-27 =
- Added: Aurora, Slate and the two thermal templates now have their own PDF layout and stylesheet, so a PDF looks like the template you picked instead of like Default
- Added: a template can set its own page size, and a roll receipt is cut to the length of its content rather than printed on A4
- Added: every template carries its reading direction and a few tags, and the picker has a search box and filters for RTL, LTR, sheet, thermal, POS and PRO
- Added: fresh screenshots for all twelve templates, taken from what each one really renders
- Added: news and offers from peprodev.com on the plugin dashboard, asked for once a day and switchable off in Misc
- Changed: templates renamed so the POS counter layout is no longer called Thermal 80mm
- Fixed: a template kept in your uploads folder showed a broken preview image in the picker
- Fixed: an invoice could not be generated for a refund, and an unrecognised item sorting value stopped every invoice from rendering

= v3.2.5 | 2026-10-18 | 1405-07-26 =
- Fixed: the Save changes button did not tell WooCommerce to save, so on a page without working JavaScript every change was discarded without a word
- Fixed: one unguarded reference in the settings script stopped the whole screen from starting when another plugin dropped our localised data, which is what left the Save button doing nothing
- Fixed: a settings page with many fields, such as a shop with several languages, was truncated by the server's max_input_vars and saved only in part, silently. The save now checks first and says so instead
- Fixed: a radio, a dropdown or a template whose stored value was no longer one of the choices was overwritten with an empty value on the next save. A template folder that had been moved or renamed could empty the template setting entirely
- Fixed: colour schemes edited in the panel were lost when you pressed Save changes
- Fixed: importing a settings backup blanked every multi-choice setting, including allowed roles and the e-mail status lists
- Fixed: an invoice template that had moved is now found again by its folder name instead of silently falling back to Default
- Fixed: the PDF took its stylesheet and page margins from the saved template rather than the template the invoice is actually rendered with, so a per-order template, a pre-invoice or an advanced e-mail send came out with the default styling
- Added: a template can declare its own page size in default.cfg, so a roll receipt prints on a roll instead of on A4
- Fixed: generating an invoice for a refund stopped with a fatal error
- Fixed: an unrecognised item sorting value stopped every invoice from rendering
- Fixed: the Dashboard kept its figures' labels in whichever language was active when they were first cached

= v3.2.4 | 2026-10-10 | 1405-07-18 =
- Changed: tested against WooCommerce 11.2

= v3.2.3 | 2026-10-10 | 1405-07-18 =
- Changed: the Dashboard signs off with the logo in its bottom corner, linked to the plugin on wordpress.org, instead of carrying it above the heading
- Added: a link to the plugin page sits in the settings header

= v3.2.2 | 2026-10-10 | 1405-07-18 =
- Changed: the settings header shows the plugin mark and the full plugin name, and the changelog, developer and documentation links left it, they are in the sidebar
- Added: the full Ultimate Invoice lock-up heads the Dashboard and the Changelog
- Fixed: on an RTL admin the load warning is set in the same face as the rest of the screen
- Added: when the admin queue has been tampered with, Diagnostics also names the plugins that touch it after WooCommerce, so a support report points somewhere

= v3.2.1 | 2026-10-10 | 1405-07-18 =
- Fixed: a dropped WooCommerce localisation threw "woocommerce_admin is not defined" before its own guard could run and took the rest of the admin scripts with it, the settings screen now puts the global back before anything else loads
- Added: the settings screen says so when it cannot run, with the first script error, where it came from and a button to copy it, instead of showing a page that silently does nothing
- Added: Diagnostics reports when another plugin re-registers the admin scripts and drops the data attached to them, with the version string it found

= v3.2.0 | 2026-10-10 | 1405-07-18 =
- Added: a Dashboard, the first panel of the settings screen, with order counts, the value of paid orders, a health check of everything invoices depend on, and the active template
- Added: Diagnostics replaces the old Debug screen, with a one click support report listing versions, PHP extensions, templates and the render settings, and nothing about your customers
- Added: the developer reference gives each hook a ready to paste example with the right number of arguments and a link to the exact line on GitHub
- Changed: the settings url is back to ?page=wc-settings&tab=pepro_ultimate_invoice, the plugin no longer forces a ?section= on it, and a link from an older release lands on the right panel
- Changed: the screen fills the window, the sidebar and the panel scroll on their own, and the save button moved into the sticky header instead of a bar across the bottom
- Changed: a dropdown of four choices or fewer is a row of cards with radio buttons, and so is every radio group
- Changed: a field with sample chips or a long description puts its label above a full width control, and textareas are full width with the description underneath
- Changed: on an RTL admin the switch sits on the reading side of its card, and the settings screen uses Estedad, loaded only on this screen
- Changed: the toolbar entry and the settings tab read Ultimate Invoice, in Persian فاکتورساز
- Fixed: the template editor silently did nothing after Duplicate or Import because the page reloaded onto the first panel, and its error messages were written into a box that was still hidden
- Fixed: the changelog is written in English and now renders left to right whatever the admin language is
- Fixed: every stylesheet and script carries the plugin version, so a release no longer needs a hard refresh to take effect
- Added: Aurora, an invoice built around a coloured rail down the side that carries the logo, the invoice number, the QR code and the dates, with a borderless sheet beside it
- Added: Slate, a typographic invoice with no boxes at all, the number set as the headline and the grand total as the only thing printed large
- Added: Thermal 58mm and Thermal 80mm Slim, real roll receipts where each item is stacked as a name, a qty by price line and its total, with dashed rules and the codes at the foot
- Added: all four come in an LTR and an RTL build, twelve templates in total, each with its own screenshot and its own PDF styling
- Removed: Modern and Compact, which were the default template restyled rather than designs of their own

= v3.1.0 | 2026-10-09 | 1405-07-17 =
- Added: four invoice templates, later replaced in 3.2.0

= v3.0.0 | 2026-10-09 | 1405-07-17 =
**A new settings experience and an editable template system.**
- Added: Template Editor. Duplicate any template into wp-content/uploads/puiw-templates, edit its HTML and CSS in a real code editor with syntax highlighting and linting, set its name, author and version, then export it as a zip or import somebody else's
- Added: templates are plain .html files now. A template written for an older release keeps its .tpl files and renders exactly as before, and a duplicate converts them on the way in
- Added: Changelog screen, this file rendered release by release with a search box and the installed version marked
- Added: Developers screen, every action and filter the plugin fires, read out of the source so the list cannot go stale, with a search box
- Added: PRO &amp; Add-ons screen with what is being built, and a FREE or PRO badge with the version at the top of the settings page
- Added: on/off settings are cards now, each with its own description, searchable, and an enabled card is clearly different from a disabled one
- Added: the template pickers are cards with the template screenshot, author and version instead of a dropdown
- Added: the media fields are a real picker, the url, a Choose image button and the preview sit side by side and nothing opens in a lightbox
- Added: sample values are offered as chips under the date format and address format fields, clicking one inserts it at the cursor
- Changed: the settings sections are grouped in the sidebar as Invoice, Workflow, System, Help and Upgrade, in the order a shop is actually set up
- Changed: the whole settings screen has a stylesheet of its own, written for this layout, replacing the styles that had accumulated over the years
- Changed: our own dialog replaces WordPress thickbox for the date format reference
- Changed: the colour palette screen is a card grid
- Removed: dark mode on the settings screen, the toolbar switch and the setting that went with it
- Removed: the watermark drawn over the whole admin and the webfont that was forced onto every label on an RTL admin, which is what made the text look heavy
- Fixed: the settings page painted unstyled on first load because its assets were enqueued while the page was already rendering
- Fixed: the PDF section opened a second group without closing the first, which nested every later section inside a hidden one

= v2.5.0 | 2026-10-09 | 1405-07-17 =
- Added: a Translations screen. Every text the active template prints is listed per language, so invoices can be issued in the language the order was placed in
- Added: a template and a set of texts (invoice title, store name, footer, e-mail subject and the rest) can now differ per language
- Added: Polylang is read for the language list and for the language of an order, a shop without it falls back to the locales installed in WordPress
- Changed: the settings tab is one page now, the sections moved into a sidebar with a search box and the whole page is saved in one go over ajax, a normal submit still works without javascript
- Changed: Migrate/Backup presents export and import as two cards and keeps the destructive buttons in a marked danger zone
- Changed: the order metabox is grouped into Documents, Send by e-mail and Order details, the actions show their label again and the advanced switch is the WordPress toggle
- Changed: icons in the admin are Phosphor Icons, drawn inline, no icon font and nothing loaded from a CDN
- Changed: the toolbar version badge matches the one PigmentDev Toolkit uses
- Fixed: the colour scheme editor wrote its data into every textarea on the page, which could overwrite the store address once all sections share a form

= v2.4.1 | 2026-10-09 | 1405-07-17 =
- Changed: the show/hide settings use the WordPress toggle control instead of a plain checkbox
- Changed: their description no longer talks about green and red, it says switch on to show and leave off to hide
- Added: the plugin version is shown as a badge next to the name in the toolbar
- Fixed: Persian translation of the show/hide descriptions
- Changed: support address is support@peprodev.com

= v2.4.0 | 2026-10-09 | 1405-07-17 =
**Security release, please update.**
- Security: invoices, packing slips and reports are no longer readable by simply guessing an order number. A guest now has to open the link that was sent to them, which carries the order key, exactly like WooCommerce's own guest order pages (CVE-2026-27372, CVE-2026-65499)
- Security: the template parameter of an invoice link is matched against the installed templates, so it can no longer point the server at another address or at a file outside the plugin (CVE-2026-65516)
- Security: the inventory report (shelf numbers, buying prices, internal notes) is a warehouse document and now requires a shop role, owning the order is no longer enough
- Security: shop-only actions in the plugin's ajax endpoint (reading shop manager e-mail addresses, importing settings, saving colour swatches, sending invoice mail) now require a shop manager capability, not only a form token that is printed on the public pages
- Fixed: the QR code setting had no effect on the HTML invoice, the code is now drawn on the server and needs no javascript
- Fixed: the packing slip sender/recipient arrangement had no effect, the blocks are reordered in the markup because the PDF engine has no flexbox
- Fixed: "Invoice embedded in the page" on the order received page showed nothing
- Fixed: an empty shipping tracking number printed a row of zeroes and a barcode for them
- Changed: settings screens follow the WordPress design system again, standard checkboxes, headings and buttons instead of custom pills and animated bars
- Changed: the admin no longer loads an image from an external site for a text cursor
- Added: the extra product data field lists the item meta keys found on recent orders, click one to add it
- Removed: PDF footer text and the plugin credit toggle
- Changed: pepro.dev links now point to peprodev.com

= v2.3.7 | 2026-10-06 | 1405-07-14 =
- Housekeeping: bulk archives are written to the uploads folder instead of the plugin folder, directory guards replaced with the standard index.php, pigmentdev added as contributor

= v2.3.6 | 2026-10-06 | 1405-07-14 =
- Fixed: the remove button of an image setting sat on top of the preview, so a stray click cleared the store logo and an empty value was saved
- Fixed: picking or clearing an image now fires a change event, so other scripts see the new value

= v2.3.5 | 2026-10-06 | 1405-07-14 =
- Fixed: the "install WooCommerce" notice searched for "woo" as a tag and found nothing, it now searches for woocommerce

= v2.3.4 | 2026-10-06 | 1405-07-14 =
- Fixed: inventory report columns were shifted because the rows reused the invoice weight/dimensions visibility settings, so quantity was printed under the weight column

= v2.3.3 | 2026-10-06 | 1405-07-14 =
- Fixed: template asset URL pointed at the parent folder, which made the invoice fonts return 404
- Fixed: malformed @font-face rule in every bundled template stylesheet

= v2.3.2 | 2026-10-06 | 1405-07-14 =
- Fixed: a template missing a part (inventory report, packing slip) printed file_get_contents warnings into the page, the bundled default is now used as a fallback
- Added: the POS template ships the inventory and packing slip parts it was missing

= v2.3.1 | 2026-10-06 | 1405-07-14 =
- Fixed: "Undefined array key" and "Trying to access array offset on value of type bool" warnings printed above invoices and packing slips when an order had no country or state
- Fixed: store address no longer leaves stray separators when the country or state is unset

= v2.3.0 | 2026-09-22 | 1405-06-31 =
- Fixed: shipping track serial was saved under a different meta key than the one read by the SMS integration, so {track_id} was sent empty
- Fixed: shop manager note, customer UIN and track serial were wiped when an order was updated from a screen without our metabox
- Fixed: shipping date and track serial stayed empty in the customer panel and on the invoice with HPOS enabled
- Fixed: PDF failures no longer stop checkout, the gateway return or order emails, they are written to the WooCommerce logs instead
- Fixed: product images and logos stored as WebP/AVIF are converted before they reach the PDF engine, hotlinked images are fetched server side
- Fixed: invoice headings stayed English on RTL stores, the RTL template is now selected automatically with a notice
- Fixed: bulk actions are registered late so themes and plugins rewriting the orders menu cannot drop them
- Fixed: long customer notes were broken one letter per line in the invoice
- Fixed: invoice action icons could be blown up by admin themes
- Fixed: temporary PDF files moved out of the plugin folder into uploads, they are pruned by age instead of on every request
- Fixed: error reporting is restored after PDF generation instead of staying off for the rest of the request
- Fixed: deprecated case syntax in the Jalali date library (PHP 8.5)
- Added: QR code on invoices, replacing or next to the barcode
- Added: {invoice_link} and {invoice_pdf_link} SMS shortcodes with key-signed public links
- Added: user UIN checkout field can be optional, relabelled and completed later from the account page
- Added: role picker for who may view and print invoices, no functions.php snippet needed
- Added: bulk download of packing slips as a ZIP of PDF files or as one merged PDF
- Added: label paper presets 8x10, 10x10 and 10x15 cm for invoices and packing slips
- Added: postal label options for sender/recipient order, parcel weight and barcode block
- Added: customer postcode placement setting, it is no longer printed twice
- Added: original price and discount per item for dynamic pricing plugins
- Added: extra product attributes or meta per line item, for warranty names and similar
- Added: invoice can be embedded in the order received page instead of only a button
- Added: PDF footer text is configurable and the plugin credit can be removed
- Added: customer order count can be printed on the invoice
- Added: environment and remediation details in the debug tab
- Updated: mPDF 8.3.1, FPDI 2.6.8 (fixes CVE-2026-45802), mpdf/qrcode added
- Tested with WordPress 7.1, WooCommerce 11.1 and PHP 8.1 to 8.4

= v2.2.6 | 2026-03-08 | 1404-12-17 =
- Security Issue Fixed: Randomized invoice archive filenames and removed files after download

= v2.2.5 | 2025-12-31 | 1404-10-10 =
- Fixed: Error preventing checkout process
- Fixed: Missing fonts added to the plugin

= v2.2.4 | 2025-12-28 | 1404-10-07 =
- Fixed: Thermal Invoice height
- Removed: Extra mPDF fonts (not used widely)
- Improved: Persian translations

= v2.2.3 | 2025-12-27 | 1404-10-06 =
- Added: Option to Print Order Notes on Shipping Slips (RTL-Template Only)
- Added: Option to Set Different PDF Page-size for Invoices and Slips
- Added: Option to Set PDF Margins (Top, Right, Bottom, Left, Header, Footer)
- Fixed: Breaking Order Items table into multiple pages
- Fixed: Icons loaded incorrectly on Admin Orders Screen
- Fixed: Not showing order notes on PDF Invoices

= v2.2.2 | 2025-12-25 | 1404-10-04 =
- Added: New Feature to Support Thermal Printer Labels (80mm / پرینتر حرارتی / فیش پرینتر)
- Added: New Template for Thermal Printer Invoices
- Added: Download POS Invoices PDF as ZIP Archive
- Improvement: Changed *minimum PHP requirement to 7.4* 🙋‍♂️
- Improvement: WooCommerce HPOS Full Compatibility
- Improvement: Compatibility with WP 6.9 and WC 10.4
- Improvement: PDF Zip Archive Comments Formatting
- Improvement: Order Notes (Customer & Shop Manager) Display in PDF Invoices
- Improvement: Options/Setting Page UI/UX Improvements
- Improvement: Default Setting setup for New Installations
- Improvement: Code Optimization and Refactoring
- Improvement: Updated mPDF Library to v8.2.7
- Improvement: Allowed HTML Tags in Address Display method field
- Improvement: Invoice Templates Content & Display styles
- Improvement: Added Built-in mPDF fonts for better PDF Styling
- Fixed: Minor Bug Fixes
- Fixed: Security Issue CVE-2025-54869
- Fixed: Shop Manager note not saving issue
- Fixed: Shipping track number not saving issue
- Fixed: Division by zero error when calculating discounts (thanks to [@isaeedam](https://profiles.wordpress.org/isaeedam/))
- Fixed: Bulk Download Invoices PDF as ZIP Archive option not appearing in bulk actions dropdown
- Fixed: Loading Translation Issues
- Developers: Added New hook `puiw_create_pdf_fit_height` for controlling PDF fit to height option
- Developers: Improvement `puiw_printinvoice_check_user_has_access` hook to control access manager checks

== About Us ==

PEPRO DEV is a premium supplier of quality WordPress plugins, services and support.
Join us at [https://peprodev.com/](https://peprodev.com/) and also don't forget to check our [free offerings](http://profiles.wordpress.org/peprodev/), we hope you enjoy them!
