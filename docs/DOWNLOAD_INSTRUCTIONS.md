# Basic Fantasy RPG rulebook

This lab uses the Basic Fantasy Role-Playing Game rulebook as its domain document.
The rulebook is free and open source.

## Download

1. Visit https://www.basicfantasy.org/downloads.html
2. Download "Basic Fantasy RPG Rules" (the core rulebook PDF, r142 or later)
3. Save the PDF to this folder as `Basic-Fantasy-RPG-Rules-r142.pdf`

## Convert to markdown

The notebooks in this lab expect a markdown version of the rulebook. You can convert
the PDF using Docling, Marker, or any PDF-to-markdown tool you prefer.

Using Docling (recommended):

```bash
pip install docling
docling Basic-Fantasy-RPG-Rules-r142.pdf --output .
```

This produces `Basic-Fantasy-RPG-Rules-r142.md` in the same folder. The notebooks
reference this file by name, so keep the filename as is.

If you cannot convert the PDF, a pre-converted markdown file may already be included
in this folder. Check before converting.
