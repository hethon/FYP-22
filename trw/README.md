# Text Watermarking Report — LaTeX source

This project contains a LaTeX reconstruction of the supplied 35-page PDF.

## Build
Run from this directory:

```bash
pdflatex main.tex
pdflatex main.tex
```

The source uses standard LaTeX packages available in common TeX distributions.
Figures extracted from the supplied PDF are stored in `figures/`.

The GitHub reference repository documents a LaTeX-first workflow with separate
document folders and automated formatting/build checks. This reconstruction
uses a standalone `main.tex` plus an asset directory, ready to be placed into
that repository's document structure.
