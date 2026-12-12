# Searchable PDF

**Make scanned PDFs and photos of pages searchable, free, offline and private, right in your browser.**

👉 **Use it now: [instantsolverlab.github.io/searchable-pdf](https://instantsolverlab.github.io/searchable-pdf/)**

No account, no install and no upload. Searchable PDF reads the text on your pages on your own computer. It then adds that text as an invisible layer, so you can search, select and copy it. The pages look exactly as they did before.

---

## What it does

- **Scanned PDFs → searchable PDFs.** Press Ctrl+F (Cmd+F on a Mac) in any PDF viewer to find words, then select and copy text from the scan.
- **Photos → PDF.** Photos of receipts, letters or book pages each become a page in a new searchable PDF.
- **Batch processing.** Add several files at once. A single file downloads as `name (searchable).pdf`, and several files come together in `Searchable PDFs.zip`.
- **Text export.** Use **Download the text (.txt)** to save everything the app read as plain text.
- **Review what it read.** Every word it finds gets a box on the page preview: **blue** when it's confident and **red** when it isn't sure. Each page also shows its full text and a confidence score.
- **Skips pages that already have text.** It leaves those pages as they are, or you can choose **Read them again anyway** for pages with bad or broken text from an older scan.

## Privacy

Your files never leave your computer. All the reading happens inside the browser tab, and the page's security policy blocks it from sending your data anywhere. The only network request it can make is a one-time download of an extra language, which fetches a language file and sends nothing of yours.

## How to use it

1. Open **[instantsolverlab.github.io/searchable-pdf](https://instantsolverlab.github.io/searchable-pdf/)**.
2. Drag scanned PDFs or pictures onto the window, or click **Choose files**.
3. Pick the languages in your documents. English is built in.
4. Click **Make searchable**.
5. Your new file downloads by itself. Open it and press Ctrl+F.

### Use it fully offline

You don't need GitHub skills for this. Open the link above and use your browser's **Save Page As…** (Ctrl+S, or Cmd+S on a Mac). You'll get a single HTML file that opens and works with no internet connection.

You can also download `index.html` from this repository and open it in any modern browser.

## Languages

English works with no internet at all. These languages can be added from the **+ Add a language** list:

French, Spanish, German, Italian, Portuguese, Dutch, Polish, Czech, Swedish, Danish, Norwegian, Finnish, Turkish, Romanian, Hungarian, Greek, Russian, Ukrainian, Arabic, Hebrew, Persian, Hindi, Bengali, Punjabi, Urdu, Tamil, Vietnamese, Thai, Indonesian, Tagalog, Chinese (simplified), Chinese (traditional), Japanese, Korean.

Each extra language downloads once and is saved in your browser, so it works offline after that. If you can't download, use **Add a .traineddata file** to load a Tesseract language file you already have.

Add every language that appears in a document. Each extra language makes reading a little slower.

## Tips for best results

- Scan at 300 DPI or higher when you can.
- For photos, use even lighting, hold the camera straight over the page and keep the page flat.
- Check any words with **red** boxes. Stamps, handwriting and signatures are the usual low-confidence spots.
- Large files take longer. The status line shows how many pages are done and roughly how much time is left.

## How it works

Searchable PDF is one self-contained HTML file with no server and no build step. It's built on:

- **[PDF.js](https://mozilla.github.io/pdf.js/)** to open and render PDF pages
- **[Tesseract.js](https://tesseract.projects.naptha.com/)** to read the text (OCR), running in WebAssembly with up to 4 parallel workers
- **[pdf-lib](https://pdf-lib.js.org/)** to write the invisible text layer into the PDF
- **[fflate](https://github.com/101arrowz/fflate)** to bundle several results into a zip

## Browser support

It works in current versions of Chrome, Edge, Firefox and Safari on desktop. Phones and tablets work too, though large documents are slower there.

## License

[MIT](LICENSE). Free to use, change and share.
