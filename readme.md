# md2pdf

Bash script that converts Markdown to PDF using Pandoc and XeLaTeX. Built for Arch Linux.

Handles YAML frontmatter, LaTeX math, pipe tables, fenced code blocks, footnotes, and Unicode box-drawing characters out of the box.

## Install

```bash
# Dependencies
sudo pacman -S pandoc texlive-xetex texlive-latexextra ttf-dejavu

# Install script
chmod +x md2pdf
sudo cp md2pdf /usr/local/bin/
```

## Usage

```bash
# Single file
md2pdf notes.md                        # → notes.pdf
md2pdf notes.md -o output.pdf          # custom output name

# With extras
md2pdf notes.md --toc --number-sections
md2pdf notes.md --margin 30mm --fontsize 12pt

# Batch convert a directory
md2pdf --batch notes/
md2pdf --batch notes/ --output-dir pdfs/
md2pdf --batch notes/ --output-dir pdfs/ --recursive
```

## Options

| Flag | Description | Default |
|---|---|---|
| `-o, --output FILE` | Output PDF path | `<input>.pdf` |
| `--batch DIR` | Convert all `.md` files in directory | — |
| `--output-dir DIR` | Output directory for batch mode | same as input |
| `--recursive` | Include subdirectories in batch | off |
| `--toc` | Add table of contents | off |
| `--number-sections` | Number headings | off |
| `--title TITLE` | Override document title | — |
| `--margin VALUE` | Page margin | `20mm` |
| `--font FONT` | Main (serif) font | `DejaVu Serif` |
| `--monofont FONT` | Monospace font | `DejaVu Sans Mono` |
| `--fontsize SIZE` | Font size | `11pt` |
| `--save-tex` | Keep intermediate `.tex` file | off |

## License

Public domain. Do whatever you want with it.
