<img src="https://github.com/arklumpus/MuPDFCore/raw/master/icon.svg" width="256" align="right">

__MuPDFCore__ is a set of multiplatform .NET bindings for [MuPDF](https://mupdf.com/). It can render PDF, XPS, EPUB and other formats to raster images returned either as raw bytes, or as image files in multiple formats (including PNG and PSD). It also supports multithreading.

It also includes __MuPDFCore.MuPDFRenderer__, an Avalonia control to display documents compatible with MuPDFCore in Avalonia windows (with multithreaded rendering).

This wiki contains some examples showing how to use the MuPDFCore library.

* [[Home]]
* [[Minimal working example]]: the smallest code example to render a document to a PNG image.
* [[Getting started]]: general information about how to user MuPDFCore.
* [[Multithreading]]: rendering a single page using multiple threads, and/or rendering multiple pages at the same time.
* [[Extracting text from a document]]: e.g., to allow users to select, search or copy text.
    * [Optical Character Recognition (OCR) using Tesseract](https://github.com/arklumpus/MuPDFCore/wiki/Extracting-text-from-a-document#optical-character-recognition-ocr-using-tesseract): to extract text from raster images.
* [[MuPDFCore.MuPDFRenderer Avalonia control]]: displaying documents in Avalonia applications.
* [[Working with password protected files]]: how to work with encrypted and restricted documents.
    * [Encrypted documents](https://github.com/arklumpus/MuPDFCore/wiki/Working-with-password-protected-files#encrypted-documents): documents that can only be opened with the correct password.
    * [Restricted documents](https://github.com/arklumpus/MuPDFCore/wiki/Working-with-password-protected-files#restricted-documents): documents in which some operations can only be performed after supplying the correct password.