# Changelog

## 1.5.2

- The Conv2pdf API converts Apple Numbers spreadsheets (`.numbers`) since December 6, as their tables only, without their charts, images or text boxes. The help of the Document field of Convert Office Document to PDF (create/convert_office_to_pdf), the README and the message for an Apple file named without its extension no longer say that Numbers is not converted, and a Numbers file with no table gets a message that says so.
- A Numbers file without an extension in its name gets `.numbers` from its type, as a Pages file gets `.pages`: Conv2pdf refused it before.

## 1.5.1

- The Conv2pdf API sells packs, paid once and valid 12 months from the latest pack, instead of monthly plans. A balance used up or expired gets a message that points to the packs, and the messages, the help of the Document field of Convert Office Document to PDF (create/convert_office_to_pdf) and of the PDF files field of Merge PDFs (create/merge_pdfs), and the README give the size and merge limits of the free trial and of the packs.

## 1.5.0

- New action: Convert Markdown to PDF (create/convert_markdown_to_pdf) converts a Markdown file (.md) to PDF, laid out as GitHub shows it: tables, task lists, highlighted code and math included. The text must be saved as UTF-8.
- A Markdown file mapped to another action gets a message that names the Convert Markdown to PDF action; a file that is not UTF-8, or that has nothing to lay out, gets a message that says so.

## 1.4.0

- New action: Convert XPS to PDF (create/convert_xps_to_pdf) converts an XPS or OpenXPS document (.xps, .oxps), such as a file printed with Microsoft XPS Document Writer, to PDF.
- A file that holds an XPS document, mapped to another action, gets a message that names the Convert XPS to PDF action.

## 1.3.0

- New actions, so that every conv2pdf API tool is available in Zapier again: Convert PostScript to PDF (create/convert_postscript_to_pdf), Convert HTML File to PDF (create/convert_html_to_pdf), Convert Web Page to PDF (create/convert_url_to_pdf), which takes the address of a public page and no file, and Split PDF (create/split_pdf), which puts every page of a PDF in its own PDF file, returned in a ZIP file.
- Update Extract Pages From PDF (create/extract_pdf_pages): the pages come out in the order you write them.
- A refused web page address or page range, a blank page and a single-page PDF to split get their own messages, which say what to change.

## 1.2.0

- Update Compress PDF (create/compress_pdf), Convert PDF to Word (create/convert_pdf_to_word), Convert PDF to Images (create/convert_pdf_to_images), Extract Pages From PDF (create/extract_pdf_pages), Rotate PDF (create/rotate_pdf), Add Watermark to PDF (create/add_watermark) and Add Page Numbers to PDF (create/add_page_numbers): a new optional PDF password field opens a PDF that asks for a password. The result has no password.

## 1.1.0

- New actions, so that every conv2pdf API tool is available in Zapier: Convert Image to PDF (create/convert_image_to_pdf), Convert HEIC to PDF (create/convert_heic_to_pdf), Convert HEIC to JPG (create/convert_heic_to_jpg), Convert EPUB to PDF (create/convert_epub_to_pdf), Extract Pages From PDF (create/extract_pdf_pages), Rotate PDF (create/rotate_pdf), Add Page Numbers to PDF (create/add_page_numbers), Add Watermark to PDF (create/add_watermark), Protect PDF With Password (create/protect_pdf), Unlock PDF (create/unlock_pdf) and Convert PDF to Images (create/convert_pdf_to_images).
- Update Convert Office Document to PDF (create/convert_office_to_pdf): it also converts Apple Pages documents.
- A refused file or field gets its own message, which names the right action when the file belongs to another one.

## 1.0.0

- First version: Convert Office Document to PDF, Merge PDFs, Compress PDF and Convert PDF to Word.
