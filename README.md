# FuVar Formula Sheet

A compact formula sheet for the course **Funktionen mehrerer Variablen** (multivariable calculus), written in LaTeX. The content is in German and follows the notation used in the lecture by Prof. Dr. Bernhard Zgraggen.

**[Download the PDF](FuVar_Formelsammlung.pdf)** (A4 landscape, three columns, 6 pages)

## Contents

| No. | Chapter | Topics |
| --- | --- | --- |
| 1 | Differential calculus | Gradient, Hessian, Taylor approximation, local extrema |
| 2 | Constrained optimization | Lagrange multipliers, bordered Hessian |
| 3 | Algorithms and ML | Support vector machine, weighted mean, Weiszfeld algorithm |
| 4 | Transformations and metric | Jacobian, metric tensor, distortion, chained transformations |
| 5 | Integration | Change of variables, line, surface and volume integrals |
| 6 | Coordinate systems | Cylindrical and spherical coordinates |
| 7 | Vector calculus operators | Gradient, divergence, curl and Laplacian |
| 8 | Integral theorems | Gauss, Green, Stokes |
| 9 | PDEs and Maxwell | Wave equation, Maxwell's equations, Laplace and Poisson equations |
| 10–14 | Appendix | Vectors, trigonometry, determinants, leading principal minors, derivatives and integrals |

## Building the PDF

You need a TeX distribution (TeX Live, MiKTeX or TinyTeX) with `latexmk`.

```sh
latexmk FuVar_Formelsammlung.tex
```

The settings in `.latexmkrc` select pdfLaTeX and put auxiliary files in `build/`. The PDF is written to the project root. Without `latexmk`, run `pdflatex FuVar_Formelsammlung.tex` twice.

The project also works on Overleaf: upload the repository as a ZIP file and set `FuVar_Formelsammlung.tex` as the main document.

## Project structure

```text
FuVar_Formelsammlung.tex   Main file: chapter order and page breaks
config/
  packages.tex             Packages
  layout.tex               Colors, spacing, columns, heading styles
  boxes.tex                Box environments
  macros.tex               Notation and math shortcuts
sections/                  One file per chapter
figures/                   One TikZ file per figure
```

## Editing

**Change a formula:** open the matching file in `sections/`.

**Add a chapter:** create a file in `sections/` and add an `\input` line to the main file.

**Change the notation:** edit `config/macros.tex`. The change applies everywhere the macro is used.

| Macro | Meaning |
| --- | --- |
| `\Hmat`, `\Hbord` | Hessian, bordered Hessian |
| `\Gmat` | Metric tensor |
| `\Lag` | Lagrangian |
| `\pd{f}{x}`, `\pdd{f}{x}` | First and second partial derivative |
| `\norm{\vec{x}}` | Norm |
| `\mustbe` | Equals sign with an exclamation mark ("must equal") |

**Use a box:**

| Environment | Purpose |
| --- | --- |
| `\begin{recipebox}{Title}` | Step-by-step procedure (orange) |
| `\begin{casebox}{Title}` | Case distinction (gray) |
| `\begin{warnbox}` | Warning or common mistake (red) |
| `\begin{tipbox}` | Short tip without a title (orange) |

Add the option `[breakable]` to `recipebox` if a long box should continue in the next column.

**Page limit:** the sheet is limited to 6 pages for the exam. Check the page count after every change.

## Disclaimer

This is a student's summary, not official course material. It may contain errors, so use it at your own risk. Corrections are welcome as issues or pull requests.
